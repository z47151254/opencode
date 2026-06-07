# OpenCode Agent 学习笔记

这个目录是个人学习材料，不属于官方源码改动。建议只在 `learn/agent-notes` 分支维护它，让 `dev` 分支继续跟官方 `upstream/dev` 保持同步。

## 推荐阅读顺序

1. `00-github-desktop-workflow.md`
   - 先搞清楚 fork、`origin`、`upstream` 和学习分支怎么配合。
2. `01-agent-system-map.md`
   - 建立整体地图：入口、Session、Runner、LLM、Tool、Event、Projection。
3. `02-session-runner-llm.md`
   - 重点读 `packages/core/src/session/runner/llm.ts`，这是 V2 agent loop 的核心。
4. `03-tool-registry-and-tools.md`
   - 理解工具是怎么注册、暴露给模型、执行、写回结果的。

## 学习目标

不要一开始追求读完整个 monorepo。先把下面这条链路读通：

```text
用户输入
-> durable prompt admission
-> SessionExecution.wake/resume
-> SessionRunner.run
-> llm.stream(request)
-> tool-call
-> ToolRegistry.settle
-> SessionEvent
-> SessionProjector
-> SessionStore/UI replay
```

这条链路读通以后，再去看 CLI/TUI、插件、权限、MCP、compaction、system context。

## 目录边界

这个目录只放学习文档，不要放实验代码。实验代码建议单独开分支，或者先做小 patch，再决定是否保留。

