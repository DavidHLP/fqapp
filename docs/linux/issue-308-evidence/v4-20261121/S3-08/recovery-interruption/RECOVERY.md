# S3-08 增量：恢复中断后重启与重试

2026-11-30 21:00–21:13 PST。v4 候选 B（`fqapp 1.0.207-1`，源码 `360aaa63`，包 SHA256 `062e9f10…`，AOT SHA256 `0bbcf6f4…`）在隔离 Xvfb/Openbox、软件渲染、S3-08 私有 HOME/bus/keyring 上验证。profile 为 S2-06 合并后的副本（A 33%、B 50%，26 个 `*_enc.hive`）。

## 中断

输入是 1.7 MB 的合成备份：100 条收藏、9000 条进度、0 已看。[备份文件](backup-big.json)

真实 GTK 选择文件后，预览显示 100 收藏、9000 进度、0 已看。[预览](preview-100-9000.png)

点击「确认恢复到本机」后，监视 `history_enc.hive` 的大小；第一次增长（608 → 16,928 B，4 ms）后再等 50 ms，对 PID 26313 发送 `SIGKILL`：

```
history grew 608 -> 16928 at 4ms
killed pid 26313
```

wrapper 记录 `exit 137`，窗口消失。[kill 记录](kill.txt) · [黑屏](killed-window-gone.png)

## 重启

用相同 HOME、bus 和 keyring 重新启动（PID 28307），应用正常进入首页，没有解密失败或损坏提示；书架显示 A、B 和批量书。[重启首页](reopen.png) · [部分书架](partial-shelf.png) · [重启日志](reopen.log)

文件状态：26 个 `*_enc.hive`、0 个未加密 `.hive`、0 个 `.unreadable-*`。[文件状态](file-state.txt)

日志中的 dconf 警告来自隔离环境没有 `ca.desrt.dconf` 服务，不是恢复错误。

## 重试

再次选择同一备份，预览仍为 100/9000/0。[重试预览](retry-preview.png)

确认后界面报告：

> 恢复完成：新增 0 条收藏、8910 条进度、0 集已看标记。
> 保留本机已有收藏/进度 190 条。

这说明中断时已保留 100 条收藏和 90 条进度（190），重试补齐剩余 8910 条进度。[重试结果](retry-result.png)

合并后导出：102 条收藏（A/B + 100 条批量）、9002 条进度（A/B + 9000 条批量）、3 集已看；书架与历史 ID 均无重复，A 仍为 0.333、B 仍为 0.5。导出文件 SHA256 `7212f887…`。[导出结果](export-result.png) · [导出文件](after-retry-export.json)

标题栏关闭 `exit 0`。[退出码](exit.txt)

## 边界

- 只在第一次历史写入后发送一次 `SIGKILL`；没有覆盖不同写入阶段的多次中断、断电、磁盘满、并发实例或写权限故障。
- `SIGKILL` 不是优雅退出；本结果只证明中断后同 profile 可重启、重试可补齐且无重复，不证明事务性原子恢复。
- 使用合成记录和空密码 keyring，不是真实用户资料或物理桌面。
- `#308` 保持 OPEN；S3-08 仍为部分验证。
