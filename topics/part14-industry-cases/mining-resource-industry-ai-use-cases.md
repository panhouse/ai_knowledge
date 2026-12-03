---
title: 鉱業・資源開発における生成AI活用事例
part: 14
chapter: "第12章 その他・未分類"
tags: [鉱業, 資源開発, 生成AI活用事例, 商社, 予知保全, RAG, 自律運搬]
created: 2026-08-23
updated: 2026-12-03
---

# 鉱業・資源開発における生成AI活用事例

## これは何か

鉱業・資源開発(金属鉱山、石炭、石油・天然ガスの上流、レアメタルなど)は、
国内に鉱山そのものが乏しい日本では「商社・重機メーカー・資源機構が海外の
鉱山事業にどう関わるか」という形で語られることが多い業界である。生成AIは
ここでは鉱床そのものを掘り当てる主役ではなく、①資源メジャー・商社の
社内文書・地質データを検索・要約する「知識エージェント」、②商品先物取引の
アルゴリズムを自動生成する「市況予測エンジン」、③自律運搬・掘削の安全教育や
ヒヤリペーパー化を支える「コンテンツ生成」の3領域で存在感を増している。
鉱床の発見自体は従来型の機械学習(異常検知・パターン認識)が担い、生成AI(LLM)は
その前後工程を効率化する後段レイヤーとして重なりつつある構図は、鉄鋼・製造業と
共通する。

## 仕組み・背景

