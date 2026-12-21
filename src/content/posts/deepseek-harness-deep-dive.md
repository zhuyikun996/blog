---
title: 深入拆解 DeepSeek Harness（dsh）：面向开发者的生产级 AI Agent 架构与源码精读
author: zhuyikun996
pubDatetime: 2026-12-21T23:52:00+08:00
featured: false
draft: false
tags:
  - ai-agent
  - harness
  - dsh
  - architecture
  - coding-agent
description: 基于 DeepSeek 开源的 DeepSeek Harness（dsh）源码，从 Cordis 微内核、Agent Loop 状态机、事件溯源日志、工具流水线到安全沙箱与回放测试体系，系统拆解生产级 AI Agent Harness 的核心技术点。
---

写一个能跑通 `while (tool_calls)` 的 AI Agent Demo 只需要 50 行代码；但要把 Agent 做成能在真实工程环境里稳定运行、支持多端（Web / Desktop / CLI / SDK / ACP）、可扩展、可恢复且可回归测试的**生产级 Harness（智能体运行时底座）**，复杂度会瞬间上升两个数量级。

本文基于 DeepSeek 开源的 DeepSeek Harness (`dsh`) 源码（`README.zh.md`），面向软件开发从业人员，从底层框架原理到关键 TypeScript 源码，系统拆解一个现代 AI Harness 的全部核心技术点。

---

## 一、全局鸟瞰：为什么 `dsh` 要做成“无特权内核的全插件架构”？

很多自研 Agent 框架在迭代几个月后都会陷入同一个泥潭：主循环 `agent.ts` 膨胀到几千行，里面塞满了工具审批、上下文压缩、死循环检测、沙箱包装、UI 流式推送和特定模型的补丁。

`dsh` 从架构第一天就确立了四条铁律（见 `docs/architecture.zh.md`）：

1. **一切皆插件，不存在特权内核**：模型适配器、工具注册表、会话日志，甚至 `agent-loop` 本身，都是挂载在底层框架 **Cordis** 上的普通插件，均可从配置替换。
2. **注册即“可逆副作用”**：插件对系统做的一切修改（注册工具、挂载提示词、监听事件、启动进程）都必须返回清理函数（disposer），卸载或热重载时彻底撤回。
3. **模型可见 ⟺ 日志已记录（Event Sourcing）**：任何进入 LLM 请求的内容都必须能从持久化会话日志重建，保证断点续跑、Fork 和确定性回放。
4. **能力 Seam 三位一体**：每项可替换能力必须同时设计 **Service Definition（接口）+ Service Provider（实现）+ Consumer（消费方/工具）**。

```text
┌──────────────────────────────────────────────────────────────────────┐
│ 01 Profile & 组合包                                                   │
│    dsh-base + App 组合包 + cordis.patch.yml + --patch overlay         │
└───────────────────────────────┬──────────────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 02 Cordis 插件树 & ctx                                                │
│    inject 依赖拓扑驱动 · ctx.effect 可逆副作用 · 声明合并类型安全       │
└───────────────────────────────┬──────────────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 03 Agent Loop（Turn -> Step 状态机）                                  │
│    判别联合 Phase · steer / followup / inject · ToolCallRecovery      │
└──────────┬─────────────────────────────────────────┬─────────────────┘
           │                                         │
           ▼                                         ▼
┌───────────────────────────────┐         ┌────────────────────────────┐
│ 04 Session Log                │         │ 05 Tool Pipeline           │
│ Append-only + Projection      │         │ 并发分类 / 审批 / Spill /   │
│ 相邻只进迁移 · Surface 替换    │         │ 防死循环 Guard             │
└───────────────────────────────┘         └─────────────┬──────────────┘
                                                        │
                                                        ▼
                                          ┌────────────────────────────┐
                                          │ 06 Capability Seams        │
                                          │ LLM / FS / Shell / Sandbox │
                                          │ / Subagent                 │
                                          └────────────────────────────┘
```

下面我们逐层深入源码，把每一个关键技术点彻底拆开。

---

## 二、地基：Cordis 微内核、可逆副作用与声明式 Profile 组装

### 2.1 Cordis 核心模型：服务注入、声明合并与五种事件分发

`dsh` 底层使用以 vendor 方式引入的 **Cordis** 插件框架（`docs/cordis-primer.zh.md`）。它解决了大型 TypeScript Monorepo 的三个核心问题：

- **依赖拓扑自驱动**：插件通过 `static inject = ['tokenMeter']` 或 `export const inject = ['tools']` 声明依赖，Cordis 会等待所需服务就绪后自动启动插件，无需手写庞大的初始化编排代码。
- **类型安全的跨包扩展**：每个服务或事件域通过 TypeScript 的 `declare module '@deepseek-ai/cordis'` 声明合并挂到 `Context` 和 `Events` 上，既没有循环引用，又保有全链路静态类型检查。
- **五种精确的事件分发模式**：
  - `emit`（同步观察，无返回值）
  - `waterfall`（**环绕中间件**，监听器接收 `(...args, next)`，调用 `next()` 委托下游，不调用则短路）
  - `parallel`（异步并行扇出并 `await` 全部完成，如持久化刷盘 `session/flush`）
  - `serial`（异步串行，依次执行，如轮次结束前的 `agent/turn-stopping`）
  - `bail`（同步短路，停在首个返回非空结果的监听器）

