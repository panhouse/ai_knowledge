---
title: "Zapierの基本"
part: 10
chapter: 第3章 自動化・連携ツール
tags: [Zapier, 自動化, ノーコード, AIエージェント]
created: 2026-07-06
updated: 2026-12-24
---

# Zapierの基本

## これは何か

「問い合わせフォームの回答をいちいちスプレッドシートに転記している」「新規リードが来たらSlackで通知したいが、エンジニアの手を借りずに自分たちで自動化を組みたい」——こうした部門レベルの業務自動化を、プログラミング知識なしで実現する最も老舗かつ利用者数の多いツールがZapier(ザピアー)である。2011年創業のクラウド専業サービスで、Gmail・Slack・Google スプレッドシート・Salesforceなど9,000以上のアプリ同士を「Zap(ザップ)」という単位でつなぎ、トリガー(処理の起点)とアクション(実際の処理)を選ぶだけでノーコードの自動化フローを作れる。すでに社内の非AI自動化でZapierを使っている企業は多いが、近年はAIエージェント機能「Zapier Agents」、自然言語でZapを組み立てる「Zapier Copilot」、ChatGPT・ClaudeなどのAIクライアントからZapierの連携先を直接操作できる「Zapier MCP」を追加し、単なる連携ツールから「AIも扱えるオーケストレーション基盤」へと進化している。

## 仕組み・背景

Zapierの基本単位は「Zap」で、1つのトリガー(例: フォーム送信、新着メール受信、スプレッドシートの行追加)と、それに続く1つ以上のアクション(例: Slackに投稿、AIに分類させる、CRMにレコードを追加)を組み合わせて作る。[n8n](./n8n-basics.md)の「ノード」や[Make](./make-basics.md)の「モジュール」と考え方は同じだが、Zapierは画面をできるだけシンプルに保ち、非エンジニアが迷わず設定できることを最優先に設計されている。

### AI関連の仕組み

2023年以降、Zapierは段階的にAI機能を追加してきた。2026年12月時点で中心となるのは次の4つである。

- **Zapier Copilot**: 「Slackにメッセージを送るステップを追加して」のように自然言語で指示すると、AIがZapの構成(トリガー・アクション・フィールドのマッピング)を自動生成する機能。Zap・Tables(表形式データベース)・Interfaces(簡易な業務アプリ作成機能)・Chatbots・Agentsなど、Zapierの全プロダクトを横断してAIが編集を支援する。変更ごとに「チェックポイント」が作られ、1クリックで元に戻せる(2026年に入り、エージェントのバージョン管理・公開機能も追加された)。
- **Zapier Agents(旧称: Zapier Central)**: 自律的に判断してタスクを遂行する「AIチームメイト」を作る機能。指示文で「何をトリガーに、どのアプリを使って、何をすべきか」を記述するだけでエージェントが組める。PII(個人情報)・プロンプトインジェクション・有害な言い回しなどを検知して出力をブロック・エスカレーションする「AI Guardrails」、任意のLLMを指定できる「Bring Your Own Model」、過去の対話・処理結果を保持する「Memory」といった機能を備え、9,000以上のアプリに対して行動できる。Zapier MCPが「その場でAIに指示して即実行させる」のに対し、Agentsは「一度設定すれば人手を介さずバックグラウンドで動き続ける」用途に向く。2026年に入り、Zapier Agentsは通常のZap(タスク課金)とは別建ての独立アドオン製品として再編され、課金単位も「アクティビティ(activity、エージェントが1回ツールを使う・Web検索する・ナレッジを参照するなど行動するたびに1件とカウント)」という専用の指標に切り替わっている(詳細は後述の料金プランを参照)。
- **Zapier MCP**: MCP(Model Context Protocol、AIアシスタントが外部ツール・データに接続するための標準規格。詳細は[MCPの基礎](../part09-api-development/mcp-basics.md)を参照)に対応したホスト型サーバーで、Claude・ChatGPT・Cursorなど任意のMCPクライアントから、Zapierが持つ9,000以上のアプリ・3万以上のアクションを自然言語のツール呼び出しとして直接実行できる機能。個別アプリごとのAPI連携コードを書く必要がなく、全プランで使える。呼び出しは2027年1月5日(米国東部時間の正午)まで無料で、その後は1回につき1タスクを消費する。旧来の「AI Actions」(ChatGPTなど外部AIからZapierのアクションを呼び出す機能)は開発が終了しており、Zapierは新規に組む場合はZapier MCPへの移行を推奨している。
- **Next Gen Zaps**: AIエージェントが組み立てる新しい形のZap。ClaudeやChatGPTなどをZapier MCPにつなぎ、作りたい流れを文章で伝えると、エージェントが作成とテストを行う。できあがったZapはZapier側で動く。無料プランではアクション1つまで。公開後の見守り機能もあり、失敗した実行の原因を調べて直す。**初期設定では、Zapierが低リスクと判定した修正は人の承認なしで反映される**。勝手に変わると困る業務では、「Healing」を「Suggest fixes」(提案のみ)に変えておく。

