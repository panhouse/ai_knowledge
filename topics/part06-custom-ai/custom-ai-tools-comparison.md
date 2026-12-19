---
title: カスタムAI機能の比較と使い分け(ChatGPT・Gemini・Microsoft 365 Copilot・Claude)
part: 6
chapter: 第2章 主要ツールでの作り方
tags: [GPTs, プラグイン, Gem, スキル, Skills, エージェントビルダー, Copilot Studio, Claude Projects, ChatGPT Projects, カスタムAI, ツール比較, SKILL.md]
created: 2026-07-30
updated: 2026-12-19
---

# カスタムAI機能の比較と使い分け(ChatGPT・Gemini・Microsoft 365 Copilot・Claude)

## これは何か

「毎回同じ前提を説明してからAIに頼んでいる。会社にはChatGPTもGeminiもCopilotもClaudeもあるが、どれで“自分専用のAI”を作ればいいのか」——カスタムAI機能に手を付けようとした人が最初にぶつかる疑問である。これまでは ChatGPTの**GPTs**、Geminiの**Gem**、Microsoft 365 Copilotの**エージェント(エージェントビルダー/Copilot Studio)**、Claudeの**Projects** が「指示+参照資料を1つのボットとして保存する」同じ発想の4機能として並べられてきた。

**2026年12月時点で、この並びは大きく変わった。** GPTsは2026年12月11日に標準の退役日を迎え、Gemは個人アカウントで2026年12月17日に削除予定(Workspaceは2027年3月1日以降に終了)となり、どちらも後継は「**スキル(skills)**」——タスクの手順書をフォルダ(`SKILL.md`)で持たせ、必要なときに呼び出す・自動で効かせる部品——を中核にした仕組みに置き換わった。Microsoft 365 CopilotとClaudeにも同じ形式のスキルが入り、4社とも「専用ボットを作る」から「**会話の箱(プロジェクト)**」「**呼び出す部品(スキル/プラグイン)**」「**業務を動かすエージェント**」を使い分ける形に移っている。

本ページは、2026年12月時点で**実際に今から作れるもの**だけを横並びにし、「自分の状況ならどれを選ぶか」の判断材料を1ページにまとめる。各ツールの詳しい作成手順・移行手順は、末尾「関連トピック」の各ページを参照してほしい。

## 仕組み・背景

### カスタムAIを構成する3要素は変わらない

どのツールでも、カスタムAIは次の3要素の組み合わせでできている。

1. **指示(システムプロンプト相当)**: 役割・手順・回答ルールを固定で覚えさせる文章
2. **参照資料(ナレッジ)**: PDF・Excel・社内サイトなど、AIに根拠として読ませる情報
3. **共有範囲**: 自分だけで使うか、チームに配るか、組織全体・社外に出すか

変わったのは「3要素をどんな器に入れるか」である。2026年12月時点の器は、大きく3種類に整理できる。

| 器の種類 | 発想 | 呼び出し方 | 該当する機能(2026年12月時点) |
|---|---|---|---|
| **会話の箱(プロジェクト)** | 指示+資料+会話履歴を1つの作業場所にまとめる | その箱の中で会話を始める | ChatGPTのProjects、ClaudeのProjects |
| **呼び出す部品(スキル/プラグイン)** | 特定タスクの手順書(`SKILL.md`)を部品として持たせる | どの会話でも名前を指定、または関係がありそうなときAIが自動で適用 | ChatGPTのプラグイン(Plugins)、Geminiのスキル、Microsoft 365 Copilotのスキル、Claudeのスキル |
| **業務を動かすエージェント** | 指示+社内データ+外部システムとの接続を1つの配布物にする | エージェントを選んで会話/チャネルに組み込む | Microsoft 365 Copilotのエージェント(エージェントビルダー/Copilot Studio) |

スキルという形式は、Anthropicが2025年10月にClaudeへ導入した`SKILL.md`(名前と説明をYAMLで先頭に書いたMarkdownファイル+任意の参照ファイル)が他社に広がったもので、Gemini・Microsoft 365 Copilotの公式ヘルプも同じ`SKILL.md`形式を採用している。スキルという考え方そのものは[AIエージェントのSkills(スキル)機能とは何か](../part11-ai-agents/claude-skills-and-agent-skills-basics.md)を参照。

### 旧来のカスタムボット機能の状況(2026年12月時点)

