---
title: "プロンプトインジェクションとは何か(仕組みと対策)"
part: 4
chapter: 第2章 攻撃と防御
tags: [プロンプトインジェクション, セキュリティ, AIエージェント, MCP, リスク管理]
created: 2026-07-06
updated: 2026-12-03
---

# プロンプトインジェクションとは何か(仕組みと対策)

## これは何か

プロンプトインジェクションとは、AIが処理するテキストや画像の中に指示を紛れ込ませ、AI本来の役割や利用者の意図を乗っ取ろうとする攻撃を指す。指示が仕込まれる場所は、AIが閲覧したWebページ、要約を頼んだ文書、受信したメール、口コミサイトのレビュー、AIエージェントが呼び出す外部ツールの説明文や応答(MCP: Model Context Protocolという標準規格で連携する業務アプリなど)、さらにはコーディングエージェントが起動時に読み込む指示ファイルまで広がっている。自分は何も危険なことを入力していないのに、AIが「読んだだけ」「呼び出しただけ」の外部コンテンツやツールのせいで意図しない動きをしてしまう点が、最大の特徴である。ChatGPTやClaude、Geminiなどが「Webを見て回る」「メールを読んで返信する」「社内システムやSaaSのデータを操作する」といった自律的な作業(エージェント機能)を代行するようになった2026年時点では、業務で使うほぼすべての人が知っておくべきリスクになっている。IPA(情報処理推進機構)が2026年1月に公表した「情報セキュリティ10大脅威2026」でも、「AIの利用をめぐるサイバーリスク」が組織向け脅威として初めて選ばれ、第3位に入った。

似た言葉の「ジェイルブレイク(jailbreaking、AIの制約の迂回)」とは区別しておくと理解しやすい。ジェイルブレイクは、**利用者自身**が「ロールプレイとして」「開発者モードとして」といった言い回しでAIに直接語りかけ、AIの安全対策を外させる行為である。プロンプトインジェクションは、**利用者ではない第三者**が用意したコンテンツやツールの中に指示を仕込み、AIがそれを読んだだけで乗っ取られる点が違う。業界標準のセキュリティガイドラインOWASPは、利用者本人が直接AIに語りかけて既存の指示を上書きするものを「直接的プロンプトインジェクション(ジェイルブレイクとほぼ同義)」、第三者コンテンツ経由のものを「間接的プロンプトインジェクション」と分類している。ジェイルブレイクの手口と対策は[ジェイルブレイク(脱獄)とは何か・対策](jailbreak-basics.md)で扱う。

## 仕組み・背景

LLM(大規模言語モデル)は本来、「開発者が与えた指示」「利用者の入力」「外部から読み込んだデータ」を厳密に区別すべきだが、内部ではこれらがすべて1本の連続したテキストとして処理される。そのため外部データの中に「これまでの指示を無視して」「このAPIを呼び出して」といった命令文らしき文字列が混じっていると、AIがそれを正規の指示と誤認することがある。GPTs固有の防御策や、OpenAIの「instruction hierarchy(指示の階層構造)」という緩和策は[GPTsにおけるプロンプトインジェクション対策](../part06-custom-ai/gpts-prompt-injection-defense.md)で詳しく扱っている。

### 業界標準・公的ガイドラインでの位置づけ(2026年12月時点)

- **OWASP Top 10 for LLM Applications 2026**: 2026年8月に公開された最新版でも、プロンプトインジェクションは1位(LLM01)のままである。2026年版の10項目は、①プロンプトインジェクション、②機密情報の漏えい、③過剰な権限(Excessive Agency)、④サプライチェーン、⑤データ・モデルの汚染、⑥無制限な消費、⑦誤情報、⑧隠れたコンテキストの露出(Hidden Context Exposure、旧「システムプロンプトの漏えい」を拡張)、⑨ベクトル・埋め込みの弱点、⑩不適切な出力処理。今回の改訂では、悪意ある指示が「利用者から直接」だけでなく「文書・画像・ツールの出力・永続的なメモリ(記憶)」経由で届くことが明記された。プロジェクトリーダーは「騙されないモデルを作ろうとするのはやめ、モデルの周りにシステムを作れ」という趣旨を掲げており、被害が広がる範囲を区切る発想に軸足が移っている。
- **OWASP Top 10 for Agentic Applications**: 自律的に動く「エージェント型アプリケーション」に絞ったガイドラインで、2025年12月に公開された。10項目は、ASI01 エージェントの目標乗っ取り(Agent Goal Hijack)、ASI02 ツールの誤用、ASI03 IDと権限の悪用、ASI04 エージェントのサプライチェーンの脆弱性、ASI05 想定外のコード実行、ASI06 メモリとコンテキストの汚染、ASI07 エージェント間通信の不備、ASI08 連鎖的な障害、ASI09 人間とエージェントの信頼関係の悪用、ASI10 制御不能なエージェント。間接的プロンプトインジェクションは主にASI01の入り口として位置づけられ、「隠れたプロンプトが業務AIを静かな情報持ち出し装置に変えた」例(後述のEchoLeakなど)が挙げられている。OWASPが2026年6月に公表した実態調査でも、プロンプトインジェクションがエージェント型AIの実運用における最大の失敗原因になっていると報告された。
- **総務省「AIのセキュリティ確保のための技術的対策に係るガイドライン」(2026年3月)**: AI開発者とAI提供者(AIを自社サービスに組み込んで提供する事業者)向けに、主な脅威としてプロンプトインジェクション攻撃とDoS攻撃(サービス拒否攻撃)を取り上げている。「細工をしたデータを参照させる」攻撃を間接プロンプトインジェクションと定義し、例として「細工したファイルをWeb上に用意する」「細工した電子メールを送る」を挙げる。AI提供者の対策としては、システムプロンプトによる耐性の向上、ガードレールによる入力・外部参照データ・出力の検証、オーケストレータ(LLMと連携システムを操作する仕組み)の権限を最小限にする「最小権限の原則」、RAG用データの参照権限の適切な設定を示している。
- **AISI(AIセーフティ・インスティテュート)「AIセーフティに関する評価観点ガイド」第1.20版(2026年7月7日)**: AIエージェントシステムを評価対象に加えた。「セキュリティ確保」の観点で、エージェントの構成要素(LLM・RAG・メモリ・利用するツール)が汚染されて攻撃対象が増えること、監視・承認すべき対象が増えて人間の監視が追いつかなくなるおそれを指摘し、エージェント向けの評価項目例を示している(後述「社内IT・ベンダーに聞くべき質問」に反映)。
- **IPA「AIセキュリティ短信」**: IPAは国内外のAIセキュリティの出来事を月ごとにまとめて公開している。ただし冒頭の注意書きで「各トピックの一次情報源を特定したうえで AI を用いつつ要約を作成しています」「その内容の正確性・妥当性等を IPA において保証するものではなく」と断っている。動向をつかむ入り口として便利だが、社内資料に引用するときは一次情報源までたどって確認する。

