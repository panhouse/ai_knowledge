---
title: OpenAI APIの基本
part: 9
chapter: 第1章 LLM APIの基礎
tags: [OpenAI API, 従量課金, APIキー, トークン, GPT-6.3 Astra, GPT-6.2 Sol, Responses API]
created: 2026-07-04
updated: 2026-12-29
---

# OpenAI APIの基本

## これは何か

「ChatGPTの有料プランに入っているから、DifyやGASからも同じAIを呼び出せるはず」という誤解は多い。実際には、**ChatGPT(月額)とOpenAI API(使った分だけの従量課金)は別の契約・別の会計**である。社内システムや自動化ツールにAIを組み込むには、API側で支払いの設定が必要になる。

このページでは、モデルの選び方、費用の見積もり方、終了予定の確認までを扱う。

## 仕組み・背景

APIは、プログラムや他のツールからAIを呼び出すための窓口である。文章を送ると、AIの回答が返ってくる。

料金は**トークン**(文章を細かく分けた単位。詳しくは[トークンとは何か](../part02-llm-basics/what-are-tokens.md))の量で決まる。送る側(入力)と返ってくる側(出力)で単価が違い、現行の4モデルは出力が入力の5倍である。AIが答える前に考えた分も、出力として課金される。

### 現行モデル(2026年12月時点)

名前の末尾が大きさを表す。Astraが最上位で、Sol、Terra、Lunaの順に小さく安くなる。数字は世代で、大きさごとに更新の時期が違う。

| モデル(API ID) | 向く用途 | 入力 | キャッシュ入力 | 出力 |
|---|---|---|---|---|
| GPT-6.3 Astra(`gpt-6.3-astra`) | 最も難しい課題、複雑な推論とコーディング | $8 | $0.40 | $40 |
| GPT-6.2 Sol(`gpt-6.2-sol`) | 日常業務の主力、多数のエージェントの実行 | $2 | $0.10 | $10 |
| GPT-6.1 Terra(`gpt-6.1-terra`) | 画像の読み取り、画面操作を速く安く | $1 | $0.05 | $5 |
| GPT-6 Luna(`gpt-6-luna`) | 分類・抽出など、単純で大量の処理 | $0.10 | $0.01 | $0.50 |

(100万トークンあたりの米ドル。標準処理、入力27.2万トークンまで)

4モデルとも、一度に読める量は105万トークン、最大出力は12.8万トークンである。考える深さは`reasoning effort`で調整する。TerraとLunaは`none`(考えない)から選べるが、**AstraとSolは最低でも`low`**になる。

## 使いどころ・使い分け

| やりたいこと | 選ぶもの |
|---|---|
| 自分がチャット画面で使う | ChatGPTの契約(APIは不要) |
| DifyやGAS、社内システムにAIを組み込む | OpenAI API |
| 問い合わせの分類、定型の項目抽出 | GPT-6 Luna |
| 社内チャットボット、要約、下書き | GPT-6.2 Sol |
| 帳票や画面の画像を読む | GPT-6.1 Terra |
| Solで精度が足りない難しい分析や開発 | GPT-6.3 Astra |
| 夜間にまとめて処理すればよい | Batch API(半額) |

OpenAIは、複雑な推論とコーディングにはAstraを既定として勧めている。一方、AstraはSolの4倍の単価である。業務への組み込みでは、**Solで試し、簡単な処理はLunaへ下げ、足りない処理だけAstraへ上げる**と、費用を抑えやすい。

他社との比較は[主要LLM APIの横断比較](llm-api-cross-tool-comparison.md)を参照。

## 実務での使い方

### 始め方

1. platform.openai.com にログインする。ChatGPTと同じアカウントでよい
2. 組織の支払い設定で、クレジットを購入する
3. **先に支出の上限を設定する**(後述)
4. platform.openai.com/api-keys で「Create new secret key」を選び、用途が分かる名前を付ける。電話番号の確認を求められることがある
5. 表示されたキーを安全な場所に保管する。全文が見られるのは作成時だけ

キーは用途ごとに分ける。漏れたときに、そのキーだけを止められる。

### 最小の実行例

```bash
curl https://api.openai.com/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-6.2-sol",
    "input": "次の問い合わせを「料金」「不具合」「その他」のどれかに分類し、分類名だけを答えてください。\n\n先月の請求額が、契約時の説明と違うようです。"
  }'
```

新しく作るなら、この**Responses API**を使う。以前からあるChat Completions APIで動いているシステムは、すぐに書き換えなくてもよい。

### 費用の見積もり方

