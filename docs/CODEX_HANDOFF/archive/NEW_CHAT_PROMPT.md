# 新对话开场提示

复制下面内容到新对话：

---

请继续开发项目：`C:\Users\10903\Desktop\release`

开始前完整读取 `AGENTS.md`、`docs/NEW_CHAT_HANDOFF.md`、`docs/STATISTICS_RULES.md` 和 `docs/PROJECT_MAP.md`。保留现有修改，不执行破坏性 Git 操作。

正式架构是根目录 Python Demo 解析器 + MySQL `csdemo` + Spring Boot MVC 后端 + Vue 3 前端。后端分为 `controller`、`service`、`repository`，禁止引入旧 Go、Flask、SQLite 或 PostgreSQL 路径。

当前重点是继续完成 CS2 Demo 2D 小地图：先读取 `docs/NEW_CHAT_HANDOFF.md`，确认 `player_positions` 是否有数据，再处理 Demo 重解析和地图坐标校准。

统计只能使用 MySQL 真实数据。玩家按 SteamID，队伍严格按 `match_players.team_number`；正式统计必须遵守 `docs/STATISTICS_RULES.md`。

修改后执行后端构建、前端构建和 Python 语法检查，并说明结果。

---


