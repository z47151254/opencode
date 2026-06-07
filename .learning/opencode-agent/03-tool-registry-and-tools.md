# Tool Registry 和工具系统导读

工具系统建议按这个顺序读：

```text
packages/core/src/tool/tool.ts
-> packages/core/src/tool/registry.ts
-> packages/core/src/tool/builtins.ts
-> packages/core/src/tool/read.ts
-> packages/core/src/tool/bash.ts
```

## Tool.make 的形状

一个工具大概由这些部分组成：

```text
description    给模型看的工具说明
input          Effect Schema，校验模型传入参数
output         Effect Schema，校验工具返回值
execute        真正执行工具
toModelOutput  把结构化输出转换成模型可读内容
```

重点是输入输出都走 schema。模型传错参数，或者工具返回不符合 schema，都不会直接混进会话，而是变成可控的 tool failure。

## ToolRegistry.materialize

`materialize` 做两件事：

1. 根据当前注册表和权限，生成要暴露给模型的 `definitions`
2. 返回一个 `settle(input)`，用来执行这次 materialized catalog 里的工具

这很重要：模型看到的是某个时刻的工具快照。工具执行时还会检查是否 stale，避免模型调用过期工具定义。

## ToolRegistry.settle

一次 tool-call 的结算过程：

```text
找到工具
-> 校验 input
-> 执行工具
-> 捕获 ToolFailure
-> 校验 output
-> 绑定/截断 tool output
-> 转成 ToolResult
```

返回结果分两种：

```text
success: 给模型一个正常 tool result
error:   给模型一个错误 tool result，而不是让整个 runner 随便崩掉
```

## read 工具

`read` 是最适合入门的工具，因为它比较纯：

```text
解析 path
-> 权限检查 read
-> 如果是目录，分页列目录
-> 如果是文件，读文本或图片
-> 二进制非图片报错
```

重点看它怎么处理：

- path resolve
- permission.assert
- directory page
- text page
- image normalization
- failure message

## bash 工具

`bash` 是副作用工具，适合理解安全边界：

```text
解析 workdir
-> external_directory 权限
-> bash 权限
-> 选择 shell
-> 运行 host shell
-> 限制 timeout 和 capture bytes
-> 返回 compact output
```

关键点：

- 它不是 sandbox。注释明确说它用 host user's filesystem, process, and network authority。
- 权限是审批和策略边界，不等于系统级隔离。
- 外部路径扫描只是 advisory warning，不是强制 sandbox。

## 怎么做第一个练习工具

建议做一个只读 toy tool，例如：

```text
project_info
```

它可以返回：

```text
current location directory
project id
selected agent
timestamp
```

练习目标不是功能，而是跑通：

```text
Tool.make
-> Tools.Service.register
-> ToolRegistry.materialize
-> model tool definition
-> tool call
-> settle
-> tool result
```

先不要做写文件或执行命令类工具。先读通 read，再读 bash。

