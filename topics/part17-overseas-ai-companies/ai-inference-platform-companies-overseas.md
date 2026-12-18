---
title: 海外のAI推論・モデル運用基盤企業一覧
part: 17
chapter: 第2章 AI半導体・インフラ系
tags: [AI推論, 推論API, GPUクラウド, ネオクラウド, オープンモデル, Baseten, Together AI, Fireworks AI, Modal, CoreWeave, Lambda, Replicate]
created: 2026-12-18
updated: 2026-12-18
---

# 海外のAI推論・モデル運用基盤企業一覧

## このカテゴリについて

学習済みのAIモデルを「本番で動かす(推論=インファレンス、モデルに入力を与えて回答を
生成させる処理)」ための基盤を、API・サーバーレス実行環境・GPUクラウドとして提供する
海外企業を一覧する。オープンモデル(重みが公開されたモデル)を自社専用に動かしたい、
OpenAI・Anthropic等のAPI以外の調達先を持ちたい、GPUを時間借りしたい、という場面で
「どの会社が何を提供しているか」を把握するためのページ。

- **本ページの範囲**: 推論API・モデルのホスティング(デプロイ)基盤・サーバーレスGPU・
  GPUクラウド(いわゆる「ネオクラウド」、NVIDIA製GPUの貸し出しに特化した新興クラウド)の事業者
- **範囲外(別ページ)**: GPU・独自チップそのものを作る企業(NVIDIA・AMD・Broadcom、および
  独自チップ+推論クラウドのGroq・Cerebras)は
  [海外のAI半導体・インフラ企業一覧](ai-chip-infrastructure-companies-overseas.md)、
  AWS・Azure・Google Cloud経由のモデル利用は
  [Azure OpenAI Service・Amazon Bedrock経由でのLLM API利用の基本](../part09-api-development/enterprise-cloud-llm-api-basics.md)
  を参照

2026年は、このカテゴリの企業が評価額を数倍に伸ばす大型調達を相次いで発表した年だった
(Basetenの評価額は2026年1月の50億ドルから12月に300億ドルへ)。AIエージェントの普及で
推論の量そのものが急増し、「モデルを作る会社」とは別に「モデルを安く速く動かす会社」に
資金が集まっている。

## 選び方:どこからモデルを呼ぶか

業務でLLMを使う(または自社サービスに組み込む)とき、モデルの調達先は大きく4種類ある。
本ページの企業は表の③④にあたる。

| 調達先 | 代表例 | 使えるモデル | 向いている場面 | 注意点 |
|---|---|---|---|---|
| ① モデル開発元のAPI | OpenAI・Anthropic・Google | 自社モデル(GPT・Claude・Gemini) | 最高性能のクローズドモデルを最短で使いたい | モデルは開発元のものに限られる |
| ② ハイパースケーラー経由 | Amazon Bedrock・Azure・Google Cloud Vertex AI | 複数社のモデル(一部オープンモデル含む) | 既存のクラウド契約・データ所在地・社内セキュリティ審査に乗せたい | 新モデルの提供開始が開発元より遅れることがある |
| ③ 推論プラットフォーム | Baseten・Together AI・Fireworks AI・Modal・Replicate | オープンモデル+自社でファインチューニングしたモデル | オープンモデルを低コスト・高速に本番運用したい、自社専用モデルを動かしたい | 事業者ごとに対応モデル・SLA(稼働率保証)が異なる |
| ④ GPUクラウド(ネオクラウド) | CoreWeave・Lambda | 何でも(自分で載せる) | 自社でモデルを学習・運用する体制がある/大量のGPUを確保したい | 運用の手間は利用者側。大口は長期契約が前提 |

**判断の目安**

- **まずは①か②**: 社内業務でチャットや文章生成に使うだけなら、推論基盤企業と直接契約する
  必要は基本的にない。性能・使い勝手は①、社内のクラウド統制に乗せるなら②
