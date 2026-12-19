---
title: "Claude(Anthropic)の「プロジェクト」機能の基本"
part: 6
chapter: 第2章 主要ツールでの作り方
tags: [Claude, Projects, カスタムAI, Anthropic, クラシックプロジェクト, プロジェクトコーディネーター]
created: 2026-07-06
updated: 2026-12-19
---

# Claude(Anthropic)の「プロジェクト」機能の基本

## これは何か

Claudeで毎回「うちの会社は◯◯業で、こういう規程があって……」と前提を説明し直してから質問している人は多い。**Projects(プロジェクト)**は、この前提説明(プロジェクト指示)と参照資料(ナレッジ)、会話履歴、プロジェクト専用の記憶(メモリ)を1つの箱にまとめ、その箱の中で始めた会話すべてに自動で適用する機能である。ChatGPTのGPTs(後継はプラグイン)・GeminiのGem(後継はスキル)と同じ「自分専用AIを作る」機能群の1つで、プログラミングは不要。

2026年12月時点では、Claudeのプロジェクトには**2種類**がある。従来からある「指示+ナレッジ+会話」の箱は**クラシックプロジェクト(classic projects)**と呼ばれるようになり、これとは別に、1つの会話に仕事を投げると**Claudeが作業を複数の「スレッド」に分けてクラウド上で並行処理する新しいプロジェクト(ベータ)**が順次展開されている。読者がまず押さえるべきは「どちらのプロジェクトを使っているか」で、共有の可否やファイル容量の扱いが大きく異なる。

## 仕組み・背景

### クラシックプロジェクト(従来型。全プランで利用可)

チャット・Coworkの「Projects」から作る従来型のプロジェクト。プロジェクト内で新しい会話を始めるたびに、指示とナレッジが自動的に読み込まれる。

- **プロジェクト指示(project instructions)**: そのプロジェクト内のすべての会話に適用される、役割・トーン・回答ルールなどの指示文。GPTsの「Instructions」、Gemの「カスタム指示」に相当する
- **プロジェクトナレッジ**: PDF・Word・テキスト・コードなどをアップロードしておくと、会話の中でClaudeが参照する。**1ファイル30MBまで、ファイル数は無制限だが、内容の合計がコンテキストウィンドウ(AIが一度に読める分量)に収まる必要がある**(PDF以外はテキストのみ抽出される)
- **RAGモードへの自動切り替え(有料プランのみ)**: Pro・Max・Ultra・Team・Enterpriseでは、ナレッジがコンテキストの上限に近づくと、Claudeが自動的に**RAG(検索拡張生成。必要な部分だけを都度検索して参照する仕組み)モード**に切り替え、保存できる量を**最大10倍**に広げる。公式ヘルプは「回答の正確さはコンテキスト内処理と変わらない」と説明している。RAGが有効なプロジェクトには目印が表示され、参照時には「プロジェクトナレッジの検索ツール」を使っている様子が見える。ナレッジを減らして閾値を下回れば、通常の読み込みに戻る
- **プロジェクトごとのメモリ**: 各プロジェクトは専用のメモリを持つ。プロジェクト内の会話では「そのプロジェクトのメモリ」と「プロジェクト外の会話から作られたアカウント全体のメモリ」を併用し、**他のプロジェクトのメモリは参照しない**。アカウント全体のメモリまで遮断したい場合は、プロジェクトのページの「Memory」で「Use account memory」をオフにする。プロジェクトを削除すると、そのプロジェクトのメモリも削除される
- **名前・説明欄はClaudeには見えない**: プロジェクト名と説明はあくまで人間側の整理用ラベル。Claudeの振る舞いを決めるのは指示とナレッジ

### 新しいプロジェクト(ベータ。2026年9月〜順次展開)

2026年9月17日にAnthropicが発表した再設計版。公式は「フォルダから会話へ」と表現しており、**プロジェクト=1本の長く続く会話**になる。

