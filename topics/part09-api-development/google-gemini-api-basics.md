---
title: Google Gemini APIの基本
part: 9
chapter: 第1章 LLM APIの基礎
tags: [Gemini API, Google AI Studio, Vertex AI, Gemini Enterprise Agent Platform, APIキー, LLM API, Gemini 4, Gemini Helium]
created: 2026-07-06
updated: 2026-12-20
---

# Google Gemini APIの基本

## これは何か

Gemini.app(gemini.google.com)やGoogle AI Pro/Ultraに課金していれば、DifyやGASなど他のツールからもGeminiを自由に呼び出せる、と誤解している人は多い。実際にはGemini.appのサブスク(Free/Google AI Pro/Ultra)とGemini API(従量課金)は完全に別契約であり、社内システムやノーコードツールにGeminiを組み込みたい場合はAPIを別途利用する必要がある。この関係は[OpenAI APIの基本](openai-api-basics.md)・[Anthropic API(Claude API)の基本](anthropic-api-basics.md)で説明したChatGPT/Claude.aiとの構図と同じだが、Geminiには「無料で試せる開発者用サンドボックス」であるGoogle AI Studioと、企業向けに管轄が分かれるGemini Enterprise Agent Platform(旧Vertex AI)経由という2つの入口がある点が特徴的である。

## 仕組み・背景

- **Gemini.app**: gemini.google.com上でチャット形式でGeminiと対話する、エンドユーザー向けの製品。Free/Google AI Pro/Ultraなどの月額サブスクリプションで提供される。詳細は[Google Geminiの基本](../part03-ai-chat-tools/google-gemini-basics.md)を参照。
- **Gemini API(Google AI Studio経由)**: 開発者向けのインターフェースで、個人開発者・スタートアップ・プロトタイピング向けの「最速で試せる」入口。aistudio.google.com上でAPIキーを発行し、`generativelanguage.googleapis.com`のエンドポイントにHTTPリクエストを送ってGeminiを呼び出す。Gemini.appのサブスク契約とは別会計で、Google AI Pro/Ultraに入っていてもAPI利用料は割引されない。逆にGemini.appを契約していなくてもGoogleアカウントさえあればAPIのみ無料枠で試せる。
- **Gemini API(Gemini Enterprise Agent Platform経由)**: 同じGeminiモデルを、Google Cloudのプロジェクト・IAM(権限管理)・データ居住地(リージョン)制御・SLA(サービス品質保証)付きで呼び出す企業向けの入口。従来「Vertex AI」と呼ばれていたが、2026年4月23日のGoogle Cloud Next 26でAgentspace等を統合し「Gemini Enterprise Agent Platform」への改称・再編が発表され、同年5月末までに移行が完了した。Model Garden・AutoML・Model Registry・Endpoints・Pipelinesといった旧Vertex AIの機能群は、この「エージェント基盤」の中の一部として位置づけ直されている。呼称は変わったが、Gemini APIそのものの呼び出し方(エンドポイント・SDK)は後方互換で維持されているため、既存コードの書き換えは不要である。社内のガバナンス要件(データを学習に使わせない、リージョンを固定する等)が絡む本番導入ではこちらが選ばれることが多い。

料金は「トークン(文章を分割した単位)」ごとの従量課金で、入力(プロンプト)側より出力(生成結果)側の単価が高く設定されている。モデルのグレード(後述のGemini Helium、Gemini 4ファミリーの各モデル、Flash-Lite)によっても単価は大きく変わる。加えて、Gemini 3世代以降のモデルは回答前に内部で「思考(Thinking)」する推論型モデルであり、この思考過程もトークンとして生成され、ユーザーには見えない部分も含めて出力トークン料金で課金される点に注意が必要である(詳細は後述)。

## 使いどころ・使い分け

| やりたいこと | 向いている入口 |
|---|---|
| 自分でチャット画面から質問・相談したい | Gemini.app(Free/Google AI Pro/Ultra) |
| 個人開発・プロトタイプで手早くAPIを試したい | Gemini API(Google AI Studio、無料枠あり) |
| 社内システムやスプレッドシートにGeminiの機能を組み込みたい | Gemini API(Google AI Studio、小〜中規模ならこれで十分) |
| データ居住地・IAM・SLAなど企業のガバナンス要件を満たしたい | Gemini API(Gemini Enterprise Agent Platform、旧Vertex AI経由) |
| Difyやn8nなどノーコードツールでAIアプリを作りたい | Gemini API(ノーコードツール側にAPIキーを設定) |
| 大量のデータを一括で要約・分類したい(即時応答不要) | Gemini APIのBatch API(標準料金の50%引で処理できる) |
| 100万トークン級の長大な資料・複数ドキュメントをまるごと読ませたい | Gemini Helium/Gemini 4 Neon/Gemini 4 Carbonなど100万トークンのコンテキストウィンドウを持つモデル |
| 最新のWeb情報を踏まえて回答させたい | Grounding with Google Search機能を有効化した呼び出し(有料枠のみ。検索クエリ単位の課金) |

