---
title: OpenAI Codexの基本
part: 11
chapter: 第2章 コーディングエージェント
tags: [AIエージェント, Codex, OpenAI, コーディングエージェント, ChatGPT]
created: 2026-08-05
updated: 2026-12-23
---

# OpenAI Codexの基本

## これは何か

Codex は OpenAI のコーディングエージェントで、**ChatGPT の契約にそのまま含まれる**点が
最大の特徴である。ChatGPT を既に契約している組織なら、追加契約なしでエージェントを試せる。

Codex のもう一つの軸は**クラウド実行**である。手元のマシンではなく OpenAI 側の環境で
タスクを走らせられるため、**複数のタスクを並列に投げて、あとで結果を回収する**使い方ができる。
タスクごとに別の作業場所が用意され、自分のPCを閉じていても処理は進む。

同じ Codex エージェントを、デスクトップアプリ・スマホ・Web・CLI・IDE拡張・クラウドの
どこからでも使え、手元での実行とクラウドの実行は同じ利用枠を分け合う。

## 仕組み・背景

### 使う場所(2026年12月時点)

| 入口 | 特徴 |
|---|---|
| **ChatGPT デスクトップアプリ** | Codex単体のアプリはなく、ChatGPTのアプリに組み込まれている。12月からはチャットとWork(成果物づくりのエージェント)も1か所にまとまった |
| **ChatGPT のWeb・スマホアプリ** | Webではチャット開始時に「Work in」→「Cloud」を選ぶ。スマホではCodexを開いてクラウドのタスクを投げる |
| **Codex CLI** | ターミナルから使う。**オープンソース**で公開されている。2026年12月17日時点の最新は0.179.0 |
| **IDE 拡張** | VS Code、Cursor など VS Code 系エディタに組み込む |
| **Codex Cloud** | OpenAI 側の環境で実行。GitHubとGitLabに接続し、結果を確認してからコミットやプルリクエスト(変更の取り込み依頼)を作れる |

CLI がオープンソースである点は、社内での挙動確認や独自の組み込みをしたい場合に効いてくる。

### モデルの使い分け

OpenAIがCodex向けに勧めているのは次の4つである(2026年12月時点)。

| モデル | 向く作業 | 使える主なプラン |
|---|---|---|
| **GPT-6.3 Astra** | 最も難しい、最初から最後まで任せる作業 | Plus以上(Plusは思考レベルLight・Mediumまで) |
| **GPT-6.2 Sol** | 日常のコーディング、文章作成、複数資料からの計画づくり | Plus以上 |
| **GPT-6.1 Terra** | 速さと効率を優先する作業、画面操作 | Plus以上(CLIは0.159.0以降) |
| **GPT-6 Luna** | 要約・抽出・範囲の狭い修正を大量に | Free・Goを含む(Enterprise・Eduは管理者が有効化) |

考える量は Light / Medium / High / Extra High / Max / Ultra から選ぶ(CLIではLightがLow)。
**Ultraは複数のサブエージェントに分担させる設定**で、消費も大きい。
OpenAIは、AstraはLightから、LunaはHighから試すことを勧めている。
なお、CLI 0.178.0(12月15日)から、モデルを指定していない対象アカウントでは
新しいチャットの既定が**最も高価なGPT-6.3 Astra**になった。

### 「クレジット」とモデルごとの単価

