# CS2 Demo Show 交接补充 — 2026-10-13

本文件是最新状态补充。旧交接保留为历史记录，冲突时以本文件和当前源码为准。

## 工作位置与约束

- 工作目录：C:/Users/10903/Desktop/release。
- 用户明确取消 F 盘同步；仅更新当前工作目录下的便携成品。
- 遵守 AGENTS.md；页面修改前读取 docs/design/ 声明和对应模板。
- SQLite 为统计唯一来源；队伍按 match_players.team_number 分组。
- 工作区有大量既有改动，不回滚、不清库、不无故重新解析或录制。

## 最新标题编辑

MatchesPage.vue 和 FavoritesPage.vue 的比赛标题使用固定高度槽位，标题/输入框在槽内过渡。
已移除标题编辑的保存和取消按钮；Enter 或点击外部保存，Esc 撤销。比赛页 match-heading 使用 flex:1，输入框铺满可用宽度。
收藏名称与备注编辑的按钮仍保留，这是独立流程。
保留 preventScroll 聚焦及短暂过渡。仅构建通过，最新编辑行为尚未在浏览器和便携窗口实际验收，不能声称完全没有位移。

## 玩家数据面板

- 点击头像进入个人数据，点击行展开统计，展开/收缩均有过渡。
- 展开字段：狙杀、残局次数、首杀、闪光致盲、道具伤害、投掷数、多杀回合、首死。
- DemoService.java 从现有 SQLite 计算首杀、首死、道具伤害；未改数据库结构。
- 当前投掷数使用 HE/闪光/烟雾爆炸、inferno_startburn、decoy_started 事件计数，属于现有数据回退方式，并非精确 grenade_thrown 总次数；未爆炸或提前结束的投掷可能漏计。后续应优先实际投掷事件并处理缺失覆盖。
- demoparser2_mysql.py 新增 player_blind 采集；旧数据库缺少事件时显示“—”。未进行 Demo 端到端重解析验证，需检查真实字段和敌我口径。
- 当前残局次数来自 loadClutches，只统计获胜残局，不是全部残局尝试数。
- 自定义 Rating 当前加 0.20 校准值，非 HLTV 官方公式。
- A/B 分组栏显示对应比分数字，已移除卡片标题栏的本场得分。当前按 score 数组下标绑定 groupIndex，后续需核验其与真实 team_number 的对应，不能仅依赖展示顺序。

## 侧栏

team.css 中列表内部滚动且隐藏滚动条，分页保留在侧栏底部；当前高度为 calc(100vh - 52px)。禁用 workspace 滚动锚定，侧栏 align-self:start。
此处有多轮覆盖和 !important，后续应整理并实测不同窗口高度，不继续凭截图叠加高度修补。

## 同步与验证

2026-10-13 已成功运行：
- npm run build（web）
- mvn -q -DskipTests package（server，未执行 Maven 测试）
- tools/refresh_portable.py --skip-build --jar server/target/demo-show-0.0.1-SNAPSHOT.jar
- 同命令指定 --app "dist/CS2 Demo Show - No Recording Tools"

成品：
- dist/CS2 Demo Show/CS2 Demo Show.exe
- dist/CS2 Demo Show - No Recording Tools/CS2 Demo Show.exe

两份各核对当前前端 217 个文件及后端 JAR、解析器共 219 项，SHA-256 一致，无不匹配。
刷新按应用白名单复制，保留 data 和 runtime；未启动应用、未执行在线安装测试、未重新解析 Demo。
普通版 build：c4a5f041-83e6-4269-8454-eddf854dc79f
无录制工具版 build：41fc1189-4a4f-4af5-afff-82248f2d9650
后端刷新显式指定最新 Maven JAR，避免 server/.cache/electron-backend.json 指向旧构建。

## 下一轮优先验收

1. 比赛页与 POV 页长短标题：进入编辑、点击外部保存、Enter、Esc；核对槽位和页面位置，窄窗口不遮挡。
2. 切换侧栏页码、展开玩家行；确认分页固定且最后一项可完整访问。
3. 新旧 Demo 数据的投掷覆盖、致盲字段、比分队伍映射，避免未知显示为真实 0。
4. 无录制环境测试版实际在线安装 HLAE/FFmpeg，检查失败恢复和安装后检测。

## 后续存储优化

详见 docs/REPLAY_DATABASE_STORAGE.md。新解析位置默认 4 tick 采样且保留 HUD 状态变化；已有 3GB 数据库生成 511MiB 只读来源优化副本，未替换原库。干净测试包已同步新解析及新建库索引策略。

## HLAE 在线安装修复

下载改用 Electron net.fetch（支持系统代理）和流式 pipeline，3 分钟总超时，检查下载长度，断流/失败删除临时包并返回错误。8 项下载/便携回归测试通过，真实 HLAE v2.192.5 下载、解压和识别测试通过（隔离目录 .cache/hlae-install-qa/result.json）。用户关闭 Clean Test 后已刷新并核对 runtime 哈希；FFmpeg、FFprobe 和 settings 保留。用户尚需在 Clean Test 设置页点击在线安装进行 UI 验收。

