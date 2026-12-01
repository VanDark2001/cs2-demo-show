# CS2 Demo Show｜新 Codex 项目交接入口

更新时间：2026-11-29（Asia/Hong_Kong）

新 Codex 会话按以下顺序阅读：

1. 根目录 `AGENTS.md`：当前项目规则，优先级最高。
2. 本文件：交接文件导航与阅读顺序。
3. `CURRENT.md`：当前架构、状态、改动边界、运行方式和已知问题。
4. `VALIDATION_MATRIX.md`：验证命令、已通过检查和未验证边界。
5. `NEW_PROJECT_PROMPT.md`：可直接复制到新 Codex 项目的启动提示。
6. 页面工作再读取 `docs/design/spec.md`、`domain.md`、`craft.md`、`design.md`、`components.md` 与对应 `docs/design/templates/*.md`。

## 文档分层

- `CODEX_*`：当前事实源，优先于旧交接。
- `archive/NEW_CHAT_HANDOFF_*.md`、`archive/NEW_CHAT_PROMPT_*.md`：按日期保存的历史记录，用于追溯上下文，不自动覆盖当前事实。
- `PROJECT_MAP.md`、`STATISTICS_RULES.md`、`GO_PARSER_MIGRATION.md`、`PORTABLE_*.md`：专项设计、统计口径、迁移和发布说明。
- `docs/design/`：页面设计声明，修改 Vue 页面前必须读取。

## 不应带入新项目的内容

不要复制 `.env`、数据库、Demo、头像、日志、`node_modules`、`.venv312`、`target`、`dist`、临时缓存和用户录制媒体。需要运行样本时另行准备，并明确标记为测试数据。

## 当前工作目录

`C:\Users\10903\Desktop\release`

用户明确不再同步 F 盘。便携端刷新前必须关闭对应程序、CS2、解析任务和录制任务。