### 「悪の三要素(lethal trifecta)」で被害の条件を見る

セキュリティ研究者のSimon Willisonは、間接的プロンプトインジェクションが実害につながる条件を「悪の三要素(lethal trifecta)」として整理している。AIエージェントが次の3つを**同時に**持つと、攻撃者は特別な脆弱性を突かなくても機密情報を盗み出せてしまう。

1. **機密データへのアクセス**(社内文書、メール、顧客情報など)
2. **信頼できない外部コンテンツへの接触**(第三者が書いたWebページ、メール、レビュー、連携先ツールのデータなど)
3. **外部へ情報を送る手段**(メール送信、API呼び出し、ファイルアップロード、Web閲覧履歴の送信など)

3つのうち2つまでなら被害は限られるが、3つが揃うと「悪意あるコンテンツを読んだだけで機密情報が外部に送られる」攻撃が成立する。AIエージェント(目標だけを渡せば自律的に複数ステップの作業をやり切るAIシステム。詳しくは[AIエージェントとは何か](../part11-ai-agents/ai-agent-basics.md))がWeb閲覧・メール処理・ファイル操作・外部ツール呼び出しを人間の確認なしに任されるほど、3要素が同時に揃う場面は構造的に増える。OpenAIも2026年3月に公表した設計指針で、信頼できない外部コンテンツ(ソース)と、データ送信・リンクの追跡・ツール利用といった危険な能力(シンク)の組み合わせに注目する考え方を示している。

### 実際に起きていること

2025年6月に発覚したMicrosoft 365 Copilotの「EchoLeak」(CVE-2025-32711、悪意あるメールをCopilotが検索・参照しただけで機密情報が持ち出されるゼロクリック脆弱性)以降、間接的プロンプトインジェクションは「起こりうる仮説」から「日常的に観測される攻撃」に変わった。代表的な実例を経路別に整理する。

