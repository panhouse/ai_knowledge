---
title: "Clineの基本(コーディング支援AI)"
part: 8
chapter: 第2章 コーディング支援AI
tags: [Cline, コーディング支援AI, AIエージェント, BYOK, オープンソース, Replit]
created: 2026-07-06
updated: 2026-12-31
---

# Clineの基本(コーディング支援AI)

## これは何か

Cline(クライン)は、エディタに追加して使う**オープンソースのコーディングエージェント**(指示を受けて、コードの編集や実行までを進めるAI)である。使うAIモデルを自分で選び、そのAPIキー(利用者を識別し、料金を請求するための鍵)をつなぐ方式が最大の特徴になっている。

**2026年12月16日、ClineはReplit(ブラウザ上の開発環境を提供する米国企業)に加わると発表した。** ソフト自体は無料で使い続けられるが、Clineが運営する有料サービスは**2027年1月15日で終わる**。困りごとは「社内で使っているが、何が止まり、何をすればよいかがわからない」こと。本ページは、期限までの対応と、これから使ってよいかの判断を整理する。

## 仕組み・背景

### 止まるもの・残るもの

| 区分 | 内容 |
|---|---|
| **2026年12月16日に終了** | 新しいアカウントの登録、クレジットの購入、ClinePass(月額の利用権)の新規契約、組織の作成 |
| **2027年1月15日に終了** | 残りのクレジット、ClinePass、ログイン、管理画面、Gmailなどとの接続機能 |
| **2027年2月12日までに削除** | アカウントのデータ(法令などで保存が必要なものを除く) |
| **これからも使える** | VS Codeの拡張機能、JetBrains用プラグイン、ターミナル版(CLI)、デスクトップアプリを、**自分のAPIキーや手元のモデルで使うこと** |

ソースコードはApache 2.0ライセンス(商用利用や改変が認められるライセンス)のまま公開が続く。ただし、JetBrains用プラグインは公開の対象外である。

### 動き方

- **Plan(計画)とAct(実行)を切り替える**: Planではコードを変えずに方針を話し合い、Actで編集やコマンドの実行に進む
- **承認しながら進む**: 標準では、編集やコマンドのたびに人の承認を求める。自動承認にもできる
- **費用が見える**: 作業ごとの使用量と推定費用が画面に出る
- **ルールを読む**: プロジェクトに `.clinerules` を置くと、規約や禁止事項に従って動く
- **つなげるモデルが多い**: Anthropic・OpenAI・Google・AWS Bedrock・Azure・OpenRouterのほか、手元のPCで動かすOllamaやLM Studioにも対応する

## 使いどころ・使い分け

### 今の使い方別に、やること

| 今の使い方 | やること | 期限 |
|---|---|---|
| 自分のAPIキーをつないで使っている | 最新版に更新する。急いで乗り換える必要はない | 1月15日まで |
| Clineのクレジット・ClinePassで使っている | 別の提供元のAPIキーに切り替える。残高は返金の対象かを確かめる | **1月15日** |
| 会社でTeamsを契約している | 返金の有無を請求の記録で確かめ、代わりの契約と管理方法を決める | **1月15日** |
| Enterprise契約がある | Clineからの個別連絡を確認する。来ていなければ問い合わせる | 早めに |
| これから導入を検討している | 下の判断表へ | — |

### これから導入してよいか

| 状況 | 判断の目安 |
|---|---|
| 会社が契約しているAWS BedrockやAzureのモデルだけを使いたい | 候補になる。運用を自分たちで支えられることが条件 |
| コードを社外に出せず、手元のモデルで動かしたい | 候補になる。高性能なPCと、精度の検証が必要([ローカルLLMの基本](local-llm-basics.md)) |
| 利用者の管理・サポート・請求を1社にまとめたい | 向かない。[GitHub Copilot](github-copilot-basics.md)などを選ぶ |
| 数年使う前提で社内の標準を決めたい | **開発が続くかを見てから**。今後の開発計画は示されていない |

オープンソースなので、提供元の方針が変わってもソフトは手元に残る。一方で、**使い続けられることと、改良や安全面の修正が続くことは別**である。半年ごとに更新状況を見直す。

## 実務での使い方

### 1月15日までの切り替え手順