計算式は「(入力トークン × 入力単価 + 出力トークン × 出力単価)× 件数」。問い合わせの要約を月1万件、1件あたり入力2,000・出力300トークンとした場合の試算は次のとおり。

| モデル | 月の費用(標準) | Batch API |
|---|---|---|
| GPT-6 Luna | 約$3.5 | 約$1.75 |
| GPT-6.2 Sol | 約$70 | 約$35 |
| GPT-6.3 Astra | 約$280 | 約$140 |

考えた分のトークンは含めていない。少ない件数で試し、実際の使用量を確かめてから予算を決める。

### 費用が変わる条件

| 条件 | 料金への影響(2026年12月時点) |
|---|---|
| 入力が27.2万トークンを超える | **その依頼全体**が、入力2倍・出力1.5倍の単価になる |
| 同じ前置きを繰り返し送る | 2回目以降の読み取りは、Luna以外が入力単価の5%、Lunaが10%。書き込みは1.25倍(30分)か2.5倍(12時間) |
| Batch API | 半額。結果は後で受け取る |
| バックグラウンド処理 | 対象モデルは、2時間以内の完了で30%引き、8時間以内で40%引き |
| Fast(優先処理) | 約2倍 |
| Web検索ツール | 1,000回あたり$10。読み込んだ内容のトークン代は別 |
| データの処理地域を指定する | 2026年3月5日以降に出たモデルは10%増し |

前置き(指示や社内規程)を先頭に、毎回変わる質問を最後に置くと、キャッシュが効きやすい。

### 上限の設定

| 種類 | 内容 |
|---|---|
| 支出アラート | 決めた額に達すると通知する。**処理は止まらない** |
| 支出の上限(hard limit) | 決めた額に達すると、エラー(429)を返して止める |
| OpenAIが決める月間の利用枠 | クレジットの購入累計で自動的に上がる。Build($5以上)は月$500、Launch($100以上)は月$5,000、Grow($500以上)は月$200,000まで |

支出の上限は、組織全体とプロジェクトの両方に設定できる。検証用と本番用でプロジェクトを分け、検証用には低い上限を付ける。確認は「Settings」→「Organization」→「Limits」から行う。

### 業務ツールとの連携

- **Dify**: モデルの提供元の設定で、OpenAIのAPIキーを登録する
- **GAS**: `UrlFetchApp`で呼び出す。キーはコードに書かず、スクリプトプロパティに保存する([GASからのAI API連携](gas-ai-api-integration.md))
- **n8n・Make・Zapier**: OpenAI用の部品に、APIキーを登録する

### 終了したもの・終了が近いもの(2026年12月29日時点)

社内の自動化にモデル名を直接書いている場合は、この表と突き合わせる。

| 日付 | 終了するもの | 公式が示す移行先 |
|---|---|---|
| 2026年8月26日(終了) | Assistants API | Responses APIとConversations API |
| 2026年10月23日(終了) | GPT-3.5 Turbo、GPT-4、GPT-4 Turbo、o1、o3-mini、o4-mini、GPT-4.1 nano | GPT-5.6系 |
| 2026年11月30日(終了) | Agent Builder、Evals、保存型のプロンプト(`/v1/prompts`) | Agents SDKなど。プロンプトはコード側で管理 |
| 2026年12月11日(終了) | GPT-5、GPT-5 mini、GPT-5 nano、o3 | GPT-6.2 Sol、GPT-6.1 Terra、GPT-6 Luna |
| 2027年1月6日 | 音声合成のTTS-1、GPT-4o mini TTS | GPT-Realtime-2.1 mini(呼び出し方が変わる) |
| **2027年1月14日** | **GPT-4o、GPT-4o mini、GPT-4.1、GPT-4.1 mini** | GPT-6 Luna |
| 2027年2月26日 | 文字起こしのWhisper-1、GPT-4o Transcribe | GPT-Transcribeなど |
| 2027年4月1日 | GPT-5.1、GPT-5.4 nano | GPT-6.2 Sol、GPT-6 Luna |

特にGPT-4o miniは、古い手順記事をまねて作ったGASやDifyのアプリに残りやすい。

コピペで使える棚卸しの依頼文:

```
次のコード(または設定)から、OpenAIのモデル名とAPIの種類をすべて抜き出してください。
・表の列: 使っている場所、モデル名、APIの種類、日付が付いた固定版かどうか
・モデル名が変数や設定から読み込まれている場合は「設定を要確認」と書く
・終了日や後継モデルは推測で書かない(公式の一覧と私が照合します)

(ここに貼り付け。APIキーは必ず消してから貼る)
```

