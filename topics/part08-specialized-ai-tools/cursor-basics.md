---
title: "Grok Build(旧Cursor)の基本(AIコードエディタ)"
part: 8
chapter: 第2章 コーディング支援AI
tags: [Grok Build, Cursor, AIコードエディタ, コーディング支援AI, 開発生産性]
created: 2026-07-06
updated: 2026-12-31
---

# Grok Build(旧Cursor)の基本(AIコードエディタ)

## これは何か

Grok Build(グロック・ビルド)は、**2026年11月30日まで「Cursor(カーソル)」という名前だった**、AIを使うことを前提に作られたコードエディタ(プログラムを書くためのソフト)である。定番エディタのVisual Studio Code(VS Code)を土台に、補完・対話・複数ファイルの自動編集を画面の中心に据えている。2026年8月14日にSpaceXが開発元Anysphereの買収を完了し、現在はAI部門SpaceXSI(旧xAI)の製品になった。

困りごとは、「エンジニアから『Cursorを使いたい』と言われたが、検索すると別の名前が出てくる。料金も変わったらしく、稟議に何を書けばよいかわからない」こと。本ページは、コードを書かない決裁者が、名称・料金・契約条件を整理して判断できることを目的にする。

**押さえる点は3つ(2026年12月31日時点)。**

1. 名前は変わったが、エディタとしての使い方と他社モデルへの対応は続いている
2. 新規契約の料金は変わった。**ClaudeやGPTは定額の枠に含まれず、使った分を前払いのクレジットから払う**
3. 旧Cursorのプランで契約中の人は、そのまま続けられる。新プランへの切り替えは任意だが、元に戻せない

## 仕組み・背景

### 何が変わり、何が変わっていないか

| 項目 | 内容 |
|---|---|
| 製品名 | Cursorのデスクトップアプリ → Grok Buildのデスクトップアプリ。もともとあったGrok Buildのターミナル版(文字だけの操作画面)は、Cursorのエージェント技術を取り込んで姉妹製品になった |
| 呼び出し方 | 12月7日から、Slack・Linear・Jiraなどでエージェントを呼ぶときは `@Cursor` ではなく `@Build`。公式の更新履歴には、GitHubのプルリクエスト(変更の提出物)では `@cursor` とする記載もあるため、自社の環境で確かめる |
| 自動化の設定 | コマンドやAPIで `agent` を呼び出す仕組みは、変更なしで動く |
| エージェント用の画面(Agents Window) | 作り直された新版がオープンベータ(試験公開)。VS Codeの内部構造に依存しなくなった |
| 公式サイト・文書 | cursor.com の料金や文書のページは、grok.com / docs.grok.com へ転送される |
| エディタ・過去の作業・他社モデル | 従来どおり使える(公式の説明) |

### 主な機能

- **Tab(補完)**: 書いている途中で次の編集案を示し、Tabキーで確定する
- **Agent(エージェント)**: 指示を受けて、複数ファイルの編集・コマンド実行・確認までを進める
- **Cloud Agents(クラウドエージェント)**: 手元のPCではなくクラウド上で作業させる。2026年12月からは、Slackのスレッドなどで複数人が同じエージェントに指示を足せる
- **Automations(自動実行)**: Slackの投稿や時刻などをきっかけに、決めた作業を走らせる
- **Bugbot(自動レビュー)**: プルリクエストをAIが点検する
- **Origin(コードの保管場所)**: GitHubのような保管サービス。作ったものをWebアプリとして公開する機能もある
- **音声での対話**: 2026年11月追加。作業中のエージェントに口頭で状況を聞ける

どの機能が使えるかはプランで決まる。**最安のPlusでは、Cloud Agents・Automations・Bugbot・Origin・他社モデルのどれも使えない。**

### 使えるモデルとOpenAIをめぐる経緯

選べるのは、自社モデル(Grok 4.5〜4.7、Composer 2.5)と、Anthropic・Google・OpenAI・Metaなどの他社モデルである。

OpenAIは2026年8月28日、SpaceXによる買収を理由にモデルの提供を11月12日で終えると発表していた。しかし期限当日に提供を一時延長し、**12月2日に新しい契約を結んで提供を続けることになった**。「CursorではGPTが使えなくなる」という秋までの解説は古い。ただし契約の期間や金額は公表されていない。

## 使いどころ・使い分け

