---
title: Google Geminiの基本
part: 3
chapter: 第5章 主要ツール各論
tags: [Gemini, Google, スキル, Gem, NotebookLM, Gemini Notebook, Gemini 4, Gemini Helium, Gemini Task, Nano Banana 3]
created: 2026-07-04
updated: 2026-12-28
---

# Google Geminiの基本

## これは何か

Google Geminiは、ChatGPTと並ぶ代表的な生成AIだが、モデルの世代や周辺機能(スキル〔旧Gem〕、NotebookLM改め「Gemini Notebook」、旧Gemini Spark改め「Task」)の呼び方がGoogle独自で分かりにくい。しかも2026年秋には、それまでの「Gemini 3.x Flash/Pro」という命名をやめて、元素名で呼ぶ**Gemini 4ファミリー(Hydrogen・Neon・Carbonなど)**へ一気に世代交代し、12月には普段使い向けの新モデル**Gemini Helium**も加わった。さらにカスタムAIの「Gem」は後継の**「スキル」**へ置き換わり、個人アカウントではもう使えない。以前Geminiを触ったことがある人ほど「Proはどこへ行った?」「Gemが消えた」と戸惑いやすい。ここではGeminiのラインナップと周辺機能の関係を、2026年12月時点の最新状態で整理する。

## 仕組み・背景

### モデルのラインナップ(2026年12月時点)

Gemini 4は2026年9月30日に最初のモデル「Argon」が発表され(当初は一部のサイバーセキュリティパートナー向け)、11月に上位・普及版・中位のモデルが相次いで投入された。12月18日には、さらに速く低コストな普段使い向けモデル「Gemini Helium」が公開され、Geminiアプリにも順次展開されている。Geminiアプリのモデル選択メニューでは、モデル名ではなく用途名で表示される点に注意する。

| モデル | 位置づけ | Geminiアプリでの表示と対象プラン(2026年12月時点) | API価格(100万トークンあたり、2026年12月時点) |
|---|---|---|---|
| **Gemini Helium**(2026年12月18日) | 速度とコストを重視した普段使い・エージェント処理向けモデル。Googleは「Gemini Hydrogenと比べて性能が高く、遅延とコストが小さい」と説明し、新しい「Gemini agent」の既定モデルにもなっている | 「Everyday help」(Google公式のプランページはPlusのモデルを「Gemini Helium」と記載)。Plus・Pro・Ultraはメニューから選べる。無料版は自動選択で適していると判断されたときだけ使われる | 入力$1.50/出力$7.50、コンテキスト窓100万トークン |
| Gemini 4 Hydrogen(2026年11月12日) | Heliumの1つ前の普段使い向けモデル。Flash系の後継にあたる | 「Everyday help」に割り当てられていたが、2026年12月18日から順次Heliumへ置き換え | 入力$1.50/出力$7.50 |
| **Gemini 4 Neon**(2026年11月18日) | HeliumとCarbonの中間。複雑なコーディング・分析・ナレッジワーク向けの主力 | 「Deeper analysis」。Google AI Pro・Ultra | 入力$3/出力$15、コンテキスト窓100万トークン |
| **Gemini 4 Carbon**(2026年11月10日にアプリ提供開始) | 最上位。最も難しい多段階の調査・コーディング・法務/金融などの高精度業務向け | 「Code & complex work」。Google AI Ultra | 入力$4/出力$20(2026年11月30日までの導入価格$2/$10は終了) |
| Gemini 4 Argon(2026年9月30日発表) | ファミリー最初のモデル。コード・分析向け | 一時はPro以上で提供されたが、アプリではNeonに置き換えられた | (本ページでは扱わない) |

なお、Googleのプランページでは「Gemini Neon」「Gemini Carbon」のように「4」を省いた表記も使われ始めている(API上の名称は「Gemini 4 Neon」「Gemini 4 Carbon」のまま)。同じモデルを指しているので、社内資料では両方の表記で検索できるようにしておくとよい。

あわせて、長くフラッグシップだった**Gemini 3.1 ProはGeminiアプリから外れた**。次期モデルとして予告されていた「Gemini 3.5 Pro」は、Googleの広報担当者が「リリース計画を取りやめた」と説明しており(ロイター報道、2026年10月)、今後出てくることはない。ネット上の「3.5 Proの使い方」といった記事は古い情報として扱ってよい。

### 無料版は「自動選択」に一本化

2026年10月9日から、有料プランなしのGeminiアプリでは**手動でのモデル切り替えができなくなり、「Auto(自動選択)」だけ**になった。Googleの説明では、多くのプロンプトは最速のFlash-Liteで処理され、深い推論が必要なものだけが上位モデルに回される(Gemini Heliumも、自動選択で適していると判断されたときに使われる)。自動選択をオフにすると、無料版ではすべての応答がFlash-Liteになる。あわせて推論の深さを「低・中・高」の3段階で選べるようになった(高いほど利用枠を多く消費する)。つまり**無料版で上位モデルを確実に使う方法はない**。精度が必要な業務で使うなら、有料プランが前提になる。