### 2.2 可逆副作用与作用域隔离（`dsh-scope`）

在传统架构里，注册工具往往是 `registry.push(tool)`，一旦需要热重载（HMR）、禁用插件或销毁子 Agent，残留的监听器和工具就会引发内存泄漏和状态污染。

`dsh` 把所有注册抽象为**作用域感知的可逆副作用**。看 `packages/core/scope/src/store.ts`（L30-L54）中 `NamedEntries` 的实现：

```ts
// packages/core/scope/src/store.ts
export class NamedEntries<V> implements EntryValues<V> {
  private data = new Map<string, V>()

  constructor(
    private readonly duplicateError: (name: string) => Error,
  ) {}

  insert(name: string, value: V): () => void {
    const data = this.data
    if (data.has(name)) throw this.duplicateError(name)
    data.set(name, value)
    let active = true
    return () => {
      if (!active) return
      active = false
      data.delete(name)
      if (data.size === 0 && this.data === data) this.data = new Map()
    }
  }
}
```

这段 20 行代码藏着三个非常老练的工程细节：
1. **重复注册即刻失败（Fail Loud）**：同名条目直接抛出调用方定义的错误，绝不静默覆盖。
2. **幂等 Undo 闭包**：`let active = true` 保证同一个 disposer 被多次调用时不会误删后来注册的同名新条目。
3. **代际切换（Generation Detach）**：表清空时 `this.data = new Map()`，使旧的活跃迭代器自动与后续新插入的数据解耦。

结合 `ctx.effect(() => { const undo = ...; return undo })`，Cordis 会在插件或某个 `Agent` 的 `Scope` 销毁时自动回收一切注册项。

### 2.3 Profile 与组合包的声明式叠放

`dsh` 禁止为不同运行形态（Web、CLI 一次性任务、SDK、ACP）各自写一套硬编码启动器。所有形态共享同一个 `dsh` 启动器，通过**空列表 → `dsh-base` → App 组合包 → `cordis.patch.yml` → `--patch` overlay** 逐层打补丁拼出最终插件树。

以 `packages/bundle/headless/cordis.patch.yml`（L9-L50）为例，一个无头单次运行模式只需不到 50 行 YAML 就能基于 `dsh-base` 组装完成：

```yaml
# packages/bundle/headless/cordis.patch.yml
- id: system-prompt
  config:
    personaPrefix: >-
      You are a coding agent powered by the {{model}} model.

- insert:
    - id: headless-startup
      name: '@deepseek-ai/dsh-headless/startup'
    - id: headless-runner
      name: '@deepseek-ai/dsh-headless'
      inject: [headlessStartup]
      config:
        task: !!js ctx.headlessStartup.task
        sessionId: !!js ctx.headlessStartup.sessionId
        json: !!js ctx.headlessStartup.json

- id: sandbox-policy
  inject: [headlessStartup]
  config:
    mode: !!js process.env.DSH_PERMISSION_MODE ?? 'workspace-write'
    workspaceRoot: !!js process.cwd()
    additionalWritableRoots: !!js ctx.headlessStartup.additionalWritableRoots

- id: hmr
  disabled: true
- id: credentials
  disabled: true
```

注意这里的 `!!js` 标签：Cordis Loader 会在 `inject` 声明的服务（如 `headlessStartup`）激活后，再在运行期对 `config` 字段求值；而不需要的服务（`hmr`、`credentials`、`deepseek-account`）只需一条 `disabled: true` 即可干净剔除。

---

## 三、心脏：Agent Loop 状态机与 Turn / Step 双层循环

`dsh` 的默认驱动器位于 `packages/core/agent-loop/src/agent.ts`。它把一次用户交互拆解为清晰的**双层循环**：
- **Turn（轮次）**：从领取首条输入打开（`turn/start`），直到不再欠下任何工具结果或续跑工作时关闭（`turn/end`）。
- **Step（步骤）**：轮次内部的单次迭代 = `1 次提示词组装 + 1 次 LLM 流式请求 + N 次工具调用`。

### 3.1 显式状态机与三种消息投递语义

`ReactLoopAgent` 用严格的判别联合（Discriminated Union）维护运行态，杜绝多个布尔标志位组合爆炸：

```ts
// packages/core/agent-loop/src/agent.ts
type Phase =
  | { kind: 'idle'; lastTurn: number }
  | { kind: 'maintenance'; abort: AbortController; lastTurn: number; wakeRequested: boolean }
  | { kind: 'running'; abort: AbortController; turn: number; step: number; wakeRequested: boolean }
```

