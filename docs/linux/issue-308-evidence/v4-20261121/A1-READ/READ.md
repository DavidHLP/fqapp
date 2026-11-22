# v4 桌面阅读

A1-READ **unable-to-verify**。本轮只探测 GUI 自动化前提。当前会话是 native Wayland，`cua-driver` 的 Wayland 后端关闭（`wayland_enabled=false`），无法按要求自动化该路径。

| 探测 | 执行结果 |
| --- | --- |
| `cua-driver --version` | exit 0，`0.47.19` |
| MCP `check_permissions({"session":"issue308-v4-read"})` | 调用成功，MCP 无进程退出码。返回 `wayland=true`、`wayland_enabled=false`。 |
| MCP `end_session({"session":"issue308-v4-read"})` | 调用成功，MCP 无进程退出码。返回 `active=false`。 |
| `git merge-base --is-ancestor d4dca161e5e95fb01160f755d62e2a3ae9a571d8 8e4571ad6f318d3aa9cac61130197380559da1c0` | exit 1，PR #468 的 head 不是冻结提交的祖先。 |

未启动产品，未打开 GTK chooser，未导入合成 TXT，未检查三章列表、第二章正文、进度、正常关窗或重开读回。无截图或 GUI 容器。候选为 `8e4571ad6f318d3aa9cac61130197380559da1c0`，不含 [PR #468](https://github.com/ch6vip/novel-sound/pull/468) 的关窗修复；本轮无关窗结果。

下一步是在已有支持 Wayland 输入的会话用 [已安装镜像](../A1-INSTALL/INSTALL.md) 与全新私有 HOME/XDG/bus/keyring 启动实际 desktop 入口，导入三章合成 TXT，记录第二章、进度、普通关窗及复开读回。

[Wayland 启用后的复验](RETEST.md)已确认实际桌面入口和 native Wayland 出窗，输入路由仍不可用。A1-READ 仍为 **unable-to-verify**。
