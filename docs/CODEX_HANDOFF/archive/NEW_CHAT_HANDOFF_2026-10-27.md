# CS2 Cam 交接说明（2026-10-27）

## 交接目标

当前正式工作目录是 `C:\Users\10903\Desktop\release`。桌面端需要同步到用户指定的旧版目录：

`C:\Users\10903\Desktop\CS2-Cam-v0.1.2\CS2 Cam`

本轮只更新这个 v0.1.2 目录，不更新 0.1.5 或其他打包目录。同步前不要删除或覆盖 `resources/project/data`，其中包含用户的 SQLite、上传 Demo、POV 和录制设置。

## 当前架构

- `tools/replay_positions/`：正式 Go Demo 解析器，负责把 Demo 写入 SQLite。
- `server/`：Spring Boot 后端，使用 Controller → Service → Repository 分层。
- `web/`：Vue + Vite 前端，回放、地图、HUD、战绩和设置页面在这里。
- `electron/`：桌面壳、原生菜单、便携运行时和 IPC。
- Python 仅保留给 POV 录制、头像和维护脚本；`demoparser2_mysql.py` 是历史入口，不接回正式解析链路。
- `SQLite csdemo.sqlite3` 是统计数据唯一来源，队伍按 `match_players.team_number` 分组。

## 最近完成的界面工作

### 主题切换

- 浅色模式入口已从“设置”页移除。
- 全局页头“解析 Demo”按钮左侧新增小型太阳/月亮按钮，点击立即切换深色/浅色模式。
- 选择保存到 `localStorage` 的 `cs2-theme`，重新打开页面后恢复。
- 浅色模式已覆盖页面背景、页头、比赛侧栏、表格、设置卡片、按钮、分页和表单控件，修复了选中行黑底白字、侧栏文字过浅等问题。
- 回放 HUD、地图上的游戏状态层和 CS2 游戏画面保持原有高对比色，不跟随页面主题变白。
- 桌面端的原生标题栏按钮也会跟随主题：深色使用深色底和浅色图标，浅色使用浅色底和深色图标。

关键文件：

- `web/src/components/AppHeader.vue`
- `web/src/pages/SettingsPage.vue`
- `web/src/main.js`
- `web/src/endfield.css`
- `web/index.html`
- `electron/main.cjs`
- `electron/preload.cjs`
- `docs/design/templates/settings.md`

### 回放与地图

- 2D 地图、玩家战绩面板、HUD、回合按钮、公共进度条和 POV 预览保持在同一回放画布中。
- Nuke 使用上下层地图；点击对应地图会切换楼层并放大，动画从原位置过渡到目标位置。
- 数字键切换到对应选手视角，战绩板高亮当前玩家，进度条同步到该 POV 的时间点。
- 空格暂停/继续；回合切换沿用 Demo tick，正常购买阶段保留，技术/战术暂停可跳过并显示状态。
- 进度条包含回合分界、投掷物、C4 安装和 C4 爆炸事件；C4 HUD、地图标记和时间轴使用同一活动区域与倒计时。
- 地图会按可用空间自适应放大，左右战绩板、顶部 HUD 和底部进度条不被遮挡。
- 死亡玩家以透明状态显示；阵亡 POV 预览带遮罩；助攻、穿烟、穿墙、跳射、致盲和爆炸击杀事件保留真实解析字段。
- 烟雾、燃烧弹、手雷、闪光和 C4 使用前端绘制的平滑效果；没有可直接采样的游戏流体纹理时，不伪造为 Demo 原始画面。

### POV 录制

- POV 自动锁定使用 `tools/pov/spec_lock.js` 按局内名称调用 `spec_player`，SteamID 与 Demo 实体映射已验证。
- 多个玩家录制仍由批处理流程控制；共享 Demo 一次加载的方案尚未作为默认路径启用，修改录制流程时必须保留失败回退逻辑。
- 录制可按死亡停止的需求已明确，但需要继续验证 HLAE、音视频合并和多 POV 同步后再默认打开。
- 游戏内打开会通过桌面 IPC 定位到对应比赛 tick；当前桌面端必须重启后才能加载同步到的新资源。

## 解析失败排查

遇到 `unknown grenade model` 后的空指针时，优先检查 `tools/replay_positions` 中的武器/投掷物名称映射是否对未知模型安全回退。未知投掷物不能让 `weaponName` 返回空指针或触发 panic；应记录未知模型并继续解析。解析失败后必须回滚事务，避免留下半场比赛记录。Go 解析器修改后运行：

```powershell
cd C:\Users\10903\Desktop\release\tools\replay_positions
go test ./...
go build
```

## 验证命令

前端：

```powershell
cd C:\Users\10903\Desktop\release\web
npm run build
```

后端：

```powershell
cd C:\Users\10903\Desktop\release\server
mvn -q -DskipTests package
```

本轮已验证：`web/npm run build` 通过；`electron/main.cjs` 和 `electron/preload.cjs` 通过 `node --check`。构建警告只有大包体积提示，没有构建失败。

## 桌面端同步规则

同步到 v0.1.2 时至少更新：

- `electron/main.cjs` → `resources/app/main.cjs`
- `electron/preload.cjs` → `resources/app/preload.cjs`
- `web/dist/**` → `resources/project/web/dist/**`
- `docs/design/templates/settings.md` → `resources/project/docs/design/templates/settings.md`

同步前在 `work/` 建立带时间戳的备份，只替换上述代码和静态资源，保留 `resources/project/data`、Demo、POV、日志和录制设置。运行中的桌面端不会自动重新加载资源，用户需要完全退出并重新启动 v0.1.2 客户端后检查主题按钮和标题栏颜色。

## 继续工作优先级

1. 启动并检查 v0.1.2 重新启动后的浅色模式：页头主题按钮、原生标题栏三个按钮、比赛表格和设置页可读性。
2. 确认回放 HUD 保持深色高对比，浅色模式只改变页面容器和控件。
3. 继续验证所有地图池的自适应放大，特别是 Nuke 上下层、Mirage 网格背景和地图边界。
4. 对未知手雷模型补充 Go 解析器安全回退和真实 Demo 回归。
5. 录制逻辑继续保留失败回退，确认暂停跳过、死亡停止和一次加载多 POV 不破坏同步后再发布。

## 不要做的操作

- 不要把 Python Demo 解析器接回正式链路。
- 不要删除用户数据库、Demo、头像、POV、日志或运行时目录。
- 不要强杀 CS2、HLAE 或桌面端进程；同步前先让用户退出，或只更新未锁定的资源。
- 不要把 v0.1.2 的修复误同步到用户要求暂不更新的 0.1.5 目录。

