---
title: 画像・PDFの読み取り活用(Vision入力)の基本
part: 7
chapter: 第5章 画像・PDFの読み取り活用(Vision入力)
tags: [Vision入力, マルチモーダル, OCR, AI-OCR, スキャンPDF, 手書き文字認識, 領収書処理, 画像認識]
created: 2026-07-25
updated: 2027-01-01
---

# 画像・PDFの読み取り活用(Vision入力)の基本

## これは何か

領収書、手書きのメモ、スキャンしたPDF、グラフの画像などを、ChatGPTやGemini、Claude、Copilotにそのまま渡して読み取らせる使い方である。専用ソフトの設定をしなくても、「日付と金額を抜き出して」と頼むだけで済む。

便利な一方、AIは読めない文字を**もっともらしい別の文字に置き換える**ことがある。このページでは、どこまで任せてよいかと、間違いを見つける手順を整理する。

## 仕組み・背景

### 従来のOCRとの違い

| | 従来のOCR(文字認識ソフト) | チャットAIの画像読み取り |
|---|---|---|
| 読み方 | 文字の形を1つずつ判定する | 画像全体から、文脈も使って解釈する |
| 得意 | 同じ様式の帳票を大量に処理する | 様式がばらばらの書類、手書き、要約や分類まで一度に行う |
| 苦手 | 崩れた配置、手書き | 長い番号の正確な転記、細かい表 |
| 間違い方 | 意味の通らない文字になり、**気づきやすい** | 自然な文字や数字になり、**気づきにくい** |

最後の行が最も重要である。手書き文書500点で18のモデルを比べた2026年8月の研究では、最も良いモデルでも正答は71.85%(人は77.09%)だった。さらに、AIの間違いの63〜91%は、見た目ではなく「こう書いてあるはずだ」という思い込みによるものだった(人では49%)。読みやすい結果が返ってきても、正しい証拠にはならない。

### 印刷と手書きで、難しさがまったく違う

個人の検証記事の例では、印刷された請求書・領収書・名刺30点(架空の書類)から項目を抜き出す課題で、上位4モデルは約99%の正確さで並んだ。同じ筆者の手書きの検証では、モデルによって0.92から0.71まで差が開いた。**印刷物はどのツールでもよく、手書きはツール選びと確認が結果を左右する**、と考えるとよい。

### 画像は縮小されてから読まれることがある

大きすぎる画像は、読み取りの前に自動で縮小される。たとえばClaudeの現行モデルは、長い辺が2,576ピクセルを超えると縮小する。A3の図面や細かい表を1枚で渡すと、文字がつぶれて読めなくなる。**必要な部分を切り取って、分けて渡す**ほうが正確である。

## 使いどころ・使い分け

| 場面 | 向く方法 |
|---|---|
| 領収書や名刺を数枚、その場で処理する | チャットAI |
| 様式がばらばらの見積書を比べる | チャットAI。金額は人が照合する |
| 会議のホワイトボードや手書きメモを文字にする | チャットAI。読めない箇所を明示させる |
| 同じ様式の請求書を毎月数百枚以上処理する | AI-OCRや会計ソフトの機能 |
| 口座番号、契約の金額、薬の量など、1文字の誤りが重大なもの | 下書きまで。**必ず人が原本と照合する** |
| 件数が多く、社内の仕組みに組み込みたい | API。軽いモデルで正解率を確かめてから([モデルの選び方](../part02-llm-basics/model-types-and-selection-basics.md)) |
| 社外に出せない書類 | 自社で動かせるOCRや公開モデル |
| 大量の資料から探したい | [RAG](rag-basics.md) |

### 読み取りやすい条件・にくい条件

- **読み取りやすい**: 活字、正面から撮った明るい写真、1枚に1つの書類
- **読み取りにくい**: 崩した手書き、退色したレシート、傾きや影、罫線が入り組んだ表、複数の書類が1枚に写った写真

## 実務での使い方

### 手順

1. 正面から、明るい場所で撮る。表が細かいときは、部分ごとに撮る
2. 欲しい項目と出力の形、**読めないときの書き方**を指定して渡す
3. 合計などの計算で、つじつまが合うかを確かめさせる
4. 金額・日付・番号を、人が原本と照合する

### 画像を渡す場所と上限(2027年1月1日時点)

| ツール | 渡す場所 | 主な上限 |
|---|---|---|
| ChatGPT | 入力欄の「+」 | 有料プランは1回20ファイル、3時間で80ファイルまで。無料は1日3ファイル。画像は1枚20MB |
| Claude | 入力欄の「+」 | 1つのチャットで20ファイル。1ファイル500MB。**図表まで見るのは100ページ以下のPDFだけ**(超えると文字のみ) |
| Gemini | 入力欄の「+」 | 1回10ファイル。動画以外は1ファイル100MB |
| Microsoft Copilot(職場・学校) | 入力欄の「+」 | PNG・JPG・GIF・BMPとPDFなどに対応。枚数と容量の上限は、公式ページで確認できず |

