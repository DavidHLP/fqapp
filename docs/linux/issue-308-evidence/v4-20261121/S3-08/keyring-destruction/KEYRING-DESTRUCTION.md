# 删除与损坏 keyring 的 fail-closed 与恢复读回

2026-11-30 22:24–22:29 PST。**S3-08 的“删除/损坏 keyring”子项 verified（限隔离 X11、合成密码 keyring）**：删除整个 keyring 目录或破坏 `login.keyring` 后，应用拒绝进入首页并显示「无法读取本地数据」，28 个加密箱在故障前后 SHA256 一致；恢复同一 keyring 基线后，书架读回 `2/3`、第二章正文与「全书 33.3%」。

## 环境与包

- 受验包 `fqapp 1.0.207-1`，源码 `360aaa63`，包 SHA256 `062e9f10…`，AOT `0bbcf6f4…`；与 [A1-READ](../../A1-READ/RETEST-5.md) 同一包，`pacman -Qkk fqapp` 229/0。
- 容器 `fqapp-308-s308lock`，镜像 `sha256:645629bd9cb7368118edca0dafe8acd93e0d70775aa9eec89547ac19fc718e53`；无网络、`cap-drop ALL`、私有 HOME/XDG、私有 D-Bus、私有非空密码 keyring、GTK X11、Xvfb `:88` + Openbox、Mesa 软件 OpenGL。
- 资料为合成三章本地书及批量合成书架记录；keyring 为测试密码 keyring，不是真实 PAM 登录 keyring。
- 基线为 28 个 `*_enc.hive` 的稳定 SHA256 清单（[s308-clean-before.sha256](s308-clean-before.sha256)），keyring 基线为 [s308-keyring-clean-baseline.sha256](s308-keyring-clean-baseline.sha256)。根目录另有 `user.keystore`；`login.keyring` 实测 1,366 B、`user.keystore` 207 B，均为 0600。
- 书架/书卡的 GUI 激活使用 AT-SPI `org.a11y.atspi.Action.DoAction`（可访问性动作），不依赖像素点击；截图仍取自同一 Xvfb framebuffer。

## 删除 keyring

| 阶段 | 操作 | 结果 |
| --- | --- | --- |
| 故障注入 | 停止唯一 keyring daemon、删除整个 `$XDG_DATA_HOME/keyrings`、建立空 0700 目录，以同一测试密码启动一个 daemon | daemon 启动；应用未进入首页，显示「无法读取本地数据 / 请检查设备可用空间后重试。」（[截图](deleted-error.png)） |
| 加密箱保全 | 对 28 个 `*_enc.hive` 重算基线 | **28/28 OK**（[检查输出](s308-clean-deleted-check.txt)）；未加密 `.hive` 0，`.unreadable-*` 0 |
| 关闭 | 标题栏 × | launcher `child 9702 exit 0`（[日志](launch-clean-deleted.log)） |
| 恢复 keyring | 停止 daemon、恢复 keyring 基线、以同一密码重启 daemon | daemon 正常解锁；启动新进程 |
| 读回 | 书架 → `chinese-tts-three-chapters` → 第二章 | 书架 `2/3`（[截图](deleted-restored-shelf.png)）；第二章正文与「全书 33.3%」（[截图](deleted-restored-chapter2.png)） |
| 再次关闭 | 标题栏 × | launcher `child 9958 exit 0`（[日志](launch-clean-restored.log)） |

删除 keyring 后没有任何加密箱被改写或隔离；应用没有把缺失密钥当成空资料继续写。恢复基线 keyring 后，同一 profile 可读回原书架与进度。

## 损坏 keyring

在完成上一段读回并正常关闭后，重新建立 28 箱基线（[s308-clean-b1.sha256](s308-clean-b1.sha256)），然后：

| 阶段 | 操作 | 结果 |
| --- | --- | --- |
| 故障注入 | 恢复 keyring 基线，把 `login.keyring` 前 64 字节改写为随机字节，停止后仅启动一个 daemon | daemon 日志明确 `keyring was in an invalid or unrecognized format: …/login.keyring`（[日志](keyring-clean-corrupt.log)） |
| 应用行为 | 启动应用 | 未进入首页，显示同一「无法读取本地数据」错误页（[截图](corrupt-error.png)） |
| 加密箱保全 | 对 B1 的 28 个加密箱重算 | **28/28 OK**（[检查输出](s308-clean-corrupt-check.txt)）；未加密 `.hive` 0，`.unreadable-*` 0 |
| 关闭 | 标题栏 × | launcher `child 11547 exit 0`（[日志](launch-clean-corrupt.log)） |
| 恢复 keyring | 恢复 keyring 基线并重启单一 daemon | daemon 正常解锁 |
| 读回 | 书架 → 书卡 | 书架 `2/3`；第二章正文与「全书 33.3%」（[截图](corrupt-restored-chapter2.png)） |
| 最终关闭 | 标题栏 × | launcher `child 11807 exit 0`（[日志](launch-clean-final.log)） |

损坏的是 keyring 文件而不是 Hive 加密箱；产品选择拒绝读取并保持原资料，没有生成明文或 `.unreadable-*` 隔离文件。恢复基线 keyring 后仍能读到故障前的书架与 33.3%。

## 判定与边界

- **verified**：删除 keyring、损坏 keyring 两种故障下 fail-closed；28/28 加密箱字节不变；0 明文、0 quarantine；恢复同一 keyring 基线后可读回 `2/3` 与 33.3%；两次故障注入后的关闭均为 `exit 0`。
- **不能外推**：这是合成密码 keyring，不是真实 PAM 登录 keyring；没有覆盖用户在系统解锁提示框中输错/取消、keyring 在活跃写入中被删除/损坏、并发实例、磁盘满、物理桌面或音频。
- 删除 keyring 意味着原密钥不可恢复；本报告只证明产品拒绝使用缺失/错误密钥并保全加密箱，不证明可以从零恢复已丢失的密钥。
- `keyring-clean-deleted.log` 和 `keyring-clean-corrupt.log` 中的 “item already registered” 警告来自测试 keyring 的 `user.keystore` 与 daemon 重启组合；它们不是产品失败，应用行为以错误页和加密箱哈希为准。
- S3-08 整体仍有未覆盖子项；`#308` 保持 OPEN。
