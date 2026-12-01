# CS2 Demo Show 新对话交接（2026-10-09，便携文件夹版）

## 用户目标与当前交付

工作区 `C:\Users\10903\Desktop\release`。用户要先有完整功能的小成品，包括自动生成新 POV，并接受 CS2、Steam 的额外安装/配置。最新要求是**先成文件夹，不制作新的压缩包，继续维护项目源码**。最后一条请求为整理新对话文件，已整理并同步日期版与 CURRENT，等待后续具体需求。

可运行成品：`dist/CS2 Demo Show/CS2 Demo Show.exe`，约 1853 MiB。该完整文件夹已从独立构建缓存移动到固定位置，并用已验证 JAR/前端产物执行应用刷新。当前文件夹没有用户 `data`；首次运行自行创建。此前生成的 ZIP 仅为历史构建，后续默认不压缩。

源码仍在根项目。成品中的 `resources` 是生成副本，不应当作主要编辑位置。关闭便携版和录制任务后：

```powershell
.venv312/Scripts/python.exe tools/refresh_portable.py
```

会独立构建后端、构建前端，然后只刷新应用白名单文件，保留 `data` 和内置运行时；发现成品进程运行时停止更新，不主动终止进程。`--app` 可换目标。修改运行时版本或 Python 依赖需完整重建新文件夹；Go 导出器源码修改后需先重新编译 EXE。详见 `docs/PORTABLE_BUILD.md`。

## 项目规则

正式组成：根 Python 解析器、`server/` Spring Boot、`web/` Vue/Vite、`electron/` 桌面壳、本地 MySQL。MySQL `csdemo` 是正式统计唯一真实来源；便携版用同名独立库，无需改用 SQLite。队伍严格按 `match_players.team_number`，身份按 SteamID，本场显示名称优先 `match_players.display_name`，未知不填 0。口径见 `docs/STATISTICS_RULES.md`。

后端 Controller → Service → Repository，SQL/统计不能回 Controller。后端修改运行 Maven package；前端修改运行 npm build。开始修改页面前阅读 `AGENTS.md`、`docs/design/spec.md`、`domain.md`、`craft.md`、`design.md`、`components.md` 和对应模板；规则不足先补设计声明。

保留大量已有 Git 修改和未跟踪文件。不执行破坏性 Git 操作，不清理用户数据库、Demo、头像、视频、收藏、配置、work 或在用缓存。不提交 `.env`、虚拟环境、依赖、数据库、日志、target、dist 或媒体。本轮未提交、未创建 PR。

## 便携运行架构

内置 Electron、Java 17、官方嵌入式 Python 3.12.10 及已验证解析依赖、SQLite、Go 兼容坐标 EXE、HLAE 2.192.5、FFmpeg/FFprobe。CS2 与 Steam 由用户安装；启动时自动扫描 Steam 注册表和库目录识别 CS2，失败时才通过原生「POV 录制设置」菜单选择，媒体工具默认内置且可另选。

`electron/portable-runtime.cjs` 自动挑选独立 loopback 端口，生成随机 root/app 数据库凭据，初始化自有库，验证 `@@datadir` 归属，启动后端并在退出时只关闭自有进程。凭据、设置、数据库、Demo、视频、桌面存储及日志归 `data`。不读取开发 `.env`，不操作开发机正式数据库。

MySQL 原生程序不支持部分中文路径，使用临时 ASCII junction 别名访问真实数据/运行时；HLAE 录制输出及隔离 profile 同样使用兼容路径。退出只移除别名，不删除目标。`tools/portable_database.py` 在数据目录移动后仅重定位自有 uploads 内的 Demo 路径并清缓存，不重算统计。

后端按环境变量区分 codeRoot/dataRoot，使用内置 Python、Go 导出器和系统 PowerShell 完整路径；每次录制读取 `data/settings.json`。`electron/preload.cjs` 仅向前端暴露选定的本地 API 地址。桌面退出前查询 `/api/desktop/activity`，解析/上传/比赛包/录制在运行时提示等待或中断，取消退出保留窗口。

## 开发入口与状态指针

开发入口为 `start-electron.bat`，依赖本机开发环境和开发数据库；便携 EXE 使用自身运行时、独立数据库与动态端口，两者不同入口。桌面通过 file 协议加载 dist，不需要 Vite。

`electron/backend-build.cjs` 在新的 `server/.cache/electron-builds/<UUID>` 构建，成功才更新 `server/.cache/electron-backend.json`，避免 Windows 锁定运行中 target JAR。构建成功不表示已复用的开发服务更新到新 JAR；不要覆盖在用 JAR 或清理在用缓存。

当前便携目录指针为 `.cache/portable-build-latest.json`。已验证并复制到成品的 JAR 来自 `server/.cache/portable-validation-2/demo-show-0.0.1-SNAPSHOT.jar`。开发后端 JAR 指针可能另指向一次独立构建，实际以指针内容为准。

旧交接的 8091/8092/5174、PID 和比赛数只是历史快照，本次整理不重新确认其运行状态。便携版端口动态分配。操作前实时核对端口、命令行、可执行文件路径与任务；不能沿用历史 PID 或按名称强杀 Java/MySQL/CS2。本次整理没有启动游戏、重启开发服务或重新写正式统计。

## 必须保留的业务行为