- **コーディネーター(Project coordinator)**: プロジェクトのメイン会話でClaudeが「取りまとめ役」を務め、届いた依頼を見て、その場で答えるか、新しいスレッドを立てるか、作業中のスレッドに回すかを判断し、全スレッドの進捗を管理する
- **スレッド(threads)**: 実際の作業担当。それぞれが独立した文脈を持つクラウド上のセッションで、**並行して動き、PCを閉じても作業を続ける**。終わると結果をメイン会話に報告する。手元のPCでしか動かせない作業は、許可すれば自分のPC上でスレッドを動かすこともできる
- **共有メモリ**: スレッドが学んだ要件・決定事項・落とし穴を「プロジェクトメモリ」(`MEMORY.md` を目次とするファイル群)に書き溜め、後から立ち上がるクラウド上のスレッドがそれを読んで作業を始める。「これを覚えておいて」「これは忘れて」と頼むだけで追加・削除できる
- **プロジェクト指示**: 新しいスレッドとコーディネーターの両方に送られる指示文で、**最大16,000文字**
- **扱える資料**: GitHubリポジトリ(github.com上のもの)、アップロードしたファイル・フォルダ、Google Driveのフォルダ。成果物(調査まとめなど)はプロジェクトの「Context」タブにファイルとして届く
- **利用できる場所**: Web(claude.ai)、デスクトップアプリ、モバイルアプリ。チャット・Cowork・Claude Codeのいずれからも開けるが、**利用量はチャットタブで作れば「Cowork」として、Codeタブで作れば「Claude Code」として計上される**

公式ドキュメントは、コード以外の使い方として「契約書フォルダやサポート問い合わせのエクスポートを読み込ませ、『よくある連携ミス上位10件を洗い出して』のように繰り返し質問する」「製品ローンチの準備で、告知ページ・サポートFAQ・案内メールを別々のスレッドで同時に作らせる」といった例を挙げている。

### 利用できるモデル(2026年12月時点)

プロジェクト内で使えるモデルは、契約プランで使えるモデルと同じ。FreeプランはSonnet・Haikuのみ、Pro以上ではOpusも選べる。最上位のFable系(Fable 5.2など)はプランによって扱いが異なり、Max・Ultraは週次利用上限の最大半分まで追加料金なし、Proは従量制の使用量クレジットで利用する(詳細は下の料金表と[Claude(Anthropic)の基本](../part03-ai-chat-tools/claude-basics.md))。2026年12月時点の現行世代はOpus 5.5・Sonnet 5.5・Haiku 5.5・Fable 5.2。

- **クラシックプロジェクト**: 会話ごとに、画面のモデル選択メニューから切り替える
- **新しいプロジェクト**: 歯車アイコンの「Project settings → General」で、コーディネーター用のモデルと、新しいスレッド用のモデル・推論の深さ(effort)をそれぞれ指定する。特定の作業だけ別モデルにしたい場合は、依頼文でモデルを指定すればよい

## 使いどころ・使い分け

### クラシックと新しいプロジェクトの選び方

| 観点 | クラシックプロジェクト | 新しいプロジェクト(ベータ) |
|---|---|---|
| 向いている仕事 | 社内規程Q&A・定型文書の作成など、**同じ前提で単発の相談を繰り返す**業務 | 調査・資料作成・コード修正など、**1つの目標に向けて次々に作業が発生し、並行して進めたい**仕事 |
| 動き方 | 自分が会話を開いて1つずつ質問する | 1つの会話に依頼を投げると、Claudeがスレッドに分けて並行実行し、結果を報告する |
| 対象プラン | Free〜Enterpriseの全プラン(Freeは5個まで) | Pro・Max・Ultra(順次展開・ウェイトリスト)、Team・Enterprise(オーナーが有効化) |
| 社内共有 | Team・Enterpriseで可(閲覧のみ/編集可) | **不可**(1プロジェクト=1ユーザー) |
| 資料の扱い | ナレッジ(1ファイル30MB)。有料プランは容量超過時にRAGへ自動切り替え | ファイル・フォルダ・Google Driveフォルダ・GitHubリポジトリ(一度に1,000ファイル・2GBまで、1ファイル480MBまで) |
| 利用量の消費 | 通常のチャットと同程度 | 複数スレッドが同時に動くため**早く上限に達する**(特にPro) |

判断の目安は次のとおり。

- **チームで同じ設定のAIを使わせたい → クラシック**(新しいプロジェクトは共有できない)
- **前提を固定して質問に答えさせるだけ → クラシック**(並行処理の利点がなく、利用量だけ増える)
- **「この10社を調べて比較表に」「この仕様で資料一式を作って」のように作業が枝分かれする → 新しいプロジェクト**
- **単発で終わるタスク → プロジェクトを作らず通常のチャットかCowork**
- **毎週同じ作業を自動で回すだけ → プロジェクトより「スケジュールタスク」単体**(公式も、会話を伴わない定期処理は単独のスケジュールタスクを推奨)

