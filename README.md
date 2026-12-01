# CS2 Cam

[![Build](https://github.com/VanDark2001/cs2-demo-show/actions/workflows/build.yml/badge.svg)](https://github.com/VanDark2001/cs2-demo-show/actions/workflows/build.yml)
![Electron](https://img.shields.io/badge/Electron-38-47848F?logo=electron&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3-42B883?logo=vuedotjs&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?logo=springboot&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-local-003B57?logo=sqlite&logoColor=white)

CS2 Cam 是一个面向 Windows 的本地 Counter-Strike 2 Demo 分析与 2D 回放工具。它把 `.dem` 文件解析为 SQLite 数据，再通过 Electron 桌面应用展示比赛、玩家、地图、武器、高光、残局和回放轨迹。

## 应用界面

### 比赛详情

![比赛详情](docs/screenshots/matches.png)

### 2D 回放

![2D 回放](docs/screenshots/replay.png)

### Demo 解析

![Demo 解析](docs/screenshots/parser.png)

### 项目概览

![项目概览](docs/screenshots/portfolio.png)

## 主要功能

- 导入并解析 CS2 `.dem` 文件，支持队列、进度、重复检测和失败提示。
- 查看比分、阵容、K/A/D、ADR、Rating、WE、回合时间线和高光。
- 按 SteamID 汇总跨比赛玩家表现，查看地图、武器、队友和残局能力。
- 使用 2D 雷达回放查看玩家移动、击杀、投掷物和回合事件。
- 支持 POV 录制、比赛包导入导出、收藏和本地工具路径设置。
- SQLite 本地存储，不依赖第三方统计平台或云端数据库。

## 下载与运行

推荐使用已构建的 Electron 便携版。解压后运行 `CS2 Cam.exe`，首次启动会在应用数据目录创建 SQLite 数据库。

开发运行：

```powershell
Copy-Item .env.example .env
.\start-electron.bat
```

手动构建 Electron：

```powershell
cd web; npm ci; npm run build
cd ..\server; mvn -q -DskipTests package
cd ..\electron; npm ci; npm start
```

便携版构建：

```powershell
cd electron
npm run portable
```

## 数据与隐私

Demo、SQLite 数据库、头像缓存、录制视频、`.env` 和构建产物均保存在本地，默认不会提交到 GitHub。正式统计数据唯一来源是本地 SQLite；队伍按 `match_players.team_number` 分组。

## 项目结构

```text
web/                         Vue 3 + Vite 前端
server/                      Spring Boot API
 electron/                   Electron 桌面端
 tools/replay_positions/     Go Demo 解析器
 tools/pov/                  POV 录制与媒体工具
docs/                        统计规则、迁移和发布文档
```

## 统计口径

统计规则见 [`docs/STATISTICS_RULES.md`](docs/STATISTICS_RULES.md)，解析链路说明见 [`docs/GO_PARSER_MIGRATION.md`](docs/GO_PARSER_MIGRATION.md)，Electron 发布说明见 [`electron/README.md`](electron/README.md)。

## 许可证与声明

本项目与 Valve、Steam、Counter-Strike 或 HLTV 没有官方关联。相关商标和游戏素材归其各自权利人所有；项目中的 Rating 和 WE 是本地 Demo 分析指标。