---
title: "フードデリバリー・宅配代行業界における生成AI活用事例"
part: 14
chapter: 第10章 物流・運輸
tags: [フードデリバリー, 宅配代行, 配車最適化, 需要予測, ラストマイル物流]
created: 2026-08-28
updated: 2026-12-23
---

# フードデリバリー・宅配代行業界における生成AI活用事例

## これは何か

フードデリバリー・宅配代行業界(Uber Eats・出前館・Wolt・foodpandaなどのプラットフォーム事業者、およびそこに出店する飲食店の宅配運用)は、「注文が来た瞬間から数十分以内に配達員をマッチングし、最短ルートで届ける」というオンデマンド型のラストマイル物流を、天候・時間帯・イベントで激しく変動する需要のもとで成立させる必要がある業種である。需要予測・配車マッチング・価格(インセンティブ)設計を人の手で最適化するのは不可能な規模とスピードのため、AI活用の歴史が他業種より長く、近年はそこに生成AIによる加盟店支援・カスタマーサポート・不正検知が重なってきている。
本ページは、[ドライバー・配送スタッフにおける生成AI活用事例](../part15-job-role-cases/driver-delivery-staff-ai-use-cases.md)が配達員「個人」がスマホでAIをどう使うかを扱うのに対し、**プラットフォーム事業者・加盟店(飲食店)側が事業運営としてAI・生成AIをどう組み込んでいるか**に絞って整理する。

## 仕組み・背景

フードデリバリー業界のAI活用は、時系列でみると2つの層が重なっている。

1. **予測・最適化系AI(従来型の機械学習が中心)**: 配達員と注文のマッチング、ルート最適化、到着時刻(ETA)予測、需要予測に基づく価格・インセンティブ設定など、「判断・予測」を担う領域。プラットフォームの創業初期から実装されており、生成AIブーム以前から存在する
2. **生成AI(LLM)系**: 2023年前後から急速に広がった領域で、主に「加盟店向けのメニュー写真・商品説明文の自動生成」「利用者向けカスタマーサポートの対話」「不正の疑いがある事案を人へ引き渡す前の一次判定・要約」に使われている

