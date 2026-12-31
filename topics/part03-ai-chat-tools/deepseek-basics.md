---
title: "DeepSeekの基本"
part: 3
chapter: 第5章 主要ツール各論
tags: [DeepSeek, 中国AI, オープンウェイト, 推論モデル, データプライバシー]
created: 2026-07-06
updated: 2026-12-31
---

# DeepSeekの基本

## これは何か

DeepSeek(ディープシーク)は、中国・杭州のAI企業が開発する生成AIである。無料のチャット、開発者向けのAPI(プログラムからAIを呼び出す窓口)、そして**オープンウェイト**(モデルの中身のデータを公開し、誰でも自社の環境で動かせる形)のモデルを提供している。

困りごとは、「安くて高性能と聞くが、中国企業のサービスに業務データを入れてよいのか判断できない」こと。答えは**使い方によって変わる**。公式のチャットやAPIに入れたデータは中国で保存される。一方、公開されたモデルを自社の環境で動かすなら、データはDeepSeek社に渡らない。この2つを分けて考えるのが出発点になる。

## 仕組み・背景

### 3つの使い方と、データの行き先

| 使い方 | データの行き先 | 業務利用の考え方 |
|---|---|---|
| ① 公式のチャット・アプリ | DeepSeek社が中国で収集・処理・保存する(公式プライバシーポリシー) | 公開情報での試用まで |
| ② 公式API | 同社のサーバーで処理される。機密の業務には使わない前提で考える | 公開情報・ダミーデータでの検証まで |
| ③ 公開モデルを自社や国内クラウドで動かす | 自社または契約したクラウドの中 | 機密データを扱う場合の選択肢。ただし設備と運用が必要 |

### 現行モデル(2026年12月31日時点)

| 項目 | V4.1-Flash | V4-Pro |
|---|---|---|
| APIでの名前 | `deepseek-flash` | `deepseek-v4-pro` |
| 現在の版 | 2026年12月14日版(1214) | 2026年8月13日版(0813) |
| 画像の読み取り | できる | できない |
| 一度に読める量 | 100万トークン | 100万トークン |
| 出力の上限 | 38.4万トークン | 38.4万トークン |
| 公開モデルのライセンス | MIT(商用利用・改変・再配布が可能) | MIT |

トークンは文字量を数える単位。どちらも、答える前に考える「思考モード」が標準でオンになっている。

**名前の印象と違い、新しいのはFlashのほう**である。2026年9月10日に登場したV4.1-Flashは、画像の読み取りに標準で対応した。V4-Flashと、画像対応の実験版V4-Flash-Vision-Expは役目を終え、古い名前で呼び出すとV4.1-Flashに回される。V4-Proは9月14日で受付を終える予定だったが、公式の更新履歴では提供の継続が案内されている。

秋以降は、検索・文書の読み取り(OCR)・音声の文字起こしと読み上げのAPIも加わった。

## 使いどころ・使い分け

| 状況 | 判断の目安 |
|---|---|
| 契約書・顧客情報・未公開の経営情報を扱う | 公式のチャット・APIは使わない。データ保護の契約がある法人向けプラン([主要AIチャットツールの比較](./ai-chat-tools-plan-model-comparison.md))を選ぶ |
| 大量の公開情報を安く処理したい | 候補になる。ただし**最安とは限らない**(次の試算)ため、必ず他社の小型モデルと比べる |
| データを外に出せないので、自社内でAIを動かしたい | 公開モデルが候補。まず小さなモデルで足りないかを確かめる([ローカルLLMの基本](../part08-specialized-ai-tools/local-llm-basics.md)) |
| 米国の連邦政府機関と取引がある | 使う前に法務へ確認する(後述の排除命令) |
| 社内の一般社員が日常的に使うチャットを選びたい | 向かない。管理機能やデータ保護の契約で選ぶ |

### 「圧倒的に安い」は今も本当か

10万件のメールを要約する場合(1件あたり入力1,000・出力200トークン、合計で入力1億・出力2,000万トークン)の試算。各社の定価からの単純計算で、思考モードで増える出力やキャッシュの割引は含まない。

