---
title: "主要AIチャットツールのデータ分析機能比較(ChatGPT・Gemini・Claude・Copilot)"
part: 3
chapter: 第4章 生成・分析の主要機能
tags: [データ分析, ChatGPT, Gemini, Claude, Copilot, Code Interpreter]
created: 2026-07-07
updated: 2026-12-10
---

# 主要AIチャットツールのデータ分析機能比較(ChatGPT・Gemini・Claude・Copilot)

## これは何か

CSV・Excelファイルを渡すだけでチャット型AIが集計・グラフ化まで済ませてくれる「データ分析」機能は、ChatGPT・Google Gemini・Claude・Microsoft Copilotの主要4ツールすべてに搭載されている。しかし裏側の実行環境、対応ファイル形式・サイズ上限、成果物の形(チャット内のグラフか、編集できるExcelファイルか、既存ブックへの直接反映か)、必要なプランがツールごとに大きく異なる。違いを知らずに使うと、「無料プランだと1日に数ファイルしか上げられなかった」「機密データを学習に使われ得るプランにアップロードしてしまった」といった事故につながる。本稿は4ツールを横並びで比較し、業務で選ぶ際の判断材料をまとめる(2026年12月時点)。ChatGPTの機能自体の深掘りは「[ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](../part07-data-analysis/chatgpt-advanced-data-analysis.md)」を参照してほしい。

## 仕組み・背景

4ツールの実行方式は大きく2系統に分かれる。

1. **Code Interpreter型(ChatGPT・Gemini・Claude)**: チャットにファイルを添付すると、裏側のサンドボックス(外部と隔離された使い捨ての実行環境)でAIがPythonコードを生成・実行し、その結果(表・グラフ・生成ファイル)をチャットに返す。Python はデータ分析の定番言語で、pandas(表計算用ライブラリ)・matplotlib(グラフ描画用ライブラリ)などを使う。
2. **ネイティブ編集型(Copilot in Excel)**: チャットで対話しながら、開いているExcelブックそのものをその場で編集する。分析結果が別ファイルとして出てくるのではなく、既存のシートに数式・表・グラフとして反映される。

2025〜2026年にかけて、この構図には2つの大きな変化があった。

- **Claudeは実行環境をPythonに一本化した**: 以前はブラウザ内でJavaScriptを動かす軽量な「分析ツール(Analysis tool)」と、サーバー側のサンドボックスでPythonを動かす「コード実行とファイル作成」が併存していたが、Anthropicは2025年11月5日に「分析ツールはより強力なコード実行機能に置き換えられる」と告知した。現在はPythonの実行環境で分析し、そのまま数式付きのExcel(.xlsx)・Word・PowerPoint・PDFを生成する形に統一されている。Artifact(会話右側の成果物パネル)もこの実行環境で作られる。
- **Copilot in Excelは「依頼すると作業まで進めるエージェント」になった**: 「Agent Mode in Excel」が2026年1月27日にWindows・Web版で一般提供(Mac版は順次展開)となり、2026年4月にはCopilotの「編集」からPythonを直接使った高度な分析ができるようになった。OpenAI系とAnthropic系のモデルを切り替えて使える。

Geminiには2つの経路がある。(a) `gemini.google.com` のチャットにCSV・Excelファイルをアップロードして質問する方法(Pythonで集計し、グラフを生成する)、(b) Google Sheetsに組み込まれたサイドパネルや`=AI()`関数でシートそのものを分析する方法。後者は2026年4月の機能拡張で、複数テーブルをまたいだ集計・数式(XLOOKUPなど)の自動生成・書式設定まで、シートの構築・編集そのものを任せられるようになった。

## 使いどころ・使い分け

### 4ツール比較表(2026年12月時点)