プランの枠を超えた分の消費は**クレジット**で数える。100万トークン(AIが文章を数える単位)
あたりの消費は次のとおり([Codex pricing](https://learn.chatgpt.com/docs/pricing)、2026年12月時点・標準速度)。

| モデル | 入力 | キャッシュ入力 | 出力 |
|---|---|---|---|
| GPT-6.3 Astra | 200 | 10 | 1,000 |
| GPT-6.2 Sol | 50 | 2.5 | 250 |
| GPT-6.1 Terra | 25 | 1.25 | 125 |
| GPT-6 Luna | 2.5 | 0.25 | 12.5 |

**Lunaの単価はSolの20分の1、Astraの80分の1**である。GPT-6.2 Solで一般的なタスクを
1つこなすと、2〜15クレジットが目安とされている。
高速モード(Fast)は、GPT-6.3 AstraとGPT-6.2 Solではプランの枠を2倍の速さで消費する。

### 利用上限

Plus と Business の Standard 席は、「5時間ごと」の枠で数える(週ごとの上限がかかることもある)。
手元で実行する場合の5時間あたりのメッセージ数の目安は次のとおり。

| モデル | Plus / Business Standard席 |
|---|---|
| GPT-6.3 Astra | 18〜150 |
| GPT-6.2 Sol | 17〜180 |
| GPT-6.1 Terra | 35〜285 |
| GPT-6 Luna | 350〜3,000 |

Pro には5時間の枠がなく、週ごとの枠だけで数える。
枠を使い切ったら、クレジットを買い足す、APIキーに切り替えて通常のAPI料金で続ける、
リセットを待つ、のいずれかになる。

**幅があるのは、1メッセージあたりの実際のトークン消費量がタスクによって大きく変わるため**である。
コードベースが大きいほど1回のやりとりで読むファイルが増え、消費が増える。

## 使いどころ・使い分け

### 向く場面・向かない場面

| 向く | 向かない |
|---|---|
| すでに ChatGPT を全社契約している | Claude / Gemini 系でツールを統一している |
| 独立したタスクを大量に並列で片付けたい | 対話しながら少しずつ進めたい作業 |
| ローカル環境を汚さずに試したい(クラウド実行) | ローカル環境に強く依存する作業 |
| コストをモデル選択で細かく制御したい | 上限管理を意識せず使いたい |
| CLI の中身を確認して社内展開したい | GUI で並列エージェントを俯瞰したい(→ Antigravity) |

### 3製品の使い分け

| こういう場合 | 選ぶもの |
|---|---|
| ChatGPT の契約が既にある / 並列タスクを回したい | **Codex** |
| ターミナルで対話しながら委任したい / Claude を使っている | [Claude Code](claude-code-basics.md) |
| GUI で複数エージェントを管理したい / ブラウザ検証を任せたい | [Google Antigravity](google-antigravity-basics.md) |

詳しい比較は[主要AIエージェントの比較と選び方](ai-agent-tools-comparison.md)にまとめている。

## 実務での使い方

### 使えるプラン(2026年12月時点)

| プラン | 月額 | Codex の位置づけ |
|---|---|---|
| Free | $0 | デスクトップアプリでGPT-6 Lunaのみ(順次提供) |
| Go | $8 | 同上。軽いコーディング向け |
| Plus | $20 | Web・CLI・IDE・iOS、クラウド連携。Astra・Sol・Lunaが使える。個人利用の標準 |
| Pro | $100 / $200 / $500 | 5時間枠なし。日常的に回す人向け |
| Business | $20/ユーザー(年払い、2ユーザー以上)。月払いは$25 | SAML SSO、大きめのクラウド環境、クレジットの追加購入 |
| Enterprise / Edu | 個別 | SCIM・RBAC、監査用のCompliance API、データの保存期間・保存地域の管理 |
| APIキー | 使った分だけ | CLI・SDK・IDEのみ。GitHubレビューやSlackなどのクラウド機能は使えない |

プランごとの細かい違い(BusinessのPremium席、Pro 3段階の差など)は
[ChatGPTのプラン比較](../part03-ai-chat-tools/chatgpt-plan-comparison.md)を参照。

### コスト管理の具体策

1. **既定のモデルを明示的に指定する。** 指定がないと最上位のAstraになることがある。
   CLIなら設定ファイル `config.toml` に `model = "gpt-6.2-sol"` のように書く
2. **定型の作業はLunaに寄せる。** 難しい作業だけSol、さらに難しいものだけAstraに上げる
3. **読ませる量を減らす。** 必要なファイルだけを渡し、AGENTS.md(エージェントに読ませる
   指示書)は短く保つ。使っていないMCPサーバー(外部連携)は切る
4. **キャッシュを効かせる。** 同じコードベースで続けて作業すると、
   単価が20分の1(Lunaは10分の1)のキャッシュ入力の比率が上がる
5. **クラウド実行の並列数を決める。** 「同時3本まで」のような社内ルールを先に決める
6. **タスクを小さく切る。** 巨大なタスクは失敗して再試行するぶん高くつく

部門単位の予算管理は
[生成AI利用コストの管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)を参照。

### 権限の設定: サンドボックスと承認の2つで決める

Codex の権限は、「技術的に何ができるか」(サンドボックス)と「いつ人に聞くか」(承認ポリシー)の
2つを組み合わせて決める。

| サンドボックス(`sandbox_mode`) | できること |
|---|---|
| `read-only` | 読むだけ |
| `workspace-write` | 作業フォルダの中で読み書きとコマンド実行。**ネットワークは既定で切れている** |
| `danger-full-access` | 制限なし。公式も非推奨 |

| 承認ポリシー(`approval_policy`) | 動き |
|---|---|
| `on-request` | 許可された範囲は自動で進め、作業フォルダの外の編集やネットワーク利用の前に聞く |
| `granular` | 種類ごとに、聞くか自動で断るかを分ける |
| `never` | 聞かない。範囲はサンドボックスだけで決まる |

- Gitなどで管理しているフォルダでは `workspace-write`+`on-request`、
  管理していないフォルダでは `read-only` が推奨の組み合わせになっている
- 以前あった `untrusted` は廃止された。設定ファイルに残っていると**起動に失敗することがある**ので消す
- 承認の確認を別のAIに任せる **Auto-review**(`approvals_reviewer = "auto_review"`、
  デスクトップアプリでは「Approve for me」)もある。危険度が最も高い操作は拒否し、
  高い操作は人の許可を求める。既定では人が確認する

慎重に始める場合の設定例(CLIの `config.toml`):

```toml
model = "gpt-6.2-sol"
sandbox_mode = "workspace-write"
approval_policy = "on-request"

[sandbox_workspace_write]
network_access = false
```

どの操作を人に通すかは、**取り消せない操作は必ず人を通す**を基準にする。

```
## 自動実行してよい
- ファイルの読み取り・検索
- テスト、lint、型チェックの実行
- ローカルブランチへのコミット

## 毎回確認する
- 依存パッケージの追加・更新
- ファイル・ディレクトリの削除
- 設定ファイル(CI、デプロイ設定)の変更

## 実行させない
- 共有ブランチへの push、本番へのデプロイ
- 本番データベースへの接続
- 外部への送信(メール、Webhook、決済)
```

外部委託を含めたルールの決め方は
[AIコーディングエージェントを使う開発のルール作り](ai-coding-agent-rules-for-outsourced-development.md)を参照。

### クラウド実行を使うときの注意

クラウド実行では**コードが OpenAI 側の環境に渡る**。機密性の高いリポジトリで使う場合は、
事前に社内承認を取り、次を確認する。

- **個人プラン(Free・Go・Plus・Pro)**: ChatGPTの学習設定がCodexのタスクにも適用される。
  学習に使わせたくない場合は、ChatGPTのデータコントロールでオフにする
- **Business・Enterprise・API**: 入出力は既定でモデルの改善に使われない
- **クラウド環境の設定**: リポジトリ、ネットワーク接続、認証情報を環境ごとに設定して
  使い回せる。ネットワーク接続と認証情報は必要な分だけにする

判断材料は[情報漏洩を防ぐデータ管理](../part04-risk-security/information-leakage-prevention.md)にまとめている。

## 注意点・よくある誤解

- **「Codexアプリ」は単独では存在しない。** いまはChatGPTデスクトップアプリの一部である。
  社内マニュアルに「Codexアプリを開く」と書いている場合は直しておく
- **「ChatGPT に含まれる」は「追加費用ゼロ」ではない。** 含まれるのは一定の上限までで、
  本格運用すると上限に当たる。Plusで1〜2週間使って「設定→使用状況(Usage)」の減り方を見てから、
  Proへの変更やクレジット追加を判断する
- **モデル名が価格差を表している。** Astra / Sol / Terra / Luna の違いを知らずに使うと、
  同じトークン量でも最大80倍の差が出る
- **5時間枠の罠(Plus・Business Standard席)。** 上限に当たると回復まで待つことになる。
  締切前に集中して使う運用は詰まりやすいので、余裕を持って回す
- **並列実行はレビューのボトルネックを作る。** 10本走らせても、レビューできるのは
  せいぜい数本である。**AIの実行速度ではなく人のレビュー速度が上限**になる
- **間接プロンプトインジェクション**: Issue やコメント、取り込んだ依存パッケージに
  仕込まれた指示に従う可能性がある([プロンプトインジェクションとは何か](../part04-risk-security/prompt-injection-basics.md))
- **料金・上限は頻繁に変わる。** 本ページの数値は2026年12月時点。GPT-5.5は10月14日にCodex(ChatGPTログイン)から外れ、
  GPT-5.6 Sol・Terraも後継への置き換えが進んでいる。設定ファイルに古いモデル名が残っていないか確認する。導入判断のたびに公式を確認する

## 最初の一歩

ChatGPT の有料プランを契約しているなら、Codex CLI を入れて既存プロジェクトで
「テストを実行して、落ちているものがあれば原因だけ教えて(修正はしないで)」と頼んでみる。
**書き込みをさせない指示から始める**のが、承認モードの感覚をつかむ最短路である。

## 関連トピック

- [AIエージェントとは何か](ai-agent-basics.md)
- [主要AIエージェントの比較と選び方](ai-agent-tools-comparison.md)
- [Claude Codeの基本](claude-code-basics.md)
- [Google Antigravityの基本](google-antigravity-basics.md)
- [コーディング支援AIの選び方・比較](../part08-specialized-ai-tools/coding-assistant-ai-comparison.md)
- [生成AI利用コストの管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)
- [情報漏洩を防ぐデータ管理](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-23: 2026年12月時点の公式情報で全面最新化
- **内容**: モデルをGPT-6世代(GPT-6.3 Astra・GPT-6.2 Sol・GPT-6.1 Terra・GPT-6 Luna)に更新し、クレジット単価・5時間枠の目安・プラン表(Pro 3段階、Free/GoはLunaのみ)を差し替え。権限の節を、サンドボックスと承認ポリシーの2軸(`untrusted`の廃止、Auto-reviewを含む)で書き直し、設定例を追加。クラウド実行の始め方と学習利用の扱いを追記。現行の公式ページで確認できない「平均で月$100〜$200」「Pro 5x/20x」の記述は削除
- **出典**: [Codex pricing](https://learn.chatgpt.com/docs/pricing)、[Codex models](https://learn.chatgpt.com/docs/models)、[Codex: Agent approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security)、[Codex Cloud](https://learn.chatgpt.com/docs/cloud)、[Codex changelog](https://learn.chatgpt.com/docs/changelog)、[OpenAI Help Center: How your data is used to improve model performance](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance)

### 2026-09-18: デスクトップアプリ統合とレートカード改定を反映
- **内容**: 2026年2月に発表されたChatGPTデスクトップアプリ・Codexアプリ・ChatGPT Atlasの統合を反映し、
  「Codexアプリ」が単独では存在せずChatGPTデスクトップアプリに組み込まれたことを4つの入口の表と
  注意点に追記。クレジットレートカードのGPT-5.6 Sol(125/12.5/750→100/10/500に値下げ、
  Terra・Luna・GPT-5.4は変更なし)とGoプランの月額($8)を最新値に更新
- **出典**: [ChatGPT Learn: Pricing](https://learn.chatgpt.com/docs/pricing)、[Neowin: OpenAI launches ChatGPT Work and unveils unified desktop app with Codex built in](https://www.neowin.net/amp/openai-launches-chatgpt-work-and-unveils-unified-desktop-app-with-codex-built-in/)

### 2026-08-05: 初版執筆
- **内容**: Codex の位置づけ(ChatGPT契約に含まれる・クラウド並列実行が軸)、
  アプリ / CLI(OSS)/ IDE拡張 / クラウドの4入口と2026年3月4日のWindows対応、
  クレジット制とモデル別レート(GPT-5.6 Sol / Terra / Luna・GPT-5.4)、
  5時間ローリングウィンドウの上限目安、プラン別の位置づけと「実質 月$100〜$200/人」の目安、
  コスト管理の4施策、承認モードのコピペ用ポリシー、クラウド実行時のデータ取り扱い注意を整理
- **出典**: [Codex pricing(OpenAI)](https://learn.chatgpt.com/docs/pricing) /
  [Codex rate card(OpenAI Help Center)](https://help.openai.com/en/articles/20001106-codex-rate-card) /
  [Introducing the Codex app(OpenAI)](https://openai.com/index/introducing-the-codex-app/) /
  [Using Codex with your ChatGPT plan(OpenAI Help Center)](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
