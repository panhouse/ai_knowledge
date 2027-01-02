---
title: IT・情報通信における生成AI活用事例
part: 14
chapter: "第6章 IT・情報通信"
tags: [IT, 通信, 生成AI活用事例, 社内ヘルプデスク, コーディング支援, カスタマーサポート, ネットワーク保守, AIエージェント]
created: 2026-07-06
updated: 2027-01-02
---

# IT・情報通信における生成AI活用事例

## これは何か

IT企業・通信会社(キャリア)は、自社が生成AIベンダーやSIerでもあるため、
「自社の業務にどう組み込んだか」がそのまま他業種への提案力にもつながる、
いわば生成AI活用の先行実験場になっている業種である。
本ページは、Cursor・GitHub Copilotといった**開発ツール自体の機能解説**
(それは[Part8 特化型AIツール](../part08-specialized-ai-tools/_index.md)や
[Part9 API・開発連携](../part09-api-development/_index.md)の役割)ではなく、
IT・通信業界の企業が「社内ヘルプデスク」「ソフトウェア開発プロセス」
「カスタマーサポート」「ナレッジ管理」「ネットワーク保守」という
自社業務にどう生成AIを組み込み、何が変わったかを実名事例で整理する事例カタログである。
2025年後半以降は、社内導入で磨いた技術をNTTドコモビジネスやNTTデータのように
他業種向けソリューションとして外販する動きも目立ってきている。

## 業務領域別の活用マップ

| 業務領域 | 課題 | AI・生成AIの役割 | 代表事例(本ページ内) |
|---|---|---|---|
| 社内ヘルプデスク・IT問い合わせ対応 | 情報システム部門への問い合わせが集中し一次対応に時間がかかる | 社内ポータル・FAQ・マニュアルを学習したAIが一次回答・チケット起票前に解決 | Microsoft「Employee Self-Service Agent」、NTTデータ「社内生成AIサービス」、AT&T「Ask AT&T」、IBM「AskHR」 |
| ソフトウェア開発プロセスへの組み込み | コーディング・リファクタリング・障害対応に時間がかかり、属人化している | コーディング支援AIを全社的なガイドライン・体制のもとで開発工程に組み込む。SIer(システムインテグレーター)では開発工程そのものをAI向けに作り替える動きも | 富士通「GitHub Copilot」全社展開、Duolingo・Shopifyのエンジニア組織展開、Verizonの技術部門3.3万人への「Claude Code」配布、NTTデータ「AIネイティブ開発」による人月型契約の見直し、AT&T「Ask AT&T」(コーディング支援起点) |
| カスタマーサポート・コールセンター | 応対品質の個人差、後処理(要約・記録)の負荷、人手不足、カスタマーハラスメント | 応答案の自動生成、通話要約、音声対応AI・振り分けAIによる一次対応の自動化 | 富士通Salesforceサポートデスク「Agentforce」、NEC「NEC Communication Agent」、KDDI・ソフトバンク・NTTドコモビジネスの通信キャリア/SIer各社、Cisco「Circuit」による技術サポートケースの自動解決 |
| ドキュメント生成・ナレッジ管理 | 社内Wiki・マニュアルが散在し検索性が低く、更新が追いつかない | 応対履歴・過去のFAQからナレッジを自動生成・要約し、ナレッジベースを継続的に更新 | NEC「FAQ自動生成」、NTTデータの運用管理ツールへの生成AI組み込み、Vodafone「Microsoft 365 Copilot」による文書作成・要約の全社展開 |
| 通信ネットワークの異常検知・保守 | 基地局・コア設備の障害原因特定がベテラン保守員の経験に依存し初動が遅い | 大量のトラフィック・警報データをAIエージェントが横断分析し、被疑箇所と対処案を提示 | NTTドコモのネットワーク保守AIエージェントシステム、Verizonのネットワーク自動化、NTTデータ×NVIDIAの自律型ネットワークエージェント基盤、Deutsche Telekom・Bharti Airtelなど海外キャリアの自律型ネットワーク運用 |

**読み方のコツ**: 「社内ヘルプデスク」と「カスタマーサポート」は一見似ているが、
前者は**従業員向け**(IT部門の負荷削減が目的)、後者は**顧客向け**
(応対品質と顧客満足度が目的)という違いがある。KPIの取り方(チケット削減率 vs
応対時間・顧客満足度)も異なるため、社内で企画する際はどちらの文脈かを
最初に切り分けるとよい。

## 代表事例の詳細

### 1. 社内ヘルプデスク: Microsoft「Employee Self-Service Agent」

- **企業**: Microsoft(自社の従業員向けIT・人事サポート)
- **課題**: 従業員からのIT・人事(HR)・キャンパスサービスなどの問い合わせ窓口が
  分散しており、既存の検索・チャットボットでは正確な回答を得られず、
  人手によるサポート窓口へのエスカレーション(チケット起票・電話)が多く発生していた
- **導入したAI・仕組み**: Microsoft 365 Copilot上に構築した「Employee Self-Service
  Agent」を、従業員・委託先を含む全社員向けの問い合わせの「フロントドア」として
  一本化。IT・HR・キャンパスサービスなど分野を問わず、地域・役割に応じた回答を提示する
- **導入規模・効果**: 103の国と地域、30万人超の従業員・委託先に展開。
  従来の仕組みに比べて正確な回答を得られる確率が25%向上し、
  サポートチケットを起票する確率が49%低下した
- **自社への応用ヒント**: 「IT部門」「人事部門」がそれぞれ別のチャットボットを
  持つと利用者が迷い、結局電話・チケットに戻ってしまう。
  問い合わせ窓口を一本化し、裏側で複数部門のナレッジを束ねる設計が
  チケット削減の鍵になっている

### 2. 社内ヘルプデスク: NTTデータの「社内生成AIサービス」

- **企業**: 株式会社NTTデータ(グループ全社員向け)
- **課題**: 社内ポータル・ナレッジ集・FAQなどの情報が各システムに散在し、
  従業員が「わからないこと」を調べるのに時間がかかっていた
- **導入したAI・仕組み**: 社内の各種ポータル・ナレッジ・FAQを基に回答を生成する
  社内向けチャット型AIサービスを自社開発し、全社員向けに提供。
  日常的な業務アシスタントとして定着し、日々の利用が続いている。
  社内ユーザーを「0番目の顧客」と位置づけて生成AI活用を検証する
  「ClientZero活動」の一環として、営業・バックオフィス・コンサルなど
  幅広い社内業務でも検証と展開が続いている
- **合わせて進める人材育成**: NTTデータグループは実践的な生成AI人材育成を
  2027年度までにグローバル全社員(約20万人)へ拡大する計画を掲げ、
  2025年10月時点で7万人が育成プログラムを受講済み
- **自社への応用ヒント**: 「ツールを配って終わり」ではなく、
  全社員が生成AIを使いこなせるようにする教育投資をセットで進めている点が特徴。
  ヘルプデスクAIの利用率は、従業員のAIリテラシーが低いと伸びない

### 3. ソフトウェア開発プロセスへの組み込み: 富士通のGitHub Copilot全社展開

- **企業**: 富士通株式会社
- **課題**: 受託開発・SI(システムインテグレーション)事業において、
  コーディングやリファクタリング(既存コードの整理・改善)、障害対応(原因分析から
  修正まで)に時間がかかり、開発者ごとの生産性の差も大きかった
- **導入したAI・仕組み**: コーディング支援AI「GitHub Copilot」を2024年7月から
  SI事業に展開。社内に閉じた開発では以前から利用していたが、セキュリティ・品質・
  知的財産リスクのチェック体制とガイドラインを整備したうえで、
  受託開発や顧客向けサービスの開発にも活用範囲を広げた
