---
title: "Part 14: 業種別 生成AI活用事例"
part: 14
---

# Part 14: 業種別 生成AI活用事例

各業種における生成AIの活用事例を、業種ごとに整理して集約する場所。
Part 1〜13 が「概念・手法の教科書」であるのに対し、ここは
「その業種で実際にどう使われているか」の事例カタログとして育てる。

- 事例は「どの業務で・どのツールで・どんな効果が出たか」を具体で書く
- 1つの事例が複数業種にまたがる場合は、主となる業種の章に置き、他章から相互リンクする
- どの業種にも当てはまらない/分類が難しいテーマは、末尾の「その他・未分類」に一旦置き、
  内容が育ったら該当パートや業種の章へ移動してよい
- 定期的(月1回程度)に見直し、体系への移動や新しい章としての昇格をユーザーに提案する

## 書き方の指針(このパート固有)

雛形は `templates/topic-page.md`。章の単位は業種、ページの単位は原則「1業種1ページ」とする。

このパートは教科書ではなく**事例カタログ**である。一般論の「製造業でもAIが使えます」で
終わらせず、**実名企業が・どの業務で・何を使い・どうなったか**を書く。

**コピペ用のプロンプト例は載せない。**「どう指示すれば動くか」は Part 5
(プロンプトエンジニアリング)・Part 12(業務活用・実践)の担当であり、事例ページに
置くと事例と手引きが混在する。手法に触れたくなったらそれらのページへリンクする。
事例カードの中で、導入企業が「プロンプト集を社内配布した」のように**事実として
プロンプトに言及するのは問題ない**(禁止するのは読者向けの実例掲載)。

### 導入事例カタログ

各ページに「## 導入事例カタログ」の節を置き、**実名企業の事例を1事例=1カード**で書く。
カードの書式・必須メタデータ(導入形態/段階/効果の時点と公表主体/最終確認日/出典)は
**`templates/case-card.md` が正**。Part 15(職種別)と共通の書式を使う。

- **件数**: 新規執筆は実在事例 **5件以上**、既存ページへの事例追加は **3件以上**
- 件数を満たせない業種は無理に埋めず次回に回す(**水増し禁止**。想定シナリオで件数を稼がない)
- 業界全体の動きを俯瞰する「主要プレイヤーの取り組みマップ」(表形式)を併用してよい。
  ただし表の各行にも**企業名・時期・効果の出典**を伴わせ、カードと同じ厳しさで書く
- 既存ページ(この指針より前に書かれたもの)は、事例追加・最新化の対象になったタイミングで
  「導入事例カタログ」節に寄せていく。既存の「代表事例の詳細」節は、
  内容を保ったままカード書式に整えるか、カタログ節の下に移す
- Part 15(職種別)と同じ事例が候補になったときの置き場所は `templates/case-card.md` の
  「Part 14 と Part 15 の重複の扱い」に従う
- ツールの提供元企業に触れるときは深掘りせず、Part 16(国内)・Part 17(海外)へリンクする

## 章構成(分類の地図)

### 第1章 製造業
- 設計・生産・品質管理・保守での活用

### 第2章 小売・流通・EC
- 商品説明生成、需要予測、接客・カスタマーサポート

### 第3章 金融・保険
- 融資・審査、コンプライアンス、レポート作成

### 第4章 医療・ヘルスケア
- 問診・記録作成、文献調査、患者向け説明

### 第5章 建設・不動産
- 図面・書類作成、物件情報生成、契約チェック

### 第6章 IT・情報通信
- 開発支援、ドキュメント生成、社内ヘルプデスク

### 第7章 メディア・広告・エンタメ
- コンテンツ制作、コピー生成、リサーチ・企画

### 第8章 教育
- 教材作成、個別指導、採点・フィードバック

### 第9章 公共・自治体
- 住民対応、文書作成、政策リサーチ

### 第10章 物流・運輸
- 配送最適化、問い合わせ対応、マニュアル整備

