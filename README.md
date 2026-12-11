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

#### 1. Install on Windows

1. Download [`KTRTSetup-lite-2.4b.exe`](https://github.com/HoweyYang/KTRT/releases/download/v2.4b/KTRTSetup-lite-2.4b.exe) from GitHub. The same installer is available from the [Hugging Face mirror](https://huggingface.co/spaces/Howey/KTRT/resolve/main/KTRTSetup-lite-2.4b.exe?download=true). The installer includes the offline dictionary. You can install and start KTRT without Python or an AI key.
2. Open the downloaded `.exe`, choose the installer language and click **Next**. You can keep the default install location, `%LOCALAPPDATA%\Programs\KTRT`. Select **Create a desktop shortcut** if you want one, then click **Install**.
3. On the last screen, leave **Launch KTRT** checked and click **Finish**. You can also open **KTRT** from the Start menu or your desktop shortcut. Wait for the first-run preparation window to finish setting up the offline dictionary. KTRT then opens in your default browser. The app interface is primarily in Simplified Chinese.
4. If the browser does not open, try launching KTRT once more from the Start menu. If it still does not open, enter `%APPDATA%\KTRT` in File Explorer and open `launcher.log`. Check the most recent startup for a port change, then visit `http://127.0.0.1:8000` or replace `8000` with the port shown in that startup.

#### 2. Import your first wordbook

1. In the sidebar, open **通用 · General → 导入 · Import**. Under **词书资源** (Wordbook resources), download a list. You can also get it from GitHub: [GRE](wordbooks/GRE_Wordbook.xlsx), [IELTS](wordbooks/IELTS_Wordbook.xlsx), [English for China’s National Entrance Examination for Postgraduates (Kaoyan)](wordbooks/KAOYAN_Wordbook.xlsx) or [phrasal verbs](wordbooks/Phrasal_Verbs_Wordbook.xlsx).
2. At the top of the Import page, select the downloaded `.xlsx`. Leave the name blank to use the filename, keep **英语** (English) selected and click **导入** (Import). When **导入成功** (Import succeeded) appears, open **学词 · Learn**, select the book and a list, and start studying. Open **杀词 · Challenge** to quiz yourself.
3. To add your own words, select an existing Excel, CSV or plain-text list, or turn your study materials into a wordbook with the [author’s guide (Chinese)](docs/Excel生成教程.md) and import it the same way. If you want AI example sentences or Storm cards, add your key in **通用 · General → 设置 · Settings**.

### Study offline and back up your work

Learning, quizzes, notes and exports work offline. The Windows build also includes offline dictionary lookup. AI sends the word, phrase or prompt to the provider you select. Online speech, translation, downloads and update checks use the internet.

Your study data is saved in `%APPDATA%\KTRT` with the Windows installer, or in the checkout’s `data/` folder when running from source. To back up or move your study records, close KTRT and copy that folder. Use **更新 · Update** to check for Windows app updates. For a source checkout, update it through Git.

### Run from source

For v2.4b, macOS users can run KTRT from source. Use Git and Python 3.10 or newer. Run the commands below in PowerShell on Windows or Terminal on macOS. If you downloaded and extracted the source archive instead, skip the first two lines and open a terminal in the folder that contains `launcher.py`.

**Windows**

```powershell
git clone https://github.com/HoweyYang/KTRT.git
cd KTRT
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe launcher.py
```

**macOS**

```bash
git clone https://github.com/HoweyYang/KTRT.git
cd KTRT
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python launcher.py
```

KTRT opens in your browser when the local app is ready. To use offline dictionary lookup with the source version, download the [ECDICT](https://github.com/skywind3000/ECDICT) CSV and place it at `data/ecdict.csv` before launching. The launcher uses the local address `127.0.0.1`, with `8000` as its first choice and another port if it is busy. The Python backend is in `backend/`, the browser interface is in `frontend/static/`, and study data is stored in SQLite.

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

#### 1. Installer sous Windows

1. Téléchargez [`KTRTSetup-lite-2.4b.exe`](https://github.com/HoweyYang/KTRT/releases/download/v2.4b/KTRTSetup-lite-2.4b.exe) sur GitHub ou utilisez le [miroir Hugging Face](https://huggingface.co/spaces/Howey/KTRT/resolve/main/KTRTSetup-lite-2.4b.exe?download=true). L’installateur inclut le dictionnaire hors ligne. Vous pouvez installer et démarrer KTRT sans Python ni clé d’IA.
2. Ouvrez le fichier `.exe`, choisissez la langue de l’installateur et cliquez sur **Suivant**. Vous pouvez conserver le dossier proposé, `%LOCALAPPDATA%\Programs\KTRT`. Cochez l’option de raccourci sur le bureau si vous le souhaitez, puis cliquez sur **Installer**.
3. Sur le dernier écran, laissez cochée l’option de lancement de KTRT et cliquez sur **Terminer**. Ensuite, vous pourrez ouvrir **KTRT** depuis le menu Démarrer ou le raccourci. Au premier lancement, attendez que le dictionnaire hors ligne soit prêt. KTRT s’ouvre alors dans votre navigateur par défaut. Son interface est principalement en chinois simplifié.
4. Si le navigateur ne s’ouvre pas, relancez KTRT depuis le menu Démarrer. Si nécessaire, saisissez `%APPDATA%\KTRT` dans l’Explorateur de fichiers et ouvrez `launcher.log`. Consultez les dernières lignes du démarrage pour savoir si le port a changé, puis ouvrez `http://127.0.0.1:8000` ou remplacez `8000` par le port indiqué.

#### 2. Importer un premier recueil

1. Dans la barre latérale, ouvrez **通用 · General → 导入 · Import**. Téléchargez un recueil sous **词书资源** (Ressources de vocabulaire), ou récupérez-le sur GitHub : [GRE](wordbooks/GRE_Wordbook.xlsx), [IELTS](wordbooks/IELTS_Wordbook.xlsx), [anglais du concours national chinois d’admission en master (Kaoyan)](wordbooks/KAOYAN_Wordbook.xlsx) ou [verbes à particule](wordbooks/Phrasal_Verbs_Wordbook.xlsx).
2. En haut de la page d’import, sélectionnez le fichier `.xlsx` téléchargé. Laissez le nom vide pour reprendre celui du fichier, gardez **英语** (anglais) et cliquez sur **导入** (Importer). Une fois le message **导入成功** (Import réussi) affiché, choisissez le recueil et une série dans **学词 · Learn**. Lancez un quiz dans **杀词 · Challenge**.
3. Pour ajouter vos propres mots, importez une liste Excel, CSV ou texte. Vous pouvez aussi préparer un recueil à partir de vos supports en suivant le [guide de l’auteur (en chinois)](docs/Excel生成教程.md). Pour les exemples générés par IA et les fiches Storm, ajoutez votre clé dans **通用 · General → 设置 · Settings**.

### Réviser hors ligne et sauvegarder ses données

Les fiches, les quiz, les notes et les exports fonctionnent hors ligne. La version Windows comprend aussi un dictionnaire hors ligne. L’IA transmet le mot, l’expression ou votre consigne au service que vous avez choisi. La synthèse vocale en ligne, la traduction, les téléchargements et la recherche de mises à jour utilisent Internet.

Vos données se trouvent dans `%APPDATA%\KTRT` avec l’installateur Windows, ou dans le dossier `data/` du projet avec le code source. Pour les sauvegarder ou les transférer, fermez KTRT puis copiez ce dossier. Sous Windows, recherchez les nouvelles versions dans **更新 · Update**. Si vous utilisez le code source, mettez-le à jour avec Git.

### Lancer depuis le code source

Sous macOS, la v2.4b se lance depuis le code source. Utilisez Git et Python 3.10 ou une version ultérieure. Exécutez les commandes ci-dessous dans PowerShell sous Windows ou dans Terminal sous macOS. Si vous avez téléchargé et extrait l’archive du code source, passez les deux premières lignes et ouvrez un terminal dans le dossier qui contient `launcher.py`.

**Windows**

```powershell
git clone https://github.com/HoweyYang/KTRT.git
cd KTRT
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe launcher.py
```

**macOS**

```bash
git clone https://github.com/HoweyYang/KTRT.git
cd KTRT
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python launcher.py
```

KTRT s’ouvre dans votre navigateur quand l’application locale est prête. Pour utiliser le dictionnaire hors ligne depuis le code source, téléchargez le CSV d’[ECDICT](https://github.com/skywind3000/ECDICT) et placez-le dans `data/ecdict.csv` avant le lancement. KTRT utilise l’adresse locale `127.0.0.1`. Il essaie d’abord le port `8000`, puis en choisit un autre si nécessaire. Le serveur Python se trouve dans `backend/`, l’interface dans `frontend/static/` et les données sont stockées dans SQLite.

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

#### 1. Windows 安装

1. 下载 GitHub 上的 [`KTRTSetup-lite-2.4b.exe`](https://github.com/HoweyYang/KTRT/releases/download/v2.4b/KTRTSetup-lite-2.4b.exe)，也可从 [Hugging Face 镜像](https://huggingface.co/spaces/Howey/KTRT/resolve/main/KTRTSetup-lite-2.4b.exe?download=true)下载同一个文件。安装包内置离线词典，安装和启动都无需 Python 或 AI Key。
2. 双击下载的 `.exe`，选择安装向导语言，点「下一步」。安装位置可保留默认的 `%LOCALAPPDATA%\Programs\KTRT`。如果希望从桌面打开，勾选「创建桌面快捷方式」，再点「安装」。
3. 到最后一页，保留「立即启动 KTRT」勾选并点「完成」。之后可以从开始菜单搜索 **KTRT**，也可以双击桌面快捷方式。第一次启动时等准备窗口完成离线词典初始化，KTRT 会用默认浏览器打开学习页面。
4. 如果浏览器没弹出，先从开始菜单再打开一次 KTRT。仍打不开时，把 `%APPDATA%\KTRT` 粘贴到文件资源管理器的地址栏，打开 `launcher.log`，查看最近一次启动是否提示换了端口。浏览器中打开 `http://127.0.0.1:8000`，如果日志提示换了端口，就把 `8000` 换成日志里的端口。

#### 2. 导入第一本词书

1. 在侧栏展开「通用」，打开「导入」。找到下方「词书资源」，点对应的下载按钮，或者从 GitHub 下载 [GRE](wordbooks/GRE_Wordbook.xlsx)、[雅思](wordbooks/IELTS_Wordbook.xlsx)、[考研英语](wordbooks/KAOYAN_Wordbook.xlsx)或[动词短语](wordbooks/Phrasal_Verbs_Wordbook.xlsx)词书。
2. 回到「导入」页上方，选择刚下载的 `.xlsx` 文件。词书名可留空，程序会用文件名；语言选「英语」，再点「导入」。看到「导入成功」后，打开「学词」，选刚导入的词书和一组单词，就能开始背。想测试掌握情况时，打开「杀词」做四选一。
3. 自己的 Excel、CSV 或纯文本词表也可以直接选文件导入。想从教材、讲义整理新词书，可以用[作者的词书整理方法](docs/Excel生成教程.md)。需要 AI 造句或风暴词卡时，再到「通用 → 设置」填写自己的 API Key。

### 离线使用、备份与更新

背词、闯关、笔记和导出都可以离线用，Windows 安装版还支持离线查词。启用AI时，相关词语或提示会交给你选择的服务商。在线朗读、机翻、资源下载和更新检查需要联网。

学习数据保存在本机。安装版的数据目录是 `%APPDATA%\KTRT`，源码版默认在项目的 `data/` 下。备份或换电脑时，先退出 KTRT，再复制整个数据目录。安装版可在「更新」页检查新版，源码版通过 Git 更新。

### 源码运行

v2.4b 在 macOS 上使用源码运行。先准备 Git 和 Python 3.10 或更新版本。Windows 使用 PowerShell，macOS 使用「终端」。如果是下载并解压了源码压缩包，直接在含 `launcher.py` 的文件夹打开终端，从下面第三行命令开始。

**Windows**

```powershell
git clone https://github.com/HoweyYang/KTRT.git
cd KTRT
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe launcher.py
```

**macOS**

```bash
git clone https://github.com/HoweyYang/KTRT.git
cd KTRT
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python launcher.py
```

本地服务启动后，浏览器会自动打开 KTRT。源码版也可以离线查词，先下载 [ECDICT](https://github.com/skywind3000/ECDICT) 的 CSV，放到 `data/ecdict.csv` 再启动。程序运行在本机地址 `127.0.0.1`，默认尝试 `8000` 端口，占用时会另选端口。Python 后端在 `backend/`，浏览器界面在 `frontend/static/`，学习数据用 SQLite 存储。

### 版本与许可

[v2.4b 发布说明](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b) · [历版发布记录](https://github.com/HoweyYang/KTRT/releases) · [Hugging Face 镜像及开发历程](https://huggingface.co/spaces/Howey/KTRT) · [MIT 许可](LICENSE)
