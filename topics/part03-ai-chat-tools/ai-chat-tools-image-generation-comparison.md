---
title: 主要AIチャットツールの画像生成機能比較(ChatGPT・Gemini・Claude・Copilot)
part: 3
chapter: 第4章 生成・分析の主要機能
tags: [画像生成, ChatGPT, Gemini, Claude, Copilot, Nano Banana, GPT Image, MAI-Image, Claude Design, C2PA, SynthID, ツール比較]
created: 2026-07-07
updated: 2026-12-14
---

# 主要AIチャットツールの画像生成機能比較(ChatGPT・Gemini・Claude・Copilot)

## これは何か

「バナー広告のたたき台が欲しい」「資料の挿絵をすぐ用意したい」とき、いつも使っているチャットAIに頼めるのか、どれが得意なのかが分からないと、結局どれも試さないまま終わりがちになる。ChatGPT・Gemini・Microsoft Copilotは、チャット画面で文章を書いて頼むだけで写真風やイラストの画像を作れる機能を内蔵している。ただし、モデル名・画面の入口・1回に作れる枚数・解像度・補償の扱いはツールごとに違う。Claudeは2026年12月時点でも写真・イラストを生成する機能を持たない。そのかわり、HTML/SVG(コードで描く図)による図表・ダイアグラムの「ビジュアル」と、スライド・1枚もの・プロトタイプを作る「Claude Design」をチャット内で使える。本ページでは4ツールの画像・ビジュアル生成機能を横並びで比べ、「どの場面でどれを使うか」を判断できるようにする。

## 仕組み・背景

内蔵の画像生成機能は、どれも「チャットの会話の一部として画像を作る」設計になっている。文章で指示を出し、気に入らなければ同じスレッドで「もう少し明るく」「文字を大きく」と会話を続けて直していける。ここが、パラメータ調整が中心の画像生成専業ツール(後述のMidjourneyなど)との大きな違いになる。2026年後半には、さらに「画像の一部を選んで直す」「画面上の編集ツールで消す・サイズを変える」といった、会話だけに頼らない編集機能が各社に揃ってきた。

- **ChatGPT**: 2025年3月の「GPT Image 1」から、画像生成はChatGPT本体のモデルに統合された(ネイティブなマルチモーダル生成)。その後GPT Image 1.5(2025年12月)、Images 2.0(2026年4月)、Images 2.5(2026年9月8日)と更新が続いた。**2026年12月時点の最新は2026年11月4日公開の「ChatGPT Images 2.6」**で、OpenAIによると生成速度が従来比50%向上し、ループするGIFアニメも作れるようになった。全プランで利用でき、API向けにはGPT-Image-2.6 Flare(高速な試行向け)とGPT-Image-2.6 Sunburst(精密な仕上げ向け)の2モデルが提供されている。生成前に構図や文字を検討してから描く「Images with thinking」はPlus・Pro・Business限定。詳細は[ChatGPTの画像生成機能](chatgpt-image-generation-feature.md)を参照
- **Gemini**: 画像生成モデルは「Nano Banana」シリーズという名前で展開されている。**2026年12月8日、Googleは最新モデル「Nano Banana 3」を発表**し、Geminiアプリの画像作成画面も一新した。Nano Banana 3では、画像内の特定の物体だけを選んで編集できるほか、背景・物体・文字をレイヤーに分けて1層ずつ直せる。色をカラーコード(HEX)で、文字をフォント名で指定することもでき、透過背景の画像も直接作れる。出力はネイティブで1K・2K、製品によっては4K・8Kへのアップスケール(拡大処理)も選べる。Geminiアプリでは18歳以上の全ユーザーが利用でき、利用上限はプランによって異なる。18歳未満は旧世代のNano Bananaモデルを使う
- **Microsoft Copilot**: 個人向けCopilotの画像生成には、Microsoft自社開発の「MAI-Image-2」(2026年3月19日発表)がCopilotとBing Image Creatorに順次展開されている。Microsoftは写実性と、看板・インフォグラフィック・スライド内の読みやすい文字描写を強みとしている。法人テナントでは、Copilot Chatで画像生成を許可するかどうかを管理者が管理センターの「Copilot controls」で設定できる
- **Claude**: Anthropicの公式ヘルプは、Claudeは画像生成ツールのように写真やイラストは作らないと明記している。そのかわり、会話の中でHTML/SVGを使って図表・グラフ・インタラクティブな図を作る「ビジュアル」機能をベータで提供している(Web版・デスクトップ版の全ユーザーが対象、設定不要)。さらに2026年4月に研究プレビューとして始まった「Claude Design」は、その後通常のチャットに統合された。2026年12月時点では**Free・Pro・Max・Ultra・Team・Enterpriseの全プランで、チャットの中から使える**(Enterpriseは2026年10月15日から既定で有効)。単独サイトのclaude.ai/designは2026年12月14日に閉鎖され、既存プロジェクトはClaude本体へ移行する。Claude Designでできるのはデザイン案・インタラクティブなプロトタイプ・1枚もの・スライドなどの「構成された成果物」で、写真的な画像の生成ではない

