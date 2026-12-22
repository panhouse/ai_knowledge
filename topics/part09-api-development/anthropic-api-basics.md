---
title: "Anthropic API(Claude API)の基本"
part: 9
chapter: 第1章 LLM APIの基礎
tags: [Anthropic API, Claude API, API開発, LLM API]
created: 2026-07-06
updated: 2026-12-22
---

# Anthropic API(Claude API)の基本

## これは何か

Claude.ai(またはClaude Desktop/モバイルアプリ)を契約していれば、DifyやGASなど他のツールからもClaudeを自由に呼び出せる、と誤解している人は多い。実際にはClaude.aiのサブスク(Free/Pro/Max/Ultra/Team/Enterprise)とAnthropic API(従量課金、通称「Claude API」)は別の契約・別の会計であり、社内システムやノーコードツールにClaudeを組み込みたい場合はAPI側でクレジットを用意する必要がある(2026年12月時点では、Max・Ultra・Teamプランに毎月一定額のAPIクレジットが付くようになった。詳しくは後述)。この関係は[OpenAI APIの基本](openai-api-basics.md)で説明したChatGPTとOpenAI APIの関係とほぼ同じ構図である。

## 仕組み・背景

- **Claude.ai**: claude.ai上でチャット形式でClaudeと対話する、エンドユーザー向けの製品。月額サブスクリプションで提供される(プランの詳細は[Claudeの基本](../part03-ai-chat-tools/claude-basics.md)を参照)。
- **Anthropic API(Claude API)**: 開発者向けのインターフェースで、自社の業務システム・チャットボット・要約や分類のバッチ処理など、Claudeを自社サービスに組み込むための仕組み。管理画面は「Claude Console」(platform.claude.com。「Claude Developer Platform」とも呼ばれる)で、Claude.aiのサブスク契約とは別会計である。無料枠や無料トライアルはなく、新規アカウントに無料クレジットも付かないため、Consoleでクレジットを購入(最低$5)してから使う。

APIの中核は**Messages API**と呼ばれる単一のエンドポイント(`POST https://api.anthropic.com/v1/messages`)で、会話履歴を`messages`配列として渡すとClaudeの応答が返ってくる。OpenAI APIのChat Completions API/Responses APIに相当する存在だが、認証ヘッダーや必須パラメータの作法が異なる(後述の比較表を参照)。

**現行モデルは2026年12月時点で4グレード**。上から次のとおり(いずれもコンテキストウィンドウ〈一度に読み込める量〉100万トークン、最大出力12.8万トークン)。

| モデル(API ID) | 登場 | 位置づけ(公式の説明) | 入力/出力単価(100万トークンあたり) | 思考の既定値 |
|---|---|---|---|---|
| Claude Fable 5.2(`claude-fable-5-2`) | 2026年11月9日 | 高度な推論・長時間の自律的なエージェント作業向けの最上位 | $8/$40 | 適応的思考(常時オン)、effort既定はhigh |
| Claude Opus 5.6(`claude-opus-5-6`) | 2026年12月21日 | 長時間のエージェント型コーディング・知的業務向け。**迷ったらまずこれ**と公式が案内 | $4/$20 | 適応的思考(常時オン)、effort既定はmedium |
| Claude Sonnet 5.6(`claude-sonnet-5-6`) | 2026年12月21日 | 速度と性能のバランスが最も良いモデル | $2/$10 | 適応的思考(常時オン)、effort既定はmedium(5.5はhigh) |
| Claude Haiku 5.5(`claude-haiku-5-5`) | 2026年10月7日 | 分類・抽出・振り分けなど大量・低遅延の処理向け | $0.10/$0.50(入力10万トークン超の依頼は$0.50/$2.50) | 適応的思考、effort既定はmedium |

「適応的思考(adaptive thinking)」は回答前にどれだけ考えるかをモデル自身が決める方式で、思考の量は`effort`(low〜maxの段階)で調整する。Fable 5.2・Opus 5.6・Sonnet 5.6では思考をオフにできない。詳しくは[推論モデル(Reasoning Model)とは何か](../part02-llm-basics/reasoning-model-basics.md)を参照。

