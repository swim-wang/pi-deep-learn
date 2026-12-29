# Pi 底层源码精读指南

本指南以**阅读和理解底层源码**为核心主线，按真实调用链与依赖层级组织必读文件、关键符号、研读问题与边界细节。`diagrams/` 下的交互式架构/流程图作为**辅助建立心智模型与对外讲解**的配图附于各章末尾。

---

## Pi 简介

### 概要描述
Pi 是一个**极简、高度可扩展的 AI Agent 运行时与编码代理套件**（Monorepo）。它的核心理念是让工具去适配开发者的工作流，而不是反过来用固化的模式约束开发者——提供开箱即用的强大默认能力，同时刻意不内置诸如固定 sub-agent 或强制 plan mode 等重型流程，而是鼓励通过扩展、技能、模板或第三方包按需组合。

### 核心功能
1. **多形态编码代理（`pi-coding-agent`）**
   - 支持 **Interactive TUI**（交互终端）、**Print / JSON**（脚本与流水线批处理）、**RPC**（供外部宿主通过标准流控制）以及 **TypeScript SDK** 嵌入式集成。
   - 内置文件读取（`read`）、差异编辑（`edit`）、写入（`write`）、搜索（`grep`/`find`/`ls`）与命令执行（`bash`/`powershell`）等核心编码工具。
2. **统一多模型接入（`pi-ai`）**
   - 一套流式接口覆盖 Anthropic、OpenAI、Google GenAI/Vertex、AWS Bedrock、Mistral、本地 `llama.cpp` 等多家服务商，支持模型目录离线内置 + 远端增量更新、API Key 与 OAuth 凭据管理。
3. **树状持久化会话与自动恢复**
   - 会话以只追加的树状 `.pi` JSONL 存储，支持任意节点分叉（`/fork`）、历史树导航、HTML 导出，以及针对瞬时错误的自动退避重试与上下文溢出自动压缩。
4. **多层次可扩展体系**
   - 支持 **Extensions**（钩子、自定义工具、斜杠命令）、**Skills**（按需展开的领域技能）、**Prompt Templates**（提示词模板）与 **Themes**（主题），并可打包为 Pi Package 通过 npm 或 git 分发。
   - 内置可替换的 `mcp`（外部 MCP Server）、`codemode`（QuickJS WASM 沙箱执行）与 `tool-search` 扩展。
5. **常驻多端持久应用底座（`chord` + `pi-durable` + `p2`/`p4`）**
   - 在 CLI 之外，提供跨进程对象契约、插件滚动热重载、一会话一 Worker 隔离进程以及带检查点的可恢复任务图，支撑 Web、桌面与远程执行环境（`pi-env` SSH Rust 守护进程）。

### 设计特点
- **分层解耦、按需组合**：底层 `pi-ai`、`pi-agent-core`、`pi-tui`、`pi-schema`、`pi-telemetry`、`pi-mcp`、`pi-codemode` 均可独立发布与复用，且主入口尽量保持无副作用与懒加载以缩短启动时间。
- **非破坏性数据模型**：会话历史永不原地修改，分支切换、溢出清理（`context_edit`）与摘要压缩（`compaction`）均以追加条目实现，再在推理前投影为模型上下文。
- **可替换而非硬编码**：核心扩展默认标记为 `replaceable`，扩展钩子贯穿输入、启动前、工具调用前后与结算边界，且嵌套工具调用与普通调用走同一套守卫管线。
- **明确的安全与隔离边界**：默认不内置细粒度权限弹窗，而是以 `ProjectTrustStore` 阻断未信任仓库的项目级扩展与包安装，并在需要强隔离时配合容器/微虚拟机（如 Docker、Gondolin）或 QuickJS WASM 沙箱运行。
- **高性能终端体验**：`pi-tui` 采用行级差分渲染 + DEC 2026 同步输出 + 分块写入，避免流式高频输出闪烁，并同时支持主屏滚动历史与全屏 Alt Screen。

---

## 源码阅读总路线