## 使いどころ・使い分け

| 状況 | 向いている選択 | 理由 |
|---|---|---|
| 社内プレゼンの挿絵、SNS広告の下書きをすぐ欲しい | ChatGPT・Gemini・Copilotのどれでも十分 | 数十秒〜数分で複数パターンを試せる。普段使っているツールで頼むのが一番早い |
| 生成した画像の「この物体だけ」「この文字だけ」を直したい | Gemini(Nano Banana 3)またはChatGPT(Images 2.6) | Geminiは物体の選択編集・レイヤー分解、ChatGPTは画像上へのコメントや範囲選択による部分編集ができる |
| 商品写真の切り抜き、アイコン・ステッカー用の透過PNGが欲しい | Gemini(Nano Banana 3) | 透過背景を直接生成でき、透過PNGとしてダウンロードできる |
| 動きのあるSNS投稿・リアクション画像が欲しい | ChatGPT(Images 2.6のGIF生成)、またはGemini(GIFはGoogle AIプラン契約者のみ) | 静止画を元に、ループするGIFを会話で作って調整できる |
| Microsoft 365の業務の流れの中で画像も用意したい | Copilot | Copilotアプリや、Word・PowerPointなどOfficeアプリの延長で使える。法人テナントでは管理者が画像生成の可否を制御できる |
| 図解・グラフ・ダイアグラムを正確な文字付きで作りたい | Claude(ビジュアル機能、SVG/HTML) | 写真ではないが、文字が崩れず、データに忠実な図をコードとして作れる。文字の正確さが最優先ならこちらが有利なこともある |
| 企画書・スライド・UI案を自社のトンマナで形にしたい | Claude(Claude Design) | 1枚もの・プロトタイプ・スライドを対話で作り、PDF・PPTX・Googleスライド・HTMLで書き出せる |
| ブランドの世界観を作り込んだキービジュアルが欲しい | Midjourneyなど専業の画像生成AI | 画作りの完成度・スタイルの幅を最優先するなら、専業ツールが上回ることが多い |
| ロゴ・商標として登録・商用展開する最終アセットが欲しい | どのツールでもAI生成だけで完結させない | デザイナーの仕上げと商標調査を挟む(後述) |

判断の目安は「たたき台を素早く形にしたいか」「そのまま出す完成品が必要か」の2点。前者はChatGPT/Gemini/Copilotのどれでも十分こなせ、後者は専用ツールや人の仕上げを挟む方が安全。「文字の正確さ・図の論理的な一貫性」が最優先ならClaudeのビジュアル機能、「資料・プロトタイプの体裁」まで欲しいならClaude Designも候補になる。

## 実務での使い方

### 呼び出し方と画面の場所(2026年12月時点)

ボタン名は各社公式ヘルプ(英語版)の表記に基づく。日本語UIでは訳語が異なる場合がある。

