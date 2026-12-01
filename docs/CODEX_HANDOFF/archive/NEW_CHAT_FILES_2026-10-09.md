# 新对话关键文件与命令（2026-10-09，便携文件夹版）

工作区 `C:\Users\10903\Desktop\release`。先读 `AGENTS.md`、`docs/STATISTICS_RULES.md`、`docs/NEW_CHAT_HANDOFF_CURRENT.md`。最新用户要求：完整功能便携小成品先保留为文件夹，继续改源码，默认不压缩。

## 成品与维护入口

- `dist/CS2 Demo Show/CS2 Demo Show.exe`：当前固定成品；`使用说明.md` 为用户指南，首次运行生成 `data`。
- `.cache/portable-build-latest.json`：最近便携成品目录及应用构建 ID；目录已指向固定 dist 文件夹。
- `tools/refresh_portable.py`：默认构建后端/前端并刷新固定文件夹，只更新应用白名单，保留 data/runtime，拒绝更新正在运行的目标。
- `tools/build_portable.py`：全量内置运行时构建，默认只输出 UUID 文件夹；仅显式 `--zip` 压缩，`--no-zip` 为兼容参数。
- `docs/PORTABLE_BUILD.md`、`PORTABLE_QUICK_START.md`、`PORTABLE_RELEASE_2026-10-09.md`、`PORTABLE_THIRD_PARTY.md`：构建/更新、用户操作、实测与限制、依赖许可。
- `start-electron.bat`：开发入口，仍需本机开发环境与开发数据库；不会代替便携 EXE。
- `electron/backend-build.cjs`、`backend-build.test.cjs`、`server/.cache/electron-backend.json`：独立 UUID Maven 输出及成功指针，避开在用 JAR 的锁；构建不自动切换已复用服务。

## 便携运行与后端

- `electron/main.cjs`：便携/开发识别、窗口整体缩放、原生路径设置、活动任务退出保护、smoke 模式。
- `electron/portable-runtime.cjs`、`portable-runtime.test.cjs`：自有 MySQL/Java、动态端口、随机凭据、Unicode 路径 junction、归属检查、正常关闭。
- `electron/preload.cjs`、`web/src/lib/presentation.js`：只向渲染器公开选定 loopback API，资源/环境地址适配。
- `tools/portable_database.py`：独立建表/数据库归属验证/关闭，移动后自有 Demo 路径重定位。
- `server/src/main/java/com/csdemo/controller/DesktopController.java`：活动任务 HTTP 适配。
- `server/src/main/java/com/csdemo/service/DemoService.java`：解析、回放、POV、codeRoot/dataRoot、系统 PowerShell、每次录制读取 settings。
- `server/src/main/java/com/csdemo/service/MatchPackageService.java`：异步包任务与活动计数。
- `server/src/main/java/com/csdemo/repository/DatabaseRepository.java`、`server/src/main/resources/application.properties`、`db_schema.py`：数据库配置和显式 MYSQL_PORT，便携实例不读开发 .env。
- `steam_avatar_scraper.py`：头像目录支持 CS2_DATA_ROOT。

## 回放、收藏、资源与设计

- 修改页面前读 `docs/design/spec.md`、`domain.md`、`craft.md`、`design.md`、`components.md` 及 `templates/replay.md`、`favorites.md`、`matches.md` 等对应模板。
- `web/src/pages/ReplayPage.vue`、`web/src/replay.css`、`components/ReplayPlayerCard.vue`：回放布局、固定加载/错误区、卡片高亮及稳定五槽。
- `web/src/lib/replayClock.js`、`replayClock.test.js`：允许冻结边界等于起点，缺失保留未知；后端 `ReplayPhaseTest.java` 同步覆盖。
- `web/src/lib/replayRadar.js`、`radarAssets.js`、`radarAssets.test.js`：编号/位置、十张真实雷达及校准，默认层限制。
- `web/src/lib/replayEffects.js`、`replayEffects.test.js`、`gameIcons.js`：真实轨迹/开枪/炸弹与游戏 PNG/SVG 资源。
- `web/public/maps/` 与 `maps/radar/` 分别为徽章和 2D 底图；`weapons/` 与 `weapons-flat/` 分别为彩色物品和 HUD。
- `web/src/pages/FavoritesPage.vue`、`MatchesPage.vue`、`lib/povFavorites.js`、`povAvailability.js`、`povPlayback.js`、`matchDisplay.js` 及各自测试：收藏身份、实际媒体、共同时钟、真实日期/显示隐私。
- `docs/GAME_ASSETS.md`、`REPLAY_POSITION_REPAIR.md`、`REPLAY_VISUAL_EFFECTS.md`：专项契约及历史证据。

## 解析、POV 与比赛包