前世代のFable 5.1/5・Opus 5.5・Opus 5・Opus 4.8〜4.5・Sonnet 5.5・Sonnet 5・Sonnet 4.6・Haiku 4.5も引き続き呼び出せるが、新規に始めるなら上の4モデルから選べばよい。なお「Claude Mythos 5.2」(Fable 5.2と同価格)は、Anthropicの認証プログラム(サイバーセキュリティ防御向けの審査など)を通った組織だけが使える限定提供モデルで、一般の業務利用では対象外。

料金は「トークン(文章を分割した単位)」ごとの従量課金で、入力(プロンプト)側より出力(生成結果)側の単価が高い(現行モデルはいずれも出力が入力の5倍)。思考の過程も出力トークンとして課金される。

## 使いどころ・使い分け

| やりたいこと | 向いている契約・モデル |
|---|---|
| 自分でチャット画面から質問・相談したい | Claude.ai(Free/Pro/Max/Ultraなど) |
| 社内システムやスプレッドシートにClaudeの機能を組み込みたい | Anthropic API |
| Difyやn8nなどノーコードツールでAIアプリを作りたい | Anthropic API(ノーコードツール側にAPIキーを設定) |
| 定型的な要約・分類・振り分けを大量に高速・低コストでさばきたい | Claude Haiku 5.5(1回の入力を10万トークン以下に収めると最安) |
| 多くの業務システムで速度と品質のバランスを取りたい | Claude Sonnet 5.6 |
| どれを選ぶべきか分からない/エージェント型コーディング・複雑な業務判断 | Claude Opus 5.6(公式の推奨の出発点) |
| Opus 5.6でeffortを上げても精度が足りない難題・長時間の自律実行 | Claude Fable 5.2 |
| 大量のデータを一括で要約・分類したい(即時応答不要) | Batch API(入出力とも半額) |
| 長い社内文書・マニュアルを毎回参照させたい | Prompt Caching(同じ前提文を使い回して割引) |
| テスト実行・ビルドなど数分かかるツールを待つ間もエージェントを動かしたい | async tools(2026年12月9日提供開始。後述) |
| エージェントの実行環境ごとAnthropicに任せたい | Claude Managed Agents |

**選び方の目安**: 公式のコスト最適化ガイドは「まずOpus 5.6で作り、次にeffortを下げる/Sonnet 5.6/Haiku 5.5を試して、完了したタスク1件あたりのコストで比べる」手順を勧めている。単価だけでなく、やり直し回数を含めた1件あたりのコストで判断する。

## 実務での使い方

### APIキーの取得手順

1. platform.claude.com(旧console.anthropic.com)にアクセスし、メール・Google・SSOでログインまたはサインアップする(Claude.aiと同じAnthropicアカウントでよい)
2. 先に「Billing」ページ(platform.claude.com/spending/billing)でクレジットを購入する(最低$5)。Max・Ultra・Teamプランの契約者は、後述の「サブスク付属のAPIクレジット」を受け取る方法もある
3. 左サイドバーの「API Keys」(platform.claude.com/settings/keys)を開き、「Create Key」をクリックして名前(例: "Production"、"Dify連携用")を付けて発行する
4. 生成されたキー(`sk-ant-`で始まる文字列)はその場でしか全文表示されないため、必ずコピーして安全な場所に保管する(紛失時は失効させて再発行する)
5. 「Spend limits」ページ(platform.claude.com/spending/spend-limits)で「Monthly spend limit」の「Adjust limit」または「Set limit」から、月間の支出上限を低めに設定しておく(後述のレート制限の節も参照)

### サブスク付属のAPIクレジット(2026年12月時点)

Max・Ultra・Teamプランには、毎月Claude API用のクレジットが付く(Free・Pro・Enterpriseは対象外)。

| プラン | 毎月のAPIクレジット |
|---|---|
| Max | $100 |
| Ultra | $200 |
| Team | Standard席$20・Premium席$100(席の合計をプールし、上限$500) |

