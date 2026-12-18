---
title: ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方
part: 7
chapter: 第2章 チャットAIによるデータ分析
tags: [ChatGPT, データ分析, Advanced Data Analysis, Code Interpreter, Python, Excel, ライブラリ, Space]
created: 2026-07-05
updated: 2026-12-18
---

# ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方

## これは何か

ExcelのVLOOKUPやピボットテーブルが苦手でも、売上データや顧客データのCSV・Excelファイルをそのままアップロードし、「月次で集計してグラフにして」と日本語で頼むだけで、ChatGPTが裏側で集計・分析・グラフ作成までこなしてくれる機能である。もともとは「Code Interpreter(コードインタープリター)」、その後「Advanced Data Analysis」と呼ばれてきた。2026年12月時点では特別なモード切り替えは要らず、ファイルを添付して頼めば自動で使われる標準機能になっている。OpenAIのヘルプセンターでの名前は単に「データ分析(Data analysis)」である。

## 仕組み・背景

この機能の正体は、ChatGPTが裏側でPython(データ分析によく使われるプログラミング言語)のコードを自分で書き、サンドボックス(外部に影響を与えない隔離された実行環境)の中で実際に動かして結果を返す仕組みである。集計・加工にはpandas、グラフ描画にはmatplotlib・seaborn、数値計算・統計にはnumpy・scipy、機械学習にはscikit-learnなど、データ分析の定番ライブラリ(あらかじめ用意された処理部品群)を使える。この実行環境は「ステートフル」なJupyterノートブック型(会話の間、変数やデータの状態を保持し続けるPython実行環境)なので、同じ会話内なら「今度は地域別に分けて」「前年同月比も追加して」と条件を変えながら追い込んでいける。なお、このサンドボックスはセキュリティ上の理由で外部ネットワークから遮断されている。株価をAPIで取得する・Webサイトから最新データを取ってくるといった処理はできず、分析対象は事前に渡したファイルに限られる。

名称の変遷は次のとおり。2023年7月に「Code Interpreter」としてベータ公開され、同年8月に「Advanced Data Analysis」へ改称された。現在のヘルプセンターでは「データ分析(Data analysis)」というツール名で案内されている。ユーザーがツールを手動で選ぶ必要はなく、ファイルが添付され分析が必要と判断されると、自動的にPythonコードの生成・実行に切り替わる。回答の中に生成されたコードを表示させられるため、「何を根拠にその数字が出たか」を確認できる。この点が、単なる自然言語での要約と大きく異なる。

### ヘルプセンターに書かれている「できること」(2026年12月時点)

OpenAIのヘルプセンターは、データ分析でできることを次の4種類に整理している。

| 種類 | 具体例 |
|---|---|
| データクリーニング | 欠損値・外れ値・重複行・誤ったデータ型の検出 |
| 集計 | 合計・平均・最小/最大・ユニーク件数・標準偏差 |
| 結合 | 共通のID(顧客IDなど)をキーに複数のデータを結合 |
| 統計分析 | t検定、ANOVA・MANOVA(分散分析)、回帰、相関、ARIMA(時系列予測モデル)、季節性の分解 |

### インタラクティブな表とグラフ

- **表**: スプレッドシートやCSVをアップロードすると、行・列をスクロールして中身を確認できるインタラクティブなプレビューが開くことがある。Web版では、プレビューの列の文字や行番号をクリック(範囲はドラッグ)して選択し、その部分について質問できる。選択できない場合は、メッセージ内で列名を指定すればよい。会話内の表は、マウスを乗せて表示される「Expand table」で大きく表示でき、「Copy table」でコピーできる
- **グラフ**: 作れるのは折れ線・棒・円・ヒストグラム・散布図・箱ひげ図・ヒートマップ・エリア・レーダー・ツリーマップ・バブル・ウォーターフォールの12種類である。このうちヘルプセンターがインタラクティブ表示(マウスを乗せると値が見える)の対象としているのは、**棒・円・散布図・折れ線の4種類**だけで、それも「多くの場合」という条件付き。それ以外の形式は静止画像で出力される。種類を指定しなければChatGPTが選ぶ。静止画像のグラフが欲しいときは、依頼文でそう伝えればよい
- **グラフの操作(Web版)**: グラフ右上の「•••」(Chart options)から「Download as image」でPNG画像を保存できる。「View as table」を選ぶと元の数値の表に切り替わり、「View as chart」でグラフに戻る

