# SessionRunner LLM 导读

目标文件：

```text
packages/core/src/session/runner/llm.ts
```

这个文件是 V2 agent loop 的核心。读的时候不要先看 Effect 语法细节，先抓业务流程。

## 文件顶部的 TODO 清单

文件开头的注释把 runner 拆成五块：

1. Session ownership and controls
2. Runtime context assembly
3. One provider turn
4. Tool settlement and continuation
5. Post-run maintenance

这就是学习 agent runtime 的路线图。尤其注意它强调：

```text
Use llm.stream(request) for each provider turn.
Keep tool execution and continuation here.
```

意思是：runner 是模型调用、工具调用、继续下一轮的编排中心。

## run 的外层循环

`run(input)` 做的是整个 session drain：

```text
检查有没有 pending steer/queue
-> failInterruptedTools
-> while openActivity
-> for step < MAX_STEPS
-> runTurn
-> 如果工具调用需要继续，就下一轮
-> 如果还有 queued input，就开启下一个 activity
```

要点：

- `MAX_STEPS = 25` 防止无限工具循环。
- 一个 drain 内可以跑多个 provider turn。
- 不同 Session 可以并发，但同一个 Session 由 coordinator 串行。

## runTurnAttempt 的主流程

`runTurnAttempt` 是最重要的函数，可以按下面顺序读：

```text
1. 读取 session
2. 校验 location
3. 选择 agent
4. 初始化或准备 system context epoch
5. promote pending input
6. 解析当前 model
7. 读取 runner history
8. materialize tools
9. 构造 LLM.request
10. 自动 compaction 检查
11. 创建 publisher
12. 调用 llm.stream(request)
13. 发布模型事件
14. 遇到本地 tool-call 就启动 tool settlement
15. 等 provider stream 结束
16. 等所有 tool fibers settle
17. 判断是否 needsContinuation
```

## request 是怎么组出来的

重点看这些输入：

```text
model       SessionRunnerModel.resolve(session)
system      agent.info?.system + system.baseline
messages    toLLMMessages(context, model)
tools       toolMaterialization.definitions
```

也就是说模型看到的上下文来自四块：

1. 选中的模型
2. agent system prompt
3. durable system context baseline
4. session history
5. 当前可用工具定义

## 为什么要 reload history

工具调用完成后，tool result 会通过事件投影写进 session history。下一轮 provider turn 不是拿内存里的临时数组继续，而是重新从 durable projected history 读取。

这是 coding agent 很重要的设计：状态以事件和数据库为准，内存只是当前执行过程。

## 工具调用怎么继续

模型输出 `tool-call` 时：

```text
publish tool-call event
-> 找到 assistantMessageID
-> toolMaterialization.settle(...)
-> publish tool-result event
-> needsContinuation = true
```

provider turn 结束后，如果没有 provider error，并且 `needsContinuation` 为 true，runner 会再发起下一次 provider turn，让模型看到工具结果后继续回答。

## 中断和失败

重点看这些处理：

- provider error
- context overflow
- interrupted tools
- question rejected
- unsettled tools
- step limit exceeded

这些不是细节，而是 agent runtime 必须处理的生产问题。

## 读代码时的检查问题

读完这个文件后，应该能回答：

1. 用户输入什么时候变成模型可见消息？
2. 一次 provider turn 的 request 包含哪些东西？
3. tool-call 是什么时候持久化的？
4. 工具执行失败会怎么反馈给模型？
5. 为什么工具结果后要再发一次 provider turn？
6. 中断时 pending/running 工具怎么处理？
7. 为什么同一个 Session 需要 coordinator？