### 他ツールのカスタムAI機能との対応

| やりたいこと | Claude | ChatGPT | Gemini |
|---|---|---|---|
| 前提・ルールを固定する | プロジェクト指示(「Set project instructions」) | Projectsの指示/プラグイン内のスキル(GPTsは2026年12月11日に標準退役) | スキルの指示(Gemは個人アカウントで2026年12月17日削除予定) |
| 参照資料を持たせる | プロジェクトナレッジ(クラシック)/Context(新) | Projectsのファイル/プラグインの参照ファイル | スキルに添付するファイル |
| 社外に一般公開する | 不可(共有はTeam・Enterpriseの組織内のみ) | GPTストアは退役。プラグインの公開ディレクトリは開発者向けの審査制 | 公開ストアなし |

各ツールの詳細な比較は[カスタムAI機能の比較と使い分け](custom-ai-tools-comparison.md)、ChatGPT側は[GPTsの作り方と公開設定](gpts-creation-basics.md)、Gemini側は[Gem(Geminiのカスタムボット機能)の基本](gemini-gem-feature.md)を参照。2026年12月時点ではGPTs・Gemとも後継(プラグイン/スキル)への移行期にあり、「長い資料を読ませて深く対話したい・チームで同じ前提を共有したい」ならClaudeのクラシックプロジェクトが有力な選択肢になる。

## 実務での使い方

### クラシックプロジェクトの作成手順(2026年12月時点)

1. claude.aiの左サイドバーで「Projects」をクリック(または `claude.ai/projects` を開く)
2. 右上の「+ New Project」をクリック
3. 名前と説明(任意。Claudeには見えない、自分たち用のラベル)を入力する。**「Project coordinator」というスイッチが表示された場合はオフにする**(オンのままだと新しいプロジェクトになる)
4. Team・Enterpriseでは公開範囲(非公開のまま/組織に共有)を選ぶ。プロジェクトタグの入力が必須のEnterprise組織では、タグの値も設定する
5. プロジェクト画面の「Set project instructions」から指示を書き、「Save instructions」で保存
6. プロジェクト画面右側の「+」ボタンから、参照させたいファイルをアップロードする
7. プロジェクト内で新しいチャットを始めると、以降その会話に指示とナレッジが自動適用される

使わなくなったプロジェクトは、プロジェクト右上の「…」→アーカイブで一覧の下に移せる(会話は引き続き見られ、共有設定も保たれる)。削除は取り消せず、アーカイブ済みのものは一度アーカイブを解除してから削除する。

### コピペで使えるプロジェクト指示の記入例(クラシック向け)

```
## 私について
[このプロジェクトを使う想定ユーザー。例: "中小企業の人事担当者"]

## このプロジェクトの目的
[何のためのプロジェクトか。例: "就業規則・給与規程に関する社内問い合わせに答える"]

## 期待するアウトプット
- 添付のナレッジ(規程集)に書かれている内容を根拠に回答する
- ナレッジに記載がない場合は、推測せず「規程に記載がありません」と答える
- 回答の最後に、根拠にした規程の項番を示す
```

### 新しいプロジェクトの作成手順(ベータ、2026年12月時点)

1. 左サイドバーの「Projects」(見当たらなければ「More」メニュー内)を開き、「New project」をクリック。Pro・Max・Ultraで項目自体が出ない場合は、順次展開中のためウェイトリストに登録する
2. ダイアログで次を入力する
   - **Name**: プロジェクト名
   - **What do you want to work on?**(任意): プロジェクトの目標を1行で(例:「主要競合5社の価格改定を毎月追い、営業向けの比較表を最新に保つ」)
   - **Context**(任意): 読ませたいファイル・フォルダ・Google Driveフォルダ、コードならGitHubリポジトリを「+」で追加
   - **Project coordinator**: オンのまま(オフにするとクラシックになる)
3. 「Create project」をクリック。最初のプロジェクトでは、Claudeが自分からセットアップの提案(追加すべき資料やスケジュールタスク)を出すことがある。不要な提案はオフにして「Update setup」、または無視して依頼を書けばよい
4. 歯車アイコン →「Project settings → General → Project instructions」で、全スレッド共通のルールを書く
5. まず小さな作業を1つ頼み、スレッドの報告の仕方を確認してから、まとめて依頼する。全体の状況は「Overview」で、終わったもの・自分の回答待ち(Waiting on you)のものを一覧できる