| 状況 | 判断の目安 |
|---|---|
| エディタの中で、書きながらAIに手伝わせたい | 向いている。VS Codeに慣れた人は移りやすい |
| GrokやComposerなど自社モデルで足りる | 定額の枠で使えるため、費用を読みやすい |
| ClaudeやGPTを中心に使いたい | 割高・割安を試算してから。定額枠に入らないため、[Claude Code](../part11-ai-agents/claude-code-basics.md)や[OpenAI Codex](../part11-ai-agents/openai-codex-basics.md)を各社の契約で使う案と比べる |
| GitHubの課題管理・レビューと一体で使いたい | [GitHub Copilot](github-copilot-basics.md)を先に検討する |
| 仕事を丸ごと任せるのが主目的で、エディタは要らない | 委任型のエージェントと比べる([主要AIエージェントの比較と選び方](../part11-ai-agents/ai-agent-tools-comparison.md)) |
| 親会社やブランドの変化を避けたい | 長期の一括契約を避け、月払いで始める。乗り換え先を1つ試しておく |

製品どうしの詳しい比較は[コーディング支援AIの比較](coding-assistant-ai-comparison.md)を参照。

## 実務での使い方

### 料金(新規契約、2026年12月31日時点・税別)

個人向けは、X(旧Twitter)やGrokと共通の契約「The X Subscription」に統合された。

| プラン | 月額 | 使える量の目安 | 他社モデル(Claude・GPTなど) |
|---|---|---|---|
| Free | 0ドル | 少量 | 使えない |
| Plus | 8ドル | 基準 | 使えない |
| Premium | 30ドル | Plusの4倍 | 使える(別払い) |
| Super | 100ドル | Plusの15倍 | 使える(別払い) |
| Ultra | 200ドル | Plusの50倍 | 使える(別払い) |

チーム向けは席ごとの契約で、Premium 30ドル・Super 100ドル・Ultra 200ドル(1人・月)。1つのチームで混ぜてよい。Plusの席はない。Enterpriseは個別見積もりで、使用量の共有・請求書払い・アカウントの一括管理(SCIM)が加わる。

**使える量は週ごとの枠**で、エディタ・ターミナル・Cloud Agents・Grok Bot・Grokのチャットが同じ枠を分け合う。残量と回復日は、エディタの設定か grok.com/dashboard で確かめる。使い切ったら、回復を待つ・前払いクレジットで続ける・上のプランに移る、の3択になる。

### 他社モデルは「使った分だけ」になる

Premium以上でも、他社モデルは最初の1回から別払いになる。主な単価は次のとおり(100万トークンあたり。トークンは文字量の単位)。

| モデル | 入力 | 出力 | 支払い |
|---|---|---|---|
| Composer 2.5 | 0.5ドル | 2.5ドル | 週の枠に含む(超過分だけこの単価) |
| Grok 4.7 | 2ドル | 6ドル | 週の枠に含む(超過分だけこの単価) |
| Claude Sonnet 5.6 | 2ドル | 10ドル | 前払いクレジット |
| Claude Opus 5.6 | 4ドル | 20ドル | 前払いクレジット |
| GPT-6.2 Sol | 2ドル | 10ドル | 前払いクレジット |
| GPT-6.3 Astra | 8ドル | 40ドル | 前払いクレジット |

チームとEnterpriseでは、対象の他社モデルに100万トークンあたり0.25ドルの手数料が加わる。

**試算の例**: 1人が1か月にClaude Sonnet 5.6で入力2,000万・出力200万トークンを使うと、入力40ドル+出力20ドル=60ドル。Premiumの席30ドルと合わせて90ドルになる(キャッシュによる割引とチームの手数料を除いた単純計算)。「月30ドルの席」という理解のまま稟議を通すと、予算が足りなくなる。

### 旧Cursorの契約がある場合

- Hobby・Start・Pro・Pro+・Ultraと、Teamsの旧席(Standard 40ドル、Premium 120ドル)は**既存の契約者に限り続けられる**
- 旧プランには、自社モデル用と他社モデル用の**2つの月間枠**がある。他社モデルを多く使う人は、旧プランのほうが有利なことがある
- **新プランへの切り替えは取り消せない**。チームの統合も同じで、サポートに頼んでも戻せない
- 切り替える前に、直近1か月の利用量を他社モデルとそれ以外に分けて出し、新料金で計算し直す

### 管理者が最初に行う設定