需要側の変動要因は天候・曜日・近隣イベント・スポーツ中継などの外的要因が大きく、供給側(配達員)は自由参加のギグワーカーが中心という特性があるため、「今この瞬間、どのエリアに何人の配達員が必要か」を予測し、動的にインセンティブで誘導する仕組みが各社の中核技術になっている。同時に、この配車・インセンティブのアルゴリズムは配達員の収入や加盟店の売上に直結するため、EUでは2024年に「プラットフォーム労働指令」(Platform Work Directive)が発効し、アルゴリズム管理の透明性説明が義務化の方向にある。Woltは2022年から毎年「Algorithmic Transparency Report」を公開し、2025年10月に4回目の報告書を出すなど、業界内でもガバナンス対応が進んでいる([Wolt Newsroom「Four years of transparency」](https://press.wolt.com/en-WW/255073-four-years-of-transparency-wolt-continues-to-shed-light-on-algorithms-that-shape-local-commerce/))。出前館も2025年に「AI倫理基本方針」を策定・公開しており、AIの判定と人の最終判断をどう切り分けるかを明文化している([出前館 note「AIを正しく、安全に使うために」](https://note.com/demae_can/n/n01a525837fe4))。

## 使いどころ・使い分け

| 業務 | AIの型 | 主に使う側 | 代表例 |
|---|---|---|---|
| 配車マッチング・ルート最適化 | 予測・最適化AI(従来型ML中心) | プラットフォーム(事業者は選べない) | 出前館AIルート最適化、Uber Eats配車AI、DoorDash「Dot」のAIディスパッチャー、Wolt ML走行時間予測 |
| 需要予測に基づく動的インセンティブ | 予測・最適化AI | プラットフォーム(事業者は選べない) | 出前館「ブースト」、Uber Eats「1時間先需要予測」「おすすめエリア」 |
| 注文予測・天候連動の需要創出 | 予測AI+生成AI(広告最適化) | プラットフォーム主導、加盟店は活用を選べる | 出前館×Moloco「Moloco Commerce Media」の天候連動広告 |
| カスタマーサポートの一次対応 | 生成AI(対話) | プラットフォーム(消費者向け)/加盟店(自社対応) | Uber EatsのAIアシスタント、FAQチャットボット |
| メニュー写真・商品説明文の自動生成 | 生成AI(画像補正・文章生成) | 加盟店(任意で使う) | DoorDashのAIカメラ・説明文生成、Uber Eats「Menu Maker」、出前館×Gemini |
| 不正注文・なりすまし検知 | 予測AI(異常検知・グラフ学習) | プラットフォーム(事業者は選べない) | Uber「Mastermind」「Risk Entity Watch」、出前館の名義貸し検知 |

判断基準:
- **配車・価格・マッチングのアルゴリズムは事業者側が「使うか選べない」領域**。飲食店・配達員にできるのは、提示されたおすすめエリアやブースト情報をどう解釈して行動するかという活用の工夫にとどまる
- **加盟店が「使うかどうかを選べる」のは、生成AIによるメニュー写真・説明文生成やAI広告など、任意のオプション機能**。ここは投資対効果を自分で判断できる
- **消費者向けチャットボットは「定型・低リスク」な問い合わせ(注文状況・配達時間の確認、再注文)までを自動応答の対象とし、返金判断・アレルギー対応・重大クレームは人にエスカレーションする**設計が各社共通している

## 実務での使い方

### 事例1: 配車AI・ルート最適化(プラットフォーム側の中核技術)

- 出前館はアプリのバージョン2.6で、リアルタイムの交通状況と過去の配送データをもとに最適経路を計算するAIルート最適化を導入し、平均15%の時間短縮を実現。配達員向けの需要ヒートマップの精度も強化している([アプリの達人「AIルート最適化・ヒートマップ改善」](https://app-tatsujin.com/demae-kanko-2026-app-update-overview/))
- DoorDashは2025年9月、自社開発の配送ロボット「Dot」と、それを運用する「Autonomous Delivery Platform」を発表した。この基盤は単なる配車システムではなく「AIディスパッチャー」として機能し、速度・コスト・場所・経験などをリアルタイムに評価して、人の配達員(Dasher)・Dot・ドローン・歩道ロボットのうち最適な配達手段を自動で割り当てる([DoorDash公式「DoorDash Unveils Dot」](https://about.doordash.com/en-us/news/doordash-unveils-dot)、[Restaurant Dive](https://www.restaurantdive.com/news/doordash-dot-smart-scales-autonomous-delivery-platform/761494/))
- Woltは2023年から機械学習ベースの走行時間予測モデルを導入し、過去の配達実績から時間帯ごとの走行時間の変動パターンを学習して到着時刻(ETA)の精度を高めている。到着地点の混雑度・注文サイズ・配達員の乗り物の種類なども加味した予測を1時間ごとに更新する仕組みになっている(Wolt Algorithmic Transparency Report関連情報より)

これらはいずれもプラットフォームの専有技術であり、飲食店・配達員は「導入するかどうか」を選ぶ立場にない点が、次の事例(加盟店向け生成AI機能)とは対照的である。

### 事例2: 需要予測AIに基づく動的な配達員インセンティブ設計

- 出前館の配達報酬は「基本報酬 × ブースト(インセンティブ倍率)」で計算され、2023年4月以降、ブースト倍率は時間帯・エリアごとの需給バランスに応じて1件ごとにリアルタイムで変動する仕組みに変更された。配達距離が長いほど、また需要が高いエリアほど倍率が上がりやすい設計になっている([B4C「出前館の報酬とインセンティブ」](https://b4c.jp/demaecan-incentive/))
- Uber Eatsは配達パートナー向けに「1時間先の需要予測」と「おすすめエリア」タブを提供し、ピーク時間前にどのエリアへ移動すべきかをアプリの提案から把握できるようにしている。需要と配達員の供給バランスに応じて時給的な上乗せ(ピークプライシング)がリアルタイムに変動する仕組みも組み込まれている([アプリの達人「2026年Uber Eats配達パートナー収入最大化戦略」](https://app-tatsujin.com/uber-eats-delivery-partner-income-strategies-2026/))
- Woltは「タスク配分は稼働可能時間・位置・車両タイプ・特別な対応力といった客観的基準に基づき、すべてのクーリエ(配達員)を平等に扱う」という原則をAlgorithmic Transparency Reportで説明しており、需要予測とインセンティブの仕組みそのものを毎年開示することで、アルゴリズム管理の説明責任を果たそうとしている([Wolt Newsroom「Algorithmic Transparency: Courier Partners」](https://press.wolt.com/en-WW/237304-algorithmic-transparency-courier-partners/))

事業者側にとっての意味は、こうした動的インセンティブが配達員の収入・稼働意欲を直接左右する経営レバーであること。プラットフォームを選ぶ・比較する際は、インセンティブ設計の透明性(仕組みが説明されているか、稼働記録を配達員側が確認できるか)も評価軸になる。

### 事例3: 注文予測AI・天候連動広告による需要創出(加盟店支援)

出前館は2024年11月26日から、Molocoの生成AI活用リテールメディア広告ソリューション「Moloco Commerce Media」を使った「オーダーブースト広告」を加盟店向けに提供している。天候・気温・時刻などのリアルタイムな外部データと、利用者ごとの過去の注文履歴・閲覧行動を組み合わせ、生成AIが購買意欲の高いタイミングで広告を最適表示する仕組みで、加盟店は実際に注文が成立した場合のみ課金される「CPO(Cost Per Order)」型の価格設定のためコストリスクが小さく、広告費対効果(ROAS)を最大10倍に高めた実績が公表されている([Moloco プレスリリース](https://prtimes.jp/main/html/rd/p/000000022.000076497.html)、[日本ネット経済新聞](https://netkeizai.com/articles/detail/19417))。

なお、飲食店側の発注量・仕込み量そのものの需要予測(気象データ×POSデータでの来客数予測など)は業種横断のテーマであり、詳細は[外食・フードサービス業における生成AI活用事例](./food-service-ai-use-cases.md)を参照してほしい。本ページで扱うのは、デリバリープラットフォーム特有の「配達需要予測を起点に広告・配達員配置へつなげる」活用に絞っている。

### 事例4: カスタマーサポートのAIチャットボット化

Uber Eatsは、利用者からの「注文状況を確認したい」「似た条件のレストランを探したい」「先週と同じものを再注文したい」といった問い合わせに答え、レコメンドや再注文をサポートするAIチャットボット/アシスタント機能を導入している。より複雑な問い合わせやクレームについては、チャットボットから人のカスタマーサポート担当へシームレスに引き渡す設計になっている([Insidr.ai「Uber Eats Introduces AI Chatbot Assistance」](https://www.insidr.ai/uber-eats-introduces-ai-chatbot-assistance/)、[Restaurant Business Online](https://www.restaurantbusinessonline.com/technology/uber-eats-adding-ai-chatbot-help-people-find-restaurants))。フードデリバリー各社に共通するのは、「注文状況・配達時間の確認」「キャンセル手続きの案内」のような定型かつ被害の小さい問い合わせをAIの一次対応の対象とし、返金判断やアレルギー関連の訴え、重大なクレームは人の判断に委ねる設計である。

加盟店側が自社で顧客対応の下書きを作る場合には、汎用チャットAIを使って遅延・欠品時の返信文を素早く整えることができる。

### 事例5: メニュー写真・商品説明文の生成AIによる自動作成(加盟店向け支援機能)

- DoorDashは2025年4月、加盟店向けの管理アプリ「Business Manager App」にAIを活用した一連の機能を発表した。AIカメラ機能はフレーミング・照明・背景をリアルタイムに補正して食欲をそそる写真を数秒で撮影できるようにし、ワンクリックで商品説明文を生成する機能、AIによる写真の自動承認機能(ガイドラインを満たす写真を1分程度で承認)も同時に提供している。メニュー写真がある店舗は月間売上が平均44%増加するというデータも公表されている([DoorDash公式プレスリリース](https://about.doordash.com/en-us/news/doordash-unveils-ai-powered-tools-to-enhance-online-menus-and-streamline-merchant-operations)、[Food On Demand](https://foodondemand.com/04092025/doordash-offers-ai-tools-to-operators-for-image-and-menu-optimization/))
- Uber Eatsは「Menu Maker」機能内で、POS連携をしていない加盟店向けにAI生成の商品説明文を一括作成できる機能を導入した。生成された説明文はそのまま公開する前に加盟店がレビュー・編集でき、低品質な写真を自動補正する機能や、利用者レビューをAIが要約して改善点を提示する機能もあわせて展開している([Perishable News](https://perishablenews.com/retailfoodservice/uber-eats-is-adding-ai-to-menus-food-photos-and-reviews/)、[Uber公式ブログ「Boost orders with better menu descriptions」](https://www.uber.com/en-GB/blog/menu-descriptions/))
- 出前館は2024年後半、Googleの生成AI「Gemini」を使い、商品名と商品画像を読み込ませて購買意欲の湧く商品説明文を生成する仕組みのPoC(概念実証)を20店舗で実施した。実店舗の運営で手一杯になりデリバリー側の商品説明を充実させられない加盟店が多く、それが注文機会の損失につながっていたという課題認識から始まっている([NewsPicks「【出前館】効率化だけじゃない。事業が“伸びる”生成AI『Gemini』活用術」](https://newspicks.com/news/10823695/body/)、[AI経営総合研究所](https://ai-keiei.shift-ai.co.jp/interview-f6-demae_can/))

### 事例6: 不正注文・なりすまし検知へのAI活用

- Uber(Uber Eatsを含む)は、決済不正・口コミ通謀・プロモーション濫用・GPSスプーフィングなど広範な不正パターンに対応するため、ルールエンジン「Mastermind」とグラフ関係学習モデルを組み合わせた不正検知システムを運用している。さらに異常検知システム「Risk Entity Watch」や、配達員が定期的にセルフィーで本人確認を行う「Real-Time ID Check」も併用し、アカウントの乗っ取りや名義貸しを検知している([Uber Engineering Blog「Fraud Detection: Using Relational Graph Learning to Detect Collusion」](https://eng.uber.com/fraud-detection/)、[Uber Blog「Risk Entity Watch」](https://www.uber.com/blog/risk-entity-watch/))
- 出前館は、資格を持たない人が配達員アカウントを不正に借りて稼働する「名義貸し」を検知していたと公表しており、アカウント作成時の審査手順の追加、名義貸しが疑われるアカウントへの追加審査プログラム、顔認証を含む本人確認システムの強化などの対応を進めている([ITmedia NEWS「出前館、配達員アカウントの不正貸し出しに『断固として許容しない』」](https://www.itmedia.co.jp/news/article/2505/15/1250515170/))
- 出前館はこうした判定の仕組みを「AIが即座に状況を判定し、不正の可能性や重篤な問題が発生した場合には人間が介入して精査する」という切り分け役としてAIを位置づけており、この考え方を「AI倫理基本方針」として明文化・公開している([出前館 note「AIを正しく、安全に使うために」](https://note.com/demae_can/n/n01a525837fe4)、[出前館 AI倫理基本方針](https://corporate.demae-can.co.jp/ir_information/policy/ai-ethics.html))

## 導入事例カタログ

フードデリバリーのプラットフォーム事業者が生成AI(LLM)を自社の業務に組み込んだ事例を、実名で集めた。
上の「実務での使い方」は配車・インセンティブ・加盟店向け機能など**利用者や加盟店から見える機能**が中心だったが、
ここでは**配達員・利用者のサポート窓口、社内の業務、ソフトウェア開発**といった事業者の裏側の業務を中心に、注文の入口と加盟店支援の事例も加えている(2026年12月時点)。
出前館の事例は、本文で触れた商品説明文の生成とは**別の取り組み**(社内の部門展開)である。

### 出前館(国内フードデリバリー大手) — 対象業務: 営業リスト作成・CSの問い合わせ対応など社内業務全般
- **導入形態**: 汎用チャットAI活用(「ChatGPTなどのAIツール」を各部門に展開)
- **段階**: 全社展開(2023年に加盟店向けプロダクトへの導入から始め、2025年に各部門へ展開)
- **やったこと**: 営業企画チームが、外部委託していた営業先リスト(アタックリスト)の作成をAIで自動化した。CS部門では、過去事例を学習したAIの支援を受けながら若手が問い合わせに対応できるようにした。利用希望者にはeラーニングの受講を義務付け、生成物を専門部署が最終確認する「公開レビュー」を設けている。活用ノウハウはSlackの専用チャンネルで共有する
- **効果**: アタックリスト作成の外注コストを削減(削減額は数値公表なし)。利用率の低いライセンスを回収して配り直し、ライセンスの利用率95%以上を維持(2025年10月時点・第三者取材。執行役員 IT本部 本部長 兼 VPoE 米山輝一氏へのインタビュー)。本人も「数字としてはまだ小さいかもしれません」と述べている
- **学べること**: ライセンスは「配って終わり」にせず、利用率を見て回収・再配分すると、使いたい人に行き渡り費用の無駄も減る
- **出典**: [AI経営総合研究所「出前館が生成AI導入を進める短期的なROIを超えた意義」(2025年10月14日)](https://ai-keiei.shift-ai.co.jp/interview-f6-demae_can/) / 最終確認日: 2026-12-02

### DoorDash(米国フードデリバリー最大手・月間アクティブ配達員200万人(2023年末時点)、海外) — 対象業務: 配達員(Dasher)からの電話問い合わせ対応
- **導入形態**: 内製(AWSの生成AI支援チームと共同で、Amazon Bedrock上のAnthropic「Claude 3 Haiku」とAmazon Connect・Amazon Lexで構築)
- **段階**: 全社展開(2024年初めにテストを終え、全配達員向けに展開済み)
- **やったこと**: 運転中で電話を使うことが多い配達員向けに、音声だけで完結する生成AIの自己解決窓口を作った。公開済みのヘルプセンター記事をRAG(資料を検索して回答に使う仕組み)で参照して答える。個人を特定できる情報には生成AIからアクセスさせない設計で、設計・実装は8週間、ライブテスト開始まで2か月だった
- **効果**: 1日あたり数十万件の配達員からの電話を生成AIが受け付け、応答の遅延は2.5秒以内。開発期間は50%短縮、テスト能力は50倍(ベンダー公表・AWS導入事例。公開日の記載なし、2024年初めのテスト完了後の内容)。なお同じページにある「転送49%減・一次解決率12%向上・年300万ドルの費用削減」は**生成AI導入前の従来型音声ボット(Amazon Lex)の成果**であり、生成AIの効果ではない
- **学べること**: 回答の根拠を公開済みのヘルプ記事に限り、個人情報に触れさせない設計にすると、短期間で本番展開まで進めやすい
- **出典**: [AWS導入事例「DoorDash Bedrock Case Study」](https://aws.amazon.com/solutions/case-studies/doordash-bedrock-case-study/) / 最終確認日: 2026-12-02

### Swiggy(インドのフードデリバリー大手、海外) — 対象業務: 利用者向けカスタマーサポート(チャット)
- **導入形態**: 内製(Databricksの基盤上でAIエージェントを構築)
- **段階**: 不明(本番運用の結果として報告しているが、記事中でPOC(概念実証)とも表現しており、範囲は明記されていない)
- **やったこと**: 注文状況の確認・返金依頼などの問い合わせに答えるAIエージェントを作った。LLM2段の処理から始め、RAGを加え、最後は問い合わせの種類ごとにエージェントを分けるマルチエージェント構成に発展させた。オープンソースモデルの追加学習(ファインチューニング)は、学習済みの知識が失われる問題が出たため、プロンプトの工夫に切り替えた。応答難度に応じてモデルの大きさを使い分け、人への引き継ぎも残している
- **効果**: 「顧客の問い合わせの100%を人の介入なしに自動化」、数千件の同時セッションを1秒未満の遅延で処理(2025年10月時点・ベンダー公表)。ただし対象となった問い合わせの種類・期間・本番かPoCかは示されておらず、全問い合わせの実績とは読めない。担当者の振り分けはLLMだけでは正答率90%にとどまり、ルールベースを併用した
- **学べること**: 担当部署への振り分けのように100%の正確さが要る判断は、LLMだけに任せずルールと組み合わせる
- **出典**: [Databricks Blog「Redefining Customer Support: Swiggy's Enterprise-Scale AI Agent Built on Databricks」(2025年10月21日)](https://databricks.com/blog/redefining-customer-support-swiggys-enterprise-scale-ai-agent-built-databricks) / 最終確認日: 2026-12-02

### Delivery Hero(独のフードデリバリー大手・約65か国で1日1,100万件超の注文、海外) — 対象業務: ソフトウェア開発(コーディングの自動化)
- **導入形態**: 内製(自律型コーディングエージェント「Herogen」を構築。主力モデルはAnthropicのClaude Opus 4.5、Google Cloud経由で利用)
- **段階**: 部門展開(中央のエンジニアリング部門。エンジニア4,000人超のうち、Herogenの利用者は約15%)
- **やったこと**: 課題管理ツールJiraで割り当てたタスクをエージェントが受け取り、コードを書き、テストを回して修正し、プルリクエスト(変更の取り込み依頼)を出す。ClaudeとGeminiを組み合わせた「エージェントの合議」でレビューしてから、人が最終確認する。探索的な開発にはClaude Codeを併用する
- **効果**: マージ(本番コードへの取り込み)されたプルリクエストが1日100件超で全体の約9%、割り当てたチケットの成功率85%、2026年1〜3月期のマージ件数は当初の四半期目標の18倍(2026年時点・ベンダー公表)
- **学べること**: 1つのモデルの見落としを減らすため、複数モデルにレビューさせたうえで人が最終確認する多段構成にしている
- **出典**: [Anthropic(Claude)導入事例「Delivery Hero」](https://claude.com/customers/delivery-hero) / 最終確認日: 2026-12-02

### Zomato(Eternal傘下のインドのフードデリバリー大手、海外) — 対象業務: グループ全体のカスタマーサポート
- **導入形態**: 内製(自社の対話型AI基盤「Nugget」。AWS上に構築し、生成AIモデルはAmazon Bedrock経由で利用)
- **段階**: 全社展開(社内向けに作った仕組みを、2025年2月から社外の企業にも販売)
- **やったこと**: 音声・チャットなどの問い合わせにAIエージェントが答える仕組みを自社で開発した。社内で鍛えたものをそのまま製品化し、金融・保険・医療・宿泊などインドの40以上の組織が採用している
- **効果**: 問い合わせの85%をAIだけで解決、Zomatoの年間サポート費用が2,000万ドルから900万ドルへ55%減(2026年・ベンダー公表。AWSが掲載したIDC事例調査の要約で、測定期間や算出方法の記載なし)
- **学べること**: 問い合わせ件数が極端に多い会社では、サポートの自動化を外注せず自社で作り、実績を示して外販する道もある。多くの企業にとっては「買う側」の選択肢が増えたと読むほうが現実的
- **出典**: [AWS「IDC Case Study: Building Nugget」(2026年)](https://aws.amazon.com/resources/analyst-reports/idc/apac-ar-report-ardm-26-india-case-study-building-nugget/) / 最終確認日: 2026-12-23

### iFood(ブラジルのフードデリバリー大手・Prosus傘下、海外) — 対象業務: 利用者の料理選び・注文(会話型の注文アシスタント)
- **導入形態**: 内製(親会社Prosusと開発した独自の生成AIモデル「Large Commerce Model」を使う注文アシスタント「Ailo」)
- **段階**: PoC(2025年半ばからベータ提供。2025年10月時点で7万人超が試用)
- **やったこと**: アプリとWhatsApp(海外で普及しているメッセージアプリ)で、文字や音声で希望を伝えると、好みや文脈を踏まえて料理を提案し、支払いまで案内する。検索・キャンセル・レビューなど自社サービスの行動データで学習したモデルを使う
- **効果**: 従来のアプリ操作と比べ、購入に至る確率が48%高く、WhatsAppでは提案から支払いまでが33%速い(2025年10月・自社公表、ベータ段階の初期結果。本番展開後の数値ではない)
- **学べること**: 会話での注文は、新しいアプリを入れさせるより、利用者がすでに毎日使うメッセージアプリに置くと試してもらいやすい
- **出典**: [Bloomberg Línea(2025年10月10日、ポルトガル語)](https://www.bloomberglinea.com.br/tech/ifood-e-prosus-criam-modelo-proprietario-de-ia-para-atender-pedidos-via-whatsapp/) / 最終確認日: 2026-12-23

### Uber Eats(世界11,000以上の都市・加盟店150万超、海外) — 対象業務: 加盟店のメニュー説明文・写真・レビュー対応
- **導入形態**: 内製(加盟店向けの管理機能にAIを組み込み)
- **段階**: 不明(加盟店向けに提供中。国・対象範囲の記載なし)
- **やったこと**: メニューの説明文をAIが作る機能、画質の低い料理写真を見つけて補正する機能、利用者レビューから改善点と強みを要約する機能を、加盟店に提供している
- **効果**: AI機能を使う加盟店の78%が「効果がある」と回答(2026年8月・自社公表。調査方法の記載なし。売上などの実測値ではない)
- **学べること**: 個人経営の店ほどメニュー説明文と写真に手が回らない。プラットフォーム側の機能で下書きまで済ませ、店は事実確認(食材・アレルギー・量)に集中するとよい。写真の補正は、実物と違って見えないかを必ず確かめる
- **出典**: [Uber Newsroom「Smarter Tools for Restaurants to Help Them Thrive」(2026年8月26日)](https://www.uber.com/us/en/newsroom/merchant-product/) / 最終確認日: 2026-12-23

### 事例から見える傾向

- **最初に生成AIを入れるのはサポート窓口**: DoorDash(配達員の電話)とSwiggy(利用者のチャット)は、注文状況・返金などの定型の問い合わせから自動化している。毎日の注文数が数百万件規模になるため、問い合わせ対応の自動化の効果が大きい
- **根拠と権限を絞ってから任せる**: DoorDashは公開済みのヘルプ記事だけを根拠にして個人情報に触れさせず、Swiggyは振り分けにルールを併用し、Delivery Heroは人が最終確認する。どの事例も全件をAIだけで完結させていない
- **「注文の入口」と「加盟店の支援」にも広がる**: iFoodは会話での注文、Uber Eatsは加盟店のメニュー作成にAIを使っている。サポートの自動化は費用の削減、この2つは注文数を増やす狙いで、追うべき指標が違う
- **国内は社内業務への展開が先行**: 出前館はライセンス配分とeラーニング・公開レビューの仕組みづくりで部門展開を進めているが、効果の数値はまだ公表していない。海外の数値はいずれもベンダーか自社の公表で、対象範囲が限られる点に注意が必要

## 注意点・よくある誤解

- **配車・インセンティブ・不正検知のアルゴリズムは事業者側が「導入を選べない」領域である**: 飲食店・配達員が比較検討できるのは、プラットフォーム間でこれらの仕組みがどれだけ透明に説明されているか(Woltの年次報告書のような開示があるか)という点にとどまる
- **AI生成のメニュー写真・説明文は「実物と異なる」表現に注意する**: 実際の商品と異なる印象を過度に演出すると、日本では景品表示法の優良誤認表示にあたるリスクがある。美化しすぎず、実物に忠実な範囲でAIの提案を採用する([阪急阪神マーケティングソリューションズ「食品広告の法規と注意点」](https://hhms.co.jp/knowledge/food-advertising-laws/))
- **チャットボットは「低リスクな一次対応」に留める設計を確認する**: 注文状況の確認のような定型問い合わせはAIに任せてよいが、返金判断・アレルギー関連の訴え・重大クレームまでAIだけで完結させると、事故や信頼失墜につながる。人へのエスカレーション経路が用意されているかを事業者側も把握しておく
- **需要予測・不正検知AIの誤判定は配達員・加盟店の収入に直結する**: アカウントの誤停止や不当な評価低下が起きた場合の異議申立て窓口が用意されているかは、プラットフォームを選ぶ・使い続けるうえでの重要な確認事項になる
- **天候連動広告のようなAI活用は「導入して即効果」を期待しすぎない**: パーソナライズ広告や需要予測の精度は、注文履歴・閲覧行動などのデータが蓄積されるほど上がる。導入直後の数字だけで効果を判断しない

## 最初の一歩

デリバリープラットフォームに出店している飲食店であれば、まずはマーチャント管理画面(出前館・Uber Eats・DoorDashなど)にAI生成のメニュー説明文・写真補正機能があるか確認し、1品だけ試して1週間ほどクリック率・注文数の変化を見るところから始めるとよい。

## 関連トピック

- [ドライバー・配送スタッフにおける生成AI活用事例](../part15-job-role-cases/driver-delivery-staff-ai-use-cases.md)(配達員個人がAIをどう使うかは本ページと住み分け)
- [外食・フードサービス業における生成AI活用事例](./food-service-ai-use-cases.md)
- [物流・運輸における生成AI活用事例](./logistics-transportation-ai-use-cases.md)

## 更新履歴

### 2026-12-23: 導入事例カタログに海外3件を追加
- **内容**: Zomato(自社開発のサポートAI「Nugget」)・iFood(会話型の注文アシスタント「Ailo」)・Uber Eats(加盟店向けのAI機能)の3件を追加し、「事例から見える傾向」に注文の入口・加盟店支援への広がりを追記
- **出典**: [AWS: IDC Case Study Building Nugget](https://aws.amazon.com/resources/analyst-reports/idc/apac-ar-report-ardm-26-india-case-study-building-nugget/)、[Bloomberg Línea(2025年10月10日)](https://www.bloomberglinea.com.br/tech/ifood-e-prosus-criam-modelo-proprietario-de-ia-para-atender-pedidos-via-whatsapp/)、[Uber Newsroom(2026年8月26日)](https://www.uber.com/us/en/newsroom/merchant-product/)

### 2026-12-02: 導入事例カタログを新設(出前館/DoorDash/Swiggy/Delivery Hero)
- **内容**: 「導入事例カタログ」節を新設し、実名事例4件(出前館の生成AIの部門展開とライセンス運用、
  DoorDashのClaude 3 Haikuによる配達員向け音声サポート、SwiggyのDatabricks上のサポートAIエージェント、
  Delivery Heroの自律型コーディングエージェント「Herogen」)を事例カード形式で追加。「事例から見える傾向」を新設
- **出典**: [AI経営総合研究所(2025年10月14日)](https://ai-keiei.shift-ai.co.jp/interview-f6-demae_can/)、[AWS導入事例「DoorDash Bedrock Case Study」](https://aws.amazon.com/solutions/case-studies/doordash-bedrock-case-study/)、[Databricks Blog(2025年10月21日)](https://databricks.com/blog/redefining-customer-support-swiggys-enterprise-scale-ai-agent-built-databricks)、[Anthropic(Claude)導入事例「Delivery Hero」](https://claude.com/customers/delivery-hero)

### 2026-08-28: 初版執筆
- **内容**: フードデリバリー・宅配代行業界における生成AI活用事例を、(1)配車AI・ルート最適化、(2)需要予測に基づく動的インセンティブ設計、(3)注文予測AI・天候連動広告による需要創出、(4)カスタマーサポートのAIチャットボット化、(5)メニュー写真・商品説明文の生成AI自動作成、(6)不正注文・なりすまし検知の6事例に整理。出前館・Uber Eats・Wolt・DoorDashの具体的な取り組みとコピペ用プロンプト2種を記載。Part15のドライバー個人向けページとの住み分けを冒頭で明記
- **出典**: [アプリの達人「AIルート最適化・ヒートマップ改善」](https://app-tatsujin.com/demae-kanko-2026-app-update-overview/)
- **出典**: [アプリの達人「2026年Uber Eats配達パートナー収入最大化戦略」](https://app-tatsujin.com/uber-eats-delivery-partner-income-strategies-2026/)
- **出典**: [DoorDash公式「DoorDash Unveils Dot」](https://about.doordash.com/en-us/news/doordash-unveils-dot)
- **出典**: [Restaurant Dive「Why DoorDash built its own delivery robot」](https://www.restaurantdive.com/news/doordash-dot-smart-scales-autonomous-delivery-platform/761494/)
- **出典**: [Wolt Newsroom「Four years of transparency」](https://press.wolt.com/en-WW/255073-four-years-of-transparency-wolt-continues-to-shed-light-on-algorithms-that-shape-local-commerce/)
- **出典**: [Wolt Newsroom「Algorithmic Transparency: Courier Partners」](https://press.wolt.com/en-WW/237304-algorithmic-transparency-courier-partners/)
- **出典**: [B4C「出前館の報酬とインセンティブ」](https://b4c.jp/demaecan-incentive/)
- **出典**: [Moloco プレスリリース「出前館とMoloco、高度なパーソナライズ広告の実現に向けた協業を発表」](https://prtimes.jp/main/html/rd/p/000000022.000076497.html)
- **出典**: [日本ネット経済新聞「出前館、生成AI活用のリテールメディア広告ソリューション『Moloco Commerce Media』」](https://netkeizai.com/articles/detail/19417)
- **出典**: [Insidr.ai「Uber Eats Introduces AI Chatbot Assistance」](https://www.insidr.ai/uber-eats-introduces-ai-chatbot-assistance/)
- **出典**: [Restaurant Business Online「Uber Eats is adding an AI chatbot to help people find restaurants」](https://www.restaurantbusinessonline.com/technology/uber-eats-adding-ai-chatbot-help-people-find-restaurants)
- **出典**: [DoorDash公式プレスリリース「DoorDash Unveils Suite of AI-Powered Tools」](https://about.doordash.com/en-us/news/doordash-unveils-ai-powered-tools-to-enhance-online-menus-and-streamline-merchant-operations)
- **出典**: [Food On Demand「DoorDash Offers AI Tools To Operators For Image and Menu Optimization」](https://foodondemand.com/04092025/doordash-offers-ai-tools-to-operators-for-image-and-menu-optimization/)
- **出典**: [Perishable News「Uber Eats is Adding AI to Menus, Food Photos, and Reviews」](https://perishablenews.com/retailfoodservice/uber-eats-is-adding-ai-to-menus-food-photos-and-reviews/)
- **出典**: [Uber公式ブログ「Boost orders with better menu descriptions」](https://www.uber.com/en-GB/blog/menu-descriptions/)
- **出典**: [NewsPicks「【出前館】効率化だけじゃない。事業が“伸びる”生成AI『Gemini』活用術」](https://newspicks.com/news/10823695/body/)
- **出典**: [AI経営総合研究所「出前館が生成AI導入を進める短期的なROIを超えた意義」](https://ai-keiei.shift-ai.co.jp/interview-f6-demae_can/)
- **出典**: [Uber Engineering Blog「Fraud Detection: Using Relational Graph Learning to Detect Collusion」](https://eng.uber.com/fraud-detection/)
- **出典**: [Uber Blog「Risk Entity Watch」](https://www.uber.com/blog/risk-entity-watch/)
- **出典**: [ITmedia NEWS「出前館、配達員アカウントの不正貸し出しに『断固として許容しない』」](https://www.itmedia.co.jp/news/article/2505/15/1250515170/)
- **出典**: [出前館 note「AIを正しく、安全に使うために。『AI倫理基本方針』で示す、人とテクノロジーの共創の形」](https://note.com/demae_can/n/n01a525837fe4)
- **出典**: [出前館 AI倫理基本方針](https://corporate.demae-can.co.jp/ir_information/policy/ai-ethics.html)
- **出典**: [阪急阪神マーケティングソリューションズ「食品広告の法規と注意点を解説!生成AI時代に誇大表示を避けるため知るべきこと」](https://hhms.co.jp/knowledge/food-advertising-laws/)
