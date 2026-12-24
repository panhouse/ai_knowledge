---
title: "n8nの基本"
part: 10
chapter: 第3章 自動化・連携ツール
tags: [n8n, ワークフロー自動化, ノーコード, セルフホスト, AIエージェント, 統合, MCP]
created: 2026-07-06
updated: 2026-12-24
---

# n8nの基本

## これは何か

「Gmailに新着メールが来たら内容をAIに要約させ、その結果をSlackに自動投稿したい」「CRMとGoogleスプレッドシートと社内システムをつないで、AIによる判断を1ステップだけ挟みたい」——こうした「複数の業務ツールをつなぐ自動化に、AIの処理を1パーツとして組み込みたい」というニーズに応えるのがn8n(エヌエイトエヌ)である。ノードと呼ばれる処理ブロックを画面上でつなぐビジュアル型のワークフロー自動化ツールで、Gmail・Slack・Google スプレッドシート・Notion・各種CRMなど1,500以上のサービスとの連携ノードを標準搭載し、OpenAI・Anthropic・GeminiなどのLLM(大規模言語モデル)を呼び出すAIノードも組み込みで使える。[Dify](./dify-basics.md)がAIチャットボット・RAGアプリづくりに特化したエンジンであるのに対し、n8nは「AIも使える汎用の業務自動化ツール」という位置づけが基本的な違いになる。2026年は変化が大きく、ClaudeやCursorなどのAIアシスタントに自然言語でワークフローを作らせる機能(MCPサーバー機能)、ワークフローとは別にエージェントを育てる「Agents」(プレビュー)が加わり、11月26日には大型更新のn8n 3.0が正式版になった。すでに自社サーバーで動かしている会社は、更新前の確認が必要である(後述)。

## 仕組み・背景

n8nはキャンバス上に「トリガー(処理の起点。例: 新着メール受信、スケジュール実行、Webhook受信)」と「アクション(実際の処理。例: Slackに投稿、スプレッドシートに書き込み、LLMを呼び出す)」のノードを配置し、線でつないで実行順序を定義する。この基本構造はDifyのワークフローと似ているが、n8nはもともと「多数の業務システムをつなぐ統合ハブ」として作られており、連携できるサービスの数と種類の広さが最大の特徴になっている。

n8nは2019年創業のドイツ発スタートアップが開発するOSS(オープンソースソフトウェア)で、ライセンスは独自の「Sustainable Use License(サステナブル・ユース・ライセンス)」という"fair-code(フェアコード)"モデルを採用している。ソースコードは誰でも閲覧・自社利用でき、社内の業務自動化に使う分には制限がないが、n8nの機能価値がそのまま製品価値になるような「n8nを丸ごとホスティングして転売する」といった使い方は禁止されている点がApache/MIT系の完全なオープンソースとは異なる。2025年3月に約60億円(6,000万ドル)、同年10月にはシリーズCで約270億円(1.8億ドル)を調達して評価額2,500億円(25億ドル)規模となり、2026年5月にはSAPが戦略出資して評価額が5,200億円(52億ドル)規模に達したと報じられ、年間経常収益(ARR)が1億ドルを超え、エンタープライズ顧客1,400社以上・月間アクティブな開発者/ビルダーが170万人規模に達したと伝えられるなど、資金調達・利用規模の両面で急拡大が続いている企業である。

### AI関連の仕組み

2023年以降、n8nはAIワークフロー機能を強化し、LangChainをベースにした「AI Agent(AIエージェント)」ノードを搭載している。AIエージェントワークフローは通常、次の要素で構成される。