### 第11章 士業・専門サービス
- 法律・会計・コンサルでの調査・ドラフト作成

### 第12章 その他・未分類
- 上記の業種に当てはまらない事例・分類が難しいテーマの一時受け皿

## 収録ページ

(まだありません。新規ページを作成したらここに `- [タイトル](file-name.md)` の形で追記)
- [農業における生成AI活用事例](agriculture-ai-use-cases.md)
- [建設・不動産における生成AI活用事例](construction-realestate-ai-use-cases.md)
- [保育・幼児教育における生成AI活用事例](childcare-early-education-ai-use-cases.md)
- [教育における生成AI活用事例](education-ai-use-cases.md)
- [学習塾・予備校における生成AI活用事例](cram-school-tutoring-industry-ai-use-cases.md)
- [エネルギー・電力・インフラにおける生成AI活用事例](energy-infrastructure-ai-use-cases.md)
- [金融・保険における生成AI活用事例](finance-insurance-ai-use-cases.md)
- [外食・フードサービス業における生成AI活用事例](food-service-ai-use-cases.md)
- [医療・ヘルスケアにおける生成AI活用事例](healthcare-ai-use-cases.md)
- [訪問看護・在宅医療における生成AI活用事例](home-nursing-care-ai-use-cases.md)
- [宿泊・観光業における生成AI活用事例](hospitality-tourism-ai-use-cases.md)
- [IT・情報通信における生成AI活用事例](it-telecom-ai-use-cases.md)
- [SIer・システムインテグレーション業界における生成AI活用事例](system-integrator-industry-ai-use-cases.md)
- [物流・運輸における生成AI活用事例](logistics-transportation-ai-use-cases.md)
- [製造業における生成AI活用事例](manufacturing-ai-use-cases.md)
- [メディア・広告・エンタメにおける生成AI活用事例](media-entertainment-ai-use-cases.md)
- [士業・専門サービスにおける生成AI活用事例](professional-services-ai-use-cases.md)
- [特許事務所・弁理士事務所における生成AI活用事例](patent-attorney-firm-ai-use-cases.md)
- [公共・自治体における生成AI活用事例](public-sector-ai-use-cases.md)
- [郵便・信書便業界における生成AI活用事例](postal-service-industry-ai-use-cases.md)
- [小売・流通・ECにおける生成AI活用事例](retail-ai-use-cases.md)
- [アパレル・ファッション業界における生成AI活用事例](apparel-fashion-ai-use-cases.md)
- [人材紹介・人材サービス業における生成AI活用事例](staffing-recruiting-industry-ai-use-cases.md)
- [自動車業界における生成AI活用事例](automotive-industry-ai-use-cases.md)
- [介護業界における生成AI活用事例](eldercare-ai-use-cases.md)
- [航空業界における生成AI活用事例](airline-industry-ai-use-cases.md)
- [スポーツ業界における生成AI活用事例](sports-industry-ai-use-cases.md)
- [海運・港湾業界における生成AI活用事例](maritime-shipping-ai-use-cases.md)
- [NPO・非営利団体における生成AI活用事例](npo-nonprofit-ai-use-cases.md)
- [化学・素材業界における生成AI活用事例](chemical-materials-industry-ai-use-cases.md)
- [製薬業界における生成AI活用事例](pharmaceutical-industry-ai-use-cases.md)
- [ゲーム業界における生成AI活用事例](game-industry-ai-use-cases.md)
- [美容業界(理美容・エステ・ネイル)における生成AI活用事例](beauty-industry-ai-use-cases.md)
- [出版・印刷業における生成AI活用事例](publishing-printing-ai-use-cases.md)
- [半導体・電機業界における生成AI活用事例](semiconductor-electronics-ai-use-cases.md)
- [鉄道業界における生成AI活用事例](railway-industry-ai-use-cases.md)
- [食品製造業における生成AI活用事例](food-manufacturing-ai-use-cases.md)
- [BPO・コールセンター運営業界における生成AI活用事例](bpo-call-center-industry-ai-use-cases.md)
- [警備業界における生成AI活用事例](security-services-industry-ai-use-cases.md)
- [商社・卸売業における生成AI活用事例](trading-wholesale-ai-use-cases.md)
- [廃棄物処理・リサイクル業界における生成AI活用事例](waste-management-recycling-ai-use-cases.md)
- [ペット関連産業(ペットケア・動物病院)における生成AI活用事例](pet-care-industry-ai-use-cases.md)
- [石油製品・LPガス販売業界における生成AI活用事例](petroleum-lpgas-retail-ai-use-cases.md)
- [旅客輸送(バス・タクシー・ライドシェア)業界における生成AI活用事例](passenger-transport-ai-use-cases.md)
- [ビル管理・ファシリティマネジメント業界における生成AI活用事例](facility-management-ai-use-cases.md)
- [リユース・二次流通業界における生成AI活用事例](secondhand-resale-industry-ai-use-cases.md)
- [鉄鋼・金属加工業における生成AI活用事例](steel-metal-processing-ai-use-cases.md)
- [造船業における生成AI活用事例](shipbuilding-industry-ai-use-cases.md)
- [林業・水産業における生成AI活用事例](forestry-fisheries-ai-use-cases.md)
- [フィットネス・スポーツクラブ業界における生成AI活用事例](fitness-industry-ai-use-cases.md)
- [冠婚葬祭業(結婚式・葬儀)における生成AI活用事例](wedding-funeral-industry-ai-use-cases.md)
- [婚活・マッチングサービス業界における生成AI活用事例](matchmaking-dating-industry-ai-use-cases.md)
- [中古車販売・オークション業界における生成AI活用事例](used-car-sales-auction-industry-ai-use-cases.md)
- [スーパーマーケット業界における生成AI活用事例](supermarket-industry-ai-use-cases.md)
- [産業用ロボット・FA(ファクトリーオートメーション)メーカーにおける生成AI活用事例](industrial-robotics-fa-ai-use-cases.md)
- [太陽光発電・再生可能エネルギー事業における生成AI活用事例](solar-renewable-energy-ai-use-cases.md)
- [害虫駆除・特殊清掃業界における生成AI活用事例](pest-control-specialty-cleaning-industry-ai-use-cases.md)
- [コンビニエンスストア業界における生成AI活用事例](convenience-store-industry-ai-use-cases.md)
- [ホームセンター(DIY小売)業界における生成AI活用事例](home-center-diy-retail-ai-use-cases.md)
- [自動車整備・鈑金業界における生成AI活用事例](auto-repair-bodyshop-industry-ai-use-cases.md)
- [語学学校業界における生成AI活用事例](language-school-industry-ai-use-cases.md)
- [フードデリバリー・宅配代行業界における生成AI活用事例](food-delivery-industry-ai-use-cases.md)
- [造園・エクステリア業界における生成AI活用事例](landscaping-exterior-industry-ai-use-cases.md)
- [測量・ドローン点検業界における生成AI活用事例](surveying-drone-inspection-industry-ai-use-cases.md)
- [広告代理店業界における生成AI活用事例](advertising-agency-industry-ai-use-cases.md)
- [証券・資産運用業界における生成AI活用事例](asset-management-securities-industry-ai-use-cases.md)
- [サイバーセキュリティ業界における生成AI活用事例](cybersecurity-industry-ai-use-cases.md)
- [大学・高等教育機関における生成AI活用事例](higher-education-industry-ai-use-cases.md)
- [医療機器製造業における生成AI活用事例](medical-device-manufacturing-ai-use-cases.md)
- [上下水道(水道インフラ)業界における生成AI活用事例](water-utility-industry-ai-use-cases.md)
- [テーマパーク・レジャー施設業界における生成AI活用事例](theme-park-leisure-facility-ai-use-cases.md)
- [歯科業界における生成AI活用事例](dental-industry-ai-use-cases.md)
- [決済・フィンテック業界における生成AI活用事例](payment-fintech-industry-ai-use-cases.md)
- [イベント・展示会業界における生成AI活用事例](event-exhibition-industry-ai-use-cases.md)
- [パチンコ・アミューズメント業界における生成AI活用事例](amusement-pachinko-industry-ai-use-cases.md)
- [リフォーム・リノベーション業界における生成AI活用事例](home-renovation-remodeling-ai-use-cases.md)
- [レンタル・リース業界における生成AI活用事例](rental-leasing-industry-ai-use-cases.md)
- [化粧品業界における生成AI活用事例](cosmetics-industry-ai-use-cases.md)
- [家具・インテリア業界における生成AI活用事例](furniture-interior-industry-ai-use-cases.md)
- [鉱業・資源開発における生成AI活用事例](mining-resource-industry-ai-use-cases.md)
- [調剤薬局・ドラッグストア業界における生成AI活用事例](pharmacy-drugstore-industry-ai-use-cases.md)
- [クリーニング業界における生成AI活用事例](dry-cleaning-industry-ai-use-cases.md)
- [引越し業界における生成AI活用事例](moving-relocation-industry-ai-use-cases.md)
- [外国人材紹介・技能実習/特定技能支援業界における生成AI活用事例](foreign-worker-staffing-industry-ai-use-cases.md)
- [アニメ・映像制作業界における生成AI活用事例](anime-video-production-industry-ai-use-cases.md)
- [障害福祉サービス事業者における生成AI活用事例](disability-welfare-services-ai-use-cases.md)
- [フリマ・C2Cマーケットプレイス運営業界における生成AI活用事例](c2c-marketplace-platform-industry-ai-use-cases.md)
- [自動車ディーラー(新車販売・アフターサービス)業界における生成AI活用事例](car-dealership-industry-ai-use-cases.md)
- [動物園・水族館業界における生成AI活用事例](zoo-aquarium-industry-ai-use-cases.md)
- [eスポーツ業界における生成AI活用事例](esports-industry-ai-use-cases.md)
- [フリーランス・ギグワーカープラットフォーム業界における生成AI活用事例](gig-economy-platform-industry-ai-use-cases.md)
- [家電量販店業界における生成AI活用事例](consumer-electronics-retail-industry-ai-use-cases.md)
- [会計事務所・税理士法人における生成AI活用事例](accounting-tax-firm-industry-ai-use-cases.md)
- [図書館・博物館業界における生成AI活用事例](library-museum-industry-ai-use-cases.md)
- [地方銀行・信用金庫業界における生成AI活用事例](regional-bank-credit-union-ai-use-cases.md)
- [データセンター運営業界における生成AI活用事例](data-center-operation-industry-ai-use-cases.md)
- [カラオケ・ネットカフェ・複合カフェ業界における生成AI活用事例](karaoke-internet-cafe-amusement-facility-ai-use-cases.md)
- [百貨店業界における生成AI活用事例](department-store-industry-ai-use-cases.md)
- [動画配信・OTTプラットフォーム業界における生成AI活用事例](video-streaming-ott-industry-ai-use-cases.md)
- [測量・地図(地理空間情報)業界における生成AI活用事例](geospatial-mapping-industry-ai-use-cases.md)
- [自動車部品サプライヤー(ティア1・ティア2)業界における生成AI活用事例](auto-parts-supplier-industry-ai-use-cases.md)
- [宇宙・衛星産業における生成AIの活用事例](satellite-space-industry-ai-use-cases.md)
- [暗号資産・仮想通貨取引所業界における生成AI活用事例](crypto-exchange-industry-ai-use-cases.md)
- [法律事務所・弁護士法人における生成AI活用事例](law-firm-legal-services-ai-use-cases.md)
- [税務署・国税庁など税務行政における生成AI活用事例](tax-administration-agency-ai-use-cases.md)
- [消防・防災機関における生成AI活用事例](fire-disaster-prevention-agency-ai-use-cases.md)
- [経営コンサルティング業界における生成AI活用事例](management-consulting-industry-ai-use-cases.md)
