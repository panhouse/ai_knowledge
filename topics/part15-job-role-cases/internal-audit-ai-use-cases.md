---
title: 内部監査職における生成AI活用事例
part: 15
chapter: 第7章 経理・財務・内部監査
tags: [内部監査, リスクベース監査, J-SOX, 内部統制, 継続的監査, 異常検知, 独立性, 客観性, ハルシネーション, 情報漏洩]
created: 2026-07-17
updated: 2026-11-27
---

# 内部監査職における生成AI活用事例

## これは何か

内部監査部門(社内の業務・内部統制が適切に機能しているかを独立した立場でチェックする「第三のディフェンスライン」)の担当者は、リスクアセスメントに基づく監査計画の立案、証憑(しょうひょう、取引の裏付けとなる書類・データ)のサンプリングとレビュー、関係者へのインタビュー記録の整理、監査報告書・発見事項(Finding)のドラフト作成、J-SOX(日本版SOX法、金融商品取引法に基づく内部統制報告制度)対応文書の作成といった「大量の資料を読み込み、正確に文章化する」業務に多くの時間を割いている。生成AIはこうした下読み・下書き作業を大きく速くできるが、内部監査には他の職種にはない固有の論点がある。**監査対象の業務部門が使っているのと同じAIベンダー・同じツールを内部監査自身が使うと、監査の独立性・客観性そのものが疑われかねない**という点である。本ページは、[経理・財務職における生成AI活用事例](finance-accounting-ai-use-cases.md)(日々の経理業務そのもの)や[法務職における生成AI活用事例](legal-ai-use-cases.md)(契約審査・法令調査)とは異なり、社内の業務・統制を独立してチェックする**内部監査という職種**が、監査業務そのもので生成AIをどう使うかに焦点を当てる。

## 仕組み・背景

内部監査でのAI活用には、性質の異なる2つの技術が関わっている。

- **生成AI(LLM)によるテキスト生成・要約**: 監査調書のフォーマットに沿った下書き、インタビュー記録の要約、監査基準や証憑ファイルを読み込ませた一次テスト結果・判断根拠の生成など。デロイト トーマツは、監査基準・証跡ファイルをAIに読み込ませ、テスト結果や判断根拠、証憑からの抜粋を自動生成する仕組みを紹介しており、実務担当者がレビューする前提で効率化・標準化・品質向上に使えるとしている。J-SOX領域では、業務システムの操作ログや既存文書から業務記述書・RCM(リスク・コントロール・マトリクス)・フローチャートのドラフトを自動生成し、監査人は判断・結論部分の編集に集中できるようにするサービス(デロイト トーマツ、PwCなど)が2024年以降相次いで立ち上がっている。
- **継続的監査(Continuous Auditing)・異常検知AI**: 取引ログ・会計データを抽出ベースのサンプリングではなく**全数(100%母集団)**にわたって分析し、パターンから外れる取引を機械学習でフラグ立てする技術。MindBridge AI Auditorのようなツールは、売上・経費・給与などの元帳データを継続的に分析し、不正・誤謬の兆候がある取引を自動的に抽出する。これは従来型の異常検知(機械学習)が中心だが、近年はDataSnipperのように、Excel上の台帳データと大量の証憑ファイルをAIエージェントが自動照合し、監査調書に根拠付きで転記する「生成AI×自動化」の統合も進んでいる。

これらのAIはいずれも「監査対象の業務がどう行われたか」を要約・整理・フラグ立てする一次処理を担うのであり、**その取引が本当に不正・誤謬にあたるか、統制が有効に機能しているかという最終的な監査判断は人間の監査人が行う**という前提は変わらない。

背景として、COSO(トレッドウェイ委員会支援組織、内部統制の代表的フレームワークを策定する団体)は2026年3月に「Achieving Effective Internal Control Over Generative AI」を公表し、生成AIの利用形態を「データ取込(ingestion)」「変換(transformation)」「記帳・計上(posting)」「オーケストレーション(orchestration)」「判断(judgment)」「モニタリング(monitoring)」「規制インテリジェンス(regulatory intelligence)」「人間とAIの相互作用(human-AI interaction)」の8類型に整理し、それぞれに対応する統制の考え方を示した。これは会社全体の生成AI利用を内部監査がどう評価するかの枠組みであると同時に、内部監査部門自身が生成AIを使う際にも参考になる。IIA(内部監査人協会)も「AI Auditing Framework」を提供し、組織のAI戦略・ガバナンス成熟度・AIリスクを評価する枠組みを整備している。

