# A1 关窗复验：`bd5273d` 完整 Arch 包（`_exit` 修复）

2026-11-30 17:40–18:07 PST。**verified（限本次隔离 X11 对照）**。三次第二章标题栏关窗均为 `exit 0`，约 103 ms 内窗口与主进程消失，按宿主 PID 查询无 core；两次同 profile 重启读回第二章正文和 33.3%。

## 受验对象

| 项 | 值 |
| --- | --- |
| 包 | `fqapp 1.0.207-1-x86_64` |
| 包 SHA256 | `062e9f1090aa41f3356e10f7a7562cc5756e21dd74f380f40fcddb65115d89a2` |
| 源码提交 | `360aaa63d4127ad15ce2c9178af31b03bb2438a3` = PR #530 head `bd5273d` 合入 master `b615c05d` |
| AOT SHA256 | `0bbcf6f4873a33a46d7c1c36d5a3f47903789b17f0a7ef3c43955aeab1aef6d9` |
| launcher SHA256 | `bef26bcdc7157829311fb50155c21bc8f0fea95865984eb02e756d0c2bfee03b` |
| CI 产物 | [run 46481075546](https://github.com/ch6vip/novel-sound/actions/runs/46481075546)，归档文件 `SHA256SUMS` 三项均 OK |
| 安装 | 在完整依赖镜像上 `pacman -U`，`pacman -Qkk fqapp` 229 个文件、0 个变化 |

`bd5273d` 相对上一轮验证的 `7a642a6d` 新增 `linux/runner/main.cc`：`g_application_run` 返回后调用 `_exit(status)`，跳过 GTK/Flutter 退出处理器。包内 `fqapp-source.tar.zst` 的 `main.cc` 含 `_exit(status)`；安装后的 `/usr/lib/fqapp/fqapp` 反汇编在 `main` 尾部调用 `_exit@plt`，确认受验二进制包含该改动。上一轮 AOT 对照不覆盖这一提交。

## 环境

Xvfb 1000 × 850、Openbox、Mesa 软件 OpenGL、GTK X11；容器 `CapDrop=ALL`、不联网、不挂宿主音频；全新私有 HOME/XDG/D-Bus/keyring，`SPEECHD_ADDRESS`/`PULSE_SERVER` 指向私有 runtime（不存在）。合成 fixture `chinese-tts-three-chapters.txt`。

## 阅读流程

| 步骤 | 结果 |
| --- | --- |
| 默认入口 `gtk-launch com.fqapp.fqapp` | exit 0，私钥服务 `NameHasOwner org.freedesktop.secrets` 为 true |
| 书架 → `…` → 导入图书 → GTK 选择器 | 路径输入 `/task/private/fixtures/chinese-tts-three-chapters.txt`，提示 `已导入《chinese-tts-three-chapters》`；[截图](01-import-toast.png) |
| 打开书卡 → 目录 | 显示「共 3 章」；[截图](02-toc-three-chapters.png) |
| 第二章 | 标题「第二章 章节与媒体控制」，正文首句一致，右下角「全书 33.3%」；[截图](03-chapter2-before-close1.png) |

## 标题栏关闭

三次都在第二章点击同一 Openbox 标题栏 ×（`xdotool mousemove 987 12 click 1`）。`close.py` 以 launcher 的 `PR_SET_CHILD_SUBREAPER` 回收子进程并读取其退出码；毫秒数为点击到观察到窗口消失 / 进程消失的上界。

| 次 | 宿主 / 容器 PID | 窗口消失 / 进程消失 | launcher 退出码 | core |
| --- | --- | --- | --- | --- |
| 1 | 158948 / 68 | 103.1 / 103.2 ms | `child 68 exit 0` | `coredumpctl list COREDUMP_PID=158948` exit 1，No coredumps found |
| 2 | 174394 / 2461 | 103.4 / 103.4 ms | `child 2461 exit 0` | `COREDUMP_PID=174394`，No coredumps found |
| 3 | 176707 / 2625 | 103.0 / 103.0 ms | `child 2625 exit 0` | `COREDUMP_PID=176707`，No coredumps found |

每次的 `close.py` stdout：[1](close-1.json) · [2](close-2.json) · [3](close-3.json)；启动与回收日志：[1](launch1.log) · [2](launch2.log) · [3](launch3.log)。其中 `close.py` JSON 为依据本次终端实时输出逐字保存的记录。

## 重启读回

第一次关闭后以同一 profile 重新启动：书架书卡显示 `2/3`、`第2章 · 共3章`（[截图](04-shelf-readback-2of3.png)）；直接打开书卡回到第二章正文与 `全书 33.3%`（[截图](05-chapter2-readback.png)），随后完成第 2 次关窗。第 2 次关闭后再次重启，同样直接读回第二章与 33.3%（[截图](06-chapter2-before-close3.png)），完成第 3 次关窗。

## 环境注记（与产品缺陷无关）

本轮 Xvfb 上引擎报告 `have 1280x720` 而 GTK 视图为 `998x720`，底部 dock 的实际命中区比绘制位置低约 41 px；标题栏、内容区和阅读器底栏的点击均正常。该偏移是本对照环境的输入坐标残留，未纳入产品结论，也未在物理桌面上复现或排除。

## 边界

仅验证隔离 X11/Openbox、软件渲染、合成数据、无网络/音频；覆盖「第二章阅读中正常标题栏关窗 + 同 profile 读回」，不替代 A2 中文听感、A3 活跃 MPRIS、A4 朗读中关窗、物理桌面或 Wayland 验收。#530 未合并，#308 保持 OPEN。