1. **プライバシーモードを確かめる**: コードをAIの学習に使わせない設定。個人は「設定(Ctrl+Shift+J / MacはCmd+Shift+J)→ General → Privacy Mode」。チームは既定でオンだが、メンバーが切れないよう、管理画面(grok.com/dashboard/workspace-settings)で強制する
2. **追加利用の上限を決める**: 管理画面の請求の設定で月の上限額を入れる。自動チャージ(Auto Top-up)は、上限を決めてから使う
3. **公開の範囲を決める**: 作ったアプリを誰でも見られる形で公開してよいか、承認者は誰かを決める
4. **社内の手順書を直す**: `@Cursor` の表記、料金ページのURL、契約書上の製品名を更新する

### コピペで使える社内案内文

```
件名: Cursorの名称変更と利用ルールについて

開発ツール「Cursor」は、11月30日に「Grok Build」へ名称が変わりました。
使い方は大きく変わりませんが、次の点を守ってください。

1. Slackなどでエージェントを呼ぶときは「@Build」を使ってください
2. 個人の判断で新プランに切り替えないでください(元に戻せません)
3. Claude・GPTなど他社モデルの利用は、1人あたり月◯ドルまでとします
4. プライバシーモードは常にオンにしてください
5. 作ったアプリをURLで公開するときは、事前に◯◯の承認を受けてください

質問は #dev-tools までお願いします。
```

## 注意点・よくある誤解

- **「Grok Build」は1つの製品だけを指さない**: 旧Cursorのエディタのほか、ターミナル版やGrokのWeb画面でアプリを作る機能も同じ名前で呼ばれる。記事や見積もりを読むときは、どれの話かを確かめる
- **公開したアプリの閲覧範囲に注意する**: セキュリティ企業Clarocの調査として、Grok Buildで作られ公開されたアプリのうち、確認できた37,571件中35,578件がログインなしで開けたと2026年11月10日に報じられた。社内データを扱うものは、公開前にログアウトした状態でURLを開いて確かめる
- **自前のAPIキーでは保護の条件が変わる**: 自分で契約したAPIキーをつなぐと、「データを保持しない」という取り決めは適用されず、そのモデル提供元の規約に従う
- **自社インフラで動かしても、すべてが社内に閉じるわけではない**: Self-Hosted Machinesでは作業の実行は自社のマシンで行われるが、エージェントの判断処理はGrok Build側のクラウドで動く
- **古い料金記事に注意する**: 「Proは月20ドル」は旧プランの説明で、新規では選べない
- **AIが書いたコードのレビューは省けない**: 作る速さが上がるぶん、確認の量が増える。導入の効果は、書いた量ではなくリリースまでの日数や手戻りの数で測る

## 最初の一歩

社内の契約が旧プランか新プランかを、エンジニアか管理者に1つ聞く。旧プランなら、利用量の内訳を見るまで切り替えを止めておく。

## 関連トピック

- [コーディング支援AIの比較](coding-assistant-ai-comparison.md)
- [GitHub Copilotの基本(コーディング支援AI)](github-copilot-basics.md)
- [Windsurf(Devin Desktop)の基本](windsurf-basics.md)
- [Clineの基本](cline-basics.md)
- [Grok(xAI)の基本](../part03-ai-chat-tools/grok-basics.md)
- [海外のコーディング支援AI企業一覧](../part17-overseas-ai-companies/coding-assistant-ai-companies-overseas.md)

## 更新履歴