上限は混雑時に下がることがある。長いPDFの図表を読ませたいときは、**該当するページだけを切り出して渡す**のが確実である。

### コピペで使えるプロンプト例

**領収書から項目を抜き出す**

```
添付した領収書から、次の項目を表にしてください。

- 発行日/発行者/税込の合計/税率ごとの金額と消費税
- インボイスの登録番号(Tから始まる13桁)

# ルール
・読めない文字は推測せず「■」と書く
・書かれていない項目は「記載なし」と書く
・税率ごとの金額と消費税を足して、合計と一致するかを確認し、
  一致しない場合は「不一致」と書いて差額を示す
・自信がない項目には「要確認」と付け、理由を添える
```

**手書きのメモを文字にする**

```
添付した手書きメモを、書かれているとおりに文字にしてください。

・読めない文字は「■」とし、文脈から補わない
・誤字や略語もそのまま残す
・複数の読み方が考えられる箇所は「○○(または△△)」と書く
・最後に、読み取りに迷った箇所を一覧にする
```

**2つの結果を突き合わせる**(金額が大きいとき)

別のチャットか別のツールでも同じ画像を読ませ、次の文で比べる。

```
同じ書類を2回読み取った結果です。食い違う項目だけを表にしてください。
どちらが正しいかは判断しないでください。私が原本で確認します。

# 結果1
(貼り付け)
# 結果2
(貼り付け)
```

2回とも同じ間違いをすることもあるので、一致しても重要な数字は原本を見る。

## 注意点・よくある誤解

- **「読めた」と「合っている」は別である**: 特に、桁の多い番号、金額、人名は思い込みで置き換わりやすい。「■」と書かせるルールがないと、読めなかったことが分からない
- **合計の確認だけでは足りない**: 内訳と合計の両方を読み違えたり、日付や発行者を間違えたりしても、計算は合ってしまう
- **数を数えるのは苦手である**: 写真の中の部品や人数は、おおよその数しか出せないことがある
- **人物の特定には使えない**: 写真に写った人の名前を答えさせる使い方は、提供元が認めていない場合がある(Claudeは回答しない)
- **写り込みに注意する**: 領収書のカード番号の一部、書類の住所、画面の端の別の資料などが入ることがある。送る前に切り取る。設定は[初期設定とデータ利用の比較](../part03-ai-chat-tools/ai-chat-tools-privacy-and-setup-comparison.md)を参照
- **原本の保存は別に必要である**: 経費や税務の書類は、文字にしても原本や画像の保存の義務がなくなるわけではない。業務の流れは[経理・財務職の事例](../part15-job-role-cases/finance-accounting-ai-use-cases.md)も参照

## 最初の一歩

手元の領収書を1枚撮り、上の「領収書から項目を抜き出す」を試す。次に、わざと一部を指で隠して撮り直し、AIが「■」と書くか、もっともらしい数字で埋めるかを確かめる。

## 関連トピック

- [AIが扱いやすいデータ形式](ai-friendly-data-formats.md)
- [RAG(検索拡張生成)の基本](rag-basics.md)
- [モデルの種類と選び方](../part02-llm-basics/model-types-and-selection-basics.md)
- [認識系AIの応用(画像認識・音声認識)](../part01-ai-basics/recognition-ai-applications.md)
- [経理・財務職における生成AI活用事例](../part15-job-role-cases/finance-accounting-ai-use-cases.md)

## 更新履歴