| ツール | 呼び出し方 | 画面の場所・編集ツール |
|---|---|---|
| ChatGPT | チャット入力欄に「〜の画像を作って」と書くだけでよい。テンプレートから始める場合はサイドバーの「Images」→「Templates」を選ぶ(Imagesが見当たらなければ「Explore」の中を探す)。アスペクト比はメニューから選ぶか、プロンプトで指定する | Web版: 画像ツールバーの「Comment」で直したい箇所をクリックして指示を書き、「Add comment」→「Send」。「Resize」で縦横比を変更。モバイル版: 「Edit」で範囲を選んで修正、「Remove」でブラシでなぞった部分を消去、入力欄で「@」→「Sketch」で手描きの構図を渡す。メモリ機能をオンにすると参照写真を保存し、「@名前」で呼び出せる |
| Gemini | gemini.google.com 左上の「Open Sidebar(サイドバーを開く)」→「Images(画像)」を選び、テンプレートを選ぶかプロンプトを入力する。チャットで直接「〜の画像を作って」と頼んでもよい。参考画像から作ったカスタムスタイルは「@スタイル名」で適用できる | 編集はサイドバーの「Library(ライブラリ)」→対象の画像→画像下の「Chat」から指示する(手持ちの画像をアップロードして編集することもできる)。編集ツールには説明(Describe)・スタイル変更(Restyle)・選択(Select)・サイズ変更(Resize)・消去(Erase)があり、元に戻す/やり直しもいつでもできる |
| Copilot | チャット入力欄に作りたい画像の内容を書いて送る(生成には数分かかることがある)。手持ちの画像を直す場合は「+」→「Add images or files」で添付してから指示する | 個人向けはCopilotアプリ(Web・デスクトップ・モバイル)。法人向けは copilot.cloud.microsoft またはMicrosoft Copilotアプリ。法人テナントでは画像生成が管理者設定で無効化されている場合がある |
| Claude(ビジュアル) | 「この数値を棒グラフにして」「この手順をフローチャートで図にして」のように頼むと、会話の中にHTML/SVGの図が表示される。設定は不要 | claude.aiのWeb版・デスクトップ版で表示される(iOS/Androidアプリでは表示されない)。2026年12月時点ではベータ |
| Claude Design | チャットで「〜のデザインを作って」と頼むか、入力欄の「Output」→「Design」を選ぶ。Artifactsタブ(新しい画面では「Library」→「New」)でDesignテンプレートを選んでもよい。Claude Codeからは`/design`で呼び出せる | 書き出しは「Export」ボタンから.zip・PDF・PPTX・Googleスライド・単体HTMLを選ぶ。モバイルアプリでも依頼・閲覧はできるが共有設定は変更できない |

### プラン別の枚数・解像度・補償(2026年12月時点)

| ツール | 無料プラン | 有料プラン | 解像度の目安 | 商用利用・補償 |
|---|---|---|---|---|
| ChatGPT | 利用可。上限はプランごとに決まっているが、OpenAIは具体的な枚数を公表していない。上限に達すると「次に試せる時刻」が画面に表示される | 上位プランほど上限が高い(具体数は非公表)。「Images with thinking」はPlus・Pro・Business限定。Enterprise・Eduはワークスペースの権限設定しだい | ChatGPT画面上の解像度はOpenAIの公式発表では明示されていない | 補償は法人向け契約の条件で確認する(個人向けプランは対象外になりやすい) |
| Gemini | 18歳以上なら利用可。1回のプロンプトで最大4枚。表示・ダウンロードとも1K | 1回あたりの枚数: Google AI Pro・Ultraは最大10枚。ダウンロード解像度: AI Plusは2K、Pro・Ultraは表示・ダウンロードとも2K。Geminiアプリ全体の利用上限は、無料の「標準」に対してPlusが2倍、Proが4倍、UltraはProの5倍または20倍(画像などメディア生成は上限を多く消費する)。GIF作成はGoogle AIプラン契約者のみ | Nano Banana 3はネイティブ1K・2K。4K・8Kへのアップスケールは一部の製品で提供 | 法人向けの補償範囲はGoogle Cloud/Workspaceの契約条件で確認する |
| Copilot | 利用可。具体的な上限数は今回確認した公式ページには記載がない | Microsoft 365 Personal/Familyは画像生成が「標準的な利用量」、Microsoft 365 Premiumは「広範な利用量」(いずれもAIクレジットとして毎月の利用枠で管理)。法人のMicrosoft 365 Copilotにもフェアユースの上限がある | 公式ヘルプに記載なし | 法人向けの有償Copilotは「Customer Copyright Commitment」(著作権侵害で訴えられた際の補償)の対象。無料版や個人向けのコンシューマー製品は対象外 |
| Claude(参考: 写真・イラストは生成しない) | ビジュアル機能・Claude Designとも無料プランで利用可 | Claude Designの利用はチャットやClaude Codeと同じ利用上限から消費する(専用の別枠はない)。上限に達すると、利用クレジットを有効にしていない限りリセットまで使えない | HTML/SVGやスライドとして描くため、ラスター画像(画素の集まりでできた画像)の解像度という考え方は当てはまらない | 生成物はコード・構成物なので、写真的な画像の著作権論点は起きにくい(素材として取り込んだ画像の権利は別途確認) |

