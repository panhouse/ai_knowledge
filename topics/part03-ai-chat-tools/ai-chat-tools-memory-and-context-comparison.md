---
title: 主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)
part: 3
chapter: 第3章 記憶・文脈の管理
tags: [Gemini, Claude, Microsoft Copilot, メモリ機能, プロジェクト機能, パーソナライズ, ツール比較]
created: 2026-07-07
updated: 2026-12-15
---

# 主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)

## これは何か

ChatGPT・Gemini・Claude・Microsoft Copilotを併用していると、「メモリ」「プロジェクト」に相当する機能がツールごとに別の名前・別の画面に隠れていて、どこで何を管理できるのか分からなくなりやすい。ChatGPTのメモリ・プロジェクト機能はそれぞれ「[ChatGPTのメモリ(Memory)機能](chatgpt-memory-feature.md)」「[ChatGPTの「プロジェクト」機能](chatgpt-projects-feature.md)」で詳しく扱っているが、本ページはその続編として、**Gemini・Claude・Microsoft Copilotの記憶・文脈管理機能を横並びで整理する**。複数ツールを使い分けている読者が「この会社の情報はどこまでどのツールに覚えられているのか」「削除したいときにどこを見ればよいか」「別のツールに乗り換えるとき記憶を持っていけるか」を即座に判断できることがゴールである。

## 仕組み・背景

どのツールも、記憶・文脈の仕組みは大きく2種類に分かれる。

- **自動蓄積型の「メモリ」**: ユーザーが指示しなくても、会話の中からAIが「覚えておくと便利」と判断した事実を自動で貯めていき、以降の**別の新しいチャットでも**踏まえて回答する仕組み
- **自分で作る「プロジェクト/ワークスペース」**: 特定の案件・テーマ用に、指示文と参照資料をひとまとめにした箱を自分で作り、その箱の中でだけ効かせる仕組み(ChatGPTのプロジェクト、ClaudeのProjects、CopilotのProjects/Workspacesなど)

この2つは別物であり、多くのツールで併用できる。2026年後半の大きな流れは次の3つである。

1. **「中身が見える・直せる」メモリへの移行**: 各社とも、AIが何を覚えているかを一覧(要約)で表示し、平易な言葉の指示で直せる画面を用意した(ChatGPTのメモリサマリー、ClaudeのTopics一覧、GeminiのMemory summary)
2. **プロジェクト単位の記憶の隔離**: プロジェクトの中の会話を外に持ち出さない設定が各社に入った(ChatGPTの「プロジェクトのみのメモリ」、Claudeの「Use account memory」オフ)
3. **記憶の持ち運び(インポート)**: 他社AIで蓄積した記憶をプロンプト経由で取り込む機能が、ClaudeとGeminiに用意された

以下、Gemini・Claude・Copilotそれぞれの実装を見ていく(いずれも2026年12月時点)。

### Gemini: Personal Intelligence(パーソナルインテリジェンス)配下のメモリ

Geminiの記憶関連機能は名前が変わりやすい。2026年12月時点では、設定画面の「Personal Intelligence(パーソナルインテリジェンス)」に次の要素がまとまっている。

