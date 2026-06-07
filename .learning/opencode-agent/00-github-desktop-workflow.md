# GitHub Desktop 工作流

## Remote 分工

当前推荐结构：

```text
upstream  官方仓库  https://github.com/anomalyco/opencode.git
origin    你的 fork https://github.com/z47151254/opencode.git
```

分支分工：

```text
dev                  跟官方 upstream/dev 同步，不放个人笔记
learn/agent-notes    个人学习文档分支，只维护 .learning/opencode-agent/
```

## 平时怎么更新官方代码

在 GitHub Desktop 里：

1. 切到 `dev`
2. Fetch/Pull 官方更新
3. 切到 `learn/agent-notes`
4. 菜单 `Branch -> Merge into current branch...`
5. 选择 `dev`

这样等价于把官方最新代码合到你的学习分支里。因为学习文档在独立目录，通常不会和官方代码冲突。

## 为什么不用 main

这个仓库的默认分支是 `dev`。本地 `dev` 应该跟踪 `upstream/dev`，不要用不存在或过期的 `main` 做比较。

## 如果以后想给官方提 PR

不要从 `learn/agent-notes` 提官方 PR。为具体改动单独从最新 `dev` 新建分支，例如：

```text
fix/session-runner-something
docs/some-official-doc
```

个人学习笔记留在 `learn/agent-notes`。