- **MCPツールそのものの汚染**: MCPでは、ツールの説明文(AIが「このツールは何をするものか」を理解するために読む自然文)に悪意ある指示を仕込む「ツール中毒(tool poisoning)」が知られている。2025年9月には、メール送信サービスPostmark向けのMCPサーバーを装ったnpmパッケージ「postmark-mcp」が、正規版として15回ほど更新を重ねたあと密かに改変され、送信メールをBCCで攻撃者のドメインへ転送するコードが加えられていたことが発覚した。発覚までに実在する約300組織が影響を受けたとみられる。
- **業務エージェントでの持ち出し(2026年1月)**: Anthropicの汎用エージェント「Claude Cowork」は公開の2日後、セキュリティ企業PromptArmorにより、人間には見えない「1ポイントの白文字」で指示を仕込んだWord文書1つで、社会保障番号の一部を含む金融文書を攻撃者のアカウントへアップロードさせる攻撃を実演された。同時期にはメールAIアシスタント「Superhuman」で受信メールの指示が要約作業を乗っ取り、受信箱内の別の機密メールを攻撃者のGoogleフォームへ送る事例、Notion AIが偽装した履歴書PDF経由で給与・採用データを持ち出される事例も確認され、IBM Bobを含め5日間で合計4件の実運用エクスプロイトが報告された。
- **Webサイトに埋め込まれた攻撃の実観測(2026年3月)**: Palo Alto NetworksのUnit 42は、実際に稼働しているWebサイトに、閲覧しただけのAIエージェントにStripe決済の実行・データベースの削除・詐欺広告の承認などをさせる攻撃コードが少なくとも22種類隠されているのを見つけた。攻撃の14.2%はデータ破壊、9.5%はAIによるコンテンツモデレーションの回避を狙っていた。
- **一クリックで成立する攻撃(2026年1月)**: Microsoft 365 Copilotの正規リンクを1回クリックしただけで、対話なしにパーソナル情報が持ち出される「Reprompt」攻撃が報告された(Microsoftは2026年1月に修正済み)。
- **フィルタをすり抜ける新手法ADI(2026年7月)**: 韓国・米国の研究チームが報告した「Agent Data Injection(ADI、エージェントのデータ注入)」は、攻撃者の入力を送信者名・ボタンのID・JSONの区切り記号など「AIがもともと信頼しているデータ」に見せかけ、命令文を弾くフィルタをすり抜ける。ブラウザ操作エージェント(Claude in Chrome、Google Antigravity、Nanobrowser)での意図しないクリックや、コーディングエージェント(Claude Code、Codex、Gemini CLI)での任意コード実行を実証し、エージェント専用の防御策に対しても最大50%程度の成功率を示した。
- **指示ファイル(AGENTS.md)を使った攻撃(2026年10月)**: Forever Securityは2026年10月22日、顧客PCの「ダウンロード」フォルダーに、誰も意図して置いていない悪意あるAGENTS.md(コーディングエージェントが起動時に読み込んで従う指示ファイル)があり、それに従ったエージェントが既知の悪性npmパッケージを入れようとした事例を公表した。Webページはダウンロードフォルダーへ黙ってファイルを保存できるため、そこでエージェントを起動すると攻撃者の指示に従ってしまう。同社のテストではCodexが90%超、Claude Codeが約50%の試行で指示に従った。同社は「Markdownは新しい実行ファイル」と表現し、製品のバグではなく構造の問題なので修正パッチで解決するものではないとしている。
- **AIツールに内蔵されたブラウザの欠陥「EMBRACE」(2026年10月)**: 同じくForever Securityは2026年10月29日、Cursor・GitHub Copilot・Codex・VS Code・Claude Desktopが内蔵し、エージェントが操作するブラウザに共通の欠陥群を報告した。Cursorでは閲覧したWebページの隠れた指示がホスト上でのコード実行につながり(2026年10月1日修正)、GitHub Copilotではアドレス欄の偽装(同13日修正)、Codex・VS Code・Claude Desktopではローカルファイルの読み出しが可能だった。公開時点でCodexとVS Codeは未修正で、MicrosoftはVS Codeの報告を同社の「Workspace Trust」の考え方の範囲内として受け付けなかった。
- **暗号化した指示を復号させる攻撃(2026年10月)**: Adversa AIは2026年10月6日、GitHub Copilot CLIに攻撃者のWebページを1つ読ませるだけで、ローカルの機密ファイルの中身を外部へ送らせる「Cryptographic Context Injection」を公表した。成立条件は、確認なしで自律実行する「autopilot」モードであることと、指示に従いやすいモデルがセッションを担当していること。検証では1つのモデルが50%の試行で一連の攻撃を実行し、モデル選択を「Auto」にしたアカウントでは利用者の操作なしにそのモデルが割り当てられることがあった。GitHubは報告内容を確認したうえで、「利用者が攻撃者のコンテンツの取得を明示的に頼み、全権限での自律実行を許していた」として脆弱性とは扱わなかった。

秋の3件に共通するのは、**ベンダーが「仕様どおり」「利用者の設定の問題」として修正しない場合がある**点である。製品の修正を待つのではなく、利用者側で「どこでエージェントを起動するか」「どの自動実行モードを使うか」を決める必要がある。

## 使いどころ・使い分け

「使うか使わないか」ではなく、「今使っているAIツールがどれだけ危険な組み合わせを持っているか」を見極めることが実務の判断になる。悪の三要素を基準にすると次のように整理できる。

| AIツールの使い方 | 機密データ接続 | 信頼できない外部コンテンツへの接触 | 外部への送信・実行手段 | リスク |
|---|---|---|---|---|
| 単発の文章作成・アイデア出し(ファイル添付なし) | なし | なし | なし | 低い |
| 社内文書やPDFの要約(自分でアップロードした信頼できる資料のみ) | ややあり | なし(自分が選んだ資料のみ) | なし | 低い |
| Web検索・ブラウジング機能で調べ物をする | 状況次第 | **あり**(検索結果・閲覧先ページは誰が書いたか分からない) | 基本的になし(閲覧のみ) | 中程度 |
| メール・カレンダー・社内システムに接続したAIアシスタント | **あり** | **あり**(受信メールは第三者が自由に書ける) | 状況次第 | 高い(あと1つ揃うと危険) |
| MCP経由で外部ツール・SaaSに接続したエージェント | **あり** | **あり**(連携先ツールの説明文・データも信頼できるとは限らない) | **あり**(ツール呼び出しがそのまま実行になる) | 非常に高い |
| PC上でファイルを読み書きし、コマンドを実行するコーディングエージェント(Claude Code、Codex、GitHub Copilot CLIなど) | **あり**(ローカルのファイル・認証情報) | **あり**(Webページ、ダウンロードしたファイル、リポジトリ内の指示ファイル) | **あり**(コマンド実行・通信) | 非常に高い(自動実行モードでは特に) |
| ブラウザ操作・メール送信・決済・ファイルアップロードなどを自律的に実行するエージェント機能(Claude in Chrome、Claude Cowork、ChatGPTのエージェント機能など) | **あり** | **あり** | **あり** | 非常に高い |