月額料金は各ツールの基本ページ([ChatGPTのプラン比較](chatgpt-plan-comparison.md)・[Google Geminiの基本](google-gemini-basics.md)・[Microsoft Copilotの基本](microsoft-copilot-basics.md)・[Claude(Anthropic)の基本](claude-basics.md))を参照。上限値・料金は変動が速いため、契約前には各社の公式ページで最新情報を確認すること。

### 日本語プロンプトへの対応度・画風の傾向

- **ChatGPT(Images 2.6)**: DALL-E 3の時代は日本語などの非ラテン文字が崩れやすかったが、GPT Image世代でこの弱点は大きく改善した。画像上のコメントや範囲選択で「この文字だけ直す」といった細かい修正がしやすく、イラスト・フラットデザイン系のバナーやアイコン作りと相性がよい
- **Gemini(Nano Banana 3)**: 文字の描写と多言語化(ローカライズ)、複数の参考画像を使ったブランド・スタイルの統一が強化された。文字をフォント名で、色をカラーコードで指定できるため、社内のデザインルールに合わせたい資料用の画像に向く
- **Copilot(MAI-Image-2)**: Microsoftは写実性と、ポスター・インフォグラフィック・スライド内の読みやすい文字を強みとして挙げている。Officeアプリでの資料作りの流れで使いやすい
- **Claude**: 写真やイラストは作らないが、SVG/HTMLの図表やClaude Designのスライド内の日本語は、画像生成モデルの「文字の描画」ではなく本物のテキストとして表示されるため、文字崩れが起きにくい

### 生成画像の来歴表示(電子透かし)

- **ChatGPT**: OpenAIは、自社ツールで作った画像の識別のために、C2PA(コンテンツの来歴=誰がどう作ったかを示す業界標準規格)のメタデータと、目に見えない電子透かしを引き続き付けているとしている(Images 2.5発表時点)
- **Gemini**: Nano Banana 3で生成・編集した画像には、すべて目に見えない電子透かし「SynthID」が埋め込まれ、C2PAのContent Credentials(コンテンツ認証情報)も付く。AI生成かどうかは、Geminiアプリ・Google検索・Gemini in Chrome・SynthID Detectorで確認できる
- **Copilot / Claude**: 今回確認した公式ヘルプには、画像への透かしについての記載はなかった

広告・プレスリリースなど社外向けに使う画像は、生成AI製であることの開示ルール(各媒体の規約など)とあわせて、透かし・来歴情報の有無も確認しておくとよい。

### コピペで使えるプロンプトの型

用途・スタイル・アスペクト比・禁止事項を明示すると、どのツールでも当たり外れが減る。

```
[用途] を作ってください。
テーマ: [伝えたい内容・商品・サービス]
雰囲気・スタイル: [例: 明るく信頼感のあるビジネス向け、フラットデザイン]
配色: [例: 青と白を基調(コーポレートカラーは #1E5AA8)]
構成要素: [例: ノートPCとチェックマークのアイコンを組み合わせたイメージ]
アスペクト比: [例: 16:9(プレゼン用)/ 1:1(SNSフィード用)/ 9:16(ストーリーズ用)]
画像内のテキスト: [入れる場合は正確な文言とフォントの雰囲気を指定。不要なら「テキストは入れないでください」と明記]
背景: [例: 透過背景にしてください(アイコン・ステッカー用)]
してほしくないこと: [例: 実在の人物・ブランドロゴに似せない、暗い配色にしない]
```

生成後に一部だけ直したいときは、作り直しを頼むより部分編集を使う方が早い。

```
(ChatGPTで画像上にコメントを置く/Geminiで物体を選択したうえで)
この部分だけを変更してください。
変更内容: 看板の文字を「春の新生活フェア」に差し替え。フォントは丸ゴシック風
変えないもの: 人物・背景・全体の色味・構図
```

Claudeで図表を作らせる場合は、「用途」を「比較表」「フローチャート」のような図の種類に置き換え、図であることを明示すると伝わりやすい。