- **③を検討するサイン**: (a) 毎月のAPI費用が大きくなり、同等品質のオープンモデルで代替
  できそうなタスクがある、(b) 自社データでファインチューニングしたモデルを本番で動かしたい、
  (c) 特定の中国系・欧州系オープンモデルを使いたいが自前でGPUを持ちたくない
- **④を検討するサイン**: 自社でモデルの学習・推論基盤を運用できるエンジニアがいて、
  数十〜数千枚規模のGPUを継続的に使う見込みがある(一般企業の業務利用ではまれ)
- **③の中での使い分け**: すぐ試すならトークン従量課金の「サーバーレス(共有)API」、
  安定した速度・専有環境が必要なら「専用(Dedicated)デプロイ」、
  AIエージェントのコード実行環境が欲しいならサンドボックス(隔離実行環境)を持つ事業者
  (Modal・Basetenなど)を候補にする

## 企業一覧

### Baseten

- **一言で**: 2019年創業、米サンフランシスコ拠点のAI推論プラットフォーム企業。
  オープンモデルや自社モデルを本番環境で高速・低コストに動かす基盤を提供する。
- **代表プロダクト・サービス**: 専用推論「Dedicated Inference」、トークン課金の「Model APIs」、
  学習基盤「Training」とサーバーレスの追加学習(SFT・強化学習)基盤「Loops」、
  AIエージェント向けの隔離実行環境「Sandboxes」、ゲートウェイ・ルーター・ガードレール基盤「Grid」。
- **特徴・強み**: 2026年12月3日にシリーズGで30億ドルを調達し、評価額は300億ドル
  (Sands CapitalとAltimeter Capitalが主導、NVIDIA・CapitalG等も参加。報道では2回の
  トランシェ〔分割払込〕で評価額260億ドル・300億ドルとされる)。2026年1月のラウンド
  (3億ドル調達、評価額50億ドル)から1年足らずで評価額が6倍になった。同社発表では
  前回調達からARR(年換算収益)が3倍、過去12カ月の売上継続率(NDR)は400%超、
  エンタープライズ事業は前四半期比6倍。顧客としてCanva・Cognition・Coinbase・Datadog・
  HubSpotを公表しており、「オープンモデルへの切り替えで総保有コストを最大70%削減」と
  主張している(同社の主張値)。
- **料金の目安**(2026年12月時点): Model APIsは100万トークン単位の従量課金(入力・
  キャッシュ入力・出力で単価が異なる)。専用推論はGPUの分単位課金で、H100は
  1分あたり約0.108ドル(1時間あたり約6.50ドル)。大口は個別契約(ボリューム割引・予約枠)。
- **最終確認日**: 2026-12-18

### Together AI

- **一言で**: 2022年創業、米サンフランシスコ拠点の「オープンソースAIクラウド」。
  オープンモデルの推論API・ファインチューニング・GPUクラスターをまとめて提供する。
- **代表プロダクト・サービス**: サーバーレス推論(オープンモデルをトークン課金で呼び出し)、
  専用推論エンドポイント、Batch Inference(即時性が不要な処理を割安に実行)、
  ファインチューニング、数千GPU規模の学習用GPUクラスター。
- **特徴・強み**: 2026年7月1日にシリーズCで8億ドルを調達し、評価額は83億ドル
  (TechCrunch報道。Aramco Venturesが主導、NVIDIA・Vista Equity Partners・General Catalyst等が参加)。
  2025年初頭のシリーズB時点の評価額33億ドルから約2.5倍。同社は直近四半期時点で
  年間受注額(ブッキング)11.5億ドル超と説明している(売上高ではない点に注意)。
  創業メンバーにスタンフォード大学のPercy Liang氏、高速化技術FlashAttentionで知られる
  Tri Dao氏らが名を連ね、FlashAttention-4などの最適化技術を自社基盤に組み込む研究志向が特徴。
  顧客にCursor・Cognition・Decagon・ElevenLabs・Sunoなどを挙げる。調達資金で
  公開クラウドの容量を5年で約50倍に拡大する計画。
