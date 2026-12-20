---
title: "GenSparkの基本"
part: 8
chapter: 第1章 検索・リサーチ特化
tags: [GenSpark, 検索特化型AI, AIエージェント, スライド生成, リサーチ]
created: 2026-07-06
updated: 2026-12-20
---

# GenSparkの基本

## これは何か

「競合を調べて、そのままスライドや表にまとめてほしい」——調べものと資料化を別々のツールで往復する手間をなくしたい、というニーズに応えるのがGenSpark(ジェンスパーク)である。単一のAIモデルに質問を投げるのではなく、**複数のLLM(大規模言語モデル)を役割分担させて1つのタスクをこなす「Mixture-of-Agents(混合エージェント)」というアーキテクチャ**を出発点にしたAI検索・AIエージェントのプラットフォームで、検索結果の要約にとどまらず、スライド・表計算・文書の自動生成、メールやチームチャットの代行、電話の代行、自律的なタスク実行まで扱えるのが特徴である。2024年6月にAI検索エンジンとして出発し、2025年4月の自律実行型「Super Agent」投入を経て、2026年12月時点では「Genspark AI Workspace」と称する統合ワークスペースになっている。料金は**クレジット制(作業ごとに消費量が変わる従量的な仕組み)**が基本で、2026年9月18日以降の新規契約からは、標準品質の作業を週ごとの「無料利用枠(Free Quota)」でまかなう方式に切り替わった。日本では2026年1月に日本法人が設立され、ソースネクストが国内の公式代理店として円建て販売を行っている。

## 仕組み・背景

GenSparkは、Baidu(百度)出身のEric Jing・Kay Zhuらが2023年に創業した米MainFunc社が開発している。2024年6月の公開当初は、検索結果をリンク一覧ではなく質問ごとにリアルタイム生成する専用ページ「Sparkpage」として提示するAI検索エンジンだった。

その裏側にあるのが「Mixture-of-Agents」という設計思想である。1つの質問に対して単一のモデルが最初から最後まで答えるのではなく、まず司令塔役のモデルがユーザーの目的をサブタスクに分解し、OpenAI・Anthropic・Googleなど複数社のLLMの中から、そのサブタスクに適したモデルへ振り分けて処理させ、最後に結果を統合する。「検索」「要約」「表への整形」「スライドのデザイン」といった工程ごとに得意なモデルを使い分けることで、単一モデルよりも質の高い成果物を作ろうという発想である。2026年12月時点では、他社モデルの使い分けに加えて、スライド生成専用の自社モデル「Gen-1」(オープンウェイトモデルのMiniMax M3をベースに、AI Slides向けに強化学習で追加学習したもの)を持つようになり、AI Slidesの標準モードはこのGen-1が担う。

2025年4月には、この仕組みを土台にした自律実行型AIエージェント「Super Agent」を投入した。以降、GenSparkは「AI Workspace」と称する統合製品を数か月おきに大型改訂しており、進化のペースが非常に速い。

- **2025年11月**: 法人向け「Genspark for Business」を開始。同月28日、ソースネクストが日本初の公式代理店として個人向けPlusプランの販売を開始
- **2026年1月28日**: 日本法人の設立を発表
- **2026年3月**: 「AI Workspace 3.0」を公開。ユーザーに代わって複数ステップの作業をこなす“最初のAI社員”と位置づける「Genspark Claw」を投入し、シリーズBを3.85億ドル・評価額約16億ドルに拡大
- **2026年4月**: 「AI Workspace 4.0」で「Claw for Desktop」(ローカルのファイルを直接扱えるデスクトップ版)とMicrosoft Office連携を追加
- **2026年6月**: シリーズBをさらに1億ドル追加した4.85億ドルに拡大し、評価額は26億ドルに到達(累計調達額は6.45億ドル超と報道)。同月、ソースネクストが法人向け「Genspark Team」の国内販売(円建て・請求書払い対応)を開始
- **2026年7月21日**: 「AI Workspace 6.0」を公開。仕事に関する情報(メール・会議メモ・通話・文書・CRMなど)を横断的に記憶し続ける「SecondBrain」、会話を録音して記憶させるカード型の専用端末「SecondBrain Note」、人とAIエージェントが同じチャット空間で共同作業する「GenTeam」、メールクライアント「GenMail」、ノーコードで業務アプリを組み立てる「AgentBase」などを一挙に追加。あわせて日本市場に今後3年間で1億ドル規模を投資する方針を表明した
- **2026年8月3日**: オープンソース(Apache 2.0ライセンス)の無料デスクトップ版オフィスアプリ「GenOffice」を公開
- **2026年9月18日**: 個人向けPlus/Proの料金体系を改定。それまでの「AIチャット・画像生成が実質使い放題」から、「標準品質の作業は週ごとの無料利用枠、上位モデルはクレジット消費」という方式に移行した(既存契約者の経過措置は2026年12月31日まで。詳細は後述の料金節)

年換算売上(ARR)は2025年の約5,000万ドルから2026年には2.5億ドル超へ急拡大し、法人契約数は7,000社超、月間アクティブユーザー数は200万人超と報じられている。短期間で規模を伸ばしている一方、製品の重心(検索→エージェント→記憶・コラボレーション基盤)や料金ルールが数か月単位で変わり続けている点は、業務導入の際に念頭に置く必要がある。