- **受け取り方**: claude.aiの「設定」→「請求(Billing)」(Teamは「組織設定」→「Billing」)の「API credits」欄で、受け取るConsoleの組織を選んで紐付ける。新規契約者は契約から7日後から受け取れる
- **使える範囲**: Claude API・Claude Managed Agents・Claude Agent SDK・Consoleのプレイグラウンド。**Claude Codeやアプリの追加利用分には使えない**
- **繰り越し不可**: 請求サイクルごとに失効する。使い切ると購入済みクレジットから引かれ、それもなければAPIが止まる(サブスク側に請求されることはない)
- 1つのプランに紐付けられるConsole組織は1つだけで、自分では変更できない。本番用の組織を紐付ける

社内PoC(試験導入)を少額で始めたい場合、Max・Ultraの付属クレジットで当面の費用をまかなえることがある。

### 最小のコード例(Messages API)

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": "この請求書の合計金額を1文で要約して"}
    ]
  }'
```

日常的な要約・分類・チャットボット用途なら`claude-sonnet-5-6`、大量の定型処理なら`claude-haiku-5-5`のように、用途に応じてモデルIDだけ差し替えればよい。OpenAI APIと違い、認証は`Authorization: Bearer`ではなく`x-api-key`ヘッダーで行い、APIのバージョンを`anthropic-version`ヘッダーで明示する必要がある(公式SDKを使えば自動で付与される)。最新のAPIバージョン`2026-10-21`(2026年10月21日公開)では`temperature`・`top_p`・`top_k`(出力のばらつきを調整するパラメータ)が廃止され、送るとどのモデルでも400エラーになる。古いサンプルコードや他社API向けのコードを流用するときは、これらの指定を削除する。

### 料金体系(2026年12月時点。変更が頻繁なため必ず公式ページ platform.claude.com/docs/ja/about-claude/pricing で最終確認すること)

| モデル | 入力 | 出力 | キャッシュ読み取り(入力単価に対する倍率) | Batch API(入力/出力) |
|---|---|---|---|---|
| Fable 5.2 | $8 | $40 | $0.20(0.025倍) | $4/$20 |
| Opus 5.6(5.5も同じ) | $4 | $20 | $0.20(0.05倍) | $2/$10 |
| Sonnet 5.6(5.5も同じ) | $2 | $10 | $0.10(0.05倍) | $1/$5 |
| Haiku 5.5(入力10万トークン以下) | $0.10 | $0.50 | $0.01(0.1倍) | $0.05/$0.25 |
| Haiku 5.5(入力10万トークン超) | $0.50 | $2.50 | $0.05(0.1倍) | $0.25/$1.25 |

(単位はいずれも100万トークンあたりのUSD)

- **5世代より安い**: Opus 5($5/$25)→Opus 5.5・5.6($4/$20)、Fable 5.1($10/$50)→Fable 5.2($8/$40)と、世代交代で単価が下がった。旧モデルは旧単価のままなので、モデルIDを直書きした既存コードは移行するだけで安くなる場合がある
- **Prompt Caching**: 繰り返し使う前提文をキャッシュすると、2回目以降の読み取りは上表の割安な単価になる。書き込みは通常より割高で、5分間有効なキャッシュは入力単価の1.25倍、1時間有効なキャッシュは2倍(5分キャッシュは1回、1時間キャッシュは2回読み取れば元が取れる)。リクエストの最上位に`cache_control`を1つ付ける「自動キャッシュ」が推奨の出発点
- **Batch API**: 非同期処理で入出力とも50%割引。Prompt Cachingの割引と併用できる
- **長いコンテキスト**: Fable 5.2・Opus 5.6・Sonnet 5.6などは100万トークンまで同じ単価(「90万トークンの依頼も9,000トークンの依頼も同じ単価」)。**Haiku 5.5だけは入力10万トークン超の依頼が丸ごと高い単価**になる(キャッシュ読み取り分も入力量に含めて判定)
- **Fast mode**: 出力速度を最大2.5倍にする有料オプション。Fable 5.2が$16/$80、Opus 5.6・5.5が$8/$40(いずれも通常の2倍)、Opus 5が$10/$50(Opus 5はリサーチプレビュー)。Batch APIとは併用できない。**Opus 5.6のFast modeは2026年12月時点でGoogle Cloud経由のみ**で、Claude APIでは近日対応とされる(使えない環境で指定するとエラーになる)。Opus 4.8のFast modeは2026年11月30日に提供終了した
- **米国内処理の指定**: `inference_geo: "us"`で推論を米国内に限定すると、全トークン料金が1.1倍になる(既定の`global`は標準料金)
- **新しいトークナイザー**: Claude 4.7以降のモデル(現行4モデルすべてを含む)は、同じ文章でもSonnet 4.6以前より約3割多くトークンをカウントする。単価だけで旧モデルと比べないこと(詳しくは[トークンとは何か](../part02-llm-basics/what-are-tokens.md))
- **ツール類の追加料金**: Web検索は1,000回あたり$10(失敗した検索は課金されない)、Webページ取得(web fetch)は追加料金なし。コード実行ツールはWeb検索・取得と併用すれば無料、単独利用は組織ごとに月1,550時間まで無料でその後1時間あたり$0.05

### レート制限と支出上限(利用しすぎを防ぐ仕組み)

組織単位で「支出上限(月にいくらまで)」と「レート制限(1分あたりの量)」がかかる。

- **支出上限**: 利用実績に応じてStart(月$500)→Build(同$1,000)→Scale(同$200,000)の3段階に自動で上がる。新しい組織は、これより低い「Evaluation」ティアから始まることがある。上限に達するとAPIは翌月1日0時(UTC)まで止まり、429エラー(`enforced_spend_limit_reached`)が返る。この429には`retry-after`ヘッダーがなく、SDKの自動リトライでも復旧しない
- **自分で決める支出上限**: ティアの上限より低い額を「Spend limits」ページで設定できる(到達すると400エラー)。案件ごとにワークスペース(Console内の区画)を分けて、ワークスペース単位の上限をかけるのが実務の定石
- **レート制限**: モデルごとにRPM(1分あたりリクエスト数)・ITPM(1分あたり入力トークン数)・OTPM(1分あたり出力トークン数)の上限がある。Startティアでは、Opus 5.6/5.5・Sonnet 5.6/5.5・Haiku 5.5が4,000RPM・200万ITPM・40万OTPM、Fable 5.2が4,000RPM・50万ITPM・10万OTPM
- **枠の共有**: Opus 4.8/4.7/4.6/4.5は合算で1つの枠を共有するが、Opus 5.6と5.5は1つの枠を共有し、Opus 5は別枠になる(Sonnet 5.6と5.5も同様に枠を共有する)。5.5から5.6へ少しずつ切り替える間も、枠が2倍になるわけではない。Fable 5.2も、Fable 5.1/5の合算枠とは別の独立枠
- **キャッシュはITPMに数えない**: キャッシュから読み込んだ入力トークンはITPMに含まれないため、キャッシュ命中率が高いほど実質的な処理量が増える
- **急増の制限(ramp limit)**: 上限内でも、使用量を急に増やすと429エラー(`ramp_limit_exceeded`)が返ることがある。夜間バッチなどは一気に投げず、少しずつ増やす
- 上限の確認・引き上げ申請はConsoleの「Rate limits」ページ(platform.claude.com/spending/rate-limits)の「Request tier increase」から行う

### Opus 5.5・Sonnet 5.5から5.6へ移行するときの確認点

価格は同じだが、モデルIDの差し替えだけでは動かなくなる場合がある(2026年12月時点)。

| 確認すること | 何が変わるか | 対処 |
|---|---|---|
| データ保持(Opus 5.6) | 30日間のデータ保持が必須になった。ゼロデータ保持の組織は、対象と認められていないと400エラー | 自社の契約がゼロデータ保持かどうかを先に確認する。Opus 5.5にはこの条件がない |
| 会話履歴の書き換え | 思考ブロックを送り返すとき、それより前のシステムプロンプト・ツール・メッセージを変えていると既定で400エラー | 途中で指示やツールを変えるアプリは、新しい会話から適用する |
| 構造化出力 | スキーマに合う出力を作れないと、停止理由`schema_enforcement_failed`で終わることがある | JSONを読み込む前に停止理由を確認する |
| 標準外のスキーマ指定 | `nullable`など、JSON Schemaにない指定の多くが400エラー | 標準の書き方に直す |
| effortの既定値(Sonnet 5.6) | `high`から`medium`に変わった | 品質を見比べ、effortを明示して指定する |
| 思考のオフ(Sonnet 5.6) | 思考が常時オンになった。オフにする指定(`between_tools`)は400エラー | 指定を外し、考える量は低いeffortで抑える。応答の先頭に思考ブロックが入る点にも対応する |
| バッチの長い出力 | 出力上限を30万トークンに広げるベータ指定が使えない | 通常の上限(12.8万トークン)に収める |
| 専門分野の依頼 | 生物学・暗号・サイバーセキュリティ・LLM開発の一部で、安全分類器による拒否(停止理由`refusal`)が増えることがある | 拒否時に前世代へ切り替える仕組み(サーバー側フォールバック、ベータ)を検討する |

急ぐ理由がなければ、Opus 5.5・Sonnet 5.5もそのまま使える。まず検証用のワークスペースで試し、完了したタスク1件あたりのコストと品質を比べてから切り替える。

### ノーコードツール・業務システムとの連携例

- **Dify**: モデルプロバイダーの設定画面で「Anthropic」を選び、APIキーを入力するだけで、Dify上に作ったチャットボットやワークフローからClaudeを呼び出せる
- **GAS(Google Apps Script)**: `UrlFetchApp`で`https://api.anthropic.com/v1/messages`にHTTPリクエストを送り、スプレッドシートの内容を要約・分類するといった社内自動化によく使われる。ヘッダーに`x-api-key`と`anthropic-version`を忘れずに付与する(詳しくは[GAS(Google Apps Script)からのAI API連携](gas-ai-api-integration.md))
- **n8n / Zapier / Make**: 「Anthropic」用の専用ノード・アクションが用意されており、他システムとの連携・自動実行のトリガーとして組み合わせて使われる

