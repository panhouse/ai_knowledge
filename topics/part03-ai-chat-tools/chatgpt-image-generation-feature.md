---
title: "ChatGPTの画像生成機能"
part: 3
chapter: 第4章 生成・分析の主要機能
tags: [ChatGPT, 画像生成, ChatGPT Images, GPT Image, GIF, 参照写真, プレゼン資料]
created: 2026-07-06
updated: 2026-12-29
---

# ChatGPTの画像生成機能

## これは何か

「資料の表紙に使う絵がない」「SNS用のバナー案を今日中に見たい」。こうした場面で、チャットに文章で頼むだけで画像を作り、会話しながら直していける機能である。2026年12月時点のモデルは**ChatGPT Images 2.6**(2026年11月4日公開)で、無料を含む全プランで使える。

得意なのは、案を素早く形にして検討を進めること。ロゴや印刷物など、そのまま世に出す完成品は、デザイナーの仕上げや権利の確認を前提に使う。

## 仕組み・背景

以前は、ChatGPTが指示文を別の画像専用モデル(DALL-E 3)に渡していた。2025年3月以降はChatGPT側に画像生成が組み込まれ、会話の流れを踏まえて直前の画像を修正できるようになった。DALL-Eは提供を終えており、社内マニュアルに「DALL-Eを選ぶ」とあれば書き換えが必要である。

Images 2.6で変わった点は次のとおり。

- **GIFを作れる**: 繰り返し再生する短い動画風の画像を作り、再生速度も調整できる
- **参照写真を保存できる**: 商品やマスコットの写真に名前を付けて保存し、別のチャットでも呼び出せる
- **編集しても細部が崩れにくい**: 直していない部分を保つ精度が上がった
- **速くなった**: OpenAIは、前の版より約50%速いと説明している

作った画像には、AIで作られたことを示す情報が2種類入る。**C2PA**(来歴を記録する業界標準のデータ)と、**SynthID**(目に見えない電子透かし)である。OpenAIは、対応ファイルを調べられる確認ツールも公開している。

## 使いどころ・使い分け

| 状況 | 向いている方法 |
|---|---|
| 社内資料の挿絵、記事のアイキャッチ、SNS投稿の案 | ChatGPTの画像生成 |
| 同じ商品・キャラクターで何種類も作りたい | 参照写真を保存して使い回す |
| 投稿に少し動きを付けたい | GIFを作る |
| 正確な数値のグラフ | 画像生成ではなく、[データ分析機能](ai-chat-tools-data-analysis-comparison.md)で描く |
| 文字が多いチラシ、細かい配置の指定 | 背景や絵だけを作り、文字はPowerPointやCanvaで載せる |
| ロゴや商標にする最終版 | 案出しまでに使い、仕上げと商標調査は専門家に頼む |
| 実在の人物の顔を使った加工 | 本人の同意がなければ行わない |

他社ツールとの違いは[画像生成機能の比較](ai-chat-tools-image-generation-comparison.md)を参照。

## 実務での使い方

### 作り方(2026年12月時点)

1. チャットに「〜の画像を作って」と書く。サイドバーの**「Images」**から始めてもよい(見当たらなければ「Explore」の中を探す)
2. ポスターや商品写真など決まった形にしたいときは、「Images」→**「Templates」**でひな型を選び、質問に答える
3. 手描きの構図を使いたいときは、スマートフォンのアプリで「@」→**「Sketch」**を選んで描き、文章の指示を添える

生成には数分かかることがある。待つ間もチャットは続けられる。

### 直し方

| やりたいこと | 操作 |
|---|---|
| 特定の場所だけ直す(Web) | **「Comment」**を選び、直したい場所をクリックして指示を書き、「Send」 |
| 特定の場所だけ直す(アプリ) | 画像を開いて「Edit」を選び、場所を指定する |
| 不要な物を消す(アプリ) | 「Remove」を選び、消したい部分をなぞる(指示文は不要) |
| 縦横比を変える | 「Resize」 |
| 背景を透明にする | 「背景を透明にして」と頼む |
| 全体の雰囲気を変える | 続けてチャットで指示する |