| モデル | 入力 / 出力の単価(100万トークン) | 合計 |
|---|---|---|
| DeepSeek V4.1-Flash(通常時間) | 0.15ドル / 0.60ドル | 27ドル |
| DeepSeek V4.1-Flash(混雑時間) | 0.30ドル / 1.20ドル | 54ドル |
| DeepSeek V4-Pro(通常時間) | 0.66ドル / 1.98ドル | 約106ドル |
| GPT-6 Luna | 0.10ドル / 0.50ドル | 20ドル |
| Claude Haiku 5.5 | 0.10ドル / 0.50ドル | 20ドル |
| Claude Sonnet 5.6 | 2ドル / 10ドル | 400ドル |

**単価だけなら、米国勢の小型モデルのほうが安い場面がある。** 上位モデルとの差は今も大きいが、「安いからDeepSeek」という理由だけでは選べなくなった。品質は自社のデータで比べる。

## 実務での使い方

### 試すとき(個人・検証目的)

1. chat.deepseek.com を開き、アカウントを作る(会社のメールアドレスで登録してよいかは先に確認する)
2. 公開情報だけを使って試す(公開済みのプレスリリースの要約など)
3. 同じ指示をふだん使っているAIにも入れ、答えを並べて比べる

モードの切り替えなど画面の構成は変更が続いているため、画面の表示に従う。

### APIを使うとき(開発者向け)

- platform.deepseek.com でAPIキーを発行する。OpenAI形式・Anthropic形式の両方で呼び出せるので、既存のプログラムは接続先とモデル名の変更で試せる
- **モデル名は `deepseek-flash` に書き換える**。`deepseek-v4-flash` は今も受け付けられるが、実際に動くのは別のモデル(V4.1-Flash)である
- 料金は時間帯で2倍違う。**混雑時間は日本時間の平日10〜13時と15〜19時**(協定世界時1〜4時・6〜10時。中国の祝日を除く)。急がない処理は夜間・週末に回すと半額になる
- 同じ前置きを繰り返す処理では、キャッシュ(一度読んだ内容の再利用)が効く。V4.1-Flashの通常時間なら、該当部分の入力は100万トークンあたり0.003ドルになる

### 自社で動かすとき

V4.1-Flashは全体で5,520億パラメータ(モデルの大きさの単位。ほかに記憶用の部品が1,960億)あり、**「Flash」でも手元のPCで動く大きさではない**。データセンター向けのGPU(AIの計算に使う半導体)と、運用できる技術者が要る。検討は次の順で進める。

1. 外に出せないのは本当に全データか、匿名化すれば足りないかを確かめる
2. 国内リージョンで処理する法人向けのクラウドAIで足りないかを確かめる
3. それでも必要なら、小型の公開モデルから試す

### コピペで使える社内ルール文

```
## DeepSeekの利用について
1. DeepSeek社が提供するチャット・アプリ・APIに、業務データを入力しないでください。
   入力した内容は中国で保存され、中国の法令が適用されます。
2. 技術検証で使う場合は、公開情報かダミーデータに限り、
   事前に情報システム部門へ申請してください。
3. 他社の製品やサービスにDeepSeekのモデルが組み込まれている場合は、
   「どこで動いているか」「入力データが誰に渡るか」を提供元に確認してください。
4. 米国政府機関に関わる案件では、組み込みも含めて使用しないでください。
```

## 注意点・よくある誤解

- **日本では禁止されていないが、公的機関が注意を呼びかけている**: 個人情報保護委員会は2025年2月3日(3月5日更新)、取得された個人情報を含むデータが中国のサーバーに保存され、中国の法令が適用されると情報提供した。デジタル庁も2025年2月6日、政府機関に向けて注意を促す事務連絡を出している
- **米国では連邦の民間機関に排除命令が出た**: 国土安全保障長官が2026年7月24日に署名し、10月20日に官報へ掲載された。DeepSeekの製品だけでなく、**DeepSeekを使って作られた第三者の製品**も対象になる。一般企業や個人の利用を禁じるものではないが、米政府と取引のある企業は影響を確かめる必要がある
- **国によって扱いが違う**: イタリアでは2025年1月の当局の命令以降、アプリの配信が止まっている。韓国では2025年2月に新規ダウンロードが止まったあと、4月に再開した。海外拠点がある企業は国ごとに確認する
- **入力は学習に使われうる**: プライバシーポリシー(2026年2月10日更新)では、入力をモデルの改善に使うことがあるとされている。利用者は学習への利用を拒む権利を持つが、拒んでも中国で保存される点は変わらない
- **「オープンだから安全」と「公式サービスが安全」は別の話**: 安全性を左右するのはモデルの国籍だけではなく、どこで動かすか。逆に、自社で動かしても、回答の誤りや偏りがなくなるわけではない
- **他社サービスの裏側で使われていることがある**: 導入するAIサービスの説明資料に「DeepSeek」とあれば、動いている場所とデータの扱いを確かめる
- **料金と型番の変化が速い**: 2026年だけで値上げ・値下げ・モデルの交代が続いた。見積もりの直前に公式の料金ページを見る

