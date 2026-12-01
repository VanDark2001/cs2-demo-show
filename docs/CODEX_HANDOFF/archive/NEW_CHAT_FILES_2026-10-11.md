# 当前关键文件与验证命令（2026-10-10，SQLite）

## 先读的规则与设计

- `AGENTS.md`：项目分层、SQLite 唯一数据源、构建和保留规则。
- `docs/STATISTICS_RULES.md`：统计口径与队伍定义。
- `docs/design/spec.md`、`domain.md`、`craft.md`、`design.md`、`components.md`：页面目标、领域语义、信息层级和视觉系统。
- `docs/design/templates/replay.md`：回放模板；当前 POV 放地图左侧紧凑栏，卡片单列 16:9，点击画面打开大画面。

## SQLite 与后端

- `sqlite_schema.sql`、`db_schema.py`：共享 SQLite DDL、WAL、外键和升级。
- `server/src/main/java/com/csdemo/repository/DatabaseRepository.java`：SQLite 连接、初始化、路径/武器函数和查询。
- `server/src/main/java/com/csdemo/repository/MatchPackageRepository.java`：比赛包导入导出、ID 重映射、事务回滚。
- `server/src/main/java/com/csdemo/service/`、`controller/`：Controller → Service → Repository 分层。
- `tools/migrate_mysql_to_sqlite.py`、`docs/SQLITE_MIGRATION.md`、`docs/SQLITE_RELEASE_2026-10-09.md`：历史库只读迁移及证据。
- `data/csdemo.sqlite3`、`data/csdemo.migration.json`：开发数据和迁移证据，均不提交。

## Electron、便携版与 CS2 自动识别

- `electron/main.cjs`：桌面主进程、SQLite 后端复用和端口隔离。
- `electron/portable-runtime.cjs`：便携启动、SQLite 环境、录制设置持久化以及 Steam 注册表 + `libraryfolders.vdf` + `appmanifest_730.acf` 自动寻找 CS2。
- Electron 默认窗口为 1600×900；原生菜单中的 HLAE 录制选项持久化到 `data/settings.json`。
- `electron/portable-runtime.test.cjs`：CS2 自动识别、有效设置优先和未找到时回退测试。
- `tools/build_portable.py`：生成文件夹形式成品，不打包 MySQL/个人数据。
- `tools/refresh_portable.py`：关闭便携程序后刷新固定 `dist/CS2 Demo Show`，保留 `data/runtime`。
- `dist/CS2 Demo Show/CS2 Demo Show.exe`：当前 SQLite 便携入口；运行数据在旁边的 `data/csdemo.sqlite3`。
- `.cache/endfield-qa/portable.py`：便携 SQLite 页面/API smoke。

## 回放与 POV

- `web/src/pages/ReplayPage.vue`：地图、POV 左栏、大画面、SteamID 映射、音频路由和共享播放控制；切换画面和拖动时间轴保持播放状态，拖动期间不会被回放时钟回写抢走滑块。
- `web/src/pages/ReplayPage.vue`：POV 缩略图隐藏原生控制条，避免暂停时控制层闪烁；大画面保留控制条。
- `web/src/pages/ReplayPage.vue`、`web/src/replay.css`：点击 POV 在原地图区域内放大，保留列表与公共时间轴，仅全屏按钮进入全屏；左上角紧凑无边框小地图同步绘制玩家、投掷物轨迹和效果，并按 SteamID 切换 POV，保持滚动位置。
- `web/src/pages/ParserPage.vue`、`web/src/composables/useParserJobs.js`、`web/src/components/UploadDrawer.vue`：解析页支持拖入/选择 `.dem` 或仅含一个 `.dem` 的 `.zip`；`server/src/main/java/com/csdemo/service/DemoService.java` 负责安全解压后解析。
- `web/src/composables/useParserJobs.js`、`web/src/components/ParserProgress.vue`：解析队列使用全局共享状态，切换路由仍显示进度，完成后轮询刷新比赛数据。
- `web/src/components/ReplayPlayerCard.vue`：固定 K/D、SteamID 编号牌和血量列，处理窄屏下的数字重叠。
- `web/src/components/PlayerAvatar.vue`、`web/src/composables/useMatchPackages.js`：比赛包导入后的头像 URL 刷新与页面事件。
- `web/src/replay.css`：270px 左侧栏；紧凑单列卡片；完整 16:9 `contain`；名称底部遮罩；窄屏两列；无独立放大按钮。
- `web/src/lib/povPlayback.js`、`web/src/lib/povPlayback.test.js`：自动暂停过滤和播放状态回归。
- `.cache/pov-layout-qa/run.py`、`main.cjs`：隔离真实资源、暂停/播放/拖动同步、声音路由、地图点击、全屏和响应式验收。
- `.cache/pov-layout-qa/report.json`：最近一次通过报告；5 个真实 POV，270px 左栏，约 244×136.375 卡片，地图约 700×700。
- `web/public/maps/`、`web/public/maps/radar/`、`web/public/weapons/`、`web/public/weapons-flat/`：徽章、雷达、游戏物品和 HUD 资源。

