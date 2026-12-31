---
title: "画像生成AIの基本(ChatGPT・Gemini・Midjourney・Adobe Firefly・Stable Diffusionの選び方)"
part: 8
chapter: 第3章 画像・動画・音声の生成AI
tags: [画像生成AI, GPT Image, Nano Banana, Midjourney, Adobe Firefly, Stable Diffusion, プロンプト]
created: 2026-07-06
updated: 2026-12-31
---

# 画像生成AIの基本(ChatGPT・Gemini・Midjourney・Adobe Firefly・Stable Diffusionの選び方)

## これは何か

画像生成AIは、文章の指示や手持ちの写真から新しい画像を作るAIである。資料の挿絵、バナーの案、SNSの投稿画像を、発注や素材探しをせずに数分で用意できる。

困りごとは「どれも同じに見えて、どれを契約すればよいかわからない」こと。絵のきれいさの差は縮まっており、**会社で選ぶときの決め手は、①直しやすさ、②権利の説明のしやすさ、③契約の条件**の3つになった。本ページは2026年12月31日時点の主要5サービスを、この3点で比べる。

## 仕組み・背景

### 作り方は2系統

| 系統 | 特徴 | 代表 |
|---|---|---|
| 会話型 | チャットの流れで「ここだけ直して」と頼める。文字入れも比較的得意 | ChatGPT(Images 2.6)、Gemini(Nano Banana 3) |
| 制作ツール型 | 画風・構図・画質を細かく指定する。独自の設定項目がある | Midjourney、Adobe Firefly、Stable Diffusion |

### 2026年秋からの変化

- **Geminiは12月8日にNano Banana 3へ**: 画像の中の物を1つずつ選んで直せるようになった。透明な背景、最大4枚(AI Pro・Ultraは最大10枚)の同時作成、会社の色やフォントを登録して呼び出す「スタイル」にも対応した
- **ChatGPTは11月4日にImages 2.6へ**: 商品写真に名前を付けて保存し、別のチャットで使い回せる。GIFも作れる
- **AI生成の印が標準になった**: ChatGPTもGeminiも、電子透かし(SynthID)と、作り方の記録(C2PA)を画像に入れる
- **古いモデルの終了が続く**: OpenAIのDALL-Eと初期のGPT Image、GoogleのImagenは提供を終えた。`gpt-image-2` も2027年2月10日に終わる

## 使いどころ・使い分け

### 主要サービスの比較(2026年12月31日時点)

| | ChatGPT | Gemini | Midjourney | Adobe Firefly | Stable Diffusion |
|---|---|---|---|---|---|
| 料金の入口 | 無料でも使える | 無料でも使える | 月10ドル(無料なし) | 無料枠あり。有料は月1,580円(税込)〜 | ソフトは無料。自社の設備が必要 |
| 直しやすさ | ◎ 会話と範囲指定 | ◎ 会話と物の単位での指定 | ○ 範囲を指定して作り直し | ◎ Photoshopなどと連携 | △ 設定の知識が必要 |
| 画風の作り込み | ○ | ○ | ◎ | ○ | ◎ |
| 商用利用の条件 | 契約プランの規約で確認 | 契約プランの規約で確認 | 有料なら可。**年間売上100万ドル超の会社はPro以上** | Adobe自身のモデルは可。補償は対象の法人契約の一部のみ | **年間売上100万ドル以上は有償契約** |
| 作った画像が他人に見えるか | 自分のチャット内 | 自分のチャット内 | **BasicとStandardは原則公開**。非公開にできるのはPro・Mega | 自分の作業場所内 | 自社の環境内 |

### 迷ったときの選び方