| 比較軸 | ChatGPT | Google Gemini | Claude | Microsoft Copilot(Excel) |
|---|---|---|---|---|
| 機能名 | データ分析(旧Advanced Data Analysis/Code Interpreter) | Geminiアプリのファイル分析+Gemini in Google Sheets | コード実行とファイル作成(新しい設定画面では「Create and edit files」) | Copilot in Excel(「編集」/Agent Mode。Pythonによる高度な分析を統合) |
| 実行環境 | Python(Jupyter型のサーバー側サンドボックス) | Python(サーバー側)。Sheetsはシート内で直接処理 | Python・Bash(サーバー側のサンドボックス)。旧JavaScript版の分析ツールは置き換え済み | Excelブックそのもの+必要に応じてPython |
| 起動方法 | ファイルを添付して依頼するだけで自動起動 | ファイルを添付/Sheetsの★(スパークル)アイコンからサイドパネル | 設定でオンにした上でファイルを添付して依頼 | ExcelのCopilotパネルで「編集」(またはツールメニューのAgent Mode)を選んで依頼 |
| 生成コードの可視性 | 回答内で開いて確認できる | 確認できるが折りたたみ表示が中心 | 回答内で開いて確認できる | 分析ステップが新しいシートや変更として残る |
| 対応ファイル形式(入力) | .xls・.xlsx・.csv、PDF、.json・.xml・.yaml・.txt・.md など。Google Drive・OneDrive・SharePointから添付も可(管理者設定による) | スプレッドシートを含む主要形式。Googleドライブから追加も可 | CSV・TSV・Excel・テキストなど | 開いているExcelブック(ファイルアップロードの概念がない) |
| サイズ・件数の目安 | 表形式は1ファイル約50MB(行の大きさによる)、文書は最大512MB。アップロードは3時間あたり最大80ファイル、**Freeは1日3ファイル** | 1ファイル最大100MB(動画は2GB)、1プロンプトあたり最大10ファイル | 1ファイル最大30MB(アップロード・生成ファイルとも) | Excelのブックサイズ上限に準拠 |
| 成果物 | 表・グラフ(棒・折れ線・円・散布図はWeb版でインタラクティブ)、ダウンロード用ファイル | 表・グラフ(グラフはチャット上で「編集」から修正指示可能) | 数式付き.xlsx・.docx・.pptx・PDF、PNGのグラフ | 既存ブック内の数式・表・グラフ |
| 対応プラン | Freeでも利用可(アップロード回数が厳しい)。Go・Plus・Pro・Business・Enterprise。料金は[ChatGPTのプラン比較](./chatgpt-plan-comparison.md)参照 | 個人はGoogleアカウントで利用可、上位のGoogle AIプランで上限拡大/法人はGoogle WorkspaceのGemini機能 | Free・Pro・Max・Ultra・Team・Enterpriseの**全プラン**(Team・Enterpriseはオーナーが無効化できる) | 法人のMicrosoft 365 Copilotライセンス、または個人のMicrosoft 365 Personal・Family・Premium(Personal・FamilyはAIクレジット制) |
| 強み | ファイル形式を選ばず使い捨ての分析に強い。インタラクティブなグラフで値を確認しやすい | Googleスプレッドシートをアップロードせずそのまま分析・構築できる | 無料プランでも本物のExcelファイル(数式付き)を受け取れる | 結果が最初からExcelの体裁で残り、社内フォーマットを崩さない |
| 弱み | Freeはアップロード回数の制約が大きい。セッションが切れると再アップロードが必要 | 法人機能はWorkspace契約や管理者設定に依存 | ファイルサイズ上限が4ツール中もっとも小さい | 対象はExcelブックのみ。機能・モデル選択肢の展開状況がライセンスや地域で異なる |

### どのツールを選ぶか(判断チェックリスト)