## 注意点・よくある誤解

- **ChatGPTの月額はAPIの割引にならない**: 会計は別である。ただし、ProとBusinessには毎月のAPIクレジットが付く(手続きが必要で、使い残しは失効する)。条件は[ChatGPTのプラン比較](../part03-ai-chat-tools/chatgpt-plan-comparison.md)を参照
- **ChatGPTでの終了と、APIでの終了は時期が違う**: ChatGPTの画面から消えても、APIではしばらく動くことがある。逆に、ニュースの日付だけを見て安心しない
- **モデルを替えたら、同じ課題で確かめ直す**: 名前を書き換えて動いても、回答の傾向や費用は変わる。過去の実例を20件ほど用意しておくと比べやすい
- **支出アラートだけでは止まらない**: 自動化の設定ミスで呼び出しが繰り返されると、通知に気づくまで課金が続く。上限の設定と併用する
- **APIキーをチャットや共有ファイルに貼らない**: 漏れたキーは他人に使われ、請求は自社に届く
- **入力の境目に注意する**: 長い資料をまとめて送り、27.2万トークンを少し超えるだけで全体の単価が上がる。必要な部分だけを送る
- **料金とモデルは頻繁に変わる**: 稟議や社内資料には「○年○月時点」と書き、契約前に公式の料金ページで確認する

## 最初の一歩

社内のGAS・Dify・n8nなどで使っているOpenAIのモデル名を1つ確認し、上の終了一覧に載っていないかを調べる。

## 関連トピック

- [Function Calling(Tool Use)の基本](function-calling-basics.md)
- [主要LLM APIの横断比較](llm-api-cross-tool-comparison.md)
- [Anthropic API(Claude API)の基本](anthropic-api-basics.md)
- [Google Gemini APIの基本](google-gemini-api-basics.md)
- [バッチ処理(Batch API)の基本](batch-api-basics.md)
- [JSONモード・Structured Outputsの基本](json-mode-structured-outputs.md)
- [トークンとは何か](../part02-llm-basics/what-are-tokens.md)

## 更新履歴