建议按“先搞懂最小可运行内核，再看 CLI 装配、会话编排、数据与扩展层、边界与终端，最后看多进程持久架构”的顺序分 6 个阶段精读源码：

```text
Stage 1: 最小内核       packages/ai (流式适配/错误分类) + packages/agent (双层循环)
Stage 2: CLI 装配       packages/coding-agent/src/main.ts + services + runtime + sdk
Stage 3: 会话编排       agent-session.ts (输入/重试/溢出恢复/结算)
Stage 4: 存储与扩展     session-manager.ts (树与投影) + compaction + extensions + tools
Stage 5: 边界与终端     codemode + mcp + env + tui (差分渲染)
Stage 6: 持久应用路径   chord + durable + apps/p2 & apps/p4
```

- **全局地图辅助图**：[在线交互版（GitHub Pages）](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-architecture.html)

![Pi Monorepo 总体架构](diagrams/svg/pi-architecture.svg)

---

## Stage 1：最小内核（`pi-ai` 与 `pi-agent-core`）

先不碰 CLI 与 UI，把“模型怎么被调用”以及“智能体循环怎么跑起来”彻底读透。这两层代码体量小、边界干净，是整个仓库的基石。

### 1.1 `pi-ai`：统一模型层、懒加载与错误分类
- **必读源码与关键符号**（按阅读顺序）：
  1. `packages/ai/src/index.ts` — 观察主入口为何保持 side-effect free，以及 provider/api 如何拆分子路径。
  2. `packages/ai/src/utils/event-stream.ts` — `EventStream`、`AssistantMessageEventStream`：统一的异步可迭代事件流与 `result()` 终态聚合。
  3. `packages/ai/src/api/lazy.ts` — `lazyStream`、`forwardStream`：为何能同步返回流对象而在后台完成异步模块加载与鉴权，以及初始化失败如何转为 `stopReason: "error"`。
  4. `packages/ai/src/models-store.ts` — `ModelsStore`、`ModelsStoreEntry`：ETag / Last-Modified 增量目录缓存协议。
  5. `packages/ai/src/utils/retry.ts` — `NON_RETRYABLE_PROVIDER_LIMIT_ERROR_PATTERN` vs `RETRYABLE_PROVIDER_ERROR_PATTERN`：同为 HTTP 429 时如何区分瞬时限流与硬性配额/月限/账单错误。
  6. `packages/ai/src/utils/overflow.ts` — `OVERFLOW_PATTERNS`、`NON_OVERFLOW_PATTERNS`：如何同时覆盖显式报错、静默超窗（`usage.input > contextWindow`）与零输出 `length` 截断，并避免把 Bedrock `ThrottlingException` 误判为溢出。
- **带着问题读代码**：
  - `lazyStream` 在 `setup()` 抛错或 `AbortSignal` 触发时，调用方通过 `for await` 和 `await stream.result()` 分别会看到什么？
  - 为什么 `NON_OVERFLOW_PATTERNS` 必须先于 `OVERFLOW_PATTERNS` 过滤？
- **辅助配图**：[pi-ai 统一模型层与流式适配（在线交互版）](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-ai-layer-dataflow.html)

![pi-ai 统一模型层与流式适配](diagrams/svg/pi-ai-layer-dataflow.svg)

