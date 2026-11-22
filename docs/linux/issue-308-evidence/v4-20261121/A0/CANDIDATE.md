# v4 候选来源与内容核验

A0-META **verified**，A0-CONTENT **verified**。取证时间 2026-11-21 21:41 PST（2026-11-22 05:41 UTC）。

- 上游 `ch6vip/novel-sound` 的 `master` push，提交 `8e4571ad6f318d3aa9cac61130197380559da1c0`，树 `2807bad67b2eb649517af089743e1fea928d6f6e`。
- Linux Arch draft build 完成且成功（attempt 1），Arch job `137035634229` 和上传步骤均成功。[Run 44966189903](https://github.com/ch6vip/novel-sound/actions/runs/44966189903)
- 产物 `fqapp-arch-x86_64-draft-8e4571ad6f318d3aa9cac61130197380559da1c0` 实际下载成功，API 标记 `expired=false`，到期时间为 2027-02-20T00:21:06Z。[Artifact 14731238772](https://github.com/ch6vip/novel-sound/actions/runs/44966189903/artifacts/14731238772)
- 实际 ZIP 为 62,452,309 字节，SHA256 `e37a01ffd11913e1abdceace893f25e61f6344f9c1ca6a3028047353fcb59f61`，与 API digest 相符。

| ZIP 内 SHA256SUMS 条目 | 实测 SHA256 |
| --- | --- |
| `fqapp-source.tar.zst` | `b736d74b50a1a6f166a41bc97775a445acb813f681a0bcb11a55559ded9534b7` |
| `fqapp-bundle.tar.zst` | `68d3807de20c73dd43e2e8f6813513713757bea5404dd4564307f7276b0d29fa` |
| `fqapp-1.0.205-1-x86_64.pkg.tar.zst` | `83cd45bcd1fb4c4119969f2bccafcc1a69d3a5b7b0c24c96110a19a33a2f9da5` |
| `build-manifest.txt` | `1e8db11c83ef6f5f408f06863c5ef1bd9f8d27d218e42f2cfaa5806b3c408595` |

实际 [`.PKGINFO`](PKGINFO.txt) 为 `fqapp 1.0.205-1 x86_64`，23 项必需依赖及 4 项可选依赖与冻结源码配方一致。版本同时匹配冻结提交的 `pubspec.yaml` 和打包配方 `pkgrel`。源码归档的 1,912 个条目逐一匹配 `git archive`（文件、类型、权限和链接）。包内 `source-commit.txt` 匹配冻结提交，包内外 manifest 字节相同，写明同一提交和树。bundle 的 172 个有效载荷条目与包内对应路径一致。包内无 `.INSTALL`、hook、服务单元或桌面自启动项。签名和可复现构建未验证。

| 实际命令 | 退出码 |
| --- | --- |
| `git rev-parse refs/heads/upstream-master-20261121`，`git reset --hard 8e4571ad6f318d3aa9cac61130197380559da1c0` | 各 0 |
| `gh api --method GET 'repos/ch6vip/novel-sound/actions/runs?head_sha=8e4571ad6f318d3aa9cac61130197380559da1c0'` | 0 |
| `gh api --method GET repos/ch6vip/novel-sound/actions/runs/44966189903/artifacts`，同 run 的 `/jobs` | 各 0 |
| `gh api --method GET repos/ch6vip/novel-sound/commits/8e4571ad6f318d3aa9cac61130197380559da1c0` | 0 |
| `gh api --method GET repos/ch6vip/novel-sound/actions/artifacts/14731238772/zip` | 0 |
| `stat -c '%s %n' "$zip"`，`sha256sum "$zip"`，`unzip -Z1 "$zip"` | 各 0 |
| `python3 "$evidence/verify_content.py"`（限额 scope） | 0 |

[内容核验输出](content-verification.log)保留逐项检查。原始 API 响应、ZIP、提取目录、验证脚本和 JSON 位于 [取证缓存](/home/david/.cache/fqapp-issue308-v4-20261121/evidence.PCIJFgcr)。`$zip` 为该目录下的 `artifact-14731238772.zip`。