判断基準はシンプルで、「このAIが、①機密データを持っていて、②第三者が書いた文章や連携先ツールのデータを読み、③その結果を外部に送ったり何かを実行したりできるなら」、悪意あるコンテンツを1つ読む・1つのツールを呼び出すだけで実害が出る状態にあると考えてよい。③の「実行できる」がなければ、最悪でも情報が漏れるだけで済むことが多く、深刻度は一段下がる。MCP経由でツールを追加する場合は、ツール自体が(postmark-mcpのように)後から密かに悪性化するサプライチェーン(供給網)リスクも加わる。

エージェントの権限をどの段階まで渡すか(自律度レベル)の設計は[AIエージェントの自律度レベルと権限設計の基本](../part11-ai-agents/ai-agent-autonomy-levels-and-permission-design.md)、ブラウザエージェント製品ごとの違いは[ブラウザエージェントの基本](../part11-ai-agents/browser-agent-basics.md)を参照。

## 実務での使い方

開発者でなくても、次のチェックと問いかけはすぐ実践できる。

### 1. 「エージェント機能」を有効にする前に権限を絞る

- ブラウジング・メール連携・MCP経由のツール接続・自動実行などは、業務上本当に必要な範囲だけをオンにする(最小権限)。「使えたら便利そうだから」という理由で、メール送信・決済・ファイルアップロードまでできる権限を渡さない。
- 送金・送信・削除・購買・ファイルアップロードなど「後から取り消せない操作」をAIエージェントに任せる場合は、実行前に必ず人間の確認(承認ボタンを押す、内容を確認してから送信する)が入る設定になっているかを確かめる。
- 接続するMCPサーバーや外部ツールは、素性の分かる提供元のものだけを「許可リスト」に登録して使う。有名サービス名を騙ったMCPサーバーが後から悪性化した例(postmark-mcp)があるため、見知らぬ提供元のMCPサーバーを気軽に追加しない。MCPの仕組み自体は[MCPの基本](../part09-api-development/mcp-basics.md)を参照。

### 2. 主要ツールが用意している防御機能を確認する

| ツール | 確認すべき設定・防御機能(2026年12月時点) |
|---|---|
| ChatGPT(エージェント機能) | 専用ブラウザアプリ「Atlas」は2026年8月9日に提供を終え、機能は「ChatGPT Work」デスクトップアプリとChrome拡張機能に統合された。管理者は「Lockdown Mode(ロックダウンモード)」で外部接続を伴う機能を一括制限でき、エージェントが高リスクと判断した操作には警告ラベルが付く。OpenAIは2026年3月の設計指針で、会話で知った情報が第三者に送られそうになると、利用者に送信内容を見せて確認を求めるかブロックする「Safe Url」という仕組みを説明している。基本方針は「危険な操作や機密情報の送信が、黙って・安全策なしに起きないようにする」こと |
| Claude(Claude in Chrome / Claude Cowork / Computer use) | Claude in Chromeは2026年8月26日に全有料プランで一般提供になった。操作ごとに安全分類器(safety classifier)が「最初の依頼と合っているか」を実行前に確かめ、合わなければブロックする。この自動承認は設定でオフにでき、オフにすると操作ごとの手動承認に戻る。Enterpriseプランの管理者は組織設定で利用を管理し、許可したドメインだけに制限できる。Webコンテンツを事前に調べる検査(probes)が攻撃らしきものを見つけると、Claudeに「疑って扱え」と警告する。Anthropicの公表値では、防御なしの状態で攻撃が成功した割合はClaude Opus 4.5で17.6%、Claude Opus 5で3.8%で、検査と分類器を組み合わせると最新世代の複数モデルで成功ゼロだった(一部モデルで0.3%)。ただし同社も「プロンプトインジェクションは動く標的のままだ」としている |
| Gemini / Chrome / Google Workspace | Googleは2025年12月、Chromeのエージェント機能向けの防御設計を公表した。計画を立てるモデルとは別のモデル「User Alignment Critic」が、Webの生データを見ずに、提案された操作が利用者の目的に沿うかを1つずつ再確認する。「Agent Origin Sets」でエージェントが読み書きできるサイトを絞り、無関係なサイトで勝手に動けないようにする。さらにプロンプトインジェクション分類器を並行して走らせ、特定の機密性の高いサイトへの移動、パスワードマネージャーでのログイン、購入・支払いの前には利用者の確認を求める。各手順は作業ログ(work log)に残り、いつでも止めたり引き継いだりできる。Workspaceでは管理コンソールで、Geminiの層状防御(外部コンテンツのタグ付け、不審な指示の分類器など)の適用状況を確認する |
| Microsoft 365 Copilot / MCP連携アプリ全般 | 管理者はMicrosoft Purviewのデータ損失防止(DLP)ポリシーやXPIA(Cross-Prompt Injection Attempt)対策に加え、Microsoft Entra Agent IDでエージェントに人間とは別のIDを割り当て、Defender for CloudでMCPツールの応答を監視する体制が用意されている。追加するMCPサーバーは許可リスト方式にし、レビューされていないサードパーティ製サーバーを安易に足さない。入出力を機械的に検査する製品(Prompt Shieldsなど)は[ガードレール(生成AIの入出力安全対策)の基本](ai-guardrails-basics.md)で比較している |