## 実務での使い方

### APIキーの取得手順(Google AI Studio)

1. aistudio.google.com にアクセスし、Gemini.appと同じGoogleアカウントでログインする
2. 左サイドバーの「Get API key」、または直接 aistudio.google.com/app/apikey にアクセス
3. 「Create API key」をクリックし、キーを紐づけるGoogle Cloudプロジェクトを選択する(無料枠だけで試す場合は課金設定なしでも発行できる)
4. 生成されたキーをコピーして安全な場所に保管する(平文で共有しない)
5. 本番利用に進む場合は、AI Studioの「Projects」ページ(またはAPI keysページ)で対象プロジェクトの「Billing Tier」列にある「Set up billing」をクリックし、請求先アカウントを設定する。2026年3月23日以降、新規ユーザーは原則として**前払い(Prepay)**が求められ、最初に最低購入額(通常5ドル相当)のクレジットを購入すると有料のTier 1になる(Prepayは残高がプラスの間だけ使える。設定画面で前払いが必須かどうかが表示される)
6. 想定外の請求を防ぐため、「Spend」ページの「Monthly spend cap」→「Edit spend cap」でプロジェクトごとの月間上限を設定しておく(2026年12月時点では任意設定・試験的機能)

### 最小のコード例(Generative Language API)

```bash
curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:generateContent" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [
      {"parts": [{"text": "この請求書PDFの合計金額を1文で要約して"}]}
    ]
  }'
```

OpenAI API(`Authorization: Bearer`)やAnthropic API(`x-api-key`ヘッダー)と異なり、Gemini APIは`x-goog-api-key`ヘッダー、またはURLクエリパラメータ`?key=`でキーを渡す方式に対応している。クエリパラメータ方式はアクセスログやブラウザ履歴にキーが残るリスクがあるため、本番環境ではヘッダー渡しを使うのが安全である。

### モデル指定の考え方(Gemini HeliumとGemini 4ファミリー)

2026年秋に、Gemini APIの主力は「Pro/Flash/Flash-Lite」という3.x系の呼び分けから、元素名で呼ぶ**Gemini 4ファミリー**に切り替わった。さらに2026年12月18日には、普段使い・大量処理向けの新モデル**Gemini Helium**(`gemini-helium`)が無料枠・有料枠の両方で一般提供(GA)になった。公式のモデル一覧は「新規プロジェクトでは最新のGemini Heliumまたは3.5 Flash-Liteを使う」よう案内している。2026年12月時点の構成は次のとおり(モデル名は頻繁に更新されるため、必ずGoogle AI Studioのドキュメントで最新のモデルIDを確認すること)。

| モデル(モデルID) | 一般提供開始 | 位置づけ | 向いている用途 |
|---|---|---|---|
| **Gemini Helium**(`gemini-helium`) | 2026年12月18日 | 新しい普及版。Googleは「Hydrogenと同等の性能を出力トークン4割以上少なく出せる」と説明。コンテキスト窓100万トークン、無料枠あり。モデルIDに「4」が付かない点に注意 | チャットボット、要約、業務アプリのバックエンド、エージェント処理、大量処理 |
| Gemini 4 Hydrogen(`gemini-4-hydrogen`) | 2026年11月12日 | Heliumの1つ前の普及版。単価はHeliumと同じ。2026年12月時点で廃止日は未発表 | 既存システムの継続利用。新規はHeliumを選ぶ |
| **Gemini 4 Neon**(`gemini-4-neon`) | 2026年11月18日 | HeliumとCarbonの中間。複雑なコーディング・分析・ナレッジワーク向け。コンテキスト窓100万トークン | 精度が要る分析、コード生成、複数資料の読み込み |
| **Gemini 4 Carbon**(`gemini-4-carbon`) | 2026年11月10日 | 最上位の推論モデル。最も難しい多段階の調査・ソフトウェア開発・数理/科学の問題向け。コンテキスト窓100万トークン | 難問の分析、長期の開発タスク、高精度が要る専門業務 |
| Gemini 3.5 Flash-Lite(`gemini-3.5-flash-lite`) | 2026年7月21日 | 3.x系の最軽量・最安クラス。無料枠あり | 高頻度・大量呼び出しの分類・タグ付けなどコスト重視の処理 |
| Gemini 3.8 Flash(`gemini-3.8-flash`) | 2026年9月2日 | 公式には「前世代のFlashモデル」の扱い。旧`gemini-2.5-pro`の振り替え先 | 既存システムの継続利用 |

