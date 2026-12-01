# CS2 Demo Show｜验证矩阵

更新时间：2026-11-29

| 范围 | 命令 | 要求 |
|---|---|---|
| Go 解析器 | `cd tools/replay_positions; go test ./...` | 解析器测试通过 |
| Go 编译 | `go build` | 生成解析器成功 |
| 后端 | `mvn -q -DskipTests package` | Spring Boot JAR 成功 |
| 前端 | `npm run build` | Vite 构建成功 |
| Python | `.venv312/Scripts/python.exe -m unittest discover -s tests -p "test_*.py"` | 维护/录制测试通过 |
| Electron | `node --check electron/main.cjs electron/preload.cjs` | 语法通过 |
| Electron | `node --test electron/*.test.cjs` | IPC、便携启动、下载测试通过 |
| 便携刷新 | `python tools/refresh_portable.py ...` | 目标关闭，白名单同步 |

## 不能替代实测的构建结果

构建通过不代表 HLAE、CS2、Steam、FFmpeg、FFprobe 联动成功；下载测试不代表用户网络成功；SQLite 完整性检查不代表位置降采样后的回放视觉无差异；前端哈希一致不代表真实窗口滚动、全屏、标签切换和视频音频行为已验收。

## 实机验收清单

1. 启动 Clean Test，确认设置页显示 CS2/HLAE/FFmpeg/FFprobe 路径。
2. 打开 `data/recording.cfg`，写入安全 CFG，生成单玩家单回合 POV，确认下一次任务生效。
3. 选择 4× 和自动码率，确认 `final.mp4` 有视频轨和音轨，时长接近 `(endTick-startTick)/64`。
4. 选择指定码率，确认输出文件大小和 FFmpeg 日志目标参数。
5. 任务完成后确认原始 `video/` 和 `audio.wav` 被清理；失败任务保留素材。
6. 关闭便携端再刷新，确认数据库、Demo、POV 和 settings 未被覆盖。
7. 清空数据库测试耗时、回滚和重新解析；不要在唯一数据库上做无备份实验。
