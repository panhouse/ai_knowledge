---
title: "動画生成AIの基本(Google Flow・Runway・Kling・Luma・Adobe Fireflyの選び方)"
part: 8
chapter: 第3章 画像・動画・音声の生成AI
tags: [動画生成AI, Gemini Omni, Google Flow, Runway, Kling AI, Luma, Adobe Firefly, Image-to-Video]
created: 2026-07-06
updated: 2026-12-31
---

# 動画生成AIの基本(Google Flow・Runway・Kling・Luma・Adobe Fireflyの選び方)

## これは何か

動画生成AIは、文章の指示や1枚の写真から、数秒〜30秒ほどの動画を作るAIである。撮影の手配をしなくても、SNS広告の素材や、制作会社に渡す「こんな感じ」の見本を社内で作れる。

困りごとは「種類が多く、入れ替わりも激しくて、どれと契約すればよいかわからない」こと。実際、話題を集めたOpenAIのSoraは、2026年4月にアプリが、9月24日に開発者向けの窓口も終了した。本ページは2026年12月31日時点で使えるサービスを、**費用・権利・続けやすさ**で選べるように整理する。

## 仕組み・背景

### 作り方は3つ

| 作り方 | 渡すもの | 向いている場面 |
|---|---|---|
| 文章から作る(Text-to-Video) | 指示文だけ | 実物がないイメージ映像、企画の見本 |
| 写真から作る(Image-to-Video) | 写真+動きの指示 | 商品・店舗など、見た目を変えたくないもの |
| 動画を直す(Video-to-Video) | 撮影済みの動画+直したい点 | 背景や天気の変更、画風の変換 |

**業務では、写真から作る方法を基本にする。** 文章だけだと、商品の形やロゴが実物と違うものになりやすい。

### この秋に起きた変化

- **Sora(OpenAI)は終了**: 動画用のAPIごと2026年9月24日に停止し、公式に「1対1の代替はない」とされている
- **GoogleはVeoからGemini Omniへ**: 開発者向け(Gemini API)のVeo 3.1は10月22日に終了し、後継は `gemini-omni-1.2-flash`。制作ツールのFlowでも、現在の中心はOmni Flash 1.2になった
- **Kling 4.0が登場**: 10月から全利用者に公開され、1回で最長30秒を作れるようになった
- **1つの契約で各社のモデルを選べる「ハブ型」が主流に**: RunwayやLumaでは、自社以外のモデルも同じ画面から使える

## 使いどころ・使い分け

### 主要サービスの比較(2026年12月31日時点)

| サービス | 提供元 | 料金の入口 | 特徴 | 向いている会社 |
|---|---|---|---|---|
| Google Flow(Gemini Omni) | Google(米) | 無料で1日50クレジット。有料のAI Plus / Pro / Ultraで月200 / 1,000 / 10,000〜25,000クレジットを追加 | 音声つき。720pは1秒3クレジット | まず試したい会社、Google AIの契約がある会社 |
| Runway | Runway(米) | 月15ドル(年払いは月12ドル、625クレジット) | 自社のGen-4.5(1秒12クレジット)に加え、他社の動画・画像モデルも使える | 複数のモデルを比べながら制作する会社 |
| Luma | Luma AI(米) | 月30ドル(年払いは月25ドル、1万クレジット) | 自社のRayに加え、Kling・Seedance・Gemini Omniなども選べる。Plusから商用利用が可能 | 画像・音声も含めて1か所で作りたい会社 |
| Kling AI | 快手(中国) | 月8.80ドル(660クレジット) | 長めの動画、低い価格 | 公開済みの素材でSNS動画を多く作る会社 |
| Adobe Firefly | Adobe(米) | 月1,580円(税込、2,000クレジット。5秒動画で最大20本) | Adobe自身のモデルは商用利用が可能。対象の法人契約では、一部の生成物に補償がつく | 権利の説明を求められる会社・広告代理店 |

クレジットは各社独自の単位で、**数字の大小は比べられない**。比べるときは「5秒の動画が月に何本作れるか」に直す。

### 迷ったときの選び方

| 状況 | 選び方 |
|---|---|
| 初めてで、費用をかけずに感触をつかみたい | Google Flowの無料分 |
| 取引先に「権利は大丈夫か」と聞かれる仕事 | Adobe Firefly。ただし**他社モデルを選ぶと同じ扱いにならない**ので、Adobe自身のモデルを使う |
| どのモデルが合うかわからない | RunwayかLumaを1か月だけ契約し、同じ写真で比べる |
| 未発表の商品や顧客の写真を使う | 契約条件を情報システム・法務が確認するまで使わない。ハブ型では、**選んだモデルの提供元にもデータが渡ることがある** |
| 商品の仕様・効能を正確に伝える動画 | 実写で撮る。生成動画は背景やつなぎの場面にとどめる |

