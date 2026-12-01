# CS2 Demo Show 新对话交接（2026-10-08）

## 工作区与规则

目录：`C:\Users\10903\Desktop\release`。组成：根目录 Python 解析器、`server/` Spring Boot、`web/` Vue/Vite、`electron/` 桌面壳、本地 MySQL。

MySQL `csdemo` 是统计唯一真实来源；队伍严格按 `match_players.team_number` 分组。SteamID 是身份，本场展示名优先 `match_players.display_name`。正式统计规则在 `docs/STATISTICS_RULES.md`，后端维持 Controller → Service → Repository，不把 SQL 放回 Controller。

修改前端前读取 `AGENTS.md`、`docs/design/spec.md`、`domain.md`、`craft.md`、`design.md`、`components.md` 和对应模板；回放模板为 `docs/design/templates/replay.md`。先补设计声明再实现新视觉要求。

工作区有大量历史修改和未跟踪文件，包括 Electron、回放组件、资源、POV 工具。不要恢复文件、执行破坏性 Git 操作或删除本地资源。本轮没有创建提交或 PR。不要提交 `.env`、Demo、头像、数据库、日志、虚拟环境、node_modules、target、dist。

## 用户已确认的产品方向

用户要求单机 Electron 用户端；窗口变窄时整个页面按比例缩放，模块位置不改变。地图优化参考游戏雷达：细轮廓、黄色 A/B 包点、蓝黄两队编号水滴、保留烟雾和炸弹。卡片参考电竞转播 HUD，头像可用玩家编号替代。

最近一次反馈是地图图标偏大且要用游戏内资源。这一轮已缩小标记并换用游戏原始物品图。此前自绘的金属罐体实现已经移除，不要恢复。当前没有额外明确功能待办，下一次根据用户的新消息决定任务。

## Electron 启动与整体缩放

- 启动：双击根目录 `start-electron.bat`，或在根目录执行 `cmd /c start-electron.bat`。脚本初始化数据库、构建后端和前端、检查 Electron 依赖并启动应用；失败保留窗口显示错误。
- Electron 通过 `file://` 加载 `web/dist/index.html`，不需要另起 Vite。后端默认 8091，缺少可用服务时自动启动本地 JAR；退出仅停止 Electron 自己启动的服务。
- 仍需要本地 Java、MySQL、Python 与配置；桌面壳并没有把 MySQL/Spring 替换为内嵌数据库。
- `web/vite.config.js` 使用 `base: './'`；`router/index.js` 在 file 协议下使用 hash history；`presentation.js` 的 `assetUrl` 处理相对资源，file 协议 API 指向 `http://127.0.0.1:8091/api`。这些设置用于避免黑屏，不能改回绝对 `/assets` 路径。
- `electron/main.cjs` 基准 1440×960，zoom 为 `max(0.6,min(1,width/1440,height/960))`。此前用户明确拒绝重新排列布局，只接受整体等比例缩放。
- Electron 打包配置已包含 `replay_effects.py`。本轮没有执行安装包打包或完整安装验收。

## 已有数据修复与当前口径

- 武器清理 5E 前缀和特殊后缀，图标/文字共用 `weaponKey`、`weaponAsset`、`weaponName`。支持 AK-47、Glock-18、骷髅匕首、弯刀和 Zeus X27 等名称；旧库存含 skeleton knife 时可恢复刀具图标。正式统计仍合并刀具变体。
- 回放 K/D/A 从 SteamID 查询真实击杀、死亡、助攻，避免昵称与本场名称不一致导致长期为 0。卡片分别标明击杀、死亡与助攻，不可混淆 K/A/D 顺序。
- 后端保留真实 `round_freeze_end`；技术暂停导致冻结时间超过 30 秒时不能用固定短窗口覆盖。前端优先使用后端 tick。
- 当前回合的死亡事件与已知 health≤0 用于判断阵亡；缺失实体暂时报告 alive=false 不应直接把仍存活玩家标为阵亡。Caramelmkm 是先前具体案例。
- 合并位置字段一次解析，缺失 X/Y 使用最近有效坐标，避免旧方案反复全 Demo 原生解析导致内存压力。该缓解不代表所有原生 0xC0000005/堆损坏都已根治。