### 2026-12-29: 現行の4モデル(GPT-6.3 Astra〜GPT-6 Luna)と終了予定に合わせて全面改訂
- **内容**: モデル・料金表を現行に差し替え、費用の試算、単価が変わる条件(入力27.2万トークン超・キャッシュ・Batch・バックグラウンド処理)、支出アラートと上限の違い、Responses APIの実行例を追加。2026年8月以降に終了したモデル・機能と、2027年1月14日に終了するGPT-4o・GPT-4.1系などを一覧にし、社内の棚卸し用の依頼文を付けた
- **出典**: [Pricing | OpenAI](https://developers.openai.com/api/docs/pricing)、[Models | OpenAI](https://developers.openai.com/api/docs/models)、[Deprecations | OpenAI](https://developers.openai.com/api/docs/deprecations)、[Rate limits | OpenAI](https://developers.openai.com/api/docs/guides/rate-limits)、[Quickstart | OpenAI](https://developers.openai.com/api/docs/quickstart)

### 2026-09-17: GPT-6 Astraの登場を反映して最新化
- **内容**: 2026年9月3日にAPI・ChatGPT・Azure OpenAI Service・AWS Bedrockへ同時展開された次世代フラッグシップ「GPT-6 Astra」(モデルID`gpt-6-astra`、コンテキスト100万トークン、Preparedness FrameworkでCriticalレベルのサイバーセキュリティ能力と初めて位置づけられたモデル)を追記。料金表にAstra($10/$1キャッシュ/$50)を追加し、GPT-5.6 Solが2026年11月21日まで適用のプロモーション価格($4/$0.40/$20、旧$5/$30)に切り替わっている点を反映。`gpt-5.4-cyber`が2026年10月1日までに`gpt-5.6-cyber`へ移行期限を迎える点も追記
- **出典**: [OpenAI: GPT-6 Astra: A new generation of intelligence](https://openai.com/index/gpt-6-astra/)、[OpenAI Deployment Safety Hub: GPT-6 Astra System Card](https://deploymentsafety.openai.com/gpt-6-astra)、[CNBC: OpenAI announces rollout of GPT-6 Astra model](https://www.cnbc.com/2026/09/03/open-ai-astra-gpt-6-cyber.html)、[9to5Mac: OpenAI releasing major upgrade to ChatGPT and Codex with GPT-6 Astra](https://9to5mac.com/2026/09/04/openai-releasing-major-upgrade-to-chatgpt-and-codex-with-gpt-6-astra-details-here/)、[OpenAI API Pricing (公式): developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing)

### 2026-08-03: 料金体系とモデル廃止スケジュールを最新化
- **内容**: 2026年7月30日のGPT-5.6 Terra・Luna大幅値下げ(Lunaは約80%安、Terraは約20%安、Solは据え置き)を反映して料金表を更新。reasoning effortの段階を`none`〜`max`の6段階に具体化し、Sol Fastモード(2倍料金・最大2.5倍速)を追記。o4-mini・Assistants APIの廃止時期を「ChatGPT向け」と「API向け」で明確に区別して整理し、利用量に応じたレート制限(Usage tier)の存在を追記。次世代モデル(コード名Astra)の動向にも軽く言及
- **出典**: [Yahoo Finance: OpenAI cuts GPT-5.6 Luna and Terra prices by up to 80%](https://finance.yahoo.com/technology/ai/articles/openai-cuts-gpt-5-6-173045044.html)、[VentureBeat: AI price wars, OpenAI cuts GPT-5.6 Luna prices by 80%](https://venturebeat.com/technology/ai-price-wars-openai-cuts-gpt-5-6-luna-prices-by-80-as-model-competition-shifts-toward-cost)、[CNBC: OpenAI cuts prices for two of its GPT-5.6 AI models](https://www.cnbc.com/2026/07/30/open-ai-price-cut-gpt.html)、[Axios: OpenAI discounts GPT-5.6 Luna and Terra](https://www.axios.com/2026/07/30/openai-cuts-prices-gpt-terra-luna5)、[TheRouter.ai: OpenAI's biggest deprecation wave yet](https://therouter.ai/news/openai-legacy-model-deprecation-wave-july-october-2026/)、[OpenAI Developer Community: Assistants API beta deprecation, August 26, 2026 sunset](https://community.openai.com/t/assistants-api-beta-deprecation-august-26-2026-sunset/1354666)、[OpenAI: Retiring GPT-4o, GPT-4.1, GPT-4.1 mini, and OpenAI o4-mini in ChatGPT](https://openai.com/index/retiring-gpt-4o-and-older-models/)、[The News: OpenAI is preparing to launch a new Astra model series](https://www.thenews.com.pk/latest/1410885-openai-is-preparing-to-launch-a-new-astra-model-series-what-to-know)

### 2026-07-19: モデルラインナップと料金体系を最新化
- **内容**: 2026年7月9日に広く提供開始されたGPT-5.6(Sol/Terra/Luna)への刷新を反映し、モデル体系・料金表・o-series統合の動向、Responses API/Chat Completions API/Assistants API廃止スケジュール、Batch API・キャッシュ割引の最新値を追記
- **出典**: [OpenAI: Previewing GPT-5.6 Sol](https://openai.com/index/previewing-gpt-5-6-sol/)、[OpenAI Developer Community: Introducing GPT-5.6 series](https://community.openai.com/t/introducing-gpt-5-6-series-sol-terra-and-luna-coming-july-9-10am-pt/1384931)、[OpenAI Help Center: A preview of GPT-5.6 Sol, Terra and Luna](https://help.openai.com/en/articles/20001325-a-preview-of-gpt-56-sol-terra-and-luna)、[MarkTechPost: OpenAI Releases GPT-5.6](https://www.marktechpost.com/2026/07/09/openai-releases-gpt-5-6-a-three-tier-model-family-with-programmatic-tool-calling/)、[VentureBeat: OpenAI unveils GPT-5.6](https://venturebeat.com/technology/openai-unveils-gpt-5-6-sol-terra-and-luna-models-but-only-accessible-to-limited-preview-partners-for-now-per-us-gov)、[TheRouter.ai: OpenAI legacy model deprecation wave](https://therouter.ai/news/openai-legacy-model-deprecation-wave-july-october-2026/)

### 2026-07-04: 初版執筆
- **内容**: ChatGPTとOpenAI APIの違い、料金体系の基本、APIキー取得手順、ノーコードツールとの連携例、Batch API/Function Calling/Structured Outputsの概要を整理
- **出典**: [OpenAI Developer Community](https://community.openai.com/t/openai-pay-as-you-go-vs-chatgpt-subscription/160812)、[OpenAI Developer Community: APIキー発行手順](https://community.openai.com/t/how-to-generate-openai-api-key/401363)、[SIOS Tech Lab](https://tech-lab.sios.jp/archives/46026)
- **注記**: モデル別の具体的な料金は変更が頻繁なため本文では意図的に固定額を明記していない。最新の単価は必ず [OpenAI公式Pricingページ](https://openai.com/api/pricing/) で確認すること
