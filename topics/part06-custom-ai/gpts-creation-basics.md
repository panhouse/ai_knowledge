---
title: GPTsの作り方と公開設定
part: 6
chapter: 第2章 主要ツールでの作り方
tags: [GPTs, ChatGPT, カスタムGPT, GPT Builder]
created: 2026-07-04
updated: 2026-12-09
---

# GPTsの作り方と公開設定

## これは何か

GPTs(カスタムGPT)は、特定の業務や役割に特化させたChatGPTを、プログラミングなしで作れる機能である。毎回同じ前提説明や参照資料をコピペしてから質問している人は、その手間をGPTsに1度設定してしまえば、以降はワンクリックで使い回せるようになる。

**GPTsは2026年12月11日に全プランで退役(動作停止)する予定であり、後継は「Plugins(プラグイン)」である(2026年12月時点)。**
OpenAIは2026年9月11日に全プランでのGPTs廃止とPluginsへの移行を発表し、個人プラン(Free/Go/Plus/Pro)・
Enterpriseワークスペースとも**新規GPTの作成はすでに終了している**。退役日以降はGPTとそのページにアクセスできなくなるため、
業務でGPTを使っている場合は本ページの作成手順ではなく、後述の「GPTsの退役とPluginsへの移行手順」を先に読み、
退役日までに「プラグインへ移行」を済ませること。以下の作成手順・設定項目は、移行前に既存GPTの中身を確認・棚卸しするための参考として残している。

## 仕組み・背景

(以下は新規作成が可能だった当時の仕様)GPTsの作成・編集には有料プラン(Plus/Pro/Business/Enterprise)が必要で、**FreeプランとGoプランでは作成できない**(他ユーザーが公開したGPTsの利用のみ可能)。「Go」はFreeより利用上限を引き上げた個人向けの安価プラン(2026年1月に日本を含む170カ国以上に展開)だが、GPTs作成のような高度機能はPlus以上でのみ解放される点に注意する。なお法人向けの「Team」プランは2025年8月に「Business」へ名称統合されており、現在は別プランとして存在しない。作成・編集はWebブラウザ版(chatgpt.com)限定で、モバイルアプリでは利用のみできる。

GPTを作る画面(GPT Builder)には2つのモードがある。

- **作成(Create)モード**: GPT Builderとの対話形式で目的やキャラクターを伝えると、Builderが自動でInstructions(指示文)や名前を組み立ててくれる。ただしこれはあくまで叩き台で、業務で使えるレベルにするにはConfigureモードでの手動調整がほぼ必須
- **構成(Configure)モード**: 名前・指示・ナレッジファイルなどの各項目を直接フォーム入力する詳細設定モード

## 使いどころ・使い分け

| 目的 | 使う機能 |
|---|---|
| 手早く試作したい | Createモードで対話しながら作成 |
| 社内資料を読ませて細かく調整したい | Configureモードで直接設定 |
| 社内限定で複数人に使わせたい | Business/Enterpriseワークスペースの共有機能 |
| 一般公開してGPTストアに掲載したい | 公開範囲を「誰でも」に設定し、ビルダープロフィールを公開設定にする |
| ひとりで長時間かかる作業(資料作成・調査など)をAIに丸ごと任せて完成品を受け取りたい | GPTsではなく「ChatGPT Work」(旧エージェントモードの後継、後述)を使う |
| 組織全体でSlack・Salesforce等の外部ツールと連携し、スケジュール実行や常時稼働のエージェントを組みたい | GPTsではなく「Workspace Agents」(Business/Enterprise/Edu/Teachers向け、後述)を検討する |

## 実務での使い方

### 作成手順(廃止前の仕様。既存GPTの理解・編集の参考として掲載)

**新規GPTの作成は全プランで終了している(2026年12月時点)。** 以下は廃止前の手順であり、
既存GPTの設定内容(指示・ナレッジ・Actions)を移行前に棚卸しする際の画面構成の参考として残している。
新しく作りたい場合は「GPTsの退役とPluginsへの移行手順」を参照する。

1. ChatGPT(Web版)にログインし、左サイドバーの「GPTを探す」をクリック
2. GPTストア画面右上の「＋作成する」をクリックするとGPT Builderが開く
3. Configureタブで以下の項目を設定する