在并发输入处理上，`dsh` 精准区分了现实中向运行中 Agent 发消息的**三种语义**（L167-L186）：

```ts
// packages/core/agent-loop/src/agent.ts
send(message: UserMessage, target: InboxTarget, wakeup: boolean): void {
  // 如果当前轮次已经被 abort，唤醒型输入绝不混入垂死的轮次，而是开启新轮次
  const wakingAfterAbort = wakeup && this.phase.kind !== 'idle' && this.phase.abort.signal.aborted
  const resolvedTarget = wakingAfterAbort ? 'next-turn' : target
  this.inbox.splice(resolvedTarget, Infinity, 0, [message])
  if (wakeup) this.wakeDriver(wakingAfterAbort)
}

followup(input: UserMessage): void { this.send(input, 'next-turn', true) }  // 等当前轮次结束后开启新轮次
steer(input: UserMessage): void    { this.send(input, 'next-step', true) }  // 在下一步骤边界插队纠偏，若空闲则唤醒
inject(input: UserMessage): void   { this.send(input, 'next-step', false) } // 静默注入上下文（不主动唤醒空闲 Agent）
```

> **开发启示**：自研 Harness 时，用户中途插话（`steer`）、排队追问（`followup`）和后台系统/插件注入环境信息（`inject`）是完全不同的语义。混成一个 `pushMessage()` 会导致后台事件莫名其妙唤醒空闲 Agent 消耗 Token，或导致用户打断后新消息被吞掉。

### 3.2 `preStep()`：单步快照与 Waterfall 拦截

在每次发起模型请求前，`preStep()`（`packages/core/agent-loop/src/agent.ts` L285-L311）执行三个关键动作：

```ts
// packages/core/agent-loop/src/agent.ts
private async preStep(target: InboxTarget, position: { turn: number; step: number }): Promise<PreparedStep> {
  if (this.phase.kind !== 'running') throw new Error(`agent "${this.id}": pre-step outside running phase`)
  const signal = this.phase.abort.signal
  const claimed = this.inbox.claim(target, position.turn)
  const selection = this.model.current()
  if (selection === undefined) {
    throw new Error(`agent "${this.id}" has no provider/model: ...`)
  }
  const toolStep = ToolStep.capture(this.loopCtx.tools, this)
  const assembly = await this.loopCtx.systemPrompt.assemble({
    ...assembleContextFor(this, signal), modelSelection: selection, toolStep,
  })
  signal.throwIfAborted()
  const decision = await this.dispatch.waterfall(
    'agent/pre-step', { messages: claimed, ...position, signal, modelSelection: selection },
    (): Promise<PreStepDecision> => {
      const sections = renderContextSections(assembly)
      const context = this.runtimeContext.project(sections)
      return Promise.resolve<PreStepDecision>({
        kind: 'enter',
        messages: context === undefined ? claimed : [...claimed, context],
      })
    },
  )
  signal.throwIfAborted()
  if (decision.kind === 'reject') return decision
  return { ...decision, assembly, selection, toolStep }
}
```

这里有两个非常值得学习的设计：
1. **`ToolStep.capture(...)` 冻结工具视图**：在热重载或动态插件环境中，如果在发请求给模型时声明了工具 A，模型返回调用 A 时插件刚好换了实现或卸载了 A，就会引发不一致。`ToolStep` 在步骤开始时拍下当前可见工具的快照，整步的 schema 组装和后续工具执行都严格绑定这份快照。
2. **`agent/pre-step` Waterfall 拦截点**：任何插件（如权限门禁、自动压缩、Prompt 改写）都可以监听 `agent/pre-step`，选择 `reject` 拦截整轮、改写 `messages`、或附加 `startsRequestSeries: true` 标记开启新的请求序列。

### 3.3 工业级错误恢复：悬空 `tool/call` 修复与取消净化

在 `turn()` 方法（`agent.ts` L347-L413）中，展示了生产级 Harness 最容易被忽视的三个边界保护：

```ts
// packages/core/agent-loop/src/agent.ts
this.session.append('step/start', { turn, step })
phase.step = step
const toolRecovery = new ToolCallRecovery()
const stopRecovery = this.ctx.on('session/event', (session, event) => {
  if (session === this.session) toolRecovery.observe(event)
})
try {
  const stepEnd = await this.step(decision)
  // max-tokens 具有粘性：只要轮次内任意一步触达上限，后续步骤正常结束也不得降级该结果
  if (turnEnds === null || turnEnds.kind !== 'max-tokens') turnEnds = stepEnd
} catch (error: unknown) {
  try {
    // 若步骤中途崩溃/取消，自动为已发出但未结算的 tool/call 补齐合成 tool/result
    for (const event of toolRecovery.results()) {
      this.session.append('tool/result', event.data, {
        surfaceOp: 'append',
        ...event.sourceEventSeqs === undefined ? {} : { sourceEventSeqs: event.sourceEventSeqs },
      })
    }
  } catch (recoveryError: unknown) {
    throw new AggregateError([error, recoveryError], 'Step failed and its pending tool results could not be recorded', { cause: error })
  }
  throw error
} finally {
  stopRecovery()
  this.session.append('step/end', { turn, step })
}
```