- **トリガーノード**: Webhook・スケジューラー・チャットトリガーなどが処理の起点になる
- **AI Agentノード**: LangChainベースの推論で、状況に応じてどのツールを使うか自律的に判断する中核ノード。構造化ツール呼び出し(意図しない無限ループを防ぐ仕組み)や、ノードの新しい版では「Tools Agent」という方式に統一されている(ReActなどの旧方式を持つバージョン1は、n8n 3.0で削除された)
- **モデルノード(サブノード)**: AI Agentノードに接続する形でOpenAI・Anthropic(Claude)・Google(Gemini)・Mistral・Groq・Ollama経由のローカルモデルなど、任意のLLMを選択できる
- **メモリノード**: 会話や処理の文脈を保持する。インメモリのほか、Redis・PostgreSQLなど外部ストアに永続化する選択肢も用意されている
- **ツールノード**: Web検索・社内API・他のワークフローなど、エージェントが呼び出せる外部機能を追加する

単発でLLMを呼ぶだけなら、AI Agentノードを使わずに「OpenAI」「Anthropic Chat Model」などの単体ノードをワークフローの1ステップとして組み込むだけでもよい。「毎回同じ手順を実行するワークフロー」と「AIが状況判断しながらツールを選ぶエージェント」の両方を、同じキャンバス上で組み合わせられるのがn8nのAI活用の特徴である。

**MCP(Model Context Protocol、AIとツール・データソースをつなぐ標準規格)への対応**も実務上のポイントになっている。n8nには「MCP Server Trigger」ノード(そのワークフローをMCPサーバーとして外部のAIアシスタント・エージェントに公開する)と「MCP Client Tool」ノード(n8nのAI Agentから外部のMCPサーバーが提供するツールを呼び出す)が標準搭載されており、社内で作ったワークフローをClaude DesktopやCursorなど他のAIツールから呼び出したり、逆に外部のMCPサーバーが持つツール群をn8nのエージェントに使わせたりできる。

これとは別に、**n8nインスタンス自体を「AIにワークフローを作らせるためのMCPサーバー」として使う機能**が2026年に追加された。当初(v2.14系、2026年5月にベータ公開)は既存ワークフローの実行のみだったが、その後のアップデートでプロンプトから新規ワークフローを組み立てる・既存ワークフローを更新する機能まで拡張され、Claude(Desktop/Code/Web)・ChatGPT・Cursor・Windsurf・Codex CLI・Gemini CLIなど「MCPをしゃべれる」AIクライアントであれば接続できる。設定は管理画面の「Instance settings → Instance-level MCP」でインスタンス単位のMCPアクセスを有効化したうえで、公開したい個々のワークフローごとに「MCPで利用可能にする」設定をオンにする2段階方式になっており、Cloud版・セルフホストのCommunity版(無料)・Enterprise版のいずれでも利用できる。上記の「MCP Server Trigger/MCP Client Toolノード」が"ワークフローの中でAIエージェントがMCPを使う"仕組みであるのに対し、こちらは"AIアシスタントの側からn8n自体を操作してワークフローを作る"仕組みである点が異なる。

**Agents(プレビュー、2026年12月時点)** は、AI Agentノードとは別の機能である。ノードが「ワークフローの中の1工程」なのに対し、Agentsは「社内に置く相談役」に近い。モデル・指示・ツール・記憶・参照ファイルを設定して公開すると、SlackやMicrosoft Teams、Telegramなどから話しかけられる。決まった時刻に動かすこともできる。Cloudの全プランと、セルフホストの全プラン(2.32.3以降)で使える。公式が「間違えることがあり、開発中に動作が変わりうる」と断っている段階なので、社内の試用から始めるのがよい。管理者は「Instance settings → Agents」で全体をオフにできる。

もう1つの実務的な進化が**Human-in-the-Loop(人間による承認、以下HITL)**の強化である。AI Agentノードに接続した個々のツールに「実行前に人間の承認を必須にする」設定ができ、エージェントがメール送信・DB更新・Slack投稿といった重要な処理をしようとすると、Slack・Telegram・n8nのChatノードなどに承認依頼が飛び、人間が承認するまで実行が止まる。AIエージェントを「見張りなしで本番運用する」ことへの不安に対する具体的な回答の1つになっている。

## 使いどころ・使い分け

