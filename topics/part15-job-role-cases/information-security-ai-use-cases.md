---
title: "情報セキュリティ担当者(SOC/CISO)における生成AI活用事例"
part: 15
chapter: 第10章 情報システム・情報セキュリティ
tags: [SOC, CISO, セキュリティ運用, AI SOC, Security Copilot, Charlotte AI, フィッシング対策, 脆弱性管理, インシデントレポート]
created: 2026-07-17
updated: 2026-12-08
---

# 情報セキュリティ担当者(SOC/CISO)における生成AI活用事例

## これは何か

SOC(Security Operation Center、セキュリティ監視・分析を専門に行う組織)のアナリストやCISO(最高情報セキュリティ責任者)は、日々大量に発生するアラートの一次切り分け、フィッシングメールの真偽判定、インシデント発生時の報告書作成、山積みの脆弱性(CVE)の対応優先順位付けといった、時間との勝負になる作業に追われている。1人のアナリストが1シフトで500件以上のアラートを見ており、その約半分は誤検知(false positive)だとも言われる状況では、人手だけで全件を丁寧に見るのは現実的に不可能になっている。本ページは、[情報システム(IT)部門における生成AI活用事例](information-systems-ai-use-cases.md)がヘルプデスクや障害対応など**情シス全般**の運用業務を扱うのに対し、**セキュリティ専門チーム(SOC/CISO)自身**が自分の業務(アラート対応・脅威分析・報告書作成・研修コンテンツ作成)に生成AIをどう使うかに絞って整理する。なお、生成AIを使う側が晒される「攻撃・防御」の一般的なリスク(プロンプトインジェクション、ジェイルブレイク、シャドーAIなど)は[Part 4 リスク管理・セキュリティ](../part04-risk-security/_index.md)の各ページが本流であり、本ページでは深掘りしない。

## 仕組み・背景

セキュリティ運用に生成AIが効きやすいのは、次の3つの構造による。