| 状況 | 選び方 |
|---|---|
| すでにChatGPTかGeminiの契約がある | まずそれを使う。追加の契約は、足りない点がはっきりしてから |
| 取引先に権利の説明を求められる | Adobe Fireflyの**Adobe自身のモデル**。他社モデルに切り替えると条件が変わる |
| 広告の世界観を作り込みたい | Midjourney。会社の売上が100万ドルを超えるならPro(月60ドル)以上 |
| 未発表の商品を扱う | Midjourneyの下位プランは避ける。法人契約のサービスを使う |
| 社外に出せないデータで大量に作る | Stable Diffusionなどを自社で動かす(技術者が必要) |
| 正確な数値のグラフ・図面 | 画像生成を使わず、表計算やデータ分析の機能で描く |

用途ごとの進め方は[生成AIによる画像・ビジュアル作成の実務活用](../part12-business-practice/ai-image-and-visual-creation-for-business.md)を参照。

## 実務での使い方

### どこから始めるか

| サービス | 画面の場所 | 直し方 |
|---|---|---|
| ChatGPT | チャットに「〜の画像を作って」。またはサイドバーの「Images」 | 「Comment」で場所をクリックして指示する |
| Gemini | gemini.google.com/images。ひな型を選ぶか、文章で指示する | 画像の中の物を選んで指示する |
| Midjourney | midjourney.com の入力欄 | 編集画面で範囲を指定する |
| Adobe Firefly | firefly.adobe.com の「テキストから画像生成」 | 範囲を指定して生成塗りつぶしを使う |

### 指示は6項目で書く

「きれいなバナー」では狙いが伝わらない。次の6つを埋めると、作り直しが減る。

| 項目 | 例 |
|---|---|
| 用途 | 採用サイトの見出し画像 |
| 主役 | オフィスの机に置かれたノートPC |
| 構図・比率 | 16:9。右側3分の1は文字用の余白 |
| 色・雰囲気 | 紺と白。落ち着いた印象 |
| 画風 | 写真風 / 平らなイラスト |
| 入れないもの | 文字、人の顔、実在のロゴ |

### コピペで使える指示文

**見出し画像**

```
採用サイトの見出しに使う画像を作ってください。

主役: 明るいオフィスの机に置かれたノートPCとノート
構図: 横長16:9。右側3分の1は、あとで文字を載せるための余白
色: 紺と白を基調に、木の茶色を少し
画風: 自然光の写真風
入れないもの: 文字、人の顔、実在する会社のロゴ

構図の違う案を3つ出してください。
```

**そろったアイコン**

```
社内資料で使うアイコンを6つ、同じ見た目で作ってください。
題材: 売上、顧客、時間、品質、コスト、リスク
見た目: 線の太さは同じ、角は丸く、色は紺1色、背景は透明
1枚の画像に、3列×2行で等間隔に並べてください。文字は入れないでください。
```

**一部だけ直す**

```
背景の壁の色だけを薄いグレーに変えてください。
机、ノートPC、光の向き、構図は変えないでください。
```

### 費用の目安

**Midjourney(税別)**

| プラン | 月払い | 年払い(1か月あたり) | 高速で作れる時間 | 非公開 |
|---|---|---|---|---|
| Basic | 10ドル | 8ドル | 約3.3時間 | できない |
| Standard | 30ドル | 24ドル | 15時間(低速は無制限) | できない |
| Pro | 60ドル | 48ドル | 30時間(低速は無制限) | できる |
| Mega | 120ドル | 96ドル | 60時間(低速は無制限) | できる |

**自社のシステムから使う場合(API)**

| モデル | 1枚の目安 | 500枚作ると |
|---|---|---|
| Nano Banana 3(1K / 2K / 4K) | 約0.034 / 0.050 / 0.113ドル | 約17 / 25 / 57ドル |
| 同(8K) | 約0.340ドル | 約170ドル |
| GPT-Image-2.6(1024×1024・高画質) | 約0.053ドル | 約27ドル |

Nano Banana 3は、急がない処理をまとめて頼む方式(Batch)なら1Kで1枚約0.017ドルと半額になる。**1枚の単価は小さく、実際の費用は選ぶ人・直す人の時間で決まる。** 作る枚数より、最初の指示をそろえるほうが効く。