## 最初の一歩

社内のAI利用ルールに、DeepSeekの公式サービスと「DeepSeekのモデルを組み込んだ他社製品」の扱いが書かれているかを確かめる。なければ上のルール文をたたき台にして、情報システム部門に相談する。

## 関連トピック

- [主要AIチャットツールのプラン・料金・モデル横断比較](./ai-chat-tools-plan-model-comparison.md)
- [主要LLM APIの横断比較(OpenAI・Anthropic・Google)](../part09-api-development/llm-api-cross-tool-comparison.md)
- [ローカルLLMの基本(自社PC・サーバーで動かす生成AI)](../part08-specialized-ai-tools/local-llm-basics.md)
- [オープンソースAIモデルのライセンス比較(商用利用時の論点)](../part08-specialized-ai-tools/open-source-model-license-comparison.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-31: V4.1-Flashと米国の排除命令に合わせて全面改訂
- **内容**: 現行モデル(V4.1-Flash-1214・V4-Pro-0813)と料金に差し替え、「使い方ごとのデータの行き先」を軸に再構成。他社の小型モデルのほうが安い場面があることを試算で示し、米国の連邦機関向け排除命令・社内ルール文を追加。確認できないR2の観測記事と性能の順位は削除
- **出典**: [DeepSeek API 料金(公式)](https://api-docs.deepseek.com/quick_start/pricing), [DeepSeek API 更新履歴(公式)](https://api-docs.deepseek.com/updates), [DeepSeek-V4.1-Flash(公式発表)](https://api-docs.deepseek.com/news/news260910), [Hugging Face モデルカード](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash), [DeepSeek プライバシーポリシー](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html), [個人情報保護委員会](https://www.ppc.go.jp/news/careful_information/250203_alert_deepseek/), [デジタル庁 事務連絡(2025年2月6日)](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/d2a5bbd2-ae8f-450c-adaa-33979181d26a/e7bfeba7/20250206_councils_social-promotion-executive_outline_01.pdf), [The Hacker News(米国の排除命令)](https://thehackernews.com/2026/10/us-orders-deepseek-removed-from-federal.html), [Mad Robot(各国の規制状況)](https://madrobot.blog/2026/10/20/is-deepseek-banned-countries-us-uk-india-australia-canada/), [Grok Build Models & Pricing(比較用の他社定価)](https://docs.grok.com/build/agents-window/models-and-pricing)

### 2026-09-04: V4の正式版(GA)移行の経緯を訂正・詳細化し、マルチモーダル実験モデルの追加を反映
- **内容**: 前回版で「2026年7月17日にV4が正式版(GA)へ昇格」としていた記述を訂正。実際には7月中旬のグレースケールテストを経て、軽量版V4-Flashが7月31日付チェックポイント「V4-Flash-0731」で先にGA移行し、続いて最上位のV4-Proが8月13日付チェックポイント「V4-Pro-0813」でGA移行するという2段階のロールアウトだったことを明記(ピーク/オフピーク課金の導入・8月16日の値上げはこのV4-Pro GAに紐づくもの)。V4-Pro-0813でHLE(Humanity's Last Exam)ベンチマークが素点37.7→42.7、ツール利用込み48.2→60.0に改善したと報告されている点、思考の強さを指定する3段階(low/high/max)の呼称、チャットアプリの「Instant Mode/Expert Mode」「DeepThink」「Search」トグルの実際の構成を追記。2026年8月21日に追加された画像入力対応の実験モデル「DeepSeek-V4-Flash-Vision-Exp」(料金はV4-Flashと同水準)を新規に反映。次世代モデルR2は2026年9月時点でも未発表で、新規のリーク・発表観測もない状態が続いていることを確認。日本・イタリア・韓国の規制状況(前回版の内容)に2026年8月中旬〜9月上旬時点で新たな動きがないことを確認し、日付表記を更新
- **出典**: [DeepSeek API Docs: DeepSeek-V4-Pro GA Release(news260813)](https://api-docs.deepseek.com/news/news260813/)、[DeepSeek API Docs: DeepSeek-V4-Flash-Vision-Exp Release(news260821)](https://api-docs.deepseek.com/news/news260821/)、[DigitalOcean Changelog: Now Available: DeepSeek-V4-Flash-0731](https://ideas.digitalocean.com/changelog/now-available-deepseek-v4-flash-0731)、[Hugging Face Blog(ResterChed): DeepSeek V4 Flash Is Now Official](https://huggingface.co/blog/ResterChed/deepseek-v4-flash-official-release)、[MindStudio: DeepSeek-V4-Pro-0813 Benchmarks](https://www.mindstudio.ai/blog/deepseek-v4-pro-0813-benchmarks)、[Medium(302.AI): DeepSeek-V4-Flash-Vision-Exp Review](https://medium.com/@302.AI/deepseek-v4-flash-vision-exp-review-88b4b66e1958)、[DeepSeek API Docs: Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/)

### 2026-08-16: API料金の再改定(値上げ)とR2・規制動向を最新化
- **内容**: DeepSeekが2026年8月16日16:00(UTC)にV4-Pro/V4-Flashの料金体系を再改定したことを反映。ピーク/オフピークの2段階構造(ピーク=オフピークの2倍)自体は維持しつつ、単価をV4-Flashで入力$0.14→オフピーク$0.22/ピーク$0.44、出力$0.28→オフピーク$0.66/ピーク$1.32、V4-Proで入力$0.435→オフピーク$0.66/ピーク$1.32、出力$0.87→オフピーク$1.98/ピーク$3.96に引き上げ、キャッシュヒット時の値上げ幅がさらに大きい(報道ベースでV4-Proのキャッシュヒット入力が最大12倍)ことを追記。次世代モデルR2は2026年8月時点でも未発表で、これまでに少なくとも3回延期が報じられ、発表観測が浮かんでは否定されるというパターンを繰り返している経緯を追加。イタリアの競争当局(AGCM)がハルシネーション表示に関する別件の調査を2026年4月に終結させた一方、Garanteによるデータ保護上の利用制限は解除されていない点、日本のデジタル庁の2025年2月の注意喚起が2026年6月のDS-920ガイドラインでも引用され続けている点を追記
- **出典**: [DeepSeek API Docs: Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/)、[DeepSeek API Docs: Change Log](https://api-docs.deepseek.com/updates/)、[Bloomberg: DeepSeek Raises AI Service Prices, Bringing Rates Closer to Rivals](https://www.bloomberg.com/news/articles/2026-08-13/deepseek-increases-prices-for-ai-services-by-multiple-times)、[Fortune: DeepSeek increases prices for AI services by multiple times](https://fortune.com/2026/08/13/deepseek-increases-prices-for-ai-services-by-multiple-times/)、[PYMNTS: DeepSeek Introduces Peak-Hour Pricing That Quadruples Current Levels](https://www.pymnts.com/news/artificial-intelligence/2026/deepseek-introduces-peak-hour-pricing-that-quadruples-current-levels/)、[Engadget: DeepSeek's AI models are about to cost four times more](https://www.engadget.com/2236912/deepseek-ai-models-get-four-times-pricier/)、[InfoWorld: DeepSeek raises some V4 prices by more than 10x as AI demand strains capacity](https://www.infoworld.com/article/4209439/deepseek-raises-some-v4-prices-by-more-than-10x-as-ai-demand-strains-capacity.html)、[TechNode: DeepSeek denies rumors of August launch for R2 AI model](https://technode.com/2025/08/14/deepseek-denies-rumors-of-august-launch-for-r2-ai-model/)、[デジタル庁: デジタル社会推進標準ガイドラインDS-920(2026年6月12日)](https://www.digital.go.jp/assets/contents/node/information/field_ref_resources/decb64eb-f26e-41cb-8d37-f3dd173108b8/59054b35/20260612_resources_standard_guidelines_guideline_01.pdf)、[Reuters(TradingView配信): Italy closes probe into DeepSeek after commitments to warn of AI 'hallucination' risks](https://www.tradingview.com/news/reuters.com,2026:newsml_L6N3Y60W0:0-italy-closes-probe-into-deepseek-after-commitments-to-warn-of-ai-hallucination-risks/)

### 2026-07-20: V4の正式版(GA)移行とピーク時課金、他国の規制動向を最新化
- **内容**: DeepSeek V4が2026年7月17日にプレビューから正式版(GA)へ移行し、北京時間9-12時・14-18時のピーク時に料金が2倍となる「ピーク時課金」が新設されたことを反映。旧モデル名`deepseek-chat`/`deepseek-reasoner`の廃止日時(2026年7月24日15:59 UTC)を明記。次世代モデルR2が学習基盤(Huawei→NVIDIA)のトラブルとCEOの判断で遅延している経緯を追加。韓国のアプリストア配信停止が同年4月にオプトアウト機能追加を経て解除された経緯、イタリアが2026年7月時点でも制限を継続している点、9か国以上が何らかの制限を課している状況を追記し、コーディング・推論ベンチマークの評価やChatGPT/Claude/Geminiとの料金比較を現在の相場観に更新
- **出典**: [DeepSeek API Docs: Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/)、[TechNode: DeepSeek to launch V4 in mid-July with new peak-time API pricing](https://technode.com/2026/06/30/deepseek-to-launch-v4-in-mid-july-with-new-peak-time-api-pricing/)、[Tech Buzz China(X): DeepSeek V4 official version peak-time pricing announcement](https://x.com/TechBuzzChina/status/2071745549917688075)、[TrendForce: DeepSeek R2 Model Launch Reportedly Delayed Amid Huawei Ascend Chip Hurdles](https://www.trendforce.com/news/2025/08/14/news-deepseek-r2-model-launch-reportedly-delayed-amid-huawei-ascend-chip-hurdles/)、[Northeastern Chronicle: DeepSeek Returns To South Korea](https://www.northeasternchronicle.in/news/deepseek-app-south-korea-2025/)、[The Record from Recorded Future News: Italy blocks Chinese AI tool DeepSeek over privacy concerns](https://therecord.media/italy-blocks-chinese-ai-tool-deepseek-over-privacy-concerns)、[Surfshark(PR TIMES): DeepSeekは最も頻繁に制限対象となっているAIチャットボット](https://prtimes.jp/main/html/rd/p/000000005.000176142.html)

### 2026-07-06: 初版執筆
- **内容**: DeepSeekの位置づけ(オープンウェイト戦略・低コスト開発の主張とその信頼性)、V4-Pro/V4-Flashの現行ラインナップとR1からの統合経緯、チャットアプリ・API・自社ホスティングの実務的な使い方、日本のデジタル庁・個人情報保護委員会の注意喚起と他国の利用制限動向、ChatGPT/Claude/Geminiとのコスト・データ保護面の比較を整理
- **出典**: [DeepSeek API Docs: Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing)、[DeepSeek API Docs: Thinking Mode](https://api-docs.deepseek.com/guides/thinking_mode)、[DeepSeek API Docs: V4 Preview Release](https://api-docs.deepseek.com/news/news260424)、[CNBC: China's DeepSeek releases preview of long-awaited V4 model as AI race intensifies](https://www.cnbc.com/2026/04/24/deepseek-v4-llm-preview-open-source-ai-competition-china.html)、[デジタル庁: DeepSeek等の生成AIの業務利用に関する注意喚起(事務連絡、令和7年2月6日)](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/d2a5bbd2-ae8f-450c-adaa-33979181d26a/e7bfeba7/20250206_councils_social-promotion-executive_outline_01.pdf)、[個人情報保護委員会: DeepSeekに関する情報提供](https://www.ppc.go.jp/news/careful_information/250203_alert_deepseek/)、[日本経済新聞: DeepSeekの利用に注意 政府が各省庁に喚起](https://www.nikkei.com/article/DGXZQOUA069NC0W5A200C2000000/)、[South China Morning Post: South Korea says DeepSeek sent data to ByteDance owned servers in China without consent](https://www.scmp.com/news/asia/east-asia/article/3307788/south-korea-says-deepseek-sent-data-bytedance-owned-servers-china-without-consent)、[Techstrong.ai: Early Critic of DeepSeek Says Model Cost Was $1.6 Billion, Not $5.6 Million](https://techstrong.ai/agentic-ai/early-critic-of-deepseek-says-model-cost-was-1-6-billion-not-5-6-million/)、[CNBC: DeepSeek's AI claims have shaken the world — but not everyone's convinced](https://www.cnbc.com/2025/01/30/chinas-deepseek-has-some-big-ai-claims-not-all-experts-are-convinced-.html)
