---
title: 主要AIチャットツールのプラン・料金・モデル横断比較(ChatGPT/Gemini/Claude/Copilot)
part: 3
chapter: 第1章 プラン・モデルの選び方
tags: [ChatGPT, Gemini, Claude, Copilot, 料金比較, モデル比較, ツール選定, GPT-6.3, Gemini Helium, Gemini Team, Claude Opus 5.6]
created: 2026-07-06
updated: 2026-12-27
---

# 主要AIチャットツールのプラン・料金・モデル横断比較(ChatGPT/Gemini/Claude/Copilot)

## これは何か

「会社でAIチャットツールを1本契約するなら、ChatGPT・Gemini・Claude・Copilotのどれにすべきか」「個人契約はPlusでいいのか、Claude Proにすべきか」という質問に、単体ツールの解説ページだけでは答えられない。各ツールは料金体系・モデルの呼び方・法人向けガバナンス機能の作り方がそれぞれ異なり、横に並べて初めて「自社にとっての正解」が見えてくる。本ページはChatGPT・Google Gemini・Claude(Anthropic)・Microsoft Copilotの4ツールを、無料/個人有料/法人プランの料金と、モデルラインナップの粒度で横並びにし、選定の判断軸を示す。各ツール単体の詳しい機能解説は末尾の関連トピックに譲る。

## 仕組み・背景

4ツールはいずれも「無料プラン→個人有料プラン→法人プラン」という3層構造を取るが、法人プランへの入り方が大きく異なる点を最初に理解しておく必要がある。

- **ChatGPT・Claude**: 単体の生成AIサービスとして、個人向けプランとは別に法人向けプラン(ChatGPTはBusiness・Enterprise、ClaudeはTeam・Enterprise)を単独契約する。2026年12月時点では両社とも、法人の小規模プランに「標準席(Standard)」と利用量の多い人向けの「上位席(Premium)」があり、1つの組織の中で混在させられる
- **Gemini**: 個人向けの「Google AIサブスクリプション」(Free/Plus/Pro/Ultra 5x/Ultra 20x)と、法人向けの「Google Workspace」(Business Starter/Standard/Plus/Enterprise)へのGemini機能の**同梱**という2つの入口に加え、2026年12月9日に**Workspaceを契約していない会社でも申し込める「Gemini Team」**(Standard席・Premium席)が加わった。ChatGPT Business・Claude Teamと同じ価格帯の法人プランで、Workspaceを使っている会社は従来どおりWorkspaceのプラン経由が基本になる
- **Copilot**: Microsoft 365という基盤ライセンスに対する追加機能という位置づけが強く、単体では原則契約できない。個人向けはMicrosoft 365 Premiumへの統合が進み、法人向けは既存のMicrosoft 365ライセンスに「Microsoft 365 Copilot」を追加する形になる

### 無料プラン比較(2026年12月時点)

| ツール | 主なモデル | できること | 制約 |
|---|---|---|---|
| ChatGPT (Free) | GPT-6 Luna(Free/Goの既定モデル。モデルは選べない) | テキストチャット、画像生成・音声・ファイルアップロード・Deep Research・メモリ・デスクトップ版Codexを制限付きで利用可。難しい質問は「Think」「Think harder」でそのメッセージだけ深く考えさせられる | テキストチャットは無制限(乱用防止の制限あり)だが、推論スライダーのMedium以上やProモデルは使えない。2026年7月22日に自己サーブの広告出稿「Advertise in ChatGPT」が日本を含む7か国・地域向けに開始されており、Free/Goは広告表示の対象になりうる |
| Gemini (Free) | 自動選択のみ(2026年10月9日〜。多くの質問はFlash-Liteで処理され、必要なときだけ上位モデルへ振り分け) | Geminiアプリでのチャット、スキル(旧Gem。個人のGoogleアカウント・18歳以上)、Task(旧Gemini Spark。日本など6か国では有料プランなしで利用可) | 手動でのモデル切り替え不可。2026年12月18日公開のGemini Heliumは自動選択で適していると判断されたときだけ使われ、上位のNeon・Carbonは使えない。旧Gemは個人アカウントでは2026年11月17日に読み取り専用になり、公式ヘルプでは12月17日にGeminiアプリから削除と案内されている |
| Claude (Free) | Sonnet・Haikuのみ(Opus・Fableは不可) | チャット、Projects(5個まで)・Artifacts・Memory、Web検索、ファイル作成・コード実行 | 5時間ごと・週ごとの利用上限が低い。Cowork・Claude Codeは利用不可 |
| Copilot (Free) | OpenAIのGPT系モデル(具体的なモデル構成は[Microsoft Copilotの基本](microsoft-copilot-basics.md)を参照) | ブラウザ・Copilotアプリ・Windows・Edgeでのチャット、画像生成。社内データへのアクセスなし | 2026年4月15日、Word/Excel/PowerPoint/OneNote内蔵のCopilot Chatが**シート数2,000以上の大企業テナントでは無償利用不可**となり有償ライセンスが必須に。2,000シート未満の組織は引き続き無償利用できるが、混雑時は速度が絞られ有償プランへの誘導表示が出る |

### 個人有料プラン比較(2026年12月時点、月額・米ドル/日本円目安)

