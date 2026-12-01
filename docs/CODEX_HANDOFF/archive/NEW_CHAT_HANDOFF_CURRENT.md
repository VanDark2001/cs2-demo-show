> 当前事实源：请先阅读 [Codex 交接入口](CODEX_HANDOFF_INDEX.md)。历史内容保留在本文件下方。

> 最新交接：请先阅读 [2026-10-13 补充](NEW_CHAT_HANDOFF_2026-10-13.md)。

# CS2 Demo Show 当前交接（2026-10-10，SQLite）

## 项目与运行目标

正式项目由根目录 Python 解析器、`server/` Spring Boot 后端和 `web/` Vue 前端组成。SQLite `csdemo.sqlite3` 是统计数据唯一真实来源，队伍严格按 `match_players.team_number` 分组。便携版为 `dist/CS2 Demo Show/CS2 Demo Show.exe` 文件夹，不启动 MySQL，不压缩，也不携带个人数据库或 Demo。

便携版使用 EXE 同目录 `data/csdemo.sqlite3`；开发默认使用根目录 `data/csdemo.sqlite3`，维护命令可用绝对 `CS2_DATABASE` 指定。旧 MySQL 文件、迁移报告、旧交接和用户已有服务保留为历史/兼容资料，不应被删除或按名称强杀。

## 当前前端行为

终末地风格主题入口是 `web/src/endfield.css`。工具栏、收藏、解析和回放按钮统一使用 `ef-button` 变体；设计依据和验收标准在 `docs/design/` 及 `docs/design/templates/replay.md`。

POV 当前采用地图左侧紧凑栏，桌面主网格约为 `270px minmax(0, 1fr)`，地图仍占主要空间。POV 卡片单列排列，完整保持 16:9 并使用 `object-fit: contain`，侧栏必要时滚动；窄屏才切到下方两列。视频名称位于底部渐变遮罩，已取消独立放大按钮。点击视频画面或按 Enter/Space 打开大画面，点击原生控制条仍交给浏览器视频控件。

播放规则：普通 2D 地图只让第一个 POV 有声音；大画面或浏览器原生全屏只让当前视角有声音；返回 2D 地图恢复第一个 POV。地图玩家标记按 SteamID 映射到对应 POV，缺少对应视频时不切换。`ReplayPage.vue` 中 `pendingVideoPlay`、`switchingOverlaySource` 和 `syncPovTransport()` 共同保证所有 POV 的 play/pause/seek 强同步，切换 POV 或大画面不会暂停；延迟完成的旧播放请求和短片结束事件不会破坏共享暂停状态。

点击缩略 POV 画面会阻止浏览器默认的播放/暂停切换，只更换大视角；拖动公共时间轴会保留拖动前的播放状态，并继续同步全部视频。

POV 列表缩略视频不显示原生控制条，避免暂停时控制层闪烁；完整控制条只保留在打开后的大画面。

玩家转播卡片把 K/D、SteamID 编号牌和血量拆为固定列，死亡数字不会被编号牌盖住；窄窗口会缩小身份牌/血量并隐藏死亡图标，保持数字不重叠。

点击 POV 只在原地图区域内放大，保留左侧列表、页面操作栏和公共时间轴；普通大视角使用区域内 absolute 定位，仅点击全屏按钮才进入全屏。左上角浮动紧凑无边框 2D 小地图和已录制玩家编号，小地图同步绘制投掷物轨迹与效果。点击标记或编号按 SteamID 切换 POV，保留播放状态、时间位置和唯一音源。切换视角不调用 `scrollIntoView`，保持滚动位置。
解析页的拖放队列接受 `.dem` 和仅包含一个 `.dem` 的 `.zip`；服务端解压到临时文件后计算 Demo 指纹并复用原解析、去重和清理流程。
解析队列使用浏览器全局共享状态，切换路由后 `ParserProgress` 仍显示后台进度；批量完成后等待后端快照刷新并自动重新加载比赛列表。

录制设置位于 Electron 原生菜单“POV 录制设置 → HLAE 录制选项”，可选择 1920×1080、1600×900、1280×720，并切换隐藏 HUD、隐藏手臂/武器模型、显示 X-Ray、仅显示击杀播报。设置持久化到便携数据目录 `data/settings.json`，HLAE 启动 CFG 和 CS2 窗口参数都会读取它。客户端默认窗口为 1600×900。

录制速度边界：HLAE 启动 CFG 保持正常初始状态，`batch_capture.js` 在正式录制边界使用 `CS2_POV_TIMESCALE`（便携版默认 2×，菜单可切回 1×）。如果原始音视频按倍速缩短，`tools/record_worker.py` 会在合并时拉回 `(endTick-startTick)/64` 的正常时长；`mirv_streams record fps 60` 是输入帧率，不是播放倍速。

比赛包导入完成后，后端异步调用 `steam_avatar_scraper.py` 为导入阵容补采 Steam 头像；前端通过 `cs2-avatars-refreshed` 事件刷新图片 URL，失败时保留首字母回退。

整场比赛包（`scope=match`）现在包含原始 Demo `demo/source.dem`，导入后恢复到便携版 `uploads` 目录；收藏范围包不携带 Demo。

## CS2 自动识别

`electron/portable-runtime.cjs` 的 `detectCs2Executable()` 会依次读取 Steam 注册表路径、`steamapps/libraryfolders.vdf` 库路径和 `appmanifest_730.acf` 安装目录，检查 `game/bin/win64/cs2.exe` 与 `bin/win64/cs2.exe`。已保存且有效的设置优先；保存路径失效时自动扫描并写回 `settings.json`；所有候选都不存在时才保留手动“选择 CS2”入口。当前机器验证路径为：