- **導入規模・効果**: 富士通グループのデリバリー組織を中心に2,400名の開発者が利用し、
  90%以上が効果を実感。作業時間は20%以上短縮された。
  リファクタリングではAIが提案したJavaコードを採用することで作業量を約75%削減し、
  保守性・可読性も向上。2025年度末(2026年3月期末)には利用者を1万人に拡大し、
  累計で37万5,000時間の作業時間削減を見込む計画
- **自社への応用ヒント**: 「ツールを配布する」だけでなく、
  「顧客向け開発にどこまで使ってよいか」というガイドライン・チェック体制を
  先に整備してから展開範囲を広げている順序が実務的。
  SI・受託開発でコーディング支援AIを使う場合、成果物の知財・品質責任の
  扱いを先に社内で合意しておく必要がある

### 4. ソフトウェア開発プロセスへの組み込み: Duolingo・Shopifyのエンジニア組織全体への展開(海外事例)

- **企業**: Duolingo(語学学習アプリ)、Shopify(ECプラットフォーム)
- **課題**: 定型的なボイラープレートコード(繰り返し発生する型どおりのコード)の記述や、
  大規模リポジトリでの開発環境構築、コードレビューに時間がかかっていた
- **導入したAI・仕組み**: 両社とも「GitHub Copilot」をエンジニア組織全体の
  標準ツールとして導入。Duolingoは全300名の開発者に展開し、
  Codespaces(クラウド開発環境)と組み合わせて開発環境構築の負荷も削減。
  Shopifyは2022年から技術検証を始め、2023年半ばには約4,000名のエンジニアの
  半数(約2,000名)まで利用を拡大し、エンジニアリング文化の一部として定着させた
- **効果**: Duolingoは開発速度が25%向上、コードレビューが67%高速化。
  Shopifyでは単体テストの作成や初期のコンポーネント構築といった定型作業が
  自動化され、エンジニアがより上位の設計・問題解決に時間を使えるようになった
- **自社への応用ヒント**: 全社一律導入ではなく、Shopifyのように
  「技術検証→有志チーム→組織全体」と段階的に対象を広げるアプローチは、
  ライセンスコストと社内の抵抗感を抑えながら定着させるうえで参考になる

### 5. ソフトウェア開発プロセスへの組み込み: Verizonが技術部門3.3万人に「Claude Code」を配布(海外事例)

- **企業**: Verizon(米国大手通信キャリア)
- **課題**: ネットワークの運用・自動化には大量のスクリプト作成・コード修正が
  発生するが、これを専任エンジニアだけに任せていては対応範囲が限られ、
  ネットワーク自律化(オートノミー)に必要な開発スピードが出せなかった
- **導入したAI・仕組み**: Anthropicのエージェント型コーディングツール
  「Claude Code」を、技術部門の従業員約3.3万人に配布し、
  非専任エンジニアも含めて事実上全員をソフトウェア開発者として扱う体制にした。
  合わせて、ネットワークのトラフィック管理・パフォーマンス最適化を担う
  エージェントにもClaudeなどの大規模言語モデルを組み込んでいる
  (後述「12. Verizonのネットワーク運用自動化」と連動)
- **自社への応用ヒント**: コーディング支援AIの配布対象を「エンジニアだけ」に
  限定しない発想が特徴的。ネットワーク自動化のようにコードを書く人を
  増やしたい業務がある場合、非エンジニアへの配布とセットで検討する価値がある

### 6. ソフトウェア開発プロセスへの組み込み: NTTデータの「AIネイティブ開発」と人月型契約の見直し

- **企業**: 株式会社NTTデータグループ(国内外のシステム開発技術者 約10万人が対象)
- **課題**: SI(システムインテグレーション)事業の主流である「人月」(投入した
  技術者数×稼働月数)で工数・費用を積算する契約モデルは、IT人材不足が続くなかで
  開発力の頭打ちにつながりやすく、生成AIでコーディング自体を速くしても、
  レビューや仕様調整など人手に依存する工程がボトルネックとして残っていた
- **導入したAI・仕組み**: 人の作業手順に生成AIを合わせるのではなく、
  開発工程そのものを生成AIが扱いやすい形に単純化・標準化する
  「AIネイティブ開発」という手法を採用。要件定義からコーディング、
  テストまでの工程をAIエージェントが横断的に担う体制を国内外の
  開発技術者(約10万人)に展開し、2026年度中にはIT関連の開発工程の
  大部分を生成AIが担う技術の導入を目指す。従来の人月型契約を見直し、
  成果物・成果に応じた契約形態への移行も合わせて検討している
- **効果**: 実証(PoC)では開発工数を最大70%削減した事例があり、
  全社導入により開発効率を約5割向上、2027年度には開発工程全体で
  70%の生産性向上を目標に掲げている
- **自社への応用ヒント**: 「コーディング支援AIを配布する」段階から一歩進めて
  「開発工程・契約形態そのものをAI前提に作り直す」段階に入っている点が特徴。
  SI・受託開発で生成AIの効果を頭打ちにしないためには、AIが速くなった分だけ
  上流(要件定義・レビュー)や契約・料金体系の見直しも同時に検討する必要がある

### 7. カスタマーサポート: 富士通Salesforceサポートデスクの「Agentforce」導入

- **企業**: 富士通株式会社(グローバルビジネスアプリケーション事業本部)
- **課題**: Salesforce製品に関する問い合わせ・トラブル対応を行う自社サポートデスクで、
  オペレーターの対応品質にばらつきがあり、後処理(会話記録の整理)にも時間がかかっていた
- **導入したAI・仕組み**: 2024年にSalesforceの生成AI「Einstein for Service」の
  「サービス返信(応答案の自動生成)」「会話サマリー(要約の自動生成)」を導入し、
  2025年1月にはAIエージェント「Agentforce for Service」を採用。
  問い合わせ内容に応じてAIエージェントが自律的に一次対応し、
  難易度の高い問い合わせだけをオペレーターに引き継ぐ体制とした
- **効果**: サービス返信の活用でオペレーターの平均処理時間(AHT)が89%削減、
  会話サマリーの活用で平均後処理時間(ACW)が86%削減。Agentforce活用時の
  平均応対時間は従来のチャットボット対応より71.5%、人による対応より67%短縮された。
  従来のEinstein Botでは8回のやり取りが必要だった問い合わせが、
  Agentforceでは1回で解決するケースも確認され、2025年7月には
  富士通お客様総合センターの電話回線を廃止し、その受け皿の一つとして
  Agentforceが稼働している。コンタクトセンターの月間問い合わせ数の約15%を
  AIエージェントで対応する体制を目指している
- **自社への応用ヒント**: 「応答案の自動生成」と「後処理の要約自動化」は
  オペレーターの業務を置き換えるのではなく負荷を減らす設計になっており、
  導入の合意形成がしやすい。電話回線の廃止のように「人による窓口を段階的に
  縮小する」判断は、AIエージェントの対応精度が積み上がった後の最終段階として
  位置づけるのが現実的である

### 8. カスタマーサポート: 通信キャリア各社のコールセンター・カスタマーサポートAI

- **企業**: KDDI、ソフトバンク(NTTドコモも同様の取り組みを展開)
- **課題**: 契約・料金プランに関する問い合わせが多岐にわたり、
  既存のチャットボットでは長文や情報不足の入力に対応できず(KDDIでは
  問い合わせ全体の3割が該当)、コールセンターの人手不足やオペレーターへの
  カスタマーハラスメント(顧客からの過度な迷惑行為)も深刻な課題になっていた