| ツール | プラン | 価格(USD) | 価格(JPY目安) | 位置づけ |
|---|---|---|---|---|
| ChatGPT | Go | $8 | ¥1,500 | Freeより多いメッセージ・アップロード・画像生成・音声と長いメモリが欲しい個人向け(2026年1月に日本含む170カ国以上へ展開)。モデルはFreeと同じGPT-6 Lunaで、広告が表示されうる |
| ChatGPT | Plus | $20 | ¥3,000 | 業務で日常的に使う標準プラン。チャットはGPT-6 SolのInstant〜Highとチャット向けGPT-6.2、成果物づくり(旧Workタブ)・CodexではGPT-6.3 Astra・GPT-6.2 Solを選べる。Proモデルは含まれず、5時間と週の両方の利用枠が残っている必要がある |
| ChatGPT | Pro(100ドル) | $100 | ¥16,800 | 2026年4月新設。Proモデル(GPT-6 Pro。土台は2026年12月時点でGPT-6.3 Astra)と、GPT-6.3 Astraを最も深く考えさせる最上位段階「Pro」(CodexではUltra)が使える。利用枠は週単位のみ(5時間枠なし)。GPT-6 ProはGPT-5.6 Sol Proと枠を共有 |
| ChatGPT | Pro(200ドル) | $200 | ¥30,000 | 利用量の多いヘビーユーザー向け。GPT-6 Proの週上限に達するとGPT-5.6 ThinkingのMediumに切り替わる |
| ChatGPT | Pro(500ドル) | $500 | ― | 2026年9月29日新設の最上位。応答を高速化する「Ultrafast」を利用できる。Pro各プランには月額最大$500のAPIクレジットが付く(公式料金ページ) |
| Gemini | Google AI Plus | $4.99(2026年6月に$7.99から値下げ) | ¥725(同じく¥1,200から値下げ) | 普段使い向けのGemini Helium(2026年12月18日公開。それまでのGemini 4 Hydrogenから順次置き換え)をメニューから選択可、Deep Research、Taskの利用枠拡大、Google Oneストレージ400GB |
| Gemini | Google AI Pro | $19.99 | ¥2,900 | GeminiアプリでGemini 4 Neonが使える、Deep Research・Taskの利用枠拡大、Google Oneストレージ5TB |
| Gemini | Google AI Ultra 5x | $99.99 | ¥14,500(月払いのみ) | 最上位のGemini 4 Carbon、Neonの上限拡大、Taskの上限引き上げ、Google Oneストレージ20TB |
| Gemini | Google AI Ultra 20x | $199.99(2026年5月に$250から値下げ) | ¥32,000 | 5xよりさらに大きな利用上限、Google Oneストレージ30TB |
| Claude | Pro | $20(年払いなら$17/月=年$200) | ―(日本の消費税10%が別途加算) | 業務での日常利用の標準プラン。Opus・Sonnet・Haiku、Claude Code・Research・Microsoft 365連携を利用可、Projectsは無制限。最上位のFableはプランの利用上限に含まれず、従量制の「使用量クレジット」で利用 |
| Claude | Max(旧Max 5x) | $100(月払いのみ) | ― | 2026年10月末に改称。Pro比で5倍の利用量、月$100分のAPIクレジット付き。Fableは週次上限の最大50%まで追加料金なし |
| Claude | Ultra(旧Max 20x) | $200(月払いのみ) | ― | 2026年10月末に改称。Pro比で週10倍の利用量、本人確認済み(verified)アカウントは5時間ごとの上限なし、月$200分のAPIクレジット付き。Fableは週次上限の最大50%まで追加料金なし |
| Copilot | Microsoft 365 Premium | $19.99 | ― | 旧「Copilot Pro」の後継。Copilot Proは2026年8月1日にサポートを終了し、Premiumまたはpersonal/Family(Copilot同梱)への移行が完了している |

Geminiの次期モデルとして予告されていた「Gemini 3.5 Pro」はGoogleがリリース計画を取りやめ、代わりに2026年9〜11月にGemini 4ファミリー(Argon・Carbon・Hydrogen・Neon)が投入され、12月18日には普段使い向けの新モデル「Gemini Helium」が加わった(Googleは「Hydrogenより高性能で、遅延とコストが小さい」と説明)。Google AI Plusで選べるのは普段使い向けのHeliumまでで、Neonを使うならPro、Carbonを使うならUltraが必要になる。

ChatGPTは2026年12月14日から、Plus・Pro・Businessで「チャット」と「Work」のタブを廃止して1つの画面に統合する変更を順次展開している(Enterpriseはベータ)。統合後は、メッセージ欄のモデル名からスライダーを開き、推論をMedium以上にすると、どのモデルでもファイルの作成・編集や組み込みブラウザを使える。同時にChatGPTとCodexの利用枠も一本化されたが、Instantでのテキストチャットは上限に達しても引き続き使える。

### 法人プラン比較(2026年12月時点、1ユーザー・月額目安)