- **为什么必须有 `ToolCallRecovery`？** 几乎所有主流 LLM API（OpenAI / Anthropic / DeepSeek）都强制要求：历史消息中每一个 `assistant` 发出的 `tool_call`，后面都必须紧跟对应 `call_id` 的 `tool_result`。如果执行到一半用户点击取消或进程抛错，日志里留下孤立的 `tool/call`，下一次用户再发消息时 API 会直接报 400 永久卡死整个会话。`ToolCallRecovery` 实时监听当前步骤的 `session/event`，一旦 `catch` 到异常，立刻为所有未完成的 `tool/call` 补齐缺失的 `tool/result`，确保会话永远可恢复。
- **取消原因的 JSON 净化（`abortedCancelCause`）**：Node.js 的 `fetch` 在信号中断时会往 `signal.reason` 对象上挂一个 `stack` 属性。直接把 `signal.reason` 写进会话日志会导致序列化失败或脏数据，`abortedCancelCause()` 用封闭联合 `switch` + `assertNever` 精确白名单拷贝合法字段（`user` / `parent` / `disposed` / `hook`）。
- **已领取输入的退回（`inbox.returnClaims()`）**：如果步骤在真正提交前就出错或中止，已经从队列里 `claim` 出来的消息会在 `turn/end` 之前退回队列，除非用户显式清空了收件箱。

---

## 四、记忆与真相源：事件溯源日志、Surface 与 Projection

### 4.1 仅追加日志（Append-Only Log）与 `Model-visible ⟺ logged`

在 `dsh` 里，**不存在一份与持久化分离的 `messages[]` 内存数组**。`ctx.sessions`（`packages/core/session/src/index.ts`）维护的是仅追加的 `SessionEvent` 事件流（`turn/*`、`step/*`、`system/message`、`user/message`、`assistant/message`、`assistant/attempt`、`tool/call`、`tool/result`、`request/header` 等）。

每次模型请求前，循环调用 `deriveMessages()` 从日志派生并**深度冻结（`deepFreeze`）**模型历史。这意味着：
- 失败、重试或中途取消的流式输出记录为 `assistant/attempt`（保留完整遥测与排错轨迹，但**不进入**模型历史）；
- 只有完整结算的回复才记录为 `assistant/message`（内嵌精确紧凑带时间戳的 stream 片段）；
- 实时前端打字机效果走进程本地瞬态事件 `agent/assistant-stream`，而刷新页面、Fork 会话、导出 Transcript、无 Key 回放测试全部统一从持久化事件日志派生。

同时，`SessionStore` 通过四类事件解耦了核心存储与外围插件（`packages/core/session/src/index.ts` L49-L94）：
- `session/created`（`emit`）：同步公告，监听器抛出同步异常可直接否决创建并触发配对回滚；
- `session/event`（`emit`）：落盘/追加提交后的只读广播，观察者抛错会被捕获隔离，绝不影响已提交的写入；
- `session/flush`（`parallel`）：异步持久化检查点，调用方 `await` 所有持久化后端把缓冲落盘；
- `session/disposed`（`emit`）：会话离开内存存储时触发，用于释放句柄。

### 4.2 持久化格式与“相邻只进迁移”

随着产品演进，Session 文件格式必然升级。`dsh` 在 `session-persistence-jsonl` 中采用了极其克制的版本管理策略：
- v0 使用 `session.jsonl[.zstd]`，v1 及后续版本使用 `session.vN.jsonl[.zstd]`；
- **已提交的历史代文件永不重命名、永不覆盖、永不删除**；
- 每个迁移包只负责一个相邻步骤 `vN -> vN+1`（如 `session-format-v2-to-v3`、`session-format-v3-to-v4`）；
- 只读 `open` 在内存中按静态迁移链转换后直接使用，不写磁盘；写 `open` 则先编码校验，再在旧文件旁边**排他发布**新版文件。这样即使升级中途断电，用户历史数据也绝不会损坏。

### 4.3 Projection Seam：纯函数折叠与类型级摘要裁剪

前端列表页需要展示每个会话的标题、Token 统计、活跃子 Agent、待办清单等派生状态；如果每个 UI 组件都去遍历几万条 `SessionEvent`，性能会直接崩溃。

`dsh-session-projection` 提供了统一的投影机制（`ctx.sessionProjections`）：领域插件注册纯函数折叠单元，实时增量消费已提交事件，通过 `snapshot()` 输出客户端视图。