### ファイルの保存場所:「ライブラリ」と「Space」

2026年3月に、アップロードしたファイルを会話をまたいで保存し、別の会話で再利用できる「ライブラリ(Library)」が追加された。さらに2026年9月29日に、ページ・ファイル・関連する作業をまとめる「Space」が登場した(Pro・Business・Enterpriseの対象アカウントから提供)。11月20日からはPlus(18歳以上)にも全世界で展開されており、Spaceを使えるアカウントでは**SpaceがLibraryに置き換わる**(Projectsはそのまま別機能として残る)。ファイルそのものを再アップロードする手間は省けるが、**Pythonの実行環境(変数やデータの状態)は新しい会話ごとにリセットされる点は変わらない**。

### 関連する新しい選択肢(2026年12月時点)

- **ChatGPT for Excel / Google Sheets**: ExcelやGoogleスプレッドシートの中でChatGPTを使うアドオン。2026年5月5日に全世界で提供が始まった(Free・Goは利用量が限られる)。ファイルを書き出してアップロードせず、シートの上で直接作業したい場合はこちらが候補になる
- **Data plugin**: 2026年9月10日に追加された、ChatGPT Work・Codexで使うプラグイン(機能拡張)。接続済みの業務データに対して質問し、インタラクティブなダッシュボードやレポートを作れる。プラグインディレクトリから追加し、会話で`@Data`と呼び出す
- **Chat と Work の統合**: 2026年12月14日から、Plus・Pro・Business向けに「チャット」と「Work」のタブを一本化した画面が順次提供されている(Enterpriseはベータで、管理者が対象ロールを選ぶ)。統合後は、推論レベルがMedium以上のモデルであれば、クラウド上でファイルを作成・編集できる(利用量に応じて上限を消費する機能)。2026年12月時点のモデル構成(GPT-6 Sol、GPT-6.2、GPT-6.3 Astraなど)は「[ChatGPTのモデル一覧と使い分け](../part03-ai-chat-tools/chatgpt-model-lineup.md)」を参照

なお、GPTストアにある「Data Analyst」という名前のカスタムGPTは、標準搭載のデータ分析機能とは別物である。混同しないこと。

## 使いどころ・使い分け

| 用途 | ChatGPTのデータ分析 | Excel(関数・ピボット) | BIツール(Tableau、Power BIなど) |
|---|---|---|---|
| 単発の集計・グラフ化 | ◎ 得意。指示するだけで完結 | ○ 手作業で可能だが時間がかかる | △ 準備(接続設定)が必要で単発には不向き |
| 複数ファイルの結合・整形 | ◎ 表記ゆれの吸収や日付形式の統一も自動化しやすい | △ VLOOKUP・パワークエリなど習熟が必要 | ○ ETL機能はあるが設計工数がかかる |
| 統計分析(相関、回帰、検定など) | ◎ コードベースで実行。t検定・回帰・時系列分解まで対応 | △ 分析ツールアドインが必要、操作が煩雑 | △ 専用アドオンや外部ツール連携が必要 |
| 継続的に更新されるダッシュボード | △ ファイルはライブラリ/Spaceに残るが、集計・グラフ作成の指示は会話ごとにやり直し | △ 手動更新が前提 | ◎ 得意分野。自動更新・共有に強い |
| 数百万行級の大規模データ | △ 表形式ファイルは実質50MB程度が目安。大きすぎると完全には分析できない | × 動作が重くなりがち | ◎ 得意分野 |
| 社内の誰もが編集できる形で残す | △ 出力はダウンロードやコピーの形になる | ◎ 使い慣れたファイル形式で共有できる | ○ 権限管理された共有がしやすい |