| ツール | プラン | 価格目安 | 主なガバナンス機能 |
|---|---|---|---|
| ChatGPT | Business Standard席 | 年払い$20/月払い$25(1〜200席) | データの学習非利用が既定、SAML SSO・MFA、管理コンソール・利用分析・支出管理、Codex込み。1席あたり月$20のAPIクレジット(ワークスペース合計$500まで) |
| ChatGPT | Business Premium席 | 年払い$100/月払い$125 | Standard席より大きな利用量で5時間ごとの上限なし。1席あたり月$100のAPIクレジット。Standard席と同じワークスペースで混在可 |
| ChatGPT | Enterprise | 非公開・要見積もり(トークン量ベースの料金・ボリュームディスカウントあり。第三者の報告では実勢$45〜75/席程度) | SCIM自動プロビジョニング、RBAC、IPアローリスト、カスタムのデータ保持期間、10地域から選べるデータレジデンシー、Enterprise Key Management |
| Gemini | Workspace Business Starter | $7〜8.40程度(年払い) | Gemini機能は基本的なチャット中心で範囲が限定的。まず基盤(Gmail/Docs等)を安価に揃えたい小規模組織向け |
| Gemini | Workspace Business Standard | $14程度(年払い) | Gmail/Docs/Sheets/Slides/MeetにGemini標準同梱(2026年に単体アドオンから統合に移行)、学習利用なしが既定 |
| Gemini | Workspace Business Plus | $22程度(年払い) | Standardの機能に加え高度な管理・セキュリティ機能 |
| Gemini | Workspace Enterprise | 非公開・要見積もり | 高度な管理コンソール、DLP等の既存Workspaceセキュリティ機能をAI利用にも適用 |
| Gemini | Gemini Team Standard | 年払い$20/月払い$25(200席まで。Workspace契約は不要) | 会社のデータを学習・広告に使わないのが既定、管理・コスト制御、Microsoft 365とGoogle Workspaceの両方と連携、共有スキル |
| Gemini | Gemini Team Premium | 年払い$100/月払い$125 | Standardの5倍の利用量。オンライン申込のみ |
| Gemini | Gemini Enterprise | $30〜(年払い。営業経由、席数の上限なし) | データ保存地域の指定、高度な利用量・支出管理、組織で共有する利用枠 |
| Claude | Team Standard | 年払い$20/月払い$25(2〜150席) | SSO対応、データの学習非利用が既定、Microsoft 365・Slack等との連携、Claude Code込み、チーム合計で月最大$500のAPIクレジット。Fableは使用量クレジットで利用 |
| Claude | Team Premium | 年払い$100/月払い$125 | Standardの5倍の利用量。Fableは週次上限の最大50%まで追加料金なし。標準・プレミアム席を組織内で混在させることも可能 |
| Claude | Enterprise | $20/席/月(年払い・20席以上)+利用量をAPI料金で請求。個別見積もりのセールス経由プランも継続 | ロールベースのアクセス制御、SCIM、監査ログ、Compliance API、カスタムのデータ保持、IPアローリスト、支出上限 |
| Copilot | Microsoft 365 Copilot Business(アドオン) | 通常$21(年払い、〜300ユーザー)。公式料金ページでは割引価格$18(年払い)、月払いは$25.20。Microsoftの割引オファーは2026年7月1日〜12月31日の申込・初年度限定 | 既存M365ライセンスへの追加が前提。Work IQ・既製エージェント・モデル選択オプションあり |
| Copilot | Business Standard/Premium with Copilot(バンドル) | Standard $23.50・Premium $32(年払い、300ユーザーまで)。月払いはそれぞれ$28.20・$38.40 | 2026年7月1日にSMB向け恒久プランとして正式化。M365本体とCopilotを1本の契約にまとめられ、単体アドオンを別途足すより割安になるケースが多い |
| Copilot | Microsoft 365 Copilot Enterprise | $30程度(年払い) | 大規模組織向け。2026年5月GA の上位バンドル「Microsoft 365 E7」($99/席)はM365 E5・Copilot・Entra Suite・Agent 365を一本化 |

ChatGPT Business・Claude Team/Enterprise・Copilot Business系の価格は各社の公式料金ページに掲載されているが、ChatGPT Enterprise・Workspace Enterprise・Copilotの大企業向けは非公開の個別見積もりが基本で、上記は第三者情報も含む目安である点に注意する。

#### Google Workspaceを使っていない会社の新しい選択肢:Gemini Team

2026年12月に始まったGemini Teamにより、「Geminiを会社で使うにはWorkspaceごと契約する」という前提は崩れた。同じ価格帯の3製品を、公式ページで確認できる範囲で並べると次のようになる(2026年12月27日確認)。

| 項目 | ChatGPT Business | Claude Team | Gemini Team |
|---|---|---|---|
| 標準席(年払い/月払い) | $20 / $25 | $20 / $25 | $20 / $25 |
| 上位席(年払い/月払い) | $100 / $125 | $100 / $125 | $100 / $125 |
| 人数 | 1〜200席 | 2〜150席 | 200席まで |
| 標準席と上位席の混在 | できる | できる | 申込後に標準⇔上位の切り替えはできない(混在の可否は公式ページに記載なし) |
| 使えるモデル | OpenAIのモデル | Claude | Geminiに加え、Claudeなど他社モデルも選べる。ただし他社モデルは、管理者が従量課金をオンにするまで使えない |
| 上限に達したとき | Instantでのチャットは継続 | 使用量クレジットで追加 | エージェントや予約実行は止まり、通常のチャットは使える。従量課金は既定でオフ |

Gemini Teamを検討するときは、次の2点を申込画面で確かめる。

- **申し込めるメールアドレス**: 個人用アドレスや、すでに個人のGoogleアカウント・Workspaceに結び付いたアドレスでは申し込めない
- **無料試用の有無**: 発表時の公式ブログは「Standardは5席まで30日間無料」と案内しているが、申込手順の公式説明では「登録と同時に課金が始まる」となっており、食い違っている

### モデルラインナップの対応表(2026年12月時点)

各社ともモデル名が数か月おきに変わるため、「今どのグレードの頭脳を使っているか」という**役割**で対応させると理解しやすい。

