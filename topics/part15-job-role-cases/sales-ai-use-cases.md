---
title: 営業職における生成AI活用
part: 15
chapter: 第2章 営業・セールス
tags: [営業, SFA, CRM, 商談解析, ロールプレイ, 議事録, Sales AI]
created: 2026-07-06
updated: 2026-12-24
---

# 営業職における生成AI活用

## これは何か

営業という仕事は、「商談前の下調べ」「提案書・見積もりの準備」「商談そのもの」「商談後のお礼・フォロー」「CRM/SFA(顧客関係管理・営業支援システム)への入力とパイプライン管理」という一連の業務フローの繰り返しでできている。この一日・一週間のフローのどこにAIを差し込むかが分かっていないと、「メールの下書きだけ」「議事録の要約だけ」という部分的な使い方にとどまり、営業活動全体の時短にはつながらない。Salesforceが2025年8〜9月に営業担当者4,050人を対象に行った調査では、営業組織の87%が何らかの形でAIを利用しており、AIエージェントを導入済みの担当者は54%、2027年までに導入予定の担当者を合わせると9割近くに達する。同レポートでは、AIエージェントが定着した際の期待効果として「見込み客リサーチの時間が34%削減」「メール下書きの時間が36%削減」という数値も示されており、本ページで扱う①商談準備・⑤フォローのフェーズは特に時短効果が見込まれる領域といえる。本ページは、汎用チャットAIによる文章作成のコツ([生成AIによる文章作成・編集の実務活用](../part12-business-practice/ai-writing-and-editing.md)で扱う一般論)ではなく、**営業という職種特有の業務フローに沿って、どのフェーズでどのAIをどう使うか**を整理する。

## 仕組み・背景

営業の現場で使われている「AI」は、実は性質の異なる3種類が併存している。使い分けを誤ると「なぜこのツールでこれができないのか」と混乱しやすいので、まず区別しておく。

1. **汎用チャットAI(ChatGPT・Gemini・Claude等)**: 企業リサーチの壁打ち、提案書・メールの下書き、議事録の要約など、テキスト生成・要約が得意。自社のCRMデータには直接アクセスしないため、顧客情報は基本的に手動でコピペして渡す必要がある(その分、情報漏洩リスクの管理は利用者側の注意が必要)。
2. **SFA/CRM組み込みのAIエージェント(SalesforceのAgentforce/Einstein、HubSpotのBreeze、Microsoft Copilot for Sales等)**: 自社の顧客データ・商談履歴・メール履歴を根拠(グラウンディング)にして動く点が汎用チャットAIとの決定的な違い。案件の次のアクション提案、フォローメールの自動生成、CRMレコードの自動更新、受注確度の予測などを、システムの中に組み込まれた状態で行う。
3. **商談解析(Conversation Intelligence)ツール(海外ではGong・Chorus、国内ではamptalk・MiiTel・ACES Meet・JamRoll等)**: Web会議や電話・対面の商談を録音し、音声認識で文字起こしした上でAIが要約・トピック抽出・トークの良し悪しの分析を行い、その結果をCRM/SFAやSlack・Teamsに自動連携する。商談中〜商談直後の「営業担当が手入力しなくてもCRMが埋まる」体験を作っているのはこのカテゴリのツールである。

この3種類は競合ではなく補完関係にあり、実務では「汎用チャットAIで下調べ・下書きを作り」「商談解析ツールで会話記録とCRM入力を自動化し」「SFA組み込みAIでパイプライン全体の優先順位付けをする」という組み合わせで使われることが多い。

## 使いどころ・使い分け

### 営業の業務フェーズ別 AI活用マップ

| フェーズ | やること | 向いているAIの種類 | 具体例 |
|---|---|---|---|
| ① 商談準備 | 企業リサーチ、想定される経営課題の仮説出し、想定質問の洗い出し | 汎用チャットAI(Deep Research機能) | ChatGPT/Gemini/ClaudeのDeep Research([生成AIによる情報収集・リサーチの実務活用](../part12-business-practice/ai-research-and-information-gathering.md)参照)、Web検索連携チャット |
| ② 提案書・見積もりのたたき台作成 | 課題整理→提案内容→効果→価格の骨子作成 | 汎用チャットAI | ChatGPT/Gemini/Claude、Copilot in Word。文章としての磨き込みは[生成AIによる文章作成・編集の実務活用](../part12-business-practice/ai-writing-and-editing.md)の校正テンプレートに委ねる |
| ③ 商談中 | 会話の自動文字起こし、トークスクリプト・製品情報のリアルタイム表示 | 商談解析ツール | amptalk、MiiTel、Gong、Zoom AI Companion等のリアルタイム文字起こし |
| ④ 商談直後 | 議事録の要約、決定事項・懸念点・ネクストアクションの抽出 | 商談解析ツール、汎用チャットAI | amptalk/MiiTelの自動要約、または録音の文字起こしをChatGPT等に貼って要約 |
| ⑤ フォロー | お礼メール・フォローメールの下書き、送信タイミングの提案 | 汎用チャットAI、SFA組み込みAI | Salesforce Agentforce/Einsteinのメール自動生成、HubSpot Breeze、ChatGPT/Gemini/Claude |
| ⑥ CRM入力・パイプライン管理 | 商談内容のCRM自動反映、案件の優先度付け・受注確度予測 | SFA組み込みAI、商談解析ツール | Salesforce Einstein Forecasting、Microsoft Copilot for SalesのVoice to CRM notes、amptalkのCRM自動連携 |
| ⑦ 育成・トークの改善 | 商談前のロールプレイ練習、過去商談のトーク分析によるフィードバック | 商談解析ツール、AIロープレツール | amptalk coach、アバトレ、生成AIによる「AIが営業役・利用者が顧客役」のリバースロープレ |

