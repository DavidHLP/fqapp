# 按书导出 AI 资产：空态、成功路径与仅提示词缺口

2026-11-30 22:39–22:48 PST。**S2-06 的按书 AI 资产导出为部分 verified。** 空态提示、两本合成书的按书导出、导出文件只含所选书的反馈与本书提示词，以及导出文件在全新 profile 中恢复并只列回该书，均已实测。**只含“本书提示词”的书不会出现在按书导出列表中**，因此该书的提示词无法通过这个入口导出；这是本候选已复现的功能缺口，不记为通过。

## 环境与包

- 受验包 `fqapp 1.0.207-1`，源码 `360aaa63`，包 SHA256 `062e9f10…`，AOT `0bbcf6f4…`；`pacman -Qkk fqapp` 为 229 个文件、0 个变化。
- 容器 `fqapp-308-s308lock`，镜像 `sha256:645629bd…`；无网络、私有 D-Bus/keyring、GTK X11、Xvfb `:88` + Openbox、Mesa 软件 OpenGL。
- 资料为合成书架、进度与 AI 反馈/提示词；没有真实用户书籍、模型输出、API Key、网络请求或音频。全新 profile 使用新的 `HOME/XDG_CONFIG_HOME/XDG_DATA_HOME/XDG_CACHE_HOME/XDG_STATE_HOME`，复用同一私有测试 keyring。
- 文件与截图见 [SUMMARY.json](SUMMARY.json)、[source-two-books.json](source-two-books.json)、[export-a.json](export-a.json)、[export-b.json](export-b.json)、[book-prompt-only.json](book-prompt-only.json) 和 [screenshots](screenshots/)。

## 1. 空态

当前 profile 还没有 AI 资产时点击「按书导出 AI 资产」，页面显示「本机还没有可导出的 AI 资产」，没有打开选择或保存对话框。[截图](screenshots/01-empty-state.png)

## 2. 两本书的成功路径

通过「从备份文件恢复」导入一个合法的 v2 备份：两本书 A/B 各有 1 条反馈、1 条本书提示词、1 条进度。产品预览为 2 条收藏、2 条进度；恢复结果显示「已恢复 2 章反馈」。随后按书导出对话框列出 `s206-ai-book-a` 和 `s206-ai-book-b`。[恢复前选择](screenshots/02-chooser-both-books.png)

分别选择 A、B 保存为独立文件后，解压其 `ai` 分段：

| 文件 | 根版本 | 收藏/进度 | 反馈 bookId | 本书提示词 | 提示词历史/候选/试验/用量 |
| --- | --- | --- | --- | --- | --- |
| `export-a.json` | 2 | 102 / 51 | 只有 `s206-ai-book-a` | 只有 A | 0 / 0 / 0 / 0 |
| `export-b.json` | 2 | 102 / 51 | 只有 `s206-ai-book-b` | 只有 B | 0 / 0 / 0 / 0 |

A 文件中的反馈注释为 `S2-06 AI export sentinel A`，B 文件为 `S2-06 AI export sentinel B`，没有互相串入。按产品现约定，按书文件仍包含整个书架和进度；这两个文件的收藏/进度数量一致，AI 分段按书过滤。[A 导出完成](screenshots/03-export-a-done.png) · [B 导出完成](screenshots/04-export-b-done.png)

## 3. 全新 profile 的导出文件恢复

另建空 profile 启动后书架为空。导入 `export-a.json` 时预览显示 102 条收藏、51 条进度、0 集已看，并提示不包含 2 条本地书籍记录；确认后显示「恢复完成：新增 102 条收藏、51 条进度、0 集已看标记」「已恢复 1 章反馈」。再次打开按书导出，列表只有 `s206-ai-book-a`，没有 B。[预览](screenshots/05-fresh-preview-a.png) · [恢复结果](screenshots/06-fresh-restored-a.png) · [只列 A](screenshots/07-fresh-chooser-a-only.png)

这证明 A 文件本身可独立恢复，且没有把 B 的 AI 反馈带回。

## 4. 仅“本书提示词”的缺口

在同一个全新 profile 中再导入一个只含 `promptState.books["s206-ai-book-c"] = "C-only book prompt"` 的合法 AI 分段（无反馈、无提示词历史、无候选、无试验）。恢复显示 0 条收藏、0 条进度、0 集已看、0 章反馈；代码路径会把本书提示词写入 `AiSettingsStore`。恢复后再次打开按书导出，列表仍只有 `s206-ai-book-a`，没有 C。[恢复结果](screenshots/08-book-prompt-only-restored.png) · [列表仍无 C](screenshots/09-book-prompt-only-missing.png)

根因已定位：`AiBackupService.bookIdsWithAssets()` 只扫描反馈聚合、提示词历史、候选和试验（`lib/services/ai_reading/ai_backup.dart:198`），没有扫描 `AiSettingsStore.allBookOverrides`；但 `capture()` 会读取并导出 `bookPrompts`（同文件 254–258 行）。因此只有本书提示词的书既没有出现在列表里，也无法通过按书入口导出它的提示词。

## 5. 关闭与边界

三次产品关闭的主进程（原合成 profile、A 恢复后的全新 profile、C 恢复后的全新 profile）均为 `child … exit 0`；对应日志：[original](original-launch.log)、[fresh](fresh-profile-launch.log)、[book-prompt-only](book-prompt-only-launch.log)。原合成 profile 的 launcher 日志另回收到 `child 15094 exit -9`，发生在主进程退出后；未识别其身份（应用日志提到 Glycin），不把它当作主进程关闭失败，也不外推为所有辅助进程都正常退出。

边界：

- 仅隔离 X11/Openbox 与软件渲染，不代表物理桌面、Wayland、GPU 或真实音频。
- 合成数据，不是真实用户资料、真实模型输出或真实 AI 请求；没有 API Key 或联网。
- 按书文件按现有产品合同保留整个书架和进度，只对反馈、提示词历史、候选、试验、试验判定、待绑定和本书提示词做按书过滤。
- `capture()` 的 `usage` 没有按 `bookId` 过滤；本次 `usage` 为 0，因此多书用量聚合是否应按书隔离仍未证明，也没有据此判定失败。
- 未覆盖按书 TXT 导出、冲突/tombstone、超过 16 MB 的分段、覆盖确认、并发写入或磁盘失败。
- S2-06 整体仍为部分验证；`#308` 保持 OPEN。