| 役割 | ChatGPT | Gemini | Claude |
|---|---|---|---|
| 軽量・高速(単純作業向け) | GPT-6 Luna(Free/Goの既定) | Flash-Lite(無料版の自動選択で多く使われる) | Claude Haiku 5.5 |
| 標準・汎用 | GPT-6 Sol(有料プランのチャット。Instant〜Extra Highで考える深さを調整)/チャット向けGPT-6.2/GPT-6.2 Sol | Gemini Helium(2026年12月18日〜。Plus以上でメニューから選択可、無料版は自動選択時のみ) | Claude Sonnet 5.6(2026年12月21日〜) |
| 高性能・推論(reasoning) | GPT-6.3 Astra(2026年12月11日から段階提供。成果物づくり・Codex向け) | Gemini 4 Neon(Pro以上) | Claude Opus 5.6(Pro以上、2026年12月21日〜。Anthropicが多くの業務の出発点として推奨) |
| 最上位 | GPT-6 Pro(GPT-6.3 Astraが土台。Proプランと、Proモデルのアクセスがあるワークスペース) | Gemini 4 Carbon(Ultra) | Claude Fable 5.2(有料プラン。Max・Ultra・Premium席は週次上限の50%まで定額内、Pro・Standard席は使用量クレジット) |

Copilotは自社でモデルを開発・提供するのではなく、OpenAIのGPT系を既定にしつつ、2026年3月のAnthropicとの提携以降はClaude系も選べる「マルチベンダーの窓口」という立ち位置にある。選べるモデルはアプリや契約によって異なるため、詳細は[Microsoft Copilotの基本](microsoft-copilot-basics.md)を参照する。

ChatGPTは前述のチャット/Work統合が順次展開中のため(Enterpriseはベータ。Free/Goは発表の対象に挙がっていない)、統合前の画面が残っているアカウントでは、通常のチャット(GPT-6 Sol/GPT-6 Pro)とWork・Codex(GPT-6.3 Astra・GPT-6.2 Sol)で選べるモデルが別になっている。Geminiは無料版が自動選択のみで、上位モデルを指定するには有料プランが前提。普段使い向けのモデルはHydrogenからHeliumへ入れ替わりつつあり、アプリのメニューでは「Everyday help」のような用途名で表示される。Claudeは最上位のFableだけが定額の利用枠とは別扱い(Max・Ultra・TeamのPremium席は週次上限の最大50%まで定額内、Pro・TeamのStandard席は使用量クレジット)で、普段はOpus 5.6を使う設計になっている。

## 使いどころ・使い分け

### 無料→個人有料→法人、乗り換えのサイン

| 状況 | 判断 |
|---|---|
| 試しに使ってみたい、月に数回程度の利用 | 無料プランで十分。ただし従業員2,000人以上の大企業がCopilotを使う場合は、Word/Excel/PowerPoint内蔵チャットが2026年4月以降ほぼ有料専用になった点に注意 |
| 1日に何度も利用上限に達する、軽量モデルへの自動切替が頻発する | 個人有料プラン(Plus/AI Plus・AI Pro/Pro/Premium)へ移行するサイン |
| 高度な推論モデル(Thinking/Deep Think/Opus級)を毎日のように使う、コーディングや大量調査で上限を頻繁に超える | 上位プラン(ChatGPT Pro/Google AI Ultra/Claude Max・Ultra)、法人ならChatGPT BusinessやClaude TeamのPremium席への切り替えを検討。Premium席は利用量の多い人だけに割り当てられる |
| 会社の機密情報・顧客情報を扱うようになった | 個人向けプランのままにせず、法人プラン(Business/Team/Workspace/Copilot Business以上)への移行を検討する最大のサイン。個人向けプランにはSSOやデータレジデンシーの指定機能がない |
| 従業員が数十〜数百人規模で、監査ログ・SCIM自動プロビジョニング・データ保存地域の指定が必要 | Enterprise級プラン(ChatGPT Enterprise/Workspace Enterprise/Claude Enterprise/Copilot Enterprise)を検討する。Team/Business級ではSSOはあっても監査ログ・SCIMは未対応というケースが多い(ChatGPT・ClaudeともSCIMはEnterpriseの機能として案内されている) |

### どの業種・環境ならどのツールが向くか

| 状況 | 向いているツール | 理由 |
|---|---|---|
| すでにMicrosoft 365(Word/Excel/Outlook/Teams)を全社導入している | Microsoft Copilot | 追加のID管理・請求体系が不要で、既存の業務アプリの中でそのまま使える |
| Workspaceは使っていないが、GeminiとClaudeなど複数社のモデルを1つの契約で試したい | Gemini(Team) | Workspaceの契約なしで申し込め、Microsoft 365とも連携できる。他社モデルは従量課金の設定が前提になる |
| すでにGoogle Workspaceを全社導入している | Gemini | Business Standard以上ならGmail/Docs/Sheets等にGemini機能が同梱され、追加のセキュリティ設定が最小限で済む |
| 特定ツールに縛られておらず、汎用的な対話・アイデア出しの質を重視 | ChatGPT | ユーザー数・エコシステム(Projects、プラグイン、Codex等)が大きく、情報も充実している。カスタムAIの「GPTs」は2026年12月11日に標準の退役日を迎え、後継はプラグイン(スキル)に移った |
| 長文の読解・要約・契約書チェック・構造的な文章作成の精度を特に重視 | Claude | 長文処理や日本語の文章生成の評価が高く、2026年11〜12月にFable 5.2・Opus 5.6・Sonnet 5.6へ主力モデルが刷新された。Claude Code・Cowork等のエージェント機能も展開が早い |
| ソフトウェア開発を大量に自動化したい | ChatGPT(Codex)またはClaude(Claude Code) | いずれもコーディング特化のエージェント機能を主力プランに統合している。Office/Workspace系のCopilot・Gemini単体では専用性が低い |

### 乗り換え・複数契約の考え方