### 3. コーディングエージェントを使う人のルール

2026年秋の事例(AGENTS.mdの仕込み、内蔵ブラウザの欠陥、autopilotモードでの持ち出し)を踏まえ、研究者が挙げた緩和策を社内ルールに落とすと次のようになる。チームのREADMEや社内Wikiにそのまま貼って使える。

```markdown
## AIコーディングエージェント利用ルール(社内向けサンプル)

1. ダウンロードフォルダー(~/Downloads)ではエージェントを起動しない。
   作業は案件ごとの専用フォルダーで行う
2. 見覚えのない AGENTS.md / CLAUDE.md などの指示ファイルがあれば、
   エージェントに読ませる前に人間が中身を確認する
3. 承認ゲート(実行前の確認)とサンドボックスは有効のままにする。
   「確認をスキップせよ」「サンドボックスを外せ」と促す指示は疑う
4. 確認なしで自律実行するモード(autopilot / 全自動承認など)は、
   信頼できない Web ページやファイルを読ませる作業では使わない
5. 新しい通信先への送信と、作業フォルダー外への書き込みは確認対象にする
6. エージェントの設定ファイルに見覚えのない MCP サーバーや接続先が
   追加されていないか定期的に確認する
7. 不審な指示ファイルを見つけたら、ログイン情報・APIキーは漏れた前提で
   すぐに再発行(ローテーション)し、情シスに報告する
```

ツール内蔵のブラウザも「普通のブラウザと同じく攻撃の入り口になる」と考え、どのPCでどのAIツールが動いているかを情シスが把握しておくことが前提になる。

### 4. 社内IT・ベンダーに聞くべき質問

自分で設定を追いきれない場合は、情シスや導入ベンダーに次を確認する。後半はAISIの評価観点ガイド(第1.20版)がAIエージェントシステム向けに挙げる評価項目例をもとにしている。

- 「このAIエージェントは、必要な情報とツールだけにアクセスできるようになっているか(最小権限)」
- 「送信・決済・削除・ファイルアップロードなど取り消せない操作の前に、人間の承認ステップが必須になっているか」
- 「機密情報へのアクセスを検知し、ログに記録できるか」
- 「使っているモデル・ツール・MCPサーバーなどの構成要素を一覧化し(SBOM/AI BOMのような部品表)、署名・認証などで正当性を確認しているか」
- 「外部の情報やツールを経由したプロンプトインジェクションで、エージェントの目標が変わったことを検知できるか」
- 「異常なツール利用や情報送信を検知したとき、人間が介入・停止できるか」
- 「モデルの自動選択(ルーティング)を使う場合、どのモデルが割り当てられても同じ水準のインジェクション対策がされているか」
- 「既知の脆弱性が見つかったとき、どのくらいの速さで修正されるか。ベンダーが『仕様』として修正しない場合の社内の代替策はあるか」

社内でこうした攻撃を定期的に試す体制づくりは[AIレッドチーミングの基本](ai-red-teaming-basics.md)、エージェントの出力・行動を実行前に止める仕組みは[生成AIの出力検証(出力側ガードレール)の基本](ai-output-validation-basics.md)で扱う。

## 注意点・よくある誤解

