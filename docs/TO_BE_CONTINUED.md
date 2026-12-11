# KTRT · To Be Continued

[English](#english) · [简体中文](#简体中文)

## English

**Updated 11 December 2026 · Current release [v2.4b](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b)**

KTRT helps you learn the English vocabulary you need for exams. The next step is to make that process more useful on your own devices. Use your computer to generate examples and explain difficult words, share useful study materials with other learners, and pick up where you left off on another device without signing in.

### What already works

| Release | What changed |
| --- | --- |
| **v1.6–v1.6b** | Storm cards, improved dictionary lookup, study bookmarks, wordbook downloads and in-place editing that writes changes back to Excel. |
| **v2.0a–v2.0d** | The first stable release, Windows updates from inside the app, and safer handling of updates and repeat imports. |
| **v2.1–v2.1b** | Filter a wordbook by part of speech with Mask, then jump from a filtered entry back to the original. |
| **v2.2–v2.3** | The Windows installer bundles ECDICT and expanded references for parts of speech. Import checks flag questionable entries, which you can now correct from the review list. Challenge gained pronunciation and keyboard controls. |
| **v2.4** | Your computer creates and scores four-choice quizzes. Missed words go into a review list. Options let you retry missed words at the end of a round or see consistently correct words later in the round. |
| **v2.4b** | Storm cards include common derivatives. For a phrase like *have a blast*, the card explains *blast* and shows its word family. The key word also appears in the Excel export. |

The desktop app already stores learning records locally. Its AI settings accept a custom endpoint. A built-in local model setup, cross-device sync and community sharing are planned. [All release notes](https://github.com/HoweyYang/KTRT/releases)

### 1. Run KTRT and its AI on your own computer

- Start with two tasks people already use for exam prep. Generate example sentences and explain difficult words or phrases in Storm. Guide users through downloading a model once, connecting it and checking that it works.
- The goal is to run these features on the user’s own CPU or GPU after the model is downloaded, with no account, paid API key or per-request fee. If the model cannot run on the device, keep learning, dictionary lookup and quizzes available.
- Test with real entries from the GRE, IELTS and China’s National Entrance Examination for Postgraduates (Kaoyan). Compare how long an answer takes, how much memory it uses, and how often the output meets the expected format and meaning. Publish the model and hardware used so learners can judge what will run on their computers.

### 2. Improve the way KTRT chooses what to study next

- **Review order.** Try using past mistakes, time since last review and repeated correct answers to decide which words to bring back first. Compare the results with the current Challenge order by looking at retention and the time spent reviewing.
- **Better questions.** Build on the existing part-of-speech matching. Filter misleading options and test whether a learner can tell similar words apart, especially if their Chinese definitions overlap.
- **Reliable wordbooks and explanations.** Use exam lists, local dictionaries and material that can be shared to check spelling, meanings and coverage. Keep track of where information came from. Connect derivatives, common phrases and easily confused words so learners can move between related entries. Start with local lookup and test whether richer search improves results on real examples.

### 3. One-click sync between your own devices

- Start with a computer and phone on the same Wi-Fi or hotspot. Tap **Sync**. One device displays a short-lived PIN and the other enters it. Confirm the pairing and send selected study data directly over an encrypted connection. Reuse the pairing for one-click sync and allow users to remove a paired device.
- Start with progress, favourites, mistakes, bookmarks and notes. Extend to wordbooks and Storm cards once the basic flow is reliable. A transfer relay, a cloud account, a phone number and an email address are unnecessary for this flow. Keep AI keys and provider settings on their original devices.
- Before importing changes, make a local recovery copy. Retrying a transfer should produce the same result as applying it once. Keep both versions of a note if both devices edited it. Verify that interrupted transfers can resume or be retried without losing study records. Both devices need to be on and able to reach each other over the local network.

### 4. Build a study community around shared materials

- Start with materials that people can use right away. Share exam word lists, notes written for others, groups of easily confused words and verified corrections. Let learners preview and import a package into their own copy of KTRT.
- The person sharing chooses the contents. Everyday notes, mistakes and progress stay on the learner’s devices. Give each shared package a source, version and licence so people can check where it came from and whether they can reuse it.
- Use shareable files as the first format. The community can improve the same word list together while each learner keeps their own copy and studies at their own pace.

## 简体中文

**更新于2026年12月11日 · 当前正式版 [v2.4b](https://github.com/HoweyYang/KTRT/releases/tag/v2.4b)**

KTRT 的核心是帮人**为考试学英语单词**。后续围绕备考里每天用得到的事做：用自己电脑生成例句和解释难词，和其他学习者一起完善词书，在电脑和手机之间接着上次的位置背，全程可以免登录。

### 已经实现

| 版本 | 已上线的功能 |
| --- | --- |
| **v1.6–v1.6b** | 风暴词卡、查词改进、学习书签、词书下载，以及在词卡上编辑并回写 Excel。 |
| **v2.0a–v2.0d** | 首个正式版、Windows 应用内更新，以及更新和重复导入时更稳妥地保留学习记录。 |
| **v2.1–v2.1b** | 用「蒙版」按词性筛出定向词书，点词条可以跳回原书。 |
| **v2.2–v2.3** | Windows 安装包内置 ECDICT 离线词典和词性增强资料。导入后能发现可疑词条，并在待确认清单里直接改。杀词增加朗读和键盘操作。 |
| **v2.4** | 四选一在本机出题、判分。答错进入错题本，可选本轮末尾重做错词，或把连续答对的词往后排。 |
| **v2.4b** | 风暴词卡补充常见派生词。查 *have a blast* 时可以看 *blast* 的义项和词族，导出的 Excel 也会写明核心词。 |

桌面版已经在本机保存学习记录，AI 设置也可以填自定义服务地址。内置的本地模型配置流程、多端同步和社群共享仍在规划中。[历版发布记录](https://github.com/HoweyYang/KTRT/releases)

### 一、本地部署和本地模型

- 先把备考常用的两件事跑通：给单词造例句，用风暴词卡解释难词和短语。把下载模型、接入、检查能否使用串成清楚的步骤。
- 目标是模型下载好后直接用自己的 CPU 或显卡运行。这条路径免账号、免付费 API Key、免按次调用费。机器跑不动模型时，背词、离线查词和闯关照常使用。
- 用真正的 GRE、雅思、考研词条做测试，比较首次出结果的时间、内存占用、输出格式和释义是否合格。公开测试用的模型和硬件，让用户能判断自己的电脑是否跑得动。

### 二、让出题和复习更适合备考

- **复习顺序。** 试着用错题次数、距离上次复习的时间、连续答对情况决定先复习谁。和现有杀词顺序对照，看隔一段时间还能记住多少词，以及用掉多少复习时间。
- **选项质量。** 在现有同词性选项规则上继续改，减少容易误判的选项。重点测试释义接近、容易混淆的词，看看题目能不能测出使用上的区别。
- **词书和释义。** 用考试词表、本地词典和有授权的材料核对拼写、释义和覆盖范围，保留来源。把派生词、常见短语和易混词连起来，方便从一个词跳到另一个词。先做好本地查找，再拿真实词条测更丰富的检索有没有用。

### 三、多端共连和一键同步

- 首版先做电脑和手机连同一个 Wi-Fi 或热点。点「同步」，一端显示短时有效的 PIN，另一端输入，两边确认后加密直连。配对完成后可一键同步，也能在本机解除配对。
- 先同步进度、收藏、错题、书签和笔记，跑稳后再扩展到词书与风暴词卡。学习数据直接从一台设备发给另一台，无需中转服务器、云端账号、手机号或邮箱。AI Key 和服务商设置留在各自的设备。
- 合并前先在本机留恢复副本，同一批数据重传也只生效一次。两端都改过同一条笔记就保留两个版本，交给用户选。实测断连后能续传或安全重试，确保不会弄丢学习记录。同步时两台设备需要开着，并能通过本地网络互相连通。

### 四、围绕学习资料做社群

- 从能直接帮人备考的分享做起：考试词单、写给别人看的词条笔记、易混词专题和已核实的勘误。收到分享的人可以先预览，再导入自己的 KTRT。
- 分享者自己选要公开的内容。日常笔记、错题和进度继续留在个人设备。共享资料带来源、版本和许可，方便核对出处和使用范围。
- 第一阶段先做可以互传的资料包。大家可以协作改进一份词书，再各自导入和复习。