## 当前地图与玩家卡片

### 地图

`web/src/lib/replayRadar.js`：原雷达坐标不变，缓存离屏轮廓，黄色 A/B 高亮。包点配置覆盖现有真实雷达：Mirage、Inferno、Dust2、Ancient、Cache。

编号按本场 team_number 2/3 与 SteamID 排序固定为 1–9、0；阵营换边只改变蓝/黄色。尖端随 yaw 转动，数字保持正立。默认只显示编号，悬停查看名称/血量，未知血量显示未知；阵亡弱化且有叉号，选中/悬停有轮廓。

### 卡片

`ReplayPlayerCard.vue` 使用阵营色边框、编号身份牌、大号 HP、武器剪影、经济、独立击杀/死亡/助攻、护甲和六格道具。编号不是 SteamID，SteamID 在悬停标题中。没有伪造头像。未知 HP/护甲显示破折号。

两侧仍为标题加五个等高槽，长昵称省略且可悬停，库存变化不撑高卡片。真实页面已检查卡片 scrollHeight/clientHeight、scrollWidth/clientWidth，无溢出。

### 游戏资源及紧凑尺寸

- 地图：`web/public/weapons/*.png`，来自 CS2 Panorama base_weapons 彩色物品资源；不再自绘道具。
- 卡片与击杀提示：`web/public/weapons-flat/*.svg`，来自游戏 equipment/HUD 图标。护甲及部分武器的 SVG 内容已与本机 VPK 核对；彩色 PNG 与本地提取输出逐字节一致。
- `gameIcons.js` 仅按已知透明边界裁取原图显示，不改变原图颜色或比例；PNG 失败回退游戏 HUD SVG。
- 玩家主体半径 8–10px；普通计时容器 28px、C4 32px、飞行道具 11px。相比上一版计时框 40/48px 缩小约三成；水滴尖端与开枪提示同步缩短。
- 烟雾/燃烧真实范围没有缩小。水滴、计时容器和枪口提示是页面元素，不冒充游戏原始资源。
- 详细出处和包路径见 `docs/GAME_ASSETS.md`。

## 真实投掷轨迹、道具计时与开枪提示

`replayEffects.js` 解析当前回合事件；烟雾、燃烧、闪光、高爆、诱饵、C4 的秒数显示在紧凑图标内部；到期、烟雾提前结束、拆弹、爆炸会移除图标。C4 安放后顶部显示状态，实际倒计时在 C4 图标中。

`grenade_trajectory` 保存真实弹体采样点，四 tick 一点并保留末点，前端插值显示短尾迹和移动图标，保留弹跳折线。不展示当前 tick 后的路径，不用投掷者与落点连线冒充真实轨迹。开枪由 `weapon_fire` 触发短暂闪光和朝向提示；刀/投掷物事件被过滤，不虚构命中坐标。

效果使用回放 tick，不使用独立墙钟；暂停冻结，拖动/切回合重算。缺少轨迹或开枪流时显示缺项提示，仍保留已有落点效果。说明见 `docs/REPLAY_VISUAL_EFFECTS.md`。

## 补采脚本与数据库范围

新文件 `replay_effects.py`，当前 `VISUAL_VERSION=2`。适配解析器实际字段 `grenade_entity_id`，兼容旧 `entity_id`；丢弃 NaN 和正式开始前的坐标，按实体/投掷者/类型与时间间隔分段。

仅替换 events 表中的额外视觉流：weapon_fire、grenade_thrown、高爆/诱饵事件、grenade_trajectory、replay_effects_ready。不会修改 kills、damages、match_players、队伍或比分。

