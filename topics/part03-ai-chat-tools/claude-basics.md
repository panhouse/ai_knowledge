---
title: Claude(Anthropic)の基本
part: 3
chapter: 第5章 主要ツール各論
tags: [Claude, Anthropic, Claude Code, Cowork, Claude Duet, メモリ, モデルラインナップ]
created: 2026-07-05
updated: 2026-12-22
---

# Claude(Anthropic)の基本

## これは何か

Claudeは、AI企業Anthropic(アンソロピック)が開発する生成AIで、ChatGPT(OpenAI)、Gemini(Google)と並ぶ三大LLM(大規模言語モデル。文章生成AIの基盤技術)の一つ。「ChatGPTは知っているが、Claudeは何が違うのか分からない」という人が多いが、実はモデル名の付け方・プラン構成・強みの傾向がそれぞれ異なる。ここではClaudeのラインナップと、他ツールとの使い分けの目安を整理する。

## 仕組み・背景

Anthropicは2021年に元OpenAIの研究者らが設立したAI企業で、AIの安全性を重視した開発方針を掲げているのが特徴。Claudeは個人向けチャットサービスの**claude.ai**(Web・スマホアプリ・デスクトップアプリ)と、開発者・企業がシステムに組み込むための**Claude API**(開発者向けの従量課金サービス)の2系統で提供されており、この2つは契約・請求が別立てになっている(ChatGPTの「ChatGPT Plus」契約と「OpenAI API」の従量課金が別会計であるのと同じ構造)。

モデル名は「Opus(オーパス、大作)」「Sonnet(ソネット、定型詩)」「Haiku(俳句)」という文学・音楽の形式名をグレード(性能・価格帯)として使い、最上位には「Fable(寓話)」というシリーズ名が使われている。世代を表す数字(例: Opus 5 → Opus 5.5)は数か月単位で更新されることが多く、名称・価格ともに変更頻度が高い。2026年は6〜7月に「5」世代(Sonnet 5・Opus 5)が出そろった後、9月22日に「Opus 5.5」、9月28日に「Sonnet 5.5」、10月7日に「Haiku 5.5」が登場し、さらに12月21日には「Opus 5.6」「Sonnet 5.6」が公開された。Opus 5.5はOpus 5より入力・出力の単価が2割下がり(Anthropicは典型的な使い方で約40%安く動かせると説明)、Sonnet 5.5は価格を据え置いたまま出力速度が30%以上向上し、Haiku 5.5はHaiku 4.5より平均で約75%安く動かせる。最上位の「Fable」シリーズも、2026年6月のFable 5、9月1日のFable 5.1に続き、11月9日に「Fable 5.2」が登場した。Fable 5.1より出力が最大30%速くなり、API価格も1M tokensあたり入力$10→$8・出力$50→$40に下がっている。Opus 5.6とSonnet 5.6は前世代と同じ価格のまま、図表・画面の読み取りや立体の把握、資料の照合の丁寧さが向上したと説明されている。Anthropic自身は「多くの業務はOpus 5.6から始め、それでも足りない難しい作業だけFable 5.2に上げる」使い方を勧めている(2026年12月時点)。軽い作業はSonnet 5.6・Haiku 5.5に下げる。なおFable 5.2と同時に「Mythos 5.2」も公開されたが、サイバーセキュリティ・生命科学といったデュアルユース(軍民両用)分野の審査プログラム(Cyber Verification Program・Life Sciences Verification Program)で認定された組織だけに限定提供されるため、一般の業務利用者が直接選ぶ対象ではない。

## 使いどころ・使い分け

ChatGPT・Gemini・Claudeはいずれも汎用的なチャットAIで機能は重なる部分が多いが、傾向としては次のような違いがよく挙げられる(断定的な優劣ではなく「得意寄り」の目安)。

| 軸 | 傾向として強いツール |
|---|---|
| 長い資料の要約・大規模なコード生成、込み入った指示への追従 | Claude |
| コーディング・自律的なエージェント作業(ターミナルでの開発支援、フォルダ内のファイルを横断した事務作業など) | Claude(Claude Code、Claude Cowork)、ChatGPT(Codex系) |
| Google Workspace(Gmail・スプレッドシート・ドキュメント等)との連携 | Gemini |
| プラグインの豊富さ、画像生成や音声など汎用性の幅広さ | ChatGPT |
| 手元の資料だけを根拠にした正確なリサーチ | Gemini(NotebookLM) |

いずれのツールも短期間で機能追加が続くため、「今どのツールが強いか」は流動的。業務で使い分ける場合は、まず今の作業に必要な機能(社内ツール連携か、長文処理か、コーディングか)から選び、複数ツールを併用するのが現実的。

## 実務での使い方

### 料金プラン(claude.ai、2026年12月時点の目安)