| 項目 | 内容 |
|---|---|
| アイコン | 画像アップロードまたは画像生成AIで生成 |
| 名前 | 用途が一目で分かる短い名称(20文字以内が目安) |
| 説明 | GPTストア等の一覧に表示される概要文 |
| 指示(Instructions) | 振る舞い・応答スタイル・避けるべきことを定義するシステムプロンプト相当。全会話に適用される |
| 会話のきっかけ | ユーザーが最初に送る質問例(最大4つ) |
| ナレッジ | PDF・Excel等の参照ファイルをアップロード。**上限は最大20ファイル、1ファイルあたり512MBまで**(テキスト・文書系ファイルは1ファイルあたり約200万トークンが上限) |
| Capabilities | Web検索、画像生成、コードインタープリター&データ分析、**Canvas**(下書き・構造化された長文コンテンツをGPT利用者が編集できる機能)、**Apps**(旧称Connectors。Google Drive・Gmail・SharePointなどOpenAIが承認した外部サービスとの連携)のオン/オフ。Canvasは新規作成GPTではデフォルトON、既存GPTはOFFなので必要なら手動で有効化する |
| Actions | OpenAPIスキーマを使って独自の外部APIを呼び出させる機能。認証設定も含む。**AppsとActionsは同時には有効化できず、どちらか一方を選ぶ仕様**になっている(定型的な社外SaaS連携ならApps、自社独自APIを叩かせたいならActions、という使い分けが目安) |

2026年7月にGPT-5.6ファミリー(Sol/Terra/Luna)が投入されて以降、GPT Builderでもこの基盤モデルを選べる設定項目のロールアウトが進んでいる(Capabilitiesの組み合わせによって選べるモデルが変わり、表示されない場合は未展開のアカウント)。なお、Pro相当の深い推論(GPT-5.6 Sol等をPro modeで動かす場合)ではCanvas・Apps・画像生成が無効になる制約があるため、**Canvasを使わせたいGPTでは通常モードの実行モデルを選ぶ**。

### コピペで使える指示欄のテンプレート例

```
## 私について
[このGPTを使う想定ユーザー像。例: "中小企業の経理担当者"]

## 会社について
[前提となる会社・業務の背景。例: "従業員50名の製造業。経費精算は月末締め"]

## このGPTの役割
[何をしてほしいか。例: "経費精算ルールに関する質問に、添付の社内規程を根拠に答える"]

## 回答のルール
- 添付のナレッジファイルに書かれていないことは、推測せず「規程に記載がありません」と答える
- 回答の最後に、根拠にした規程の項番を示す
```

### 公開範囲の設定

編集画面右上の「保存」を押すと公開範囲を選べる。

| 選択肢 | 対象 |
|---|---|
| 自分のみ | 個人利用限定 |
| リンクを知っている人のみ | 特定のチーム・クライアントへの限定共有 |
| 誰でも(GPTストアに公開) | 一般公開。GPTストアに掲載できるのはこの設定のみ |

Business/Enterpriseのワークスペースでは、上記に加えて「共有」ボタンからワークスペース内のユーザー・グループを検索して個別共有したり、「リンクを持っているワークスペース全員」に社内限定公開したりできる。

GPTストアに一般公開する場合は、事前に設定の「ビルダープロフィール」で本名または独自ドメインのどちらかを公開設定にする必要がある(「自分のみ」「リンクを知っている人のみ」の場合は不要)。

なお、GPTストアの収益分配プログラム(利用状況に応じてビルダーに支払いが発生する仕組み)は、2026年8月時点でも米国拠点のビルダーを中心とした招待制の限定パイロットにとどまり、新規募集は行われていない。「公開すれば誰でも収益化できる」わけではない点に注意する。

### 他ツールでの類似機能

| 概念 | ChatGPT | Gemini | Microsoft 365 Copilot |
|---|---|---|---|
| カスタムAI作成機能 | GPTs(GPT Builder) | Gem | エージェントビルダー(より高度な構築はCopilot Studio) |

### GPTsの退役とPluginsへの移行手順(2026年12月時点)

**OpenAIは2026年9月11日にGPTsを全プランで廃止し、後継の「Plugins」へ移行すると発表した。** 公式FAQ(2026年12月時点)の日程は次のとおり。

| 項目 | 内容 |
|---|---|
| 新規GPTの作成 | 個人プラン(Free/Go/Plus/Pro)は終了済み。Enterpriseワークスペース(FedRAMPを除く)は2026年10月26日に終了 |
| 退役日(標準) | **2026年12月11日**。全プランが対象で、以降はGPTとそのGPTページにアクセスできなくなる |
| 退役日の延長 | FedRAMPワークスペースと、延長(deferral)が承認された一部のEnterpriseワークスペースのみ2027年2月28日。延長されても新規GPTの作成はできない |
| 過去の会話 | 退役後も閲覧できる(特別な操作は不要) |
| 移行先 | **Plugins**(Skills+Apps等を束ねたChatGPT・Codex共通の機能パッケージ) |