「1本化」か「併用」かは、組織の情報システム部門の管理コストと、現場が求める専門性のどちらを優先するかで決まる。

- **1本化が向くケース**: 管理コンソール・ID管理・請求を一元化したい、社内のAIリテラシーがまだ高くなく選択肢を絞りたい場合。多くの企業はまず「既存の業務基盤(M365またはWorkspace)に付随するツール」を全社の標準にするところから始める
- **併用が向くケース**: 全社標準ツール(Copilot/Gemini)に加えて、コーディング部門だけClaude Code/Codexを追加契約する、広報・法務など文章品質を特に重視する部署だけClaude Proを追加する、といった「用途特化の少数精鋭契約」を重ねる形。契約数が増えるほど費用対効果の管理は煩雑になるため、追加契約は「その部署で明確に上限に達している」「その業務でツール横断の比較検証をした結果、明確な差があった」といった根拠を伴わせるのが望ましい

## 実務での使い方

### 選定の進め方(社内提案の骨子)

1. まず自社の業務基盤(Microsoft 365かGoogle Workspaceか、どちらでもないか)を確認する
2. 基盤がある場合は、その基盤に付随するCopilot/Geminiを第一候補として費用対効果を見積もる(既にライセンス費用を払っている基盤への追加コストで済むため)
3. 基盤に依存しない全社ツールとしてChatGPT/Claudeを検討する場合は、無料または個人Plusプランで数週間試用し、実際の利用頻度と上限到達の頻度を確認したうえでBusiness/Team級への契約を判断する
4. 情報を扱う部署(法務・人事・経理等)がある場合は、法人プランのデータ学習利用オプトアウトの既定値・SSO対応・データ保存地域の指定可否を必ず比較する

### 法人導入で確認すべき項目チェックリスト

- **データの学習利用**: 個人向け無料/Plus級プランでは既定でオプトアウトされていない場合がある(要契約規約確認)一方、法人向けBusiness/Team級以上は既定で「学習に利用しない」設定になっているのが4社共通の傾向
- **SSO(シングルサインオン)**: ChatGPT Business、Claude Team、Copilot(M365経由)、Gemini(Workspace経由)のいずれも法人プランからSSOに対応。ただしSCIMによる自動プロビジョニングや監査ログは、いずれのツールも「一段上のEnterprise級プラン」でなければ使えないことが多い
- **管理コンソール**: 利用状況の可視化、部署単位のアクセス制御、利用上限の設定ができるか
- **既存基盤との統合コスト**: CopilotはM365のライセンスが前提で、GeminiもWorkspace経由が基本(契約がない会社向けにGemini Teamがある)。ChatGPT/Claudeは基盤に依存しない分、SSO連携などを個別に設定する手間がある

### コピペで使える比較検討メモの型

社内で複数ツールを比較する際、以下のような表形式で整理すると意思決定が速い。

```
【AIチャットツール選定メモ】
比較対象: ChatGPT Business / Gemini(Workspace Business Plus または Gemini Team) / Claude Team / Copilot Business

1. 現状の業務基盤: (M365 / Google Workspace / どちらでもない)
2. 想定利用部署と人数: 
3. 扱うデータの機密度(社外秘・個人情報の有無): 
4. 重視する用途(文章作成・コーディング・データ分析・Office連携等): 
5. 各ツールの月額見積もり(人数×単価): 
6. SSO・データ学習オプトアウト・データ保存地域の対応状況: 
7. トライアル期間中の利用上限到達頻度: 
→ 結論: 
```

## 注意点・よくある誤解