既存のチャットやクラウドセッションは、メニューの「Move to project」で新しいプロジェクトにスレッドとして移せる(Pro・Max・Ultraで順次展開)。移した元のチャットはアーカイブされる。

### コピペで使えるプロジェクト指示の記入例(新しいプロジェクト向け)

公式ドキュメントが勧める「何のためのプロジェクトか/どこで作業するか/作業の自己チェック方法/足りないものがあったときの対応/事前承認が必要なこと」の5点を、非エンジニア業務向けに書き直した例。

```
このプロジェクトは、当社(BtoB向け勤怠管理SaaS)の競合調査と営業資料の更新を行う。

- 調査結果は、各社の公式サイト・公式プレスリリースを出典としてURLを必ず添える。出典が見つからない数値は書かない
- 成果物はMarkdownの表でまとめ、ファイル名は「YYYYMMDD_競合名.md」にする
- 作業を終える前に、表の全セルに出典があるかを自分で確認し、最後のメッセージで確認結果を1行で報告する
- 必要な資料やアクセス権が足りない場合は、何が足りないかを最初のメッセージで具体的に書いて止まる。推測で補わない
- 社外へのメール送信・共有設定の変更は、必ず私に確認してから行う
```

途中で「この競合はA社の子会社なので比較対象から外す」のように方針を伝えたら、「これをプロジェクトのメモリに覚えておいて」と添えると、以後のスレッドにも反映される。

### Team・Enterpriseでの共有(クラシックプロジェクトのみ)

| 公開範囲 | 誰が見られるか |
|---|---|
| Private | 招待したメンバーだけが閲覧・利用できる |
| Public | 組織内の全員が閲覧・利用できる |

メンバーはメールアドレスで個別に招待でき、権限は次の2段階。

| 権限 | できること |
|---|---|
| Can view | 指示・ナレッジの閲覧と、プロジェクト内での会話。編集は不可 |
| Can edit | 指示・ナレッジの編集、メンバー設定の変更、プロジェクトタグの追加(Enterpriseのみ) |

- **プロジェクト内の会話は既定で共有されない**。プロジェクトを共有しても、メンバーが共有されるのは指示とナレッジで、個々の会話は手動で共有した場合だけ見える(共有後に追加したメッセージは、共有を更新しない限り含まれない)
- グループ単位の共有はEnterprise限定のベータ。管理者は組織全体、またはEnterpriseならロール単位でプロジェクト共有を止められる
- **新しいプロジェクトは共有できない**。また、共有済みのクラシックプロジェクトは新しいプロジェクトへアップグレードできない。チームで使う前提のプロジェクトは、当面クラシックのまま運用する

### Team・Enterpriseで新しいプロジェクトを使うには(管理者向け)

2026年11月30日、新しいプロジェクトのベータがTeam・Enterpriseにも広がった。

1. オーナーが「組織設定(Organization settings)→ Capabilities」で**チャットとCoworkの統合(Chat and Cowork unified)**を有効にする(Teamでは2026年12月1日から既定でオン)
2. Claude Codeのクラウドセッションを有効にする
3. 「組織設定 → Projects」で**Project coordinator**をオンにする。Teamプランでは公式ヘルプ上、2026年12月17日から既定で順次オンになる(事前に「Keep disabled」を選んだ組織を除く)。Enterpriseはオーナーが有効化するまでオフ

- Enterpriseでは「Lite」以外の席種(Standard・Chatなど)が必要
- HIPAA対応・ゼロデータ保持(ZDR)・顧客管理の暗号鍵(CMEK)・一部の独自データ保持設定を使う組織、Amazon Bedrockなど他社経由で利用する組織は対象外
- 既存のプロジェクトは「クラシック」としてそのまま使え、アップグレードは任意で**作成者本人だけ**が行える。アップグレードすると指示・ファイル・メモリがコピーされた新しいプロジェクトができ、元のプロジェクトはアーカイブされる(後から復元可能)。新しい側で加えた内容は元に戻らない
- 新しいプロジェクトをオフに戻すと、既存の新しいプロジェクトは読み取り専用になり、スケジュールタスクも止まる
- 2026年12月18日には、**プロジェクトタグ**(既存の原価コードや案件番号などでプロジェクト・チャット・セッションにタグを付け、タグ別に利用額を把握する機能)が対象のEnterprise組織で一般提供になった。設定場所は「組織設定 → Organization → Tags」

