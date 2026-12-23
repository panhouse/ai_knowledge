---
title: 秘書・エグゼクティブアシスタント職における生成AI活用事例
part: 15
chapter: 第9章 総務・秘書・購買調達
tags: [秘書, エグゼクティブアシスタント, EA, 日程調整, 会議準備, Copilot, Gemini, Reclaim.ai, Motion, 議事録, 出張手配, AIエージェント]
created: 2026-07-15
updated: 2026-12-23
---

# 秘書・エグゼクティブアシスタント職における生成AI活用事例

## これは何か

秘書・エグゼクティブアシスタント(EA、経営層や役員個人に付いてスケジュール・連絡・出張・会議運営を支える職種)の仕事は、「特定の1人(または少人数)の時間と情報の交通整理を、高い信頼関係のもとで代行する」点が最大の特徴である。本ページは、この個人付きのEA・秘書業務における生成AI活用に絞って扱う。人事・総務・経理・法務といった「部門としてのバックオフィス業務」は[バックオフィス職における生成AI活用](./backoffice-ai-use-cases.md)で扱っており、内容は重複しない。EA・秘書に特有の場面――日程調整メールの文面づくり、AI日程調整アシスタントの活用、会議前ブリーフィング(出席者情報や過去の経緯をまとめた準備資料)の作成、受信トレイのトリアージ(優先順位付け)と要約、お礼状・儀礼文書のドラフト、出張手配・旅程整理、議事録とフォローアップメールの作成、を中心に整理する。

## 仕組み・背景

EA・秘書業務に関わる生成AIツールは、大きく2種類に分けて理解すると使い分けやすい。

1. **汎用チャットAI(ChatGPT・Claude・Gemini・Copilot Chat)**: カレンダーやメールに直接アクセスせず、渡した文章・情報をもとに下書き(メール文面、ブリーフィング資料、議事録の整形など)を生成する。情報を渡すのは人間であり、AIは「文章を作る・整える」役割に徹する。
2. **カレンダー連動型のAI日程調整アシスタント**: Microsoft 365 CopilotのOutlook統合機能、Googleの「日程調整のお手伝い(Help me schedule)」、Reclaim.aiやMotionのような専業スケジューリングAIがこれにあたる。実際のカレンダーの空き時間を読み取り、複数人の都合を突き合わせ、会議枠の提案・確保までをAIエージェント(自律的に複数の処理を連鎖させる仕組み)として行う点が汎用チャットAIとの違いである。

後者のカレンダー連動型ツールは「AIがどこまで自動で確定してよいか」の設計思想がツールによって異なる。Reclaim.aiやMotionは提案内容をプレビューし人が承認してから確定する運用が基本だが、Outlook統合のCopilotは「Schedule with Copilot」の操作で候補時間の提示から会議室予約・招待送信までを一気通貫で行える(2026年3月に一般提供開始)。さらに2026年4月以降は、Microsoft 365 Copilotの「エージェントモード」がMicrosoft 365 Frontierプログラムの先行ユーザー向けに展開され始めており、指示を出さなくても受信トレイの仕分け・返信下書きの作成・会議の再調整・会議室の再予約・集中時間の確保までAIが自律的に行う範囲が広がりつつある(全ユーザーへの一般提供は2026年内が目標)。EA・秘書としては、どの段階で自分の確認を挟むかをツールの設定で明示的にコントロールできるかを、導入前に必ず確認する必要がある。

