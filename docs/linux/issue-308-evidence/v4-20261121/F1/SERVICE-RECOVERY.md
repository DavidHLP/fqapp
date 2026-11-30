# F1：Speech Dispatcher 不可达后的同进程恢复

2026-11-30 18:48–19:15 PST。**F1 在隔离 X11 上 verified（协议级朗读恢复）**：服务未运行时中文错误可见且进程存活；在同一 socket 启动服务后，同一 PID 重新连接并连续朗读 18 句，服务端收到对应的 `SPEAK`/`BEGIN`/`END`，应用日志不再出现 `TTS_ERROR`。

## 受验对象

Arch x86_64 容器，Xvfb 1000 × 850（`:88`）+ Openbox，GTK X11，Mesa 软件 OpenGL；不联网，不挂宿主显示或音频，使用私有 HOME/XDG、D-Bus 与 keyring。候选为 v4 候选 B：`fqapp 1.0.207-1`，包 SHA256 `062e9f10…`，应用 AOT SHA256 `0bbcf6f4…`，runner SHA256 `bef26bcd…`（详见同目录 [RETEST-5](../A1-READ/RETEST-5.md)）。候选基线 `b615c05d` 已包含 PR #419 的同进程重连修复（本地 `git merge-base --is-ancestor 59426e5a b615c05d` 返回 0）。

应用 PID 73 于 18:48:08 启动，19:15 仍在同一 PID 上，`/proc/73/exe` 指向 `/usr/lib/fqapp/fqapp`。[进程与包身份](process.txt)

## 失败：服务不可达

启动应用时容器内没有 Speech Dispatcher 进程，`/task/private/runtime/speech-dispatcher/speechd.sock` 只是残留文件。在阅读页发起系统朗读后：

- 页面显示中文错误：`无法连接 Speech Dispatcher；请安装并启用用户会话服务及中文语音。`[截图](tts-unavailable.png)
- 应用日志同时记录 3 条 `media: Linux 媒体会话不可用: TTS_ERROR`（18:48:57）。[日志摘录](app-log-tts.txt)
- 应用进程仍存活，随后一直由同一 PID 继续使用。

## 恢复：同一 socket、同一进程

19:02:52 在同一路径 `/task/private/runtime/speech-dispatcher/speechd.sock` 启动 Speech Dispatcher 0.12.1，默认模块 `espeak-ng`，输出到 ALSA `null` PCM。先用服务自带客户端做对照：`spd-say -w "你好世界"` 返回 0，服务端完成 `BEGIN`→`END`。

不重启应用：

1. 19:10:09 打开「设置 → 听书 → 系统朗读」，同一 PID 73 在服务端登记为新客户端，引擎列表显示 `系统默认 · espeak-ng`。[截图](tts-recovered-engines.png) · [服务端连接记录](speechd-recovery.txt)
2. 19:13 在第二章选中首段，19:14:14 通过「从本段听」重试。[重试前页面](reader-before-retry.png)
3. 服务端连续收到 18 次 `SPEAK`、18 次 `701 BEGIN` 与 18 次 `702 END`（19:14:13–19:14:14），说明应用收到上一句完成事件后继续提交下一句，而不是单次探测。[服务端记录](speechd-recovery.txt)
4. 阅读页出现朗读段落高亮，应用日志没有新增 `TTS_ERROR`。[截图](reader-speaking.png)

## 边界

- 输出设备为 ALSA `null`，合成结果被丢弃且快于实时；这证明了错误提示、同进程重连、逐句提交与服务端事件闭环，**不是可听中文语音**。物理输出与人耳听感仍归 A2，本轮为 unable-to-verify。
- 仅覆盖隔离 X11/Openbox 与软件渲染，不代表物理 Wayland/GPU 桌面。
- 服务端为本次测试临时启动，未改动产品代码或应用默认启动行为。
- `#308` 保持打开；本结果不替代 A2/A3/A4 或正式发行验收。