`demoparser2_mysql.py` 在正式统计事务提交后，以独立子进程调用补采，避免可选视觉解析的原生崩溃回滚已保存比赛；单场超时 240 秒。`--all` 按版本标记跳过已完成场次，逐场隔离；需要强制重采用 `--match ID`。

本轮已有 10 场比赛成功补采：1、2、3、5、9、10、16、17、20、21；全部核实同时存在轨迹与 weapon_fire 行。该结果针对当时本地数据库，不保证以后新增 Demo 或每个旧 Demo 都支持这些字段。

后端缓存回放响应，补采后重启 Electron/后端才会刷新；不需要重新解析整场统计。脚本会读取本地 .env，文件和凭据不可写入交接或提交。

## 最新已执行验证

- 前端 `npm run build` 通过，原有大 chunk 提示仍在，不影响构建。
- `node --test web/src/lib/replayEffects.test.js`：5 项通过，覆盖弹跳/未来点、到期、实体复用、缺失坐标、刀/道具过滤及拆弹终止。
- Python 补采单元测试 2 项通过；解析器与补采脚本语法编译检查通过。
- 真实 localhost API/浏览器回放：比赛 21 第 3 回合；18530 tick 飞行轨迹、18704 tick 烟雾/燃烧计时与开枪闪光；暂停截图一致，控制台无错误。
- 最新游戏图标改动重新构建并在真实回放中检查：图标缩小、游戏原图加载、HUD 资源加载均正常。
- Electron extraResources 中的 Python 文件存在性和 package.json 已检查。
- 最新这两轮视觉修改没有改后端 Java，未因此重复 Maven 构建；不要把旧交接的 Maven 成功当作当前后端全量回归。

预览文件（被 Git 忽略，可用于理解当前效果）：

- `.cache/replay-game-icons-preview.png`：最新小图标与游戏资源。
- `.cache/replay-effects-preview.png`：上一版较大自绘图标，仅用于对比。
- `.cache/replay-trajectory-preview.png`：上一版轨迹预览，仅用于对比。

## 未解决与验收范围

- 历史 POV/HLAE 自动锁定问题未在本轮处理：5E Demo 导出可能停在自由视角，之前日志 observedIndex() 为 -1。若用户继续该问题，检查 observer target/userid/SteamID 映射，勿盲调时间点。不要宣称最新视觉改动解决了 POV 录制。
- 某些雷达文件（Nuke、Overpass、Anubis、Train、Vertigo）曾发现是地图标志，尚不是有效 2D 底图；当前黄色包点只配置五张真实底图。扩展这些地图需要真实雷达与校准，不能硬画包点。
- 缺失实体的血量/坐标仍可能未知；不可把未知当 0，或凭空生成位置。
- 核心原生解析崩溃仍需根据实际 Demo 和 `.cache/parser-failures/` 日志诊断；本轮没有重新执行所有 Demo 的完整统计解析。
- 最新结果已构建；用户仍需重开 Electron 才会加载新 dist。新交接不得承诺用户当前已经重启或看到最新版本。
- 整体缩放下最低 zoom 0.6、最大 1.0 是当前实现，不是无限尺寸自适应；若用户反馈极小/超大窗口，按其新需求讨论调整。

## 验证与启动命令

```powershell
Set-Location C:\Users\10903\Desktop\release
.venv312\Scripts\python.exe -m py_compile demoparser2_mysql.py replay_effects.py
.venv312\Scripts\python.exe -m unittest discover -s tests -p test_replay_effects.py
node --test web/src/lib/replayEffects.test.js
node --check tools\pov\batch_capture.js

Set-Location web
npm run build
Set-Location ..\server
# 修改后端后必须运行
mvn -q -DskipTests package
Set-Location ..
cmd /c start-electron.bat
```

不要关闭不属于当前测试的 Java/Electron/MySQL 进程。临时 Vite 验证进程已结束；用户自己的后端服务未清理。