なお、この領域は栄枯盛衰が激しい。専業スケジューリングAIのClockwiseは2026年3月19日に事業終了を発表し、わずか1週間後の3月27日にサービスを停止、ユーザーデータも削除された。背景にはSalesforceによるチーム引き抜き(アクハイア)があり、単体プロダクトとしては終了した([Hacker News](https://news.ycombinator.com/item?id=47402579)、[usecarly.com](https://www.usecarly.com/blog/clockwise-shut-down/))。競合のReclaim.aiは同時期に元Clockwiseユーザー向けに「移行後12か月間、Clockwiseで支払っていた金額のままReclaimプランを使える」価格据え置きキャンペーンを打ち出したが、この優遇措置は2026年6月30日で終了しており、2026年8月時点で新たに乗り換える場合はReclaimの通常料金が適用される([Reclaim.ai Help Center](https://help.reclaim.ai/en/articles/11123801-switching-from-clockwise-to-reclaim-ai))。スケジュール管理という機微な情報を預けるツールを選ぶ際は、機能や価格だけでなく「事業継続性」も判断材料に入れる必要がある。

## 使いどころ・使い分け

### EA・秘書業務のシーン別・AI活用マップ

| シーン | 向く/不向き | 使うAI機能の種類 |
|---|---|---|
| 日程調整メールの文面作成 | 向く(定型文だが相手への配慮が要る) | 汎用チャットAI |
| 複数人の空き時間調整・会議枠の自動提案 | 向く(候補出しまで) | カレンダー連動型AI(Copilotのスケジューリング、Gemini「日程調整のお手伝い」、Reclaim.ai、Motion) |
| 会議前ブリーフィング(出席者情報・過去のやり取りの要約) | 向く(材料が揃っていれば) | 汎用チャットAI、Copilotのエージェント機能、NotebookLM |
| 受信トレイのトリアージ・優先度サマリー | 向く(一次選別まで) | Outlook Copilotの受信トレイ優先度付け・エージェントモード、Gmail(Gemini)のAI受信トレイ |
| お礼状・季節の挨拶状・お悔やみ状などの儀礼文書 | 向く(たたき台まで、最終語調は人が調整) | 汎用チャットAI |
| 出張・旅程の整理 | 向く(確認メールの転記・整形) | 汎用チャットAI(カレンダー・Docs連携も可) |
| 議事録の整形・フォローアップメールの下書き | 向く | 汎用チャットAI、Teams/Google MeetのAI要約機能 |
| 役員本人になりすました最終送信・意思決定の代行 | 不向き(AIに主導させない) | ― |

判断の軸は他の職種と共通で、「候補・下書きを作る」段階はAIに任せやすく、「本人の名前で確定・送信する」「本人の意思や関係性を代弁する」段階は必ずEA・秘書自身が最終確認する。EAという仕事の価値の核は「その役員の好み・関係性・暗黙の判断基準を踏まえた最終調整」にあり、ここをAIに委ねると信頼関係そのものを損なう。この原則は、2026年に入って各社が「指示なしで動くエージェントモード」を相次いで投入していることでむしろ重要度が増している。

## 実務での使い方

### シーン1: 日程調整メールの文面作成

社外・社内それぞれで、相手の役職や関係性を伝えると敬語レベルが安定する。

### シーン2: AI日程調整アシスタントの比較(2026年8月時点)

| ツール | 提供元・位置づけ | 主な機能 | 料金の目安 |
|---|---|---|---|
| Microsoft 365 Copilot(Outlookのスケジューリング機能・エージェントモード) | Microsoft 365 Copilotライセンスの一機能 | 「Schedule with Copilot」(2026年3月に一般提供開始)で、出席者の空き状況確認・会議室予約・議題案作成・招待送信までを一括実行。2026年4月以降はMicrosoft 365 Frontierプログラムで「エージェントモード」の先行提供が始まり、明示的な指示なしでも受信トレイの一次仕分け・返信下書き・日程再調整・会議室の再予約・集中時間の確保を自律的に行う機能が拡大中(全ユーザーへの一般提供は2026年内が目標) | Microsoft 365 Copilotライセンス($30/ユーザー/月が目安、既存のMicrosoft 365契約への追加) |
| Google Gemini「日程調整のお手伝い(Help me schedule)」 | Gmail・Google Calendarに統合されたGemini機能 | 日程調整メールを開くと自動でボタンが表示され、自分のカレンダーの空き時間と相手のメール文面(希望時間帯・所要時間)を読み取って候補を提示。2026年2月末以降は複数人(グループ)の日程調整にも対応し、社内の空き状況を踏まえた候補を外部宛先に提示、いずれかが選ぶと自動で招待状を送信する | Google Workspace の対象プラン(個人の無料Gmailでは利用不可) |
| Reclaim.ai | 専業のAIカレンダー最適化ツール | チャット型のAI Assistant(自然文でスケジュール変更を指示できる)と、優先度に応じて予定を自動配置する「AIエージェント」機能が中心。集中作業時間(Focus Time)や会議前後のバッファを自動確保し、変更は人が承認してから適用 | Lite(無料)/ Starter 10ドル/月・Business 15ドル/月・Enterprise 22ドル/月(いずれも1ユーザー・年払い。月払いはStarter 12ドル・Business 18ドル、Enterpriseは年払いのみで最低100シートから) |
| Motion | 専業のAIカレンダー・タスク管理ツール | タスクの締切・優先度をもとに1日のスケジュールを自動で組み直す「自律スケジューリング」が中心機能。2026年からは受信トレイの整理・返信・会議準備まで任せる「AI Employees」機能を追加し、専業スケジューラーから業務代行寄りへ機能を拡張中 | Pro AI 19ドル/月(年払い、月払いは29ドル)、Business AI 29ドル/月(年払い、月払いは49ドル)、AI Employees(単体プラン)49ドル/月(年払いのみ、月1万クレジット) |
| (参考)Clockwise | 2026年3月にSalesforceに買収され、同年3月27日にサービス終了。Reclaim.aiの移行者向け価格据え置き優遇も2026年6月30日で終了済み | ― | ― |

使い分けの目安は「誰の予定を扱うか」。役員本人1人の予定を細かく最適化したいならReclaim.aiやMotionのような専業ツール、社内の複数部門を横断した会議調整が中心ならMicrosoft 365 CopilotやGoogle Workspaceの標準機能で十分なことが多い。Motionの「AI Employees」のように受信トレイ対応まで任せる機能も登場しているが、2026年8月時点ではまだ登場から日が浅い機能であり、いきなり役員本人の重要なやり取りに使うのではなく、まずは低リスクな定型連絡から試すのが無難である。いずれのツールも、カレンダーへの書き込み権限やメールへのアクセス権限を渡すことになるため、導入前に情報システム部門と権限範囲を確認する。

### シーン3: 会議前ブリーフィングの作成

出席者の経歴・過去のやり取り・議題を1枚にまとめる「ブリーフィング資料」は、EAの付加価値が最も出やすい仕事の一つ。汎用チャットAIに材料を渡して骨子を作らせ、事実確認は人が行う。

Microsoft 365 Copilotには、役員とそのサポートチームがリーダーシップ会議やメディア対応に備えるための「エグゼクティブブリーフィングエージェント」テンプレートが用意されており、社内のドキュメント・メールを情報源として、見出しと箇条書きで構成されたブリーフィング文書をWord形式で自動生成できる([Microsoft Learn](https://learn.microsoft.com/ja-jp/microsoft-365/copilot/extensibility/agent-template-executive-briefing))。社内資料が整理されたSharePoint環境がある場合は、毎回ゼロから材料を集めるより、こうしたエージェントテンプレートを一度構築しておく方が再利用性が高い。手元にPDFや議事録ファイルが散在している場合は、Google NotebookLM(アップロードした資料だけを情報源に要約・Q&Aを行うAIノートツール)に会議資料・過去の議事録をまとめて読み込ませ、出席者名や専門用語を伝えた上で概要を作らせる方法も実務的である([ailead Blog](https://www.ailead.app/blog/notebooklm-meeting-knowledge-guide))。

### シーン4: 受信トレイのトリアージ・優先度サマリー

役員本人に代わって受信トレイを一次選別する作業は、AIの「優先度付け」「要約」機能と相性が良い。Outlook(Microsoft 365 Copilot)には「受信トレイの優先度を設定(Prioritize my inbox)」機能があり、送信者・役職・件名の内容などからメールを高/通常/低の3段階で自動分類し、重要メールには理由付きの要約を表示する。優先度の判断基準(特定の取引先を常に高くする、等)は設定画面から学習させられる([Microsoft Support](https://support.microsoft.com/en-us/topic/prioritize-my-inbox-65e37040-2c90-4ee3-86d9-e95d5ba0e3cb))。さらに2026年4月以降、Microsoft 365 Frontierプログラムの先行ユーザー向けに「エージェントモード」の提供が始まっており、指示を出さなくても受信トレイの仕分け・返信下書きの作成・振り分けルールの作成・会議の日程調整・会議室の再予約・集中時間の確保までAIが自律的に行えるようになってきている(全ユーザーへの一般提供は2026年内が目標、[Microsoft Support](https://support.microsoft.com/en-us/office/use-microsoft-365-copilot-in-outlook-to-manage-your-inbox-frontier-8fdf0f5c-d7b4-445b-9e02-3db9566de762))。Gmail側もGeminiを使った「AI受信トレイ」機能を米国のGoogle AI Plus・Pro加入者向けに展開しており(Google AI Ultra加入者には先行提供済み)、頻繁にやり取りする相手を自動でVIP(重要人物)と判定してその日確認すべきことをまとめて表示するほか、メールを開いた時点で文脈に沿った返信下書きをあらかじめ用意する機能も追加されている([Forbes JAPAN](https://forbesjapan.com/articles/detail/98034))。いずれも、AIの「重要」判定はあくまで一次選別であり、最終的にどのメールを役員に見せるか・どの順で処理するかはEA・秘書自身の経験による判断を残す。特に指示なしで動く「エージェントモード」ほど、どこまでを自動実行させてよいかの権限設定を意図的に絞る判断が重要になる。

### シーン5: お礼状・儀礼文書のドラフト作成

年始の挨拶状、贈答への礼状、就任・栄転祝いなど、儀礼としての形式が重視される文面は、AIに型を作らせて人が語調を整える分担が現実的。

儀礼文書は「型は合っているが、心がこもっていない」とAIっぽさが強く出やすい領域でもある(文章生成AI全般の傾向は[生成AIによる文章作成・編集の実務活用](../part12-business-practice/ai-writing-and-editing.md)を参照)。下書きに、その役員らしい一言(相手との具体的なエピソードなど)を必ず人が加えてから発送する。

### シーン6: 出張・旅程の整理

航空券・ホテル・現地送迎などの確認メールがバラバラに届く状況を、1つの旅程表に整形させる。

複数の確認メールをコピー&ペーストする手間はあるが、断片的な情報を「見落とさず・数字を書き換えず」に1枚にまとめる作業はAIが安定して得意とする。生成された旅程表は、必ず予約番号・時刻を原文と突き合わせてから役員に渡す。

### シーン7: 議事録の整形とフォローアップメールの下書き

会議の音声・文字起こしから議事録を整形し、決定事項・ToDo・期限を抽出する一般的なコツは[生成AIによる文章作成・編集の実務活用](../part12-business-practice/ai-writing-and-editing.md)に譲るが、EA・秘書ならではの使い方は「議事録をそのまま社内配布せず、フォローアップメールに変換する」工程にある。

Microsoft TeamsのIntelligent Recap(会議の自動要約・チャプター分け機能)やGoogle Meetの会議メモ機能を使えば、文字起こし・要約の一次生成はさらに自動化できるが、社外関係者に送るフォローアップメールは必ず内容を確認してから送信する。

## 導入事例カタログ

秘書・エグゼクティブアシスタント(EA)の業務に生成AIを組み込んだ実名事例を、共通カード書式で集める(2026年12月時点)。全社員向けの「AIアシスタント」導入ではなく、秘書・EAの業務(日程調整・メール整理・ブリーフィング・議事録)に絞って確認できたものだけを載せた。秘書職の実名事例はまだ少なく、国内で秘書業務の効果数値を公表しているのは、確認できた範囲ではLINEヤフーの1件(試算値)のみである。

### 共同ピーアール(PR会社・上場企業) — 対象業務: 取締役会長の秘書業務(日程調整・メール整理・朝のブリーフィング)
- **導入形態**: 内製(AIエージェント「アイリス」。基盤のAIモデル名は非公表)
- **段階**: 部門展開(2026年2月23日に試験稼働、2026年4月1日付で秘書広報室に正式配属)
- **やったこと**: AIエージェントに社員番号を付けて秘書広報室に配属し、取締役会長の秘書業務を任せた。取引先・社内関係者との日程調整をメールで直接やりとりして実行する、受信メールを確認・整理して優先度を判断し会長に返信のリマインドを送る、業界ニュース・競合動向・市場データを集めて毎朝ブリーフィングとして届ける、の3つ。メール返信・アポイント確定など対外的な操作は、重要度に応じて人の事前承認か事後確認を挟み、すべての判断・送信・操作を自動記録して秘書広報室長が定期監査する
- **効果**: 数値公表なし(2026年3月・自社公表)
- **学べること**: AIに秘書業務を任せるなら、「対外的な操作は重要度で事前承認/事後確認に分ける」「全操作をログに残して人が定期監査する」という統制をセットで設計する
- **出典**: [PR TIMES(共同ピーアール)「国内上場企業初、AIエージェントに社員番号(50140)を付与し秘書業務を委任」(2026年3月23日)](https://prtimes.jp/main/html/rd/p/000000011.000023376.html) / 最終確認日: 2026-11-15

### バッキンガムシャー州議会(英国の地方自治体。海外事例) — 対象業務: 報告書・議事録の作成
- **導入形態**: 汎用チャットAI活用(Microsoft 365 Copilot)
- **段階**: 部門展開(2023年10月の一般提供前から利用し、各部署に300ライセンスを展開)
- **やったこと**: Copilotのライセンスを複数部署に配り、そのうちエグゼクティブアシスタント6名の利用状況を詳しく観察して、報告書や議事録の作成などにかかる時間を計測した
- **効果**: Copilotを使うアシスタントの作業完了時間が20%短縮、1日あたり60〜90分の削減(第三者公表。英国地方自治体協会(LGA)の事例集、公開日の表記なし)。EA6名を観察した初期段階の数値で、全庁で本番運用した結果ではない
- **学べること**: 職種を絞って少人数の作業時間を実測すると、全社一律の推計より説得力のある効果を示せる。秘書・EAは定型文書が多く、計測対象にしやすい
- **出典**: [Local Government Association「Buckinghamshire Council: Early adoption of Microsoft Copilot」(公開日表記なし)](https://www.local.gov.uk/case-studies/buckinghamshire-council-early-adoption-microsoft-copilot) / 最終確認日: 2026-11-15

### 南フロリダ大学(米国の大学・学生約5万人。海外事例) — 対象業務: 議事録の作成
- **導入形態**: 汎用チャットAI活用(Microsoft 365 CopilotのAgent Builderで作ったエージェント)
- **段階**: 部門展開(広報部門)
- **やったこと**: 学内のCopilot普及を担う学生アンバサダーが、広報部門向けにAgent Builderでエージェントを作り、エグゼクティブアシスタントが過去の会議内容を根拠にした議事録を作れるようにした
- **効果**: EAに限った数値公表なし(2026年・ベンダー公表)。事例ページにある「個々の作業で55〜60%の時間削減」は大学全体の職員からのフィードバックで、EA業務の成果ではない
- **学べること**: 過去の議事録を情報源にしたエージェントを一度作っておけば、定例会議の議事録づくりを「型」として再利用できる
- **出典**: [Microsoft Customer Stories「USF student ambassadors boost Microsoft 365 Copilot adoption and time to value」(2026年)](https://www.microsoft.com/en/customers/story/26478-the-university-of-south-florida-microsoft-365-copilot) / 最終確認日: 2026-11-15

### LINEヤフー(国内IT大手) — 対象業務: 会議室予約・担当秘書の検索・予定の仮押さえ
- **導入形態**: 内製(役員秘書2名が、生成AIに指示してWebアプリ「Assistant Hub」を自作。当初はGemini、のちにChatGPTも併用し、機能追加後はCodex中心)
- **段階**: 部門展開(秘書室の約6割が利用)
- **やったこと**: オフィス移転で会議室の空き状況を見るシステムが使えなくなったことをきっかけに、空き会議室のリアルタイム検索と予約、役員と担当秘書の相互検索、複数の候補日時をまとめて役員カレンダーに「調整中」と登録する機能を作った。Google カレンダーのAPIやSlackと連携し、会議室のカレンダー情報は社内の担当部署に相談して共有を受けた
- **効果**: 対象3機能の作業時間を合計67.8%削減と試算(2026年7月2日〜8月18日の利用実績をもとに、手作業との差を計算した試算値で、実測ではない。2026年12月・自社公表)
- **学べること**: AIに予定調整を任せるのではなく、「AIに道具を作らせる」使い方もある。業務を一番知る秘書自身が作ると、仮押さえのような細かい手間に的を絞れる。社内システムにつなぐときは、管理部署への相談を先に済ませる
- **出典**: [LINEヤフーストーリー「Assistant Hub」(2026年12月8日)](https://www.lycorp.co.jp/ja/story/20261208/secretary.html) / 最終確認日: 2026-12-23

### Commercial Bank of Dubai(UAEの銀行・従業員1,000〜9,999名。海外事例) — 対象業務: 取締役会事務局の議題整理・議事録作成
- **導入形態**: 汎用チャットAI活用(Microsoft 365 Copilot)
- **段階**: 不明(行内にCopilotを展開しているが、取締役会事務局での範囲は記載なし)
- **やったこと**: 取締役会の事務を担うボードセクレタリーが、会議の議題づくり、資料の整理、議事録の下書きにCopilotを使っている
- **効果**: ボードセクレタリーの作業が月約15時間削減(2025年6月・ベンダー公表。測定方法の記載なし)。同じページの「39,000時間削減」は銀行全体の数値で、秘書業務の成果ではない
- **学べること**: 取締役会のように議題→資料→議事録の流れが毎回同じ会議は、効果が出やすい。議事録は確定前に必ず人が発言内容と突き合わせる
- **出典**: [Microsoft Customer Stories「Commercial Bank of Dubai」(2025年6月4日)](https://www.microsoft.com/en/customers/story/24341-commercial-bank-of-dubai-microsoft-365-copilot) / 最終確認日: 2026-12-23

### Würth IT(ドイツのネジ・工具大手ヴュルトグループのIT会社。グループ約87,000名。海外事例) — 対象業務: 2言語でのメール作成
- **導入形態**: 汎用チャットAI活用(Copilot for Microsoft 365)
- **段階**: PoC(早期アクセスプログラムでの検証。掲載時点では用途の拡大を検討中)
- **やったこと**: エグゼクティブアシスタントが、伝えたい要点を箇条書きにしてOutlookのCopilotに渡し、メール文面に仕上げている。言い回しやトーンの提案、構成の確認、短縮にも使う。ドイツ語と英語の両方でグループ内とやり取りするため、箇条書きからもう一方の言語のメールを作らせることもある
- **効果**: 数値公表なし(2024年4月・ベンダー公表)
- **学べること**: 「要点は人が箇条書き、文章化はAI」と分けると、内容の責任を人が持ったまま、外国語メールの負担を減らせる
- **出典**: [Microsoft Customer Stories「Würth IT GmbH」(2024年4月18日)](https://www.microsoft.com/en/customers/story/1756857946254477192-wuerth-it-gmbh-microsoft-365-discrete-manufacturing-en-germany) / 最終確認日: 2026-12-23

### 事例から見える傾向

- **使い方は3つに分かれる**: ①文書の下書き(バッキンガムシャー、南フロリダ大学、Commercial Bank of Dubai、Würth IT)、②AIエージェントへの委任(共同ピーアール)、③秘書自身による道具づくり(LINEヤフー)。始めやすいのは①で、②は承認と記録の仕組みが前提になる
- **効果の数値は、対象が少人数か試算のものが中心**: EA6名の観察、1つの職務の自己申告、3機能の試算であり、部門全体の実測値ではない。自部門で説明に使うときは条件も併記する

## 注意点・よくある誤解

- **AIに本人になりすまして最終送信・確定をさせない**: 日程調整AIやメール下書き機能の中には、招待状の送信や返信の自動送付まで一気通貫で行えるものがある。2026年以降はMicrosoft 365 Copilotの「エージェントモード」のように、指示なしで受信トレイの仕分けや会議の再調整まで自律的に行う機能も広がっており、自動化の範囲が知らないうちに拡大しやすい。EA・秘書の仕事の本質は「本人の代わりに、本人の意図と関係性を踏まえて最終調整すること」であり、AIの提案をそのまま自動送信する設定は、言葉選びの機微や相手との力関係を踏まえられないまま確定してしまうリスクがある。スケジューリングAIやエージェントモードは「候補提示・下書きまでを自動化し、送信・確定前に必ず人が確認する」設定を基本にし、機能ごとに自律実行の範囲を確認する。
- **役員の予定・機密情報を無料プラン・個人アカウントのAIに読み込ませない**: 役員のスケジュールには、M&Aや人事など外部に知られてはならない情報が含まれることが多い。カレンダー連動型AIツールを導入する際は、学習利用が既定でオフになっている法人契約(Microsoft 365 Copilot、Google Workspaceの対象プランなど)を使い、個人の無料アカウントや無料プランのチャットAIに機密性の高い日程・関係者情報を貼り付けない(詳細は[生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md))。
- **儀礼・関係性が絡む文面は「たたき台」までと割り切る**: お礼状、お悔やみ状、経営層同士の紹介メールなど、相手との関係史や暗黙の力関係が絡む文面は、AIには読み取れない機微が多い。AIには型と一次ドラフトまでを任せ、最終的な言葉選びは必ずEA・秘書が行う。
- **専業スケジューリングAIは事業継続性のリスクがある**: Clockwiseが2026年3月にサービス終了に至ったように、専業のAIカレンダーツールは買収・撤退のリスクが相対的に高い。Reclaim.aiが用意していたClockwise移行者向けの価格据え置き優遇(利用料金を12か月間据え置き)も2026年6月30日で終了しており、優遇がなくなった後の通常料金(2026年8月時点でStarter 10ドル/月〜)で継続利用できるかも比較材料に入れる。乗り換えの手間やデータのエクスポート可否も踏まえ、可能であれば普段使いのメール・カレンダー基盤(Microsoft 365、Google Workspace)に統合された機能を優先し、専業ツールは「試してみてダメなら戻せる」範囲で使う判断も有効。
- **AIの「優先度」判定を鵜呑みにしない**: 受信トレイの自動優先度付けは送信者や過去のやり取り頻度をもとにした統計的な判定であり、初めて連絡してきた重要な相手(新しい取引先の役員など)を見落とすことがある。AIが「低優先度」と分類したメールも、定期的に人の目で全件確認する運用を残す。

## 最初の一歩

直近で送った(またはこれから送る)日程調整メールを1件選び、下書きを作らせ、実際に送る前に語調と内容を自分で確認・調整してみる。

## 関連トピック

- [バックオフィス職における生成AI活用](./backoffice-ai-use-cases.md)
- [生成AIによる文章作成・編集の実務活用](../part12-business-practice/ai-writing-and-editing.md)
- [Human in the Loop(人間参加型)の業務設計](../part12-business-practice/human-in-the-loop-basics.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-23: 導入事例カタログに3件を追加し、「事例から見える傾向」を新設
- **内容**: LINEヤフー(秘書2名が生成AIで業務アプリを自作)・Commercial Bank of Dubai(取締役会事務局)・Würth IT(2言語メール)の3件を追加し、6件の使い方を3類型に整理
- **出典**: [LINEヤフーストーリー(2026年12月8日)](https://www.lycorp.co.jp/ja/story/20261208/secretary.html)、[Microsoft: Commercial Bank of Dubai](https://www.microsoft.com/en/customers/story/24341-commercial-bank-of-dubai-microsoft-365-copilot)、[Microsoft: Würth IT GmbH](https://www.microsoft.com/en/customers/story/1756857946254477192-wuerth-it-gmbh-microsoft-365-discrete-manufacturing-en-germany)

### 2026-11-15: 導入事例カタログを新設(共同ピーアール・バッキンガムシャー州議会・南フロリダ大学)
- **内容**: 共通カード書式の「導入事例カタログ」節を新設し、AIエージェントに社員番号を付けて会長の日程調整・メール整理・ブリーフィングを任せた共同ピーアール(数値公表なし、承認フローと監査の統制を記載)、EA6名の観察でCopilotによる作業時間20%短縮を示したバッキンガムシャー州議会(初期段階の少人数計測)、Agent Builderで議事録作成エージェントを作った南フロリダ大学(EAに限った数値なし)の3件を追加
- **出典**: [PR TIMES(共同ピーアール)](https://prtimes.jp/main/html/rd/p/000000011.000023376.html) / [Local Government Association](https://www.local.gov.uk/case-studies/buckinghamshire-council-early-adoption-microsoft-copilot) / [Microsoft Customer Stories](https://www.microsoft.com/en/customers/story/26478-the-university-of-south-florida-microsoft-365-copilot)

### 2026-08-11: AI日程調整アシスタント比較とMicrosoft 365 Copilotのエージェントモードを最新化
- **内容**: Reclaim.ai(Free→Lite無料/Starter 10ドル・Business 15ドル・Enterprise 22ドル/月、いずれも年払い)とMotion(Pro AI・Business AIの年払い/月払いを併記し、新設の「AI Employees」49ドル/月ティアを追加)の料金を更新。Microsoft 365 Copilotの「Schedule with Copilot」が2026年3月に一般提供開始したこと、および2026年4月以降Microsoft 365 Frontierプログラムで先行提供が始まった「エージェントモード」(指示なしの受信トレイ仕分け・返信下書き・日程再調整・会議室再予約、全ユーザー展開は2026年内が目標)を仕組み・背景/シーン2/シーン4/注意点に反映。GmailのAI受信トレイが米国のGoogle AI Plus・Pro加入者へ展開され、文脈に沿った返信下書き機能が追加されたことを追記。Reclaim.aiのClockwise移行者向け価格据え置き優遇が2026年6月30日で終了した点を仕組み・背景と注意点に追記
- **出典**: [Reclaim.ai Pricing](https://reclaim.ai/pricing)、[alfred_: Reclaim.ai Pricing in 2026](https://get-alfred.ai/blog/reclaim-pricing)、[Reclaim.ai Help Center: Switching from Clockwise to Reclaim.ai](https://help.reclaim.ai/en/articles/11123801-switching-from-clockwise-to-reclaim-ai)、[alfred_: Motion Pricing 2026](https://get-alfred.ai/blog/motion-pricing)、[Saner.AI: Honest Motion Reviews (2026)](https://www.saner.ai/blogs/motion-reviews)、[Windows Forum: Agentic Copilot in Outlook (Spring 2026)](https://windowsforum.com/threads/agentic-copilot-in-outlook-spring-2026-triage-drafts-and-calendar-automation.421226/)、[Microsoft Support: Use Microsoft 365 Copilot in Outlook to manage your inbox (Frontier)](https://support.microsoft.com/en-us/office/use-microsoft-365-copilot-in-outlook-to-manage-your-inbox-frontier-8fdf0f5c-d7b4-445b-9e02-3db9566de762)、[M365 Admin: Scheduling with Copilot in classic Outlook for Windows](https://m365admin.handsontek.net/microsoft-365-copilot-scheduling-copilot-classic-outlook-windows/)、[Velosio: Microsoft 365 Copilot Pricing Calculator (2026)](https://www.velosio.com/blog/m365-copilot-pricing-calculator/)、[Google Workspace Updates: Use Help me schedule in Gmail with multiple guests](https://workspaceupdates.googleblog.com/2026/03/use-help-me-schedule-in-gmail-to-easily-set-up-a-meeting-time-with-multiple-guests.html)、[Forbes JAPAN: グーグル、Gmailの受信トレイを変える](https://forbesjapan.com/articles/detail/98034)

### 2026-07-15: 初版執筆
- **内容**: 秘書・エグゼクティブアシスタント(EA)職に特有の生成AI活用シーン(日程調整メール、AI日程調整アシスタントの比較、会議前ブリーフィング、受信トレイのトリアージ、お礼状などの儀礼文書、出張旅程の整理、議事録・フォローアップメール)を整理。Microsoft 365 Copilotのスケジューリング機能・受信トレイ優先度設定・エグゼクティブブリーフィングエージェント、Google Geminiの「日程調整のお手伝い」・AI受信トレイ、Reclaim.ai・Motionの料金比較、Clockwiseの2026年3月のサービス終了(Salesforceによる買収)を反映
- **出典**: [Microsoft Support: Schedule a meeting using Copilot](https://support.microsoft.com/en-us/office/schedule-a-meeting-using-copilot-72712d86-ae55-4f2a-95de-19bce2e1ec5b)、[Microsoft Support: Prioritize my inbox](https://support.microsoft.com/en-us/topic/prioritize-my-inbox-65e37040-2c90-4ee3-86d9-e95d5ba0e3cb)、[Microsoft Learn: エグゼクティブ ブリーフィング エージェント テンプレート](https://learn.microsoft.com/ja-jp/microsoft-365/copilot/extensibility/agent-template-executive-briefing)、[Google Blog: Gemini can now help you schedule time with others in Gmail](https://blog.google/products/workspace/help-me-schedule-gmail-gemini/)、[Google Blog: Gmail is entering the Gemini era](https://blog.google/products-and-platforms/products/gmail/gmail-is-entering-the-gemini-era/)、[AndroidHeadlines: Google Gemini AI Now Handles Group Scheduling in Gmail](https://www.androidheadlines.com/2026/03/google-gmail-help-me-schedule-group-meetings-update.html)、[Reclaim.ai Pricing](https://reclaim.ai/pricing)、[alfred_: Motion Pricing 2026](https://get-alfred.ai/blog/motion-pricing)、[Reclaim.ai: Thank you, Clockwise](https://reclaim.ai/blog/clockwise-shutdown-news)、[Hacker News: Clockwise acquired by Salesforce, shutting down March 27, 2026](https://news.ycombinator.com/item?id=47402579)、[usecarly.com: Clockwise Shut Down in March 2026](https://www.usecarly.com/blog/clockwise-shut-down/)、[ailead Blog: NotebookLMで会議記録をナレッジ化する方法](https://www.ailead.app/blog/notebooklm-meeting-knowledge-guide)
