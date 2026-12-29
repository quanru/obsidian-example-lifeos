# Obsidian LifeOS 找不到 Daily.md，应该改哪个路径？

先在库里找到真实的 `Daily.md`。把它从库根目录开始的相对路径，与 Obsidian 日记设置里的模板位置逐字对照。一个空格、一个数字前缀，都可能让旧配置指向另一个目录。

## 对照一个真实的路径问题

在[示例库问题 #24](https://github.com/quanru/obsidian-example-lifeos/issues/24) 中，用户的插件配置指向 `PeriodicNotes`，而库里的文件夹带有编号。用户在设置里补上了编号，恢复了日记创建。旧帖里的目录名和现在的英文示例还有空格差异，照抄前先看本地文件。

| 核对位置 | 简体中文示例 | English example |
| --- | --- | --- |
| 日记根目录 | `0. 周期笔记` | `0. Periodic Notes` |
| 模板文件 | [0. 周期笔记/Templates/Daily.md](examples/zh-cn/LifeOS%20Vault/0.%20周期笔记/Templates/Daily.md) | [0. Periodic Notes/Templates/Daily.md](examples/en/LifeOS%20Vault/0.%20Periodic%20Notes/Templates/Daily.md) |
| 日记配置 | [查看 folder、format、template](examples/zh-cn/LifeOS%20Vault/.obsidian/daily-notes.json) | [Inspect the three fields](examples/en/LifeOS%20Vault/.obsidian/daily-notes.json) |

## 如何区分模板和生成的日记？

打开[简体中文示例库](examples/zh-cn/LifeOS%20Vault)。用 2026 年 10 月 7 日做一次只读检查。

1. 模板在 `Templates` 下。打开上表中的文件，可以看到「日常记录」「项目列表」「习惯」。
2. 配置里的日期格式是 `YYYY/[Daily]/MM/YYYY-MM-DD`。其中 `Daily` 是固定的文件夹名。打开[当天的示例日记](examples/zh-cn/LifeOS%20Vault/0.%20周期笔记/2026/Daily/10/2026-10-07.md)，它位于 `2026/Daily/10/`。
3. 如果设置里的模板位置指向第二步那篇日记，就有可能把旧记录当成模板。先在副本里把位置改回第一步的模板，再用没有日记的日期试建一篇，核对标题和正文。

## 还是找不到时

- 整个路径多了一层 `LifeOS Vault/`，先检查打开的库根目录。解压后应选择其中一个库打开。
- 文件存在，只有某个命令失败，记录具体命令。分别检查 Obsidian 日记的模板位置和 [LifeOS 的 periodicNotesPath](examples/zh-cn/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json)。前者指向文件，后者指向目录。
- 文件确实缺失，先比较同语言、同版本的模板副本。保留自己的模板修改，避免用整包覆盖已有库。

## English quick check

Look up the actual template file, then compare its vault-relative path with `template` in the daily notes settings. The `folder` field points to the parent directory. A dated note is an output file. If a custom vault differs from this example, preserve its folder names and test changes in a copy.

[Other languages](vault-language-map.md) · [Download the open-source Obsidian LifeOS starter](README.md#download)