| やりたいこと | 向いているツール |
|---|---|
| 複数のSaaS・DB・社内システムをつなぎ、AIをその中の1ステップとして使いたい | n8n |
| AIチャットボット・社内RAG検索アプリなど「AI利用そのもの」が主目的 | [Dify](./dify-basics.md)(RAG・プロンプト管理・チャットUIが標準装備) |
| プログラミング知識がないメンバーが直感的に自動化を組みたい | [Zapier](./zapier-basics.md)・[Make](./make-basics.md)(GUIがシンプルで学習コストが低い) |
| セキュリティ・データ主権を重視し自社サーバーで運用したい | n8n(セルフホスト無料。Make・Zapierはクラウド専用) |
| 複雑な条件分岐やコードによる細かいデータ加工が必要 | n8n(Code ノードでJavaScript/Pythonを直接実行できる) |
| 自社のワークフローを他のAIツール(Claude DesktopやCursor等)からも呼び出したい/外部のMCPツールをエージェントに使わせたい | n8n(MCP Server Trigger・MCP Client Toolノードが標準搭載) |
| ワークフローの作成・修正自体をClaude Code/Claude Desktop/Cursor等のAIアシスタントに自然言語で任せたい | n8n(インスタンス単位の公式MCPサーバー機能。Community版でも利用可) |
| AIエージェントに重要な操作(送信・更新・決済等)をさせる前に必ず人の承認を挟みたい | n8n(AI AgentノードのHuman-in-the-Loop機能) |
| 手順が決まらない相談や依頼を、SlackやTeamsで受けるAI担当を置きたい | n8nのAgents(プレビュー)。手順が決まっている処理は通常のワークフローのほうが安定する |

比較表(n8nの列は2026年12月時点、他のツールは2026年8月時点の目安。料金・仕様は変更されやすいため各公式サイトで最終確認すること)

| 項目 | n8n | Dify | Zapier | Make |
|---|---|---|---|---|
| 主な用途 | 汎用ワークフロー自動化(AIは機能の1つ) | AIチャットボット/RAGアプリ構築 | 汎用ワークフロー自動化 | 汎用ワークフロー自動化 |
| AI機能 | AI Agentノード、主要LLM全対応、LangChainネイティブ統合、MCP対応、HITL承認ゲート | LLM呼び出しが中核機能、RAGが標準搭載 | Zapier Agents(自律型)、Zapier Copilot、AI Actions | OpenAI/Anthropic/Gemini等の公式モジュール、Make AI Agents |
| セルフホスト | 可(無料、要インフラ管理) | 可(無料、要インフラ管理) | 不可(クラウド専用) | 不可(クラウド専用) |
| 料金モデル | セルフホスト無料/クラウドは実行(ワークフロー1回の実行)課金 | セルフホスト無料/クラウドはメンバー数・アプリ数等で段階課金 | タスク(1ステップ実行)課金 | クレジット課金(標準モジュール実行1回=1クレジットが基本) |
| 学習コストの目安 | 中〜高(ノードの概念・データ構造の理解が必要) | 中(AI特化のため機能は絞られている) | 低(非エンジニア向けに設計) | 低〜中 |

「AIの生成・判断が主目的ならDify、業務システム間の連携が主目的でAIはその一部ならn8n、非エンジニアがとにかく手軽に自動化したいならZapier/Make」という整理が実務上の目安になる。Zapier・Makeもそれぞれ自律型のAIエージェント機能(Zapier Agents、Make AI Agents)を備えるようになっており、「非エンジニアがGUIだけでエージェントを作る」ならZapier/Make、「LangChainベースの細かい制御・MCP連携・セルフホストまで踏み込みたい」ならn8n、という住み分けが実務上のポイントになる(Zapier・Makeの詳細は各ツールの個別ページ、3ツールの横断比較は[n8n・Make・Zapierの比較と使い分け](./automation-tools-comparison.md)を参照)。

## 実務での使い方

### 導入方法(セルフホスト版とクラウド版)