### 2026-12-31: Grok Buildへの改称と新料金に合わせて全面改訂
- **内容**: 名称・呼び出し方・料金(The X Subscription)・他社モデルの別払い・旧プランの扱いを公式文書で書き直した。「OpenAIのモデルが11月12日で使えなくなる」という旧記述を、12月2日の新契約による提供継続に訂正。費用の試算・管理者の設定・社内案内文を追加
- **出典**: [Grok「Cursor is now Grok Build」](https://grok.com/news/cursor-is-now-grok-build), [Grok Build Models & Pricing(公式文書)](https://docs.grok.com/build/agents-window/models-and-pricing), [Team Pricing(公式文書)](https://docs.grok.com/build/agents-window/account/teams/pricing), [Team plans(公式文書)](https://docs.grok.com/x-subscription/team-plans), [Privacy(公式ヘルプ)](https://docs.grok.com/build/agents-window/help/security-and-privacy/privacy), [Grok 料金ページ](https://grok.com/pricing), [Cursor Changelog](https://cursor.com/changelog), [The Next Web(改称)](https://thenextweb.com/news/grok-build-cursor-rename-spacexsi-agents-window), [ForkLog(OpenAIとの新契約)](https://forklog.com/en/openai-reverses-decision-to-disconnect-ai-models-from-elon-musks-grok-build/), [Data Studios(同)](https://www.datastudios.org/post/openai-keeps-gpt-6-models-in-grok-build-formerly-cursor-spacex-deal), [Runtime Wire(公開アプリの調査)](https://runtimewire.com/article/grok-build-apps-exposed-passive-dns-claroc-spacexsi)

### 2026-09-04: SpaceX買収完了・OpenAIのモデル提供終了・Bugbot・Self-Hosted Machinesを追記して最新化
- **内容**: SpaceXによるAnysphere買収が2026年8月14日に正式完了し、CursorがSpaceX新設部門「SpaceXAI」傘下の製品になったこと(株式転換株数・組織統合の詳細含む)、その直後にOpenAIが「支配権変更条項」を理由に2026年11月12日でCursorへのGPTモデル提供を打ち切ると発表した経緯(Cursorトラフィックの約5%との影響評価、Anthropicは逆に計算資源を増強する意向)、2026年9月1日投入のAnthropic最上位モデル「Claude Fable 5.1」(旧Fable 5の後継、キャッシュ読み込み75%減・誤検知減少)、自動コードレビュー機能「Bugbot」の詳細(2026年6月更新で高速化・低コスト化、2026年2月投入のAutofix、`/review`コマンド)、2026年9月2日投入の「Self-Hosted Machines」(自社インフラでエージェントを実行する新機能)、Composer 3(コードネームVega)が2026年9月4日時点でも未リリースだが内部チェックポイントが流出済みである状況を追記して全体を最新化
- **出典**: [SpaceX completes record $60 billion acquisition of AI coding platform Cursor - Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/spacex-completes-record-60-billion-131311785.html), [SpaceX closes $60B Cursor deal, folds it into SpaceXAI unit - AI Weekly](https://aiweekly.co/alerts/spacex-closes-60b-cursor-deal-folds-it-into-spacexai-unit), [Cursor Belongs to SpaceX Now. The Merge Took 9 Days - ThePlanetTools.ai](https://theplanettools.ai/blog/cursor-spacex-subsidiary-merger-closed-august-2026), [OpenAI to end model access to Cursor after acquisition by Elon Musk's SpaceX - CNBC](https://www.cnbc.com/2026/08/29/openai-cursor-spacex-model-access.html), [OpenAI Cuts Off Cursor After SpaceX's $60 Billion Takeover - Forbes](https://www.forbes.com/sites/jonmarkman/2026/08/31/openai-cuts-off-cursor-after-spacexs-60-billion-takeover/), [OpenAI plans to end Cursor model deal after SpaceX takeover, setting Nov. 12 cutoff - MLQ News](https://mlq.ai/news/openai-plans-to-end-cursor-model-deal-after-spacex-takeover-setting-nov-12-cutoff/), [OpenAI is leaving Cursor in November — here are your 3 options - Yahoo Tech](https://tech.yahoo.com/ai/chatgpt/articles/openai-leaving-cursor-november-3-114720745.html), [Introducing Claude Fable 5.1 and Claude Mythos 5.1 - Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-1), [Anthropic's Claude Fable 5.1 and Mythos 5.1 arrive with a 75% cost reduction for Fable cache reads - VentureBeat](https://venturebeat.com/technology/anthropics-claude-fable-5-1-and-mythos-5-1-arrive-with-a-75-cost-reduction-for-fable-cache-reads), [Bugbot is now over 3x faster, 22% cheaper, and finds 10% more bugs - digitalapplied](https://www.digitalapplied.com/blog/cursor-bugbot-90-second-reviews-june-2026-release), [Using Cursor Bugbot to autoreview and fix Claude Code PRs - WorkOS](https://workos.com/blog/cursor-bugbot-autoreview-claude-code-prs), [Bugbot Learns From Live Code Reviews - StartupHub.ai](https://www.startuphub.ai/ai-news/technology/2026/bugbot-learns-from-live-code-reviews), [Cursor lets companies run cloud coding agent workloads on their own infrastructure - developer-tech.com](https://www.developer-tech.com/news/cursor-self-hosted-cloud-agents/), [Cursor self-hosted machines move agents on-prem - StartupHub.ai](https://www.startuphub.ai/ai-news/artificial-intelligence/2026/cursor-self-hosted-machines-move-agents-on-prem), [Cursor Router: Automatic Model Routing Cuts AI Spend - digitalapplied](https://www.digitalapplied.com/blog/cursor-router-automatic-model-routing-cost-savings), [Leaked Cursor checkpoint allegedly reveals Composer 3 is in active testing - techcityauthority](https://www.techcityauthority.com/2026/07/cursor-composer-3-active-testing.html), [GPT-5.6: Frontier intelligence that scales with your ambition - OpenAI](https://openai.com/index/gpt-5-6/)

### 2026-08-14: モデル世代交代・Cursor Router・iOSアプリ・Grok Bot・買収動向を最新化
- **内容**: AnthropicのClaude Sonnet 5(2026年6月末)・Claude Opus 5(2026年7月24日)・最上位Claude Fable 5への世代交代、xAI Grok 4.6の投入(2026年8月12日から1週間の50%割引)、Autoモードを支える新基盤「Cursor Router」(Intelligence/Balance/Costの3方式、2026年7月下旬投入)、公開ベータのモバイルアプリ「Cursor for iOS」、インド限定の廉価プラン「Cursor Start」(月額649ルピー、2026年7月28日投入)、xAIの常時稼働エージェント「Grok Bot」のUltra/Teams Premiumへのバンドル(2026年8月11日)、次世代自社モデル「Composer 3」(コードネームVega、1.5兆パラメータ、Compileで予告済み・未リリース)、SpaceXによるAnysphere買収が2026年8月14日時点でも規制承認待ちで未完了である現状(違約金・解約金の規模含む)を追記して全体を最新化
- **出典**: [Anthropic launches Claude Sonnet 5 as a cheaper way to run agents - TechCrunch](https://techcrunch.com/2026/06/30/anthropic-launches-claude-sonnet-5-as-a-cheaper-way-to-run-agents/), [Anthropic releases new model, Opus 5 - Axios](https://www.axios.com/2026/07/24/anthropic-releases-new-model-opus-5), [Anthropic releases Claude Opus 5 - Fortune](https://fortune.com/2026/07/24/anthropic-debuts-claude-opus-5-with-feature-that-lets-users-toggle-between-cost-and-capability/), [How Cursor Router chooses the right model for the task - Cursor Blog](https://cursor.com/blog/how-cursor-router-works), [Cursor Router - Cursor Changelog](https://cursor.com/changelog/router), [Cursor Router Updates Auto Intelligence and Auto Balance - AI Catchup](https://aicatchup.com/news/cursor-router-auto-intelligence-balance), [Cursor Mobile App for iOS - Cursor Changelog](https://cursor.com/changelog/ios-mobile-app), [Build from anywhere with Cursor for iOS - Cursor Blog](https://cursor.com/blog/ios-mobile-app), [Cursor Debuts ₹649 India Plan as AI Price Battle Heats Up - SQ Magazine](https://sqmagazine.co.uk/cursor-launches-india-only-plan/), [Introducing Grok Bot - x.ai](https://x.ai/news/introducing-grok-bot), [SpaceXAI's Grok Bot turns agents into persistent digital coworkers - VentureBeat](https://venturebeat.com/orchestration/spacexais-grok-bot-turns-agents-into-persistent-digital-coworkers-that-can-operate-your-apps-for-120-per-month), [Cursor Composer 3 Leaks: What We Know - Memeburn](https://memeburn.com/cursor-composer-3-leaks-what-we-know/), [Cursor Drops Composer 3, a 1.5T-Parameter Model Trained on SpaceX's Supercomputer - AlphaSignal](https://alphasignal.ai/news/cursor-drops-composer-3-a-1-5t-parameter-model-trained-on-spacex-s-supercomputer), [SpaceX Finalizes Regulatory Procedures to Close $60 Billion Acquisition of AI Platform Cursor - SatNews](https://satnews.com/2026/08/12/spacex-finalizes-regulatory-procedures-to-close-60-billion-acquisition-of-ai-platform-cursor/), [Cursor AI Models: Benchmarks & Pricing (August 2026) - BenchLM.ai](https://benchlm.ai/providers/cursor)

### 2026-07-23: 料金・モデル・買収動向・JetBrains対応を最新化
- **内容**: Composer 2.5(Kimi K2.5系列ベース)への刷新と価格・ベンチマーク、2026年6月改定のTeams料金(標準席/Premium席・利用枠の2プール化)、ACP経由のJetBrains対応(2026年3月・機能限定である点)、SpaceXによるAnysphere買収が2026年7月23日時点でも規制承認待ちで未完了である現状、ARRの成長推移(2026年6月時点で約40億ドル)、Windsurfの「Devin Desktop」への改称、Claude Codeとの比較を追記して全体を最新化
- **出典**: [Cursor Pricing July 2026: Free, Pro, Ultra and Teams Costs - NxCode](https://www.nxcode.io/resources/news/cursor-ai-pricing-plans-guide-2026), [Cursor Teams Upgrades Pricing for Predictability - StartupHub.ai](https://www.startuphub.ai/ai-news/technology/2026/cursor-teams-upgrades-pricing-for-predictability), [Cursor Teams Splits Usage Pools, Adds Premium Seat July 1 2026 - SONNET CODE](https://www.sonnetcode.com/blog/cursor-teams-composer-25-premium-seat-july-2026), [Cursor Composer 2.5: third on the Coding Agent Index and ~10-60x lower cost than rivals - Artificial Analysis](https://artificialanalysis.ai/articles/cursor-composer-2-5-coding-agent-index), [Cursor bets on cheaper coding with Composer 2.5 and Kimi K2.5 - The New Stack](https://thenewstack.io/cursor-composer-benchmarks/), [Cursor AI Models: Complete Guide 2026 - TechJack Solutions](https://techjacksolutions.com/ai-tools/cursor/cursor-models/), [Cursor Joined the ACP Registry and Is Now Live in Your JetBrains IDE - The JetBrains Blog](https://blog.jetbrains.com/ai/2026/03/cursor-joined-the-acp-registry-and-is-now-live-in-your-jetbrains-ide/), [CursorJ Plugin for JetBrains IDEs - JetBrains Marketplace](https://plugins.jetbrains.com/plugin/30583-cursorj), [SpaceX to acquire the AI coding startup Cursor for $60 billion - CNBC](https://www.cnbc.com/2026/06/16/spacex-spcx-cursor-acquisition-ipo.html), [SpaceX Cursor Acquisition: Deal Status, Timeline, Developer Impact - KyenAI](https://www.kyenai.com/articles/spacex-cursor-acquisition-2026), [Cursor by Anysphere Revenue 2026: $4B Est. ARR - Latka](https://getlatka.com/companies/cursor.com), [Windsurf Is Now Devin Desktop: What Users Should Do - Digital Applied](https://www.digitalapplied.com/blog/windsurf-becomes-devin-desktop-ide-migration-2026), [Cursor vs Claude Code vs GitHub Copilot 2026: The Ultimate Comparison - NxCode](https://www.nxcode.io/resources/news/cursor-vs-claude-code-vs-github-copilot-2026-ultimate-comparison), [Cursor Enterprise Security: SOC 2, Admin Policy, Self-Host Reality (2026) - vibe-eval.com](https://vibe-eval.com/ai-security/cursor-enterprise-security/)

### 2026-07-06: 初版執筆
- **内容**: CursorのTab補完・Chat・Agent・Composer・Background Agent・Automations等の主要機能、複数モデル対応と自社モデル(Fusion・Composer)、2026年6月時点の個人向け・組織向け料金プラン、GitHub Copilot・Windsurf・Cline との比較、2026年6月に発表されたSpaceXによる買収の動向、非エンジニア向けの導入判断ポイントをまとめた初版を執筆
- **出典**: [Cursor Pricing 2026: All 6 Plans - No Code MBA](https://www.nocode.mba/articles/cursor-pricing), [Improvements to Teams Pricing - Cursor Blog](https://cursor.com/blog/teams-pricing-june-2026), [Cursor AI Models: Complete Guide 2026 - TechJack Solutions](https://techjacksolutions.com/ai-tools/cursor/cursor-models/), [Cursor (company) - Wikipedia](https://en.wikipedia.org/wiki/Cursor_(company)), [SpaceX to acquire the AI coding startup Cursor for $60 billion - CNBC](https://www.cnbc.com/2026/06/16/spacex-spcx-cursor-acquisition-ipo.html), [SpaceX to acquire Cursor for $60B in stock - TechCrunch](https://techcrunch.com/2026/06/16/spacex-to-acquire-cursor-for-60b-in-stock-days-after-blockbuster-ipo/), [Windsurf Pricing In 2026 - CloudZero](https://www.cloudzero.com/blog/windsurf-pricing/), [Cognition's acquisition of Windsurf - Cognition Blog](https://cognition.com/blog/windsurf), [Cline Pricing 2026 - CostBench](https://costbench.com/software/ai-coding-assistants/cline/)
