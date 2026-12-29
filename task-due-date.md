# Obsidian LifeOS 输入 due 没反应，怎么确认截止日期写对了？

输入 `due` 时的补全来自 **Tasks** 插件。要先试一条带截止日期的任务，可以在新的 Markdown 笔记中直接写下第二行的格式。这样即使没有弹出建议，也能检查最终保存的文字。

## 三行对照实验

将下面三行复制进空白文件 `test.md`。保留开头的复选框和第二行的日历符号。

```markdown
- [ ] Confirm room due
- [ ] Confirm slides 📅 2027-01-07
- [ ] Confirm menu 2027-01-08
```

这三行都表示待办。哪一行有明确的截止日期？

| 行号 | 写法 | LifeOS CLI 0.1.22 的读取结果 |
| --- | --- | --- |
| 1 | 只有单词 `due` | 没有显式截止日期 |
| 2 | `📅 2027-01-07` | `dueDate` 为 `2027-01-07` |
| 3 | 普通文本里写了日期 | 没有显式截止日期 |

第三行里的数字也可能是菜单适用的日期。让 AI 提醒你时，可以要求它保留原句，单独列出需要确认的日期。

## 根据现象选下一步

- **输入时没有候选项**。如果需要补全，检查 Obsidian 当前库中是否安装并启用了 Tasks，查看它的 Auto-Suggest 设置。参考[示例库问题 #34](https://github.com/quanru/obsidian-example-lifeos/issues/34)和 [Tasks 官方说明](https://publish.obsidian.md/tasks/Editing/Auto-Suggest)。
- **已经写入日期，想确认程序读到了什么**。如果本地已有 LifeOS CLI，在只含这个测试文件的目录运行下面的只读查询。用返回的 `line` 找到源行，返回顺序可能变化。
- **日期读对了，某个视图中仍看不到**。核对视图选择的时间范围和任务状态。单凭这次文件读取无法判断另一个插件或视图的筛选规则。

```bash
lifeos tasks todo vault=. --json
```

这次实验读取到三个未完成任务。只有第 2 行的 `hasExplicitDueDate` 是 `true`。读者无需安装 CLI 就能做前面的文本对照。

## Why doesn't typing due show a suggestion?

Check the Tasks plugin's Auto-Suggest settings in the active vault. To test the saved Markdown independently, compare the three lines above. Only the second line produced an explicit due date in LifeOS CLI 0.1.22. The third line shows why an assistant should ask before treating a date in the description as a deadline.

[Obsidian LifeOS 开源示例库](README.md#download) · [LifeOS Skill](https://github.com/quanru/lifeos-skill)