### 公開前の確認表

| 確認すること | 見るポイント |
|---|---|
| 形の崩れ | 指、文字、鏡やガラスの映り込み、商品の数 |
| 似すぎていないか | 既存のキャラクター・作品・ロゴ(画像検索にかける) |
| 誤解を招かないか | 実物と違う大きさ・性能・使用前後の差 |
| 契約の条件 | プラン、会社の売上の条件、使ったモデル |
| AI生成の表示 | 掲載先の媒体・取引先のルール |
| 記録 | サービス名・モデル・日付・指示文・元の写真の権利者 |

## 注意点・よくある誤解

- **「有料プランなら会社で使える」とは限らない**: MidjourneyとStable Diffusionは、会社の売上で条件が変わる。個人のカードで契約したBasicプランを仕事で使っていないか確かめる
- **「非公開のつもり」に注意する**: Midjourneyの下位プランで作った画像は、ほかの人から見えることがある。商品名や企画の内容を指示文に書かない
- **AIだけで作った画像は、自社の著作物として守れないことがある**: 簡単な指示だけで作った画像は、他社に真似されても止めにくい。ロゴや看板となる絵は人が手を加える([生成AIの著作権リスクと実務での注意点](../part04-risk-security/copyright-risks-in-generative-ai.md))
- **補償がついていても万能ではない**: Fireflyの補償は対象の法人契約の一部の生成物に限られる。契約書で範囲を確かめる
- **文字は後から載せる**: 短い見出しは正しく描けることが増えたが、価格・日付・注意書きは編集ソフトで入れる。あとの修正も楽になる
- **「透かしが入っているから安心」ではない**: 電子透かしや作り方の記録は、見る人に自動で伝わるものではない。必要な場面では文字で明記する
- **モデル名を社内ルールに固定で書かない**: 数か月で入れ替わる。「使ってよいサービスと契約プラン」で決め、名称は別表で管理する

## 最初の一歩

今週使う資料の画像を1枚選び、上の「6項目」を埋めた指示文を、すでに契約しているChatGPTかGeminiに入れてみる。使えたかどうかと、直しにかかった時間を記録しておくと、追加の契約が要るかを判断できる。

## 関連トピック

- [ChatGPTの画像生成機能](../part03-ai-chat-tools/chatgpt-image-generation-feature.md)
- [生成AIによる画像・ビジュアル作成の実務活用(資料・広告・SNS用画像)](../part12-business-practice/ai-image-and-visual-creation-for-business.md)
- [動画生成AIの基本](video-generation-ai-basics.md)
- [生成AIの著作権リスクと実務での注意点](../part04-risk-security/copyright-risks-in-generative-ai.md)

## 更新履歴

