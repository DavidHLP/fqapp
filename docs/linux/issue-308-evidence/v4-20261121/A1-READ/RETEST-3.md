# A1-READ 第三次尝试（人工驱动脚本，键盘注入）— 部分 verified

2026-11-22 07:00–07:20 本地时间。候选 `8e4571ad` / `fqapp 1.0.205-1`，镜像 `469dd55f7334`。
容器 `fqapp-issue308-v4-read-a2t4IE34-retest2`，私有 profile `a1-read.a2t4IE34`，会话环境 `/task/private/session.env`。

CUA 输入插件不可用（`production Hyprland input plugin is unavailable`），本轮改由宿主直接注入：
`hyprctl 0.56` Lua dispatch（`hl.dsp.focus({ window = "class:com.fqapp.fqapp" })`）+ `wtype` 键盘 + `grim` 截图。每次注入前核对 `hyprctl activewindow` 为任务窗口。

## 分项结论

| 项目 | 结论 | 证据 |
| --- | --- | --- |
| 默认入口启动 | verified | `gtk-launch com.fqapp.fqapp`，私有 env，窗口 `com.fqapp.fqapp` PID 561785 |
| GTK 导入三章 TXT | verified | `...` 菜单 → 导入图书 → GTK Open File → fixture → 提示「已导入《chinese-tts-three-chapters》」；书架出现卡片（`retest3-imported.png`） |
| 导入持久化（存储层） | verified | `imported_books/local_1795331015737959_370d9141`：`book.json` 章节 `第一章 中文与数字 / 第二章 章节与媒体控制 / 第三章 活跃朗读关窗`；`chapter_00001.txt` 正文以「第二章 章节与媒体控制」开头 |
| 三章目录 / 第二章正文（UI） | unable-to-verify | 键盘遍历无法稳定到达书架底部导航；Enter 误开无关详情页（风流医仙、双修就变强…） |
| 进度显示 | unable-to-verify | 未进入阅读页 |
| 正常关窗 | unable-to-verify | 未在阅读会话执行；未观察到 core |
| 同 profile 重启读回 | unable-to-verify（UI） | 重启后首页正常加载；书架未打开，未核对书卡与章节 |

## 重启与环境的两次结果

1. 首轮恢复用 `docker exec` 但未加载任务环境，`HOME=/home/acceptance` → 出现「无法读取本地数据 / 请检查设备可用空间后重试」。这是**环境错误**，不是产品缺陷。
2. 改用 `set -a; . /task/private/session.env; set +a` 重启（HOME/XDG/DBUS/KEYRING 全量）后正常进入首页。私钥不可用的日志（`加密密钥不可用，拒绝以明文打开 guide`）只在错误环境下出现。

## 交接状态

- 容器与私有 profile 保留；最后一次启动的 main PID `666782`（取证结束时仍存活），窗口在 首页。
- 手工接续：在该窗口点底部「书架」，打开 `chinese-tts-three-chapters`，进入「第二章 章节与媒体控制」，记录进度；保持静默；再用标题栏关闭，在 `session.env` 环境里重启核对读回。
- 本候选不含 PR #468 修复，关窗结果应照实记录。

## 未验证 / 边界

- 键盘遍历不是产品验收路径；以上 import 为真实 UI 路径，但导航失败属自动化限制。
- 没有截图伪造；`retest3-keyboard-opened-unrelated.png` 记录误开无关页面的实际状态。