### 1.2 `pi-agent-core`：双层循环与工具执行管线
- **必读源码与关键符号**（按阅读顺序）：
  1. `packages/agent/src/agent.ts` — `Agent` 状态机、`createMutableAgentState`、`defaultConvertToLlm`。
  2. `packages/agent/src/agent-loop.ts` — 逐行精读以下核心函数：
     - `runAgentLoop` / `runAgentLoopContinue`：新提示与续跑入口（为何续跑禁止以 `assistant` 消息结尾）。
     - `runLoop`：**核心双层循环**——内层消费 `hasMoreToolCalls || pendingMessages.length > 0`（工具结果 + Steering），外层消费 `getFollowUpMessages` 与 `finishTurn` 的 `explicitContinuation`。
     - `declareToolChanges`：如何通过计算 `context.tools` 与历史系统消息声明的差值，自动插入 `toolsAdded` / `toolsRemoved` 保证回放一致。
     - `streamAssistantResponse`：`transformContext` -> `convertToLlm` -> `normalizeContext` -> `streamFunction` 的消息边界转换。
     - `failToolCallsFromTruncatedMessage`：当 `stopReason === "length"` 时为何必须拒绝执行全部 `toolCall` 并生成 `isError: true`。
     - `executeToolCalls` / `executeToolCallsSequential` / `executeToolCallsParallel` / `prepareToolCall` / `runToolCall`：串并行切换条件、参数校验、`beforeToolCall` 拦截与 `terminate` 批量终止语义。
- **带着问题读代码**：
  - `prepareNextTurn` 执行期间（例如触发了耗时压缩）如果用户又输入了 Steering 消息，`runLoop` 如何既不漏掉它又不让 one-at-a-time 模式在同回合塞进两条消息？
  - 为什么 `runToolCall` 被单独导出，且保证永远不因为工具执行失败而 reject？
- **辅助配图**：[Pi Agent 核心执行流程（在线交互版）](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-agent-workflow.html)

![Pi Agent 核心执行流程](diagrams/svg/pi-agent-workflow.svg)

---

## Stage 2：CLI 启动与可重建装配（`pi-coding-agent` 入口层）

理解 CLI 如何把各种模式、项目信任、配置、模型与扩展组装成可随时销毁重建的 `AgentSessionRuntime`。

- **必读源码与关键符号**（按阅读顺序）：
  1. `packages/coding-agent/src/main.ts`：
     - `main()` 前半段：`applyAgentDirArg`、`takeProgramResumeToken`、内置扩展拼接、一次性子命令短路（auth/package/config/mcp/export）。
     - `resolveAppMode` + `takeOverStdout`：模式判定与非交互模式标准输出保护。
     - `createSessionManager`：先确定目标会话与 `sessionManager.getCwd()`，以及 `MissingSessionCwdError` 处理。
     - `createRuntime` 闭包（重点精读）：如何组合信任判定、服务创建、模型优先级解析（`buildSessionOptions`）与 `createAgentSessionFromServices`。
     - `main()` 后半段：诊断去重、管道 `stdin` 读取、`InteractiveMode` / `runPrintMode` / `runRpcMode` 分发。
  2. `packages/coding-agent/src/core/project-trust.ts` — `resolveProjectTrusted`：项目信任判定顺序（CLI override -> 无受限资源 -> 扩展 `project_trust` 事件 -> `ProjectTrustStore` -> 默认策略 -> 交互确认）。
  3. `packages/coding-agent/src/core/agent-session-services.ts` — `createAgentSessionServices`、`applyExtensionFlagValues`：cwd 绑定服务的统一构建与扩展自定义 CLI 参数注入。
  4. `packages/coding-agent/src/core/agent-session-runtime.ts` — `AgentSessionRuntime`、`teardownCurrent`、`switchSession`、`takeUnreportedDiagnostics`：切换会话时为何必须先 `abort()` 再 `session_shutdown` 再 `beforeSessionInvalidate` 最后 `dispose()`。
  5. `packages/coding-agent/src/core/sdk.ts` — `createAgentSession`：SDK 嵌入式入口、默认 `setDefaultStreamFn(streamSimple)` 以及初始模型回退逻辑。
- **带着问题读代码**：
  - 为什么不能在 `createSessionManager` 之前创建 `SettingsManager`、`ModelRuntime` 和 `ResourceLoader`？
  - 交互模式下 `/reload`、`/resume` 重新运行 `createRuntime` 时，为何所有错误都收集为 `diagnostics` 返回而不是直接 `console.error`？
- **辅助配图**：[Pi CLI 启动与装配全流程（在线交互版）](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-cli-assembly.html)

![Pi CLI 启动与装配全流程](diagrams/svg/pi-cli-assembly.svg)