更精妙的是它的类型级摘要隔离设计（`packages/session/session-projection/src/types.ts` L21-L73）：

```ts
// packages/session/session-projection/src/types.ts
declare const sessionProjectionSummaryExcluded: unique symbol

export type SessionProjectionSummaryExcluded<T> = T & {
  readonly [sessionProjectionSummaryExcluded]: true
}

export interface SessionProjectionMap {}

export type SessionProjectionViewValue<T> =
  T extends SessionProjectionSummaryExcluded<infer Value> ? Value : T

export type SessionProjectionSummaryExcludedKey = {
  [K in keyof SessionProjectionMap]:
  NonNullable<SessionProjectionMap[K]> extends SessionProjectionSummaryExcluded<unknown> ? K : never
}[keyof SessionProjectionMap]

export type SessionProjectionSummaryValues =
  Omit<SessionProjectionViewValues, SessionProjectionSummaryExcludedKey>
```

通过一个**纯编译期 `unique symbol` 标记**（零运行时开销），插件只需把体积庞大的字段包一层 `SessionProjectionSummaryExcluded<T>`，就能在类型系统层面自动区分：
- 会话列表接口只传输轻量字段（`SessionProjectionSummaryValues`）；
- 打开单个会话后获取全量视图（`SessionProjectionViewValues`），且标记被自动剥离还原为普通类型 `T`。

---

## 五、工具执行流水线：并发分类、大输出 Spill 与防死循环 Guard

工具调用是 Agent 与真实世界交互的咽喉。`dsh` 把所有工具调用收敛到 `packages/core/tools/src/pipeline.ts` 的 `ToolExecutionPipeline` 中，完整经历：
**定义解析 → 参数 JSON Schema 校验 → `tools/pre-execute`（审批/策略）→ `tools/execute`（环绕执行）→ `tools/post-execute`（结果改写/Spill/Guard）→ 结果结算**。

### 5.1 Fail-Closed 并发调度与 `WeakMap` 状态封装

当模型在一步内同时发起多个工具调用（例如同时读 5 个文件，或者读文件 + 写文件），哪些可以并发，哪些必须串行？

看 `pipeline.ts`（L169-L179）的 `executionMode()` 实现：

```ts
// packages/core/tools/src/pipeline.ts
executionMode(exec: ToolExecutionInput): ToolExecutionMode {
  try {
    const tool = this.resolveExecution(exec)
    if (!tool?.isConcurrencySafe) return { kind: 'exclusive' }
    const concurrencySafe: unknown = tool.isConcurrencySafe(exec.arguments)
    return concurrencySafe === true ? { kind: 'parallel' } : { kind: 'exclusive' }
  } catch {
    // Preparation repeats the lookup and settles the call with its failure.
    return { kind: 'exclusive' }
  }
}
```

这是典型的 **Fail-Closed（故障安全关闭）** 设计：
- 只有工具显式提供 `isConcurrencySafe(args)` 且对当前参数精确返回布尔值 `true` 时，调度器才允许并发执行（`parallel`）；
- 未知工具、未声明并发安全、返回值不是 `true`、甚至分类函数本身抛异常，统统降级为互斥串行（`exclusive`）。
- 此外，流水线把 `deferredContexts`、`cancellationStates`、`contentFinalizers` 等敏感生命周期状态全部存在私有 `WeakMap` / `WeakSet` 中，防止外部 `tools/execute` 中间件篡改原始调用方的取消信号或伪造结束标志。

### 5.2 大输出溢出保护（Spill Policy）

Agent 执行一次 `grep`、`npm test` 或读图，返回几百 KB 文本甚至多张高清图片是家常便饭。如果直接塞回上下文，不仅瞬间打爆 Context Window，还会烧掉大量 Token。

`packages/spill/spill-policy` 监听 `tools/post-execute`，实现了**按 Token 预算（同时计入文本与图片视觉 Token）的可恢复溢出**（`packages/spill/spill-policy/src/index.ts` L92-L120）：