| 旧機能 | 2026年12月時点の状況 | 後継・移行先 |
|---|---|---|
| **GPTs**(ChatGPT) | 標準の退役日は**2026年12月11日**(全プラン対象)。以降はGPTとそのページにアクセスできない。退役日が**2027年2月28日**になるのは、FedRAMPワークスペースと延長(deferral)が承認された一部のEnterpriseワークスペースだけで、延長されても新規GPTは作れない。過去のGPTとの会話は退役後もチャット履歴で閲覧できる。12月11日以降、画面上での「プラグインへ移行」は延長対象の顧客のみ | **プラグイン(Plugins)**。指示→プラグイン内のスキル、ナレッジ→参照ファイル、接続済みApps→Appsとして移行。Actions・選択モデル・共有設定は引き継がれない。継続的な作業にはProjectsも選択肢 |
| **Gem**(Gemini) | 個人のGoogleアカウント(18歳以上): 2026年11月17日に読み取り専用化、**2026年12月17日に削除**(公式予定)。Workspace(Business・Enterprise・Non-Profit): **2027年3月1日以降**に作成・編集・利用ができなくなり、残ったGemはスキルの下書きへ自動移行。教育機関向けは2027年6月1日以降 | **スキル**(gemini.google.com の「カスタマイズ」→「スキル」) |
| **エージェント**(Microsoft 365 Copilot) | 終了予定なし。エージェントビルダーにもスキル(プレビュー)が追加され、Copilot Chatでは個人用スキルが一般提供 | —(エージェントとスキルを併用) |
| **Projects**(Claude) | 終了予定なし。従来型は「クラシックプロジェクト」と呼ばれるようになり、Claudeが作業を並行スレッドに分ける「新しいプロジェクト(ベータ)」が別に登場 | —(クラシック/新しいプロジェクト、スキルを併用) |

## 使いどころ・使い分け

判断の起点は「①どのツールを会社として使っているか」「②作りたいのは“箱”か“部品”か“エージェント”か」「③誰に配りたいか・外部システムに繋ぐか」の3つである。

| こういう場合は… | 選ぶもの(2026年12月時点) | 理由 |
|---|---|---|
| 「議事録を決まった形式で」「メールを決まった観点で校閲」など、**同じ手順の作業**をどの会話からでも呼び出したい | 使っているツールの**スキル**(ChatGPTはプラグイン) | 4社とも`SKILL.md`形式のスキルに対応。説明文を書いておけば、関係する依頼で自動適用もされる |
| 社内規程・案件資料など**同じ前提・同じ資料**で単発の相談を繰り返したい | **ChatGPTのProjects** または **Claudeのクラシックプロジェクト** | 指示と資料を箱にまとめる発想は旧GPTs/Gemに最も近い。OpenAIのFAQも、継続的な作業に使っていたGPTの移行先としてProjectsを挙げている |
| 調査・資料一式の作成など、**作業が枝分かれする仕事**を並行で進めたい(Claude利用者) | **Claudeの新しいプロジェクト(ベータ)** | コーディネーターが作業をスレッドに分けて並行実行する。ただし共有不可・利用量の消費が速い |
| すでに社内で使っていたGPTが止まった | 延長対象でなければ**画面からの移行はもうできない**。指示文・ナレッジの控えからプラグインまたはProjectsで作り直す | 12月11日以降、ChatGPT画面での「プラグインへ移行」は延長対象の顧客のみ |
| Workspaceアカウントで、まだGemを使っている | 2027年3月まではGemを使えるが、**新しく作るならスキル** | Gemは2027年3月1日以降に終了しスキルの下書きへ自動移行。今作るGemは数か月で移行対象になる |
| SharePoint/OneDriveの社内文書を根拠に答えるボットを、M365環境で手早く作りたい | **エージェントビルダー** | SharePointファイル100件・OneDriveファイル50件などを知識源に指定でき、共有・組織カタログへの申請まで画面で完結 |
| CRM・チケット管理などの業務システムと繋ぎ、承認フローや自動処理までさせたい | **Copilot Studio** | エージェントビルダーは外部サービスと連携するアクションの作成に非対応。コネクタ・ワークフロー・社外チャネルへの公開はCopilot Studio側の機能 |
| 社外の顧客にもWebサイトや電話で使わせたい | **Copilot Studio** | 社内外のユーザーに複数チャネルで公開できる(Copilotクレジットの消費が発生) |
| 不特定多数に一般公開したい | 原則として**新しい選択肢はほぼない**。ChatGPTのプラグイン公開ディレクトリは開発者向けの審査制 | GPTストアは退役とともに使えなくなった。ChatGPTのプラグインを公開ディレクトリに出すには、OpenAI Platformで本人・事業者確認をした上で審査に提出する必要があり、スキルだけのプラグインの公開申請は一部の発行者に限られる |
| 予算をかけず個人で今日から試したい | **Claude**(Freeでもクラシックプロジェクト5個・スキルを利用可)、**Gemini**のスキル(個人アカウントで利用可)、**ChatGPT**のProjects(Freeは1プロジェクト5ファイルまで) | いずれも追加料金なし。Microsoft 365 CopilotはM365の契約が前提 |

