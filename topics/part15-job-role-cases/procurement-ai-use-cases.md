---
title: 購買・調達職における生成AI活用事例
part: 15
chapter: 第9章 総務・秘書・購買調達
tags: [購買, 調達, RFP, RFQ, スペンド分析, サプライヤーリスク, 価格交渉, 情報漏洩対策]
created: 2026-07-13
updated: 2026-11-23
---

# 購買・調達職における生成AI活用事例

## これは何か

購買・調達の仕事は「複数のサプライヤーから見積を取り、条件を比較し、交渉し、発注・契約する」という一連の流れの中に、RFP(提案依頼書)・RFQ(見積依頼書)のドラフト作成、見積書の条件整理、支出データの集計・レポート化など、文章化・表への構造化・要約の作業が大量に発生する職種である。Deloitteの「2026 Global CPO Survey」では、RFP/RFQの自動生成が調達部門における生成AI活用の2番目に一般的な用途(42.3%)として挙がっており、スペンド分析(支出分析)ダッシュボードの構築が最優先の投資分野(53%)になっている([Deloitte](https://www.deloitte.com/us/en/services/consulting/blogs/business-operations-room/generative-ai-in-procurement-cpo-survey.html))。一方で、購買はサプライヤーの財務情報・与信情報・見積単価という「取引先の機微な commercial情報」を扱う職種でもあり、法務職([法務職における生成AI活用事例](legal-ai-use-cases.md))が契約の**法的リスク**を見るのに対し、本ページは購買職が担う**商流条件・価格・サプライヤー管理**の側面に焦点を当てる。両者は同じ契約書を扱う場面でも見る観点が異なるため、実務では併用が前提になる。

## 仕組み・背景

購買・調達における生成AI活用は、大きく3つの技術要素の組み合わせで進んでいる。

1. **文書生成・要約(汎用LLM)**: ChatGPT・Claude・GeminiなどのLLM(大規模言語モデル)は、過去のRFP/RFQのひな形や調達条件を渡すことで、案件ごとのドラフトを短時間で組み立てられる。見積書の条件を表形式に構造化する用途にも強い。
2. **スペンド分析・カテゴリ分類(AI-OCR+機械学習)**: 請求書・発注データを読み取り、勘定科目やカテゴリに自動分類する技術。分類精度はフィードバックループ(過去の修正履歴の学習)によって継続的に向上する仕組みが一般的になっている。
3. **サプライヤーリスクの継続モニタリング**: 財務データ・規制情報・ESG(環境・社会・ガバナンス)情報・地政学リスクなどをAIが常時スキャンし、異常があれば早期に警告する仕組み。調達関連の生成AIユースケースの中では「サプライヤーリスク評価・モニタリング」が本番導入率58%と最も進んでいる領域とされる([aimultiple](https://aimultiple.com/ai-procurement))。

2026年に入り、SAP AribaはAIエージェント「Joule Bid Analysis Agent」を一般提供開始し、単価だけでなく総所有コスト(TCO、送料や支払条件まで含めた実質コスト)・納期・リスク指標・サプライヤーのESG(環境・社会・ガバナンス)スコアといった複数の評価軸で入札内容を自動比較し、人手のレビューでは見落としやすいトレードオフを要約する機能を持つ([ERP Today](https://erp.today/sap-embeds-ai-and-joule-into-sap-ariba-to-transform-enterprise-procurement/)、[SAVIC Technologies](https://www.savictech.com/insights/next-gen-sap-ariba-ai-source-to-pay-joule-agents-2026/))。SAPは2026年6月、この他にもチャット・メール・Microsoft Teams経由で購買申請を受け付ける「Intake Management」エージェントや、自然文から契約書の下書きを作る「Ariba Contracts」のAI機能を一般提供開始しており、年内に計11種のJouleエージェントをAriba/Fieldglassに展開する計画としている([SAP Insider](https://sapinsider.org/blogs/sap-delivers-joule-agents-across-ariba-and-fieldglass-in-june-2026/))。日本国内でも、intra-mart Procurement Cloudが「部品Xを1,000個、納期2か月で調達したい」といった自然文の入力からRFQドラフトを自動生成し、見積回答を自動で比較表化する機能を提供している([intra-mart Procurement Cloud](https://procurement.intra-mart.jp/column/procurement/procurement-with-generative-ai))ほか、Leaner(リーナー)の「AI見積査定」は見積書のPDFからのデータ入力、複数サプライヤー見積の横並び比較、過去データとの照合、価格の妥当性チェックまでの作業の約8〜9割を自動化するとしている([Leaner](https://leaner.jp/ax))。Leanerは2026年3月には、下請法(2026年1月に改称・改正された取引適正化法)対応・カーボンニュートラル・BCP(事業継続計画)対応の負荷を減らすため、サプライヤーとの情報連携・コミュニケーションを自動化する新プラットフォーム「リーナーコネクト」をSUBARUなど大手製造業と共に提供開始した([Leaner](https://leaner.jp/news/20260325))。いずれも「AIが候補・比較表・下書きを作り、人が最終判断する」という役割分担が現状の主流であり、次の段階として、AIエージェントが購買実務の複数ステップ(見積依頼→比較→交渉→発注)を自律的に連鎖させる「エージェント型調達」への移行が2026年の焦点になっている([Supply Chain Management Review](https://www.scmr.com/article/doing-more-with-less-practical-ai-moves-for-procurement-teams-in-2026))。海外では一歩進んで、WalmartやMaersk、Vodafoneが実際に拘束力のある発注をAI交渉エージェントに任せ、人手では対応しきれない量のサプライヤー取引を処理する段階に入ったと報じられている([PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/procurement-teams-use-ai-to-reach-deals-humans-cant/))ほか、Forresterは2026年中にB2B売り手企業の20%がAIエージェント主導の見積交渉に対応を迫られると予測しており、調達側だけでなく販売側もAI対AIの交渉に備える必要が出てきている([Forrester](https://investor.forrester.com/news-releases/news-release-details/forresters-2026-b2b-marketing-sales-and-product-predictions-b2b))。

## 使いどころ・使い分け

購買・調達業務は「AIが候補・下書き・一次比較を作る」領域と「人が最終確定すべき」領域の線引きが特に重要になる。金額・契約条件・取引先の信用情報を扱うため、誤りの影響が直接コストや取引関係に跳ね返る点は経理・法務と共通する。

| 活用シーン | AIが担う範囲 | 人が必ず担う範囲 |
|---|---|---|
| RFP・RFQのドラフト作成 | 過去案件を土台にした条件整理・文書構成のたたき台作成 | 調達戦略・予算上限・必達要件の最終決定 |
| 見積書の比較・条件整理 | 複数見積のPDF・Excelを表形式に構造化し、差分を要約 | 単価以外の定性的な取引条件(信頼関係・実績)を踏まえた最終選定 |
| サプライヤーリスク評価・与信情報の要約 | 公開されている財務情報・ニュース記事の要約、注目度の一次判定 | 反社会的勢力チェック・与信の最終判断、与信枠の決定 |
| 契約書の一次レビュー(発注契約・NDA等) | 商流条件(支払条件・納期・違約金等)の抽出・要点整理 | 契約締結の可否、法的リスクの最終判断(法務が担当) |
| 価格交渉の準備(シミュレーション・想定問答) | 交渉材料の整理、想定される相手の反論とその再反論の下書き | 実際の交渉方針の決定、相手との関係性を踏まえた駆け引き |
| 支出分析・カテゴリ別コスト可視化 | 大量の取引データのカテゴリ分類、レポートの初稿作成 | 分類結果の妥当性確認、コスト削減施策の意思決定 |
| サプライヤーとの定型連絡(発注確認・納期調整依頼) | 定型文面のドラフト作成 | 例外対応・クレーム対応など関係性に関わるやり取り |

判断の軸は他の職種と同様に「大量の候補・下書きを人が選ぶ・確認する仕事」はAIに任せやすく、「取引先との関係・与信・契約締結という一つの結論を確定する仕事」は人が主導する。特に**反社チェック・与信情報のような機微情報は、AIの要約結果だけで判断せず、信用調査会社(帝国データバンク・東京商工リサーチ等)の正式な調査結果や社内の与信管理規程に基づいて人が最終確認する**ことが必須になる。

## 実務での使い方

### 5. 価格交渉の準備(シミュレーション・想定問答)

生成AIは「交渉相手になりきらせて想定問答を作らせる」使い方が効果的。実際の自動交渉AIの事例として、Walmartはサプライヤーとの価格交渉にPactum AI社のチャットボットを導入し、対象となった発注先(消費者向けではない業務用資材・サービス)との交渉で平均1.5〜3%程度のコスト削減と、支払条件で平均35日の延長を引き出したと報告されている。交渉対象となったサプライヤーの約7割がチャットボットとの交渉を「人間より好ましい」と回答した点も注目される(交渉は数週間ではなく数日で完了、対象は消費者向け商品ではない運用資材・サービス調達)([Bloomberg](https://www.bloomberg.com/news/articles/2023-04-26/walmart-uses-pactum-ai-tools-to-handle-vendor-negotiations)、[PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2023/walmart-finds-75-percent-vendors-prefer-negotiating-with-chatbot/partial/))。2026年には、Walmartに加えてMaersk・VodafoneもAI交渉エージェントを本番運用し、拘束力のある発注を人手では対応しきれない件数まで処理する段階に入ったと報じられており、大手小売・物流・通信業ではパイロットから本番稼働への移行が進んでいる([PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/procurement-teams-use-ai-to-reach-deals-humans-cant/))。日本企業の多くはまだ自動交渉AIの本格導入段階ではなく、交渉前の準備(想定問答づくり)にチャットAIを使う段階が中心。

出力はあくまで交渉準備の材料であり、実際の交渉の場では相手との関係性・自社の調達戦略を踏まえてバイヤー自身が判断する。

### 主要調達プラットフォームのAI機能(2026年8月時点)

| ツール | 位置づけ | 特徴 |
|---|---|---|
| SAP Ariba(Joule Bid Analysis Agent 等) | 海外大手の調達・購買基盤 | Joule Bid Analysis Agentは価格・TCO・納期・リスク指標・ESGスコア等で入札を自動比較。2026年6月には、チャット等から購買申請を受け付ける「Intake Management」エージェント、契約書のAIドラフト作成機能もAriba/Fieldglassに一般提供開始され、年内に計11種のJouleエージェントへ拡大予定 |
| Coupa | 海外大手の統合的な支出管理(Spend Management)プラットフォーム | 調達・財務・サプライヤーネットワークを横断するAI機能を拡充中、大企業・中堅企業向け |
| intra-mart Procurement Cloud | 国内のクラウド型調達・購買管理システム | 自然文からのRFQドラフト自動生成、見積回答の自動比較表化、BSM(ビジネス・スペンド・マネジメント)による支出可視化 |
| Leaner(リーナー見積・リーナー購買・リーナーコネクト) | 国内の調達・購買部門向けクラウドサービス | 「AI見積査定」が見積書PDFのデータ化・複数社比較・過去データ照合・価格妥当性チェックの作業の約8〜9割を自動化すると謳う。2026年3月には、下請法(2026年1月改称の取引適正化法)対応・カーボンニュートラル・BCP対応を目的にサプライヤーとの情報連携を自動化する「リーナーコネクト」を提供開始 |
| ChatGPT / Claude / Gemini / Copilot(汎用AI) | ドラフト作成・比較・要約の汎用エージェント | 専用ツールほどの自動化・監査ログはないが、RFQドラフト・見積比較・交渉準備・レポート下書きなど幅広い用途に安価に使える。機密情報の入力ルールを事前に確認する必要がある |

専用調達プラットフォームは「見積比較の自動化・監査ログ・サプライヤーマスタとの連携」を重視する場合に、汎用AIは「ドラフト作成・交渉準備・レポート下書きなど裾野の広い業務」に向く。中小規模の購買部門では汎用AIだけで多くの用途をカバーし、取引量が多い企業では専用プラットフォームのAI機能と併用するのが実務的な線引きになる。

## 導入事例カタログ

上の「実務での使い方」は読者向けの汎用的な活用パターンとプロンプト例である。本節は実名組織の事例を、共通カード書式で集める。

### NEC(国内大手ITベンダー・調達先との納期調整をグループ会社で運用) — 対象業務: 部品調達の納期・数量交渉の自動化
- **導入形態**: 内製(自社開発の自動交渉AIを「調達交渉AIエージェントサービス」として提供)
- **段階**: 部門展開(NECグループ会社で運用開始と報じられている。会社名は記事に明記なし)
- **やったこと**: 購買担当者に代わって、AIエージェントが取引先と納期・数量の調整を交渉する。2024年9〜10月にNECグループ会社で約1,300品目の部品調達を対象に実証し、2026年4月から運用を開始した
- **効果**: 2026年5月27日付の報道で、実証での自動合意達成率(担当者が介在せずAIだけで合意できた割合)は95%、調整にかかる時間は従来の数時間〜数日から約80秒に短縮(第三者取材)。**数値は実証実験のもので、運用開始後の成果は記事内で数値公表なし**
- **学べること**: 納期・数量のように条件が数値で表せる交渉は、AIに任せやすい。品目が多すぎて人手では調整しきれなかった領域から始めると効果が見えやすい
- **出典**: [NEC、納期・数量交渉を自動化する「調達交渉AIエージェントサービス」を活用しグループ会社の調達業務を支援(クラウド Watch)](https://cloud.watch.impress.co.jp/docs/news/2111757.html) / 最終確認日: 2026-10-02

### ウォルマート(米国の小売大手・取引先10万社超) — 対象業務: 取引条件の交渉(チャットボットによるテールエンド取引先との自動交渉)
- **導入形態**: 専用SaaS導入(Pactum のAI交渉チャットボット)
- **段階**: PoC(パイロット)から対象カテゴリを拡大
- **やったこと**: 人手が回らず交渉されていなかった取引先(テールエンド)100社を対象に、チャットボットが支払条件や価格を交渉した。その後、輸送料金の交渉や一部の消費財にも対象を広げた
- **効果**: 2022年11月のHBR記事(2023年5月のTalking Logisticsが引用)によると、パイロットでは64%の取引先と合意(目標は20%)、交渉対象の支出に対する削減額は平均1.5%、支払期間は平均35日延長、合意までの所要は11日(第三者取材。パイロット段階の数値)
- **学べること**: 担当者が時間をかけられない少額・多数の取引先を対象にすると、人の仕事を奪わずに新しい削減余地を拾える
- **出典**: [Negotiating With A Chatbot: A Walmart Procurement Case Study(Talking Logistics、HBR記事を引用)](https://talkinglogistics.com/2023/05/01/negotiating-with-a-chatbot-a-walmart-procurement-case-study/) / 最終確認日: 2026-10-02

### ハネウェル(米国の産業・技術大手) — 対象業務: 取引先との支払条件などの自動交渉
- **導入形態**: 専用SaaS導入(Pactum)
- **段階**: 不明(公表ページに時期・段階の記載なし)
- **やったこと**: AI交渉エージェントを使い、取引先との交渉を自動で実施している
- **効果**: Pactum の顧客事例ページ(日付の記載なし。2026年10月2日確認時点)で、交渉した支出が5億ドル超、自律交渉が2,500件超、支払条件が10%改善、追加の人員なし、取引先の参加率80%(ベンダー公表)
- **学べること**: 交渉の件数を増やしながら、追加の人員を置かずに支払条件を改善できるかが、導入判断の物差しになる
- **出典**: [Enterprise Client Success with Agentic AI in Procurement(Pactum)](https://pactum.com/clients) / 最終確認日: 2026-10-02

### 静岡県湖西市(基礎自治体・人口約5.8万人) — 対象業務: IT調達の仕様書・RFI・プロポーザル実施要領の作成
- **導入形態**: 専用SaaS導入(IT調達仕様書を自動で作る業務特化型の生成AIアプリ「プロキュアテック」。あわせてLGWAN(自治体専用の閉域ネットワーク)経由のChatGPTも利用)
- **段階**: 全社展開(2022年6月に全庁的なトライアル利用とプロキュアテックの利用を開始。プロキュアテックはトライアル利用のため無償)
- **やったこと**: 担当職員が「調達の背景・目的」「現状のシステム・業務の内容」「目指す姿」などを数ページのメモにまとめて所定の書式で入力すると、生成AIが数十ページの調達仕様書、RFI(情報提供依頼)、プロポーザル実施要領を自動で作る。仕様書は複数の素案を出させて比べる。ChatGPTのMy GPTs(目的別にカスタマイズしたGPT)で、市の随意契約ガイドラインと法律に沿った契約・稟議書の作成をサポートするチャットも用意した
- **効果**: IT調達仕様書の作成時間が5分の1程度になり、市ウェブサイトでRFIを出すまでの時間も短くなった。集めた情報を比べて検討する時間ができたことで、仕様書の質も上がった(令和7年度=2025年度、総務省「自治体DX推進参考事例集」で湖西市が回答=第三者(省庁)資料。プロキュアテックはトライアル利用の段階での数値)。ChatGPT活用全体では、月100時間相当の業務時間を削減したと推定している(入力した文字数と生成された文字数の比較による推定)
- **学べること**: 調達担当者が作るべきなのは「調達の目的と現状」のメモで、定型の長い文書はAIに起こさせる、という分担が効く。特定のベンダーに頼らずに、自分たちの課題から仕様書を作れるようになる点は、民間の購買部門がシステムやサービスを調達するときにも参考になる
- **出典**: [専用アプリで調達業務を効率化するとともに、用途別のチャットで汎用的な業務も効率化【静岡県湖西市】(総務省 自治体DX推進参考事例集)](https://www.soumu.go.jp/denshijiti/digital_transformation_portal/case/pdf/r07_dx3_23.pdf) / 最終確認日: 2026-11-23

### BMWグループ(海外・ドイツの自動車大手) — 対象業務: 購買部門のサプライヤー見積分析・入札管理・調達データ検索
- **導入形態**: 内製(グループ全体のAI基盤「BMW Group AI Assistant」上に作ったマルチエージェントシステム「AIconic」と、購買向けの生成AIアプリ群。開発拠点はNTTデータ・ルーマニアとの合弁会社BMW TechWorks Romania)
- **段階**: 全社展開(AIconicは購買部門の標準ツールとして定着)
- **やったこと**: 2024年初めに、購買向けの生成AIアプリ「Knowledge Navigator」「Offer Analyst」「Tender Assistant」を導入し、サプライヤーの見積の分析と入札管理を支援した。Offer Analystは繰り返し作業を自動化する。2024年末には、購買とサプライヤーネットワークのAIの共通窓口として「AIconic」を投入した。品質、購買・サプライヤーデータ、購買プロセスの支援をそれぞれ担う10のエージェントが、複数のデータソースをまとめて検索し、結果をカスタマイズして返す。今後はサプライチェーンの自律監視、レポートの自動作成、最適化の余地の発見、打ち手の推奨まで広げる計画
- **効果**: AIconicは1,800人超のアクティブユーザーが1万回の検索に使っている(2025年5月19日、BMWグループ公表=自社公表)。Offer Analystは「見積1件あたりの所要時間を大幅に短縮した」と説明しているが、削減時間の数値は公表されていない
- **学べること**: 購買部門のAIを「見積分析」「入札管理」といった単機能のアプリから始め、次の段階で、複数のデータを横断して答えるエージェント群を1つの窓口にまとめている。調達データ(品質・サプライヤー・プロセス)ごとに担当エージェントを分ける設計は、データが複数のシステムに散らばっている大企業の購買部門に応用しやすい
- **出典**: [Greater efficiency and productivity with artificial intelligence – Generative AI in BMW Group Purchasing(BMW Group PressClub, 2025-05-19)](https://newsroom.bmwgroup.com/global/greater-efficiency-and-productivity-with-artificial-intelligence---generative-ai-in-bmw-group-purchasing) / 最終確認日: 2026-11-23

### ソフトバンク(通信大手) — 対象業務: 間接材(ITサービス・ライセンスなど)の調達における価格妥当性の分析と価格交渉
- **導入形態**: 内製(5つのAIエージェントからなる「全体統括調達エージェント」)
- **段階**: PoC(実用化に向けた検証段階。「次世代間接材改革フォーラム2026」での講演でデモを公開)
- **やったこと**: 購買部門で業務プロセスを言葉に書き起こし、どの業務をどのエージェントに任せるかを整理(エージェントマッピング)して、優先度の高い領域から順に適用している。全体統括調達エージェントは、①戦略を決めて各エージェントに指示する統括役、②社内外から指標や市況値を集める検索役、③過去の実績と比べて対応時間や常駐要員数が妥当かを示す比較分析役、④ライセンスの最適化や一括契約による削減案を作る戦略立案役、⑤戦略に沿って金額を提示し交渉を続ける交渉役、の5つで構成し、過去の調達実績の参照から価格交渉までを一気通貫で支援する。戦略の選択や最終合意は人が判断する(Human in the Loop)。前提として「製品情報」「サプライヤ情報」「契約情報」の3つのデータベースを整える必要があるとしている
- **効果**: 数値公表なし(2026年3月19日の自社ブログ記事時点。検証段階であり、本番での効果は公表されていない)
- **学べること**: 調達のAIエージェント化は、ツールより先に「購買プロセスの言語化」と「製品・サプライヤ・契約の3つのデータベース整備」が前提になる。SharePointやGoogleドライブのデータは取り込みやすいが、業務システムの中のデータは取り込みにくい、という実務上の壁も示されている
- **出典**: [購買部門×AIエージェント|ソフトバンクが実践する調達業務の自動化と利益貢献への挑戦(ソフトバンク ビジネスブログ, 2026-03-19)](https://www.softbank.jp/business/content/blog/202603/purchasing-department-ai-case) / 最終確認日: 2026-11-23

### 事例から見える傾向

既存の自動交渉の事例(NEC・ウォルマート・ハネウェル)に加え、購買担当者の「文書作成」(湖西市の調達仕様書)、「調達データの横断検索」(BMW)、「価格の妥当性分析から交渉までのエージェント化」(ソフトバンク)へと、生成AIの使いどころが調達プロセスの上流に広がっている。どの事例も、最終判断や合意は人が持つ設計にしている。

## 注意点・よくある誤解

- **反社チェック・与信判断はAIの要約で完結させない**: AIは公開情報の一次整理・注目度判定には向くが、反社会的勢力チェックや与信枠の決定は、信用調査会社(帝国データバンク・東京商工リサーチ等)の正式な調査結果や自社の与信管理規程に基づいて人が最終判断する。AIの要約に含まれない非公開情報(業界の評判、過去の取引トラブル等)が判断を左右することも多い。
- **サプライヤーの見積単価・取引条件は機微な commercial情報である**: 見積書に記載された単価・数量・支払条件は、他のサプライヤーとの比較材料として悪用されると自社の交渉力を損なう。無料プランや学習利用がオプトインされたAIサービスにそのまま貼り付けず、法人契約プラン(学習利用オプトアウトが既定)を使う。詳細は[生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)を参照。
- **「AIが作った比較表・交渉準備」は最終判断の代わりにならない**: 見積比較の数値抽出やリスク評価の要約に誤り(存在しない条件の補完、金額の読み違え等)が起きることがある(ハルシネーション、詳細は[ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md))。発注先の決定・契約締結・与信供与という「最終確定」の場面では、必ず原本(見積書・契約書)と突き合わせる。
- **法務レビューとの役割分担を曖昧にしない**: 発注契約書の「商流条件(支払条件・納期・価格改定等)」は購買が、「法的リスク(損害賠償の範囲、準拠法、知的財産権の帰属等)」は法務がレビューするという役割分担を明確にしておく。両者が同じ契約書の別々の観点をAIでレビューする場合、レビュー結果の食い違いが起きたときの調整ルールも事前に決めておくとよい。
- **自動交渉AI(Pactum AI等)は「対消費者取引ではない業務用資材・サービス」から導入が進んでいる**: Walmartの事例でも対象は運用資材・サービス調達が中心であり、価格弾力性や関係性の重要度が異なる主力商材の調達にそのまま適用できるとは限らない。自動交渉AIの導入は、対象カテゴリを絞ったパイロットから始めるのが実務的。

## 最初の一歩

直近取得した複数サプライヤーの見積書(匿名化またはサンプルデータ)を生成AIに貼り付けて表を作らせ、自分が手作業で比較した結果と照らし合わせて、抜け漏れや誤読がなかったかを確認してみる。

## 関連トピック

- [法務職における生成AI活用事例](legal-ai-use-cases.md)
- [経理・財務職における生成AI活用事例](finance-accounting-ai-use-cases.md)
- [バックオフィス職における生成AI活用](backoffice-ai-use-cases.md)
- [生成AIに向く業務・向かない業務の切り分け](../part12-business-practice/ai-task-suitability.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)
- [ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)

## 更新履歴

### 2026-11-23: 導入事例カタログに3件を追加
- **内容**: 導入事例カタログに静岡県湖西市(生成AIアプリでIT調達の仕様書作成を約5分の1の時間に、試行段階)・BMWグループ(海外、購買部門のマルチエージェントシステム「AIconic」)・ソフトバンク(価格分析〜交渉までの5エージェント構成の調達システム、PoC)の3件を追加し、「事例から見える傾向」を新設
- **出典**: [総務省 自治体DX推進参考事例集: 湖西市](https://www.soumu.go.jp/denshijiti/digital_transformation_portal/case/pdf/r07_dx3_23.pdf) / [BMW Group PressClub(2025-05-19)](https://newsroom.bmwgroup.com/global/greater-efficiency-and-productivity-with-artificial-intelligence---generative-ai-in-bmw-group-purchasing) / [ソフトバンク ビジネスブログ(2026-03-19)](https://www.softbank.jp/business/content/blog/202603/purchasing-department-ai-case)

### 2026-10-02: 導入事例カタログを新設し、事例3件を追加
- **内容**: NEC(調達交渉AIエージェント)、ウォルマート(Pactumのチャットボット)、ハネウェル(Pactum)の3件をカード書式で追加
- **出典**: [クラウド Watch](https://cloud.watch.impress.co.jp/docs/news/2111757.html)、[Talking Logistics](https://talkinglogistics.com/2023/05/01/negotiating-with-a-chatbot-a-walmart-procurement-case-study/)、[Pactum](https://pactum.com/clients)

### 2026-08-10: SAP Ariba・Leaner・自動交渉AIの動向を最新化
- **内容**: 「仕組み・背景」「価格交渉の準備」「主要調達プラットフォームのAI機能」を更新。SAP AribaのJoule Bid Analysis Agentの評価軸(TCO・リスク指標・ESGスコア等)を具体化し、2026年6月に一般提供開始した「Intake Management」「Ariba Contracts」のJouleエージェント(年内計11種へ拡大予定)を追記。Leanerが2026年3月に提供開始したサプライヤー連携自動化プラットフォーム「リーナーコネクト」(下請法改称の取引適正化法対応等)を追記。自動交渉AIについて、Walmartに加えMaersk・Vodafoneが2026年に本番運用へ移行した点、Forresterの「2026年にB2B売り手企業の20%がAIエージェント主導の見積交渉に対応」という予測を追加
- **出典**: [ERP Today: SAP Embeds AI and Joule Into SAP Ariba](https://erp.today/sap-embeds-ai-and-joule-into-sap-ariba-to-transform-enterprise-procurement/)、[SAP Insider: SAP Delivers Joule Agents Across Ariba and Fieldglass in June 2026](https://sapinsider.org/blogs/sap-delivers-joule-agents-across-ariba-and-fieldglass-in-june-2026/)、[Leaner: 自律稼働する調達プラットフォーム「リーナーコネクト」提供開始](https://leaner.jp/news/20260325)、[PYMNTS: Procurement Teams Use AI to Reach Deals Humans Can't](https://www.pymnts.com/news/artificial-intelligence/2026/procurement-teams-use-ai-to-reach-deals-humans-cant/)、[Forrester: 2026 B2B Marketing, Sales, And Product Predictions](https://investor.forrester.com/news-releases/news-release-details/forresters-2026-b2b-marketing-sales-and-product-predictions-b2b)

### 2026-07-13: 初版執筆
- **内容**: 購買・調達職における生成AI活用事例として、RFP/RFQドラフト作成、複数サプライヤー見積の比較・構造化、サプライヤーリスク評価・与信情報の要約(反社チェックは人による確認が必須)、発注契約書の一次レビュー、価格交渉準備(Walmart×Pactum AIの自動交渉事例含む)、支出分析レポート作成、定型連絡文面の自動化についてコピペ用プロンプト例を整理。SAP Ariba/Coupa/intra-mart Procurement Cloud/Leanerなど主要調達プラットフォームのAI機能比較と、法務レビューとの役割分担・情報漏洩対策の注意点をまとめた
- **出典**: [Deloitte: Generative AI in Procurement (2026 Global CPO Survey)](https://www.deloitte.com/us/en/services/consulting/blogs/business-operations-room/generative-ai-in-procurement-cpo-survey.html)、[aimultiple: 10+ AI Procurement Use Cases & Case Studies](https://aimultiple.com/ai-procurement)、[SAVIC Technologies: Next-Gen SAP Ariba 2026](https://www.savictech.com/insights/next-gen-sap-ariba-ai-source-to-pay-joule-agents-2026/)、[intra-mart Procurement Cloud: 生成AIが変える調達・購買業務の未来とは](https://procurement.intra-mart.jp/column/procurement/procurement-with-generative-ai)、[Leaner: リーナーAI見積査定](https://leaner.jp/ax)、[Supply Chain Management Review: Doing more with less - Practical AI moves for procurement teams in 2026](https://www.scmr.com/article/doing-more-with-less-practical-ai-moves-for-procurement-teams-in-2026)、[Bloomberg: Walmart Uses Pactum AI Tools To Handle Vendor Negotiations](https://www.bloomberg.com/news/articles/2023-04-26/walmart-uses-pactum-ai-tools-to-handle-vendor-negotiations)、[PYMNTS: Walmart Reportedly Finds 75% of Vendors Prefer Negotiating With Chatbot](https://www.pymnts.com/news/artificial-intelligence/2023/walmart-finds-75-percent-vendors-prefer-negotiating-with-chatbot/partial/)、[RoboRobo: AI与信・反社チェック](https://blog.roborobo.co.jp/credit/%E5%9B%BD%E5%86%85%E5%A4%A7%E6%89%8B2%E7%A4%BE%E3%82%92%E5%BE%B9%E5%BA%95%E6%AF%94%E8%BC%83%EF%BC%81%E4%BF%A1%E7%94%A8%E8%AA%BF%E6%9F%BB%E4%BC%9A%E7%A4%BE%E3%82%92%E9%81%B8%E3%81%B6%E6%99%82%E3%81%AB/)