判断の目安は、「その場面で参照すべき情報が自社の顧客・商談データそのものか」「一般的な文章生成・リサーチで足りるか」の2点。前者ならSFA組み込みAIや商談解析ツール、後者なら汎用チャットAIが向く。

なお⑦のAIロールプレイ分野は機能追加が続いている領域で、amptalk coachは2026年3月に、設定したペルソナの性別・年齢に応じたアバター(12種類)を練習中に表示する機能を追加した。商談相手を具体的にイメージしながら練習できるようにする狙いで、こうした「顧客役の実在感」を高める機能追加は他ツールでも今後広がる可能性がある。

### 使うべきでない場面

- **値引き幅・契約条件の最終的な着地点の決定**: AIは選択肢や相場観の提示までにとどめ、最終判断は営業担当・上長が行う([生成AIに向く業務・向かない業務の切り分け](../part12-business-practice/ai-task-suitability.md)の「個人の人生や企業の命運に直結する最終判断」に該当)
- **重要顧客とのクレーム対応・関係修復が必要な場面**: 相手との関係史や力関係の機微をAIは把握できないため、AIには下書きまでを任せ、言葉選びは人が行う
- **競合の非公開情報や、入手経路が不透明な情報を使った提案**: Deep Research系機能はあくまで公開Web情報が対象であり、それ以上の裏取りが必要な場面では使わない

## 導入事例カタログ

営業職での生成AI導入は、「架電・インサイドセールス」「商談後の記録作業」から入る事例が多い。
以下は実名で公表されている導入事例を、営業の業務フェーズ順に並べたもの。
数値には公表主体(ベンダー公表/自社公表/第三者取材)と時点を併記している。

