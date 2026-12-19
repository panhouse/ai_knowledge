---
title: "プロダクトマネージャー(PdM)職における生成AI活用事例"
part: 15
chapter: 第5章 企画・プロダクト・データ分析
tags: [プロダクトマネージャー, PdM, PRD, ユーザーストーリー, フィードバック分析, Productboard, Dovetail, Atlassian Intelligence, Rovo, Jira, ロードマップ, ChatPRD, Aha!, Notion AI]
created: 2026-07-15
updated: 2026-12-08
---

# プロダクトマネージャー(PdM)職における生成AI活用事例

## これは何か

プロダクトマネージャー(PdM、既存のデジタルプロダクトの仕様・バックログ・ロードマップの実行に責任を持つ職種)の仕事は、「ユーザーインタビュー・レビュー・問い合わせのテキストを読み込んで課題を見つける」「PRD(Product Requirements Document、製品要件文書)やユーザーストーリーを書く」「開発チーム向けのチケットに落とし込む」「経営陣・営業向けにロードマップを説明する」といった、大量のテキストの読み書きが業務時間の多くを占める。生成AIはこの「読む→整理する→書く」の各工程を下書きレベルまで自動化できるため、PdMが本来集中すべき「何を作るか・なぜ作るかの意思決定」に時間を回せるようになる。

調査会社IdeaPlanが2026年2月に公表した「State of Product Management 2026」レポート(回答者1,200名超)によれば、週1回以上生成AIを業務で使うPdMは全体の73%に達し、18か月前(約1年半前)の3割未満から急拡大した。用途はPRD作成(68%)、フィードバック分析(54%)、競合調査(47%)の順に多く、日常的にAIを使うPdMは週5〜8時間を捻出できているという。生成AIの活用はもはや一部の先進的なPdMだけの話ではなく、標準的な業務スキルになりつつある。

なお本ページは「企画職」とは異なる職種を扱う。[企画職における生成AI活用](./planning-ai-use-cases.md)が扱うのは、まだ形になっていない事業・商品アイデアを0→1で発想し、企画書として通す仕事(発散→収束→提案のサイクル)である。それに対し本ページのPdMは、**既に存在するプロダクトの仕様・バックログ・ロードマップの実行責任者**であり、日々の仕事は「ユーザーの声を要件に変換する」「要件をエンジニアが着手できる粒度に分解する」「進行中の開発の状況を関係者に説明する」という、1→10・10→100フェーズの継続的な運用業務が中心になる。ブレインストーミングやTAM/SAM/SOMのような0→1の話は[企画職のページ](./planning-ai-use-cases.md)を参照してほしい。

## 仕組み・背景

PdMの業務が生成AIと相性がよい理由は、扱う情報の多くが「構造化されていない大量のテキスト」と「型の決まった構造化ドキュメント」という、生成AI(特に大規模言語モデル、LLM)が得意な2つの形に集約されるためである。

1. **非構造化テキストの要約・分類**: ユーザーインタビューの逐語録、アプリストアのレビュー、サポートチケット、Slackでの社内フィードバックなどは、量は多いが1件ずつは短く、人が全部読んで頭の中でテーマ分けするのは時間がかかる。LLMは大量のテキストを読み込んで「頻出する不満・要望を◯個のテーマに分類する」といった集約処理を得意とする。
2. **型の決まった文書の下書き生成**: PRD・ユーザーストーリー・受け入れ基準・チケットのタイトルと説明文は、業界・チームごとにある程度定型のフォーマットが存在する。箇条書きのメモや会話の要約を渡せば、その型に沿った文章の初稿をAIに作らせやすい。

この2つの用途に対応する形で、ツールも二層構造になっている。ChatGPT・Claude・Geminiのような汎用チャットAIは、その場でテキストを貼り付ければ要約・下書きができる汎用性の高さが強みである。一方、Productboard・Dovetail・Atlassian Intelligence(Jira組み込みのAI機能。2025年以降、より高度なエージェント機能を含めて「Rovo」というブランドへの統合が進んでいる)・ChatPRD(PRD作成に特化したAIコパイロット)のようなPdM向け専用ツールは、AIが**自社の蓄積された顧客フィードバックやチケット履歴に直接アクセスできる**状態で組み込まれている点が異なる。たとえばProductboardのAI機能「Spark」は、過去にひもづけられた顧客フィードバックを参照しながら機能仕様の草稿を作成でき、DovetailのAI機能「Magic AI」は蓄積されたインタビュー・調査データ全体を横断してテーマ抽出を行う。汎用チャットAIは「今貼り付けた分だけ」を処理するのに対し、専用ツールは「これまで溜めてきたデータ全体」を背景知識として使える、という違いが使い分けの軸になる。

