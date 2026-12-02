# Issue 308 执行记录与后续阶段计划

## v4 候选批（2026-11-21 PST）

上游 `master` 冻结提交 `8e4571ad6f318d3aa9cac61130197380559da1c0`，树 `2807bad67b2eb649517af089743e1fea928d6f6e`。实际包 `fqapp 1.0.205-1 x86_64`，SHA256 `83cd45bcd1fb4c4119969f2bccafcc1a69d3a5b7b0c24c96110a19a33a2f9da5`。[Run 44966189903](https://github.com/ch6vip/novel-sound/actions/runs/44966189903) · [Artifact 14731238772](https://github.com/ch6vip/novel-sound/actions/runs/44966189903/artifacts/14731238772)

| ID | 验收结论 | 证据 |
| --- | --- | --- |
| A0-META | **verified** | 精确 SHA 的 Arch CI 成功，产物 62,452,309 字节，实际可下载，到期 2027-02-20T00:21:06Z。[候选记录](issue-308-evidence/v4-20261121/A0/CANDIDATE.md) |
| A0-CONTENT | **verified** | ZIP 与四项内部摘要一致，实包版本、源码归档、marker 和 manifest 匹配冻结提交和树。[内容核验](issue-308-evidence/v4-20261121/A0/content-verification.log) |
| A1-INSTALL | **verified** | 干净镜像依赖交易解析通过，预装镜像普通安装通过，Qkk 229/0，launcher 和 desktop 静态核对通过。安装后 `cmp` 探针缺失已用同一安装快照只读复核补齐。[安装记录](issue-308-evidence/v4-20261121/A1-INSTALL/INSTALL.md) |
| A1-READ | **verified** | 候选 B（`bd5273df` 完整包）在隔离 X11 上完成 GTK 导入、三章目录、第二章正文与全书 33.3%，同 profile 读回一致；22 次标题栏关闭全部 exit 0。候选 A 的残留 SIGSEGV 见记录。[2026-11-30 复验记录和截图](issue-308-evidence/v4-20261121/A1-READ/RETEST-5.md) |
| A2-PREP | **部分 verified** | 只读核对当前 USB S/PDIF 输出与镜像中文语音文件。物理输出和人耳听感仍待验证。 |
| F1 | **verified（协议级）** | 服务不可达时中文错误可见且进程存活；同一 PID 在原 socket 重连，连续 18 次 `SPEAK`/`BEGIN`/`END`，无新增 `TTS_ERROR`。ALSA `null` 静默合成，不代表可听语音。[SERVICE-RECOVERY](issue-308-evidence/v4-20261121/F1/SERVICE-RECOVERY.md) |
| A4 | **verified（静默合成）** | 两次在 MPRIS `Playing` 且 SSIP 已 `BEGIN` 时标题栏关窗：103.2/103.7 ms 退出，`exit 0`，无 core，MPRIS/SSIP 释放；同 profile 读回第三章 66.7%。A2 人耳仍 unable。[ACTIVE-TTS-CLOSE](issue-308-evidence/v4-20261121/A4/ACTIVE-TTS-CLOSE.md) |
| S2-08 MPRIS 协议 | **verified（静默合成）** | 私有 bus 定位 owner/PID；读取能力、状态、元数据、Volume/Rate；Pause/Play/Stop 与 SSIP `CANCEL`/`SPEAK`/断开对应，Volume 0.25→`-50`、Rate 1.5→`29`。全局媒体键未验。[MPRIS-PROTOCOL](issue-308-evidence/v4-20261121/S2-08/MPRIS-PROTOCOL.md) |
| S2-06 GTK 备份/日志导出 | **部分 verified** | 真实 GTK 备份导出/恢复、覆盖取消/确认、无效/截断 JSON、读取权限失败、只读目录写入失败；日志 TXT 315 条导出、取消、覆盖、写入失败。成功恢复为空备份；另以合成可移植记录验证非空合并（A 33% 保留、B 50% 新增、重复导入 0 新增、同 profile 重启读回）；18.27 MB 拒绝、70,000 条拒绝、15.19 MB/9,000 条进入预览且 28 个加密箱哈希不变。真实冲突/tombstone、本地书籍合并与按书 TXT 未覆盖。[S2-06](issue-308-evidence/v4-20261121/S2-06/S2-06.md) · [合并增量](issue-308-evidence/v4-20261121/S2-06/merge/MERGE.md) · [大小/记录上限](issue-308-evidence/v4-20261121/S2-06/limits/LIMITS.md) |
| S2-06 按书 AI 资产导出 | **verified（限隔离 X11/合成数据）** | 空态 verified；A/B 两书各 1 条反馈与本书提示词恢复后，选择框列出两书，导出文件只含各自反馈/本书提示词，保留书架 102/进度 51，无串入；全新 profile 导入 A 后恢复 102 收藏、51 进度、1 章反馈，按书列表只列 A。原候选 `1.0.207-1` 上 C-only failed（`bookIdsWithAssets()` 未扫描 `allBookOverrides`）；PR #533 修复后在包含 #530 的完整包 `ddbe1931` 上复验：列表显示 C、导出 AI 段只有 C 的本书提示词、全新 profile 往返仍列 C，两次关闭 106/107 ms 均 exit 0。未覆盖真实资料、并发及按书导出自身的 16 MB 生成路径。[AI-EXPORT](issue-308-evidence/v4-20261121/S2-06/ai-export/AI-EXPORT.md) |
| S2-02 第二实例 | **verified（限同 HOME 拒绝）** | 同 HOME/bus/display 再启动 `rc=23`（56 ms），stderr 为 writer lock；未创建窗口，第一实例存活，26/26 加密箱 SHA256 不变，书架 A 33%/B 50%；第一实例关闭 `exit 0`。[S2-02](issue-308-evidence/v4-20261121/S2-02/second-instance/SECOND-INSTANCE.md) |
| S3-08 Secret Service 缺失/恢复 | **部分 verified** | 无 `org.freedesktop.secrets` 时应用拒绝进入首页、未创建 Hive，日志 `libsecret_error: Failed to unlock the keyring`；同 bus 启动空密码 keyring 后同一 PID 重试成功，生成 12 个 `*_enc.hive`；同 profile 重启进入首页、空书架，最终 26 个 `*_enc.hive`、0 个未加密 `.hive`。错误密钥场景：fresh keyring 启动拒绝进入首页，26/26 加密箱 SHA256 不变、0 明文、0 quarantine；换回原 keyring 后同一 PID 重试仍失败，重启读回 A 33%/B 50%。未覆盖真实用户 keyring、并发与物理桌面。[S3-08](issue-308-evidence/v4-20261121/S3-08/S3-08.md) · [错误密钥](issue-308-evidence/v4-20261121/S3-08/wrong-key/WRONG-KEY.md) |
| S3-08 锁定 keyring/错误密码 | **部分 verified** | 非空密码 keyring 正常建数据（28 加密箱、第二章 33.3%）；以错误密码启动后 collection `Locked=true`，应用拒绝进入首页、显示本地数据错误，28/28 加密箱 SHA256 不变、0 明文、0 quarantine；换回正确密码后新进程读回 2/3 与 33.3%。同 PID 重试结果不明确，未判定；无可用 prompter，不覆盖用户在提示框输错/取消。[LOCKED-KEYRING](issue-308-evidence/v4-20261121/S3-08/locked-keyring/LOCKED-KEYRING.md) |
| S3-08 删除/损坏 keyring | **verified（限隔离 X11、合成密码 keyring）** | 删除整个 keyring 目录或破坏 `login.keyring` 前 64 字节后，应用均拒绝进入首页并显示本地数据错误；28/28 加密箱 SHA256 不变、0 明文、0 quarantine，两次故障下标题栏关闭均 `exit 0`；恢复同一 keyring 基线后读回书架 2/3、第二章与 33.3%。不覆盖提示框输错/取消、活跃写入中删除/损坏、并发、磁盘满、物理桌面；删除的 keyring 本身不可恢复。[KEYRING-DESTRUCTION](issue-308-evidence/v4-20261121/S3-08/keyring-destruction/KEYRING-DESTRUCTION.md) |
| S3-08 恢复中断 | **verified（单次中断）** | 100 收藏/9000 进度合成备份，历史首次写入后 `SIGKILL` `exit 137`；同 profile 重启正常，26 加密箱、0 明文、0 quarantine；重试新增 0 收藏、8910 进度、0 已看，保留 190；导出 102/9002 无重复，A 33%/B 50% 不变。[RECOVERY](issue-308-evidence/v4-20261121/S3-08/recovery-interruption/RECOVERY.md) |
| S3-01 SIGTERM/SIGKILL | **verified（启动安全）** | `SIGTERM` `exit -15`、`SIGKILL` `exit -9` 后均可同 profile 启动并读回第三章与 66.7%。异常终止不等于优雅关闭；无活跃下载/TTS/恢复任务。[SIGTERM-SIGKILL](issue-308-evidence/v4-20261121/S3-01/SIGTERM-SIGKILL.md) |
| S3-06 候选间升级 | **verified（隔离 X11）** | 全新容器内 `1.0.205-1`（`8e4571ad`）GTK 导入三章并读到 33.3%，`pacman -U` 升级到 `1.0.207-1`（`360aaa63`），交易 exit 0；28/28 加密箱 SHA256 不变、0 明文，Qkk 229/0；同 profile 重启读回书架 2/3、第二章 33.3%，关闭 exit 0。两包均为 draft artifact，不是正式发行升级路径。[S3-06](issue-308-evidence/v4-20261121/S3-06/S3-06.md) |
| S3-06/S3-07 降级 | **unable-to-verify** | 反向 `pacman -U` 显示 `downgrading fqapp (1.0.207-1 => 1.0.205-1)`，旧二进制能读回 33.3%；但无降级合同，只记二进制回退观察，不通过 S3-07。 |
| S3-03 恢复中关窗 | **部分 verified** | 100 收藏/9000 进度合成备份，第一次写历史后约 56 ms 点击标题栏 ×，窗口 284 ms 内消失、`exit 0`；重启后 28 加密箱、0 明文、0 quarantine；关窗前写入 184 条，重试补齐 8916 条进度，导出 100/9000 均唯一，本地书仍为 33.3%。关窗保留部分记录、需重试补齐，不是事务性提交；下载/媒体中关窗未验。[RECOVERY-CLOSE](issue-308-evidence/v4-20261121/S3-03/recovery-close/RECOVERY-CLOSE.md) |

[PR #530](https://github.com/ch6vip/novel-sound/pull/530) 已 ready，head `bd5273df`，CI 通过，未合并；[PR #533](https://github.com/ch6vip/novel-sound/pull/533) 修复按书 AI 导出的 C-only 缺口，head `19bfb26`，8 项 CI 通过，未合并。A1-READ、F1、A4、S2-08 私有 MPRIS 协议、S2-06 部分路径与按书 AI 导出、S3-01 信号启动安全、S3-06 候选间升级、S3-08 缺失 Secret Service、错误密钥、锁定 keyring、删除/损坏 keyring 与恢复中断，以及 S2-02 第二实例拒绝已在完整候选包上完成；A2 的物理中文听感仍 unable-to-verify；A3 依赖可听媒体会话，未执行；全局媒体键未验；S3-07 无降级合同。

## 当前状态：PR419新窗口关闭复验通过；临时日志已移除，待最终CI及后续验收

本节为最新摘要；其后历史记录按原时间和revision保留，不提升为当前候选通过。[最终方案 v3](ISSUE-308-PHASED-PLAN.md)已整合三方意见，[更新前完整台账](issue-308-evidence/planning-next-20261116/EXECUTION-before-v3.md)保留。规划任务完成不等于验收任务完成。

| 项目 | 当前事实 | 尚未证明 |
| --- | --- | --- |
| 基础/平台修复 | 四批基础与五项平台补齐、#366/#369/#373均已合并 | Linux全功能验收 |
| #394 TTS连接错误 | 2026-11-16T01:31:21Z合并5977625e；原七类CI成功；native失败路径/生命周期与24项TTS测试已有对应源码结果 | 合并后包的正常错误UI、重试、人耳发声和活跃退出 |
| 历史c9ff候选 | 内容核验、23预装依赖安装、Wayland出窗/backend healthy；用户截图支持第二章/33.3%以及恢复后的读回 | 干净依赖解析、正常活跃关窗、完整资料安全 |
| 人耳TTS尝试 | 旧候选点击朗读发生SIGSEGV，#394修复已合入 | 不能仍只记未尝试；新包复验未执行 |
| 另一取消线程崩溃 | PID372722已发生；已有方法3600次未复现 | 没有修复或不同根因的证明 |
| PR诊断包 | checkout190796ec，content-verified，未安装/运行；tree与PRhead一致但与合并master不同 | 不改称master包，不作v3主候选 |
| v3冻结候选 | f01c7738a8993363e290936fb707ab4a1db3170b；run43844848753/artifact14214408561；A0 content-verified，实际1.0.204-1 x86_64；A1预装依赖安装/静态核验通过；默认入口启动/窗口元数据/backend healthy/首页接口200局部verified | 干净依赖解析、GUI导入/阅读、正常退出读回、人耳声音、签名及可复现构建均未验证 |
| 上游tip快照 | cc6eb588，只比f01c多contributors.svg，无精确tipLinux产物 | 不写tip已验证；无需为图片强制重建 |
| GTK/TXT/听书/S3 | GTK覆盖保护有历史定向通过；TXT完整矩阵、真实听书、完整S3仍缺 | 旧结果不能转写新包通过 |
| 发行/#308 | preview/stable无Linux资产；#308 OPEN；S4决策未定 | 不自动Release/AUR/签名或关闭Issue |

## v3 任务台账

下列按新候选逐项记录；A0 已执行并核验，不复用旧候选的 A1 及运行通过状态。最小下一批截至A2；A3/A4随后形成同候选闭环。详细前置/停止条件以最终方案为准。

| ID | 执行状态 | 验收/依赖 |
| --- | --- | --- |
| A0-META | executed | verified；实际API与下载记录支持冻结run/artifact可获取性及commit/tree |
| A0-CONTENT | executed | verified；仅content-verified，详见本批A0归档 |
| A1-INSTALL | executed | verified_installation_static_only；23项预装依赖普通安装/Qkk227/0；非干净解析 |
| A1-READ | partial / normal-close failed | 人工确认TXT导入、第二章正文及重开读回；数值进度未报。关窗后core199141（LuaJIT/Flutter unwind）否定正常退出通过；ready=false |
| A2-PREP | executed / verified_for_preparation_only | 静默准备可与候选线并行；旧设备/服务状态不延用 |
| F1 | executed / failed | 不可达时中文错误UI可见、当时进程存活；恢复续测core273502，未完成同进程恢复；修复59426e5a本地回归通过，新包未验 |
| A2 | blocked | 待F1最小路径和当前音频前提；产品中文人耳 |
| A3 | blocked | 待实际媒体与明确owner；协议/全局键分列 |
| A4 | blocked | 待实际朗读与owner识别，正常关窗四结果+新进程读回 |
| A5 | blocked | 各必测结果齐备后按范围整合，不自动关闭#308 |
| B1/B2/B3 | planned | TXT/听书前提独立；不阻塞本地TTS |
| C1/C2/C3 | planned | 对应能力生命周期；隔离副本资料故障可独立准备 |
| C4 | unable prerequisites | 新包实值1.0.204-1，已知包仍同版本；缺可区分版本对不算升级 |
| X1 | unresolved incident | 不预设更多压力次数；复现任务结束不等于事件解决 |
| S4 D1–D5 | undecided | 材料可并行，默认实验CI-only/#308 OPEN |

Linux视频继续关闭，代理/TUN/既有路由、TLS、fail-closed、单写者、匹配keyring及数据保全合同不变。新方案拒绝把改父shell变量当成更新运行中客户端环境；F1启动前固定socket，恢复时在同地址启动服务。GUI工具拒绝采用人工接续，不绕过权限或编造通过。

规划整合批只读核查关键远端状态、归档三份规划输入并更新两份本地Markdown；该历史批未运行验收。当前执行批已完成 A0 内容核验、A2静默准备、A1安装静态核验及本地证据整合，A1-READ已局部执行、等待人工接续；F1/A2前提仍未满足；未改源码或远端Issue/PR。Issue正文仍有“#366待合并”等过时状态，本轮未发布修改。旧“#394待合并”记载只作为下方历史。

## 历史验收与实施记录（以下均按原候选/日期适用）

### A0 内容身份归档（2026-11-15 UTC）

[候选报告](issue-308-evidence/stage-a-20261114/A0/CANDIDATE.md)、[ready 合同](issue-308-evidence/stage-a-20261114/A0/candidate-ready.json)、[结果 JSON](issue-308-evidence/stage-a-20261114/A0/result.json)与[集成记录](issue-308-evidence/stage-a-20261114/A0/INTEGRATION.json)已归档。固定 source `c9ffddbbf3c976ccc5735fc7daaf4d6f4426efa8`、tree `9de3a20d5b3caae6f8c9bac10acb5aa6070d5db3`；run `43499842063`／artifact `14073009033`；实际包 `fqapp 1.0.204-1 x86_64`，包 SHA256 `af0c19f7dc50fdcd158fa54e51f085a7fd64ed07c478c628a0dde8d76631904c`。

已有命令证据支持 ZIP/API digest 与大小、归档四项摘要、source marker／manifest、source 1837 条目与目标源码及 package/bundle 170 文件一致；正向命令 exit 0，故意错误摘要 exit 1。整合时复核 ready/result 身份与现有证明一致，未重复下载或重算全部摘要。89 份交付报告／JSON／命令记录经秘密与签名 URL 模式检查未发现命中，未复制包或完整 profile。

根工作区在指定 integration 且干净后执行 `git merge --ff-only t3/verify-issue-308-artifact`，exit 0 / Already up to date；HEAD 保持 c9ff。无源码变化、空提交、PR 或 force-add；worktree 保留至全批结束。A0 仅证明内容身份；A0 整合时 A2-PREP 仍 running，A1 blocked 于环境，A2–A4 未执行；后续环境就绪见下一节。UTC 下载／报告为 2026-11-15，本地 America/Los_Angeles 日期为 2026-11-14，两者不混用。

### A2-PREP 准备验收归档（2026-11-15 UTC）

[环境报告](issue-308-evidence/stage-a-20261114/A2-PREP/ENVIRONMENT.md)、[ready 合同快照](issue-308-evidence/stage-a-20261114/A2-PREP/environment-ready.json)、[验证 JSON](issue-308-evidence/stage-a-20261114/A2-PREP/validation.json)与[证据索引](issue-308-evidence/stage-a-20261114/A2-PREP/INDEX.md)已接收。执行状态 executed，验收仅 verified_for_preparation_only。合同候选 revision、包路径及 SHA256 与 A0 一致；安装和物理探针分离，23 项依赖 pacman -T exit 0，属于预装依赖环境，未证明干净依赖解析安装。

已核对现有正反命令记录：Wayland roundtrip／Pulse 查询、私有 HOME/XDG／bus／keyring 合成 canary 和中文语音枚举成功；缺 ready 或必要标志的调用拒绝。原票未安装、未开产品窗口、未发声。默认 S/PDIF 未静音且 30% 不能替代外接声学链路及用户人耳确认；私有 bus 不能替代全局媒体键。准备结束时任务服务停止仅是该票结束快照，后续安装票另记。

根工作区在指定 integration 且干净时执行 `git merge --ff-only t3/prepare-isolated-environment`，exit 0 / Already up to date，HEAD 保持 c9ff。仅归档已审查报告／JSON 和少量日志，不复制私有目录、密钥、完整 profile 或未审查日志；没有重复运行环境探针／安装／服务，没有空提交、PR、force-add 或 worktree 清理。A0 保持 verified；A1-INSTALL running（不启动），A1-UI blocked 于安装，A2–A4 未执行。本地日期仍为 2026-11-14，不与 UTC 执行日混用。

### A1-INSTALL 安装子项归档（2026-11-15 UTC；本地 2026-11-14）

[安装报告](issue-308-evidence/stage-a-20261114/A1-INSTALL/INSTALL.md)、[ready 合同](issue-308-evidence/stage-a-20261114/A1-INSTALL/install-ready.json)、[静态结果](issue-308-evidence/stage-a-20261114/A1-INSTALL/static-result.json)、[命令记录](issue-308-evidence/stage-a-20261114/A1-INSTALL/commands.jsonl)与[整合复核](issue-308-evidence/stage-a-20261114/A1-INSTALL/INTEGRATION.json)已归档。执行 executed，验收仅 verified_installation_and_static_boundaries_only：23 个依赖预装环境的普通 `pacman -U` exit 0；安装前 fqapp 查询 exit 1，安装后 `fqapp 1.0.204-1` 查询 exit 0；Qkk 两次均 exit 0、227 total files / 0 altered files。不是干净依赖解析、升级或产品运行验收。

安装新容器中只移除命中包内文档的精确 NoExtract token `usr/share/doc/*`，保留同列 GTK 文档及其他规则；未改基础镜像或宿主。静态文件清单为 176 个非目录文件，desktop 实际 `Exec=/usr/bin/fqapp`，source marker 绑定 c9ff；主程序及 core 库 ldd 均 exit 0、无 not found，未证明延迟加载或启动。首次安装及 Qkk 成功后，验证器错误期待 `Exec=fqapp` 导致 exit 1；[原失败](issue-308-evidence/stage-a-20261114/A1-INSTALL/failure.json)与[方法纠正](issue-308-evidence/stage-a-20261114/A1-INSTALL/method-correction.json)保留，同一容器仅续跑静态检查，没有重复安装。

整合时逐对象核对当前 A0 candidate-ready、安装 ready、runtime 与 environment installed-image 的完整 candidate 一致；读取真实本地镜像 ID `sha256:e3ec34ff73bebe09c185d3f6c0bc4e3c7d919c02816939765377a72d40167d50` 与 installed-image 标记一致，安装容器 stopped / Pid=0 / exit 0。该 ID 是本地内容 ID，不是注册表签名。根工作区在正确 integration 且干净时 ff-only 整合 `t3/a1-pacman-install`，exit 0 / Already up to date，HEAD 保持 c9ff；无源码提交、PR、force-add 或 worktree 清理。归档仅经审查报告／JSON与选定日志，未复制镜像、私有目录、完整 profile 或密钥。

A1-UI 正在执行，由其独占 runtime/ui 及物理会话；A2–A4 未执行。用户确认当前 S/PDIF 可试听属于输出前提，尚无本候选产品声音通过结论。安装静态 ready 不放行默认入口、本地阅读、在线桥接、TTS 人耳、MPRIS 或生命周期；#308 保持开放。

### A1-UI 部分执行归档（2026-11-15 UTC；本地 2026-11-14）

[执行报告](issue-308-evidence/stage-a-20261114/A1-UI/RUNTIME.md)、[结果](issue-308-evidence/stage-a-20261114/A1-UI/result.json)、[GUI 拒绝摘录](issue-308-evidence/stage-a-20261114/A1-UI/gui-transcript.md)、[首页截图](issue-308-evidence/stage-a-20261114/A1-UI/initial.png)与[证据索引](issue-308-evidence/stage-a-20261114/A1-UI/INDEX.md)已归档。A1-INSTALL 保持 verified_installation_and_static_boundaries_only；A1-UI executed / partial，验收为 unable_to_verify_local_reading_and_restart。固定 c9ff 候选、1.0.204-1 和已安装镜像 e3ec34ff… 相同，仍是 23 项预装依赖安装，未重跑安装或 A0 全量校验。

默认 desktop `gtk-launch com.fqapp.fqapp` 经容器 `/usr/bin/fqapp` 启动真实物理 Wayland 窗口；截图支持首页列表、文字及导航渲染，后端日志报告 running / healthy。system bus 缺失警告与首页／搜索 BackendRequestAborted 同时保留；未验两类详情，首页局部观测不等于完整网络桥接通过。fixture 仅已准备，未经 GUI 导入。

GUI 后台输入被 background_unavailable 拒绝，前台输入被 `foreground_unavailable (unsupported_operation): production Hyprland input plugin is unavailable` 拒绝，工具明确 nothing was sent；私有 bus 无 org.a11y.Bus，未获得语义树。故本地导入、正文／选章、进度、正常关窗与重开均 unable，不能认定产品失败，也不能算通过。A2–A4 blocked / 未执行；没有朗读、发声、人耳或 MPRIS 通过结论。

父正在协调用户手动 GUI 接续。收尾快照中主进程和容器仍活跃，原产品 PTY 70288 保留；不得将容器终止替代正常产品关闭。宿主默认输出已变为蓝牙，容器仍固定启动时 S/PDIF；变化来源未归因，发声前须重新确认物理输出，不能沿用旧确认或擅改音量／路由。本次整合未操作 GUI、容器或音频。

根 integration 在干净工作区执行 `git merge --ff-only t3/a1-ui-acceptance`，exit 0 / Already up to date，HEAD 保持 c9ff。归档必要报告、截图及脱敏日志，未复制私有 profile/keyring/密钥、Cua socket 或完整应用日志；不提交、PR、force-add 或清理 live 会话。其余批次及 #308 保持未整体放行。

## 历史批次：2026-11-13 短剧／漫剧详情加载修复

- **master 同步：** 已合入 `943afeec` 并推送 `eaeb9532`，解决 #373 唯一宿主 FFI 格式冲突；三项重复测试保留一份，Linux 代理断言保留。合并后 87 项定向测试、analyze 和格式门通过；合并后完整 Flutter：4020 passed、4 skipped、0 failed、exit 0（--concurrency=2，2 CPU／6 GiB）。 `eaeb9532` 的六类 CI 均 SUCCESS，GitHub 当时为 MERGEABLE；后续 #369／#373 已合并，见当前状态。


- **用户验证通过：** 新构建中两类详情均不再持续加载；截图显示简介、目录和书评。Linux 视频播放仍按既有能力门禁拒绝；用户明确选择本轮只完成加载修复。
- **已确认原因：** Linux NetworkManager／D-Bus 探测逸出异步错误且 Future 未完成，原 try/catch 无法处理，页面在详情请求前持续等待。
- **修复：** `c0a2a84e` 已提交并推送至 [PR #373](https://github.com/ch6vip/novel-sound/pull/373)，该提交后来随 #373 合入上游，见当前状态。仅在共享 Linux 网络形态探测边界捕获该异步失败，并将不响应探测限制在 2 秒内；返回未知状态，保留手动请求和后台 Wi-Fi 缓存各自既有策略。不改网络配置或视频门禁。
- **验证：** 新回归两例红→绿；相关四文件 77 项通过；完整 analyze、真实 Linux release 构建通过。完整 Flutter 4020 passed、4 skipped、0 failed，exit 0（--concurrency=2，2 CPU／6 GiB）；此前单次全量代理探测失败保留历史记录，本轮不再复现。

证据：[修复报告](issue-308-evidence/detail-loading-20261113/RESULT.md)、[定向回归](issue-308-evidence/detail-loading-20261113/green-final.log)。


## 历史批次：2026-11-13 注册故障恢复

- **运行结果：已验证恢复。** 用户提供首页正常显示的截图，并明确确认“问题被妥善修复”；真实注册在同一源码 `ed692e2f` 下连续两次成功（3626／3065 ms）。
- **原因：已确认代理规则拒绝。** 同期只读代理日志记录 `log.snssdk.com:443` 命中 `RuleSet(reject)`，最终 `REJECT`；旧域名放行规则位于拒绝规则之后。重复点击重试会新建请求，但不能改变拒绝规则。
- **环境修正：已执行。** 在当前配置既有 prepend 机制持久化精确规则 `DOMAIN,log.snssdk.com,DIRECT`，沿用原有该域名族的出口选择。运行控制器重载成功且首条规则核实通过；保留 TUN／其他过滤，仅放行精确主机。该环境修正不是公共客户端自动修改网络规则的功能。
- **公共产品补丁：已提交并推送 `f246a830` 至 [PR #373](https://github.com/ch6vip/novel-sound/pull/373)，当时新 head CI 待验证、保持 Draft；现已合并。** 注册连接错误显示必需域名及拦截排查指引；非网络设备池错误不再误报为 VPN 问题。README 说明精确例外、优先级与自行选择的出口；不宣称所有 TLS 错误均为广告拦截。当前用户确认的窗口仍是 `ed692e2f` 本地 release 构建，不含后续提示文字，不代表 CI 包身份验收。
- **验证：** 定向 Flutter 18 项通过，完整 analyze 无问题；全量 Flutter 为 4016 passed、4 skipped、1 failed（exit 1）：未修改的 local_proxy_discovery_test.dart 中一个 SOCKS5 分片探测用例未返回候选；单独复跑同文件 20 项全部通过（exit 0）。该文件设置 250 ms 探测时限，但本轮未证实失败根因，不将复跑通过写成全量通过。注册／首页恢复与 UI 提示回归分别记证据，不相互替代。
- **范围：** 本次不放行整书 TXT、实机 TTS／MPRIS、完整 S3、升级降级或 S4 发行门槛；#308 继续开放。#362 同症状尚未确认同源。

证据：[恢复记录](issue-308-evidence/proxy-20261113/registration-recovery/RECOVERY.md)、[真实注册结果](issue-308-evidence/proxy-20261113/registration-recovery/register-after.txt)、[定向回归](issue-308-evidence/proxy-20261113/registration-recovery/error-test-green.log)。代理配置及凭据备份仅保留在本机私有目录，不归档到仓库证据。


更新快照：2026-11-13 UTC。设备注册／首页故障已在当前本地 release 构建及精确域名规则下验证恢复，详见文首；原验收任务保留。本续批已归档S2-04有限操作序列的资料／安装写入边界、整书TXT前提追踪、隔离S3子项及物理声音静默准备；见第5.3节。历史revision和失败证据保留，后续修复结果另行绑定候选，不预判通过。

**S0／S1已交付，PR #366已合并。S2-01、S2-02普通生命周期、S2-03／05结论保留原候选和隔离范围；S2-04在新候选有限真实操作序列中通过（227条初末记录一致、Qkk227／0、选定syscall集合内/usr与/opt写请求0），不覆盖整书TXT。S2-06旧75fd为18 pass／2 failed／1 unable；新候选GTK覆盖修复范围16 pass／0 fail，整书TXT仍unable。S3普通关窗、TERM／idle KILL重启及缺失provider拒绝／恢复子项已验证，完整矩阵未完成。S2-07／08仅静默准备verified，其后注册曾失败，现已确认首页恢复，但仍未发声／人耳通过。PR #369／#373 均已合并；此前 Merge 权限拒绝仅为历史交付记录。S4决策未完成，#308整体不放行。**

当前阶段方案 v2：[ISSUE-308-PHASED-PLAN.md](ISSUE-308-PHASED-PLAN.md)。持续跟踪：[Issue #308](https://github.com/ch6vip/novel-sound/issues/308)，最近回读快照为 OPEN；本文整合未重新查询实时状态。

## 1. 当前完成情况

| 阶段或任务 | 当前状态 | 完成边界与剩余事项 |
| --- | --- | --- |
| S0-01～05 | 历史补证完成；最新候选仅元数据已知 | 旧包历史保留；75fd候选身份与隔离环境见第4／5节，不等于物理使用验收 |
| S1-01～03及审查修正 | 已实施、验证、合入上游 | 缓存提示、备份设备措辞、语音设置指引及两项维护者反馈已交付 |
| S2 环境准备 | 历史隔离虚拟X11环境已证明；当前资源需刷新 | 任务容器内HOME/XDG、私有D-Bus／测试keyring、Xvfb／Openbox已证明；无宿主挂载或设备，不覆盖物理声音／GPU／Wayland |
| S2-01 | 已执行；限定环境通过 | 初次普通安装exit0、Qkk exit1的失败保留；新容器只去掉NoExtract的`usr/share/doc/*`后原包普通安装exit0、Qkk exit0 |
| S2-02 | 已执行；ordinary lifecycle subset有限通过 | session2／3默认desktop入口、真实main出窗／backend健康、第二实例23、自然关窗0、24个默认Hive重新打开；不证明真实资料／自定义读写／首次干净profile |
| S2-04 | 有限序列通过 | 新候选默认启动→合成TXT导入／阅读→缓存空态／设置→关窗；227条包记录初末相同、Qkk227／0；选定syscall集合内/usr／opt写请求0；整书TXT及未执行功能不覆盖，见5.3 |
| S2-03 | 已执行；同版本卸载重装通过 | 176个包文件移除；64个任务资料／配置／keyring文件保留；原包重装后两本合成书及章节／章内进度读回通过；不算版本升级 |
| S2-05 | 已执行；隔离虚拟X11合成资料通过 | GTK成功导入TXT／EPUB、书架、正文及第2章／章内50%在新进程与重装后均恢复；非真实资料／全格式验收 |
| S2-06 | 已执行；旧75fd候选整体failed | 18 pass／2 failed／1 unable；备份与日志同根因无确认覆盖，整书TXT缺缓存前提；429697b0源码修复已集成，原工作树41项定向测试／analyze通过，两轴审查无确定发现；PR #369现已合并；全量4002／14／0绑定429697b0；新候选修复范围16项GTK通过，整书TXT仍unable |
| S2-07～08 | 历史静默准备通过；当前需刷新，业务验收未完成 | 私有服务／显示连接／中文枚举非发声；此前注册与详情阻塞已在旧本地构建恢复；最新包、听书／TTS／MPRIS及人耳仍待验 |
| S3-01～08 | 隔离子项已验证，整体未完成 | 普通关窗、TERM／idle KILL后真实UI进度读回；缺失且不能激活provider拒绝业务、原字节保留、恢复读回；独立退出入口unable，其他矩阵未验，见5.3 |
| S4 D1～D5 | 决策材料已交付；决策未完成 | 见[S4材料](issue-308-evidence/S4-DECISIONS-20261113.md)；分发／支持承诺／权利与签名／歧义合同／关闭门仍待选择 |

PR #366／#369／#373均已合并；此前账号Merge权限拒绝仅保留为历史事实，不再是当前依赖。合并不增加物理桌面、资料兼容或正式发行证据。两条自发评论已按用户要求合并为[保留评论](https://github.com/ch6vip/novel-sound/pull/369#issuecomment-6848920125)，另一条已删除，不再引用；自动watch已unwatch。本轮已只读核查远端合并状态；当前未持续监控。

## 2. 源码与产物分别绑定

| 对象 | 已核实事实 | 可以支持的结论 |
| --- | --- | --- |
| 首批上游基线 | `13910e134dfe1c6d250e8fe12f4f3bd118f37dd6` | 旧候选来源及首批变更比较起点 |
| 首批中间 head | `bcc6a9cda714a9e373a7a0f98deff8b2e788e931` | 当时完整 Flutter 3994 passed／14 skipped及独立静态复审，均属历史结果 |
| 最终受测 PR head | `47295e19472d46a33175d78886716e55ee96a63f` | 缓存页31项、全仓分析、完整 Flutter 3999 passed／14 skipped／0 failed、exit 0；六类 PR CI 全部成功 |
| 上游合并提交 | `75fdc2f3b62d9b66d4c7e5da677ed62a4e222aa5` | [#366](https://github.com/ch6vip/novel-sound/pull/366) 于 `2026-11-13T06:17:51Z` 合并；当时查询 master 为此 SHA，不作为当前远端tip声明 |
| 合并后 Linux CI | [run 43377719898](https://github.com/ch6vip/novel-sound/actions/runs/43377719898)，push/master，head=`75fdc2f3`，completed/success | 合并后 Linux 工作流成功，并有候选 artifact；不把 PR head 的3999项自动改称合并 revision 的全套测试 |
| 新候选 artifact | [14016085051](https://github.com/ch6vip/novel-sound/actions/runs/43377719898/artifacts/14016085051)，`fqapp-arch-x86_64-draft-75fdc2f3b62d9b66d4c7e5da677ed62a4e222aa5`，60,316,757 bytes；未过期，`2027-02-11T06:17:54Z` 到期 | 本批已下载并核验；实际包1.0.204-1／x86_64、source marker、manifest及校验记录一致；安装与运行证据另列，不代替正式发行信任 |
| 旧候选实际包 | `fqapp-1.0.204-1-x86_64.pkg.tar.zst`，绑定 `13910e13` | 既有 SHA256SUMS 四项及包内 source marker已核对；不包含本轮 S1 修正 |

历史集成分支 `integration/issue-308-linux-followup` 的上一轮记录为 `47295e19`。本批集成分支为 `integration/issue-308-runtime-acceptance`，GTK取证时HEAD `f274b45bb018d30932ca3f81befc37bc5ed983a2`，当时相对受验包源码75fd仅README.md变更；本轮fast-forward后HEAD为 `429697b095d51c80ad55532efc74caf1b7671669`，新增覆盖保护修复，当时尚无对应新包验收；后续head4f99717a及tree等价checkout9704ce72的包核验／GTK复验已完成，见第8节与5.3。不将f274或429697b0重标为旧包源码。原fork、旧候选及历史交接资料保留。工作树／容器清理以第5节本批记录为准。

### 同版本候选的识别与升级边界

已核实的源码版本仍为 `1.0.204+209`，当前 recipe 的 `pkgrel` 为1。本批实际核实新旧包均为 `1.0.204-1`／x86_64；新候选 `.PKGINFO`、`.BUILDINFO`、source marker和manifest已核对。新包SHA256为 `82726a22584c2a39cec4da83d048fd8badd243a8e01750295fadb50f9adc6b64`，绑定run43377719898／artifact14016085051。文件名和版本号不足以区分源码，不能把本批安装称为版本升级。

本轮不修改打包规则。相同版本包的替换可以记录为“同版本候选替换／重装及资料兼容观察”，不冒充版本递增升级或降级。S3-06 的版本升级门、S3-07 的版本降级门，需有可区分的版本对和明确合同；条件不足时标无法验证。正式交付需要同版本重打包时，再确定 pkgrel规则。

仓库 PKGBUILD 的版本和全零校验和是交付脚本会替换的模板，不据此判构建缺陷。校验和用于身份与完整性，不代替可信签名。

## 3. S1 最终交付与验证

| 任务 | 最终行为 | 证据边界 |
| --- | --- | --- |
| S1-01 缓存页面 | 使用 `supportsVideoPlayback`：不支持视频的平台统一显示可执行的缓存管理说明；归档说明和经典统计也不再承诺离线播放。Android／Windows 原引导保留，已有缓存及任务管理保留 | 六种 TargetPlatform、两套主题、空态和已有缓存均有回归覆盖；不证明真实视频播放 |
| S1-02 备份措辞 | “新手机／换手机”改为“新设备／更换设备” | 7项现有页面回归；未为纯措辞新增测试；格式及恢复规则不变 |
| S1-03 语音设置 | Linux“查看语音配置指引”展示既有 Speech Dispatcher 说明；Android 保留原设置调用，其他错误反馈保持 | 原生通道未改；两主题页面／MethodChannel回归，不证明中文实际发声 |

集成提交为 `e2607e3e`、`671f1fbf`、`bcc6a9cd`、`47295e19`。变更仅涉及三页和两个现有测试文件；没有改变备份格式、密钥、视频能力或原生协议。

### 最终 head 47295e19 的实际结果

- 两轮反例分别出现8项、10项失败；修正后缓存页31项全部通过。
- `flutter analyze --no-pub`：exit 0，无问题。
- `flutter test --no-pub --concurrency=2`：3999 passed、14 skipped、0 failed、exit 0，约6分13秒；2 CPU／6 GiB限制。跳过项目不计通过。
- `git diff --check`通过；受测源码、提交和推送内容一致。
- apk、arch、build-windows、dart-gate、format、PR history六类远程检查全部 SUCCESS。
- 维护者两项意见已在[原回复](https://github.com/ch6vip/novel-sound/pull/366#issuecomment-6845469085)说明并完成代码修正；GitHub合并状态已重新核对。

证据：[最终全套摘要](issue-308-evidence/review366-full-tests-summary.txt)、[最终分析日志](issue-308-evidence/review366-analyze.log)、[缓存页回归](issue-308-evidence/review366-green.log)。完整测试日志仍在 `/tmp/fqapp-issue-308-implementation/review366-full-tests.log`。

### 历史证据不覆盖新 revision

`bcc6a9cd` 的3994项结果、[Standards报告](issue-308-evidence/review-STANDARDS.md)和[Spec报告](issue-308-evidence/review-SPEC.md)保留原范围；之后维护者提出并修正了两项文案问题，不将旧“0项发现”当成对 follow-up 的独立批准。完整更新前记录保留为[历史快照](issue-308-evidence/EXECUTION-BEFORE-MERGE-UPDATE.md)。

## 4. S0 取证与环境清点

- S0-01：已确认上游目标并建立独立集成，保留原 fork及资料。
- S0-02／03：旧 `13910e13` 包及历史目录保留；新 `75fdc2f3` 候选身份通过，既有SHA256SUMS四项、包／bundle／source manifest、commit与tree标记一致。详见[候选证据](issue-308-evidence/CANDIDATE-75fd-20261113.md)和[ready记录](issue-308-evidence/candidate-ready-75fd-20261113.json)。
- S0-04／S3-05前提：除历史Arch／Hyprland清点，本批使用独立Arch amd64容器，私有HOME/XDG、D-Bus、测试keyring及Xvfb／Openbox；无挂载、network none、无宿主socket／设备，2CPU／6GiB／512PIDs。隔离证明仅适用于此环境，不等于故障恢复或物理图形／声音通过。见[环境证据](issue-308-evidence/ENVIRONMENT-75fd-20261113.md)及[ready记录](issue-308-evidence/environment-ready-75fd-20261113.json)。
- S0-05：已更新 #308 的首批交付进展，保留历史正文；本轮只更新本地文档，没有发布新的 GitHub说明。

完整旧取证见 [S0／S2准备报告](ISSUE-308-S0-S2-PREPARATION.md)；[包身份](issue-308-evidence/S0-package-identity.json)、[环境清点](issue-308-evidence/S2-environment-inventory.json)和[上游快照](issue-308-evidence/S0-upstream-status.json)均是当时的记录。旧报告“S0-05仅准备”后来已发布；历史环境报告不能替代本批容器环境证据。

## 5. 前批基础验收结果与停止点

原始证据根目录：`/tmp/fqapp-issue308-s2-75fd-20261113`。以下持久摘要与机器记录位于 `docs/linux/issue-308-evidence/`；原始日志、截图和命令退出码仍按摘要中的路径保留，不把摘要当作全部原始证据已迁入docs。

| 工作项 | 已执行与结论 | 证据／限制 |
| --- | --- | --- |
| 新候选 S0-02／03 | verified／ready：精确75fd源码与tree、四项校验、包内身份及source内容核验通过 | [候选](issue-308-evidence/CANDIDATE-75fd-20261113.md)、[机器记录](issue-308-evidence/candidate-ready-75fd-20261113.json)；完整性不等于签名信任 |
| S0-04／S3-05隔离前提 | ready：任务专属容器、非root会话、独立资料／bus／测试keyring；探针完成 | [环境](issue-308-evidence/ENVIRONMENT-75fd-20261113.md)、[机器记录](issue-308-evidence/environment-ready-75fd-20261113.json)；不可外推其他环境或故障结果 |
| S2-01首次安装 | 普通pacman-U exit0，但Qkk exit1，227 files／1 altered，完整性门失败；原证据保留 | [失败摘要](issue-308-evidence/INSTALL-FAILURE-75fd-20261113.md)、[机器记录](issue-308-evidence/install-failure-75fd-20261113.json)；镜像NoExtract跳过doc，不是归档缺文档 |
| S2-01受控重试 | 新容器只删除NoExtract中的`usr/share/doc/*`；同一原包普通pacman-U exit0，精确Qkk exit0：227 files／0 altered；23硬依赖在场，桌面文件／ldd检查通过 | [完整解包](issue-308-evidence/INSTALL-75fd-FULL-EXTRACT-20261113.md)、[ready记录](issue-308-evidence/install-ready-75fd-20261113.json)、[配置diff](issue-308-evidence/pacman-full-extract-20261113.diff)；无nodeps／签名绕过／手造文件。这是预备依赖环境安装，不是干净基础镜像一次pacman-U解析下载证明 |
| S2-02普通生命周期子集 | session2／3连续使用同一合成profile；gtk-launch解析安装desktop入口，真实main PID819／1113；第二实例exit23；Openbox Alt+F4后真实main自然exit0，无超时或强杀替代 | [运行摘要](issue-308-evidence/RUNTIME-75fd-20261113.md)、[机器记录](issue-308-evidence/runtime-result-75fd-20261113.json)；仅虚拟X11、软件渲染和普通关闭，未通过物理桌面／音频或完整S3 |
| S2-02默认资料重新打开 | 两轮backend healthy；各自真实main打开24个原默认Hive及锁，每轮48个相关fd；原inode／bytes保持、无quarantine | 只证明已初始化合成profile的默认stores重新打开；无真实资料、自定义写入读回、独立密钥比较／解密或首次干净profile证明 |
| S2-04子项 | 运行后精确Qkk仍exit0，227 files／0 altered；pacman配置与受控重试后快照相同 | 不代替资料保全、全部实际资料位置或未写安装目录的完整验收 |
| S4材料 | D1～D5状态、选项、依赖及停止条件材料完成 | [决策页](issue-308-evidence/S4-DECISIONS-20261113.md)；没有维护者决策或发布接线 |

**失败与限制不删减：** 初次安装失败仍有效。运行采证 `attempt0-tool-failure` 因缺少xwininfo失败，保留并排除验收；session1缺实时Hive-fd快照，不计完整pair。session2／3才是本批完整证据对。离线环境的API500／推荐错误、缺system bus造成的NetworkManager／logind错误、portal及engine退出警告均保留，不算远程内容、锁屏／挂起或无错误运行通过。

**进程与清理：** 接收时运行证据表明无活的fqapp／Xvfb／Openbox／keyring／session daemon；sleep PID1下仍有第二实例及会话服务zombie，因此不能写“零残留”。父任务随后停止精确成功容器 `fqapp-issue308-s2-75fd-installer-full-extract`（stop exit0），仅作资源清理，不作为main自然退出证据。父任务inspect确认成功和初次失败两个安装容器均为exited，容器文件系统、合成profile／keyring／stores、镜像及失败容器保留。父任务亦在检查含ignored内容为空后无force移除本批运行worker工作树，分支保留；不据此宣称所有容器、工作树或临时证据已删除。详见[后续复核与清理记录](issue-308-evidence/CLEANUP-75fd-20261113.md)；各执行摘要中的running状态是当时交接快照。

**本批停止点已到：** 候选、隔离前提、S2-01及S2-02限定结果、S4材料均已落账；未修改产品以消除观察到的错误。S2其余项和S3矩阵不因这些子项自动通过。

### 5.1 续批：阅读、资料持久化与同版本卸载重装

2026-11-13 UTC，用户要求继续推进后，复用精确75fd候选及任务容器，重新核对原镜像、断网、无宿主mount/device、非privileged及资源边界，启动非root私有会话。未改源码／包／产品配置，未新建PR或Issue。

| 项目 | 实际结果 | 证据边界 |
| --- | --- | --- |
| S2-05 | 真实书架菜单及GTK chooser导入合成TXT（4章）、EPUB（3章）；两书设为第2章、章内50%。正常关窗后新进程恢复书架、正文及相同进度 | 默认desktop入口、虚拟X11／软件渲染；未直接修改Hive；不是实机或真实资料结论 |
| S2-03 | 普通pacman-R exit0，176个原包文件移除；64个任务资料／配置／测试keyring文件在卸载和重装后内容及mode相同。原包pacman-U exit0；重装后两书仍恢复TXT 2/4、EPUB 2/3及章内50%，EPUB正文第14段继续 | 同版本1.0.204-1卸载／重装，不是S3升级降级 |
| S2-04 | 运行及重装后Qkk exit0，227 files／0 altered | 仍不证明全过程未写安装目录或所有资料位置；其余项待验 |

证据：[续批报告](issue-308-evidence/reading-75fd-20261113/READING-ROUNDTRIP.md)、[结果JSON](issue-308-evidence/reading-75fd-20261113/reading-result.json)、[包往返记录](issue-308-evidence/reading-75fd-20261113/roundtrip-result.json)。截图、合成输入、临时采证脚本及命令记录随报告持久保存；原始目录 `/tmp/fqapp-issue308-s2-reading-75fd-20261113`。

实际main PID124→1608→2059；每轮返回书架后Alt+F4，读取Linux `/proc/PID/stat` 的Z状态及exit wait status0。本续批未用waitpid回收，未用driver退出码替代main结果。仍有defunct子进程，不宣称零残留。首个非PTY driver因stdin EOF退出、首次包往返探针因读取zombie/proc权限失败，均保留为方法失败并排除通过依据；后者发生在包变更前。

续批结束时已核对无活产品／会话服务，仅停止并保留该任务容器及合成profile／keyring，未清理其他项目资源。完整GTK备份／取消／失败路径、音频、S3故障及实机未执行；S2-06不因一次本地书籍选择成功而通过。

### 5.2 续批：S2-06 GTK矩阵与覆盖修复

2026-11-13 UTC，沿用75fd源码候选及1.0.204-1原包，在指定任务容器的受控合成HOME、私有D-Bus／测试keyring及虚拟X11中取证。21项结果为**18 pass／2 failed／1 unable，整体failed，不能放行**；未修改产品使旧候选通过。

备份与日志TXT保存输入已有完整绝对路径后按Enter，未出现明确覆盖确认，分别将41字节哨兵替换为337字节备份、18字节哨兵替换为57027字节日志。S2-06-03／14为同一公共保存层覆盖保护缺陷的两次复现；备份恢复保留已有记录通过是另一合同，不能抵消此失败。整书TXT入口缺少缓存书及受控在线目录／章节，S2-06-21仍为unable；日志TXT或公共函数测试不能替代它。

本地签名提交 `429697b095d51c80ad55532efc74caf1b7671669` 已从f274b45b通过 `git merge --ff-only` 集成，仅改 `lib/main.dart`、`lib/services/desktop_platform.dart`、`test/desktop_platform_test.dart`（302 additions／2 deletions）。Linux共享保存层增加明确覆盖确认与已打开文件对象保护，接入既有Navigator；取消／关闭确认保留原文件，路径替换／修改／末级符号链接边界有定向回归，Windows保留既有分支。

修复工作树已有红灯、最终41 passed／0 failed／0 skipped（desktop_platform、book_txt_export、app_bootstrap）及 `flutter analyze --no-pub` exit0证据；本次整合未重跑。**此处为当时交接快照：源码已修且已本地集成，当时尚未独立review、构建新包、GTK复验、push或PR；后续均见第8节更新。**旧75fd两个failed不改写为通过。Linux libc／`/proc/self/fd`依赖及写失败可能留下部分内容的边界保留，不宣称故障原子保存或同inode并发事务隔离。

证据：[GTK报告](issue-308-evidence/gtk-75fd-20261113/S2-06-RESULT.md)、[结果JSON](issue-308-evidence/gtk-75fd-20261113/result.json)、[修复报告](issue-308-evidence/gtk-75fd-20261113/FIX-RESULT.md)、[归档说明](issue-308-evidence/gtk-75fd-20261113/README.md)。54张截图、227条命令、合成可读输入／输出及最终修复日志已持久复制；未复制keyring／凭据／包。0000的2字节不可读故障输入原件保留于tmp，未改权限，归档缺项已明确。原始目录 `/tmp/fqapp-issue308-s2-gtk-75fd-20261113` 及全部旧证据保留。

真实main PID69正常关窗后读取 `/proc/69/stat` 为Z、exit wait status0；driver/session exit0不替代产品退出证明。仅有defunct而无活会话服务后停止精确任务容器，容器／镜像／合成profile均保留；不宣称零残留、实机／Wayland／音频或S3通过。本次merger不操作容器。

### 5.3 历史续批：安装边界、TXT前提与隔离S3

本节仅整合 `/tmp/fqapp-issue308-next-20261113` 的已完成报告和机器结果；[归档范围](issue-308-evidence/next-20261113/README.md)。未运行验收、改源码、Git/GitHub、容器或物理进程；当前integration4f99717a无本票待合源码，不创建空commit／PR，不force-add被忽略的docs。

候选复用run43399473481／artifact14025285406，实际checkout9704ce728f87e82cba634a330654d7505d198a15、tree7dc99101feea2da40480548dfa92c7d88f9086ad，与integration4f99717a相同；包1.0.204-1、SHA256 c798af4a0562af6f97dfdc199038f96f47fb131123db8694aab30d42a6fa8762。不把旧75fd与新候选结果拼为一次全项通过。

| 项目 | 已执行及结论 | 边界／证据 |
| --- | --- | --- |
| S2-04 | 默认启动→GTK合成TXT导入→正文阅读→缓存空态→设置／本地接口→Alt+F4；227条包记录初末完全相同、Qkk227／0；真实fd与成功write证明Documents加密Hive、应用support/backend/imported_books/logs及Mesa cache资料路径 | [报告](issue-308-evidence/next-20261113/txt-install-boundary/REPORT.md)、[结果](issue-308-evidence/next-20261113/txt-install-boundary/result.json)。strace跟踪启动树至结束；选定syscall集合内/usr／opt写请求0，含失败请求；不是仅由静态未变推断未写。不覆盖fchmod／fchown等仅fd元数据操作、外部D-Bus激活服务及未执行功能 |
| S2-06整书TXT | 真实UI本地TXT导入／阅读成功，但在线小说缓存仍空；默认ApiClient经进程内Rust请求，没有现成可配置合成目录／正文入口，前提unable | 成功、抓取取消、保存取消、已有目标确认／拒绝、权限／写入失败、完整性／UTF-8／报告矩阵均unable。未改Hive、patch包、注入loader或冒充上游TLS。Linux代理开放本身也不足以补全固定HTTPS／注册／正文协议前提 |
| S3-01 | 普通关窗main90 wait0；TERM main1179 wait15；idle KILL main1520 wait9；各自在新真实进程UI读回第二章／50%／同第15段正文 | [报告](issue-308-evidence/next-20261113/s3-isolated/REPORT.md)、[结果](issue-308-evidence/next-20261113/s3-isolated/result.json)。普通关闭仅空闲范围；TERM不证明graceful flush，KILL不证明活跃写入安全；独立退出入口未穷尽，unable |
| S3-05／08子项 | 证明隔离后，缺失且不能自动激活的provider拒绝业务并显示本地资料错误；26个Documents与2个keyring文件集合和原字节保留，无新增；恢复原匹配provider后UI读回同进度正文 | [布尔保全结果](issue-308-evidence/next-20261113/s3-isolated/raw/provider-preservation.json)。不覆盖错误密钥、锁定／失响应provider、满盘／只读、活跃写入KILL、恢复中断 |
| S2-07／08准备 | 私有bus／keyring／Speech Dispatcher中文枚举、Wayland连接、物理Pulse输出查询等静默准备verified | [历史READY](issue-308-evidence/next-20261113/physical-audio/READY.md)、[准备结果](issue-308-evidence/next-20261113/physical-audio/ready.json)。仅准备快照；之后父任务启动遇注册失败，修正launcher network-none／DNS后仍500；域名可解析／端口可用不等于注册成功、业务成功或发声 |

安装边界与S3两票各自容器已停止保留；产品main退出与container PID1 sleep停止137分开，均非OOM，不把后者当产品崩溃；仍有defunct，不称零残留。敏感副本只留各自环境，未归档keyring、密钥、完整profile／资料tar或未审查日志；未复制raw的路径按归档说明回到tmp原件。

**当前余项与依赖：**

1. 注册／首页阻塞已恢复：Linux 显式代理缺陷及代理域名误拦截分别处理，公共代码不依赖本机配置；复用受支持的精确域名例外并保持用户选择的出口。当前本地 release 运行通过，PR #373 公共错误指引补丁与后续候选包仍按各自门槛验证。原验收任务保留。
2. 整书TXT：按当前方案 B1 分来源取得可导出的产品书行、新目录和所需正文／同源缓存，再跑 B2 完整矩阵；此前候选缺前提的 unable 保留。整书TXT操作的安装边界仍待补齐。
3. S2-07／08：产品业务启动成立后，用真实产品路径、人耳确认与对应MPRIS实测放行；当前无产品发声／人耳／MPRIS通过证据。
4. S3-01独立退出入口仍unable；S3-02锁屏／挂起、S3-03／04活跃媒体／TTS／下载／恢复关窗和歧义矩阵未验；S3-06／07缺可区分版本对及合同；S3-08其他故障子项未验，整体不放行。
5. PR #369／#373已合并，相关等待结束；当前不持续watch。S4复用既有材料，D1～D5决策尚未完成，继续CI-only实验性，不自动Release／AUR／签名或决定许可。

### 5.4 历史批次：通用代理修复与真实注册复核（恢复结果见文首）

`29da19b7` 已本地合入 integration：Linux 显式代理配置从保存、初始化到共享 Rust 出站策略全部接通，默认保留 OS／TUN／环境路由，显式代理失败不直连回退；不依赖本机端口或特定代理产品。51项定向Dart、完整Rust及analyze已通过；29da19b7完整Flutter为4006 passed／14 skipped／0 failed、exit0。随后a6106923仅重命名私有重试方法，7项启动／重试回归及analyze通过；实际候选尚待完成。

独立审查：Standards硬违反0、低优先级命名建议1；Spec确定代码错误0，真实注册验收缺口1。真实生产Registrar POST仍失败；同TLS配置的诊断请求与独立curl均指向注册目标TLS握手EOF，未收到HTTP响应；一般HTTPS对照成功。来源尚未确定，**不能宣布截图故障已修复或把当前TUN故障归因于显式代理配置**。未禁用代理、修改系统路由、绕过证书或改注册端点。产品窗口仍来自此前候选，本批未替换已安装产品。

详见[复核报告](issue-308-evidence/proxy-20261113/NETWORK-RESULT.md)、[真实POST脱敏结果](issue-308-evidence/proxy-20261113/live-registration-result.json)、[TLS错误链](issue-308-evidence/proxy-20261113/tls-probe.log)、[独立对照](issue-308-evidence/proxy-20261113/tls-independent.json)、[Standards](issue-308-evidence/proxy-20261113/REVIEW-STANDARDS.md)和[Spec](issue-308-evidence/proxy-20261113/REVIEW-SPEC.md)。原始构建／测试证据在 `/tmp/fqapp-issue308-next-20261113/proxy-fix`。[PR #373](https://github.com/ch6vip/novel-sound/pull/373) 在该历史批次为 Draft、head ed692e2f；旧a6106923的apk在宿主FFI旧平台预期失败，已本地复现9通过／1失败，修正后真实FFI10项通过、无skip，定向分析及修改文件格式门通过。当前六类CI全部SUCCESS。分支 `fix/linux-core-proxy-routing` 已推送；当时叠在未合并的#369上并明确依赖，未更改#369分支或评论。Linux run43431267470／artifact14039594338已生成，实际checkout2df964d5、tree c9f5771b与ed692e2f相同；包下载本批无法完成：CLI超过100秒无完成输出后停止，独立有界HTTPS API在TLS阶段EOF；原始记录 `/tmp/fqapp-pr373-candidate`。因此包内身份及运行验收仍未执行，不把CI成功写成候选通过。详见[交付记录](issue-308-evidence/proxy-20261113/DELIVERY.json)。整书TXT、真实声音、完整S3和S4不因本批源码修复放行。

## 6. 后续验收依赖与可观察结果

### S2 桌面功能与安装往返

| 原任务 | 所需前提 | 通过所需的实际结果 |
| --- | --- | --- |
| S2-01 依赖与安装 | 候选身份、一次性环境 | 区分“干净依赖解析成功”和“已预装依赖环境安装成功”；硬依赖与可选能力分开记录 |
| S2-02 启动与重启 | 安装成功 | 默认入口出窗、业务初始化、第二实例、关闭后再启和资料读回；专用runtime脚本不代替默认产品 |
| S2-03 卸载／重装 | 用合成资料完成实际使用，有匹配测试密钥 | 卸载移除包文件并保留应保留的资料和密钥，重装后可读回；同版本替换明确称重装 |
| S2-04 安装文件完整性 | 正常使用后 | 包管理器记录检查及实际资料位置；`pacman -Qkk`不能单独证明资料保全或不曾写安装目录 |
| S2-05 阅读／书架 | 对应 S2-02基础可用 | 阅读、本地TXT/EPUB导入、书架和进度的重启读回 |
| S2-06 原生GTK文件操作 | 默认产品及实际dialog路径可用 | 备份／导出／导入分别记录成功、取消、覆盖保护、权限／写入失败、无效／截断输入；失败不伪报成功 |
| S2-07 听书／中文TTS | 真实输出设备、语音及播放路径就绪 | 音频和状态一致，中文TTS实际发声并由人耳确认；虚拟null输出或语音枚举不足以放行 |
| S2-08 MPRIS | 对应播放基础可用 | 实际支持的控制、状态、媒体owner及退出释放；`CanRaise/CanQuit=false`不列为缺陷 |

准备阶段可先登记可选依赖在场与否，但某项能力需要的服务缺失时，该能力记无法验证，不能因它是 optdepends 就标通过。Wayland原生、XWayland、X11分别记录实际会话和compositor；不强制一次覆盖所有未承诺组合，也不外推未测组合。

### S3 两条线按对应功能放行

| 原任务 | 依赖 | 验收与停止边界 |
| --- | --- | --- |
| S3-01 退出入口 | S2-02基础 | 关窗、应用提供的退出、SIGTERM、SIGKILL分别记录；不存在入口记不适用。SIGKILL只检查下次启动安全，不要求优雅退出 |
| S3-02 锁屏／挂起 | 相应播放功能及真实会话 | 锁屏与挂起分开；区分自动暂停和手动暂停，恢复不重复播放／迟到切章；不可产生真实事件时不标物理通过 |
| S3-03 活跃关窗 | 对应S2功能，不必等全部S2 | 播放、朗读、下载、恢复分别关窗并重启，核对进度、任务、残留进程及owner |
| S3-04 待确认行为 | 相关路径可复现 | 下载队列跨启动、恢复中关窗、keyring等待先观察；只对有歧义的产品选择定合同。未复现不预建修复 |
| S3-05 资料与keyring隔离 | 任何故障实验前 | 实际证明任务资料和私有服务不通向日常环境。纸面设计、空命令探针不能代替；隔离失败即停止注入 |
| S3-06 升级 | 隔离资料与匹配密钥，可区分的新旧版本对 | 升级与读回按合同；只有同版本包时，另记候选替换观察，版本升级门仍待条件 |
| S3-07 降级 | 明确合同、可区分版本或明确的回退实验 | 可支持兼容或安全拒绝并给恢复指引，不承诺无条件兼容；二进制回退不回退schema或密钥 |
| S3-08 故障恢复 | 隔离已证实，受控副本及对应候选 | 错误／不可用密钥、写入失败、异常终止、恢复中断按既有fail-closed与保全要求验证；发现损坏迹象先保全并停该线 |

生命周期线在相关启动和功能可用后可推进；资料线不必等待全部媒体／GTK项目。环境、包身份、物理音频准备、GTK准备与 S4材料可并行；实际实验只在各自前提成立后执行。

### 证据分类与台账

自动化证据、隔离／虚拟环境证据、物理环境证据分别标注，不互相替代。每项至少记录任务ID、源码与包身份、环境及服务版本、操作、预期、实际、退出结果、证据位置和日期；执行状态与“通过／失败／无法验证”分列。真实故障与缺少验证条件分别表述。

## 7. S4 真正待决定的事项

上一轮GitHub查询快照中，[preview](https://github.com/ch6vip/novel-sound/releases/tag/preview) 和 [v1.0.204](https://github.com/ch6vip/novel-sound/releases/tag/v1.0.204) 的资产仍为两个APK、Windows包、SHA256SUMS及VALIDATION.md，没有Linux资产。该快照及固定源码支持Linux仍为实验性CI artifact；本文整合未重新查询实时Release资产。

| ID | 待明确内容 | 未决定时的处理 |
| --- | --- | --- |
| D1 分发与版本 | 继续CI-only、进入preview或正式Release；需要分发同版本重打包时确定pkgrel规则；若加入发布链，明确路径过滤导致没有Linux run时如何处理 | 保持现状；不为制造升级用例擅改版本，不自动接线 |
| D2 支持矩阵 | Arch x86_64范围、实际会话、能力及限制的对外声明 | 只报告实测候选结果 |
| D3 再分发与验证 | 依赖／素材／codec等权利结论，是否需要签名及验证方式 | 不宣称正式发行就绪，不自行建立密钥或签名体系 |
| D4 歧义行为 | 仅对尚未明确的关窗等待、跨启动队列及降级支持作选择 | 先沿用源码／文档已确定的合同并验证；不重复审批卸载保数据、fail-closed等既定要求 |
| D5 Issue关闭 | 哪些门必须完成，哪些可另行跟踪 | #308保持开放；代码合入不自动关闭验收跟踪 |

不自动加入 AUR、新发行格式、新CI矩阵、视频开放或 fork恢复／ownership框架。不将未验收风险写成确认数据损坏。S4讨论不阻塞可独立进行的准备和验证。

## 8. 历史规划整合与本批证据范围

上一轮规划采纳的共同结论：当前状态置顶；明确合并事实；测试／旧包／新artifact分别绑定revision；环境与候选并行；S3按对应功能分线；只问真正歧义的行为合同。

整合取舍：

- 当时新artifact已经存在，故规划以身份核验为前置；本批现已完成该核验，不再将它列为待办。
- 同版本候选可以作替换／重装观察，但版本升级证据仍需适当版本对；不在本轮修改pkgrel，也不把该条件阻塞整个S2。
- 物理音频单列证据门，可以先准备独立会话，不要求所有工作等它完成。
- 工作项的前提和停止条件按实际范围判断，不采用“只有四类阻塞”之类穷尽承诺。
- 当时尚未下载时不预断包内事实；本批已核实`.PKGINFO`、版本、23硬依赖及校验，结果见第2／5节。

规划来源保留为[Codex意见](issue-308-evidence/planning-CODEX-20261113.md)、[Claude Code意见](issue-308-evidence/planning-CLAUDE-CODE-20261113.md)、[dsh意见](issue-308-evidence/planning-DSH-20261113.md)。它们是输入笔记，其中未经执行的建议不自动成为事实，以本文整合状态为准。

| 工具 | 请求配置 | 实际执行信息的可确认范围 |
| --- | --- | --- |
| Codex | `gpt-6.1-sol`，medium，default服务 | 平台provider／model如此报告，未另给executedModel |
| Claude Code | `claude-sonnet-5-5`，effort medium | 平台executedModel为 `deepseek/deepseek-v4.1-flash-1017-cm`；子任务另观察到内部effort配置xhigh，最终生效effort未独立核验 |
| dsh | DeepSeek V4 Flash，reasoning_effort high | 平台记录请求模型，未另给executedModel；子任务自报 `deepseek-v4-flash` |

上表仅是上一轮三种工具的规划执行元数据，Claude Code实际后端与请求不同，不宣称三个独立模型一致批准。上一轮确实仅只读核对GitHub状态／产物元数据；此历史范围不适用于本批已完成的下载、隔离服务、安装及默认产品运行取证。该历史规划批没有故障注入或新的源码实现；后续覆盖修复及隔离S3故障子项以第5节和交付更新的各自证据为准。`docs/`仍被仓库忽略，本文件及持久证据为本地文档交付；未force-add、未为此创建空commit／PR。

### S2-06 修复交付历史过程（2026-11-13 UTC）

以下按当时快照保留，draft／CI运行中／候选待验均为历史状态；当前状态以置顶摘要及后续“新候选复验完成”为准。

修复 `429697b095d51c80ad55532efc74caf1b7671669` 已合入并推送 `integration/issue-308-runtime-acceptance`，对应[草稿PR #369](https://github.com/ch6vip/novel-sound/pull/369)，base为当前上游master `f274b45b`，仅一个修复提交、三个文件。原`upstream/master`本地跟踪引用包含旧历史，fetch被non-fast-forward拒绝，未强制改写；另以任务专属`refs/remotes/issue308-current/master`取回当前上游并核对单提交范围。

[Standards](issue-308-evidence/gtk-75fd-20261113/REVIEW-STANDARDS.md)与[Spec](issue-308-evidence/gtk-75fd-20261113/REVIEW-SPEC.md)两轴独立静态审查各0项确定发现。41项定向回归和analyze已通过；全量Flutter已通过4002项、跳过14项、失败0项、exit0，6分38秒；CI及新候选GTK复验待完成。草稿尚未ready／合并，不将旧75fd失败转写为通过，也不关闭#308。

全量测试摘要：[429697b0验证记录](issue-308-evidence/gtk-75fd-20261113/fix-full-tests-summary.json)。跳过项目不计通过。

PR #369后续head为`4f99717a`（仅测试宿主边界修改，生产修复仍为429697b0）。首轮Windows CI失败由Linux libc/proc原生用例在Windows宿主执行导致，错误为lookup symbol open。仅对4个原生Linux用例加`skip: !Platform.isLinux`，保留Linux完整执行和Windows既有保存分支回归；没有修改CI工作流或生产代码。当前head的41项定向测试、analyze均exit0；4002／14／0全量结果仍绑定429697b0，未重标为当前head。等待新CI和候选GTK复验。

当前head4f99717a工作流审批通知复核：无仍action_required的run，format/history成功，Linux run43399473481成功，Windows及Android仍运行；未更改仓库权限或工作流策略。新artifact14025285406绑定PR merge checkout9704ce728f87e82cba634a330654d7505d198a15，待核验包身份与GTK复验，不能直接当4f99717a源码包。

PR #369当前head `4f99717aa1d6de379f5d873afd23b9c13559263e` 六项检查（Windows、Arch、APK、dart-gate、format、history）均已成功。新候选身份／GTK复验票仍在执行，PR保持draft，尚不宣布合并或S2-06完整通过。

### S2-06 新候选复验完成（2026-11-13 UTC）

[身份与安装](issue-308-evidence/gtk-retest-pr369-20261113/CANDIDATE.md)、[GTK复验](issue-308-evidence/gtk-retest-pr369-20261113/RETEST.md)、[结果JSON](issue-308-evidence/gtk-retest-pr369-20261113/result.json)已归档。run43399473481／artifact14025285406实际checkout为9704ce728f87e82cba634a330654d7505d198a15，tree与PRhead4f99717a相同（7dc99101feea2da40480548dfa92c7d88f9086ad），包SHA256 c798af4a0562af6f97dfdc199038f96f47fb131123db8694aab30d42a6fa8762，版本1.0.204-1，同版本全新安装不算升级。

仅在新隔离容器的默认产品入口复验备份／日志新建、已有绝对路径明确确认、确认前哨兵不改、取消／Escape保留、确认后正确覆盖、选择器取消、权限失败及正常关窗重启：16项通过、0项产品失败。父任务直接核对两种确认框截图、文件验证及产品退出记录。原75fd失败结论保留，未将前后revision合为完整矩阵；整书TXT、全量导入、物理环境及S3未在此候选重验。S2-06覆盖缺陷已在受测范围修复，整阶段仍有未验子项。

产品两次exit0；新容器fqapp-issue369-gtk-retest已停止保留，sleep PID1停止超时导致容器exit137、OOM=false，不当作产品崩溃或正常退出证据。无宿主服务／资料改动。

PR #369已标记ready for review，六项CI全绿、mergeable clean，head4f99717a。按固定head尝试squash merge被GitHub拒绝：`DavidHLP does not have the correct permissions to execute MergePullRequest`。未绕过权限、未宣称合并；等待仓库维护者处理。#308保持开放。

### 注册／代理优先修复的范围纠正

用户要求面向所有分发用户，TUN/VPN是正常支持场景。本机端口、GSettings、桌面及网络规则只作复现样本，不得写入产品假设。默认网络应沿用OS路由；环境与显式HTTP/SOCKS代理需一般化回归。Linux显式代理配置被忽略与当前TUN注册TLS失败分开追踪，尚不能认定同一根因；临时验收launcher联网修正不是产品修复或发行验收通过。

### TTS 连接失败崩溃修复（2026-11-15 UTC）

第二章及33.3%进度由用户截图确认读回，但点击朗读的PID426251发生SIGSEGV；A2/A3/A4继续不放行。core明确指向spd_open2连接失败时通过空error_result写地址0；错误socket配置与产品错误处理责任分开。

修复head `e65256a9d0c564cc87bb4be249fa17cc190d10c2`，[草稿PR #394](https://github.com/ch6vip/novel-sound/pull/394)：按API契约提供初始化错误存储并释放。真实libspeechd不可达服务用例先复现同偏移ASan失败，修复后两次失败安全返回；原32次生命周期ASan回归通过。新失败子进程因上游spawn_report泄漏单独关闭LSan，原生命周期仍启用LSan。

本地24项TTS测试通过；页面测试/analyze被本机3.47.9缺少基线ScrollCacheExtent挡住，全量测试遇相同错误后停止，不能记通过。等待仓库3.50.0 CI及新候选，不代表安装中的c9ff包已修复。另一次线程取消崩溃未复现/未修复。交付记录：[/home/david/.cache/fqapp-issue308-tts-crash-fix-20261115/IMPLEMENTATION.md](/home/david/.cache/fqapp-issue308-tts-crash-fix-20261115/IMPLEMENTATION.md)。

PR #394交付更新（2026-11-15 UTC）：head e65256a9七项CI成功，已ready for review，无返回的review/comment，mergeable CLEAN。按固定head尝试合并被GitHub权限拒绝，账号DavidHLP无MergePullRequest权限；PR仍OPEN且未合并。Linux run43690123238已生成artifact14151967581（PR merge checkout190796ec），当前仅元数据可用；尚未核验包内容、安装或人耳声音。原c9ff验收环境不改标通过，A2–A4仍未放行。

PR #394候选内容核验续批：artifact14151967581已下载；四项内部SHA256均一致，包内source marker/manifest绑定checkout190796ec，tree与head e65256a9一致，三个变更源文件逐字节一致。包SHA256为841d5323b577e5198deaeb21146cc283e31330b56a716c29c6eb71330dea5e81。报告：[/home/david/.cache/fqapp-issue308-tts-crash-fix-20261115/candidate/CANDIDATE.md](/home/david/.cache/fqapp-issue308-tts-crash-fix-20261115/candidate/CANDIDATE.md)。尚未安装、启动或试听；ZIP摘要仅API元数据，未独立计算。原容器已停止保留，候选版本仍1.0.204-1，不作为升级证据。

### v3 执行启动（2026-11-16）

用户已调用implement-spec执行v3。新集成分支integration/issue-308-acceptance-v3基于固定f01c7738a8993363e290936fb707ab4a1db3170b，历史修复分支e65256a9保留。源码获取首次受本机HTTPS→SSH重写影响而连接关闭；使用一次性精确URL的HTTPS覆盖成功，未修改Git全局配置或网络路由。A0元数据/内容核验与A2静默隔离环境准备进入执行，其余仍按依赖阻塞。持久任务图在/home/david/.cache/fqapp-issue308-v3-20261116/TASKS.md。尚无新包/安装/声音通过结论。


### v3 A0 内容身份整合（2026-11-16 UTC）

[A0报告](issue-308-evidence/v3-20261116/A0/CANDIDATE.md)、[ready合同](issue-308-evidence/v3-20261116/A0/candidate-ready.json)、[结果JSON](issue-308-evidence/v3-20261116/A0/result.json)、[命令记录](issue-308-evidence/v3-20261116/A0/commands.jsonl)与[整合核对](issue-308-evidence/v3-20261116/A0/INTEGRATION.json)已归档。A0-META、A0-CONTENT 均 executed / verified，验收限于 **content-verified**。固定source `f01c7738a8993363e290936fb707ab4a1db3170b`、tree `155bdb889ae3b08c3de3b2607419114a6bca4a28`，run `43844848753` / artifact `14214408561`。实际包 `fqapp 1.0.204-1 x86_64`，SHA256 `e4520f488762d1f9a55462fede0e8de351a001b2c1cdccb90fab6e8c7da7d2eb`；实际ZIP 61,182,899 B，SHA256 `960598f67a81f15b960049ec95204b61f90f3090de44b7d6dd93c834d28ce52a` 与API一致。

既有执行证据支持四项内部摘要、1842项源码条目与冻结git archive一致、source marker/manifest绑定commit/tree、170项bundle payload与package一致及实际PKGINFO/依赖声明。整合核对ready/result/content-verification对象、API身份、现存产物路径/ZIP大小及已执行命令退出码，未重复下载或全量摘要。首次verifier因错误假定可执行文件名main而exit1；实际launcher使用fqapp，纠正校验器后exit0；两份日志均保留，不把首次失败隐藏或算作包冲突。

根工作区确认为 `integration/issue-308-acceptance-v3` 且tracked clean后执行 `git merge --ff-only t3/verify-issue308-candidate`，exit0 / Already up to date。worker无独有源码提交，HEAD/tree保持冻结值；无reset、源码提交、空提交、PR、远端修改或force-add。仅归档14份小型报告/JSON/命令日志，秘密及签名URL模式检查无命中；未复制ZIP、package、完整profile、私有密钥或签名下载URL。原candidate输出和其他worktree保留。

A2-PREP仍 running，未轮询或操作环境；A1-INSTALL仍 blocked于environment前提。安装、签名、可复现构建、产品运行、正常错误UI、声音及生命周期没有因此通过；历史c9ff/PR190结果仍单独适用，#308保持OPEN。

### v3 A2-PREP 整合与安装放行

静默环境准备由fresh merger完成审查归档：[准备说明](issue-308-evidence/v3-20261116/A2-PREP/ENVIRONMENT.md)、[整合证据](issue-308-evidence/v3-20261116/A2-PREP/INTEGRATION.json)。64条命令、9个探针保留3次方法失败；最终准备轮成功，结论仅preparation-only。隔离、cmn LIST、默认启动链环境继承探针、同地址拒绝自动spawn及停启恢复已核对；不是实际产品连接、人耳或MPRIS验收。

A0内容和A2准备门均已整合，A1-INSTALL现running。实际包依赖数、普通安装/Qkk及静态边界由安装票独立核验；尚未启动产品。执行元数据/失败记录在原票归档，未重复运行环境或更改宿主音量/路由。


### v3 A1-INSTALL 安装静态整合（2026-11-16 UTC）

[安装报告](issue-308-evidence/v3-20261116/A1-INSTALL/INSTALL.md)、[ready合同](issue-308-evidence/v3-20261116/A1-INSTALL/install-ready.json)、[命令记录](issue-308-evidence/v3-20261116/A1-INSTALL/commands.jsonl)、[整合核对](issue-308-evidence/v3-20261116/A1-INSTALL/INTEGRATION.json)与[索引](issue-308-evidence/v3-20261116/A1-INSTALL/INDEX.md)已归档。A1-INSTALL executed / verified_installation_static_only。完整candidate五处对象一致，source f01c7738、tree155bdb88、run43844848753/artifact14214408561，包1.0.204-1 x86_64、SHA256 e4520f488762d1f9a55462fede0e8de351a001b2c1cdccb90fab6e8c7da7d2eb保持A0身份。实包23项必需依赖匹配A0，pacman -T与普通-U均exit0，Qkk exit0、227 total files/0 altered files。此为预装依赖基镜像内原无fqapp的新容器安装；未证明干净依赖解析、升级或同版重装。

首次原交接-U成功后Qkk exit1（227/1，/usr/share/doc缺失）及两次安装前方法失败（sed的$@展开、无diff）均保留。最终只在另一新容器精确删除pacman.conf的usr/share/doc/* NoExtract token，其他字节不变；未改包或手工补文件。Install Script: No，实际三个系统缓存/ConditionNeedsUpdate hooks无产品或服务启动证据。launcher/desktop实值为/usr/bin/fqapp → /usr/lib/fqapp/fqapp；仅读取和语法检查，未执行。安装marker/manifest匹配A0；主程序/core ldd exit0且无not found，core无执行权限警告保留，不能外推动态加载或启动成功。

实际安装image sha256:eb655c50a4b5eec623fd6cd2de952a47d8ae80ddb01dc6dc2389057053d081ff已只读inspect核对。worker保存的安装及失败/静态容器快照均exited/Pid0；整合未重新安装或操作会话。根工作区正确integration且tracked clean后ff-only整合t3/install-acceptance-v3，exit0/Already up to date，无独有源码提交，HEAD/tree保持冻结值。17份选定小型文本的秘密/签名URL模式检查无命中；未复制私有profile、密钥、二进制或镜像，不commit/PR/force-add/清理。

A0保持content-verified；A2-PREP保持verified_for_preparation_only；A1-READ running，由其控制者独占runtime/GUI会话。F1仍blocked于本地正文，A2–A4仍blocked于对应前提；产品运行、声音、MPRIS与退出读回未因本票通过。#308保持OPEN，历史候选结果不提升为本候选通过。


### v3 A1-READ 局部运行整合（2026-11-16 UTC）

[运行报告](issue-308-evidence/v3-20261116/A1-READ/RUNTIME.md)、[结果](issue-308-evidence/v3-20261116/A1-READ/result.json)、[ready快照](issue-308-evidence/v3-20261116/A1-READ/runtime-ready.json)、[整合核对](issue-308-evidence/v3-20261116/A1-READ/INTEGRATION.json)和[证据索引](issue-308-evidence/v3-20261116/A1-READ/INDEX.md)已归档。执行 **partial**，验收 **unable-to-verify**，**ready=false**，等待人工接续。result/ready相等，revision/tree/包SHA/版本与A0一致：f01c7738、tree155bdb88、1.0.204-1 x86_64、包SHA e4520f488762d1f9a55462fede0e8de351a001b2c1cdccb90fab6e8c7da7d2eb；run43844848753/artifact14214408561身份沿用既有核验。五条已有live只读命令均exit0，整合未重复执行。

默认desktop → /usr/bin/fqapp → /usr/lib/fqapp/fqapp启动、实际marker/exe/core maps及安装镜像身份有局部verified证据；Hyprland mapped/visible只证明出窗元数据。backend.log明确healthy，首页接口GET /api/v1/recommend/homepage 200及24项渲染日志支持接口/日志层桥接。没有CUA截图，不能宣称视觉已验；普通与第二来源详情、GUI三章TXT导入、正文/选章/进度、正常关窗及新进程同profile读回均unable-to-verify。

本次准确工具阻塞：CUA native Wayland backend OFF（wayland_enabled=false），目标PID窗口列表为空，get_window_state返回 `No windows found for pid 199141. Provide window_id.` / tool_invocation_failed。未进入输入派发，**没有复现历史Hyprland input plugin拒绝**；未改capabilities、换输入机制、借日常bus或伪造截图。无system bus引发的connectivity_plus异步异常、a11y bus缺失及Mesa fallback作为环境观察保留，不能由backend/接口成功消除，也未定为产品根因。

交接快照：容器 **72d4dc2136eb**（host init197074），产品host PID **199141** / container35，保持会话的PTY **93035**；这些为原观测值，整合未再次探测live状态。不要退出PTY或停容器；后续控制者先确认仍存活且同profile单writer。人工通过产品正常入口导入 `/task/private/fixtures/chinese-tts-three-chapters.txt`，确认三章/第二章/进度，再正常关窗及同profile新进程读回，另追加人工证据。**SpeechD保持absent，用户此时勿点朗读**；F1待阅读前提完成后另行执行，仍须预设同一socket恢复；A2及后续前提未放行。

根仓库确认为integration/issue-308-acceptance-v3且tracked clean，ff-only整合t3/a1-read-gui-acceptance为Already up to date，双方无独有源码提交，HEAD/tree保持冻结值。归档16份小型报告/结构化原始记录及两份选定日志摘要，另有INDEX/INTEGRATION；不复制私有profile/keyring/socket、完整敏感日志、二进制或截图。本次仅文件核对与文档归档，不操作GUI/PTY/容器/音频、不启动/重跑测试、不commit/PR/force-add/远端写或清理。A0 content-verified、A1-INSTALL static-only、A2-PREP preparation-only保持；#308 OPEN。此快照不因后续人工完成而原地改标通过。

### v3 人工读回与新的 unwind 崩溃（2026-11-16）

[本批诊断与复现](issue-308-evidence/v3-20261116/CRASH-273502/REPORT.md)明确区分两次core、人工正文读回、不可达错误截图及新修复。先前“用户正常关闭”的含义是点击关闭入口；core证明不是正常退出。旧partial快照保留，不追写成通过。F1整体failed，A2–A4 blocked；不得把原生红绿或CI结果提升为产品试听通过。

修复已推送至[PR #419](https://github.com/ch6vip/novel-sound/pull/419)，head `59426e5a`；当前根分支为 `fix/linux-system-unwinder`，冻结验收分支仍保留。新包未验；诊断后仅停止本批私有SpeechD，保留容器/profile及系统core。

### PR419 CI及诊断包接续

[诊断包状态](issue-308-evidence/v3-20261116/PR419-DIAGNOSTIC/STATUS.md)：head59426e5a六项CI通过；精确head合并被GitHub权限拒绝。PR merge checkout890fd593的包内容核验、同版本重装、Qkk227/0及实际ELF链接顺序通过；不升级为master验收。已打开新的隔离窗口（工作区2）；按用户要求本轮仅静默复验，物理声音仍未验。

PR419诊断包静默续测：同一main PID30在服务恢复后完成空输出播放，用户报告约3秒完成；这不是实际语速或人耳证据。日志对应时段无错误；保留较早模块初始化错误。随后停止私有SpeechD，main仍存活，本次会话未见新fqapp core；T3重启后再次确认同一进程仍在，未重复启动。正常关窗/重开待验；不替代master候选F1或A2。

PR419诊断包关窗续测：用户点击关闭后main PID30实际消失，本次会话未见新core；未获取main退出码，不将launcher退出码替代。已同profile重开为PID8087（工作区4），书籍正文读回待人工确认。仅覆盖静默播放结束后的空闲关窗，不是活跃发声关窗。

### PR419本轮静默复验收口

[最终结果](issue-308-evidence/v3-20261116/PR419-DIAGNOSTIC/FINAL.md)：错误路径、同进程静默恢复、断连存活、空闲关窗及重开第二章正文读回已有对应证据；数值进度未显示，main退出码未取。用户截图底部连接错误与本批SpeechD已停的状态一致。PR仍OPEN，合并权限被拒绝。此结果仅对应PR诊断包，不提升为master候选或实际声音/MPRIS/活跃发声关窗通过，#308不关闭。

### PR419新的关闭挂起（修正整体结论）

用户随后报告重开的窗口无法关闭；main8087仍存活、窗口mapped，Hive文件已关闭而书架继续读取并报错。[新事件诊断](issue-308-evidence/v3-20261116/PR419-CLOSE-HANG/REPORT.md)保留之前单次关闭/正文读回，不扩大为完整通过。最小关闭序列exit0、未复现；现场gdb受权限限制。PR419恢复draft，cff6abf仅加临时退出阶段日志，尚非挂起修复；待官方SDK构建定位。

### PR419关闭阶段诊断包就绪

[诊断会话](issue-308-evidence/v3-20261116/PR419-CLOSE-DIAGNOSTIC/STATUS.md)：cff6abf七项CI通过；PR合并引用f243af98内容核验、普通同版本重装及Qkk227/0通过。右侧新窗口（工作区4，main564779）等待复现，左侧原挂起现场483940保留。新会话不挂载宿主Pulse，不能替代物理音频验收或排除设备特定挂起。临时阶段日志尚未产出关闭证据，挂起仍未修复。

### 最新用户纠正与诊断收口

用户随后确认新窗口可以正常关闭；实际诊断main30已消失，启动以来未见新fqapp core。[关闭结果](issue-308-evidence/v3-20261116/PR419-CLOSE-DIAGNOSTIC/close-result.json)保留日志阶段证据及main退出码未取的边界。此前异常按历史事件保留，不归因为日志本身，也不宣称找到额外关闭逻辑根因。cc465b7移除临时DEBUG标记，最终源码恢复到59426e5的运行库修复；等待新head CI。实际声音/活跃发声关窗及master候选仍未验，#308不关闭。

### PR419最终CI结果

`cc465b75509283862257b474acbfa94b1c49a5e1` 的7项检查全部SUCCESS，PR OPEN、非draft、MERGEABLE；无新增评论/审查事项。当前账号对上游仅READ，既有MergePullRequest权限拒绝仍成立，不重复尝试或绕过。临时DEBUG标记已清理，代码与59426e5功能修复一致。最新新窗口关闭已由用户反馈及进程/core记录支持；旧异常保留。实际声音、活跃发声关窗及合并后master候选仍未验，#308保持OPEN。

### PR419上游基线同步

按用户要求处理冲突：774c7c53将实际上游master15d31281合入分支，预演与实际合并均无文本冲突，保留新启动闸门/预热/传输层更新。相对新基线净差异仍为原5个修复/回归文件；原生及32项ASan、3项打包、19项桌面平台测试通过。已推送，新headCI待完成；不提升既有包的运行验收范围。记录：`/home/david/.cache/fqapp-pr419-base-sync-20261117/RESULT.json`。

PR419基线同步最终核对：774c7c53相对上游15d31281全部检查SUCCESS（history guard有两次成功run），状态CLEAN/MERGEABLE，代码冲突已消除。当前账号仅READ，待维护者合并；不重复尝试此前被拒绝的合并权限。

### v4 S2-06 按书 AI 导出 C-only 修复复验（2026-11-30 PST）

原候选 `fqapp 1.0.207-1`（源码 `360aaa63`）在隔离 X11 上复现：只含本书提示词的书 C 恢复后不进入按书导出列表。根因是 `AiBackupService.bookIdsWithAssets()` 未扫描 `AiSettingsStore.allBookOverrides`，而 `capture()` 会导出 `bookPrompts`。修复 PR [#533](https://github.com/ch6vip/novel-sound/pull/533) 只把 `behaviorPrompt` 为字符串的书加入列表，新增回归覆盖“仅提示词书出现、仅 displayMode 书不出现、导出只含该书提示词”。head `19bfb26` 的 8 项 CI 全部通过。

完整包复验使用 `ddbe1931`（`bd5273df` + `19bfb26`，含 #530），[Arch run 46533638016](https://github.com/DavidHLP/fqapp/actions/runs/46533638016)。包 `fqapp 1.0.207-1` SHA256 `824211bb…`，AOT `5820dc82…`。干净容器 `fqapp-308-pkgcheck` 中 `pacman -U` exit 0；受验 UI 容器沿用 `CapDrop=ALL`，按包内同一 `usr` 树展开，文件清单 229/229 无差异，AOT 哈希一致。产品结果：C-only 恢复后列表出现 `s206-ai-book-c`；导出文件 AI 段只有 `promptState.books["s206-ai-book-c"] = "C-only book prompt"`，其余 AI 段为空；全新 profile 导入该文件后按书列表仍只列 C；两次标题栏关闭 106/107 ms，launcher 均记录 `child … exit 0`，无 core。第二次日志有 GTK/OpenGL 警告但无 abort。

证据：[AI-EXPORT.md](issue-308-evidence/v4-20261121/S2-06/ai-export/AI-EXPORT.md)，公开提交 `90ce118c`，[Issue 评论](https://github.com/ch6vip/novel-sound/issues/308#issuecomment-7295369455)。边界仍为隔离 X11/Openbox、软件渲染、合成数据、无网络/音频；#530 与 #533 均未合并，#308 保持 OPEN。

### v4 S2-06 分组 tombstone 复验（2026-11-30 PST）

在组合修复包 `fqapp 1.0.207-1`（源码 `ddbe1931`，含 #530/#533）上验证了同 ID 分组删除后旧备份不复活：新建 `S2-06 Tombstone` 并导出 22,595 B 备份（1 分组、0 归属）；通过分类弹层垃圾桶和应用确认框删除，`shelf_groups` 写入 `deleted:true`；恢复同一旧备份后界面报告新增 0 收藏 / 0 进度 / 0 已看 / **0 分组（0 归属）**，分类列表无该组；删除后新导出的 22,469 B 备份顶层无 `groups` 字段；同 profile 重启后书架 3 本、33%/50%/2 章 3 章，分类列表仍无该组。

28 个 `*.hive` 仅 `shelf_groups_v1_enc.hive`（建组→墓碑）与 `ai_feedback_chapter_v1_enc.hive`（恢复 2 章反馈）变化；导出、重启、关窗后与恢复后清单完全一致。标题栏关窗 `exit=0`，窗口消失、无存活产品进程、无新 core。边界：只验证同 id、同名组；不同 id 的同名组按“填补缺失”语义会作为新组导入，未测；整书/按书 TXT、真实冲突、物理桌面仍未验。证据提交 `de8161b1`，[TOMBSTONE.md](issue-308-evidence/v4-20261121/S2-06/tombstone/TOMBSTONE.md)，[Issue 评论](https://github.com/ch6vip/novel-sound/issues/308#issuecomment-7296185963)。S2-06 仍为部分 verified，#308 保持 OPEN。

### v4 S2-06 按书 AI 导出 pending-only 修复（2026-11-30 PST）

C-only 修复后继续审计同一方法，发现第二缺口：`capture(bookId:)` 会带出 `pendingBindings()` 对应的待绑定资产，但 `bookIdsWithAssets()` 只扫描 `allBookOverrides` 与聊天/反馈等存储，未扫描待绑定绑定，因此只有待绑定资产、既无提示词也无聊天记录的书不会出现在按书导出列表。这是 `19bfb26` 未覆盖的同根因分支。

修复在 `lib/services/ai_reading/ai_backup.dart` 的 `bookIdsWithAssets()` 中补一轮 `pendingBindings()` 的 `aggregate.bookId` 收集。回归 `test/ai_reading/ai_backup_book_ids_test.dart` 新增“仅待绑定资产的书”用例：修复前实际返回 `['prompt-only-book']`（缺 `pending-only-book`），修复后该文件 2 项全部通过。`dart analyze` 两文件无问题，`dart format --set-exit-if-changed` 通过。修复提交 `663add61`，PR [#533](https://github.com/ch6vip/novel-sound/pull/533) 标题/描述已扩展为覆盖两类漏列。

边界：本修复只有单元回归与静态检查；未在 `663add61` 新 head 上重建 Arch 包做 UI 复验，C-only 的 UI 证据仍对应 `ddbe1931`/`19bfb26`。待绑定资产的完整导出/导入往返未做产品级验证。

### 两个修复 PR 的最终 CI 状态（2026-11-30 PST）

PR [#530](https://github.com/ch6vip/novel-sound/pull/530)（Linux 关窗退出修复）head `bd5273d`，8 项检查全部通过（apk、arch、format、build-windows、macOS x64/arm64、dart-gate、history guard），`MERGEABLE`，非 draft，无评审。早先一次 history guard run 为 CANCELLED，已被 22:55 的成功 run 取代。

PR [#533](https://github.com/ch6vip/novel-sound/pull/533)（按书 AI 导出漏列修复）head `663add61`，8 项检查全部通过，其中 macOS x64 用时 19m49s、arm64 11m28s、arch 11m27s，`MERGEABLE`，非 draft，无评审。

两者均 OPEN，当前账号对上游仅 READ，无法合并；#308 保持 OPEN。整书/按书 TXT、A2 人耳、A3 活跃 MPRIS、S3-02 物理锁屏/挂起及 S4 发行范围仍为 unable-to-verify 或维护者决定。

### `bd5273d` 完整包 A1 关窗独立复测（2026-11-30 PST）

对本轮 CI 全绿的 PR #530 head `bd5273d` 用其 Arch 产物（merge 源码 `360aaa63`，包 SHA256 `062e9f10…`，AOT `0bbcf6f4…`）做了一次独立于既有 RETEST-5 的复测：在干净容器中 `pacman -U`（229 文件、0 变化），确认安装后的 runner 反汇编调用 `_exit@plt`、包内 `main.cc` 含 `_exit(status)`。全新私有 profile 下完成 GTK 导入三章 TXT、目录「共 3 章」、第二章正文与「全书 33.3%」。

三次第二章标题栏关闭窗口/进程均在 103.0–103.4 ms 内消失，launcher 依次记录 `child 68/2461/2625 exit 0`，按宿主 PID（158948/174394/176707）查询 `coredumpctl` 均无记录。两次同 profile 重启读回书架 2/3、第二章正文与 33.3%。数值与既有 20 次结果（103.1–103.8 ms）一致。证据提交 `ed190dfe`（`evidence/issue-308-v4-x11`）：`docs/linux/issue-308-evidence/v4-20261121/A1-READ/RETEST-BD5273D/REPORT.md`。

环境注记：该 Xvfb 会话引擎报告 1280×720 而 GTK 视图为 998×720，底部 dock 命中区比绘制位置低约 41 px；标题栏、内容区与阅读器底栏输入正常，此偏移不计入产品结论。边界仍为隔离 X11/Openbox、软件渲染、合成数据、无网络/音频；A2/A3/A4 与物理桌面另验，#530/#533 未合并，#308 保持 OPEN。

### 维护者复核：采纳 #530 关窗健壮性修复（2026-12-01 PST）

上游维护者复核 #530 `bd5273df`，认可方向并指出两个合入前阻塞：退出请求「已受理但进程未退」会让关窗永久失效；重试会重跑已关闭存储的清理。采纳其 `review/530-close-robustness` 单提交 `ff951b7d`（cherry-pick 为 `4e9ddec6`），保留两项新回归（只重发退出请求；引擎回 exit 但进程存活时必须重试），并追加 `5bb9509e`：`localDataInitialization` 5s 超时、`main.cc` 在 `_exit` 前 `fflush(nullptr)`、保留关于跳过 `g_autoptr` 释放与未来退出入口范围的注释。

本地 `flutter test --no-pub test/desktop_platform_test.dart` 26 项全过；`dart analyze` 两文件 0 issue；`dart format --set-exit-if-changed` 无改动。head 已推送 `5bb9509e`，等待新 head 的 8 项 CI。

#533 `663add61` 被判定可直接合；复核中的 `local_*` 提示词孤儿、AI 存储不可用的提示混淆、空串提示词、测试隔离与裸 id 标签记入新 issue #543，本 PR 未扩大 diff。两个 PR 仍因上游 READ 权限无法由本账号合并，#308 保持 OPEN。
补充：维护者随后把参考分支更新为 `2a923795`（在上版基础上增加 `FQAPP_CLEAN_EXIT=1` 恢复普通退出的 bisect 逃生阀）。`fflush(nullptr)` 已在 `5bb9509e`，本轮只取增量，提交 `89ada5ce`；head 现为 `89ada5ce`，`mergeable`，8 项 CI 重跑中。`FQAPP_CLEAN_EXIT` 仅编译验证，未在实包上执行。
`89ada5ce` 的 8 项 CI 已全部通过（apk、arch、format、build-windows、macOS x64/arm64、dart-gate、history guard），PR `mergeable`、无未解决评审线程。两个阻塞项已由维护者复核确认采纳；#533 `663add61` 判定可直接合。两者仍待上游合并，#308 保持 OPEN。
