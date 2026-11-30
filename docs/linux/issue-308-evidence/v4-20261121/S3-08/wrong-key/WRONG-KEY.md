# S3-08 增量：错误密钥 fail-closed 与恢复

2026-11-30 20:48–20:53 PST。v4 候选 B（`fqapp 1.0.207-1`，源码 `360aaa63`，包 SHA256 `062e9f10…`，AOT SHA256 `0bbcf6f4…`）在隔离 Xvfb/Openbox、软件渲染、私有 bus 和全新 HOME 上验证。HOME 复制自 S2-06 合并后的 profile，含 26 个 `*_enc.hive` 与书架 A 33%/B 50%；keyring 是同一 bus 上新建的空 keyring，不含原密钥。

## 错误密钥

启动 `/usr/lib/fqapp/fqapp`（PID 25313）后界面显示：

> 无法读取本地数据
>
> 请检查设备可用空间后重试。

应用保持存活，没有进入首页。[错误密钥界面](wrong-key-fail-closed.png)

fresh keyring 在启动时被写入新条目，日志记录了 `/org/freedesktop/secrets/collection/login/1` 等注册告警；本次启动写入的是新密钥，而不是原 profile 的密钥。[fresh keyring 日志](keyring-fresh.log)

失败后对 26 个 `*_enc.hive` 逐个执行 `sha256sum -c`，**26/26 全部一致**；没有明文 `.hive`，没有 `.unreadable-*` quarantine 文件。[校验结果](hive-check.txt) · [失败前清单](hive-before.sha256)

## 恢复

停止 fresh keyring，换回原 keyring（`user.keystore` SHA256 `b09a1ee4…`，与 S3-08 初始记录一致）并重启 keyring；`org.freedesktop.secrets`/`org.gnome.keyring` 重新出现。[恢复后的 bus](bus-names-restored.txt) · [keyring 状态](keyring-current.sha256)

在**同一 PID 25313**上等待冷却后点击「重试」，界面仍显示同一错误。[同进程重试](retry-after-keyring-restore.png)

关闭该进程后，用相同 HOME、bus 和已恢复的 keyring 重新启动（PID 25614），进入首页；书架读回 A 33% 与 B 50%。[重启首页](restart-home.png) · [重启书架](restart-shelf.png) · [退出码](restored-exit.txt)

## 边界

- 这是空密码 keyring 的隔离测试；没有覆盖已锁定 keyring、错误密码、真实用户 keyring、并发实例或删除/损坏 keyring。
- 同进程在换回原 keyring 后重试仍失败，说明失败启动已经加载/写入了新密钥；需要新进程才能恢复。这是本次观察，不等于所有「解锁后重试」场景。
- 合成书架来自 S2-06 合并证据，不是真实用户资料；没有覆盖物理 Wayland/GPU 或音频。
- `#308` 保持 OPEN；S3-08 仍为部分验证。