ファミリー最初のモデルだった**Gemini 4 Argon(`gemini-4-argon`)は2026年12月15日に廃止**され、既存プロジェクトからのリクエストはCarbonに振り替えられて**Carbonの単価で課金**される(新規プロジェクトからは呼び出せない)。3.x系・2.5系も整理が進み、`gemini-3.7-flash`は`gemini-3.8-flash`へ、`gemini-3.5-flash`は`gemini-3.6-flash`へ、2026年12月1日からは`gemini-2.5-pro`が`gemini-3.8-flash`へ、`gemini-2.5-flash`が`gemini-3.5-flash-lite`へ、それぞれ自動で振り替えられている(`gemini-2.5-flash-lite`は非推奨になっていない)。**振り替え後は出力の傾向や単価が変わる**ため、旧モデルIDを指定している既存システムは、HeliumやGemini 4系へ明示的に切り替えて動作を確かめておく。なお次期モデルとして予告されていた「Gemini 3.5 Pro」は、Googleがリリース計画を取りやめている。

迷ったら「**まずHeliumで動かし、精度が足りない処理だけNeon(さらに足りなければCarbon)、コストが問題になった処理だけ3.5 Flash-Liteに切り替える**」という段階的な選び方が実務的である。

#### 思考の深さ(thinking_level)の指定

Gemini HeliumとGemini 4系は、API側で思考の深さを`thinking_level`パラメータで選べる。深くするほど精度は上がるが、思考トークン(出力課金)と待ち時間が増える。

| モデル | 指定できる深さ | 既定値 |
|---|---|---|
| Gemini Helium | minimal / low / medium / high / xhigh | high |
| Gemini 4 Hydrogen・Neon | low / medium / high / xhigh | high |
| Gemini 4 Carbon | low / medium / high | medium |

Heliumで新たに用意された`minimal`は、思考をほぼオフにする設定。定型の分類・抽出のように「考えさせる必要がない」大量処理では、まずminimalやlowで品質を確かめると、出力課金と応答時間を大きく削れる。

### 料金体系のイメージ(2026年12月時点。価格は変更が頻繁なため、必ず公式の料金ページで最終確認すること)

標準(Standard)の有料枠の単価。100万トークンあたりのドル建て。

| モデル | 入力 | 出力(思考トークン含む) | キャッシュ済み入力 | Batch(入力/出力) | 無料枠 |
|---|---|---|---|---|---|
| Gemini Helium | 1.50ドル | 7.50ドル | 0.075ドル | 0.75ドル/3.75ドル | あり |
| Gemini 4 Hydrogen | 1.50ドル | 7.50ドル | 0.075ドル | 0.75ドル/3.75ドル | あり |
| Gemini 4 Neon | 3.00ドル | 15.00ドル | 0.15ドル | 1.50ドル/7.50ドル | なし |
| Gemini 4 Carbon | 4.00ドル | 20.00ドル | 0.20ドル | 2.00ドル/10.00ドル | なし |
| Gemini 3.5 Flash-Lite | 0.30ドル | 2.50ドル | 0.03ドル(別途保存料) | 0.15ドル/1.25ドル | あり |

- **Carbonの導入価格は終了済み**: Carbon(とArgon)の入力2ドル/出力10ドルという導入価格は2026年11月30日で終わり、12月1日から入力4ドル/出力20ドルになった。導入価格で作ったPoCの見積もりは、本番予算にする前に作り直す。単価2倍の結果、NeonのほうがCarbonより安い
- **HeliumとHydrogenは同じ単価**: 乗り換えても単価は変わらないが、Googleによれば同等の性能を少ない出力トークンで出せるため、請求額は下がる方向に働く
- **3.8 Flash・3.6 Flashは2027年1月1日に値上げ**: 2026年12月31日までは入力0.75ドル/出力3.75ドルだが、2027年1月1日から入力1.50ドル/出力7.50ドル(Heliumと同額)になる。旧`gemini-2.5-pro`を指定しているシステムは振り替え先が3.8 Flashなので、この値上げの影響を受けないか請求額を確認しておく
- **思考(Thinking)トークンも出力課金の対象**: Gemini 3世代以降の推論モデルは、回答を組み立てる前に内部で「思考」を行い、そのトークンも(ユーザーに見えない場合でも)出力トークン料金で課金される。単純なタスクでは数%程度だが、複雑な数学・コーディングタスクでは思考トークンが総コストの3割前後を占めることもあり、想定より請求額が大きくなる典型的な原因になっている。前述の`thinking_level`で深さを抑えるのが第一の対策
- **キャッシュ(同じ長い前提文の再利用)**: Gemini 4系とHeliumは、同じ前置きを含むリクエストを自動で割引する「暗黙キャッシュ」のみに対応し(開発者がキャッシュを明示的に作る方式は非対応)、キャッシュ済み入力は標準入力の95%引になる。保存料はかからない。**2027年1月12日からは、Gemini 4系のキャッシュ書き込みに標準入力単価の1.25倍がかかる**代わりに、最低5分間は95%引の読み出しが保証される形に変わる(事前にキャッシュ書き込みをオプトアウトすることもできる)。一方、3.5 Flash-Liteなど3.x系の明示キャッシュには、トークン単価とは別に保存料(3.5 Flash-Liteで100万トークン・1時間あたり1ドル)がかかり、短時間しか再利用しないキャッシュはかえって割高になる場合がある
- **Batch API(非同期処理)**: 標準料金の半額。即時応答が不要な一括処理に向く。料金表には、Batchと同額の「Flex」、標準より高い「Priority」という料金区分もある
- **Grounding with Google Search(組み込みWeb検索)**: Heliumや Gemini 4系では**無料枠では使えず**、有料枠で、Gemini 3以降の全モデル合計で月5,000件の検索リクエストまで無料、それを超えると1,000件あたり14ドル(1日1,500件が上限)。1回のプロンプトの中でモデルが3つの事柄を検索すれば3件分カウントされる点に注意(プロンプト数=課金対象ではない)。旧Gemini 2.5系は「グラウンディングを使ったプロンプト数」単位(1,000プロンプトあたり35ドル)で課金方式そのものが異なるため、切り替え時は見積もりの前提を作り直す
- **無料枠の対象モデル**: Google AI Studio自体の利用(ブラウザでの試用)は無料。API経由ではGemini Helium・Gemini 4 Hydrogen・3.5 Flash-Liteなどに無料枠(リクエスト数・トークン数の上限付き)がある。一方、上位のGemini 4 Neon・Carbonは無料枠の対象外で、有料契約が前提になる
- 無料枠で送った入力・出力はGoogleの製品改善に利用される(公式料金表の「Used to improve our products」欄が「Yes」)。有料枠ではデータの取り扱い契約が異なり、原則としてモデル学習には使われない。なお招待制の「Contributor tier」は標準単価の50%引になる代わりに、プロンプトと応答が製品改善に使われる。データを学習に使われたくない場合は有料の標準枠、またはGemini Enterprise Agent Platform(旧Vertex AI)経由の利用を検討する