```ts
// packages/spill/spill-policy/src/index.ts
async function bound(
  exec: ToolExecution, content: ContentBlock[], toolName: string, callId: ToolCallId, label: 'result' | 'dispatch',
): Promise<ContentBlock[] | undefined> {
  if (!retainable(content)) return undefined
  try {
    const images = content.filter((block): block is ImageBlock => block.type === 'image')
    const price = pricing(exec, images)
    if (content.reduce((total, block) => total + price(block), 0) <= maxTokens) return undefined
    const owner = (exec as SpillPolicyExec).agent?.session.header.id
    if (owner === undefined) throw new Error(`no session owner for ${toolName} ${label}`)
    const spillStore = ctx.get('spillStore')
    if (spillStore === undefined) throw new Error('no ctx.spillStore backend loaded')

    // 1. 将完整内容（含图片只读附件路径占位）持久化到 spillStore
    const ref: SpillRef = await spillStore.saveText({
      owner: { sessionId: owner }, source: { kind: 'tool', toolName, callId, label },
      suggestedName: `${toolName}.txt`, content: fullText(content),
    })
    // 2. 预留省略标记 [...] 与页脚提示的 Token 预算
    const totalBytes = content.reduce((total, block) => total + (block.type === 'text' ? Buffer.byteLength(block.text, 'utf8') : 0), 0)
    const notice = (bytes: number, count: number) => ({
      type: 'text' as const, text: formatSpillNotice({ kind: 'exact', count: bytes }, ref, count),
    })
    const worstNotice = notice(totalBytes, images.length)
    const reserved = price(GAP) + price({ type: 'text', text: `\n\n${worstNotice.text}` })
    // 3. 在剩余预算内保留头部 + 尾部片段，并附上完整文件路径供模型按需翻查
    const retained = retainContent(content, Math.max(0, maxTokens - reserved), price)
    const footer = notice(retained.omittedBytes, retained.omittedImages)
    return retained.head.length + retained.tail.length === 0
      ? [footer]
      : [...retained.head, GAP, ...retained.tail, { type: 'text' as const, text: `\n\n${footer.text}` }]
  } catch (error) { ... }
}
```

这套设计有两个亮点：
1. **精确预留元信息预算**：先算出省略提示语（`worstNotice`）和 `[...]` 分隔符本身占多少 Token，再拿剩余预算切分首尾，保证最终发给模型的结果**严格不超过 `maxInlineTokens`**；
2. **故障降级温和**：如果存储不可用，记录日志并保留原结果，绝不让一次成功的工具调用因为溢出插件失败而白跑。

### 5.3 防死循环守卫（Repeat Tool Reminder）

模型陷入“用一模一样的参数反复调同一个工具”的死循环，是 Agent 开发中的经典顽疾。`dsh` 没有粗暴地直接掐断任务，而是通过一个轻量插件 `packages/guard/repeat-tool-reminder/src/index.ts` 实现**劝导式分级提醒**：

```ts
// packages/guard/repeat-tool-reminder/src/index.ts
// 1. 深度键排序，确保 {"a":1,"b":2} 与 {"b":2,"a":1} 归一化为相同指纹
function sortJsonValue(value: unknown): unknown {
  if (Array.isArray(value)) return value.map(sortJsonValue)
  if (value !== null && typeof value === 'object') {
    const record = value as Record<string, unknown>
    const sorted: Record<string, unknown> = {}
    for (const key of Object.keys(record).sort()) {
      sorted[key] = sortJsonValue(record[key])
    }
    return sorted
  }
  return value
}
```

它的几个工程细节非常考究：
- **配置即加载期强校验**：`thresholds` 默认 `[3, 5, 8]`，若为空、小于 2 或重复，插件加载时直接 `throw`（Fail Loud）；
- **分级升级策略**：第 1 档阈值（如第 3 次）注入温和提示；后续阈值注入详细诊断（点名工具名、连续次数和截断后的参数预览 `argumentsPreviewChars`），并且用 `MessageSource = { kind: 'repeat-tool-reminder' }` 打标，防止在 UI 中被误渲染成用户输入；
- **`restartCountAfter` 白名单**：像等待后台任务或轮询状态的工具，成功调用后应重置计数，避免误杀合法轮询；但如果调用**失败**，仍照常计入重复链。

---

## 六、上下文工程与无损压缩：Surface 替换与 Shadow-Price 协议

长对话必然面临上下文窗口打满。`dsh` 把压缩拆成了多层次的独立插件：
- **无模型确定性剪枝**（`compaction-tool-result-pruner`）：零 LLM 成本、100% 可重放，优先裁剪历史工具输出的中段；
- **图片卸载**（`compaction-image-offload`）：把旧图片替换为只读路径占位符；
- **LLM 摘要压缩**（`compaction-basic`）：到达阈值后由模型生成结构化摘要。

最值得精读的是 `packages/compaction/compaction-tool-result-pruner/src/index.ts`（L83-L160）的两个精妙机制：

```ts
// packages/compaction/compaction-tool-result-pruner/src/index.ts
pruneContent(blocks: readonly ContentBlock[]): ContentBlock[] | null {
  const totalChars = this.measureContent(blocks)
  if (totalChars <= this.config.thresholdChars) return null

  const removedStart = this.config.headChars
  const removedEnd = totalChars - this.config.tailChars
  const pruned: ContentBlock[] = []
  let consumed = 0
  let markerInserted = false

  for (const block of blocks) {
    if (block.type !== 'text') {
      pruned.push(block) // 保留图片等非文本块的相对顺序
      continue
    }
    // 按 Unicode Code Point 切分，而非 UTF-16 code unit，永不劈裂 emoji/生僻字代理对
    const points = Array.from(block.text)
    const blockStart = consumed
    const blockEnd = blockStart + points.length
    const headEnd = Math.min(points.length, Math.max(0, removedStart - blockStart))
    const tailStart = Math.min(points.length, Math.max(0, removedEnd - blockStart))
    const intersectsRemoved = blockStart < removedEnd && blockEnd > removedStart
    const marker = intersectsRemoved && !markerInserted ? PRUNE_MARKER : ''
    if (marker.length > 0) markerInserted = true
    const text = points.slice(0, headEnd).join('') + marker + points.slice(tailStart).join('')
    if (text.length > 0) pruned.push({ ...block, text })
    consumed = blockEnd
  }
  return pruned
}
```

