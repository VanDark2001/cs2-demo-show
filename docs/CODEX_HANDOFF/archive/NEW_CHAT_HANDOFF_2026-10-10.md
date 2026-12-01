# CS2 Demo Show 当前交接（2026-10-10，SQLite）

## 项目与运行目标

正式项目由根目录 Python 解析器、`server/` Spring Boot 后端和 `web/` Vue 前端组成。SQLite `csdemo.sqlite3` 是统计数据唯一真实来源，队伍严格按 `match_players.team_number` 分组。便携版为 `dist/CS2 Demo Show/CS2 Demo Show.exe` 文件夹，不启动 MySQL，不压缩，也不携带个人数据库或 Demo。

便携版使用 EXE 同目录 `data/csdemo.sqlite3`；开发默认使用根目录 `data/csdemo.sqlite3`，维护命令可用绝对 `CS2_DATABASE` 指定。旧 MySQL 文件、迁移报告、旧交接和用户已有服务保留为历史/兼容资料，不应被删除或按名称强杀。

## 当前前端行为

终末地风格主题入口是 `web/src/endfield.css`。工具栏、收藏、解析和回放按钮统一使用 `ef-button` 变体；设计依据和验收标准在 `docs/design/` 及 `docs/design/templates/replay.md`。

POV 当前采用地图左侧紧凑栏，桌面主网格约为 `270px minmax(0, 1fr)`，地图仍占主要空间。POV 卡片单列排列，完整保持 16:9 并使用 `object-fit: contain`，侧栏必要时滚动；窄屏才切到下方两列。视频名称位于底部渐变遮罩，已取消独立放大按钮。点击视频画面或按 Enter/Space 打开大画面，点击原生控制条仍交给浏览器视频控件。

播放规则：普通 2D 地图只让第一个 POV 有声音；大画面或浏览器原生全屏只让当前视角有声音；返回 2D 地图恢复第一个 POV。地图玩家标记按 SteamID 映射到对应 POV，缺少对应视频时不切换。`ReplayPage.vue` 中 `pendingVideoPlay`、`switchingOverlaySource` 和 `syncPovTransport()` 共同保证所有 POV 的 play/pause/seek 强同步，切换 POV 或大画面不会暂停；延迟完成的旧播放请求和短片结束事件不会破坏共享暂停状态。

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