- **セルフホスト**: Dockerがあれば以下のコマンドで起動できる(無料・無制限の実行回数)。
  ```bash
  docker volume create n8n_data
  docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
  ```
  起動後、ブラウザで `http://localhost:5678` にアクセスすると編集画面が開く。自社のVPS(サーバー)上で運用すればデータは完全に自社管理下に置ける。有償のBusinessプラン(SSOや複数環境の管理など)もセルフホスト専用である。
  **npmやnpxでの起動は、n8n 3.0から使えなくなった**。古い解説記事の `npx n8n` は動かないので、Dockerを使う。
- **n8n Cloud**: n8n.io からサインアップし、クレジットカード登録は不要な14日間の無料トライアルで試せる(常設の無料プランはない)。インフラ管理不要ですぐに使い始められる。

### 料金プラン(2026年12月時点、公式サイトの年払い時の月額)

| プラン | 料金 | 動かす場所 | 実行回数 | 主な特徴 |
|---|---|---|---|---|
| Community | 無料 | 自社サーバー | 制限なし | 自分で運用・更新する |
| Starter | €20/月 | n8n Cloud | 2,500回/月 | 同時実行5件、1回の実行は最長5分 |
| Pro | €50/月 | n8n Cloud | 10,000回/月 | 同時実行は最大50件、1回の実行は最長40分 |
| Business | €667/月(従業員20名未満は50%引きの制度あり) | **自社サーバーのみ** | 40,000回/月 | SSO、共有プロジェクト6つ |
| Enterprise | 個別見積り | Cloudか自社サーバー | 個別 | 監査ログ、細かい権限、専任サポート |

- 全プランで、利用者数・ワークフロー数・1回の実行に含まれるステップ数の制限はない
- 課金の単位は「実行(execution)」。ノードがいくつあっても、ワークフローを1回動かせば1回と数える。Zapier(タスク単位)・Make(クレジット単位)と違う点である
- エラー時に動くワークフローの実行は、2026年9月から回数に数えられなくなった
- Cloudの無料トライアルは1,000回の実行まで。クレジットカードは要らない

**対話でワークフローを作る「n8n Assistant」には、別枠のクレジットがある。** StarterとProの月間枠はそれぞれ1,600と最大9,600で、翌月へ繰り越せない。減り方は依頼の回数ではなく、AIが処理した量で決まる。長い会話や大きなワークフローの修正ほど早く減る。AI Agentノードが呼び出すOpenAIやAnthropicのAPI利用料は、これとは別に各社から請求される。

### n8n 3.0へ更新する前に確認すること(自社サーバーで動かしている場合)

正式版は2026年11月26日公開の3.4.1から(それ以前の3.xはベータ)。旧ノードの削除と初期設定の厳格化が中心で、**確認せずに更新すると、止まるワークフローが出る**。

1. データベースと設定をバックアップする
2. 2.xの画面で「Settings → Migration Report」を開き、影響を受けるワークフローを洗い出す(3.5.0以降の画面では見られない)
3. 次の項目を直してから更新する

| 変更点 | 影響を受ける人 | 対処 |
|---|---|---|
| npm・npxでの起動が廃止 | Dockerを使わずに動かしている | 先にDockerへ移す |
| 古いノードの削除(AI Agentバージョン1、旧Function、Cron、AI Transformなど) | 昔作ったワークフローを動かし続けている | 後継ノードへ置き換える |
| Slack連携に署名シークレットが必須 | Slack Triggerを使っている | SlackアプリのBasic InformationにあるSigning Secretを、認証情報に登録して公開し直す |
| 未検証のコミュニティノードが既定で読み込まれない | 有志作成のノードを入れている | 検証済みのノードへ替えるか、設定で明示的に許可する |
| Codeノードの制限時間が5分から1分に短縮 | 重い処理をコードで書いている | 必要なら環境変数で延ばす |

### 画面操作の基本手順

1. n8nの編集画面で「+」からトリガーノードを選ぶ(例: 「Gmail Trigger」で新着メールを起点にする)
2. 続けて「+」でノードを追加し、線でつないでいく。ノードをクリックすると右側にパラメータ設定パネルが開き、Gmail・Slackなど各サービスのAPI認証情報(Credential)をここで登録する
3. AIを使う場合は「AI Agent」ノード、または単体の「OpenAI」「Anthropic Chat Model」などのノードを追加し、モデル名・プロンプトを設定する
4. 画面右上の「Execute Workflow」でテスト実行し、各ノードの入出力を確認する
5. 問題なければ画面右上のトグルで「Active(有効化)」にし、常時稼働させる

