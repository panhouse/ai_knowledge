---
title: 自動車業界における生成AI活用事例
part: 14
chapter: "第12章 その他・未分類"
tags: [自動車業界, 生成AI活用事例, ディーラー, 車載AIアシスタント, アフターサービス, マーケティング]
created: 2026-07-14
updated: 2027-01-01
---

# 自動車業界における生成AI活用事例

## これは何か

自動車業界は「設計・生産」だけでなく、車を売る・使う・直すという顧客接点の
すべてに生成AIが入り込み始めている業種である。本ページは、そのうち
**ディーラーの販売・接客、アフターサービス・整備、車載AIアシスタント、
マーケティング・スペックシート作成**という、自動車「業界」ならではの
生成AI活用事例を整理する事例カタログである。

なお、車両そのものの設計・製造工程での生成AI活用(トヨタ・リサーチ・
インスティテュートの生成AI車両設計ツールなど)は
[製造業における生成AI活用事例](manufacturing-ai-use-cases.md)で扱っており、
本ページでは重複を避けて詳しく触れない。本ページは「工場の外」、
すなわち販売店・顧客・運転席で起きている活用に焦点を当てる。

## 業務工程別の活用マップ

| 工程 | 課題 | AI・生成AIの役割 | 代表事例(本ページ内) |
|---|---|---|---|
| 販売・接客(ディーラー) | 商談内容が営業担当者の記憶・メモに依存し、要望の聞き漏らしや「言った言わない」が発生 | 商談の音声をリアルタイムで文字起こし・要約し、顧客の要望をデータ化 | トヨタ系列ディーラー(青森トヨタ自動車ほか)のAI商談支援ツール |
| 販売・接客(問い合わせ対応) | 営業時間外や繁忙期に問い合わせ対応が追いつかず、機会損失が発生 | AIエージェントが24時間365日、車種案内から試乗予約までを自動応対 | ホンダ「My Honda」AIエージェント |
| アフターサービス・整備 | 車種・年式ごとに異なる整備手順や技術サービスブレティン(TSB、メーカーが出す修理上の注意喚起文書)を探すのに時間がかかる | 自然言語の質問でOEM整備データ・TSBを横断検索し、診断の当たりをつける | Mastertech.aiのAI整備支援プラットフォーム |
| 車載AIアシスタント | 従来のカーナビ音声操作は決まった言い回しでしか反応せず、複雑な質問に答えられない | 車載音声アシスタントに大規模言語モデル(LLM)を組み込み、自由な言い回しでの対話・知識質問への回答を実現 | Mercedes-Benz「MBUX」×ChatGPT、BMWインテリジェント・パーソナル・アシスタント×Amazon Alexa+、GM×Google Gemini、Rivian「Hey Rivian」 |
| マーケティング・スペックシート作成 | 中古車販売店が扱う掲載車両数が多く、1台ずつ魅力的な紹介文を書く時間が取れない | アクセスデータや車両情報をもとに、掲載効果の高い車種紹介コメントを自動生成 | プロトコーポレーション「MOTOR GATE AI」(グーネット) |

**読み方のコツ**: 「販売・接客」「アフターサービス」は**人手不足と対応スピード**が
課題の中心であり、生成AIは人の代わりに一次対応・一次検索を担う形で導入されている。
一方「車載AIアシスタント」は**インターフェースの高度化**が主眼で、
自動車メーカーは自社でLLMを一から開発するのではなく、OpenAI(Microsoft Azure経由)・
Google・Amazonといった既存の生成AI基盤に接続する形で提供している点が共通する。

## 代表事例の詳細

### 1. 販売・接客: トヨタ系列ディーラーのAI商談支援ツール

- **企業**: 青森トヨタ自動車株式会社などトヨタ系列の販売会社
- **課題**: 新車商談の内容は営業担当者のメモや記憶に依存しており、
  顧客の細かな要望が聞き漏れたり、「言った・言わない」のトラブルが起きたりしていた。
  また商談内容が個人の頭の中にとどまり、上司による接客状況の把握や、
  会社としての顧客ニーズの分析に活用しにくかった
- **導入したAI・仕組み**: 商談中の会話を音声認識でリアルタイムに記録し、
  生成AIが内容を要約してデータ化するAI商談支援ツール。2026年1月に青森トヨタ自動車が
  導入を発表したほか、トヨタ系列の複数の販売会社で同様の取り組みが進んでいる
- **効果・示唆**: 要望の聞き漏らし防止やトラブル防止に加え、記録作業の自動化により
  接客・手続きにかかる時間を短縮。蓄積した商談データは接客品質向上の分析だけでなく、
  将来的には顧客の潜在ニーズを商品開発に活かす狙いもあるとされる
- **自社への応用ヒント**: 「営業トークをAIに置き換える」のではなく、
  「営業担当者の後ろでAIが記録・要約する」形にした点がポイント。
  対人接客の価値を残しつつ、記録という定型作業だけをAIに渡すことで
  導入への抵抗感を下げられる。導入時は顧客への録音・AI利用の告知と同意取得を
  忘れないようにしたい