### 代表的な機能(名前と一言メモ)

- **Messages API**: 会話履歴をやり取りする中核のエンドポイント。OpenAIのChat Completions APIに相当
- **Tool Use(ツール呼び出し)**: モデルに外部の関数・API・DBクエリを呼び出させる仕組み。OpenAIの「Function Calling」に相当する機能で、呼び方(用語)が異なるだけで考え方は同じ。詳しくは[Function Calling(Tool Use)の基本](function-calling-basics.md)を参照
- **async tools(非同期ツール)**: 2026年12月9日に提供開始。テスト実行・ビルド・他システムのジョブなど**数分かかるツール呼び出しを「実行中」と即答して、Claudeに作業を続けさせる**仕組み。待っている間もClaudeは他のツールを呼んだり、ユーザーの次の質問に答えたりでき、結果は準備できた時点で後から渡す。Messages APIでは正式機能で、ツールの結果を`status: "running"`で返し、`tools`に待機用のwaitツールを宣言して使う。対応モデルは5世代以降の全モデルとOpus 4.8(モデルごとの対応はModels APIの`capabilities.async_tools`で確認できる)。数秒で返るツールなら通常の呼び出しのほうが単純(後から結果を送る分、リクエストが増える)。デプロイや支払いのような危険な操作を非同期にする場合は、公式の安全ガイドを先に読むこと
- **Adaptive Thinking(適応的思考)とeffort**: 回答前にどれだけ考えるかをモデル自身が決める方式で、`effort`で思考量の目安を指定する。以前の`budget_tokens`で思考量を人手で指定する方式(Extended Thinking)は、現行モデルでは受け付けられない
- **Prompt Caching**: システムプロンプトや長いマニュアル・ドキュメントなど、繰り返し使う前提文をキャッシュし、2回目以降の呼び出しコストを大幅に下げる仕組み
- **Batch API**: 大量のリクエストをまとめて非同期送信し、半額で処理する仕組み(詳しくは[バッチ処理(Batch API)の基本](batch-api-basics.md))
- **Web検索・Webページ取得ツール**: モデルが自分でWeb検索や指定URLの取得を行い、最新情報を踏まえて回答できるようにするサーバー側ツール。検索1,000回あたり$10(URL取得は追加料金なし)
- **Claude Managed Agents**: エージェントの実行ループとサンドボックス環境(ファイル操作・コマンド実行など)をAnthropic側がホストしてくれる仕組み。課金はトークン(通常のモデル料金)に加え、セッションが実際に稼働(`running`)している時間に対して1セッション時間あたり$0.08(待機中の`idle`時間は対象外)。Batch APIの割引は適用されない。2026年12月9日からはベータ版のasync toolsも使え、セッション作成時に`async_tools`を`{"type": "enabled"}`にすると、時間のかかるツールの実行中もエージェントが作業や返答を続ける(ツールの完了を待っている間もセッションは`running`のまま=稼働時間として課金される点に注意)
- **Fast mode**: Fable 5.2・Opus 5.6(Google Cloud経由)・Opus 5.5・Opus 5で出力速度を上げる有料オプション(単価は通常の2倍、Batch APIとは併用不可)