### 実務ユースケース例:新着メールをAIで要約してSlackに通知

構成は「Gmail Trigger → OpenAI(または Anthropic/Gemini)ノードで要約 → Slackノードで投稿」という3ステップ。

1. **Gmail Triggerノード**: 「新規メール受信時」をトリガー条件に設定する(未読メールをポーリングする方式)
2. **AIノード(OpenAIなど)のプロンプト例(コピペ可)**
   ```
   以下のメール本文を、日本語で3行以内に要約してください。
   重要な依頼事項や期限がある場合は、要約の最後に「対応要:◯◯」の形で明記してください。

   メール本文:
   {{ $json.text }}
   ```
3. **Slackノード**: 投稿先チャンネルを指定し、メッセージ本文に `件名: {{ $json.subject }}\n要約: {{ $('OpenAI').item.json.text }}` のように、前段ノードの出力を変数として埋め込む

n8n公式のワークフローテンプレート集(n8n.io/workflows)には、「Gmail+Gemini+Slackで日次メール要約」「未読メールをGPT-4oで要約してSlack通知」といった同種のテンプレートが多数公開されており、ゼロから組まずにテンプレートをインポートして自社用に調整するほうが早い。

### AIエージェントに承認ゲートを挟む場合(HITL)

Slackへの投稿程度なら自動実行のままでよいが、「メール送信」「顧客データベースの更新」「決済処理」のようにやり直しが利かない操作をAI Agentノードのツールとして接続する場合は、そのツールの設定で人による承認を必須にできる。承認依頼は指定したSlackチャンネルやTelegram、n8nのChatノード上に「エージェントが使おうとしているツール名とパラメータ」付きで届き、人間が承認すればそのまま実行、却下すればエージェントに却下理由が伝わり別の対応を試みる、という流れになる。AIエージェントの「暴走」対策として、重要な処理を任せる前にまずこのHITL設定を検討するとよい。

### AIアシスタントにワークフローを作らせる(公式MCPサーバー機能)

Claude Code・Claude Desktop・Cursorなどから「Gmailの新着メールをAIで要約してSlackに通知するワークフローを作って」のように自然言語で指示し、n8n側にワークフローを組み立てさせることもできる。

1. n8nの管理画面で「Instance settings → Instance-level MCP」を開き、「Enable MCP access」をオン(インスタンスのオーナーまたは管理者権限が必要)
2. AIに操作させたい個々のワークフローを開き、そのワークフロー単位で「MCPで利用可能にする」設定をオンにする(インスタンス全体を有効化しても、ワークフロー側で許可しない限りAIからは触れない)
3. n8n側の接続画面(Connect a client)でOAuth認証(推奨)またはAPIキー認証を選び、Claude Code/Claude Desktop(CLI・Web系)、Cursor/VS Code/Windsurf(IDE系)など接続先クライアントに応じた設定手順を表示させて接続する
4. Claude側からプロンプトでワークフロー作成・修正を依頼すると、n8nがワークフローを組み立て・検証・試験実行し、エラーがあれば自己修正を試みる

Cloud版・セルフホストのCommunity版(無料)・Enterprise版のいずれでも使える機能で、ゼロからノードを1つずつ組む代わりに「まずAIに叩き台を作らせて、細部を人が調整する」という使い方が現実的な選択肢になっている。

## 注意点・よくある誤解