さらに2026年に入り、顧客からのフィードバックを自動でトリアージ(優先度分類)したり、ロードマップの調整案を自律的に提案したりする「エージェント型」の機能を備えたツールも増えてきた。PdMの役割が「自分で全部書く実行者」から「AIが出した一次案を審査・統括する監督者」へと部分的にシフトしつつあるが、優先順位づけや仕様の最終決定権はあくまで人間のPdMが持つべきという原則は変わらない(詳細は後述の「注意点」を参照)。

## 使いどころ・使い分け

### PdM業務フェーズ別のAI活用マップ

| 業務 | 主なタスク | 向くツール | 理由 |
|---|---|---|---|
| フィードバック収集・分析 | インタビュー逐語録・レビュー・サポートチケットのテーマ抽出、頻出要望の集計 | 汎用チャットAIまたはDovetail等の専用ツール | 件数が少なければ汎用AIで十分。継続的・大量に溜まるなら専用ツールで自動化 |
| 要件定義・仕様策定 | PRDドラフト作成、ユーザーストーリー・受け入れ基準の作成 | 汎用チャットAI(過去のPRDをコンテキストに読み込ませる)、Productboardの「Spark」、またはPRD作成に特化したChatPRD | 型の決まった文章の生成はいずれでも可。過去フィードバックとの紐づけまで自動化したいならProductboard、PRDに絞った軽量ツールが欲しいならChatPRD |
| ロードマップ管理・優先順位付け | RICE/ICE等のスコアリング、優先順位案の壁打ち、ロードマップの並べ替え提案 | 汎用チャットAI、またはAha!のAIアシスタント「Elle」 | 単発の壁打ちは汎用AIで十分。蓄積したアイデア・顧客要望とロードマップを一元管理したいならAha! |
| 競合分析 | 競合機能の比較表作成、差分の整理 | 汎用チャットAI(Web検索・Deep Research機能併用) | 事実確認が必要な調査は[Deep Research系機能](../part12-business-practice/ai-research-and-information-gathering.md)の使い方に準じる |
| 実験設計 | A/Bテストの仮説設計、成功指標の設定 | 汎用チャットAI | その場の壁打ちに向く。統計的な有意性の判断は人・データアナリストが担う |
| 開発チームとの連携 | Jira/Linearチケットの下書き、エピックのユーザーストーリーへの分解 | Atlassian Intelligence/Rovo(Jira組み込み)または汎用チャットAI | Jira上で完結させたいならAtlassian Intelligence/Rovo、下書きを別途作ってから貼り付けるなら汎用AIでも可 |
| ステークホルダー向け説明 | ロードマップの進捗説明、経営会議向けのナラティブ作成 | 汎用チャットAI | 読み手のレベルに応じた言い換えが得意。詳細は[文章作成・編集の実務活用](../part12-business-practice/ai-writing-and-editing.md) |

### 汎用チャットAI vs PdM専用ツールの判断基準

| 判断軸 | 汎用チャットAI(ChatGPT/Claude/Gemini) | PdM専用ツール(Productboard/Dovetail/ChatPRD/Aha!等) |
|---|---|---|
| 参照したいデータの量 | 今回貼り付けた分だけで十分 | 過去に蓄積した大量のフィードバック・チケット・アイデアを横断したい |
| 導入のハードル | 既存の法人契約があればすぐ使える | 別途契約・データ連携(Zendesk・Intercom等との統合設定)が必要 |
| コスト | 個人〜チームプランで数千円/月台から | 専用ツールは追加でmaker(編集者)・シート課金が発生することが多い |
| 向くタスク | 単発の下書き・壁打ち・要約 | 継続的なフィードバック収集・自動テーマ分類・仕様と顧客の声の自動紐づけ |