判断基準はシンプルで、「一回限りの調査・試算・レポート作成」ならChatGPT、「継続的に更新し複数人で見る資料」ならExcelやBIツールに軍配が上がる。ChatGPTでの分析結果をたたき台にして、最終的な資料はExcelやBIツールに落とし込む併用が、実務では現実的である。Excelのファイルを崩さずに作業したいなら、前述の「ChatGPT for Excel」を使う手もある。

もう1つの判断軸は「答えの数字が1つでも間違っていたら困るか」である。困る集計は、必ずファイルを渡してコードで計算させること。ファイルを添付せずに「これとこれの合計は?」と文章だけで聞くと、コードを実行せずに言葉として"それらしい数字"を答えてしまうことがある。

## 実務での使い方

### 基本の操作手順(ChatGPT Webブラウザ版)

※ボタン名はOpenAIヘルプセンターの英語表記。日本語表示の画面では訳語が異なる場合がある。

1. `chatgpt.com` にログインし、チャット入力欄の「+」ボタンからファイルを添付する。対応形式はスプレッドシート(.xls・.xlsx・.csv)、PDF、テキスト・データ系ファイル(.json・.xml・.yaml・.txt・.md)。1回のメッセージで最大20ファイルまで添付できる(2026年2月に10件から拡大)
2. 過去にアップロードしたファイルを使うときは、「+」→「Add from library」(または「Recent files」→「Add from library」)でファイルを選び、「Add to chat」を押す。再アップロードは要らない
3. アップロードすると、行・列をスクロールできるインタラクティブなプレビューが開くことがある。列名や行数がイメージ通りに読み込まれているかを確認してから、日本語で依頼文を入力する(例:「月別・店舗別の売上を集計してグラフにして」)。ツールを選ぶ操作は不要
4. ChatGPTが生成した表・グラフが返ってくる。グラフは「•••」→「Download as image」でPNG保存、元のCSVはプレビューのファイル名の横の「Download」で保存できる。ChatGPTが作ったExcelファイルなどは、メッセージ内のリンクからダウンロードする
5. 「このコードのロジックを説明して」「集計対象を今年度だけに絞って」のように追加で指示すれば、コードを書き直して再実行してくれる

### クラウドストレージのファイルを使う(2026年12月時点)

| 接続先 | 何ができるか | 注意点 |
|---|---|---|
| Google Drive | 接続したアカウントで開けるファイルを、ChatGPTに探させたり扱わせたりできる。Googleドキュメント・スプレッドシート・スライドに対応(2026年3月25日にGoogleのファイル連携が「Google Drive」に一本化) | Workspaceでは管理者がアプリを有効にしたり、操作を承認したりする必要がある場合がある |
| SharePoint / 職場・学校のOneDrive | ファイルの検索・要約・比較ができる。特定ファイル(フォルダは不可)のリンクを貼って読ませることもできる。対応形式は.txt・.pdf・.docx・.pptx・.xlsx・.csvで、1ファイル100MiB(約105MB)まで | **個人のOneDriveには非対応**。Microsoftの権限と組織のMicrosoft Entra(Microsoftのアカウント管理基盤)のポリシーに従う |
| Box・Dropbox・SharePoint(ライブラリ経由) | 2026年9月10日から、Google Driveに加えてこれらもライブラリに接続できるようになった。接続すれば、再アップロードせずにチャットへ追加できる。ファイルは元の保存先とつながったまま | まずWeb版から提供(モバイルは後日)。対象はGo・Plus・Pro・Business・Edu・Healthcare・Enterprise |

**接続の手順**: 画面の「Plugins」(バージョンによっては「Apps」)を開き、「Google Drive」または「SharePoint」を探して接続を選ぶ。使いたいアカウントでサインインし、要求される権限を確認して認可を完了したら、ChatGPTに戻る。2026年7月9日に「App Directory」は「Plugin Directory」に置き換えられたため、古い解説で「アプリ」「コネクタ」と書かれているものは、現在の「Plugins」を指す。どの機能を使えるかは、プラン・地域・ワークスペースの設定によって変わる。

