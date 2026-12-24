---
title: データアナリスト/BIアナリスト職における生成AI活用事例
part: 15
chapter: 第5章 企画・プロダクト・データ分析
tags: [データアナリスト, BI, text-to-SQL, ダッシュボード, Power BI, Looker, Amazon Quick Suite, BigQuery, pandas, Claude for Excel]
created: 2026-07-15
updated: 2026-12-24
---

# データアナリスト/BIアナリスト職における生成AI活用事例

## これは何か

データアナリスト・BI(Business Intelligence、経営判断に使うデータを可視化・分析する仕組み)アナリストの仕事は、「SQLを書いてデータを取り出す」「ダッシュボードを作る・保守する」「数字の変化を非エンジニアの関係者にわかりやすく説明する」という3つの作業が中心になる。このうち特に時間を食うのが、SQLを書く手間そのものよりも「ビジネス側の曖昧な質問(『先月の売上、なんか落ちてない?』)を、集計すべき指標・条件に翻訳する」工程と、「出てきた数字が何を意味するかを言葉で説明する」工程である。生成AIはこの2つの"翻訳"作業、および定型的なSQL・Pythonコードの下書きを高速化できる一方、生成されたSQLや統計処理が一見もっともらしく動いてしまうために**間違いに気づきにくい**という、この職種特有のリスクも抱える。本ページは、データアナリスト/BIアナリストの実務シーン別に、使うツール・コピペで使えるプロンプト・検証の仕方を整理する。

## 仕組み・背景

生成AIによるSQL生成(自然言語で書いた依頼をSQLクエリに変換する処理。text-to-SQLとも呼ばれる)は、LLM(大規模言語モデル)がテーブル名・カラム名・データ型といったスキーマ情報を読み込み、それに対応する構文を組み立てる仕組みで動いている。ポイントは、**AIはスキーマの「形」を理解しているだけで、そのカラムが業務上何を意味するか(例: `status`列の値が「キャンセル」を指すといった暗黙のルール)までは知らない**ことである。そのため、テーブル定義だけを渡した生成AIは、文法的に正しいが業務的には誤ったSQL(例: キャンセル行を除外し忘れて売上を過大集計する)を平気で返すことがある。この弱点を補うために登場したのが、あらかじめ指標定義・カラムの意味・結合ルールを整備した「セマンティックレイヤー(データの意味・計算ルールを定義した中間層)」で、Looker・ThoughtSpotのようなBIツール組み込みのAI機能は、この社内で定義済みのセマンティックレイヤー経由でAIに質問させることで、汎用チャットAIに素のテーブルを見せるより誤集計のリスクを抑えている。

もう1つの仕組み上の要点は、「コードを書かせて実行させる」方式と「言葉で数字を答えさせる」方式の違いである。ChatGPTのデータ分析機能(Advanced Data Analysis、詳細は[ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](../part07-data-analysis/chatgpt-advanced-data-analysis.md)を参照)やClaude.aiの分析ツールのように、実際にPythonコードを生成してサンドボックス(隔離された実行環境)内で実行し、その実行結果を返す仕組みは、少なくとも「計算自体の誤り」は起きにくい。一方、ファイルを渡さずに「これとこれの平均は?」と会話だけで聞くと、コードを実行せず"それらしい"数値を文章として生成してしまうことがある。BIツール組み込みのAI機能(Power BI Copilot、Amazon Quick Suiteなど)も、裏側では既存の集計エンジン(DAX・SQLエンジン)を呼び出して数値自体は正しいクエリ結果を使うが、その数値に添える「解釈・要因分析のコメント」の部分はLLMが言葉で生成しているため、コメント側にハルシネーション(もっともらしい誤りを生成する現象、詳細は[ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)を参照)が混じる余地が残る。

2026年に入り、この「計算」と「解釈」の境界をさらに一歩進めた"エージェント型"の分析機能も広がりつつある。たとえばBigQueryでは、指標の変化を自動検知して要因のドリルダウンまで行い、定期的な調査結果をレポートとして届ける「プロアクティブなエージェント」機能や、データパイプラインの構築・修正を担う「Data Engineering Agent」が一般提供(GA)された。仕組みの本質は変わらず、AIが自動で出してきた「原因」の記述は、あくまで仮説として人が検証する前提で扱う必要がある。

## 使いどころ・使い分け

### 主な活用シーンとツールの対応

| 活用シーン | 向くツール・機能 | 理由 |
|---|---|---|
| ビジネス側の曖昧な質問を分析設計に翻訳する | 汎用チャットAI(ChatGPT / Claude / Gemini) | 対話で前提・粒度を詰める「壁打ち」に強い |
| SQLクエリの下書き・既存クエリの解説 | Gemini in BigQuery、Copilot in Power BI(DAX)、汎用チャットAI | スキーマを渡せばクエリのたたき台が作れる。ただし業務ルールの反映は要確認 |
| ダッシュボードのナレーティブ要約・エグゼクティブサマリー | Power BI Copilot、Amazon Quick Suite(旧Amazon Q in QuickSight)、Tableau Pulse、Gemini in Looker(Conversational Analytics) | 数値そのものは既存の集計エンジンが計算し、AIは説明文を生成する構成のため実務利用が進んでいる |
| 異常値・トレンド変化の一次要因分析ドラフト | 汎用チャットAIのデータ分析機能、BIツールのAI要約機能 | 「考えられる仮説」を洗い出す壁打ちには強い。因果の断定はできない |
| 手元データでのアドホックなPython/pandas処理 | ChatGPTのデータ分析機能、Claude.aiの分析ツール、Julius AI、Hex | コードを実際に実行して結果を返すため検算しやすい |
| Excel上でのアドホックな集計・財務モデリング | Claude for Excel、(参考)Microsoft 365 Copilot in Excel | シート・ブック全体の文脈を保持したままチャットで数式・ピボット・グラフ作成を依頼できる。BIツールを介さない手元のExcel作業に強い |
| 大規模・継続更新のダッシュボード構築 | BIツール本体(Power BI、Looker、Tableau、QuickSight) | AI機能はあくまで既存BI基盤の上に乗る補助機能。基盤の権限・更新設計はBIツール側で行う |

