# 密码 keyring 的锁定/错误密码 fail-closed 与恢复

2026-11-30 21:41–21:49 PST。**S3-08 的“锁定的 keyring / 错误密码”子项为部分 verified**：使用非空密码创建 keyring 后，应用正常导入三章并在第二章写入 33.3%；把 Secret Service 用错误密码启动时，`login` collection 为 `Locked=true`，应用拒绝进入首页并显示「无法读取本地数据」，`libsecret_error: Failed to unlock the keyring`，28/28 加密箱 SHA256 不变、0 明文、0 quarantine；换回正确密码后，**新进程**读回书架 2/3、第二章 33.3%。

## 环境

- 全新容器 `fqapp-308-s308lock`，镜像 `sha256:645629bd9cb7368118edca0dafe8acd93e0d70775aa9eec89547ac19fc718e53`；`--network none`、`--cap-drop ALL --cap-add CHOWN`、`no-new-privileges`、4 GiB / 2 CPU / 512 MiB shm、UID 1000。
- Xvfb `:88` 1000 × 850 × 24 + Openbox，GTK X11，软件 OpenGL；私有 HOME/XDG、私有 D-Bus、私有 keyring。
- 受验包 `fqapp 1.0.207-1`，源码 `360aaa63`，包 SHA256 `062e9f10…`，AOT `0bbcf6f4…`（与 [A1-READ](../../A1-READ/RETEST-5.md) 同一包）；安装后 `pacman -Qkk fqapp` 229/0。
- 本轮 keyring 使用非空密码，密码值不写入证据。首次 secret 写入生成 `/task/private/data/keyrings/login.keyring`（1,366 字节，0600）。

## 执行

| 阶段 | 操作 | 结果 |
| --- | --- | --- |
| 正常密码建数据 | 空 keyring 以正确密码启动 Secret Service；GTK 导入三章 TXT → 目录 → 第二章 | [书架](imported-shelf.png)、[第二章 33.3%](chapter2-33.png)；关闭 launcher `child 347 exit 0`（[记录](launch-b-exits.log)）；28 个加密箱、0 个未加密 `.hive` |
| 错误密码启动 | 停止 daemon，以错误密码重新 `gnome-keyring-daemon --unlock` | daemon 记录 `failed to unlock login keyring on startup`（[日志](keyring-wrong.log)）；`org.freedesktop.Secret.Collection.Locked` 实测 `true` |
| 锁定状态启动应用 | 同一私有 bus 上启动应用 | [错误页](locked-start-error.png)：「无法读取本地数据 / 请检查设备可用空间后重试。」；日志两次 `libsecret_error: Failed to unlock the keyring`；未进入首页 |
| 数据保全 | 对 28 个加密箱重算 SHA256 | [28/28 OK](post-lock-hive-check.txt)，0 明文、0 quarantine；关闭 launcher `child 946 exit 0`（[记录](launch-c-exits.log)） |
| 换回正确密码后同 PID 重试 | 重启正确密码 daemon 后点击「重试」 | 页面仍停在错误页，未产生新的 `libsecret_error` 行；无法区分按钮未送达与重试路径不重建存储，**不作通过或失败判定** |
| 新进程恢复 | 关闭并以同一 profile 重启 | 书架 `2/3`、`第2章 · 共3章`（[截图](recovered-shelf.png)）；第二章正文与 `全书 33.3%`（[截图](recovered-chapter2.png)）；关闭 `child 1315 exit 0`（[记录](launch-d-exits.log)）；仍为 28 加密箱、0 明文、0 quarantine |

## 边界

- 这是合成 keyring 的密码错误/锁定状态，不是真实 PAM 登录 keyring；错误密码由 daemon 启动参数注入，未覆盖用户在系统提示框中输错密码的交互。
- 本容器中 D-Bus 激活的 `gcr-prompter` 没有 `DISPLAY`，因此锁定状态下没有可用的系统解锁提示。应用行为说明“无可用 prompt 时 fail-closed”，不等于“有 prompt 时用户取消/输错”的行为。
- 同 PID 重试的结果不明确，只记录现象；恢复结论仅来自新进程。
- 未覆盖并发写入、真实用户 keyring、删除/损坏 keyring、物理桌面或音频。
- S3-08 整体仍为部分验证；`#308` 保持 OPEN。