- **導入したAI・仕組み**:
  - KDDIは2024年3月からLINE公式アカウント「auサポート」のチャットボットに
    生成AIを導入し、長文・曖昧な問い合わせへの対応精度を向上。2025年3月には
    音声対応の生成AI「auサポート AIアドバイザー ナギサ」を導入し、
    2025年11月には人間のオペレーターの応対内容を学習し自律的に
    ファクトチェックまで行うAIエージェントをau窓口に導入して応対時間を
    7割削減。この積み重ねを経て2026年3月10日からは自社開発の
    自律型AIエージェントによる対応を開始。
    チャット(テキスト)とデジタルヒューマン「ナギサ」(音声)で
    AIワークフロー・RAG基盤を共通化しており、まずau PAY・au PAYカード・
    Pontaポイントの問い合わせに対応し、2026年度内にauサービス全般への
    展開を目指している。さらにオペレーターが記録する「お客様の声」を
    生成AIが分析し、カテゴリー別の傾向・考察をまとめたレポートを
    自動生成する仕組みも構築している
  - ソフトバンクは2025年8月から、子会社Gen-AXが開発した自律思考型AI
    「X-Ghost」を"ワイモバイル"のカスタマーサポートに導入し、
    暗証番号照会などの一部照会業務を音声で自動化(Microsoft Azure AI Foundry基盤)。
    さらに2026年2月2日には、東京大学大学院との共同研究を基に、
    通話中の顧客の怒鳴り声・強い口調をリアルタイムで穏やかなトーンに変換して
    オペレーターに届けるカスタマーハラスメント対策ソリューション「SoftVoice」の
    提供を開始した。発言内容は変えずに抑揚だけを調整する仕組みで、
    実証実験ではオペレーターの恐怖心を30%軽減。2026年10月に予定される
    職場のカスタマーハラスメント防止措置の義務化を見据えた投資でもある
- **自社への応用ヒント**: 通信キャリアは「テキストのチャットボット」から
  「音声で直接対応するAI」、さらに「オペレーターの心理的負担そのものを
  和らげるAI」へと活用範囲を広げている。自社のサポート窓口の課題が
  応対効率なのか、オペレーターの離職・メンタルヘルスなのかによって、
  優先すべきAI活用の種類が変わってくる

### 9. カスタマーサポート: NTTドコモビジネスの生成AIコールセンター向けエージェント(金融機関への外販事例)

- **企業**: NTTドコモビジネス(NTTグループのICT・SIer部門)、提供先は三菱UFJ銀行
- **課題**: コールセンターへの入電時、問い合わせ内容に応じた適切なオペレーターへの
  振り分けが難しく、用件特定に時間がかかる問い合わせがあると対応品質のばらつきや
  一部オペレーターへの業務集中が生じていた
- **導入したAI・仕組み**: 入電時の発話内容を生成AIがリアルタイムで解析し、
  用件に応じて最適なオペレーターへ接続する振り分けエージェントを開発。
  2024年3月〜7月に三菱UFJ銀行と実施したPoC(概念実証)で金融機関特有の
  用語・データを学習させて振り分け精度を継続的に改善する技術(特許出願中)を確立し、
  2025年12月に金融機関向けコールセンターソリューションとして提供を開始した
- **効果**: 問い合わせ時の顧客の負担軽減、一部オペレーターへの業務集中の防止、
  コールセンター全体の業務効率向上につなげている
- **自社への応用ヒント**: 通信キャリアグループのICT・SIer部門が、
  自社グループで培ったAIエージェント技術を他業種(金融機関)向けの
  コールセンターソリューションとして製品化・外販している点が特徴。
  自社導入で終わらせず外販まで見据える場合、業界特有の用語・データを
  学習させて精度を上げるPoCの期間をあらかじめ確保しておくとよい

### 10. ドキュメント生成・ナレッジ管理: NECのコンタクトセンター向け生成AI

- **企業**: 日本電気株式会社(NEC)、日本マイクロソフトと技術検証を実施
- **課題**: コンタクトセンターのFAQ作成は、応対マニュアルや過去の応対履歴から
  人手でまとめる必要があり工数がかかるうえ、オペレーターの回答作成にも時間がかかっていた
- **導入したAI・仕組み**: 応対マニュアルや過去の応対履歴を生成AIに学習させ、
  FAQを自動生成する仕組みと、顧客との会話内容から回答案を自動生成して
  オペレーターの回答作成を支援する仕組みを構築。これらの機能は
  2025年5月に提供開始した「NEC Communication Agent」としてパッケージ化されている
- **効果**: FAQ作成工数を75%削減し、オペレーターの回答時間を35%削減する見込み。
  合わせてコールセンターの通話内容をリアルタイムで文字起こしする仕組みも展開し、
  監督者による応対品質チェックの効率化にもつなげている
- **自社への応用ヒント**: 「ナレッジ管理AI」と「応対支援AI」は
  同じ応対履歴データを使い回せるため、コンタクトセンターの改善プロジェクトでは
  FAQ生成と応対支援を別々の取り組みにせず、同じデータ基盤の上で
  セットで企画すると投資効率が良い

### 11. 通信ネットワークの異常検知・保守: NTTドコモのネットワーク保守AIエージェントシステム

- **企業**: 株式会社NTTドコモ
- **課題**: 基地局からコアネットワークまで100万台を超えるネットワーク装置から
  発生する障害の原因特定は、複雑な事象になるほどベテラン保守担当者の
  経験・判断に依存し、対応の初動が遅れがちだった
- **導入したAI・仕組み**: AIエージェントの安全なガバナンスと大規模展開を可能にする
  「Amazon Bedrock AgentCore」とAIに最適化された高性能データベースサービスを基盤に、
  複数のAIエージェントを組み合わせてネットワーク装置から収集される
  トラフィック情報・警報情報などのデータを横断的かつリアルタイムに分析。
  ネットワークに起きている異常を検知し、被疑箇所を特定し、
  対処案を保守担当者に提示するシステムを構築し、2026年2月4日から商用利用を開始した。
  同じくAmazon Bedrock AgentCoreを活用し、2026年3月にはAWS上での5Gコアネットワークの
  商用運用も開始しており、ネットワーク構築の展開時間を80%短縮するなど、
  AIエージェント基盤の活用範囲を保守だけでなく構築・運用にも広げている
- **効果**: 障害からの復旧時間を50%以上短縮(2026年6月8日のメディア向け説明会でのドコモの説明、
  第三者取材。短縮前の時間など、比較の基準は記事に記載がない)。専門部署への引き継ぎが必要だった
  複雑な障害にも対応できるようになったという。同じ説明会で示された「初動対応時間の60%短縮」は、
  トラフィック分析や過去の対応記録の検索など、**人が複数のAIと対話して使う前段階の仕組みの成果**で、
  このAIエージェントの効果ではない
- **自社への応用ヒント**: 「異常を検知する」だけでなく「被疑箇所の特定」と
  「対処案の提示」まで一気通貫でAIエージェントに担わせている点が特徴。
  過去の障害対応記録・警報データが構造化されて蓄積されている領域ほど、
  同様の複数エージェント構成による診断支援を導入しやすい

### 12. 通信ネットワークの異常検知・保守: Verizonのネットワーク運用自動化(海外事例)

- **企業**: Verizon(米国大手通信キャリア)
- **課題**: 大規模なネットワークインフラの性能監視・異常検知・トラフィック最適化を
  人手だけで継続的に行うのは限界があり、より高度な自律運用(ネットワークオートノミー)への
  移行が求められていた
- **導入したAI・仕組み**: ネットワークセンサー・性能ログ・過去の履歴データを
  機械学習で分析してパターン・異常を検知するクローズドループ(検知から対処までを
  自動で回す)自動化基盤を構築し、Anthropic Claudeなどの大規模言語モデルを
  トラフィック管理・パフォーマンス最適化のエージェントとして組み込んでいる。
  従来の自動化は人があらかじめ書いた決定木・固定ロジックに沿う範囲が中心だったが、
  想定外の事象でも自ら原因を推論できるAIエージェントへの置き換えを進めている
  (前述「5. Verizonが技術部門3.3万人にClaude Codeを配布」と同じ技術基盤上の取り組み)