判断の軸は2つある。1つは「数値の計算」と「数値の解釈」を分けて考えること。前者はコードを実行する仕組み(サンドボックス型のデータ分析機能、BIツールの集計エンジン)に任せた方が事故が少なく、後者(なぜそうなったかの説明文)はAIが得意とはいえ、必ず人が検算・裏取りする前提で使う。もう1つは「一度きりの調査か、継続的にビジネス側が見る資料か」で、前者は汎用チャットAIで素早く済ませ、後者はBIツール側のAI機能(セマンティックレイヤー経由で誤集計のリスクが低い)に寄せるのが実務的である。また、分析対象がそもそもExcelで完結している場合は、新たにBIツールを導入するよりも、Claude for Excelのようなスプレッドシート常駐型のAIアドインを使う方が導入コストは低い。

### BIツール組み込みAI機能の比較(2026年8月時点)

| ツール・機能名 | 提供元 | 主な機能 | 必要なライセンス・料金の目安 |
|---|---|---|---|
| Gemini in BigQuery(SQL生成・Data Canvas・データインサイト) | Google Cloud | 自然言語からのSQL生成・説明、Pythonコード生成、対話形式でのデータ探索(Data Canvas)、テーブルの自動要約・関係性の可視化。2026年にかけて、指標変化を自動検知して要因分析まで行う「プロアクティブなエージェント」機能やパイプライン構築を担う「Data Engineering Agent」(GA)、生成AI関数のGemini 3.0対応が順次拡充 | 基本機能はBigQueryの利用料金に含まれ追加コストなし。高度なエージェント機能はGemini Code Assistのシート課金または従量課金が別途必要な場合あり |
| Gemini in Looker(Conversational Analytics) | Google Cloud | 自然言語での質問応答、インサイトの自動生成、Looker/Looker Studio双方に対応 | 2026年9月末までは公正利用の範囲で無料提供。10月1日以降は「データトークン」課金(入力100万トークンあたり3ドル、出力100万トークンあたり20ドル)が開始予定。データトークンにはプロンプト・セッション履歴に加え、生成されたSQLやThinkingモードの思考過程、可視化の生成分も含まれる点に注意 |
| Copilot in Power BI | Microsoft | 自然言語からのDAX(Power BIの数式言語)生成・解説・最適化、レポートのナレーティブ要約、質問に応じた自動ビジュアル作成 | Power BI Pro 14ドル/ユーザー/月、Premium Per User(PPU)24ドル/ユーザー/月のライセンスに加え、テナント側で**有償のFabric容量(トライアル容量は不可)**の有効化が必須。2025年4月に下限がF64からF2に緩和され、F2はオンデマンドで月額260〜310ドル程度(1年予約なら月額156ドル程度)から利用できるようになった |
| Amazon Quick Suite(旧Amazon Q in QuickSight) | AWS | 自然言語でのQ&A、ダッシュボードのエグゼクティブサマリー自動生成、自然言語からの新規ダッシュボード作成。2025年10月にAmazon QuickSightのAI機能がAmazon Qのチャットエージェント・自動化機能と統合され「Amazon Quick Suite」としてブランド刷新(既存のQuickSight API・SDKはそのまま利用可能) | QuickSight Enterprise Edition内で、Reader Pro 20ドル/ユーザー/月・Author Pro 40ドル/ユーザー/月(2025年10月に50ドルから値下げ)に加え、Pro系ロールまたはAI機能を1つでも有効化するとアカウントごとに月額250ドルの追加費用が発生 |
| Tableau Pulse | Salesforce(Tableau) | 指標の自動監視と変化の通知、変化要因のAIによる説明文生成。基本的なPulseは全エディションに標準搭載 | プレミアム機能(Agentforceの分析エージェントConcierge・Data Pro・Inspector、Tableau Semantics等)を使うには上位バンドル「Tableau+」が必要。Tableau+ Creatorはリスト価格で概ね115ドル/ユーザー/月程度(通常のTableau Cloud Creator 75ドル/ユーザー/月に対する上乗せ)とされるが、実際の契約額は要見積もり |
| ThoughtSpot Spotter | ThoughtSpot | 社内で定義済みの指標・関係性(セマンティックモデル)を土台にした自然言語検索・エージェント型分析 | Essentialsプラン(年払い)25ドル/ユーザー/月、〜50ユーザー・2,500万行までで**Spotter AIエージェントは含まれない**。Proプラン(年払い)50ドル/ユーザー/月、25〜1,000ユーザー・2.5億行まででSpotter AIエージェントが利用可能(ただし1ユーザーあたり月25クエリまでで超過分は追加課金)。Enterpriseは要見積もり |
| Claude for Excel(Claude for Microsoft 365) | Anthropic | Excelのアドインとしてシート内に常駐し、開いているブック(複数シート・複数タブ)や数式の依存関係を踏まえたまま、チャットで集計・数式作成・ピボット・グラフ生成を依頼できる。2026年3月からWord・PowerPointとも会話の文脈を共有 | Claude Pro(月額20ドル)以上の有償プランで利用可能。モデルはSonnet 4.5(速度重視)とOpus 4.6(複雑なモデリング向け)を選択可能。2025年10月に提供開始し、2026年5月7日にWord・PowerPointとともに一般提供(GA)、Outlookはベータ提供中 |