### コピペで使える実例プロンプト(月次売上集計とグラフ化)

```
以下のCSVファイルは、過去2年分の日次売上データです。
列構成: 日付, 店舗名, 商品カテゴリ, 売上金額, 客数

次の作業をお願いします。
1. 店舗×月ごとの売上合計を集計した表を作成する
2. 全店舗合計の月次売上推移を折れ線グラフにする(横軸:年月、縦軸:売上金額)
3. 各店舗の前年同月比(YoY成長率)を計算し、伸び率が高い上位3店舗をコメントで指摘する
4. 集計結果をExcelファイル(.xlsx)としてダウンロードできる形で出力する
```

このように「①集計軸 ②グラフの種類と軸 ③追加の分析観点 ④出力形式」の4点を具体的に指定すると、手戻りが少ない。

### 用途別の実例プロンプト

**複数ファイルの結合・データクリーニング**
```
アップロードした2つのExcelファイルを「顧客ID」列で結合してください。
結合後、値が欠損している行、重複している行があれば件数と内容を教えてください。
```

**比較・異常値の発見**
```
先月と今月の売上データを比較して、前月比の変化率が大きい上位10商品を教えてください。
集計に使ったPythonコードも見せてください。
```

**統計的な検証**
```
アップロードしたデータで、キャンペーン実施店舗と非実施店舗の平均客単価に差があるかをt検定で確認してください。
前提条件(サンプル数・外れ値の有無)と、結果の読み方を専門用語なしで説明してください。
```

**分析結果のアウトプット化**
```
これまでの分析結果を、社内報告用にスライド構成の骨子(章立てと各章の要点)としてまとめてください。
グラフはどのスライドに使うと効果的かも提案してください。
```

### 実務のコツ①: いきなり集計せず「解釈の確認」を先に入れる

列名が曖昧なデータでは、依頼文の最初に「まず列名と各列のデータ型、欠損値の有無を確認し、あなたがどう解釈したかを箇条書きで教えてください」という1ステップを入れる。ChatGPTがどの列を何だと理解したかを集計前に確認でき、誤読による誤集計を防ぎやすくなる。あわせて「金額の単位は円です。日付は yyyy-mm-dd 形式です」のように単位・形式を明示しておくと、解釈のブレが減る。ヘルプセンターも、データは「1行に1レコード」とし、途中に空の行・列を挟まない形に整えることを勧めている。

### 実務のコツ②: 日本語グラフの文字化け(豆腐化)対策

ChatGPTのグラフ生成環境(Pythonで描く静止画像)には標準で日本語フォントが入っていないため、日本語ラベルが「豆腐(□□□)」に化けることがある。対策は、Google Fontsなどで配布されている「Noto Sans JP」のフォントファイル(.ttf)をアップロードし、「アップロードした日本語フォントを使ってグラフを描画してください」と明示的に指示すること。カスタムGPTを作る場合は、フォントファイルを「知識」に登録し、指示文に「グラフは常にこのフォントを使うこと」と書いておけば毎回アップロードしなくて済む。急ぎの場合は「グラフのラベルは英語にしてください」と頼むのが最も手軽。

### ツール横断の対応関係

