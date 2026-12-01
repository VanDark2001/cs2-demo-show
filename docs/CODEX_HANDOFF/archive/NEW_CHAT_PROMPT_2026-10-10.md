# 新对话启动提示（2026-10-10，SQLite + POV + 自动识别）

继续维护 `C:\Users\10903\Desktop\release` 的 CS2 Demo Show。

开始工作前读取：`AGENTS.md`、`docs/STATISTICS_RULES.md`、`docs/NEW_CHAT_HANDOFF_CURRENT.md`、`docs/NEW_CHAT_FILES_CURRENT.md`。修改 `web/` 页面前，先读取 `docs/design/spec.md`、`domain.md`、`craft.md`、`design.md`、`components.md` 及对应模板。

用户已决定正式改用 SQLite。SQLite `csdemo.sqlite3` 是统计数据唯一真实来源，队伍按 `match_players.team_number` 分组；不再把 MySQL 当作运行时数据源。便携成品保持文件夹形式，不压缩、不携带个人数据库或 Demo。

当前入口：`dist/CS2 Demo Show/CS2 Demo Show.exe`。便携数据在 EXE 同目录 `data/csdemo.sqlite3`；开发默认 `data/csdemo.sqlite3`，维护命令可用绝对路径 `CS2_DATABASE`。保留旧 MySQL 文件、服务和历史交接作为历史资料，不按名称强杀进程。

已交付的前端状态：

- 终末地风格统一入口为 `web/src/endfield.css`，按钮使用明确的 `ef-button` 变体，比赛、收藏、解析和回放工具栏已统一。
- POV 放在地图左侧紧凑栏，桌面宽度约 270px，单列排列；每张卡保持完整 16:9、`contain`，不裁切、不横向拖动。多个 POV 不再挤占地图空间；窄屏才改为两列/下方布局。
- POV 名称在视频底部渐变遮罩中显示；已移除独立“放大”按钮。点击视频画面，或按 Enter/Space，可打开大画面；点击原生控制条仍保留视频控制。
- 普通 2D 地图模式只播放第一个 POV 的声音；大画面/原生全屏只播放当前唯一视角；返回 2D 地图后恢复第一个 POV。地图玩家标记按真实 SteamID 切换到对应 POV（没有对应视频则保持地图）。
- 所有 POV 的原生播放、暂停、拖动进度都强同步到共享回放时钟；切换 POV、打开/关闭大画面不会暂停。短片结束、切换源等自动事件不会把已暂停的其他视角重新拉起。

CS2 路径已支持按本机环境自动识别：读取 Steam 注册表、`steamapps/libraryfolders.vdf` 和 `appmanifest_730.acf`，检查 `game/bin/win64/cs2.exe` / `bin/win64/cs2.exe`。当前机器已识别到 `D:\SteamLibrary\steamapps\common\Counter-Strike Global Offensive\game\bin\win64\cs2.exe`；若未找到才弹出手动选择。

最近验证已通过：

- `npm run build --prefix web`
- `node --test electron/portable-runtime.test.cjs web/src/lib/povPlayback.test.js`
- `python .cache/pov-layout-qa/run.py`：5 个真实 POV，左栏 270px，卡片约 244×136.375，地图约 700×700；普通/大画面/返回地图/全屏声音路由正确，暂停强同步、地图点击映射和窄屏无溢出均通过。
- `python .cache/endfield-qa/portable.py`：SQLite 便携启动、API 和页面 smoke 通过。
- `python tools/refresh_portable.py --skip-build`：已刷新 `dist/CS2 Demo Show`，且当前无便携进程运行。

只在确有需要时启动服务、解析、录制或重建；刷新便携版前先关闭目标程序。保留已有数据、Demo、头像、视频、收藏、设置和缓存；不提交 `.env`、数据库、日志、虚拟环境、`node_modules`、`target` 或 `dist`。
