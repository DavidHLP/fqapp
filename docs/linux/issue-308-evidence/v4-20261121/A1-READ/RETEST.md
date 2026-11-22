# v4 A1-READ Wayland 复验

**unable-to-verify**。默认桌面入口已启动候选并显示首页。CUA 能定位和截图，后台及前台点击均在派发前被拒绝。按复验条件停止。GTK 导入、阅读、正常关窗和同 profile 重启读回均未执行。

## 对象与环境

- 冻结源码 `8e4571ad6f318d3aa9cac61130197380559da1c0`，实包 `fqapp 1.0.205-1 x86_64`。重新计算实包 SHA256，`sha256sum` exit 0，值为 `83cd45bcd1fb4c4119969f2bccafcc1a69d3a5b7b0c24c96110a19a33a2f9da5`。沿用已安装镜像，`docker image inspect 469dd55f7334` exit 0，ID 为 `sha256:469dd55f7334c3ce5a7c328f18b8ccc288ead08f2a9e6fb9c8524199015d70f4`。`git merge-base --is-ancestor d4dca161 8e4571ad` exit 1，候选未包含 PR #468 的 head。[候选与安装证据](../A1-INSTALL/INSTALL.md)
- 从 v3 `fixtures/chinese-tts-three-chapters.txt` 复制到新 profile 的 `/task/private/fixtures/chinese-tts-three-chapters.txt`。`sha256sum` exit 0，v3 两份合成文件及本次副本均为 `316b3930778a2ccd34c0e18171a355f2348e5059d766a070d5177d931f9cf287`。
- 复用 v3 的私有 PTY、HOME/XDG、D-Bus、keyring 和禁用 Speech Dispatcher 自动启动的做法。容器以 UID/GID `1000:1000` 启动，`--cap-drop ALL --security-opt no-new-privileges`，只绑定任务目录和 Wayland socket；音频地址指向私有 runtime 中未监听的路径。使用 host 网络保留现有路由，未修改宿主配置。私有 D-Bus `NameHasOwner org.freedesktop.secrets` exit 0，返回 `(true,)`。
- `docker run -dit` 首次 exit 125，报创建 `/task/private` 挂载点时 `Read-only file system`。保存失败状态并删除该未启动容器。在任务目录预建挂载点后同镜像重试 exit 0，容器 PID `539751`。`pacman -Q fqapp` 和 desktop `grep -Fx 'Exec=/usr/bin/fqapp'` 均 exit 0。

## 逐项结果

| 项目 | 结论 | 命令、退出码与观察 |
| --- | --- | --- |
| Wayland 后端和窗口 | **verified** | CUA 0.47.19。仅对独立进程导出 `CUA_DRIVER_RS_ENABLE_WAYLAND=1`，以 `cua-driver serve --socket "$root/driver.sock" --pid-file "$root/driver.pid"` 启动，PID `540236`，连接容器私有 bus。`check_permissions` exit 0，`wayland=true`、`wayland_enabled=true`、`atspi=false`。启动后 `list_windows({"pid":541090})` 和 `get_window_state({"pid":541090,"include_screenshot":false})` 均 exit 0，返回 `com.fqapp.fqapp`、窗口 ID `93930846547968`。`hyprctl -j clients` exit 0，同 PID 显示 `mapped=true`、`xwayland=false`。 |
| 默认 launcher 与首页 | **verified** | 私有环境执行 `gtk-launch com.fqapp.fqapp` exit 0，耗时约 37.5 ms。main 为宿主 PID `541090`、容器内 PID `55`。从宿主开始执行命令到首次成功窗口探测结束约 12.39 s，这是观测上界。随后 `get_window_state` 以实际窗口 ID 捕获 921 × 1026 PNG，exit 0，首页可见。应用 stderr 同时记录 `VK_ERROR_INCOMPATIBLE_DRIVER` 与 `Using the Impeller rendering backend (OpenGLESSDF)`。 |
| 指向书架的 Wayland 输入 | **failed** | 对真实截图中的书架按钮 `(505,981)`，`cua-driver call --socket "$root/driver.sock" run_steps` 使用精确 PID、窗口 ID 和 capture ID。后台 exit 1，`background_unavailable`，`the requested target has no focus-free input backend`。前台 exit 1，`foreground_unavailable (unsupported_operation): production Hyprland input plugin is unavailable`。前台提示 `The window could not be brought forward, so nothing was sent.` AX 只返回窗口，`atspi_walk_failed`，容器报告的 AT-SPI socket 路径在驱动所在命名空间不可达（`No such file or directory`）。 |
| GTK 文件选择器与 TXT 导入 | **unable-to-verify** | 书架输入被拒绝，未打开 chooser、未粘贴路径、未导入。无相关命令退出码。 |
| 三章列表、第二章、进度 | **unable-to-verify** | 未进入本地书架或阅读器。章节列表与正文无观察结果，进度未报。无相关命令退出码。 |
| 静默 | **verified** | 未点击朗读或发出 `LIST` / `SPEAK`。`test ! -S "$XDG_RUNTIME_DIR/speech-dispatcher/speechd.sock"` 启动前及清理前均 exit 0。 |
| 正常关窗、main 退出及耗时 | **unable-to-verify** | 输入被拒绝后未执行正常关窗。清理前 `docker top` 和 `list_windows({"pid":541090})` 均 exit 0，main 存活、窗口仍在。正常关闭耗时未取得。 |
| 同 profile 重启读回 | **unable-to-verify** | 未执行重启。无新 PID，书籍、第二章和进度读回均无结果。 |
| Core 记录 | **verified** | 清理前后均按宿主 PID `541090` 和启动时段过滤。`coredumpctl --no-pager --since '2026-11-21 22:15:21' list COREDUMP_PID=541090` exit 1，`No coredumps found.`；`journalctl --no-pager --since '2026-11-21 22:15:21' -t systemd-coredump COREDUMP_PID=541090` exit 0，`-- No entries --`。查询覆盖本轮观察与清理。 |

CUA 调用使用会话标签 `issue308-a1-read-retest`。原始参数、响应、进程快照和启动日志位于任务缓存 `/home/david/.cache/fqapp-issue308-v4-20261121/evidence.PCIJFgcr/a1-read.a2t4IE34`。唯一入库截图是 [实包首页](retest-home.png)，SHA256 `ced5f0ce22cbeec0bcb4cceb6523ed208ea21d6fa7994ec07afd77f8a66ae4d6`。

## 清理

保存清理前的 PID、窗口、应用日志及 core 查询结果后，在任务容器内对核对过的 main 执行 `kill -TERM 55`（exit 0）。约 0.24 s 后宿主 PID `541090` 已消失，`ps -p 541090` exit 1，CUA 列窗 exit 0、返回空。此为清理耗时。首次用管道 attach，exit 1，Docker 要求 stdin 为终端。随后经私有 PTY 退出 shell（`script -q -e -c 'docker attach --sig-proxy=false fqapp-issue308-v4-read-a2t4IE34' /dev/null` exit 0）。容器 `fqapp-issue308-v4-read-a2t4IE34` 保留于 exited 状态，容器退出码 0、PID 0。CUA `end_session` 及停止专用 daemon 均 exit 0。保留已安装镜像、合成 profile 和取证缓存。