- **料金の目安**(2026年12月時点): サーバーレス推論は100万トークン単位の従量課金
  (モデルごとに単価が異なる)。専用推論はGPU時間課金でH100が1時間あたり5.49ドル。
  GPUクラスターはH100オンデマンドで1GPU・1時間あたり3.99ドル(長期予約で割引)。
- **最終確認日**: 2026-12-18

### Fireworks AI

- **一言で**: 2022年創業、米カリフォルニア州レッドウッドシティ拠点の推論プラットフォーム企業。
  汎用のオープンモデルを顧客データで「専用モデル」に仕立て、大規模に動かす基盤を提供する。
- **代表プロダクト・サービス**: オープンモデルのサーバーレス推論API、オンデマンドGPUでの
  専用デプロイ、ファインチューニング・強化学習などの学習機能を一体化したプラットフォーム。
- **特徴・強み**: 2026年7月15日(公式ブログ付)にシリーズDで15.05億ドルを調達し、
  評価額は175億ドル(Atreides Management・Index Ventures・TCVが主導、NVIDIA・
  Lightspeed等が参加)。同社発表で年換算収益は10億ドル超、処理量は1日40兆トークン超で、
  そのうち95%超が顧客ごとに特化させたモデルによるもの。顧客にCursor(コーディング用モデル)、
  Harvey(法務AI)などがある。CEOのLin Qiao氏はMetaでPyTorchなどのAI基盤を開発する
  チームを率いた経歴を持つ。
- **料金の目安**(2026年12月時点): サーバーレスは100万トークン単位の従量課金(キャッシュ
  入力は通常入力の半額以下)。混雑時に断られうる「Spot」、低速だが中断されない「Flex」は
  標準価格の50%引き。オンデマンドGPUは秒単位課金でH100が1時間あたり8.00ドル。
- **最終確認日**: 2026-12-18

### Modal(Modal Labs)

- **一言で**: 2021年創業、米ニューヨーク拠点のサーバーレスAIクラウド。Pythonのコード
  数行でGPUを0台から数千台まで自動で増減させて使える実行基盤を提供する。
- **代表プロダクト・サービス**: 推論(Inference/Endpoints)、AIエージェントのコード実行などに
  使う隔離コンテナ「Sandboxes」、学習(Training)、Model APIs、バッチ処理(Batch)。
- **特徴・強み**: 2026年10月14日にシリーズDで7.5億ドルを調達し、評価額は157.5億ドル
  (Accelが主導、Kleiner Perkins等が参加)。同年5月のラウンド時点から評価額は3倍超に
  なった。報道では年換算収益は5月から3倍超の10億ドル超に伸び、その約3分の1を
  Sandboxesが占めるとされ、AIエージェント向け実行環境の需要が成長を牽引している。
  ファイルシステム・コンテナ実行環境・スケジューラーまで自社開発している点が特徴。
  創業者はErik Bernhardsson氏(CEO)とAkshat Bubna氏(CTO)。
- **料金の目安**(2026年12月時点): GPU・CPU・メモリは秒単位の従量課金(H100は1秒あたり
  0.001192ドル=1時間あたり約4.29ドル)。プランは無料のStarter(毎月30ドル分のクレジット付き)、
  月250ドルのTeam(毎月100ドル分のクレジット付き)、個別見積もりのEnterprise。
- **最終確認日**: 2026-12-18

### Replicate(Cloudflare傘下)

- **一言で**: 2019年創業のAIモデル実行プラットフォーム。画像・動画・音声・言語などの
  公開モデルをAPI1本で呼び出せることで開発者に広く使われてきた。2025年12月1日に
  Cloudflareによる買収が完了し、同社の一部となった。