### プラン別のプロジェクトとモデルの扱い(2026年12月時点)

| プラン | 料金の目安 | クラシック | 新しいプロジェクト | RAGへの自動切り替え | Fable系の扱い |
|---|---|---|---|---|---|
| Free | $0 | 最大5個 | 対象外 | なし | 利用不可 |
| Pro | 月$20(年払いで月$17相当) | 利用可 | ベータ(順次展開) | あり | 使用量クレジットで利用 |
| Max | 月$100 | 利用可 | ベータ(順次展開) | あり | 週次上限の最大半分まで追加料金なし |
| Ultra | 月$200 | 利用可 | ベータ(順次展開) | あり | 週次上限の50%まで追加料金なし |
| Team(Standard/Premium席) | 1席 月$25/$125(年払いで$20/$100) | 利用可・組織内共有可 | ベータ(オーナーが管理) | あり | Premium席は週次上限の50%、Standard席は使用量クレジット |
| Enterprise | 1席 月$20(年払い・最低20席)+利用分はAPI料金 | 利用可・組織内共有可 | ベータ(オーナーが有効化、Lite席は対象外) | あり | 利用可(API料金で請求) |

料金・上限は改定が多い。契約前に[公式の料金ページ](https://claude.com/pricing)で確認すること。プラン名(Max・Ultra)の経緯や各モデルの位置づけは[Claude(Anthropic)の基本](../part03-ai-chat-tools/claude-basics.md)を参照。

### Google Drive・GitHubとの連携

- **クラシックプロジェクト**: プロジェクトのファイル欄の「+」からGoogle Driveを選ぶと、ドキュメントをナレッジに追加できる。追加したGoogleドキュメントはDrive側の更新が同期される(大きなプロジェクトでは反映に数時間かかることがある)。ただし**Drive連携は非公開(Private)プロジェクトでのみ使え、共有プロジェクトでは選べない**。Team・Enterpriseでは、オーナーがGoogle Workspaceコネクタを組織で有効にしている必要がある
- **新しいプロジェクト**: 「Context」にGoogle Driveのフォルダ、GitHubリポジトリ(github.com上のもの。GitHub Enterprise Server・GitLab・Bitbucketは対象外)を追加できる。フォルダとDriveフォルダは合計10個まで。アップロードしたファイルはコピーなので、手元で更新したら再アップロードして「Replace」を選ぶ必要がある

## 注意点・よくある誤解

- **「プロジェクト」が2種類あることを前提に情報を読む**: 2026年9月以降に書かれた解説の「プロジェクト」は、新しいプロジェクト(コーディネーター+スレッド)を指していることがある。「共有できない」「ファイルが480MBまで入る」といった記述は新しいプロジェクトの話で、クラシックには当てはまらない(逆も同様)
- **Pro・Max・Ultraでは既存プロジェクトが自動で新しい形式に移されることがある**: 公式ヘルプによると、一部のユーザーの既存プロジェクトは新しいプロジェクトへ移行が始まっており、指示・ファイル・会話履歴・スケジュールタスクは引き継がれる(直近30日に使ったプロジェクトは事前にメールで通知)。画面が変わっても中身が消えたわけではない
- **「アップロードした資料は毎回全文読まれる」とは限らない**: 有料プランのクラシックプロジェクトは、ナレッジがコンテキスト上限に近づくとRAGモードに移り、質問に関係しそうな部分だけを検索して参照する。「資料に書いてあるのに答えに反映されない」場合は、RAGの目印が出ていないか確認し、資料を絞る・質問に資料内の用語を使う
- **新しいプロジェクトは利用量を早く消費する**: スレッド1本が1セッション分の利用量を使い、コーディネーター自身も報告を読むたびにトークンを使う。何もしていないプロジェクトは消費しないが、スケジュールタスクなどで起き上がると消費する。「Project settings → Usage」でスレッド別の使用量を確認し、軽い作業は小さいモデルにする、同時に動かすスレッド数を減らすよう頼む、などで抑える
- **Freeは5個まで**: 業務単位・案件単位でプロジェクトを使い回す設計にし、使い終わったものはアーカイブ・削除する
- **プロジェクトを分けると記憶も分かれる**: 取引先ごとにプロジェクトを分ければ、A社の話がB社の会話に混ざるのを防げる。ただしアカウント全体のメモリは既定で併用されるため、完全に分けたい場合は「Use account memory」をオフにする
- **Google Drive連携は共有プロジェクトでは使えない**: チームで使うクラシックプロジェクトでは、ファイルを都度アップロードする運用にする
- **社外への一般公開はできない**: GPTストアも退役したため、社外の不特定多数に使わせたい場合は、API連携やCopilot Studioなど別の手段を検討する([カスタムAI機能の比較と使い分け](custom-ai-tools-comparison.md)参照)
- **機密情報はプランごとの学習設定を確認してから入れる**: 個人向けプラン(Free・Pro・Maxなど)では、「設定 → プライバシー → Help improve Claude」がオンだと会話がモデルの改善に使われ得る。オフにすれば以後の新しい会話は学習に使われない。Team・Enterpriseは商用契約の条件に従う。機密性の高い資料を入れるプロジェクトは、契約形態と設定を確認してから作る

## 最初の一歩

自分が繰り返し同じ前提を説明してからClaudeに相談している業務を1つ選び、その前提をプロジェクト指示に、関連資料をナレッジに登録したクラシックプロジェクトを1つ(非公開で)作ってみる。作成画面に「Project coordinator」が出る人は、オフにしてから作ると従来どおりの動きになる。

## 関連トピック

- [GPTsの作り方と公開設定](gpts-creation-basics.md)
- [Gem(Geminiのカスタムボット機能)の基本](gemini-gem-feature.md)
- [カスタムAI機能の比較と使い分け](custom-ai-tools-comparison.md)
- [Claude(Anthropic)の基本](../part03-ai-chat-tools/claude-basics.md)
- [主要AIチャットツールのメモリ・プロジェクト機能比較](../part03-ai-chat-tools/ai-chat-tools-memory-and-context-comparison.md)
- [Claude Coworkの基本](../part11-ai-agents/claude-cowork-basics.md)
- [Claude Codeの基本](../part11-ai-agents/claude-code-basics.md)

## 更新履歴

### 2026-12-19: 新しいプロジェクト(コーディネーター+並行スレッド、ベータ)とクラシックプロジェクトの区別を反映して全面改訂
- **内容**: 2026年9月17日発表・11月30日にTeam/Enterpriseへ拡大した新しいプロジェクト(コーディネーター、クラウド上の並行スレッド、共有メモリ、指示16,000文字、ファイル上限、共有不可、利用量の消費)と、従来型が「クラシックプロジェクト」になったことを反映し、使い分け表・作成手順・指示例・管理者向け有効化手順(Teamの既定オン日程、対象外の組織)を新設。共有権限名を公式表記の「Can view/Can edit」、公開範囲を「Public/Private」に訂正。プロジェクトメモリと「Use account memory」、プロジェクトタグ(2026年12月18日GA)を追加。料金表をMax/Ultraの現行プラン名とFable系の扱いに更新。公式で確認できなかった記述(20万トークンという上限値、RAG時の約200万トークン換算、プロジェクト数「実質無制限」、Opus 5/Fable 5時代のモデル記述、GPTs/Gemの比較表の一部)は削除
- **出典**: [Claude Help Center: What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) / [Claude Help Center: How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) / [Claude Help Center: Retrieval augmented generation (RAG) for projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects) / [Claude Help Center: Manage project visibility and sharing](https://support.claude.com/en/articles/9519189-manage-project-visibility-and-sharing) / [Claude Help Center: Turn on the new version of projects for your Team or Enterprise organization](https://support.claude.com/en/articles/18672918-turn-on-the-new-version-of-projects-for-your-team-or-enterprise-organization) / [Claude Help Center: Uploading files to Claude](https://support.claude.com/en/articles/8241126-uploading-files-to-claude) / [Claude Help Center: Use Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors) / [Claude Help Center: Use Claude's chat search and memory to build on previous context](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) / [Claude Code Docs: Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects) / [Claude Blog: Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned) / [Claude Blog: Claude projects are now in beta on Team and Enterprise plans](https://claude.com/blog/claude-projects-beta-on-team-and-enterprise) / [Claude changelog: Project tags is now generally available](https://claude.com/changelog/project-tags-is-now-generally-available) / [Anthropic公式: Plans & Pricing](https://claude.com/pricing) / [Claude Privacy Center: How do I change my model improvement privacy settings?](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings)

### 2026-08-19: Opus 5の登場とCowork統合を反映して最新化
- **内容**: 2026年7月24日に登場したOpus 5がOpus 4.8を継いでMaxプランの既定モデル・Proプランの最上位選択モデルになったことを「利用できるモデル」節とモデルの使い分けの記述に反映。Web/デスクトップ版でChatとCoworkのホーム画面・サイドバーが統合され、Projects/artifactsが両モードで共通化された点を新設し、Coworkの基本ページへの相互リンクを追加。料金プラン表・Fable 5のアクセス条件・ファイル容量(30MB/ファイル)・RAGモードへの自動切り替え・Free版のプロジェクト数上限(5個)・Google Drive連携の制約は2026年8月時点でも変更がないことを裏取りの上で確認し、日付表記のみ更新
- **出典**: [Axios: Anthropic releases new model, Opus 5](https://www.axios.com/2026/07/24/anthropic-releases-new-model-opus-5)、[X (@mikeyk): Chat and Cowork now share one home tab](https://x.com/mikeyk/status/2074531605537046953)、[TechCrunch: Claude Cowork expands to mobile and web](https://techcrunch.com/2026/07/07/the-coding-agent-wars-are-spilling-into-the-rest-of-the-office-claude-cowork/)、[VentureBeat: Anthropic brings Claude Cowork to mobile and web](https://venturebeat.com/technology/anthropic-brings-claude-cowork-to-mobile-and-web-as-usage-data-shows-most-users-arent-coding)、[Tech Times: Claude Fable 5 Billing Splits Today](https://www.techtimes.com/articles/320999/20260720/claude-fable-5-billing-splits-today-max-gets-it-free-pro-pays-per-token.htm)

### 2026-07-22: プラン・料金体系とFable 5関連の記述を最新化
- **内容**: プラン別の料金表(Free/Pro/Max 5x・20x/Team Standard・Premium/Enterprise)を新設し、2026年7月20日付でFable 5がMax・Team Premiumに標準搭載(他モデル比50%の利用上限)、Pro・Team Standardはクレジット経由アクセスになった変更を反映。プロジェクト内のモデル選択、RAGモードの実質容量(約200万トークン相当)、Google Drive連携・共有権限(「Can use」「Can edit」)の表記を裏取りの上で更新
- **出典**: [Claude Help Center: What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)、[Claude Help Center: Retrieval augmented generation (RAG) for projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)、[Claude Help Center: Manage project visibility and sharing](https://support.claude.com/en/articles/9519189-manage-project-visibility-and-sharing)、[Claude Help Center: Use Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)、[Tygart Media: Claude Team Pricing 2026](https://tygartmedia.com/claude-team-pricing-2026-standard-premium-seats/)、[Tygart Media: Claude Pricing Tiers Compared](https://tygartmedia.com/claude-pricing-tiers-compared-free-pro-max-team-enterprise/)、[Claude Help Center: Claude Fable 5 on your plan](https://support.claude.com/en/articles/15424964-claude-fable-5-on-your-plan)、[Tech Times: Claude Fable 5 Ends Subscription Limbo](https://www.techtimes.com/articles/320905/20260718/claude-fable-5-ends-subscription-limbo-permanent-max-credits-only-pro.htm)

### 2026-07-06: 初版執筆
- **内容**: Claude Projectsの仕組み(カスタム指示・ナレッジ・会話履歴の統合、容量上限とRAGモードへの自動切り替え)、GPTs・Gemとの比較表、作成手順、カスタム指示の記入例、Team/Enterpriseでの共有設定、Google Drive/GitHub連携の制約、データ学習ポリシーの違いを整理
- **出典**: [Claude Help Center: What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)、[Claude Help Center: How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)、[Claude Help Center: Manage project visibility and sharing](https://support.claude.com/en/articles/9519189-manage-project-visibility-and-sharing)、[Anthropic: Collaborate with Claude on Projects](https://www.anthropic.com/news/projects)、[Claude Help Center: Use Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)、[Tom's Guide: Claude just made two of its best features free](https://www.tomsguide.com/ai/claude-just-made-two-of-its-best-features-free-heres-how-to-use-projects-and-artifacts)