1. **Surface 替换不改写历史**：`pruneSession()` 遍历 `session.surface.nodes`（当前模型可见的表面节点集合），对超预算的 `tool/result` 追加一条新的替换事件（引用被遮蔽的旧节点 `seq`）。原始事件完好保留在日志里供审计和回放，而模型视角下的 Surface 立刻变轻。
2. **Shadow-Price（影子计费）协议**：在追加替换事件之前，代码同步追加一条相邻的 `compaction/prune` 事件，记录被遮蔽节点的 Token 估算值。这样下游的纯函数 Token 统计投影无需在内存里维护每条历史消息的映射表，只需顺序折叠事件做减法即可得出准确上下文占用。

---

## 七、能力 Seam：三位一体解耦与安全执行世界

`dsh` 最具架构美感的部分是 **Capability Seam（能力接缝）**。每个外部能力都拆成三个独立角色：
- **Service Definition**：只定义接口、类型与错误码（如 `dsh-shell`、`dsh-sandbox`、`dsh-subagent`）；
- **Service Provider**：可热插拔的具体后端实现（如 `bash-local` / `bash-sandbox`、`sandbox-local` / `sandbox-windows-acl`、`subagent-spawn-in-process` / `subagent-acp`）；
- **Consumer**：面向模型的工具或业务消费方（如 `tool-bash`、`tool-subagent`）。

### 7.1 显式 `Request → Spec` 边界（`dsh-shell`）

`dsh` 在跨包边界有一条严格规范：**显式优于隐式——绝不在 `run()` 内部偷偷写 `?? default`**，而是把默认值解析显式拆成 `resolve(request): Spec` 两步。

看 `packages/shell/shell/src/types.ts`（L61-L120）：

```ts
// packages/shell/shell/src/types.ts
export interface ShellExecRequest {
  command: string
  workdir?: string | undefined
  timeoutMs?: number | undefined
  onExpiry?: ShellExpiryPolicy | undefined  // 'kill' | 'none'
  stdoutMaxBytes?: number | undefined       // 仅进程内受信任插件可用，不暴露给模型
  signal?: AbortSignal | undefined
  stdin?: string | undefined
  env?: Record<string, string> | undefined  // 普通环境变量，在凭据清洗后合并
  dshEnv?: DshEnvironment | undefined       // Harness 专属 DSH_* 变量，最后合并，不可被 env 覆盖
  sandboxPolicy?: SandboxExecutionPolicy | undefined
}

export interface ShellExecSpec {
  command: string
  workdir: string        // 必填：已由 resolve() 补全
  timeoutMs: number      // 必填：已由 resolve() 补全并封顶
  onExpiry: ShellExpiryPolicy
  ...
}
```

这种拆分把“参数归一化/安全封顶”和“真正执行”彻底分开，而且通过 `dshEnv` 与 `env` 的分层合并，防止子进程继承宿主机残留的脏 `DSH_*` 变量或被调用方覆盖受管环境事实。

### 7.2 按调用细粒度的进程沙箱（`dsh-sandbox`）

看 `packages/sandbox/sandbox/src/index.ts`（L38-L120），`dsh` 的沙箱设计非常务实：

```ts
// packages/sandbox/sandbox/src/index.ts
export type SandboxMode = 'read-only' | 'workspace-write' | 'danger-full-access'
export type SandboxEnforcement = 'full' | 'partial'

export interface SandboxExecutionPolicy {
  mode: SandboxMode
  workspaceRoot: string
  additionalWritableRoots?: readonly string[]
  sessionId?: SessionId
}

export interface RunnerFailureRule {
  allowedExitCodes?: readonly number[]
  fatalSignatures: readonly string[]
  informationalLines?: readonly string[]
}
```

- **策略随调用传递，而非写死在全局**：同一时刻，`bash` 工具可以跑在 `read-only`，而受限子 Agent 可以对自己的状态目录拥有 `workspace-write`；用户审批提权后的重试，本质只是带着更宽 `SandboxPolicy` 的一次新调用。
- **诚实声明约束完整度（`enforcement: 'full' | 'partial'`）**：在老旧 Linux 内核或受限宿主机上无法强制全部文件约束时，后端必须诚实报告 `partial`，绝不假装安全。
- **精准区分三类失败**：通过 `RunnerFailureRule` 与后端特有的拒绝方言（如 `bwrap` 的 `EROFS`、Landlock 的 `EACCES`、macOS `sandbox-exec` 的 `EPERM`），明确区分**命令本身执行报错**、**沙箱拦截拒绝**（可触发人工提权审批）与**沙箱启动器自身故障**。