## 実務での使い方

### 費用の考え方

10秒の動画を20本公開したいとする。気に入るまで平均3回作り直すと、生成は60回・合計600秒になる。

| サービス | 計算(720p相当) | 必要な量 | 足りる契約の目安 |
|---|---|---|---|
| Google Flow | 600秒 × 3クレジット | 1,800 | AI Pro(月1,000)では不足。無料分の毎日50と組み合わせるか、Ultra |
| Runway(Gen-4.5) | 600秒 × 12クレジット | 7,200 | Max(月95ドル、9,500クレジット) |
| Gemini APIを直接使う | 600秒 × 約0.07ドル | 約42ドル | 使った分だけ。画面は自分で用意する |

見積もりを左右するのは単価より**作り直しの回数**である。低い画質(Flowなら360pは1秒1クレジット)で構図を決め、最後だけ高い画質にすると費用を抑えられる。

**日本では、Flowのクレジットを追加で買えない**(公式ヘルプ)。足りなくなったら翌月を待つか、上のプランに移ることになるので、締め切りのある仕事では余裕を持って契約する。

### 作る手順(サービス共通)

1. **目的を1文で決める**: 誰に・どこで見せ・何をしてほしいか
2. **写真を1枚選ぶ**: 商品が大きく写り、背景が単純で、自社に権利があるもの
3. **画面で「画像から動画」を選ぶ**: 縦横比(縦長は9:16、横長は16:9)と長さを先に決める
4. **動かすものを1つに絞って指示する**: カメラか被写体のどちらか
5. **低い画質で3案作る** → 1案を選び、直したい点を1つずつ伝える
6. **高い画質で書き出す** → 文字・価格・注意書きは動画編集ソフトで後から載せる
7. **公開前に確認する**(下の確認表)

### コピペで使える指示文(商品写真から作る)

```
添付した商品写真をもとに、8秒の動画を作ってください。

【動き】カメラだけがゆっくり右から左へ動く。商品は動かさない
【背景】明るい木のテーブル。奥はぼかす
【光】朝の自然光。左から当たる
【雰囲気】清潔で落ち着いた印象
【変えてはいけないもの】商品の形、色、ラベルの文字とロゴ
【入れないもの】人物、文字、字幕、他社の商品
【音】小さな環境音だけ。音楽と話し声は入れない
```

直すときは「カメラの速さを半分に。ほかは変えない」のように、変える点と変えない点を両方書く。

### 公開前の確認表

| 確認すること | 見るポイント |
|---|---|
| 商品が実物どおりか | 形・色・ロゴ・個数・サイズ感 |
| 誤解を招かないか | 実際にはできない使い方や効果に見えないか |
| 人物・作品に似ていないか | 実在の人、キャラクター、有名な映像 |
| 音の権利 | 既存の曲や特定の人の声に似ていないか |
| AI生成の表示 | 掲載先のSNS・広告媒体・取引先のルール |
| 記録 | 使ったサービス・モデル・日付・元の写真の権利者 |

## 注意点・よくある誤解

- **「有料プランなら何でも商用利用できる」は誤り**: プランの許可は、写り込んだ人物・音楽・ブランドの権利まで片づけてくれるわけではない([生成AIの著作権リスクと実務での注意点](../part04-risk-security/copyright-risks-in-generative-ai.md))
- **補償の対象は狭い**: Adobe Fireflyでも、補償は対象の法人契約の一部の生成物に限られる。個人プランや他社モデルまで守られると考えない
- **「画面が同じ=提供元も同じ」ではない**: ハブ型では、同じ画面から中国企業のモデルも選べる。社内ルールには「使ってよいサービス」だけでなく「選んでよいモデル」も書く
- **1回で完成品は出ない**: 手や文字の崩れ、不自然な動きは今も起きる。作り直しを前提に時間と費用を見込む
- **サービスは突然なくなる**: Soraは発表から約半年で使えなくなった。完成した動画・元の写真・指示文は、自社の保管場所に残しておく。年払いより月払いから始める
- **似せた人物を作らない**: 実在の人の顔や声に似せる指示は禁止にする。社員の写真を使うときも、用途を示して同意を取る

## 最初の一歩

自社の商品写真を1枚選び、Google Flowの無料分で「カメラだけがゆっくり動く8秒の動画」を360pで3本作る。使える仕上がりが何本あったかを数えると、契約に必要な量を見積もれる。

## 関連トピック

