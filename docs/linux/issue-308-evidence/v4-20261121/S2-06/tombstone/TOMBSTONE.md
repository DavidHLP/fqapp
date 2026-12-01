# S2-06 增量：删除分组后的 tombstone 恢复

2026-11-30 16:03–16:16 PST（容器 UTC 00:03–00:16）。**结论：verified，限同 ID 分组与本次隔离 X11 合成资料。** 删除分类后导入删除前的旧备份，旧分组没有复活；恢复报告新增 0 个分组；同 profile 重启后分类列表仍无该组；新导出的备份不含 `groups` 字段。标题栏关窗 `exit=0`，无新 core。

## 环境

组合修复包 `fqapp 1.0.207-1`，源码 `ddbe1931`（含 #530 退出修复与 #533 按书导出修复），容器 `fqapp-308-s308lock`。Xvfb `:88` 1000 × 850、Openbox、GTK X11、Mesa 软件 OpenGL；私有 HOME/XDG、D-Bus 与 keyring，不联网、未接音频。应用窗口 998 × 720，位于 `(1,24)`。资料为已有合成书架：102 条收藏、51 条进度，备份按设计排除 2 条本地书籍记录。

## 流程与结果

| 步骤 | 操作 | 实际结果 | 证据 |
| --- | --- | --- | --- |
| 建组 | 「书架 → 全部书籍 → 新建分类」输入 `S2-06 Tombstone` 并保存 | 分组创建为 `gmx3xne5j-iv2b02mv4o65`，界面自动切到该分类的空列表。`shelf_groups_v1_enc.hive` 由空文件哈希 `e3b0c44…` 变为 `674e2c61…`。 | [建组](01-group-created.png) |
| 导出旧备份 | 「我的 → 设置 → 数据 → 备份与导入 → 导出备份」保存到 `/task/private/s206-tombstone-backup.json` | 22,595 B，SHA256 `cb9937f6…`；`groups` 含该 id、`deleted=false`、0 条归属；界面提示 1 个分组。 | [导出提示](02-export-with-group.png) |
| 删除分组 | 分类弹层的垃圾桶 → 应用自身「删除这个分类？」→「删除分类」 | 分组从列表消失，视图回到全部书籍；`shelf_groups_v1_enc.hive` 变为 `00e3921a…`，墓碑写入。 | [分类弹层](03-category-sheet.png) · [确认框](04-delete-confirm.png) · [删除后](05-deleted-shelf.png) |
| 恢复旧备份 | 「从备份文件恢复」选择上面的旧备份并确认 | 预览显示 1 个分组；恢复完成提示「新增 0 条收藏、0 条进度、0 集已看标记、**0 个分组（0 条分类归属）**。保留本机已有收藏/进度 153 条。已恢复 2 章反馈…」。 | [恢复预览](06-restore-preview.png) · [恢复结果](07-restore-result.png) |
| 复查分类 | 再次打开书籍分类弹层 | 仅「全部书籍 / 未分类 / 按作者分类 / 新建分类」，`S2-06 Tombstone` 未出现。 | [恢复后分类](08-categories-after-restore.png) |
| 再导出 | 同一入口导出 `/task/private/s206-tombstone-after.json` | 22,469 B，SHA256 `a36f5c71…`；顶层无 `groups` 字段（`has("groups")=false`），墓碑与已删组不进备份。 | — |
| 同 profile 重启 | 标题栏关窗后以相同 HOME/XDG/D-Bus/keyring 重启 | 书架仍为 3 本（33% / 50% / 2 章 3 章）；分类列表仍无该组。 | [重启书架](09-shelf-after-restart.png) · [重启分类](10-categories-after-restart.png) |
| 关窗 | 点击标题栏关闭按钮 | 窗口消失、无存活产品进程；包装器记录 `exit=0`；`/` 下无 core dump 文件（仅 5 个系统静态 `core.h`/`core.db`）。 | — |

## 资料哈希

28 个 `*.hive` 在恢复前后的对照只有两个变化：

- `ai_feedback_chapter_v1_enc.hive`：恢复结果中的 2 章 AI 反馈写入。
- `shelf_groups_v1_enc.hive`：建组、删组阶梯 `e3b0c44… → 674e2c61… → 00e3921a…`。

其余 26 个（含 `shelf_enc`、`history_enc`、`watched_episodes_enc`）不变，与「新增 0 收藏 / 0 进度」一致。导出、重启与关窗之后，28 个哈希与恢复后清单完全一致（`diff` identical），墓碑保持 `00e3921a…`。

清单：[恢复前](hashes-before.txt) · [恢复后](hashes-after-restore.txt) · [导出/重启/关窗后](hashes-after-close.txt) · [变化行](hash-diff.txt)。

## 语义依据

未改产品代码。`ShelfGroupStore.removeGroup` 把组记录写成 `deleted:true` 并保留原 id；`mergeBackup` 先复制本机完整文档，遇到同 id 的 `nextGroups.containsKey(id)` 直接跳过，因此旧备份的同 ID 组无法复活。备份侧 `portableOrganization` 会剔除墓碑、本地书籍归属和指向已删组的归属，所以删除后的新备份不再携带该组。

## 边界

- 只验证了**同 id、同名**的组：删除前导出、删除后恢复。未验证另一设备使用不同 id 的同名组；按现有合并语义，这种组会被当作新的缺失组导入。
- 未覆盖真实用户资料、真实冲突（同一记录不同进度）、物理 Wayland/GPU 或音频会话。
- 恢复过程中应用一度停在不刷新预览的界面；实测按钮中心在 `y≈720` 而非截图缩放假象的 `y≈786`，属坐标读取误差，不是产品无响应。
- `#308` 保持 OPEN；S2-06 仍为部分 verified，整书/按书 TXT 与真实冲突未完成。