- `demoparser2_mysql.py`、`db_schema.py`、`match_scoring.py`：正式统计解析与口径，不无故重算历史。
- `replay_positions.py`、`tools/replay_positions/`、`tests/test_replay_positions.py`：实体索引截断检测/覆盖/回滚；成品直接运行 EXE，无需 Go 源码。
- `replay_effects.py`、`tests/test_replay_effects.py`：独立视觉 events 补采，正式统计不改变。
- `tools/pov/export_single_pov.ps1`、`hlae_wrapper.ps1`：CS2_PYTHON 显式内置解释器优先。
- `tools/pov/recording_profile.py`、`hlae_wrapper.py`：隔离 profile、Steam 环境、ASCII 输出路径；DLL 短路径只改目录，保留 AfxHookSource2.dll basename。
- `tools/pov/batch_capture.js`、`batch_capture.test.js`、`capture_monitor.py`：SteamID/第一人称/死亡固定镜头、共同起止及完成校验。
- `tools/record_worker.py`、`tests/test_recording_profile.py`、`test_capture_monitor.py`、`test_pov_media_interval.py`：音视频验收、单人公共 final.mp4、分开 capture/render 日志。
- `tools/pov/README.md`：完整录制链路及原先实录证据。
- `web/src/components/MatchPackageControls.vue`、`composables/useMatchPackages.js`；后端 `controller/MatchPackageController.java`、`service/MatchPackageService.java`、`repository/MatchPackageRepository.java`、`service/MatchPackageServiceTest.java`：范围、进度、白名单、事务去重/回滚。
- `docs/MATCH_PACKAGES.md`：新包不含 Demo，整场/收藏 POV 范围与本地收藏语义。

## 更新固定成品文件夹

在根源码修改后，先关闭目标便携版及录制任务，再从项目根目录运行：

```powershell
.venv312/Scripts/python.exe tools/refresh_portable.py
# 换目标文件夹：加 --app '<便携文件夹>'
# 复用已经构建并验证的产物：加 --skip-build --jar '<Boot JAR>'
```

不更新 Python 库或 Electron/Java/MySQL/HLAE 运行时。依赖变化需完整构建；Go 源码变化需先编译坐标 EXE。

```powershell
.venv312/Scripts/python.exe tools/build_portable.py `
  --mysql-home 'C:/Program Files/MySQL/MySQL Server 8.4' `
  --hlae-home 'G:/hlae_2_192_5'
```

默认新文件夹在 `.cache/portable-builds/<UUID>/CS2 Demo Show`，不覆盖现有 data。用户目前不要求 ZIP，勿自行传入 `--zip`。

## 按实际改动选择验证命令

以下为可用命令，不因读取交接而自动启动服务、写正式库或实录。

```powershell
node --test web/src/lib/*.test.js electron/backend-build.test.cjs electron/portable-runtime.test.cjs tools/pov/batch_capture.test.js
node --check electron/main.cjs
node --check electron/preload.cjs
.venv312/Scripts/python.exe -m unittest discover -s tests -p 'test_*.py'

Push-Location server
mvn -q test
mvn -q -DskipTests package
Pop-Location

Push-Location web
npm run build
Pop-Location
```

若 target JAR 在用，采用 `node electron/backend-build.cjs` 或 Maven 指定新的未使用输出目录，不强行覆盖或强杀。Go 坐标源码修改时：

```powershell
Push-Location tools/replay_positions
go build -o replay_positions.exe .
go vet ./...
Pop-Location
```

完整便携验收（创建隔离数据，资源开销较大；--record 会实际启动 CS2）：

```powershell
node tools/verify_portable.cjs `
  --app 'dist/CS2 Demo Show' --demo '<真实 Demo>' `
  --record --cs2 '<game/bin/win64/cs2.exe>'
```

需要 Steam 运行、普通 CS2 已退出。省略 --record 只验数据链路，--data 可复用失败诊断目录。`CS2_DESKTOP_SMOKE=1` 隐藏桌面窗口输出页面/API/存储证据后退出，`CS2_PORTABLE_DATA` 指定隔离测试数据；正常用户不需这些变量。

## 实测证据与当前边界

便携开发阶段 Java 14、JS 36、Python 24 及前后端构建通过。真实 10 人/42 回合解析、76.66068 秒 1080p 带音频 POV、比赛包往返、中文/空格路径移动和 localStorage 持久化通过。证据：

- `.cache/portable-builds/f64205e2-feaf-47ab-91c2-aa4508363f25/portable-acceptance.json`。
- 同目录 `验收 数据-9235888e-24b8-454a-8906-5d010e742f72-移动后/desktop-smoke.json` 和 `desktop-replay-smoke.png`。
- 成品 JAR：`server/.cache/portable-validation-2/demo-show-0.0.1-SNAPSHOT.jar`。

成品文件夹移动后复用已验证产物的刷新命令实际成功；本次整理不重跑重型验收。报告 appDirectory 是历史路径，最新目录读 portable-build-latest.json。旧端口/PID不能作为现在的清理依据。多机/干净 Windows、Win10、全版本兼容、签名、自动更新、多层雷达、历史地图和 8GB 实包上限尚未全面验证。