---

## Stage 3：`AgentSession` 编排与自动恢复机制

`AgentSession` 是 `coding-agent` 最核心也最复杂的文件，建议按“输入 -> 启动 -> 事件落盘 -> 恢复与结算”四块拆解精读。

- **必读源码与关键符号**（均位于 `packages/coding-agent/src/core/agent-session.ts`）：

  1. **输入与并发防重入**：`prompt()`、`_preparePrompt()`、`_tryExecuteExtensionCommand()`、`_validateModelAndAuth()`、`_queuePrompt()`。
  2. **运行前准备**：`_prepareRun()`、`_normalizePromptImages()`（为何在 `before_agent_start` 之后才按模型尺寸缩图）。
  3. **事件总线与持久化**：`_handleAgentEvent()`（`message_start` 同步消队与队列图片归一化 -> 扩展事件 -> UI 广播 -> `message_end` 写 JSONL -> `turn_end` 刷入自定义消息）。
  4. **后置恢复循环**：`_handlePostAgentRun()`、`_omitRecoveryAttempt()`、`_checkCompaction()`、`_runAutoCompaction()`、`_runBeforeSettleBoundary()`。
- **带着问题读代码**：
  - 为什么 `prompt()` 里在 `await _preparePrompt` 和 `await _validateModelAndAuth` 之后要再次检查 `this.isStreaming`？`_promptPreflightCount` 保护了什么竞态？
  - `_omitRecoveryAttempt` 如何把失败的 `assistant` 消息和它已经落盘的 `toolResult` 成对剔除？如果漏剔除一个 `toolResult` 会发生什么？
  - `_checkCompaction` 的三种触发分支（溢出重试 / 溢出不重试 / 阈值不重试）各自如何判断，又如何防止刚压缩完就被旧消息的 `usage` 再次误触发？