IIAの「グローバル内部監査基準™(Global Internal Audit Standards)」2024年版は、基準10.3で「テクノロジー」を人材・財務と並ぶ監査資源として位置づけ、内部監査部門が使用するテクノロジーを継続的に評価し、有効性・効率性を高める機会を追求することを求めている。つまり生成AI・継続的監査ツールの導入は「あれば便利な選択肢」ではなく、基準適合の観点からも継続的な検討が求められる事項になった。金融機関の内部監査部門にとっては、金融庁が2026年3月に公表した「AIディスカッションペーパー(第1.1版)」も監査計画・リスクアセスメントのインプットとして参考になる。130社超へのアンケートやAI官民フォーラムでの議論を踏まえた初期的な論点整理であり、直ちに対応を強制する規制文書ではないが、金融庁が今後の監督対話でどこに関心を寄せるかを網羅的に示している。

## 使いどころ・使い分け

内部監査の業務は、監査意見の信頼性に直結するため「AIに下読み・下書きを任せてよい範囲」と「監査人が最終判断すべき範囲」の線引きが特に重要になる。

| 活用シーン | AIが担う範囲 | 人が必ず担う範囲 |
|---|---|---|
| リスクベース監査計画の立案 | 過去の監査結果・インシデント・外部の業界リスク情報からのリスク候補の洗い出し | 監査資源の配分、監査範囲・優先順位の最終決定 |
| 証跡サンプリング・文書レビュー | 大量の証憑・契約書・システムログからの該当箇所抽出、チェックリストとの一次突合 | サンプル抽出方針の決定、例外事項の原因究明・重要性の判断 |
| インタビュー録音・議事録の要約 | 発言内容の要約、論点整理、フォローアップ事項のリストアップ | 非言語情報・言い淀みなどニュアンスの解釈、追加質問の要否判断 |
| 監査報告書・発見事項(Finding)のドラフト作成 | 定型フォーマットへの文章化、根拠資料の引用整理 | 発見事項の重要性(高・中・低)判定、是正勧告の妥当性確認、最終承認 |
| J-SOX/内部統制評価文書(業務記述書・RCM・フローチャート)の作成 | 既存文書・システムログからのドラフト生成 | 統制の実在性・整備状況・運用状況の評価、評価結論の確定 |
| 継続的監査・異常検知(取引ログの全数分析) | 100%母集団に対するパターン検出・外れ値のフラグ立て | フラグの原因調査、不正・誤謬の該当性の最終判断 |
| 規程・法令とのクロスリファレンス | 関連条文・社内規程の該当箇所の一次照合 | 解釈の妥当性確認、準拠性の最終判断 |

判断基準は他職種と同様「このAI出力を鵜呑みにして監査意見を出したら、誰にどんな損害が出るか」だが、内部監査ではもう一つ**「そのAIツール・ベンダーは、監査対象の業務部門自身が使っているものと同じか」**という軸を必ず加える。同じベンダー・同じツールを使うと、①AIの処理ロジックに監査対象部門の業務慣行があらかじめ組み込まれている可能性、②ベンダーとの契約・データ関係が監査対象部門側の意思決定に影響される可能性、の2点で独立性・客観性(IIAグローバル内部監査基準1100「独立性と客観性」が要求する要件)が脅かされ得る。この論点は「使いどころ・使い分け」の判断に先立って確認すべき前提条件であり、詳細は下記「注意点」で扱う。

## 実務での使い方

### 1. リスクベース監査計画のドラフト作成

出てきた優先順位案は監査役会・監査委員会への説明資料の下地として使い、実際の監査資源配分・監査範囲の最終決定は監査部門長が行う。

### 2. 証跡サンプリング・文書レビュー支援

大量の契約書・請求書・稟議書から、社内基準やチェックリストと照らして例外・逸脱がありそうな箇所を一次スクリーニングさせる。

### 5. J-SOX・内部統制評価文書の作成支援

既存の業務マニュアルやシステムの操作ログから、業務記述書・RCM(リスク・コントロール・マトリクス)のドラフトを作らせる。デロイト トーマツやPwCは、この工程にRAG(検索拡張生成、社内文書を検索してから回答させる方式)を組み込んだ生成AI導入支援サービスを提供しており、監査人は生成された下書きの判断・結論部分の確認に集中できるとしている。

出力はあくまで一次ドラフトであり、統制の実在性・整備状況・運用状況の評価(デザイン評価・運用評価)は監査人が実際の証跡確認を経て確定させる。

### 6. 継続的監査・異常検知ツールの活用