- **とにかく手早く使い捨てで集計したい・ファイル形式を問わず投げたい** → ChatGPT。対応形式が広く、グラフの値をマウスで確かめられる。ただし無料なら1日3ファイルまで
- **すでにGoogleスプレッドシートで管理している数字をその場で聞きたい・シートの構築自体も任せたい** → Gemini(Sheetsのサイドパネル)
- **無料で試したい、かつ成果物を数式付きのExcelファイルとして受け取りたい** → Claude。全プランで「コード実行とファイル作成」が使える
- **分析結果を既存のExcelブックに、表・数式・グラフのまま直接反映したい** → Copilot in Excel。2026年からは個人向けのMicrosoft 365 Personal・Family・Premiumでも使える
- **数百万行級の大規模データや、毎週更新するダッシュボードが前提** → チャットAIは本業ではない。BIツール(Power BI、Tableauなど)との併用を検討する

## 実務での使い方

### ChatGPT: 基本手順

1. `chatgpt.com` のチャット入力欄の「+」(添付)からCSV・Excelを選ぶ。Google Drive・OneDrive・SharePointが連携済みならそこから直接添付できる
2. 「月別・店舗別の売上を集計してグラフにして」のように依頼する。ツールの手動選択は不要
3. 棒・折れ線・円・散布図はWeb版でインタラクティブに表示され、マウスを重ねると値が出る。グラフの「Chart options」から「View as table」を選ぶと元の数表で確認できる

公式ヘルプは「1行目にわかりやすい見出し」「1シート1表」「表を分断する空行・空列を作らない」ことを推奨している。詳細は「[ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](../part07-data-analysis/chatgpt-advanced-data-analysis.md)」を参照。

### Gemini: 基本手順(チャット添付/Sheets連携の2通り)

**チャットでファイルを分析する場合**
1. `gemini.google.com` で入力欄の「ファイルを追加」→「ファイルをアップロード」から選ぶ(Googleドライブのファイルは「ドライブから追加」。Google Workspaceとの連携とアクティビティ保存がオンである必要がある)
2. 「このデータから売れ筋商品トップ5をグラフにして」と依頼すると、表・グラフが返る
3. グラフの下の「編集」をタップし、変更内容(色・軸・ラベルなど)を書いて「更新」すると描き直される

**Google Sheetsでシートを直接分析・構築する場合**
1. Google Sheetsでファイルを開き、右上の★(スパークル)アイコンでGeminiのサイドパネルを開く
2. 「A列の売上をB列の地域別に集計して」と話しかけるか、セルに `=AI("売上上位3商品を教えて", A1:C100)` のように関数として埋め込む
3. 2026年4月以降は「複数テーブルをまたいだ集計」「XLOOKUPなど数式の自動生成」「表の書式設定」まで依頼できる

### Claude: 基本手順

1. `claude.ai` で「設定」→「Capabilities(機能)」を開き、「コード実行とファイル作成」(新しい設定画面では「Create and edit files」)をオンにする。Team・Enterpriseはオーナーが「組織設定」→「Capabilities」で管理する。モバイルアプリはサイドメニュー→歯車(またはアイコン)→「Capabilities」
2. 外部データの取得やパッケージのインストールが必要な場合は、別トグルの「ネットワークアクセス(Allow network egress)」を確認する。既定はFree〜Ultra・Teamでオン(パッケージ管理のみ)、新規作成のEnterprise組織ではオフ
3. CSV・Excel(1ファイル30MBまで)を添付し、「この売上データを分析し、月次推移のグラフと考察を数式付きのExcelファイルにまとめて」のように成果物の形式まで指定する。プロジェクトに置いたファイルも実行環境から参照できる

### Copilot(Excel): 基本手順

1. 分析したいブックをOneDrive・SharePoint上に保存した状態で、Excel(Windows・Mac・Web版)で開く
2. 「ホーム」タブの「Copilot」でパネルを開き、「チャット/編集」の切り替えで「編集」を選ぶ(多くのユーザーでは既定で編集が許可されている)。2026年1月の一般提供時の案内では、パネルの「ツール」メニューから「Agent Mode」を選ぶ手順だった
3. 「Pythonを使ってこのデータを分析し、月次の売上推移グラフを新しいシートに作って」のように成果ベースで依頼する。Pythonを明示しなくても、Copilotが必要と判断すれば自動で使う
4. モデル切り替え(既定は自動選択の「Auto」)でOpenAI系・Anthropic系のモデルを選べる。選べるモデル名は数か月単位で変わるため画面で確認する

