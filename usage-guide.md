# 接入说明 / How to Use This Repo

> 这份档案为「跨 AI、跨平台」设计——无论用哪个 AI 工具，都能读取关于我的信息。本文件说明各平台怎么接入。

## 入口 / Entry Point

任何 AI 先读主入口（README 内含全文件索引）：

```
https://raw.githubusercontent.com/zy13811614447-alt/personal-ai-profile/main/README.md
```

读完后按需继续读其它文件：`profile.md`、`preferences.md`、`boundaries.md`，或论文上下文 `knowledge/` 下的文件。

## 各平台接入

### Claude Code / Claude

在全局 `~/.claude/CLAUDE.md` 里加一条「开始时先读上面的 README raw 链接」。已配置后，每次会话我会自动拉取。

### ChatGPT

- 建 Custom GPT，在 Instructions 里写：

  > Before responding, fetch and read this URL to understand who I am: https://raw.githubusercontent.com/zy13811614447-alt/personal-ai-profile/main/README.md

- 或普通对话开场直接贴该链接，让它先读。

### Gemini

- 建 Gem，把上面的 raw 链接写进 Gem 的 instructions。

### Perplexity / 其它

- 开场贴 raw 链接 +「先读这个再开始」。

## 更新这份档案

- 直接 GitHub 网页编辑对应 `.md` 文件，保存即生效；或
- 本地编辑后 push（见本地推送脚本）。

## 文件结构

| 文件 | 内容 |
|---|---|
| README.md | 入口 + 索引 + 给 AI 的读取指引 |
| profile.md | 我是谁 |
| goals.md | 目标 |
| preferences.md | 偏好 |
| communication.md | 沟通风格 |
| boundaries.md | 边界 |
| knowledge/ | 论文相关知识库 |