## 機能・条件の比較表(2026年12月時点)

### 今から作れる主な器

| 観点 | ChatGPT | Gemini | Microsoft 365 Copilot | Claude |
|---|---|---|---|---|
| 旧来のカスタムボット | GPTs(2026年12月11日に標準退役) | Gem(個人は12月17日削除予定、Workspaceは2027年3月1日以降終了) | エージェント(継続) | Projects(継続、従来型は「クラシック」) |
| 会話の箱 | Projects | (該当なし。資料を根拠に調べる用途はGemini Notebook) | (該当なし) | クラシックプロジェクト/新しいプロジェクト(ベータ) |
| 呼び出す部品 | プラグイン(スキル+Apps等を束ねたもの)。個人スキルはBusiness・Enterprise・Healthcare・Eduで一般提供 | スキル | スキル(Copilot Chatの個人用スキル、エージェントに付けるスキル) | スキル(Free・Pro・Max・Ultra・Team・Enterprise。コード実行の有効化が必要) |
| エージェント | (ChatGPT Work・Workspace Agentsは別機能。[GPTsの作り方と公開設定](gpts-creation-basics.md)参照) | (Gemini Task。[Gemini Task(旧Gemini Spark)の基本](../part03-ai-chat-tools/gemini-spark-basics.md)参照) | エージェントビルダー/Copilot Studio | (新しいプロジェクトのスレッドが近い役割) |

### 機能・条件の比較

| 観点 | ChatGPT(Projects/プラグイン) | Gemini(スキル) | Microsoft 365 Copilot(エージェントビルダー/Copilot Studio) | Claude(Projects/スキル) |
|---|---|---|---|---|
| 作成の条件 | Projects: 全プラン(プランとワークスペース設定による)。プラグイン: 作成・利用の可否はプラン・ワークスペース・ロール・地域で変わる(公式ヘルプにプラン別の一覧なし) | 公式ヘルプの利用条件は「18歳以上」「個人のGoogleアカウント」。WorkspaceはGeminiアプリ・Workspace Studio側とも提供(管理者設定に依存) | エージェントビルダー: Copilot Chatを使えるM365契約で作成可(SharePoint等の社内データを根拠にするにはM365 Copilotライセンスか従量課金の有効化が必要)。Copilot Studio: M365 Copilotライセンス、またはCopilot Studioのライセンス/従量課金 | クラシックプロジェクト: 全プラン(Freeは5個まで)。新しいプロジェクト: Pro・Max・Ultra(順次展開)、Team・Enterprise(オーナーが有効化)。スキル: 全プラン |
| 参照資料の上限 | Projects: 1プロジェクトあたりFree 5ファイル/Go・Plus 25ファイル/Pro・Business・Enterprise・Edu 40ファイル。文書は1ファイル512MB・200万トークンまで | スキル1つにつきファイル合計100MBまで。旧Office形式(.doc/.xls/.ppt)・音声・動画・圧縮ファイルは非対応。同時に有効にできるスキルは100個まで | エージェントビルダー: SharePointファイル100件、OneDriveファイル50件、アップロードファイル20件、公開Webサイト4URL、Teamsのチャット5件・会議5件など。スキルは1エージェント8個・1パッケージ50MBまで | クラシック: 1ファイル30MB、内容の合計がコンテキストに収まる範囲(有料プランは上限に近づくとRAGへ自動切り替えで最大10倍)。新しいプロジェクト: 一度に1,000ファイル・2GB、1ファイル480MBまで |
| 外部システム連携 | プラグインにAppsやMCPサーバーを含められる(Enterpriseでは「MCPを使うプラグインの作成」は既定オフ)。旧GPTのActionsは移行されず作り直し | 公式ヘルプ上、スキルは名前・説明・指示+ファイルで構成(外部APIを呼ぶ設定項目の記載なし) | エージェントビルダーは外部サービス連携アクションの作成に非対応。Copilot Studioはコネクタ・ツール・ワークフロー・MCPに対応 | プロジェクト自体にAPI連携の設定はない(Google Drive・GitHubを資料として追加可能) |
| 共有範囲 | Projects: 「招待した人のみ」/「リンクを知っている全員」(共同編集者はFree 5人・Go/Plus 10人・Pro 100人まで。Business・Enterprise・Eduはグループやワークスペースリンクも可)。プラグイン: Business・Enterpriseで「招待した人のみ」/「リンクを知るワークスペース内の全員」/「ワークスペースのディレクトリに表示」 | 「閲覧者」/「編集者」を指定して共有(Web版のみ)。共有はGoogleドライブ経由で、ドライブの外部共有設定がそのまま効く | エージェントビルダー: 作成直後は自分のみ→「Can edit(所有者)」/「Can chat(利用のみ)」で個別共有、組織全体共有トグル、管理者承認つきで組織カタログ(Agent Storeの「Built by your org」)へ。Copilot Studio: 社内外のユーザーへ複数チャネルで公開 | クラシック: Team・Enterpriseで組織内共有(Can view/Can edit)。新しいプロジェクトは共有不可。スキル: Team・Enterpriseで特定の人(Enterpriseはグループも)に閲覧専用で共有 |
| 一般公開の場 | プラグインの公開ディレクトリ(OpenAI Platformでの本人・事業者確認と審査が必要。スキルのみのプラグインは一部発行者に限定)。GPTストアは退役 | なし | なし(組織カタログが基本。社外向けはCopilot Studioのチャネル公開) | なし |
| 呼び出し方 | Projects: プロジェクト内で会話。プラグイン: 関係があれば自動で使用、または「@プラグイン名」・入力欄の「+」から指定 | 入力欄で「/」(ショートカット更新後は「@」)+スキル名、または自動適用 | エージェント: 左ペインのエージェント一覧から選択。スキル: 明示的に選ぶか自動適用(スキルごとに自動適用のオン/オフ可) | Projects: プロジェクト内で会話。スキル: 関係する依頼で自動適用 |
| 料金の考え方 | プラン料金に含まれる(プランは[ChatGPTのプラン比較](../part03-ai-chat-tools/chatgpt-plan-comparison.md)) | 追加料金なし(公式ヘルプの利用条件に有料プランは含まれない) | M365 Copilotライセンス保有者が社内でエージェントを使う分の一部(従来型回答・生成回答・Microsoft Graphによる社内データ検索)は課金されない。社外公開・従量課金ではCopilotクレジットを消費 | プラン料金に含まれる(新しいプロジェクトは利用量の消費が速い) |