`D:\SteamLibrary\steamapps\common\Counter-Strike Global Offensive\game\bin\win64\cs2.exe`

## 关键改动文件

- `web/src/pages/ReplayPage.vue`：POV 布局、地图点击映射、音频路由、共享 transport、Overlay/全屏切换。
- `web/src/replay.css`：270px 左栏、紧凑单列 16:9 卡片、名称遮罩、响应式布局。
- `web/src/lib/povPlayback.js`、`povPlayback.test.js`：自动暂停判定和回归测试。
- `electron/portable-runtime.cjs`、`portable-runtime.test.cjs`：便携启动、SQLite 环境和 CS2 自动扫描。
- `.cache/pov-layout-qa/run.py`、`main.cjs`、`report.json`：真实五 POV 布局、声音、同步、映射和窄屏验收。
- `docs/design/templates/replay.md`、`docs/ENDFIELD_UI_2026-10-09.md`：设计声明与本轮 UI 记录。
- `tools/refresh_portable.py`：刷新固定便携文件夹并保留 `data/runtime`。

## 最新验证证据

`python .cache/pov-layout-qa/run.py` 最近报告：5 个真实视频；控制台错误为空；普通模式静音为 `[false,true,true,true,true]`；大画面只有焦点 POV 有声；返回地图恢复首 POV；原生暂停后 `syncPaused=true`；地图点击映射到 `/player/4`；窄屏无溢出。桌面几何为左侧栏 `270×760`、地图约 `700×700`、每张卡约 `244×136.375`。

另外已通过：

```powershell
npm run build --prefix web
node --test electron/portable-runtime.test.cjs web/src/lib/povPlayback.test.js
python .cache/endfield-qa/portable.py
python tools/refresh_portable.py --skip-build
```

刷新后已确认 `dist/CS2 Demo Show/resources/app/portable-runtime.cjs` 包含自动扫描逻辑，`dist/CS2 Demo Show/使用说明.md` 包含自动识别说明，且当前没有残留便携进程。

## 继续工作规则

修改后端运行 `mvn -q -DskipTests package`；修改前端运行 `npm run build`。刷新便携版前必须关闭便携程序及录制任务。不要因读取交接而启动服务、重新解析、录制或清理数据；不要覆盖个人数据库和媒体。保留无关用户修改。

尚未全面验证的边界仍包括干净 Windows、多机、Win10、全部 CS2/HLAE/Demo 版本、签名和大体积实包。旧 MySQL 交接只代表历史状态，不作为当前 SQLite 验收依据。

## 比赛卡片跳转与按钮统一（2026-10-10）

- 比赛详情回放、导入、导出和回放页收藏、返回统一为 132×36px 中性细线按钮；清空选择为 36×36px 图标按钮。共享样式在 `web/src/endfield.css`。
- `web/src/pages/MatchesPage.vue` 的高光与残局整卡链接到本场 `replay?round=对应回合`，支持键盘访问；移除卡片上的“三杀及以上”和“残局获胜”副文案，统计口径不变。

## 最新设置与维护能力（2026-10-10）

前端新增 `/settings` 设置页，导航位于页头“设置”。页面显示 Electron 版本号（当前 `v0.1.0`），并集中提供 HLAE 路径、录制分辨率、处理速度、隐藏 HUD、隐藏手臂/武器模型、X-Ray 和击杀播报设置。桌面端通过 `contextIsolation` 下的白名单 IPC 写入 `data/settings.json`；浏览器开发模式会明确显示桌面设置不可用。设置页同时显示当前比赛数量。

“清空数据库”按钮要求用户确认，调用 `DELETE /api/database`。服务层会在 SQLite 事务中按外键顺序删除比赛及其统计数据，重置自增序列、内存缓存和比赛快照，保留表结构、应用设置和上传的 Demo 文件。解析或 POV 录制任务正在运行时接口拒绝执行，避免新数据写回被清空的数据库；前端收到成功事件后清空共享比赛缓存。

本轮源码和便携版均已同步。验证通过：前端构建、后端 `mvn -q test` 与 `mvn -q -DskipTests package`、Electron 测试和主进程语法检查；刷新命令为 `python tools/refresh_portable.py --skip-build`。便携成品位于 `dist/CS2 Demo Show`，刷新后没有残留目标进程。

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

## 比赛包导入入口与 C4 提示修复（2026-10-11）

### 本轮变更

- 比赛详情页移除“导入比赛包”和上传进度条，保留导出；无比赛时提供“前往解析 Demo”入口。
- 解析 Demo 页面顶部复用 `MatchPackageControls`，集中处理 `.csdemo` 导入、进度、后台状态和查看导入比赛。
- `useMatchPackages` 增加 `operation` 状态，导入状态不会重新出现在比赛页。
- 回放页使用统一 `activeBombZone` / `activeBombRemaining`；2D 地图增加固定安装位置的 C4 倒计时标记，HUD、地图和时间轴保持同一 tick 口径。

### 关键文件

- `web/src/pages/MatchesPage.vue`
- `web/src/pages/ParserPage.vue`
- `web/src/components/MatchPackageControls.vue`
- `web/src/composables/useMatchPackages.js`
- `web/src/pages/ReplayPage.vue`
- `web/src/replay.css`
- `web/src/team.css`

### 验证

- `npm run build --prefix web` 通过。
- `node --test web/src/lib/replayEffects.test.js web/src/lib/replayClock.test.js`：12 项通过。
- 已同步到 `electron/dist/win-unpacked/resources/project/web/dist`，没有生成安装包。

