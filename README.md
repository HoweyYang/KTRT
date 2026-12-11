# 溯源词斩 KTRT

[English](#english) · [Français](#français) · [简体中文](#简体中文) · [Windows v2.4b](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b)

## English

KTRT (KillTimeRecitationTool) is an open-source, local-first app for studying English vocabulary. It grew out of HoweyYeung’s own GRE preparation. Import your own vocabulary lists, see how each word is used, and spend more time on the words you get wrong.

- **Study one word at a time.** See pronunciation, meanings, collocations, phrases, synonyms, antonyms, and related words together. Look up words in the built-in offline dictionary and keep a Markdown note for each word.
- **Build your own study lists.** Import Excel, CSV, or plain text. Filter a wordbook by part of speech to make a new list that links back to the original entries.
- **Put words into practice.** Generate example sentences with an AI provider you configure, or take four-choice quizzes and review your mistakes. Quiz questions and scores are handled on your computer.
- **New in v2.4b.** Storm cards now include common derivatives and unpack the main word in an expression. For example, *have a blast* leads to the meanings and word family of *blast*. The Storm Excel export now has a column for that word and its meanings.

The interface is primarily in Simplified Chinese. Study progress and notes are stored locally. AI generation and online pronunciation use external services. [Windows installer and release notes](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b) · [Downloadable wordbooks](wordbooks/)

## Français

KTRT (KillTimeRecitationTool) est une application libre qui s’exécute en local pour apprendre le vocabulaire anglais. HoweyYeung l’a créée en préparant le GRE. Vous pouvez importer vos propres listes, découvrir les usages de chaque mot et revoir en priorité ceux qui vous posent problème.

- **Étudiez un mot à la fois.** Chaque fiche rassemble la prononciation, les sens, les collocations, les expressions, les synonymes, les antonymes et les mots apparentés. Un dictionnaire intégré est accessible hors ligne et chaque mot peut avoir sa propre note en Markdown.
- **Composez vos listes de révision.** Importez des fichiers Excel, CSV ou texte. Filtrez une liste par catégorie grammaticale pour en créer une nouvelle qui renvoie aux entrées d’origine.
- **Entraînez-vous en contexte.** Générez des phrases d’exemple avec le service d’IA de votre choix, ou répondez à des questions à quatre choix et révisez vos erreurs. Les questions sont générées et les scores calculés sur votre ordinateur.
- **Nouveauté de la v2.4b.** Les fiches Storm présentent les dérivés courants et détaillent le mot principal d’une expression. Par exemple, *have a blast* renvoie aux sens et à la famille de *blast*. Une colonne de l’export Excel de Storm indique désormais ce mot et ses sens.

L’interface est principalement en chinois simplifié. La progression et les notes sont enregistrées en local. La génération par IA et la synthèse vocale en ligne font appel à des services externes. [Installateur Windows et notes de version](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b) · [Listes de vocabulaire à télécharger](wordbooks/)

## 简体中文

溯源词斩（KTRT，KillTimeRecitationTool）是一款本地优先的开源英语词汇学习工具，源于 HoweyYeung 自己备考 GRE 的经历。你可以导入想背的词书，顺着用法学透一个词，再把复习时间留给真正容易错的词。

- **一页一词。** 音标、释义、搭配、短语、同反义词和同根词集中展示。内置词典支持离线查词，每个词都能单独记 Markdown 笔记。
- **按自己的需要组词书。** 支持导入 Excel、CSV 和纯文本。用「词性蒙版」按词性生成定向词书，还能跳回原词书的位置。
- **造句、闯关、回看错题。** 可配置 AI 服务生成例句，也可以用「杀词」做四选一练习。题目和分数在本机处理，答错的词会进入错题本。
- **v2.4b 更新。**「风暴词卡」补齐常见同根词和派生词，并展开短语中核心词的释义。例如，*have a blast* 会带出 *blast* 的义项和词族。风暴 Excel 导出新增「核心词」列。

学习进度和笔记保存在本机。AI 生成和在线朗读会调用外部服务。[Windows 安装包与发布说明](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b) · [词书下载](wordbooks/)

## 功能一览

- **一页一词**：单词加粗置顶，音标、词性释义、搭配、短语、同义词、反义词、同根词一屏摊开，每个字段都能单独点 🔊 朗读。
- **进度与标记**：每个 List 一条进度条；不熟悉 / 收藏 / 已背 三个标记随便点；管理页按 书 → List 分组，支持搜索、按状态筛选、删除记录、清空单个 List 进度。
- **AI 自定义造句**：用当前单词生成带中文翻译的例句，并高亮目标词。每词最多存 3 句，超了自动删最旧的；管理页能看到每个词的造句并单独删除。
- **离线词典**：单词卡下方一键查 ECDICT，释义、词形变化都有。
- **自定义查词典**：输入任意单词，离线词典速查；在已导入词书里的词可直接收藏；不在任何词书里的词，用 AI 按标准范式生成后加入「自定义单词收藏册」，和其他词书一样能背、能导出。
- **单词笔记本**：每个词都能记 Markdown 笔记（`#`/`##` 标题、加粗、高亮），代码/展示双视图，显式保存；管理页可筛选、清空、导出笔记。
- **杀词闯关**：以 List 为单元的四选一匹配词性释义，每局乱序；答错自动标「不熟悉」并进错题本；错题闯关可多选 List 合并复习，答对可选移出错题本；记录每个 List 的历史最高分。
- **多格式导入**：Excel（【】扩展格式）、CSV、纯文本都能导；可以指定书名和语言，法语书导入后自动用法语语音朗读。导入页能直接删除整本词书。
- **导出词汇**：管理页按「不熟悉 / 收藏 / 一并」导出成 Excel，每行就是该词在词库里的完整一行，还能再导回来。
- **主题**：简约、纸质、科幻三种风格，各有三套配色。
- **一键更新**：侧栏「更新」页，「检查更新」→「立即更新」。补丁热更新不用重启；新版本自动下载安装包、静默安装并重开程序，学习数据不受影响。启动时可自动检查并弹窗提醒；源码版只给 Release 链接，自己 `git pull`。

## 为什么这么轻

这个程序不是 Electron。

Electron 会把整个 Chromium 浏览器内核打包进安装包，光内核就一两百 MB，装完内存也吃得多。KTRT 反着来：双击启动后，后台拉起一个只监听本机回环地址 `127.0.0.1` 的 Python 服务（默认尝试端口 8000，占用时会另选端口），然后打开你电脑上已经装好的浏览器去访问它。浏览器是借的，不是带的。

所以安装包小、启动快、内存占用低。词库、离线词典、进度、收藏全在本地 SQLite 和 Excel 里，断网也能背词、查词、导出。这个设计牺牲不了多少体验，换来的是「装了就像没装」。

## 数据与安全

- **全本地**：进度、收藏、造句、笔记只存在你电脑上（安装版在 %APPDATA%\KTRT），不注册、不登录、不上传。
- **越用越聪明**：杀词答错的词自动进错题本并标「不熟悉」，错题闯关按 List 集中复习，你的学习数据反过来优化复习路径。
- **更新不碰数据**：更新只替换程序文件，词库和记录在独立目录，升级/重装不丢任何东西；升级前把数据目录复制一份更稳。

## 本地部署

- **一键安装**：从 [GitHub Releases](https://github.com/HoweyYang/KTRT/releases) 下载安装包，双击安装，桌面快捷方式自动建好。
- **数据在哪**：源码版在 `C:\KTRT\data`，安装版在 `%APPDATA%\KTRT`。词库、进度、收藏、造句、设置全在这个目录里。
- **备份和搬家**：把整个数据目录复制走就行。换电脑 = 装好程序 + 把目录拷回去。
- **127.0.0.1 是什么**：本机回环地址，只有你自己的电脑能访问。程序不开外网端口，别人连不进来。

## 私密性

- 学习记录不出这台电脑。
- API Key 自己填，存在本地数据库，想换厂商随时换（DeepSeek、豆包、GPT、Gemini、Claude、千问、Grok 都支持）。
- AI 造句会把相关单词和提示词交给你配置的 AI 服务，edge-tts 会把朗读文本交给微软语音服务。在线查词、机翻、资源下载和更新检查也需要联网。
- 把网线拔了，背词、查词、进度、导出照常能用。

## 快速开始

**方式一：一键安装（推荐，无需 Python）**

从 [GitHub Releases](https://github.com/HoweyYang/KTRT/releases) 下载安装包，双击安装即可：

- `KTRTSetup-lite-2.4b.exe`：纯净版安装包，不含任何词库；词库在程序内「导入 → 词书资源」一键下载，或从仓库 `wordbooks/` 目录下载后到「导入」页导入。

安装后自动创建桌面快捷方式，启动即自动打开使用页面。

> **词库独立下载**：仓库 `wordbooks/` 目录提供 `GRE_Wordbook.xlsx`（GRE必背，6519 词）、`IELTS_Wordbook.xlsx`（雅思词汇真经，3608 词）、`KAOYAN_Wordbook.xlsx`（考研英语词汇词根+联想记忆法，5905 词）与 `Phrasal_Verbs_Wordbook.xlsx`（动词短语库，2217 条，**按首字母分 List**：A=List 1 … Z=List 26），
> 想背哪本下载哪本，到「导入」页手动导入即可（具体步骤见 [docs/使用教程.md](docs/使用教程.md)）。

**方式二：源码运行（开发）**

环境：Python 3.10+

```bash
# Windows：日常使用双击 KTRT.vbs（无终端）；调试用 KTRT.bat（控制台）
# 首次运行会自动建虚拟环境并安装依赖
# 或手动：
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python launcher.py
```

启动后会自动打开浏览器，地址以启动器实际选用的本机端口为准。

**方式三：Mac（源码运行）**

目前还没有 Mac 安装包，但核心是跨平台的，Mac 上可以源码直接跑：

```bash
# 需要 Python 3.10+
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python launcher.py
```

启动后会自动打开浏览器，地址以启动器实际选用的本机端口为准。Windows 专属的 VBS 与桌面快捷方式在 Mac 上不适用，直接用上面的命令即可；正式的 Mac 安装包（.app）后续会通过 GitHub Actions 云端打包发布。

> **API Key**：本项目不内置、不提交任何 API Key。首次使用请在「设置」页填写你自己的 Key，并可自由切换厂商/模型。

## 项目结构

```
KTRT.vbs            无终端启动（源码模式，日常用）
KTRT.bat            一键启动（控制台调试版）
splash.py           启动预备弹窗（进度条）
launcher.py         启动器（准备词库→启动服务→打开浏览器）
backend/            FastAPI 后端（数据库/导入/AI/朗读/更新检查）
frontend/static/    前端页面（原生 HTML/CSS/JS）
data/               本地数据（不入库，见 data/README.md）
docs/               设计文档、路线图、教程
```

## 词库导入

把任意单词书整理成标准 Excel 后即可导入。列格式、AI 提取提示词见 [docs/Excel生成教程.md](docs/Excel生成教程.md)，程序操作见 [docs/使用教程.md](docs/使用教程.md)。

## 后续开发规划

详见 [docs/TO_BE_CONTINUED.md](docs/TO_BE_CONTINUED.md)。

## 版本记录

<details>
<summary>展开历版更新</summary>

> **v2.0a 是首个正式版**（1.0 – 1.6b 为开源内测版本；软著登记版本 V1.0 与 GitHub 版本链并行）。

> **v2.4b 更新（风暴词卡）**：生成风暴卡时强制补全**同根/派生词**（popular → popularity / popularize / popularization / popularly / population），模型漏给时自动补问一次；**短语 / 习语会回归核心实词**（have a blast → 核心词 blast），卡里直接展开核心词自己的义项，并列出它的派生词。风暴 Excel 导出新增「核心词」列。

> **v2.4 更新**：**杀词系统逻辑优化**——题目与选项改为**本地后端生成**（`127.0.0.1`，全程不出本机），开局响应不再包含正确答案；单题提交走本地后端判分（幂等，重复点击/刷新不重复计分），结算分数完全由本地后端统计；干扰项按「同 List 同词性 → 同书同词性 → 同书」分层抽取，归一化去重，并过滤近义（中文重合 ≥60%）、正确答案包含干扰项（pebble/marble 那种泄漏）、空值与超长释义，记住最近 3 局组合避免高度重复；新增两个**可选**开关（默认关）：**答错本局重排**、**连续答对降权**；三个开关统一为 6 字标签（答题展开词卡 / 答错本局重排 / 连续答对降权）。

> **v2.3 更新**：**蒙版待确认清单从"能看"变成"能改"**——每条词条都能就地编辑（单词 / 音标 / 释义 / 搭配 / 短语 / 同义词 / 反义词 / 同根词），保存即同步本地库与词书 Excel（改前自动备份 `.bak`）；清单会自己认出三种毛病：**单词被截断**（delt→delta、pand→panda）、**释义串到了隔壁那一行**（brow 挂着 brown 的"褐色的"）、**词书里标的词性和实际不一样**（书里把 allusion 标成 adj.，其实是名词），每种都带一键修好；觉得没问题的词可以点「这条没问题」，不再提示。**杀词**加朗读键和键盘操作（↑↓ 选、空格 / Enter 确认、1~4 直接作答），状态图标与学词卡同款；**侧栏**改成核心四件（学词 / 杀词 / 蒙版 / 风暴）+「通用」折叠组；学词页**造句收藏**改版（标题 / 输入 / 句子三行，每句可朗读）；修好 edge-tts 因微软换端点导致的 403（在线朗读恢复）；形态标签语义修正（abatement 不再被标成"复数"）。

> **v2.2 更新**：**词性判定重做**——五级判定链（书里标记 → ECDICT → WordNet+Moby 增强包 → 关键词/闭集表 → 待确认），动词细分到及物/不及物/兼类/系动词/情态/使役，名词细分到专有/可数/不可数；词卡只显示最底层词性并新增**英文原文释义**；新增**导入体检 / 待确认清单 / 词条体检**（能揪出扫描错行的假词条）；**离线词典 ECDICT 与词性增强包改为真正内置**；界面全面改版（图标化、蒙版独立成页、科幻三色各自字体）。顺带修好雅思词书 23 条扫描假词、GRE 红宝书 7 组重复词。

> **v2.1b 更新**：修好雅思词书在「词性蒙版」里的词性统计——雅思的词性释义是纯中文（"岩浆"），本身没标词性，于是 3608 词里有 3108 个掉进「其他」；现在释义没标词性的词会去内置离线词典借 n. / a. / vt. 标记，雅思只剩 87 个（基本都是专有名词、词组、拼写变体）。GRE必背 / 考研本来就标好了，数字不变。

> **v2.1 更新**：新增**词性蒙版**——侧栏入口，和学词 / 杀词 / 风暴词卡平级；选一本词书、勾选词性，一键生成定向词书：按字母重新排列、按首字母分 List，每个词的卡片上标注原书位置并可一键跳回，生成后学词 / 杀词 / 进度 / 错题 / 笔记 / 导出全部照常可用。同时修掉科幻三色选中态看不清的问题、矩阵主题换激光绿、酸黄高亮改黄蓝渐变，并在「词书资源」新增《动词短语库》（2217 条）。

> **v2.0d 更新**：三套纸质主题重做——宣纸·朱砂 / 绢本·赭石 / 墨玉·泥金，配上书框版式、双线标题、楷体与思源宋体，和"简约"彻底拉开；修掉九种配色下高亮文字看不清的问题（科幻三色改为实心霓虹底 + 近黑字）；启动弹窗改版（放大到 720×500、全称镶金、手写花体签名带流光、跑动小人带残影）；程序图标改成 Windows 风格的圆角方形；设置页给 API Key 加了填写指引，更新页改成"结论先行、细节折叠"，更新检查提速一倍，离线时在线功能会明确提示。

> **v2.0c 更新**：修一批实打实的问题——重复导入同名词书不再清空学习记录（原先会把已背/收藏/造句/错题/笔记一并删掉）、热补丁改成原子换入（校验失败不再留下半成品页面）、补丁应用后不再反复提示、端口被别的程序占用时自动换端口、本地接口不再对任意网页敞开（设置里的 API Key 不再明文回传）。

> **v2.0b 更新**：新增「更新」页（侧栏独立入口）——点一下「检查更新」就能装新版：小改动走热补丁（解压到数据目录 `web/` 覆盖前端，不重启、不需要管理员权限，刷新即生效），新版本走下载安装包 + 静默安装 + 自动重开；开程序默认自动检查，有新版弹窗提醒，可选「稍后」或「本版本不再提醒」。

> **v2.0a 更新**：主题体系重做（简约 / 纸质 / 科幻三种页面质感，每种三套配色）；搭配与短语合并为一栏、逐条朗读；词条可就地编辑并回写词书 Excel；内置 2217 条动词短语库（中文释义 + 例句中译 + 语域，导入词书时按动词自动检索）；查词支持中↔英机翻与 Datamuse 联想，词组句子也能入库；风暴页与查词结果可一键跳到对应词书位置。详见 [CHANGELOG.md](CHANGELOG.md)。

</details>

## 许可

MIT License，见 [LICENSE](LICENSE)。

> 说明：`data/` 目录（含词库与 API Key）不随仓库分发，请自行准备词库。