判断基準は「すでにそのBIツールを全社導入しているかどうか」。既にPower BIやLookerが会社の標準ダッシュボード基盤になっているなら、追加のライセンス費用を払ってでも組み込みAI機能を使う価値が高い。BIツールを持たない部署でのアドホックな分析には、汎用チャットAIのデータ分析機能やClaude for Excelのようなスプレッドシート常駐型AIで十分間に合うことが多い。なお、Power BI Copilotは2025年4月の要件緩和でFabric F2(月額260ドル程度)から試せるようになり、以前ほど「F64(月8,000ドル超)が必須」という参入障壁は高くない。ただし依然としてPro/PPUライセンスだけでは有効化できず、有償のFabric容量が別途必要な点は変わらないため、試算時に見落としやすい。

## 実務での使い方

### シーン1: ビジネス側の曖昧な質問を分析設計に翻訳する

依頼者から「先月の売上が落ちてる気がするので見てほしい」のような粒度の粗い依頼が来たとき、いきなり集計を始めず、まずAIとの壁打ちで分析設計(何を・どの粒度で・何と比較して見るか)を固めると手戻りが減る。

このやり取りで固まった分析計画を依頼者と共有してから集計に入ると、「見てほしかったのはそこじゃない」という手戻りを防ぎやすい。

### シーン2: SQLクエリの下書き・既存クエリの解説

テーブル定義(スキーマ)を渡してSQLの下書きを作らせる、または他人が書いた複雑なクエリを解説させる使い方。Gemini in BigQueryのSQL生成機能を使う場合は、BigQueryのクエリエディタ上部の入力欄に自然言語で依頼を書くと、対象テーブルのスキーマを踏まえたSQL案が生成される。汎用チャットAIを使う場合は、スキーマ情報をプロンプトに明示する。

「'completed'のみ集計」のような業務ルールは、渡さなければAIは存在を知らないため、必ずプロンプトまたは社内のセマンティックレイヤー側で明示する。生成されたSQLは、必ず**件数の桁感(既知の実績とオーダーが合っているか)**をその場で確認してから使う。

### シーン3: ダッシュボードのナレーティブ要約・エグゼクティブサマリー作成

BIツール組み込みのAI機能(Power BI Copilot、Amazon Quick Suiteなど)は、既存のダッシュボード・レポートに対して自然言語で要約文を生成する。Power BI Desktopでの操作手順は以下の通り。

1. Power BI Desktopでレポートを開き、リボンの「ホーム」タブから「Copilot」アイコンをクリックする(有効化にはテナント側で有償のFabric容量[2025年4月以降はF2以上・トライアル容量不可]、またはPremium Per Userライセンス+有償Fabric容量が必要)
2. Copilotペインが開いたら、「このページのサマリーを作成して」のように自然言語で依頼する
3. 生成された要約文をレポート内のテキストボックスに貼り付け、実際の数値・グラフと突き合わせて誤りがないか確認する

### シーン4: 異常値・トレンド変化の要因分析ドラフト

普段と異なる動き(急な落ち込み・急上昇)を見つけたとき、原因調査の初動としてAIに仮説出しをさせる。ここは「壁打ち」であり結論ではないことを明示する。

ファイルを添付してChatGPTのデータ分析機能やClaude.aiの分析ツールに投げると、実際にコードを実行して急落前後のグラフ・統計量を出力させながら仮説出しをさせられる(データ分析機能の基本操作は[ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](../part07-data-analysis/chatgpt-advanced-data-analysis.md)を参照)。

### シーン5: アドホックなPython/pandas処理の下書き

BIツールに載せるほどでもない、一度きりの集計・データ整形をコードで済ませたいとき、コード自体をAIに書かせて自分の手元(Jupyter・VSCodeなど)で実行する使い方も定番である。

BIツールもJupyterも使わず、手元のExcelファイルを直接AIに触らせたい場合は、Claude for Excel(Anthropicが提供するExcelアドイン、2026年5月に一般提供開始)やMicrosoft 365 Copilot in Excelが選択肢になる。Claude for Excelはリボンから起動するサイドパネル形式で、開いているブック全体の文脈(複数シート・数式の依存関係)を踏まえて集計・ピボット・グラフ作成をチャットで依頼できる。ただし利用にはClaude Pro以上の有償プランが必要で、Excelファイルをそのまま渡すこと自体は他のAI分析ツールと同じデータ取り扱いの注意点(後述の「注意点・よくある誤解」を参照)が当てはまる。

## 導入事例カタログ