### 株式会社スマートドライブ(IT・ソフトウェア・51〜100名) — 対象業務: インサイドセールスの架電
- **導入形態**: 専用SaaS導入(音声解析AI「MiiTel Phone」)
- **段階**: 部門展開(インサイドセールス部門)
- **やったこと**: インサイドセールスを1名から立ち上げる過程でMiiTel Phoneを導入。通話の録音・文字起こしを新人教育の教材にし、ヒートマップ機能でつながりやすい時間帯を特定。沈黙時間・話す速度・ラリー回数といった指標で通話品質を評価し、フィールドセールスの初回訪問前に3回の接点を設計した。
- **効果**: 導入1か月で架電数が140%に増加(ベンダー公表、公表時点の事例ページ記載)。1件あたりの通話時間も延び、リードの見極め精度が上がったとしている
- **学べること**: 架電の「量」だけでなく、ヒートマップで時間帯を、通話指標で質を同時に見るとインサイドセールスの立ち上げが速い
- **出典**: [MiiTel導入事例: MiiTel導入後、架電回数が140％UP！](https://miitel.com/jp/case/1477/) / 最終確認日: 2026-09-11

### 株式会社マイナビ(人材サービス・広告・5,001〜10,000名) — 対象業務: インサイドセールスの商談獲得・育成
- **導入形態**: 専用SaaS導入(音声解析AI「MiiTel Phone」)
- **段階**: 部門展開
- **やったこと**: コロナ禍のリモートワーク移行で架電環境と会話の可視化が課題となり、MiiTel Phoneを導入。録音と文字起こしを分析してトップパフォーマーの型を抽出し、話速・トークとリスニングの比率などの指標でコーチングを実施。個別のロールプレイの代わりに、優れた通話例を共有する形にマネジメントを切り替えた。
- **効果**: 1人あたりの月間獲得商談数が111%に増加(月9件→10件)(2024年12月公表、ベンダー公表)
- **学べること**: マネージャーの工数を「1対1のロープレ」から「良い通話例の共有」に振り替えると、育成がスケールする
- **出典**: [MiiTel導入事例: 月間の獲得商談数が1人あたり111％に増加](https://miitel.com/jp/case/20241217/) / 最終確認日: 2026-09-11

### 株式会社SHIFT(IT・ソフトウェア・10,001名以上) — 対象業務: 商談議事録の作成
- **導入形態**: 専用SaaS導入(MiiTel Meetings / MiiTel RecPod / MiiTel Synapse Copilot の3サービス)
- **段階**: 部門展開(特定の営業部門)
- **やったこと**: ナレッジ共有の仕組みとフィードバック体制の不足という課題に対し、オンライン商談(Meetings)・対面商談(RecPod)・業務支援AI(Synapse Copilot)を組み合わせて導入。商談1件あたり約30分かかっていた議事録作成をAIの自動生成に切り替えた。
- **効果**: 導入から約2か月(2025年8月〜10月中旬)で議事録作成工数を約90%削減(ベンダー公表)
- **学べること**: オンラインと対面の両方を同じ仕組みで記録すると、商談形態をまたいでナレッジが溜まる
- **出典**: [MiiTel導入事例: MiiTel活用により導入約2か月で、議事録作成工数を約90%削減](https://miitel.com/jp/case/20260602/) / 最終確認日: 2026-09-11

### 株式会社CBヘルスケア(医療・介護福祉領域のコンサルティング/M&Aアドバイザリー) — 対象業務: SFA(Salesforce)への商談入力
- **導入形態**: 専用SaaS導入(Salesforce入力エージェント「bellSalesAI」)
- **段階**: 部門展開(営業部門。グループ会社統合を機に着手)
- **やったこと**: 2026年4月のグループ会社統合に合わせてSalesforceを共通の営業基盤として刷新し、商談内容のSalesforce入力をAIエージェントに代行させる形に変更。「無理なく、正確にデータが残る仕組み」を営業部門で立ち上げた。
- **効果**: トライアル時点で1商談あたりの入力時間が25.4分→8.5分(約3分の1)、1商談あたりの履歴文字数が756文字→1,588文字(約2倍)(2026年9月9日公表、ベンダー公表。**本番展開後の数値ではなくトライアル結果**)
- **学べること**: CRM入力のAI化は「時間削減」と「記録の情報量増加」が同時に起きる。入力の形骸化に悩む組織ほど効果が出やすい
- **出典**: [PR TIMES: ＣＢヘルスケア、グループ会社統合を機に営業基盤を刷新 bellSalesAIで“無理なく、正確にデータが残る仕組み”づくりを営業部門で始動](https://prtimes.jp/main/html/rd/p/000000215.000033891.html) / 最終確認日: 2026-09-11

### 株式会社コミクス(IT・コンサルティング) — 対象業務: 商談準備〜提案書作成〜商談後の案件整理
- **導入形態**: 内製(AIエージェント。Claude Code、Hermes Agent、OpenClawを利用)
- **段階**: 全社展開(自社の営業プロセスに組み込み、55体のAIエージェント・15件の定時自動処理を運用)
- **やったこと**: 商談前の企業分析・資料作成から、商談後の議事録分析・顧客情報整理・案件スコアリング・フォロー方針の整理・提案書作成までを一連のエージェント処理として連動させた。37件の商談それぞれに個別指示を出すのではなく、エージェントがカレンダー・過去の作業記録・顧客情報を自ら参照して必要なタスクを判断する設計にしている。
- **効果**: 37商談分の資料を約15分で準備、約30ページの提案書を生成(2026年8月12日公表、自社公表)
- **学べること**: 「人がAIを使う」から「AIが自律的に働く」へ進めるには、カレンダー・顧客情報・過去記録といった参照先をエージェントに渡すことが前提になる
- **出典**: [PR TIMES: 株式会社コミクス、自律型AIエージェントによる業務自動化の実践モデルを公開 37商談分の資料を約15分で準備](https://prtimes.jp/main/html/rd/p/000000283.000002500.html) / 最終確認日: 2026-09-11

### KDDI株式会社(通信・10,001名以上) — 対象業務: 法人営業の企業リサーチ・提案資料のレビュー
- **導入形態**: 内製(全社導入済みの生成AI基盤「KDDI AI-Chat」をもとに、法人営業向けのAIツールを整備)
- **段階**: 部門展開(法人営業部門の「KDDI-BX」プロジェクト。KDDI AI-Chat自体は2023年5月に全社導入)
- **やったこと**: KDDI AI-Chatの全社導入直後の2023年夏に法人営業部門で「KDDI-BX」を始め、1年近くかけて営業プロセスと業務を棚卸しした。生成AIを前提にした営業の手順を100ページを超える資料にまとめている。その一つ「A-BOSS」は、上司の代わりに企業リサーチの結果や提案資料をレビューするAIツール。自社サービス・顧客事例などの社内データと、市場動向・競合ニュースなどの社外データを組み合わせ、どの上司の観点でレビューするかや、どこを重点的に見るかを設定できる。
- **効果**: 実装から1年余りで年間4万6,939時間、営業1人あたり月10時間の削減(第三者取材: Business Insider Japan、2025年10月1日掲載。KDDI側の説明による数値。A-BOSS単体ではなく、法人営業部門の生成AI活用全体の成果)
- **学べること**: ツールを配る前に営業プロセスを棚卸しして「AIを前提にした手順書」を作ると、現場の利用が定着しやすい。「上司役のレビュー」は新人ほどよく使う使い方になる
- **出典**: [Business Insider Japan: KDDI法人事業の好調、背景に「生成AI」の力あり…「ハイパフォーマー営業の会話を分析」「AI使う新人ほど早く結果出す」](https://www.businessinsider.jp/article/kddis-corporate-business-success-powered-by-genai/) / 最終確認日: 2026-11-30

### 日野出株式会社(包装資材・家庭紙等の卸売・九州/中国地方に15拠点) — 対象業務: 商談前のAIロールプレイ・営業管理
- **導入形態**: 専用SaaS導入(Salesforce「Sales Cloud」+ Agentforceのセールスコーチング用AIエージェント。Slack・Tableauも併用)
- **段階**: 全社展開(営業担当者全員が商談前にロールプレイを実施)
- **やったこと**: 紙の週報と旧来のスケジュール帳型システムで管理していた営業活動をSales Cloudに一本化した。そのうえで、AIエージェントが顧客役を演じる商談前ロールプレイを営業全員が実施。ロールプレイは案件ごとの顧客課題に合わせて組み、終了後にフィードバックを確認する。今後はPB商品・技術系商品のロールプレイ追加も予定している。
- **効果**: Salesforceのログイン率95%超。新規商談件数がAgentforce導入前1年間の平均の127%、新規の顧客行動(リリース内で定義なし)が130%(2026年11月10日公表、ベンダー公表)
- **学べること**: AIロープレは研修の場に置くより、「個々の商談の直前」に案件の課題に合わせて行うと、商談件数という営業KPIにつなげやすい。前提として、営業データをSFAに集めておく必要がある
- **出典**: [Salesforce: 日野出、Agentforceで営業ロールプレイを全員実施、新規商談件数127%・顧客行動130%を実現](https://www.salesforce.com/jp/news/press-releases/2026/11/10/hinode-customer-news/) / 最終確認日: 2026-11-30

### 株式会社ジャロック(物流機器メーカー・社員数約50名) — 対象業務: 商談記録の自動要約・案件スコアリング
- **導入形態**: 専用SaaS導入(Salesforce「Agentforce」)
- **段階**: 部門展開(営業部門。2025年10月に導入を決め、2026年1月から機能を順に実装)
- **やったこと**: 長年Salesforceに蓄積してきたCRMデータをAIエージェントに活かすため、Agentforceを導入。2026年7月時点では、(1)通話・商談内容を自動で記録・要約して日報や議事録にする、(2)商談をスコアリングし、他の担当者の成功事例をもとに次の打ち手を提案する、(3)社内ナレッジに答える社内AIエージェント、(4)Webサイトで顧客の問い合わせに答える社外AIエージェント、の4領域で使っている。
- **効果**: 報告書の作成時間80%削減、商談化率5%向上、受注率15ポイント向上(2026年7月28日公表、ベンダー公表。受注率は社長のコメントで「2年間で」の成果とされており、2025年10月のAgentforce導入より前の期間を含む。商談化率の「5%」がポイント差か比率かは記載なし)
- **学べること**: 社員約50名の中小規模でも、CRMにデータが溜まっていれば営業エージェントを使える。まず効果が測りやすい「報告書づくり」から始めるのが定石
- **出典**: [Salesforce: ジャロック、物流機器の営業活動を「Agentforce」により変革](https://www.salesforce.com/jp/news/press-releases/2026/07/28/jaroc-customer-news/)、[IT Leaders: 物流機器のジャロック、AIエージェントを営業部門に導入、受注率や商談化率が向上](https://it.impress.co.jp/articles/-/29640) / 最終確認日: 2026-11-30

### Royal KPN N.V.(オランダの通信・ICT事業者、海外事例) — 対象業務: 提案書・営業メールの下書き、CRMへの記録
- **導入形態**: 専用SaaS導入(Microsoft 365 Copilot for Sales。CRMはSalesforce)
- **段階**: PoC(2024年1月にマーケティング・営業50名で概念実証を始め、約4か月後に営業300名を追加してパイロットを拡大)
- **やったこと**: 顧客向けメールの下書き(他言語での作成と翻訳チェックを含む)、顧客ごとの提案内容の調整、技術資料のわかりやすい書き換え、RFP(提案依頼書)の要約に使う。OutlookとTeams上で商談の要点(担当者・金額・直近のやり取り)を確認し、メールや議事メモをワンクリックでSalesforceに保存する。
- **効果**: 営業78名への調査で1人あたり週平均約2時間の削減。社内調査では、アカウントマネージャーの69%が「提案の質が上がり受注の可能性が高まった」と回答(2025年6月2日公表、ベンダー公表。**パイロット段階の社内アンケート結果であり、全社展開後の数値ではない**)
- **学べること**: 営業が毎日使うメール・Teamsの画面の中でCRMの参照と記録が済むようにすると、「CRMを開く手間」自体を減らせる
- **出典**: [Microsoft Customer Stories: KPN(Microsoft 365 Copilot for Sales)](https://www.microsoft.com/en/customers/story/24202-kpn-microsoft-365-copilot-for-sales) / 最終確認日: 2026-11-30

### みずほ銀行(メガバンク・法人営業担当約3,500名) — 対象業務: 顧客理解から提案準備、面談後の振り返りまで
- **導入形態**: 内製(統合AIアプリ「みずほRM Studio」。モデルにClaudeを採用)
- **段階**: 部門展開(2026年3月時点で法人営業担当 約800名。2026年度中に約3,500名への展開をめざす)
- **やったこと**: 社内の顧客資料やCRMの接触履歴、外部の情報をもとに、AIエージェントが提案の論点と流れを組み立て、提案資料の作成と面談の振り返りまでを支える。情報収集・準備・記録はAIが受け持ち、人は顧客との対話と最終判断に集中する。やり取りの記録を成果と突き合わせて成功の共通点を探し、組織で共有する知見は人が選ぶ
- **効果**: 事前準備の時間を約50%削減、顧客との対話の機会を約3倍に増やすと発表(2026年3月、自社公表)。**3倍は目標値**。50%は実績か目標か、測定条件とも記載がない
- **学べること**: 個人の作法を覚えさせる仕組みと、組織の成功パターンを探す仕組みを分けて設計している。営業ノウハウの共有まで狙うなら、AIとのやり取りと受注結果をひもづけて残すことから始める
- **出典**: [PR TIMES: みずほRM Studio 展開を拡大(2026年3月31日)](https://prtimes.jp/main/html/rd/p/000000004.000177612.html) / [Findy Tools: AI Engineering Summit Tokyo 2026(2026年7月22日)](https://findy-tools.io/articles/ai-engineering-summit-tokyo2026-mizuho/267) / [マイナビニュース TECH+(2026年12月1日)](https://news.mynavi.jp/techplus/article/20261201-5448812/) / 最終確認日: 2026-12-24

### Microsoft(海外・ソフトウェア大手、自社の営業部門) — 対象業務: 商談情報の確認、CRM登録、提案準備
- **導入形態**: 内製(Copilot Studioで作った「Sales Agent」)
- **段階**: 部門展開(営業部門。利用者数の記載なし)
- **やったこと**: 最大25の業務システムに散らばった商談情報を、1つのチャット画面から引き出せるようにした。調べるだけでなく、CRMへの案件登録や社内申請、商談資料の作成まで代行する。約20の職種ごとに使い方の教材を用意し、定着を進めた
- **効果**: 数値公表なし。導入前は営業担当者の時間の約70%が、調査や会議準備など顧客と向き合わない仕事に使われていたと説明(2026年9月、自社公表。自社製品の紹介を兼ねた記事)
- **学べること**: 最初は利用回数を追っていたが、「使っている」ことは成果の証拠にならないとして、商談の進む速さなどの指標へ切り替えつつある。導入前に、利用率の次に見る指標を決めておく
- **出典**: [Microsoft Inside Track(2026年9月24日)](https://microsoft.com/insidetrack/blog/driving-seller-adoption-of-sales-agent-through-role-based-change-management-at-microsoft) / 最終確認日: 2026-12-24

### Lumen Technologies(海外・米国の通信大手、従業員1万人超) — 対象業務: 顧客に連絡する前の下調べ
- **導入形態**: 汎用チャットAI活用(Microsoft 365 CopilotとCopilot for Sales)
- **段階**: 部門展開(Copilot for Salesを営業とカスタマーサービスを中心に数千人分導入)
- **やったこと**: 顧客企業の状況を調べ、連絡の切り口を考える作業にCopilotを使う
- **効果**: 約4時間かかっていた下調べが約15分に短縮。週4時間が戻れば年間5,000万ドルの売上に相当すると試算(2024年5月、ベンダー公表。経営幹部の説明で、測定方法の記載なし。5,000万ドルは実績ではなく試算)
- **学べること**: 下調べは「やらなくても商談は進む」ために省かれやすい仕事である。短縮した時間を金額に直すときは、空いた時間を何に使うかまで決めておかないと試算で終わる
- **出典**: [Microsoft Customer Stories: Lumen(2024年5月21日)](https://microsoft.com/en/customers/story/1771760434465986810-lumen-microsoft-copilot-telecommunications-en-united-states) / 最終確認日: 2026-12-24

### 事例から見える傾向

公表事例が最も多いのは**商談後の記録作業(議事録・CRM入力)**で、削減率が測りやすく、顧客に直接影響しないため着手しやすい。
次に多いのが**インサイドセールスの架電**で、「架電数」「獲得商談数」という既存KPIがそのまま効果指標になる点が共通している。
一方、提案内容そのものをAIが作る事例(コミクス)はまだ少なく、その場合も「エージェントが参照できる社内データの整備」が前提条件になっている。
数値の出典はベンダーの導入事例ページが中心で、トライアル段階の数値と本番展開後の数値が混在している点は読み替えに注意が必要。

- 2026年に入って、**AIロープレや案件スコアリングを「研修」ではなく「個々の商談の直前・直後」に組み込む**事例(日野出、ジャロック)が出てきた。効果指標も工数削減から商談件数・商談化率・受注率といった売上側のKPIへ広がりつつある。ただし、受注率のように導入前からの取り組みを含む数値もあるため、AI単独の効果と読み替えないよう注意が必要。
- 大企業(KDDI)は「ツールを配る」前に営業プロセスを棚卸しして生成AI前提の手順書を作り、中小企業(ジャロック、社員約50名)は「CRMに溜めてきたデータ」を土台に営業エージェントを入れている。規模によらず、**AIに参照させる営業データとプロセスの整備が先**という点は共通している。
- 2026年の大企業の事例(みずほ銀行、Microsoft)では、議事録や架電といった単機能から、**調査・準備・記録・振り返りを1つの画面にまとめる統合型**へ移っている。ただし公表された数値には目標や試算が多く、実績と分けて読む必要がある。

## 実務での使い方(活用パターン)

ここからは実在の導入事例ではなく、**読者が今日から試せる汎用の使い方**を扱う。

### ツール横断の対応付け(2026年8月時点)

| ツール | AI機能名 | できること | 主な設定・起動場所 |
|---|---|---|---|
| Salesforce | Agentforce / Einstein(旧Einstein Copilot) | 自然言語での顧客データ照会、メール・フォローアップ文の自動生成、CRMレコードの自動更新、受注確度予測(Prediction Builder) | Salesforce内のAgentforce Studio、Einsteinメニュー |
| HubSpot | Breeze(Copilot・Agents・Intelligence) | 案件サマリー生成、見込み客への自動アプローチ(Prospecting Agent)、CRMデータの補完 | HubSpotメニュー内のBreeze |
| Microsoft | Copilot for Sales(Dynamics 365 Sales/Outlook・Teams連携) | 商談前ブリーフィングの自動作成、CRMレコードとの自動リンク、音声でCRMメモを残す「Voice to CRM notes」 | Outlook/Teamsのサイドパネル |
| 国内の商談解析(Conversation Intelligence) | amptalk、MiiTel、ACES Meet、JamRoll 等 | Web会議・電話・対面商談の自動文字起こし・要約、CRM/SFA(Salesforce・HubSpot等)への自動入力、トーク分析 | 各ツールの録音連携設定、SFA連携設定 |
| AIロールプレイ | amptalk coach、生成AIによるリバースロープレ(AIが営業役、利用者が顧客役)、アバトレ 等 | 商談シナリオ・顧客ペルソナを設定した反復練習、トーク内容へのフィードバック | 各ツールのトレーニングコース作成画面 |

料金感の目安(要問い合わせのものが多いため、必ず最新の公式情報を確認すること):

- **Salesforce Agentforce**: 既存のSales/Service/Field Cloudユーザー向けに無制限利用の「Agentforce Add-on」が月額$125/ユーザー、AIエージェント機能一式と年間250万Flex Credits(AIの処理量に応じた従量クレジット)が含まれる上位版「Agentforce 1 Editions」が月額$550/ユーザーから。従量課金のみで使う場合は会話1件$2、またはFlex Credits方式(10万クレジット=$500、1アクションあたり目安$0.10)から選べる。
- **HubSpot Breeze**: 2026年4月14日付でCustomer AgentとProspecting Agentの2エージェントが成果報酬型(outcome-based)の課金に切り替わった。Customer Agentは「会話1件$1.00」から「解決した会話1件$0.50」へ、Prospecting Agentは「登録リード数への月額課金」から「架電・アプローチしたリード1件$1」へと変更されている。
- **国内の商談解析ツール**: MiiTelが月額5,980円/ユーザーからと比較的安価な部類、ACES Meetは月額25,000円程度から、amptalkなど多機能な製品は要問い合わせが多い。
- SFA組み込みAI(Agentforce・Copilot for Sales等)は既存のSFA/CRM契約への追加ライセンスやクレジット課金となるケースが一般的で、汎用チャットAIの個人契約(月額2,000〜3,000円程度)とは別枠のコストとして予算化する必要がある。

## 注意点・よくある誤解

- **商談の録音・AI解析には同意と社内ルールの確認が必要**: 商談解析ツールで顧客との会話を録音・AI解析する場合、相手の同意取得や自社の情報管理規定の順守が前提になる。特に個人情報や機密性の高い商談内容を含む場合は、[生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)を必ず確認する。
- **CRM自動入力は「手間の削減」であって「正しさの保証」ではない**: 商談解析ツールやSFA組み込みAIが自動生成した要約・次のアクション・確度予測は、そのまま鵜呑みにせず、重要な案件ほど営業担当・マネージャーが内容を確認する工程を残す。自動入力の便利さに慣れると、誤って記録された内容が後工程(受注予測・人員配置)に影響することがある。
- **SFA組み込みAIの精度は入力データの質に依存する**: CRMの過去データが不十分・不正確なまま(いわゆる「入力が形骸化したCRM」)AIエージェントを導入しても、期待するような提案精度は出ない。AI導入の前提として、日々の入力の質を上げる(あるいは商談解析ツールで自動入力の比率を上げる)ことが効いてくる。
- **汎用チャットAIに顧客の個人情報・契約条件をそのまま貼り付けない**: 提案書のたたき台作成や議事録整理のために、汎用チャットAI(法人契約でない個人アカウント等)に顧客の個人情報や非公開の契約条件を貼り付けるのは情報漏洩リスクがある。自社が契約しているプラン・利用規約(学習利用の有無など)を確認し、機密度の高い情報はSFA組み込みAIなど自社データが保護される環境で扱う。
- **Deep Research系の商談準備リサーチは「仮説」であって「一次情報」ではない**: プロンプト1で紹介したような企業リサーチの結果は、公開情報からの推測を含む。特に「経営課題の仮説」は、商談で確認すべき仮説として使い、断定的な前提として提案書に書き込まない。
- **AIロールプレイは万能な練習相手ではない**: 想定質問やペルソナの幅は設定次第であり、実際の顧客特有の言い回しやクセまでは再現しきれない。新人の基礎練習や想定問答の洗い出しには有効だが、実商談の対人スキルを完全に代替するものではない。

## 最初の一歩

次の商談を1つ選び、プロンプト1(商談準備リサーチ)またはプロンプト3(フォローメール)のどちらかを実際に使ってみて、出てきた内容のうち数値・固有名詞・経営課題の仮説を1つ、自分で原典(IR資料や商談メモ)と突き合わせて確認する。

## 関連トピック

- [生成AIによる文章作成・編集の実務活用](../part12-business-practice/ai-writing-and-editing.md)
- [生成AIに向く業務・向かない業務の切り分け](../part12-business-practice/ai-task-suitability.md)
- [生成AIによる情報収集・リサーチの実務活用(Deep Research機能)](../part12-business-practice/ai-research-and-information-gathering.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)
- [ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)

## 更新履歴

### 2026-12-24: 導入事例カタログに3件を追加(みずほ銀行/Microsoft/Lumen Technologies)
- **内容**: 法人営業の準備から振り返りまでを支える統合アプリ(みずほ銀行)、25システムを横断する営業エージェント(Microsoft、海外)、顧客の下調べの短縮(Lumen、海外)を追加し、「事例から見える傾向」を更新
- **出典**: [PR TIMES(みずほ)](https://prtimes.jp/main/html/rd/p/000000004.000177612.html) / [Findy Tools(みずほ)](https://findy-tools.io/articles/ai-engineering-summit-tokyo2026-mizuho/267) / [マイナビニュース TECH+(みずほ)](https://news.mynavi.jp/techplus/article/20261201-5448812/) / [Microsoft Inside Track](https://microsoft.com/insidetrack/blog/driving-seller-adoption-of-sales-agent-through-role-based-change-management-at-microsoft) / [Microsoft Customer Stories(Lumen)](https://microsoft.com/en/customers/story/1771760434465986810-lumen-microsoft-copilot-telecommunications-en-united-states)

### 2026-11-30: 導入事例カタログに4件を追加(KDDI/日野出/ジャロック/KPN)
- **内容**: KDDI(法人営業の上司役レビューAI「A-BOSS」、削減時間は部門全体の数値)・日野出(Agentforceで商談前ロールプレイを全員実施、ベンダー公表)・ジャロック(商談要約・スコアリング、受注率は導入前を含む2年間の成果)・KPN(海外、Copilot for Sales、パイロット段階の社内調査)の4件を追加し、「事例から見える傾向」に追記
- **出典**: [Business Insider Japan(2025年10月1日)](https://www.businessinsider.jp/article/kddis-corporate-business-success-powered-by-genai/)、[Salesforce 日野出(2026年11月10日)](https://www.salesforce.com/jp/news/press-releases/2026/11/10/hinode-customer-news/)、[Salesforce ジャロック(2026年7月28日)](https://www.salesforce.com/jp/news/press-releases/2026/07/28/jaroc-customer-news/)、[IT Leaders(2026年7月31日)](https://it.impress.co.jp/articles/-/29640)、[Microsoft Customer Stories: KPN(2025年6月2日)](https://www.microsoft.com/en/customers/story/24202-kpn-microsoft-365-copilot-for-sales)

### 2026-09-11: 導入事例カタログ(実名5件)を新設
- **内容**: Part 15 の雛形に合わせて「導入事例カタログ」節を追加し、実名組織の導入事例5件(株式会社スマートドライブ、株式会社マイナビ、株式会社SHIFT、株式会社CBヘルスケア、株式会社コミクス)を1事例1カードで収録。各カードに導入形態・段階・効果(時点と公表主体付き)・最終確認日を明記した。既存のプロンプト例・ツール対応表は「実務での使い方(活用パターン)」として実在事例と節を分離
- **出典**: [MiiTel導入事例(スマートドライブ)](https://miitel.com/jp/case/1477/)、[MiiTel導入事例(マイナビ)](https://miitel.com/jp/case/20241217/)、[MiiTel導入事例(SHIFT)](https://miitel.com/jp/case/20260602/)、[PR TIMES: ＣＢヘルスケア、グループ会社統合を機に営業基盤を刷新](https://prtimes.jp/main/html/rd/p/000000215.000033891.html)、[PR TIMES: 株式会社コミクス、自律型AIエージェントによる業務自動化の実践モデルを公開](https://prtimes.jp/main/html/rd/p/000000283.000002500.html)

### 2026-08-03: 料金・機能面を最新化
- **内容**: Salesforce Agentforceの具体的な価格(Add-on月額$125/ユーザー、Agentforce 1 Editions月額$550/ユーザー、Flex Credits等の課金体系)、HubSpot Breezeが2026年4月に成果報酬型課金(Customer Agent:解決済み会話1件$0.50、Prospecting Agent:アプローチ1件$1)へ移行した点、国内商談解析ツールのACES Meetの料金目安(月額25,000円程度〜)、amptalk coachの2026年3月のペルソナ別アバター表示機能を追記。Salesforce State of Sales Report 2026のAIエージェント導入率に加え、想定される時短効果(見込み客リサーチ34%減・メール下書き36%減)の数値も追加
- **出典**: [Salesforce: Agentforce Pricing(公式)](https://www.salesforce.com/agentforce/pricing/)、[HubSpot: HubSpot's Customer Agent and Prospecting Agent: Now you pay when the task is complete(公式)](https://www.hubspot.com/company-news/hubspots-customer-agent-and-prospecting-agent-now-you-pay-when-the-task-is-complete)、[MarTech: HubSpot moves to outcome-based pricing for some Breeze AI agents](https://martech.org/hubspot-moves-to-outcome-based-pricing-for-some-breeze-ai-agents/)、[PR TIMES: AIロープレツール「amptalk coach」、設定したペルソナに応じた『アバター』表示に対応開始](https://prtimes.jp/main/html/rd/p/000000061.000084890.html)、[AI PICKSマガジン: 【2026年最新】ACES Meet完全ガイド](https://aipicks.jp/mag/aces-meet-guide-2026)、[cxtoday: Salesforce Report Shows AI Agents Are Reshaping Sales Teams and Customer Engagement](https://www.cxtoday.com/marketing-sales-technology/salesforce-state-of-sales-2026-ai-agents-sales-teams/)

### 2026-07-06: 初版執筆
- **内容**: 営業の業務フェーズ(準備→商談→フォロー→CRM管理→育成)ごとのAI活用マップ、汎用チャットAI/SFA組み込みAI/商談解析ツールの3分類、商談準備リサーチ・提案書骨子・フォローメール・議事録からのネクストアクション抽出のコピペ用プロンプト、Salesforce Agentforce/HubSpot Breeze/Microsoft Copilot for Sales/amptalk等のツール対応表を整理
- **出典**: [Salesforce: State of Sales Report 2026(統計まとめ)](https://www.salesforce.com/sales/state-of-sales/sales-statistics/)、[Salesforce Newsroom: State of Sales Report for 2026](https://www.salesforce.com/news/stories/state-of-sales-report-announcement-2026/)、[Salesforce: Agentforce](https://www.salesforce.com/agentforce/)、[Salesforce: What Is Agentforce Assistant?(旧Einstein Copilot)](https://www.salesforce.com/agentforce/einstein-copilot/)、[Microsoft Learn: Overview of Microsoft 365 Copilot for Sales 2026 release wave 1](https://learn.microsoft.com/en-us/copilot/release-plan/2026wave1/copilot-sales/)、[Microsoft Learn: New and planned features for Copilot for Sales, 2026 release wave 1](https://learn.microsoft.com/en-us/copilot/release-plan/2026wave1/copilot-sales/planned-features)、[amptalk: 営業育成の新スタンダード「AIロープレ」とは？](https://amptalk.co.jp/info/ai-roleplaying)、[amptalk: 営業の会話をAIで可視化する「商談解析ツール」徹底解説](https://amptalk.co.jp/info/conversation_intelligence_tool)、[Mazrica: AIを活用した営業支援ツール5選](https://mazrica.com/product/senseslab/tool-reviews/ai-sales-tools/)、[中小企業基盤整備機構: 中小企業のAI等の利活用に係る実態調査(2026年3月)](https://www.smrj.go.jp/research_case/questionnaire/fbrion0000002pjw-att/202603_AI_point.pdf)