延長の対象かどうかはワークスペースごとに異なり、標準の管理者通知メールは標準日程で書かれている。
自組織の期限は、ワークスペースの個別通知かOpenAIの担当チームに確認する。

**移行の手順(GPTの作成者が行う)**

1. ChatGPT(Web版)の「マイGPT(My GPTs)」を開く
2. 移行したいGPTの「プラグインへ移行(Migrate to plugin)」を選ぶ
3. 表示される移行内容を確認し、案内に従ってプラグインを作成する
4. いつもの業務で使う依頼をいくつか投げ、元のGPTと同じように動くかテストする

移行に使われるのは**最新の公開済みバージョン**で、下書きや未公開の編集は引き継がれない。
移行後、元のGPTは読み取り専用になる。

**何が引き継がれ、何が引き継がれないか**

| GPTの要素 | 移行後の扱い |
|---|---|
| 指示(Instructions) | プラグイン内の「スキル(Skill)」になる |
| ナレッジファイル | プラグインの参照ファイルとしてコピーされる |
| 接続済みのApps | プラグインのAppsとして追加される(利用者ごとのアクセス許可・認証は別途必要) |
| Actions(カスタムアクション) | **引き継がれない**。利用できるAppを使うか、独自のMCPサーバーで作り直す必要がある |
| 選択していたモデル | 引き継がれない(Enterpriseワークスペースではワークスペースの既定値が適用される) |
| 共有設定 | 引き継がれない。プラグインは非公開の状態で作られ、既存利用者にも自動では共有されない |

共有はプラグインの「•••」→「プラグインを共有(Share plugin)」から行い、
「招待した人のみ」「リンクを知るワークスペース内の全員」「ワークスペースのディレクトリに表示」から選ぶ
(Business/Enterpriseでは管理者が「ワークスペース設定 → 権限とロール」で共有・公開の権限を付与している必要がある)。
OpenAIは「移行したプラグインは元のGPTと異なる応答をすることがある」としており、移行後の再テストは必須である。

プラグイン自体は、サイドバーの「プラグイン(Plugins)」から探して使い、チャット欄で「@プラグイン名」と呼び出すか、
入力欄の「+」から選んで使う。新しく作る場合は、プラグインディレクトリから「Plugin Creator」を入れて
「@plugin-creator」と会話しながら作るか、「プラグイン」画面の「追加(+)」から作成する。

**GPTsの周辺には、性質の異なる2つの自動化・エージェント機能も2026年に追加されている**(混同しやすいので整理する)。

- **ChatGPT Work(2026年7月9日〜)**: 個人・チーム問わず使える新しい実行モード。旧来の「エージェントモード」の後継で、GPT-5.6/GPT-6 Astraを基盤に、依頼した作業をバックグラウンドで数分〜数時間かけて自律的に進め、スプレッドシートやスライド、レポート、簡易アプリといった「完成品」を返す。GPTsのような「固定の指示+ナレッジを毎回呼び出す軽量アシスタント」ではなく、都度のタスクをその場で自律的にこなす実行モードである点が異なる
- **Workspace Agents(2026年4月22日〜)**: Business/Enterprise/Edu/Teachers向けに発表された、Codexを基盤とするチーム向けエージェント機能。Slack・Salesforce・Google Drive・Microsoft製品などの外部ツールに接続し、スケジュール実行や複数ステップの業務を継続的にこなせる

「1つの決まった指示+ナレッジで動く軽量なアシスタント」を作りたい場合は、GPTsの代わりにPlugins(Skill+参照ファイル)で作るのが実務的な選択肢になる。ひとりで完結する重めの作業を丸ごと任せたいならChatGPT Work、組織全体で外部システム連携や常時稼働の自動化まで踏み込みたい場合はWorkspace Agentsの対象プランかどうかを確認する。

## 注意点・よくある誤解

