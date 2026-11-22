# v4 A1-READ 第二次 Wayland 复验

**unable-to-verify**。隔离启动、首页和静默已核验。Hyprland 的聚焦命令返回非零，触发停止条件。没有调用 `wtype` 或 `wl-copy`。导入、目录、第二章、进度、正常关窗和重启读回均无验收结果。

## 候选与隔离会话

- 冻结源码 `8e4571ad6f318d3aa9cac61130197380559da1c0`，已安装镜像 `sha256:469dd55f7334c3ce5a7c328f18b8ccc288ead08f2a9e6fb9c8524199015d70f4`。`docker image inspect` 和容器内 `pacman -Q fqapp` 均 exit 0，版本 `1.0.205-1`。[安装证据](../A1-INSTALL/INSTALL.md)
- 复用 `a1-read.a2t4IE34/profile` 及 v4 启动脚本。为重用 profile，脚本副本核对已有 Speech Dispatcher 配置链接，并把本轮 keyring 日志写到新取证目录。`docker run -dit --pull=never` exit 0，容器 `fqapp-issue308-v4-read-a2t4IE34-retest2`，UID/GID 1000:1000、私有 PTY、HOME/XDG、D-Bus 与 keyring。保留 v4 的 host 网络、只读 Wayland socket、`--cap-drop ALL`、`no-new-privileges` 和私有音频路径。`gdbus ... NameHasOwner org.freedesktop.secrets` exit 0，返回 `(true,)`。
- `sha256sum /task/private/fixtures/chinese-tts-three-chapters.txt` exit 0，摘要 `316b3930778a2ccd34c0e18171a355f2348e5059d766a070d5177d931f9cf287`，与上轮一致。
- `git merge-base --is-ancestor d4dca161e5e95fb01160f755d62e2a3ae9a571d8 8e4571ad6f318d3aa9cac61130197380559da1c0` exit 1，冻结候选未包含 [PR #468](https://github.com/ch6vip/novel-sound/pull/468) 的关窗修复。

## 逐项结果

| 项目 | 结论 | 命令、退出码与观察 |
| --- | --- | --- |
| 桌面入口与首页 | **verified** | 隔离会话内 `gtk-launch com.fqapp.fqapp` exit 0。`docker top`、`hyprctl -j clients` 以及 `/proc/561785/status` 和私有环境核对均成功。main 宿主 PID `561785`、容器内 PID `50`，Wayland 窗口 mapped，地址 `0x556dfade4090`。 |
| CUA 读取与截图 | **verified** | CUA 0.47.19。第一次专用 daemon 启动 exit 1，socket 路径超过 `SUN_LEN`。换用短路径后 daemon 可用，`check_permissions`、`list_windows` 及两次 `get_window_state` 均 exit 0。窗口 ID `93930848665744`。首次 AT-SPI 读取只返回窗口节点，截图均有效。 |
| 安全焦点与键盘入口 | **failed** | Hyprland 0.56.2。容器 PID namespace、私有环境和同 class 窗口唯一性均核对通过。首读未通过任务窗口校验，按约定执行 `/usr/bin/hyprctl dispatch focuswindow class:com.fqapp.fqapp`，返回非零。脚本只保留了非零判断，具体退出码和派发响应未保留。安全包装脚本 exit 78，未执行任何按键。停止后 `hyprctl activewindow -j` exit 0，活动窗口仍非任务窗口，且任务窗口仍 mapped。未取得连续两次稳定焦点。 |
| GTK chooser 与 TXT 导入 | **unable-to-verify** | 聚焦失败后停止。未打开书架或文件选择器，无导入命令退出码。 |
| 三章目录、第二章正文与进度 | **unable-to-verify** | 未进入阅读器。三章目录和第二章正文无观察值，进度未报。 |
| 静默 | **verified** | 全程无键盘注入或朗读操作。启动前及停止后，私有 Speech Dispatcher 与 Pulse socket 均未监听，`test ! -S ...` exit 0。 |
| 正常关窗、main 退出及耗时 | **unable-to-verify** | 聚焦停止条件生效后未关窗，`docker top` exit 0，main 仍存活。无退出耗时。 |
| 同 profile 重启读回 | **unable-to-verify** | 未重启，无新 PID、书籍、章节或进度读回结果。 |
| Core 查询 | **verified** | 本轮启动至停止后取证按宿主 PID `561785` 过滤。`coredumpctl --no-pager --since "$since" list COREDUMP_PID=561785` exit 1，`No coredumps found.`。`journalctl --no-pager --since "$since" -t systemd-coredump COREDUMP_PID=561785` exit 0，`-- No entries --`。查询范围截至取证时，未覆盖后续人工关窗。 |

截图为 [隔离首页](retest-2-home.png) 和 [聚焦失败后仍显示的首页](retest-2-focus-stop.png)。本轮原始快照、命令脚本和日志保存在任务缓存的 `a1-read.a2t4IE34/retest-2.xt0gXXIm/`。专用 CUA `end_session` 和 `kill -TERM` 均 exit 0，已确认 daemon PID 消失。镜像、私有 profile、上一轮退出的容器及本轮仍运行的容器保留。窗口停在首页，供手工继续。

## 手工交接

1. 在桌面手动选中本轮 `fqapp` 窗口，确认宿主 PID 是 `561785`。从首页进入书架，选择本地 TXT 导入。在 GTK chooser 用 `Ctrl+L` 输入 `/task/private/fixtures/chinese-tts-three-chapters.txt`。
2. 记录三章目录、“第二章 章节与媒体控制”的正文和界面可见进度。全程不触发朗读。
3. 点标题栏关闭按钮，记录窗口消失、宿主 main PID 退出及耗时，再按同 PID 查询 core。若未退出，先保存窗口与进程状态。
4. 正常退出后，在原容器执行 `docker exec fqapp-issue308-v4-read-a2t4IE34-retest2 bash -c 'source /task/private/session.env; exec gtk-launch com.fqapp.fqapp'`。确认新 PID，再查书籍、章节、正文和进度读回。