### 2. 販売・接客: ホンダ「My Honda」AIエージェント

- **企業**: 本田技研工業(ホンダセールスオペレーションジャパン)
- **課題**: ディーラーの営業時間外は顧客からの問い合わせに即応できず、
  試乗予約や車種相談の機会を逃していた
- **導入したAI・仕組み**: モバイルアプリ「My Honda」にAIエージェント基盤
  Salesforce「Agentforce」を組み込んだ「AIカーライフアドバイザー」を搭載。
  24時間365日、顧客データに基づいた最適な乗り換えタイミングの提案や
  車種・オプションの相談、トラブル時の一次切り分け、パーソナライズした
  コンテンツ提案から試乗予約の受付までを対話形式で完結できるようにした。
  ホンダセールスオペレーションジャパンが2026年6月の「Agentforce World Tour
  Tokyo 2026」で発表
- **効果・示唆**: 営業時間に縛られず顧客対応を継続できるようになり、
  問い合わせから試乗予約までの導線を短縮した。あわせて販売店スタッフ向けにも
  AIによる接客支援を導入しており、「顧客向けAI」と「販売店スタッフ支援AI」を
  両輪で進めている点が特徴。ホンダファイナンスでも以前からチャットボットによる
  問い合わせ対応を導入しており、ホンダグループ全体で顧客接点のAI化が
  段階的に進んでいる
- **自社への応用ヒント**: 「AIチャットボットで質問に答える」だけでなく、
  「試乗予約という具体的な行動(コンバージョン)まで一気通貫でつなげる」設計に
  すると、問い合わせ対応の効率化だけでなく営業機会の創出にも直結しやすい

### 3. アフターサービス・整備: Mastertech.aiのAI整備支援プラットフォーム

- **企業**: Mastertech.ai(米国コロラド州、ASE認定整備士出身者らが2023年設立)。
  2026年7月10日、独立系整備工場向けにデジタル車両点検(DVI)・ワークフロー管理
  プラットフォームを提供するAutoVitals社に買収されたと発表された。
  創業者のLinda Gray氏はAutoVitalsに参画し製品戦略を継続担当する
- **課題**: 整備士が車種・年式ごとの整備手順やTSB(技術サービスブレティン、
  メーカーが「この症状にはこの対処」と現場向けに出す注意喚起文書)を探すには、
  OBD-II診断機でエラーコードを読み取ったあと、紙・PDFのサービスマニュアルや
  社内ナレッジを手作業で探す必要があり、原因特定に時間がかかっていた。
  TSBの中には文字情報が画像として保存され、通常の検索では引っかからないものも多い
- **導入したAI・仕組み**: 自然言語の質問でOEM(自動車メーカー)純正の整備データ・
  部品図・配線図・TSB・整備士向けの労務時間ガイドを横断検索できるAIプラットフォーム。
  画像内のTSB本文もOCR(文字認識)で抽出し検索対象に含めることで、
  従来検索から漏れていた情報も拾えるようにしている
- **効果・示唆**: 業界全体では、2025年初頭に約25%だった整備工場のAI活用率が
  2026年末までに60%超に達すると見込まれており、AIによる故障診断の時間短縮効果は
  最大90%程度との報告もある
- **自社への応用ヒント**: 整備現場のAI活用は「異常を検知する」ことより
  「過去の紙・PDFの知見を自然言語で検索できるようにする」ことに価値がある。
  自社に眠っている整備マニュアル・修理記録が電子化されているかをまず確認するとよい。
  なお今回のAutoVitals買収のように、整備業界では単機能の診断AIスタートアップが
  デジタル車両点検・工場管理システムを持つ大手プラットフォームに統合される動きが
  出始めている。ツール選定時は「単体の診断AI」より「既存の工場管理システムに
  診断AIがどこまで組み込まれているか」で評価すると、将来の統合・乗り換えリスクを
  見極めやすい

### 4. 車載AIアシスタント: Mercedes-Benz「MBUX」× ChatGPT

- **企業**: メルセデス・ベンツ(Microsoft Azure OpenAI Serviceを活用)
- **課題**: 従来の車載音声アシスタントは「エアコンを22度にして」のような
  定型コマンドにしか反応できず、複雑な質問や雑談的なやり取りができなかった
- **導入したAI・仕組み**: 車載インフォテインメントシステム「MBUX」の音声アシスタントに
  Azure OpenAI Service経由でChatGPTを統合。知識を要する質問にはMicrosoft Bingで検索した
  最新情報をもとにChatGPTが自然な文章で回答する。会話履歴は最大1時間保持され、
  文脈をふまえた聞き返しにも対応する。ドイツ語・英語(英国・米国)で提供され、
  対象車種は300万台規模に拡大した。2026年に投入予定の次世代インターフェースでは、
  利用者の習慣や気分を踏まえた提案機能も予告されている