### 7.3 统一接口下的多 Agent 编排（`dsh-subagent`）

看 `packages/subagent/subagent/src/index.ts`，`ctx.subagents` 只定义具名 Provider 注册表与激活管理（`startActivation`、`sendMessage`、递归目录发现 `listDescendants`）。同一个接口后面可以同时挂载：
- `subagent-spawn-in-process` / `subagent-fork-in-process`（进程内新建或分叉可恢复子 Agent）
- `subagent-acp` / `subagent-dsh-sdk` / `subagent-claude-code` / `subagent-codex`（跨进程甚至把轮次委派给其他 AI 产品！）

---

## 八、质量防线：为什么测试体系才是 Harness 的护城河？

开发 AI Agent 最痛苦的问题是：**LLM 非确定性高、调真实 API 慢且贵、而纯 Mock 单测经常“单测全绿、产品全挂”**。

`dsh` 在 `docs/testing.md` 中建立了一套非常值得直接抄作业的分层测试体系：

1. **单测与 100% 覆盖率门禁（`pnpm run test:coverage`）**：
   - `packages/*/*/src` 强制**单文件 100% 覆盖率**（把未覆盖代码视为待删死代码信号，而非凑单测的负担）；
   - **每个注册表必须配 HMR 安全测试**：销毁贡献插件的 fiber，断言所有注册项被彻底清空。
2. **无 Key 录制回放快照（`pnpm run test:snapshot`）——最核心的回归武器**：
   - 直接拿真实录制的 `session.vN.jsonl` 作为输入与模型回放脚本，**启动真实的 `dsh` Profile（headless / sdk / acp / web）**，运行真实的 Prompt 组装、工具流水线、日志写入与投影，再把产出与预期日志及 `workspace.expected/` 文件树逐字节比对；
   - **只 Mock 昂贵或非确定边界（LLM Adapter / 网络 / 时钟），下游一切保持真实**。
3. **验证世界，而非验证模型自述（Verify the world, not the self-report）**：
   - 真实 API 端到端测试（`pnpm run test:e2e`）绝不只检查模型回复里有没有包含某句话（模型会“口头宣称改完了但实际没改”），而是直接从外部重读文件、重跑命令并校验无关文件逐字节未变。
4. **真实构建产物冒烟与性能预算门禁（`benchmarks/`）**：
   - 单独用纯 Node 跑构建后的 `lib/` 产物，捕捉 `tsx` 开发态会掩盖的 ESM 模块解析与单实例分裂问题；
   - 对长会话打开、内存堆占用设置自动化性能门禁。

---

## 九、给自研 Harness 开发者的 7 条落地清单

如果你打算从零开始写自己的 AI Agent Harness，可以直接把 `dsh` 验证过的工程模式浓缩为下面 7 步 MVP 路线：

1. **先定事件日志格式，再写主循环**：用 Append-only JSONL 记录 `turn/start`、`step/start`、`user/message`、`assistant/message`、`tool/call`、`tool/result`、`turn/end`，坚持“模型历史只从日志派生”。
2. **一开始就做好 `ToolCallRecovery`**：任何步骤崩溃或取消时，自动补齐悬空 `tool/call` 的合成错误结果，确保会话永不“变砖”。
3. **把所有扩展注册做成“返回 `dispose()`”**：哪怕初期不引入 Cordis，也要让工具、钩子、提示词注册统一返回清理闭包，为后续热重载、子 Agent 隔离和测试清理铺路。
4. **给主循环留出 4 个核心中间件钩子**：`pre-step`、`llm/stream`、`tools/pre-execute`、`tools/post-execute`。审批、Spill、Guard、压缩全部外挂在钩子上，主循环保持精干。
5. **并发调度默认 Fail-Closed**：工具默认互斥执行，只有显式声明只读/无副作用的调用才并发。
6. **尽早接入 Spill 与无模型 Pruner**：大工具输出立刻落盘并保留首尾 + 路径；历史工具输出按 Unicode 码点做确定性剪枝，先省掉 80% 不必要的 LLM 摘要成本。
7. **第一周就搭好无 Key 回放测试**：用一个可回放录制流的 `MockAdapter` 跑通完整的真实 Loop + 真实工具 + 真实日志校验，这是你后期敢大刀阔斧重构 Harness 的底气。

---

### 延伸阅读（DeepSeek Harness 核心文档索引）
- 全局架构与轮次流程：`docs/architecture.zh.md`
- Cordis 插件框架入门：`docs/cordis-primer.zh.md`
- 测试策略与快照规范：`docs/testing.md`
- 防御性编程模式：`docs/defensive-patterns/README.md`
- 项目工程铁律速查：`AGENTS.md`
