# Agent 系统地图

OpenCode 不是简单的 "LLM + prompt"。它更像一个事件驱动的 coding agent runtime：

```text
输入层       CLI / TUI / HTTP / SDK
会话层       SessionV2, SessionInput, SessionExecution
执行层       SessionRunner
模型层       @opencode-ai/llm, SessionRunnerModel
工具层       ToolRegistry, BuiltInTools, Permission
持久化层     EventV2, SessionProjector, SessionStore, SQLite
展示层       TUI / App / message replay
```

## 先读哪些文件

入口和产品层：

- `packages/opencode/src/index.ts`
- `packages/opencode/src/cli/cmd/run.ts`
- `packages/opencode/src/server/routes/instance/httpapi/groups/session.ts`
- `packages/opencode/src/server/routes/instance/httpapi/handlers/session.ts`

V2 core：

- `packages/core/src/session.ts`
- `packages/core/src/session/input.ts`
- `packages/core/src/session/execution/local.ts`
- `packages/core/src/session/runner/llm.ts`
- `packages/core/src/session/runner/to-llm-message.ts`
- `packages/core/src/session/runner/publish-llm-event.ts`

工具系统：

- `packages/core/src/tool/tool.ts`
- `packages/core/src/tool/registry.ts`
- `packages/core/src/tool/builtins.ts`
- `packages/core/src/tool/read.ts`
- `packages/core/src/tool/bash.ts`

事件和投影：

- `packages/core/src/session/event.ts`
- `packages/core/src/session/projector.ts`
- `packages/core/src/session/store.ts`
- `packages/core/src/session/sql.ts`

设计说明：

- `specs/v2/session.md`

## 核心概念

### Session

一次对话或者任务的 durable 身份。Session 不是只存在内存里，它有数据库行、事件、消息投影和可回放状态。

### Prompt Admission

用户输入不会立刻变成模型可见消息。V2 先把输入写入 `session_input`，称为 admission。Runner 到安全边界时再 promote 成真正的 user message。

### Delivery: steer 和 queue

`steer` 表示影响当前活动，通常会在下一个安全 provider-turn 边界合入。

`queue` 表示排队成为未来活动，一个一个打开。

### Provider Turn

一次 `llm.stream(request)` 就是一个 provider turn。模型可能输出文本、reasoning、tool-call、usage、provider error 等事件。

### Tool Settlement

模型发出 tool-call 后，本地 registry 找到工具，校验输入，检查权限，执行副作用，验证输出，然后把 tool result 写回事件流。

### Projection

事件是事实来源。Projector 把事件投影成更容易读取的 session/message 表，供 UI 和后续 runner history 使用。

## 最小学习路径

先不要陷入 UI。按这个路径读：

```text
SessionV2.prompt
-> SessionInput.admit
-> SessionExecution.wake
-> SessionRunner.run
-> runTurnAttempt
-> LLM.request
-> llm.stream
-> publish event
-> toolMaterialization.settle
-> reload history and continue
```