- **効果・示唆**: 「ナビ操作の音声認識」から「知識質問に答えられる対話エージェント」への
  質的な転換を、自社でLLMを開発せずクラウド大手のAI基盤を組み込む形で実現した点が特徴
- **自社への応用ヒント**: 自動車メーカー各社は車載AIを自前開発ではなく、
  OpenAI(Microsoft経由)・Google・Amazonの生成AI基盤を組み込む方式で提供している。
  BMWインテリジェント・パーソナル・アシスタントは2026年1月のCES 2026で
  Amazon Alexa+搭載の新型「iX3」を発表済みで、2026年後半にドイツ・米国の
  BMW OS 9搭載車(iX3含む)から展開予定。GMは2026年前半にシボレー・キャデラック・
  ビュイック・GMCの2022年以降モデル約400万台にGoogle Geminiの展開を完了し、
  同年半ばには日本・オーストラリア・ニュージーランド・欧州のキャデラック/コルベットにも
  対象を拡大した。さらにGMは2026年内に、Geminiを置き換えるのではなく
  **並走**させる形で、車両固有の機能(バッテリー管理や車両診断など)を担当する
  自社開発の車載AIアシスタントを投入すると発表しており、「外部基盤への接続」と
  「自社開発」を併用するハイブリッド路線に踏み出した点は要注目である。
  新興EVメーカーRivianは2026年5月に自社開発の多モーダルAI基盤
  「Rivian Unified Intelligence」上で動く「Hey Rivian」を全R1オーナー向けに
  OTA配信した(現行のGoogle Calendar連携が最初のサードパーティ連携)一方、
  将来的にAmazon Alexa+からGoogle Geminiへ音声基盤を切り替えるとの観測報道もある。
  自社に生成AIの研究開発体制がない場合でも、既存の生成AI基盤への接続という形で
  顧客接点を高度化できることを示す事例群である一方、GMのように「外部基盤+自社開発」を
  使い分ける動きも出てきており、車載AI戦略は自前開発か外部接続かの二択ではなくなりつつある

## 実務での使い方

### 中古車・新車の紹介文(スペックシート・広告文)をAIで下書きする

中古車販売店が扱う掲載車両数は多く、1台ずつ紹介文を書く時間が取れないという
課題は業界共通である。実際にプロトコーポレーションが運営する中古車情報サイト
「グーネット」向けの経営支援システムでは、AIがアクセスデータをもとに
車種紹介コメントを自動生成する機能「MOTOR GATE AI」を提供しており、
掲載車両の見積依頼・電話問い合わせ等の反応が約180%向上したと報告されている
(2020年提供開始。生成AI/LLMが普及する前からの取り組みだが、
「掲載文をAIに作らせる」発想自体は現在のChatGPT・Geminiでもそのまま応用できる)。

### ツール横断の対応付け

| 用途 | 主に使われるツール・基盤 | 備考 |
|---|---|---|
| 商談の文字起こし・要約 | ディーラー独自のAI商談支援ツール、Web会議ツールのAI議事録機能 | 汎用チャットAIの音声入力機能でも代替検討は可能だが、通話録音には別途アプリ・同意取得が必要 |
| 車種紹介文・広告文の下書き | ChatGPT、Gemini、Copilot等の汎用チャットAI | プロンプトに車両情報・ターゲット層を具体的に書き込むと精度が上がる |
| 整備マニュアル・TSB検索 | Mastertech.aiのような整備特化AI、社内RAG(検索拡張生成)システム | 汎用チャットAIに直接聞くと存在しない手順を答える(ハルシネーション)リスクが高く、自社データに接続した検索の仕組みが前提になる |
| 車載音声アシスタント | 各メーカー独自のアシスタント(MBUX、BMW IPA等)+ ChatGPT/Gemini/Alexa+基盤 | 一般ユーザーが個別に設定できるものではなく、購入した車種・年式・地域で対応状況が異なる |

## 導入事例カタログ

上の「代表事例の詳細」(トヨタ系列ディーラー・ホンダ・Mastertech.ai・メルセデス・ベンツなど)を補う事例を、共通カード書式で追加する。