- **セルフホストは「無料」だが「タダ」ではない**: ソフトウェア自体は無料でも、サーバーの費用(VPSで月数ドル程度が目安)と、アップデート・バックアップ・セキュリティ対応といった運用の手間が発生する。技術的な保守体制がない場合はクラウド版のほうが総コストを抑えられることもある
- **ワークフローの肥大化に注意**: ノードや条件分岐が増えるほど全体像が把握しづらくなる「スパゲッティ化」が起きやすい。ノードに分かりやすい名前を付ける、処理単位で「Sub-workflow(他のワークフローから呼び出せる部品)」として分割する、といった工夫が必要
- **APIキーの管理はCredential機能に統一する**: OpenAIやSlackなどのAPIキーをノードの設定欄やコードノードに直接書き込むと、ワークフローを他人と共有・複製した際に漏洩するリスクがある。n8nの「Credential」機能で一元管理し、個々のノードからは参照だけさせる
- **課金単位の違いに注意**: n8nは「ワークフロー1回の実行」単位で課金されるため、Zapier(タスク=ステップ単位)やMake(クレジット単位)と単純比較すると見積りを誤りやすい。ステップ数が多い複雑なワークフローほどn8nの実行課金は有利になりやすい
- **「fair-codeだから完全に自由」というわけではない**: Sustainable Use Licenseの下でも、n8nをそのままホスティングして他社に転売するような使い方は許可されていない。社内利用・自社サービスの裏側で使う分には問題ないが、n8n自体を製品化する場合はライセンスを確認する
- **MCPノードは「便利だが公開範囲の管理が必須」**: MCP Server Triggerでワークフローを外部公開すると、認証設定を誤ると社内システムへの操作を外部のAIツールから呼び出せてしまう。認証・アクセス範囲は必ず絞り込んだ上で有効化する
- **インスタンス単位の公式MCPサーバーも同様に権限管理が必須**: 「Instance settings → Instance-level MCP」を有効化すると、そのn8nインスタンス自体をAIアシスタントが操作できるようになる。インスタンス全体の有効化とワークフロー個別の許可という2段階のゲートがあるとはいえ、接続する認証方式(OAuthかAPIキーか)と、誰がその認証情報にアクセスできるかは組織のポリシーとして必ず決めておく。AIに「ワークフローを作らせる」ことと、ワークフロー内で「AIエージェントにツールを使わせる」(AI Agentノード+MCP Client Tool)ことは別の話であり、両者を混同しないこと
- **HITLは「重要な処理だけ」に絞る**: すべてのツール呼び出しに承認を必須にすると、結局人間が毎回判断することになり自動化のメリットが薄れる。取り返しのつく処理は自動実行のままにし、送信・更新・決済など不可逆な操作にだけ承認ゲートを設定するのが実務上のバランスになる

## 最初の一歩

n8n.ioでクラウド版の無料トライアルを開始し(またはDockerでローカルにセルフホストし)、公式テンプレート集から「Gmail要約→Slack通知」系のテンプレートを1つインポートして、自分の受信メールで実行してみる。慣れてきたら「Instance settings → Instance-level MCP」を有効化し、Claude CodeやClaude Desktopから「◯◯のワークフローを作って」と依頼して、AIにワークフローの叩き台を作らせる体験もしてみるとよい。

## 関連トピック

- [Difyとは何か](./dify-basics.md)
- [Difyワークフローの基本](./dify-workflow-basics.md)
- [Makeの基本](./make-basics.md)
- [Zapierの基本](./zapier-basics.md)
- [n8n・Make・Zapierの比較と使い分け](./automation-tools-comparison.md)
- [ノーコードでのAIエージェント構築](./nocode-ai-agent-building.md)
- [AIエージェントとは何か](../part11-ai-agents/ai-agent-basics.md)

## 更新履歴