### OpenAI APIとの違い(比較表)

| 項目 | Anthropic API(Claude) | OpenAI API |
|---|---|---|
| 管理画面 | Claude Console(platform.claude.com) | platform.openai.com |
| 認証ヘッダー | `x-api-key: <キー>` | `Authorization: Bearer <キー>` |
| APIバージョン指定 | `anthropic-version`ヘッダーが必須(SDK利用時は自動。最新は`2026-10-21`) | 明示的なバージョンヘッダーは基本不要 |
| 中核エンドポイント | `/v1/messages`(Messages API) | `/v1/chat/completions` または `/v1/responses` |
| システムプロンプトの渡し方 | `messages`とは別に独立した`system`パラメータ | `messages`配列内に`role: "system"`として含める |
| 外部関数呼び出し | Tool Use | Function Calling |
| 「じっくり考えさせる」機能 | Adaptive Thinking+effort | 推論(reasoning)系モデルの思考レベル |
| キャッシュ割引 | Prompt Caching(自動または明示指定。読み取りは入力単価の0.025〜0.1倍) | プロンプトキャッシュ(自動適用、割引率はモデル依存) |
| 非同期・低価格処理 | Batch API(50%割引) | Batch API(50%割引) |
| 料金体系 | 入出力トークン単価制、現行モデルは出力が入力の5倍 | 入出力トークン単価制、出力は入力の数倍(モデル依存) |