## 使いどころ・使い分け

### 検索特化型AI・AIエージェント同士の比較

| | GenSpark | Perplexity | NotebookLM | ChatGPT(検索・Agent機能) |
|---|---|---|---|---|
| 出すもの | 質問ごとに生成される専用ページ(Sparkpage)、スライド・表・文書・簡易アプリなどの成果物ファイル | 出典付きの文章としての回答、Labsによるレポート・表生成 | アップロードした資料に根拠づけられた要約・Q&A・音声解説 | 文章としての回答、Agent機能で一部自動化 |
| 強み | 複数モデルの使い分けによる資料化(スライド・表・文書・簡易アプリ)、自律的なマルチステップ実行(Super Agent・Claw)、SecondBrainによる継続的な文脈記憶、電話代行(Call for Me) | 出典の明示・引用の一貫性、Pro/Maxでは複数モデルを横断比較するModel Council機能もあり | 「自社の資料だけ」に根拠を限定できるため誤情報の混入が少ない、出典箇所への逆リンクが明確 | 汎用対話力・コーディング・エコシステムの広さ |
| 弱み | 出典表示や事実検証のわかりやすさはPerplexityに劣るとされる、クレジット消費量が作業内容で大きく変わり予算が読みにくい、機能・料金ルールの変更が速い | 資料の自動生成機能はLabsで補われつつあるがGenSparkほど多彩ではない | 調べもの自体(未知の情報の探索)には向かない、自分で資料を用意する手間がある | 検索の一貫性にばらつき |
| 料金モデル | クレジット制+週ごとの無料利用枠(有料プラン) | ほぼ定額制(Free枠は検索回数に制限、Pro/Maxは主要機能が無制限) | 定額制(Google One AI Premium等に内包) | 定額制 |
| 向いている用途 | 「調べて、資料の形にする」までを一気に終わらせたい業務(競合調査→提案資料、リサーチ→スプレッドシート化など) | 「事実確認・出典付きの調べもの」に特化した一問一答 | 社内資料・議事録・論文など「手元にある資料」の理解・要約 | 汎用対話・文章作成・コーディング |

判断の目安は、**「調べた内容をそのまま資料の形(スライド・表・文書・簡易アプリ)にまで仕上げたい」ならGenSpark**、**「出典を明示した事実確認をすばやく行いたい」ならPerplexity**、**「手元にある自社資料だけを根拠にした要約・Q&Aをしたい」ならNotebookLM**、**「汎用的な対話・創作・コーディング」ならChatGPT**という住み分けになる。検索特化型AIの位置づけ全般については[Perplexityの基本](./perplexity-basics.md)・[NotebookLMの基本](./notebooklm-basics.md)、ツール選定の全体像は[特化型AIツールの選び方(用途別マップと比較)](./specialized-ai-tools-selection-guide.md)も参照。

### GenSparkの中での使い分け(2026年12月時点)

GenSparkには「Office」と名の付く製品や、資料を作る入口が複数あり混同しやすい。次のように整理するとよい。

| やりたいこと | 使う機能 | 料金上の扱い |
|---|---|---|
| 調べものから資料化までを一括で任せたい | Super Agent(「+ 新規」メニュー) | 有料プランは標準モードなら週ごとの無料利用枠でまかなえる |
| スライドだけを作り込みたい | AI Slides(標準モード=自社モデルGen-1、Ultraモード=他社の最上位モデル) | 標準モードは無料利用枠の対象、Ultraはクレジット消費 |
| 普段のWord・Excel・PowerPointの中でAIを使いたい | Genspark for Microsoft Office(Word/Excel/PowerPoint用アドイン。無料アカウントでも利用可) | クレジット消費 |
| Office形式のファイルを無料のデスクトップソフトで編集したい | GenOffice(オープンソースの独立アプリ。サインインだけ共通) | 基本編集は無料、AI機能はクレジット消費 |
| メール・カレンダー・チャットを横断して常時代行させたい | Genspark Claw(クラウド常駐版は別途サブスクリプション、デスクトップ版は追加契約不要) | 作業ごとにクレジット消費 |

公式ヘルプも、Microsoft Office用アドイン(Genspark for Office)とGenOfficeは「名前に“office”が付く別製品で、共通なのはGensparkのサインインだけ」と明記している。

### 向かない使い方

- 出典の一次情報を1件ずつ丁寧に検証したい場合(Perplexityの方が引用の一貫性が高いとされる)
- 自社の契約書・議事録など「手元の資料の中だけ」で回答してほしい場合(NotebookLMのようにアップロード資料に根拠を限定するタイプの方が誤情報混入のリスクが低い)
- 個人向けプランのまま機密情報・個人情報を扱う調べもの(個人向けプランは「コンテンツをAIモデルの改善に利用する」設定が初期状態でオンになっている。後述の注意点を参照)
- 毎月の費用を厳密に固定したい業務(作業内容によってクレジット消費量が大きく変わるため、定額制ツールの方が予算管理しやすい)

## 実務での使い方

### 主な機能(2026年12月時点)