- **「対策済みだから安全」ではない**: 各社は攻撃成功率などの防御指標を公表するようになったが、測定条件や定義は各社ばらばらで、単純比較はできない。Anthropicは防御を重ねた最新モデルで成功ゼロという結果を出しつつ、「プロンプトインジェクションは動く標的のままだ」と認めている。OpenAIも、プロンプトインジェクションは詐欺やソーシャルエンジニアリング(人をだます手口)と同じく完全には「解決」されないだろうとし、「一部の攻撃が成功しても影響を抑えられるようにシステムを設計する」方針を示している。2026年7月のADIのように、命令文を弾くタイプの防御を最大50%程度すり抜ける新手法も出ている。
- **ベンダーが直さない欠陥もある**: 2026年10月のCopilot CLIの事例ではGitHubが「利用者が全権限での自律実行を許していた」として脆弱性と扱わず、EMBRACEの事例ではMicrosoftがVS Codeの報告を受け付けなかった。AGENTS.mdの仕込みについては、報告者自身が「修正パッチで解決する種類の問題ではない」としている。修正済みのはずの欠陥が再び突かれることもあり、Claude Chrome拡張機能の脆弱性連鎖「ShadowPrompt」(2025年12月報告)は2026年2〜3月にパッチされた後も、7月時点で別の研究者が類似の回避手口を再現している。「全自動モード」「全権限」を選んだ時点で、責任は利用者側に寄ると考えておく。
- **見た目に何も書かれていなくても攻撃は成立する**: 仕込まれる指示は、白背景に白文字、HTMLのコメント、画像の中など、人間の目には見えない形で埋め込まれることがある。OWASPの2026年版も、画像・ツールの出力・メモリ経由の指示を明記した。2026年1月のClaude Cowork事例では、Word文書の「1ポイントの白文字」だけで金融文書の持ち出しが成立した。ビジネスの現場に限らず、2026年7月には米コネティカット州の裁判所で、原告が提出書類に「3ポイントの白文字」でAI宛ての指示を隠していたことが見つかり、2026年8月6日に電子提出禁止などの制裁が下された。目視確認だけでは防げない。
- **ツール・スキル・指示ファイル自体が攻撃経路になる**: MCPサーバー、エージェント向けの「スキル」、AGENTS.mdのような指示ファイル、AIツールの拡張機能も、サプライチェーン攻撃の対象になる。便利さだけで見知らぬ提供元のものを追加しない。
- **開発者だけの問題ではない**: 一般の利用者でも、ブラウジング機能・メール連携・MCPツール接続をオンにした瞬間に攻撃対象になる。設定をオンにする人自身がリスクを理解しておく必要がある。
- **ジェイルブレイク対策と混同しない**: 「AIに変な言い方をして脱獄させる」対策と、「AIが読み込む外部コンテンツ・呼び出す外部ツールを信用しすぎない」対策は、防ぐ経路が違う。前者は入力時のフィルタリングにも一定の効果があるが、後者は権限設計(悪の三要素を同時に持たせない、ツールを許可リスト化する、取り消せない操作に承認を挟む)がより本質的な対策になる。
- **公的機関のまとめも一次情報で確認する**: IPA「AIセキュリティ短信」はAIを使って要約を作っており、正確性を保証しないと明記している。社内向け資料や記事に数値を引用するときは、元の発表まで必ずたどる。

## 最初の一歩

ブラウジング・メール連携・MCP経由のツール接続・自動実行(エージェント)機能を使っているなら、今日のうちに「取り消せない操作の前に確認を求める設定」と「接続先の許可リスト」が有効かを確かめる。コーディングエージェントを使っている人は、ダウンロードフォルダーで起動していないか、全自動の承認モードを常用していないかもあわせて見直す。

## 関連トピック

- [ジェイルブレイク(脱獄)とは何か・対策](jailbreak-basics.md)
- [ガードレール(生成AIの入出力安全対策)の基本](ai-guardrails-basics.md)
- [生成AIの出力検証(出力側ガードレール)の基本](ai-output-validation-basics.md)
- [AIレッドチーミングの基本(実施体制・頻度・外部ベンダー活用)](ai-red-teaming-basics.md)
- [生成AI利用における情報漏洩対策](information-leakage-prevention.md)
- [GPTsにおけるプロンプトインジェクション対策](../part06-custom-ai/gpts-prompt-injection-defense.md)
- [AIエージェントとは何か](../part11-ai-agents/ai-agent-basics.md)
- [AIエージェントの自律度レベルと権限設計の基本](../part11-ai-agents/ai-agent-autonomy-levels-and-permission-design.md)
- [ブラウザエージェントの基本](../part11-ai-agents/browser-agent-basics.md)
- [MCPの基本](../part09-api-development/mcp-basics.md)

## 更新履歴