| 概念 | ChatGPT | Gemini(Google) | Copilot(Excel) | Claude(Anthropic) |
|---|---|---|---|---|
| 機能名 | データ分析(旧Advanced Data Analysis / Code Interpreter)。シート内で使う「ChatGPT for Excel / Google Sheets」もある | Gemini in Google Sheets(サイドパネル対話・`=AI()`関数) | Copilot in Excel のPythonによる高度な分析 | 分析ツール(code execution)。Excel文書に組み込む「Claude for Excel」という別機能もある |
| 起動方法 | ファイルを添付して質問するだけで自動起動 | Sheetsを開き右上のスパークルアイコンからサイドパネルを開く、またはセルに`=AI()`と入力 | Excelのリボンから「Copilot」を開き、チャットでPythonによる分析を依頼 | claude.aiにCSV/Excelを添付して依頼(.xlsxの添付には設定でコード実行とファイル作成の有効化が必要) |
| 前提プラン | Free(アップロードは1日3件まで)/ Go・Plus・Pro・Business・Enterprise | Google Workspace + Gemini機能 | Microsoft 365 Copilotライセンス | Free / Pro / Team / Enterprise |
| 強み | ファイル形式を選ばず使い捨ての分析に強い。表は実質50MB程度が目安 | シート自体をライブ編集でき、アップロード不要 | Excelファイルそのものを直接編集し、社内フォーマットを崩さない | チャットへの添付は1ファイル500MB・1チャット20ファイルまで(Projectsのファイルは1件30MB) |

※ChatGPT・Claude列は2026年12月時点で各社ヘルプセンターを確認。Gemini・Copilot列は2026年7月時点の情報。

### アップロード上限・保存容量の目安(2026年12月時点)

**1ファイルあたりの上限**

| 種類 | 上限 |
|---|---|
| 文書・プレゼンテーション | 512MB(テキスト・文書は1ファイル200万トークンまで。トークン=AIが処理するテキストの単位。表計算ファイルには適用されない) |
| スプレッドシート・CSV | 約50MB(1行あたりのデータ量によって変わる) |
| 画像 | 20MB |
| 音声 | 512MB |

**件数・頻度の上限**

- 1回のメッセージで添付できるのは最大20ファイル
- アップロードは全体で3時間あたり80ファイルまで。**Freeは1日3ファイルまで**。混雑時はOpenAIがこれらを引き下げることがある
- カスタムGPTの「知識」は最大20ファイル。Projectsのファイル数はFree 5件、Go・Plus 25件、Edu・Pro・Business・Enterprise 40件
- 1回の会話で扱えるファイル数は、アップロードの種類・モデル・プラン・ワークスペースの設定によって変わる(固定の数値は公表されていない)

**ライブラリ(Space)の保存容量**

| プラン | 容量 |
|---|---|
| Free | 512MB |
| Go | 4GB |
| Plus・Business | 20GB |
| Enterprise・Edu・ChatGPT for Healthcare | 1ユーザーあたり25GB |
| Pro | 100GB |

使用量は「設定 → Storage」で確認できる。容量とアップロード頻度の上限は別枠で、ファイルを削除しても頻度の上限はリセットされない。データ分析はFree(上記の制限付き)からGo・Plus・Pro・Business(旧Team)・Enterpriseまで使えるが、利用できる形式や機能はモデル・プラン・ワークスペースの設定によって変わる。日常的に使うなら有料プランが前提になる。Business/Enterpriseでは組織のデータガバナンス設定が優先される。プランごとの料金・機能差は[ChatGPTのプラン比較](../part03-ai-chat-tools/chatgpt-plan-comparison.md)を参照。

## 注意点・よくある誤解