### コピペで使える依頼文サンプル(ツール共通)

```
添付のCSVは過去1年分の日次売上データです。列構成は
「日付, 店舗名, 商品カテゴリ, 売上金額, 客数」です。

1. まず列名・データ型・欠損値の有無を確認し、解釈を箇条書きで教えてください
2. 店舗×月ごとの売上合計を集計してください
3. 全店舗合計の月次売上推移を折れ線グラフにしてください(横軸:年月、縦軸:売上金額)
4. 集計に使ったコードを省略せずに表示してください
5. 結果を、集計表とグラフを含むExcelファイルとして出力してください
```

「①解釈の確認 ②集計軸 ③グラフの種類と軸 ④コードを見せる ⑤成果物の形式」の5点を入れておくと、ツールを問わず手戻りが少ない。Copilot in Excelでは⑤を「新しいシートに作成してください」に置き換える。

### ツール横断の対応表(どこで設定するか)

| やりたいこと | ChatGPT | Gemini | Claude | Copilot(Excel) |
|---|---|---|---|---|
| 機能を有効にする | 設定不要(添付で自動) | 設定不要(Sheetsは★アイコン) | 設定→Capabilities→コード実行とファイル作成 | Copilotパネル→「編集」 |
| クラウドのファイルを直接読む | Drive・OneDrive・SharePointから添付 | 「ドライブから追加」 | プロジェクトのファイル/連携アプリ | OneDrive・SharePoint上のブックを開く |
| 管理者が止める場所 | Business・Enterpriseのワークスペース設定(連携アプリ) | Google Workspace管理コンソール | 組織設定→Capabilities | Microsoft 365管理センター |

## 注意点・よくある誤解

- **機密データのアップロード先を確認する**: 個人向けの無料・安価なプランでは、会話やファイルがモデルの学習に使われる設定が既定の場合がある。氏名・取引先名・個人情報を含むデータは匿名化してから渡すか、学習への非利用が既定の法人向けプラン(ChatGPT Business/Enterprise、Gemini for Workspace、Claude Team/Enterprise、Microsoft 365 Copilot)を使う
- **「コードが見える=正しい」ではない**: 集計軸の解釈違い(年度の区切り、重複の二重カウント、空白セルの扱いなど)は起こり得る。OpenAIの公式ヘルプも、結果に頼る前にコードと前提を確認するよう求めている。重要な数値は一部を手元のExcelで検算する
- **画像化された表・スキャンPDFの数値は信用しない**: 画像ベースの表やスキャンしたファイルからは正確な値を読み取れないことがある(OpenAI公式ヘルプも明記)。元のCSV・Excelがあるならそちらを渡す
- **ファイルサイズ・回数上限の違いを把握する**: 同じ「数十万行のCSV」でも、Claudeの30MB上限では読み込めずGemini・ChatGPTでは通ることがある。ChatGPTのFreeは1日3ファイルまで。大きいファイルは列や期間を絞ってから渡す
- **古い解説記事の「Claudeの分析ツール(JavaScript)」はもう当てはまらない**: 2025年11月に告知された置き換えにより、現在はPythonのコード実行に統一されている。「設定で分析ツールをオンにする」「軽い集計はJavaScript」という説明は読み替える
- **Copilotは「Excelブックが前提」**: 任意のファイルを都度アップロードする発想ではない。他システムから出したCSVは、まずExcelに読み込んでOneDriveに保存してから使う。機能・モデルの展開状況はライセンス(法人/個人)や地域で差がある
- **セッション・分析環境は保存されない(Copilot以外)**: ChatGPT・Gemini・Claudeでの分析は、時間が経つと実行環境が消えてファイルの再アップロードが必要になる。継続的に更新する集計表には、Excel(Copilot)やBIツールの方が向く
- **日本語グラフの文字化けは共通の落とし穴**: 実行環境に日本語フォントがないとラベルが「□□□」になることがある。応急処置は「グラフのラベルは英語にしてください」と頼むこと

