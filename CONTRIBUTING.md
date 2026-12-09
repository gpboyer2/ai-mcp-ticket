# 贡献指南

欢迎以插件 / 示例 / 文档的形式贡献。

## 允许

- 在 `plugins/`、`examples/`、`docs/` 下新增内容

## 不允许（PR Guard 会拦）

- 改 `.github/`、发布脚本、核心代码、依赖
- 改版本号（由发布流程维护）
- 删除文件（确需删除，由维护者加 label `allow-deletions`）
- PR 标题不符合 Conventional Commits

## PR 标题

`feat|fix|refactor|docs|chore|test|perf|build|ci|style(scope): 摘要`

> 合并只允许 Squash，PR 标题会成为最终 commit 消息。