### レート制限(呼び出し回数の上限)と請求上限の考え方

Gemini APIのレート制限は、RPM(1分あたりのリクエスト数)・TPM(1分あたりの入力トークン数)・RPD(1日あたりのリクエスト数、太平洋時間の午前0時にリセット)の組み合わせで管理され、**APIキー単位ではなくプロジェクト単位**でかかる。支払い実績に応じて「利用ティア」が上がり、上限が緩和される仕組みで、2026年12月時点のティアは次のとおり。

| ティア | 昇格条件(前払い/Prepayの場合) | 昇格条件(後払い/Postpayの場合) | 請求アカウントの月間上限 |
|---|---|---|---|
| 無料(Free) | 課金設定なし | 同左 | — |
| Tier 1 | 請求を設定し、最低額(通常5ドル)を前払い購入 | 有効な請求アカウントを紐づけ | 250ドル |
| Tier 2 | 前払い残高への入金累計100ドル | 支払い累計100ドル+初回支払いから3日経過 | 2,000ドル |
| Tier 3 | 前払い残高への入金累計1,000ドル | 支払い累計1,000ドル+初回支払いから30日経過 | 2万〜10万ドル以上 |

- **ティアごとの月間上限に達すると止まる**: 請求アカウントには自動で月間上限が設定されており、達するとその請求アカウントに紐づく全プロジェクトのAPIが翌月1日まで停止する。上限の引き上げはフォームから申請できる。本番システムを動かすなら、月末に止まらないよう利用額を監視しておく
- **直近10分間の利用額による制限**: RPM/TPM/RPDとは別に、Tier 1で10分あたり10ドル、Tier 2・3で200ドルを超えると、一時的に`429 RESOURCE_EXHAUSTED`エラーが返る。急なトラフィック増加やバッチ処理の詰め込みで想定外に呼び出しが止まる場合は、この制限に触れていないかも確認する
- **プレビュー版・実験版のモデルは制限が厳しい**: GA前のモデルは同じティアでも上限が低めに設定される

モデルごとの具体的な上限値はプロジェクト・時期によって変わるため、Google AI Studioのレート制限ページ(「View your active rate limits in AI Studio」のリンク先)で、自分のプロジェクトの現在値を確認するのが最も確実である。

### ノーコードツール・業務システムとの連携例

- **Dify**: モデルプロバイダーの設定画面で「Google Gemini」を選び、Google AI StudioのAPIキーを入力するだけで、Dify上に作ったチャットボットやワークフローからGeminiを呼び出せる
- **GAS(Google Apps Script)**: `UrlFetchApp`で`generativelanguage.googleapis.com`にHTTPリクエストを送る形で、スプレッドシートの内容を要約・分類するといった社内自動化によく使われる。同じGoogleエコシステムのため、GASとの組み合わせは特に相性が良い
- **n8n / Zapier / Make**: 「Google Gemini」用の専用ノード・アクションが用意されており、他システムとの連携・自動実行のトリガーとして組み合わせて使われる

### 代表的な機能(名前と一言メモ)

