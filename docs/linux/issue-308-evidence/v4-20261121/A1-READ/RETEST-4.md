# v4 私有 X11 阅读与关窗复验

2026-11-30 07:04–07:17 PST。**A1-READ failed**。本地 TXT 的导入、章节选择、正文和进度均可在界面复核。第一次和第三次在第二章点击标题栏关闭时，主进程均因 SIGABRT 退出。第二次关闭没有 core，未取得进程退出码。

## 受验对象

Arch x86_64，源码 `8e4571ad6f318d3aa9cac61130197380559da1c0`，树 `2807bad67b2eb649517af089743e1fea928d6f6e`。包 `fqapp 1.0.205-1`，SHA256 `83cd45bcd1fb4c4119969f2bccafcc1a69d3a5b7b0c24c96110a19a33a2f9da5`。复用已安装镜像 `sha256:469dd55f7334c3ce5a7c328f18b8ccc288ead08f2a9e6fb9c8524199015d70f4`。[CI 产物](https://github.com/ch6vip/novel-sound/actions/runs/44966189903/artifacts/14731238772)

Xvfb 21.1.25-2，Openbox 3.6.1-14，xdotool 4.20260303.1-1。容器内 `DISPLAY=:88`，1000 × 850，GTK X11，Mesa 软件 OpenGL。容器不联网，不挂宿主显示和音频。使用全新、独占的 HOME/XDG 目录、私有 D-Bus 和 keyring。每次输入前读取活动 X 窗口的 WM_CLASS 及 PID，并核对 `/proc/<pid>/exe` 为 `/usr/lib/fqapp/fqapp`。截图取自该 Xvfb 的 framebuffer。此轮覆盖虚拟 X11，Wayland 的前次结果单独保留。

## 阅读与恢复

| 操作 | 结果 |
| --- | --- |
| 默认入口 | `gtk-launch com.fqapp.fqapp` exit 0。desktop 的 Exec 是 `/usr/bin/fqapp`。私有总线上查询 `NameHasOwner org.freedesktop.secrets` 返回 `(true,)`。 |
| GTK 导入 | 书架 → 导入图书 → GTK Open File，选择 `/task/private/fixtures/chinese-tts-three-chapters.txt`。fixture 的 `sha256sum` exit 0，值为 `316b3930778a2ccd34c0e18171a355f2348e5059d766a070d5177d931f9cf287`。[选择文件](x11-chooser.png) · [导入后的书架](x11-shelf.png) |
| 目录、章节与进度 | 打开书卡，点击阅读区中央 → 目录，界面显示「共 3 章」。点「第二章 章节与媒体控制」后，首句为「这是第二章的第一句话。现在可以确认切换章节后，标题和实际声音是否一致。」右下角显示「全书 33.3%」。各次 xdotool 输入 exit 0。[三章目录](x11-chapters.png) · [关闭前](x11-chapter-two.png) |
| 崩溃后同 profile 重启 | 第一次关闭前的主进程为宿主 PID 2133870。保全资料后，再次执行同一 desktop 入口，exit 0，新主进程为 2152152。书架显示 2/3；直接打开书卡即回到第二章，正文与「全书 33.3%」一致。[重启后的书架](x11-readback-shelf.png) · [直接打开书卡](x11-readback.png) |
| 静默 | 继承的 `SPEECHD_ADDRESS` 和 `PULSE_SERVER` 指向私有 runtime。语音和 Pulse 路径的 `test ! -S` exit 0。配置禁用自动启动，未点击朗读，未发送 LIST 或 SPEAK。 |

## 标题栏关闭

三次均在第二章点击相同的 Openbox 标题栏 ×，`xdotool mousemove 987 12 click 1` exit 0。下列毫秒数是从发出点击到观察到状态的上界。窗口通过根窗口 `_NET_CLIENT_LIST` 核对，进程通过 `/proc/<pid>` 核对。core 查询按启动时间及**宿主** PID 过滤。

| 宿主 / 容器 PID | 窗口消失 / main 消失 | 退出与 core |
| --- | --- | --- |
| 2133870 / 211 | 3068.4 / 3068.4 ms | `/proc/211/stat` 记录 signal 6。`coredumpctl list COREDUMP_PID=2133870` exit 0，SIGABRT。 |
| 2152152 / 737 | 103.1 / 103.2 ms | 未采到 wait status。`coredumpctl list COREDUMP_PID=2152152` exit 1，No coredumps found。其后新进程仍能读回第二章。 |
| 2183037 / 866 | 793.5 / 793.5 ms | launcher 由子进程回收器启动。对确切的 main 使用 `waitpid`，结果为 −6。`coredumpctl list COREDUMP_PID=2183037` exit 0，SIGABRT。 |

两个关窗 core 都在主线程显示 `abort → g_mutex_clear → libflutter_linux_gtk.so+0x541385 → GTK dispose`。stderr 均含 `g_mutex_clear() called on uninitialised or locked mutex`。实包中该返回地址紧邻清理 frame mutex 的调用，匹配固定 Flutter SDK 的 `fl_view_renderer_opengl_dispose`。#468 保证清理发生异常时仍尝试销毁窗口，冻结的 v4 在它之前。这个调用栈位于 GTK 销毁窗口的阶段。[固定版本的渲染器](https://github.com/flutter/flutter/blob/ab2912035e160d9cad6306df307576da6128ebdb/engine/src/flutter/shell/platform/linux/fl_view_renderer_opengl.cc#L220) · [PR #468](https://github.com/ch6vip/novel-sound/pull/468)

最早一轮还有一条独立记录。宿主 PID 2124351 首次打开 GTK 选择器时 SIGABRT。core 中 GTK 报 Adwaita `image-missing.svg` 解码线程 panic，并有 stderr broken pipe。将 launcher 的输出重定向到会话期间一直可写的文件后，选择器打开并完成导入。该 core 与上述两次关窗堆栈不同。

## 已合并 #468 的实包对照

在相同系统依赖上普通安装上游 master `b615c05dcc6528dd1fee91dbd18aa6e21f4693ae` 的 `fqapp 1.0.207-1`，包 SHA256 `060988e319c035f343d718c7809075cbea5bfdeffac04656ee3988aad7ea6ce3`。`pacman -Qkk fqapp` 显示 229 个文件、0 个变化。使用独立 X11、私有总线和关窗后保存的合成 profile 副本，从默认入口打开书卡，第二章显示 33.3%。点击同一标题栏 ×，窗口与主进程分别在 779.1 和 779.2 ms 内消失。宿主 PID 2209042 / 容器 PID 57，`waitpid` 为 −6，`coredumpctl info COREDUMP_PID=2209042` exit 0，主线程同样终止于 `g_mutex_clear`。这个对照包已包含 #468。[对照包来源](https://github.com/ch6vip/novel-sound/actions/runs/46236732986/artifacts/15300632750)

## 下一验收门

A2-PREP 已静默核对宿主 PipeWire Pulse 可达，默认 USB S/PDIF 输出挂起、未静音、左右各 3%。镜像中 `sd_espeak-ng`、普通话 `cmn` 语音和词典存在。尚无服务接通、物理声路或人耳证据。v4 的关窗门仍失败。后续须在含修复的明确候选上复验，再推进 F1 的缺服务报错和同址恢复、A2 的实际中文听感、A3 与 A4 的活跃会话。#308 保持打开。