場所を指定しても、その外側まで変わることがある。修正後は全体を見直す。

### 同じ商品・キャラクターを使い回す

1. 写真を添付し、「これを『新商品A』という名前の参照写真として保存して」と頼む。「Add reference」が表示されたら、それを選んでもよい
2. 次からは「@」に続けて名前の最初の数文字を入れ、候補から選ぶ

メモリがオンでないと使えず、[一時的なチャット](chatgpt-memory-feature.md)では保存できない。

### GIFを作る

動きを言葉で伝えるか、静止画を添付して動かしてもらう。手持ちのGIFを読み込んで編集することはできない。

### コピペで使えるプロンプト例

資料の表紙:

```
社内提案書の表紙に使う画像を作ってください。
・テーマ: クラウド型の勤怠管理サービスの導入
・要素: ノートPCと、チェックが付いたカレンダー
・雰囲気: 明るく落ち着いたフラットデザイン、青と白が基調
・比率: 16:9。右側3分の1は、文字を載せるための余白にする
・画像の中に文字は入れない
```

バナーの比較案:

```
保湿クリームのInstagram広告の案を3つ作ってください。
・比率: 1:1
・画像内の文字: 「乾燥する季節に、うるおいを」(この1文だけ。他の文字は入れない)
・3案は、背景の色と商品の置き方を変える
・実在のブランド名やロゴは入れない
```

一部だけ直す:

```
背景の色だけを薄いグレーに変えてください。
人物・商品・文字の位置と形は変えないでください。
```

GIF:

```
この商品写真を使って、ゆっくり左右に少しだけ揺れるGIFを作ってください。
商品の形・色・ラベルの文字は変えないでください。
```

### プランによる違い(2026年12月時点)

| 項目 | 内容 |
|---|---|
| 使えるプラン | 無料を含む全プラン(提供対象の国・地域) |
| 枚数の上限 | プランごとに異なる。具体的な枚数は公式には示されていない |
| 残りの確認 | **「設定」→「Usage(利用状況)」**で、残りと再開の時期を見る |
| Images with thinking(構図などを考えてから描く) | Plus・Pro・Business |
| Codexと利用枠を共有する契約 | 画像生成もその共通の枠を消費する |

### APIで使う場合の料金(2026年12月時点)

自社システムや自動化ツールから使う場合は、ChatGPTの月額とは別に課金される。モデルは、速さ重視の`GPT-Image-2.6 Flare`と、細部や編集の一貫性を重視する`GPT-Image-2.6 Sunburst`の2つで、単価は同じ。

| 種類(100万トークンあたり) | 通常 | Batch(まとめて後で処理) |
|---|---|---|
| 文章の入力 | $5 | $2.50 |
| 画像の入力 | $8 | $4 |
| 画像の出力 | $30 | $15 |

公式の計算例では、1024×1024・画質「high」の1枚の出力が約$0.053になる。単価が2.5と同じでも、画質によって使うトークンの量は違う。移行するときは1枚あたりの費用を測り直す。

## 注意点・よくある誤解

- **文字と数字は必ず目で確かめる**: 改善はしているが、OpenAIも文字の描画、同じキャラクターの一貫性、細かい配置は苦手な場合があると説明している
- **「AIが作ったから権利の問題はない」は誤り**: 既存の作品やロゴに似た画像を使えば、著作権や商標権の問題になりうる。公開前に[著作権リスクの確認](../part04-risk-security/copyright-risks-in-generative-ai.md)を行う
- **実在の人物の画像は特に慎重に扱う**: 技術的に作れることと、使ってよいことは別である。社員や顧客の写真は、使い道を伝えて同意を得る
- **来歴の情報に頼りすぎない**: 画面の撮影や形式の変換で、C2PAの情報が失われることがある。AIで作ったことを社内で追えるよう、自分たちでも記録を残す
- **チャットを消すと画像も一覧から消える**: 残したい画像は、先にダウンロードする。逆に、ライブラリやSpaceに保存した分はチャットを消しても残る