| プラン | 月額目安 | 主な違い |
|---|---|---|
| Free | $0 | 使えるモデルはSonnet・Haikuのみ(Opus・Fableは不可)。既定はSonnet 5.6。Projects・Artifacts・Memory(会話の記憶)は2026年前半にFreeプランへも開放され、Web検索・ファイルアップロードも利用できるが、利用量の上限が低い。Cowork・Claude Codeは利用不可 |
| Pro | $20(年払いなら$17/月相当) | Freeより多い利用量。Opus・Sonnet・Haikuを利用可。最上位のFableは定額の利用枠に含まれず、従量制の「使用量クレジット(usage credits)」を消費して使う。Claude Cowork・Claude Codeも利用できる |
| Max | $100 | 旧称「Max 5x」(2026年10月末に改称、料金は据え置き)。Pro比で5倍の利用量。Fableは週次上限の最大50%まで追加料金なしで利用可。毎月$100分のAPIクレジット付き |
| Ultra | $200 | 旧称「Max 20x」(2026年10月末に改称、料金は据え置き)。Pro比で週10倍の利用量。審査を通った(verified)アカウントは5時間ごとの上限がない。Fableは週次上限の最大50%まで追加料金なし。毎月$200分のAPIクレジット付き |
| Team(Standard席) | 1人$25/月(年払いで$20/月相当) | 2〜150人のチーム向け。管理機能・一括請求・プロジェクトの組織内共有。Claude Code・Cowork・Microsoft 365やSlack等との連携も利用可。Fableは使用量クレジットで利用 |
| Team(Premium席) | 1人$125/月(年払いで$100/月相当) | Standard席の5倍の利用量。Fableは週次上限の50%まで含まれる。コーディングなど利用量が多いメンバー向け |
| Enterprise | 座席$20/月(年払い・最低20席)+使用量は別途API料金で請求 | SSO・監査ログ・カスタムのデータ管理など大企業向け機能。使用量が変動する組織向け。Compliance API(会話・セッション内容の監査用API)の対象がCowork・Claude Codeにも拡大した(2026年8月、ベータ) |