- **AI検索・Sparkpage**: 質問を入力すると、リンク一覧ではなく質問内容に応じて構成されたページ(Sparkpage)がその場で生成される
- **Super Agent**: 「競合他社を調べてスライドにまとめて」のような複数工程を含む指示を渡すと、リサーチ・整理・資料化までを自律的に実行する。現在は、プロジェクトごとに専用のクラウド上のコンピューターを割り当てて作業し、結果をファイル(PPTX/PDFなど)として書き出せる「New Super Agent」と、従来型の「Classic」の2モードがあり、チャット開始前に選ぶ
- **Genspark Claw**: “最初のAI社員”と位置づけられる自律エージェント。メール・カレンダー・メッセージなどのアプリにつながり、利用者の好みを記憶しながら代行作業をする。Slack・Microsoft Teams・LINE・WhatsAppなど普段のチャットアプリからClawに話しかけられ、予定した時刻の定期実行もできる。24時間動かす場合は専用のクラウドコンピューター(Lite/Standard/Powerfulの3段階、月額の別サブスクリプション)を契約し、デスクトップアプリで自分のPC上で動かす場合は追加の契約は不要(PCとアプリが起動している間だけ動作)
- **AI Slides / AI Sheets / AI Docs**: プロンプトからスライド・表計算・文書を自動生成する機能。AI Slidesでは、標準モードに自社開発のスライド生成モデル「Gen-1」、Ultraモードに他社の最上位モデルが使われる。公式ヘルプは「下書きは標準、社外向け・重要な資料はUltra」という使い分けを勧めている
- **Call for Me(電話代行)**: 店舗や相手の名前・電話番号と用件を伝えると、AIが代わりに電話をかけ、結果を報告する。相手にはAIアシスタントであることを名乗る。複数言語に対応し、依頼文で使う言語を指定できる。有料プラン(Plus/Pro)が必要で、通話料と音声モデルの利用分がクレジットで課金される。マーケティング・営業・リード獲得目的の電話、緊急通報、有料番号、政治的な電話には使えない
- **SecondBrain / SecondBrain Note**: メール・会議メモ・通話・文書・CRMなど仕事に関する情報を横断的に記憶し続ける機能。カード型の録音端末「SecondBrain Note」を持ち歩くと、自分が参加した対面の会話をメモ化して検索・質問できる。端末の発送先は2026年12月時点で米国・日本・韓国(個人情報・第三者との会話を記録する性質上、利用前に社内ルールの確認が必須)
- **GenTeam / GenMail**: GenTeamは人とAIエージェントが同じチャット空間で共同作業するコラボレーション機能、GenMailはAIが組み込まれたメールクライアント
- **AgentBase / Genspark Design / Genspark Code**: コーディングなしで簡易な業務アプリやフォームを組み立てる機能、画像・デザイン素材を作る機能、コード生成・アプリ構築の機能
- **Custom Agent / Hub / Workflows**: Custom Agentはプロンプト一つで自分専用のエージェントを作り、チャットや@メンションで再利用・共有できる機能。Hubはファイルとカスタム指示を一度登録すれば、関連プロジェクトの会話すべてで共有できるワークスペース(チームメンバーの招待も可能)。Workflowsは定型作業の自動化
- **Genspark for Microsoft Office**: Word・Excel・PowerPointに追加するアドイン。Officeを離れずに作業画面横のパネルから下書き・データ分析・スライド作成を依頼できる(無料アカウントでも使えるが、利用分はクレジット消費)
- **GenOffice**: 2026年8月公開のオープンソース・デスクトップ版オフィスアプリ(Apache 2.0ライセンス、macOS/Windows/Linux対応)。Word・Excel・PowerPoint・PDF・Markdownをネイティブ形式のまま編集でき、オフラインでの基本編集は無料・広告なし。Web検索を伴うリサーチや資料生成などサーバー側のAI機能を使う場合のみクレジットを消費する
- **AI議事録(AI Meeting Notes)・Speakly(音声入力)・AI Pods・Chrome拡張機能など**: 会議の文字起こしと要約、音声での文字入力、ポッドキャスト風音声コンテンツ生成、ブラウザ連携といった機能群も提供されている。有料プランではAI議事録の文字起こし・要約が1日最大24時間分まで含まれる

### 基本の操作手順(画面の場所)

1. ブラウザでgenspark.aiにアクセスし、アカウントを登録する(無料でも基本機能は試せる。ただし無料プランはファイルのダウンロード・書き出しができない)
2. 表示言語を日本語にしたい場合は、アカウントの設定で言語を切り替える(19言語に対応。公式ヘルプセンターにも日本語版がある)。なお、出力の言語は画面表示の言語ではなく**指示文の言語**に従う。日本語で指示すれば英語画面のままでも日本語の資料が返り、日本語と英語が混ざった指示だと資料も混在しやすい
3. 単純な調べものであれば、トップ画面の入力欄に質問を入力すると、そのままSparkpage形式の回答が生成される
4. スライド・表・文書を作りたい場合は、「+ 新規」メニューから「AI Slides」「AI Sheets」「AI Docs」などを選び、テーマや構成の指示を入力する。AI Slidesは入力欄下部のモード表示で標準/Ultraを選ぶ(1枚目の指示を送った後はモードを変えられない)
5. 複数工程をまとめて任せたい場合は「Super Agent」を選び、「◯◯について調べて△△の形式でまとめて」のように最終成果物の形まで指定して指示を出す。完成したスライドはビューアーの「Export」からPPTX/PDFで書き出せる
6. クレジットの残高・無料利用枠の残りは、画面左下のメニューの「Credits」から開く「クレジット使用状況」ページで確認する。無料利用枠を使い切ったときに自動でクレジット消費に切り替わるのを避けたい場合は、同ページで「Ask First」(消費前に確認する設定)をオンにする
7. メール整理やチームでの共同作業まで任せたい場合は「GenMail」「GenTeam」「Claw」を使う(いずれもメール・チャット等へのアクセス権限付与が必要なため、社内の情報取り扱いルールを事前に確認する)