- **代表プロダクト・サービス**: 公開モデルを呼び出すAPI、モデルを本番用のAPIとして
  公開するためのパッケージ形式「Cog」(オープンソース)、自社モデル・ファインチューニング
  済みモデルのホスティング。
- **特徴・強み**: Cloudflareは2025年11月17日に買収合意を発表(金額は非公表)。
  Replicateの5万超の本番対応モデルを、Cloudflareのエッジ推論サービス「Workers AI」の
  利用者にも提供していく方針を示している。2026年12月時点でもreplicate.comは独自の
  料金表・モデルカタログでサービスを継続している。
- **料金の目安**(2026年12月時点): 公開モデルの多くはハードウェアごとの秒単位課金、
  一部の画像生成モデルなどは出力1枚・出力トークン単位の課金。自社モデル(プライベート)は
  インスタンスの起動時間すべてが課金対象になる点に注意。
- **最終確認日**: 2026-12-18

### CoreWeave

- **一言で**: 2017年創業、米ニュージャージー州リビングストン本社のAI特化型クラウド
  (ネオクラウドの代表格)。2025年3月にNasdaq上場(ティッカー: CRWV)。
- **代表プロダクト・サービス**: NVIDIA製GPUを中心とするAIクラウド基盤とその管理ソフトウェア、
  2025年5月に買収を完了したAI開発者向け実験管理プラットフォーム「Weights & Biases」。
- **特徴・強み**: 2026年第3四半期(9月締め)の売上高は36.61億ドルで前年同期比約168%増、
  一方で純損失は7.09億ドル(前年同期は1.1億ドルの損失)と、巨額の設備投資・借入を伴う
  急拡大が続く。9月末の受注残高は約1,325億ドル(6月末は約1,040億ドル)。2026年通期の
  売上見通しは130〜133億ドル、設備投資は370〜390億ドル。顧客・提携先として
  OpenAI・Cohere・Perplexity・Jane Street・Canva・Cognitionなどを公表しており、
  「主要な基盤モデル提供企業10社のうち9社が利用」としている。
- **料金の目安**: GPUインスタンスの時間課金が基本だが、主な顧客はAI企業・大企業との
  長期の大口契約(個別見積もり)。社内業務でLLMを使うだけの企業にとっては、直接の契約先になることは少ない。
- **最終確認日**: 2026-12-18

### Lambda

- **一言で**: 2012年創業、米サンフランシスコ拠点のGPUクラウド企業。「Superintelligence Cloud」を
  掲げ、AIの学習・推論用のGPUクラスターや「AIファクトリー」(大規模AIデータセンター)を提供する。
- **代表プロダクト・サービス**: セルフサービスのGPUインスタンス、16〜2,000超GPUを
  2週間〜1年単位で借りられる「1-Click Clusters」、大規模予約向けの「Superclusters」。
- **特徴・強み**: 2025年11月18日にシリーズEで15億ドル超を調達(TWG Globalが主導。評価額は
  非公表)。2025年11月にはMicrosoftとNVIDIA製GPU数万基規模(GB300 NVL72を含む)の
  数十億ドル規模の契約を結び、NVIDIAとも同社GPU約1万8,000基を4年間・15億ドルで
  借り戻す契約を結んでいる(NVIDIAが最大顧客)。2026年5月には米クオンツ運用会社
  Hudson River Tradingとの複数年のGPU供給契約も報じられた。ハイパースケーラーとは
  価格よりも「GPUを確保できるまでの早さ」で競合している。上場準備が報じられているが、
  2026年12月時点で上場日程の公式発表は確認できていない。
- **料金の目安**(2026年12月時点): オンデマンドのGPUインスタンスはH100が1GPU・1時間あたり
  約3.79〜4.89ドル、B200が約7.69〜7.99ドル(構成により異なる)。1年以上の契約は個別見積もり。
- **最終確認日**: 2026-12-18