これらは2025年から2026年にかけて有料プランに標準搭載されるようになり、Zaps(ワークフロー)・Agents・Copilot・MCP・Tables・Interfaces・Forms・Canvas(ワークフロー図)・Chatbotsという製品群が「1つのプラットフォーム」としてまとめて提供される形に整理されている。

## 使いどころ・使い分け

| やりたいこと | 向いているツール |
|---|---|
| プログラミング知識がないメンバーが最短で自動化を始めたい、対応アプリ数を重視したい | Zapier(9,000以上のアプリ連携数は業界最多クラス) |
| 複数のSaaS・DB・社内システムをつなぎ、AIをその中の1ステップとして使いたい | Zapier・[Make](./make-basics.md)・[n8n](./n8n-basics.md) |
| AIチャットボット・社内RAG検索アプリなど「AI利用そのもの」が主目的 | [Dify](./dify-basics.md)(RAG・プロンプト管理・チャットUIが標準装備) |
| セキュリティ・データ主権を重視し自社サーバーで運用したい | n8n(セルフホスト無料。Zapier・Makeはクラウド専用) |
| 複雑な条件分岐やコードによる細かいデータ加工が必要 | n8n(Codeノードで直接JavaScript/Pythonを実行できる) |
| 自律的に判断して複数アプリを横断操作するAIエージェントを、非エンジニアがGUIだけで作りたい | Zapier(Zapier Agents)。次点でMake AI Agents |

比較表([n8nの基本](./n8n-basics.md)・[Makeの基本](./make-basics.md)の比較表と対応。2026年7月時点の目安。料金・仕様は変更されやすいため各公式サイトで最終確認すること)

| 項目 | Zapier | n8n | Make | Dify |
|---|---|---|---|---|
| 主な用途 | 汎用ワークフロー自動化(連携アプリ数が最多クラス) | 汎用ワークフロー自動化(AIは機能の1つ) | 汎用ワークフロー自動化 | AIチャットボット/RAGアプリ構築 |
| AI機能 | Zapier Agents(自律型AIエージェント)、Zapier Copilot(自然言語でのZap自動生成)、Zapier MCP(外部AIクライアントからの直接操作) | AI Agentノード、主要LLM全対応、LangChain統合 | OpenAI/Anthropic/Gemini等の公式モジュール、Make AI Agents | LLM呼び出しが中核機能、RAGが標準搭載 |
| セルフホスト | 不可(クラウド専用) | 可(無料、要インフラ管理) | 不可(クラウド専用) | 可(無料、要インフラ管理) |
| 料金モデル | タスク(1アクションステップの実行)課金 | セルフホスト無料/クラウドは実行(ワークフロー1回の実行)課金 | クレジット課金(標準モジュール実行1回=1クレジットが基本) | セルフホスト無料/クラウドはメンバー数・アプリ数等で段階課金 |
| 学習コストの目安 | 低(非エンジニア向けに設計、対応アプリ数が多く迷いにくい) | 中〜高(ノードの概念・データ構造の理解が必要) | 低〜中 | 中(AI特化のため機能は絞られている) |