### 画像生成はNano Banana 3に

画像生成は「Nano Banana」シリーズという名称で展開されている。2026年12月8日には最新の**「Nano Banana 3」**がGeminiアプリに投入され、画像の作成・編集画面も gemini.google.com/images に作り直された(順次展開)。18歳以上のすべてのGeminiユーザーが使え、利用上限はプランによって異なる。一度に作れる枚数は無料版が最大4枚、Google AI Pro・Ultraが最大10枚。主な特徴は次のとおり。

- **部分編集**: 画像の中の個々の物体をGeminiが認識し、他を変えずにその部分だけを調整・スタイル変更・リサイズ・消去できる
- **透過背景**: ステッカー・アイコン・デザイン素材向けに背景透過の画像を生成できる
- **カスタムスタイル**: 参考画像のアップロードや色・フォントの保存で自社用のスタイルを作り、プロンプトで「@mybrand」のようにタグ付けすると自動で適用される。スタイルは他の人と共有もできる

それ以前は、既定の「Nano Banana 2」(高速・低コスト重視)と高精度な文字入れ向けの「Nano Banana Pro」の2段構成だった。過去の解説記事にはこの2モデルの名前が多く残っている。

### 自律実行エージェント「Task」

Geminiアプリには自律実行エージェントも組み込まれている。2026年5月に「Gemini Spark」として発表された機能は、10月に**「Task」へ改称されて通常のチャット画面に統合**され、入力欄付近の「Chat/Task」の切り替えで呼び出す形になった(公式リリースノートでは「Tasks in Gemini」と表記)。Gmail・Googleカレンダー・ドキュメント・スプレッドシートなどを横断して作業を進め、送信・購入などの前には必ず確認を求める。2026年11月17日から、日本・米国・インド・カナダ・オーストラリア・韓国では有料プランなしでも使えるようになった(上位プランほど利用上限が大きい)。詳細は[Gemini Task(旧Gemini Spark)の基本](gemini-spark-basics.md)を参照。

なお2026年12月14日には、Taskとは別に、1つの会話の中で複数の仕事を並行して任せたり、毎朝のブリーフィングを受け取ったりできる新しい**「Gemini agent」**(左メニューの「Agent」から開く)が発表された。ただし提供開始時の対象は米国・カナダ・オーストラリア・韓国の個人アカウント(18歳以上)で、**2026年12月時点で日本は対象に入っていない**。

### デスクトップアプリ(Mac・Windows)でできること