1. **「大量のログ・アラートを読み、要約し、当たりをつける」作業が定型化しやすい**: アラートの内容、関連するログ、過去の類似インシデントを突き合わせて「これは緊急か、様子見か」を判定する一次トリアージは、大量のテキストを読んで要点を抜き出すというLLM(大規模言語モデル)が得意な作業そのものである。Gartnerは2026年末までに75%のSOCがAIアナリスト(AIエージェントによる自動トリアージ・調査の仕組み)を導入すると予測している([UnderDefense](https://underdefense.com/blog/ai-soc-analyst/))。
2. **攻撃側も生成AIを使うため、防御側も同じ土俵で戦う必要が生まれている**: 生成AIで作成したフィッシングメールは自然な文章になり、人手を加えたものはクリック率が56%に達したという報告もある([日経クロステック](https://xtech.nikkei.com/atcl/nxt/column/18/00676/100700207/)、[rocket-boys](https://rocket-boys.co.jp/security-measures-lab/11818/))。もはや「日本語の不自然さ」で見破れる時代ではなく、防御側もLLMを使ったフィッシング判定(例: NTTセキュリティの「ChatSpamDetector」はLLMにメール本文を解析させ、判定理由まで提示する)で対抗する構図になっている([NTTセキュリティ・ジャパン](https://jp.security.ntt/insights_resources/tech_blog/chatspamdetector-ai/))。
3. **脆弱性(CVE)の発見・報告ペースが人力の処理能力を超えている**: 2026年のCVE(共通脆弱性識別子)公開件数は年間6万6千件規模に達する見通しで、脆弱性の公開から悪用コードが出回るまでの期間は2020年の745日から2026年には12時間未満まで短縮したとの分析もある([Bitsight](https://www.bitsight.com/blog/end-of-the-exploit-window-frontier-ai-cve-prioritization))。全件を人手で精査して優先順位を付けるのはもはや不可能で、生成AIによる自動タグ付け・優先順位付けの支援が実務レベルで定着し始めている。Tenableは1.7兆件超のセキュリティ知見を学習した機械学習モデルでCVEの悪用可能性を予測し、2026年4月時点で1,924件のCVEを「実際に悪用が確認された」とタグ付け済みとしている([Tenable](https://www.tenable.com/blog/vulnerability-prioritization-attacker-mapping-severity-exploitation-risk))。

このような背景から、SIEM(Security Information and Event Management、ログを集約・相関分析するセキュリティ監視基盤)やEDR(Endpoint Detection and Response、端末上の不審な挙動を検知・対応する仕組み)にAIコパイロット(操作を助言・代行するAIアシスタント機能)を組み込む「AI SOC」「エージェント型SOC」が主要ベンダーの共通戦略になっている。Microsoft Security Copilot、Google SecOps(旧Chronicle)のGemini、CrowdStrike Charlotte AIが代表例で、国内でもNTTドコモビジネスが2026年5月に「AI SOC」サービスの提供を開始し、アラート対処の約95%を自動化できるとしている([NTTドコモビジネス](https://www.ntt.com/about-us/press-releases/news/article/2026/0520.html))。さらに2026年8月には、NRIセキュアテクノロジーズが独自開発のAI統制基盤「AgenticBlue」を自社SOCサービス「NeoSOC」に導入し、アラートのトリアージから一次調査・分析・重要度判定・報告作成までを自動化する運用を開始している([クラウド Watch](https://cloud.watch.impress.co.jp/docs/news/2131076.html))。

Elastic Security Labsは2026年を、単発のAIコパイロットから複数のAIエージェントが人間と協調しながらトリアージ・調査・対応計画を回す「エージェント型SOC(Agentic SOC)」へ本格移行する年と位置づけている([Elastic Security Labs](https://www.elastic.co/jp/security-labs/why-2026-is-the-year-to-upgrade-to-an-agentic-ai-soc))。Gartnerは2028年までにL1(一次対応)業務の50%をAIが自動化すると予測する一方、CISOの83%が「エージェント型SOCにおけるAIのハルシネーションによる脅威の見逃し・誤検知」を懸念しているとも報告しており([Conifers.ai](https://www.conifers.ai/blog/ai-soc-takeaways-from-gartners-2026-security-summit))、自動化の進展と統制強化(権限設計・監査ログ・人間による最終承認)は常に並走させる必要がある。いずれのベンダーも「封じ込め(端末隔離・アカウントロックなど)の実行は人間の最終承認を前提とする」という設計を崩していない点は共通しており、完全無人運用は2026年時点でもまだ推奨されていない。

## 使いどころ・使い分け

### セキュリティ業務とAI活用の対応マップ

| 業務領域 | 主なタスク | 向くAI活用 | 最終判断は誰が担うか |
|---|---|---|---|
| アラート一次トリアージ | 大量アラートの要約・重複排除・緊急度の当たりづけ | 向く(パターンマッチ・要約が中心) | 封じ込め・エスカレーション可否はアナリストが判断 |
| フィッシング・不審メール解析 | メール本文・ヘッダーの分析、悪意の有無の一次判定 | 向く(文面パターンの判定・利用者向け注意文の作成) | 最終的な「隔離/削除/警告メール送付」の実行判断は人が担当 |
| インシデントレポート作成 | 発生事象・影響範囲・時系列のドラフト作成 | 向く(構造化・言語化)。事実関係の正確性は必須確認 | 経営報告・対外説明の内容は責任者が最終承認 |
| 脆弱性管理の優先順位付け | CVEの悪用状況・自社資産への影響度のタグ付け・要約 | 向く(大量CVE情報の集約・要約)。実際のパッチ適用計画は人が決定 | パッチ適用の順序・停止判断は人が最終決定 |
| セキュリティ意識向上研修 | 標的型メール訓練文面、eラーニング教材のドラフト作成 | 向く(文面のバリエーション生成) | 実際に配信する訓練メールの内容は最終レビューが必須 |
| ポリシー・規程のドラフト作成 | 社内セキュリティポリシーの下書き、既存規程の見直し | 向く(既存文書の言い換え・構造化) | 法務・経営層の承認を経てから正式版とする |

判断の軸は他の職種と同様で、「大量の候補・下書き・一次判定を出して人が選ぶ・確認する」仕事はAIに任せやすく、「封じ込めの実行」「対外的な最終報告」「パッチ適用の停止判断」のような後戻りしにくい意思決定は人が主導する。

### 汎用チャットAI vs 専用AIセキュリティコパイロットの使い分け

| 観点 | 汎用チャットAI(ChatGPT/Gemini/Claude等) | 専用AIセキュリティコパイロット(Security Copilot/Charlotte AI/Gemini in SecOps) |
|---|---|---|
| 導入のハードル | 低い(既存の法人契約があればすぐ使える) | 高い(SIEM/EDR等の既存環境との連携設定が必要) |
| 得意なこと | ログ・メール文面の要約、レポートの文章化、研修教材の下書き | 自社のテレメトリ(ログ・アラート・資産情報)に直結した調査・自動トリアージ・過去事例の突き合わせ |
| ログ・アラートとの連携 | コピー&ペーストで都度渡す必要がある | SIEM/EDR上のデータに直接アクセスして自動分析 |
| コスト構造 | 既存のチャットAI契約に含まれることが多い | 追加のライセンス・従量課金(後述)が発生することが多い |
| 向く組織 | セキュリティ専任者が少なく、まず文章作成・要約から始めたい組織 | SOCを24時間体制で運用し、アラート件数が人力の限界を超えている組織 |

小規模組織や専任のSOCを持たない企業は、まず汎用チャットAIでの「フィッシングメール解析」「インシデントレポート下書き」から始め、アラート件数がボトルネックになってきた段階で専用コパイロットの導入を検討する、という段階的な使い分けが現実的である。

## 導入事例カタログ

ここまでは職種横断で使える汎用的な活用パターン・判断基準を紹介した。以下は`templates/case-card.md`の書式による実名組織の導入事例(SOC自身がAIコパイロット・AI駆動型SOC基盤を実際の運用に組み込んだ事例)である。いずれも自社のセキュリティテレメトリ(ログ・アラート等)へのAIの適用結果であり、汎用チャットAIへの単純な文章生成依頼とは異なる点に注意。

### Elanco(米・アニマルヘルス(動物用医薬品)大手) — 対象業務: SOCのアラート対応・脅威分析
- **導入形態**: 専用SaaS導入(Microsoft Security Copilot + Defender Experts for XDR)
- **段階**: 全社展開
- **やったこと**: 従来契約していた外部のセキュリティサービスをMicrosoft Defender Experts for XDR(24時間365日体制の運用型XDRサービス)に切り替え、Microsoft Sentinelでのログ分析・脅威検知と、Microsoft Security Copilotによる調査支援・対応計画のドラフト作成を組み合わせた運用体制に刷新した
- **効果**: セキュリティインシデントへの対応時間が導入前と比べて約50%短縮したと、2025年6月にMicrosoftが公式カスタマーストーリーとして公表している
- **学べること**: 汎用チャットAIではなく専用セキュリティコパイロットを、既存のSIEM(Sentinel)・MDRサービスと一体で導入すると、ツールをまたぐ調査の手戻りが減り、対応時間の短縮に直結しやすい
- **出典**: [Elanco enhances its security posture and reduces response times by approximately 50% using Security Copilot and Defender Experts for XDR(Microsoft公式カスタマーストーリー)](https://www.microsoft.com/en/customers/story/24354-elanco-azure) / 最終確認日: 2026-09-27

### Blackbaud(米・非営利団体向けソフトウェア) — 対象業務: SOCの脅威ハンティング・調査
- **導入形態**: 専用SaaS導入(CrowdStrike Charlotte AI + Falcon Next-Gen SIEM)
- **段階**: 全社展開
- **やったこと**: CrowdStrike Falcon Next-Gen SIEMを検知・対応の中核基盤とし、Charlotte AI(生成AIによるセキュリティアナリスト機能)をCQL(CrowdStrike Query Language)によるクエリ作成、脅威ハンティング、ログのパースといった日常業務に組み込んだ
- **効果**: Charlotte AIを30日間で3万回超利用し、MTTR(平均対応時間)が3倍高速化したとCrowdStrikeが公式カスタマーストーリーとして公表している
- **学べること**: 「1つの機能を試す」のではなく、クエリ作成・脅威ハンティング・ログ解析など複数の日常タスクにAIを組み込むと利用頻度(定着度)が跳ね上がり、効果が数値として見えやすくなる
- **出典**: [Blackbaud Customer Story(CrowdStrike公式)](https://www.crowdstrike.com/en-us/resources/customer-stories/blackbaud/) / 最終確認日: 2026-09-27

### Apex Fintech Solutions(米・証券決済インフラ) — 対象業務: SOCの検知・調査(SIEM刷新)
- **導入形態**: 専用SaaS導入(Google Security Operations + Gemini)
- **段階**: 全社展開
- **やったこと**: 複数の監視ツールに分散していた検知・調査業務をGoogle SecOps(旧Chronicle)に統合し、Gemini(自然言語での検索クエリ生成・ケース要約機能)を使って調査を1つの画面で完結できるようにした
- **効果**: 検知(Time to Detect)と調査(Time to Investigate)にかかる時間が2時間から15〜30分に短縮したと、Google Cloudの公式製品ページに掲載された同社Senior Director of Information Security、Hector Peña氏のコメントとして公表されている
- **学べること**: 「ツールをまたいで探し回る時間」自体が調査時間の大半を占めている場合、自然言語でクエリを生成できるAI機能はログ検索言語の専門知識がなくても調査着手を早められる
- **出典**: [Google Security Operations(Google Cloud公式製品ページ、顧客の声)](https://cloud.google.com/security/products/security-operations) / 最終確認日: 2026-09-27

### Boyne Resorts(米・リゾート運営、14施設・従業員1.1万人超) — 対象業務: SOCのアラート対応・インシデント管理
- **導入形態**: 専用SaaS導入(Palo Alto Networks Cortex XSIAM + Unit 42 MDR)
- **段階**: 全社展開
- **やったこと**: 相関分析ができず高コストだった従来型SIEMから、AI駆動型のCortex XSIAM(自動相関・自動対応機能を持つセキュリティ運用基盤)に刷新し、Unit 42のMDR(Managed Detection and Response、監視・対応を代行するマネージドサービス)と組み合わせて、少人数のチームのまま24時間体制のSOCを構築した
- **効果**: 1日あたりの要対応インシデント件数が80〜100件から35件へ65%減少、MTTR(対応完了までの中央値)が2〜3日から1.7時間へ98%短縮したとPalo Alto Networksが公式カスタマーストーリーとして公表している(同時にデータ取り込み量は1日5GBから350GBへ約70倍に増加しており、データソースを増やしても人が見る件数は減らせることを示す事例でもある)
- **学べること**: 誤検知・重複アラートを自動で束ねる相関エンジンを導入すると、監視対象(データソース)を増やしても「人が見るべき件数」はむしろ減らせる。人員を増やさずに24時間体制を実現する手段として、自社SOC + MDRの併用も選択肢になる
- **出典**: [Boyne Resorts achieves game-changing SOC improvements with Cortex XSIAM and Unit 42 MDR(Palo Alto Networks公式)](https://www.paloaltonetworks.com/customers/boyne-resorts-achieves-game-changing-soc-improvements-with-cortex-xsiam-and-unit-42-mdr) / 最終確認日: 2026-09-27

### 東洋紡(日本・繊維/化学メーカー、国内22社・海外25社のグループ) — 対象業務: グループ全体のSOC統合・アラート対応自動化
- **導入形態**: 専用SaaS導入(Palo Alto Networks Cortex XSIAM)
- **段階**: 部門展開(2024年度中に本社・支社・工場・国内グループ会社から運用開始し、2025年度以降にアジアの一部・北米・中南米・欧州の海外グループ会社へ順次展開する計画)
- **やったこと**: 22種類にまで増えていた社内のセキュリティツールをCortex XSIAM(SIEM・SOAR・EDR等を一体化したAI駆動型プラットフォーム)に統合し、日本国内で先行導入する形でアラートの自動トリアージ・自動対応の適用を進めている
- **効果**: 人が対応するアラート件数を95%削減することを目標に掲げていると、2024年9月24日のパロアルトネットワークスの発表をもとにITmedia・IT Leadersが報じている。**この95%は導入発表時点で公表された目標値であり、本番運用後の実績として確認された数値ではない**点に注意
- **学べること**: セキュリティツールが乱立して「どれで何を見ればいいか分からない」状態は日本企業でも起きやすい典型的な課題であり、統合の第一歩は"ツールを増やす"ことではなく"減らして一元化する"ことである
- **出典**: [東洋紡、22個のセキュリティツールを単一のプラットフォームに集約、運用コストを削減(IT Leaders/Impress、第三者取材)](https://it.impress.co.jp/articles/-/26867)、[東洋紡は22のセキュリティツールが同時に動く環境をどう改善したか？(ITmedia エンタープライズ、第三者取材)](https://www.itmedia.co.jp/enterprise/articles/2409/27/news089.html) / 最終確認日: 2026-09-27

### SCSKセキュリティ(日本・セキュリティサービス事業者の自社SOC) — 対象業務: アラートの一次分析(トリアージ)
- **導入形態**: 専用SaaS導入(米Intezerの自律型AIセキュリティ分析基盤)
- **段階**: PoC(自社環境での検証。検証期間は非公表)
- **やったこと**: 1週あたり約3万件のアラートが発生する自社環境で、AIによる一次分析を検証した。結果を踏まえ、同じ仕組みを顧客向けの「AI SOCサービス」として2026年10月に提供開始した
- **効果**: 一次分析を平均2分で実施し、アラートの約95%が自動クローズされた(2026年10月時点、自社検証の結果を第三者メディアが報道。自社サービスの発表に伴う数値で、第三者による評価ではない)
- **学べること**: 「AIに任せてよいか」を顧客に提案する前に、自社SOCの実アラート量で自動クローズ率と所要時間を測っている。自動クローズの多さ=見逃しゼロではないため、クローズ理由を後から検証できる仕組みとセットで評価したい
- **出典**: [businessnetwork.jp「SCSKセキュリティが『AI SOCサービス』、平均2分で一次分析」(2026年10月28日)](https://businessnetwork.jp/article/38207/) / 最終確認日: 2026-12-08

### Elastic(米・検索/セキュリティ基盤ソフトウェア、自社の情報セキュリティチーム) — 対象業務: 全アラートの自動トリアージ
- **導入形態**: 内製(自社のElastic Workflows・Agent Builderで構築。推論はデータを保持しない契約の提供元を利用)
- **段階**: 部門展開(情報セキュリティチームが「Customer Zero」として本番環境で運用)
- **やったこと**: 月に数万件のアラートを、アナリストが開く前にすべて自動でトリアージするパイプラインを構築した。クエリで判定できる明らかな誤検知はLLMを使わずに閉じ、残りを初期トリアージ用エージェント→領域別(エンドポイント・クラウド・ID・SaaSなど)の専門エージェント→最終レビュー用エージェントの順に調査させる。確信度の高い誤検知は理由タグと記録を付けて自動クローズし、確信度の高い真陽性はSlackやPagerDutyでアナリストに通知する
- **効果**: 約30分かかっていた手動のアラート調査が3分未満の自動調査に。初期トリアージは通常1分以内・1回あたり平均約5万トークン(汎用エージェントでは50万トークン以上かかり得る)(2026年7月時点、自社公表)
- **学べること**: 「クエリで判定できることはLLMに聞かない」。決定的な処理を先に置き、LLMは判断が要る部分だけに使う設計にすると、速度とトークンコストの両方を抑えられる
- **出典**: [Elastic Security Labs(2026年7月2日)](https://www.elastic.co/jp/security-labs/alert-triage-agentic-soc-elastic-workflows) / 最終確認日: 2026-12-08

### ASM Front-End Manufacturing(シンガポール・半導体製造装置、従業員1,000〜9,999人) — 対象業務: インシデント調査・トリアージ
- **導入形態**: 専用SaaS導入(Microsoft Security Copilot)
- **段階**: 部門展開(アジア・欧州・北米の製造拠点を含むグローバルのSOCで利用。脆弱性管理などのエージェントは初期試行段階)
- **やったこと**: 複数のセキュリティツールのシグナルを自然言語で問い合わせて集約し、次に取るべき対応の提示を受ける運用にした。若手アナリストが調査手法を学ぶ補助にも使い、ベテランを脅威ハンティングやプレイブック(対応手順書)整備に振り向けた
- **効果**: 調査時間を週337時間削減、インシデントのトリアージが68%高速化、セキュリティ運用スタッフの20%を戦略業務に再配置。ノートPCの侵害疑いの調査が約25分→8分(2026年1月時点、ベンダー公表)
- **学べること**: 削減した時間を「人員削減」ではなくガバナンス・リスク・コンプライアンスなどの業務への再配置として示している。若手の育成補助という使い方も、人手不足のSOCで持ち帰りやすい
- **出典**: [Microsoft Customer Stories「ASM」(2026年1月7日)](https://www.microsoft.com/en/customers/story/25967-asm-front-end-manufacturing-microsoft-security-copilot) / 最終確認日: 2026-12-08

### Toyota Leasing Thailand(タイ・トヨタ系の金融サービス会社、海外事例) — 対象業務: フィッシング対応・報告書作成
- **導入形態**: 専用SaaS導入(Microsoft Security Copilot。Defender・Entra・Purviewと連携)
- **段階**: 部門展開(SOCとIT部門で利用)
- **やったこと**: フィッシングのインシデントの要約・分類、利用者への通知文の作成、スクリプトの解析、経営層向け報告書の作成にSecurity Copilotを使い、若手アナリストには手順を一つずつ案内させている。条件付きアクセスの最適化エージェントによるポリシー推奨・コンプライアンス確認も利用している
- **効果**: フィッシング案件の最初の対応までの平均時間が「数時間から数分に」、報告書の作成が「数時間から数秒に」短縮(2025年12月時点、ベンダー公表。具体的な件数・割合は非公表)
- **学べること**: 「利用者への注意喚起文」「経営層向け報告書」のような、SOCの調査結果を人に伝える文書作りも生成AIの効果が出やすい領域である
- **出典**: [Microsoft Customer Stories「Toyota Leasing Thailand」(2025年12月19日)](https://www.microsoft.com/en/customers/story/25882-toyota-leasing-thailand-microsoft-security-copilot) / 最終確認日: 2026-12-08

### 事例から見える傾向

- 2026年に入って、アラートの一次トリアージを「AIが全件先に調べ、確信度の高い誤検知は自動で閉じる」形が国内外で実運用に入り始めた(SCSKセキュリティ・Elastic)。自動クローズの理由を記録して後から検証できるようにする設計が共通している
- 専用AIコパイロットの効果は「調査時間の短縮」と「若手アナリストの育成補助」の2つで語られることが多い(ASM・Toyota Leasing Thailand)
- 公表数値の多くはベンダー公表または自社サービスの発表に伴うもので、第三者が検証した数値はまだ少ない。東洋紡の95%は目標値、SCSKセキュリティの95%は自社検証の値である点を区別して読む

## 実務での使い方

### シーン1: アラートの一次トリアージ・ログ要約

汎用チャットAIにログとアラート内容を貼り付け、緊急度の当たりをつける。個人情報・顧客情報を含むログを社外の汎用AIに投入する場合は、必ず法人契約プラン(学習利用なし)を使う([生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)を参照)。

```
以下はEDRが検知したアラートと関連ログです。SOCアナリストとして
一次トリアージを手伝ってください。

【アラート内容】
(アラート種別・発生時刻・対象端末・検知ルール名を貼り付け)

【関連ログ】
(プロセス起動履歴、通信先IP、ファイル操作履歴などを貼り付け)

【出力条件】
1. このアラートが「誤検知(業務上正当な動作)」である可能性と、
   「実際の脅威」である可能性を、それぞれログのどの部分を根拠にしたか示しながら評価する
2. 緊急度を「即時対応/当日中に確認/様子見」の3段階で提案する(断定はしない)
3. 過去に似たパターンの攻撃手口があれば、名称(例: 特定のMITRE ATT&CK手法名)を挙げる
4. 次に人間が確認すべきコマンド・ログの種類を3つ以内で提案する
```

専用のAIセキュリティコパイロット(後述)を導入済みの場合は、このプロンプトを都度書かなくても、アラート発生時に自動で同様の一次判定と根拠が提示される。ただし提示された緊急度・脅威判定は「当たりをつける」ためのものであり、封じ込め(端末隔離・アカウントロックなど)の実行判断は必ずアナリストが行う。

### シーン2: フィッシング・不審メールの解析と利用者向け注意喚起文の作成

従業員から転送された不審メールを解析し、危険性の一次判定と、他の従業員への注意喚起文を同時に作らせる。

```
以下は従業員から「不審なメールかもしれない」と転送されてきたメールです。
セキュリティ担当者として一次解析を手伝ってください。

【メール本文・送信元アドレス・件名】
(貼り付け)

【出力条件】
1. フィッシング・詐欺メールの可能性を「高い/中程度/低い」の3段階で判定し、
   判断の根拠(送信元ドメインの不自然さ、緊急性を煽る文言、
   リンク先URLの怪しさなど)を具体的に示す
2. 社内の全従業員向けに送る注意喚起メールの文面を、
   「今回確認された手口の特徴」「取ってはいけない行動」
   「不審に思ったときの連絡先」の3段落で作成する(専門用語は避け、平易に)
3. このメールに実際にURLリンクや添付ファイルが含まれる場合、
   絶対にクリック・開封せず、判定のみに留めるよう注意喚起を添える
```

生成AIによるフィッシングメール自体も年々巧妙化しており、「日本語の不自然さ」だけを根拠に安全と判断しないよう、送信元ドメインの実在性やリンク先URLなど機械的に確認できる項目と組み合わせて判定することが重要である。

### シーン3: インシデントレポート・ポストモーテムのドラフト作成

障害対応・インシデント対応後、時系列の生ログ・対応メモを正式な報告書の体裁に整形する。

```
以下は今回のセキュリティインシデント対応中に記録した、
時系列のメモ(社内チャットのログ)です。
これをインシデント報告書のドラフトにしてください。

【時系列メモ】
(対応中のチャットログ・メモを貼り付け)

【出力条件】
- 「概要」「発生日時と検知経緯」「影響範囲(判明している範囲のみ、推測は書かない)」
  「実施した暫定対応」「根本原因(調査中の場合はその旨明記)」「再発防止策(案)」の構成
- メモに書かれていない事実を補って書かない。不明な点は「要確認」と明記する
- 経営層向けの要約(3行程度)を冒頭に追加する
```

生成した報告書は、事実関係(発生時刻・影響範囲・原因)を必ず一次情報(実際のログ・関係者へのヒアリング)で裏取りしてから正式版として提出する。AIは「文章の構成を整える」ことは得意だが、事実の正確性を保証しない。

### シーン4: 脆弱性(CVE)対応の優先順位付け支援

大量に公開されるCVE情報を、自社の資産状況と突き合わせて優先順位の当たりをつける。

```
以下は今週新たに公開されたCVEのリストと、自社で使用している
主要ソフトウェア・バージョンの一覧です。

【CVEリスト】
(CVE番号、CVSSスコア、対象製品名を貼り付け)

【自社の主要ソフトウェア一覧】
(製品名・バージョン・重要度を貼り付け)

【出力条件】
1. 自社の利用製品に該当するCVEを抽出する
2. 各CVEについて、CVSSスコアに加えて「実際の悪用が報告されているか」
   「ランサムウェアに使われた実績があるか」がリストの情報からわかる範囲で分かれば付記する
3. パッチ適用の優先順位を「即時/1週間以内/次回定期メンテナンス」の3段階で提案する
   (最終決定はしないこと。あくまで検討材料として提示する)
4. 判断材料が不足しているCVEは「情報不足のため個別に脅威インテリジェンスを確認」と明記する
```

CVEの実際の悪用状況(Exploited in the Wild、KEV: Known Exploited Vulnerabilities、実際に悪用が確認された脆弱性の一覧)は、AIの一般知識だけでは最新性が保証できない。CISAのKEVカタログなど一次情報源と併用し、AIの提案はあくまで「大量のリストを整理する下準備」として使う。

### シーン5: セキュリティ意識向上研修・標的型メール訓練コンテンツの作成

標的型攻撃メール訓練の文面バリエーションや、社内向けeラーニング教材のドラフトを作成する。

```
標的型攻撃メール訓練用の訓練メール文面を3パターン作成してください。

【条件】
- 業種: (自社の業種)
- 想定シナリオ: (例: 「取引先を装った請求書送付」「社内システムのパスワード
  期限切れ通知」など)
- 訓練対象: (例: 全社員/経理部門のみ)
- 難易度: (例: 「不自然な日本語を含む初級」「自然な文面の中級」)

【出力条件】
- 件名・本文・差出人名(実在の組織名は使わない)をセットで3パターン提示する
- 各パターンについて、開封・クリックしてしまった従業員に気づいてほしい
  「不審に思うべきポイント」を解説として添える
- 実際の攻撃に悪用されないよう、本文中に実在のURLやドメインは含めない
```

作成した訓練メールは、配信前に必ず内容を最終レビューする(実在の取引先名を誤って使っていないか、あまりに巧妙すぎて訓練の意図を超えて実害が出ないかなど)。

### ツール横断の対応付け(セキュリティ専用AIコパイロット、2026年8月時点)

| 製品 | 提供元 | 主な機能 | 料金の目安(2026年8月時点) |
|---|---|---|---|
| Microsoft Security Copilot | Microsoft | チャット形式の調査支援、Promptbook(定型の調査手順のテンプレート)、Entra/Intune/Purview/Defenderと連携したエージェント機能 | SCU(Security Compute Unit、処理能力の課金単位)方式。プロビジョニング容量は1SCU/時あたり4ドル、超過(オンデマンド)分は1SCUあたり6ドル。Microsoft 365 E5契約者は、ライセンス1,000人あたり月400 SCU(上限月1万SCU)が追加費用なしで付与され、2026年5月提供開始のMicrosoft 365 E7(99ドル/ユーザー/月)にも同じ枠が含まれる。割当分を超える利用は今後段階的にスロットリング(利用制限)される予定で、超過分はオンデマンド課金に回る設計になっている |
| Google Gemini in Security Operations(旧Chronicle) | Google Cloud | 自然言語での調査アシスタント、ケース要約、Triage and Investigation Agent(アラートの真偽・調査計画・所見をまとめて提示するエージェント。2026年4〜6月は無料トライアル提供、2026年内の一般提供(GA)へ向けて機能拡張中) | Security Tokens(処理量に応じたトークン課金)によるAgentic SOC機能の従量課金が中心。契約全体は個別見積り |
| Charlotte AI(Detection Triage / Agentic SOAR) | CrowdStrike | アラートの自動評価・トリアージ(公表値で週40時間超の工数削減、判定精度98%超)。2026年3月に発表したAgentWorks(Anthropic・OpenAI・AWS・NVIDIA・Salesforce・Accenture等と連携するノーコードのカスタムエージェント構築基盤)と、エージェント間の連携・統制を担うCharlotte Agentic SOARにより、7種の専用エージェントからなる「Agentic Security Workforce」を編成 | CrowdStrike Falcon プラットフォームの契約に紐づく(個別見積り) |
| Cortex XSIAM | Palo Alto Networks | SIEM・SOAR・EDR・NDR・ITDR等を単一プラットフォームに統合し、相関分析エンジンで重複・誤検知アラートを自動で束ねてインシデント件数そのものを圧縮する「AI駆動型SOC」基盤。Unit 42のMDR(マネージド検知・対応)サービスと組み合わせて使う導入例も多い(前述のBoyne Resorts、東洋紡など) | ライセンス契約による個別見積り |
| AI SOC(国内MSSPサービス) | NTTドコモビジネス、NRIセキュア 等 | アラート対処の自動化(NTTドコモビジネスは約95%の自動化を公表)。NRIセキュアは自社開発のAI統制基盤「AgenticBlue」を自社SOC「NeoSOC」に導入し(2026年8月)、トリアージ〜一次調査〜報告作成までを自動化しつつ、複数AIの相互検証と判断過程の可視化で信頼性を確保する設計を採用 | サービス契約による個別見積り |
| 汎用チャットAI(ChatGPT/Gemini/Claude 法人プラン) | OpenAI/Google/Anthropic | ログ・メール文面の要約、レポート・研修教材のドラフト作成(本ページのシーン1〜5) | 各社の法人プラン料金(詳細は[プラン・モデルの選び方](../part03-ai-chat-tools/_index.md)関連ページを参照) |

## 注意点・よくある誤解

- **AIの判定は「当たりをつける」ものであり、確定診断ではない**: アラートの緊急度判定・フィッシングの真偽判定・脆弱性の悪用有無は、いずれもAIによる推測であり、実際と異なることがある。封じ込め・隔離・パッチ適用停止といった後戻りしにくいアクションの実行は、必ず人間の最終承認を経る(主要ベンダーのAI SOC製品も、この「Human in the Loop」設計を前提にしている)
- **攻撃側も同じ生成AIを使っている**: フィッシングメールの自然さ・巧妙さは生成AIの進化とともに年々向上しており、「日本語が不自然だから安全」という従来の見分け方は通用しなくなっている。防御側の生成AI活用は、攻撃側の生成AI活用に対抗する「同じ土俵での戦い」だという前提を持つ
- **機密性の高いログ・インシデント情報を汎用AIに入力する際は契約形態に注意する**: 攻撃の痕跡ログや顧客影響のある情報を無料版・個人アカウントの生成AIに入力すると、意図せず外部に情報が渡るリスクがある。法人契約プラン(学習利用がデフォルトで無効になっているもの)を使う([生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)を参照)
- **専用AIセキュリティコパイロットは「導入したら終わり」ではない**: SIEM/EDRとの連携設定、社内データでのチューニング、誤検知率のモニタリングといった運用が伴わなければ効果が薄い。またSCU方式の従量課金は使い方次第でコストが跳ね上がるため、まず自社の想定アラート量で試算してから本格導入を判断する
- **ベンダー公表の効果測定値は「目標」と「実績」を区別して読む**: 導入事例カタログの東洋紡のように、プレスリリース段階の数値は「導入後に達成する目標値」であることが多く、必ずしも本番運用後の実績ではない。他の事例(Elanco、Blackbaud、Apex Fintech Solutions、Boyne Resorts)のような「導入後の実績」として公表された数値かどうかをカード内の記述で見分ける
- **標的型メール訓練の文面生成は「実害」に注意する**: AIが作った訓練メールが巧妙すぎたり、実在の取引先名・ドメインを誤って使ってしまったりすると、訓練の域を超えて実害や不要な混乱を招く。配信前の内容レビューは省略しない
- **AIエージェントによる自動対応の権限設計は、他の業務エージェント以上に慎重に**: セキュリティ業務のAIエージェントは、誤作動時の被害(誤って正当な業務端末を隔離してしまう等)が大きい。権限範囲の設計は[プロンプトインジェクションとは何か](../part04-risk-security/prompt-injection-basics.md)で扱う「エージェント型AIの権限設計」の考え方と合わせて検討する。具体的には、社内で稼働するAIエージェントの一覧(インベントリ)を作り「どこにアクセスでき、何を実行できるか」を可視化する、最小権限をデフォルトにする、封じ込め等の影響が大きい操作には承認プロセス(ガードレール)を挟む、の3点が最低限のラインになる
- **「エージェント型SOC(Agentic SOC)」への期待と統制不足のギャップに注意する**: 自動化が進むほど「人間が確認しないまま処理が進む」リスクも比例して大きくなる。CISOの83%が、エージェント型SOCにおけるAIのハルシネーションによる脅威の見逃し・誤検知を懸念しているという調査もあり、自動化率の高さを鵜呑みにせず、誤判定率のモニタリング体制とセットで導入判断をする

## 最初の一歩

直近で従業員から転送された不審メール(または過去のフィッシングメールのサンプル)を1件選び、シーン2のプロンプトで一次解析と注意喚起文の作成を試してみる。法人契約の汎用チャットAIがあれば、専用のセキュリティコパイロットを導入していなくても今日から始められる。

## 関連トピック

- [情報システム(IT)部門における生成AI活用事例](information-systems-ai-use-cases.md)
- [シャドーAI(無許可利用)対策](../part04-risk-security/shadow-ai-basics.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)
- [プロンプトインジェクションとは何か(仕組みと対策)](../part04-risk-security/prompt-injection-basics.md)
- [ガードレール(生成AIの入出力安全対策)の基本](../part04-risk-security/ai-guardrails-basics.md)
- [法務職における生成AI活用事例](legal-ai-use-cases.md)

## 更新履歴

### 2026-12-08: 導入事例カタログにSCSKセキュリティ・Elastic・ASM・Toyota Leasing Thailandの4件を追加
- **内容**: SCSKセキュリティ(自社SOCでのAI一次分析の検証、平均2分・約95%自動クローズ)、Elastic(情報セキュリティチームのエージェント型自動トリアージ、30分→3分未満・自社公表)、ASM Front-End Manufacturing(Security Copilotで週337時間削減・ベンダー公表)、Toyota Leasing Thailand(フィッシング対応・報告書作成、ベンダー公表)の4件を追加し、「事例から見える傾向」を新設
- **出典**: [businessnetwork.jp(2026年10月28日)](https://businessnetwork.jp/article/38207/)、[Elastic Security Labs(2026年7月2日)](https://www.elastic.co/jp/security-labs/alert-triage-agentic-soc-elastic-workflows)、[Microsoft Customer Stories「ASM」](https://www.microsoft.com/en/customers/story/25967-asm-front-end-manufacturing-microsoft-security-copilot)、[Microsoft Customer Stories「Toyota Leasing Thailand」](https://www.microsoft.com/en/customers/story/25882-toyota-leasing-thailand-microsoft-security-copilot)

### 2026-09-27: 導入事例カタログを新設し、Elanco・Blackbaud・Apex Fintech Solutions・Boyne Resorts・東洋紡の5件の事例を追加
- **内容**: `templates/case-card.md` の書式で「導入事例カタログ」節を新設した。Elanco(Microsoft Security Copilot + Defender Experts for XDR、対応時間約50%短縮)、Blackbaud(CrowdStrike Charlotte AI、30日で3万回超利用・MTTR3倍高速化)、Apex Fintech Solutions(Google SecOps + Gemini、検知・調査時間が2時間から15〜30分に短縮)、Boyne Resorts(Palo Alto Networks Cortex XSIAM + Unit 42 MDR、要対応インシデント65%減・MTTR98%短縮)の海外4事例と、東洋紡(Cortex XSIAMを日本で先行導入、人的対応アラート95%削減の目標を公表)の国内1事例を追加した。東洋紡の数値は目標値であり本番運用後の実績ではない点をカード内に明記。あわせて「ツール横断の対応付け」表にCortex XSIAMの行を追加し、「注意点」に目標値と実績値を区別して読むことの注意を追記
- **出典**: [Elanco enhances its security posture...(Microsoft公式)](https://www.microsoft.com/en/customers/story/24354-elanco-azure)、[Blackbaud Customer Story(CrowdStrike公式)](https://www.crowdstrike.com/en-us/resources/customer-stories/blackbaud/)、[Google Security Operations(Google Cloud公式製品ページ)](https://cloud.google.com/security/products/security-operations)、[Boyne Resorts achieves game-changing SOC improvements(Palo Alto Networks公式)](https://www.paloaltonetworks.com/customers/boyne-resorts-achieves-game-changing-soc-improvements-with-cortex-xsiam-and-unit-42-mdr)、[東洋紡、22個のセキュリティツールを単一のプラットフォームに集約、運用コストを削減(IT Leaders)](https://it.impress.co.jp/articles/-/26867)、[東洋紡は22のセキュリティツールが同時に動く環境をどう改善したか？(ITmedia エンタープライズ)](https://www.itmedia.co.jp/enterprise/articles/2409/27/news089.html)

### 2026-08-12: 「仕組み・背景」「ツール横断の対応付け」「注意点」を最新化・増強
- **内容**: 「エージェント型SOC(Agentic SOC)」への転換点としての2026年の位置づけ(Elastic Security Labs)、Gartnerの2028年までのL1業務50%自動化予測とCISOの83%がハルシネーションによる見逃し・誤検知を懸念しているという調査を追加。ツール横断表を、Microsoft Security Copilotのライセンス条件(Microsoft 365 E7への同枠適用・超過利用のスロットリング予定)、Google Gemini in SecOpsのTriage and Investigation Agent(2026年GAに向けた拡張)、CrowdStrike Charlotte AIのAgentWorksエコシステムとAgentic Security Workforce、国内新事例(NRIセキュアの「AgenticBlue」×「NeoSOC」、2026年8月運用開始)を反映して更新。TenableのCVE悪用タグ付けの実数値(2026年4月時点で1,924件)を追加。注意点にAIエージェントの権限設計3原則(インベントリ・最小権限・ガードレール)を追加
- **出典**: [Elastic Security Labs: 2026年がエージェント型AI SOCへのアップグレードの年である理由](https://www.elastic.co/jp/security-labs/why-2026-is-the-year-to-upgrade-to-an-agentic-ai-soc)、[Threat Road: The SOC Analyst Role Is Changing](https://threatroad.substack.com/p/the-soc-analyst-role-is-changing)、[Conifers.ai: AI SOC Takeaways From Gartner's 2026 Security Summit](https://www.conifers.ai/blog/ai-soc-takeaways-from-gartners-2026-security-summit)、[Tenable: Vulnerability prioritization, attacker mapping](https://www.tenable.com/blog/vulnerability-prioritization-attacker-mapping-severity-exploitation-risk)、[クラウド Watch: NRIセキュア、SOCサービス「NeoSOC」に独自開発のAI統制基盤「AgenticBlue」を導入](https://cloud.watch.impress.co.jp/docs/news/2131076.html)、[NRIセキュア: Agentic SOCでアナリストは「オーケストレーター」へ](https://www.nri-secure.co.jp/blog/agenticblue)、[Microsoft: Security Copilotの価格](https://www.microsoft.com/en-us/security/pricing/microsoft-security-copilot/)、[Redress Compliance: Security Copilot Pricing: The SCU Dial](https://redresscompliance.com/microsoft-security-copilot-pricing-guide)、[Google Cloud Community: Google SecOps Alert Triage and Investigation Agent, Now in Public Preview](https://security.googlecloudcommunity.com/news-announcements-9/be-one-step-ahead-with-the-google-secops-alert-triage-and-investigation-agent-now-in-public-preview-6244)、[CrowdStrike: CrowdStrike Launches the Charlotte AI AgentWorks Ecosystem for Building Secure Agents](https://www.crowdstrike.com/en-us/press-releases/crowdstrike-launches-charlotte-ai-agentworks-ecosystem-for-building-secure-agents/)、[CrowdStrike: CrowdStrike Launches Agentic Security Workforce to Transform the SOC](https://www.crowdstrike.com/en-us/blog/crowdstrike-delivers-seven-agents-to-build-agentic-security-workforce/)

### 2026-07-17: 初版執筆
- **内容**: SOC/CISOによる生成AI活用として、アラート一次トリアージ・ログ要約、フィッシング解析と利用者向け注意喚起文作成、インシデントレポート・ポストモーテムのドラフト作成、脆弱性(CVE)対応の優先順位付け支援、セキュリティ意識向上研修・標的型メール訓練コンテンツ作成の5シーンを整理。各シーンのコピペ用プロンプト例、汎用チャットAIと専用AIセキュリティコパイロットの使い分け、Microsoft Security Copilot(SCU課金モデル)・Google Gemini in Security Operations・CrowdStrike Charlotte AI・国内AI SOCサービスの横断比較表を執筆
- **出典**: [UnderDefense: AI SOC Analyst: The Complete 2026 Guide](https://underdefense.com/blog/ai-soc-analyst/)、[Microsoft: Security Copilotの価格](https://www.microsoft.com/en-us/security/pricing/microsoft-security-copilot/)、[2Data: Microsoft Security Copilot in 2026: Understanding the SCU Model](https://2-data.com/knowledge-hub/microsoft-security-copilot-in-2026-understanding-the-scu-model-before-your-security-team-switches-it-on/)、[Google Cloud: Gemini in Google SecOps overview](https://docs.cloud.google.com/chronicle/docs/secops/gemini-secops)、[Google Cloud: Agentic AI for Security Operations](https://cloud.google.com/security/resources/agentic-soc)、[CrowdStrike: Charlotte AI](https://www.crowdstrike.com/en-us/platform/charlotte-ai/)、[VentureBeat: CrowdStrike's AI slashes SOC workloads over 40 hours a week](https://venturebeat.com/security/crowdstrikes-ai-slashes-soc-workloads-over-40-hours-a-week)、[NTTドコモビジネス: AI SOCの提供開始(2026年5月20日)](https://www.ntt.com/about-us/press-releases/news/article/2026/0520.html)、[日経クロステック: AIでフィッシングが巧妙化、クリック率5割超のメールを3分で生成](https://xtech.nikkei.com/atcl/nxt/column/18/00676/100700207/)、[rocket-boys: AIが作成したフィッシングメールのクリック率が50%を超える](https://rocket-boys.co.jp/security-measures-lab/11818/)、[NTTセキュリティ・ジャパン: ChatSpamDetector: 生成AIによるフィッシングメール検出](https://jp.security.ntt/insights_resources/tech_blog/chatspamdetector-ai/)、[Bitsight: The End of the Exploit Window: AI and CVE Prioritization](https://www.bitsight.com/blog/end-of-the-exploit-window-frontier-ai-cve-prioritization)、[renue: 上場企業のSOC・MDR部門のAI実装(2026年5月版)](https://renue.co.jp/posts/listed-company-soc-mdr-siem-soar-xdr-mitre-2026)
