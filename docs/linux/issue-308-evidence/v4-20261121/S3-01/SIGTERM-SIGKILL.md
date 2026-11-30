# S3-01：SIGTERM 与 SIGKILL 后的启动安全

2026-11-30 20:11–20:13 PST。v4 候选 B（`fqapp 1.0.207-1`，源码 `360aaa63`，包 SHA256 `062e9f10…`，AOT SHA256 `0bbcf6f4…`）在隔离 X11/Openbox、软件渲染、私有 HOME/XDG/D-Bus/keyring 下验证。正常标题栏关窗已在 [A1-READ](../A1-READ/RETEST-5.md) 连续 22 次 `exit 0`；本记录只补充信号路径。

| 信号 | 结果 | 重启与读回 |
| --- | --- | --- |
| `SIGTERM` | PID 5290 退出，启动器记录 `child 5290 exit -15`。 | 同 profile 启动 PID 17161；首页恢复，书架显示 `第3章 · 共3章`，打开后为第三章正文和「全书 66.7%」。 |
| `SIGKILL` | PID 17161 退出，启动器记录 `child 17161 exit -9`。 | 同 profile 启动 PID 17509；首页恢复，书架显示 `第3章 · 共3章`，打开后仍为第三章正文和「全书 66.7%」。 |

## 证据

- SIGTERM 退出：[sigterm-exit.log](sigterm-exit.log)
- SIGTERM 后重启：[sigterm-restart.log](sigterm-restart.log) · [书架](s3-restart-shelf.png) · [第三章](s3-readback.png)
- SIGKILL 后启动：[sigkill-restart.log](sigkill-restart.log) · [首页](s3-kill-home.png) · [书架](s3-kill-shelf.png) · [第三章](s3-kill-readback.png)

`sigterm-restart.log` 同时包含该次启动 PID 17161 在后续 SIGKILL 测试中的 `exit -9`；两次退出分别对应上表，不把同一日志尾行归到 SIGTERM。

## 边界

- `SIGTERM` 和 `SIGKILL` 都是异常终止，不证明 Dart 清理、媒体释放或 Hive 优雅关闭已完成。本项只证明强制终止后下次启动可进入、资料可读回。
- 终止发生在阅读器空闲状态，没有活跃下载、离线缓存、TTS 或恢复任务。
- 未覆盖锁屏/挂起、真实资料、升级/降级或物理 Wayland/GPU；音频未接入。
- `#308` 保持 OPEN。