### 現代自動車グループ(現代自動車・起亜)(韓国の自動車大手グループ) — 対象業務: 全社員向け生成AI基盤の展開と業務時間短縮
- **導入形態**: 内製(ChatGPT・Gemini・Claude を安全な環境で使える社内プラットフォーム「H Chat Pro」)
- **段階**: 全社展開
- **やったこと**: 2025年から一般従業員に「H Chat Pro」を提供し、文書作成、情報検索、データ分析、ソフトウェア開発などの日常業務で使えるようにした。あわせて衝突安全の研究、整備対応、顧客レビューの処理といった個別業務にもAIを適用している
- **効果**: 2026年8月12日公表のプレスリリースで、アクティブユーザーは3万人超で現代自動車・起亜の一般従業員の約80%。衝突安全の研究で関連事例の特定と分析資料の確認にかかる時間が約90%減、整備の対応時間が約42%減、顧客レビュー1件の処理時間が35分から約5分に短縮(自社公表。個別業務の数値で、全社の業務時間の削減率ではない)
- **学べること**: 複数の外部モデルを1つの社内基盤から安全に使える環境を先に作ると、全社員への展開が進み、個別業務への適用も積み上げやすい
- **出典**: [Hyundai Motor Group Accelerates AI Transformation Across Its Business, Advancing Toward the Physical AI Era(現代自動車グループ公式)](https://www.hyundaimotorgroup.com/en/news/hyundai-motor-group-accelerates-ai-transformation-across-its-business-advancing-toward-the-physical-ai-era) / 最終確認日: 2026-10-02

### フォード(米国の自動車大手)の販売店ネットワーク — 対象業務: 販売店の見込み客対応・サービス入庫促進(対話型AI)
- **導入形態**: 専用SaaS導入(Impel の対話型AIを FordDirect の Customer Journey Platform に接続)
- **段階**: PoC(パイロット)
- **やったこと**: 2025年1月に Impel と FordDirect が提携を発表。Impel の対話型AIを、フォード販売店向けの顧客管理基盤に接続し、販売からサービスまでの顧客対応を、顧客データをもとに自動化する
- **効果**: Impel が公表したパイロット結果(2025年1月時点)で、問い合わせ客からの来店予約が65%増、営業担当の発信電話が24%増、見込み客1件あたりの接触回数が2倍、サービス入庫が販売店あたり月最大132件増。パイロットの店舗数と期間は公表されておらず、**本番展開後の数値ではない**(ベンダー公表)
- **学べること**: メーカーが販売店向けの共通基盤にAIを組み込む形にすると、販売店ごとに個別導入する負担が減る。成果指標は「来店予約数」「入庫件数」のような営業成果で測られている
- **出典**: [Impel and FordDirect Partner to Bring Industry-Leading Conversational AI to Ford Dealers and Lincoln Retailers(Impel)](https://impel.ai/news/impel-and-ford-direct-partnership-conversational-ai-solutions/) / 最終確認日: 2026-10-02

### 日産自動車(国内大手3社の一角) — 対象業務: 全社員向け社内チャットAI「Nissan AI-Chat」
- **導入形態**: 内製(Azure OpenAI Service を基盤にした社内チャットアプリ)
- **段階**: 全社展開
- **やったこと**: 2023年3月の役員会議で生成AIが話題になったのをきっかけに、従業員サーベイで低かった「ツールが与えられているか」という環境面の課題を解消するため、社内チャットアプリを導入した
- **効果**: 2024年7月公表のソフトバンクの導入事例ページで、約4人に1人がアクティブユーザー(ベンダー公表)。業務時間の削減などの効果の数値は公表なし
- **学べること**: 経営層が「ツール環境の整備が遅れている」という課題を認識したうえで、全社向けの安全なチャット環境を先に用意すると、全社展開の土台になる
- **出典**: [日産自動車(ソフトバンク法人 導入事例)](https://www.softbank.jp/business/case/202407/nissan) / 最終確認日: 2026-10-02

### トヨタ自動車(国内最大手の自動車メーカー) — 対象業務: パワートレーン開発の設計知見検索(マルチエージェント「O-Beya」)
- **導入形態**: 内製(Azure OpenAI Service の GPT-4o、Azure Functions、Azure Cosmos DB を組み合わせた社内システム)
- **段階**: 部門展開
- **やったこと**: ベテラン技術者の知見を引き継ぐため、振動・燃費など分野ごとの専門家役を担う9つのAIエージェントを1つの「大部屋(O-Beya)」にまとめたシステムを開発した。社内の設計データを検索させて回答させる仕組み(RAG)で、2024年1月からパワートレーン(エンジン・トランスミッション・駆動軸など)を担当する技術者が使えるようにした
- **効果**: 2024年11月19日公表の Microsoft の記事で、利用できる技術者は約800人、利用回数は月に数百回(ベンダー公表)。開発期間の短縮などの効果の数値は公表なし
- **学べること**: 「何でも答えるAI」1つではなく、分野ごとの専門家役エージェントを並べると、ベテランの知見を分野別に整理して引き継ぎやすい
- **出典**: [Toyota is deploying AI agents to harness the collective wisdom of engineers and innovate faster(Microsoft Source Asia)](https://news.microsoft.com/source/asia/features/toyota-is-deploying-ai-agents-to-harness-the-collective-wisdom-of-engineers-and-innovate-faster/) / 最終確認日: 2026-11-24

### SUBARU(国内の自動車メーカー) — 対象業務: エンジン設計部門の設計マニュアル検索(RAG)とAIエージェントの現場内製
- **導入形態**: 内製(AWS のオープンソース生成AIアプリ「GenU」を設計部門が自ら構築。AIエージェントは軽量SDK「Strands Agents」で実装)
- **段階**: 部門展開(技術本部 パワートレイン設計部)
- **やったこと**: 実験業務出身の「非IT技術者」である同部の担当者が、月予算10万円から GenU を社内に構築し、初期検討から約3か月でパワートレイン設計部全域に展開した。議事録の作成・メールの推敲・Officeツールの操作補助といった日常業務は全社配布の標準AIツールに任せ、設計マニュアルの検索(RAG)や実務に特化したAIエージェントの開発にだけ GenU を使う、という使い分けを決めている
- **効果**: AWS Summit Japan 2026 での同社担当者の講演を伝えた記事(2026年7月17日公開)で、外部ベンダーに委託した場合の想定費用と比べて開発コストを約90%削減、導入後の現場アンケートで、利用有無を問わない部署全体の平均として「1人あたり月平均2.4時間」の設計開発時間削減(第三者取材。講演内容の報道で、時間削減はアンケートにもとづく値)
- **学べること**: 汎用業務は全社標準ツール、機密性の高い設計資料の検索や現場特化の用途は部門の内製基盤、と役割を分けると、少ない予算でも現場主導で広げやすい
- **出典**: [月予算10万円からの全社DX。SUBARUの非ITエンジニアは、いかにして生成AIを「使う側」から「作る側」に変えたのか?(CodeZine/DeveloperZine)](https://codezine.jp/article/detail/28873) / 最終確認日: 2026-11-24

### ゼネラル・モーターズ(GM)(米国の自動車大手)の自動運転開発部門 — 対象業務: 自動運転ソフトウェア開発のワークフローをAIエージェント前提で再設計
- **導入形態**: 内製(社内のエージェント基盤。MCP(AIと社内ツールをつなぐ共通規格)で社内ツールや走行テレメトリの可視化システムに接続し、作業ごとの指示書を「スキル」として管理)
- **段階**: 部門展開
- **やったこと**: コーディング支援のチャットAIを配るだけでなく、自動運転開発を「シミュレーション開発・テスト」「公道テスト」「展開後のモニタリング」の3つのループに分け、各ループで最も時間のかかる工程を探して自動化する作業を繰り返した。エージェントがテレメトリ(車両の走行データ)の分析、問題の切り分け、技術者向けの課題起票、機械学習実験の並列実行を担う。エージェントの出力の責任は技術者が持つ
- **効果**: 2026年7月28日公開の VentureBeat の記事で、同社の自動運転担当副社長がイベントの登壇インタビューで、自動運転開発組織全体でマージされたプルリクエスト(コード変更)の数が約3倍になったと述べた(第三者取材。比較の期間・基準は記事に記載なし)
- **学べること**: AIを個人の補助ツールとして足すより、業務フロー全体のボトルネックを特定してエージェントに置き換えるほうが、組織全体の成果に表れやすい
- **出典**: [GM redesigned its engineering workflows around AI agents and tripled its merged pull requests(VentureBeat)](https://venturebeat.com/ai/gm-redesigned-its-engineering-workflows-around-ai-agents-and-tripled-its-merged-pull-requests) / 最終確認日: 2026-11-24

### マツダ(国内の自動車メーカー) — 対象業務: 衝突時に衝撃を吸収する部品と、車体の空力の設計検討
- **導入形態**: 内製(OpenAIとの共同研究。同社のモデル「Astra」を、作業を任せる道具「Codex」の上で使用)
- **段階**: PoC(2026年12月9日公表。シミュレーション上の結果で、試作品や量産車での確認は示されていない)
- **やったこと**: マツダの設計とシミュレーションの決まりごとをAIへの手順書として渡し、AIエージェントが「形を変える→計算用に整える→シミュレーションする→結果を見て直す」を自分で繰り返した。空力では、4体ずつの4チームが発見を共有しながら車体全体を検討した
- **効果**: バンパー裏の部品で、四角い原型の2倍近い衝撃を吸収し、より軽い形を発見。2017年型CX-5の車体全体では、空気抵抗が9.3%減る形を推定(2026年12月9日・ベンダー公表。**いずれも計算上の値**)
- **学べること**: 鼻先の部品だけを直した段階では、狙った指標は12.8%よくなったのに、**車全体の空気抵抗はかえって増えた**。気づいたのはマツダの技術者による精密な検証だった。AIに部分の指標だけを追わせず、全体で確かめる役を人が持つ
- **出典**: [OpenAI(2026年12月9日)](https://openai.com/index/mazda-openai-automotive-design-astra/) / 最終確認日: 2027-01-01

### 本田技研工業(国内大手3社の一角) — 対象業務: フロントデザインと歩行者保護性能のすり合わせ
- **導入形態**: 内製(OpenAIの大規模言語モデルを、性能を予測するAI・形状を変える技術と組み合わせ)
- **段階**: 部門展開(PoCを終え、これから発売する車種の開発に適用)
- **やったこと**: デザイナーが3Dのデザイン案を渡し、「フードの変更は20mm以内」のように言葉で条件を伝えると、歩行者保護の性能を満たす修正案が複数返る。ミリ単位の精度が要る形状の変更は、生成AIではなく従来からの技術(モーフィング)に任せている
- **効果**: デザインの開発期間を40%以上短縮できる見込み(2025年12月22日・第三者取材。実績ではなく見込み)。従来は1回2〜3週間の調整を何度も繰り返していた
- **学べること**: 生成AIは「言葉で条件を聞き取る窓口」に使い、計算と形状の変更は得意な技術に分担させると、現場で使える精度に届く。性能予測の精度は従来の解析の9割ほどなので、最後の確認は従来の方法で行っている
- **出典**: [ニュースイッチ(日刊工業新聞、2025年12月22日掲載分)](https://newswitch.jp/p/47899)、[MONOist(2025年5月30日)](https://monoist.itmedia.co.jp/mn/articles/2505/30/news041.html) / 最終確認日: 2027-01-01

### フォルクスワーゲン グループ【海外事例】(ドイツの自動車大手グループ) — 対象業務: 全社の事務・知識業務と、開発・生産・調達・販売への組み込み
- **導入形態**: 汎用チャットAI活用(Microsoft Copilot)
- **段階**: 全社展開(33万人超に提供。2026年10月21日公表)
- **やったこと**: 2段階で広げた。第1段階は対話だけの「Copilot Chat」を広く開放し、月間の利用者が30万人を超えた。第2段階で、社内の情報を踏まえて働く機能に移り、開発・生産・調達・販売の業務に組み込んでいる。データを使いやすくするための共通基盤も並行して整備
- **効果**: 直近1か月に2万6,000を超えるエージェントが稼働(2026年10月21日・ベンダー公表)。時間や費用の削減効果は数値公表なし
- **学べること**: 最初から高機能版を配らず、**使う習慣を先に作ってから業務に組み込む**順番が、大人数への展開で参考になる
- **出典**: [Microsoft(2026年10月21日)](https://news.microsoft.com/source/2026/10/21/microsoft-empowers-more-than-330000-volkswagen-group-employees-with-copilot/) / 最終確認日: 2027-01-01

### 事例から見える傾向

- 国内メーカーでは、生成AIの用途が「全社チャットの配布」(日産)から、設計資料・ベテランの知見を根拠に答える開発部門向けRAG・エージェント(トヨタ O-Beya、SUBARU GenU)へ広がっている。どちらも機密性の高い設計データを扱うため、社内環境の内製基盤で作っている
- 全社標準ツールと部門の専用基盤を使い分ける二層構成が見られる(SUBARU)
- 用途が文書から**設計そのもの**に及び始めた(ホンダ・マツダ)。どちらも生成AIだけで完結させず、性能の計算は専用の技術に任せ、最終の検証は人と従来の解析が担う。マツダの例は、部分の改善が全体の悪化につながりうることも示している
- 調達の業務では、BMWグループが見積もりの比較や入札文書の作成に生成AIを使っている([調達・購買職のページ](../part15-job-role-cases/procurement-ai-use-cases.md)に掲載)
- 海外では、開発の業務フロー全体をエージェント前提で組み直す動きが出ている(GM の自動運転開発)。ただし効果の数値は講演やインタビューでの発言にとどまり、期間や基準が示されないものが多い

## 注意点・よくある誤解

- **AI商談記録は「録音・AI利用への同意」が前提**: 顧客との会話を生成AIが要約する
  仕組みは、個人情報を含む音声を録音・AI処理する行為でもある。
  導入時は顧客への告知・同意取得のプロセスを事前に整えておく必要がある
- **AIチャットボットの価格・キャンペーン回答は要検証**: 車種案内や試乗予約は
  AIチャットボットに任せやすい一方、値引き額やキャンペーン条件をAIが誤って
  案内すると、顧客との間で「言った通りにしてほしい」というトラブルに発展しうる。
  価格・契約条件に関わる回答は人による確認や、回答自体を人にエスカレーションする
  設計にしておくと安全である
- **整備・診断AIの提案はあくまで「当たりをつける」ためのもの**: TSB検索や
  故障診断支援AIは、過去の類似事例から可能性の高い原因を提示するツールであり、
  最終的な修理判断・作業はメーカーの正規手順に沿って整備士が行う必要がある。
  AIの提案をそのまま作業指示として使うと、誤診断による事故・クレームの
  責任の所在が曖昧になりかねない
- **車載AIアシスタントは運転中の操作に配慮した設計になっているか確認する**:
  対話が長く複雑になるほど運転への注意がそがれるリスクがあるため、
  各社は「手放しで完結できる操作」に留めるなど安全設計に配慮しているが、
  利用者側も長い雑談的なやり取りは停車中に行うなどの使い分けが望ましい
- **「AI」と「生成AI」を混同しない**: 中古車の車種画像判別のような分類系AIと、
  文章を作る生成AI(LLM)は技術的に別物である。同じ「AI活用事例」として
  紹介されていても、何を自動化しているのかを区別して評価するとよい

## 最初の一歩

自社(ディーラー・整備工場)で「営業担当者の記憶」「紙のマニュアル」に
とどまっている情報を1つ選び、それを商談要約AIや整備マニュアル検索AIのような形で
デジタル化・検索可能にできないかを検討することから始めるとよい。

## 関連トピック

- [製造業における生成AI活用事例](manufacturing-ai-use-cases.md)
- [小売・流通・ECにおける生成AI活用事例](retail-ai-use-cases.md)
- [RAG(検索拡張生成)の基本](../part07-data-analysis/rag-basics.md)

## 更新履歴

### 2027-01-01: 導入事例カタログにマツダ・ホンダ・フォルクスワーゲン グループの3件を追加
- **内容**: 設計にAIを使う事例2件と、33万人超への全社展開1件を追加し、「事例から見える傾向」に設計への広がりと検証の分担を追記。計算上の値・見込みの値であることをカード内に明記
- **出典**: [OpenAI(マツダ)](https://openai.com/index/mazda-openai-automotive-design-astra/)、[ニュースイッチ(ホンダ)](https://newswitch.jp/p/47899)、[MONOist(ホンダ)](https://monoist.itmedia.co.jp/mn/articles/2505/30/news041.html)、[Microsoft(フォルクスワーゲン)](https://news.microsoft.com/source/2026/10/21/microsoft-empowers-more-than-330000-volkswagen-group-employees-with-copilot/)

### 2026-11-24: 導入事例カタログに3件を追加し、「事例から見える傾向」を新設
- **内容**: トヨタ自動車(パワートレーン開発のマルチエージェント「O-Beya」、約800人が利用可能。ベンダー公表)・SUBARU(設計部門によるGenU内製、開発コスト約90%減・1人あたり月平均2.4時間削減。講演の報道)・GM(海外。自動運転開発をエージェント前提で再設計、マージされたPRが約3倍。登壇での発言)の3件を追加
- **出典**: [Microsoft Source Asia(トヨタ)](https://news.microsoft.com/source/asia/features/toyota-is-deploying-ai-agents-to-harness-the-collective-wisdom-of-engineers-and-innovate-faster/) / [CodeZine(SUBARU)](https://codezine.jp/article/detail/28873) / [VentureBeat(GM)](https://venturebeat.com/ai/gm-redesigned-its-engineering-workflows-around-ai-agents-and-tripled-its-merged-pull-requests)

### 2026-10-02: 導入事例カタログを新設し、事例3件を追加
- **内容**: 現代自動車グループ(全社員向けAI基盤「H Chat Pro」)、フォードの販売店向け対話型AI(Impel×FordDirect)、日産自動車(Nissan AI-Chat)の3件をカード書式で追加
- **出典**: [Hyundai Motor Group(公式)](https://www.hyundaimotorgroup.com/en/news/hyundai-motor-group-accelerates-ai-transformation-across-its-business-advancing-toward-the-physical-ai-era)、[Impel](https://impel.ai/news/impel-and-ford-direct-partnership-conversational-ai-solutions/)、[ソフトバンク法人 日産自動車事例](https://www.softbank.jp/business/case/202407/nissan)

### 2026-08-10: 車載AIアシスタント・整備支援AI・ホンダの事例を最新化

- **内容**: (1) Mastertech.aiが2026年7月10日にAutoVitals社へ買収されたことを反映し、
  整備特化AIスタートアップが工場管理プラットフォームに統合される業界動向として
  「自社への応用ヒント」に追記。(2) GMが2026年前半にGoogle Gemini搭載を
  約400万台に展開・同年半ばに日本を含む海外市場のキャデラック/コルベットへ拡大した
  最新状況と、GMがGeminiと並走する自社開発の車載AIアシスタントを2026年内に
  投入すると発表した点を追加。(3) BMWのAlexa+搭載iX3がCES 2026で発表済みである
  ことを明記。(4) RivianはRivian Unified Intelligence基盤で「Hey Rivian」を
  2026年5月に全R1オーナーへ展開済みであることと、Google Geminiへの移行観測報道を追記。
  (5) ホンダ「My Honda」のAIエージェントがSalesforce「Agentforce」基盤の
  「AIカーライフアドバイザー」であることを明記し、販売店スタッフ支援AIも
  併走している点を追加
- **出典**:
  [AutoVitals Acquires Mastertech.ai(AutoVitals公式ブログ)](https://www.autovitals.com/blog/2026/07/10/autovitals-acquires-mastertechai/)、
  [AutoVitals Acquires Mastertech.ai to Accelerate AI-Powered Service Intelligence for Independent Repair Shops(Yahoo Finance)](https://finance.yahoo.com/technology/ai/articles/autovitals-acquires-mastertech-ai-accelerate-130000009.html)、
  [GM Announces Google Gemini AI For Cadillac And Corvette(GM Authority)](https://gmauthority.com/blog/2026/07/gm-announces-google-gemini-ai-for-cadillac-and-corvette/)、
  [GM to Build It's Own AI in-Dash Assistant(Auto Connected Car News)](https://www.autoconnectedcar.com/2026/08/gm-to-build-its-own-ai-in-dash-assistant/)、
  [Gemini replacing Google Assistant on Android Automotive for 4 million GM cars(9to5Google)](https://9to5google.com/2026/04/28/gemini-google-assistant-gm-cars/)、
  [BMW『iX3』新型に搭載、「Amazon Alexa+」を組み込んだAI対応BMWインテリジェントパーソナルアシスタント公開…CES 2026(レスポンス)](https://response.jp/article/2026/01/13/405931.html)、
  [Rivian rolls out 'Hey Rivian' AI assistant with full vehicle control(Electrek)](https://electrek.co/2026/05/12/rivian-hey-rivian-ai-assistant-vehicle-control/)、
  [Rivian's New AI Voice Assistant Is Rolling Out. Here's What It Can Do(InsideEVs)](https://insideevs.com/news/795539/rivian-assistant-launch-r1-r2-2026/)、
  [Rivian Is Already Testing Google Gemini Integration With Message Handling Capabilities(autoevolution)](https://www.autoevolution.com/news/rivian-is-already-testing-google-gemini-integration-with-message-handling-capabilities-258857.html)、
  [ホンダ、AIエージェントで顧客体験を刷新 - 「My Honda」で24時間対応へ(マイナビニュース)](https://news.mynavi.jp/techplus/article/20260611-4563347/)、
  [ホンダ、スマホアプリ「My Honda」の「AIカーライフアドバイザー」導入などセールスフォースのAI活用による「新しい顧客体験」を紹介(Car Watch)](https://car.watch.impress.co.jp/docs/news/2115805.html)

### 2026-07-14: 初版執筆
- **内容**: Part14(業種別 生成AI活用事例)に自動車業界の章(その他・未分類に暫定配置)を
  新設し、製造業ページのTRI車両設計事例と重複しない「販売・接客(ディーラー)」
  「アフターサービス・整備」「車載AIアシスタント」「マーケティング・スペックシート作成」の
  4工程について、トヨタ系列ディーラーのAI商談支援ツール、ホンダ「My Honda」AIエージェント、
  Mastertech.aiの整備支援AI、Mercedes-Benz MBUX×ChatGPT(BMW・GM・Rivianの車載AI動向も
  併記)、プロトコーポレーション「MOTOR GATE AI」の実例を整理した
- **出典**:
  [AI商談支援ツール導入のお知らせ(青森トヨタ自動車)](https://aomori-toyotagroup.jp/event_news/20260113)、
  [トヨタ、新車販売にAI導入 顧客との会話要約してデータ化 将来は商品開発にも(日刊自動車新聞ネット版)](https://www.netdenjd.com/archives/511830)、
  [ホンダ、AIエージェントで顧客体験を刷新 - 「My Honda」で24時間対応へ(マイナビニュース)](https://news.mynavi.jp/techplus/article/20260611-4563347/)、
  [Mercedes-Benz is rolling out ChatGPT-powered MBUX Voice Assistant to three million vehicles(Neowin)](https://www.neowin.net/news/mercedesbenz-is-rolling-out-chatgpt-powered-mbux-voice-assistant-to-three-million-vehicles/)、
  [Human-like conversations with your Mercedes-Benz: Enabled by MBUX Voice Assistant and AI-driven knowledge feature(Mercedes-Benz USA公式)](https://media.mbusa.com/releases/human-like-conversations-with-your-mercedes-benz-enabled-by-mbux-voice-assistant-and-ai-driven-knowledge-feature)、
  [A milestone for human-vehicle interaction: BMW Intelligent Personal Assistant expanded to include Amazon Alexa+(BMW Group公式)](https://www.press.bmwgroup.com/usa/article/detail/T0454787EN_US/a-milestone-for-human-vehicle-interaction-bmw-intelligent-personal-assistant-expanded-to-include)、
  [GM is bringing Google Gemini-powered AI assistant to cars in 2026(TechCrunch)](https://techcrunch.com/2025/10/22/gm-is-bringing-google-gemini-powered-ai-assistant-to-cars-in-2026)、
  [Rivian rolls out 'Hey Rivian' AI assistant with full vehicle control(Electrek)](https://electrek.co/2026/05/12/rivian-hey-rivian-ai-assistant-vehicle-control/)、
  [Mastertech.ai について(公式サイト)](https://www.mastertech.ai/about)、
  [8 Best AI Tools for Auto Repair Shops in 2026(WickedFile)](https://www.wickedfile.com/blogs/best-ai-tools-for-auto-repair/)、
  [AIによる成約上昇分析ツール「MOTOR GATE AI」提供開始(株式会社プロトコーポレーション、PR TIMES)](https://prtimes.jp/main/html/rd/p/000000045.000017791.html)、
  [中古車販売店のウェブ登録作業をAIで効率化---画像から車種情報を判別 グーネット(Response.jp)](https://response.jp/article/2020/07/05/336263.html)