1. **最新版に更新する**: 古い版は今回の変更に対応しておらず、理由がわからないまま動かなくなることがある
2. **つなぎ先を確かめる**: Clineの画面の設定(歯車)→「API Provider」を開く。「Cline」または「ClinePass」になっていれば切り替えが必要
3. **新しいつなぎ先を選ぶ**: 会社の契約があるもの(Anthropic、OpenAI、Google、AWS Bedrockなど)を選び、「API Key」に貼り付け、「Model」を選ぶ
4. **APIの提供元で上限額を設定する**: 鍵は人ごと・案件ごとに分ける
5. **小さな作業で試す**: Planで方針を出させ、費用の表示を確かめる
6. **返金を申請する**: 対象なら、Clineの管理画面から手続きする。ログインできなくなる前に済ませる
7. **記録を残す**: 請求書や利用の記録を保存する

手元にある作業履歴・設定・ルール・保存済みのAPIキーには影響しない。

### 費用の考え方

ソフトは無料だが、AIの利用料は使った分だけかかる。1人が1か月に入力3,000万・出力300万トークン(文字量の単位)を使う場合の単純計算は次のとおり(2026年12月時点の定価。キャッシュの割引を除く)。

| モデル | 入力 | 出力 | 合計 |
|---|---|---|---|
| Claude Sonnet 5.6(2ドル / 10ドル) | 60ドル | 30ドル | 90ドル |
| Claude Opus 5.6(4ドル / 20ドル) | 120ドル | 60ドル | 180ドル |
| GPT-6.2 Sol(2ドル / 10ドル) | 60ドル | 30ドル | 90ドル |

毎日長く使う人は、月額制のツールのほうが安くなることがある。1週間使って実費を測り、4倍して比べる。

### コピペで使えるルールファイル(`.clinerules`)

```markdown
# 作業の進め方
- 変更の前に、対象ファイルと方針を示して承認を待つ
- 1回の変更は1つの目的に絞る

# やってはいけないこと
- .env、鍵、証明書を読む・書き換える・表示する
- 本番のデータベースやサーバーに接続する
- 依存ライブラリを断りなく追加・更新する
- ファイルの一括削除、履歴の書き換え

# 完了の条件
- テストを実行し、結果をそのまま報告する
- 確かめられなかったことを最後に書く
```

ルールはAIへのお願いであり、確実に止める仕組みではない。鍵を置かない、権限を絞るといった対策と組み合わせる。

### コピペで使える社内案内文

```
件名: 【1月15日まで】Clineの設定を確認してください

コーディング支援ツール「Cline」の有料サービスが、2027年1月15日に終了します。

1. Clineを最新版に更新してください
2. 設定の「API Provider」が「Cline」か「ClinePass」の方は、
   会社契約の◯◯に切り替えてください(手順: ◯◯)
3. 個人で契約したAPIキーは業務に使わないでください
4. 残っているクレジットがある方は、1月8日までに◯◯へ連絡してください

新しくClineを使い始める場合は、事前に◯◯へ相談してください。
```

## 注意点・よくある誤解

- **「Clineがなくなる」は不正確**: 終わるのは運営元の有料サービスで、ソフトは残る。慌てて乗り換えて、使い慣れた環境を壊さない
- **「無料」はAIの利用料を含まない**: 上限額を決めずに使うと、請求が膨らむ
- **自動承認は範囲を絞る**: コマンドの実行まで自動にすると、消してはいけないものを消すおそれがある。本番につながる環境では使わない
- **鍵の管理は自社の責任になる**: 退職や異動のときに止められるよう、会社の契約で発行する
- **データの扱いは、つないだ先の規約で決まる**: Clineを使うかどうかではなく、どのモデルの、どの契約につないだかを確認する
- **似た名前の後継ソフトに注意する**: 移行の時期は、まぎらわしい拡張機能が出回りやすい。公式サイトとGitHubからたどって入れる

## 最初の一歩

社内でClineを使っている人に、「API Provider」に何が表示されているかを聞く。「Cline」か「ClinePass」と答えた人だけ、1月15日までに切り替えればよい。

## 関連トピック

- [コーディング支援AIの選び方・比較](coding-assistant-ai-comparison.md)
- [GitHub Copilotの基本(コーディング支援AI)](github-copilot-basics.md)
- [Grok Build(旧Cursor)の基本(AIコードエディタ)](cursor-basics.md)
- [ローカルLLMの基本(自社PC・サーバーで動かす生成AI)](local-llm-basics.md)
- [Claude Codeの基本](../part11-ai-agents/claude-code-basics.md)

## 更新履歴