- **価格・モデル名は非常に頻繁に変わる**: 2026年秋以降だけでも、ChatGPTはGPT-6(9月)・GPT-6.2(11月)・GPT-6.3 Astra(12月)とチャット/Workの統合(12月)、GeminiはGemini 4ファミリー(9〜11月)とGemini Helium(12月)、ClaudeはOpus・Sonnet・Haiku 5.5(9〜10月)とFable 5.2(11月)、Opus・Sonnet 5.6(12月)へ主力が入れ替わり、ClaudeはMax 5x/20xをMax/Ultraへ改称、ChatGPT BusinessにはPremium席が、GeminiにはWorkspace不要のTeamプランが加わった。Google AI Plusも6月に値下げされている。本ページの数値は執筆時点の目安で、契約前には必ず各社の公式ページで確認する
- **「Copilotは無料でOfficeにAIが使える」は組織規模によって答えが変わる**: 2026年4月以降、Word・Excel・PowerPoint・OneNote内蔵のCopilot Chatは、従業員2,000人以上の大企業テナントでは無償利用不可(有料ライセンス必須)になった一方、2,000人未満の組織は引き続き無償利用でき、混雑時に速度制限とアップグレード案内が出る程度にとどまる。自社の規模でどちらに該当するかを必ず確認する
- **GeminiはWorkspaceの契約形態によって「同じGemini」でも使える範囲が違う**: Business Starterは機能が制限され、Standard/Plus以上で本格的にDocs/Sheets等に統合される。「Gemini=Google Workspaceなら全部使える」と思い込まない
- **法人プランでも「Team/Business級」と「Enterprise級」でガバナンス機能の段差が大きい**: SSOはTeam/Business級でも対応するツールが多いが、監査ログ・SCIM・データレジデンシーの指定はEnterprise級でなければ使えないケースが目立つ。「SSOがあるから十分」と判断せず、必要な統制レベルを事前に洗い出す
- **Enterprise級の価格は基本的に非公開**: ネット上の推計額(本ページの数値含む)はあくまで目安。正式な見積もりは各社の営業窓口経由でしか取得できない。例外的にClaude Enterpriseは席料($20/席/月)が公開されているが、席料に加えて利用量がAPI料金で請求されるため、利用量が読めないうちは総額が見えにくい点に注意する
- **「APIクレジット付き」は無料の上乗せではなく予算管理の対象**: 2026年12月時点では、ChatGPT Pro・Business、Claude Max・Ultra・Teamに月額のAPIクレジットが付く。社内でAPIを使う部署がある場合は、誰がどのクレジットを使うかを決めておかないと、請求の内訳が追えなくなる。公式ページでも「変更されうる特典」と注記されている
- **年末年始に期限が切れる割引がある**: Microsoft 365 Copilot Businessの割引($21→$18)は2026年12月31日の申込までで、適用は初年度のみ。Google Workspaceは2027年1月9日〜4月9日の表示価格が3か月間半額(Standardは$14→$7)で、4月9日以降は通常価格に戻る。稟議には割引後ではなく**通常価格の年額**を書き、割引は別枠で示す
- **モデルの「賢さ」だけで選ぶと業務基盤との統合コストを見落とす**: 単体の生成品質ではClaude/ChatGPTが優位という評価が多いが、既存の業務基盤(M365/Workspace)との統合コストや情報システム部門の運用負荷を無視すると、導入後に「使われない高性能ツール」になりがちである
- **カスタムAIの作り方も「プラン選び」に影響する**: ChatGPTのGPTsは2026年12月11日に標準の退役日を迎え(FedRAMPと延長承認済みの一部Enterpriseは2027年2月28日)、個人アカウントのGeminiのGemもスキルへ移行した(Workspaceは2027年3月まで)。「GPTsやGemを作れるから○○プラン」という選び方はもう成り立たない。各社のスキル・プロジェクトの比較は[カスタムAI機能の比較と使い分け](../part06-custom-ai/custom-ai-tools-comparison.md)を参照
- **Copilotは「既存M365への単体アドオン」と「Copilot込みの新バンドル」を混同しやすい**: 2026年7月にBusiness Standard/Premium with Copilotという300ユーザーまでのバンドルSKUが恒久化されたが、既にM365 Business Standard/Premiumを契約済みの組織は単体アドオンを追加する形になり、どちらが安いかは既存契約の切替コスト次第で変わる。新規契約か既存契約への追加かで必ず両方の総額を比較する

## 最初の一歩

自社(または自分)が今契約しているAIチャットツールのプラン名と月額を一度書き出し、本ページの「無料プラン比較」「個人有料プラン比較」の表と照らして、上限到達の頻度や必要なガバナンス機能とプランが見合っているかを確認してみる。

## 関連トピック

- [ChatGPTのプラン比較](chatgpt-plan-comparison.md)
- [ChatGPTのモデル一覧と使い分け](chatgpt-model-lineup.md)
- [Google Geminiの基本](google-gemini-basics.md)
- [Claude(Anthropic)の基本](claude-basics.md)
- [Microsoft Copilotの基本](microsoft-copilot-basics.md)
- [カスタムAI機能の比較と使い分け](../part06-custom-ai/custom-ai-tools-comparison.md)

## 更新履歴