判断の軸は「同じ処理を何度も繰り返すか」「参照すべき過去データが社内システムに蓄積されているか」。単発の作業や小規模チームは汎用チャットAIで十分間に合うことが多く、フィードバック件数が多く継続的に分析が必要になった段階で専用ツールの導入を検討するのが実務的な順序である。なお、2026年時点では「フィードバック分析からロードマップ管理まで何でもこなす統合AIプラットフォーム」をいきなり導入するより、PRD作成ならChatPRD、フィードバック分析ならDovetailのように課題ごとに一点特化したツールを試してから範囲を広げる方が、期待外れになりにくいという指摘もある。

## 導入事例カタログ

ここまでは職種横断で使える汎用的な活用パターン・プロンプト例を紹介した。以下は `templates/case-card.md` の書式による、実名企業のプロダクトマネージャー本人が自分の業務(PRD作成・フィードバック分析等)に生成AIを組み込んだ導入事例である。LaunchDarkly〜BigChangeの4件は各AIツールのベンダーが公式カスタマー事例として公表しているもので、担当者の実名・役職が明記されている。事例ページ自体に公表日の記載がないため、「最終確認日」の時点でベンダーサイトに掲載されていた内容であることを付記する。Uber以降の3件は、導入企業のPdM自身が自社ブログ・自社メディアで公表したもので、「文書(PRD)より先に動くプロトタイプを作る」「エージェントに定型業務を任せる」という2026年の新しい使い方を示している。