- **出力された数字を鵜呑みにしない**: コードを実行して集計するので単純な計算ミスは起きにくい。それでも「集計軸の解釈違い」(例:年度の区切りのずれ、重複データの二重カウント)は起こり得る。エラーが出ないまま、意図と違う条件で集計した結果を「正しい答え」として返してくることもある。生成されたPythonコードを確認して意図どおりの条件で集計しているかを見る。重要な数値は、一部を手元のExcelやSQLの結果と突き合わせて検算する習慣をつけるとよい
- **大きすぎる・複雑すぎるファイルは完全には分析できない**: ヘルプセンター自身が、ファイルが大きすぎたり複雑すぎたりすると完全には分析できない場合があると注意している。表形式ファイルの目安は約50MB。「全行を対象に計算しましたか」と聞き返す、集計前の行数を確認させる、といった方法で確かめると安全。数十万行を超えるデータは、事前にSQL/BigQueryなどで集計・絞り込みをしてから渡すか、必要な列・期間だけに分割して渡す
- **サンドボックスにインターネット接続はない**: 実行環境は外部ネットワークから遮断されている。最新の株価をAPIで取得する、社内データベースに直接クエリする、Webサイトをスクレイピングするといった処理はできない。クラウドストレージのファイルは、前述のPlugins・ライブラリ連携で渡す
- **ファイルは残っても、分析の続きはできない**: ライブラリ/Spaceのおかげで、アップロードしたファイルそのものは会話が終わっても残り、別の会話から呼び出せる。ただし、Pythonの実行環境(それまでに計算した変数やコードの状態)は会話ごとにリセットされる。Excelのように「ファイルを開けば集計の続きから」とはいかず、新しい会話では集計・グラフ化の指示を最初からやり直す必要がある。生成されたファイルのダウンロードリンクは時間が経つと切れることがあるため、重要な出力はその場でダウンロードしておく
- **チャットを消してもファイルは消えない(逆も同じ)**: ライブラリ/Spaceに保存されたファイルは、会話とは別に保持される。チャットを削除しても保存済みファイルは消えず、ファイルを削除してもチャットは消えない。機密データを分析した後は、両方を削除する。削除したファイルはゴミ箱に移り、30日以内なら復元できる(ワークスペースの保持ポリシーで短くなる場合がある)。OpenAIは削除から30日以内に完全削除を予定している(一部例外あり)。Enterprise・Edu・Healthcareでは、保存ファイルはワークスペースの保持ポリシーに従う
- **機密情報の扱いに注意**: 個人情報や社外秘の数値を含むデータをアップロードする前に、会社のルールとプランを確認する。Business・Enterprise・Eduの入出力は、デフォルトでモデルの改善に使われない。個人向けプランでは、アカウントメニュー → 設定 →「データコントロール」で「すべての人のためにモデルを改善する(Improve the model for everyone)」をオフにすれば、会話をモデルの改善に使わせない設定にできる。ただし、回答に👍/👎のフィードバックを送ると、その会話全体が学習に使われる可能性がある。第三者のサービスに機微情報を送ること自体のリスクも残るため、氏名・取引先名などはダミー値に置き換えるか列を削除し、匿名化してから渡すのが原則(設定の詳細は[ChatGPTの初期設定とデータ利用のオプトアウト](../part03-ai-chat-tools/chatgpt-initial-setup-and-opt-out.md)を参照)
- **元データが汚いと結果も崩れる**: セル結合、複数行の見出し、日付フォーマットの不統一があると、集計の土台からズレる。渡す前にデータを整えるコツは「[AIが扱いやすいデータ形式](./ai-friendly-data-formats.md)」を参照
- **継続利用が前提の資料には向かない**: 毎週更新するようなダッシュボードでは、ファイルの再アップロードは不要になったものの、集計・グラフ化の指示は会話ごとにやり直しになり、自動更新もされない。BIツールやExcelの自動更新機能に任せた方がよい。インタラクティブ表示になるのは棒・円・散布図・折れ線の4種類だけで、それ以外は静止画像になる。社外向け資料に使う場合は、色・凡例・タイトルを追加で指示するか、出力後に他のツールで整える

## 最初の一歩

手元にある売上や経費のCSV・Excelファイルを1つ用意し、ChatGPTの入力欄にアップロードして「月次で集計してグラフにして」と頼んでみる。続けて「集計に使ったPythonコードも見せて」と頼み、集計ロジックが意図どおりかを確認してみるとよい。

## 関連トピック

- [AIが扱いやすいデータ形式](./ai-friendly-data-formats.md)
- [ChatGPTのプラン比較](../part03-ai-chat-tools/chatgpt-plan-comparison.md)
- [ChatGPTのモデル一覧と使い分け](../part03-ai-chat-tools/chatgpt-model-lineup.md)
- [ChatGPTの初期設定とデータ利用のオプトアウト](../part03-ai-chat-tools/chatgpt-initial-setup-and-opt-out.md)