- **退役は「Enterpriseだけ」ではなく全プランが対象**: 標準の退役日は2026年12月11日で、個人プランも含まれる。2027年2月28日まで使えるのはFedRAMPワークスペースと延長が承認された一部のEnterpriseワークスペースだけで、「法人なら延長される」わけではない。「作成ボタンが見当たらない」のはプランの問題ではなく廃止によるもの
- **移行は自動では行われない**: 作成者が「マイGPT」から「プラグインへ移行」を実行しないと、退役日にGPTは使えなくなる。移行対象は最新の公開済みバージョンだけなので、下書きの編集を残しているなら先に公開してから移行する
- **利用者への再共有を忘れない**: 移行したプラグインは非公開で作られ、元のGPTの利用者は自動ではアクセスできない(リダイレクトされてもアクセス権は付与されない)。社内で配っていたGPTは、移行後に「プラグインを共有」で配り直し、社内向けの案内・マニュアルのリンクも差し替える
- **Actionsは作り直しになる**: 社内APIや外部SaaSにつないでいたActionsは移行されない。既存のAppで代替できるか、MCPサーバーを用意して作り直すかを、退役日の前に判断しておく
- **「Team」プランはもう存在しない**: 2025年8月に「Business」へ名称統合されているため、古い記事や社内資料の「Teamプラン」表記は現在のBusinessを指す。
- **ナレッジファイルは完全な機密性を保証しない**: アップロードしたファイルの内容が、Actionsの設定次第で意図せず引用・開示される可能性があるため、機密情報を含むファイルの扱いは慎重に。
- **GPTストア公開にはビルダープロフィールの公開設定が必須**: これを忘れると「誰でも」を選んでも公開に進めないことがある。
- **GPTストアで公開しても自動的に稼げるわけではない**: 収益分配プログラムは招待制の限定パイロットにとどまり、一般公開はされていない。
- **AppsとActionsは併用できない**: 外部連携をどちらで実装するか、GPTを作る前に決めておく。
- **Pro相当の深い推論モデルを選ぶとCanvas・Apps・画像生成が無効になる**: Canvasを使わせたいGPTでは、実行モデルが通常モード(非Pro)になっているか確認する。
- **移行後は「同じように動く」前提にしない**: モデル設定は引き継がれず、指示はSkillとして解釈されるため、応答の傾向が変わることがある。よく使う依頼3〜5件を「テスト用の質問セット」として用意し、移行前後で出力を見比べる。
- **チーム全体の自動化を考えているなら、GPTsだけで完結させようとしない**: 外部ツール連携やスケジュール実行が必要な用途は、Workspace Agents(対象プランの場合)の方が向いていることがある。個人で完結する重い作業の丸投げにはChatGPT Workが向いていることもある。

## 最初の一歩

GPTsを作っているなら、今日のうちに「マイGPT」を開き、業務で使っているGPTの指示文とナレッジファイルを手元に控えたうえで「プラグインへ移行」を実行し、よく使う依頼を1件投げて動作を確かめる。

## 関連トピック

- [GPTsのナレッジファイルとアクション連携](./gpts-knowledge-and-actions.md)
- [カスタムAI機能の比較と使い分け(ChatGPT・Gemini・Microsoft 365 Copilot・Claude)](./custom-ai-tools-comparison.md)
- [ChatGPTのプラン比較](../part03-ai-chat-tools/chatgpt-plan-comparison.md)

## 更新履歴

### 2026-12-09: 退役日直前の公式FAQに合わせて移行手順・日程を最新化
- **内容**: 公式FAQの現行版に合わせ、退役日(2026年12月11日)が全プラン対象であること、Enterpriseの新規作成終了日(2026年10月26日)、延長対象(FedRAMP・承認済みEnterpriseのみ2027年2月28日)、退役後も過去の会話は閲覧できることに訂正・追記。「マイGPT」→「プラグインへ移行」の手順、引き継がれる要素(指示→Skill、ナレッジ→参照ファイル、Apps)と引き継がれない要素(Actions・モデル・共有設定)、プラグインの共有・作成方法を新設し、注意点と最初の一歩を移行作業中心に書き換えた
- **出典**: [OpenAI Help Center: Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)、[OpenAI Help Center: Plugins in ChatGPT and Codex](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt-and-codex)

### 2026-09-18: GPTs廃止(Pluginsへの移行)の公式発表を反映
- **内容**: 2026年9月11日にOpenAIが公式発表した「GPTsを全プランで段階的に廃止しPluginsへ移行する」方針を反映。個人プラン(Free/Go/Plus/Pro)はすでに新規作成・公開が不可であること、Enterpriseワークスペースは2026年9月25日で新規作成終了・2026年12月11日に完全廃止予定であることを表にまとめて明記(以前の「報道ベースで未確認」という記述を、公式確定日程に更新)。移行先「Plugins」(Skills+Appsの組み合わせ、2026年7月9日にアプリディレクトリから統合)の概要を新設。作成手順・最初の一歩を、既存GPTの参考情報および新規作成不可を前提にした内容に更新
- **出典**: [OpenAI Help Center: Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)、[OpenAI Help Center: Plugins in ChatGPT and Codex](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt-and-codex)