「AIの生成・判断が主目的ならDify、業務システム間の連携が主目的でAIはその一部ならZapier/Make/n8n」という大枠は3ツール共通だが、その中でも「対応アプリ数の広さ・ブランド認知度・とにかく迷わず使い始められること」を最優先するならZapier、「画面の分かりやすさと価格の手頃さ」ならMake、「柔軟性・セルフホスト可否・複雑なロジック」ならn8nという住み分けが実務上の目安になる。ZapierとMakeは近い競合関係にあり、一般にZapierの方が連携アプリ数・ブランド認知度で先行し、Makeはより複雑な分岐・データ加工を視覚的に組みやすい代わりに画面の情報量がやや多い。

## 実務での使い方

### Zap作成の基本手順(画面の場所)

1. zapier.comでサインアップ後、左メニューの「Zaps」→右上の「Create Zap(Zapを作成)」をクリックする
2. 「Trigger(トリガー)」の検索窓にアプリ名(例: 「Google Forms」「Gmail」)を入力し、起点となるイベントを選ぶ
3. 「+」でアクションを追加し、同様にアプリ名で検索する。AIを使う場合は「AI by Zapier」アクション、またはOpenAI・Anthropic・Google Geminiなど各社の公式連携アクションを選ぶ
4. 各ステップをクリックすると右側に設定パネルが開き、対象サービスのアカウント接続とフィールドのマッピングを行う
5. 画面上部の「Test step(テスト実行)」で各ステップの入出力を確認する
6. 問題なければ画面右上の「Publish(公開)」でZapを有効化し、常時稼働させる

AIエージェントを作る場合は左メニューの「Agents」から「Create agent」を選び、テンプレートを使うか、指示文(何をトリガーに、どのアプリを使って、何をすべきか)を自然言語で入力する。作成中はZapier Copilotが右側に開き、アクションの追加やエラー調査を対話形式で支援してくれる。

外部のAIクライアント(Claude・ChatGPT・Cursorなど)からZapierを直接操作したい場合は、mcp.zapier.comにアクセスして「+ New MCP Server」からサーバーを作成し、発行されたURLを各AIクライアントのMCP設定に登録する。設定後は、そのAIクライアントに「Slackの#salesチャンネルに今日の予定を投稿して」のように話しかけるだけで、Zapierに接続済みのアプリへ実際にアクションを実行させられる。

### 料金プラン(2026年12月時点、公式サイト)

課金の単位は「タスク」で、Zapが実際にアプリへ書き込み・読み込みなどのアクションを実行するたびに1タスクとしてカウントされる(トリガーの検知自体、およびFilter・Paths・Formatter・Delay・Tables・Formsなどの組み込みツールのステップは通常タスクにカウントされない)。ステップ数の多いZapほどタスク消費が早い点が、n8n(ワークフロー1回の実行単位)・Make(クレジット単位)との課金モデルの違いになる。

AIを使う工程は、選ぶモデルで消費が変わる。

| 使い方 | 消費タスク(1ステップあたり) |
|---|---|
| AI by Zapier: 標準モデル、または自社で契約したモデル | 1 |
| AI by Zapier: 上位モデル(Advanced) | 3 |
| AI by Zapier: 最上位モデル(Premium) | 5 |
| Zapier MCPの呼び出し | 2027年1月5日まで0、以後1 |
| Code by Zapier | 1(長時間の実行は追加あり) |

| プラン | 料金(月額目安) | タスク数/月の目安 | 主な特徴 |
|---|---|---|---|
| Free | 無料 | 100タスク | Zapは1トリガー+1アクションの2ステップのみ。AI by Zapierは使えない。Zapier MCPやAgentsの基本機能は利用可 |
| Professional | 年払いで約$19.99/月〜、月払いで約$29.99/月〜(いずれも750タスクの場合。2,000タスクなら年払いで$49/月、1万タスクなら$129/月) | 750〜200万タスク | マルチステップZap、条件分岐(Paths)、Webhook、AIフィールドなどが利用可能 |
| Team | 年払いで約$69/月、月払いで約$103.50/月(いずれも25ユーザーまで) | 2,000〜200万タスク | 複数ユーザー・ロール管理、Zap共有、SAML SSO |
| Enterprise | 個別見積り | 個別(年間のタスク枠) | ユーザー数無制限、高度な管理者権限・ガバナンス、専任担当者 |