(Microsoft 365 Copilotのライセンス名称は再編が続いており、Microsoft Learnの文書にも「Microsoft 365 Copilot」「Microsoft Copilot」の両表記がある。Copilot Chatの個人用スキルは「Microsoft Copilot (Premium)」の利用者のみで、「Copilot Chat (Basic)」の利用者は使えないと案内されている)

## 実務での使い方

### 4ツールで使い回せる「スキル型」の指示文テンプレート

指示文は、どのツールでも「名前・説明・指示」の3点セットで書いておくと使い回しやすい。スキルではAIが**名前と説明だけを見て**使うかどうかを判断するため、説明文に「何をするか」と「どういうときに使うか」を書くのがポイントになる(Geminiの公式ヘルプは説明を1,024文字以内、Microsoftの公式ドキュメントも説明は1〜1,024文字・名前は英小文字・数字・ハイフンで64文字以内と案内している)。プロジェクトやエージェントに貼る場合は「指示」部分だけを使えばよい。

```
---
name: answer-expense-rules
description: 経費精算ルールに関する質問に、添付の社内規程を根拠に答える。経費の可否・上限額・申請期限・必要書類を聞かれたときに使う。
---

## 私について
[この指示を使う想定ユーザー。例: "中小企業の経理担当者"]

## 会社・業務について
[前提となる会社・業務の背景。例: "従業員50名の製造業。経費精算は月末締め"]

## 手順
1. 質問に該当する規程の条文を、添付ファイルから探す
2. 条文の内容をもとに、結論→理由の順で答える
3. 回答の最後に、根拠にした規程の項番を示す

## 回答のルール
- 添付の規程に書かれていないことは、推測せず「規程に記載がありません」と答える
- 金額・期限は条文の表記をそのまま使う

## 情報が足りないとき
- 支出の種類や金額が分からない場合は、回答の前に一度だけ確認する
```

`---`で囲んだ先頭部分(YAMLフロントマター)まで含めて`SKILL.md`として保存すれば、Claude・Microsoft 365 Copilot(Copilot Chatの「Plugins」→「Add」→「Upload」)・Gemini(Web版・Mac版でのアップロード)に取り込める形になる。

### 指示・資料を入れる欄の対応(2026年12月時点)

