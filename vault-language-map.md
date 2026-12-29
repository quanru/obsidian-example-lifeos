# Which folders does Obsidian LifeOS use in each language?

If a tutorial says “open Projects” and you see `1. 專案`, you are already in the right place in the Traditional Chinese starter. Changing the Obsidian interface language leaves the existing notes and folder names in place. Check the vault before creating a second Projects folder.

[Choose a starter vault](README.md#download) · [See how the templates are organized](examples/README.md)

## Where do I find my daily notes and projects?

The example and blank vaults have the same default paths within each language. Click a language to inspect its example settings. The two headings on the right are sections inside notes.

| Language | Locale | Periodic notes | Projects | Daily record heading | Project list heading |
| --- | --- | --- | --- | --- | --- |
| [English](examples/en/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `en` | `0. Periodic Notes` | `1. Projects` | `Daily Record` | `Project List` |
| [简体中文](examples/zh-cn/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `zh-cn` | `0. 周期笔记` | `1. 项目` | `日常记录` | `项目列表` |
| [繁體中文](examples/zh-tw/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `zh-tw` | `0. 週期筆記` | `1. 專案` | `日常記錄` | `專案列表` |
| [한국어](examples/ko/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `ko` | `0. 주기 노트` | `1. 프로젝트` | `일상 기록` | `프로젝트 목록` |
| [日本語](examples/ja/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `ja` | `0. 定期ノート` | `1. プロジェクト` | `日常記録` | `プロジェクト一覧` |
| [Deutsch](examples/de/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `de` | `0. Periodische Notizen` | `1. Projekte` | `Tagesprotokoll` | `Projektliste` |
| [Español](examples/es/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `es` | `0. Notas periódicas` | `1. Proyectos` | `Registro diario` | `Lista de proyectos` |
| [Français](examples/fr/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `fr` | `0. Notes périodiques` | `1. Projets` | `Journal quotidien` | `Liste des projets` |
| [Português](examples/pt/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `pt` | `0. Notas periódicas` | `1. Projetos` | `Registro diário` | `Lista de projetos` |
| [العربية](examples/ar/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `ar` | `0. الملاحظات الدورية` | `1. المشاريع` | `السجل اليومي` | `قائمة المشاريع` |

## Where do ongoing responsibilities, reference notes and finished projects go?

| Language | Locale | Areas | Resources | Archive |
| --- | --- | --- | --- | --- |
| [English](examples/en/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `en` | `2. Areas` | `3. Resources` | `4. Archive` |
| [简体中文](examples/zh-cn/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `zh-cn` | `2. 领域` | `3. 资源` | `4. 归档` |
| [繁體中文](examples/zh-tw/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `zh-tw` | `2. 領域` | `3. 資源` | `4. 封存` |
| [한국어](examples/ko/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `ko` | `2. 영역` | `3. 자료` | `4. 보관함` |
| [日本語](examples/ja/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `ja` | `2. 分野` | `3. 資料` | `4. アーカイブ` |
| [Deutsch](examples/de/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `de` | `2. Bereiche` | `3. Ressourcen` | `4. Archiv` |
| [Español](examples/es/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `es` | `2. Áreas` | `3. Recursos` | `4. Archivo` |
| [Français](examples/fr/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `fr` | `2. Domaines` | `3. Ressources` | `4. Archives` |
| [Português](examples/pt/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `pt` | `2. Áreas` | `3. Recursos` | `4. Arquivo` |
| [العربية](examples/ar/LifeOS%20Vault/.obsidian/plugins/periodic-para/data.json) | `ar` | `2. المجالات` | `3. الموارد` | `4. الأرشيف` |

## A missing-folder check you can do without changing files

1. Start at the folder you opened in Obsidian. In a fresh starter, look for `.lifeos/template-profile.json` there. Its `locale` identifies the template language. [Simplified Chinese example](examples/zh-cn/LifeOS%20Vault/.lifeos/template-profile.json).
2. Compare `projectsPath` and `periodicNotesPath` in `.obsidian/plugins/periodic-para/data.json` with the folders on disk. Use the vault's own settings if you have customized them. If the files are missing or the names disagree, stop and check which folder you opened.
3. If the folder exists but a section seems missing, look up `dailyRecordHeader` or `projectListHeader`. Searching for `Daily Record` can miss a section named `日常记录`.

### Example request for an assistant with local read access

> In this practice vault, read only the two configuration files named above and list the top-level folder names. Which folder is configured for projects? Quote its exact name and say whether you found it. If you cannot read a file, report that limitation. Leave the vault unchanged.

## 中文速查

教程里的 Projects 在简体中文模板里叫 `1. 项目`，在繁体中文模板里叫 `1. 專案`。切换界面语言后，先看当前库的实际配置。比如找不到今天的记录，可以先看 `0. 周期笔记`，再到对应日记里找「日常记录」。如果你改过目录名，以自己的设置和磁盘上的文件夹为准。

Source check: [starter snapshot 6db09844](https://github.com/quanru/obsidian-example-lifeos/tree/6db098441d31ec9447a1c778ed42027e75647f7f/examples). Compared both configuration files in each of the 20 starter folders. This table describes the shipped defaults.
