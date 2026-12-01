# 新对话启动提示（2026-10-09，SQLite 版）

继续维护 `C:\Users\10903\Desktop\release` 的 CS2 Demo Show。

先读 `AGENTS.md`、`docs/STATISTICS_RULES.md`、`docs/NEW_CHAT_HANDOFF_CURRENT.md`、`docs/NEW_CHAT_FILES_CURRENT.md`。修改页面前读设计声明和对应模板。

用户最新决定：**改用 SQLite**。该决定替代旧交接的 MySQL 唯一数据源要求。统计口径、SteamID、`match_players.team_number` 和 POV 规则保持不变。成品仍保留为文件夹，不压缩。

便携入口为 `dist/CS2 Demo Show/CS2 Demo Show.exe`，自身数据库为 EXE 同目录的 `data/csdemo.sqlite3`，不启动 MySQL。开发默认数据库为根目录 `data/csdemo.sqlite3`。`CS2_DATABASE` 用于开发及维护命令指定绝对文件路径。

源码仍在根目录；Python 和 Java 共用 `sqlite_schema.sql` 与一个 SQLite 文件。`init_mysql.py`、`demoparser2_mysql.py` 仅保留历史文件名，实际使用 SQLite。旧库只读迁移见 `tools/migrate_mysql_to_sqlite.py` 和 `docs/SQLITE_MIGRATION.md`。

当前 SQLite 迁移验证状态以 `docs/SQLITE_RELEASE_2026-10-09.md` 为准。禁止把旧 MySQL 验收结果当成本次 SQLite 验收；本次未重新实录 POV。

保留已有修改、旧 MySQL 数据、Demo、头像、视频、收藏、设置和缓存。旧开发 MySQL/Java 服务由用户保留，不能按名称强杀。关闭便携版后可用 `tools/refresh_portable.py` 刷新应用，保留 data/runtime。新全量构建不打包 MySQL，旧目录刷新保留未使用的旧运行时。

不因读取交接而启动服务、重新解析、录制或清理数据。既有窗口缩放、固定槽 HUD、历史阵营颜色、真实资源/轨迹、POV SteamID 锁定和共同时间零点全部保留。
