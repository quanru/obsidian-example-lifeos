<p align="center"><strong>English</strong> | <a href="examples/zh-cn">简体中文</a> | <a href="examples/zh-tw">繁體中文</a> | <a href="examples/ja">日本語</a> | <a href="examples/de">Deutsch</a> | <a href="examples/es">Español</a> | <a href="examples/fr">Français</a> | <a href="examples/pt">Português</a> | <a href="examples/ar">العربية</a> | <a href="examples/ko">한국어</a></p>

# LifeOS for Obsidian

LifeOS for Obsidian is a free, open-source starter vault by quanru. Capture a task in a daily note and find it later from the project it belongs to. Choose a simple folder of themes or combine PARA with periodic notes.

[Download the English starter ZIP](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS.zip) · [Choose another language](#download) · [Find the localized folder names](vault-language-map.md)

## Try a second brain for studying

Why would a street at 33 °C look cooler on one map than on another? Try answering from your notes a week after reading the report.

[Download four study notes (ZIP)](https://lifeos.md/guide/obsidian-second-brain.zip) or [compare the two legends online](https://lifeos.md/guide/intro/second-brain#check-the-two-legends). The ZIP is a separate exercise with fictional data. It needs no plugins.

1. Extract the ZIP into a new folder and open that folder as a vault in Obsidian.
2. Open `Start.md`. Follow **Heat map decision** to **City heat report**. Check which figure shows 33 °C in red.
3. Write a caption, then expand **Check your answer** in the report. Duplicate **Decision template** for your next reading.

For a course with weekly assignments, see the [October 15 journal](examples/en/LifeOS%20Theme%20Vault/0.%20Periodic%20Notes/2026/Daily/10/2026-10-15.md) in the full English starter vault. The tag `#learn/typescript` connects a reading note to an unfinished exercise. The same journal also holds an unrelated website project.

## Try a project without plugins

[Review a meetup in eight Markdown notes](https://lifeos.md/guide/quick-start/meetup). Compare the room capacity with the guest list and decide whether the booking is confirmed. You can also check an answer from Claude Code or Codex against the original notes.

## Check the vault with an AI agent

The sample vault contains synthetic notes you can use to test whether an agent cites the source instead of guessing. Install the open-source [LifeOS Skill](https://github.com/quanru/lifeos-skill), then ask the agent to work read-only:

```sh
npx skills add quanru/lifeos-skill -a codex
```

> Read this vault without editing files. Find the unfinished task about the meetup, return its exact text, source filename and line number, then compare the room capacity with the guest list. Mark the booking as unknown if the notes do not confirm it.

Use the original Markdown notes to verify the filename, line number and conclusion. This is a practice check, not a claim that an agent understood every binary attachment.

<a href="https://obsidian.md/blog/2024-goty-winners/">🔥 LifeOS for Obsidian won the third place 🥉 in the Best Templates category at the 2024 Obsidian Gems of the Year awards!</a>

<a href="https://www.producthunt.com/posts/lifeos-template-for-obsidian?utm_source=badge-featured&utm_medium=badge&utm_souce=badge-lifeos&#0045;template&#0045;for&#0045;obsidian" target="_blank">
  <img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=441390&theme=light" alt="LifeOS&#0032;Template&#0032;for&#0032;Obsidian - Obsidian&#0032;LifeOS&#0032;&#0045;&#0032;Your&#0032;Life&#0032;Management&#0032;Assistant&#0033; | Product Hunt" style="width: 250px; height: 54px;" width="250" height="54" />
</a>
<a href="https://www.uneed.best/tool/lifeos-for-obsidian" target="_blank">
    <img src="https://www.uneed.best/POTD2.png" style="width: 250px;" alt="Uneed POTD2 Badge" />
</a>
<a href="https://trendshift.io/repositories/7903" target="_blank"><img src="https://trendshift.io/api/badge/repositories/7903" alt="quanru%2Fobsidian-example-LifeOS | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

## License for the starter vaults

You can copy, adapt and share the original sample notes and Markdown templates by quanru in [the starter vaults](examples/README.md), including commercially, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). When sharing, credit quanru, link to the source and license, and note your changes. See [LICENSE.md](LICENSE.md) for the scope, exclusions and an example credit. Software and themes keep their own licenses.

## Which folder should I open?

Extract your language package, then choose **Open folder as vault** in Obsidian. Select one of the four folders inside.

| Layout | With sample notes | For your own notes |
| --- | --- | --- |
| One folder of themes | `LifeOS Theme Vault` | `LifeOS Theme Blank Vault` |
| Projects, Areas, Resources and Archives (PARA) | `LifeOS Vault` | `LifeOS Blank Vault` |

Read `INSTALL.md` in the folder you chose. Install [LifeOS](https://community.obsidian.md/plugins/periodic-para) and [Dataview](https://community.obsidian.md/plugins/dataview) from Community plugins. Enable them in the vault you opened. Each ZIP contains templates and settings. The plugins are installed separately.

## Try one task in the English example

Open **LifeOS Theme Vault**. In `2026-10-15.md`, look for “Choose three public portfolio pieces.” Open `Themes/Launch a personal site/README.md` and find that task under **Open tasks**. The completed task “Define the site goal” stays in the daily note.

[Follow the task step by step](https://lifeos.md/guide/free/task-management) · [Compare the four vaults](https://lifeos.md/guide/quick-start/download-vault) · [Read the plugin source](https://github.com/quanru/obsidian-lifeos)

The current starter folders live under [examples](examples/README.md). The older notes in the repository root and `i18n/` remain available for reference.

## Download

Release 1.21.0 provides ten language packages and requires LifeOS 1.29.2 or newer. The 1.21.0 ZIPs predate the [license notice](LICENSE.md). Each [current starter folder](examples/) includes a copy.

Download the vault in your preferred language from the [latest release](https://github.com/quanru/obsidian-example-lifeos/releases/latest):

- [LifeOS (English)](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS.zip)
- [LifeOS 简体中文](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS_ZH.zip)
- [LifeOS 繁體中文](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS_ZH_TW.zip)
- [LifeOS 한국어](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS_KO.zip)
- [LifeOS 日本語](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS_JA.zip)
- [LifeOS Deutsch](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS_DE.zip)
- [LifeOS Español](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS_ES.zip)
- [LifeOS Français](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS_FR.zip)
- [LifeOS Português](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS_PT.zip)
- [LifeOS العربية](https://github.com/quanru/obsidian-example-lifeos/releases/latest/download/LifeOS_AR.zip)

## Try a project in your language

Each guide has two linked notes to copy into a separate blank vault. Use the daily note to record what changed. The examples cover different situations.

- [English: learn TypeScript or launch a personal site](examples/en/LifeOS%20Theme%20Vault/Theme%20overview%20walkthrough.md)
- [简体中文：学习 TypeScript 或发布个人网站](examples/zh-cn/LifeOS%20Theme%20Vault/%E4%B8%BB%E9%A2%98%E6%B1%87%E6%80%BB%E4%B8%8A%E6%89%8B.md)
- [Obsidian で引っ越しの採寸メモを残す。机は玄関を通る？](examples/ja/README.md)
- [Fahrradwartung in Obsidian dokumentieren und eine Probefahrt auswerten](examples/de/README.md)
- [Cómo preparar una clase en Obsidian y saber qué explicar de nuevo](examples/es/README.md)
- [Organiser un déménagement de bibliothèque dans Obsidian sans perdre les séries](examples/fr/README.md)
- [Como planejar uma horta comunitária no Obsidian sem contar a mesma muda duas vezes](examples/pt/README.md)
- [Obsidian으로 합주를 준비할 때 악보 버전이 섞이지 않게 하는 법](examples/ko/README.md)
- [用 Obsidian 排志工班表，三個人輪班怎麼還會空十五分鐘？](examples/zh-tw/README.md)
- [كيف تنظّم تسجيل حكاية صوتية في Obsidian وتعرف أي مقطع يحتاج إلى إعادة؟](examples/ar/README.md)

## Troubleshooting the starter vault

- [Why can't Obsidian find Daily.md? · 日记模板路径排查](daily-template-path.md)
- [Why doesn't typing due show a suggestion? · 任务截止日期对照实验](task-due-date.md)

## Support

- [🎮 Discord](https://discord.gg/HZGanKEkuZ)
- [💬 Telegram](https://t.me/+OLTasChvEEthMjBl)
- [🐦 LifeOS for Obsidian](https://x.com/lifeos_md)
- [📺 Youtube](https://www.youtube.com/@LeYangLin)
- [🧑‍🔧 Bento](https://bento.me/leyang)
- [📧 Email](mailto:quanruzhuoxiu@gmail.com)
- [📻 Podcast](https://open.spotify.com/show/2uEwTN48SC5wkTx1nPbct1)

## Acknowledgements

Also, I relied on the code from these excellent plugins:

- [PARA](https://fortelabs.com/blog/para/). Thanks to Tiago Forte for inventing such a great organizational method.
- [PARA Starter Kit](https://forum.obsidian.md/t/para-starter-kit/223). Thanks to cotemaxime for creating such a great starter vault.
- [obsidian-periodic-notes](https://github.com/liamcain/obsidian-periodic-notes). Gave me the inspiration to develop this plugin.
- [obsidian-dataview](https://github.com/blacksmithgu/obsidian-dataview). The underlying plugin uses dataview's query interface.
- [Templater](https://github.com/SilentVoid13/Templater). Provides decoupled template creation, allowing a very large number of plugins to create files with the help of it.

## Donations

If this plugin do help you, please buy me a cup of coffee on [buymeacoffee](https://www.buymeacoffee.com/leyang).

---

Or Alipay

<img alt="Alipay" src="https://blog.lifeos.vip/img/alipay-qr.jpg" width="200"/>

---

Or WeChat

<img alt="WeChatPay" src="https://blog.lifeos.vip/img/wechat-qr.jpg" width="200"/>

## Theme notes without PARA

Each language now includes **LifeOS Theme Vault** and **LifeOS Theme Blank Vault**, alongside the existing PARA vaults. Theme mode uses a configurable theme directory with one folder and index note per topic; it does not create Projects, Areas, Resources or Archives folders.

Enable Theme notes and turn off Use PARA in the open-source LifeOS settings. Create a theme with a tag, folder and index filename, associate a quick capture, then open the theme to see tasks, records and files. Tagged habit entries in the sample diary are intentionally excluded from capture and theme task/record queries. The diary theme list is a snapshot at creation time.

普通主题示例库无需 PARA。每种语言提供 **LifeOS Theme Vault**（带示例）与 **LifeOS Theme Blank Vault**（空白库）。主题笔记、日记记录、任务及相关文件使用同一个关联标签；日记中的习惯条目用于验证过滤规则，不会进入快速记录或主题任务/记录查询。

Install the updated open-source LifeOS plugin and Dataview separately; the archives contain no plugin binaries. Native theme lists and quick capture work without Dataview. Task, record and file query blocks require Dataview. Local generation does not update public downloads.