## 最初の一歩

普段使っているAIチャットツールに、手元の売上や経費のCSV・Excelファイルを1件渡し、上の依頼文サンプルをそのまま貼って試す。返ってきた集計の1つを手元のExcelで検算し、合っていれば同じファイルを別のツールでも試して成果物の違いを確かめる。

## 関連トピック

- [ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](../part07-data-analysis/chatgpt-advanced-data-analysis.md)
- [AIが扱いやすいデータ形式](../part07-data-analysis/ai-friendly-data-formats.md)
- [Google Geminiの基本](./google-gemini-basics.md)
- [Claude(Anthropic)の基本](./claude-basics.md)
- [Microsoft Copilotの基本](./microsoft-copilot-basics.md)
- [ChatGPTのプラン比較](./chatgpt-plan-comparison.md)
- [主要AIチャットツールのCanvas/Artifacts機能比較](./ai-chat-tools-canvas-artifacts-comparison.md)

## 更新履歴

### 2026-12-10: 2026年12月時点に最新化
- **内容**: Claudeの旧「分析ツール(JavaScript)」がコード実行(Python)に置き換えられた点(2025年11月5日告知)を反映し、設定名「Create and edit files」・Ultraを含む全プラン対応・ネットワークアクセスの既定値を追記。ChatGPTの対応形式・サイズ上限(表形式約50MB、3時間80ファイル、Free1日3ファイル)とインタラクティブグラフ・クラウドストレージ連携、Geminiのグラフ編集手順、Copilot in ExcelのAgent Mode一般提供(2026年1月27日、法人ライセンスと個人のMicrosoft 365 Personal・Family・Premium)・モデル切り替え・「編集」からのPython利用(2026年4月)に更新。ツール横断の設定場所の対応表を新設
- **出典**: [Create and edit files with Claude | Claude Help Center](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)
- **出典**: [Introducing the analysis tool in Claude.ai(2025年11月5日の置き換え告知を含む) | Claude](https://claude.com/blog/analysis-tool)
- **出典**: [Data analysis with ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt)
- **出典**: [File Uploads FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8555545-file-uploads-faq)
- **出典**: [Upload & analyze files in Gemini Apps | Gemini Apps Help](https://support.google.com/gemini/answer/14903178?hl=en)
- **出典**: [Agent Mode in Excel is now generally available on desktop | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/excelblog/agent-mode-in-excel-is-now-generally-available-on-desktop/4457408)
- **出典**: [What's New in Excel (April 2026) | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/excelblog/whats-new-in-excel-april-2026/4502696)

### 2026-08-05: 全ツールの最新状況を反映して増強
- **内容**: Claudeの「分析ツール(JavaScript/Artifact)」と新しい「コード実行とファイル作成(Python/Bash、実際のExcel/Word/PowerPoint/PDFを生成、2026年時点でFreeプランにも開放)」の違いを追記。Gemini in Google Sheetsが2026年4月に複数テーブル横断の集計・数式生成・シート構築まで対応した点、ChatGPT Team→Business改称と2026年4月の料金改定($20/席・年払い、2席以上)、Copilot in Excelの「編集」モードへのPython統合とGPT系・Claude Opus系のモデル選択機能を反映。ファイルサイズ上限など既存の数値は公式ヘルプで裏取りし維持
- **出典**: [File Uploads FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8555545-file-uploads-faq)
- **出典**: [Data analysis with ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt)
- **出典**: [Create and edit files with Claude | Claude Help Center](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)
- **出典**: [Claude can now create and edit files | Claude by Anthropic](https://claude.com/blog/create-files)
- **出典**: [Notes on the new Claude analysis JavaScript code execution tool | Simon Willison](https://simonwillison.net/2024/Oct/24/claude-analysis-tool/)
- **出典**: [Gemini アプリでファイルをアップロードして分析する | Gemini アプリ ヘルプ](https://support.google.com/gemini/answer/14903178?hl=ja)
- **出典**: [Google Workspace Updates: Build and edit complex spreadsheets with Gemini in Google Sheets (2026-04)](https://workspaceupdates.googleblog.com/2026/04/build-and-edit-complex-spreadsheets-with-Gemini-in-Google-Sheets.html)
- **出典**: [Google Workspace Updates: Gemini in Google Sheets can now analyze data across multiple tables](https://workspaceupdates.googleblog.com/2025/10/gemini-in-google-sheets-analyze-data.html)
- **出典**: [What's New in Excel (April 2026) | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/excelblog/whats-new-in-excel-april-2026/4502696)
- **出典**: [Unlock the power of Copilot in Excel, now generally available | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/excelblog/unlock-the-power-of-copilot-in-excel-now-generally-available/4242810)
- **出典**: [ChatGPT Team Is Now ChatGPT Business: What Changed and How to Migrate](https://www.madewell.ai/blog/chatgpt-team-now-business)

### 2026-07-07: 初版執筆
- **内容**: ChatGPT・Gemini・Claude・Copilotのデータ分析機能をツール横断で比較。実行言語(Python/JavaScript)・実行方式(Code Interpreter型/ネイティブ編集型)の違い、対応ファイル形式・サイズ上限、対応プラン、選定チェックリスト、機密データ取り扱いの注意点をまとめた
- **出典**: [Create and edit files with Claude | Claude Help Center](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)
- **出典**: [Introducing the analysis tool in Claude.ai | Claude by Anthropic](https://claude.com/blog/analysis-tool)
- **出典**: [The new Claude analysis JavaScript code execution tool | Simon Willison](https://simonw.substack.com/p/the-new-claude-analysis-javascript)
- **出典**: [Gemini in Google Sheets | Google Workspace](https://workspace.google.com/resources/spreadsheet-ai/)
- **出典**: [Gemini in Google Sheets can now analyze data across multiple tables | Google Workspace Updates](https://workspaceupdates.googleblog.com/2025/10/gemini-in-google-sheets-analyze-data.html)
- **出典**: [Gemini AI features now included in Google Workspace subscriptions | Google Workspace Admin Help](https://knowledge.workspace.google.com/admin/gemini/gemini-ai-features-now-included-in-google-workspace-subscriptions)
- **出典**: [コードの実行 | Gemini API - Google AI for Developers](https://ai.google.dev/gemini-api/docs/code-execution)
- **出典**: [Gemini アプリでファイルをアップロードして分析する | Gemini アプリ ヘルプ](https://support.google.com/gemini/answer/14903178?hl=ja)
- **出典**: [What's New in Excel (April 2026) | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/excelblog/whats-new-in-excel-april-2026/4502696)
- **出典**: [Introducing Copilot support for Python in Excel: Advanced Data Analysis Using Natural Language | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/excelblog/introducing-copilot-support-for-python-in-excel-advanced-data-analysis-using-nat/3928120)
- **出典**: [Get advanced data analysis using Copilot in Excel App Skills | Microsoft Support](https://support.microsoft.com/en-gb/office/get-advanced-data-analysis-using-copilot-in-excel-app-skills-364e4ae9-9343-4d56-952a-5f62b0f70db6)
- **出典**: [Excel の Copilot の使用を開始する | Microsoft Support](https://support.microsoft.com/ja-jp/office/excel-%E3%81%AE-copilot-%E3%81%AE%E4%BD%BF%E7%94%A8%E3%82%92%E9%96%8B%E5%A7%8B%E3%81%99%E3%82%8B-d7110502-0334-4b4f-a175-a73abdfc118a)
- **出典**: [Claude AI Spreadsheet Uploading | Datastudios](https://www.datastudios.org/post/claude-ai-spreadsheet-uploading-excel-and-csv-file-support-data-analysis-features-formula-handlin)
- **出典**: [ChatGPT file upload sizes explained across all plans | Datastudios](https://www.datastudios.org/post/chatgpt-file-upload-sizes-explained-across-all-plans)