- **効果**: 2025年時点でクローズドループ自動化基盤が7,000万件超の
  ネットワーク設定変更を自律的に実行。人手の介入をほぼ必要としない
  「レベル4のネットワーク自律性」を、まずコアネットワークの重要区間から
  実現することを目標に据えている。ただし意思決定の最終責任者は人であり、
  AIエージェントに与える権限の範囲(ガードレール)や学習内容は
  人が設計・監督する体制を維持している
- **自社への応用ヒント**: 「異常検知」と「実際の設定変更(対処)の自動実行」を
  クローズドループでつなぐことが自律運用の本質であり、
  検知だけを自動化しても対処が人手のままではボトルネックが残る点に注意が必要。
  自律化を進めるほど「人はどこに関与し続けるか」を明確にしておく必要がある

### 13. 通信ネットワークの異常検知・保守: NTTデータ×NVIDIAの自律型ネットワークエージェント基盤(海外連携含む)

- **企業**: 株式会社NTTデータ(NVIDIA・ソフトバンクなど通信業界のパートナーと協業)
- **課題**: 通信事業者のネットワーク運用は、異常の検知はできても、
  原因の深掘り(トリアージ)や具体的な是正案の作成が個別対応にとどまりやすく、
  タスクベースの自動化から真の自律運用への移行が進みにくかった
- **導入したAI・仕組み**: NVIDIAのオープンモデル「Nemotron」と、
  長時間稼働するAIエージェントを統括する「NemoClaw」を組み合わせ、
  ネットワークの性能劣化を継続的に監視する「異常検知エージェント」を構築。
  異常を検知すると、より詳細なテレメトリ分析と是正案の提示を行う
  「リサーチエージェント」にエスカレーションする2段構成とし、
  エージェントの権限範囲を統制し監査可能にするセキュアな実行環境と
  組み合わせている。2026年のDTW Ignite(通信業界カンファレンス)では
  ソフトバンクなど他の通信事業者とも共同でこの技術スタックを実演した
- **効果**: 商用の効果数値は非公開だが、タスクベースの自動化から
  自律的なネットワーク運用への移行を後押しする業界共通の技術基盤として位置づけられている
- **自社への応用ヒント**: 通信キャリア自身がゼロからAIエージェント基盤を
  構築するのではなく、SIer(NTTデータ)やAIベンダー(NVIDIA)との協業で
  基盤を調達する選択肢がある。自社にAI専門人材が潤沢でない企業ほど、
  こうした協業モデルが現実的な出発点になる

### 14. 通信ネットワークの異常検知・保守: Deutsche Telekom・Bharti Airtelなど海外通信キャリアの自律型ネットワーク運用(海外事例)

- **企業**: Deutsche Telekom(ドイツ、Google Cloudと協業)、Bharti Airtel(インド)
- **課題**: 5G・6Gに向けてネットワークが複雑化するなか、性能劣化の予兆検知から
  対処(RAN=基地局を含む無線アクセスネットワークの設定変更など)までを
  人手中心で回し続けるのは限界に近づいており、通信キャリア業界全体で
  自律型ネットワーク運用(ネットワークオートノミー)への移行が課題になっている
- **導入したAI・仕組み**: Deutsche Telekomは Google Cloud と共同で、
  Gemini(Google Cloudの大規模言語モデル)を基盤にネットワークを常時監視し
  性能リスクを予測して是正措置まで自律的に実行するマルチエージェントAI
  「MINDR」と、RAN運用に特化したAIエージェント「RAN Guardian」を開発。
  Bharti AirtelはネットワークとサービスプロセスにAIエージェントを組み込み、
  障害対応を人手の判断に頼らずAIが一次対応する体制を構築した
- **効果**: NVIDIAの調査によれば2026年第1四半期時点で通信業界の48%が
  何らかの中核業務にAIエージェントを本番導入しており、これは業種横断平均
  (26%)のほぼ2倍にあたる。Bharti Airtelは平均復旧時間(MTTR)を
  30〜50%短縮し、運用コスト(OPEX)を20〜25%削減したと報告している
- **自社への応用ヒント**: 日本の通信キャリア(NTTドコモ・Verizonなど)だけでなく
  海外キャリアも同時多発的に自律型ネットワーク運用への投資を進めており、
  通信業界はAIエージェントの本番導入率で他業種を大きく上回る「先行業界」に
  なっている。自社が同業他社と比較してどの段階にいるかを把握する際は、
  国内事例だけでなく海外キャリアの動向も合わせて確認するとよい

## 導入事例カタログ

上記の業務領域別の事例に加え、`templates/case-card.md` の書式でIT・通信企業の
実名事例を収録する(2026年12月時点で国内2件・海外6件の計8件)。いずれも本ページの既存事例
(Microsoft・NTTデータ・富士通・Verizonなど)とは別の企業、または別の業務であり、
社内向け(ヘルプデスク・生産性向上・開発基盤)と対顧客向け(カスタマーサポート)の両方をカバーする。

### AT&T(米国大手通信キャリア) — 対象業務: 社内ヘルプデスク・ソフトウェア開発支援
- **導入形態**: 内製(Microsoft・Azureとの協業で開発)
- **段階**: 全社展開
- **やったこと**: 2023年6月、社内向け生成AIツール「Ask AT&T」をMicrosoftと共同で
  開発・提供開始。当初はソフトウェア開発者向けのコード作成・改善支援として始まり、
  その後はHR・福利厚生など社内規定に関する質問応答、ネットワーク分析、不正検知、
  文書要約まで全社の幅広い業務に対象を拡大した。回答の根拠を承認済み社内文書に
  限定するRAG(検索拡張生成)の仕組みを組み込んでいる
- **効果**: 2024年7月時点で全社員80,000人超が「Ask AT&T」を利用できる状態まで
  展開(第三者取材: WorkLife、2024年7月)。2026年3月にはAT&Tの最高データ・AI責任者
  アンディ・マーカス氏が、モバイル・ワールド・コングレス(MWC)の講演で、
  AI投資1ドルあたり同一年度中に5倍のフリーキャッシュフローを生み出しており、
  社内では1日あたり270億トークンを処理する規模までAI活用が拡大していると説明した
  (第三者取材: Broadband Breakfast、2026年3月)
- **学べること**: 「コーディング支援」という一つの業務から始め、成果を確認しながら
  人事・ネットワーク・不正対策へと適用範囲を広げていく段階的な展開が、
  全社共通の生成AIツールを定着させるうえで現実的な進め方になる