ここまでは職種横断で使える汎用的な活用パターン・プロンプト例を紹介した。以下は
`templates/case-card.md` の書式による実名企業の導入事例(社内システムとして
text-to-SQL・データ分析エージェントを構築した事例)である。

### LinkedIn(米・ビジネスSNS) — 対象業務: 社内データ分析基盤でのSQL生成
- **導入形態**: 内製(LangChain・LangSmithを使用)
- **段階**: 全社展開
- **やったこと**: 社内データサイエンス基盤「DARWIN」に組み込むAIアシスタント
  「SQL Bot」を構築。自然言語の質問を、埋め込みベースの検索で関連テーブルを
  特定したうえでSQLに変換する。生成されたSQLに誤りがあった場合にユーザーが
  修正を依頼できる「Fix with AI」機能も備える
- **効果**: 社内の様々な事業部門の従業員数百人が日常的に利用している
  (2024年12月、LinkedIn公式エンジニアリングブログで公表)
- **学べること**: 「テーブル候補を絞り込んでからSQLを生成する」という2段階構成に
  することで、大規模な社内データウェアハウス特有の「どのテーブルを使うべきか
  わからない」という初心者の壁を下げている点が参考になる
- **出典**: [Practical Text-to-SQL for Data Analytics(LinkedIn公式エンジニアリングブログ)](https://www.linkedin.com/blog/engineering/ai/practical-text-to-sql-for-data-analytics) / 最終確認日: 2026-09-25

### Uber(米・配車/フードデリバリー) — 対象業務: 社内データ分析基盤でのSQL生成
- **導入形態**: 内製
- **段階**: 全社展開
- **やったこと**: 自然言語の質問からSQLクエリを生成する社内ツール「QueryGPT」を
  構築。事業ドメインごとにSQLサンプル・テーブルを整理した「Workspace」を用意し、
  Intent Agent(意図解析)・Table Agent(テーブル選定)・Column Prune Agent
  (不要列の除去)という複数のAIエージェントが連携してクエリを組み立てる設計とした
- **効果**: 社内データ基盤では月間約120万件のクエリが実行されており、
  従来はデータセットを探しSQLを書くのに平均10分程度かかっていた作業が、
  QueryGPT導入後は約3分に短縮されたと2024年9月にUber公式エンジニアリング
  ブログで公表されている
- **学べること**: 「1発でSQLを生成する」のではなく、意図解析・テーブル選定・
  不要列除去という工程を専門エージェントに分業させている設計。大規模な
  データウェアハウスほど、テーブル選定の精度が生成SQLの質を左右するため、
  ここに専用の工程を割く価値がある
- **出典**: [QueryGPT – Natural Language to SQL Using Generative AI(Uber公式エンジニアリングブログ)](https://www.uber.com/en-CA/blog/query-gpt/) / 最終確認日: 2026-09-25

### メルカリ(フリマアプリ運営) — 対象業務: 社内データ分析全般(仮説立案からSQL実行まで)
- **導入形態**: 内製(Google ADK[Agent Development Kit]を使用)
- **段階**: 全社展開
- **やったこと**: 課題意識の言語化からデータカタログ検索、社内ドキュメント参照、
  分析仕様書の作成、SQL記述までを一気通貫で支援するマルチエージェントシステム
  「Socrates」を構築。BigQuery・Slack・GitHub・Confluence・Google Driveなど
  社内の複数システムと接続し、各工程を専門エージェントが分担する
- **効果**: 累計1,000人以上の社員が利用し、データ分析の手続きが「誰でも
  再現可能」になったと社内発表されている。ユーザーが作成したシステムプロンプトが
  蓄積されることで、データの扱い方に関する暗黙知が形式知化されるコミュニティ効果も
  生まれている(2026年、メルカリエンジニアの技術発表資料より)
- **学べること**: 「SQLを書く」工程だけでなく、その前段の「課題意識をよい仮説に
  変換する」「どのテーブル・ドキュメントを見るべきか」という、データ分析で
  実は最も時間がかかる工程までエージェント化した点が特徴。SQL生成だけを
  自動化しても分析全体のボトルネックは解消しないという教訓が読み取れる
- **出典**: [データ分析エージェント Socrates の育て方(メルカリエンジニア Speaker Deck)](https://speakerdeck.com/na0/detafen-xi-eziento-socrates-noyu-tefang) / 最終確認日: 2026-09-25

### Grab(海外・東南アジア8か国のスーパーアプリ) — 対象業務: 定型の分析依頼(データ抽出・指標の質問・SQL依頼)の一次対応
- **導入形態**: 内製
- **段階**: 全社展開(Slackなどに組み込み、利用の多くはアナリスト以外の社員)
- **やったこと**: エージェント型の分析ワークフロー「Spartan」をSlackなどの業務の場に組み込み、50以上のスキルと120以上の分析フレームワークを使い分けて、データ抽出・指標の質問・SQL依頼にエージェントが一次対応する体制にした
- **効果**: アナリストが処理したチケットのうち「機械的な作業」の割合が2月の44%から6月には30%に低下し、処理時間(サイクルタイム)は約33%短縮。人が関わらずに完結した割合は、指標の質問で53%→67%、データ抽出で63%→90%、SQL依頼で50%→81%に上昇し、アナリストが介入したスレッドは3月の約半数から5月には4分の1未満に減った(2026年8月1日公開時点、自社公表)
- **学べること**: 効果を「削減時間」ではなく「定型作業の比率」「人が関わらずに完結した率」で測ると、アナリストの時間が深い分析へ移ったかどうかを示せる
- **出典**: [How AI is transforming analytics at Grab(Grab Engineering Blog、2026年8月1日)](https://engineering.grab.com/how-ai-is-transforming-analytics) / 最終確認日: 2026-11-22

### DeNA(インターネット・ゲーム大手) — 対象業務: ゲーム分析部門のSQL作成・データ抽出
- **導入形態**: 汎用AI活用(GitHub Copilotと、分析用の共有GitHubリポジトリに蓄積した社内ナレッジの組み合わせ)
- **段階**: 部門展開(ゲームサービス事業の分析部門)
- **やったこと**: 「SQLを書く作業はAIに任せ、人間は考えることに集中する」という「AIネイティブアナリスト」の働き方を掲げ、良いクエリやテーブル情報を共有リポジトリに蓄積してGitHub Copilotに参照させる仕組みを作った。SQLも開発環境も未経験の新卒が最初の利用者になった
- **効果**: 数値公表なし(2026年1月27日時点、自社公表。記事中の「従来の人員リソースの半分でオペレーションを回す」は経営トップのビジョンの引用で、実績値ではない)
- **学べること**: 過去のクエリや暗黙知をAIが参照できる場所に書き出しておくことが、SQL未経験者を早く戦力にする前提になる
- **出典**: [SQL未経験でも即戦力に?アナリスト組織が挑む「AIネイティブ」な働き方改革(DeNA Engineering、2026年1月27日)](https://engineering.dena.com/blog/2026/01/ai-native-analyst/) / 最終確認日: 2026-11-22

### BASE(ネットショップ作成サービス) — 対象業務: 分析基盤(BigQuery)向けSQLの自動生成
- **導入形態**: 汎用チャットAI活用(カスタムGPTに「指示」と「知識」を設定)と、内製のデータモデリング
- **段階**: 部門展開(社内向けに展開し、分析者を中心に実務で利用)
- **やったこと**: Gemini in BigQueryは参照するテーブルを制御できず意図しないテーブルを使うおそれがあるため見送り、カスタムGPTを採用。知識としてディメンショナルモデル(分析しやすく整理したテーブル群)のDDL(テーブル定義)とカラム説明、サンプルクエリを与えた。データモデリングにより、参照すべきテーブルを数百から数個に絞り込んだ
- **効果**: 時間削減などの数値公表なし。事前に用意した10問の検証ケースではすべて意図どおりのSQLが生成された(2025年12月18日時点の社内検証、自社公表)
- **学べること**: テーブル選択をAI任せにせず、データモデルの側で参照先を絞ると精度が出る。最大の課題は社内のドメイン知識(指標の定義など)をAIに伝えることだとしている
- **出典**: [LLMを用いた分析基盤におけるSQL自動生成の取り組み(BASEプロダクトチームブログ、2025年12月18日)](https://devblog.thebase.in/entry/2025/12/18/110000) / 最終確認日: 2026-11-22

### Salesforce(海外・CRMソフトウェア大手) — 対象業務: 社内のアドホックなデータ問い合わせ(SQL作成)
- **導入形態**: 内製(社内向けSlackアプリ「Horizon Agent」)
- **段階**: 全社展開(2024年8月に早期アクセス、2025年1月に社内で一般提供)
- **やったこと**: 平易な英語の質問に対して、生成したSQL・回答・クエリの説明を返すtext-to-SQLエージェントを構築。最初に作ったWebアプリ版は使われず、Slackに載せてから利用が広がった
- **効果**: 導入前は技術者が「週に数十時間」をカスタムクエリの対応に使っていた。公開当初の正答率は約50%と公表している。導入後の削減時間・利用者数は数値公表なし(2025年5月27日時点、自社公表)
- **学べること**: 精度が完璧でなくても、利用者が普段いる場所(Slack)に置くことが普及の決め手になる。正答率を自ら公表し、改善前提で運用している点も参考になる
- **出典**: [How We Built a Text-To-SQL AI Agent to Get Instant Answers From Our Data(Salesforce Blog、2025年5月27日)](https://www.salesforce.com/blog/text-to-sql-agent/) / 最終確認日: 2026-11-22

### 楽天グループ(70超のサービスを展開するインターネット企業) — 対象業務: 複数サービスをまたぐデータ抽出と、営業部門の分析依頼
- **導入形態**: 専用SaaS導入(DatabricksのAIアシスタント「Genie」と、社内データ基盤「Rakuten Databridge」)
- **段階**: 部門展開(営業部門での利用。人数の記載なし)
- **やったこと**: サービスごとに分かれた100超のデータウェアハウス(分析用のデータ保管庫)を、元データをコピーせずにまとめて参照できる基盤を作り、閲覧権限を一元管理した。その上で、営業担当者が日本語でデータに質問できるようにした。売上減少の要因をユーザー分析から探り、施策を考えるところまで自分で進められる
- **効果**: 複数サービスのデータを使い始められるまでの期間が1か月以上から1時間未満に、運用工数は83%減(いずれも基盤の効果)。平均2〜3週間かかっていた分析依頼には数分で答えを得られるようになったとしている(2026年11月27日の講演、自社公表を第三者取材が報道。測定条件の記載なし)
- **学べること**: 短縮幅の大きい「1か月→1時間」はAIではなく、データの置き場所と権限の整理から生まれている。自然言語の分析ツールを入れる前に、依頼が止まっている原因がSQLなのかデータの準備なのかを確かめる
- **出典**: [マイナビニュース TECH+(2026年12月1日)](https://news.mynavi.jp/techplus/article/20261201-5448812/) / [ITmedia AI+(2026年12月23日)](https://www.itmedia.co.jp/aiplus/article/2612/23/2000004311/) / 最終確認日: 2026-12-24

### 東京電力エナジーパートナー(電力・ガス小売) — 対象業務: 課題のヒアリングから分析、レポート作成まで
- **導入形態**: 内製(ブレインパッドの支援)
- **段階**: PoC(実際の案件に相当する条件での検証結果を公表。本番の利用規模は記載なし)
- **やったこと**: データ分析グループの仕事を、4つのAIエージェントの分担に置き換えた「V-DAG」を開発した。全体を進める役、利用者と対話して課題を定義する役、仮説を立てて分析する役、レポートにまとめる役に分かれる。テーブルの構造と業務知識を詳しく与え、行動計画を立てて1ステップずつ進めさせている
- **効果**: 分析案件全体の所要期間を約6割削減(検証での結果で、本番展開後の数値ではない。検証した案件数や比較の基準は記載なし。ベンダー公表)
- **学べること**: 分析の遅れは計算よりも、ヒアリングの日程調整や課題の整理で起きやすい。担当者は、日程調整だけで1週間かかることがあると説明している。SQL作成だけでなく「依頼内容の整理」をAIに手伝わせると、期間全体が縮む
- **出典**: [ブレインパッド DOORS: 東京電力エナジーパートナーの先進事例](https://www.brainpad.co.jp/doors/contents/02_tepco-ep-ai-agent-vdag/) / 最終確認日: 2026-12-24

### OpenAI(海外・AI開発企業) — 対象業務: 全社員からのデータに関する質問への回答
- **導入形態**: 内製(社内専用のデータエージェント。公開時点のモデルはGPT-5.2)
- **段階**: 全社展開(エンジニアリング・財務・営業・研究など、3,500人超の社員が利用)
- **やったこと**: 約7万のデータセットから必要な表を探し、SQLを書いて実行し、結果まで返す。SlackやWeb画面、開発ツールから使える。表の使われ方、人が書いた説明、社内文書、過去に受けた訂正などを参照する。結果が0件のような不自然な値になると、自分でやり方を見直す。利用者がもともと見られるデータだけを扱う
- **効果**: 「数日ではなく数分」で答えにたどり着けると説明(2026年1月、自社公表。測定条件の記載なし。自社製品の紹介を兼ねた記事である点に注意)
- **学べること**: 正解のSQLを人が書いた質問集を用意し、開発中も本番でも継続的に採点している。自社で分析エージェントを作るなら、まず「よくある質問と正しい答え」の組を用意すると、品質の変化に気づける
- **出典**: [OpenAI: Inside our in-house data agent(2026年1月29日)](https://openai.com/index/inside-our-in-house-data-agent/) / 最終確認日: 2026-12-24

### 事例から見える傾向

- 国内外とも、BIツールに付属する既製のAI機能より**社内向けの内製・カスタムGPT**が主流。BASEは参照テーブルを制御できないことを理由に既製機能を見送っている
- 成功の条件として共通するのは、テーブル定義・過去クエリ・社内用語といった**メタデータとドメイン知識の整備**と、**Slackなど利用者が普段いる場所への組み込み**
- 国内事例は仕組みと学びの共有が中心で効果の数値は少ない。定量的な効果を出しているのはGrabのように「定型作業の比率」「人が関わらずに完結した率」を指標にした事例である
- 2026年の事例では、AIの担当範囲が**SQL作成から「依頼の整理→分析→レポート」の全工程**へ広がっている(東京電力エナジーパートナー)。一方で、期間短縮の大部分がデータ基盤と権限の整理による例(楽天)もあり、AIの効果と基盤整備の効果は分けて読む必要がある

## 注意点・よくある誤解

- **文法的に正しいSQL・コードでも、業務ルールを反映できていないことがある**: AIはテーブルのスキーマ(列名・型)は理解できても、「キャンセル済みの注文は売上に含めない」「退会済み会員は分母から除く」といった暗黙の業務ルールまでは知らない。生成されたクエリ・コードは、必ず既知の実績値と桁感が合っているか、条件分岐(WHERE句・フィルタ)が業務ルール通りかを人が確認してから使う。特に金額・件数が意思決定に直結する集計は、独立した別の方法(手動集計・既存レポートとの突き合わせ)で検算する
- **ダッシュボードの「解釈コメント」は数値そのものより誤りやすい**: Power BI CopilotやAmazon Quick Suiteのような機能は、集計エンジンが計算した数値自体は正確でも、その数値に添える「要因の解釈」部分はLLMが言葉で生成しているため、もっともらしいが根拠のない因果関係を書いてしまうことがある。2026年に登場した「指標変化を自動検知して要因分析まで行う」エージェント型機能も同様で、出てきた「原因」は仮説として扱い、事実(数値)の記述と推測(要因の解釈)を分けて確認してから配布する
- **セマンティックレイヤーがないまま生のテーブルを渡すと誤集計のリスクが上がる**: LookerのConversational AnalyticsやThoughtSpot Spotterのように、指標定義・結合ルールを事前に整備した「セマンティックレイヤー」経由でAIに質問させる仕組みは、汎用チャットAIに素のテーブル定義だけを渡すよりも誤集計のリスクが低い。継続利用するダッシュボードでは、可能な限りこうした指標定義済みの基盤上でAI機能を使う
- **統計処理の妥当性はコードの実行結果でも検証が必要**: データ分析機能(サンドボックスでコードを実行する仕組み)は計算自体の誤りは起きにくいが、「集計軸の解釈違い」「外れ値の扱い」「相関と因果の混同」は起こりうる。相関係数や回帰分析の結果をそのまま「原因」として報告書に書かない。因果関係の主張には、それを裏付ける追加の検証(A/Bテストなど)が必要である
- **顧客データ・売上データを無料プランや個人アカウントのAIに入力しない**: 分析対象のデータには個人情報・取引先情報が含まれることが多い。法人契約(学習への非利用がデフォルトの契約)や、社内承認済みのBIツール・AI機能を使う。Claude for ExcelのようなAIアドインをExcelに導入する場合も、法人契約かどうか・ファイルが学習に使われない設定かを事前に確認する。詳細は[生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)を参照
- **BIツール組み込みAI機能はライセンス・容量課金が想定より高くつくことがある**: Power BI Copilotは2025年4月以降Fabric F2(月額260ドル程度)からでも有効化できるようになったが、Pro/PPUライセンスだけでは足りず有償Fabric容量が別途必須である点は変わらない。Amazon Quick Suite(旧Amazon Q in QuickSight)もPro系ロールやAI機能を1つでも有効化すると、ユーザー課金とは別にアカウント単位で月額250ドルの固定費が発生する。試験導入の際は、対象ユーザー数と利用頻度を見積もった上でコストを確認する
- **ツール名・ブランドの変更が頻発している**: Amazon Q in QuickSightは2025年10月に「Amazon Quick Suite」としてブランド統合されるなど、AI機能まわりのサービス名・提供形態は変更が多い。社内マニュアルや稟議書の記載が古いツール名・古い料金のままになっていないか、半年に一度は見直す

## 最初の一歩

直近で作成した、または依頼を受けたことのある集計・ダッシュボードを1つ選び、「分析設計への翻訳」を試し、出てきた仮説・確認事項が自分の当初の想定と一致するか見比べてみる。

## 関連トピック

- [研究開発(R&D)職における生成AI活用事例](./rd-ai-use-cases.md)
- [企画職における生成AI活用](./planning-ai-use-cases.md)
- [ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](../part07-data-analysis/chatgpt-advanced-data-analysis.md)
- [AIが扱いやすいデータ形式](../part07-data-analysis/ai-friendly-data-formats.md)
- [ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)

## 更新履歴

### 2026-12-24: 導入事例カタログに楽天グループ・東京電力エナジーパートナー・OpenAIの3件を追加
- **内容**: データ基盤の整備と自然言語分析(楽天)、分析の全工程を4つのエージェントで分担する検証(東京電力エナジーパートナー)、全社向けの社内データエージェント(OpenAI、海外)を追加し、「事例から見える傾向」を更新
- **出典**: [マイナビニュース TECH+](https://news.mynavi.jp/techplus/article/20261201-5448812/) / [ITmedia AI+](https://www.itmedia.co.jp/aiplus/article/2612/23/2000004311/) / [ブレインパッド DOORS](https://www.brainpad.co.jp/doors/contents/02_tepco-ep-ai-agent-vdag/) / [OpenAI](https://openai.com/index/inside-our-in-house-data-agent/)

### 2026-11-22: 導入事例カタログにGrab・DeNA・BASE・Salesforceの4件を追加
- **内容**: Grab(分析エージェントSpartan。機械的なチケットの比率44%→30%、処理時間約33%短縮、人が関わらず完結した率の上昇。自社公表)、DeNA(GitHub Copilotと共有リポジトリによるSQL作成。数値公表なし)、BASE(カスタムGPTとディメンショナルモデルによるSQL自動生成。10問の社内検証)、Salesforce(Slack上のtext-to-SQLエージェント。公開当初の正答率約50%)の4件を追加し、「事例から見える傾向」を新設
- **出典**: [Grab Engineering Blog](https://engineering.grab.com/how-ai-is-transforming-analytics)、[DeNA Engineering](https://engineering.dena.com/blog/2026/01/ai-native-analyst/)、[BASEプロダクトチームブログ](https://devblog.thebase.in/entry/2025/12/18/110000)、[Salesforce Blog](https://www.salesforce.com/blog/text-to-sql-agent/)

### 2026-09-25: 導入事例カタログを新設し、LinkedIn・Uber・メルカリの3社の事例を追加
- **内容**: `templates/case-card.md` の書式で「導入事例カタログ」節を新設し、
  LinkedIn「SQL Bot」(社内数百人が利用)、Uber「QueryGPT」(クエリ作成時間を
  10分から3分に短縮)、メルカリ「Socrates」(累計1,000人以上が利用する
  データ分析マルチエージェント)の3社の実名事例を追加した
- **出典**:
  [Practical Text-to-SQL for Data Analytics(LinkedIn公式)](https://www.linkedin.com/blog/engineering/ai/practical-text-to-sql-for-data-analytics)、
  [QueryGPT – Natural Language to SQL Using Generative AI(Uber公式)](https://www.uber.com/en-CA/blog/query-gpt/)、
  [データ分析エージェント Socrates の育て方(メルカリエンジニア Speaker Deck)](https://speakerdeck.com/na0/detafen-xi-eziento-socrates-noyu-tefang)

### 2026-08-11: 料金・機能情報を最新化
- **内容**: Power BI Copilotの必要Fabric容量が2025年4月にF64からF2に緩和された点、Amazon Q in QuickSightが2025年10月に「Amazon Quick Suite」へブランド統合され料金体系(Author Proが50→40ドル/月に値下げ)が変わった点、Tableau Pulseのプレミアム機能に必要な「Tableau+」の価格目安、ThoughtSpot SpotterのEssentials/Proプランごとの機能差(Spotter AIエージェントの有無・クエリ上限)、Gemini in BigQueryのプロアクティブなエージェント機能・Data Engineering Agent(GA)を反映。新たにAnthropicの「Claude for Excel」(2026年5月GA)を実務ツールとして比較表・実務シーンに追加
- **出典**: [Reimagine business intelligence: Amazon QuickSight evolves to Amazon Quick Suite | AWS Business Intelligence Blog](https://aws.amazon.com/blogs/business-intelligence/reimagine-business-intelligence-amazon-quicksight-evolves-to-amazon-quick-suite/)、[Amazon QuickSight Pricing](https://aws.amazon.com/quicksight/pricing/)、[Fabric Copilot Capacity Now Available Starting from F2](https://blog.bismart.com/en/fabric-copilot-capacity-available-from-f2)、[Fabric Copilot Capacity for Usage Billing | Microsoft Learn](https://learn.microsoft.com/en-us/fabric/enterprise/fabric-copilot-capacity)、[Power BI: Pricing Plan | Microsoft Power Platform](https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing)、[Tableau AI / Pulse Review 2026 | AI Agent Square](https://aiagentsquare.com/blog/tableau-ai-review-2026)、[ThoughtSpot Pricing 2026 | Luzmo](https://www.luzmo.com/blog/thoughtspot-pricing)、[ThoughtSpot Pricing 2026: Plans from $50/user/month | Costbench](https://costbench.com/software/business-intelligence/thoughtspot/)、[Unveiling new BigQuery capabilities for the agentic era | Google Cloud Blog](https://cloud.google.com/blog/products/data-analytics/unveiling-new-bigquery-capabilities-for-the-agentic-era)、[Anthropic gives Claude shared context across Microsoft Excel and PowerPoint | VentureBeat](https://venturebeat.com/orchestration/anthropic-gives-claude-shared-context-across-microsoft-excel-and-powerpoint)、[Claude for Microsoft 365: Excel, Word, PowerPoint GA, Outlook Beta (May 2026) | Pasquale Pillitteri](https://pasqualepillitteri.it/en/news/2143/claude-microsoft-365-outlook-beta)

### 2026-07-15: 初版執筆
- **内容**: データアナリスト/BIアナリスト職での生成AI活用シーン(分析設計への翻訳、SQL下書き・解説、ダッシュボードのナレーティブ要約、異常値・トレンド要因分析ドラフト、アドホックなPython/pandas処理)を整理し、各シーンのコピペ用プロンプト例、Gemini in BigQuery/Looker(Conversational Analytics)・Copilot in Power BI・Amazon Q in QuickSight・Tableau Pulse・ThoughtSpot Spotterの機能・料金比較表、Power BI Desktopでの操作手順、text-to-SQLがセマンティックレイヤーなしでは業務ルールを反映できないリスクや解釈コメントのハルシネーションリスクを執筆
- **出典**: [Gemini in BigQuery features are now generally available | Google Cloud Blog](https://cloud.google.com/blog/products/data-analytics/gemini-in-bigquery-features-are-now-ga)、[Gemini in BigQuery overview | Google Cloud Docs](https://docs.cloud.google.com/bigquery/docs/gemini-overview)、[Conversational Analytics overview | Looker Docs](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview)、[Looker pricing (data tokens) | Colrows](https://colrows.com/blogs/looker-pricing/)、[Power BI pricing | Microsoft](https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing)、[Power BI Copilot: Complete Guide 2026 | Power BI Consulting](https://powerbiconsulting.com/blog/power-bi-copilot-complete-guide-2026)、[Power BI Premium vs Premium Per User | EPC Group](https://www.epcgroup.net/power-bi-premium-vs-premium-per-user)、[Amazon Q in QuickSight brings new user roles and pricing to Amazon QuickSight Enterprise Edition | AWS Business Intelligence Blog](https://aws.amazon.com/blogs/business-intelligence/amazon-q-in-quicksight-brings-new-user-roles-and-pricing-to-amazon-quicksight-enterprise-edition/)、[Conversational analytics software comparison | getdot.ai](https://www.getdot.ai/blog/conversational-analytics-software)、[ThoughtSpot competitors and alternatives | Astrato](https://www.astrato.io/blog/thoughtspot-competitors)、[How to use Claude AI for data analytics | Coupler.io](https://blog.coupler.io/how-to-use-claude-ai-for-data-analytics/)、[Claude Connectors | Anthropic](https://claude.com/connectors)