### 2026-12-31: Nano Banana 3・Images 2.6世代に合わせ、「直しやすさ・権利・契約条件」を軸に全面改訂
- **内容**: 現行モデルと料金に差し替え、会社の売上による利用条件(Midjourney・Stable Diffusion)と画像の公開範囲を比較表に追加。指示の6項目、API費用の試算、公開前の確認表を新設。未確認情報の紹介と細かな旧モデルの経緯は削除
- **出典**: [Google「Nano Banana 3」(公式)](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/), [Gemini API 料金(公式)](https://aistudio.google.com/docs/pricing), [Google 提供終了の一覧(公式)](https://aistudio.google.com/docs/deprecations), [OpenAI「Introducing Images 2.6」(公式)](https://openai.com/index/introducing-images-2-6/), [OpenAI 提供終了の一覧(公式)](https://developers.openai.com/api/docs/deprecations), [Adobe Firefly プラン(公式)](https://www.adobe.com/jp/products/firefly/plans.html), [Stability AI License(公式)](https://stability.ai/license), [eesel AI(Midjourneyの料金、2026年11月24日更新)](https://www.eesel.ai/blog/midjourney-pricing), [TechPilot(Midjourney V8.2)](https://techpilot.ai/tools/midjourney-app-master-ai-powered-digital-art/)

### 2026-09-04: ChatGPTのプラン再編・Adobe Firefly新ティア・Ideogram新料金を反映し、「Stable Diffusion 4」情報の未確認である旨を明記
- **内容**: ChatGPTの個人向けプランがFree/Plus($20)の2段階から、Go($8、2026年1月16日に世界展開、既定モデルはGPT-5.6 Luna、広告表示の可能性あり)・Plus($20、GPT-5.6主力モデル、3時間あたり目安40〜50枚・1日目安200枚)・Pro($100/$200、2026年4月9日に$100帯を新設、Plus比5〜20倍の利用上限)の4段階に再編されたことを反映し、料金プラン表・使いどころ表・仕組み節を書き換えた。Adobe Fireflyに新ティア「Pro Plus」(月額$49.99、生成クレジット10,000/月)が2026年8月に追加されたこと、IdeogramのサブスクがFree/Plus $15/Pro $42(年払い)/Team $20(ユーザーあたり)に変わったことも反映。あわせて、前回(2026-08-15)の更新で本文に取り込んでいた「Stable Diffusion 4(SD4)」の情報を再検証した結果、Stability AI公式のニュースページやTechCrunch等の主要テック媒体の報道ではこれを裏付ける一次情報が確認できず(公式に確認できる最新の主要画像モデルは2024年10月のSD 3.5にとどまる)、実在が疑わしいコンテンツファーム記事に基づく記述だった可能性が高いと判断。比較表・料金表・注意点の記載を「SD4は未確認情報」と明記する形に訂正し、注意点セクションに一次情報源での裏取りを促す新項目を追加した。Midjourney(V8.2)・Google Gemini(Nano Banana Pro/2/2 Lite)は2026年9月4日時点で前回更新時からモデル・価格の変更なしを確認
- **出典**: [ChatGPT Pricing Guide: Free, Go, Plus, Pro (August 2026) | felloai](https://felloai.com/chatgpt-pricing-guide-free-go-plus-pro-alternatives-october-2025/)、[ChatGPT Pricing 2026: Free vs Go vs Plus vs Pro | CometAPI](https://www.cometapi.com/chatgpt-pricing-2026-free-vs-go-vs-plus-vs-pro/)、[ChatGPT pricing in 2026: every plan | CloudZero](https://www.cloudzero.com/blog/how-much-does-chatgpt-cost/)、[GPT Image 1.5 vs 2: Which One to Use | Apiframe](https://apiframe.ai/guides/gpt-image-versions-explained)、[GPT-Image-1.5 Model | OpenAI API docs](https://developers.openai.com/api/docs/models/gpt-image-1.5)、[Adobe Firefly Pro Plus 50% promo | Adobe公式](https://www.adobe.com/ca/plans-fragments/modals/individual/modals-content-rich/firefly-pro-plus/50-percent-promo.html)、[Adobe Firefly Pricing 2026: Free + $9.99, $19.99, $49.99/mo | aiproductivity.ai](https://aiproductivity.ai/pricing/adobe-firefly/)、[Ideogram Available Plans | Ideogram公式ドキュメント](https://docs.ideogram.ai/plans-and-pricing/available-plans)、[Ideogram Pricing 2026 | checkthat.ai](https://checkthat.ai/brands/ideogram/pricing)、[Stability AI releases a new audio model (Stable Audio 3.0) | TechCrunch](https://techcrunch.com/2026/05/20/stability-ai-release-a-new-audio-model-that-can-create-six-minute-songs/)、[News & Updates — Stability AI公式](https://stability.ai/news-updates)、[Stable Diffusion 4: Is It Real? No — What Exists Instead | Local AI Master](https://localaimaster.com/blog/stable-diffusion-4)、[Midjourney Changelog 8/20/26 | 公式アップデート](https://updates.midjourney.com/changelog-8-20-26/)、[Nano Banana Pro (Gemini 3 Pro Image) API | Together AI](https://www.together.ai/models/nano-banana-pro)、[Gemini Pricing 2026 | felloai](https://felloai.com/gemini-pricing/)、[Grok Imagine Image 2.0 shipped | omniart.studio](https://omniart.studio/blog/models-insights/grok-imagine-image-2-what-shipped)

### 2026-08-15: Midjourney V8.2・Nano Bananaファミリーの再編・Imagen終了・Adobe Firefly Image Model 5・Stable Diffusion 4を反映して最新化
- **内容**: MidjourneyがV8.1(2026年6月デフォルト化)からV8.2(7月24日デフォルト化、作風の作り込み・パーソナライズ精度を強化)へ切り替わったこと、Googleが「Nano Banana」ブランドを「Nano Banana Pro(Gemini 3 Pro Image、$0.134/1K・2K〜$0.24/4K)」「Nano Banana 2(Gemini 3.1 Flash Image)」「Nano Banana 2 Lite」に整理し、旧世代のImagen系API(Imagen 4/Ultra/Fast)を2026年8月17日にGemini APIから終了する予定であること、Google AI Plus(月額$4.99、6月に$7.99から改定)の新設とGoogle AI Ultraの2段階構成($99.99/$199.99)、Adobe Fireflyの基盤がFirefly Image Model 5(2026年3月GA、ネイティブ約4MP)になり標準解像度生成・Generative Fillがプレミアムクレジット非消費になったこと、Stable Diffusion 4(2026年4月投入、U-Netから拡散トランスフォーマーへ刷新、SD4 Ultraは4096×4096ネイティブ・専用文字描画モジュール搭載)を反映して本文・比較表・料金表・注意点を書き換え。Black Forest LabsのFLUX 3(画像専業から画像・動画・音声のマルチモーダルモデルへ転換)、Ideogram V4の料金、xAI Grok Imagine「Image 2.0」(2026年8月7日投入)の言及も更新
- **出典**: [How to Use Midjourney in 2026: Plans, Prompts, and V8.1 | AI Weekly](https://aiweekly.co/learning-ai/generative-ai/how-to-use-midjourney)、[Midjourney V8.2: Changes and Practical Creator Guide | Quasa](https://quasa.io/media/midjourney-v8-2-what-changed-and-how-creators-should-use-it)、[Midjourney V8.2 Is Here. What's New and Is It Better Than V8.1? | RunThePrompts](https://runtheprompts.com/resources/midjourney-info/midjourney-v8-2-whats-new-and-is-it-better-than-v8-1/)、[Nano Banana Pro: Gemini 3 Pro Image model from Google DeepMind](https://blog.google/innovation-and-ai/products/nano-banana-pro/)、[Nano Banana Pro API Pricing: 1K, 2K & 4K Costs | AI Free API](https://www.aifreeapi.com/en/posts/nano-banana-pro-pricing)、[Google Imagen 4 API shutdown window: August 17, 2026 | Kingy AI](https://kingy.ai/ai-launch-tracker/google-will-shut-down-three-imagen-4-api-models-august-17/)、[Migrate from Imagen to a Gemini Image model ("Nano Banana") | Firebase AI Logic](https://firebase.google.com/docs/ai-logic/imagen-models-migration)、[Google AI Plans: Free vs Plus vs Pro vs Ultra 2026 | Digital Applied](https://www.digitalapplied.com/blog/google-ai-plans-free-plus-pro-ultra-2026)、[The Google AI Ultra plan now starts at $100 a month | Engadget](https://www.engadget.com/2176060/the-google-ai-ultra-plan-now-starts-at-100-a-month/)、[Adobe Firefly 2026 Guide: Features, Pricing, Models & How to Use It | AI Tools DevPro](https://aitoolsdevpro.com/ai-tools/adobe-firefly-guide/)、[Adobe Firefly Pricing 2026 | G2](https://www.g2.com/products/adobe-firefly/pricing)、[Stable Diffusion News 2026: SD4 Launches, the Company Survives, and Flux Rises](https://thebriefscript.com/stable-diffusion-news-2026/)、[Black Forest Labs Releases FLUX 3: A Multimodal Flow Model for Image, Video, Audio and Robot Action Prediction | MarkTechPost](https://www.marktechpost.com/2026/07/26/black-forest-labs-releases-flux-3-a-multimodal-flow-model-for-image-video-audio-and-robot-action-prediction/)、[Black Forest Labs launches FLUX 3 ... but in limited release to start | VentureBeat](https://venturebeat.com/technology/black-forest-labs-launches-flux-3-capable-of-generating-images-and-20-second-video-with-audio-but-in-limited-release-to-start)、[Ideogram V4 Pricing: API Tiers, Subscriptions, Free Access | kie.ai](https://kie.ai/blog/ideogram-v4-pricing)、[Grok Imagine Image 2.0: How xAI's New AI Model Is Different From Others | ETV Bharat](https://www.etvbharat.com/en/technology/xai-grok-imagine-image-2-launch-features-enn26081002584)、[GPT Image 2 Pricing Breakdown: How Much Does It Actually Cost? (2026) | nemovideo](https://www.nemovideo.com/blog/gpt-image-2-pricing-breakdown)

### 2026-07-20: モデル世代交代(GPT Image 2・Midjourney V8.1・Nano Banana 2 Lite)を反映して全面最新化
- **内容**: OpenAIが2026年4月に投入したGPT Image 2(多言語の文字描画精度が大幅向上、旧GPT Image 1は10月にAPI終了予定)、MidjourneyがV7からV8.1へデフォルトを切り替えたこと(2026年6月、生成速度向上・2K対応)、Google Nano Banana 2 / Nano Banana 2 Lite(6月30日提供開始)、Adobe Firefly・Stability AIの料金/ライセンス最新値、Google AI Ultraの価格改定($249.99→$99.99〜$200)を反映して本文・比較表・料金表・注意点を書き換え。Flux(Black Forest Labs)・Ideogram・Grok Imagineなど新興ツールの存在にも参考情報として言及を追加
- **出典**: [V8.1 is now the default model on Midjourney!](https://updates.midjourney.com/v8-1-is-now-the-default-model/)、[Midjourney V8 Release Date](https://medium.com/@inchristiely/midjourney-v8-release-date-is-february-2026-finally-the-moment-bddcb60d8c2b)、[Midjourney Pricing 2026: 4 Plans from $10–$120/month | costbench](https://costbench.com/software/ai-image-generators/midjourney/)、[GPT Image 2: Release Date, Features | AI/ML API Blog](https://aimlapi.com/blog/gpt-image-2-release-date-features-and-everything-you-need-to-know)、[GPT-image-2 officially released | Apiyi.com](https://help.apiyi.com/en/gpt-image-2-official-launch-beginner-complete-guide-en.html)、[GPT Image 2 Pricing in 2026 | WaveSpeed Blog](https://wavespeed.ai/blog/posts/gpt-image-2-pricing-2026/)、[AI Image Generation API Pricing (July 2026) | buildmvpfast](https://www.buildmvpfast.com/api-costs/ai-image)、[Nano Banana 2 Lite and Gemini Omni Flash available | Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/nano-banana-2-lite-and-gemini-omni-flash-available)、[Nano Banana 2 Lite: Google Gemini Image Model, API & Pricing | coursiv](https://coursiv.io/blog/nano-banana-2-lite)、[Google overhauls its AI subscriptions at I/O 2026 | the-decoder](https://the-decoder.com/google-overhauls-its-ai-subscriptions-at-i-o-2026-with-three-tiers-starting-at-10-a-month/)、[The Google AI Ultra plan now starts at $100 a month | Engadget](https://www.engadget.com/2176060/the-google-ai-ultra-plan-now-starts-at-100-a-month/)、[Adobe Firefly API Pricing 2026 | SudoMock](https://sudomock.com/blog/adobe-firefly-api-pricing-2026)、[Adobe Firefly 2026 Guide | AI Tools DevPro](https://aitoolsdevpro.com/ai-tools/adobe-firefly-guide/)、[Community License — Stability AI](https://stability.ai/news/license-update)、[Stability AI License — Stability AI](https://stability.ai/license)、[Best AI Image Models 2026 | Melies](https://melies.co/compare/ai-image-models)

### 2026-07-06: 初版執筆
- **内容**: Midjourney・Stable Diffusion・ChatGPT(GPT Image、旧DALL-E 3)・Google Gemini(Nano Banana系)・Adobe Fireflyを横並びで比較し、拡散モデル/自己回帰型モデルという仕組みの違い、DALL-E 3のAPIサポート終了(2026年5月)とGPT Imageへの移行、業務用途別の選び方、画面の場所まで書いた操作手順、バナー・挿絵・Midjourneyパラメータのプロンプト例、ツール横断の対応表、2026年7月時点の料金プラン比較、画像生成AI特有の注意点(文字描画・アーティファクト・ブランド一貫性・解像度)を整理した
- **出典**: [Midjourney pricing in 2026: Plans, GPU hours, and what it actually costs | eesel AI](https://www.eesel.ai/blog/midjourney-pricing)、[Comparing Midjourney Plans | Midjourney](https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans)、[Midjourney V7の使い方と料金｜月$10から始める設定とプロンプトのコツ](https://aipicks.jp/mag/midjourney-complete-guide-2026)、[Stability AI - Developer Platform Pricing](https://platform.stability.ai/pricing)、[Stable Diffusion in 2026: Features, Pricing, License, and Alternatives | Merlio](https://merlio.app/blog/stable-diffusion-features-pricing-license-and-alternatives)、[ChatGPT Plus for AI Image Generation in 2026: Pricing, Limits, and What You Actually Get | AVB](https://aivideobootcamp.com/blog/chatgpt-plus-image-generation-complete-guide-2026/)、[AI Image Pricing 2026: Google Gemini vs. OpenAI GPT Cost Analysis | IntuitionLabs](https://intuitionlabs.ai/articles/ai-image-generation-pricing-google-openai)、[DALL·E 3 Model | OpenAI API Developer Docs](https://developers.openai.com/api/docs/models/dall-e-3)、[Google Launches Nano Banana 2 Lite for Low-Cost, High-Throughput AI Image Generation | gHacks](https://www.ghacks.net/2026/07/02/google-launches-nano-banana-2-lite-for-low-cost-high-throughput-ai-image-generation/)、[Google Imagen 4 & Nano Banana Pricing 2026 | Rogue Marketing](https://the-rogue-marketing.github.io/google-nano-banana-imagen-4-image-generation-pricing-may-2026/)、[Everything new in our Google AI subscriptions, fresh from I/O 2026 | Google Blog](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/)、[The Google AI Ultra plan now starts at $100 a month | Engadget](https://www.engadget.com/2176060/the-google-ai-ultra-plan-now-starts-at-100-a-month/)、[Adobe Firefly Pricing 2026: Plans from $9.99 to $199.99/mo | costbench](https://costbench.com/software/ai-image-generators/adobe-firefly/)、[Midjourneyプロンプト完全ガイド｜基本の書き方・カテゴリ別実例集](https://genai-ai.co.jp/ai-kanri/blog/cc-midjourney-prompts-guide/)
- **注記**: 各社公式サイトの一部ページには本セッションから直接アクセスできず、検索エンジンのスニペットおよび複数の第三者記事の突き合わせに基づく記述を含む。料金・モデル名・利用上限は変更が非常に頻繁なため目安とし、契約・運用前には必ず公式サイトで最新値を確認すること