### コピペで使える指示例(競合調査→スライド化)

```
会議室予約SaaSの国内主要5社について、料金プラン・直近の新機能・
導入企業の口コミで多い不満点を調査し、
社内検討用のスライド資料(10枚程度)としてまとめてください。
すべてのスライドを日本語で作成し、グラフのラベルや表の見出しも日本語にしてください。
各スライドの根拠となった情報源も末尾に一覧で示してください。
```

最後の2行は、公式ヘルプが勧める「言語を1つに統一し、グラフのラベルやメモまで言語を指定する」というコツを反映したもの。まず標準モードで下書きを作り、方向性が固まってから社外向けの仕上げだけUltraで作り直すと、クレジットの無駄遣いを防げる。

### ツール横断の対応付け

| 概念 | GenSpark | Perplexity | NotebookLM | ChatGPT |
|---|---|---|---|---|
| 出典付きAI検索 | AI検索・Sparkpage | 標準検索 | 資料に基づくQ&A(Webは検索しない) | 「検索」機能 |
| 自律的なマルチステップ実行 | Super Agent・Claw | Deep Research(調査に特化) | 非搭載 | Agent機能・deep research |
| スライド自動生成 | AI Slides | 標準では非対応(Labsで一部生成物に対応) | 非対応 | 標準では非対応(GPTsやCanvasで部分的に代替) |
| 表・スプレッドシート自動生成 | AI Sheets | Labsで一部対応 | 非対応 | 標準では非対応 |
| 資料・指示を共有して使い回す場所 | Hub | Spaces | ノートブック | プロジェクト |
| 継続的な文脈・記憶の蓄積 | SecondBrain | 非搭載 | ノートブック単位での資料保持 | Memory機能(会話履歴中心) |
| 音声での用件代行 | Call for Me | 非搭載 | 非搭載 | 非搭載(音声対話機能はあるが電話代行は非搭載) |

### 料金プラン(2026年12月時点)

公式ヘルプセンター「メンバーシッププラン」(2026年12月17日更新)の内容。価格はすべて米ドル建て。

| プラン | 月払い | 年払い | クレジット・主な内容 |
|---|---|---|---|
| Free | $0 | — | 1日100クレジット(アカウントごとの生涯上限に達すると毎日の付与が止まる)、AI Drive 1GB。ファイルのダウンロード・書き出し不可、画像に透かし入り、電話代行(Call for Me)は利用不可、AI議事録は1回限り60分 |
| Plus | $24.99 | 月$19.99相当(年$239.99) | 月10,000クレジットから(上位ティアあり)、AI Drive 50GB、「+ 新規」メニューの全エージェント、週ごとの無料利用枠、AI生成物の商用利用 |
| Pro | $249.99 | 月$199.99相当(年$2,399.99) | 月125,000クレジットから(上位ティアあり)、AI Drive 1TB、無料利用枠はPlusの10倍、AIチャットの利用上限が高い |
| Team(法人向け) | 1シート$40 | 1シート月$35相当(年$420) | 2〜150シートでセルフサービス契約。1シートあたり月10,000クレジット、SAML SSO、管理者による請求・シート・コネクタ管理、モデル学習への利用は自動でオプトアウト。追加クレジットは10,000クレジット=$45 |
| Enterprise(法人向け) | 個別見積もり | 個別見積もり | 150人超や、個別契約・DPA(データ処理契約)・データの保管地域指定・専任サポートが必要な組織向け。1シートあたり20,000クレジットから契約で設定、SCIM(ユーザーの自動プロビジョニング) |

押さえておくべきルールは次のとおり。

- **週ごとの無料利用枠(Free Quota)**: Plus/Proには、Super Agent・AI Slides・AI Sheets・AI Docs・Deep Research・Fact Check・SecondBrainの**標準(Standard)モード**の作業をクレジット消費なしでこなせる週単位の枠が付く(最初の利用から7日ごとにリセット)。Ultraモード、動画・音声の生成物などはクレジットを消費する。枠を使い切ると自動でクレジット消費に切り替わる
- **AIチャット・画像生成**: 「コアモデル」(日常用の高速モデル)はクレジット消費なしで使え、上限に達すると月間クレジットで継続。「フラッグシップモデル」(最上位の推論モデル)はクレジットを消費する
- **2026年9月18日より前からの契約者の経過措置**: 途切れずに継続しているPlus/Proは、AIチャット・画像生成の実質使い放題が2026年12月31日まで続き、**2027年1月1日からは上記の新ルール(コアモデルのみ枠内、フラッグシップはクレジット消費)に移行する**。解約して再契約すると、再契約時点の条件が適用される
- **クレジットは繰り越せない**: プランのクレジットは更新時点で失効する。別途購入した追加クレジット(クレジットパック)は購入から3か月有効
- **Clawのクラウド常駐版は別料金**: Genspark Clawを24時間動かすためのクラウドコンピューターは、Plus/Proとは別の月額サブスクリプション(料金は公式のClawページで確認)
- **特典の保証期間**: 公式ヘルプは、記載のメンバーシップ特典を2027年6月30日まで有効としている