大枠の思想(トークン従量課金、Batch APIでの割引、Tool Use/Function Callingの考え方)はよく似ているが、ヘッダー名・エンドポイント名・パラメータの細部が異なるため、片方のAPI用に書いたコードはそのままではもう一方に流用できない点に注意。

## 注意点・よくある誤解

- **Claude.ai課金とAPI課金は別会計**: Claude Proの月額料金はAPI利用料に充当されない。Max・Ultra・Teamに付く毎月のAPIクレジットも「API側で使える定額の補助」であり、使い切った分はAPI側のクレジット購入が必要。逆にこのクレジットはClaude Codeには使えない。
- **料金・モデル名は非常に頻繁に更新される**: 2026年は「5」世代(6〜7月)から「5.5」世代(9〜10月)、「5.6」世代(12月、OpusとSonnet)へ、最上位のFableも5→5.1→5.2へと数か月で入れ替わった。記事や社内資料に価格を書く場合は、必ず公式サイトの最新情報を都度確認する。
- **モデルIDを直書きしたコードは自動で新世代に切り替わらない**: `claude-opus-5`や`claude-fable-5-1`のように書いたコードは、新モデルが出ても旧モデルを呼び続ける(4.6世代以降のIDは日付なしでも固定のスナップショット)。新規案件は`claude-opus-5-6`などの現行IDを使い、既存コードは移行ガイドを見て計画的に切り替える。なおClaude Sonnet 4.5は2026年11月30日にClaude APIで提供終了、Opus 4.5は2027年1月22日に終了予定。
- **新モデルへの移行で動かなくなるコードがある**: Haiku 5.5では`budget_tokens`による思考量の手動指定・`temperature`などのサンプリング設定・アシスタント応答の書き出し指定(prefill)が400エラーになる。Sonnet 5.5以降・Opus 5.5以降ではツールの強制指定(`tool_choice`の`any`/`tool`)が使えない。Fable 5.2・Opus 5.5以降・Sonnet 5.6は思考をオフにできない。Haiku 4.5やSonnet 4.6向けのコードをそのまま差し替えない。
- **Haiku 5.5の「入力10万トークン」の境目**: 10万トークンを超えた依頼は、その依頼全体が5倍の単価になる。長い資料をまとめて投げる処理は、分割するかSonnet 5.6と比較して選ぶ。
- **モデル世代でトークンの数え方が変わる**: Claude 4.7以降は新しいトークナイザーで、同じ文章でも旧世代より約3割多くカウントされる。単価表だけを見て「安くなった/高くなった」と単純比較しないこと。
- **async toolsは「勝手に待ってくれる」機能ではない**: Messages API版では、APIは待機中の接続を保持せず、タイムアウトも測らない。実行中のツールを追跡し、結果を後から送るのは自社アプリ側の責任になる。またHIPAA対応(医療情報の取り扱い要件)の対象外。
- **`x-api-key`と`anthropic-version`の付け忘れ**: OpenAI API用のコードを流用すると`Authorization: Bearer`のまま送ってしまいがちだが、Anthropic APIでは認証エラーになる。ヘッダーの違いを意識する。
- **利用上限を設定せずに使うと高額請求のリスクがある**: 想定外の大量呼び出し(バグによる無限ループ等)に備えて、組織とワークスペースの支出上限を必ず設定しておく。