サンプリング(母集団の一部を抽出して調べる方式)ではなく、取引ログの全数を継続的に分析して外れ値を検出する専用ツールも実務に定着しつつある。MindBridge AI Auditorは売上・経費・給与・仕入先取引などの元帳データを継続的・自動的に分析し、リスクの高い取引や不正の兆候をスコアリングして抽出する。DataSnipperはExcel上の台帳データと証憑ファイル(請求書・契約書等)をAIエージェントが自動照合し、根拠となるエビデンスへのリンク付きで監査調書に転記する機能を持つ。2026年には「Excel Agents」「Disclosure Agents」という、目的を指示するだけで文書照合・開示チェックの手続を実行するAIエージェント機能をMicrosoftとの協業(Azure OpenAI基盤)で追加し、単なる「照合の記録」から「手続そのものの一部実行」へ踏み出している(実行結果は必ず人がレビューする前提)。いずれも「フラグが立った取引=不正」ではなく、**フラグは調査の出発点であり、原因調査と最終判断は監査人が行う**という位置づけで運用する。

会計監査(外部監査)側でも、生成AIによる証憑突合の自動化が実務段階に入っている。EY新日本有限責任監査法人は2025年2月からのパイロットを経て2026年1月に生成AI組み込みの書類解析システム「Document Intelligence Platform」を本格稼働させ、全被監査先3,805社の監査で証憑の読取・会計データとの突合・調書作成を一貫処理できるようにした。独自の画像解析AIが証憑の不自然な加工の兆候を検知するとアラートを出す仕組みも持つ。KPMGは2026年夏から、複数のAIエージェントを統括して資産評価・収益プロセステストなどの監査手続を自律的に実行させる「オーケストレーションエージェント」の試験運用を開始しており、COSOが整理した8類型のうち「オーケストレーション」に相当する動きが実務化し始めている。これらは監査法人自身の会計監査ツールであり内部監査部門が直接契約するものではないが、証憑突合・異常検知AIの実装水準の参考になる。

### 7. 国内企業の内部監査AIエージェント活用事例(2026年時点)

自社の内部監査部門が生成AIをどう業務に組み込んでいるかの公開事例も増えている。

- **コインチェック**: 内部監査室が生成AIエージェントを内製実装し、監査観点の抽出から監査報告書の作成までの6つの監査フェーズに適用している。方針は「監査を自動化する」ことではなく「監査人の能力を拡張(augmentation)する」ことに置き、生成AIの活用で生まれた時間を職業的懐疑心(professional skepticism、証拠を鵜呑みにせず疑いの目を持つ姿勢)の強化に再投資し、偽陰性(本来検出すべき問題を見逃すこと)の削減と監査範囲の網羅性向上を課題としている。
- **Visional(ビジョナル、ビズリーチ等を運営)**: 内部監査室が計画・調査・分析・報告という監査プロセス全体に生成AIを組み込む「AI駆動型監査」を実践している。機密情報の取り扱い方針、AI出力結果の検証手順、最終判断は必ず人間が行うことを明文化した内部AI利用ガイドラインを整備し、社外にも公開している。自社で内部監査向けのAI利用ルールを作る際のひな形として参考にできる。

いずれの事例も、生成AIに監査意見や最終判断そのものを委ねず、下読み・下書き・パターン検出を担わせて専門的判断は監査人に残すという設計思想は、本ページの他の実務例と共通する。

### ツール横断の対応付けと料金の目安(2026年8月時点)

| 用途 | 主なツール | 特徴・料金の目安 |
|---|---|---|
| 監査報告書・要約・議事録のドラフト作成 | ChatGPT / Claude / Gemini(汎用AI) | 法人向けプラン(学習への非利用が標準)での利用が前提。監査調書に転記する前に必ず人が確認 |
| 監査エビデンスの抽出・台帳との自動照合 | DataSnipper | Excelネイティブのプラットフォーム。Start/Accelerate/Elevateの3プラン構成で、AIエージェント(Excel Agents・Disclosure Agents)は上位プランで利用可能。料金は1ユーザーあたり月額$64程度〜(年間契約では€350〜850/ユーザー相当という調査もあり、個別見積りが基本)。Deloitte・EY・KPMG・PwC・BDOなど85カ国60万人超の専門家が利用 |
| 継続的監査・異常検知(取引データの全数分析) | MindBridge AI Auditor | 元帳データを継続的に分析し、リスクスコアの高い取引を自動抽出。料金は個別見積り制 |
| 監査ワークフロー・GRC(ガバナンス・リスク・コンプライアンス)管理 | AuditBoard / Resolver / Workiva | 監査計画・テスト・是正管理を一元化するプラットフォーム。トレーサビリティ(証跡の追跡可能性)を重視した設計。料金は個別見積り制 |
| J-SOX文書化支援(RAGベースの下書き生成) | デロイト トーマツ・PwC等の生成AI導入支援サービス | 個別コンサルティング契約。業務記述書・RCM・フローチャートのドラフト生成、監査調書フォーマットへの自動流し込みを支援 |