## 注意点

- **「オープンモデルなら安い」とは限らない**: 専用(Dedicated)デプロイはGPUを占有した時間で
  課金されるため、利用量が少ないとトークン課金のAPIより割高になる。まずはサーバーレス
  (共有)APIで試し、利用量が安定してから専用デプロイを検討する
- **データの扱いは事業者ごとに契約で確認する**: 入力データの保存・学習利用の有無、
  データを処理するリージョン(地域)、SOC 2などの認証取得状況は各社・各プランで異なる。
  個人情報や機密情報を流す前に、情報システム部門・法務と利用規約・DPA(データ処理契約)を確認する
- **オープンモデルのライセンスと出自を確認する**: 推論基盤側が提供していても、
  モデル自体の商用利用条件は開発元のライセンスに従う。中国発モデルを使う場合は社内ルールとの整合も確認する
- **買収・統合による変化に備える**: Replicate(Cloudflare傘下)のように、この分野は
  買収・再編が多い。APIの仕様・料金・提供モデルが変わりうるため、OpenAI互換API
  (OpenAIのAPIと同じ呼び出し形式)を提供する事業者を選び、乗り換えやすい作りにしておく
- **評価額・収益の数字は同社発表または報道ベース**: ARR・ブッキングなどの指標は
  会社ごとに定義が異なり、売上高(会計上の収益)とは一致しない
- **ネオクラウドの財務リスク**: CoreWeaveのように受注は急増していても巨額の設備投資と
  借入を伴う事業者もある。長期契約を結ぶ際は、相手先の財務状況と代替手段を確認しておく

## 最初の一歩

普段使っているLLM API の月額請求のうち、要約・分類・定型抽出など「最高性能でなくてもよい」
処理を1つ選び、本ページの推論プラットフォームのいずれかの無料枠・少額クレジットで
同じ処理をオープンモデルに投げて、品質と1件あたりコストを比べてみる。

## 関連トピック

- [海外のAI半導体・インフラ企業一覧](ai-chip-infrastructure-companies-overseas.md)
  (Groq・Cerebrasの推論クラウドもこちら)
- [海外の主要基盤モデル企業一覧(フロンティアAI企業)](foundation-model-companies-overseas.md)
- [中国発の基盤モデル企業一覧](china-foundation-model-companies-overseas.md)
- [欧州発の新興基盤モデル企業一覧](emerging-foundation-model-companies-europe-overseas.md)
- [Azure OpenAI Service・Amazon Bedrock経由でのLLM API利用の基本(直接契約との違い)](../part09-api-development/enterprise-cloud-llm-api-basics.md)
- [主要LLM APIの横断比較(OpenAI・Anthropic・Google)](../part09-api-development/llm-api-cross-tool-comparison.md)
- [バッチ処理(Batch API)の基本](../part09-api-development/batch-api-basics.md)
- [Hugging Faceの基本(AIモデル・データセットのハブ)](../part08-specialized-ai-tools/huggingface-basics.md)
- [ローカルLLMの基本(自社PC・サーバーで動かす生成AI)](../part08-specialized-ai-tools/local-llm-basics.md)
- [オープンソースAIモデルのライセンス比較(商用利用時の論点)](../part08-specialized-ai-tools/open-source-model-license-comparison.md)
- [生成AI利用コストの管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)
- [生成AI業界の主要プレイヤーと動向(資金調達・提携・戦略)](../part13-ai-trends/ai-industry-major-players-trends.md)
- [生成AIの電力消費・データセンター投資とエネルギー動向(2026年時点)](../part13-ai-trends/ai-energy-and-datacenter-trends.md)
- [データセンター・AIインフラ運用AI企業一覧(国内)](../part16-japan-ai-companies/datacenter-ai-infrastructure-companies-japan.md)

## 更新履歴

