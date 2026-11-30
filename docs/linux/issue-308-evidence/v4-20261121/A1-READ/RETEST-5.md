# v4 修复候选的完整实包复验

2026-11-30 08:15–10:37 PST。**A1-READ 在隔离 X11 上 verified**，但分两步：`7a642a6d` 的完整包仍有一次退出时 SIGSEGV；加入 runner 退出的 `bd5273df` 后，同一安装路径、干净 profile 的 22 次标题栏关闭全部 exit 0。

## 受验对象

Arch x86_64，Xvfb 1000 × 850 + Openbox 3.6.1，GTK X11，Mesa 软件 OpenGL（`LIBGL_ALWAYS_SOFTWARE=1`）。容器不联网、不挂宿主显示和音频，UID 1000，`--cap-drop ALL --security-opt no-new-privileges`，使用私有 HOME/XDG、D-Bus 和 keyring。每次输入前核对活动窗口 WM_CLASS 及 `/proc/<pid>/exe` 为 `/usr/lib/fqapp/fqapp`。

| 候选 | 包 | 源码 | 包 SHA256 | 应用 AOT SHA256 |
| --- | --- | --- | --- | --- |
| A：应用退出入口 | `fqapp 1.0.207-1` | `35170128`（`7a642a6d` 合入 `b615c05d`） | `87900999f970e136d8ce0b4180e85f6e1a3a35d067d2112c4b80eb3b28080b3d` | `0bbcf6f4873a33a46d7c1c36d5a3f47903789b17f0a7ef3c43955aeab1aef6d9` |
| B：跳过进程退出处理器 | `fqapp 1.0.207-1` | `360aaa63`（`bd5273df` 合入 `b615c05d`） | `062e9f1090aa41f3356e10f7a7562cc5756e21dd74f380f40fcddb65115d89a2` | `0bbcf6f4873a33a46d7c1c36d5a3f47903789b17f0a7ef3c43955aeab1aef6d9`（未变） |

[候选 A 的 Arch artifact](https://github.com/ch6vip/novel-sound/actions/runs/46452394568/artifacts/15395986311) · [候选 B 的 Arch artifact](https://github.com/ch6vip/novel-sound/actions/runs/46481075546/artifacts/15408012846)。B 只改了 runner `linux/runner/main.cc`；`pacman -U` 重装后 `pacman -Qkk fqapp` 为 229 个文件、0 个变化，runner SHA256 `bef26bcdc7157829311fb50155c21bc8f0fea95865984eb02e756d0c2bfee03b`。

## 候选 A 的残留退出崩溃

在全新 profile 中用 GTK 文件选择器导入三章 TXT，打开「第二章 章节与媒体控制」，页脚为「全书 33.3%」。[导入后的书架](candidate-a-import.png) · [第二章 33.3%](candidate-a-chapter2.png)

该干净 profile 的第一次点击标题栏 ×，窗口和主进程在 1123.2 ms 内消失，launcher 记录 `child 202 exit -11`。宿主 `coredumpctl` 取得 31 MB core：`io.flutter.rast` 线程在 `libgallium-26.2.6-arch1.1.so`，调用来自 `libflutter_linux_gtk.so + 0x52d991`。[core 摘要](exit-segv-core.txt)

随后同一 profile 重启，直接读回第二章正文和 33.3%。本候选累计 15 次关闭：崩溃前 2 次、崩溃后 12 次均为 exit 0，只有这 1 次 SIGSEGV。该签名与 [flutter/flutter#189379](https://github.com/flutter/flutter/issues/189379) 的随机退出崩溃一致（主线程已进入进程退出，raster 线程仍在 Mesa GL 驱动内）；它与 #196679 的 `g_mutex_clear` abort 是不同故障，原先的 `exitApplication` 修复消除了后者，但没有消除前者。

## 候选 B：runner 跳过崩溃的退出处理器

`g_application_run()` 正常返回后，runner 以 `_exit(status)` 结束进程，跳过 Mesa/GL 的 atexit 与 ELF 析构。Dart 侧仍在请求退出前等待存储、媒体、TTS、后台监听和日志清理，因此不越过数据落盘。代码注释记录了上游 #196679 / #189379 及移除条件。

全新 profile 的完整流程：GTK 导入（[书架](hardexit-import.png)）→ 目录选第二章（[正文与 33.3%](hardexit-chapter2.png)）→ 标题栏关闭 103.1 ms，`child 56 exit 0`（`hardexit-close-1.json`、`hardexit-launch.log`）→ 同 profile 重启直接读回第二章和 33.3%（[书架](hardexit-readback-shelf.png) · [正文](hardexit-readback.png)）→ 再次关闭 103.4 ms，exit 0（`hardexit-close-2.json`、`hardexit-launch2.log`）。

随后连续 20 次「启动 → 书架 → 打开书卡 → 标题栏关闭」，20 次全部 exit 0，窗口消失上界 103.1–103.8 ms、中位数 103.35 ms。[逐次结果](hardexit-close-loop.txt)。`coredumpctl --since '2026-11-30 09:52'` 无新记录。

## 边界

本轮只覆盖隔离 X11/Openbox、软件渲染和现有合成资料。没有物理 Wayland/GPU、人耳中文听感、活跃 MPRIS（A3）或朗读中关窗（A4）证据。F1 已在本批后续单独复验，见 [SERVICE-RECOVERY](../F1/SERVICE-RECOVERY.md)；该复验也仅为协议级静默朗读。B 是绕过上游退出拆卸的实现级规避，不是修复 Flutter 引擎；上游修复后应恢复普通退出并重跑关窗。`#308` 保持打开，正式发行方式与维护者验收未变。