月間のタスク上限に達したときの動きは、「Pay-per-task(従量課金)」の設定で決まる。

- **オフの場合**: 新しい実行は保留され、翌月の更新かプラン変更まで進まない。業務が止まるので、残りのタスク数を定期的に見る
- **オンの場合**: 動き続け、超過分が割増で課金される。割増は年払いで通常単価の1.25倍、月払いで2.5倍。使用量が契約タスク数の3倍に達すると止まる

### Zapier Agentsの料金(Zap本体とは別課金)

前述のとおりZapier Agentsは、通常のZap(タスク課金)とは切り離された別の契約になっている。公式の料金ページは「全プランで基本機能を使え、上位機能は追加購入」とだけ説明している。下の数値は2026年12月時点の第三者メディアによる目安なので、契約前に購入画面で確かめる。

| プラン | 料金(月額目安) | アクティビティ数/月の目安 |
|---|---|---|
| Free | 無料 | 400アクティビティ |
| Pro | 年払いで約$33.33/月、月払いで約$50/月 | 1,500アクティビティ |
| Enterprise | 個別見積り | 契約に応じたカスタム枠 |

アクティビティは「エージェントがトリガーに反応する・ツール(アクション)を実行する・Webを検索する・接続済みのナレッジを参照する・メッセージを送る」など、エージェントが何か1つの行動を起こすたびに1件としてカウントされる、Zapタスクとは別枠の消費量である。1つの仕事で複数のアクティビティを使うため、試しに動かして1件あたりの消費を数えてから本番に移す。

### 実務ユースケース例:フォーム回答をAIで分類してSlackに通知

構成は「Google Forms(トリガー)→ AI by Zapier(または OpenAI/Anthropic)アクションで分類 → Slackアクションで投稿」という3ステップ。

1. **Google Formsトリガー**: 「New Form Response(新しい回答)」をトリガーイベントに設定する
2. **AIアクションのプロンプト例(コピペ可)**
   ```
   以下の問い合わせ内容を読み、次の3カテゴリのいずれか1語だけで分類してください。
   カテゴリ: 「見積依頼」「クレーム」「その他」

   問い合わせ内容:
   {{フォームの回答本文}}
   ```
3. **Slackアクション(Send Channel Message)**: 投稿先チャンネルを指定し、メッセージ本文に「フォーム回答: {{回答本文}} / 分類結果: {{前段AIアクションの出力}}」のように前段ステップの出力を変数として埋め込む

同じ構成で、後段のアクションをGoogle スプレッドシートへの記録やCRMへのレコード追加に差し替えれば、他業務にもそのまま応用できる。

## 注意点・よくある誤解

- **タスク課金は「ステップ数」に直結する**: マルチステップZapほど1回の起動で消費するタスク数が増えるため、AIによる分類・要約などをZapに組み込むほど、n8n(実行単位)・Make(クレジット単位)と比べて見積りが割高になりやすい。大量処理を想定するなら、ステップ数とタスク単価を必ず事前計算する
- **Freeプランは2ステップ限定**: 「トリガー+アクション1つ」しか組めないため、フォーム回答→AI分類→Slack通知のような3ステップ以上のZapを試すには、最初からProfessional以上の有料プランが必要になる
- **上限に達したときの動きを先に決めておく**: Pay-per-taskがオフなら自動化が止まり、オンなら割増で課金され続ける(最大で契約タスク数の3倍まで)。止まると困る業務があるならオンにし、使用量の通知とあわせて管理する
- **「AI Actions」は開発終了、新規に組むならZapier MCPを使う**: 外部AIからZapierを操作する旧機能「AI Actions」はすでに開発が終了しており、Zapierは新規のAI連携についてZapier MCPへの移行を推奨している。既存の解説記事にAI Actionsの手順が残っている場合は古い情報の可能性が高い
- **Zapier MCPの無料期間は2027年1月5日まで**: それ以降は1回の呼び出しで1タスクを消費し、月間の上限に含まれる。AIエージェントは1つの依頼で何度も呼び出すことがあるので、無料のうちに月の呼び出し回数を確かめ、足りないならプランを見直す
- **Zapier AgentsはZapのタスク課金とは別に、アドオン料金が発生する**: Zapier Agentsは2026年に入り独立アドオン化され、課金単位も「アクティビティ」というZapタスクとは別建ての指標になった。「Zapierを契約していればAgentsも追加料金なしで使える」という誤解をしないこと。既存のプランでどこまで無料枠(Free相当の400アクティビティ)で足りるかを先に確認してから本格運用する
- **即時性・複雑なロジックには限界がある**: トリガーがポーリング型(定期的な巡回検知、目安として15分間隔)の場合、反映まで数分〜十数分のラグが出ることがある。即時性が必要ならWebhookトリガーを使う。また複雑な繰り返し処理やコードによる細かいデータ加工は、n8nのCodeノードのような自由度には及ばない
- **データがZapierという第三者SaaSを経由する**: 業務データがZapierのクラウド上を経由するため、社内のデータ主権・セキュリティ規定によっては利用可否の確認が必要になる。厳格な自社管理が必要な場合はn8nのセルフホストが選択肢になる
- **AIのモデル選びで消費が最大5倍変わる**: AI by Zapierは、標準モデルなら1ステップ1タスク、最上位モデルなら5タスクを使う。分類や短い要約は標準モデルで試し、品質が足りないときだけ上げる