```
以下の内容を比較する図解を作ってください(SVGで)。
比較対象: ChatGPT / Gemini / Copilot の画像生成機能
軸: 最新モデル名・部分編集のやり方・無料プランの扱い
スタイル: シンプルな表形式、色は青系で統一
```

### 専業の画像生成AIとの使い分け

Midjourney・Stable Diffusionのような画像生成専業のAIは[画像生成AIの基本](../part08-specialized-ai-tools/image-generation-ai-basics.md)で扱う。判断軸は次の3点。

1. **完成度優先か、速さ優先か**: アート性・画作りの完成度を最優先するなら専業ツールが上回ることが多い。とにかく早く形にしたいならチャットAIの内蔵機能で十分
2. **会話で直し続けたいか**: チャットAIの内蔵機能は「もう少し明るく」のような会話での微調整や、画像上での部分編集がしやすい。専業ツールはパラメータによる調整が中心で、覚えることが多い
3. **文章作業の流れに組み込みたいか**: 資料作成やSNS運用を1つのツールで完結させたいなら、使っているチャットAIの内蔵機能が効率的。画像単体の質を突き詰める制作物には専業ツールを個別に使う

## 注意点・よくある誤解

- **「無料だから何を作っても自由」ではない**: 著作権侵害の補償(indemnification、第三者から訴えられた際の費用負担)は法人向けの有償契約が中心で、Microsoftは無料版・個人向け製品を対象外と明記している。実在のブランドロゴ・キャラクター・著名人に似た画像を商用で使うと、著作権より先に商標権・パブリシティ権の侵害リスクが問題になりやすい。詳しくは[生成AIの著作権リスクと実務での注意点](../part04-risk-security/copyright-risks-in-generative-ai.md)を参照
- **実在の人物の顔をそのまま生成することは断られる**: なりすまし・ディープフェイク対策のため、実在の著名人や特定の人物に似せた画像の生成は、どのツールもポリシー上断ることが多い
- **年齢・権限による制限がある**: Geminiの最新モデル(Nano Banana 3)と画像編集は18歳以上が対象。ChatGPTのEnterprise・Eduや法人Copilotでは、管理者の設定によって画像生成が使えない場合がある。「自分の画面に機能が出ない」ときはまずプランと管理者設定を確認する
- **「Claudeは画像が作れない」を「Claudeでは図が作れない」と誤解しない**: 写真・イラストは作れないが、図表・グラフ・ダイアグラムはチャット内のビジュアル機能で作れ、スライドや1枚ものはClaude Designで作れる
- **Claude Designの入口が変わった**: 単独サイトのclaude.ai/designは2026年12月14日に閉鎖された。今後はチャットの「Output」→「Design」やArtifactsタブから使う。古い手順書やブックマークは更新しておく
- **文字は「精度が上がった」だけで「完璧」ではない**: 各社とも文字描写は大きく改善したが、看板の文言や数値など大事な文字情報は、生成結果をそのまま使わず必ず目視で確認する
- **来歴の透かし(SynthID/C2PA)は消えることがある**: SNS側の再圧縮や加工で、メタデータが失われたり検出できなくなったりすることがある。透かしの有無だけで「AI生成かどうか」を断定しない
- **モデル名・上限値は数か月単位で変わる**: 2026年だけでも、ChatGPTはImages 2.0→2.5→2.6、GeminiはNano Banana 2/Pro→Nano Banana 3と更新された。本ページの内容は2026年12月時点のものであり、契約や大量利用の前には各社の公式ページで再確認する
- **最終アセットにする前に確認を挟む**: ロゴ・パッケージデザインなど社外に公開する最終物は、AI生成のたたき台をデザイナーが仕上げる、または商標調査を行う工程を挟むと安全

## 最初の一歩

普段使っているチャットAI(ChatGPT・Gemini・Copilotのどれか)に「コピペで使えるプロンプトの型」を埋めて画像を1枚作り、2つ目の型で一部だけを直す部分編集を1回試してみる。作り直しと部分編集の違いを体感しておくと、たたき台作りの時間を大きく短縮できる。

## 関連トピック

- [ChatGPTの画像生成機能](chatgpt-image-generation-feature.md)
- [Google Geminiの基本](google-gemini-basics.md)
- [Claude(Anthropic)の基本](claude-basics.md)
- [Microsoft Copilotの基本](microsoft-copilot-basics.md)
- [主要AIチャットツールのCanvas/Artifacts機能比較(ChatGPT・Gemini・Claude・Copilot)](ai-chat-tools-canvas-artifacts-comparison.md)
- [画像生成AIの基本](../part08-specialized-ai-tools/image-generation-ai-basics.md)
- [生成AIの著作権リスクと実務での注意点](../part04-risk-security/copyright-risks-in-generative-ai.md)