## 最初の一歩

platform.claude.comで$5分のクレジットを購入(Max・Ultra・Team契約者なら付属のAPIクレジットを紐付け)し、支出上限を低めに設定したうえで、上記のcurl例をそのまま実行してみる。

## 関連トピック

- [OpenAI APIの基本](openai-api-basics.md)
- [Google Gemini APIの基本](google-gemini-api-basics.md)
- [Function Calling(Tool Use)の基本](function-calling-basics.md)
- [バッチ処理(Batch API)の基本](batch-api-basics.md)
- [Claudeの基本](../part03-ai-chat-tools/claude-basics.md)
- [トークンとは何か](../part02-llm-basics/what-are-tokens.md)
- [推論モデル(Reasoning Model)とは何か](../part02-llm-basics/reasoning-model-basics.md)

## 更新履歴

### 2026-12-22: Claude Opus 5.6・Sonnet 5.6(12月21日公開)に合わせて最新化し、5.5からの移行確認点を新設
- **内容**: 現行モデル表・使い分け・コード例・料金表・レート制限の枠共有・Fast modeの提供範囲をOpus 5.6/Sonnet 5.6に更新。30日間のデータ保持、履歴の書き換えエラー、構造化出力の停止理由、effort既定値の変更などを移行の確認表にまとめた
- **出典**: [Models overview](https://platform.claude.com/docs/en/models/overview) / [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) / [What's new in Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6) / [What's new in Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6) / [Rate limits](https://platform.claude.com/docs/en/api/rate-limits) / [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) / [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

### 2026-12-14: モデルラインナップ・料金・レート制限を2026年12月時点に最新化し、async toolsを追加
- **内容**: 現行モデルをFable 5.2(11月9日)・Opus 5.5(9月22日)・Sonnet 5.5(9月28日)・Haiku 5.5(10月7日)の4グレードに更新し、料金表(キャッシュ読み取り倍率・Batch単価・Haiku 5.5の10万トークン境界・Fast mode・米国内処理1.1倍)を差し替え。公式の推奨(迷ったらOpus 5.5)と移行時の破壊的変更を追記。2026年12月9日に提供開始したasync tools(Messages APIは正式、Managed Agentsはベータ)を代表機能・使い分けに追加。APIバージョン2026-10-21(temperature等の廃止)に合わせてコード例を更新。Max・Ultra・Teamに付く毎月のAPIクレジット、無料枠なし・最低$5のクレジット購入、支出上限・Evaluationティア・ramp limit・独立レート枠(Opus 5.5/Opus 5/Fable 5.2)を反映。Opus 4.8のFast mode終了、Sonnet 4.5の提供終了を反映
- **出典**: [Claude Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[Claude Docs: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)、[Claude Docs: Release notes](https://platform.claude.com/docs/en/release-notes/overview)、[Claude Docs: Async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools)、[Claude Docs: Async tools in Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/async-tools)、[Claude Docs: Rate limits](https://platform.claude.com/docs/en/api/rate-limits)、[Claude Docs: API versions](https://platform.claude.com/docs/en/api/versioning)、[Claude Docs: API credits for Max, Ultra, and Team plans](https://platform.claude.com/docs/en/about-claude/api-credits-for-subscribers)

### 2026-09-18: Claude Fable 5.1の登場とSonnet 5の価格恒久化を反映
- **内容**: 2026年9月1日に登場した「Claude Fable 5.1」(基本単価はFable 5と同じ$10/$50だが、キャッシュ読み取り単価が0.1倍から0.025倍に引き下げ)と招待制の「Claude Mythos 5.1」を反映し、最上位モデルの表記をFable 5からFable 5.1に更新。Claude Sonnet 5の$2/$10について、当初「8月31日までの導入価格」だったものが値上げ撤回により標準価格として恒久化されたことを反映(注意点にも追記)。Opus 5・Opus 4.8限定の新機能「Fast mode」(単価2倍で高速化、Batch API併用不可)を代表的な機能・料金体系に追加
- **出典**: [Claude Platform Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[VentureBeat: Anthropic's Claude Fable 5.1 and Mythos 5.1 arrive with a 75% cost reduction for Fable cache reads](https://venturebeat.com/technology/anthropics-claude-fable-5-1-and-mythos-5-1-arrive-with-a-75-cost-reduction-for-fable-cache-reads)

### 2026-08-05: Claude Opus 5の登場を反映
- **内容**: 2026年7月下旬に登場した「Claude Opus 5」(Opus 4.8の後継、料金はOpus 4.8と同じ$5/$25)をラインナップに追加し、コーディング・複雑な判断向けの推奨モデルをOpus 4.8からOpus 5に更新。コード例のモデルIDをclaude-opus-5に変更(用途別の使い分けも追記)。旧世代Opus(4.8/4.7/4.6)は合算のレート制限枠を共有する一方、Claude Opus 5は独立したレート制限枠を持つ点を追記。Claude Managed Agentsのセッション稼働時間課金($0.08/セッション時間)を追記
- **出典**: [Claude Platform Docs: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)、[Claude Platform Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[Claude Platform Docs: Rate limits](https://platform.claude.com/docs/en/api/rate-limits)、[Technology.org: Anthropic Debuts Claude Opus 5 at Half the Price](https://www.technology.org/2026/07/27/anthropic-claude-opus-5-launch-half-price/)

### 2026-07-20: モデルラインナップ・料金・レート制限を最新化
- **内容**: モデルグレードをFable 5/Opus 4.8/Sonnet 5(新登場)/Haiku 4.5の4段階に更新し、コード例のモデルIDをclaude-sonnet-5に変更。料金表・Prompt Cachingの割引率(キャッシュ書き込み1.25倍/2倍・読み取り0.1倍)・長コンテキストの無料枠・新トークナイザーによるトークン数増加を追記。レート制限(Start/Build/Scaleの3段階の支出上限・RPM/ITPM/OTPM)の節を新設。Extended ThinkingをAdaptive Thinkingに用語更新し、Web検索ツール・Claude Managed Agentsを代表機能に追加
- **出典**: [Claude Platform Docs: 料金(日本語)](https://platform.claude.com/docs/ja/about-claude/pricing)、[Claude Platform Docs: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)、[Claude Platform Docs: Rate limits](https://platform.claude.com/docs/en/api/rate-limits)

### 2026-07-06: 初版執筆
- **内容**: Claude.aiとAnthropic APIの違い、Messages APIの呼び出し方、APIキー取得手順、料金体系(モデル別トークン単価)、Tool Use/Extended Thinking/Prompt Caching/Batch APIの概要、OpenAI APIとの比較表を整理
- **出典**: [Claude Platform Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[Claude Platform Docs: API overview](https://platform.claude.com/docs/en/api/overview)、[Claude Platform Docs: Versioning](https://platform.claude.com/docs/en/api/versioning)、[Claude Platform Docs: Using the Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)、[CloudZero: Anthropic Claude API Pricing In 2026](https://www.cloudzero.com/blog/claude-api-pricing/)
- **注記**: モデル別の具体的な料金は変更が頻繁なため、本文の数値は目安として扱い、最新の単価は必ず [Claude Platform公式Pricingページ](https://platform.claude.com/docs/en/about-claude/pricing) で確認すること