### 2026-12-27: Gemini Team(Workspace不要の法人プラン)を追加し、Claude 5.6世代に更新
- **内容**: 2026年12月9日に始まったGemini Team Standard/Premiumを法人プランとして追加し、ChatGPT Business・Claude Teamとの3社比較表、申込条件、無料試用の案内の食い違いを記載。モデル対応表をClaude Opus 5.6・Sonnet 5.6(12月21日公開)に更新。年末年始に期限が切れる割引の注意点を追加し、各社の公式料金ページで既存の価格を再確認
- **出典**: [Google公式: Google AI subscriptions](https://gemini.google/subscriptions/)、[Google Cloud: Gemini Enterprise](https://cloud.google.com/gemini-enterprise)、[Google Cloud Blog: What's new in Gemini agent](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent)、[Gemini Team: Sign up](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/sign-up)、[Gemini Team: Quotas and overages](https://docs.cloud.google.com/gemini-enterprise/client/team/quotas-and-overages)、[Google Workspace: 料金](https://workspace.google.com/intl/ja/pricing)、[Anthropic公式: Plans & Pricing](https://claude.com/pricing)、[Claude: Changelog](https://claude.com/changelog)、[OpenAI: ChatGPT Business pricing](https://openai.com/business/pricing)、[Microsoft 365 Copilot Pricing公式](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing)

### 2026-12-20: Gemini Helium・Gemのスキル移行、ChatGPTのチャット/Work統合とBusiness Premium席、Claude・Copilotの公式料金を反映して最新化
- **内容**: Geminiの無料行の「Gems」をスキル(旧Gem)に、Plus行と対応表の「Gemini 4 Hydrogen」を2026年12月18日公開のGemini Heliumに更新。ChatGPTはFree/Goの既定をGPT-6 Lunaに訂正し、GPT-6.3 Astra(12月11日〜)、GPT-6 Proの土台がGPT-6.3 Astraであること、12月14日からのチャット/Workタブ統合とChatGPT・Codexの利用枠一本化、Business Standard/Premium席(1〜200席、APIクレジット)、Enterpriseの機能、GPTsの退役(12月11日)を反映。Claudeは公式料金ページに合わせてMax・Ultraの月払いのみ・APIクレジット、Team Premium席のFable、Freeのプロジェクト5個、Enterpriseの機能を更新。CopilotはBusiness系の月払い価格と割引の申込期限(12月31日)を追記。APIクレジットに関する注意点を追加
- **出典**: [Google公式ブログ: Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)、[Gemini Apps Help: About the transition from Gems to skills](https://support.google.com/gemini/answer/18560919?hl=en)、[Google One: Google AI プラン](https://one.google.com/intl/ja_jp/about/google-ai-plans/)、[Google公式: Google AI subscriptions](https://gemini.google/subscriptions/)、[OpenAI Help Center: Choosing a model in ChatGPT](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt)、[OpenAI Help Center: ChatGPT — Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)、[ChatGPT Pricing](https://chatgpt.com/pricing)、[OpenAI: ChatGPT Business pricing](https://openai.com/business/pricing)、[OpenAI Help Center: Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)、[Anthropic公式: Plans & Pricing](https://claude.com/pricing)、[Claude Help Center: Claude Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-5-on-your-plan)、[Microsoft 365 Copilot Pricing公式(en-us)](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing)、[Microsoft: Copilot pricing for individuals](https://www.microsoft.com/en-us/copilot/pricing/individuals)

### 2026-11-23: 料金・モデルラインナップを2026年11月時点の最新状況に更新
- **内容**: ChatGPT(チャットはGPT-6 Sol/GPT-6 Pro、Work・CodexはGPT-6.2 Astra・Sol、Pro 500ドルとUltrafast)、Gemini(Gemini 4ファミリー、無料版の自動選択一本化、Taskの無料提供、Google AI Plusの¥725への値下げ、各プランで使えるモデル)、Claude(5.5世代とFable 5.2、Max/Ultraへの改称とFableの扱い、Team 2〜150人)、Copilot(Business割引の適用期間)を反映して無料・個人有料・法人・モデル対応表を更新。Copilotの具体的なモデル名は各論ページに委ね、対応表から外した
- **出典**: [OpenAI Help Center: GPT-6 and other models in ChatGPT](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt)、[OpenAI: Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/)、[Google One: Google AI プラン](https://one.google.com/intl/ja_jp/about/google-ai-plans/)、[9to5Google: Gemini free users move to Auto](https://9to5google.com/2026/10/09/gemini-auto-free-users/)、[Google公式ブログ: Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)、[ケータイ Watch: 「Google AI Plus」が月額725円に値下げ](https://k-tai.watch.impress.co.jp/docs/news/2115643.html)、[PC Watch: Google AI Ultra 5x新設](https://pc.watch.impress.co.jp/docs/news/2110129.html)、[Anthropic公式: Plans & Pricing](https://claude.com/pricing)、[Claude Help Center: What is the Ultra plan?](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)、[Anthropic: Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)

### 2026-08-20: 料金・モデルラインナップを2026年8月時点の最新状況に更新
- **内容**: ChatGPT(8月6日にGPT-5.5 Instant/GPT-5.6 Sol系の区別を廃止しSol 1本+思考量スライダーに統合、同時にFree/GoがGPT-5.6 Lunaへ切替・テキスト無制限化)、Gemini(8月13日投入のGemini 3.7 Flashとその位置づけ、Google AI Ultraの5x/20xを$99.99/$199.99・ストレージ20TB/30TBで精緻化、Workspace Business Starter層を追加)、Claude(7月24日投入のClaude Opus 5がMaxの既定・Proの最上位に、Sonnet 5の$2/$10価格を8月10日に恒久化し予定していた値上げを撤回)、Copilot(7月下旬にClaude Opus 5・Claude Fable 5をモデル選択肢に追加、7月1日にBusiness Standard/Premium with CopilotのSMBバンドルを恒久化、Copilot Proのサポート終了完了)を裏取りし、各比較表・モデル対応表・注意点を最新化した
- **出典**: [OpenAI: Improving GPT-5.6 Sol in ChatGPT—and expanding access to GPT-5.6 Luna for free users](https://openai.com/index/improving-gpt-5-6-sol-in-chatgpt/)、[9to5Mac: OpenAI updating ChatGPT with a smarter GPT-5.6 Sol and unlimited free chats](https://9to5mac.com/2026/08/06/openai-updating-chatgpt-with-a-smarter-gpt-5-6-sol-and-unlimited-free-chats/)、[9to5Google: Gemini 3.7 Flash launch](https://9to5google.com/2026/08/13/gemini-3-7-flash-launch/)、[Bloomberg: Google Unveils Gemini 3.7 Flash Model as Gemini 3.5 Pro Delay Persists](https://www.bloomberg.com/news/articles/2026-08-13/google-debuts-new-gemini-flash-while-top-ai-model-still-delayed)、[9to5Google: Google clarifies its slightly confusing pair of AI Ultra plans](https://9to5google.com/2026/05/25/google-one-ai-ultra-clarification/)、[Engadget: The Google AI Ultra plan now starts at $100 a month](https://www.engadget.com/2176060/the-google-ai-ultra-plan-now-starts-at-100-a-month/)、[Anthropic: Introducing Claude Opus 5](https://www.anthropic.com/news/claude-opus-5)、[TechCrunch: Anthropic launches Opus 5](https://techcrunch.com/2026/07/24/anthropic-launches-opus-5/)、[explainx.ai: Claude Sonnet 5 Pricing Locked at $2/$10](https://explainx.ai/blog/anthropic-sonnet-5-permanent-pricing-august-2026)、[Microsoft Community Hub: Available today: Anthropic Claude Opus 5 in Microsoft 365 Copilot](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/available-today-anthropic-claude-opus-5-in-microsoft-365-copilot/4540524)、[Windows Forum: Microsoft 365 Business Plans With Copilot Go Permanent for SMBs](https://windowsforum.com/threads/microsoft-365-business-plans-with-copilot-go-permanent-for-smbs-july-2026.425116/)、[Microsoft 365 Copilot Pricing公式(en-us)](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing)

### 2026-07-23: 料金・モデルラインナップを2026年7月時点の最新状況に全面更新
- **内容**: ChatGPT(GPT-5.6 Sol/Terra/Luna投入とPro二段階の詳細、Business/Enterprise料金)、Gemini(AI Plusの値下げ・ストレージ倍増、Ultraの5x/20x再編、Gemini 3.6 Flash/3.5 Flash-Lite投入とGemini 3.5 Pro延期)、Claude(Sonnet 5への刷新、Fable 5の一時停止・復旧、Enterpriseのセルフサーブ化)、Copilot(GPT-5.6採用、Anthropicモデル追加、Office無償提供の組織規模別の扱い、E7バンドル)を裏取りし、日本円の目安価格も追加。無料・個人有料・法人プランの比較表とモデル対応表、注意点の記述を総入れ替えした
- **出典**: [OpenAI: GPT-5.6](https://openai.com/index/gpt-5-6/)、[OpenAI Help Center: GPT-5.6 in ChatGPT](https://help.openai.com/en/articles/20001354)、[TechCrunch: ChatGPT finally offers $100/month Pro plan](https://techcrunch.com/2026/04/09/chatgpt-pro-plan-100-month-codex/)、[GIGAZINE: ChatGPT新Proプラン](https://gigazine.net/gsc_news/en/20260410-chatgpt-new-pro-subscription/)、[OpenAI: Testing ads in ChatGPT](https://openai.com/index/testing-ads-in-chatgpt/)、[Google公式ブログ: Everything new in our Google AI subscriptions, fresh from I/O 2026](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/)、[Google (X/@NewsFromGoogle): AI Plus値下げとストレージ倍増](https://x.com/NewsFromGoogle/status/2064066310393209100)、[Impress Watch: Google AI Plusが725円に値下げ](https://www.watch.impress.co.jp/docs/news/2115528.html)、[9to5Google: Gemini 3.6 Flash launch](https://9to5google.com/2026/07/21/gemini-3-6-flash-launch/)、[9to5Google: Gemini 3.5 Pro delays](https://9to5google.com/2026/07/16/gemini-3-5-pro-delays/)、[Anthropic: Redeploying Claude Fable 5](https://www.anthropic.com/news/redeploying-fable-5)、[Anthropic: Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5)、[Anthropic Platform Docs: Introducing Claude Fable 5 and Claude Mythos 5](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)、[tl;dv: Claude Enterprise Pricing 2026](https://tldv.io/blog/claude-enterprise-pricing/)、[Tygart Media: Claude Team Pricing 2026](https://tygartmedia.com/claude-team-pricing-2026-standard-premium-seats/)、[Microsoft 365 Copilot Pricing公式(ja-jp)](https://www.microsoft.com/ja-jp/microsoft-365-copilot/pricing)、[Computerworld: Microsoft backtracks on Copilot Chat access in M365 apps](https://www.computerworld.com/article/4150022/microsoft-backtracks-on-copilot-chat-access-in-m365-apps.html)、[gHacks: Microsoft Removes Copilot Chat From Office Apps for Unlicensed Users on April 15](https://www.ghacks.net/2026/03/18/microsoft-removes-copilot-chat-from-office-apps-for-unlicensed-users-on-april-15/)、[IT Pro: Microsoft 365 E7](https://www.itpro.com/software/microsoft-365-e7-ai-enterprise-bundle)、[Microsoft 365 Blog: Expanding model choice in Microsoft 365 Copilot](https://www.microsoft.com/en-us/microsoft-365/blog/2025/09/24/expanding-model-choice-in-microsoft-365-copilot/)、[OpenAI: GPT-5.6 is now the preferred model in Microsoft 365 Copilot](https://openai.com/index/gpt-5-6-preferred-model-microsoft-365-copilot/)

### 2026-07-06: 初版執筆
- **内容**: ChatGPT/Gemini/Claude/Copilotの無料・個人有料・法人プランの料金とモデルラインナップ(軽量・標準・高性能・最上位)を横並びで整理し、乗り換えの判断基準・法人導入チェックリスト・日本企業での選定傾向・複数契約の考え方をまとめた
- **出典**: [Google公式ブログ: Everything new in our Google AI subscriptions, fresh from I/O 2026](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/)、[Claude公式: Plans & Pricing](https://claude.com/pricing)、[Claude Help Center: Choose a Claude plan](https://support.claude.com/en/articles/11049762-choose-a-claude-plan)、[Microsoft 365 Copilot Pricing公式](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing)、[Microsoft Community Hub: Claude + GPT | Multi-model intelligence in Copilot](https://techcommunity.microsoft.com/blog/microsoftmechanicsblog/claude--gpt--multi-model-intelligence-in-copilot/4509773)、[Google DeepMind: Gemini 3 Flash](https://blog.google/products/gemini/gemini-3-flash/)、[Google Workspace Help: Google Workspace with Gemini FAQ](https://knowledge.workspace.google.com/admin/gemini/gemini-for-google-workspace-faq)
- **注記**: 法人プラン(特にEnterprise級)の価格は非公開の個別見積もりが基本であり、本ページの数値は複数の第三者情報に基づく目安。契約前には必ず各社の公式最新情報([ChatGPT](https://chatgpt.com/pricing)、[Gemini](https://gemini.google/subscriptions/)、[Claude](https://claude.com/pricing)、[Microsoft 365 Copilot](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing))を確認すること