### 2026-12-18: 初版執筆
- **内容**: AI推論・モデル運用基盤(推論プラットフォーム・サーバーレスGPU・GPUクラウド)の
  海外企業7社(Baseten・Together AI・Fireworks AI・Modal・Replicate・CoreWeave・Lambda)を収録。
  モデル開発元API/ハイパースケーラー/推論プラットフォーム/GPUクラウドの使い分け表を付けた
- **出典**: [Announcing our Series G(Baseten公式)](https://www.baseten.co/blog/announcing-our-series-g/)、
  [Startup funding news today: December 4, 2026(Tech Startups)](https://techstartups.com/2026/12/04/startup-funding-news-today-december-4-2026-cognition-baseten-gestala-pangram-panthalassa-more)、
  [AI inference startup Baseten hits $5B valuation(SiliconANGLE)](https://siliconangle.com/2026/01/20/ai-inference-startup-baseten-hits-5b-valuation-300m-round-backed-nvidia/)、
  [Baseten Pricing(Baseten公式)](https://www.baseten.co/pricing/)、
  [Neocloud Together AI raises $800M, leaps to $8.3B valuation(TechCrunch)](https://techcrunch.com/2026/07/01/neocloud-together-ai-raises-800m-leaps-to-8-3b-valuation)、
  [Announcing our Series C(Together AI公式)](https://together.ai/blog/announcing-our-series-c)、
  [Together AI raises $800M to grow its AI-optimized public cloud(SiliconANGLE)](https://siliconangle.com/2026/07/01/together-ai-raises-800m-grow-ai-optimized-public-cloud/)、
  [Together AI会社概要(Sacra)](https://sacra.com/c/together-ai/)、
  [Together AI About(公式)](https://www.together.ai/about)、
  [Together AI Pricing(公式)](https://www.together.ai/pricing)、
  [Fireworks Series D(Fireworks AI公式)](https://fireworks.ai/blog/fireworks-series-d-funding)、
  [Fireworks AI(Contrary Research)](https://research.contrary.com/company/fireworks-ai)、
  [Fireworks Pricing(公式)](https://fireworks.ai/pricing)、
  [AI cloud startup Modal raises $750M at $15.75B valuation(SiliconANGLE)](https://siliconangle.com/2026/10/14/ai-cloud-startup-modal-raises-750m-at-15-75b-valuation/)、
  [Modal Labs(Sacra)](https://sacra.com/c/modal-labs/)、
  [Modal Company(公式)](https://modal.com/company)、
  [Modal Pricing(公式)](https://modal.com/pricing)、
  [Cloudflare to Acquire Replicate(Cloudflare公式プレスリリース)](https://www.cloudflare.com/en-gb/press/press-releases/2025/cloudflare-to-acquire-replicate-to-build-the-most-seamless-ai-cloud-for-developers/)、
  [Why Replicate is joining Cloudflare(Cloudflare公式ブログ)](https://blog.cloudflare.com/why-replicate-joining-cloudflare/)、
  [Replicate Pricing(公式)](https://replicate.com/pricing)、
  [CoreWeave Reports Strong Third Quarter 2026 Results(Business Wire配信)](https://www.financialcontent.com/article/bizwire-2026-11-10-coreweave-reports-strong-third-quarter-2026-results)、
  [CoreWeave Completes Acquisition of Weights & Biases(CoreWeave公式)](https://coreweave.com/news/coreweave-completes-acquisition-of-weights-biases-2)、
  [Lambda Raises Over $1.5B from TWG Global, USIT(Lambda公式)](https://lambda.com/blog/lambda-raises-over-1.5b-from-twg-global-usit-to-build-superintelligence-cloud-infrastructure)、
  [Lambda signs cloud deal with Hudson River Trading(The Next Web)](https://thenextweb.com/news/lambda-hudson-river-trading-cloud-deal-nvidia-chips)、
  [Lambda Pricing(公式)](https://lambda.com/pricing)
