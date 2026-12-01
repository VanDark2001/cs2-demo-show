# CS2 Demo Show｜当前事实源交接

更新时间：2026-11-29（Asia/Hong_Kong）

## 1. 项目目标与边界

CS2 Demo Show 是本地 Counter-Strike 2 Demo 分析、2D 回放、POV 录制和统计工具。SQLite `csdemo.sqlite3` 是统计唯一真实来源；队伍严格按 `match_players.team_number` 分组。正式上传解析链路是 Go，Python 只用于 POV 录制、头像和维护。

当前工作目录：`C:\Users\10903\Desktop\release`。

## 2. 架构

- `tools/replay_positions/`：Go Demo 解析器，正式上传直接写 SQLite；解析器改动后运行 `go test ./...` 和 `go build`，并对照 `docs/GO_PARSER_MIGRATION.md`。
- `server/`：Spring Boot 后端，Controller → Service → Repository；统计逻辑和 SQL 不放 Controller。
- `web/`：Vue + Vite 前端，比赛、玩家、地图、武器、设置、收藏和回放页面。
- `electron/`：桌面壳、preload、便携运行时、原生菜单和 IPC。
- Python：`tools/pov/` 录制、`record_worker.py` 合并校验、头像与维护脚本；`demoparser2_mysql.py` 仅保留历史回归入口。
- `data/csdemo.sqlite3`：开发数据；便携端使用各自 `resources/project/data/csdemo.sqlite3`。

## 3. 统计口径

正式规则见 `docs/STATISTICS_RULES.md`。关键约束：

- K/A/D 顺序为击杀、助攻、死亡。
- ADR 使用正式回合和有效伤害，同回合同受害者最多贡献 100 点。
- 高光为同一正式回合至少 3 杀；残局为进入 1vX 后赢下回合。
- 评分和 WE 是项目自定义指标，不标为 HLTV 官方指标。
- 未知数据显示“—”，不能把缺失字段伪造成 0。
- 投掷数目前按现有投掷事件统计；闪光致盲依赖 `player_blind`，旧数据库没有该事件时显示“—”。

## 4. 当前前端行为

- 比赛页：卡片点击展开玩家详情，头像点击进入玩家个人数据；A/B 组标题显示比赛得分；标题编辑使用固定占位槽，Enter/点击外部保存、Esc 撤销。
- 比赛标签切换保留统计区域高度，减少左侧比赛列表随内容高度变化而上下跳动。
- 侧栏分页固定，列表内部滚动且隐藏滚动条；不要继续叠加高度修补，修改前先在不同窗口高度实测。
- POV 页面：比赛标题编辑使用固定占位槽；收藏、回放、公共时间轴、地图标记和全屏保持已有同步规则。
- 玩家展开统计包括狙杀、残局次数、首杀、闪光致盲、道具伤害、投掷数、多杀回合和首死。
- 录制设置移除“隐藏手臂与武器模型”和“仅显示击杀播报”两个独立开关；新增固定 `data/recording.cfg` 的“打开录制 CFG”。CFG 在下一次录制复制到隔离 profile 并执行。

## 5. POV 录制与环境

- HLAE、FFmpeg、FFprobe 可在便携设置页在线安装或选择本机路径。
- HLAE 的 FFmpeg 连接通过 `tools/pov/recording_profile.py` 写入 HLAE 目录下的 `ffmpeg/ffmpeg.ini`；只设置 `FFMPEG_EXE` 不足以让 HLAE 默认编码器工作。
- `tools/pov/hlae_wrapper.py` 录制前检查 FFmpeg，写入 `encoder-config.log`；无视频时保留诊断素材并返回明确错误。
- 处理速度支持 1×、2×、4×；`record_worker.py` 对倍速缩短的音视频按 Demo tick 区间恢复时长。
- 码率支持自动、8、12、20、30、50 Mbps，最终合并编码时生效。
- 成片验证音轨、视频轨和时长通过后，`finalize_recording` 删除原始 `video/` 和 `audio.wav` 临时素材，并尽量用硬链接让根 `final.mp4` 与玩家成片共享内容；验证失败不清理。

## 6. 数据库体积

逐 tick 位置记录曾使数据库达到约 3GB。`replay_positions.py` 当前在写入前每 4 tick 保存一次，并保留 HUD 状态变化和每玩家首尾帧；精简索引。`tools/compact_replay_database.py` 可生成新副本，不能覆盖源库。

已知实测：约 3.01GB → 511MB，位置记录约 1053 万 → 266 万，非位置数据哈希一致。实际回放视觉效果仍需验收。

## 7. 便携版

便携刷新脚本：

```powershell
python tools/refresh_portable.py --app "dist/CS2 Demo Show - Clean Test" --skip-build --jar server/target/demo-show-0.0.1-SNAPSHOT.jar
```

脚本会复制当前白名单，并清理 `web/dist` 中不属于当前构建的旧哈希文件；不会删除便携 `data`。刷新前关闭程序和录制任务。

当前成品目录曾使用：`dist/CS2 Demo Show`、`dist/CS2 Demo Show - No Recording Tools`、`dist/CS2 Demo Show - Clean Test`、`dist/CS2 Demo Show - Slim Clean`。Slim Clean 是清除历史前端、缓存和开发文件的测试包，约 803MB，不含个人数据和录制工具。

## 8. 常用命令

```powershell
cd tools/replay_positions; go test ./...; go build
cd ../../server; mvn -q -DskipTests package
cd ../web; npm run build
cd ..; .venv312/Scripts/python.exe -m unittest discover -s tests -p "test_*.py"
node --check electron/main.cjs electron/preload.cjs
node --test electron/*.test.cjs
```

## 9. 当前未完成或需谨慎

- Clean Test 的实际 HLAE 4× 录制仍需端到端验证。
- 新建 CFG、码率、FFmpeg ini、成片清理需要真实 Windows 重录验证。
- 位置降采样需要视觉回放验收，特别是高速移动、投掷轨迹和窄时间区间。
- 多机、干净 Windows、Win10、完整 CS2/HLAE/Demo 版本、签名和大体积比赛包未全面验收。
- 保留无关用户修改；不要执行强制 reset、清库、删除媒体或批量覆盖便携 data。

## 10. 新会话工作顺序

先读 `AGENTS.md`、本文件、`docs/CODEX_HANDOFF/VALIDATION_MATRIX.md`；若改 Vue，再读 `docs/design/` 全套及对应模板。先检查 git diff 和运行状态，再做最小改动。完成后运行适用构建和测试，最后才刷新便携版或整理交接。