## 更新履歴

### 2026-12-14: ChatGPT Images 2.6・Nano Banana 3・Claude Designのチャット統合を反映して全面的に最新化
- **内容**: ChatGPTの最新を「Images 2.6」(2026年11月4日、生成50%高速化・GIF生成、API: GPT-Image-2.6 Flare/Sunburst)に更新し、公式ヘルプに沿って画面の場所(サイドバーのImages→Templates、Comment・Resize・Remove・@Sketch・参照写真の保存)と、Images with thinkingがPlus/Pro/Business限定である点を反映。Geminiは2026年12月8日発表の「Nano Banana 3」(物体の選択編集・レイヤー分解・HEX/フォント指定・透過背景・ネイティブ1K/2Kと4K/8Kアップスケール・SynthIDとC2PA)と新しい画像画面(サイドバー→画像/ライブラリ、1回最大4枚・Pro/Ultraは10枚、プラン別のダウンロード解像度、18歳以上条件)に更新。CopilotはMAI-Image-2の展開(法人向けで使われていたGPT-Image-1.5の記述は公式で再確認できなかったため削除)、Microsoft 365の画像生成の利用量区分、法人の管理者による画像生成の制御、Customer Copyright Commitmentの対象範囲を反映。ClaudeはDesignがチャット統合されて全プランで利用可能になったこと・claude.ai/designの2026年12月14日閉鎖・共通の利用上限・書き出し形式、HTML/SVGのビジュアル機能(ベータ、設定不要)を反映。公式で確認できなかった旧記述(ChatGPT・Copilotの具体的な枚数上限、各社の月額料金、Copilotの透かし設定、Google Cloudの補償範囲の詳細)は削除し、料金は各ツールの基本ページへのリンクに置き換えた
- **出典**: [OpenAI: Introducing Images 2.6](https://openai.com/index/introducing-images-2-6/)、[OpenAI: Introducing ChatGPT Images 2.5](https://openai.com/index/introducing-chatgpt-images-2-5/)、[OpenAI Help Center: Images in ChatGPT](https://help.openai.com/en/articles/11084440-chatgpt-imagegen-release-notes)、[OpenAI Developers: GPT-Image-2.6 Flare](https://developers.openai.com/api/docs/models/gpt-image-2.6-flare)、[Google: Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)、[Google 日本版ブログ: Nano Banana 3 を発表:Gemini の画像作成・編集体験を一新](https://blog.google/intl/ja-jp/company-news/technology/nano-banana-3-gemini-app/)、[Gemini Apps Help: Generate & edit images with Gemini Apps](https://support.google.com/gemini/answer/14286560?hl=en)、[Gemini Apps Help: Gemini Apps limits & upgrades for Google AI subscribers](https://support.google.com/gemini/answer/16275805?hl=en)、[Microsoft AI: Introducing MAI Image 2](https://microsoft.ai/introducing-mai-image-2)、[Microsoft Support: Using Image Generation in Microsoft Copilot](https://support.microsoft.com/microsoft-copilot/using-image-generation-in-microsoft-copilot)、[Microsoft Support: AI credits and limits for Microsoft 365 subscriptions](https://support.microsoft.com/en-us/microsoft-365-copilot/ai-credits-and-limits-for-microsoft-365-subscriptions)、[Microsoft Learn: What is Microsoft Copilot?](https://learn.microsoft.com/en-us/copilot/features)、[Microsoft On the Issues: Microsoft announces new Copilot Copyright Commitment for customers](https://blogs.microsoft.com/on-the-issues/2023/09/07/copilot-copyright-commitment-ai-legal-concerns/)、[Claude Help Center: Can Claude generate images?](https://support.claude.com/en/articles/9002504-can-claude-generate-images)、[Claude Help Center: Visuals in Claude](https://support.claude.com/en/articles/13979539-visuals-in-claude)、[Claude Help Center: Get started with Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design)、[Claude: Claude Design](https://claude.com/product/claude-design)

### 2026-08-08: Claude Designの追加・料金体系の改定・電子透かしの広がりを反映して最新化
- **内容**: Anthropic Labsが2026年4月17日に公開した「Claude Design」(研究プレビュー、Claude Opus 4.7、Pro/Max/Team/Enterprise向け)を新規に追加し、Claudeを「画像生成非対応」と単純化していた記述を見直した。GPT Image 2(2026年4月21日正式版、部分編集・4K相当・キャラクター一貫性)、Copilotの内部モデルGPT-Image-1.5への更新、Google AIプランの4段階再編(Free/Plus 725円/Pro 2,900円/Ultra 14,500円・32,000円)とNano Banana Proの提供条件を反映して比較表を全面的に更新。あわせてOpenAI・Googleの電子透かし(SynthID)とC2PA対応(2026年5月19日)の節を新設
- **出典**: [Anthropic: Introducing Claude Design by Anthropic Labs](https://www.anthropic.com/news/claude-design-anthropic-labs)、[TechCrunch: Anthropic launches Claude Design, a new product for creating quick visuals](https://techcrunch.com/2026/04/17/anthropic-launches-claude-design-a-new-product-for-creating-quick-visuals/)、[OpenAI Developers: GPT Image 2 Model](https://developers.openai.com/api/docs/models/gpt-image-2)、[Wikipedia: GPT Image](https://en.wikipedia.org/wiki/GPT_Image)、[Merill Message Center Archive: MC1200577 - OpenAI's GPT-Image-1.5 model is now available in Microsoft 365 Copilot](https://mc.merill.net/message/MC1200577)、[robquickenden.blog: What are Microsoft 365's New AI Watermarks?](https://robquickenden.blog/2026/02/copilot-watermarks/)、[HelenTech: Google AI Plus、日本でも月額725円に値下げ](https://helentech.jp/news-google-ai-plus-price-drop-87268/)、[blog.google: Everything new in our Google AI subscriptions, fresh from I/O 2026](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/)、[C2PA Viewer: OpenAI and Google Align on C2PA and SynthID](https://c2paviewer.com/articles/openai-google-c2pa-synthid-2026)

### 2026-07-07: 初版執筆
- **内容**: ChatGPT(GPT Image 2/ChatGPT Images 2.0)・Gemini(Nano Banana 2/Nano Banana Pro=Gemini 3 Pro Image)・Microsoft Copilot(Image Creator from Designer)・Claude(ネイティブ画像生成非対応、Artifacts/SVGによる代替)という4ツールの画像生成機能を横並びで比較。画面の呼び出し場所、プラン別の生成枚数・解像度・商用利用補償の比較表、日本語プロンプト対応度と画風の傾向、コピペで使えるプロンプトの型、Midjourney等の専業画像生成AIとの使い分け判断軸、著作権・肖像権上の注意点を整理
- **出典**: [OpenAI: Introducing ChatGPT Images 2.0](https://openai.com/index/introducing-chatgpt-images-2-0/)、[Google Blog(日本語): Nano Banana Pro: Gemini 3 Pro Image model from Google DeepMind](https://blog.google/intl/ja-jp/company-news/technology/nano-banana-pro/)、[Google AI for Developers: Nano Bananaによる画像生成](https://ai.google.dev/gemini-api/docs/image-generation)、[Neowin: Microsoft makes another name change as Bing Image Creator is now Image Creator from Designer](https://www.neowin.net/news/microsoft-makes-another-name-change-as-bing-image-creator-is-now-image-creator-from-designer/)、[Microsoft Support: AI credits and limits for Microsoft 365 subscriptions](https://support.microsoft.com/en-us/microsoft-365-copilot/ai-credits-and-limits-for-microsoft-365-subscriptions)、[Google Cloud: Generative AI Indemnified Services](https://cloud.google.com/terms/generative-ai-indemnified-services)、[Stackademic: Why Claude Still Doesn't Generate Images in 2026](https://blog.stackademic.com/why-claude-still-doesnt-generate-images-in-2026-and-why-that-s-actually-a-brilliant-strategy-33658ae410c6)、社内既存ページ[ChatGPTの画像生成機能](chatgpt-image-generation-feature.md)・[Google Geminiの基本](google-gemini-basics.md)・[Claude(Anthropic)の基本](claude-basics.md)・[Microsoft Copilotの基本](microsoft-copilot-basics.md)(モデル名・料金のクロスチェック)