## 最初の一歩

zapier.comで無料アカウントを作成し、「Google Forms(またはGmail)→ AI by Zapierで分類・要約 → Slack通知」という3ステップのZapを1つ作り(2ステップ超のためProfessionalの無料トライアルを使う)、「Test step」で実際に動かしてみる。

## 関連トピック

- [n8nの基本](./n8n-basics.md)
- [Makeの基本](./make-basics.md)
- [Difyとは何か](./dify-basics.md)

## 更新履歴

### 2026-12-24: MCPの課金・上限到達時の動きを訂正し、Next Gen Zapsを追加
- **内容**: Zapier MCPの呼び出しを「1回2タスク」から「2027年1月5日まで無料、以後1タスク」へ訂正。上限到達時は「停止せず稼働を続ける」としていた説明を、Pay-per-taskの設定で保留か割増課金に分かれる形に訂正。モデル別のタスク消費表と、AIエージェントが組み立てるNext Gen Zaps(自動修正の初期設定を含む)を追加
- **出典**: [Zapier Pricing](https://zapier.com/pricing) / [Zapier Rates](https://zapier.com/pricing/rates) / [Zapier Help: How pay-per-task billing works](https://help.zapier.com/hc/en-us/articles/15279018245901) / [Zapier Docs: Agentic management](https://docs.zapier.com/zaps/agentic-management-in-zaps) / [Zapier Docs: Build a Zap with your MCP client](https://docs.zapier.com/mcp/get-started/build-a-workflow) / [The Rundown AI: Zapier Agents(第三者メディア)](https://www.therundown.ai/tools/zapier-agents)

### 2026-09-16: Zapier Agentsの独立課金化を反映して最新化
- **内容**: Zapier Agentsが2026年に入り、通常のZap(タスク課金)とは切り離された独立アドオン製品として再編され、課金単位が「アクティビティ」(エージェントのツール実行・Web検索・ナレッジ参照などの行動1回につき1件)に変わったことを反映。「AI関連の仕組み」にAgentsの課金体系変更を追記し、「料金プラン」にZapier Agents専用の料金表(Free 400アクティビティ/月、Pro 1,500アクティビティ/月で年払い約$33.33/月、Enterprise個別見積り)を新設。「注意点」に、AgentsがZapのタスク課金とは別にアドオン料金が発生する点を追記
- **出典**: [Zapier Pricing 公式](https://zapier.com/pricing)、[Zapier Agents: Pricing, Limits, and 5 Alternatives (usecarly.com)](https://www.usecarly.com/blog/zapier-agents-alternatives/)

### 2026-07-30: AI連携機能をZapier MCP中心に最新化
- **内容**: 旧機能「AI Actions」が開発終了しZapier MCPへ移行推奨となったことを反映し、「これは何か」「AI関連の仕組み」「比較表」「実務での使い方(MCPサーバーの作成手順)」「注意点」の各節を更新。料金プランは年払い/月払いの両方の金額を明記し、超過課金が上限の最大3倍まで発生し得る点、Zapier MCPの呼び出しも1回2タスクを消費する点を追記。ポーリング型トリガーの検知間隔(目安15分)も具体化
- **出典**: [Zapier Pricing 公式](https://zapier.com/pricing)、[Use Zapier MCP with your client (Zapier Help)](https://help.zapier.com/hc/en-us/articles/36265392843917-Use-Zapier-MCP-with-your-client)、[Connect AI tools to 9,000 apps with Zapier MCP (Zapier公式)](https://zapier.com/mcp)、[Zapier MCP: Perform 30,000+ actions in your AI tool (Zapier公式ブログ)](https://zapier.com/blog/zapier-mcp-guide/)、[Zapier MCP vs Agents (MindStudio)](https://www.mindstudio.ai/blog/zapier-mcp-vs-native-integrations-ai-agents)、[Get Started - Zapier AI Actions(開発終了の告知を含む公式ドキュメント)](https://actions.zapier.com/docs/platform/gpt/)、[What's included in Zapier's Free plan? (Zapier Help)](https://help.zapier.com/hc/en-us/articles/32337438839565-What-s-included-in-Zapier-s-Free-plan)、[Zap limits (Zapier Help)](https://help.zapier.com/hc/en-us/articles/8496181445261-Zap-limits)、[Zapier Pricing Breakdown 2026 (Activepieces、月払い/年払いの金額差・超過課金の上限)](https://www.activepieces.com/blog/zapier-pricing)、[What is Zapier Copilot? (Zapier Help、バージョン管理・公開機能の追加)](https://help.zapier.com/hc/en-us/articles/38215656607757-What-is-Zapier-Copilot)
- **注記**: 料金プラン名・タスク数・金額は第三者メディアの記載をもとにした2026年7月時点の目安。掲載・記事化前に zapier.com/pricing で最終確認を推奨

### 2026-07-06: 初版執筆
- **内容**: Zapierの概要(Zapという基本単位、9,000以上のアプリ連携)、AI関連機能(Zapier Copilot、Zapier Agents〈旧Zapier Central〉、AI Actions)、n8n/Make/Difyとの比較表、Zap作成の画面操作手順、料金プラン(タスク課金モデル)、フォーム回答のAI分類→Slack通知の実装例を整理
- **出典**: [Zapier Pricing 公式](https://zapier.com/pricing)、[Zapier Pricing 2026 (No Code MBA)](https://www.nocode.mba/articles/zapier-pricing-2026)、[Zapier Pricing Breakdown 2026 (Activepieces)](https://www.activepieces.com/blog/zapier-pricing)、[Build an agent in Zapier Agents (Zapier Help)](https://help.zapier.com/hc/en-us/articles/24393442652557-Build-an-agent-in-Zapier-Agents)、[Build AI teammates with Zapier Agents (Zapier公式)](https://zapier.com/agents)、[Zapier AI Agents 2026 Complete Guide (Sacesta)](https://www.sacesta.com/our-work/blog/zapier-ai-agents-complete-guide-2026)、[Zapier Agents: Combine AI agents with automation (Zapier公式ブログ)](https://zapier.com/blog/zapier-agents-guide/)、[Generate Zap outlines using natural language and AI (Zapier Help)](https://help.zapier.com/hc/en-us/articles/15705185924621-Generate-Zap-outlines-using-natural-language-and-the-power-of-AI-Beta)、[What is Zapier Copilot? (Zapier Help)](https://help.zapier.com/hc/en-us/articles/38215656607757-What-is-Zapier-Copilot)、[Zapier Copilot: Build systems even faster with AI (Zapier公式ブログ)](https://zapier.com/blog/zapier-copilot-guide/)、[Zapier Adds Copilot Assistant and Enterprise-Grade Governance (SD Times)](https://sdtimes.com/zapier-adds-copilot-assistant-and-enterprise-grade-governance-to-ai-orchestration-platform/)
- **注記**: 料金プラン名・タスク数・金額は第三者メディアの記載をもとにした2026年7月時点の目安。掲載・記事化前に zapier.com/pricing で最終確認を推奨
