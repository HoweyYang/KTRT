# 溯源词斩 KTRT

[English](#english) · [Français](#français) · [简体中文](#简体中文)

## English

**KTRT (KillTimeRecitationTool) is a free, open-source app for learning English vocabulary for exams.** HoweyYeung built it while preparing for the GRE. The published wordbooks cover the GRE, IELTS and the English section of China’s National Entrance Examination for Postgraduates (Kaoyan). Pick a word list for your exam, study a set at a time, then quiz yourself and go back over the words you missed. You can bring your own vocabulary list for any English exam, including TOEFL, TOEIC, PTE Academic, the Duolingo English Test and China’s College English Test (CET-4 and CET-6).

### How to study

- **Learn.** Pick a list and study one word at a time. Each card brings together pronunciation, meanings and usage, including collocations, synonyms and related words. Listen to the word, look it up, flag it for review, save it to favourites or add a note. Mark it as learned to move on and update your progress. If you set up AI, you can also generate example sentences with Chinese translations.
- **Challenge.** Match each word to one of four meanings. Questions come from words you have yet to mark as learned. Review wrong answers together across several sets. Once you get a word right in review, you can remove it from the mistakes list.
- **Mask.** Make a list of just the words you want to practise, such as verbs or nouns. Each entry still links to its place in the original book.
- **Storm.** Use AI to explore a tricky word or phrase. In v2.4b, a Storm card for *have a blast* shows the meanings and word family of *blast*. The main word also appears in the Excel export.
- **Manage.** Search and filter your study records. Export saved or unfamiliar words to Excel and notes to Markdown.

### Install and get started

1. On Windows, open the [v2.4b installer page](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b) and run `KTRTSetup-lite-2.4b.exe`. Open KTRT from the Start menu or the desktop shortcut if you selected that option. KTRT opens in your usual browser. The app interface is primarily in Simplified Chinese.
2. Start with a wordbook HoweyYeung has published: [GRE](wordbooks/GRE_Wordbook.xlsx), [IELTS](wordbooks/IELTS_Wordbook.xlsx), [English for China’s National Entrance Examination for Postgraduates (Kaoyan)](wordbooks/KAOYAN_Wordbook.xlsx) or [phrasal verbs](wordbooks/Phrasal_Verbs_Wordbook.xlsx). The Windows installer includes the offline dictionary. Download the study lists separately. To make your own wordbook, collect words from your study materials, use the [author’s wordbook guide](docs/Excel生成教程.md) to turn them into a spreadsheet, then add it in **导入 · Import**. You can also import an existing Excel, CSV or plain-text list. Build up a vocabulary trainer around what you need to learn.
3. Go to **学词 · Learn**, select your book and a list, then use **杀词 · Challenge** to test what you remember. Add your own API key in **设置 · Settings** if you want AI examples or Storm cards.

### Study offline and back up your work

Learning, quizzes, notes and exports work offline. The Windows build also includes offline dictionary lookup. AI sends the word, phrase or prompt to the provider you select. Online speech, translation, downloads and update checks use the internet.

Your study data is saved in `%APPDATA%\KTRT` with the Windows installer, or in the checkout’s `data/` folder when running from source. To back up or move your study records, close KTRT and copy that folder. Use **更新 · Update** to check for Windows app updates. For a source checkout, update it through Git.

### Run from source

Clone this repository and open its root folder. Create a virtual environment with Python 3.10 or newer, then install the dependencies and launch KTRT.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe launcher.py
```

For macOS, the source commands are `python3 -m venv .venv`, `.venv/bin/python -m pip install -r requirements.txt` and `.venv/bin/python launcher.py`. The v2.4b release includes a Windows installer. For offline lookup from source, place the [ECDICT](https://github.com/skywind3000/ECDICT) CSV at `data/ecdict.csv` before launching.

The launcher starts the FastAPI app on `127.0.0.1` and opens it in your browser. It tries port `8000` first and uses another port if it is busy. The backend lives in `backend/`, the browser interface in `frontend/static/` and the local database uses SQLite.

### Versions and licence

[v2.4b release notes](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b) · [Earlier releases](https://github.com/HoweyYang/KTRT/releases) · [Hugging Face mirror and development history](https://huggingface.co/spaces/Howey/KTRT) · [MIT licence](LICENSE)

## Français

**KTRT (KillTimeRecitationTool) est une application libre pour apprendre le vocabulaire anglais en vue d’un examen.** HoweyYeung l’a créé en préparant le GRE. Les recueils publiés couvrent le GRE, l’IELTS et l’épreuve d’anglais du concours national chinois d’admission en master (Kaoyan). Choisissez une liste adaptée à votre épreuve, étudiez-la par séries, puis testez-vous et reprenez les mots que vous avez ratés. Vous pouvez importer votre propre liste pour tout examen d’anglais, par exemple le TOEFL, le TOEIC, le PTE Academic, le Duolingo English Test ou le College English Test chinois (CET-4 et CET-6).

### Comment réviser

- **Apprendre (Learn).** Étudiez un mot à la fois. Chaque fiche réunit la prononciation, les sens et les usages, avec les associations de mots, les synonymes et les mots de la même famille. Écoutez le mot, consultez le dictionnaire, marquez le mot à revoir, ajoutez-le aux favoris ou prenez une note. Marquez-le comme appris pour passer au suivant et mettre à jour votre progression. Si vous configurez l’IA, elle peut aussi vous proposer des phrases d’exemple traduites en chinois.
- **S’entraîner (Challenge).** Retrouvez le bon sens parmi quatre réponses. Le quiz porte sur les mots que vous n’avez pas encore marqués comme appris. Révisez vos erreurs en regroupant plusieurs séries. Si vous trouvez la bonne réponse en révision, vous pouvez retirer le mot de la liste d’erreurs.
- **Filtrer (Mask).** Créez une liste ciblée, par exemple pour travailler les verbes ou les noms. Chaque mot renvoie à sa place dans la liste d’origine.
- **Approfondir (Storm).** Utilisez l’IA pour explorer un mot ou une expression difficile. Dans la version v2.4b, la fiche de *have a blast* présente les sens de *blast* et les mots de sa famille. Le mot principal figure aussi dans l’export Excel.
- **Gérer (Manage).** Recherchez et filtrez vos fiches. Exportez les favoris ou les mots à revoir vers Excel et les notes en Markdown.

### Installer et commencer

1. Sous Windows, ouvrez la [page de téléchargement de la v2.4b](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b) et lancez `KTRTSetup-lite-2.4b.exe`. Ouvrez KTRT depuis le menu Démarrer ou le raccourci du bureau si vous avez choisi cette option. L’application s’ouvre dans votre navigateur habituel. Son interface est principalement en chinois simplifié.
2. Commencez avec un recueil publié par HoweyYeung : [GRE](wordbooks/GRE_Wordbook.xlsx), [IELTS](wordbooks/IELTS_Wordbook.xlsx), [anglais du concours national chinois d’admission en master (Kaoyan)](wordbooks/KAOYAN_Wordbook.xlsx) ou [verbes à particule](wordbooks/Phrasal_Verbs_Wordbook.xlsx). L’installateur Windows inclut le dictionnaire hors ligne. Les recueils se téléchargent séparément. Pour créer le vôtre, relevez les mots dans vos supports de révision, mettez-les dans un tableur à l’aide du [guide de l’auteur](docs/Excel生成教程.md) et ajoutez le fichier dans **导入 · Import**. Vous pouvez aussi importer une liste existante au format Excel, CSV ou texte. Vous pouvez ainsi adapter KTRT à votre façon de réviser.
3. Dans **学词 · Learn**, choisissez un recueil et une série, puis testez votre mémoire dans **杀词 · Challenge**. Ajoutez votre clé API dans **设置 · Settings** si vous souhaitez générer des exemples ou des fiches Storm.

### Réviser hors ligne et sauvegarder ses données

Les fiches, les quiz, les notes et les exports fonctionnent hors ligne. La version Windows comprend aussi un dictionnaire hors ligne. L’IA transmet le mot, l’expression ou votre consigne au service que vous avez choisi. La synthèse vocale en ligne, la traduction, les téléchargements et la recherche de mises à jour utilisent Internet.

Vos données se trouvent dans `%APPDATA%\KTRT` avec l’installateur Windows, ou dans le dossier `data/` du projet avec le code source. Pour les sauvegarder ou les transférer, fermez KTRT puis copiez ce dossier. Sous Windows, recherchez les nouvelles versions dans **更新 · Update**. Si vous utilisez le code source, mettez-le à jour avec Git.

### Lancer depuis le code source

Clonez ce dépôt et ouvrez le dossier du projet. Créez un environnement virtuel avec Python 3.10 ou une version ultérieure, installez les dépendances, puis lancez KTRT.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe launcher.py
```

Sous macOS, utilisez `python3 -m venv .venv`, `.venv/bin/python -m pip install -r requirements.txt` et `.venv/bin/python launcher.py`. L’installateur de la v2.4b est destiné à Windows. Pour utiliser le dictionnaire hors ligne depuis le code source, placez le CSV d’[ECDICT](https://github.com/skywind3000/ECDICT) dans `data/ecdict.csv` avant le lancement.

Le lanceur démarre FastAPI sur `127.0.0.1` et ouvre l’application dans le navigateur. Il essaie d’abord le port `8000` et en choisit un autre si celui-ci est occupé. Le serveur se trouve dans `backend/`, l’interface dans `frontend/static/` et les données locales sont stockées dans SQLite.

### Versions et licence

[Notes de la v2.4b](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b) · [Versions précédentes](https://github.com/HoweyYang/KTRT/releases) · [Miroir Hugging Face et historique du projet](https://huggingface.co/spaces/Howey/KTRT) · [Licence MIT](LICENSE)

## 简体中文

**溯源词斩（KTRT，KillTimeRecitationTool）是一款为考试背英语单词的开源应用。** HoweyYeung 在备考 GRE 时做了这个工具。目前已发布 GRE、雅思和考研英语词书。选好词书后按组背，背完做四选一，再集中复习答错的词。托福、托业、PTE Academic、多邻国英语测试、大学英语四级和六级等考试，都可以导入自己的词表来背。

### 怎么学

- **学词。** 按组逐个背单词，一张卡里看发音、释义、搭配、短语、同反义词和同根词。可以听发音、查词、标记「不熟悉」、收藏或记笔记。点「背」会更新进度并跳到下一个词。配置AI后，还能生成带中文翻译的例句。
- **杀词。** 看单词，从四个选项里选释义。从还没标为「已背」的词里出题。答错自动进错题本，可以把几组错词合在一起练，复习答对后可选择移出错题本。
- **蒙版。** 想专练动词、名词或其他词性，就用蒙版从原书筛出一份新词书。每个词都可以跳回原书的位置。
- **风暴。** 遇到难词或不熟悉的短语，可以用AI展开来看。比如v2.4b会在 *have a blast* 的词卡里列出 *blast* 的义项和词族，导出的Excel里也会写明核心词。
- **管理。** 搜索和筛选学习记录，把不熟悉或收藏的词导出为 Excel，把笔记导出为 Markdown。

### 安装与上手

1. 在 Windows 上打开 [v2.4b 下载页](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b)，运行 `KTRTSetup-lite-2.4b.exe`。装好后从开始菜单打开 KTRT，也可以用安装时勾选创建的桌面快捷方式。程序会打开系统默认浏览器，界面以简体中文为主。
2. 作者目前提供了 [GRE](wordbooks/GRE_Wordbook.xlsx)、[雅思](wordbooks/IELTS_Wordbook.xlsx)、[考研英语](wordbooks/KAOYAN_Wordbook.xlsx)和[动词短语](wordbooks/Phrasal_Verbs_Wordbook.xlsx)词书。Windows 安装包内置离线词典，备考词书单独下载。想做自己的词书，可以从手头的教材、讲义或词表中提取单词，按[作者的整理方法](docs/Excel生成教程.md)做成表格，再到「导入」页添加。手边已有 Excel、CSV 或纯文本词表，也可以直接导入。用自己的资料，把 KTRT 变成适合自己备考的学词工具。
3. 在「学词」选词书和分组，背完到「杀词」测一轮。需要AI造句或风暴词卡时，到「设置」填写自己的 API Key。

### 离线使用、备份与更新

背词、闯关、笔记和导出都可以离线用，Windows 安装版还支持离线查词。启用AI时，相关词语或提示会交给你选择的服务商。在线朗读、机翻、资源下载和更新检查需要联网。

学习数据保存在本机。安装版的数据目录是 `%APPDATA%\KTRT`，源码版默认在项目的 `data/` 下。备份或换电脑时，先退出 KTRT，再复制整个数据目录。安装版可在「更新」页检查新版，源码版通过 Git 更新。

### 源码运行

克隆本仓库并进入项目目录。用 Python 3.10 或更新版本创建虚拟环境、安装依赖并启动。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe launcher.py
```

macOS 源码命令为 `python3 -m venv .venv`、`.venv/bin/python -m pip install -r requirements.txt`、`.venv/bin/python launcher.py`。v2.4b 的安装包适用于 Windows。源码版需要离线查词时，在启动前把 [ECDICT](https://github.com/skywind3000/ECDICT) 的 CSV 放到 `data/ecdict.csv`。

启动器会在本机地址 `127.0.0.1` 启动 FastAPI，再打开浏览器。默认尝试 `8000` 端口，占用时会另选端口。后端在 `backend/`，浏览器界面在 `frontend/static/`，本地数据使用 SQLite 存储。

### 版本与许可

[v2.4b 发布说明](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b) · [历版发布记录](https://github.com/HoweyYang/KTRT/releases) · [Hugging Face 镜像及开发历程](https://huggingface.co/spaces/Howey/KTRT) · [MIT 许可](LICENSE)