1. **Memory(メモリ、旧称「過去のチャット」)**: 過去の会話から学んだ、ユーザーの興味・関心・進行中のタスクなどを回答に反映する機能。Googleは2026年3月に「過去のチャット(Past chats)」を「メモリ」へ改称すると発表した([Google公式ブログ: Make the switch](https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/))。利用条件は18歳以上・個人のGoogleアカウント・「Gemini アプリ アクティビティ(Keep Activity)」がオンであること。職場・学校アカウントや保護者管理下のアカウントでは使えず、Gemini Liveの音声会話でも使えない([Geminiヘルプ: 過去のチャットの記憶によるパーソナライズ](https://support.google.com/gemini/answer/16598469?hl=en))
2. **Memory summary(メモリの概要)**: 2026年11月に展開が始まった、Geminiが自分について理解している内容をカテゴリー別の箇条書きで表示する画面。下部の入力欄に「話せる言語に◯◯を追加して」「古い電話番号を消して」のように平易な言葉で指示して直せるほか、鉛筆アイコンで直接編集でき、三点メニューの「Memory history」で追加・変更の履歴も見られる。報道時点では米国の英語利用・Google AIの有料プラン加入者が公式の対象で、Web版から順次展開されている([9to5Google: Gemini Memory summary](https://9to5google.com/2026/11/09/google-gemini-memory-summary/))
3. **Saved info(保存済み情報)/指示**: ユーザーが明示的に「覚えておいて」と伝えた事実や、自分で登録した指示の一覧。`gemini.google.com/saved-info` で一覧確認・追加・編集・削除ができる([Geminiヘルプ: 情報の保存と過去のチャットの参照](https://support.google.com/gemini/answer/16413516))
4. **アプリ連携(Personal Intelligence)**: Gmail・カレンダー・写真・ドライブなど、連携を許可したGoogleアプリの中身と会話メモリを組み合わせて回答する仕組み。オプトイン方式で、どのアプリと連携するかはユーザーが個別に選ぶ([Gemini公式: Personal Intelligence](https://gemini.google/overview/personal-intelligence/))

**記憶のインポート**: 2026年3月から、他社AIで蓄積した記憶と、チャット履歴そのものをGeminiに取り込めるようになった。記憶は「設定→Import memory to Gemini」で表示されるプロンプトを他社AIに貼って出力させ、その結果を貼り付けて「Add memory」を押す方式。チャット履歴はChatGPT・Claudeのエクスポート(.zip、1ファイル最大5GB、1日5回まで)をアップロードする。2026年12月時点で、EEA(欧州経済領域)・スイス・英国では利用できず、職場・学校アカウントも対象外。取り込んだチャットはアクティビティに保存され、Googleのサービス改善(生成AIモデルの学習を含む)に使われ得る点に注意([Geminiヘルプ: 他のAIプラットフォームからのインポート](https://support.google.com/gemini/answer/16868299))。

**企業向け**: 上記は個人アカウント向けの機能で、法人には別建ての「Gemini Enterprise」がある。こちらは保存されたメモリ・会話履歴からの学習・プロフィール(役職・業界)を持ち、ユーザーは「設定→Personalization」で個別削除・全削除やオン/オフができる。管理者はGoogle Cloudコンソールの「Gemini Enterprise→アプリ選択→Configurations→Feature Management→Memory and customization」で全ユーザーのメモリをオフにできる(既定はオン)([Google Cloud: Configure personalization and memory](https://docs.cloud.google.com/gemini/enterprise/docs/personalization))。Google Workspace版のGemini機能全般は、管理コンソールから組織単位・組織部門(OU)単位でオン/オフできる([Google Workspace ヘルプ: Gemini機能へのアクセス管理](https://knowledge.workspace.google.com/admin/gemini/manage-access-to-gemini-features-in-workspace-services))。

Geminiには自分で作る役割特化ボット「Gem(ジェム)」もあるが、メモリとは別物であり、詳細は「[Gem(Geminiのカスタムボット機能)の基本](../part06-custom-ai/gemini-gem-feature.md)」に譲る。ChatGPTのプロジェクトやClaudeのProjectsのような「案件ごとに資料と会話を積み上げる箱」に近い役割は、GemやNotebookLM(ノートブック機能)が担う。

### Claude: エントリー型のメモリとプロジェクトメモリ

Anthropicは2025年9月にTeam・Enterprise向けにメモリ機能を提供開始し([Anthropic: Bringing memory to teams](https://www.anthropic.com/news/memory))、2026年3月に無料プランを含む全プランへ広げた。その後、次の2回の大きな変更があった。

- **2026年7月10日**: 1日1回書き直される「1つの要約」だった記憶が、**カテゴリー別に分かれた個別のエントリー(項目)** に変わり、会話の途中でも随時更新されるようになった([Claude changelog: Memory as entries](https://claude.com/changelog/memory-as-entries))
- **2026年8月25日**: メモリが**チャットとクラウド版Coworkの間で共有**されるようになった。チャットで伝えた前提を、Coworkにタスクを任せるときに説明し直さなくてよい。あわせて記憶の一覧は「Topics」として表示され、健康・信条などの**機微な話題は既定で記憶しない**(「Include sensitive topics in memory」をオンにしたときだけ記憶)仕様になった([Claude changelog: Memory across chat and Cowork](https://claude.com/changelog/memory-across-chat-and-cowork))

2026年12月時点の主な仕様は次のとおり([Claudeヘルプ: チャット検索とメモリ](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context))。

- **プラン別の既定値**: Free・Pro・Max・Ultraは既定でオン(Web・デスクトップ・モバイル)。Team・Enterpriseはオーナーが組織設定で可否を決める。**2026年10月31日(太平洋時間)以降に作成された組織**ではメンバーのメモリが既定でオン、それより前の組織では各メンバーが自分でオンにするまでオフ。HIPAA対応組織・公共部門組織などは既定でオフ
- **チャット検索(過去の会話の検索・参照)**: Pro・Max・Ultra・Team・Enterpriseで利用可。「◯◯について前に何を話した?」と聞くと過去の会話を検索して答える
- **記憶されないもの**: Incognito(シークレット)チャット、メモリをオフにして始めたチャット。政府発行のID番号・犯罪歴・金融口座番号・在留資格などは、頼まれても記憶しない
- **削除の扱い**: 会話を削除しても、そこから生まれた記憶は自動では消えない(記憶は個別に削除する)。削除した行は復元用に最大30日保持される
- **Coworkとの関係**: クラウド版Coworkとは記憶を共有するが、ローカルで動かすCoworkセッションはメモリを使わない

**プロジェクトメモリ**: Projects(詳細は「[Claude(Anthropic)の「プロジェクト」機能の基本](../part06-custom-ai/claude-projects-basics.md)」)はそれぞれ専用のメモリを持つ。プロジェクト内では「そのプロジェクトのメモリ+プロジェクト外の通常チャットから作られたアカウントメモリ」が使われ、**他のプロジェクトのメモリは参照されない**。プロジェクトを完全に隔離したい場合は、プロジェクトのページで「Use account memory」をオフにする。「A社案件の話がB社案件のチャットに混ざる」ことを避けたいなら、案件ごとにプロジェクトを分けるのが実質的な情報隔離になる。

**記憶のインポート/エクスポート**: Free〜Enterpriseの全プランで、他社AIの記憶をプロンプト経由で取り込める(Web版・Claude Desktop、実験的機能)。「設定→Your Claude→Start import」で表示されるプロンプトを他社AIで実行し、出力を貼り付けて「Add to memory」を押すと個別のエントリーとして保存される。逆に、メモリ一覧から自分の記憶を書き出してバックアップや他ツールへの移行に使うこともできる。なお、Claudeのメモリは仕事関連の話題に重点を置くため、仕事と無関係な個人的な情報は取り込まれないことがある([Claudeヘルプ: メモリのインポートとエクスポート](https://support.claude.com/en/articles/12123587-importing-and-exporting-your-memory-from-chatgpt-and-other-ai-providers))。

### Microsoft Copilot: Memory & personalization と Projects/Workspaces

本節は、会社・学校アカウントで使うMicrosoft 365 Copilot/Copilot Chatを対象にする(個人向けCopilotとの関係は「[Microsoft Copilotの基本](microsoft-copilot-basics.md)」を参照)。

**メモリの構成**: Copilotのメモリは「カスタム指示(Custom instructions)」「保存されたメモリ(Saved memories)」「チャット履歴から推定した内容(Chat history)」の3種類で、Microsoft 365 Copilotの有料ライセンスがないCopilot Chatユーザーも使える。会社・学校アカウントでは「Chat history & work insights」として、メール・Teamsチャット・会議の文字起こしから得た仕事上の情報も記憶の材料になる(組織のCopilotプランによる)。メモリはWord・Excel・PowerPoint・Outlook・Teams・Edge内のCopilotやCopilotアプリのチャットなどに効くが、Copilot Coworkなどには適用されない([Microsoft サポート: Copilotが記憶する内容のパーソナライズ](https://support.microsoft.com/topic/cba7b79a-c46f-4ca7-b46e-2fa22c563f90))。Microsoft Learnの管理者向け文書では、2026年12月時点でもこの機能は「プレビュー(変更の可能性あり)」と表記されている([Microsoft Learn: Manage Copilot personalization and memory](https://learn.microsoft.com/en-us/microsoft-365/copilot/copilot-personalization-memory))。

**展開時期**: 刷新されたメモリ設定画面の一般提供(GA)は延期が重なり、メッセージセンターの最新版(2026年9月1日更新)では「2026年9月中旬開始・10月下旬完了」の予定とされている([Message Center Archive MC1158329](https://mc.merill.net/message/MC1158329))。

**データの保管と管理者の権限**: 記憶はユーザーのExchangeメールボックス内の隠しフォルダーに保存され、メールと同じセキュリティ・コンプライアンス方針が適用される。管理者は「Enhanced personalization(拡張パーソナライズ)」コントロール(既定オン、Microsoft Graphで設定)でテナント全体やユーザー単位のメモリを止められ、eDiscoveryで記憶データを検索・エクスポート・削除できる。一方で、Purviewの保持ポリシーはメモリには適用されず、メモリ操作は監査ログにも残らない。管理者が「記憶してよい情報の種類」を絞ることもできない([Microsoft Learn: Manage Copilot personalization and memory](https://learn.microsoft.com/en-us/microsoft-365/copilot/copilot-personalization-memory))。

**Projects と Workspaces(旧Copilot Notebooks)**: 2026年10月下旬から段階的に、案件単位で資料と会話をまとめる「Copilot Notebooks」が **「Copilot Workspaces」に改称** され、チーム向けの共有スペースとして作り直された(既存のノートブックは自動でワークスペースに移行し、共有設定も引き継がれる)。あわせて、個人の作業用にチャット・タスク・ファイル・成果物をまとめる **「Projects」** がCopilotアプリのホームに追加された。個人作業はProjects、チーム作業はWorkspacesという使い分けで、ProjectsからWorkspacesへファイルを移して共有することもできる([Microsoft サポート: Copilot NotebooksはCopilot Workspacesに](https://support.microsoft.com/microsoft-365-copilot/copilot-notebooks-to-copilot-workspaces))。さらに、Workspaces内で繰り返し使う指示や作業の好みをセッションをまたいで覚える「ワークスペースメモリ」が2026年11月にパブリックプレビューとなり、GAは2026年12月〜2027年初頭の予定である([Message Center Archive MC1559632](https://mc.merill.net/message/MC1559632))。利用できる機能はライセンスによって異なる。

## 使いどころ・使い分け

4ツールの記憶・文脈管理機能を1つの表にまとめる(2026年12月時点)。

| 観点 | ChatGPT | Gemini | Claude | Microsoft Copilot(職場アカウント) |
|---|---|---|---|---|
| メモリ機能の呼称 | メモリ(保存されたメモリ+チャット履歴の参照。2026年6月に刷新、メモリサマリーで確認) | メモリ(旧「過去のチャット」)+ Memory summary + Saved info + アプリ連携 | メモリ(Topics一覧のエントリー) | メモリ(カスタム指示・保存されたメモリ・チャット履歴) |
| 提供状況 | 刷新版は2026年6月に米国のPlus/Proから先行、Free・Go・他国は順次 | 個人アカウント・18歳以上。Memory summaryは米国の有料プランから順次 | 全プラン。Free〜Ultraは既定オン、Team/Enterpriseは組織設定次第 | Copilot Chatユーザーも利用可。管理者向け文書上はプレビュー表記 |
| プロジェクト系機能 | プロジェクト(既定のメモリ/プロジェクトのみのメモリを切替可) | 該当なし(近いのはGem・NotebookLM) | Projects(プロジェクト専用メモリ、「Use account memory」で隔離可) | Projects(個人)/Workspaces(チーム、旧Notebooks) |
| 確認・削除の場所(個人) | 設定→パーソナライズ→メモリ | 設定→Personal Intelligence(Memory summary)、`gemini.google.com/saved-info` | 設定→Your Claude→「Your memory」の「Manage」 | …(設定その他)→チャット設定→パーソナライズ→保存されたメモリ |
| 他社AIからの記憶インポート | (公式ヘルプで未確認) | あり(記憶+チャット履歴。EEA・英国・スイスは不可) | あり(記憶。全プラン、実験的) | (公式ヘルプで未確認) |
| 組織管理者による制御 | Business/Enterprise/Eduでワークスペース単位に制御 | Workspace管理コンソール/Gemini Enterpriseの「Memory and customization」 | 組織設定→Capabilitiesで組織全体をオン/オフ | Enhanced personalizationコントロール(Graph)、eDiscoveryで検索・削除 |
| 記憶を残さない一時利用 | 一時チャット(開始時にメモリ等を使うか選べる) | 一時チャット(Temporary Chat、約2か月保持・学習には使われない) | Incognitoチャット(全プラン)、チャット単位でメモリをオフ | 一時チャット(Start a new temporary chat) |

判断の目安は次のように整理できる。

- **同じ話を毎回のように繰り返している(自分の役職・好み・進行中の案件など)** → 各ツールのメモリに任せる。ただし「絶対に外してはいけない前提」は、メモリまかせにせずカスタム指示や明示的な指示文で毎回渡す
- **特定の案件・クライアントに関する資料と会話が積み上がっていく** → ChatGPTのプロジェクト、ClaudeのProjects、CopilotのProjects(個人)/Workspaces(チーム)のような「箱」を作る。混線を避けたい案件は、ChatGPTなら「プロジェクトのみのメモリ」、Claudeなら「Use account memory」オフで隔離する。Geminiは同等機能がないため、Gem・NotebookLMで代替する
- **一度きりの質問、または機密情報を含む相談** → メモリを使わない一時チャット・Incognitoを選ぶ
- **ツールを乗り換える/併用を始める** → Claude・Geminiのインポート機能で記憶を移す。ただし移す前に出力内容を読み、機密情報や古い情報を削ってから貼る
- **社内の複数人に同じ設定のAIを配りたい** → メモリではなく、GPTs・Gem・Claude Projects(組織内共有)のような「自分で作る役割特化ボット」を使う

## 実務での使い方

### Geminiでのメモリ管理手順

1. gemini.google.com を開き、画面左下の「設定」をクリック(スマホアプリはメニュー→プロフィール画像)
2. 「Personal Intelligence」を選ぶ(直接 `gemini.google.com/personalization-settings` を開いてもよい)
3. 「Memory」のトグルでオン/オフを切り替える。オフにすると新しい記憶が作られなくなるが、既存の記憶は消えない
4. 「Memory summary」を開くと、覚えている内容がカテゴリー別に表示される。下部の入力欄に修正指示を書くか、鉛筆アイコンで直接編集する(2026年12月時点で順次展開中のため、表示されない場合もある)
5. 自分で登録した情報は `gemini.google.com/saved-info` で一覧・編集・削除する
6. 特定の事実を完全に消したい場合は、それを話したチャット自体も削除する(「Geminiの履歴(Gemini History)」= `myactivity.google.com/product/gemini`、または「最近のチャット」から。旧称「Gemini アプリ アクティビティ」「アクティビティを保存」は2026年11月16日発表の変更で「履歴」と「学習への利用」の2設定に分かれた)。連携アプリ由来の情報は、チャットの削除とアプリ連携の解除の両方が必要([Geminiヘルプ](https://support.google.com/gemini/answer/16598469?hl=en))
7. 記憶に残したくない相談は、チャット一覧から一時チャット(Temporary Chat)を開始する。一時チャットは最近のチャットや履歴に表示されず、パーソナライズにも学習にも使われない。ただし応答・フィードバック処理・安全対策のためアカウントに**約2か月**保持される(履歴をオフにした場合の通常チャットも同じ。以前よく紹介されていた「72時間」は、2026年12月時点の個人向けプライバシーハブには記載がない)([Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961?hl=en))

### Claudeでのメモリ管理手順

1. claude.aiにログインし、画面左下の自分のアカウント名をクリックして「設定(Settings)」を開く
2. 「Your Claude」を選ぶ(直接 `claude.ai/settings/personalization` を開いてもよい。旧レイアウトでは「設定→Memory」)
3. 「Your memory」の横の「Manage」を押すと、記憶がTopics(仕事の役割・人物・コミュニケーションの好み・進行中の案件など)ごとに一覧表示される。項目を読んで編集・削除するか、「Tell Claude what to change or remove」欄に指示を書く(会話中に「この件は忘れて」と伝えるだけでもよい)
4. 新しい記憶を作らせたくないが既存の記憶は残したい場合は「Pause memory」(一時停止中は既存の記憶も使われない)
5. すべて消したい場合は「Reset memory」(プロジェクトメモリを含め完全削除、取り消し不可)
6. 特定の会話だけ記憶させたくない場合は、新規チャットの右上のおばけアイコンで「Incognito chat」を始める(履歴・メモリ・検索のいずれにも残らない)。履歴には残したいが記憶はさせたくない場合は、最初のメッセージを送る前に入力欄の「+」から「Memory」をオフにする
7. 機微な話題(健康・信条など)は既定で記憶されない。記憶させたい場合だけ「Include sensitive topics in memory」をオンにする

他社AIから記憶を移す場合のコピペ用手順(Claude側で表示されるプロンプトを使うのが基本)。

```
(Claudeの「設定→Your Claude→Start import」に表示されるプロンプトを、ChatGPTやGeminiに貼る)
→ 出力された記憶の一覧から、機密情報・古い情報を削る
→ Claudeの入力欄に貼り付けて「Add to memory」
→ 「See what Claude learned about you」で取り込まれた内容を確認する
```

確認用のプロンプト。

```
私についてどんなことを覚えているか、カテゴリー別に一覧で教えてください。
```

```
〇〇の件はプロジェクトが終了したので、その記憶は削除してください。
```

Team/Enterpriseのオーナーは「組織設定→Capabilities」でメモリを組織全体でオン/オフできる。組織でオフにすると全員の記憶が止まり、メンバーは自分で再開できない(既存の記憶は保持されるが、その間はメンバーも閲覧・削除できない)。オーナーが個々のメンバーの記憶を閲覧・編集することはできない。

### Microsoft Copilotでのメモリ管理手順(職場・学校アカウント)

1. Copilot Chatを開き、Microsoft 365アカウントでサインインする
2. 右上の「…(設定その他)」→「チャット設定(Chat settings)」→「パーソナライズ(Personalization)」を選ぶ
3. 「保存されたメモリ(Saved memories)」タイルの「保存されたメモリを管理」から、各項目の「削除」または「すべてのメモリを削除」を選ぶ。同じ画面のトグルで保存自体をオフにできる(オフにしても保存済みの記憶は自動では消えない)([Microsoft サポート: Copilotのメモリを管理する](https://support.microsoft.com/topic/b3231eae-9e60-4b3c-ac58-81fddbe56279))
4. 過去のチャットからの推定をまとめて消したい場合は「チャット履歴(Chat history & work insights)」のトグルをオフにする。30日以内にオンに戻すと復元される
5. 記憶を使わず履歴にも残さない場合は、右上の「新しい一時チャットを開始(Start a new temporary chat)」を使う。ただし組織の保持ポリシーによってデータが保持され、管理者がアクセスできる場合がある([Microsoft サポート](https://support.microsoft.com/topic/cba7b79a-c46f-4ca7-b46e-2fa22c563f90))

確認用のプロンプト。

```
私について何を知っていますか。
```

```
このことは覚えておいてください:毎週月曜の朝に週次レポートのたたき台を作成する担当です。
```

案件単位で資料と会話をまとめたい場合は、メモリではなくCopilotアプリの「Projects」(個人作業)または「Workspaces」(チーム作業、旧Notebooks)を使う。画面は順次切り替わっているため、手元のアプリで「Notebooks」と表示されている場合は移行前の状態である。

## 注意点・よくある誤解

- **メモリは「案件をまたいで漏れる」前提で使う**: いったんメモリに保存された情報は、無関係な新規チャットにも自動的に読み込まれ得る。Claudeでは2026年8月以降、チャットの記憶がクラウド版Coworkのタスクにも引き継がれる。取引先名や未公表の内部情報は雑談で触れただけでも記憶される可能性があるため、機密性の高い相談は一時チャット・Incognitoを使い、案件はプロジェクト単位で隔離する
- **メモリが古くなると回答がずれる**: 異動・担当変更・プロジェクト終了後に古い記憶が残り、実態と合わない前提で回答が返ってくることがある。各社とも記憶の一覧(要約)画面を用意したので、四半期に一度などタイミングを決めて見直す。Claude(Pro以上)には関連メモの統合・重複の整理・古い行の「History」見出しへの移動を行うバックグラウンド処理があるが、新しい事実を足すわけではない
- **会話を消しても記憶は消えないことが多い**: Claude・Copilotでは、会話を削除してもそこから作られた記憶は自動では消えない。逆にGeminiは、特定の事実を消すにはそれを話したチャットの削除が必要になる。完全に痕跡を消したい場合は「記憶」と「チャット履歴」の両方を確認する
- **記憶のインポートは「丸ごと移す」ものではない**: Claude・Geminiのインポートは、他社AIに記憶を書き出させたテキストを貼り付ける方式で、すべてが取り込まれる保証はない(Claudeは仕事に関係しない個人情報を取り込まないことがある)。貼り付ける前に、社外秘や他人の個人情報が含まれていないかを必ず確認する。Geminiに取り込んだチャットはGoogleのサービス改善に使われ得る
- **地域・アカウント種別で挙動が異なる**: Geminiのメモリ・インポートは個人アカウント(18歳以上)限定で、インポートはEEA・英国・スイスでは使えない(2026年12月時点)。Memory summaryも米国から順次展開中。海外拠点や社用アカウントのメンバーと同じ画面になっていると思い込まない
- **法人プランでは管理者の設定が優先される**: Claude Team/Enterprise、Gemini Enterprise/Google Workspace、Microsoft 365のいずれも、管理者が組織単位でメモリを止められる。会社アカウントで「メモリが効かない」場合は、個人設定ではなく管理者側の設定を確認する。Claudeは組織の作成日(2026年10月31日の前後)で既定値が違う点にも注意
- **Copilotのメモリは社内の保持ポリシーの外にある**: Purviewで「チャットは3か月で削除」と設定していても、Copilotのメモリは削除されない。情報管理規程を作る際は、メモリを別枠で扱う(管理者はeDiscoveryで検索・削除できる)
- **CopilotのNotebooksは名前が変わった**: 社内マニュアルに「Copilot Notebooks」と書いている場合は「Workspaces(チーム)」「Projects(個人)」に更新する

## 最初の一歩

普段使っているGemini・Claude・Copilotのいずれか1つで記憶の一覧画面(GeminiはPersonal Intelligence、Claudeは設定→Your Claude、Copilotはチャット設定→パーソナライズ)を開き、業務上の機密情報や実態と合わなくなった項目がないか確認して、あれば1件削除してみる。

## 関連トピック

- [ChatGPTのメモリ(Memory)機能](chatgpt-memory-feature.md)
- [ChatGPTの「プロジェクト」機能](chatgpt-projects-feature.md)
- [Google Geminiの基本](google-gemini-basics.md)
- [Claude(Anthropic)の基本](claude-basics.md)
- [Microsoft Copilotの基本](microsoft-copilot-basics.md)
- [Gem(Geminiのカスタムボット機能)の基本](../part06-custom-ai/gemini-gem-feature.md)
- [Claude(Anthropic)の「プロジェクト」機能の基本](../part06-custom-ai/claude-projects-basics.md)
- [Gemini・Claude・Copilotの初期設定とデータ利用オプトアウト比較](ai-chat-tools-privacy-and-setup-comparison.md)

## 更新履歴

### 2026-12-15: Geminiの一時チャット保持期間と履歴設定の名称を訂正
- **内容**: Geminiの一時チャットの保持を「最大72時間」から「約2か月(学習には使われない)」に訂正し、チャット削除の場所を旧称「Gemini アプリ アクティビティ」から2026年11月16日発表の変更後の「Geminiの履歴」に更新
- **出典**: [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961?hl=en)、[Google Blog: Updated controls for Gemini chat history](https://blog.google/innovation-and-ai/products/gemini-app/updated-controls/)

### 2026-12-06: 主要ツールのメモリ・プロジェクト機能の節を最新化
- **内容**: 2026年8月以降の各社の変更を反映。Geminiは設定画面の「Personal Intelligence」への集約、Memory summary(2026年11月〜、米国の有料プランから順次)、他社AIからの記憶・チャット履歴インポート(EEA・英国・スイスは対象外)、一時チャット、Gemini Enterpriseの管理設定パスを追記。Claudeは設定パス「設定→Your Claude」とTopics一覧、チャット・Cowork間のメモリ共有(2026年8月25日)、機微な話題の既定除外、プロジェクトの「Use account memory」、Team/Enterpriseの既定値(2026年10月31日以降作成の組織は既定オン)、記憶のインポート/エクスポートを反映し、公式で確認できなかった「Reflect」の記述を削除。CopilotはメモリGAの予定が2026年9月中旬〜10月下旬に再延期されたこと、設定パス(チャット設定→パーソナライズ)、一時チャット、Exchange保存・Purview保持ポリシー対象外などの管理面、Copilot NotebooksのWorkspaces改称とProjects追加(2026年10月下旬〜)、ワークスペースメモリ(2026年11月プレビュー)を反映。旧Notebooksのライセンス条件など現行の公式情報で確認できない記述は削除。ChatGPTはプロジェクトのみのメモリ切替(2026年8月14日)と一時チャットのパーソナライズ選択(2026年8月27日)を比較表に反映
- **出典**: [Geminiヘルプ: Get personalization with memory of your past Gemini chats](https://support.google.com/gemini/answer/16598469?hl=en)、[Geminiヘルプ: Save info and reference past chats in Gemini Apps](https://support.google.com/gemini/answer/16413516)、[Geminiヘルプ: Import from other AI platforms to Gemini Apps](https://support.google.com/gemini/answer/16868299)、[Google公式ブログ: Make the switch: Bring your AI memories and chat history to Gemini](https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/)、[Google公式ブログ: Gemini adds Temporary Chats and new personalization features](https://blog.google/products/gemini/temporary-chats-privacy-controls/)、[9to5Google: Google Gemini Memory summary](https://9to5google.com/2026/11/09/google-gemini-memory-summary/)、[Google Cloud: Configure personalization and memory (Gemini Enterprise)](https://docs.cloud.google.com/gemini/enterprise/docs/personalization)、[Claude changelog: Claude's memory is now a set of entries, not a daily summary](https://claude.com/changelog/memory-as-entries)、[Claude changelog: Memory now works across chat and Cowork](https://claude.com/changelog/memory-across-chat-and-cowork)、[Claude Help Center: Use Claude's chat search and memory to build on previous context](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)、[Claude Help Center: Importing and exporting your memory from ChatGPT and other AI providers](https://support.claude.com/en/articles/12123587-importing-and-exporting-your-memory-from-chatgpt-and-other-ai-providers)、[Microsoft Learn: Manage Copilot personalization and memory](https://learn.microsoft.com/en-us/microsoft-365/copilot/copilot-personalization-memory)、[Microsoft サポート: Manage memory in Microsoft Copilot](https://support.microsoft.com/topic/b3231eae-9e60-4b3c-ac58-81fddbe56279)、[Microsoft サポート: Get started with personalizing what Microsoft Copilot remembers](https://support.microsoft.com/topic/cba7b79a-c46f-4ca7-b46e-2fa22c563f90)、[Microsoft サポート: Copilot Notebooks is now Copilot Workspaces](https://support.microsoft.com/microsoft-365-copilot/copilot-notebooks-to-copilot-workspaces)、[Message Center Archive: MC1158329](https://mc.merill.net/message/MC1158329)、[Message Center Archive: MC1559632](https://mc.merill.net/message/MC1559632)、[OpenAI Help Center: ChatGPT Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)、[OpenAI Help Center: Memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq)

### 2026-08-03: Gemini・Claude・Copilotの記憶機能の最新動向を反映して最新化
- **内容**: 各社の2026年4月〜7月の変更を反映。Geminiは4月に米国外(EEA・英国・スイスを除く)へPersonal Intelligenceを拡大した後、5月以降はEEA・英国・スイスにも順次展開が始まったことを追記。Claudeは2026年7月9〜10日に、24時間ごとの単一要約だったメモリを「カテゴリー別の個別項目をリアルタイムに作成・編集・削除できる」方式へ刷新したこと、および月次利用傾向を振り返る新機能「Reflect」(ベータ)を追加。Microsoft Copilotは、メモリ設定のGA完了が5月予定から7月にずれ込んだこと、Copilot Notebooksが2026年7月にGAし、Microsoft 365 Copilotのフルライセンスがなくても軽量な「Copilot Chat(Basic)」等でも使えるようになったこと(ノートブック新規作成にはSharePoint/OneDriveライセンスが必要)を追記。あわせて比較表・手順・注意点の記述を上記に整合させ、参考としてChatGPTの記憶合成エンジン刷新「Dreaming」(2026年6月)にも触れた
- **出典**: [9to5Google: Gemini app starts rolling out Personal Intelligence globally](https://9to5google.com/2026/04/14/gemini-personal-intelligence-global/)、[NPowerUser: Gemini Personal Intelligence Rolls Out in Europe](https://nokiapoweruser.com/gemini-personal-intelligence-europe-rollout/)、[LumiChats: Claude Memory 2026 - What It Stores & How to Delete It](https://lumichats.com/blog/claude-memory-2026-complete-guide-how-to-use)、[eWeek: Anthropic Reflect Links Claude Memory to a New AI Usage Recap](https://www.eweek.com/news/anthropic-reflect-claude-memory/)、[Microsoft Support: Get started with Microsoft 365 Copilot Notebooks](https://support.microsoft.com/en-us/microsoft-365-copilot/get-started-with-microsoft-365-copilot-notebooks)、[Microsoft 365 Message Center Archive: MC1384425](https://mc.merill.net/message/MC1384425)、[OpenAI: Dreaming — Better memory for a more helpful ChatGPT](https://openai.com/index/chatgpt-memory-dreaming/)

### 2026-07-07: 初版執筆
- **内容**: ChatGPT以外の主要AIチャットツール(Gemini・Claude・Microsoft Copilot)のメモリ・プロジェクト系機能を横断比較。Geminiのメモリ/Saved info/Personal Intelligenceの3層構造とGem・Workspace管理者権限との関係、ClaudeのMemory機能(2025年9月Team/Enterprise展開、2026年3月全プラン展開)とProjectsとの記憶の階層関係、Microsoft CopilotのMemory & personalizationとCopilot Notebooks(旧Pages)の違いを整理。メモリ機能の有無・呼称/プロジェクト系機能の呼称/管理削除方法/組織管理者による制御可否の比較表、画面の場所まで書いた管理手順、コピペ確認プロンプトを収録
- **出典**: [Claude Help Center: Use Claude's chat search and memory to build on previous context](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)、[Anthropic: Bringing memory to teams](https://www.anthropic.com/news/memory)、[Gemini公式: Personal Intelligence](https://gemini.google/overview/personal-intelligence/)、[Android Authority: Gemini gets personal as Google rolls out a big memory upgrade](https://www.androidauthority.com/google-gemini-personal-intelligence-rollout-3632287/)、[Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961?hl=en)、[Google Cloud: Configure personalization and memory (Gemini Enterprise)](https://docs.cloud.google.com/gemini/enterprise/docs/configure-personalization)、[Google Workspace ヘルプ: Manage access to Gemini features in Workspace services](https://knowledge.workspace.google.com/admin/gemini/manage-access-to-gemini-features-in-workspace-services)、[Microsoft Learn: Manage Copilot personalization and memory](https://learn.microsoft.com/en-us/microsoft-365/copilot/copilot-personalization-memory)、[Microsoft 365 Message Center Archive: MC1158329](https://mc.merill.net/message/MC1158329)、[Microsoft Support: How Microsoft 365 Copilot Notebooks works](https://support.microsoft.com/en-us/microsoft-365-copilot/how-microsoft-365-copilot-notebooks-works)