- **Function Calling(ツール呼び出し)**: モデルに外部の関数・API・DBクエリを呼び出させる仕組み。OpenAIの「Function Calling」、Anthropicの「Tool Use」に相当する
- **Structured Outputs(構造化出力・JSON mode)**: 開発者が指定したJSON Schemaに厳密に一致する形式で出力させる機能。データ抽出・分類・エージェントのツール入力生成などに使う
- **Grounding with Google Search**: モデルの回答に最新のGoogle検索結果を組み込む、組み込みのWeb検索ツール。他社APIでは別途Web検索ツールを自前で用意する必要があるのに対し、Geminiは公式機能として提供している点が特徴。課金は「検索クエリ単位」で、HeliumやGemini 4系では有料枠でのみ使える
- **Context Caching**: 長いシステムプロンプトやマニュアルなど繰り返し使う前提文をキャッシュし、2回目以降の呼び出しコストを大幅に下げる仕組み(OpenAI/Anthropicのプロンプトキャッシュに相当)。Gemini 4系とHeliumは自動で効く暗黙キャッシュのみ対応
- **Batch API**: 大量のリクエストをまとめて非同期送信し、標準料金の半額で処理する仕組み
- **Thinking(思考モード)**: Gemini 3世代以降で導入された推論機能。回答前に内部で段階的に考え、複雑な問題の精度を上げる一方、思考トークン分も出力課金の対象になる。Gemini 4系とHeliumでは`thinking_level`で思考の深さを指定できる(Heliumはminimal〜xhighの5段階)
- **長いコンテキストウィンドウ**: Gemini Helium/Gemini 4 Neon/Gemini 4 Carbonなど主力モデルは100万トークンの入力に対応しており、複数の長文資料をまるごと読ませる用途で強みを持つ

### OpenAI API・Anthropic APIとの比較表

| 項目 | OpenAI API | Anthropic API(Claude) | Google Gemini API(AI Studio) |
|---|---|---|---|
| 管理画面 | platform.openai.com | platform.claude.com | aistudio.google.com |
| 認証方法 | `Authorization: Bearer <キー>` | `x-api-key: <キー>` | `x-goog-api-key: <キー>`(またはURLクエリ`?key=`) |
| 中核エンドポイント | `/v1/chat/completions` または `/v1/responses` | `/v1/messages` | `/v1beta/models/{model}:generateContent` |
| モデルの呼び分け軸 | GPT系のグレード | Opus(最上位)/Sonnet(バランス)/Haiku(軽量) | Gemini 4 Carbon(最上位)/Gemini 4 Neon(中位)/Gemini Helium(普及版)、軽量処理は3.5 Flash-Lite |
| 無料枠 | 基本的になし(要クレジット購入) | 基本的になし | AI Studioの利用自体は無料、APIもHelium・Hydrogen・3.5 Flash-Liteなどに無料枠あり(Neon・Carbonは有料専用) |
| 外部関数呼び出し | Function Calling | Tool Use | Function Calling |
| JSON/構造化出力 | Structured Outputs | ツール指定によるJSON強制等 | Structured Outputs(response_schema) |
| 組み込みWeb検索 | 別途ツール構成が必要 | 別途ツール構成が必要 | Grounding with Google Search(組み込み機能、有料枠で月5,000件まで無料・以降はクエリ単位課金) |
| キャッシュ割引 | プロンプトキャッシュ(自動適用) | Prompt Caching(目安9割引) | Gemini 4系・Heliumは暗黙キャッシュで95%引(3.x系の明示キャッシュは別途保存料あり) |
| 非同期・低価格処理 | Batch API(約50%割引) | Batch API(約50%割引) | Batch API(50%割引) |
| 長文コンテキストの目安 | モデルにより拡張 | 一部モデルで100万トークン | 主力モデルで標準100万トークン級 |
| 推論(思考)過程の課金 | モデルにより推論トークンを出力課金 | モデルにより拡張思考(Extended Thinking)を出力課金 | Thinking機能を出力トークンとして課金(`thinking_level`で深さを調整) |
| 企業向け入口 | Azure OpenAI Service等 | Amazon Bedrock/Google Cloud経由の提供等 | Gemini Enterprise Agent Platform(旧Vertex AI)、IAM/データ居住地/SLA対応 |

大枠の思想(トークン従量課金、Batch APIでの割引、Function Calling/Tool Useの考え方、推論トークンの出力課金化)は3社ともよく似た方向に収斂しつつあるが、認証ヘッダー・エンドポイント名・パラメータの細部が異なるため、1社用に書いたコードはそのまま他社に流用できない点に注意。

## 注意点・よくある誤解