- [画像生成AIの基本](image-generation-ai-basics.md)
- [音声・音楽生成AIの基本](audio-music-generation-ai-basics.md)
- [生成AIの著作権リスクと実務での注意点](../part04-risk-security/copyright-risks-in-generative-ai.md)
- [Google Geminiの基本](../part03-ai-chat-tools/google-gemini-basics.md)
- [生成AIによる画像・ビジュアル作成の実務活用](../part12-business-practice/ai-image-and-visual-creation-for-business.md)

## 更新履歴

### 2026-12-31: Sora終了・Gemini Omni移行・Kling 4.0に合わせて全面改訂
- **内容**: 終了したSoraを選択肢から外し、Veoの終了と後継、各社の現行料金に差し替え。作り直しを含めた費用の試算、写真から作る指示文、公開前の確認表を追加。題名も現行サービスに合わせて変更
- **出典**: [OpenAI 提供終了の一覧(公式)](https://developers.openai.com/api/docs/deprecations), [Google 提供終了の一覧(公式)](https://aistudio.google.com/docs/deprecations), [Gemini API 料金(公式)](https://aistudio.google.com/docs/pricing), [Google Flow ヘルプ(公式)](https://support.google.com/flow/answer/16526234?hl=en), [Runway 料金(公式)](https://runway.com/pricing), [Luma 料金(公式)](https://lumalabs.ai/pricing), [Adobe Firefly プラン(公式)](https://www.adobe.com/jp/products/firefly/plans.html), [Magic Hour(Klingの料金、2026年12月20日確認)](https://magichour.ai/blog/kling-ai-pricing), [TechPilot(Kling 4.0)](https://techpilot.ai/tools/kling-4/)

### 2026-09-05: 主要ツールの最新動向を反映し比較表・使い分け・注意点を更新
- **内容**: Sora API終了(2026年9月24日)が本ページ執筆時点で3週間を切ったことを踏まえ、移行の緊急性を全編で強調。Runway Aleph 2.0とEdit Studio(2026年5月21日公開、実写動画を最大30秒・1080pまで自然言語で書き換え)の詳細、Gen-4.5の実クレジット単価(アプリ内12クレジット/秒、API 1秒0.12ドル)を追記。Kling 3.0が「無印/Omni/Motion Control」の3ライン展開であることと料金レンジ(Standard 10ドル前後〜Ultra 180ドル/月)を更新。Google Veo 3.1の真の4K(3840×2160)・60fps対応、Gemini AI Plus($7.99/月〜)の存在を追記。参考枠にByteDance Seedance 2.5(最大50点の参照素材対応)、xAI Grok Imagine Video 1.5(2026年5月31日投入、X/Grok内蔵の低コスト短尺動画)、Pika 2.5、Adobe Firefly動画モデル(権利関係が明確)を新規追加し、判断軸の表とプロンプト前の注意点に反映した
- **出典**: [What to know about the Sora discontinuation - OpenAI Help Center](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation), [Runway News: Introducing Aleph 2.0 and Edit Studio](https://runway.com/news/introducing-aleph-2-and-edit-studio), [Runway Gen-4.5 Pricing: Plans, Credits & Free Trial Explained (2026) - Magic Hour](https://magichour.ai/blog/runway-gen-45-pricing), [Runway AI pricing in 2026 - eesel AI](https://www.eesel.ai/blog/runway-ai-pricing), [Kling 3.0とは？機能、プロンプトのコツ、ユースケースを解説 - Morphic](https://morphic.com/jp/resources/how-to/kling-3.0-guide), [Kling AI Pricing (2026): Free vs Paid Plans & Real Video Costs - Atlas Cloud](https://www.atlascloud.ai/blog/tips/kling-ai-pricing), [Kling AI pricing (2026) - eesel AI](https://www.eesel.ai/blog/kling-ai-pricing), [Best AI Video Generators 2026: Sora 2 vs Veo 3.1 vs Kling 3.0 vs Runway - Get AI Perks](https://www.getaiperks.com/en/blogs/44-best-ai-video-generators-2026), [Google Vertex AI pricing in 2026 - CloudZero](https://www.cloudzero.com/blog/google-vertex-ai-pricing/), [Google's Gemini Omni turns images, audio, and text into video - TechCrunch](https://techcrunch.com/2026/05/19/googles-gemini-omni-turns-images-audio-and-text-into-video-and-thats-just-the-start/), [ByteDance launches Seedance 2.5 video-generation model - TechNode](https://technode.com/2026/07/31/bytedance-launches-seedance-2-5-video-generation-model/), [ByteDance unveils Seedance 2.5 - TheNextWeb](https://thenextweb.com/news/bytedance-seedance-2-5-ai-video-4k-30-seconds), [Grok Imagine: xAI Image & Video Generation Guide (2026) - Atlas Cloud](https://www.atlascloud.ai/blog/guides/grok-imagine), [Can Grok Generate Videos? Grok Imagine Video 1.5 - PixVerse](https://pixverse.ai/en/blog/grok-imagine-video-generation-capabilities-2026), [Pika AI Review 2026 - WeShop AI](https://www.weshop.ai/blog/pika-ai-review-2026-still-the-king-of-creative-ai-video-generation/), [Adobe Firefly Video Pricing 2026 - ToolColumn](https://www.toolcolumn.com/learn/adobe-firefly-video-pricing)

### 2026-07-27: 主要ツールの最新動向を反映し比較表・使い分けを更新
- **内容**: Runwayが2026年7月23日に発表した「Media Router」(自社・他社モデルを自動選択するAPI)とAleph 2.0への改称、Kling AIの料金体系の詳細(Premier・Ultraの追加、Ultraの値上げ)、Luma Ray3.14の性能改善(生成速度4倍・コスト約1/3)とRay3 Modify、GoogleがGeminiアプリ等の標準モデルをVeoから対話編集対応の「Gemini Omni Flash」へ切り替えた一方でAPI・Vertex AIはVeo 3.1を継続提供している点、ByteDance Seedance 2.5(継ぎ目なし30秒生成、2026年7月一般公開)の台頭、Sora終了に伴うDisneyとの10億ドル規模の提携解消を追記。判断軸の表に「複数モデルを使い分けたい」「API連携で本番導入したい」の行を追加し、注意点に「モデル名・提供形態の変更が頻繁」の項目を新設した
- **出典**: [Runway launches AI model router as generative media gets crowded - TechCrunch](https://techcrunch.com/2026/07/23/runway-bets-on-ai-model-routing-as-generative-media-gets-crowded/), [Introducing Runway Media Router - Runway](https://runway.com/news/company-news/introducing-runway-media-router), [Runway AI pricing in 2026 - eesel AI](https://www.eesel.ai/blog/runway-ai-pricing), [Kling AI pricing (2026) - eesel AI](https://www.eesel.ai/blog/kling-ai-pricing), [Kling Video 3.0 Features & Director Mode Guide](https://kling.ai/blog/kling-video-3-0-ai-director-features-guide), [Luma AI upgrades Ray3 model with faster, cheaper 1080p generative video - CSI Magazine](https://www.csimagazine.com/csi/Luma%20AI-upgrades-Ray3-model.php), [Plans & Pricing - Luma](https://lumalabs.ai/pricing), [Introducing Gemini Omni - Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni/), [Google launches Gemini Omni Flash - TheNextWeb](https://thenextweb.com/news/google-gemini-omni-flash-video-model-io-2026), [ByteDance Seedance 2.5: Native 30-Second AI Video, No Stitching Required - Tech Times](https://www.techtimes.com/articles/318975/20260624/bytedance-seedance-25-native-30-second-ai-video-no-stitching-required.htm), [Why OpenAI and Disney Ended Their Deal - Variety](https://variety.com/2026/digital/news/why-openai-disney-ended-sora-deal-bob-iger-1236698901/)

### 2026-07-06: 初版執筆
- **内容**: Sora・Runway・Luma Dream Machine・Kling AI(参考としてGoogle Veo 3.1)の最新モデル・料金・得意分野を比較する初版を執筆。Soraのアプリ提供終了(2026年4月26日)・API提供終了予定(2026年9月24日)という重要な最新動向、Sora 2のCameo機能を巡る肖像権トラブルと規約変更の経緯、業務での使い分け基準、コピペ用プロンプト例、著作権・肖像権・データ取り扱いの注意点をまとめた
- **出典**: [What to know about the Sora discontinuation - OpenAI Help Center](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation), [Sora 2 pricing: A complete guide to OpenAI's video model costs in 2026 - eesel AI](https://www.eesel.ai/blog/sora-2-pricing), [Sora 2 Bans Celebrity Deepfakes—but People Found a Loophole - Newsweek](https://www.newsweek.com/sora-2-openai-bans-celebrity-deepfakes-but-people-found-loophole-10912528), [Runway AI Pricing - Runway](https://runwayml.com/pricing), [API Pricing & Costs - Runway API docs](https://docs.dev.runwayml.com/guides/pricing/), [Dream Machine Plans: Pricing and Credits - Luma Labs](https://lumalabs.ai/learning-hub/dream-machine-support-pricing-information), [Plans & Pricing - Luma](https://lumalabs.ai/pricing), [Kling AI Membership Plans](https://kling.ai/app/membership/membership-plan), [Kling AI pricing (2026) - eesel AI](https://www.eesel.ai/blog/kling-ai-pricing), [Build with Veo 3.1 Lite - Google Blog](https://blog.google/innovation-and-ai/technology/ai/veo-3-1-lite/)