### 2026-08-05: ChatGPT Work・Apps/Actionsの仕様変更・GPTストア収益化の実態を反映して最新化
- **内容**: 2026年7月9日にローンチした新しい実行モード「ChatGPT Work」(旧エージェントモードの後継、GPT-5.6基盤)を追記し、GPTs・ChatGPT Work・Workspace Agentsの関係を整理し直した。GPT Builderの新設「Apps」(旧Connectors)とActionsが同時併用できない仕様、Pro相当の推論モデルではCanvas・Apps・画像生成が無効になる制約を追記。GPTストアの収益分配プログラムが招待制の限定パイロットにとどまる実態を明記。海外メディアが報じるBusiness/Enterprise/Edu/Teachers向けGPTsの提供終了時期(2026年8月26日ごろ)を、OpenAI公式ヘルプセンターでは終了日が未確認である旨を明記した上で注意喚起として追加
- **出典**: [OpenAI Help Center: Creating and editing GPTs](https://help.openai.com/en/articles/8554397-creating-and-editing-gpts)、[OpenAI: Introducing workspace agents in ChatGPT](https://openai.com/index/introducing-workspace-agents-in-chatgpt/)、[OpenAI Help Center: Apps in ChatGPT](https://help.openai.com/en/articles/11487775-connectors-in-chatgpt)、[VentureBeat: OpenAI unveils Workspace Agents, a successor to custom GPTs for enterprises](https://venturebeat.com/orchestration/openai-unveils-workspace-agents-a-successor-to-custom-gpts-for-enterprises-that-can-plug-directly-into-slack-salesforce-and-more)、[FormWise: OpenAI Is Deprecating Custom GPTs. Here's the Migration Path.](https://formwise.ai/blog/openai-deprecating-custom-gpts-migration-path)、[digitalapplied.com: ChatGPT Work: OpenAI's Agent That Ships Finished Work](https://www.digitalapplied.com/blog/chatgpt-work-openai-agent-launch-2026)

### 2026-07-19: プラン要件を訂正し、Canvas・ナレッジ上限・Workspace Agentsの動きを追記
- **内容**: GPTs作成に必要なプランを「Plus/Pro/Business/Enterprise」に訂正(Goは利用のみ可・作成不可、Teamは2025年8月にBusinessへ名称統合済み)。GPT BuilderのCapabilitiesに新設された「Canvas」トグルとモデル互換性の注意、ナレッジファイルの上限(最大20件・1件512MB・約200万トークン)、一部ユーザー向けにロールアウト中のモデル選択項目を追記。2026年4月発表の「Workspace Agents」(Business/Enterprise/Edu/Teachers向けの新しいチーム自動化機能)とGPTsの関係を新設の節で整理し、関連トピックに「ChatGPTのプラン比較」を追加
- **出典**: [OpenAI Help Center: Creating and editing GPTs](https://help.openai.com/en/articles/8554397-creating-and-editing-gpts)、[OpenAI Help Center: What is ChatGPT Go?](https://help.openai.com/en/articles/11989085-what-is-chatgpt-go)、[OpenAI Help Center: ChatGPT Business Rename FAQ](https://help.openai.com/en/articles/12111915-chatgpt-business-rename-faq)、[OpenAI Help Center: What is the canvas feature in ChatGPT and how do I use it?](https://help.openai.com/en/articles/9930697-what-is-the-canvas-feature-in-chatgpt-and-how-do-i-use-it)、[OpenAI: Introducing workspace agents in ChatGPT](https://openai.com/index/introducing-workspace-agents-in-chatgpt/)、[VentureBeat: OpenAI unveils Workspace Agents, a successor to custom GPTs for enterprises](https://venturebeat.com/orchestration/openai-unveils-workspace-agents-a-successor-to-custom-gpts-for-enterprises-that-can-plug-directly-into-slack-salesforce-and-more)

### 2026-07-04: 初版執筆
- **内容**: GPTsの作成条件・GPT Builderの画面遷移・設定項目・公開範囲の設定、他ツールとの対応付けを整理
- **出典**: [OpenAI Help Center: Creating and editing GPTs](https://help.openai.com/ja-jp/articles/8554397-creating-and-editing-gpts)、[OpenAI Help Center: ワークスペース内でGPTを共有する方法](https://help.openai.com/ja-jp/articles/9083988-%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%B9%E3%83%9A%E3%83%BC%E3%82%B9%E5%86%85%E3%81%A7gpt%E3%82%92%E5%85%B1%E6%9C%89%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)、[Microsoft Learn: エージェントビルダー](https://learn.microsoft.com/ja-jp/microsoft-365/copilot/extensibility/agent-builder)
- **注記**: プラン名・料金・UI文言は変更が頻繁なため、実際の画面文言は執筆時点と異なる可能性がある