- **Gemini.app課金とAPI課金は別会計**: Google AI Pro/Ultraの月額料金はAPI利用料の割引にはならない。混同して「なぜ別料金が発生するのか」と驚かないよう、契約前に整理しておく。
- **思考(Thinking)トークンが請求額を押し上げる**: Gemini 3世代以降の推論型モデルは、見えている回答文が短くても、背後で大量の思考トークンを消費していることがある。しかもHelium・Hydrogen・Neonは既定の思考の深さが「high」と深めである。想定より請求額が大きい場合は、まずこの「見えない出力トークン」を疑い、`thinking_level`を下げて品質が保てるか試す。
- **無料枠のデータはモデル改善に使われる可能性がある**: 個人情報や機密情報を含むデータを無料枠で送ると、Googleの学習データとして利用され得る。社内の機密文書を扱う場合は有料枠、またはデータを学習に使わないGemini Enterprise Agent Platform(旧Vertex AI)経由の利用を検討する。
- **上位モデルは無料枠では試せない**: 無料枠で使えるのはHelium・Hydrogen・3.5 Flash-Liteなどの普及版・軽量モデルで、Gemini 4 Neon・Carbonは有料専用。無料枠ではGoogle検索によるグラウンディングも使えない。「無料枠で試したら物足りなかった」という評価は、上位モデルの実力とは別物と考える。
- **ティアの月間上限に達するとAPIが止まる**: 有料ティアには請求アカウント単位の月間上限(Tier 1で250ドルなど)が自動で設定され、達すると翌月1日まで紐づく全プロジェクトが停止する。本番システムでは、利用額の監視と、必要に応じた上限引き上げ申請をあらかじめ済ませておく。
- **料金の切り替え日が続く**: Carbonは2026年12月1日に導入価格から入力4ドル/出力20ドルへ、3.8 Flash・3.6 Flashは2027年1月1日に約2倍へ、Gemini 4系のキャッシュ書き込みは2027年1月12日から有料化(標準入力の1.25倍)と、単価の変更が相次ぐ。月次の請求額が急に変わったら、まずモデルと日付を照らし合わせる。
- **モデル名・世代の入れ替わりが非常に速い**: 2026年7月に3.6 Flash、9月に3.8 Flashが出たばかりで、10〜11月にはGemini 4ファミリー(Argon・Carbon・Hydrogen・Neon)へ主力が移り、12月18日には普及版がHydrogenからHeliumへ交代した。モデルIDも`gemini-helium`のように「4」が付かない形に変わっている。旧モデルIDは非推奨になると新しいモデルへ自動で振り替えられることがあり(例: 2026年12月1日から`gemini-2.5-pro`→`gemini-3.8-flash`、12月15日から`gemini-4-argon`→`gemini-4-carbon`)、気づかないうちに出力や請求額が変わる。記事や社内資料に具体的なモデル名・価格を書く場合は、必ず公式サイトの最新情報を都度確認する。
- **URLクエリでのAPIキー渡しはログに残るリスクがある**: `?key=`方式は手軽だが、アクセスログやブラウザ履歴にキーが残る可能性がある。本番環境では`x-goog-api-key`ヘッダーでの送信、またはサーバー側でのキー管理を徹底する。
- **「Vertex AI」と「Gemini Enterprise Agent Platform」の名称混乱**: 2026年4月のリブランド発表・5月末の移行完了以降も、社内資料や過去の検索結果には「Vertex AI」表記が残っていることが多い。API呼び出し自体は後方互換のため、名称よりも「IAM・データ居住地・SLAが必要ならこちらの入口」という判断軸で捉えておくとよい。

## 最初の一歩

自社でDifyやGASなどのノーコード連携を検討しているなら、まずaistudio.google.comでAPIキーを1つ発行し、無料枠で使えるGemini Helium(`gemini-helium`)に上のcurl例で1回リクエストを送ってみる。続けて`thinking_level`をlowとhighで切り替え、応答の質と速さの違いを確かめておくと、本番のモデル・設定選びの基準になる。

## 関連トピック

- [OpenAI APIの基本](openai-api-basics.md)
- [Anthropic API(Claude API)の基本](anthropic-api-basics.md)
- [Function Calling(Tool Use)の基本](function-calling-basics.md)
- [Google Geminiの基本](../part03-ai-chat-tools/google-gemini-basics.md)

## 更新履歴