| 欄 | ChatGPT | Gemini | Microsoft 365 Copilot | Claude |
|---|---|---|---|---|
| 箱の指示欄 | Projectsの「Project settings」→「Instructions」(グローバルのカスタム指示より優先) | — | エージェントの「Configure(構成)」タブの指示 | プロジェクト画面の「Set project instructions」(新しいプロジェクトは歯車→「Project settings → General → Project instructions」、最大16,000文字) |
| 部品(スキル)の作成 | サイドバー「プラグイン(Plugins)」の「追加(+)」でPlugin Creatorと会話、または「@plugin-creator」 | サイドバー「カスタマイズ」→「スキル」→「作成」(「Geminiで作成」/「手動で作成」) | Copilot Chatの「Plugins」→「Add」→「New skill」(Outlook・Teamsでは「Cowork」に切り替えてから)。エージェントには「Configure」タブの「Skills」→「Add」 | サイドバー「Plugins」(claude.ai/plugins)→「Add」→「Upload plugin」でスキルのZIPをアップロード(事前に「Settings → Capabilities」で「Code execution and file creation」をオン) |
| 資料の追加 | プロジェクトにファイルを追加(同時アップロードは10ファイルまで) | スキルにファイルを添付 | 「Knowledge」で検索/URL入力/クラウドファイル選択/アップロード | プロジェクト画面右側の「+」(新しいプロジェクトは「Context」) |

### 作成画面への入り口(2026年12月時点)

| 作りたいもの | 入り口 |
|---|---|
| ChatGPTのProjects | サイドバーの「Projects」にカーソルを合わせ「+(New project)」→名前を入力→「Create project」 |
| ChatGPTのプラグイン | サイドバー「プラグイン(Plugins)」→「追加(+)」 |
| Geminiのスキル | gemini.google.com →サイドバー「カスタマイズ」(見当たらなければ「その他」→「カスタマイズ」)→上部「スキル」→「作成」 |
| Gemini(Workspace)で当面Gemを使う | gemini.google.com →画面下部「設定」→「Gem」→「新しいGem」(2027年3月以降は使えなくなる) |
| エージェントビルダー | Microsoft 365 Copilot(microsoft365.com/chat、office.com/chat、Teamsのデスクトップ・Web版)の左ペイン「New agent(新しいエージェント)」。表示が「Agents & Skills」の場合はそこから「New agent」。モバイル版では作成できない |
| Copilot Studio | Copilot Studioにサインインしてエージェントを作成。または、エージェントビルダーで作ったエージェントを「Copilot Studioにコピー」(同期しない別スナップショットになる) |
| Claudeのクラシックプロジェクト | claude.ai 左サイドバー「Projects」→「+ New Project」(「Project coordinator」スイッチが出たらオフ) |
| Claudeの新しいプロジェクト | 左サイドバー「Projects」→「New project」(「Project coordinator」はオンのまま) |

具体的な入力項目・共有設定・移行手順は各ツールの専用ページに画面遷移込みで記載している。本ページでツールと器を決め、詳細は該当ページを見る、という使い方を想定している。

### GPTs・Gemからの移行チェックリスト(2026年12月時点)

1. **棚卸し**: 業務で使っていたGPT・Gemを一覧にし、それぞれ「同じ手順の作業(→スキル/プラグイン)」「同じ資料で相談(→プロジェクト)」「外部システム連携あり(→プラグイン+App/MCP、またはCopilot Studio)」に分類する
2. **原本の確保**: 指示文・ナレッジファイルを手元に保存する。Gemの自動移行ではファイル合計100MB超の分や旧Office形式・音声・動画・圧縮ファイルが外れ、GPTのプラグイン移行ではActions・モデル設定・共有設定が引き継がれない
3. **説明文の書き直し**: スキルは名前と説明で自動適用が決まるため、「何をするか1〜2文+どういうときに使うか」に書き直す
4. **同じ入力で比較テスト**: よく使う依頼3〜5件を「テスト用の質問セット」にし、移行前後で出力を見比べる(OpenAIも移行後のプラグインは元のGPTと異なる応答をすることがあるとしている)
5. **配り直し**: 移行後のプラグインは非公開で作られ、Geminiのスキルもファイルのアクセス権は別に渡す必要がある。社内マニュアルのリンクも差し替える

### コスト面の意思決定材料(2026年12月時点)