- **出典**: [How AT&T's HR team steers 80,000 workers in using its internal generative AI tool(WorkLife)](https://www.worklife.news/technology/ask-att-ai-tool/) / [Money pit or money maker: AT&T, Windstream talk AI ROI(Fierce Network)](https://www.fierce-network.com/cloud/money-pit-or-money-maker-att-windstream-talk-ai-roi) / [AT&T said it generated 5x return on AI investment(Broadband Breakfast)](https://broadbandbreakfast.com/at-t-said-it-generated-5x-return-on-ai-investment/) / 最終確認日: 2026-09-27

### Vodafone(英国発・欧州/アフリカ展開の通信グループ) — 対象業務: 社内生産性向上(文書作成・要約・情報検索)
- **導入形態**: 専用SaaS導入(Microsoft 365 Copilotのライセンス展開)
- **段階**: 全社展開
- **やったこと**: 2024年1月に発表したMicrosoftとの10年間の戦略的パートナーシップの
  一環として、法務部門など約300名規模の先行導入から始め、数か月で32か国・
  68,000ライセンスまで拡大。契約書レビュー、メール・議事録・会議アジェンダの作成、
  情報検索といった日常業務にCopilotを組み込んだ
- **効果**: Microsoft公式の事例紹介では、法務部門の担当者が契約書レビューの
  高速化を証言し、利用者は1週間あたり時間短縮を報告している(ベンダー公表:
  Microsoft Customer Story、2024年12月)。Digital Workplace Group(DWG)は
  Vodafoneのこの取り組みに2025年の「AI Enablement at Scale」賞を授与し、
  32か国・210,000人の従業員に展開が広がったこと、Copilot利用者の定着率(継続利用率)が
  約8割に達したことを紹介している(第三者取材: Digital Workplace Group、2026年1月開催の
  会員向けセッション)
- **学べること**: 「全社一斉配布」ではなく、文書量の多い法務部門など数百人規模で
  先行導入して効果を確認し、その後短期間で数万人規模に一気に拡大する順序が、
  大企業でライセンスの定着率を高めるうえで参考になる
- **出典**: [Time savings and an enhanced employee experience at Vodafone through its use of Microsoft 365 Copilot(Microsoft Customer Stories)](https://www.microsoft.com/en/customers/story/19346-vodafone-microsoft-365-copilot) / [Vodafone to roll out Microsoft AI software to 68,000 employees(RCR Wireless)](https://www.rcrwireless.com/20240917/featured/vodafone-roll-out-microsoft-ai-software-68000-employees) / [Vodafone's success with AI and Copilot enablement at scale(Digital Workplace Group)](https://digitalworkplacegroup.com/events/vodafones-success-with-ai-and-copilot-enablement-at-scale/) / 最終確認日: 2026-09-27

### IBM(米大手IT企業) — 対象業務: 社内ヘルプデスク(人事・福利厚生の問い合わせ対応)
- **導入形態**: 内製(自社製品watsonx Orchestrateを自社のHR業務に適用)
- **段階**: 全社展開
- **やったこと**: 社内向けHRチャットボット「AskHR」を、7,000ページ超の人事ポリシーを
  参照しながら80種類以上のHRタスクを自動化するデジタルエージェントへと発展させた。
  2025年にはIBM watsonx Orchestrateを統合し、生成AIとエージェント型自動化の
  機能を強化した
- **効果**: 2024年には年間1,150万件超の従業員とのやり取りを処理し、よくある質問への
  対応(コンテインメント率)は94%に達した。管理職の利用率は99%に達しており、
  2016年の導入開始以降、人事へのサポートチケットは75%減少、HR部門の運営コストは
  過去4年間で40%削減されたと公表している(自社公表: IBM Case Study、
  2025年公表分のデータ)
- **学べること**: 「チャットボットを配って終わり」ではなく、対応範囲(タスク数)・
  参照文書量・利用率・コスト削減率を継続的に定量管理し、数年かけて
  「アシスタント」から「エージェント」へと段階的に機能を強化していくロードマップが、
  社内ヘルプデスクAIを定着させるうえで参考になる
- **出典**: [Transforming HR support with agentic AI(IBM Case Studies)](https://www.ibm.com/case-studies/ibm-askhr) / 最終確認日: 2026-09-27

### Cisco(米大手ネットワーク機器メーカー) — 対象業務: カスタマーサポート(技術サポートケースの解決)
- **導入形態**: 内製(自社開発のAIアシスタント「Circuit」を自社の顧客サポートに適用)
- **段階**: 全社展開
- **やったこと**: 社内で開発したAIアシスタント「Circuit」を、セキュアなAI基盤
  (AIファクトリー)上で稼働させ、顧客から寄せられる技術サポートケースの一次対応・
  解決に活用。生成AI・エージェント型AIを使って見積もり対応や契約更新率の向上にも
  役立てている
- **効果**: 2026会計年度(FY2026)に、人の介在なしにAIのみで完全に解決した
  サポートケースが145,000件に達したと公表(第三者取材: CX Today、2026年8月)。
  具体的な解決率や1件あたりの時間短縮効果は同記事では公表されていない
- **学べること**: 自社が売る製品(AIアシスタント基盤)を自社の顧客サポート業務にも
  使う「ドッグフーディング(自社製品の自社利用)」によって、量産段階での実運用件数
  という説得力のある数値を対外的に示せる。技術サポート部門でAI活用を検討する際は、
  まず「人の介在なしに完全解決できたケース数」を最初のKPIとして測定基盤を用意すると
  効果を可視化しやすい
- **出典**: [Cisco Resolves 145,000 Support Cases Using Agentic AI(CX Today)](https://www.cxtoday.com/service-management-connectivity/cisco-agentic-ai-145000-support-cases/) / 最終確認日: 2026-09-27

### ソフトバンク(国内大手通信キャリア) — 対象業務: 全社員の生成AI活用(AIエージェント作成)・社内申請の事前チェック・社内問い合わせ対応
- **導入形態**: 汎用チャットAI活用+専用SaaS導入(Microsoft 365 Copilot・Copilot Studio・Power Automate)
- **段階**: 全社展開
- **やったこと**: 2025年6月に全社員へ生成AIの利用環境を用意し、「1人100個のAIエージェント作成」を全社員のミッションとするプロジェクトを開始。その後Microsoft 365 Copilotの定着を進め、業務のAIエージェント化に進んだ。営業部門から届く社内申請は、AIエージェントが複数項目を自動チェックして「問題あり/問題なし/要注意」などを理由付きで示し、最終判断は担当者が行う。社内問い合わせ対応(以前はGPTsの「FAQエージェント」)はCopilot StudioとPower Automateでエージェント化し、過去の回答を再利用して誤回答のリスクを抑え、新しい質問には社内規定を参照した回答案を生成して担当者が承認・修正する
- **効果**: 開始から約2か月半の2025年8月末までに250万を超えるAIエージェントが作られ、2025年9月のアンケート(回答者9,207名)では約9割が「生成AIへの理解が深まった」と回答(2025年12月4日、自社公表)。申請の事前チェックは本番運用中で、シンプルな案件の確認工数を約40%削減、対象業務全体で確認時間を月平均約70時間削減(2026年10月8日、自社公表)
- **学べること**: まず全社員に「数を作らせる」ことで生成AIを日常の行動にし、そのあと効果を測れる業務(申請チェック・問い合わせ)のエージェント化へ絞り込む2段階の進め方。問い合わせ対応では「毎回生成させず、過去の回答を再利用する」設計が誤回答対策になる
- **出典**: [ソフトバンクニュース(2025年12月4日)](https://www.softbank.jp/sbnews/entry/20251204_01) / [ソフトバンク: Copilot 定着のその先へ──ソフトバンクのAIエージェント実践事例](https://www.softbank.jp/business/content/blog/202610/copilot-ai-agent-use-cases) / 最終確認日: 2026-12-11

### SCSK(住友商事系の大手SIer) — 対象業務: システム開発・保守(AI駆動開発)
- **導入形態**: 内製(自社開発のAI駆動型開発基盤「DevCond.AI」)
- **段階**: 部門展開(社内の開発現場と顧客案件への適用を開始し、PoCを並行)
- **やったこと**: 2024年10月に始めた生成AI活用のPoCの知見をもとに、システム開発・保守のライフサイクルにおける生成AI活用を支える共通基盤「DevCond.AI」を構築。設計書やテストケースの作成、レビュー、既存システムの仕様把握などに生成AIを使い、成果物や実行履歴を蓄積して再利用・品質確認できるようにした。2026年4月から社内の開発現場と顧客案件で利用を開始
- **効果**: 2026年5月29日時点で社内を含む5案件に適用し、20案件でPoCを実施中(自社公表)。生産性・品質の改善値は**数値公表なし**
- **学べること**: 個人のツール利用にとどめず、成果物の蓄積・再利用・品質確認まで含めた「開発の共通基盤」として生成AIを組み込むと、案件をまたいで展開しやすい
- **出典**: [PR TIMES: AI駆動型開発基盤「DevCond.AI」の導入開始(SCSK)](https://prtimes.jp/main/html/rd/p/000000066.000152961.html) / 最終確認日: 2026-12-11

### Telstra(豪州最大の通信キャリア・海外事例) — 対象業務: 顧客サポート(セルフサービス・コンタクトセンター)・社内生産性向上
- **導入形態**: 内製(顧客向け「Telstra Assistant」・社内向け「AskTelstra」)+汎用チャットAI活用(Microsoft Copilot)
- **段階**: 全社展開
- **やったこと**: Webサイトと「My Telstra」アプリの「Telstra Assistant」が生成AIで顧客の質問に即答する。現場スタッフ向けには社内AIアシスタント「AskTelstra」で回答をすばやく探せるようにし、あわせてMicrosoft Copilotのライセンスを社員に配布している
- **効果**: Telstra Assistantで、人へ引き継がずに解決できる問い合わせ数がほぼ3倍に。AskTelstraは8,000人超の現場スタッフが利用し、顧客との通話の平均時間を1分以上短縮。Copilotのライセンス保有者は1万8,000人超で、その80%超が毎週利用(2026年4月20日、自社公表〔同社Data & AI Executiveの署名記事〕)
- **学べること**: 顧客向けの即答AIとオペレーター向けの回答検索AIを両輪で入れると、「人へ回さずに解決」と「人が対応した場合の時間短縮」の両方を測れる
- **出典**: [Telstra Exchange: How Telstra is reinventing itself with AI](https://www.telstra.com.au/exchange/telstra-s-ai-transformation--strategy--partnerships-and-real-wor) / 最終確認日: 2026-12-11

### Orange(仏大手通信グループ・海外事例) — 対象業務: 全社員の生成AI活用(文書作成・社内エージェント)
- **導入形態**: 内製(社内生成AIプラットフォーム「Live Intelligence」)
- **段階**: 全社展開
- **やったこと**: 2023年9月に社内生成AIプラットフォーム「Live Intelligence」をグループ社員に公開。業務部門と共同で200以上の公式エージェント(業務別のAIアシスタント)を作っている
- **効果**: 公開以来の利用者10万人、直近12か月のクエリ2,590万件、公式エージェントの利用記録45.5万件。2025年12月の社内調査では1人あたり週3時間の時間削減、文書の作成・体裁調整の時間が30%減(自社公表〔Orangeの採用サイト、掲載日の記載なし〕。調査の方法とサンプル数は非公表)
- **学べること**: 全社員に一斉に開放したうえで、業務部門と公式エージェントを「共同で作る」と、10万人規模の定着と効果測定まで進められる
- **出典**: [Orange Jobs: Live Intelligence: how Orange puts AI in everyone's hands](https://orange.jobs/gb/en/ai-careers-orange-what-to-know/live-intelligence) / 最終確認日: 2026-12-11

### 事例から見える傾向

今回追加した事例を見ると、IT・通信企業の社内活用は**「全社員に汎用の生成AI環境を一斉に配る → 業務別のエージェントへ絞り込む」**という2段階で進む例が目立つ(ソフトバンク・Orange)。
効果数値も、前段では「利用者数・作成エージェント数・週次利用率」、後段では「確認工数40%削減」「通話時間1分短縮」のような業務単位の指標へと変わっていく。
開発領域ではSCSKのように、個人のコーディング支援を超えて成果物の蓄積・品質確認まで含む「開発基盤」として組み込む動きが国内SIerにも出てきたが、生産性の改善値はまだ公表されていない段階である。

## 注意点・よくある誤解

- **開発ツールの導入=生産性向上、ではない**: 富士通・Duolingo・Shopifyの事例が
  示すように、コーディング支援AIの効果を引き出すには「対象工程の絞り込み
  (リファクタリング・障害対応など)」「ガイドライン整備」「段階的な展開」といった
  導入設計が伴っている。ツールを配って終わりでは効果が測定できない
- **配布対象を技術者だけに限定しない発想もある**: Verizonのように、
  技術部門全体(非エンジニアを含む)にagentic coding toolを配布し、
  ネットワーク自動化のすそ野を広げる事例もある。「コーディング支援AI=
  エンジニア専用ツール」という前提を外して検討する価値がある
- **社内向け(ヘルプデスク)と対顧客向け(サポート)を混同しない**: 前者は
  従業員体験・チケット削減、後者は顧客満足度・応対時間が主なKPIであり、
  評価指標も投資判断の重みも異なる。企画段階でどちらを狙うかを明確にする
- **「検知」と「対処」を分けて設計する**: ネットワーク保守やコンタクトセンターの
  事例のいずれも、AIが「気づく」だけでなく「原因の当たりをつける・対処案を出す」
  段階まで踏み込んで初めて対応時間の大幅な短縮に結びついている。
  異常検知だけを導入して終わりにすると効果が限定的になりやすい
- **知財・品質・セキュリティの体制整備が前提**: 受託開発・顧客向けサービスに
  コーディング支援AIを使う場合、生成されたコードの著作権・ライセンス・
  セキュリティ上のリスクを事前にチェックする体制がないと、
  顧客への提供物に予期しないリスクを持ち込む可能性がある
- **通信キャリアの音声AI導入は段階的**: 「テキストチャットボット→音声対応AI→
  自律型コールセンター」という段階を踏んでいる事例が多く、
  いきなり全面的な音声自動化を目指すのではなく、対応可能な問い合わせ範囲を
  絞って実績を積みながら拡大するのが現実的である
- **自社導入で終わらせず外販も視野に入れる動きが増えている**: NTTドコモビジネスの
  金融機関向けコールセンターソリューションやNTTデータ×NVIDIAのネットワーク
  エージェント基盤のように、自社導入で得た知見をそのまま他社向け製品・
  サービスとして外販する事例が目立っている。自社事例を検討する段階から
  「将来的に外販するかどうか」を意識しておくと、データ・ノウハウの
  整理の仕方が変わってくる
- **AIが速くなった分、契約・料金モデルの見直しも視野に入れる**: NTTデータの
  「AIネイティブ開発」が示すように、生成AIでコーディング速度が上がっても、
  積算根拠が「人が投入した工数(人月)」のままでは受注側・発注側どちらも
  効果を正しく評価できない。SI・受託開発でコーディング支援AIの効果を測る際は、
  工数の削減率だけでなく契約・料金体系側の見直しもセットで検討する
- **通信業界はAIエージェントの本番導入で他業種を先行している**: 2026年第1四半期
  時点で通信業界の48%が中核業務にAIエージェントを本番導入しており、
  業種横断平均(26%)のほぼ2倍という調査結果がある。自社の導入状況を評価する際は、
  「通信・IT業界の中でどの位置にいるか」で判断すると、業種横断平均よりも
  遅れて見えることがある点に注意する
- **海外IT企業の事例は「自社製品の自社利用」が多い点に注意する**: AT&T・IBM・Ciscoの
  ように、ITベンダー自身が自社のAI基盤・製品を自社の社内業務やサポート業務に
  適用している事例は、自社製品の宣伝を兼ねて公表されることが多い。数値の性質
  (実運用件数なのか、削減率なのか、投資対効果なのか)を見極めたうえで、
  自社に近い規模・業種の事例として参照するとよい

## 最初の一歩

自社(またはIT部門)への問い合わせのうち「よく聞かれるが定型的な内容」を1つ選び、
それに対する一次回答を生成AIで自動化できないか(ヘルプデスクAI・FAQ自動生成)を
検討することから始めるとよい。

## 関連トピック

- [コーディング支援AI](../part08-specialized-ai-tools/_index.md)
- [MCP・エージェント連携](../part09-api-development/_index.md)

## 更新履歴

### 2027-01-02: NTTドコモのネットワーク保守AIエージェントの効果を、商用化後の説明会の内容に更新
- **内容**: 2026年2月の商用化発表時の数値を、2026年6月8日の説明会で示された復旧時間50%以上短縮に差し替え。「初動対応60%短縮」は別の段階の仕組みによる成果であることを明記
- **出典**: [businessnetwork.jp: NTTドコモのネットワーク運用の自動化](https://businessnetwork.jp/article/35045/)

### 2026-12-11: 導入事例カタログにソフトバンク・SCSK・Telstra・Orangeの4件を追加
- **内容**: 国内の事例が手薄だったため、ソフトバンク(全社員のAIエージェント作成と申請チェックの月約70時間削減)・SCSK(AI駆動型開発基盤「DevCond.AI」)を追加。海外はTelstra(Telstra Assistant・AskTelstra・Copilot)とOrange(社内生成AI基盤「Live Intelligence」)を追加し、「事例から見える傾向」を新設
- **出典**: [ソフトバンクニュース(2025年12月4日)](https://www.softbank.jp/sbnews/entry/20251204_01)、[ソフトバンク: Copilot 定着のその先へ](https://www.softbank.jp/business/content/blog/202610/copilot-ai-agent-use-cases)、[PR TIMES: AI駆動型開発基盤「DevCond.AI」の導入開始(SCSK)](https://prtimes.jp/main/html/rd/p/000000066.000152961.html)、[Telstra Exchange: How Telstra is reinventing itself with AI](https://www.telstra.com.au/exchange/telstra-s-ai-transformation--strategy--partnerships-and-real-wor)、[Orange Jobs: Live Intelligence](https://orange.jobs/gb/en/ai-careers-orange-what-to-know/live-intelligence)

### 2026-09-27: 導入事例カタログを新設し、AT&T・Vodafone・IBM・Ciscoの4社の事例を追加
- **内容**: `templates/case-card.md` の書式で「導入事例カタログ」節を新設し、
  AT&Tの社内生成AIツール「Ask AT&T」(全社員8万人超への展開、AI投資の5倍リターン)、
  Vodafoneの「Microsoft 365 Copilot」全社展開(68,000ライセンス、32か国210,000人へ拡大)、
  IBMの社内HRエージェント「AskHR」(コンテインメント率94%、運営コスト40%削減)、
  Ciscoの自社AIアシスタント「Circuit」による技術サポートケースの自動解決
  (FY2026に145,000件をAIのみで解決)の4社の事例を追加した。
  いずれも本ページの既存事例と重複しない企業を選定した
- **出典**:
  [How AT&T's HR team steers 80,000 workers in using its internal generative AI tool(WorkLife)](https://www.worklife.news/technology/ask-att-ai-tool/)、
  [Money pit or money maker: AT&T, Windstream talk AI ROI(Fierce Network)](https://www.fierce-network.com/cloud/money-pit-or-money-maker-att-windstream-talk-ai-roi)、
  [AT&T said it generated 5x return on AI investment(Broadband Breakfast)](https://broadbandbreakfast.com/at-t-said-it-generated-5x-return-on-ai-investment/)、
  [Time savings and an enhanced employee experience at Vodafone through its use of Microsoft 365 Copilot(Microsoft Customer Stories)](https://www.microsoft.com/en/customers/story/19346-vodafone-microsoft-365-copilot)、
  [Vodafone to roll out Microsoft AI software to 68,000 employees(RCR Wireless)](https://www.rcrwireless.com/20240917/featured/vodafone-roll-out-microsoft-ai-software-68000-employees)、
  [Vodafone's success with AI and Copilot enablement at scale(Digital Workplace Group)](https://digitalworkplacegroup.com/events/vodafones-success-with-ai-and-copilot-enablement-at-scale/)、
  [Transforming HR support with agentic AI(IBM Case Studies)](https://www.ibm.com/case-studies/ibm-askhr)、
  [Cisco Resolves 145,000 Support Cases Using Agentic AI(CX Today)](https://www.cxtoday.com/service-management-connectivity/cisco-agentic-ai-145000-support-cases/)

### 2026-08-19: 新しい実名事例を追加し、既存事例の数値を最新化

- **内容**: 「ソフトウェア開発プロセスへの組み込み」にNTTデータの
  「AIネイティブ開発」(開発工程をAI向けに単純化し、人月型契約の見直しにまで
  踏み込む取り組み)を新規に追加。「通信ネットワークの異常検知・保守」に
  Deutsche Telekom×Google Cloudの「MINDR」「RAN Guardian」とBharti Airtelの
  自律型ネットワーク運用(海外事例)を新規に追加し、2026年第1四半期時点で
  通信業界の48%がAIエージェントを本番導入しているという業界横断の
  調査結果を注意点に反映。KDDIのカスタマーサポートAIの節に、2025年11月の
  ファクトチェックAIエージェント導入(応対時間7割削減)という中間ステップの
  記述を追加した
- **出典**:
  [NTTデータが生成AI使うシステム開発手法を全技術者に展開、人月型契約が見直しに(日経クロステック)](https://xtech.nikkei.com/atcl/nxt/column/18/02423/073100046/)、
  [生成AIがシステム丸ごと開発 NTTデータ、IT人材不足に抜本策(日本経済新聞)](https://www.nikkei.com/article/DGXZQOUC254OB0V21C25A2000000/)、
  [NTT DATAが推進するAI活用によるソフトウェア開発変革(日経ビジネス電子版SPECIAL)](https://special.nikkeibp.co.jp/atclh/ONB/26/nttdatacom/)、
  [Deutsche Telekom and Google Cloud Collaborate for Superior Network Experience with Agentic AI(Deutsche Telekom)](https://www.telekom.com/en/media/media-information/archive/mindr-ai-agents-in-the-network-1102724)、
  [Deutsche Telekom Launches RAN Guardian AI Agent for Autonomous Network Management(The Fast Mode)](https://www.thefastmode.com/technology-solutions/45803-deutsche-telekom-launches-ran-guardian-ai-agent-for-autonomous-network-management)、
  [Telecom's AI Shift: Carriers Are Building Agentic Networks For The 6G Era(Forbes)](https://www.forbes.com/sites/victordey/2026/02/25/telecoms-ai-shift-carriers-are-building-agentic-networks-for-the-6g-era/)、
  [Survey Reveals AI Advances in Telecom: Networks and Automation in Driver's Seat as Return on Investment Climbs(NVIDIA Blog)](https://blogs.nvidia.com/blog/ai-in-telco-survey-2026/)、
  [KDDI、自律的にファクトチェックできるAIエージェント au窓口に導入→応対時間7割削減(ITmedia NEWS)](https://www.itmedia.co.jp/news/articles/2511/26/news110.html)、
  [世界初、人間の応対を学習し高精度に再現するAIエージェントを開発(KDDI News Room)](https://newsroom.kddi.com/news/detail/kddi_nr-850_4231.html)

### 2026-07-20: 新しい実名事例を追加し、既存事例の数値を最新化
- **内容**: 「ソフトウェア開発プロセスへの組み込み」にVerizonが技術部門3.3万人に
  Claude Codeを配布した事例、「カスタマーサポート」にソフトバンクのカスハラ対策AI
  「SoftVoice」とNTTドコモビジネス×三菱UFJ銀行のコールセンター向けAIエージェント
  (金融機関への外販事例)、「ネットワーク保守」にNTTデータ×NVIDIAの自律型
  ネットワークエージェント基盤を新規に追加。KDDIのauサポートAIアドバイザー
  (2026年3月の自律型AIエージェント化)、NTTドコモのネットワーク保守AIエージェント
  (Amazon Bedrock AgentCore基盤・5Gコアネットワークへの展開)、
  富士通Salesforceサポートデスク(2025年7月の電話回線廃止)、
  Verizonのネットワーク自動化(レベル4自律性への言及)の記述を最新情報に更新した
- **出典**:
  [お客さまセンターの応対実績を基に独自開発した自律型AIエージェントによるお問い合わせ対応を開始(KDDI News Room)](https://newsroom.kddi.com/news/detail/kddi_nr-951_4359.html)、
  [KDDI、コンタクトセンターの窓口にAIエージェントを導入、デジタルヒューマンが顧客と対話(IT Leaders)](https://it.impress.co.jp/articles/-/29086)、
  [コールセンター向けのカスハラ対策ソリューション「SoftVoice」を提供開始(ソフトバンク)](https://www.softbank.jp/corp/news/press/sbkk/2026/20260202_01/)、
  [電話越しの感情的な声をAIが穏やかに変換。従業員をカスハラから守る「SoftVoice」(ソフトバンクニュース)](https://www.softbank.jp/sbnews/entry/20260206_02)、
  [電話口の怒鳴り声を穏やかに ソフトバンク、AIでカスハラ対策(日本経済新聞)](https://www.nikkei.com/article/DGXZQOUC0214G0S6A200C2000000/)、
  [生成AIエージェントによるコールセンターソリューションを金融機関に提供開始(NTTドコモビジネス)](https://www.ntt.com/about-us/press-releases/news/article/2025/1216.html)、
  [NTTドコモビジネス、生成AIエージェントを用いたコールセンターソリューションを三菱UFJ銀行へ提供(クラウド Watch)](https://cloud.watch.impress.co.jp/docs/news/2072123.html)、
  [NTTドコモビジネス×三菱UFJ銀行、コールセンター業務にAIエージェントを活用開始(マイナビニュース)](https://news.mynavi.jp/techplus/article/20251216-3823802/)、
  [世界最大級規模のデータを用いたネットワーク保守業務向けAIエージェントシステムの商用化開始(NTTドコモ)](https://www.docomo.ne.jp/info/news_release/2026/02/25_01.html)、
  [NTTドコモ、モバイルネットワーク保守業務のAIエージェント開発 Amazon Bedrock活用で(EnterpriseZine)](https://enterprisezine.jp/news/detail/23821)、
  [NTT DOCOMO Launches Commercial 5G Core Network on AWS, Reducing Time for Deployment 80% with AgentCore(AWS Press Center)](https://press.aboutamazon.com/jp/news/aws/2026/3/ntt-docomo-launches-commercial-5g-core-network-on-aws-reducing-time-for-deployment-80-with-agentcore)、
  [Agentforce国内最速稼働!実運用から見えた現在地と未来(富士通)](https://global.fujitsu/ja-jp/events/reports/sf-agentforce-20250416)、
  [Verizon unleashes AI agents, but keeps humans in the loop(Light Reading)](https://www.lightreading.com/network-automation/verizon-unleashes-ai-agents-in-the-network-but-keeps-humans-in-the-loop)、
  [Verizon Accelerates AI-Native Telecom Networks with 70 Million Autonomous Network Actions(TelecomLead)](https://telecomlead.com/5g/verizon-accelerates-ai-native-telecom-networks-with-70-million-autonomous-network-actions-126451)、
  [Verizon architecting network autonomy(Verizon)](https://www.verizon.com/about/news/verizon-architecting-network-autonomy)、
  [NVIDIA Brings Trusted, 24/7 AI Agents to Telecom Operations(NVIDIA Blog)](https://blogs.nvidia.com/blog/telecom-ai-agents-dtw-ignite-2026/)、
  [生成AI利活用の次世代アーキテクチャと自社競争力強化(NTTデータ DATA INSIGHT)](https://www.nttdata.com/jp/ja/trends/data-insight/2026/0406/)、
  [NEC、BluStellar Scenario「コンタクトセンター業務高度化から始まる顧客体験価値向上」の生成AI活用ソリューションを強化(NEC プレスリリース)](https://prtimes.jp/main/html/rd/p/000000922.000078149.html)

### 2026-07-06: 初版執筆
- **内容**: Part14(業種別 生成AI活用事例)のIT・情報通信の章として、
  社内ヘルプデスク・ソフトウェア開発プロセス・カスタマーサポート・
  ドキュメント生成/ナレッジ管理・通信ネットワークの異常検知・保守の
  5領域について、実在企業(Microsoft、NTTデータ、富士通、Duolingo、Shopify、
  KDDI、ソフトバンク、NEC、NTTドコモ、Verizon)の導入事例を具体的な効果とともに整理した
- **出典**:
  [Transforming IT support across Microsoft with the Employee Self-Service Agent(Microsoft Inside Track)](https://www.microsoft.com/insidetrack/blog/transforming-it-support-across-microsoft-with-the-employee-self-service-agent/)、
  [NTTデータで開発&社内導入!社員の生産性を高める「社内生成AIサービス」とは?(NTTデータ)](https://www.bizxaas.com/application/office/column/article-49.html)、
  [実践的な生成AI人財育成を2027年度までにグローバル全社員へ拡大(NTTデータグループ)](https://www.nttdata.com/global/ja/news/release/2025/102900/)、
  [市民権を得たソフト開発での生成AI活用 富士通もリファクタリングや障害対応に「GitHub Copilot」(ASCII.jp)](https://ascii.jp/elem/000/004/237/4237559/)、
  [富士通、2024年7月からSI事業にコーディング支援AI「GitHub Copilot」を活用(IT Leaders)](https://it.impress.co.jp/articles/-/27160)、
  [How Duolingo uses GitHub(GitHub Customer Stories)](https://github.com/customer-stories/duolingo)、
  [Empowering Devs with AI: How Shopify Made GitHub Copilot Core to its Culture(AI Builders Academy)](https://aibuilders.academy/shopify-github-copilot/)、
  [【生成AIで約8割工数削減】富士通のSalesforceサポートデスクが挑む顧客体験と生産性の向上(Salesforceブログ)](https://www.salesforce.com/jp/blog/jp-fujitsu-ai-casestudy/)、
  [富士通、サポートデスクにAgentforceを採用 問い合わせの15%をAIエージェントで対応へ(EnterpriseZine)](https://enterprisezine.jp/news/detail/21254)、
  [KDDI、LINEチャットでの問い合わせに生成AIを採用(コールセンタージャパン・ドットコム)](https://callcenter-japan.com/article/6923/1/)、
  [KDDI株式会社様の生成AIを活用した「お客様の声」の分析およびレポート自動生成機能の導入事例(cloudpack)](https://cloudpack.jp/casestudy/24-18.html)、
  ["ワイモバイル"のカスタマーサポートに自律思考型生成AIを導入(ソフトバンク)](https://www.softbank.jp/corp/news/press/sbkk/2025/20251107_01/)、
  [ソフトバンク株式会社はFoundryを活用してAI駆動型コールセンターを推進(Microsoft Customer Stories)](https://www.microsoft.com/ja-jp/customers/story/25684-softbank-corp-azure-ai-foundry)、
  [NEC、生成AIの活用領域をセキュリティやコールセンターなどに拡大(IT Leaders)](https://it.impress.co.jp/articles/-/25296)、
  [世界最大級規模のデータを用いたネットワーク保守業務向けAIエージェントシステムの商用化開始(NTTドコモ)](https://www.docomo.ne.jp/info/news_release/2026/02/25_01.html)、
  [NTTドコモ、AIエージェントで障害対応時間50%削減見込む(ITmedia エンタープライズ)](https://www.itmedia.co.jp/enterprise/articles/2603/03/news040.html)、
  [Verizon architecting network autonomy(Verizon)](https://www.verizon.com/about/news/verizon-architecting-network-autonomy)
