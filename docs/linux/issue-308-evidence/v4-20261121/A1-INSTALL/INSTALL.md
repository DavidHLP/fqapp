# v4 隔离安装

A1-INSTALL **verified**。覆盖干净镜像依赖解析、预装依赖镜像普通安装及安装后静态检查。两条路径使用同一实包 `fqapp 1.0.205-1 x86_64`，SHA256 `83cd45bcd1fb4c4119969f2bccafcc1a69d3a5b7b0c24c96110a19a33a2f9da5`。[候选身份与来源](../A0/CANDIDATE.md)

| 路径 | 命令及退出码 | 结果 |
| --- | --- | --- |
| 干净镜像 `sha256:d4594bb2300cba11f41c2f27923eb56f63d9988909c402f9c95517d1e362c899` | `pacman -Q fqapp` 1，`pacman -T <实包依赖>` 127 | fqapp 未装，23 项直接依赖中缺 16 项。 |
| 同一干净容器 | `timeout 60s pacman -Sy --noconfirm` 0，`pacman -U --print --print-format '%n %v' --noconfirm /candidate.pkg.tar.zst` 0，随后 `pacman -Q fqapp` 1 | 固定 Arch 2026-11-09 仓库快照解析出 190 项依赖和 fqapp。仅同步数据库和打印交易，未下载或安装交易里的包。 |
| 预装镜像 `sha256:645629bd9cb7368118edca0dafe8acd93e0d70775aa9eec89547ac19fc718e53` | `pacman -Q fqapp` 1，`pacman -T <实包依赖>` 0，`pacman -U --noconfirm /candidate.pkg.tar.zst` 0 | 23 项直接依赖均已满足，普通新装只安装 fqapp。仅在本次容器的 pacman 配置从 `NoExtract` 删除 `usr/share/doc/*`，以便核验包内文档。 |
| 已安装快照，只读复核 | `pacman -Q fqapp`、`pacman -Qi fqapp`、`pacman -Qkk fqapp`、`pacman -Qo /usr/bin/fqapp /usr/share/applications/com.fqapp.fqapp.desktop` 均为 0 | 版本 `1.0.205-1 x86_64`，229 个文件，0 个变化，入口文件归属实包，`Install Script: No`。 |
| 同一只读复核 | `bash -n /usr/bin/fqapp`，desktop、marker/tree 的 `grep -Fx`，已安装 manifest 的 `sha256sum --check`，主程序与 `libfqapi_core.so` 的 `ldd` 均为 0 | desktop 的 `Exec=/usr/bin/fqapp`，launcher 执行 `/usr/lib/fqapp/fqapp "$@"`。已安装标记及清单匹配 A0，两个 ELF 的输出均无 `not found`。core 有共享库无执行权限的常规 `ldd` 提示，未更改权限。 |

安装前核对系统 hooks；实际运行三个已知的容器内系统 hook，为 ConditionNeedsUpdate、图标主题缓存和 desktop MIME 缓存。原安装脚本在 `pacman -U` exit 0 后因镜像缺少 `cmp` 检查工具 exit 127。核对原始 hook 输出后，`docker commit fqapp-issue308-v4-install-pcijfgcr` exit 0，再在该镜像上独立执行静态复核，容器 exit 0。未重复安装。无 fqapp 安装脚本、未声明的 hook 或服务启动。

三条预装路径（预检、安装、静态复核）均为 `--network none`。干净解析使用 Docker bridge 访问仓库快照。所有容器只读绑定候选文件、清单和任务脚本，HOME/XDG 位于专属 tmpfs，无宿主 HOME、音频、显示、日常 bus、keyring 或 Docker socket 挂载。安装进程使用 Docker CPU/内存限制。无产品进程、升级或重装测试。

| 保留资源 | 状态 |
| --- | --- |
| `fqapp-issue308-v4-clean-pcijfgcr` | exited 0 |
| `fqapp-issue308-v4-preflight-pcijfgcr` | exited 0 |
| `fqapp-issue308-v4-install-pcijfgcr` | exited 127（安装后的 `cmp`） |
| `fqapp-issue308-v4-static-pcijfgcr` | exited 0 |
| 安装后镜像 `sha256:469dd55f7334c3ce5a7c328f18b8ccc288ead08f2a9e6fb9c8524199015d70f4` | 本机保留，供后续独占 GUI 验收 |

[命令与退出码摘录](checks.log)保留交易及静态复核。完整原始日志、依赖交易计划、执行脚本和容器 inspect 位于 [取证缓存](/home/david/.cache/fqapp-issue308-v4-20261121/evidence.PCIJFgcr)。