**日本円での購入(ソースネクスト経由)**: ソースネクストは2025年11月から個人向けPlusのオンラインコード版を販売している(発売時の参考価格は1年版40,680円・3年版101,704円、いずれも税込。為替で変動)。2026年6月には法人向け「Genspark Team」の国内販売も始め、発表時点では1人あたり月額4,800円(税別)、2〜150名、日本円建ての請求書払いまたはクレジットカード払いに対応している。発表時の月間クレジット数(12,000)は公式直販Teamの現行値(10,000)と異なるため、契約前に販売条件を確認すること。

契約前には必ず[GenSpark公式の料金ページ](https://www.genspark.ai/pricing)、[メンバーシッププラン(公式ヘルプ・日本語)](https://www.genspark.ai/ja/helpcenter/membership-plans)、[Team & Enterpriseプラン(公式ヘルプ)](https://www.genspark.ai/helpcenter/team-enterprise-plans)で最新の数値を確認すること。

## 注意点・よくある誤解

- **情報の正確性は必ず出典を確認する**: GenSparkはリサーチ結果を要約・資料化する能力に優れる一方、Perplexityほど引用の一貫性や出典の見えやすさが徹底されているわけではないとされる。重要な数値・固有名詞を含む資料は、生成後に一次情報へさかのぼって裏取りする
- **個人向けプランは初期設定で「AIモデルの改善に利用」がオン**: 公式ヘルプによると、個人向けプラン(Free/Plus/Pro)では、利用者のコンテンツをAIモデルの改善に利用する設定が初期状態でオンになっており、設定からいつでもオフにできる。TeamとEnterpriseではオフで、組織が管理する。業務で使うなら、個人契約の場合は最初にこの設定をオフにするか、Team以上を契約する
- **「無料」「使い放題」の範囲を取り違えない**: 2026年9月18日以降の契約では、無料利用枠の対象は標準モードの作業に限られ、Ultraモードやフラッグシップモデル、動画・音声生成はクレジットを消費する。また、2026年9月18日より前からの契約者のAIチャット・画像生成の使い放題は2026年12月31日で終わる。古い解説記事の「上位モデルが使い放題」という記述をそのまま信じない
- **クレジットがかさむ使い方を避ける**: 公式ヘルプによると、作り直し(再生成)は毎回同じだけクレジットを消費し、長い会話ほど1回の返答のコストが上がる。音声・音楽生成の「Auto-select」は複数の候補を同時に作るため、その本数分だけ課金される。話題が変わったら新しいチャットを始める、小さな修正は手作業で直す、まず1案だけ作って方向性を確かめてから複数案を頼む、といった運用で消費を抑えられる
- **機能・料金の変更が非常に頻繁**: 2024年6月のAI検索エンジンとしての公開から、2025年4月のSuper Agent、2026年だけでもAI Workspace 2.0→3.0→4.0→6.0、9月の料金体系改定と、数か月おきに製品の重心やルールが変わってきた。社内マニュアルや研修資料にGenSparkの操作・料金を書く場合は、作成日を明記し、定期的に見直す
- **SecondBrainなど「常時記憶」系機能の情報管理には特に注意**: SecondBrainは、メール・会議・通話内容などを横断的かつ継続的に記憶する機能であり、録音端末「SecondBrain Note」を使うと対面の会話まで記録される。公式ヘルプも録音前に同席者へ伝えることを求めている。導入前に自社の情報管理ポリシーや録音に関するルール(同意の取り方など)を確認する
- **電話代行(Call for Me)は用途が限られる**: 予約・問い合わせ・確認の電話には使えるが、営業・マーケティング目的の電話は対象外。重要な内容は通話の文字起こしで必ず確認する。通話中にクレジットが足りなくなると、その時点で通話が切れる
- **日本でのデータ保管は法人向けの個別対応**: 日本の顧客向けに、データを国内で保管・処理する選択肢を用意する方針が報じられているが(2026年7〜8月の日本経済新聞・Forbes JAPANの報道)、対象はEnterprise契約が前提。個人プランやTeamで国内保管を前提にしない
- **日本語の訳揺れは人手で確認する**: 画面表示は日本語に切り替えられ、日本語で指示すれば日本語の成果物が返るが、専門用語やカタカナ表記の訳揺れ、長文での精度低下が生じることがある。社外向け資料にそのまま使う場合は表記・内容を人手でチェックする
- **GenOfficeは「無料」と「クレジット消費」の境界を要確認**: GenOfficeはオフラインでの文書編集自体は無料・オープンソースだが、Web検索を伴うリサーチ・データ分析・スライド自動生成などのAI機能を使うとGensparkアカウントのクレジットを消費する。「無料ソフト」という触れ込みだけで導入すると、AI機能を使った途端に想定外のクレジット消費が発生しうる

## 最初の一歩

genspark.aiに無料登録し、設定で「コンテンツをAIモデルの改善に利用する」をオフにしてから、直近で調べたい競合や市場のテーマを1つ選んで「◯◯について調べてスライドにまとめて」とSuper Agentに日本語で指示してみる。出てきたスライドの根拠情報を1つ選んで、実際の一次情報と内容が一致しているかを確認する。

## 関連トピック

- [Perplexityの基本](./perplexity-basics.md)
- [NotebookLMの基本](./notebooklm-basics.md)
- [特化型AIツールの選び方(用途別マップと比較)](./specialized-ai-tools-selection-guide.md)
- [議事録・文字起こしAIの基本](./meeting-minutes-ai-basics.md)
- [生成AIによる情報収集・リサーチの実務活用(Deep Research機能)](../part12-business-practice/ai-research-and-information-gathering.md)

## 更新履歴

### 2026-12-20: 2026年12月時点の料金体系(9月改定・無料利用枠)・主要機能・日本での提供状況に最新化
- **内容**: 公式ヘルプセンター(2026年12月更新分)に基づき、料金表を全面改訂(Team $40/シート・月10,000クレジット、Enterprise 20,000クレジット〜、Freeの生涯上限、2026年9月18日の料金体系改定と週ごとの無料利用枠、旧契約者の使い放題が2026年12月31日で終了)。Super Agent(New/Classic)、Claw(クラウド常駐版は別サブスク・デスクトップ版は追加契約不要)、AI SlidesのGen-1/Ultra、Call for Me、Hub・Custom Agent、Microsoft Officeアドインと GenOffice の違いを反映。「日本語UIは未整備」を削除し表示言語の切り替えと出力言語のルールに書き換え、個人プランのモデル改善利用が初期オンである点、日本法人設立・1億ドル投資方針・ソースネクストの円建て販売・Enterprise向け国内データ保管を追記。確認できなかったGenspark AIブラウザ・Super Agent Store・SecondBrain Noteの価格の記述は削除
- **出典**: [Membership Plans | Genspark Help Center(2026年12月17日更新)](https://www.genspark.ai/helpcenter/membership-plans)、[メンバーシッププラン | Genspark ヘルプセンター(日本語)](https://www.genspark.ai/ja/helpcenter/membership-plans)、[Team & Enterprise Plans | Genspark Help Center(2026年12月3日更新)](https://www.genspark.ai/helpcenter/team-enterprise-plans)、[Credits Guide | Genspark Help Center](https://www.genspark.ai/helpcenter/credits-guide)、[Super Agent | Genspark Help Center](https://www.genspark.ai/helpcenter/super-agent)、[Genspark Claw | Genspark Help Center](https://www.genspark.ai/helpcenter/genspark-claw)、[Call For Me | Genspark Help Center](https://www.genspark.ai/helpcenter/call-for-me)、[Gen-1 Slides | Genspark Help Center](https://www.genspark.ai/helpcenter/gen-one-model)、[AI Slides | Genspark Help Center](https://www.genspark.ai/helpcenter/ai-slides)、[SecondBrain Note | Genspark Help Center](https://www.genspark.ai/helpcenter/secondbrain-note)、[Microsoft Office Plugin | Genspark Help Center](https://www.genspark.ai/helpcenter/microsoft-office-plugin)、[Hub | Genspark Help Center](https://www.genspark.ai/helpcenter/hub)、[Custom Agent | Genspark Help Center](https://www.genspark.ai/helpcenter/custom-super-agent)、[アカウント管理 | Genspark ヘルプセンター](https://www.genspark.ai/ja/helpcenter/account-management)、[AIエージェントの米Gensparkが日本進出 | 日本経済新聞(2026年1月28日)](https://www.nikkei.com/article/DGXZQOUC165R80W6A110C2000000/)、[米AI新興Gensparkトップ「世界で7000法人が利用、日本で1億ドル投資」| 日本経済新聞(2026年7月26日)](https://www.nikkei.com/article/DGXZQOUC218PT0R20C26A7000000/)、[これから3年間で1億ドル投資、Gensparkが日本市場に描く成長戦略 | Forbes JAPAN(2026年8月29日)](https://forbesjapan.com/articles/detail/103709/page3)、[日本初の公式代理店として「Genspark」の取り扱いを開始 | ソースネクスト(2025年11月28日)](https://sourcenext.co.jp/pressrelease_html/JS/2025/2025112801)、[Genspark、法人向けプラン「Team」 請求書払いに対応 | Impress Watch(2026年6月5日)](https://www.watch.impress.co.jp/docs/news/2114812.html)、[Genspark Launches AI Workspace 2.0 as It Crosses $100M ARR | BusinessWire](https://www.businesswire.com/news/home/20260128322682/en/Genspark-Launches-AI-Workspace-2.0-as-It-Crosses-%24100M-ARR-and-Tops-off-%24300M-Series-B)、[Genspark Claw Launches as Genspark's First "AI Employee" … Surpasses $200M Annual Run Rate | BusinessWire](https://www.businesswire.com/news/home/20260312641003/en/Genspark-Claw-Launches-as-Gensparks-First-AI-Employee-Alongside-Genspark-AI-Workspace-3.0-as-the-Company-Surpasses-%24200M-Annual-Run-Rate-and-Extends-Series-B-to-%24385M-and-Reaches-near-%241.6B-Valuation)、[Genspark hits $2.6B valuation with $100M extension | Axios Pro(2026年6月11日)](https://www.axios.com/pro/enterprise-software-deals/2026/06/11/genspark-extension-agentic-workplace)
- **注記**: genspark.aiの料金ページ・ブログは本セッションから直接取得できなかった(403)が、同ドメインの公式ヘルプセンター(英語版・日本語版)は取得して本文を確認した。BusinessWire本文・Axios Pro本文は直接取得できず、資金調達・ARRの数値は前回までの出典と検索結果の突き合わせによる

### 2026-08-20: GenOffice(無料オープンソース版デスクトップオフィス)を反映して最新化
- **内容**: 2026年8月3日公開の無料オープンソース・デスクトップ版オフィススイート「GenOffice」(Apache 2.0ライセンス、Word/Excel/PowerPoint/PDF/Markdown対応、macOS・Windows・Linux対応)を新設。オフライン編集は無料・広告なしだが、Web検索を伴うAI機能はクレジット消費という無料/有料の境界を「使いどころ・使い分け」「実務での使い方」「注意点」の各節に追記。クラウド版AI Workspace 6.0・料金プラン・企業動向(評価額26億ドル、ARR2.5億ドル超、法人契約7,000社超、月間アクティブユーザー200万人超)は2026年8月時点でも同水準であることを確認
- **出典**: [Genspark Open Sources GenOffice: A Free, Ad-Free AI Office Suite for macOS and Windows with Docs, Sheets, Slides, PDF | MarkTechPost](https://www.marktechpost.com/2026/08/03/genspark-open-sources-genoffice-a-free-ad-free-ai-office-suite-for-macos-and-windows-with-docs-sheets-slides-pdf/)、[Genspark Open Sources GenOffice: The AI-Native Desktop Alternative To Microsoft Office | Open Source For You](https://www.opensourceforu.com/2026/08/genspark-open-sources-genoffice-the-ai-native-desktop-alternative-to-microsoft-office/)、[GenOffice - genspark-ai/genoffice | GitHub](https://github.com/genspark-ai/genoffice)、[GenOffice Open-Source AI Office Suite — Aug 2026 | explainx.ai](https://explainx.ai/blog/genspark-genoffice-open-source-ai-office-august-2026)、[GenOffice: Genspark Ships an AI Office Suite in One Week | Enera](https://www.eneralabs.com/blog/genspark-genoffice-ai-native-office-enterprise-2026/)、[Genspark Inc. Revenue 2026: $250M ARR, $2.6B Valuation | Latka](https://getlatka.com/companies/genspark.ai)、[Genspark Credits Explained: How Plus, Pro, and Free Plan Credits Actually Burn | Scribe](https://scribehow.com/page/Genspark_Credits_Explained_How_Plus_Pro_and_Free_Plan_Credits_Actually_Burn__0spWBp8XQyqyWUsRWyK-Sg)、[Genspark AI Review 2026: Sparkpages, Super Agent, and the Real Costs | Cybernews](https://cybernews.com/ai-tools/genspark-ai-review/)
- **注記**: genspark.ai公式サイト(pricing・blog・genoffice配下)は本セッションから直接アクセスできず(egressブロック)、GitHub上の公式リポジトリと複数の第三者記事・レビュー記事の突き合わせに基づく記述を含む

### 2026-07-23: 2026年7月時点の最新機能・料金・企業動向に更新
- **内容**: 2026年7月21日公開の「AI Workspace 6.0」(SecondBrain・SecondBrain Note・GenTeam・GenMail・AI Design・AgentBase)を反映し、2026年3〜6月のWorkspace 3.0/4.0・Claw for Desktop・シリーズB拡大(評価額26億ドル、累計調達額約6.45億ドル)・ARR2.5億ドル・法人契約7,000社超などの最新数値を追記。比較表にNotebookLMを追加し、Perplexityの料金・機能変化(無制限Pro Search、Labsの表・レポート生成)を反映。SecondBrain等の常時記憶機能に関する情報管理上の注意点を新設
- **出典**: [Genspark Unveils AI Workspace 6.0(Morningstar/BusinessWire転載)](https://www.morningstar.com/news/business-wire/20260721503339/genspark-unveils-ai-workspace-60-betting-ais-next-breakthrough-isnt-models-its-context)、[Genspark Unveils "AI Workspace 6.0" with "SecondBrain" Memory System and First-Ever Hardware | BigGo Finance](https://finance.biggo.com/news/e3a7966e-8c4f-4a13-84ad-517f81c529e5)、[Genspark Unveils AI Workspace 6.0 | Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/genspark-unveils-ai-workspace-6-150700549.html)、[Genspark Launches Genspark Claw for Desktop and Microsoft Office Integration with AI Workspace 4.0 | Morningstar](https://www.morningstar.com/news/business-wire/20260408545044/genspark-launches-genspark-claw-for-desktop-and-microsoft-office-integration-with-ai-workspace-40-bringing-ai-to-local-files-and-everyday-work-apps)、[Genspark Claw Launches as Genspark's First "AI Employee", Alongside AI Workspace 3.0 | BusinessWire](https://www.businesswire.com/news/home/20260312641003/en/Genspark-Claw-Launches-as-Gensparks-First-AI-Employee-Alongside-Genspark-AI-Workspace-3.0-as-the-Company-Surpasses-%24200M-Annual-Run-Rate-and-Extends-Series-B-to-%24385M-and-Reaches-near-%241.6B-Valuation)、[Genspark - 2026 Company Profile, Funding & Competitors | Tracxn](https://tracxn.com/d/companies/genspark/__DlTsNPTygT2CGPOJLBFzdx5Sw1bv2C7rP7f8bbYirtg)、[Genspark.ai Extends Series B to $485M at $2.6B Post-Money Valuation | Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/genspark-ai-extends-series-b-131000248.html)、[Genspark launches Custom Super Agent and Super Agent Store | TestingCatalog](https://www.testingcatalog.com/genspark-launches-custom-super-agent-and-super-agent-store/)、[New Genspark browser brings AI assistant to every webpage | TestingCatalog](https://www.testingcatalog.com/new-genspark-browser-brings-ai-assistant-to-every-webpage/)、[Genspark AI Pricing 2026: Free, Plus & Pro Plans Compared | Felloai](https://felloai.com/genspark-ai-pricing/)、[Genspark Pricing Plans In 2026 | AffiliateBooster](https://www.affiliatebooster.com/genspark-pricing/)、[Team & Enterprise Plans | Genspark Help Center(検索結果からの要約)](https://www.genspark.ai/helpcenter/team-enterprise-plans)、[Perplexity Pricing 2026 | Finout](https://www.finout.io/blog/perplexity-pricing-in-2026)、[Perplexity vs NotebookLM (2026) | T-Minus AI](https://www.tminusai.com/ai-tools/compare/perplexity-vs-notebooklm)、[Genspark使い方登録から全機能を完全解説【2026年5月版】| dospara](https://www.dospara.co.jp/ai-pc/tfc-ai-genspark-how-to-use-guide.html)
- **注記**: genspark.ai公式サイト(pricing・blog・helpcenter配下のページ)は本セッションから直接アクセスできず(403エラー)、検索エンジンのスニペットおよび複数の第三者記事・プレスリリース転載記事の突き合わせに基づく記述を含む。GenSparkはサービスの重心・料金体系の変更が非常に頻繁なため、業務利用・記事化の前には必ず公式サイトで最新情報を確認すること

### 2026-07-06: 初版執筆
- **内容**: GenSparkの概要(Mixture-of-Agentsアーキテクチャ、Sparkpage、Super Agent、Call For Me等の主要機能)、Perplexity・ChatGPT・Geminiとの比較表、料金プラン(Free/Plus/Pro/Business)、日本語対応状況、注意点を整理
- **出典**: [Genspark Pricing Page(公式)](https://www.genspark.ai/pricing)、[Genspark Membership Plans(公式ヘルプセンター)](https://www.genspark.ai/helpcenter?doc=general_Membership_Plans)、[Genspark AI Pricing 2026: Free, Plus & Pro Plans Compared | Felloai](https://felloai.com/genspark-ai-pricing/)、[Genspark（ジェンスパーク）とは？AIエージェント機能の使い方・料金、ChatGPTとの違い | mieru-ca](https://mieru-ca.com/ai-seo/genspark/)、[Genspark（ジェンスパーク）の使い方とは？ | アイスマイリー](https://aismiley.co.jp/ai_news/what-is-genspark/)、[Genspark AIとは？Perplexityとの違いや便利機能を解説 | WEEL](https://weel.co.jp/media/innovator/genspark-ai/)、[Genspark - AI Wiki](https://aiwiki.ai/wiki/genspark)、[Genspark ships no-code personal agents with GPT-4.1 and OpenAI Realtime API | OpenAI](https://openai.com/index/genspark/)、[Hands-On Guide to Genspark: Super Agent, Tools, Use Cases | whytryai](https://www.whytryai.com/p/genspark-beginner-guide)、[How Genspark Went From $0 to $2.6 Billion in Under Two Years | TIGI](https://theimpactfulglobalindian.com/articles/genspark-s-2-6-billion-valuation-shows-the-ai-funding-frenzy-isn-t-slowing)、[Genspark.ai Extends Series B to $485M, at $2.6 Billion Valuation | FinSMEs](https://www.finsmes.com/2026/06/genspark-ai-extends-series-b-to-485m-at-2-6-billion-valuation.html)、[Genspark Expands Its "AI Workspace" With OpenAI, Anthropic, and Microsoft | Tech Times](https://www.techtimes.com/articles/319240/20260629/genspark-expands-its-ai-workspace-openai-anthropic-microsoft.htm)、[GenSparkは日本語対応しているの？設定方法と利用 | ai-dounyu](https://www.ai-dounyu.com/articles/genspark-japanese)
- **注記**: genspark.ai公式サイト・アイスマイリー・WEEL等の一部ページは本セッションから直接アクセスできず(403エラー)、検索エンジンのスニペットおよび複数の第三者記事の突き合わせに基づく記述を含む。GenSparkはサービスの重心・料金体系の変更が非常に頻繁なため、業務利用・記事化の前には必ず公式サイトで最新情報を確認すること