プラン名・利用量の表記は2026年10月末に変わったばかりで、ネット上の解説には旧名称(Max 5x/Max 20x)が残っている。契約前に必ず[Anthropic公式の料金ページ](https://claude.com/pricing)で最新の金額・条件を確認すること。料金・利用上限はAnthropicの発表頻度が高く、日本向けには2026年4月から消費税が別途請求される運用になっている。

### 個人向けプランで使えるモデル

2026年12月時点で、FreeプランはSonnet・Haikuのみで、Opus・Fableは使えない(既定は12月21日公開のSonnet 5.6)。Pro以上(Pro・Max・Ultra・Team・Enterprise)ではOpus 5.6も選べる。最上位のFable系(Fable 5.2・Fable 5.1・Fable 5)は有料プランならどれでも使えるが、プラン・席種によって扱いが次のように異なり、Opus・Sonnetと同じ「定額の利用枠の中で使い放題」ではない。

| 対象 | Fableの扱い(2026年12月時点) |
|---|---|
| Max・Ultra・TeamのPremium席 | 週次利用上限の最大50%まで追加料金なし(他のモデルより速く上限を消費する) |
| Pro・TeamのStandard席 | 定額の利用上限に含まれず、最初から従量制の使用量クレジットを消費 |
| 使用量課金型のEnterprise | API料金で請求 |

Enterpriseでは、Fable 5.2は公開直後は無効の状態で始まり、管理者がオプトアウトしない限り公開から7日後に、Fableを有効にしているロールへ追加される。どのプランでどのモデルが既定になるかは公式に明示されていないため、画面右上のモデル選択メニューで確認・切り替えるのが確実。

### 開発者向け:Claude APIのモデルラインナップ(2026年12月時点)

| モデル | モデルID | コンテキスト | 入力$/1M | 出力$/1M | 位置づけ |
|---|---|---|---|---|---|
| Claude Fable 5.2 | `claude-fable-5-2` | 1M | $8.00 | $40.00 | 最も高性能。2026年11月9日発表。難しい推論・長時間の自律的エージェント作業向け(最大出力128K)。Fable 5.1より出力が最大30%速く、価格は$10/$50から引き下げ。出力を最大2.5倍速くする「高速モード(fast mode)」は入力$16/出力$80 |
| Claude Opus 5.6 | `claude-opus-5-6` | 1M | $4.00 | $20.00 | 2026年12月21日発表。Anthropicが多くの業務の出発点として推奨する主力モデル。価格はOpus 5.5と同じ。利用には30日間のデータ保持が条件(対象の組織を除く) |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | 1M | $2.00 | $10.00 | 2026年12月21日発表。速度と知能のバランス型。価格はSonnet 5.5と同じ |
| Claude Haiku 5.5 | `claude-haiku-5-5` | 1M | $0.10〜 | $0.50〜 | 2026年10月7日発表。最速・最安価。分類・抽出・振り分けなど大量処理向け。Haiku 4.5より平均約75%安く動かせる |

上記は現行世代の主要モデル。旧世代のFable 5.1・Fable 5、Opus 5.5・Opus 5・Opus 4.8、Sonnet 5.5・Sonnet 5、Haiku 4.5なども引き続きAPIから利用できるが、新規に組む場合は上表の現行モデルを使うのが基本。Fable 5.2と同価格の「Mythos 5.2」は、審査プログラムで認定された組織だけが使える限定提供モデル。料金は変更・改定が非常に多いため、実装・見積もりの前には必ず[Anthropic公式のPricingページ](https://platform.claude.com/docs/en/about-claude/pricing)で最新の値を確認すること。プロンプトキャッシュ(繰り返し使う長いプロンプトを安く再利用する仕組み)やBatch API(即時性が不要な処理を50%引きで処理する仕組み)を使うと、実際のコストはさらに下げられる。

### Claude Code(開発者向けCLIツール)

Claude Codeは、ターミナル(コマンドライン画面)上で動くAnthropic製のAIコーディングエージェントで、コードベースの読み取り・ファイル編集・コマンド実行・Git操作などをAIに任せられる開発支援ツール。Free以外の全プラン(Pro・Max・Ultra・Team・Enterprise)と従量課金のAPIから利用できる。ターミナルだけでなくIDE・デスクトップアプリからも操作できる。2026年8月には、サブエージェント(作業を分担する子エージェント)への処理委譲が既定で有効になったほか、GitLab対応の強化や、Team・Enterpriseプラン向けに「自社インフラ上でClaude Codeのクラウドセッションを動かせる」自己ホスト型環境(セルフホスト環境)がパブリックベータで追加された。詳しくは「[Claude Codeの基本](../part11-ai-agents/claude-code-basics.md)」を参照。

### Claude Cowork(非エンジニア向けの汎用エージェント機能)

Claude Cowork(コワーク)は、Claude Codeと同じエージェント基盤を、ターミナル操作なしで一般業務に転用した機能。指定したフォルダへの読み書き権限をClaudeに与えることで、資料作成・調査・整理といった複数ステップの作業を「その場で説明する」のではなく実際に最後まで実行させられる。2026年1月にMax限定で提供開始後、数日でPro以上の全有料プランに開放された。デスクトップアプリが中心だったが、2026年7月からはクラウド上での実行(Web・モバイルからの操作、PCがオフラインでも作業継続)にも対応が広がり、Max→他プランの順に数週間かけて展開された。2026年8月には、ブラウザ拡張機能「Claude in Chrome」のサイドパネルもCoworkのセッションとして統合され、ブラウザで始めた作業をデスクトップ・Web・モバイルアプリ間で引き継げるようになっている(Max・Teamはこの統合が先行提供、Proは順次展開)。さらに同じく2026年8月、デスクトップアプリ内にログイン情報を持たないクリーンな「内蔵ブラウザ」が追加され、Coworkのタスクがサイドパネルでウェブページの閲覧・クリック・入力を自律的に行えるようになった。手元のブラウザに残っているログイン状態を使って自分の代わりに操作させたい場合は既存の拡張機能「Claude in Chrome」、ログイン不要な調査やまとめて任せたい定型作業には内蔵ブラウザ、という使い分けが目安(使用するブラウザはデスクトップアプリの「設定→Cowork→優先ブラウザ」で切り替え可能)。作業ステップ(開いたファイル・使ったツール・下した判断)を逐次確認・介入でき、定型作業は一定間隔で自動実行するスケジュール設定も可能。Freeプランでは利用できない。

### Claude Duet(先回りして動く常時稼働型エージェント)

Claude Duet(デュエット)は、**指示を待たずに先回りして動く**エージェント。2026年10月21日に試験提供が始まり、12月10日に正式提供(ウェイトリスト廃止)となった。Coworkが「頼んだ作業をその場で最後までやる」機能であるのに対し、Duetは連携したアプリ(Gmail・Slack・QuickBooks・Stripe・HubSpot・Shopifyなど、6,000超のコネクタ・プラグインに対応)を数時間おきに確認し、朝のブリーフィング(要対応事項のまとめ)や「対応が必要なもの」だけを通知してくる。会議の日程調整・ダッシュボード作成・未払い請求書の洗い出し・契約書の送付準備といったタスクをメッセージで頼むこともでき、利用者のPCやスマホの電源が切れていても、専用のクラウド上の仮想マシンで作業を続ける。

- **使える場所**: iOS・Android・Macのアプリと、Web(claude.ai)。Claudeのメモリ・スキル・連携アプリを引き継ぐ。2026年12月21日から、使うモデルと考える深さ(effort)を選べる
- **対象(2026年12月時点)**: Pro・Max・Ultra・Team。EEA(欧州経済領域)・英国・スイスは対象外で、使えるかどうかは請求先の国で決まる。Enterpriseは申請制の非公開ベータ、Freeは対象外。追加料金はなく、プランの利用上限をほかのClaude利用と共有する(バックグラウンドの確認も上限を消費する)
- **安全策**: メッセージ送信・支払い・文書への署名・削除の前には、実行内容を示して承認を待つ。証券の売買や口座間の資金移動は承認があっても行わない。パスワードやサインイン用のトークンをモデルが直接見ない設計で、クレジットカード番号・公的IDなどは専用の分類器で共有を止める
- **限界(公式の説明)**: スレッドを読み違えたり緊急度を見誤ったりすることがある、確認の合間に届いたものを見落とすことがある、ブラウザ画面はまだ見せられない、メインのClaudeアプリとは別アプリ

OpenAIの「dots」、Googleの「Gemini Spark」と同じ常時稼働型エージェントの流れにある製品で、横並びの比較は「[主要AIチャットツールのエージェント機能・スケジュールタスク比較](ai-chat-tools-agent-tasks-comparison.md)」を参照。業務アカウントをつなぐ場合は、承認が必要な操作の範囲を最初に確認し、まずは閲覧・通知中心の使い方から始めるのが安全。

### Artifacts・ビジュアル・Claude Design(生成物の作成と保存)

2026年12月時点のclaude.aiでは、会話の中で作るものが次のように整理されている。混同しやすいので、用途で使い分ける。

| 機能 | 何ができるか | 保存・共有 | 事前の設定 |
|---|---|---|---|
| **ビジュアル(Visuals、ベータ)** | 説明の途中で、図・グラフ・インタラクティブな図解を会話内に直接描く(HTMLで生成) | 既定では使い捨て。残したいときは画像コピー、.svg/.html でダウンロード、またはArtifactとして保存 | 不要(全ユーザー、Web・デスクトップのチャットとCowork。Claudeが必要と判断したときに表示) |
| **Artifacts** | 文書・スライド・デザイン・ダッシュボード・小さな対話型ツールなど「人に見せる成果物」を会話の横に開いて作る | 作ったものはすべて「Artifacts」タブ(`claude.ai/artifacts`)に保存され、どの会話からでも開ける。**既定は自分だけが見られる非公開** | 「コード実行とファイル作成(新レイアウトでは "Create and edit files")」をオン |
| **Claude Design** | デザイン・インタラクティブなプロトタイプ・1枚資料などを会話で作る | Artifactsと同じ | 全プラン(Free〜Enterprise)で既定オン |

Artifactsには用途別のテンプレートがあり、使えるプランが違う(2026年12月時点)。

| テンプレート | できること | 対応プラン |
|---|---|---|
| Docs・Slides・Design | 文書・スライド・デザインの作成と書き出し(Word・PowerPoint・PDFなど) | 全プラン |
| **Sheets**(12月17日に正式提供) | タブと数式を持つ表計算シート。CSV・Excel・Googleスプレッドシートの取り込み、.xlsx/CSVへの書き出し、共同編集に対応。1シート100万セルまで。マクロ・VBA・Power Queryは不可 | 全プラン(順次展開) |
| **Whiteboards**(12月17日に正式提供) | 付箋や図を置いて議論を整理する共同ボード。PNGで書き出し、文書やスライドへの変換もできる | 全プラン(順次展開。Freeは共有不可) |
| Data | データ接続を使ったダッシュボード | Pro以上 |
| **Motion**(12月17日に正式提供) | 図表・文字・画像のアニメーション | Team・Enterprise |
| 3D Builds(12月21日、ベータ) | 作りたい物を言葉で伝えて3Dモデルを設計する | Pro・Max・Ultra |

Sheets・Whiteboards・Motionは、Enterpriseでは**2027年1月6日に既定でオン**になる(管理者が設定を保存済みの組織などを除く)。社内で先に方針を決めたい場合は、オーナーが「組織設定→Artifacts」でオン・オフを保存しておく。

- **Artifactsの有効化(Free・Pro・Max・Ultra)**: 左下のアカウント名 →「設定」→「Capabilities」→「コード実行とファイル作成(Create and edit files)」をオン。Team・Enterpriseでは、オーナーが「組織設定→Capabilities」で同じ項目をオンにする。以前の「アーティファクトを有効にする」という単独のトグルを探しても見つからない
- **Claude Designの始め方**: 会話で「◯◯のデザインを作って」と頼むか、メッセージ入力欄の「出力(Output)」→「デザイン(Design)」を選ぶ。Artifactsタブでデザインのテンプレートから始めることもできる。独立版のClaude Design(`claude.ai/design`)は**2026年12月14日に終了**し、チャットとArtifactsに統合された
- **使い分けの目安**: その場の理解のための図ならビジュアルに任せる(設定不要)。後で見返す・人に渡す資料はArtifactとして作る。見た目を作り込む資料やプロトタイプはClaude Designを指定する
- **旧方式のArtifacts**: 2026年9月16日より前にチャットで作られたArtifactは「レガシー」扱いで、引き続き公開・共有できるが、同じ方式で新たに作ることはできない

### Projects機能(案件ごとの作業スペース)

Projectsは、特定の業務・案件専用に「カスタム指示」と「ナレッジ(参照資料)」をひとまとめにしたワークスペースを作れる機能。以前はPro以上のプラン限定だったが、2026年前半にFreeプランにも開放され、現在は全プランで利用できる(利用量の上限はプランに応じて異なる)。2026年7月からは、通常のチャットとCowork(後述のエージェント機能)が同じ画面に統合され、Projects・Artifactsも両方の入口から共通で使えるようになっている。

作成手順の目安:
1. claude.ai/projects を開き、「+ 新規プロジェクト」をクリック
2. プロジェクト名と説明を入力
3. 「カスタム指示」欄に、口調・出力形式・前提条件などを記入(例:「ですます調で書く」「専門用語には必ず一言説明を付ける」)
4. 「ナレッジ」欄に、会社概要・商品情報・過去の提案書などのファイルをアップロード
5. 以後、そのプロジェクト内で開始した会話はすべて、この指示とナレッジを踏まえて回答される

### Memory機能(会話をまたいだ記憶)

2026年3月、無料プランを含む全ユーザーにMemory(記憶)機能が展開された。ユーザーの仕事上の役割・文章の好み・進行中の案件の文脈などを会話をまたいで記憶し、次回以降の会話に反映する。2026年に入って仕組みが2度大きく変わったため、古い解説記事の「1日1回書き直される1つの要約」「設定→Capabilities→Memory」という説明は現在の画面と合わない(2026年12月時点)。

- **2026年7月10日〜 エントリー(項目)方式**: 記憶が「1日1回書き直される1つの要約」から、**カテゴリー別に分かれた個別のエントリー**に変わり、会話の途中でも随時更新されるようになった
- **2026年8月25日〜 チャットとCoworkで共有**: クラウドで動くCoworkのタスクにもチャットの記憶が引き継がれる(手元のPCで動くローカルのCoworkはメモリを使わない)。あわせて健康・政治・宗教のような**機微な話題は既定で記憶しない**仕様になった

**画面の場所と主な設定(2026年12月時点)**: すべて「設定 → Your Claude」(旧レイアウトでは「設定 → Memory」)にまとまっている。

| やりたいこと | 操作 |
|---|---|
| 記憶の中身を確認・修正・削除する | 「Your memory」の横の「Manage」→ Topics(話題別の一覧)から項目を開き、編集アイコンで修正、または「Delete」 |
| 記憶そのものを止める | 「Generate memory from chats」をオフ(「Pause memory」で一時停止、「Reset memory」で全消去を選べる) |
| 機微な話題も記憶させる | 「Include sensitive topics in memory」をオン(既定はオフ)。マイナンバー等の公的ID・金融口座番号などは設定に関係なく記憶されない |
| 過去の会話の検索・参照を止める | 「Search and reference chats」をオフ(チャット検索はPro以上) |
| この会話だけ記憶を使わない | 最初のメッセージを送る前に「+」→「Memory」をオフ(会話自体は履歴に残る) |
| 履歴にも記憶にも残さない | 新規チャット右上のおばけアイコンで**シークレット(Incognito)チャット**にする(全プラン) |

**プロジェクトごとの記憶**: Projects(後述)はそれぞれ専用のメモリを持ち、他のプロジェクトの記憶は参照しない。プロジェクト外のアカウント全体の記憶まで遮断したいときは、プロジェクトのページの「Memory」で「Use account memory」をオフにする。取引先ごとにプロジェクトを分けておくと、A社の話がB社の会話に混ざるのを防げる。

**法人プラン(Team・Enterprise)の既定値**: 2026年10月31日(米国太平洋時間)以降に作成された組織ではメンバーのメモリが既定でオン、それより前に作られた組織では各メンバーが自分でオンにするまでオフ。オーナーは「組織設定 → Capabilities」で組織全体のメモリを止められるが、個々のメンバーに強制的にオンにすることはできない。なお、Pro以上ではClaudeがバックグラウンドで記憶を整理し(関連メモの統合・重複の削除・古い行の「History」見出しへの移動)、削除した行は最大30日保持される。他社AIからの記憶の取り込み手順やGemini・Copilotとの比較は「[主要AIチャットツールのメモリ・プロジェクト機能比較](ai-chat-tools-memory-and-context-comparison.md)」を参照。

### 拡張思考(Extended Thinking)→ 適応的な推論(Adaptive Reasoning)

以前は「拡張思考」を明示的にオン/オフしたり、考える分量(トークン予算)を指定する必要があったが、2026年2月ごろのモデル世代(4.6系)以降は、Claudeが問題の難しさを内部で判断し、考える必要があるか・どこまで深く考えるかを自動的に決める「適応的な推論」に置き換わっている。ユーザー側での複雑な設定は基本的に不要になった。

### Web検索・Claude in Chrome(ブラウザ操作エージェント)

claude.aiにはWeb検索機能が組み込まれており、最新情報を検索して出典付きで回答に反映できる(設定でオン/オフ可能)。加えて、ブラウザ拡張機能「Claude in Chrome」が、ページの読み取り・クリック・フォーム入力・タブ間移動などをユーザーに代わって実行する、コンピュータ操作型のエージェント機能を提供している(2026年8月時点でChrome限定・有料プランのみのオープンベータ、Freeプランでは利用不可)。取引実行やCAPTCHA回避、医療系(HIPAA対象)組織での利用など、Anthropicが明示的に制限している操作もある。これらはCowork・Claude Codeのようなエージェント機能とあわせて、単なる会話にとどまらない「作業の実行」をClaudeに任せる方向性の一部。

## 注意点・よくある誤解

- **モデル名・料金の変更頻度が非常に高い**: 数か月単位で新モデルが出て旧モデルの価格が変わる。本ページの数値は目安であり、見積もり・契約の前には必ず公式サイトで確認する
- **claude.aiの契約とAPIの契約は別会計**: Pro/Maxなどのサブスクリプションに入っていても、開発者向けAPIの利用料は別途従量課金になる(逆にAPI利用者がclaude.aiを個人利用したい場合も別途契約が必要)
- **世代交代が速く、ネット上に旧情報が残りやすい**: 2026年は「5」世代(6〜7月)から「5.5」世代(9〜10月)、「5.6」世代(12月、OpusとSonnet)へ、最上位のFableも5→5.1→5.2へと、数か月で主力モデルが入れ替わった。プラン名も2026年10月末に「Max 5x→Max」「Max 20x→Ultra」へ変わり、Ultraの利用量は「Pro比20倍」ではなく「Pro比で週10倍」と表記されている。解説記事には旧モデル名・旧価格・旧プラン名が残っているため、見積もり・契約の前には必ず公式で確認する
- **「Claude」「Claude Code」「Claude Cowork」を混同しない**: 「Claude」はチャットサービス全般の名称、「Claude Code」は開発者向けCLIツール、「Claude Cowork」はターミナル操作なしで一般業務を任せるエージェント機能。それぞれ利用可能プランや操作方法が異なる
- **CoworkはFreeプランでは使えない**: エージェント的にファイルを読み書きする機能はPro以上の有料プラン限定。無料プランで試せるのはチャット・Projects・Artifacts・Memoryなど(2026年前半にProjects・Artifactsも無料プランへ開放された)
- **「Opus」「Fable」だけでも複数の世代・派生がある**: API上ではOpus 5.6の登場後もOpus 5.5・Opus 5などの旧世代を選べる。最上位の「Fable」も、2026年12月時点でFable 5.2・5.1・5の3世代が有料プランとAPIで利用できる。また「Mythos 5.2」は審査プログラムで認定された組織向けの限定提供で、一般業務では登場しない
- **Fable系モデルは「使い放題」ではない**: Max・Ultra・TeamのPremium席では週次利用上限の最大50%まで、Pro・TeamのStandard席では従量制の使用量クレジットでの利用になる(2026年12月時点)。Opus・Sonnetと同じ感覚で使い倒すと、上限に早く達したり想定外のクレジット消費が出たりする。普段はOpus 5.6、難所だけFableに切り替える使い方を基本にし、消費ペースをアカウントの使用状況画面で確認しながら使うのが実務のコツ
- **安全策により、専門分野の質問が旧モデルに切り替わることがある**: Opus 5.6・Sonnet 5.6は、生物学・サイバーセキュリティ・暗号などの依頼を安全分類器が検知すると、前の世代のモデルに切り替えて応答する場合がある。Anthropicは正当な業務が止まる誤検知もあると説明している。創薬やセキュリティ診断で使う組織は、導入前に自社の典型的な依頼で試しておく

## 最初の一歩

claude.aiに無料アカウントで登録し、「設定→Capabilities→コード実行とファイル作成」がオンになっているかを確認したうえで、「この社内資料を要約して、上司向けの1枚資料にして」と頼み、Artifactsタブに保存されることを確かめる。

## 関連トピック

- [Google Geminiの基本](./google-gemini-basics.md)
- [OpenAI APIの基本](../part09-api-development/openai-api-basics.md)
- [Function Calling(Tool Use)の基本](../part09-api-development/function-calling-basics.md)
- [主要AIチャットツールのメモリ・プロジェクト機能比較](ai-chat-tools-memory-and-context-comparison.md)
- [主要AIチャットツールのエージェント機能・スケジュールタスク比較](ai-chat-tools-agent-tasks-comparison.md)

## 更新履歴

### 2026-12-22: Opus 5.6・Sonnet 5.6、Claude Duetの正式提供、Sheets・Whiteboards・Motionを反映
- **内容**: 2026年12月21日公開のOpus 5.6・Sonnet 5.6(価格据え置き、Freeの既定はSonnet 5.6)に合わせてモデル・料金表を更新。Claude Duetの正式提供(12月10日、Teamも対象、EEA・英国・スイス除く)、Artifactsのテンプレート別の対応プラン表、Enterpriseの既定オン(2027年1月6日)を追加。公式で確認できなかった「2026年1月からClaude Codeが利用可能」の記述を削除
- **出典**: [Introducing Claude Opus 5.6 and Claude Sonnet 5.6(Anthropic)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) / [Models overview(Claude Platform Docs)](https://platform.claude.com/docs/en/models/overview) / [Claude Pricing](https://claude.com/pricing) / [Claude Duet is out of research preview(Changelog)](https://claude.com/changelog/claude-duet-out-of-research-preview) / [Introducing Claude Duet](https://claude.com/resources/articles/claude-duet) / [Claude Sheets GA(Changelog)](https://claude.com/changelog/claude-sheets-is-generally-available) / [Claude Whiteboards GA(Changelog)](https://claude.com/changelog/claude-whiteboards-is-now-generally-available) / [Claude Motion GA(Changelog)](https://claude.com/changelog/claude-motion-is-now-generally-available) / [Claude Sheetsヘルプ](https://support.claude.com/en/articles/18324300) / [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)

### 2026-12-15: Artifactsの有効化手順を訂正し、ビジュアル・Claude Designのチャット統合を反映
- **内容**: 旧手順「設定→アーティファクトを有効にする」を、現行の「設定→Capabilities→コード実行とファイル作成(Create and edit files)」に訂正。設定不要のビジュアル(ベータ)、Artifactsタブ(`claude.ai/artifacts`)への自動保存と既定非公開、全プラン既定オンのClaude Design(独立版は2026年12月14日終了)を比較表で整理。公式ヘルプで現行仕様として確認できない記述(1件20MBのストレージ、コミュニティカタログ等)は削除
- **出典**: [Claude Help Center: Visuals in Claude](https://support.claude.com/en/articles/13979539-visuals-in-claude) / [Claude Help Center: What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) / [Claude Help Center: Get started with Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design)

### 2026-12-07: Memory機能の節を現行仕様に書き換え、Claude Duetを追加
- **内容**: Memory機能の節を、エントリー方式(2026年7月10日〜)・チャット/クラウド版Cowork間の共有と機微な話題の既定除外(8月25日〜)、設定画面「設定→Your Claude」の操作一覧(Topics・Generate memory from chats・Include sensitive topics・シークレットチャット等)、プロジェクトメモリの「Use account memory」、Team/Enterpriseの既定値(2026年10月31日以降作成の組織は既定オン)に更新し、旧仕様の「設定→Capabilities→Memory」「1件の要約」「Memory Files」の記述を削除。2026年10月21日公開の常時稼働型エージェント「Claude Duet」(リサーチプレビュー、Pro・Max・Ultraのウェイトリスト制、Team・Enterprise対象外)の節を新設
- **出典**: [Claude Help Center: Use Claude's chat search and memory to build on previous context](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) / [Claude changelog: Memory as entries](https://claude.com/changelog/memory-as-entries) / [Claude changelog: Memory across chat and Cowork](https://claude.com/changelog/memory-across-chat-and-cowork) / [Claude: Introducing Claude Duet](https://claude.com/resources/articles/claude-duet) / [Claude Duet 製品ページ](https://claude.com/product/claude-duet) / [9to5Google](https://9to5google.com/2026/10/21/claude-duet-anthropic-ai-agent-waitlist)

### 2026-11-17: Fable 5.2/Mythos 5.2の公開、5.5世代(Opus・Sonnet・Haiku)への移行、Max→Ultraのプラン改称を反映して最新化
- **内容**: 2026年11月9日発表の「Claude Fable 5.2」(`claude-fable-5-2`、$8/$40。Fable 5.1比で出力が最大30%高速、高速モードは$16/$80)と、審査済み組織向けに限定提供される「Mythos 5.2」を追加。API表を5.5世代(Opus 5.5:$4/$20・9月22日、Sonnet 5.5:$2/$10・9月28日、Haiku 5.5:$0.10/$0.50〜・10月7日)に差し替え。個人プランを「Max(旧Max 5x)/Ultra(旧Max 20x、Pro比で週10倍)」の新名称に更新し、プラン・席種ごとのFableの扱い(週次上限の最大50%/使用量クレジット)、Team 2〜150人・Enterprise最低20席を追記。公式に明示のない「既定モデル」の記述は削除
- **出典**: [Anthropic: Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/news/claude-fable-and-mythos-5-2) / [9to5Mac](https://9to5mac.com/2026/11/09/anthropic-upgrades-claude-with-new-fable-5-2-model-details-here/) / [Anthropic公式: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) / [Anthropic公式: Pricing](https://platform.claude.com/docs/en/about-claude/pricing) / [Anthropic: Introducing Claude Opus 5.5](https://www.anthropic.com/news/claude-opus-5-5) / [Anthropic: Introducing Claude Sonnet 5.5](https://www.anthropic.com/news/claude-sonnet-5-5) / [Anthropic: Introducing Claude Haiku 5.5](https://www.anthropic.com/news/claude-haiku-5-5) / [Anthropic公式: Plans & Pricing](https://claude.com/pricing) / [Claude Help Center: Claude Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-5-on-your-plan) / [Claude Help Center: What is the Ultra plan?](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan) / [The Next Web](https://thenextweb.com/news/claude-ultra-max-plan-rename-five-hour-limit)

### 2026-09-04: 最上位モデルの世代交代(Fable 5→Fable 5.1/Mythos 5.1)とCoworkの内蔵ブラウザ追加を反映して最新化
- **内容**: 2026年9月1日に発表された新モデル「Claude Fable 5.1」(`claude-fable-5-1`、$10/$50。旧Fable 5の後継で、コーディング・長時間の自律的エージェント作業の性能が向上し、プロンプトキャッシュの読み取り価格が$1.00→$0.25/1Mに下がったことで実質コストが典型利用で約25%・高度なエージェント利用で最大45%程度下がった)とその同等モデル「Claude Mythos 5.1」(Project Glasswing経由の限定提供)を追加し、旧世代のFable 5・Mythos 5もAPI経由では引き続き利用できることを明記。claude.aiの個人向けプランではFable系モデルがSonnet 5・Opus 5と異なり「使い放題」ではなく、Maxは週次利用上限の一部・Pro/Teamの標準席は別枠クレジットの消費という形で提供される点を新設の注意点として追記(Opus 5・Sonnet 5の位置づけ・価格に変更はないことを公式Pricingページで確認済み)。Claude Coworkにデスクトップアプリ内蔵の「内蔵ブラウザ」(ログイン情報を持たないクリーンなプロファイルでサイドパネル操作)が2026年8月に追加され、ログイン状態を引き継ぐ「Claude in Chrome」との使い分けを追記
- **出典**: [Anthropic公式: Pricing(Claude Platform Docs)](https://platform.claude.com/docs/en/about-claude/pricing)、[9to5Mac: Anthropic upgrades Claude with new Fable 5.1 model](https://9to5mac.com/2026/09/01/anthropic-upgrades-claude-with-new-fable-5-1-model-details-here/)、[VentureBeat: Anthropic's Claude Fable 5.1 and Mythos 5.1 arrive with a 75% cost reduction for Fable cache reads](https://venturebeat.com/technology/anthropics-claude-fable-5-1-and-mythos-5-1-arrive-with-a-75-cost-reduction-for-fable-cache-reads)、[MacRumors: Anthropic Launches Claude Fable 5.1 With Lower Costs and Fewer False Positives](https://www.macrumors.com/2026/09/01/anthropic-claude-fable-5-1/)、[Silicon Republic: Anthropic launches Claude Fable 5.1 and Mythos 5.1](https://www.siliconrepublic.com/machines/anthropic-launches-claude-fable-5-1-and-mythos-5-1)、[aiagentslibrary.com: Claude Cowork Built-In Browser vs Claude in Chrome](https://www.aiagentslibrary.com/blog/claude-cowork-browser-vs-claude-in-chrome/)、[digitalapplied.com: Claude Cowork Goes Web and Mobile](https://www.digitalapplied.com/blog/claude-cowork-web-mobile-expansion-guide-2026)

### 2026-08-15: Claude Opus 5の登場とSonnet 5価格恒久化、Cowork/Artifacts/Projectsの機能拡張を反映して最新化
- **内容**: 2026年7月24日発表の新モデル「Claude Opus 5」($5/$25、Fable 5に迫る性能を半額程度で提供)を追加し、claude.ai Maxの既定モデル・Proの最上位モデルになったこと、旧Opus 4.8はclaude.ai上ではOpus 5に置き換わったがAPI経由では引き続き利用可能であることを反映。Sonnet 5の導入価格($2/$10)が2026年8月10日に恒久価格として確定し、予定されていた9月1日からの値上げが撤回されたことを踏まえ、API料金表と注意点を修正(旧版は値上げが起きる前提の記述だった)。Artifacts・Projectsが2026年前半にFreeプランへ開放されたこと、Artifactsの永続ストレージ・API直接呼び出し・MCP連携・コミュニティカタログへの機能拡張、Claude Code/Coworkの自己ホスト型環境(セルフホスト環境)ベータ・Chrome連携・Compliance API拡大を追記。Fable 5と同等性能で政府連携プログラム経由のみ提供される「Mythos 5」の位置づけ、ブラウザ操作エージェント「Claude in Chrome」についても新設
- **出典**: [Anthropic: Introducing Claude Opus 5](https://www.anthropic.com/news/claude-opus-5)、[techjournal.org: Claude Sonnet 5 Pricing Now Permanent](https://techjournal.org/claude-sonnet-5-pricing-now-permanent)、[explainx.ai: Claude Sonnet 5 Pricing Locked at $2/$10](https://explainx.ai/blog/anthropic-sonnet-5-permanent-pricing-august-2026)、[TechCrunch: Anthropic launches Claude Sonnet 5 as a cheaper way to run agents](https://techcrunch.com/2026/06/30/anthropic-launches-claude-sonnet-5-as-a-cheaper-way-to-run-agents/)、[Anthropic: Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5)、[exodata.io: Claude Mythos 5 & Project Glasswing, Explained for Security Teams](https://exodata.io/claude-mythos-5-project-glasswing-security-teams/)、[Tom's Guide: Claude Artifacts are now free for all](https://tomsguide.com/ai/claude-artifacts-are-now-free-for-all-7-prompts-to-try-it-for-yourself)、[ppc.land: Claude artifacts expand to enable AI-powered app creation](https://ppc.land/claude-artifacts-expand-to-enable-ai-powered-app-creation/)、[X/Claude: Chat and Cowork are moving into one home](https://x.com/claudeai/status/2074525819414647044)、[Claude by Anthropic: Compliance API coverage extends to Claude Cowork and Claude Code](https://claude.com/blog/compliance-api-cowork-and-claude-code)、[Releasebot: Claude Code Updates - August 2026](https://releasebot.io/updates/anthropic/claude-code)、[9to5Mac: Claude's Chrome side panel is now a full Cowork session](https://9to5mac.com/2026/08/12/claude-cowork-chrome/)、[explainx.ai: Claude in Chrome: Features, Access & Safety](https://explainx.ai/blog/claude-in-chrome-browser-extension-guide-safety-2026)、[testingcatalog: Anthropic plans Claude memory update with new Memory Files](https://www.testingcatalog.com/anthropic-plans-claude-memory-update-with-new-memory-files/)

### 2026-07-19: プラン構成・モデルラインナップ・機能面を最新化
- **内容**: Sonnet 5がFree/Proの既定モデルになったこと(2026年7月1日〜)、Team Standard/Premium席の料金・内容、Claude Cowork(2026年1月提供開始、7月からクラウド対応拡大)の追加、Memory機能の全ユーザー展開(2026年3月〜)、拡張思考から適応的な推論への置き換え、claude.ai上のWeb検索・Computer Use相当機能を追記。既存のプラン表・API料金表は数値を再確認し、事実として維持
- **出典**: [Anthropic公式: Plans & Pricing](https://claude.com/pricing)、[Anthropic公式: Introducing Claude Sonnet 5](https://www.anthropic.com/news/claude-sonnet-5)、[TechCrunch: Anthropic launches Claude Sonnet 5 as a cheaper way to run agents](https://techcrunch.com/2026/06/30/anthropic-launches-claude-sonnet-5-as-a-cheaper-way-to-run-agents/)、[EdTech Innovation Hub: Claude Sonnet 5 becomes Anthropic's default model](https://www.edtechinnovationhub.com/news/anthropic-makes-claude-sonnet-5-the-default-for-free-and-pro-users)、[Anthropic公式: Claude Cowork](https://www.anthropic.com/product/claude-cowork)、[Claude Help Center: Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)、[TechCrunch: Claude Cowork expands to mobile and web](https://techcrunch.com/2026/07/07/the-coding-agent-wars-are-spilling-into-the-rest-of-the-office-claude-cowork/)、[9to5Mac: Anthropic expanding Claude Cowork to mobile and web](https://9to5mac.com/2026/07/13/anthropic-expanding-claude-cowork-to-mobile-and-web-details-here/)、[Claude Help Center: What is the Team plan?](https://support.claude.com/en/articles/9266767-what-is-the-team-plan)、[Claude Help Center: What is the Enterprise plan?](https://support.claude.com/en/articles/9797531-what-is-the-enterprise-plan)

### 2026-07-05: 初版執筆
- **内容**: Claudeの位置づけ(ChatGPT・Geminiとの違い)、claude.aiの個人向け・法人向けプラン、Claude APIのモデルラインナップと料金、Claude Code・Artifacts・Projects機能の概要を整理
- **出典**: [Anthropic公式: Pricing(Claude Platform Docs)](https://platform.claude.com/docs/en/about-claude/pricing)、[Uravation: Claude料金比較｜Free/Pro/Max/Team/Enterprise【2026】](https://uravation.com/media/claude-pricing-plan-complete-guide-2026/)、[JAPAN AIラボ: Claudeの料金プランを徹底比較](https://japan-ai.co.jp/media/5975/)、[マネーフォワード クラウド: Claudeのプロジェクト機能とは](https://biz.moneyforward.com/ai/basic/4463/)、[Claude Help Center: How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)、[Claude Help Center: What are artifacts and how do I use them?](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)、[Claude Code Docs: Claude Codeの概要](https://code.claude.com/docs/ja/overview)