判断基準は「その業務が監査基盤(GRCシステム・監査調書管理)への組み込みを必要とするか」。継続的モニタリングや監査証跡の一元管理を求める場合は専用ツール(DataSnipper・MindBridge・AuditBoard等)、単発の報告書ドラフト・要約には汎用AIチャットで十分なことが多い。

## 導入事例カタログ

内部監査部門が自部門の業務に生成AIを組み込んだ実名事例を、共通カード書式で集める(2026年11月時点)。上の「7. 国内企業の内部監査AIエージェント活用事例」で触れたコインチェック・Visionalとは重複しない6件を収録した。国内の内部監査部門で効果を数値で公表している事例はまだ確認できていない。海外事例の数値は、本番運用の値(Bradesco)と見込み値・計画値(Ally Financial・Uniperなど)が混在するため、各カードの注記を確認してほしい。

### NEC(電機・ITサービス大手、グループ約11万人) — 対象業務: 監査の実査(ヒアリング)から報告書作成まで
- **導入形態**: 内製(グループ全体で進める社内AI変革「AX」の一環として、監査部門が実査〜レポート作成支援のAI機能を導入。使用LLMの記載なし)
- **段階**: 部門展開(2026年3月17日公開の自社動画で、監査の実査からレポート作成業務へのAI導入を進めていると紹介)
- **やったこと**: 現場ヒアリングで話した内容をAIが要約し、総括の案を3パターンほど返す。監査人が議事メモ取りに追われていた時間を減らし、その場でしかできない疑問点の深掘り(質問)に集中できるようにする狙い。将来的には事後発見型から、不正を発生させない「予防型監査」への移行を目指すとしている
- **効果**: 数値公表なし(2026年3月時点の自社公表。担当者のコメントは期待効果にとどまる)
- **学べること**: 「AIが記録と総括案を作り、人は質問に集中する」という役割分担は、被監査部門の負担感を減らし監査部門を「頼られるアドバイザー」に変えるという目的とセットで設計されている
- **出典**: [NEC Online TV「頼られる監査部門」を目指して(2026年3月17日)](https://jpn.nec.com/ad/onlinetv/ax-challenge-audit-ai.html) / 最終確認日: 2026-11-11

### Ally Financial(米国のデジタル銀行、海外事例) — 対象業務: 監査計画・スコーピング(リスク・コントロール・マトリクスの起案)
- **導入形態**: 内製(内部監査部門がテクノロジー部門と共同で生成AIアプリを開発。基盤LLMの名称は非公表)
- **段階**: PoC(2024年10月24日の自社テックブログでパイロットの結果として公表)
- **やったこと**: 監査プロジェクトの基本情報を入力すると、想定リスク・期待されるコントロール・推奨テスト手続を含むリスク・コントロール・マトリクス(RACM、リスクと統制の対応表)の下書きを数分で生成する。手作業では最大2週間かかっていた作業で、下書きは監査人が確認・修正し、さらに経営側がレビューする。顧客情報など機微データを扱わない計画段階を最初の適用先に選んだ
- **効果**: 1監査あたり60時間超、年間約2,400時間の削減を「見込む」(2024年10月・自社公表)。パイロット段階の推計で、本番展開後の実績値ではない。生成されたRACMの75%超を監査チームが「Good」または「Great」と評価
- **学べること**: 最初のユースケースに「機微データを含まず、下書きの良し悪しを監査人が評価しやすい計画段階」を選び、生成物の品質を監査チームの評価で測ってから広げる進め方は、内部監査でのAI導入の入り口として再現しやすい
- **出典**: [Ally Tech Blog「Auditors are innovators」(2024年10月24日)](https://www.ally.com/tech/auditors-are-innovators-using-ai-to-realize-the-future-of-audit/) / 最終確認日: 2026-11-11

### The Exeter(英国の健康・生命保険共済、海外事例) — 対象業務: 監査計画の情報収集・調書の要約
- **導入形態**: 汎用チャットAI活用(Microsoft Copilot(Copilot Proライセンス)上でAIエージェント「I.A.I.N.」を構築)
- **段階**: 部門展開(見習いを含む3人の内部監査チームで運用。2025年に英国内部監査人協会(Chartered IIA)のInternal Audit Innovation賞を受賞)
- **やったこと**: 監査計画を支える情報収集、関連データの計画への反映漏れ確認、ワーキングペーパー(監査調書)の所見要約、報告書の表現が監査目的や社風に合っているかの確認に使う。内部統制を正しく拾えない、PDFの中身を読めないといった不具合もあり、試行錯誤で作り込んだ
- **効果**: 2024年度の監査計画で80日分の削減を「計画」し、浮いた工数をフォローアップ監査やデータ分析監査に再投資したとされる(Chartered IIAの記事・第三者取材。実績値として検証されたものではない)。ツール費用は25ポンド(人件費は含まない)
- **学べること**: 少人数の監査部門でも、既存のCopilotライセンスの範囲でエージェントを組めば低コストで始められる。削減した時間を「監査範囲の拡大」に回すと最初から決めておくと、効率化が監査品質の向上につながる
- **出典**: [Chartered IIA「Small team, huge value」](https://charterediia.org/content-hub/articles/small-team-huge-value/) / 最終確認日: 2026-11-11

### マツダ(自動車メーカー、グローバル監査部) — 対象業務: 内部監査プロセス全般のAIエージェント化
- **導入形態**: 内製・パートナー活用(プロティビティと共同で実施。日本マイクロソフトが技術協力し、Microsoft Azure上にAIエージェント群とオーケストレーションシステムを構築)
- **段階**: PoC(2025年12月22日〜2026年5月末の予定。成果の公表は2026年11月時点で確認できていない)
- **やったこと**: 従来の内部監査プロセス全般をカバーする複数のシナリオごとにAIエージェント群を開発し、外部システムとの連携も含めてタスクを自動実行させるオーケストレーション(複数システムを連携させて作業を自動化する仕組み)を構築する。マツダ側は要件検討、自社IT環境での実効性検証、将来の監査業務と人材像の検討を担う
- **効果**: 数値公表なし(2025年12月22日・ベンダー〈プロティビティ〉公表。PoC開始時点の発表)
- **学べること**: 個別作業の効率化にとどめず、「生成AIで単なる効率化を超え、統制面での提言を可能にする基盤を作る」と目的を置き、将来の監査人材像まで検証範囲に入れている
- **出典**: [プロティビティ プレスリリース(2025年12月22日)](https://www.protiviti.com/jp-jp/press-release-december-22-2025) / 最終確認日: 2026-11-27

### Banco Bradesco(ブラジルの大手銀行、海外事例) — 対象業務: 監査計画・報告書作成・校正・根本原因分析
- **導入形態**: 内製(内部監査部門〈Global Internal Audit〉が、Azure OpenAIでAIアシスタント「AILA」を自ら構築。IT経験のない監査人が作った)
- **段階**: 部門展開(内部監査部門で本番稼働。2025年6月公表)
- **やったこと**: AILAでデータ分析、規制の比較、リスクの洗い出し、定型作業の自動化を行い、構造化したプロンプトで根本原因分析を支援。監査計画・報告書作成・校正にも使い、プロンプトのノウハウはチーム内で共有している
- **効果**: 計画フェーズの所要時間65%削減、報告フェーズで55%の効率化、根本原因分析の所要時間20%削減、校正を含むワークフロー全体で50%の効率化(2025年6月24日時点・ベンダー〈Microsoft〉の顧客事例。本番稼働後の値として紹介)
- **学べること**: 監査人自身がアシスタントを作り、プロンプトをチームの資産として共有すると、計画と報告の両フェーズで効果が出る。フェーズ別に効果を測っている点も参考になる
- **出典**: [Microsoft Customer Stories(2025年6月24日)](https://www.microsoft.com/en/customers/story/24561-bradesco-bank-azure-openai) / 最終確認日: 2026-11-27

### Uniper(ドイツのエネルギー大手、海外事例) — 対象業務: 監査準備・フィールドワーク(実地調査)・監査報告
- **導入形態**: 汎用チャットAI活用(ChatGPT)
- **段階**: 部門展開(内部監査部門が監査準備・フィールドワーク・監査報告の一部にChatGPTを組み込み済みと学術論文で報告)
- **やったこと**: 内部監査部門が監査の各段階にChatGPTを組み込み、そのメリット・課題・リスクと初期の利用ルールを、大学研究者と同社の監査担当者が共著の論文にまとめた
- **効果**: 初期テストで、プロセスにより50〜80%の効率向上を見込む(2024年・学術誌『Accounting Horizons』掲載論文。共著者に同社の監査担当者を含む。初期テストにもとづく見込み値で、本番運用の実績ではない)
- **学べること**: 監査の段階ごとに使いどころを決め、効果の見積もりと利用ルールづくりを並行して進めている。外部研究者と組んで記録を残すと、社内外への説明材料になる
- **出典**: [BYU ScholarsArchive「Leveraging ChatGPT for Enhancing the Internal Audit Process – A Real-World Example from a Large Multinational Company」(Accounting Horizons、2024年)](https://scholarsarchive.byu.edu/facpub/8246) / 最終確認日: 2026-11-27

### 事例から見える傾向
- **入口は「計画」と「報告書」**: Ally Financial・The Exeter・Bradesco・Uniperのいずれも、監査計画の情報収集と報告書・調書の作成から使い始めている。監査意見そのものはAIに委ねていない
- **監査人自身が作る**: NEC・Bradesco・コインチェックのように、内部監査部門がプロンプトやアシスタントを自ら作り込む例が多い。業務を知る監査人が作ることが精度の鍵になっている
- **次の段階はエージェント化**: マツダのように監査プロセス全体をAIエージェントで組み直すPoCが国内でも始まった。国内では効果の数値公表はまだなく、成果の公表を待つ段階

## 注意点・よくある誤解

- **監査対象の業務部門と同じAIベンダー・同じツールを使うと、独立性・客観性が疑われる**: IIAグローバル内部監査基準1100は、内部監査活動が独立して業務を遂行できることと、監査人が客観的であることを求めている。監査対象の業務部門が日常業務で使っているAIツール・ベンダーを内部監査自身がそのまま使うと、①AIの処理結果に監査対象部門の業務慣行があらかじめ反映されている可能性、②ベンダーとの契約・データ提供関係が監査対象部門側の意向に影響される可能性、の2点で独立性の毀損が疑われる。第三者機関の解説でも、第三者AIベンダーの利用そのものを内部監査が評価すべきリスク領域(モデルリスク・データ漏えい・バイアス・シャドーAIなど)として位置づけている。実務上は、監査対象部門と別のツール・別の契約・別の環境を使う、または少なくとも利用実態と利益相反の有無を監査委員会・監査役会に開示することが望ましい。加えて内部監査は「第三のディフェンスライン」として、会社全体のAIガバナンスの意思決定に関与しつつ、AIシステム・導入プロダクトそのものの監査・コンプライアンス確認も担う立場にあるため、自部門のAI利用ルールと会社全体のAIガバナンス評価の視点を混同しないよう線引きしておく。
- **AIのアルゴリズムによる判定を無批判に受け入れることも客観性を損なう**: 「AIが異常なしと判定したから統制は有効」「AIがフラグを立てたから不正」と機械的に結論づけるのは、監査人自身の批判的評価(critical evaluation)を放棄することになり、客観性の観点から問題がある。異常検知のフラグ・生成AIの一次判断は、必ず監査人が独立して裏取り・原因調査を行った上で監査意見に反映する。
- **ハルシネーション(もっともらしい誤情報を生成する現象)のリスクは監査結論の信頼性に直結する**: 存在しない規程条文を引用したり、証憑に記載のない事実を「発見事項」として断定的に書いてしまうことがある。プロンプトで「記載のない情報を推測で断定しない」ことに加え、**「確信が持てない場合、情報が不足している場合は、無理に結論を出さず『わかりません』『追加確認が必要』と回答すること」**を明記すると、断定的な誤情報の混入をさらに減らせる。AIが生成した発見事項・原因分析は必ず一次証憑(契約書・システムログ・ヒアリング記録)と突き合わせて確認する。詳細は[ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)を参照。
- **監査証跡には機密性の高い情報が集中しやすい**: 内部通報の詳細、未公表の決算情報、人事上の懲戒案件、取引先の機密情報など、他部門以上に機微な情報を扱う。無料プランの汎用AIに入力すると学習データとして利用される規約になっている場合があるため、法人向けプラン(学習への非利用がデフォルト)の利用、社外秘データのマスキングなど、[生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)に沿った運用を徹底する。
- **「継続的監査で全数分析ができる」=「サンプリングの手間がなくなる」ではない**: 全数分析ツールは異常の「候補」を大量に洗い出せるが、フラグの多くは偽陽性(実際には問題のない正常な取引)であり、原因調査・重要性判断という監査人の作業自体は残る。母集団カバレッジの向上と、監査人の実作業負荷の軽減は別の話として捉える。
- **AIによるJ-SOX文書ドラフトは「整備状況の記録」であり「評価結論」ではない**: 業務記述書・RCMのドラフトが自動生成されても、統制が実際に整備され有効に運用されているかの評価(デザイン評価・運用評価)は、証跡確認・現場ウォークスルーを経て監査人が確定させる必要がある。

## 最初の一歩

直近で実施した(または予定している)監査手続のうち、ヒアリング記録の要約、または監査発見事項のドラフト作成のいずれか1件を選び、匿名化・仮の内容に置き換えたサンプルで試し、AIの出力と自分が本来まとめる内容を見比べて、断定的すぎる記述や抜け漏れがないかを確認してみる(社外秘の実データはそのまま入力しないこと)。

## 関連トピック

- [経理・財務職における生成AI活用事例](finance-accounting-ai-use-cases.md)
- [法務職における生成AI活用事例](legal-ai-use-cases.md)
- [Human in the Loop(人間参加型)の業務設計](../part12-business-practice/human-in-the-loop-basics.md)
- [生成AIに向く業務・向かない業務の切り分け](../part12-business-practice/ai-task-suitability.md)
- [ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-11-27: 導入事例カタログにマツダ・Banco Bradesco・Uniperの3件を追加
- **内容**: マツダ(プロティビティ・日本マイクロソフトと内部監査のAIエージェント化PoC、数値公表なし)・Banco Bradesco(海外、内製アシスタントAILAで計画65%削減など)・Uniper(海外、ChatGPTで50〜80%の効率向上を見込む)を追加し、「事例から見える傾向」を新設。カタログ冒頭の数値の性質に関する注記を修正
- **出典**: [プロティビティ](https://www.protiviti.com/jp-jp/press-release-december-22-2025)、[Microsoft Customer Stories](https://www.microsoft.com/en/customers/story/24561-bradesco-bank-azure-openai)、[BYU ScholarsArchive](https://scholarsarchive.byu.edu/facpub/8246)

### 2026-11-11: 導入事例カタログを新設(NEC・Ally Financial・The Exeter)
- **内容**: 共通カード書式の「導入事例カタログ」節を新設し、NEC監査部門の実査〜報告書作成支援AI、Ally Financialの監査計画(RACM起案)向け生成AIパイロット、The ExeterのCopilotベース監査エージェントの3件を追加。国内事例は数値公表なし、海外2件の数値は見込み値・計画値と明記
- **出典**: [NEC Online TV](https://jpn.nec.com/ad/onlinetv/ax-challenge-audit-ai.html) / [Ally Tech Blog](https://www.ally.com/tech/auditors-are-innovators-using-ai-to-realize-the-future-of-audit/) / [Chartered IIA](https://charterediia.org/content-hub/articles/small-team-huge-value/)

### 2026-08-12: 国内企業の内部監査AI活用事例とIIA基準10.3・金融庁AIディスカッションペーパーを追加、ハルシネーション対策を強化
- **内容**: 「仕組み・背景」にIIAグローバル内部監査基準10.3(テクノロジーを監査資源として継続評価する要件)と金融庁「AIディスカッションペーパー(第1.1版、2026年3月)」を追加。「実務での使い方」に国内企業(コインチェック・Visional)の内部監査AIエージェント活用事例、および会計監査側の参考例(EY新日本のDocument Intelligence Platform全社展開、KPMG Claraのオーケストレーションエージェント試験運用)を追加。DataSnipperの2026年新機能(Excel Agents・Disclosure Agents)と料金情報を更新。「注意点」でハルシネーション対策の具体的なプロンプト文言と、内部監査の第三のディフェンスラインとしての役割を補強
- **出典**: [『内部監査×生成AIエージェント』内製実装で監査人の能力を拡張した事例 | コインチェック株式会社](https://note.coincheck.com/n/n2a2c056fac7f)、[AIエージェント時代の内部監査を考える | All Visional](https://blog.visional.inc/n/n16d04d3b9b4a)、[生成AIの活用を通して、内部監査の新しい可能性を追求する | All Visional](https://blog.visional.inc/n/ne266aabeb3c4)、[内部監査がAIリスクを統制しコンプライアンスを促進する方法 | EY Japan](https://www.ey.com/ja_jp/insights/ai/how-internal-audit-can-adapt-to-ai)、[EY新日本、生成AIを活用したシステムを本格運用 監査品質の向上に向けて、全被監査先3,805社に対象を拡大 | EY Japan](https://www.ey.com/ja_jp/newsroom/2026/01/ey-japan-news-release-2026-01-28-02)、[EY新日本監査法人、取引記録照合に生成AI活用 監査の効率や品質向上 | 日本経済新聞](https://www.nikkei.com/article/DGXZQOUB2643C0W6A120C2000000/)、[KPMG to Test Advanced AI Agents in Next Phase for Audits | Bloomberg Tax](https://news.bloombergtax.com/financial-accounting/kpmg-to-test-advanced-ai-agents-in-next-phase-for-audits)、[AI and technology in Audit | KPMG International](https://kpmg.com/xx/en/what-we-do/services/audit/ai-and-technology.html)、[金融庁AIディスカッションペーパー1.1版の概要と内部監査への示唆 | PwC Japanグループ](https://www.pwc.com/jp/ja/knowledge/column/ai-governance/ai-discussion-paper.html)、[AIディスカッションペーパー（第1.1版）の公表について | 金融庁](https://www.fsa.go.jp/news/r7/sonota/20260303/aidp.html)、[「グローバル内部監査基準™」（日本語版）の概要 | KPMGジャパン](https://kpmg.com/jp/ja/home/insights/2024/08/internal-audit-ippf2024.html)、[2024年版「IPPF」と、「グローバル内部監査基準」がもたらす内部監査への影響 | Deloitte Japan](https://www2.deloitte.com/jp/ja/pages/risk/articles/or/2024ippf-qar.html)、[DataSnipper review 2026 — pricing €350-850, ROI audit | Hayot](https://hayot-expertise.fr/en/blog/datasnipper-review-2026-pricing-roi-nep-compliance-and-alternatives-for-audit-firms)、[How Much Does DataSnipper Cost (2026 Pricing Guide) | SoftwareFinder](https://softwarefinder.com/resources/how-much-does-datasnipper-cost)、[Big Four Hire More AI Specialists Than Auditors in 2026](https://denkstrom.org/en/goodnews/big-four-ai-jobs-auditor-replacement/)

### 2026-07-17: 初版執筆
- **内容**: 内部監査職における生成AI活用事例として、リスクベース監査計画の立案、証跡サンプリング・文書レビュー支援、インタビュー記録の要約、監査報告書・発見事項のドラフト作成、J-SOX/内部統制評価文書の作成支援、継続的監査・異常検知(MindBridge・DataSnipper等)の活用を整理。とくに内部監査固有の論点として、監査対象部門と同じAIベンダー・ツールを使うことによる独立性・客観性の毀損リスク(IIA基準1100)を「注意点」の中心に据えて執筆
- **出典**: [内部監査におけるAI活用のポイント | PwC Japanグループ](https://www.pwc.com/jp/ja/knowledge/column/utilization-of-ai-in-internal-audits.html)、[第9回 生成AIを用いた内部監査 | デロイト トーマツ グループ](https://www.deloitte.com/jp/ja/services/audit-assurance/blogs/ai-governance-09.html)、[デロイトトーマツグループ、内部監査やJ-SOX評価の効率化に向け生成AI導入支援サービスを開始 | Biz/Zine](https://bizzine.jp/article/detail/10922)、[J-SOX対応業務におけるデジタルツールや生成AIの活用 | PwC Japanグループ](https://www.pwc.com/jp/ja/knowledge/column/sox/jsox-ai.html)、[J-SOX評価業務の生成AI活用による効率化診断サービス | PwC Japanグループ](https://www.pwc.com/jp/ja/press-room/2025/jsox-ai-efficiency-analysis.html)、[内部監査・内部統制AI完全ガイド2026 | 株式会社renue](https://renue.co.jp/posts/internal-audit-control-ai-complete-guide-2026)、[内部監査業務効率化に向けたAI活用とAI信頼性監査支援 | KPMGジャパン](https://kpmg.com/jp/ja/home/services/advisory/risk-consulting/internal-audit-control/internal-audit/ai-reliability-audit.html)、[AIエージェント時代の内部監査を考える | All Visional](https://blog.visional.inc/n/n16d04d3b9b4a?gs=c4f24ec763c7)、[AIは内部監査でどう役に立つ？現役CIAが解説 | アビタス](https://www.abitus.co.jp/column_voice/cia/column_voiceC017.html)、[COSO Issues Generative AI Guidance | The IIA](https://internalauditor.theiia.org/en/articles/2026/march/coso-issues-genai-guidance/)、[COSO creates audit-ready guidance for governing generative AI | Journal of Accountancy](https://www.journalofaccountancy.com/news/2026/feb/coso-creates-audit-ready-guidance-for-governing-generative-ai/)、[AI Auditing Framework | The IIA](https://www.theiia.org/en/content/tools/professional/2023/the-iias-updated-ai-auditing-framework)、[Standard 1100 – Independence and Objectivity | The IIA](https://www.theiia.org/globalassets/documents/content/articles/guidance/implementation-guidance/1100--independence-and-objectivity/iia-ig---standard-1100--independence-and-objectivity.pdf)、[New Survey from The IIA and AuditBoard Report Reveals Growing Awareness of AI-enabled Fraud | The IIA](https://www.theiia.org/en/content/communications/press-releases/2026/new-survey-from-the-iia-and-auditboard-report-reveals-growing-awareness-of-ai-enabled-fraud-varying-perception-of-audit-preparedness/)、[AI Adoption by Internal Auditors Set to Double by 2026, Survey Finds | CPA Practice Advisor](https://www.cpapracticeadvisor.com/2025/05/07/ai-adoption-by-internal-auditors-set-to-double-by-2026-survey-finds/160616/)、[Gartner Survey Shows Audit Departments Are Embracing AI and Data Analytics to Drive Innovation in 2026](https://www.gartner.com/en/newsroom/press-releases/2026-01-27-gartner-survey-shows-audit-departments-are-embracing-ai-and-data-analytics-to-drive-innovation-in-2026)、[MindBridge AI - The Global Leader in Autonomous Financial Oversight](https://www.mindbridge.ai/)、[DataSnipper for Internal Audit - Intelligent Automation](https://www.datasnipper.com/internal-audit)、[DataSnipper（データスニッパー） - プラットフォーム機能](https://www.datasnipper.com/jp/product/platform-jp)