## 更新履歴

### 2026-12-18: アップロード上限・インタラクティブ表/グラフ・ライブラリ/Space・クラウド連携・データ保持を最新化
- **内容**: ヘルプセンターの現行記載に合わせて、対応形式、1メッセージ20ファイル、Free 1日3件、Projects・GPTの件数上限、ライブラリ容量(Free 512MB、Enterprise系25GB/人を追加)、グラフ12種とインタラクティブ4種、「Chart options」の操作、表の範囲選択を更新した。Space(Libraryの後継)、Plugins経由のGoogle Drive・SharePoint連携(個人OneDriveは非対応)とBox・Dropboxのライブラリ連携、ChatGPT for Excel/Sheets、Data plugin、Chat/Work統合、チャットとファイルの保持が別である点を追記した。GPT-5.6世代のモデル説明・Go価格・Pro無制限・グラフ色変更・Claudeの「1件30MB」など古い/未確認の記述は削除・修正した
- **出典**: [Data analysis with ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt)
- **出典**: [Extracting Insights with ChatGPT Data Analysis | OpenAI Help Center](https://help.openai.com/en/articles/9213685-extracting-insights-with-chatgpt-data-analysis)
- **出典**: [File Uploads FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8555545-file-uploads-faq)
- **出典**: [File storage and Library in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001052-file-storage-and-library-in-chatgpt)
- **出典**: [ChatGPT — Release Notes | OpenAI Help Center](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- **出典**: [Google Drive app and setup in ChatGPT | OpenAI Help Center](https://help.openai.com/articles/10929079)
- **出典**: [SharePoint app and setup in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/12143177)
- **出典**: [How your data is used to improve model performance | OpenAI Help Center](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance)
- **出典**: [Upload files to Claude | Claude Help Center](https://support.claude.com/en/articles/8241126-upload-files-to-claude)

### 2026-08-15: インタラクティブチャート・GPT-5.6の8月更新・ChatGPT Go価格を反映して最新化
- **内容**: 2026年6月に追加された、棒・折れ線・円・散布図をホバーや色変更(プリセット/hexコード)ができる「インタラクティブチャート」に切り替えられる機能を反映し、グラフ出力に関する記述を更新した。あわせて、8月6日にPlus・Pro向けに行われたGPT-5.6 Solの更新(応答の思考量を選べるthoughtスライダー、事実誤りの削減)と無料・GoプランのデフォルトモデルがLunaになった点、ChatGPT Goの日本円建て価格が2026年1月30日以降1,400円に固定された点を反映した。ファイルアップロード操作の説明を、現行UIの「+」ボタン起点の手順に更新した
- **出典**: [Improving GPT‑5.6 Sol in ChatGPT—and expanding access to GPT-5.6 Luna for free users | OpenAI](https://openai.com/index/improving-gpt-5-6-sol-in-chatgpt/)
- **出典**: [OpenAI updating ChatGPT with a smarter GPT-5.6 Sol and unlimited free chats | 9to5Mac](https://9to5mac.com/2026/08/06/openai-updating-chatgpt-with-a-smarter-gpt-5-6-sol-and-unlimited-free-chats/)
- **出典**: [Extracting Insights with ChatGPT Data Analysis | OpenAI Help Center](https://help.openai.com/en/articles/9213685-extracting-insights-with-chatgpt-data-analysis)
- **出典**: [ChatGPT料金一覧｜Plus 3,000円・Go 1,400円・Pro 16,800円【2026年8月最新】 | AI革命株式会社メディア](https://ai-revolution.co.jp/media/chatgpt-pricing/)

### 2026-07-21: ファイル「ライブラリ」機能の追加とGPT-5.6・ChatGPT Goを踏まえて最新化
- **内容**: 2026年3月に追加された、アップロード・生成ファイルを会話をまたいで保存・再利用できる「ライブラリ」機能(プラン別の保存容量、削除後30日で完全消去、Free/Goへの拡大)を反映し、「セッションは保存されない」としていた記述をファイルは残るが分析の実行状態はリセットされるという正確な内容に書き換えた。あわせて主力モデルがGPT-5.6系に進んだことと、低価格プラン「ChatGPT Go」(月額1,500円程度)でもデータ分析機能が使える点を追記した
- **出典**: [File storage and Library in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001052-file-storage-and-library-in-chatgpt)、[ChatGPT Library Gives Paid Users Persistent File Storage | Winbuzzer](https://winbuzzer.com/2026/03/26/openai-chatgpt-library-persistent-file-storage-paid-users-xcxwbn/)、[Introducing ChatGPT Go | OpenAI](https://openai.com/index/introducing-chatgpt-go/)、[What is ChatGPT Go? | OpenAI Help Center](https://help.openai.com/en/articles/11989085-what-is-chatgpt-go)、[OpenAI Announces ChatGPT Work and GPT-5.6 | Thurrott](https://www.thurrott.com/a-i/openai-a-i/338707/openai-announces-chatgpt-work-and-gpt-5-6)

### 2026-07-06: 重複ページの統合
- **内容**: chatgpt-data-analysis-feature.md / chatgpt-data-analysis.md / chatgpt-data-analyst.md を本ページに統合。サンドボックスのネット非接続・ステートフルなJupyter環境、「解釈の確認」を先に入れるプロンプト術、日本語グラフの豆腐化対策(Noto Sans JPアップロード)、用途別プロンプト例、Claudeとの対応関係、学習オプトアウト設定の場所、Data AnalystカスタムGPTとの混同注意を追記
- **出典**: [Improvements to data analysis in ChatGPT | OpenAI](https://openai.com/index/improvements-to-data-analysis-in-chatgpt/)
- **出典**: [豆腐文字(□□□)を解消！ChatGPTで日本語が崩れないグラフを作る方法 | Qiita](https://qiita.com/rrwatanabe/items/a37a866b9b1469134990)
- **出典**: [Create and edit files with Claude | Claude Help Center](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)
- **出典**: [Claude AI Spreadsheet Uploading | Datastudios](https://www.datastudios.org/post/claude-ai-spreadsheet-uploading-excel-and-csv-file-support-data-analysis-features-formula-handlin)
- **出典**: [ChatGPT file upload sizes explained across all plans | Datastudios](https://www.datastudios.org/post/chatgpt-file-upload-sizes-explained-across-all-plans)
- **出典**: [ChatGPT's Code Interpreter is now Advanced Data Analysis | Pluralsight](https://www.pluralsight.com/resources/blog/ai-and-data/ChatGPT-Advanced-Data-Analytics)

### 2026-07-05: 初版執筆
- **内容**: ChatGPTのデータ分析機能(旧Code Interpreter / Advanced Data Analysis)について、2026年時点の名称・使い方・ファイルアップロード上限・対応プラン・Gemini/Copilotとの対応関係をまとめた
- **出典**: [File Uploads FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8555545-file-uploads-faq)
- **出典**: [Data analysis with ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt)
- **出典**: [ChatGPT Plans | Free, Go, Plus, Pro, Business, and Enterprise](https://chatgpt.com/pricing/)
- **出典**: [Gemini in Google Sheets | Google Workspace](https://workspace.google.com/resources/spreadsheet-ai/)
- **出典**: [Get advanced data analysis using Copilot in Excel App Skills | Microsoft Support](https://support.microsoft.com/en-gb/office/get-advanced-data-analysis-using-copilot-in-excel-app-skills-364e4ae9-9343-4d56-952a-5f62b0f70db6)
- **出典**: [What's New in Excel (April 2026) | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/excelblog/whats-new-in-excel-april-2026/4502696)
- **出典**: [【2026年最新】ChatGPT Advanced Data Analysis(コードインタープリター)完全ガイド | AI PICKS マガジン](https://aipicks.jp/mag/chatgpt-advanced-data-analysis-guide-2026)