- **追加費用ゼロで始めたいなら**: Claude(Freeでクラシックプロジェクト5個・スキル)、Geminiのスキル(個人アカウント、有料プランは利用条件に含まれない)、ChatGPTのProjects(Freeは1プロジェクト5ファイル)。どれも「まず1つ作って試す」には十分
- **会社がMicrosoft 365を使っているなら**: エージェントビルダーで作るのが最も追加コストが低い。ただしSharePoint等の社内データを根拠にするには、Microsoft 365 Copilotライセンス(Microsoftの価格ページで$30/ユーザー/月)か、テナントでの従量課金(Copilotクレジット)の有効化が必要。中小企業向けのMicrosoft 365 Copilot Businessは通常$21/ユーザー/月で、2026年7月1日〜12月31日の割引期間は年間契約で$18(初年度のみ)
- **社外公開・大量自動化まで見据えるなら**: Copilot Studioで社外向けに公開する場合などはCopilotクレジットを消費する。前払いパックは25,000クレジットで$200/月。月内に使わなかったクレジットは翌月に繰り越されないため、Microsoftの見積もりツール(Copilot Studio agent usage estimator)で事前に試算する
- **Claudeで本格運用するなら**: Pro 月$20、Max 月$100、Ultra 月$200、Team(Standard/Premium席)1席 月$25/$125(年払いで$20/$100)が目安。新しいプロジェクトは複数スレッドが同時に動き、特にProでは利用上限に早く達する(詳細は[Claude(Anthropic)の「プロジェクト」機能の基本](claude-projects-basics.md))

## 注意点・よくある誤解

- **「GPTsで作る」「Gemで作る」はもう前提にできない**: GPTsは2026年12月11日に標準の退役日を迎え、個人アカウントのGemは12月17日に削除予定。研修資料や過去の記事の「GPTsで作ってみよう」は、延長対象の一部Enterpriseワークスペース(2027年2月28日まで)や、Workspaceで残るGem(2027年3月まで)を除き、そのままでは実行できない
- **「法人なら延長される」わけではない**: GPTsの2027年2月28日までの延長は、FedRAMPワークスペースと延長が承認された一部のEnterpriseワークスペースだけ。自組織の期限はワークスペースの個別通知で確認する
- **スキルは「専用ボット」の単純な置き換えではない**: スキルは会話の途中で必要なときに効く部品で、旧GPT/Gemのように「専用の会話を開く」使い方ではない。資料を前提に相談を続けたい用途は、スキルではなくプロジェクト(ChatGPT・Claude)のほうが近い
- **説明文が雑なスキルは効かない/効きすぎる**: 自動適用は名前と説明で判断されるため、説明が空だと自動では使われにくく、広すぎると関係ない会話に割り込む。「どういうときに使うか」で場面を絞る
- **同じ「スキル」「プラグイン」でもツールごとに別物として管理される**: `SKILL.md`という形式は共通でも、上限値・共有方法・対応ファイル形式はツールごとに違う。Geminiでも、GeminiアプリのスキルとWorkspace(サイドパネル・Workspace Studio)のスキルは同期しない
- **共有の意味がツールごとに違う**: Geminiのスキル共有はGoogleドライブの外部共有設定がそのまま効く(ドライブで社外共有を許可していれば社外にも出せる)。エージェントビルダーにアップロードしたファイルは、エージェントを使える人なら誰でもその内容に基づく回答を受け取れる。一方、SharePoint/OneDriveを知識源にした場合は元のファイル権限が適用され、権限のない人の回答には反映されない
- **「Only use specified sources」は完全な遮断ではない**: エージェントビルダーのこの設定は指定した知識源を優先するだけで、一般的なAIの知識をブロックしない。厳密に絞りたい場合はCopilot Studioを使う
- **Claudeの「プロジェクト」は2種類ある**: 新しいプロジェクト(ベータ)は共有できず、共有済みのクラシックプロジェクトは新しいプロジェクトへアップグレードできない。チームで同じ設定を使うならクラシックのまま運用する
- **ツール名・仕組みは再編の最中**: 2026年後半だけでも、GPTs→プラグイン、Gem→スキル、Claudeのプロジェクト再設計、Copilot Studioの実行基盤(harness)の整理が起きている。本ページは2026年12月時点のスナップショットであり、導入時は各ツールの専用ページの更新履歴と公式ヘルプで最新状態を確認する

## 最初の一歩

普段使っているAIツールで「毎回同じ指示を貼っている作業」を1つ選び、上のテンプレートの形(名前・説明・手順)に書き直して、そのツールのスキル(ChatGPTならプラグイン)として1つ登録してみる。登録したら新しい会話で呼び出し、以前と同じ品質の出力になるか確かめる。

## 関連トピック

