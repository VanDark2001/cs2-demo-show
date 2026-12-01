# 新对话关键文件与命令（2026-10-08）

工作区：`C:\Users\10903\Desktop\release`。完整状态见 `docs/NEW_CHAT_HANDOFF_CURRENT.md`，可复制启动提示见根目录 `NEW_CHAT_PROMPT_CURRENT.md`。

## 规则与设计

- `AGENTS.md`、`docs/STATISTICS_RULES.md`：项目规则与正式统计口径。
- `docs/PROJECT_MAP.md`：原项目结构；Electron/新动画补充以本交接为准。
- `docs/design/spec.md`、`domain.md`、`craft.md`、`design.md`、`components.md`、`templates/replay.md`：页面修改前必须阅读。
- `docs/REPLAY_VISUAL_EFFECTS.md`：事件动画、补采、缓存与测试。
- `docs/GAME_ASSETS.md`：游戏资源出处与最新图标尺寸。

## Electron 与启动

- `start-electron.bat`：一键初始化、构建和启动桌面端。
- `electron/main.cjs`：本地服务启动/归属、file 页面、1440×960 基准整体缩放。
- `electron/package.json`：打包资源，已包含 replay_effects.py。
- `web/vite.config.js`：base='./' 与 8091 API 代理。
- `web/src/router/index.js`：file 协议 hash 路由、浏览器 history 路由。
- `web/src/lib/presentation.js`：API、assetUrl、weaponKey/Asset/Name、刀具与电击枪别名。

## 回放核心

- `web/src/pages/ReplayPage.vue`：API、回合 tick、地图 Canvas、击杀提示、POV 同步、收藏、选择与时间轴。
- `web/src/components/ReplayPlayerCard.vue`：固定槽内转播 HUD、编号身份牌、HP、击杀/死亡/助攻、经济、护甲、武器和六格道具。
- `web/src/replay.css`：布局与历史覆盖规则；保持模块位置，避免叠加更多相互冲突的 !important。
- `web/src/lib/replayRadar.js`：坐标映射、固定编号、五张地图包点、轮廓、水滴与悬停提示。
- `web/src/lib/replayEffects.js`：真实轨迹插值、计时、到期、开枪动画。
- `web/src/lib/gameIcons.js`：游戏彩色 PNG 透明边界与 HUD 回退；不自绘罐体。
- `web/src/lib/replayEffects.test.js`：5 项事件时序测试。

## 资源

- `web/public/weapons/`：游戏彩色物品 PNG，地图道具使用。
- `web/public/weapons-flat/`：游戏 HUD SVG，卡片/击杀提示使用；新增 icon_suicide.svg。
- `web/public/maps/radar/`：当前底图资源。五张真实底图有包点配置；部分其他文件仍是地图标志，须实查。
- `work/weapon_extract/`、`work/flat_extract/`、`work/head/`：本地游戏资源提取输出，不清理。
- `.cache/replay-game-icons-preview.png`：最新实际回放预览。其他 preview 是旧尺寸/旧自绘图标，勿当作最终样式。

## 数据与解析

- `demoparser2_mysql.py`：完整统计解析、位置/库存、5E 武器归一化；提交后独立补采可视事件。
- `replay_effects.py`：只写额外 events，可 --all 或 --match；当前版本 2。
- `tests/test_replay_effects.py`：实际 grenade_entity_id、实体复用、NaN/热身过滤。
- `db_schema.py`、`init_mysql.py`、`match_scoring.py`：数据库与统计基础。
- `server/src/main/java/com/csdemo/service/DemoService.java`：回放、SteamID KDA、存活/冻结边界、统计与 POV；存在内存回放缓存。
- `server/src/main/java/com/csdemo/controller/DemoController.java`：HTTP 接口，保持分层。
- `server/src/main/resources/application.properties`：后端配置。
- `.cache/parser-failures/`：原生失败诊断；日志不提交。

## POV（本轮未修改）

- `tools/pov/batch_capture.js`、`spec_lock.js`、`hlae_wrapper.py`。
- `server/pov-output/<matchId>/<round-dir>/hlae-worker.json`。
- 历史自动锁定/自由视角问题仍待真实录制验证。

## 当前验收重点

1. 1440×960 基准下整个页面随窗口等比缩放，模块不重排，地图不拉伸。
2. 固定五槽、长昵称、省略提示、选中/阵亡/未知状态、道具变动不溢出。
3. 编号稳定、坐标与 yaw 不改变；A/B 包点按真实底图配置。
4. 地图道具使用游戏 PNG；28/32px 紧凑计时容器，玩家半径 8–10px，飞行道具 11px。
5. 真轨迹与 weapon_fire 动画按 tick 推进；暂停冻结，拖动无未来轨迹，提前结束/拆弹移除计时。
6. KDA/存活/正式回合边界与 MySQL 一致；不按昵称匹配或把实体缺失误判阵亡。
7. file 协议下无资源黑屏，重开 Electron 加载最新构建。

## 常用命令

在项目根目录执行：

```powershell
.venv312\Scripts\python.exe -m py_compile demoparser2_mysql.py replay_effects.py
.venv312\Scripts\python.exe -m unittest discover -s tests -p test_replay_effects.py
node --test web/src/lib/replayEffects.test.js
node --check tools\pov\batch_capture.js

# 补采旧比赛（后端缓存需要重启刷新）
.venv312\Scripts\python.exe replay_effects.py --all
.venv312\Scripts\python.exe replay_effects.py --match 21

# 前端构建
Push-Location web
npm run build
Pop-Location

# 修改后端后构建
Push-Location server
mvn -q -DskipTests package
Pop-Location

# 启动桌面端；不需要另外启动 Vite
cmd /c start-electron.bat
```

本轮实测：前端构建通过；JS 5 项、Python 2 项测试通过；比赛 21 第 3 回合实际浏览器回放无控制台错误，游戏资源可加载。最新视觉改动没有修改 Java，未重新全量回归后端或打安装包。禁止在新对话凭旧说明声称这些项目已重新验证。
