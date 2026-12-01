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
- 点击另一个 POV 画面只切换大视角，不触发浏览器默认暂停；拖动公共进度条会保持拖动前的播放状态。
- POV 缩略视频不显示原生控制条，避免暂停时控制层反复重绘而闪烁；点缩略图仍打开带完整控制条的大画面。
- 玩家卡片的死亡数字、SteamID 编号牌和血量固定分列，死亡数不会被编号牌遮挡。
- 点击 POV 在原地图区域内放大，保留左侧视角列表和底部公共时间轴；仅点击全屏按钮才进入全屏。左上角显示紧凑无边框 2D 小地图，小地图同步显示玩家、投掷物轨迹和效果；点击编号按 SteamID 切换 POV，全屏时小地图与视频一起显示。切换视角保持滚动位置。
- 解析页支持拖入或选择 `.dem`，也支持仅包含一个 `.dem` 的 `.zip` 压缩包；后端解压后仍按 Demo 指纹去重解析。
- 解析队列存放在全局共享状态，切换页面后顶部仍显示后台进度；完成后轮询刷新比赛列表，不需要手动刷新页面。
- POV 缩略视频不显示原生控制条，避免暂停时控制层反复重绘而闪烁；点缩略图仍打开带完整控制条的大画面。

录制与桌面启动设置：

- 便携版“POV 录制设置”菜单新增“HLAE 录制选项”：1920×1080、1600×900、1280×720，以及隐藏 HUD、隐藏手臂与武器模型、显示 X-Ray、仅显示击杀播报开关；设置写入 `data/settings.json`，每个录制任务都会应用到独立 CS2 配置。
- POV 录制在启动配置保持正常初始状态，正式录制边界使用 `CS2_POV_TIMESCALE`；`mirv_streams record fps 60` 只表示成片输入帧率，不代表播放倍速。成片时长按起止 tick（64 tick/s）校验。
- 当前便携版默认尝试 2× Demo 处理速度；如果 HLAE 产出的原始音视频确实缩短，后端会按倍速拉回正常成片时长，网页时间轴仍按 64 tick/s 播放。菜单可切回 1×。
- Electron 客户端默认启动窗口为 1600×900。
- 比赛包导入完成后会异步补采新 SteamID 的头像，并刷新已挂载页面的头像 URL；下载失败仍回退为昵称首字母。
- 导出整场比赛包时会携带原始 Demo（`demo/source.dem`）；收藏范围包保持轻量，不携带 Demo。导入整场包后 Demo 会恢复到 `uploads`，可继续生成 POV。

CS2 路径已支持按本机环境自动识别：读取 Steam 注册表、`steamapps/libraryfolders.vdf` 和 `appmanifest_730.acf`，检查 `game/bin/win64/cs2.exe` / `bin/win64/cs2.exe`。当前机器已识别到 `D:\SteamLibrary\steamapps\common\Counter-Strike Global Offensive\game\bin\win64\cs2.exe`；若未找到才弹出手动选择。

最近验证已通过：

- `npm run build --prefix web`
- `node --test electron/portable-runtime.test.cjs web/src/lib/povPlayback.test.js`
- `python .cache/pov-layout-qa/run.py`：5 个真实 POV，左栏 270px，卡片约 244×136.375，地图约 700×700；普通/大画面/返回地图/全屏声音路由正确，暂停强同步、地图点击映射和窄屏无溢出均通过。
- `python .cache/endfield-qa/portable.py`：SQLite 便携启动、API 和页面 smoke 通过。
- `python tools/refresh_portable.py --skip-build`：已刷新 `dist/CS2 Demo Show`，且当前无便携进程运行。

只在确有需要时启动服务、解析、录制或重建；刷新便携版前先关闭目标程序。保留已有数据、Demo、头像、视频、收藏、设置和缓存；不提交 `.env`、数据库、日志、虚拟环境、`node_modules`、`target` 或 `dist`。

## 比赛卡片跳转与按钮统一（2026-10-10）

- 比赛详情回放、导入、导出和回放页收藏、返回统一为 132×36px 中性细线按钮；清空选择为 36×36px 图标按钮。共享样式在 `web/src/endfield.css`。
- `web/src/pages/MatchesPage.vue` 的高光与残局整卡链接到本场 `replay?round=对应回合`，支持键盘访问；移除卡片上的“三杀及以上”和“残局获胜”副文案，统计口径不变。

## 设置页与数据维护（2026-10-10）

- 新增前端 `/settings` 设置页，并在 `AppHeader.vue` 加入“设置”导航入口；页面沿用 `web/src/endfield.css` 的终末地工业 HUD 风格。
- 设置页显示应用版本号（Electron 从 `app.getVersion()` 注入，当前为 `v0.1.0`），并提供 HLAE 路径、1920×1080/1600×900/1280×720 分辨率、1×/2×处理速度、HUD/武器模型/X-Ray/击杀播报开关。
- `electron/main.cjs` 与 `electron/preload.cjs` 通过受限 IPC 读写 `data/settings.json`；网页端在非 Electron 浏览器中显示不可用状态，不会伪造桌面设置。
- `DELETE /api/database` 由 `DemoService.clearDatabase()` 在事务中清空比赛、回合、击杀、伤害、炸弹、位置和玩家统计表，保留 SQLite 表结构、应用设置及上传的 Demo 文件；解析或 POV 录制任务运行中会拒绝操作。
- 清空成功后前端派发 `cs2-database-cleared`，比赛数据中心立即失效缓存并回到空库状态。

最近追加验证：`npm run build --prefix web`、`mvn -q test`、`mvn -q -DskipTests package`、`node --test electron/*.test.cjs`、`node --check electron/main.cjs electron/preload.cjs`，以及 `python tools/refresh_portable.py --skip-build`；便携客户端已同步，当前未残留目标进程。

## 比赛切换动效修正（2026-10-11）

- `web/src/layouts/AppLayout.vue` 的路由组件 key 改为 `route.name || route.path`。同一页面仅切换 `/matches/:id` 参数时不再触发整页 `page` 过渡，比赛记录侧栏和页头保持静止。
- `web/src/endfield.css` 将比赛详情和分析面板的切换改为原地淡入淡出，移除横向 `translateX`，避免右侧内容切换时出现向左顿挫；比赛记录分页仍保留独立列表过渡。
- `web/src/pages/ReplayPage.vue` 与 `web/src/replay.css` 修正回放时间轴按钮重排：回合条使用稳定的等比分配、禁止横向溢出和 hover 位移，播放时不因时钟采样反复 patch 控制区，减少按键高亮交替闪烁。

验证：

```powershell
npm run build --prefix web
python tools/refresh_portable.py --skip-build
```

便携客户端已同步到 `dist/CS2 Demo Show`；本轮没有修改后端和数据库。

## C4 时间轴事件（2026-10-11）

- `web/src/pages/ReplayPage.vue` 会从 `bomb_planted` 事件生成独立 C4 安装标记，放在进度条下方。
- 标记使用 `web/public/weapons-flat/c4.svg`，颜色为红色；悬停提示显示 C4 安装、C4、投掷人和时间。
- `web/src/replay.css` 新增 C4 图例和红色标记样式。
- 已通过 `npm run build --prefix web`，并运行 `python tools/refresh_portable.py --skip-build` 同步便携客户端。