## 最初の一歩

次に作る資料の表紙を1枚、上の「資料の表紙」の例を書き換えて作る。続けて「Comment」で1か所だけ直してみる。

## 関連トピック

- [画像生成機能の比較](ai-chat-tools-image-generation-comparison.md)
- [ChatGPTのプラン比較](chatgpt-plan-comparison.md)
- [生成AIの著作権リスクと実務での注意点](../part04-risk-security/copyright-risks-in-generative-ai.md)
- [画像・ビジュアル作成の実務活用](../part12-business-practice/ai-image-and-visual-creation-for-business.md)
- [生成AIによるプレゼン資料・ドキュメント作成の実務活用](../part12-business-practice/ai-presentation-and-document-creation.md)
- [OpenAI APIの基本](../part09-api-development/openai-api-basics.md)

## 更新履歴

### 2026-12-29: Images 2.6(GIF・参照写真の保存)に合わせて書き直し
- **内容**: 2026年11月4日公開のImages 2.6の変更点、公式ヘルプに沿った編集操作(Comment・Edit・Remove・Resize)、参照写真の保存と呼び出し、残り回数の確認場所、API料金(Batchを含む)を反映。来歴情報にSynthIDを追加。根拠が非公式だったプラン別の枚数の目安は削除
- **出典**: [Images in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/11084440-images-in-chatgpt)、[Introducing Images 2.6 | OpenAI](https://openai.com/index/introducing-images-2-6/)、[ChatGPT Images 2.6 System Card | OpenAI](https://deploymentsafety.openai.com/chatgpt-images-2-6)、[API Pricing | OpenAI](https://developers.openai.com/api/docs/pricing)、[Image generation guide | OpenAI](https://developers.openai.com/api/docs/guides/image-generation)

### 2026-09-13: GPT Image 2.5(ChatGPT Images 2.5)へのモデル更新を反映

- **内容**: 2026年9月8日公開の最新モデル「GPT Image 2.5」(ChatGPT Images 2.5)の情報に本文を全面更新。生成速度(Images 2.0比最大50%高速化)、被写体保持・局所編集精度の向上、解像度(最長辺3840px、両辺16の倍数)・アスペクト比(1:3〜3:1)・参照画像最大10枚の仕様、新機能のSketch(手描き参考画像、モバイル中心)・テンプレート・画像へのコメント・プロンプト共有を追記。無料プランを含む全プランへの展開を反映してプラン別上限表を見直し、API課金をトークン単価(`gpt-image-2.5-flare`/`gpt-image-2.5-sunburst`)ベースに更新し、API料金の解説が情報源で食い違う点を注意点に追加
- **出典**: [OpenAI: Introducing ChatGPT Images 2.5](https://openai.com/index/introducing-chatgpt-images-2-5/)、[TechRadar: ChatGPT Images 2.5 is out — I've been testing it for 24 hours](https://www.techradar.com/ai-platforms-assistants/chatgpt/chatgpt-images-2-5-is-out-ive-been-testing-it-for-24-hours-and-these-are-the-3-new-features-youll-actually-use)、[AndroidHeadlines: ChatGPT Images 2.5 Arrives with Sketch Support, Guided Templates, and Faster Speeds](https://www.androidheadlines.com/2026/09/openai-launches-chatgpt-images-2-5-sketch-editing-tools.html)、[eesel AI: ChatGPT Images 2.5: features, API models, and pricing](https://www.eesel.ai/blog/chatgpt-images-2-5)、[datastudios.org: OpenAI Launches ChatGPT Images 2.5](https://www.datastudios.org/post/openai-chatgpt-images-2-5-flare-sunburst-api-pricing)、[morphic.com: GPT Image 2.5 (ChatGPT Images 2.5): Specs and Access](https://morphic.com/resources/models/gpt-image-2-5)

### 2026-07-27: モデル世代・DALL-E完全終了・プラン別上限を最新化

- **内容**: 画像生成モデルの系譜を更新(2025年12月のGPT Image 1.5、2026年4月21日のGPT Image 2/ChatGPT Images 2.0、2026年5月12日のDALL-E 3完全提供終了)。解像度・アスペクト比の対応範囲(最大2K、3:1〜1:3)とThinkingモードの詳細を追記。プラン別の利用可否・上限表を見直し、Free/Goでの画像生成の可否について情報源間で記述が割れている点を明記。API(`gpt-image-2`)経由で使う場合のトークン課金の目安を新設。DALL-E系列がもう選べない旨を注意点に追加
- **出典**: [OpenAI: Introducing ChatGPT Images 2.0](https://openai.com/index/introducing-chatgpt-images-2-0/)、[Axios: Images in ChatGPT are getting a major update](https://www.axios.com/2026/04/21/chatgpt-images-major-update)、[TechCrunch: ChatGPT's new Images 2.0 model is surprisingly good at generating text](https://techcrunch.com/2026/04/21/chatgpts-new-images-2-0-model-is-surprisingly-good-at-generating-text/)、[Fello AI: OpenAI Launched GPT-Image-1.5](https://felloai.com/the-gpt-image-1-5-update-that-changes-everything/)、[Genra.ai: DALL-E Is Dead: OpenAI Retires Its Image Models on May 12](https://genra.ai/blog/dall-e-retired-may-2026-what-replaces-it)、[neurohive: ChatGPT Images 2.0 launches with reasoning, 2K resolution, and multilingual text](https://neurohive.io/en/news/chatgpt-images-2-0-openai-launches-image-generation-model-with-reasoning-2k-resolution-and-multilingual-text/)、[promptlibrary.space: AI Image API Pricing in 2026](https://www.promptlibrary.space/blog/ai-image-api-pricing-in-2026-cost-per-image-for-gpt-image-2-grok-imagine-nano-ba)、社内既存ページ[ChatGPTのプラン比較](chatgpt-plan-comparison.md)(2026-07-19時点でPlus以上限定と記載されており、Free/Goの扱いに関する情報源間の差異のクロスチェックに使用)

### 2026-07-06: 初版執筆
- **内容**: ChatGPTの画像生成機能(DALL-E 3からGPT Image 1・GPT Image 2/ChatGPT Images 2.0へのネイティブマルチモーダル化の経緯)、会話形式での反復編集、C2PAによる出所証明、プラン別の利用可否・上限、業務シーン別のコピペ用プロンプト例、Gemini/Copilot/Midjourneyとのツール横断比較、著作権・肖像権上の注意点を整理
- **出典**: [OpenAI: Introducing ChatGPT Images 2.0](https://openai.com/index/introducing-chatgpt-images-2-0/)、[TechCrunch: ChatGPT's new Images 2.0 model is surprisingly good at generating text](https://techcrunch.com/2026/04/21/chatgpts-new-images-2-0-model-is-surprisingly-good-at-generating-text/)、[OpenAI Help Center: C2PA in ChatGPT images](https://help.openai.com/ja-jp/articles/8912793-c2pa-in-chatgpt-images)、[OpenAI Developer Community: Image and Text Message Limits on ChatGPT Free account](https://community.openai.com/t/image-and-text-message-limits-on-chatgpt-free-account/950207)、[Microsoft: AI Art Improvements with DALL-E 3 | Microsoft Copilot](https://www.microsoft.com/en-us/microsoft-copilot/for-individuals/do-more-with-ai/ai-art-and-creativity/image-creator-improvements-dall-e-3)、[xda-developers: I compared ChatGPT Images 2.0 and Gemini Nano Banana, and one easily wins](https://www.xda-developers.com/compared-chatgpt-images-2-0-and-gemini-nano-banana/)、社内既存ページ[ChatGPTのプラン比較](chatgpt-plan-comparison.md)・[Google Geminiの基本](google-gemini-basics.md)(料金・プラン情報のクロスチェック)
