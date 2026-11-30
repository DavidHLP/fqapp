# A4：活跃朗读中的正常关窗

2026-11-30 19:21–19:26 PST。**A4 在隔离 X11 上 verified（静默合成）**：两次在 MPRIS 为 `Playing`、Speech Dispatcher 已回 `BEGIN` 的活动朗读中，通过标题栏正常关闭；两次均在约 104 ms 内退出，launcher 记录 `exit 0`，无 core；同一 profile 重启直接读回第三章 66.7%，退出后 MPRIS 名称与 SSIP 客户端连接都已释放。

## 受验对象

v4 候选 B：`fqapp 1.0.207-1`，AOT SHA256 `0bbcf6f4…`，runner SHA256 `bef26bcd…`（同 [RETEST-5](../A1-READ/RETEST-5.md)）。隔离 X11/Openbox、软件 OpenGL、私有 bus/keyring；Speech Dispatcher 0.12.1 的 `espeak-ng` 模块输出到 ALSA `null`。

## 活跃判定与操作

在「第三章 活跃朗读关窗」选中首段，执行「从本段听」，同时每约 10 ms 读取私有 bus 上的 `org.mpris.MediaPlayer2.fqapp`。只有同时满足以下条件才发关窗：

- `org.mpris.MediaPlayer2.Player.PlaybackStatus` 为 `Playing`；
- MPRIS 元数据标题为 `系统朗读 · 第三章 活跃朗读关窗`；
- 服务端已经收到该次朗读的 `SPEAK` 与 `701 BEGIN`。

关窗使用仓库已有的 `/task/close.py`：核对活动窗口 WM_CLASS、窗口名与 `/proc/<pid>/exe` 后，点击标题栏关闭按钮，并等待窗口与进程消失。

## 结果

| 轮次 | PID | Playing → 关窗 | 窗口消失 | 进程消失 | launcher 退出 | core | 重启读回 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 3663 | 5 ms | 103.2 ms | 103.2 ms | `exit 0` | 无 | 第三章 66.7% |
| 2 | 4882 | 10 ms | 103.7 ms | 103.8 ms | `exit 0` | 无 | 第三章 66.7% |

`close.py` 的 JSON 中 `exit_code` 为 `null`，因为 launcher 作为 subreaper 先回收了子进程；退出码以 launcher 的 `child <pid> exit 0` 为准。[两次 close JSON](run1-close.json) · [launcher 记录](launcher-exits.txt) · [core 检查](coredump.txt)

### 服务端与关窗时刻对齐

轮次 2（19:25:55，关窗请求 `19:25:55.804`）：

```
19:25:55.658648  Adding client on fd 25
19:25:55.791252  |SPEAK
19:25:55.791466  |701 BEGIN
19:25:55.804     close_at
19:25:55.821535  |702 END
19:25:55.846868  Removing client on fd 25
19:25:55.846879  Connection closed
```

轮次 1（19:23:57，关窗请求 `19:23:57.899`）同样落在 `BEGIN`（`.883828`）与首个 `END`（`.919460`）之间，客户端在 `.937881` 被移除。[轮次 1](run1-speechd.txt) · [轮次 2](run2-speechd.txt) · [轮次 1 MPRIS](run1-mpris.log) · [轮次 2 MPRIS](run2-mpris.log)

MPRIS owner 在活跃期解析到应用进程本身（轮次 1：`PID=3663`、`Comm=fqapp`、`UniqueName=:1.35`）。[owner 记录](run1-owner.txt)

### 退出后的媒体释放

轮次 2 退出后立即检查：`org.mpris.MediaPlayer2.fqapp` 已不再被提供；`ss -xap` 只剩 Speech Dispatcher 的监听 socket，没有应用到 SSIP 的 `ESTAB` 连接。[释放检查](run2-release.txt)

### 重启读回

同一 profile 重启后书架仍为 3/3、第 3 章，打开书卡直接回到第三章 66.7%，没有残留朗读高亮。[书架](readback-shelf.png) · [正文](readback-reader.png) · [关窗前正文](pre-close-reader.png)

另有一次在朗读初始化阶段（MPRIS 仍为 `Paused`）关窗，同样 `exit 0`、无 core；该次不计入活跃 A4。

## 边界

- 输出为 ALSA `null`，合成结果被丢弃；MPRIS 与 SSIP 证明会话真实进入朗读，但不代表人耳可听。物理中文听感仍归 A2，本轮 unable-to-verify。
- 覆盖隔离 X11/Openbox 与软件渲染，不代表物理 Wayland/GPU 桌面。
- 不包含听书（在线音频）的 MPRIS 控制矩阵；本结果只覆盖系统朗读会话的关闭与释放。
- `#308` 保持打开，本结果不替代正式发行验收。