### LaunchDarkly(米・ソフトウェア開発プラットフォーム) — 対象業務: PRD(製品要件文書)作成
- **導入形態**: 専用SaaS導入(PRD作成特化のAIコパイロット「ChatPRD」)
- **段階**: 不明(担当プロダクトマネージャー個人の活用として公表されており、社内での展開範囲は非公開)
- **やったこと**: シニアプロダクトマネージャーのTim Cook氏が、機能アイデアの段階からChatPRDと壁打ちし、PRDのV1(初版)を書き出す運用に切り替えた
- **効果**: PRD作成にかかる時間を約50%削減したとChatPRDが公式カスタマー事例で公表(公表時期の記載なし、2026年9月時点で掲載を確認)
- **学べること**: 「完成形を一気に書く」のではなく「AIとの壁打ちでV1を素早く出す」運用に変えることで、着手のハードルを下げられる。汎用チャットAIでも同様の運用は可能だが、PRD特化ツールはテンプレートの型があらかじめ組み込まれている分、プロンプト設計の手間を省ける
- **出典**: [ChatPRD Customers](https://www.chatprd.ai/customers) / 最終確認日: 2026-09-27

### Autodesk(米・設計・エンジニアリングソフトウェア) — 対象業務: PRD初稿作成
- **導入形態**: 専用SaaS導入(ChatPRD)
- **段階**: 不明(担当プロダクトマネージャー個人の活用として公表)
- **やったこと**: シニアテクニカルプロダクトマネージャーのEric Sarault氏が、機能仕様のPRD初稿をChatPRDで作成し、エンジニアリングチームに「プロダクトのストーリー」を素早く共有できるようにした
- **効果**: PRD初稿の作成にかかる時間を「時間単位」から「分単位」に短縮したとChatPRDが公式カスタマー事例で公表(公表時期の記載なし、2026年9月時点で掲載を確認)
- **学べること**: PdMにとってPRDは「完成度」より「たたき台としての速さ」が価値になる場面がある。初稿の8割が早く出せること自体が、エンジニアとの認識合わせを早める効果を持つ
- **出典**: [ChatPRD Customers](https://www.chatprd.ai/customers) / 最終確認日: 2026-09-27

### CallRail(米・コール解析・マーケティングSaaS) — 対象業務: 社内向けドキュメント・プレゼン資料作成
- **導入形態**: 専用SaaS導入(ChatPRD)
- **段階**: 不明(担当者個人の活用として公表)
- **やったこと**: VP Product(プロダクト担当役員)のJason Tatum氏が、PRDに加えて経営会議向けの説明資料・プレゼン資料の作成にもChatPRDを活用し、専門的な内容を非専門部署にも伝わる形に言い換える用途で使い続けている
- **効果**: ドキュメント・プレゼン資料の作成にかかる時間を約90%削減したとChatPRDが公式カスタマー事例で公表(公表時期の記載なし、2026年9月時点で掲載を確認)
- **学べること**: PdM向けAIツールの活用範囲は「PRD作成」だけに閉じず、経営陣向け説明資料のような周辺業務にも広げられる。非技術部門への「翻訳」作業はAIの得意領域と相性がよい
- **出典**: [ChatPRD Customers](https://www.chatprd.ai/customers) / 最終確認日: 2026-09-27

### BigChange(英・フィールドサービス管理プラットフォーム、Simpro Group傘下) — 対象業務: プロダクトブリーフ(企画概要書)作成・フィードバック分析
- **導入形態**: 専用SaaS導入(Productboardの生成AI機能「Spark」)
- **段階**: 不明(プロダクトチームでの活用として公表されているが、全社展開かどうかは非公開)
- **やったこと**: リードプロダクトマネージャーのAndy Knight氏とプロダクトマネージャーのCharlie Thacker氏が、紐づけ済みの顧客フィードバックを参照できるSparkを使い、プロダクトブリーフの作成・課題の裏付け・ロードマップのトレードオフ検討・リリースノート生成にAIを活用する運用へ切り替えた
- **効果**: プロダクトブリーフの作成にかかる期間を「週単位」から「時間単位」に短縮し、レビューサイクルも短縮したとProductboardが公式カスタマー事例で公表(公表時期の記載なし、2026年9月時点で掲載を確認)
- **学べること**: 汎用チャットAIに手作業でデータをエクスポートして貼り付けるのではなく、フィードバックが既に紐づいた専用ツール上でAIを使うことで、レビュー段階での説得力(裏付けデータの提示)が上がる。過去に作成したブリーフをAIで遡って検証し直す使い方(「本当に見立ては正しかったか」の振り返り)も参考になる
- **出典**: [BigChange | Productboard Customer Story](https://www.productboard.com/customers/bigchange/) / 最終確認日: 2026-09-27

### Uber(米・モビリティ/デリバリープラットフォーム、海外事例) — 対象業務: AIプロトタイピングによる合意形成・MVP定義
- **導入形態**: 汎用AIツール活用(Lovable・Figma Make・Claude Code・Cursorで操作できる画面フローを生成・反復)
- **段階**: 部門展開(プロダクト組織で約1年にわたり各チームが自発的に採用。トップダウンの義務化ではないと明記。その後エンジニアリング・プラットフォーム・オペレーションのチームにも開放)
- **やったこと**: マーチャント(加盟店)チームのPMが特定加盟店の商品カタログに合わせてプロトタイプをカスタマイズして関係者に提示したほか、ビジネスプラットフォームのPMが1つの課題に対して6つの異なるコンセプトを試作。Uber Eats Managerではカタログ管理機能のMVP(最小限の製品)の範囲決めにプロトタイプを使った。「プロトタイプ先行かPRD先行か」の判断ガイドと、プロトタイプを「完成品ではなく表現」と明示する・反復に時間制限を設けるといったガードレールも社内向けに整備した
- **効果**: 加盟店向けの事例で「2時間のプロトタイピングで4週間分の議論が前に進んだ」、6コンセプトの試作が約20分(以前は複数回の反復サイクルが必要)、グローバルの社内ハッカソン応募作の約40%がプロトタイピングツールを使用(2026年4月時点、自社公表)。全社的なサイクルタイム短縮などの指標は非公表
- **学べること**: プロトタイプはPRDの代わりではなく補完。「どう見えるか」はプロトタイプで見せ、「なぜその方向にしたか・何を捨てたか」はPRDに残す、という役割分担が明文化されている
- **出典**: [Uber Blog「AI Prototyping」(2026年4月15日、Uber PMのAayush Agrawal氏・Akanksha Sharma氏)](https://www.uber.com/jp/ja/blog/ai-prototyping/) / 最終確認日: 2026-12-08

### Anthropic(米・AI開発企業、海外事例) — 対象業務: プロトタイプによる仕様検証・利用状況分析・開発者の声の収集
- **導入形態**: 内製(自社のClaude・Claude Cowork・Claude Codeと、エージェント実行基盤Claude Managed Agentsを利用)
- **段階**: 不明(Claude Managed Agents担当PMのJess Yan氏個人のワークフローとして公表)
- **やったこと**: 調査・壁打ちはClaude/Claude Coworkで行い、やることが固まったらClaude Codeで専用エージェントを作って任せる運用。社内データベースに問い合わせて利用状況の外れ値・傾向を抽出する分析エージェント、指定したドメインを横断検索して開発者の反応を集めて要約するエージェント、イベントや商談向けにデモを組み立てるエージェントを用意した。開発前のAPI仕様に対して実際にプロトタイプを組み、ドキュメント上では気付けない仕様の破綻を早期に見つけている
- **効果**: 数値公表なし(「午後のうちにプロトタイプからエージェントの稼働まで到達できる」「数週間かかる文書レビューより速い」という定性的な記述のみ。2026年4月時点、自社公表)
- **学べること**: 「読みやすい仕様書でも、実際に作ろうとした瞬間に破綻することがある」。仕様の検証手段として、AIで小さく作ってみる工程をPRDレビューの前に挟む発想が参考になる。ただしAIベンダー自身の社員による事例である点は割り引いて読む
- **出典**: [Claude Blog「Product management on the AI exponential」(2026年4月29日、Jess Yan氏)](https://claude.com/blog/product-management-on-the-ai-exponential) / 最終確認日: 2026-12-08

### Exa Enterprise AI(エクサウィザーズのグループ会社・法人向け生成AIサービス「エクサベース AI」) — 対象業務: 日報・開発チケット起票・調べもの
- **導入形態**: 汎用AIツール活用(Claude Code)
- **段階**: 不明(AI機能チーム担当PM個人の活用として公表)
- **やったこと**: Slack・Jira・Confluenceなどに散らばる情報源をClaude Codeに把握させ、日報・開発チケットの起票・調べものなど「手順が決まっていて毎日発生する作業」から任せ始めた。多国籍チームのため英語で書く必要があるチケットの表現・翻訳の負担を減らしたほか、前提情報はプロジェクト用フォルダやSkills(手順書ファイル)に保存して毎回プロンプトを書かない構成にした。戦略や優先度の判断はAIに任せていないと明記
- **効果**: 数値公表なし(2026年10月時点、自社メディアでの公表)
- **学べること**: 「失敗したら、会話ではなくルールに戻す」。AIの出力がずれたらチャットで直すのではなく、ルールファイル側を書き換えて再発を防ぐ運用は、PdMに限らずAIを毎日使う職種全般に持ち帰れる
- **出典**: [AI新聞(エクサウィザーズ)「PdMがAIを『自分専属の秘書』に(前編)」(2026年10月27日)](https://exawizards.com/column/ai-case/aidrivendays_0013/) / 最終確認日: 2026-12-08

## 実務での使い方

### ツール横断の対応付け(2026年8月時点)

| PdMの業務 | 汎用チャットAI(ChatGPT/Claude/Gemini) | PdM特化ツール |
|---|---|---|
| フィードバックのテーマ抽出 | 貼り付けた逐語録・レビューをその場で要約 | **Dovetail**の「Magic AI」: 蓄積したインタビュー・調査データを横断してテーマ検出・感情分析・ハイライト抽出を自動化。Professionalプラン以上で利用可能。公式サイトは正確な料金を公開しておらず、外部レビューでは1エディター月29〜49ドル程度(年払い、幅がある)と報告されている。少人数向けの無料プランあり |
| PRD・機能仕様の下書き | ChatGPTの「Projects」・Claudeの「Projects」・Geminiの「Gems」に過去のPRDや製品コンテキストを読み込ませて生成 | **Productboard**の「Spark」: 紐づけ済みの顧客フィードバックを参照しながら機能仕様のドラフト・課題文の要約を生成。単一プラン「Spark」1名月15ドル(年払い)〜19ドル(月払い)で、AI利用はクレジット制(月250クレジット/人、ワークスペース全体でプールされ人数分合算。1件のPRD作成に85〜95クレジット程度を消費) |
| PRD作成に特化した軽量ツール | (該当ツールなし。汎用チャットAIで代替) | **ChatPRD**: PRD・ユーザーストーリー・OKRの生成とCPO視点でのAIレビューに特化したPM向けコパイロット。無料プランあり、個人有料は月15ドル〜、チームプランは1シート月29ドル(年払いなら年349ドル)。Notion・Slack・Linear・Confluence・GitHub等と連携可能 |
| ロードマップ・優先順位付け | 壁打ち・スコアリング案の相談 | **Aha!**のAIアシスタント「Elle」: アイデア・顧客要望とロードマップを横断してリリースノート案や優先順位の提案を生成。Discoveryプラン月39ドル/Roadmapsプラン月59ドル(いずれも1名・年払い)で、AI利用は共有クレジット制 |
| PRD・仕様書のドキュメント管理 | 汎用AIで下書きを作り、社内ドキュメントツールに転記 | **Notion AI**: ワークスペース内のPRDテンプレートに直接AIで加筆・要約を生成する「Notion Agent」等がBusinessプラン(1名月20ドル、年払い。月払いは24ドル)に標準搭載。旧来の月10ドルの単体AIアドオンは2025年5月に新規販売を終了しており、Free/Plusプランはワークスペース全体で生涯20回までの無料AI応答に限定される点に注意。2026年5月からは「Custom Agents」機能がBusiness/Enterpriseに追加費用として従量課金(1,000クレジットあたり10ドル)される |
| Jira/Linearチケットの下書き・分解 | 汎用AIで下書きし手動でJira/Linearに転記 | **Atlassian Intelligence**(2025年以降、上位のエージェント機能を含めて「Rovo」ブランドに統合されつつある): 自然文からJQL(Jira Query Language)への変換、大きなエピックをユーザーストーリーに分解する「AI Work Breakdown」、長いチケットの要約機能。基本のAI機能はJira Standardプラン(1名月7.91ドル程度、年払い)から月間25クレジット/人が付与され、Premiumプラン(1名月14.54ドル程度)では70クレジット/人、Enterpriseでは150クレジット/人に拡大する(2026年8月時点、追加のライセンス費用は不要) |

判断の目安は前掲の「使いどころ・使い分け」の表の通り、継続的に大量のデータを扱うかどうかである。立ち上げ期のチームやフィードバック件数がまだ少ないチームは、まず汎用チャットAIで運用してみて、件数が増えて手作業が追いつかなくなった段階で専用ツールの導入を検討すればよい。

## 注意点・よくある誤解

- **競合機能比較表の情報は必ず一次情報で裏取りする**: 競合の機能・料金は変更頻度が高く、AIの学習データは常に最新とは限らない。特に「競合が◯◯機能を持っている」という記述は、AIが古い情報や別製品の情報と混同して生成することがある(ハルシネーションの詳細は[ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)を参照)。重要な意思決定に使う比較表は、公式サイト・料金ページのスクリーンショットや直接確認したURLを添えて社内共有する。
- **フィードバックのテーマ抽出は「声の大きさ」に引っ張られやすい**: AIによるテーマ抽出は、入力したテキストの中で頻出する表現に反応しやすいため、たまたま同じ言い回しで書かれた少数の意見を「多数派の要望」であるかのように集約してしまうことがある。件数・出典を必ず出力させ、実際に元データに戻って確認する運用にする。
- **AIが生成した受け入れ基準・見積もりをそのまま鵜呑みにしない**: ユーザーストーリーの受け入れ基準の下書きは有用だが、技術的な実現可能性や工数の判断はエンジニアの領域であり、AIに代替させるべきではない。プロンプトで「技術的な実現方法には踏み込まない」と明示し、エンジニアとの認識齟齬を防ぐ。
- **未リリースのロードマップ・非公開の顧客データを無料プランの汎用AIに入力しない**: ロードマップや価格戦略、顧客の個人情報を含むフィードバックデータは機密性が高い。学習利用のポリシーが契約によって異なるため、法人向けプラン(学習への非利用が原則の契約)を使うか、社内承認済みのPdM専用ツールを使う(詳細は[生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)を参照)。
- **A/Bテストの統計判断はAIに任せきりにしない**: サンプルサイズ・有意水準の概算はAIに出させても構わないが、実際のテスト設計・結果の統計的な解釈は、必ずデータアナリストや統計の知識を持つ担当者が確認する。表形式のデータをAIに読ませて分析する際の一般的な注意点は[AIが扱いやすいデータ形式](../part07-data-analysis/ai-friendly-data-formats.md)も参照。
- **エージェント型AI機能の自律的な提案を最終決定として扱わない**: 2026年に入り、フィードバックの自動トリアージやロードマップ調整案を自律的に生成する機能を持つツールが増えている。これらはあくまで一次案・叩き台であり、優先順位づけや仕様の最終決定権は人間のPdMが持つことを社内ルールとして明確にしておく。
- **ベンダー公表の導入事例は「効果の大きさ」の参考値であり、自社にそのまま当てはまるとは限らない**: 前掲の導入事例カタログの数値(PRD作成時間の削減率など)は、いずれもツールベンダー自身が選んだ顧客の声であり、業務内容・組織規模・既存のドキュメント文化によって効果は変わる。導入検討時は「同じ削減率が出る」と期待しすぎず、まず小規模に試して自社での効果を測定する。

## 最初の一歩

直近1〜2週間分のユーザーレビューやサポートチケットを1つのテキストにまとめ、プロンプト例1のテーマ抽出プロンプトで要約させてみる。出てきたテーマのうち件数が多いものを1つ選び、元データに戻って本当にその件数だけの声があったかを確認する。

## 関連トピック

- [企画職における生成AI活用](./planning-ai-use-cases.md)
- [生成AIによる文章作成・編集の実務活用](../part12-business-practice/ai-writing-and-editing.md)
- [AIが扱いやすいデータ形式](../part07-data-analysis/ai-friendly-data-formats.md)
- [生成AIによる情報収集・リサーチの実務活用(Deep Research機能)](../part12-business-practice/ai-research-and-information-gathering.md)
- [ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-08: 導入事例カタログにUber・Anthropic・Exa Enterprise AIの3件を追加
- **内容**: PdM自身が自社で公表した事例として、Uber(AIプロトタイピングで合意形成・MVP定義、2時間の試作で4週間分の議論が前進・ハッカソン応募の約40%が利用)、Anthropic(Claude Managed Agents担当PMによるプロトタイプでの仕様検証と分析・開発者の声収集エージェント、数値公表なし)、Exa Enterprise AI(Claude Codeで日報・英語チケット起票・調べものを支援、数値公表なし)の3件を追加し、カタログ冒頭の説明を更新
- **出典**: [Uber Blog「AI Prototyping」](https://www.uber.com/jp/ja/blog/ai-prototyping/)、[Claude Blog「Product management on the AI exponential」](https://claude.com/blog/product-management-on-the-ai-exponential)、[AI新聞(エクサウィザーズ)「PdMがAIを『自分専属の秘書』に(前編)」](https://exawizards.com/column/ai-case/aidrivendays_0013/)

### 2026-09-27: 導入事例カタログを新設し、LaunchDarkly・Autodesk・CallRail・BigChangeの4社の事例を追加
- **内容**: `templates/case-card.md` の書式で「導入事例カタログ」節を新設した。ChatPRD公式カスタマー事例から、実名PdM本人(役職明記)によるPRD・社内資料作成の活用例としてLaunchDarkly(Tim Cook氏、PRD作成時間を約50%削減)・Autodesk(Eric Sarault氏、PRD初稿作成を時間単位から分単位に短縮)・CallRail(Jason Tatum氏、資料作成時間を約90%削減)の3社、Productboard公式カスタマー事例からBigChange(Andy Knight氏・Charlie Thacker氏、プロダクトブリーフ作成を週単位から時間単位に短縮)の1社、計4社の事例を追加した。いずれもベンダー公表のため、ベンダー選定バイアスがある旨を「注意点」に追記した
- **出典**: [ChatPRD Customers](https://www.chatprd.ai/customers)、[BigChange | Productboard Customer Story](https://www.productboard.com/customers/bigchange/)

### 2026-08-11: ツール料金・機能とPdMのAI活用統計を最新化
- **内容**: Productboard Spark・Dovetail Magic AI・Notion AI・Atlassian Intelligenceの料金体系の変更(Notion AIはBusinessプラン標準搭載へ移行、単体アドオンは2025年5月に新規販売終了。Atlassian IntelligenceはRovoブランドへ統合されクレジット制の上限がStandard/Premium/Enterpriseで25/70/150に)を反映。PRD特化ツール「ChatPRD」とロードマップ特化ツール「Aha!(AIアシスタント Elle)」を新たにツール横断の対応表・使い分け表に追加。IdeaPlan「State of Product Management 2026」の統計(週次AI利用率73%、用途別利用率)を「仕組み・背景」に追記し、フィードバック自動トリアージ等の「エージェント型」機能の台頭と、最終判断は人間のPdMが持つべき旨を注意点に追加
- **出典**: [Spark pricing and billing FAQ – Productboard Support](https://support.productboard.com/hc/en-us/articles/48438638045459-Spark-pricing-and-billing-FAQ)、[Productboard Plans & Pricing](https://www.productboard.com/pricing/)、[Dovetail pricing plans explained: what you actually pay in 2026 | CleverX](https://cleverx.com/blog/dovetail-pricing-plans-explained/)、[Notion AI Pricing 2026: Bundled in Business at $15/user/month | CostBench](https://costbench.com/software/ai-productivity/notion-ai/)、[Notion AI Pricing 2026: Plans, Cost & Add-On Status | FelloAI](https://felloai.com/notion-ai-pricing/)、[Atlassian Intelligence cost breakdown: Complete 2026 pricing guide | eesel AI](https://www.eesel.ai/blog/atlassian-intelligence-cost-breakdown)、[Rovo usage allowance | Atlassian Support](https://support.atlassian.com/rovo/docs/rovo-usage-limits/)、[Atlassian Intelligence and Rovo pricing explained | eesel AI](https://www.eesel.ai/blog/atlassian-intelligence-and-rovo-pricing-explained)、[Jira Pricing 2026: Standard $7.91, Premium $14.54 | Automation Atlas](https://automationatlas.io/answers/jira-pricing-explained-2026/)、[ChatPRD Review (2026): Pricing & Alternatives | Stork.AI](https://www.stork.ai/en/chatprd)、[Aha! Roadmaps pricing details](https://www.aha.io/roadmaps/pricing)、[AI Adoption in Product Management: What the 2026 Data Shows | IdeaPlan](https://www.ideaplan.io/blog/ai-adoption-product-management-2026-data)、[AI for Product Managers: Ultimate 2026 Guide to AI-Powered PM | ChatPRD](https://www.chatprd.ai/learn/ai-for-product-managers)

### 2026-07-15: 初版執筆
- **内容**: プロダクトマネージャー(PdM)職を「既存プロダクトの仕様・バックログ・ロードマップ実行責任者」と定義し企画職と切り分けた上で、フィードバック要約・PRDドラフト・ユーザーストーリー/受け入れ基準・競合機能比較・A/Bテスト仮説設計・ロードマップのナラティブ化の6種のコピペ用プロンプト例、汎用チャットAIとPdM専用ツール(Productboard Spark、Dovetail Magic AI、Atlassian Intelligence、Notion AI)の使い分け基準・料金・ツール横断の対応表を整理
- **出典**: [Productboard Plans & Pricing](https://www.productboard.com/pricing/)、[Productboard AI – Productboard Support](https://support.productboard.com/hc/en-us/articles/15113485128467-Productboard-AI)、[Productboard Pricing 2026 | Quackback](https://quackback.io/blog/productboard-pricing)、[Pricing | Dovetail](https://dovetail.com/pricing/)、[Dovetail pricing plans explained: what you actually pay in 2026 | CleverX](https://cleverx.com/blog/dovetail-pricing-plans-explained/)、[Atlassian Intelligence AI in Jira: A practical overview for 2026 | eesel AI](https://www.eesel.ai/blog/atlassian-intelligence-ai-in-jira)、[Jira Pricing 2026: Standard $7.91, Premium $14.54 | Automation Atlas](https://automationatlas.io/answers/jira-pricing-explained-2026/)、[Notion AI Complete Guide 2026 | AI Tools DevPro](https://aitoolsdevpro.com/ai-tools/notion-ai-guide/)、[ChatGPT vs Claude vs Gemini: Feature & Terminology Map (2026) - Bootstrap Creative](https://bootstrapcreative.com/chatgpt-vs-claude-vs-gemini-terminology/)、[プロダクトマネージャーのための「生成AIツール活用方法」8選を事例つきで紹介 | PM x LLM STUDIO](https://pm-ai-insights.com/pdm-aitool-ex/)、[AI時代、PdMの役割はどう変わる？ | Goodpatch Blog](https://goodpatch.com/blog/2026-06-pdm-vol1)