- [カスタムAIの基礎(共通設計原則)](custom-ai-design-principles.md)
- [GPTsの作り方と公開設定](gpts-creation-basics.md)
- [GPTsのナレッジファイルとアクション連携](gpts-knowledge-and-actions.md)
- [Gem(Geminiのカスタムボット機能)の基本](gemini-gem-feature.md)
- [Microsoft Copilot Studioによるカスタムエージェント作成の基本](copilot-agent-builder-basics.md)
- [Claude(Anthropic)の「プロジェクト」機能の基本](claude-projects-basics.md)
- [Gem・Claude Projects・Copilotエージェントのプロンプトインジェクション対策](custom-ai-cross-tool-prompt-injection-defense.md)
- [AIエージェントのSkills(スキル)機能とは何か](../part11-ai-agents/claude-skills-and-agent-skills-basics.md)
- [ChatGPTの「プロジェクト」機能](../part03-ai-chat-tools/chatgpt-projects-feature.md)
- [主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)](../part03-ai-chat-tools/ai-chat-tools-memory-and-context-comparison.md)
- [Microsoft Copilotの基本](../part03-ai-chat-tools/microsoft-copilot-basics.md)

## 更新履歴

### 2026-12-19: GPTs退役・Gemのスキル移行を受け、「箱・部品・エージェント」の3区分で全面改訂
- **内容**: GPTsの標準退役(2026年12月11日、延長はFedRAMP・承認済みEnterpriseのみ2027年2月28日、12月11日以降の画面移行は延長対象のみ)と、Gemのスキル移行(個人は12月17日削除予定、Workspaceは2027年3月1日以降)を反映し、タイトルを「カスタムAI機能の比較と使い分け」に変更。比較の軸を「会話の箱(ChatGPT/ClaudeのProjects)」「呼び出す部品(プラグイン・スキル)」「エージェント(Microsoft 365 Copilot)」に組み替え、比較表・使い分け表・入り口一覧を全面的に書き直した。ChatGPTのProjects(ファイル上限・共有)とプラグイン(作成・共有・公開ディレクトリの審査)、Microsoft 365 Copilotのエージェントビルダー(知識源の上限、共有ロール、組織カタログ、スキル)・Copilot Chatの個人用スキル・ライセンス別の機能差・Copilot Studioの課金、Claudeのクラシック/新しいプロジェクトとスキルを追加。テンプレートを`SKILL.md`形式に変更し、移行チェックリストを新設。公式で再確認できなかった記述(各社のモデル名、Copilotクレジットの従量単価、エージェントビルダーの旧URL・アプリ統合の経緯、Claude RAG時の「約200万トークン」換算、ChatGPTのプラン料金)は削除
- **出典**: [OpenAI Help Center: Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)、[OpenAI Help Center: Plugins in ChatGPT and Codex](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt-and-codex)、[OpenAI Help Center: Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)、[OpenAI Help Center: Uploading files and audio to ChatGPT](https://help.openai.com/articles/8555545)、[OpenAI Developers: Submit plugins](https://developers.openai.com/plugins/deploy/submission)、[Gemini Apps Help: About the transition from Gems to skills](https://support.google.com/gemini/answer/18560919?hl=en)、[Gemini Apps Help: Create & manage skills for Gemini Apps](https://support.google.com/gemini/answer/17094296?hl=en)、[Gemini Apps Help: Write effective skills for Gemini Apps](https://support.google.com/gemini/answer/17102773?hl=en)、[Google Workspace Updates: Introducing skills in the Gemini app and Workspace, plus what's next for Gems](https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html)、[Microsoft Learn: Choose between Agent Builder and Copilot Studio to build your agent](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/copilot-studio-experience)、[Microsoft Learn: Agent Builder overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder)、[Microsoft Learn: Add knowledge sources to an agent in Agent Builder](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-add-knowledge)、[Microsoft Learn: Share and manage agents built in Agent Builder](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-share-manage-agents)、[Microsoft Learn: Add skills to your declarative agent in Agent Builder](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-add-skills)、[Microsoft Learn: Build Skills for Microsoft 365 Copilot Chat](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/build-copilot-chat-skills)、[Microsoft Learn: Set up your development environment(Agent capabilities and licensing models)](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/prerequisites)、[Microsoft Learn: Harnesses in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/harnesses-overview)、[Microsoft Learn: Standard harness licensing - Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing)、[Microsoft: Copilot Studio pricing](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing/copilot-studio)、[Microsoft: Microsoft 365 Copilot pricing](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing)、[Claude Help Center: Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)、[Claude Help Center: What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)、[Claude Code Docs: Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)、[Anthropic公式: Plans & Pricing](https://claude.com/pricing)、同ディレクトリの gemini-gem-feature.md・claude-projects-basics.md(いずれも2026年12月19日更新)、gpts-creation-basics.md(2026年12月9日更新)と整合

### 2026-09-15: GPTs新規作成の終了・Gem終了報道・料金/モデルを全面的に最新化
- **内容**: GPTsが個人(2026年8月16日〜)・組織(2026年9月25日ごろ〜)ともに新規作成不可となり、完全停止(退役)が2026年12月11日ごろに予定されていることを反映し、「使いどころ・使い分け」「機能・条件の比較表」「コスト面の意思決定材料」「注意点」を全面的に書き換え(「新規に何が作れるか」を最初の判断軸に変更)。Gemが2026年10月20日に終了し後継「Skills」(Gemini Spark)へ移行するという未確認報道(Google公式発表はまだない)を反映。Microsoft側の「Microsoft Copilot」アプリへの統合(2026年8月、copilot.cloud.microsoft)、Copilot StudioのSkills対応・料金体系を最新化。Claude Projectsの現行モデル(Opus 5・Sonnet 5・Haiku 4.5・2026年9月1日にFable 5から更新されたFable 5.1)と料金帯を反映。ChatGPT/Gemini/Microsoft 365 Copilot各プランの料金を2026年9月時点の数値に更新。GPTs/Gem双方の後継候補が「Skills」という共通名称である背景(SKILL.md形式の業界収れん)を新設し、Part 11のSkills解説ページへ相互リンクを追加
- **出典**: [OpenAI Help Center: Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)、[OpenAI: Introducing workspace agents in ChatGPT](https://openai.com/index/introducing-workspace-agents-in-chatgpt/)、[TestingCatalog: Google may retire Gems in October, forcing migration to Skills](https://www.testingcatalog.com/google-may-retire-gems-in-october-forcing-migration-to-skills/)、[Android Authority: Google could retire a free Gemini feature in favor of a paid one](https://www.androidauthority.com/google-retire-gemini-gems-leak-3696240/)、[futurework.blog: Microsoft Copilot app – one app, new name, new icon, new URL!](https://futurework.blog/2026/08/14/microsoft-copilot-app-one-app-new-name-new-icon-new-url/)、[CloudZero: Microsoft Copilot Studio Pricing In 2026](https://www.cloudzero.com/blog/copilot-studio-pricing/)、[MacRumors: Anthropic Launches Claude Fable 5.1 With Lower Costs and Fewer False Positives](https://www.macrumors.com/2026/09/01/anthropic-claude-fable-5-1/)、[theaicareerlab.com: ChatGPT Plans Compared (Sept 2026)](https://theaicareerlab.com/blog/chatgpt-pricing-plans-explained)、同ディレクトリ内の4つの個別ページ(gpts-creation-basics.md/gemini-gem-feature.md/copilot-agent-builder-basics.md/claude-projects-basics.md、いずれも2026年8月19日〜9月13日更新)で裏取り済みの内容を横断編集

### 2026-07-30: 初版執筆
- **内容**: GPTs・Gem・エージェントビルダー/Copilot Studio・Claude Projectsの4ツールを横断比較。作成に必要なプラン・ナレッジ上限・外部API/業務システム連携の可否・公開範囲・料金体系の比較表、使い分けの判断表、4ツール共通で使い回せる指示文テンプレート、作成画面への入り口一覧を整理。各項目は同ディレクトリ内の4つの個別ページ(2026年7月19日〜28日更新)で裏取り済みの内容をもとに横断編集し、ChatGPT Goプランでのカスタム作成可否についてはOpenAI公式ヘルプセンターを根拠とする既存ページの記載(Plus以上が必要)を優先した(一部SEO記事はGoでも作成可能と記載しているが、一次情報での確認が取れないため採用しなかった)
- **出典**: [OpenAI Help Center: Creating and editing GPTs](https://help.openai.com/en/articles/8554397-creating-and-editing-gpts)、[Google公式ヘルプ: Tips for creating custom Gems](https://support.google.com/gemini/answer/15235603?hl=en)、[Microsoft Learn: Choose between Agent Builder in Microsoft 365 Copilot and Copilot Studio](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/copilot-studio-experience)、[Microsoft Tech Community: Meet the new Copilot Studio, rebuilt for more complex multi-step work](https://techcommunity.microsoft.com/blog/copilot-studio-blog/meet-the-new-copilot-studio-rebuilt-for-more-complex-multi-step-work/4526488)、[Claude Help Center: What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)、[Claude Help Center: Retrieval augmented generation (RAG) for projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)、[LumiChats: Claude Projects vs ChatGPT Projects vs Gemini Gems (2026)](https://lumichats.com/blog/claude-projects-vs-chatgpt-projects-vs-gemini-gems-2026)