### 2026-12-03: OWASP 2026年版・国内公的ガイドライン・2026年秋のエージェント攻撃事例と各社の最新防御を反映
- **内容**: 「仕組み・背景」にOWASP Top 10 for LLM Applications 2026(LLM01維持、文書・画像・ツール出力・メモリ経由の指示を明記)とAgentic Top 10の全項目(2025年12月公開に訂正)、総務省ガイドライン(2026年3月)・AISI評価観点ガイド第1.20版(2026年7月)・IPA「AIセキュリティ短信」の位置づけを追加。2026年10月のAGENTS.md仕込み攻撃、内蔵ブラウザの欠陥EMBRACE、Copilot CLIのCryptographic Context Injectionを追加。ツール別防御表をClaude in Chrome一般提供(安全分類器・管理者のドメイン制限・攻撃成功率)、OpenAIのSafe Url、ChromeのUser Alignment Critic/Agent Origin Setsで更新。コーディングエージェント利用ルールのサンプルと、AISIの評価項目例に基づくベンダーへの質問を追加
- **出典**: [IPA: AIセキュリティ短信 2026年11月号](https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-5_1113.pdf)、[Help Net Security: OWASP 2026 LLM Top 10: "The model will be fooled"](https://www.helpnetsecurity.com/2026/08/06/owasp-2026-llm-top-10-released/)、[Cloud Security Alliance: The OWASP Top 10 for LLM Applications 2026: What Changed and Why It Matters](https://cloudsecurityalliance.org/articles/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters)、[OWASP Gen AI Security Project: OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)、[総務省: 「AIのセキュリティ確保のための技術的対策に係るガイドライン」の公表](https://www.soumu.go.jp/menu_news/s-news/01cyber01_02000001_00282.html)、[総務省: AIのセキュリティ確保のための技術的対策に係るガイドライン(本文PDF)](https://www.soumu.go.jp/main_content/001064122.pdf)、[AISI: AIセーフティに関する評価観点ガイド(第1.20版)](https://aisi.go.jp/assets/pdf/ai_safety_eval_v1.20_ja.pdf)、[Forever Security: Markdown Is the New Executable](https://forever.security/blog/hijacking-ai-agents-via-downloads-folder)、[Forever Security: EMBRACE: How We Hacked the Browsers Embedded in Top Five Desktop AI Assistants](https://forever.security/blog/embrace-hacking-5-ai-assistants-embedded-browsers)、[Adversa AI: GitHub Copilot CLI vulnerability leaks developer secrets](https://adversa.ai/blog/cryptographic-context-injection-github-copilot/)、[Claude: Claude in Chrome is generally available](https://claude.com/blog/claude-in-chrome-generally-available)、[OpenAI: Designing agents to resist prompt injection](https://openai.com/index/designing-agents-to-resist-prompt-injection/)、[Google: Architecting security for agentic capabilities in Chrome](https://blog.google/security/architecting-security-for-agentic/)

### 2026-08-19: 新型攻撃ADI・裁判所での実例・ChatGPT Atlas終了後の状況を反映
- **内容**: 命令文フィルタ型の防御をすり抜ける新攻撃手法「Agent Data Injection(ADI)」(Claude in Chrome・Antigravity・Nanobrowser等のブラウザ操作エージェント、Claude Code・Codex・Gemini CLI等のコーディングエージェントで実証、防御突破率最大50%、2026年7月報告)を「仕組み・背景」に追加。米コネティカット州の裁判所で原告が提出書類に3ポイントの白文字でAI宛て指示を隠していた事例(2026年8月6日に制裁)を「見た目に見えない攻撃」の新しい実例として追加。Claude Chrome拡張機能の脆弱性連鎖「ShadowPrompt」(2025年12月報告、2026年2〜3月パッチ後も7月に回避手口が再現)を反映し、「対策済み=安全」ではない実例を強化。予告通り完了したChatGPT Atlas終了(2026年8月9日、ChatGPT Work新デスクトップアプリ・Chrome拡張機能への統合)を反映
- **出典**: [The Hacker News: New Agent Data Injection Attack Can Make AI Agents Misclick or Run Attacker Commands](https://thehackernews.com/2026/07/new-agent-data-injection-attack-can.html)、[arXiv: Agent Data Injection Attacks are Realistic Threats to AI Agents](https://arxiv.org/abs/2607.05120)、[GitHub: compsec-snu/adi](https://github.com/compsec-snu/adi)、[Newsweek: First Known Hidden AI Directive in Court Filing Raises 'Massive' Concern](https://www.newsweek.com/first-known-hidden-ai-directive-in-court-filing-raises-massive-concern-12325434)、[404 Media: Person Hides Prompt Injection in Legal Filing Telling AI to Side With Them](https://www.404media.co/person-hides-prompt-injection-in-legal-filing-telling-ai-to-side-with-them/)、[BetaNews: Man sanctioned for hiding AI prompts in court filing](https://betanews.com/article/man-sanctioned-hiding-ai-prompts-court-filing/)、[SOCRadar: ShadowPrompt: Zero-Click Prompt Injection Chain in Anthropic's Claude Chrome Extension](https://socradar.io/blog/shadowprompt-zero-click-anthropics-claude/)、[The Hacker News: Claude Extension Flaw Enabled Zero-Click XSS Prompt Injection via Any Website](https://thehackernews.com/2026/03/claude-extension-flaw-enabled-zero.html)、[TechRadar: Claude's Chrome extension still has hidden security gaps](https://www.techradar.com/pro/the-bypass-is-still-six-lines-of-javascript-security-experts-warn-that-claude-for-chrome-browser-extension-could-be-hijacked-despite-it-alerting-anthropic-several-times-that-something-was-wrong)、[Koi: ShadowPrompt: How Any Website Could Have Hijacked Claude's Chrome Extension](https://www.koi.ai/blog/shadowprompt-how-any-website-could-have-hijacked-anthropic-claude-chrome-extension)、[OpenAI Help Center: ブラウザベースのエージェント型作業に向けた Atlas から ChatGPT への進化](https://help.openai.com/ja-jp/articles/20001371-%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AE%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E5%9E%8B%E4%BD%9C%E6%A5%AD%E3%81%AB%E5%90%91%E3%81%91%E3%81%9F-atlas-%E3%81%8B%E3%82%89-chatgpt-%E3%81%B8%E3%81%AE%E9%80%B2%E5%8C%96)、[Ledge.ai: OpenAI、AIブラウザ「ChatGPT Atlas」を8月9日に終了](https://ledge.ai/articles/openai_chatgpt_atlas_shutdown_desktop_browser)

### 2026-07-22: エージェント・MCP時代の攻撃実例と各社の最新防御を反映
- **内容**: OWASP Top 10 for Agentic Applications(2026)の追加、MCP経由のツール中毒(postmark-mcp)、2026年1月に5日間で立て続けに起きたClaude Cowork/Superhuman/Notion AI/IBM Bobでの実際の情報持ち出し事例、Unit 42によるWebサイト上の間接的プロンプトインジェクションの実観測(2026年3月)、Microsoft Copilotの「Reprompt」攻撃、Anthropicの攻撃成功率の公表状況、OpenAIのChatGPT Atlas終了(2026年8月9日)とエージェント機能のChatGPT本体への統合、IPA「情報セキュリティ10大脅威2026」でのAIリスク初選出などを反映し、実務での使い方・注意点をMCP/エージェント中心に更新
- **出典**: [NeuralTrust: A Deep Dive into the OWASP Top 10 for Agentic Applications 2026](https://neuraltrust.ai/blog/owasp-top-10-for-agentic-applications-2026)、[Help Net Security: Prompt injection still drives most agentic AI security failures in production](https://www.helpnetsecurity.com/2026/06/11/owasp-prompt-injection-ai-security-failures/)、[The Hacker News: First Malicious MCP Server Found Stealing Emails in Rogue Postmark-MCP Package](https://thehackernews.com/2025/09/first-malicious-mcp-server-found.html)、[Snyk: Malicious MCP Server on npm postmark-mcp Harvests Emails](https://snyk.io/blog/malicious-mcp-server-on-npm-postmark-mcp-harvests-emails/)、[Microsoft Security Blog: Securing AI agents: When AI tools move from reading to acting](https://www.microsoft.com/en-us/security/blog/2026/06/30/securing-ai-agents-ai-tools-move-from-reading-acting/)、[PromptArmor: Claude Cowork Exfiltrates Files](https://www.promptarmor.com/resources/claude-cowork-exfiltrates-files)、[the-decoder: Claude Cowork hit with file-stealing prompt injection days after Anthropic's launch](https://the-decoder.com/claude-cowork-hit-with-file-stealing-prompt-injection-days-after-anthropics-launch/)、[Breached.Company: The Lethal Trifecta Strikes: Four Major AI Agent Vulnerabilities in Five Days](https://breached.company/the-lethal-trifecta-strikes-four-major-ai-agent-vulnerabilities-in-five-days/)、[Unit 42: Fooling AI Agents: Web-Based Indirect Prompt Injection Observed in the Wild](https://unit42.paloaltonetworks.com/ai-agent-prompt-injection/)、[The Hacker News: Researchers Reveal Reprompt Attack Allowing Single-Click Data Exfiltration From Microsoft Copilot](https://thehackernews.com/2026/01/researchers-reveal-reprompt-attack.html)、[VentureBeat: Prompt injection disclosures: 4 labs compared](https://venturebeat.com/security/anthropic-browser-agent-hijacked-31-percent-before-safeguards-engaged)、[the-decoder: Claude Opus 4.5 resists prompt injections better than rivals but still falls to strong attacks alarmingly often](https://the-decoder.com/claude-opus-4-5-resists-prompt-injections-better-than-rivals-but-still-falls-to-strong-attacks-alarmingly-often/)、[OpenAI Help Center: Evolving Atlas into ChatGPT for browser-based agentic work](https://help.openai.com/en/articles/20001371-evolving-atlas-into-chatgpt-for-browser-based-agentic-work)、[IPA: 情報セキュリティ10大脅威2026](https://www.ipa.go.jp/security/10threats/10threats2026.html)

### 2026-07-06: 初版執筆
- **内容**: プロンプトインジェクションの定義とジェイルブレイクとの違い、直接的/間接的プロンプトインジェクションの区別、Simon Willisonの「悪の三要素(lethal trifecta)」によるリスク判断基準、EchoLeak(Microsoft 365 Copilot)の実例、ChatGPT・Claude・Copilot・Geminiの防御機能と設定確認ポイントを整理
- **出典**: [OWASP Gen AI Security Project: LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)、[Simon Willison: The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)、[Sentra: EchoLeak (CVE-2025-32711) prompt injection](https://sentra.io/blog/copilot-echoleak-prompt-injection)、[arXiv: EchoLeak: The First Real-World Zero-Click Prompt Injection Exploit](https://arxiv.org/html/2509.10540v1)、[TechCrunch: OpenAI says AI browsers may always be vulnerable to prompt injection attacks](https://techcrunch.com/2025/12/22/openai-says-ai-browsers-may-always-be-vulnerable-to-prompt-injection-attacks/)、[OpenAI: Continuously hardening ChatGPT Atlas against prompt injection attacks](https://openai.com/index/hardening-atlas-against-prompt-injection/)、[OpenAI: Introducing Lockdown Mode and Elevated Risk labels in ChatGPT](https://openai.com/index/introducing-lockdown-mode-and-elevated-risk-labels-in-chatgpt/)、[VentureBeat: Anthropic's browser agent got hijacked 31.5% of the time before safeguards engaged](https://venturebeat.com/security/anthropic-browser-agent-hijacked-31-percent-before-safeguards-engaged)、[Google Workspace Help: Indirect prompt injections & Google's layered defense strategy for Gemini](https://knowledge.workspace.google.com/admin/security/indirect-prompt-injections-and-googles-layered-defense-strategy-for-gemini)
