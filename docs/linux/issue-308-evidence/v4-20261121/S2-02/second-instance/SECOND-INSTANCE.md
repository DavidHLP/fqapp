# S2-02 增量：第二实例被 writer lock 拒绝

2026-11-30 20:55–20:56 PST。v4 候选 B（`fqapp 1.0.207-1`，源码 `360aaa63`，包 SHA256 `062e9f10…`，AOT SHA256 `0bbcf6f4…`）在隔离 Xvfb/Openbox、软件渲染和 S3-08 的私有 HOME/bus/keyring 上验证。profile 为 S2-06 合并后的书架（A 33%、B 50%）。

## 结果

第一实例 PID 26093，窗口 4194308；`$HOME/.local/share/fqapp/.writer.lock` 为 0600，由 `acceptance` 持有。[进程](first-instance-processes.txt) · [窗口](window.txt) · [锁文件](lock-file.txt)

在同一 HOME、bus 和 DISPLAY 上直接启动第二实例：

```
rc=23 ms=56
fqapp: cannot acquire writer lock (another instance or permission error)
```

第二实例在创建窗口前退出，第一实例仍存活，窗口仍为 4194308/PID 26093。[第二实例输出](second-instance.txt) · [退出信息](second-instance.out) · [第二实例后进程](after-second-processes.txt) · [窗口](window-after.txt)

第二实例尝试前后，26 个 `*_enc.hive` 的 SHA256 全部一致；书架仍显示 A 33%、B 50%。[书架](shelf.png) · [校验](hive-check.txt)

标题栏关闭第一实例为 `exit 0`，之后该环境没有 fqapp 进程；唯一剩余的 `17509` 属于无关的 `:88` 环境。[退出码](app-exit.txt) · [最终进程](final-processes.txt)

## 边界

- 只覆盖同一 HOME/同一展示上的第二实例拒绝；没有覆盖不同 HOME、权限拒绝、锁文件损坏或锁竞争中的写入。
- 第二实例在打开 Hive 前退出，因此不能据此证明两个实例同时写 Hive 的并发行为；该风险由 writer lock 提前阻止。
- stderr 同时覆盖「另一实例」和「权限错误」，本轮没有单独复现权限错误分支。
- 仅隔离 X11/Openbox 与软件渲染，不代表物理桌面。`#308` 保持 OPEN；S2-02 整体未完成。