### 2026-12-20: Gemini Heliumの追加・Carbonの導入価格終了・Argon廃止・請求ティアの変更を反映
- **内容**: 2026年12月18日GAのGemini Helium(`gemini-helium`、入力1.50ドル/出力7.50ドル、無料枠あり、コンテキスト窓100万トークン)をモデル表・料金表・コード例・最初の一歩に反映し、普及版の推奨をHydrogenからHeliumへ変更。Carbonの導入価格終了(2026年12月1日から入力4ドル/出力20ドル)、Gemini 4 Argonの廃止(12月15日、Carbonへ振り替え・Carbon単価で課金)、3.8 Flash・3.6 Flashの2027年1月1日値上げ、Gemini 4系の暗黙キャッシュと2027年1月12日のキャッシュ書き込み課金開始、`thinking_level`の段階と既定値、Batch単価、検索グラウンディングの無料枠・日次上限を追記。レート制限のティア表を公式の現行条件(Prepay/Postpay別の昇格条件・ティアごとの月間上限)に差し替え、新規ユーザーのPrepay(2026年3月23日以降)とプロジェクト単位の月間上限(任意設定)の記述を公式ドキュメントに合わせて修正
- **出典**: [Google公式ブログ: Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)、[Google AI Studio: Gemini API pricing](https://aistudio.google.com/docs/pricing)、[Google AI Studio: Release notes(Changelog)](https://aistudio.google.com/docs/changelog)、[Google AI Studio: Models](https://aistudio.google.com/docs/models)、[Google AI Studio: Deprecations](https://aistudio.google.com/docs/deprecations)、[Google AI Studio: Thinking](https://aistudio.google.com/docs/thinking)、[Google AI Studio: Rate limits](https://aistudio.google.com/docs/rate-limits)、[Google AI Studio: Billing](https://aistudio.google.com/docs/billing)

### 2026-11-23: Gemini 4ファミリーへの主力モデル交代と3.x系・2.5系の振り替え予定を反映
- **内容**: モデル指定の節をGemini 4ファミリー(Hydrogen・Neon・Carbon・Argon)のモデルID・一般提供日・位置づけに全面更新し、料金表を2026年11月時点の単価(Carbon・Argonの導入価格の期限を含む)に差し替え。`gemini-3.7-flash`・`gemini-3.5-flash`の非推奨と自動振り替え、2026年12月1日からの`gemini-2.5-pro`・`gemini-2.5-flash`の振り替え、Gemini 4 Hydrogenの無料枠提供、Gemini 3.5 Proのリリース中止を反映。コード例・比較表・最初の一歩のモデル名を更新
- **出典**: [Google AI Studio: Release notes(Changelog)](https://aistudio.google.com/docs/changelog)、[Google公式ブログ: Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)、[Google公式ブログ: Gemini 4 Neon を発表](https://blog.google/intl/ja-jp/company-news/technology/introducing-gemini-4-neon/)、[9to5Google: Gemini 4 Carbon rolling out(2026年11月10日)](https://9to5google.com/2026/11/10/gemini-app-4-carbon/)、[Khaleej Times(ロイター配信): Google announces Gemini 4 flagship AI model after months of delays](https://www.khaleejtimes.com/business/google-announces-gemini-4-flagship-ai-model-after-months-of-delays-2)

### 2026-08-09: Flashラインナップの世代交代(3.6 Flash/3.5 Flash-Lite)・レート制限のティア表・グラウンディング課金の詳細を反映
- **内容**: 2026年7月21日にGemini 3.5 Flash→Gemini 3.6 Flash、Gemini 3.1 Flash-Lite→Gemini 3.5 Flash-Liteへ主力Flash系モデルが置き換わったことを反映し、モデル指定表・料金体系・コード例・比較表のモデル名と価格(3.6 Flash: 入力1.5ドル/出力7.5ドル、3.5 Flash-Lite: 入力0.3ドル/出力2.5ドル)を更新した。あわせて政府・パートナー限定の「Gemini 3.5 Flash Cyber」の存在を追記。「Gemini 3.5 Pro」は2026年8月9日時点でも依然未GA(コーディング性能の作り直しで開発難航、8月中との観測報道はあるが未確定)であることを更新。レート制限を無料/Tier1/Tier2/Tier3の表に整理し、新たに判明した「直近10分間のスペンドベース制限」(Tier1で10ドル、Tier2・3で200ドル)を追記。Grounding with Google Searchの課金が「検索クエリ単位」かつ「1プロンプト内の複数検索は複数クエリ課金」である点、月5,000件の無料枠があることを明確化した
- **出典**: [Unite.AI: Google Ships Three Gemini Flash Models as Its Flagship Slips](https://www.unite.ai/google-ships-three-gemini-flash-models-as-its-flagship-slips/)、[Google Blog: Introducing Gemini 3.6 Flash, 3.5 Flash-Lite, and 3.5 Flash Cyber](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/)、[eesel AI: Gemini 3.5 Flash-Lite pricing](https://www.eesel.ai/blog/gemini-3-5-flash-lite-pricing)、[eesel AI: Gemini 3.6 Flash pricing: full cost breakdown](https://www.eesel.ai/blog/gemini-3-6-flash-pricing)、[eesel AI: Gemini 3.5 Pro: is it out yet?](https://www.eesel.ai/blog/gemini-3-5-pro)、[AI Free API: Gemini API Rate Limits 2026: Complete Per-Tier Guide](https://www.aifreeapi.com/en/posts/gemini-api-rate-limits-per-tier)、[Parallel: Gemini Google Search Grounding vs Parallel Search API](https://parallel.ai/articles/gemini-google-search-grounding-vs-parallel)
- **注記**: Google公式ドキュメント(ai.google.dev)は今回のリサーチ環境からの直接アクセスが遮断されていたため、開発者向けメディア・アグリゲーターサイトの複数情報源を突き合わせて裏取りした。数値は目安として扱い、最新の単価・モデルIDは必ず [Gemini API公式Pricingページ](https://ai.google.dev/gemini-api/docs/pricing) と [Modelsページ](https://ai.google.dev/gemini-api/docs/models) で確認すること

### 2026-07-20: モデルラインナップ・料金・無料枠・Vertex AI改称を全面最新化
- **内容**: 現行モデルをGemini 3.5 Flash(GA)/Gemini 3.1 Pro(プレビュー)/Gemini 3.1 Flash-Liteに更新し、噂される次世代「Gemini 3.5 Pro」の延期状況と旧世代(Gemini 3 Pro/Flash・Gemini 2.5系)の非推奨・段階的廃止(Gemini Enterprise Agent Platform上で2026年10月16日以降廃止予定)を追記。料金表を2026年7月時点の実額(Flash: 入力1.5ドル/出力9ドル、Pro: 2ドル/12ドル〜4ドル/18ドル、Flash-Lite: 0.25ドル/1.5ドル)に更新し、Gemini 3世代で新たに課金対象となった「思考(Thinking)トークン」、Context Cachingのストレージ課金、Grounding with Google Searchの課金方式変更(プロンプト単位→検索クエリ単位)を新規追記。2026年4月の無料枠縮小(Pro有料化・月間スペンドキャップ必須化・新規アカウントの前払い請求必須化)を反映。「Vertex AI」から「Gemini Enterprise Agent Platform」への改称完了(2026年4月23日発表・5月末移行完了、Agentspace統合)を反映し、レート制限(利用ティア)の節を新設した
- **出典**: [Google Cloud: Gemini Enterprise Agent Platform(旧Vertex AI)](https://cloud.google.com/products/gemini-enterprise-agent-platform)、[Google Cloud: Agent Platform Pricing](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing)、[Google Blog: Gemini 3.5 frontier intelligence with action](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5/)、[Google Blog: Gemini 3.1 Pro](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-pro/)、[MarkTechPost: Google Introduces Gemini 3.5 Flash at I/O 2026](https://www.marktechpost.com/2026/05/20/google-introduces-gemini-3-5-flash-at-i-o-2026-a-faster-and-cheaper-model-for-ai-agents-and-coding/)、[gcpstudyhub: Google Is Retiring Gemini 2.5 on Agent Platform](https://gcpstudyhub.com/blog/google-is-retiring-gemini-2-5-on-agent-platform-what-you-need-to-know-and-do-before-october-2026)、[gcpstudyhub: Vertex AI Is Now Gemini Enterprise Agent Platform](https://gcpstudyhub.com/blog/vertex-ai-replaced-by-gemini-enterprise-agent-platform)、[BenchLM.ai: Gemini API Pricing (July 2026)](https://benchlm.ai/blog/posts/gemini-api-pricing)
- **注記**: 「Gemini 3.5 Pro」の仕様・価格・GA時期は2026年7月20日時点で未確定情報(複数メディアが延期を報道)であり、公式発表前提の内容ではない。モデル名・料金は改定が非常に頻繁なため、本文の数値は目安として扱い、最新の単価・モデルIDは必ず [Gemini API公式Pricingページ](https://ai.google.dev/gemini-api/docs/pricing) と [Modelsページ](https://ai.google.dev/gemini-api/docs/models) で確認すること

### 2026-07-06: 初版執筆
- **内容**: Gemini.appとGemini APIの違い(Google AI Studio経由・Vertex AI経由)、APIキー取得手順、モデル指定の考え方(Pro/Flash/Flash-Lite)、料金体系(無料枠・従量課金)、Function Calling/Structured Outputs/Grounding with Google Search/Context Caching/Batch APIの概要、OpenAI API・Anthropic APIとの3社比較表を整理
- **出典**: [Google AI for Developers: Gemini Developer API pricing](https://ai.google.dev/gemini-api/docs/pricing)、[Google AI for Developers: Using Gemini API keys](https://ai.google.dev/gemini-api/docs/api-key)、[Google AI for Developers: Rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)、[Google AI for Developers: Function calling with the Gemini API](https://ai.google.dev/gemini-api/docs/function-calling)、[Google AI for Developers: Structured outputs](https://ai.google.dev/gemini-api/docs/structured-output)、[Google Cloud: Gemini Enterprise Agent Platform(旧Vertex AI)](https://cloud.google.com/products/gemini-enterprise-agent-platform)
- **注記**: モデル名・料金は改定が非常に頻繁なため、本文の数値は目安として扱い、最新の単価・モデルIDは必ず [Gemini API公式Pricingページ](https://ai.google.dev/gemini-api/docs/pricing) と [Modelsページ](https://ai.google.dev/gemini-api/docs/models) で確認すること