## 整库清空响应优化

DemoService.clearDatabase 改为调用 DatabaseRepository.clearStatistics，不再通过 matches() 加载/计算完整比赛统计获取数量。专用连接在事务前关闭外键逐行处理和 secure_delete，允许 SQLite 全表 truncate 路径；全部相关表及序列仍在同一事务清空，失败回滚，其他新连接仍启用外键。保留任务检查、缓存/快照失效及原有 UI 确认。未删除实际数据库文件，不即时 VACUUM，空闲页后续复用。

SQLiteDatabaseTest 包括清空后结构/序列/外键验证和失败回滚，全部通过；Maven package 通过。100 万条临时位置记录（约125MiB）等价 SQL 清空测试约0.103秒、完整性通过，不等同于用户3GB实际库耗时。已同步 Clean Test，开发后台需重启加载新JAR。未触碰用户实际数据库，未修改单场删除流程。

## 录制码率与 4×

设置页和 Electron 原生菜单支持 speed=4、bitrate=auto/8/12/20/30/50 Mbps，IPC 白名单、settings.json、Electron env、Java 启动 worker 的 env 均接入。tools/record_worker.py 最终编码采用目标码率和 VBV；自动保留原编码策略，指定码率在非倍速路径也重新编码。4倍沿用 setpts 和两段 atempo=0.5 恢复正常时长。码率控制成片而非 HLAE 原始临时流。前后端构建、2项编码参数测试、5项batch capture测试和JS语法检查通过；4倍游戏实录未验收。

用户关闭程序后，已将录制码率与4倍速度改动成功同步到 Clean Test，并核对前端、Electron 主进程/runtime、录制 worker 和后端JAR哈希一致。

## 统计标签切换位移

MatchesPage.vue 统计区新增保留高度容器；analysis-slide 在 before-leave/after-enter 记录最大面板高度，防止 out-in 过渡短暂清空和短面板使页面缩短，触发浏览器滚动位置回退。前端构建通过，用户关闭程序后已同步 Clean Test 并核对前端文件哈希一致。实际窗口切换效果尚待用户验证。

## 分离安装 HLAE/FFmpeg 无视频修复

Clean Test match4 round14 两个任务日志显示 started/finished 到达真实tick，但只有audio.wav、无video.mp4，wrapper报告Capture incomplete。HLAE自带ffmpeg/readme.advancedfx.txt说明默认编码器通过hlae/ffmpeg/ffmpeg.ini的[Ffmpeg] Path读取外部程序，不读取FFMPEG_EXE。新增 recording_profile.configure_hlae_ffmpeg，wrapper录制前写入已选FFmpeg的短路径并执行-version预检查，写encoder-config.log；无视频时报清晰错误。8项profile测试及Python语法检查通过，尚未游戏端重录验证。原失败任务无法恢复视频。同步尝试因Clean Test正在运行被脚本阻止，待用户关闭后同步。

用户关闭程序后已成功同步 HLAE 编码器路径修复到 Clean Test，hlae_wrapper.py 和 recording_profile.py 哈希一致。现有工具、数据和录制输出保留；仍需重新录制验证游戏端视频输出。

## 自定义录制CFG

移除设置页及Electron菜单“隐藏手臂与武器模型”“仅显示击杀播报”开关，旧值不再由便携环境启用。新增白名单无路径参数IPC settings:open-recording-cfg，用记事本打开固定data/recording.cfg，首次创建注释示例，不覆盖已有文件。Java和Electron传播CS2_POV_CUSTOM_CFG；wrapper每次任务把用户文件复制至隔离profile/cfg/csdemo_custom_<token>.cfg，在界面视觉默认值之后、编码器与批录脚本之前exec。配置保存后下一次任务生效。前后端构建、CFG不覆盖测试及语法检查通过。

## 成片存储清理

tools/record_worker.finalize_recording 验证全部成片视频+音轨及正常时长之后，将根final.mp4改为首玩家成片硬链接并删除players/player_*/video临时目录。硬链接不可用时回退复制以兼容后端/比赛包路径。失败验证保留原始采集。4项编码/清理测试通过；用户指定round-14-9505526265000已验证并清理，成片哈希未变、根与玩家成片samefile，实际唯一视频约85.25MiB。已同步Clean Test。资源管理器仍显示两个成片路径，但NTFS共享同一份内容；不是两份存储。

## 历史文件清理精简包

另建 dist/CS2 Demo Show - Slim Clean，约802.56MiB（无个人数据或录制工具）。删除旧前端哈希文件、__pycache__/pyc、Python .lib/.h/.hpp/.pxd/.pyx/.cpp/.c开发文件及Electron default_app.asar，保留许可证和必要运行库。截图旧前端60文件共0.86MiB；Polars/Arrow等为demoparser2明确依赖，不当历史文件删除。新包运行库导入通过，前端217文件集合及哈希与当前构建一致；未做完整Demo解析/录制验收。tools/refresh_portable.py增加只清理web/dist当前构建不存在文件的步骤，避免今后同步累积哈希文件。原Clean Test保留。
