# CS2 Demo 2D 小地图交接说明

## 项目位置

`C:\Users\10903\Desktop\release`

## 当前目标

从 CS2 `.dem` 文件解析每个回合的玩家坐标、朝向、生命值和存活状态，在 Vue 回放页使用对应地图底图显示 2D 小地图。

## 技术链路

- Python：`demoparser2_mysql.py` 解析 Demo，写入 MySQL
- MySQL：`player_positions` 保存玩家位置；`rounds` 保存回合边界；`events` 保存事件
- Spring Boot：`server/src/main/java/com/csdemo/service/DemoService.java` 提供 `/api/matches/{id}/replay`
- Vue：`web/src/pages/ReplayPage.vue` + `web/src/replay.css` 绘制 Canvas 小地图
- 地图底图：`web/public/maps/*.png`

## 本轮已完成

1. 新增 2D 回放页面和 Worker。
2. 使用地图底图绘制玩家位置、朝向、生命值和死亡状态。
3. 修复解析字段：`player_steamid`、`is_alive`，避免位置表为空。
4. 后端在 `rounds` 缺失时从 `player_positions` 推导起止 Tick。
5. 修复前端中文乱码和 `AppHeader.vue` 中混入的字面量换行符。

## 关键文件

- `demoparser2_mysql.py`
- `db_schema.py`
- `server/src/main/java/com/csdemo/service/DemoService.java`
- `server/src/main/java/com/csdemo/controller/DemoController.java`
- `web/src/pages/ReplayPage.vue`
- `web/src/replay.css`
- `web/src/workers/replay.worker.js`
- `web/src/components/AppHeader.vue`
- `web/public/maps/`

## 重要操作

旧 Demo 已经解析出的空位置不会自动补齐。修改解析器后，需要重新上传或重新执行 Demo 解析，让 `player_positions` 重新写入数据。

## 验证命令

```powershell
cd C:\Users\10903\Desktop\release\server
mvn -q -DskipTests package

cd C:\Users\10903\Desktop\release\web
npm run build
```

## 当前已知限制

- 地图坐标映射目前使用通用范围，后续应按每张地图的 `pos_x / pos_y / scale` 做精确校准。
- 需要使用真实 Demo 重新解析后，回放页才会显示玩家点位。
- Git 工作区包含本轮和此前的未提交修改，新窗口禁止执行破坏性 reset/checkout。

## 新窗口第一步

先读取：`AGENTS.md`、本文件、`docs/STATISTICS_RULES.md`、`docs/PROJECT_MAP.md`，然后检查数据库中：

```sql
SELECT COUNT(*) FROM player_positions;
SELECT MIN(tick), MAX(tick) FROM player_positions WHERE match_id = ?;
```

如果数量为 0，先重新解析 Demo，再继续调试前端。