## 解析、录制和比赛包

- `demoparser2_mysql.py`、`match_scoring.py`：历史名字保留，实际数据库为 SQLite；不要无故重算历史。
- `replay_positions.py`、`tools/replay_positions/`：坐标覆盖检查、回退和回滚。
- `tools/pov/export_single_pov.ps1`、`recording_profile.py`、`batch_capture.js`、`capture_monitor.py`：录制隔离、精确 SteamID、共同起止和完成校验。
- `tools/pov/recording_profile.py`、`tools/pov/hlae_wrapper.py`：按 `data/settings.json` 应用录制分辨率与 HUD、模型、X-Ray、击杀播报开关。
- `tools/pov/batch_capture.js`、`tools/pov/hlae_wrapper.py`、`tools/record_worker.py`：按 `CS2_POV_TIMESCALE` 尝试加速 Demo 处理，并在原始音视频缩短时拉回正常成片时长；输出 60 FPS 仅代表帧率。
- `web/src/components/MatchPackageControls.vue`、`composables/useMatchPackages.js`、后端 `MatchPackage*`：范围、白名单、事务去重和回滚。
- `server/src/main/java/com/csdemo/service/MatchPackageService.java`：整场包携带 `demo/source.dem`，收藏包不携带原始 Demo。
- `docs/MATCH_PACKAGES.md`、`docs/PORTABLE_QUICK_START.md`、`docs/PORTABLE_BUILD.md`：比赛包与便携使用说明。

## 常用验证命令

```powershell
# 前端
npm run build --prefix web

# 直接回归
node --test electron/portable-runtime.test.cjs web/src/lib/povPlayback.test.js

# POV 布局、声音、强同步、地图映射和响应式
python .cache/pov-layout-qa/run.py

# 便携版 SQLite 页面/API smoke
python .cache/endfield-qa/portable.py

# 后端构建（后端改动后）
mvn -q -DskipTests package

# 全量前端/后端常规验证（按需）
node --test web/src/lib/*.test.js electron/backend-build.test.cjs electron/portable-runtime.test.cjs tools/pov/batch_capture.test.js
.venv312/Scripts/python.exe -m unittest discover -s tests -p 'test_*.py'

# 关闭目标便携程序后刷新成品
.venv312/Scripts/python.exe tools/refresh_portable.py --skip-build
```

不要因为读取交接就启动服务、解析、录制或清理数据。刷新前关闭便携版和录制任务；不要杀用户已有 Java/MySQL/CS2 进程，不提交 `.env`、数据库、日志、虚拟环境、`node_modules`、`target` 或 `dist`。

## 最新证据

- `.cache/pov-layout-qa/report.json`：`errors=[]`；普通音频首 POV 独占，大画面/全屏焦点独占，返回地图首 POV 恢复；暂停同步通过；地图点击映射 `/player/4`；窄屏无溢出。
- `.cache/endfield-qa/portable.py`：SQLite 便携启动、API 和页面通过。
- `dist/CS2 Demo Show/resources/app/portable-runtime.cjs`：已包含 CS2 自动扫描；当前机器识别到 `D:\SteamLibrary\steamapps\common\Counter-Strike Global Offensive\game\bin\win64\cs2.exe`。

## 设置页与清空数据库

- `web/src/pages/SettingsPage.vue`：设置页 UI、版本号展示、HLAE 录制设置、数据库清空确认和状态反馈。
- `web/src/router/index.js`、`web/src/components/AppHeader.vue`、`web/src/components/EndfieldIcon.vue`：设置路由、导航入口和设置图标。
- `web/src/composables/useDemoData.js`：响应数据库清空事件，立即失效比赛与统计缓存。
- `electron/main.cjs`、`electron/preload.cjs`：桌面版本号和 HLAE 设置 IPC；只允许白名单设置值和受校验的工具路径。
- `server/src/main/java/com/csdemo/controller/DemoController.java`、`server/src/main/java/com/csdemo/service/DemoService.java`：`DELETE /api/database` 事务清空接口，运行任务期间拒绝清空。
- 当前 Electron 版本来自 `electron/package.json`，设置页显示 `v0.1.0`；便携客户端已通过 `tools/refresh_portable.py --skip-build` 同步。

## 最近验证

```powershell
npm run build --prefix web
mvn -q test
mvn -q -DskipTests package
node --test electron/*.test.cjs
node --check electron/main.cjs electron/preload.cjs
python tools/refresh_portable.py --skip-build
```

## 比赛卡片跳转与按钮统一（2026-10-10）

- 比赛详情回放、导入、导出和回放页收藏、返回统一为 132×36px 中性细线按钮；清空选择为 36×36px 图标按钮。共享样式在 `web/src/endfield.css`。
- `web/src/pages/MatchesPage.vue` 的高光与残局整卡链接到本场 `replay?round=对应回合`，支持键盘访问；移除卡片上的“三杀及以上”和“残局获胜”副文案，统计口径不变。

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