- **辅助配图**：[Pi Coding Agent（AgentSession）详细执行流程（在线交互版）](https://swim-wang.github.io/pi-deep-learn/diagrams/coding-agent-detail.html)

![Pi Coding Agent（AgentSession）详细执行流程](diagrams/svg/coding-agent-detail.svg)

---

## Stage 4：树状会话存储、压缩与扩展工具体系

### 4.1 会话树、非破坏性编辑与消息投影
- **必读源码与关键符号**：
  1. `packages/coding-agent/src/core/session-manager.ts`：
     - `buildSessionPath`、`getSessionContextSettings`
     - `buildContextEntries`（最新 `compaction` + `firstKeptEntryId` 保留区 + 压缩后新条目）
     - `projectContextEntry`、`buildSessionProjection`（`context_edit` 聚合与去重旧 `compaction`）
     - `appendCompaction`、`appendContextEdit`、`branch`
  2. `packages/coding-agent/src/core/messages.ts` — `convertToLlm`、`bashExecutionToText`（`!!` 的 `excludeFromContext` 过滤逻辑）。
  3. `packages/coding-agent/src/core/compaction/compaction.ts` — `shouldCompact`、`prepareCompaction`、`compact`。
- **带着问题读代码**：
  - 为什么 `buildContextEntries` 在保留区（`firstKeptEntryId` 到 `compactionIdx` 之间）要过滤掉旧的 `system` 消息？
  - 如果对同一条历史消息追加了多次 `context_edit`，`buildSessionProjection` 如何确定最终生效的是哪一次？
- **辅助配图**：[Pi 会话树、上下文投影与压缩数据流（在线交互版）](https://swim-wang.github.io/pi-deep-learn/diagrams/session-projection-dataflow.html)

![Pi 会话树、上下文投影与压缩数据流](diagrams/svg/session-projection-dataflow.svg)

### 4.2 扩展运行时、钩子与并发文件锁
- **必读源码与关键符号**：
  1. `packages/coding-agent/src/extensions/index.ts` — `builtInExtensions`（`replaceable: true` 的内置扩展声明）。
  2. `packages/coding-agent/src/core/resource-loader.ts` — `DefaultResourceLoader`（扩展、Skills、Prompt 模板、主题发现与宿主包依赖告警）。
  3. `packages/coding-agent/src/core/extensions/runner.ts` — `ExtensionRunner`、`emitInput`、`emitBeforeAgentStart`、`emitToolCall`、`emitToolResult`、`emitBoundary`。
  4. `packages/coding-agent/src/core/extensions/wrapper.ts` — `wrapRegisteredTools`。
  5. `packages/coding-agent/src/core/agent-session.ts` — `_beforeToolCall`、`_afterToolCall`、`_executeNestedToolCall`（嵌套调用如何携带 `parentToolCallId` 重入 `runToolCall`）。
  6. `packages/coding-agent/src/core/tools/file-mutation-queue.ts` — `withFileMutationQueue`（基于 `realpath` 的同文件串行、跨文件并行锁）。
- **带着问题读代码**：
  - 当多个扩展都监听了 `tool_call` 或 `tool_result` 时，`ExtensionRunner` 如何合并返回值以及处理某个扩展抛出的异常？
  - `withFileMutationQueue` 里为什么需要一个全局的 `registrationQueue` 来串行化“查 `realpath` 并入队”这一步？
- **辅助配图**：[Pi Coding Agent 扩展钩子与工具执行链路（在线交互版）](https://swim-wang.github.io/pi-deep-learn/diagrams/extension-tool-hooks.html)

![Pi Coding Agent 扩展钩子与工具执行链路](diagrams/svg/extension-tool-hooks.svg)

---

## Stage 5：沙箱隔离、外部协议与高性能终端渲染

这一阶段各包相互独立，可按兴趣挑选精读。

### 5.1 沙箱与外部执行边界
- **必读源码与关键符号**：
  1. `packages/codemode/src/runtime/host.ts` & `worker.ts` & `execution.ts` — `CodemodeSandbox`、`workerLauncher`：`SharedArrayBuffer` 中断位 + `worker.terminate()` 的双重终止机制，以及宿主工具桥接协议。
  2. `packages/mcp/src/client.ts` & `transports/stdio.ts` & `transports/streamable-http.ts` — `McpClient`：有状态 `initialize` 与无状态 `server/discover` 回退、`MAX_INPUT_ROUNDS` 限制与多传输封装。
  3. `packages/env/src/ssh.ts` & `remote-env.ts` — `SshTarget`、`HostKeyUnknownError`、`HostKeyChangedError`、`RemoteExecutionEnv`：SSH 参数防注入校验、主机指纹强校验、分块并发 `pread`/写文件实现。
- **辅助配图**：[Pi 沙箱与外部执行边界架构（在线交互版）](https://swim-wang.github.io/pi-deep-learn/diagrams/sandbox-external-boundaries.html)

![Pi 沙箱与外部执行边界架构](diagrams/svg/sandbox-external-boundaries.svg)

### 5.2 `pi-tui` 差分渲染引擎
- **必读源码与关键符号**：
  1. `packages/tui/src/tui.ts` — `Component` 接口、`dispatchMouseEvent`、`retargetMouseEvent`（容器转发鼠标事件时为何保留父容器的 `focusTarget`）。
  2. `packages/tui/src/tui-main-screen.ts` — `BoundedTerminalWriter`（1 MiB 分块与 UTF-16 代理对边界保护）、`prepareFrame`、`firstChanged..lastChanged` 行级差分、Kitty 跨行图像区间扩展与 `prevViewportTop` 回退条件。
  3. `packages/tui/src/tui-alt-screen.ts` — 全屏模式下的 `ScrollView`、搜索索引、鼠标选区与离屏 Kitty 图像缓存配额。
- **辅助配图**：[pi-tui 差分渲染与交互事件数据流（在线交互版）](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-tui-diff-dataflow.html)

![pi-tui 差分渲染与交互事件数据流](diagrams/svg/pi-tui-diff-dataflow.svg)

---

## Stage 6：多进程持久应用路径（`chord` + `pi-durable` + `p2`/`p4`）

当你熟悉单进程 CLI 后，再来看仓库的另一条主线，最容易体会两者在架构取舍上的根本差异。

- **必读源码与文档**：
  1. `apps/p4/README.md` — 先读清 p4 的目录布局、POSIX socket 权限边界、Supervisor 与“一会话一 Worker”隔离模型。
  2. `packages/chord/src/index.ts` 及 `packages/chord/docs/design.md` — 理解 Contract、Document、Store、Link、Plugin 热重载与多端 Surface。
  3. `packages/durable/src/index.ts` & `harness/harness.ts` — `Harness`、`AgentDoc`、`InboxDoc`、`LiveDoc`、`GenerationTask`、`ToolTask`、`CompactionTask`。
  4. `packages/durable/src/harness/scheduler.ts` — `TaskScheduler` 与 `#step`：任务状态机如何结合持久化检查点实现崩溃恢复与重试。
- **带着问题读代码**：
  - 对比 `coding-agent` 的 `AgentSession` 与 `durable` 的 `Harness`：两者分别把“正在运行的状态”放在哪里？进程突然被 `kill -9` 后各自会发生什么？
  - `Chord` 的 `SessionAccess` 与 `p4` 的 `server.sock` 各自守卫的是哪一层信任边界？
- **辅助配图**：[Chord 与 pi-durable 持久运行时架构（在线交互版）](https://swim-wang.github.io/pi-deep-learn/diagrams/chord-durable-architecture.html)

![Chord 与 pi-durable 持久运行时架构](diagrams/svg/chord-durable-architecture.svg)

---

## 全部辅助图示索引（用于快速回顾与对外讲解）

> 静态 SVG 可直接在 GitHub 与本地 Markdown 预览查看；点击“交互版”可通过 GitHub Pages 打开支持缩放、焦点高亮与卡片详情的完整交互视图。

| 主题 | 静态 SVG | 在线交互版（GitHub Pages） | 对应阶段 |
|---|---|---|---|
| Pi Monorepo 总体架构 | [pi-architecture.svg](diagrams/svg/pi-architecture.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-architecture.html) | 全局地图 |
| `pi-ai` 统一模型层与流式适配 | [pi-ai-layer-dataflow.svg](diagrams/svg/pi-ai-layer-dataflow.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-ai-layer-dataflow.html) | Stage 1.1 |
| `pi-agent-core` 核心执行流程 | [pi-agent-workflow.svg](diagrams/svg/pi-agent-workflow.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-agent-workflow.html) | Stage 1.2 |
| Pi CLI 启动与装配全流程 | [pi-cli-assembly.svg](diagrams/svg/pi-cli-assembly.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-cli-assembly.html) | Stage 2 |
| `AgentSession` 详细执行流程 | [coding-agent-detail.svg](diagrams/svg/coding-agent-detail.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/coding-agent-detail.html) | Stage 3 |
| 会话树、上下文投影与压缩数据流 | [session-projection-dataflow.svg](diagrams/svg/session-projection-dataflow.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/session-projection-dataflow.html) | Stage 4.1 |
| 扩展钩子与工具执行链路 | [extension-tool-hooks.svg](diagrams/svg/extension-tool-hooks.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/extension-tool-hooks.html) | Stage 4.2 |
| 沙箱与外部执行边界架构 | [sandbox-external-boundaries.svg](diagrams/svg/sandbox-external-boundaries.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/sandbox-external-boundaries.html) | Stage 5.1 |
| `pi-tui` 差分渲染与交互事件流 | [pi-tui-diff-dataflow.svg](diagrams/svg/pi-tui-diff-dataflow.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/pi-tui-diff-dataflow.html) | Stage 5.2 |
| Chord 与 `pi-durable` 持久运行时 | [chord-durable-architecture.svg](diagrams/svg/chord-durable-architecture.svg) | [打开交互图](https://swim-wang.github.io/pi-deep-learn/diagrams/chord-durable-architecture.html) | Stage 6 |
