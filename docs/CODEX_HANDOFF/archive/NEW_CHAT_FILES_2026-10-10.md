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
- `electron/portable-runtime.cjs`：便携启动、SQLite 环境、设置持久化以及 Steam 注册表 + `libraryfolders.vdf` + `appmanifest_730.acf` 自动寻找 CS2。
- `electron/portable-runtime.test.cjs`：CS2 自动识别、有效设置优先和未找到时回退测试。
- `tools/build_portable.py`：生成文件夹形式成品，不打包 MySQL/个人数据。
- `tools/refresh_portable.py`：关闭便携程序后刷新固定 `dist/CS2 Demo Show`，保留 `data/runtime`。
- `dist/CS2 Demo Show/CS2 Demo Show.exe`：当前 SQLite 便携入口；运行数据在旁边的 `data/csdemo.sqlite3`。
- `.cache/endfield-qa/portable.py`：便携 SQLite 页面/API smoke。

## 回放与 POV

- `web/src/pages/ReplayPage.vue`：地图、POV 左栏、大画面、SteamID 映射、音频路由和共享播放控制。
- `web/src/replay.css`：270px 左侧栏；紧凑单列卡片；完整 16:9 `contain`；名称底部遮罩；窄屏两列；无独立放大按钮。
- `web/src/lib/povPlayback.js`、`web/src/lib/povPlayback.test.js`：自动暂停过滤和播放状态回归。
- `.cache/pov-layout-qa/run.py`、`main.cjs`：隔离真实资源、暂停/播放/拖动同步、声音路由、地图点击、全屏和响应式验收。
- `.cache/pov-layout-qa/report.json`：最近一次通过报告；5 个真实 POV，270px 左栏，约 244×136.375 卡片，地图约 700×700。
- `web/public/maps/`、`web/public/maps/radar/`、`web/public/weapons/`、`web/public/weapons-flat/`：徽章、雷达、游戏物品和 HUD 资源。

## 解析、录制和比赛包

- `demoparser2_mysql.py`、`match_scoring.py`：历史名字保留，实际数据库为 SQLite；不要无故重算历史。
- `replay_positions.py`、`tools/replay_positions/`：坐标覆盖检查、回退和回滚。
- `tools/pov/export_single_pov.ps1`、`recording_profile.py`、`batch_capture.js`、`capture_monitor.py`：录制隔离、精确 SteamID、共同起止和完成校验。
- `web/src/components/MatchPackageControls.vue`、`composables/useMatchPackages.js`、后端 `MatchPackage*`：范围、白名单、事务去重和回滚。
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