2026年12月15日の更新で、パソコン版アプリの役割が大きくなった。日本で使えるものと使えないものが混ざっているので、分けて押さえる([Google公式のリリースノート](https://gemini.google/release-notes/))。

| 機能 | できること | 日本での利用(2026年12月時点) |
|---|---|---|
| コンピュータ操作(Mac) | 手元のファイル・デスクトップアプリ・Webをまたぐ作業をGeminiが代わりに操作する。操作してよいアプリは自分で選び、途中で止められる。重要な操作の前には確認が入る | 無料版を含む個人アカウント(18歳以上)で利用可。ただし**対応言語は英語** |
| ファイル作成(Mac) | Word・Excel・PowerPoint・PDFなどの形式で作り、チャットの横に開いて確認する | チャットからの作成は全世界に順次展開 |
| フォルダの接続(Mac・Windows) | 選んだフォルダの中身をTaskで扱う。Windows版は隔離された環境で動き、自動でバックアップを取る | 個人アカウント(18歳以上)。欧州などを除く |
| ミニチャット・ウィンドウ共有(Windows) | `Alt+G` で小さなチャットを開き、開いている画面を見せて質問する | 全世界に順次展開。Workspaceアカウントも対象 |
| Appleのメール・メモ・リマインダーなどとの連携(Mac) | メモを予定に変える、メールの下書きを作るなど | **対象外**(米国の英語のみ) |

会社のパソコンで試す場合は、コンピュータ操作とフォルダの接続が「個人アカウント向け」である点に注意する。業務ファイルを個人アカウントのAIに渡すことになるため、社内ルールの確認が先になる。

### Gemは「スキル」へ移行済み

ChatGPTのGPTsに相当するカスタムAI機能「Gem」は、後継の**「スキル(skills)」**へ置き換わった。Googleの公式ヘルプが示す日程は次のとおり(2026年12月時点)。

| アカウントの種類 | Gemの扱い |
|---|---|
| 個人のGoogleアカウント(18歳以上) | **2026年11月17日**にGemがスキルへ移行し読み取り専用に(閲覧のみ。使う・編集する・新規作成するのは不可)。**2026年12月17日**にGeminiアプリから削除(公式ヘルプの予定日) |
| 個人のGoogleアカウント(18歳未満) | 後日移行(日程は未発表) |
| Workspace(Business・Enterprise・Non-Profit) | **2027年3月**に移行(それまではGemを使える) |
| Workspace(教育機関向け) | **2027年6月**に移行 |

スキルも中身は「名前・説明・指示+任意のファイル」で、Gemと同じく前提説明を毎回繰り返す手間を省くための仕組みだが、**専用チャットを開くのではなく、どのチャットでも入力欄から「/」(または「@」)でスキル名を選んで呼び出す**か、Geminiが関係ありと判断したときに自動で適用される。1つのチャットで複数のスキルを併用でき、他のプラットフォームで作った`SKILL.md`形式のスキルも取り込める。作り方・移行の点検手順は[Gem(Geminiのカスタムボット機能)の基本](../part06-custom-ai/gemini-gem-feature.md)を参照。

### 名称変更が多いことを前提にする

モデル・製品名の世代交代は非常に速く、2026年7月には音声・文書系ツールの「NotebookLM」が「Gemini Notebook」に、10月には「Gemini Spark」が「Task」に改称され、11〜12月には「Gem」が「スキル」に置き換わるなど、名前自体が変わることもある。記事や社内資料に具体的なモデル名・製品名を書く場合は、必ず[Google公式のGeminiリリースノート](https://gemini.google/release-notes/)で最新の呼称を確認することを推奨する。

## 使いどころ・使い分け

| 用途 | 向いているモデル・機能(2026年12月時点) |
|---|---|
| 簡単な質問・チャット | 自動選択(無料版はこれのみ)/有料版は「Everyday help」(Gemini Helium) |
| 複雑な分析・資料作成・コーディング | 「Deeper analysis」(Gemini 4 Neon、Pro以上) |
| 最難関の調査・高精度が求められる専門業務 | 「Code & complex work」(Gemini 4 Carbon、Ultra限定) |
| 画像の生成・部分修正、ブランドの統一感を保った素材づくり | Nano Banana 3(カスタムスタイルを「@スタイル名」で適用) |
| 毎回同じ前提・手順で頼む定型業務(議事録の要約、メールの校閲など) | スキル(旧Gem。Workspaceアカウントは2027年3月までGemも利用可) |
| メール・カレンダー・資料をまたいだ作業を丸ごと任せたい | Task(旧Gemini Spark。日本では有料プランなしでも利用可) |
| 開いている画面を見せながらすぐ質問したい(Windows) | デスクトップアプリのミニチャット(`Alt+G`) |
| 手元の資料だけを根拠に正確に調べたい | Gemini Notebook(旧NotebookLM) |
| 幅広い一般知識も使って発想を広げたい | Geminiアプリ本体 |

GeminiアプリとGemini Notebook(旧NotebookLM)の使い分けが特によく混同される。**Geminiアプリは「外の世界の知識」も使う汎用AI**であるのに対し、**Gemini Notebookは「ユーザーが渡した資料だけ」を根拠に回答するリサーチ特化ツール**という違いがある。手元の資料から正確に情報を引き出したいならGemini Notebook、既存資料を踏まえつつ新しいアイデアを広げたいならGeminiアプリ、という選び方になる。なお2026年4月以降はGeminiアプリのサイドバーに「Notebooks」セクションが新設され、Geminiアプリを離れずにノートブックの作成・参照ができるようになっているため、両者はほぼシームレスに行き来できる。

## 実務での使い方

### 個人向けプラン(2026年12月時点の目安)

月額は2026年5〜6月に公表された日本の価格(Plusは6月の値下げ後)、各プランで使えるモデル・コンテキスト窓・利用上限は2026年12月時点のGoogle公式プランページ・ヘルプの記載にもとづく。

| プラン | 月額目安(日本) | 特徴 |
|---|---|---|
| 無料 | ¥0 | モデルは自動選択のみ(多くはFlash-Lite)。コンテキスト窓3.2万トークン。Task(旧Spark)も日本では利用可。Nano Banana 3は一度に最大4枚 |
| Google AI Plus | ¥725(2026年6月に¥1,200から値下げ) | ストレージ400GB。Gemini Heliumをメニューから選択可、コンテキスト窓12.8万トークン、利用上限は標準の2倍。Deep Research、Taskの利用枠拡大 |
| Google AI Pro | ¥2,900 | ストレージ5TB。GeminiアプリでGemini 4 Neonが使える、コンテキスト窓100万トークン、利用上限は標準の4倍。Deep Research・Taskの利用枠拡大、エージェント型IDE「Antigravity」など |
| Google AI Ultra(5x) | ¥14,500(月払いのみ) | ストレージ20TB。Gemini 4 Carbon、利用上限はProの5倍、Taskの上限引き上げ |
| Google AI Ultra(20x) | ¥32,000 | ストレージ30TB。利用上限はProの20倍 |

利用上限は「機能ごとの回数」ではなく**計算量(コンピューティング量)ベース**で、5時間ごとにリセットされ、さらに週単位の上限がある。画像・動画などのメディア生成やDeep Researchは多くの利用枠を消費し、特に動画が最も重い。有料プランで上限に達しても、Flash-Liteでは引き続き会話できる(2026年12月時点のGoogle公式ヘルプ)。

Ultraは以前は単一プラン(月額36,400円)だったが、2026年5月にエントリー帯(5x)と最上位帯(20x)の2階層に再編され、最上位帯はむしろ値下げされた。料金は今後も変更される可能性が高いため、契約前に必ず[Google公式のプランページ](https://one.google.com/about/google-ai-plans/)で最新の金額を確認すること。なお、Gemini APIを自社システムやノーコードツールから従量課金で呼び出す場合の料金は、これらの個人向けサブスクとは別契約になる。詳しくは[Google Gemini APIの基本](../part09-api-development/google-gemini-api-basics.md)を参照。

### スキル(旧Gem)で定型業務を登録する

個人アカウントでは2026年11月17日以降Gemを使えないため、**新しく作るのも、旧Gemを使い続けるのも「スキル」**になる。旧Gemはスキルへ自動移行されているが、100MBを超えていたGemは大きいファイルから外される、旧Office形式(.doc/.xls/.ppt)・音声・動画・圧縮ファイルは移行されない、といった制約があるため、移行後に一度点検しておく。

スキルを作る手順の目安(Web版、2026年12月時点):
1. gemini.google.com を開き、サイドバーの「カスタマイズ」(見当たらなければ「その他」→「カスタマイズ」)をクリック
2. 上部の「スキル」を開き、「作成」をクリック
3. 「Geminiで作成」(目的を伝えて下書きを作らせる)か「手動で作成」を選び、名前・説明・指示を入力する(必要ならファイルを追加)
4. 上部の「作成」で保存し、新しいチャットで「/」(または「@」)からスキルを呼び出して試す

Geminiは**スキルの名前と説明だけ**を見て自動適用するかを判断するため、説明は「何をするか1〜2文+Use when(こういうときに使う)」の形で場面を絞って書くと効きやすい。会社・学校のWorkspaceアカウントは2027年3月(教育機関は6月)まではGemを使えるが、新しく作るならスキルで作るのが基本。コピペで使えるスキルの記入例や管理者向けの設定は[Gem(Geminiのカスタムボット機能)の基本](../part06-custom-ai/gemini-gem-feature.md)にまとめている。

### Gemini Notebook(旧NotebookLM)

2026年7月16日、Googleは長らく「NotebookLM」の名称で提供してきたリサーチツールを「Gemini Notebook」に改称した。スタンドアロンのツールとして存続しつつ、Geminiアプリ・Google検索(AIモード)との連携が強化されている。同時に、各ノートブックに専用の「セキュアなクラウドコンピュータ」が付与され、アップロードした資料をもとにコードを書いて実行し、複雑なデータ分析まで行えるようになった。手元の資料を読み込ませて質問すると、根拠となる該当箇所を示しながら回答してくれる点は従来どおり。

2026年12月には、Google AIの有料プラン加入者向けにチャットの推論モデルがGemini 4世代に切り替わり、Googleは自社評価で回答の誤り(ハルシネーション)が大きく減ったと説明している。あわせて、**チャットでのWeb検索を完全にオフにするスイッチ**が全ユーザーに提供された。Web検索をオンにしていても、Gemini Notebookが検索するのは利用者が明示的に指示したときだけである。社内資料だけを根拠に答えさせたい業務では、このスイッチをオフにしておくと安心できる(2026年12月時点の公式ブログでは notebook.google からの利用を案内)。

利用上限の仕組みも2026年9月2日から変更されている。従来は「動画解説」「音声解説」「インフォグラフィック」など機能ごとに1日単位で上限が決まっていたが、Geminiアプリと同じ「コンピューティング量に基づく上限」に一本化され、上限のリセット間隔も24時間から5時間へ大幅に短縮された。あわせて、動画解説のように負荷の高いタスクの実行時間を指定できるスケジュール機能も追加されている。

### 法人向け(Google Workspace・Gemini Team・Gemini Enterprise)

会社でGeminiを使う入口は、2026年12月時点で3つある。以前は「会社で使うならWorkspaceを契約する」がほぼ唯一の答えだったが、2026年12月9日に、Workspaceを契約していなくても申し込める**「Gemini Team」**が始まった。

| 入口 | こういう会社に向く | 料金(1席・月あたり) |
|---|---|---|
| Google Workspaceに含まれるGemini | すでにGmail・Googleドキュメントで仕事をしている | Workspaceの料金に含まれる(追加費用なし) |
| Gemini Team(200席まで) | Microsoft 365など別の環境を使っていて、Geminiだけ会社で契約したい | Standard: 年払い$20/月払い$25、Premium: 年払い$100/月払い$125(Standardの5倍の利用量) |
| Gemini Enterprise(席数の上限なし) | 利用枠を組織全体で共有したい、データの保存地域を指定したい | 年払い$30から/月払い$35(営業窓口への問い合わせ) |

Gemini Teamは、会社のデータを既定でAIの学習や広告に使わない。Microsoft 365・Google Workspace・Slack・GitHubなどにつなげ、Geminiに加えてClaudeのモデルも選べる。ただしGemini agent・Antigravity・他社モデルは、**オンラインで申し込んだ場合にだけ使える**([Google公式のプランページ](https://gemini.google/subscriptions/))。ChatGPT BusinessやClaude Teamとの比較は[主要AIチャットツールのプラン・料金・モデル横断比較](ai-chat-tools-plan-model-comparison.md)を参照。

#### Google Workspaceに含まれるGemini

GmailやGoogleドキュメント、スプレッドシート、Meetなど業務ツール群にGeminiが統合されており、Business Starterプラン(月額目安800〜950円/ユーザー)からも標準で利用できる(上位プランほど利用できる範囲が広がる)。ただしBusiness Starterで使えるのはGmailのサイドパネルでの文章作成支援など限定的な範囲にとどまり、大量の資料を読み込ませる用途には向かない。Microsoft 365のCopilotのように追加課金が必要な構成ではなく、対象プランであれば追加費用なしでGemini機能が使える点が特徴。

Workspace側の2026年12月時点の主な変更点は次の2つ。

- **Gemini Heliumの提供**: Workspaceでも、GeminiアプリとDocs・Sheets・Slides・Apps Scriptの一部機能でGemini Heliumの提供が始まった(順次展開)
- **Business向けの「Gemini for business」**: Business Starter・Standard・Plusで、Gemini agentを含む新しいWeb・モバイル体験の提供が始まった。新規契約の組織は2026年12月11日から順次(2027年1月にかけて拡大)、既存の組織は**管理者のオプトイン**により12月16日から利用できる(オプトインするまでは無効のまま)。オプトインしても従来のGeminiアプリ・過去のチャット・Gemはそのまま残る。コネクタ・利用量・支出上限などは管理コンソール gemini.admin.google.com で管理し、他社モデルや前払いの従量課金クレジットは既定でオフ。なお提供開始時点ではGoogle Vault・データリージョン・セルフサービスのGoogleテイクアウトは対象外のため、監査・データ保管の要件がある組織は情報システム部門で確認してからオプトインする

## 注意点・よくある誤解

- **モデル名・製品名・料金の変更頻度が非常に高い**: 2026年夏はFlash系が6週間で3回更新され、秋にはGemini 4ファミリーへ命名ごと切り替わり、12月にはHydrogenの後を受けてHeliumが登場した。本ページの数値・名称は目安に過ぎない。契約前・執筆前に必ず公式サイトで確認すること。
- **「Pro」はプラン名であってモデル名ではなくなった**: 以前は「Gemini 3.1 Pro」というモデルがあったため、「Proプラン=Proモデル」と覚えていた人が多い。いまはGoogle AI Proプランで使える上位モデルはGemini 4 Neonで、「Gemini 3.5 Pro」は出ないことが決まっている。社内資料のモデル名は書き換えが必要。
- **アプリの表示名とモデル名が違う**: モデル選択メニューには「Everyday help」「Deeper analysis」のような用途名が並び、同じ「Everyday help」でも中身はHydrogenからHeliumに入れ替わった。マニュアルを作るときは「Deeper analysis(Gemini 4 Neon)」のように両方を併記すると、表示が変わっても追いやすい。
- **無料版で上位モデルを指定することはできない**: 2026年10月9日以降、無料版は自動選択のみで、多くの質問はFlash-Liteで処理される。コンテキスト窓も3.2万トークンと有料版より小さい。「無料版で試したら精度がいまひとつだった」「長い資料を読ませたら途中が抜けた」という評価は、有料版の実力とは別物と考える。
- **「Gemの作り方」の解説記事はもう個人アカウントでは使えない**: 個人アカウントのGemは2026年11月17日に読み取り専用になり、公式ヘルプが示す削除日(12月17日)も過ぎた。「無料でもGemを作れる」といった記事は古い情報で、いまは「カスタマイズ→スキル」で作る。Workspaceアカウントだけは2027年3月(教育機関は6月)までGemが残る。
- **「NotebookLM」「Gemini Spark」「Gem」の名前はもう使われていない**: それぞれ「Gemini Notebook」(2026年7月〜)、「Task」(2026年10月〜)、「スキル」(2026年11月〜)に置き換わった。過去の資料や検索結果には旧名が多く残っているため、社内資料では新旧両方を併記しておくと親切。
- **「会社で使うにはWorkspaceの契約が必要」は古い情報**: 2026年12月9日からは、Workspaceなしでも「Gemini Team」を契約できる。個人向けプランを社員に経費で契約させるより、データの扱いと管理の面で安全な選択肢になる。
- **「Gemini agent」は日本ではまだ使えない**: 2026年12月14日発表の個人向けGemini agentは、提供開始時点で米国・カナダ・オーストラリア・韓国のみ。海外記事の手順をそのまま試しても「Agent」メニューが出ないことがある。日本で業務を任せるなら当面はTaskを使う。
- **API料金の導入価格は終了した**: Gemini 4 Carbonは2026年11月30日までの導入価格($2/$10)が終わり、2026年12月時点では入力$4/出力$20になっている。導入価格を前提に組んだ予算は見直す。

## 最初の一歩

手元にある社内マニュアルやプロジェクト資料を1つGemini Notebook(旧NotebookLM)に読み込ませ、Web検索をオフにしたうえで内容についての質問を投げて、根拠付きで答えが返ってくる感覚を試してみる。

## 関連トピック

- [ChatGPTのプラン比較](../part03-ai-chat-tools/chatgpt-plan-comparison.md)
- [主要AIチャットツールのプラン・料金・モデル横断比較](ai-chat-tools-plan-model-comparison.md)
- [Gemini Task(旧Gemini Spark)の基本](gemini-spark-basics.md)
- [Gem(Geminiのカスタムボット機能)の基本](../part06-custom-ai/gemini-gem-feature.md)
- [AIエージェントのSkills(スキル)機能とは何か](../part11-ai-agents/claude-skills-and-agent-skills-basics.md)
- [NotebookLM(Gemini Notebook)の基本](../part08-specialized-ai-tools/notebooklm-basics.md)
- [Google Gemini APIの基本](../part09-api-development/google-gemini-api-basics.md)

## 更新履歴

### 2026-12-28: 法人向けの入口を3つに整理し、デスクトップアプリの節を新設
- **内容**: Workspace不要の法人プラン「Gemini Team」とGemini Enterpriseを加えて法人向けの節を書き直し。12月15日のMac・Windows版アプリの更新(コンピュータ操作、ファイル作成、フォルダ接続、ミニチャット)を、日本で使えるかどうかを分けて追加。
- **出典**: [Google AI subscriptions(公式)](https://gemini.google/subscriptions/)、[Gemini Apps Release Notes(公式)](https://gemini.google/release-notes/)、[Gemからスキルへの移行(公式ヘルプ)](https://support.google.com/gemini/answer/18560919?hl=ja)

### 2026-12-19: Gemのスキル移行・Gemini Helium・Nano Banana 3・Gemini Notebookの更新などを反映して最新化
- **内容**: 「無料でもGemを作成・利用可」などの記述を削除し、Gemの後継「スキル」への移行日程(個人: 2026年11月17日に読み取り専用・12月17日に削除予定、Workspace: 2027年3月、教育機関: 2027年6月)とスキルの作り方を追記。2026年12月18日公開のGemini Helium(「Everyday help」、API価格・コンテキスト窓)をモデル表に追加し、Gemini 4 Carbonの導入価格終了($4/$20)を反映。2026年12月8日のNano Banana 3と画像編集画面の刷新、Gemini Notebookのチャットの Gemini 4化とWeb検索オフのスイッチ、Taskの2026年11月17日からの日本など6か国での無料提供、日本未提供の「Gemini agent」(12月14日)、Workspace Business向け「Gemini for business」(管理者オプトイン)、プラン別のコンテキスト窓と計算量ベースの利用上限を追記
- **出典**: [Gemini Apps Help: About the transition from Gems to skills](https://support.google.com/gemini/answer/18560919?hl=en)、[Gemini アプリ ヘルプ: Gemini アプリ向けのスキルを作成して管理する](https://support.google.com/gemini/answer/17094296?hl=ja)、[Google公式ブログ: Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)、[CNBC: Google launches Gemini Helium AI model(2026年12月18日)](https://www.cnbc.com/2026/12/18/google-gemini-helium-ai-model.html)、[Google AI Studio: Gemini API pricing](https://aistudio.google.com/docs/pricing)、[Google公式: Google AI Pro & Ultra(サブスクリプション)](https://gemini.google/subscriptions/)、[Google One: Google AI プラン](https://one.google.com/intl/ja_jp/about/google-ai-plans/)、[Gemini Apps Help: Gemini Apps limits & upgrades](https://support.google.com/gemini/answer/16275805?hl=en)、[Google公式ブログ: Introducing Nano Banana 3 and a fresh new image experience in Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)、[Google公式ブログ: Gemini Notebookの品質・速度向上](https://blog.google/innovation-and-ai/products/gemini-notebook/better-quality-speed-gemini-notebook/)、[9to5Google: Gemini Notebook getting Gemini 4 upgrade, toggle to fully disable web search(2026年12月9日)](https://9to5google.com/2026/12/09/gemini-4-notebook/)、[Gemini リリースノート](https://gemini.google/release-notes/)、[Android Authority: Google Gemini Agent launch](https://www.androidauthority.com/google-gemini-agent-launch-3746276/)、[Google Workspace Updates: Bringing the Gemini agent and new admin controls to Google Workspace Business plans](https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html)、[Google Workspace Updates: Introducing Gemini Helium in Google Workspace](https://workspaceupdates.googleblog.com/2026/12/introducing-gemini-helium-in-google-workspace.html)

### 2026-11-23: Google AI Plusの月額の誤りを訂正
- **内容**: 同日の改訂でGoogle AI Plusの月額を¥1,200としていたが、2026年6月に¥725へ値下げされている(既存ユーザーも次回更新から適用)ため訂正
- **出典**: [ケータイ Watch: 「Google AI Plus」が月額725円に値下げ、ストレージは400GBに倍増](https://k-tai.watch.impress.co.jp/docs/news/2115643.html)

### 2026-11-23: Gemini 4ファミリーへの世代交代・無料版の自動選択化・Task改称を反映して最新化
- **内容**: モデル解説をGemini 3.x系からGemini 4ファミリー(Hydrogen・Neon・Carbon、Argon)に全面的に書き換え、Geminiアプリでの表示名・対象プラン・API価格を一覧化。Gemini 3.1 Proのアプリからの撤去とGemini 3.5 Proのリリース中止、2026年10月9日からの無料版の自動選択一本化(多くはFlash-Lite)を追記。Gemini SparkのTaskへの改称と日本での有料プランなし提供を反映。プラン表をGoogle公式プランページの記載に合わせて更新。陳腐化した3.6/3.7/3.8 Flash・Deep Thinkの記述を削除
- **出典**: [Google公式ブログ: Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)、[Google公式ブログ: Gemini 4 Neon を発表](https://blog.google/intl/ja-jp/company-news/technology/introducing-gemini-4-neon/)、[9to5Google: Google launches Gemini 4 Neon(2026年11月18日)](https://9to5google.com/2026/11/18/gemini-4-neon-announcement/)、[9to5Google: Gemini 4 Carbon rolling out to Gemini app for AI Ultra(2026年11月10日)](https://9to5google.com/2026/11/10/gemini-app-4-carbon/)、[Khaleej Times(ロイター配信): Google announces Gemini 4 flagship AI model after months of delays](https://www.khaleejtimes.com/business/google-announces-gemini-4-flagship-ai-model-after-months-of-delays-2)、[9to5Google: Gemini free users move to Auto(2026年10月9日)](https://9to5google.com/2026/10/09/gemini-auto-free-users/)、[Google One: Google AI プラン](https://one.google.com/intl/ja_jp/about/google-ai-plans/)、[PC Watch: Google AI Ultra 5x新設とUltraの値下げ](https://pc.watch.impress.co.jp/docs/news/2110129.html)、[Gemini Apps ヘルプ: Manage your tasks & workflows](https://support.google.com/gemini/answer/17094507?hl=en)

### 2026-09-04: モデルラインナップとGemini Notebookの利用上限を2026年9月時点に更新
- **内容**: Flash系モデルの最新版として2026年9月2日一般提供の「Gemini 3.8 Flash」(コンテキスト窓1Mトークン、API価格は3.7 Flashと同水準、Google AI Pro/Ultra契約者はGeminiアプリからも利用可)と「Gemini 3.8 Flash Cyber」(Fairwind Programの信頼できるテスター向け限定提供)を反映し、無料版の既定モデルは引き続きGemini 3.6 Flashであることを明記。Gemini 3.5 Proが6月・7月中旬・8月上旬の3回投入目標を逃したまま未公表が続いていること、Gemini 4はAPI・Vertex AIにまだ項目が存在せず海外報道は2026年11〜12月頃の投入を予想するにとどまることを追記。Nano Banana 2/Proが一般提供完了し「動画→画像」生成やVeo 3.1との連携が可能になったこと、Gemini Sparkの高速化・Docs/Sheets/Slidesへの画像編集対応・Gemini Liveの新機能(Personal Intelligence/Daily Brief)、Gemini Notebookの利用上限が2026年9月2日から「コンピューティング量ベース・5時間ごとリセット」に変更されたことを反映
- **出典**: [Google公式ブログ: Introducing Gemini 3.8 Flash and 3.8 Flash Cyber](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/)、[9to5google: Gemini 3.8 Flash rolling out three weeks after last release](https://9to5google.com/2026/09/02/gemini-3-8-flash-launch/)、[The Register: With Gemini 3.8 Flash, Google reminds everyone it's still in the race](https://www.theregister.com/ai-and-ml/2026/09/02/with-gemini-38-flash-google-reminds-everyone-its-still-in-the-race/5294049)、[codersera.com: Gemini 3.5 Pro Release Date: Still Unreleased (Aug 2026)](https://codersera.com/blog/gemini-3-5-pro-launch-guide-2026/)、[emergent.sh: Gemini 4 Release Date](https://emergent.sh/news/gemini-4-release-date)、[9to5google: Google's agentic AI Gemini Spark expands to AI Pro/Ultra](https://chromeunboxed.com/googles-agentic-ai-gemini-spark-is-now-available-on-the-20-pro-tier-in-the-us/)、[9to5google: Gemini Spark Workspace upgrades](https://9to5google.com/2026/07/15/gemini-spark-workspace-upgrades/)、[Google公式ブログ: Nano Banana Pro (Gemini 3 Pro Image)](https://blog.google/innovation-and-ai/products/nano-banana-pro/)、[窓の杜: 「Gemini Notebook」の利用上限が変更、5時間ごとにリセット](https://forest.watch.impress.co.jp/docs/news/2137172.html)、[eesel AI: Google Gemini 3 pricing 2026](https://www.eesel.ai/blog/google-gemini-3-pricing)
- **注記**: Google公式サイト(blog.google、one.google.com、gemini.google.com)は今回もネットワーク制約により直接アクセスできず、複数の第三者情報の突き合わせに基づく目安。特に料金・回数上限・提供範囲は変動が速いため、正確な最新値は公式サイトで要確認

### 2026-08-15: モデルラインナップ・Gemini Sparkの拡大・Gemini 3.5 Pro/Gemini 4の状況を最新化
- **内容**: Flash系モデルをGemini 3.6 Flash(2026年7月21日公開)・Gemini 3.7 Flash(2026年8月13日一般提供、API/Spark経由が中心)・Gemini 3.5 Flash Cyber(限定提供)へ更新、Gemini 3.5 Proが2026年8月時点でもパートナーテスト段階にとどまることと、2026年7月21日公表のGemini 4事前学習開始(未発表段階)を追記、自律実行エージェント「Gemini Spark」が2026年7月29日にGoogle AI Proへ提供拡大されたことを反映し独立ページへの相互リンクを追加、Gemini Notebook・Workspace・プラン料金の記述を2026年8月時点の状態に更新
- **出典**: [techno-edge.net: Gemini 3.7 Flash発表](https://www.techno-edge.net/article/2026/08/14/5392.html)、[Google公式ブログ: Gemini 3.7 Flashを発表](https://blog.google/intl/ja-jp/company-news/technology/gemini-37-flash/)、[9to5google: Gemini 3.6 Flash launch](https://9to5google.com/2026/07/21/gemini-3-6-flash-launch/)、[TechCrunch: Google releases three new Gemini models — but no 3.5 Pro](https://techcrunch.com/2026/07/21/google-releases-three-new-gemini-models-but-no-3-5-pro/)、[cryptorank.io: Gemini 3.6 Flash / 3.5 Pro delay](https://cryptorank.io/news/feed/85004-google-deepmind-gemini-models-3-6-flash-3-5-pro-delay)、[aidaim.co.jp: Gemini SparkがGoogle AI Proへ拡大](https://aidaim.co.jp/gemini-spark/)
- **注記**: Google公式サイト(gemini.google.com、one.google.com)への直接アクセスができず複数の第三者情報の突き合わせに基づく目安。特に料金・回数上限・提供範囲は変動が速いため、正確な最新値は公式サイトで要確認

### 2026-07-19: プラン体系・モデル名・NotebookLM改称を最新化
- **内容**: 2026年5月のGoogle I/OによるGoogle AI Plus/Pro/Ultraのプラン再編と価格(Ultraの5x/20x2階層化、Plusの値下げ、Proのストレージ増量)、モデルラインナップをGemini 3.1 Pro/Deep Think/Gemini 3.5 Pro(未リリース)中心に更新、画像生成をNano Banana 2/Nano Banana Proの2段構成に修正、2026年7月16日のNotebookLM→「Gemini Notebook」への改称を反映
- **出典**: [9to5google: NotebookLM is now Gemini Notebook](https://9to5google.com/2026/07/16/notebooklm-gemini-notebook/)、[窓の杜: 「NotebookLM」が「Gemini Notebook」へ改称](https://forest.watch.impress.co.jp/docs/news/2125948.html)、[9to5google: Google AI Plus price drop](https://9to5google.com/2026/06/08/google-ai-plus-price-drop/)、[PC Watch: Google AI Ultraに月額1万4,500円の新プラン](https://pc.watch.impress.co.jp/docs/news/2110129.html)、[Google DeepMind: Gemini 3.1 Pro](https://deepmind.google/models/gemini/pro/)、[Google Blog: Nano Banana Pro (Gemini 3 Pro Image)](https://blog.google/technology/ai/nano-banana-pro/)、[romptn Magazine: Gemini Deep Researchの回数制限](https://romptn.com/article/97411)
- **注記**: Google公式サイト(gemini.google.com、one.google.com)への直接アクセスができず複数の第三者情報の突き合わせに基づく目安。特に料金・ストレージ容量・回数上限は変動が速いため、正確な最新値は公式サイトで要確認

### 2026-07-04: 初版執筆
- **内容**: Geminiのモデルラインナップ(Flash-Lite/Flash/Pro)、個人向け・法人向けプランの概要、Gem機能の作成手順、NotebookLMとの使い分けを整理
- **出典**: [Google Blog: Gemini Omni Flash / Nano Banana 2発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni-flash-nano-banana-2-lite/)、[Google公式ヘルプ: カスタムGem作成のヒント](https://support.google.com/gemini/answer/15235603?hl=ja)、[マネーフォワード クラウド: Google Workspace with Gemini解説](https://biz.moneyforward.com/ai/basic/863/)、[アイスマイリー: GeminiとNotebookLMの違い](https://aismiley.co.jp/ai_news/gemini-notebooklm/)
- **注記**: Google公式サイトへの直接アクセスができなかったため、料金・モデル名の一部は複数の第三者情報の突き合わせに基づく目安。正確な最新値は公式サイトで要確認