鉱業は「大量の地質・センサー・機械データを持つが、専門知識に依存する」業界の
典型で、①ボーリング調査や衛星データなど鉱床探査に使う構造化データの解析
(従来型ML)、②社内マニュアル・過去の技術文書・年次計画資料など非構造化データの
検索・要約(生成AI/LLM)という2種類のAIが並行して使われている。KoBold Metals
(米・AI駆動型鉱業スタートアップ、ビル・ゲイツやジェフ・ベゾスに加え三菱商事も
出資)は、衛星画像・地質データ・過去の探査記録を機械学習で解析し、ザンビアの
Copperbelt地域で銅品位約5%(過去100年のザンビア発見の中でも最高品位級)の
大規模銅鉱床を発見、2030年までに年間30万トン以上を生産する見込みのMingomba鉱山
につながった([mining.com](https://www.mining.com/gates-bazos-backed-kobold-metals-raises-537-million-in-race-for-critical-minerals/), [Fortune](https://fortune.com/2025/01/02/kobold-mining-jeff-bezos-bill-gates-investment-round-copper-lithium/))。
一方、Rio Tintoは「GPT型知識エージェント」を構築し、数百件に及ぶ社内文書から
年次計画策定(Annual Planning Review)に必要な知見を抽出・引用する仕組みを
運用しており、こちらは典型的なRAG(検索拡張生成)型の生成AI活用である
([letsdatascience.com](https://letsdatascience.com/news/rio-tinto-builds-ai-assistant-documenting-metpro-system-8fc80d5d))。

## 使いどころ・使い分け

| 課題 | 向いている打ち手 | 生成AI(LLM)か従来型MLか | 事例 |
|---|---|---|---|
| 鉱床の探査・ターゲット選定 | 衛星データ・地質データの機械学習解析 | 従来型ML(生成AIは補助的) | KoBold Metalsのザンビア銅鉱床発見 |
| 無人ダンプトラックによる自律運搬 | 自動運転システム(AHS) | 従来型ML+コンピュータビジョン | コマツAHS、世界6か国で稼働・2026年4月に累計導入1,000台達成 |
| 設備の予知保全 | IoTセンサー×AIの異常検知 | 従来型ML | BHPがIBM Maximo+IoTで400台以上の主要設備を監視 |
| 社内文書・技術知見の検索 | RAG型の生成AIチャットボット | 生成AI | Rio TintoのGPT型知識エージェント、INPEXの社内規定検索AI「AIR」 |
| 商品先物取引のアルゴリズム開発 | 生成AIによるアルゴリズム自動生成 | 生成AI | 三井物産の資源先物取引AI |
| 安全教育・ヒヤリハット再現 | 動画生成AI | 生成AI | 危険シーンを撮影ゼロで再現する安全教育コンテンツ生成 |
| 掘削工事の自動化 | 生成AIを組み込んだボーリングマシン制御 | 生成AI+従来型ML | 鉱研工業が2026年度からの中期経営計画に掘削自動化を明記 |

**使い分けの目安**: 「鉱床を見つける・機械を自律走行させる」という物理世界の
判断は今も従来型MLが中心。生成AIが強いのは「文書を検索・要約する」
「市況データから取引ロジックの草案を作る」「安全教育のコンテンツを作る」という
言葉・パターンを扱う領域であり、両者を組み合わせて使うのが実務上の設計になる。

## 実務での使い方

- **商社の資源事業とAI投資**: 三菱商事はAI駆動型鉱業スタートアップKoBold Metals
  への出資者に名を連ね、AIによる資源探査に間接的に関与している
  ([Fortune](https://fortune.com/2025/01/02/kobold-mining-jeff-bezos-bill-gates-investment-round-copper-lithium/))。
  三井物産は非鉄金属・エネルギーの商品先物取引で、基盤システムとは別の生成AIを
  使いアルゴリズムを自動生成・改善する独自の取引を2025年3月に開始し、
  取引先の資源調達価格の安定化につなげている。予測精度向上にはGoogleの
  データ分析コンテスト「Kaggle」も活用し、2026年ごろにはシステムの外部販売・
  協業も視野に入れている([日本経済新聞](https://www.nikkei.com/article/DGXZQOUC156SP0V10C25A1000000/))
- **資源メジャーの社内知識エージェント**: Rio Tintoは、アルミニウム部門の
  30年前から稼働する製造システム「Metpro」の知識・依存関係・判断ロジックを
  文書化するAIアシスタントを構築し、退職などで失われがちな運用ノウハウを
  形式知化した。年次計画策定(Annual Planning Review)向けにも、GPT型の
  知識エージェントが数百件の社内文書から要点を引用付きで抽出する仕組みを
  運用している([letsdatascience.com](https://letsdatascience.com/news/rio-tinto-builds-ai-assistant-documenting-metpro-system-8fc80d5d))
- **石油・天然ガス上流での社内規定検索AI**: INPEXは2024年に社内組織
  「AIR(AI Realization)」を設置し、社員が社内規定・ルール・技術ガイドラインを
  検索・照会できる自社セキュア環境の生成AIアプリケーションを構築。
  情報セキュリティ・機密性が重視される資源業界特有の事情から、外部の汎用
  ChatGPT等ではなく自社構築のRAG環境を選んでいる([INPEX](https://www.inpex.com/business/technology/dx/))
- **自律運搬システム(AHS)の拡大**: コマツの無人ダンプトラック運行システム
  「AHS」は2008年の世界初商用導入以来、世界6か国で鉄鉱石・銅・オイルサンド・
  石炭・金などの資源運搬に24時間365日稼働し、2026年4月に累計導入台数
  1,000台(米Barrick Mining CorporationのNevada Gold Minesに導入)、
  累計運搬量115億トンを達成した。生成AI単体の技術ではないが、遠隔監視・
  異常検知の高度化にAIが組み込まれつつあり、コマツはトヨタ自動車と
  AHS上を自律走行する軽車両(ALV)の共同開発も進めている
  ([kikai-news.net](https://kikai-news.net/2026/04/22/%e3%82%b3%e3%83%9e%e3%83%84%e3%80%81%e8%b6%85%e5%a4%a7%e5%9e%8b%e8%87%aa%e5%8b%95%e9%81%8b%e8%bb%a2%e3%83%80%e3%83%b3%e3%83%97%e3%83%88%e3%83%a9%e3%83%83%e3%82%af%e7%b4%af%e8%a8%881000%e5%8f%b0/), [Bloomberg](https://www.bloomberg.com/jp/news/articles/2025-09-09/T2AXJEGOT0JO00))
- **予知保全・安全管理**: BHPはIBM Maximoと現場のIoTセンサーを統合し、
  運搬トラック・ショベル・ドリル・破砕設備など400台以上の主要設備を
  リアルタイム監視する予知保全プログラムを展開。現場作業員がハザードを
  即座に音声入力で登録できるモバイルアプリも導入し、重大事故につながる
  前段のリスクパターンを検知する取り組みを進めている
  ([discoveryalert.com.au](https://discoveryalert.com.au/bhp-artificial-intelligence-mining-2026/))。
  国内の建設・鉱山現場でも、危険シーンを実写せずに動画生成AIで再現し
  ヒヤリハット教育コンテンツを低コストで作る手法が広がっている
- **掘削工事の自動化への生成AI組み込み**: 国内のボーリング(掘削調査)専業
  企業である鉱研工業は、2030年度を見据えた2026年度開始の新中期経営計画に、
  主力の全自動ボーリングマシンへの生成AI搭載による自動化レベル向上を
  盛り込む方針を示した([ニュースイッチ](https://newswitch.jp/p/45989))
- **非鉄金属大手の需要側でのAI関連特需**: 住友金属鉱山は、生成AIの普及に伴う
  データセンター向け需要拡大と銅・金など非鉄金属価格の上昇を背景に、
  2027年3月期の連結純利益(IFRS)が前期比23%増の2,160億円になる見通しを
  発表。通信機器・半導体向けの新材料事業では、生成AIやEV向け需要を見込み
  利益を2倍の100億円以上に伸ばす方針([日本経済新聞](https://www.nikkei.com/article/DGXZQOUC171360X11C25A1000000/))。
  これは「鉱業がAIを使う」のではなく「AI需要が鉱業の収益を左右する」という
  逆方向の関係で、資源業界を語る際に併せて押さえておきたい視点である
- **国の資源機構による生成AI活用の外部支援活用**: JOGMEC(エネルギー・金属
  鉱物資源機構)は「生成AI活用コンサルティング及び業務支援」の公募を実施し、
  地質・資源探査業務への生成AI導入を外部専門家の支援を受けながら進めている
  ([JOGMEC](https://www.jogmec.go.jp/news/bid/bid_10_01279.html))

## 導入事例カタログ

鉱業・資源開発の領域で、実名の企業が生成AI(LLM)を社内業務に組み込んだ事例を集めた。
上の本文で扱った鉱床探査AI・自律運搬・予知保全のような従来型の機械学習ではなく、
出典が生成AI・LLM・GPT・Copilotの利用を明記しているものだけを選んでいる。
Rio TintoとINPEXは本文でも触れているが、カードでは一次情報や別の取材記事で確認できた
詳細を補っている。海外事例はその旨を見出しに明記した。

### Codelco(チリの銅生産会社、海外) — 対象業務: 社内情報の検索、入札支援、報告書・資料作成、調達・法務・サステナビリティ業務
- **導入形態**: 汎用チャットAI活用(Microsoft 365 Copilotを配布し、Microsoftの技術で業務別のエージェントも開発)
- **段階**: 部門展開(各事業部と本社部門に5,500ライセンスを配布。展開拡大に向けて社内ルールを整備中)
- **やったこと**: Microsoftと結んだ協定の一環として、Microsoft 365 Copilotのライセンス5,500件を各事業部・本社部門の社員に配布した。社員は社内情報への素早いアクセス、入札の支援、報告書・プレゼン資料・社内外向け文書の作成に使っている。あわせて業務を支援するエージェントを開発し、調達(Abastecimiento)・法務・サステナビリティの各部門で使い始めた。展開を広げる前に、AIの倫理的で責任ある利用のための社内枠組みを定め、社内で作るエージェントにはサイバーセキュリティの審査を義務付けた。社内の推進役「Impulsores Digitales(デジタル推進者)」は600人の枠に3日で900人が応募した
- **効果**: 数値公表なし(2026年9月24日時点・自社公表。発表に含まれる「AIの効果の67%は組織的要因で説明できる」などの数値はMicrosoftの調査「Work Trend Index 2026」のもので、Codelco社内の実績ではない)
- **学べること**: ライセンス配布と同時に、社内推進役のネットワーク・利用ルール・自作エージェントのセキュリティ審査をセットで用意すると、展開を広げる段階でつまずきにくい
- **出典**: [Codelco impulsa el uso de inteligencia artificial con Microsoft 365 Copilot(Codelco、2026年9月24日)](https://www.codelco.com/prensa/2026/codelco-impulsa-el-uso-de-inteligencia-artificial-con-microsoft-365-copilot) / 最終確認日: 2026-12-03

### Ma'aden(サウジアラビアの鉱業・金属会社、1997年設立、海外) — 対象業務: 社内規程の照会、資料・メール・議事録の作成、文書要約
- **導入形態**: 汎用チャットAI活用(Microsoft 365 Copilot、Copilot Studio、Azure OpenAI Serviceを利用)
- **段階**: 部門展開(まず早期導入者に配布した「第1段階」の取り組みとして紹介)
- **やったこと**: Microsoft 365 Copilotを、規程についての素早い回答、プレゼン資料・メール・議事録の下書き、内容の要約などに使っている。Copilot Studioでは、ガバナンス文書を扱うエージェントと、権限委譲(決裁権限)の規程を扱うエージェントを作り、Teamsから社内文書を検索できるようにした。展開にあたっては、意図的に早期導入者からCopilotを配り、各事業部門・本社部門から推進役(チャンピオン)を任命して研修を受けさせた。今後は、知識を身に付けた社員が自分用のエージェントを作れるようにする方針
- **効果**: Copilot利用者が第1段階だけで月最大2,200時間を削減、Microsoft 365 Copilotの利用は36,600回超(2025年1月29日掲載時点・ベンダー公表。Microsoftの導入事例ページの数値で、算定方法は示されていない)
- **学べること**: 決裁権限や社内規程のように「誰もが何度も確認する文書」を専用エージェントにすると、汎用Copilotより用途が明確で社内に定着させやすい
- **出典**: [Ma'aden 導入事例(Microsoft カスタマーストーリー、2025年1月29日)](https://www.microsoft.com/en/customers/story/21514-maaden-microsoft-365-copilot) / 最終確認日: 2026-12-03

### Roy Hill(西オーストラリアの鉄鉱石鉱山会社、海外) — 対象業務: 生産データ・社内規程・人事情報の照会
- **導入形態**: 内製(Azure OpenAI Service経由でOpenAIのGPTモデルを使う社内チャットボット「RoyBot」を構築)
- **段階**: 全社展開(全従業員向けに開発。初期版は概念実証(PoC)として構築し、その後アップデートを重ねた)
- **やったこと**: 2022年末に会長のジーナ・ラインハート氏が幹部にChatGPTの活用を促したことを受け、2023年3月に全従業員向けの社内版チャットボット「RoyBot」の開発を始めた。生産データ・社内規程や手順・人事の一般情報について自然言語で質問でき、文書管理システム・社内Wiki・タスク管理システム・イントラネットの内容を参照して答える。職務記述書の作成支援や社内の人・ポジションの検索にも使え、利用者のフィードバックを集める機能で改善を続けている
- **効果**: 従業員の約30%が日常的に利用(2023年8月14日掲載時点・ベンダー公表。Microsoftオーストラリアのニュースページの数値)
- **学べること**: 経営トップがChatGPTの活用を促し、社内文書につないだ専用チャットボットを全社員に開放すると、汎用ツールを禁止せずに安全な受け皿を用意できる
- **出典**: [Introducing RoyBot: Roy Hill's innovative AI tool boosting employee productivity at scale(Microsoft News Centre Australia、2023年8月14日)](https://news.microsoft.com/en-au/features/introducing-roybot-roy-hills-innovative-ai-tool-boosting-employee-productivity-at-scale/) / 最終確認日: 2026-12-03

### INPEX(石油・天然ガス開発会社、本社東京都港区) — 対象業務: 社内マニュアル検索、多言語翻訳、文書・コード作成
- **導入形態**: 専用SaaS導入(ユーザーローカルの対話型生成AI環境「ユーザーローカル ChatAI」を採用し、自社環境「AIR ChatGPT」を構築)
- **段階**: 全社展開(社員約3,000人が対象)
- **やったこと**: 2023年から全社的なデジタル戦略の一環として生成AIの活用を進め、当初はMicrosoft Azure上に構築した生成AIシステムを社内に展開した。その後、用途に応じて複数のLLMを選べることと、社内文書を検索して答えるRAG(検索拡張生成)機能を条件に「ユーザーローカル ChatAI」を採用し、社員約3,000人が使う環境に移行した。社内マニュアルの検索、多言語翻訳、各種文書やコードの作成に使っている
- **効果**: 数値公表なし(2025年4月10日掲載時点・第三者取材。利用者が広がったという定性的な記述のみ)
- **学べること**: 最初に作った自社環境に固執せず、「複数LLMの切り替え」「社内文書のRAG」という要件が固まった段階で既製のサービスに乗り換えるのも現実的な選択肢になる
- **出典**: [石油開発のINPEX、社員3000人が利用する生成AI環境を構築、マルチLLM/RAGを活用(IT Leaders、2025年4月10日)](https://it.impress.co.jp/articles/-/27718) / 最終確認日: 2026-12-03

### Rio Tinto(資源メジャー、海外) — 対象業務: 年次計画レビュー(Annual Planning Review)向けの社内知識検索
- **導入形態**: 内製(データ&アナリティクス部門が生成AI・LLMを使って構築)
- **段階**: 部門展開(年次計画レビューのワークショップ向けに構築)
- **やったこと**: データ&アナリティクス部門のシニアデータサイエンティストが中心となり、年次計画レビューのワークショップ向けに「GPT型の知識エージェント」を開発した。生成AIとLLMを使い、社内の複数チームと連携して作り上げた。本文で触れた、30年前から稼働する製造システム「Metpro」の文書化AIとは別の取り組み
- **効果**: 開発期間3週間で提供(2024年7月25日更新時点・自社公表。それ以前の数か月の技術的な蓄積があったうえでの期間とされる)。業務上の効果の数値は公表されていない
- **学べること**: 計画会議のように期日が決まった社内イベントに合わせて対象文書を絞った知識エージェントを作ると、短期間でも形にしやすい
- **出典**: [データサイエンティストの紹介記事(Rio Tinto、2024年7月25日更新)](https://www.riotinto.com/en/news/stories/using-ai-data-science-for-better-operations) / 最終確認日: 2026-12-03

### 事例から見える傾向

- **最初の用途は「社内文書の検索・照会」に集まる**: 5件すべてが、社内規程・マニュアル・計画資料・生産データなどの社内情報を探して答える用途から入っている。拠点が遠隔地に散らばり、手順や規程の確認が多い資源業界では、まずここから効果が出やすい
- **汎用Copilotと業務別エージェントの二段構え**: CodelcoとMa'adenは、Microsoft 365 Copilotを広く配ったうえで、調達・法務・決裁権限など特定業務向けのエージェントを別に作っている。全社配布と、効果の大きい業務への作り込みを並行させる形が増えている
- **推進役とルールづくりを先に置く**: Codelcoの「デジタル推進者」600人、Ma'adenの部門ごとのチャンピオン、Codelcoのエージェントのセキュリティ審査のように、展開を広げる前に人と社内ルールを用意している。ツールを配るだけで終わらせない設計が共通している
- **効果の数値はまだ少ない**: 数値を公表しているのはMa'aden(削減時間)とRoy Hill(利用率)のみで、いずれもMicrosoftの発信によるベンダー公表である。自社で導入する場合は、検索にかかる時間や問い合わせ件数など、導入前の数値を先に測っておく必要がある

## 注意点・よくある誤解

- **「AIが鉱床を発見した」の大半は生成AI(LLM)ではない**: KoBold MetalsやRio
  Tintoの探査AIは、衛星データ・地質データを解析する従来型の機械学習モデルが
  中核であり、ChatGPTのような対話型生成AIとは別物である。取材記事やニュースで
  「AIが鉱脈を見つけた」と表現されていても、実態は異常検知・パターン認識の
  機械学習である場合が多く、記事化の際は生成AIの事例と混同しないよう注意する
- **国内の一次情報は薄く、海外資源メジャー・商社経由の事例に偏る**: 日本国内に
  大規模な金属鉱山はほとんど存在しないため、業界を語る際の実例は
  Rio Tinto・BHP・KoBold Metalsなど海外資源メジャーと、そこに出資・機材供給・
  取引で関わる日本の商社(三菱商事・三井物産)・重機メーカー(コマツ)・
  資源機構(JOGMEC)の事例が中心になる。「日本の鉱業」というより「資源
  ビジネスに関わる日本企業のAI活用」と捉えるのが実態に近い
- **自律運搬・掘削の自動化は安全性が最優先**: 無人ダンプトラックやボーリング
  マシンの自動化にAIを組み込む際、ハルシネーションや誤判定が重大事故に
  直結しうる。コマツのAHSのような実績のあるシステムも段階的な導入拡大を
  経ており、生成AIを安全性が求められる操業判断にそのまま使う設計は避け、
  人間の監督・介入余地を残す体制が前提になる
- **AI関連需要と生成AI活用は別軸で整理する**: 住友金属鉱山の増益のように
  「データセンター向け需要拡大による資源価格上昇」と「自社での生成AI活用」は
  別の話である。記事化の際、「資源業界とAI」というテーマを扱う場合はこの
  2つの軸(AIが資源需要を生む側/資源企業がAIを使う側)を分けて整理すると
  読者に伝わりやすい

## 最初の一歩

資源・原材料の調達や商品先物に関わる部門がある場合、まず「社内の過去の
技術文書・調達契約・市況レポートのうち、繰り返し検索されているもの」を
1つ選び、RAG型のチャットボットで検索できるようにする小さな検証から
始めるとよい。Rio TintoやINPEXの知識エージェントも、この規模の
社内文書検索から始まっている。

## 関連トピック

- [商社・卸売業における生成AI活用事例](trading-wholesale-ai-use-cases.md)
- [エネルギー・電力・インフラにおける生成AI活用事例](energy-infrastructure-ai-use-cases.md)
- [化学・素材業界における生成AI活用事例](chemical-materials-industry-ai-use-cases.md)
- [林業・水産業における生成AI活用事例](forestry-fisheries-ai-use-cases.md)
- [RAG(検索拡張生成)の基本](../part07-data-analysis/rag-basics.md)

## 更新履歴

### 2026-12-03: 導入事例カタログを新設(Codelco/Ma'aden/Roy Hill/INPEX/Rio Tinto)
- **内容**: 生成AI(LLM)の社内導入を出典で確認できた5社の事例カードを「導入事例カタログ」として新設し、「事例から見える傾向」を追加
- **出典**: [Codelco](https://www.codelco.com/prensa/2026/codelco-impulsa-el-uso-de-inteligencia-artificial-con-microsoft-365-copilot), [Microsoft(Ma'aden)](https://www.microsoft.com/en/customers/story/21514-maaden-microsoft-365-copilot), [Microsoft News Centre Australia(Roy Hill)](https://news.microsoft.com/en-au/features/introducing-roybot-roy-hills-innovative-ai-tool-boosting-employee-productivity-at-scale/), [IT Leaders(INPEX)](https://it.impress.co.jp/articles/-/27718), [Rio Tinto](https://www.riotinto.com/en/news/stories/using-ai-data-science-for-better-operations)

### 2026-08-23: 初版執筆
- **内容**: KoBold Metalsのザンビア銅鉱床発見、Rio TintoのGPT型知識エージェント、三井物産の資源先物取引AI、コマツAHSの累計1,000台導入、BHPの予知保全・安全管理、INPEXの社内規定検索AI「AIR」、鉱研工業の掘削自動化計画、住友金属鉱山のAI需要特需などを整理
- **出典**: [mining.com](https://www.mining.com/gates-bazos-backed-kobold-metals-raises-537-million-in-race-for-critical-minerals/), [Fortune](https://fortune.com/2025/01/02/kobold-mining-jeff-bezos-bill-gates-investment-round-copper-lithium/), [letsdatascience.com](https://letsdatascience.com/news/rio-tinto-builds-ai-assistant-documenting-metpro-system-8fc80d5d), [日本経済新聞(三井物産)](https://www.nikkei.com/article/DGXZQOUC156SP0V10C25A1000000/), [日本経済新聞(住友金属鉱山)](https://www.nikkei.com/article/DGXZQOUC171360X11C25A1000000/), [INPEX](https://www.inpex.com/business/technology/dx/), [kikai-news.net](https://kikai-news.net/2026/04/22/%e3%82%b3%e3%83%9e%e3%83%84%e3%80%81%e8%b6%85%e5%a4%a7%e5%9e%8b%e8%87%aa%e5%8b%95%e9%81%8b%e8%bb%a2%e3%83%80%e3%83%b3%e3%83%97%e3%83%88%e3%83%a9%e3%83%83%e3%82%af%e7%b4%af%e8%a8%881000%e5%8f%b0/), [Bloomberg](https://www.bloomberg.com/jp/news/articles/2025-09-09/T2AXJEGOT0JO00), [discoveryalert.com.au](https://discoveryalert.com.au/bhp-artificial-intelligence-mining-2026/), [ニュースイッチ(鉱研工業)](https://newswitch.jp/p/45989), [JOGMEC](https://www.jogmec.go.jp/news/bid/bid_10_01279.html)