### 2027-01-01: 「間違い方の違い」を軸に全面改訂し、上限と指示文を更新
- **内容**: AIの読み間違いの多くが思い込みによるとする研究と、印刷・手書きの精度差を追加。Claudeの上限を「1つのチャットで20ファイル」に訂正し、各社の上限を公式ヘルプの現行値に更新。読めない文字を「■」と書かせる指示文、2回の結果を突き合わせる指示文を追加。旧モデルの解説と料金プランの説明を削除
- **出典**: [WildHandBench(arXiv:2608.22959)](https://arxiv.org/abs/2608.22959)、[Sakasegawa's Blog: 印刷書類からの項目抽出の比較](https://nyosegawa.com/en/posts/structured-ocr-evaluation/)、[File uploads FAQ | OpenAI](https://help.openai.com/en/articles/8555545-file-uploads-faq)、[Upload files to Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude)、[Gemini アプリのファイル](https://support.google.com/gemini/answer/14903178)、[File upload in Microsoft Copilot](https://support.microsoft.com/en-us/Microsoft-Copilot/file-upload-in-microsoft-copilot)、[Vision | Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/vision)

### 2026-08-28: 料金・上限値を最新化
- **内容**: 「料金・上限の目安」節を2026年8月時点の情報に更新。特にClaudeは1メッセージ最大20ファイル・1会話最大100ファイル・1ファイル最大500MBへ上限が大幅拡大(7月時点は5ファイル程度)、ChatGPT(Go/Plus)は1メッセージ最大20ファイル・ファイル本体最大512MB、Geminiは全プラットフォーム共通で1プロンプト最大10ファイル・動画以外は1ファイル最大100MB、Microsoft Copilotは個人向け/M365ライセンス連携で上限が異なる(ライセンス連携時は「1MBまで縮小」の制限が撤廃され最大512MBまで)ことを確認して反映。個人向け料金プランもChatGPT(Free/Go/Plus/Pro 2層)・Claude(Free/Pro/Max 2層)・Gemini(Free/Google AI Plus/Pro/Ultra)といずれも多層化が進んだため料金段落を更新。「仕組み・背景」節にGPT-5.2・Gemini 3.1 Pro・Gemini 3.7 Flashなど基盤モデルの更新動向を追記
- **出典**: [OpenAI Help Center: File Uploads FAQ](https://help.openai.com/en/articles/8555545-file-uploads-faq)、[Plenvo: Claude.ai Upload Limits: 20 Per Message vs. 100 Per Conversation, Explained](https://plenvo.ai/blog/claude-ai-upload-limits-explained)、[Google Gemini Apps ヘルプ: Upload and analyse files in Gemini Apps](https://support.google.com/gemini/answer/14903178)、[UofT IITS: Copilot File Upload Limit Reduced: What You Need to Know](https://www.utm.utoronto.ca/iits/news/copilot-file-upload-limit-reduced-what-you-need-know)、[AI革命株式会社メディア: ChatGPT料金一覧【2026年8月版】](https://ai-revolution.co.jp/media/chatgpt-pricing/)、[genai-ai.co.jp: Claude料金プラン完全比較【2026年8月最新】](https://genai-ai.co.jp/ai-kanri/blog/cc-claude-pricing-guide-3/)、[株式会社Uravation: Geminiの有料プランはどれ？全プラン比較と選び方【2026年8月】](https://uravation.com/media/gemini-paid-plan-comparison-2026/)、[OpenAI: Introducing GPT-5.2](https://openai.com/index/introducing-gpt-5-2/)、[note(ヒロ): 【2026年最新】Gemini 3.1 Proとは？特徴・料金・使い方をわかりやすく解説](https://note.com/hiro_seki/n/n4ced42d3b9c1)

### 2026-07-25: 初版執筆
- **内容**: Vision入力(チャットAIによる画像・PDF・手書きメモの読み取り)の定義、従来型OCR・AI-OCRとの違いの整理、精度が出やすい/出にくいケースの具体例、ChatGPT/Gemini/Claude/Copilotの画面操作手順とコピペ用プロンプト例(領収書抽出・手書きメモのテキスト化・複数枚一括構造化)、各ツールの2026年7月時点の添付枚数・サイズ上限と料金の目安を整理
- **出典**: [マネーフォワード クラウド: ChatGPTのファイルアップロード方法とは？上限についても解説](https://biz.moneyforward.com/ai/basic/3309/)、[genai-ai.co.jp: 【2026年7月最新】ChatGPTにファイルを読み込ませる方法](https://genai-ai.co.jp/ai-kanri/blog/cc-chatgpt-file-upload/)、[ネタメモ: Claudeに添付できるファイルの上限は?サイズ・数・形式を完全整理【2026年最新】](https://netamemo.com/claude-file-upload-limit/)、[note(ヒロ): Geminiのファイル読み込みを完全解説](https://note.com/hiro_seki/n/nc21a801cf718)、[Saiteki AI: Microsoft Copilotファイル読み込み完全ガイド【2026年最新】](https://saiteki-ai.com/basics/ai-tool/microsoft-copilot/microsoft-copilot-chat-files/)、[genai-ai.co.jp: 【2026年7月最新】ChatGPT・Claude・Geminiどれに課金すべき？](https://genai-ai.co.jp/ai-kanri/blog/cc-yt-ai-subscription-guide-21/)、[uravation.com: ChatGPT料金プラン比較【2026年7月】](https://uravation.com/media/chatgpt-paid-plan-comparison-2026/)、[メタバース相談室: ChatGPTのOCR機能とは？手書き文書を文字起こしする方法を解説](https://xrcloud.jp/blog/articles/business/22402/)、[株式会社Eプレゼンス: レシートを撮ってアップするだけ！ChatGPTで経費精算の自動化を試してみた](https://www.e-presence.jp/archives/11720)