### 2026-12-31: Replitへの合流と有料サービスの終了(2027年1月15日)に合わせて全面改訂
- **内容**: 止まるもの・残るものと期限、使い方別の対応、切り替え手順、社内案内文を追加。終了したTeamsなどの料金表を削除し、費用の試算を現行モデルの定価に差し替え
- **出典**: [Cline公式サイト(Replitへの合流)](https://cline.bot/), [Cline 料金ページ(登録終了の案内)](https://cline.bot/pricing), [Replit「Replit acquires Cline」](https://replit.com/news/replit-acquires-cline), [Cline公式文書(接続の設定)](https://docs.cline.bot/getting-started/authorizing-with-cline), [Cline GitHub](https://github.com/cline/cline), [HarnessMap(終了する機能と移行の整理)](https://dev.to/harnessmap/cline-sign-ups-are-closed-and-credits-end-january-15-2027-verified-options-for-what-to-do-next-156c), [Grok Build Models & Pricing(モデルの定価)](https://docs.grok.com/build/agents-window/models-and-pricing)

### 2026-09-17: Cline SDK・Cline Kanbanの登場を反映して最新化
- **内容**: 2026年5月13日公開のオープンソース実行基盤「Cline SDK」(`@cline/sdk`、CI/CDや自社サービスへの組み込み・サブエージェント機能を標準搭載)と、並行マルチエージェント管理ツール「Cline Kanban」(研究プレビュー、Git worktreeでの並行実行)を追記。GitHubスター数を最新値(6万8000超)に更新
- **出典**: [Cline Blog: Introducing Cline SDK](https://cline.bot/blog/introducing-cline-sdk-the-upgraded-agent-runtime)、[MarkTechPost: Cline Releases Cline SDK](https://www.marktechpost.com/2026/05/14/cline-releases-cline-sdk-an-open-source-agent-runtime-now-powering-its-cli-and-kanban-with-ide-extensions-being-migrated/)、[Cline CLI - Coding Agents in Your Terminal and on a Kanban Board(公式)](https://cline.bot/cli)、[GitHub: cline/cline](https://github.com/cline/cline)

### 2026-07-31: 「仕組み・背景」「実務での使い方」を最新化
- **内容**: 2026年2月公開の「Cline CLI 2.0」(ターミナル完結のエージェント、並列実行・ヘッドレスCI/CD対応)と、ACP(Agent Client Protocol)によるJetBrains/Zed/Neovim/Emacsなどエディタ横断対応を追記。対応モデルにGPT-5・Gemini 3.0・Kimi K2.5・MiniMax M2.5などを追加。Teamsプラン「最初の10シート無期限無料」の実務的な意味合いを補足し、GitHubスター数・インストール数を更新
- **出典**: [Announcing Cline CLI 2.0 with free Kimi K2.5 - Cline Blog](https://cline.bot/blog/announcing-cline-cli-2-0), [ACP: Editor Integrations - Cline Docs](https://docs.cline.bot/cli/acp-editor-integrations), [Cline CLI 2.0 with free Kimi K2.5 - Hacker News](https://news.ycombinator.com/item?id=46875188), [Cline Pricing 2026 - costbench](https://costbench.com/software/ai-coding-assistants/cline/), [Cursor vs Windsurf vs Cline vs Copilot (2026) - AppScale Blog](https://appscale.blog/en/blog/cursor-vs-windsurf-vs-cline-vs-copilot-ai-coding-agents-2026)

### 2026-07-06: 初版執筆
- **内容**: OSSのVS Code/JetBrains拡張機能であるClineの成り立ち(旧名Claude Dev)、BYOK(自分のAPIキーを持ち込む)という特殊な料金構造、Plan/Actモードやコスト表示・チェックポイントなどのエージェント機能、GitHub Copilot/Cursor/Windsurfとの比較、導入手順と注意点をまとめた初版を執筆
- **出典**: [Cline (GitHub)](https://github.com/cline/cline), [Cline - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev), [Cline Pricing 2026 - costbench](https://costbench.com/software/ai-coding-assistants/cline/), [Cline for VS Code: 2026 Setup Guide - DeployHQ](https://www.deployhq.com/guides/cline), [Best Open-Source AI Coding Tools 2026 - Frontman](https://frontman.sh/blog/best-open-source-ai-coding-tools-2026/), [Cursor Alternatives 2026 - morphllm](https://www.morphllm.com/comparisons/cursor-alternatives)