- 回放：Electron 1440×960 基准整体等比缩放，zoom 0.6–1.0，不擅自重排模块；固定五槽 HUD/稳定编号，高亮整卡选择，地图不拉伸。加载只在固定 112×38px 倒计时框，错误占固定状态区，切回合不挤动面板。
- 阶段：`freezeEndTick == startTick` 合法，缺失返回 null，不补 15 秒。历史 Ancient 比赛 2 第 1 回合两者为 1182。历史获胜阵营用 `scoreTimeline[].side`，CT 蓝/T 黄，不随当前换边翻转。
- 坐标：旧 demoparser2 的 11 位截断造成九人缺坐标，`replay_positions.py` 检查覆盖并回退 demoinfocs 导出器，失败回滚；便携 EXE 无需 Go 或 Go 源码。正式历史比赛 22 已修复十人、42 回合、714,901 行，正式统计未重算，勿无故重跑修复。
- 雷达/资源：十张真实 1024px 底图，与地图徽章分开；Anubis 已补、Train 已校准，未知地图明确提示。游戏 PNG 用于地图道具，HUD SVG 用于卡片/击杀；真实 grenade_trajectory/weapon_fire 按 tick 推进，不生成未来点。
- 录制：隔离个人配置，USRLOCALCSGO、独立 CFG、禁用 Steam 云回写/HLAE 保存；1920×1080。Steam 需运行，普通 CS2 要手动退出。按精确 SteamID 锁定第一人称，共同起止区间，死亡固定本人而非切队友。身份、tick、完成标志和音视频时长校验后才发布。
- HLAE 修复：短路径只缩短 DLL 所在目录，必须保留 `AfxHookSource2.dll` 名称，否则 HLAE 内部模块查找及 FFmpeg 路径失败。单人录制也发布公共 `final.mp4`；捕获写 `capture.log`、Java 写 `render.log`，避免日志互相覆盖。
- 播放/收藏：共同 start tick 为时间零点；旧短片末帧保留，不暂停其他 POV/共享时钟。收藏按比赛/回合/无序 SteamID 集合去重，保留名称备注，属于各自桌面/浏览器本地存储。
- 比赛包：新 `.csdemo` 不含 Demo；比赛页带整场数据及全部已完成 POV，收藏页带本场数据/名称备注及所选回合/SteamID 的已完成 POV。重复导出和全部已生成后的重录保留入口并二次确认。接收方生成新 POV 仍需原 Demo。
- 包导入：ZIP + manifest + 白名单 NDJSON/媒体，校验路径/大小/关联/摘要，事务重映射 ID，失败回滚，只清本次文件；重复包不覆盖统计/备注或重复媒体。旧包含 Demo 的版本 1 包仍兼容。

## 已完成的验证及证据

便携开发阶段实际执行：Java 14 项、JS/Electron/录制逻辑 36 项、Python 24 项通过；独立 Maven package、npm build 通过。前端 ECharts 大 chunk 提示仍在。

本机 Windows 11、仅系统 PATH 下：EXE 自动独立建库、渲染器实际 API 访问及正常退出通过。真实「超长加时.dem」解析 10 人、42 回合，统计/2D 回放可读；Tw1st_zZ 第一回合 1178–6084 tick 完整 POV 约 76.66068 秒，1920×1080，视频/音频齐全且桌面可显示。比赛包导出/重复导入通过；中文/空格数据移动后 Demo/POV 可读。整个程序目录改成中文/空格后，页面 API、已有 POV、localStorage 持久化通过。

证据目录 `.cache/portable-builds/f64205e2-feaf-47ab-91c2-aa4508363f25/`：
- `portable-acceptance.json`：真实隔离链路结果 `passed`，其中 appDirectory 为移动前历史路径，当前成品看 latest 指针。
- `验收 数据-9235888e-24b8-454a-8906-5d010e742f72-移动后/`：测试数据库/Demo/POV、`desktop-smoke.json`、`desktop-replay-smoke.png`。
- 此前 ZIP CRC/摘要验收记录保留，但 ZIP 不作为当前交付入口。

随后已将成品移动到 `dist/CS2 Demo Show`，实际运行 `refresh_portable.py --skip-build --jar server/.cache/portable-validation-2/demo-show-0.0.1-SNAPSHOT.jar` 成功。刷新与整理阶段没有重新进行全套解析、实录或包往返，不重复宣称多机/全 Demo 覆盖。

## 限制与继续工作

当前已完成本机可运行的小成品，继续功能修改等待用户指示。尚未完成干净 Windows 虚拟机、多机、Windows 10、所有 CS2/HLAE/Demo 版本兼容验收，未做签名、自动更新、跨 MySQL 大版本迁移。旧 NSIS 路线仍依赖外部环境，不代表本便携版。

多层雷达只用默认层；历史地图版本匹配、新增地图包点校准、极窄布局、8GB 超大实包仍未全面验证。旧截短 POV 需重录补画面；新无 Demo 包不能直接新录。运行时缓存不要无故清理。

详细文件及命令见 `docs/NEW_CHAT_FILES_CURRENT.md`，使用说明见 `docs/PORTABLE_QUICK_START.md`，构建/刷新见 `docs/PORTABLE_BUILD.md`，版本范围见 `docs/PORTABLE_RELEASE_2026-10-09.md`。2026-10-08 日期版保留历史，本组 2026-10-09 日期版与 CURRENT 同步。
