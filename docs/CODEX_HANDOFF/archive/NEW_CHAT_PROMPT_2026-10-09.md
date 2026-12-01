# 新对话启动提示（2026-10-09，便携文件夹版）

继续维护 `C:\Users\10903\Desktop\release` 的 CS2 Demo Show。

先读 `AGENTS.md`、`docs/STATISTICS_RULES.md`、`docs/NEW_CHAT_HANDOFF_CURRENT.md`、`docs/NEW_CHAT_FILES_CURRENT.md`。修改页面前读全部 `docs/design/` 设计声明及对应模板。

用户最新要求：先做完整功能的小成品，包含自动生成新 POV；CS2、Steam 由用户安装并配置。**先保留为文件夹，不制作新的压缩包，项目仍要继续修改。**本次请求是整理新对话文件，整理已完成，等用户下一条具体需求。

当前可运行成品：`dist/CS2 Demo Show/CS2 Demo Show.exe`。源码仍在根项目 `web/`、`server/`、`electron/` 和 Python 文件中维护。关闭该便携版及录制任务后，运行 `.venv312/Scripts/python.exe tools/refresh_portable.py` 可重新构建前后端并刷新固定成品文件夹，保留 `data`，不压缩。完整构建器默认也只生成文件夹。

已完成：
- 内置 Electron、Java 17、Python 3.12、MySQL 8.4.9、兼容坐标导出器、HLAE、FFmpeg 和 FFprobe；用户运行无需开发工具。
- 独立本地端口、独立 MySQL 与 EXE 同目录的 `data`；新成品不带个人数据库、Demo、凭据或验收视频。
- 本机 Windows 11 上真实解析 10 人、42 回合 Demo，完整单人 POV 约 76.66068 秒、1080p、带音频；比赛包往返、中文/空格数据及程序目录移动、页面 API 和本地存储验收通过。
- Java 14、JS 36、Python 24 项及 Maven package、npm build 在便携开发阶段通过。随后已移动成品并实际执行一次复用已验证产物的刷新；整理文件阶段未重跑重型验收。

必须保留：
- MySQL `csdemo` 为统计唯一真实来源；队伍按 `match_players.team_number`，身份按 SteamID，未知不填 0；后端 Controller → Service → Repository。
- Electron 1440×960 基准整体等比缩放，zoom 0.6–1.0；固定玩家编号、真实地图/游戏资源、真实轨迹、历史 CT/T 胜方颜色和共同 POV 时间零点。
- POV 第一人称按 SteamID 校验，共同起止区间，死亡后固定本人；HLAE 保留 `AfxHookSource2.dll` 原名，不把 DLL basename 换成 Windows 短名。
- 大量用户未提交修改、数据库、Demo、头像、视频、收藏、配置和在用缓存。不要清理或还原；不提交 `.env`、依赖、运行数据和构建输出。

不要因为打开交接就启动服务、重新解析/修复 Demo、实录 POV、导入测试包或清理数据。旧 PID/端口记录已过期，实际操作前核对进程归属，不能按名称强杀 Java/MySQL/CS2。
范围与证据见 `docs/PORTABLE_RELEASE_2026-10-09.md`；多机/干净 Windows、Windows 10、签名、自动更新、多层雷达及历史地图版本仍未全面验证。