### 2026-12-24: n8n 3.0・Agents・現行料金に合わせて最新化
- **内容**: n8n 3.0(2026年11月26日に正式版)の更新前チェックを新設し、npmでの起動廃止を反映。プレビュー中のAgentsとAI Agentノードの違いを追加。料金表を公式サイトの現行価格(ユーロ建て、Businessはセルフホスト専用)に差し替え、n8n Assistantのクレジットの数え方を訂正。古いモデル名と旧方式(ReActモード)の記述を削除
- **出典**: [n8n Docs: v3.0 Breaking changes](https://docs.n8n.io/changelog/v30-breaking-changes) / [n8n Docs: Release notes](https://docs.n8n.io/release-notes/) / [n8n Pricing](https://n8n.io/pricing/) / [n8n Docs: Build and manage agents](https://github.com/n8n-io/n8n-docs/blob/main/docs/build/build-and-manage-agents/README.md) / [n8n Docs: Assistant credits](https://docs.n8n.io/deploy/use-n8n-cloud/assistant-credits) / [n8n Docs: Connect to n8n MCP server](https://docs.n8n.io/connect/connect-to-n8n-mcp-server)

### 2026-08-20: 公式MCPサーバー機能(AIにワークフローを作らせる仕組み)を追加し、会社の成長指標を最新化
- **内容**: 2026年5月にベータ公開され、その後拡張されたn8nの「インスタンス単位の公式MCPサーバー機能」(Settings → Instance-level MCPから有効化し、Claude Code/Claude Desktop/Cursor等のAIアシスタントに自然言語でワークフローを作成・修正させる仕組み)を新設。既存の「MCP Server Trigger/MCP Client Toolノード」(ワークフロー内でAIエージェントがMCPを使う仕組み)との違いを明記し、使いどころ表・実務手順・注意点にこの機能を追加した。あわせてn8nのARR(1億ドル超)・エンタープライズ顧客数(1,400社以上)・月間アクティブ開発者数(170万人規模)を追記して会社動向を最新化。Cloud料金プラン・AI Workflow Builderのクレジット枠は前回調査時点から大きな変更がないことを確認した上で数値を微調整
- **出典**: [n8n's MCP server can now build workflows!(n8n公式ブログ)](https://blog.n8n.io/n8n-mcp-server/)、[Use n8n MCP server(n8n公式ドキュメント)](https://docs.n8n.io/build/ways-of-building-workflows/connect-to-n8n-mcp-server)、[Connect to n8n MCP server(n8n公式ドキュメント)](https://docs.n8n.io/connect/connect-to-n8n-mcp-server)、[Set up and use n8n MCP server(n8n公式ドキュメント)](https://docs.n8n.io/advanced-ai/mcp/accessing-n8n-mcp-server/)、[n8n Pricing 2026: All Plans + Free Tier(ConnectSafely)](https://connectsafely.ai/articles/n8n-cloud-pricing-guide)、[n8n Pricing 2026: Cloud Plans, Self-Hosting Costs(No Code MBA)](https://www.nocode.mba/articles/n8n-pricing)、[How n8n Grew to $100M+ ARR and a $5.2B Valuation(Startup Riders)](https://www.startupriders.com/p/n8n-growth-playbook)、[SAP backs n8n at $5.2B valuation(Tech Funding News)](https://techfundingnews.com/sap-backs-n8n-at-5-2b-valuation-to-automate-complex-data-heavy-enterprise-workflows-with-ai/)
- **注記**: n8n.io・blog.n8n.io・docs.n8n.io・community.n8n.ioは本セッションから直接アクセスできず(egressブロック)、Web検索結果に含まれる各ページの引用スニペットをもとに裏取りした。とくにARR・顧客数・月間アクティブ開発者数、AI Workflow Builderのクレジット枠(Starter 2,300程度/Pro 5,700〜13,700程度)は第三者メディア経由の数値のため、記事化前に公式サイトでの最終確認を推奨

### 2026-07-23: AI関連機能(LangChainネイティブ統合、MCP対応、Human-in-the-Loop)と会社の資金調達状況を最新化
- **内容**: 2026年の大型アップデート(通称「n8n 2.0」、LangChainネイティブ統合・AI関連ノード70種以上)、MCP Server Trigger/MCP Client Toolノードによるエージェント間連携、AI AgentノードのHuman-in-the-Loop(ツール承認ゲート)、SAPの戦略出資による評価額拡大などの会社動向を追記。Cloud料金プランは前回調査時点から大きな変更がないことを再確認しつつ、AI Workflow Builder向けAIクレジット枠とセルフホストBusinessプランの存在を追記。比較表・使い分け・注意点・関連トピックをこれらに合わせて更新
- **出典**: [Introducing n8n 2.0(n8n公式ブログ)](https://blog.n8n.io/introducing-n8n-2-0/)、[Human-in-the-loop automation(n8n公式ブログ)](https://blog.n8n.io/human-in-the-loop-automation/)、[Human-in-the-loop for AI tool calls(n8n公式ドキュメント)](https://docs.n8n.io/advanced-ai/human-in-the-loop-tools/)、[MCP Server Trigger(n8n公式ドキュメント)](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcptrigger/)、[MCP Client Tool(n8n公式ドキュメント)](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolmcp/)、[n8n raises $180m to get AI closer to value with orchestration(n8n公式ブログ)](https://blog.n8n.io/series-c/)、[SAP backs n8n at $5.2B valuation(Tech Funding News)](https://techfundingnews.com/sap-backs-n8n-at-5-2b-valuation-to-automate-complex-data-heavy-enterprise-workflows-with-ai/)、[Fair-code pioneer n8n raises $60M(TechCrunch)](https://techcrunch.com/2025/03/24/fair-code-pioneer-n8n-raises-60m-for-ai-powered-workflow-automation/)、[n8n Pricing 2026(ConnectSafely)](https://connectsafely.ai/articles/n8n-cloud-pricing-guide)、[n8n Pricing and Plans for 2026(Lindy)](https://www.lindy.ai/blog/n8n-pricing)、[Zapier vs Make vs n8n in 2026: Where AI Agents Actually Fit(Medium/Automation Labs)](https://medium.com/@automation.labs/zapier-vs-make-vs-n8n-in-2026-where-ai-agents-actually-fit-1edbbeff85f3)、[n8n Self-Hosted Pricing: True Cost Breakdown(OpenHosst)](https://openhosst.com/blog/n8n-self-hosted-pricing)
- **注記**: n8nのAI Workflow Builder向けAIクレジット枠、セルフホストBusinessプランの詳細、および会社評価額・資金調達の一部数値は第三者メディアの記載をもとにした2026年7月時点の目安(n8n.io・community.n8n.ioの一部公式ページは本セッションからアクセス制限のため直接確認できず、docs.n8n.io配下のノードドキュメントURLは検索結果に基づき実在を確認)。掲載・記事化前に n8n.io/pricing およびdocs.n8n.ioで最終確認を推奨

### 2026-07-06: 初版執筆
- **内容**: n8nの概要(ノードベースのワークフロー自動化、AI Agentノード、LangChain統合)、Sustainable Use License、セルフホスト/クラウドの違い、Cloud版料金プラン、Dify/Zapier/Makeとの比較表、Gmail→AI要約→Slack通知の実装例を整理
- **出典**: [n8n Pricing 2026 (ConnectSafely)](https://connectsafely.ai/articles/n8n-cloud-pricing-guide)、[GitHub: n8n-io/n8n](https://github.com/n8n-io/n8n)、[n8n Docs: Sustainable Use License](https://docs.n8n.io/sustainable-use-license/)、[n8n Docs: AI Agent Node](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent)、[n8n Docs: Advanced AI](https://docs.n8n.io/advanced-ai/)、[n8n Workflow Template: Gmail要約をSlack/WhatsApp/Docsへ通知](https://n8n.io/workflows/15403-summarize-daily-gmail-emails-with-gemini-and-send-to-slack-whatsapp-and-docs/)、[Zapier Pricing 2026まとめ (firstaimovers)](https://www.firstaimovers.com/p/zapier-pricing-platform-comparison-guide-2026)、[Make.com Pricing 2026 (trackstack)](https://trackstack.tech/en/make-com-pricing-2026/)
- **注記**: n8n Cloud・Zapier・Makeの料金プラン名・金額は第三者メディアの記載をもとにした2026年7月時点の目安。掲載・記事化前に各公式サイト(n8n.io/pricing、zapier.com/pricing、make.com/pricing)で最終確認を推奨
