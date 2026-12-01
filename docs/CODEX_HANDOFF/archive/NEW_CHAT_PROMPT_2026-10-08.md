# 新对话启动提示（2026-10-08）

你正在继续维护 `C:\Users\10903\Desktop\release` 的 CS2 Demo Show。项目现在有 Electron 单机桌面端，底层仍是 Python 解析器、Spring Boot 后端、Vue 前端和本地 MySQL。

先阅读：

1. `AGENTS.md`、`docs/STATISTICS_RULES.md`。
2. `docs/NEW_CHAT_HANDOFF_CURRENT.md`、`docs/NEW_CHAT_FILES_CURRENT.md`。
3. 修改页面前阅读 `docs/design/spec.md`、`domain.md`、`craft.md`、`design.md`、`components.md`、`templates/replay.md`。
4. 回放动画与资源修改还要阅读 `docs/REPLAY_VISUAL_EFFECTS.md`、`docs/GAME_ASSETS.md`。

最近需求已经完成，没有新指定的待办功能；根据用户下一条消息继续，不要自动把历史 POV 问题当作本次任务。必须保留大量已有的 Git 修改与未跟踪文件。

用户已经确定的要求：

- 单机 Electron 启动入口是根目录 `start-electron.bat`。前端加载 `web/dist/index.html`；本地 Spring 服务用 8091。桌面端不需要另外启动 Vite。
- 窗口改变大小时整个页面按比例缩放，不重新排列 POV、队伍面板、地图和时间轴。Electron 当前基准 1440×960，zoom 为 0.6–1.0；不要擅自恢复布局重排。
- 地图保留原坐标方向，米白细线轮廓、黄色 A/B 包点、蓝黄编号水滴；编号按本场队伍与 SteamID 固定，与卡片一致，换边/切回合不重排。
- 选手卡片采用转播 HUD，用大号地图编号代替头像，突出血量、武器、经济，保留击杀/死亡/助攻、护甲与固定道具槽。未知不能显示为真实 0。
- 地图道具必须用 CS2 游戏原有彩色物品 PNG，不能恢复上一版 Canvas 自绘罐体。卡片使用游戏 HUD SVG。资源出处见 `docs/GAME_ASSETS.md`。
- 图标已经缩小：玩家主体半径 8–10px；普通道具计时框直径 28px，C4 32px，飞行道具高度 11px。秒数在图标容器内，真实效果范围不随图标缩小。
- 投掷轨迹来自真实弹体坐标，开枪提示来自 `weapon_fire`。动画按回放 tick 推进；暂停冻结，拖动重算，不显示未来轨迹，不用直线猜测弹跳/命中。

MySQL `csdemo` 是统计唯一真实来源。身份使用 SteamID，名称使用本场 `match_players.display_name` 回退玩家名称；队伍严格按 `match_players.team_number` 分组。KDA 不可按昵称匹配。存活不能只用缺失实体的 `alive=false` 判定。

已有 10 场比赛补采了视觉事件；新解析提交统计事务后会通过独立进程自动补采。独立补采命令：

```powershell
.venv312\Scripts\python.exe replay_effects.py --all
# 指定比赛重采，可更新视觉事件，但不能清空正式统计
.venv312\Scripts\python.exe replay_effects.py --match 21
```

后端有回放缓存，补采后需重启 Electron/后端。只改前端后也要重新构建并重开 Electron。

按改动范围验证：前端 `npm run build`；后端 `mvn -q -DskipTests package`；动画 `node --test web/src/lib/replayEffects.test.js`；解析补采 `.venv312\Scripts\python.exe -m unittest discover -s tests -p test_replay_effects.py`。详细命令、实际验证范围和未解决问题见交接。

不要删除 Demo、数据库、头像、日志、`work/`、本地资源或无关修改；不要提交 `.env`、虚拟环境、依赖目录或构建输出。本轮没有创建 Git 提交或 PR。
