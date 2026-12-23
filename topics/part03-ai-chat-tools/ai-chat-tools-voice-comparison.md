---
title: 主要AIチャットツールの音声対話機能比較(ChatGPT Voice・Gemini Live等)
part: 3
chapter: 第4章 生成・分析の主要機能
tags: [音声対話, ChatGPT Voice, GPT-Live, Gemini Live, Claude音声モード, Copilot Voice, 音声入力, リアルタイム翻訳, ロールプレイ, ツール横断比較]
created: 2026-07-07
updated: 2026-12-23
---

# 主要AIチャットツールの音声対話機能比較(ChatGPT Voice・Gemini Live等)

## これは何か

ChatGPT・Gemini・Claude・Microsoft Copilotには、どれも「声で話しかけると声で返事が来る」リアルタイムの音声対話機能がある(ChatGPTは「ChatGPT Voice」、Geminiは「Gemini Live」、Claudeは「音声モード」、Copilotは「Copilot Voice」)。手がふさがっている場面(運転中・移動中・家事中)、語学の発音練習、商談や面接のロールプレイなど、テキストのチャットでは対応しにくい用途に向いている。ただ、機能名・使えるプラン・カメラや画面を見せられるかどうか・音声データの保存期間はツールごとに違い、「どれをどう使えばいいか」が分かりにくい。このページでは主要4ツールの音声対話機能を横に並べて比べる。

なお、話した内容を文字にして送るだけの「音声入力(Dictation)」は、音声対話とは別の機能として各社が分けて提供している。この違いも含めて整理する。

## 仕組み・背景

初期の音声チャットは「①音声認識(STT、Speech-to-Text。声を文字に変換)→②文字をLLMに送って回答を作る→③音声合成(TTS、Text-to-Speech。文字を声に変換)」という3段階の処理だった。段階ごとに少しずつ待ち時間が生まれるので、相手の話をさえぎる・相づちを打つといった自然な会話は難しかった。

2024年にOpenAIの「Advanced Voice Mode」が、音声を直接理解して直接生成できるマルチモーダル(文字・音声・画像など複数の種類の情報を扱える)モデルで、文字への変換を挟まずに会話する方式を広めた。2026年はさらに一歩進み、**「聞きながら同時に話せる」全二重(フルデュプレックス)方式**と、**「難しい質問は裏で賢いモデルに任せる」分業方式**が各社の主流になっている。

- **OpenAI**: 2026年7月8日に全二重の音声モデル「GPT-Live」を発表した。話している最中に割り込める、考えるために黙っても会話を打ち切られない、「うんうん」と相づちを打つ、といった振る舞いができる。検索や複雑な作業が必要な依頼は、会話を続けたまま裏で上位モデルに引き渡す。その後「GPT-Live-1.1」を経て、2026年12月18日に「GPT-Live-1.2」へ更新された。GPT-Live-1.2は「聞く・話す・見る」を同時にこなし、カメラ映像や画面共有もこのモデルで動く。旧来の「Advanced Voice」「Standard Voice」は**2026年12月11日に選べなくなり**、ChatGPT Voiceは「Live」に一本化された
- **Google**: 2026年12月2日に「Gemini 4 Live」と、翻訳に特化した「Gemini 4 Live Translate」を発表した。Gemini 4 Liveは、話し始めてから最初の声が返るまでの時間を前世代(Gemini 3.8 Live)の3分の1以下、約0.39秒に縮めたとしている(Google公表値)。Live Translateは70以上の言語に対応し、訳し始めるまでの待ち時間をおよそ半分(3秒超→2秒未満)にした
- **Anthropic**: Claudeの音声モードは、テキストチャットと同じモデルを使える仕組みになった。音声モードに入ると直前にテキストで使っていたモデルを引き継ぎ、音声モード内のモデル選択メニューから切り替えることもできる(最上位のFableは音声モードでは使えない)
- **Microsoft**: 個人向けと法人向けのCopilotアプリが統合されつつある。音声機能は「Dictation(音声入力)」「Read aloud(読み上げ)」「Copilot Voice(リアルタイム会話)」の3つに分かれ、会話中に画面やカメラ映像を見せる「Vision」はCopilot Voiceの会話中だけ使える

各社の差別化ポイントは「自然に話せるか」から、**「音声のままメール・カレンダーなどの業務ツールを操作できるか」「通訳として使えるか」**に移っている。開発者が自社アプリに音声AIを組み込む方法(リアルタイム音声API)は[リアルタイム音声API(ボイスエージェント構築)の基本](../part09-api-development/realtime-voice-api-basics.md)で扱う。

## 使いどころ・使い分け

### 機能・提供状況の比較表(2026年12月時点)

| 項目 | ChatGPT | Gemini | Claude | Microsoft Copilot |
|---|---|---|---|---|
| 機能名 | ChatGPT Voice(「Live」が標準。Advanced/Standard Voiceは2026年12月11日に選択不可に) | Gemini Live(モデルは2026年12月から「Gemini 4 Live」) | 音声モード(Voice mode、ベータ) | Copilot Voice(ほかにDictation・Read aloud) |
| 無料プラン | あり(軽量版「GPT-Live-1.2 Quip」を制限付きで。上限は変わることがある) | あり(公式ヘルプに有料プランの条件の記載なし) | あり(全プランで利用可。連携できるツールは1つまで) | 個人・職場/学校アカウントの両方で提供。利用できるかは契約と地域によって異なる |
| 有料プランでの違い | Go: GPT-Live-1.2 Quipを3時間/Plus・Pro: フル版のGPT-Live-1.2を拡大枠で。Plusは5時間ごと+週ごとの共通上限、Proは週ごとの共通上限(ChatGPT・Codexと共用)に音声も計上 | Geminiアプリ全体の上限が拡大(Plus 2倍・Pro 4倍・Ultraはさらに上。5時間ごとにリセット、週の上限あり)。音声だけの分数上限は公表されていない | 音声の利用は通常のチャットの利用上限に計上。使えるモデルはプランに準じる。連携ツールは複数接続可 | Vision(画面・カメラ共有)はMicrosoft 365 Personal/Family/Premium、または職場アカウントのCopilotライセンスが必要 |
| 音声の分数上限 | 分数ではなく利用量で管理(設定→Usageで残量とリセット時刻を確認) | 計算量ベース | 通常のチャット上限と共用 | セッションの上限に達すると自動で切断されることがある |
| カメラ・画面共有 | あり(Plus・Proと、許可されたBusiness・EnterpriseのiOS/Androidアプリのみ。GPT-Live-1.2で動く。Free・Goは音声のみ) | あり(カメラ・画面共有ともに対応。2025年5月から無料で全Android/iOSに展開) | なし(公式ヘルプに記載なし) | あり(デスクトップは画面共有、モバイルはカメラ。上記の対象プランのみ) |
| 業務ツール連携 | メール・カレンダー・Slackなどのプラグインを音声から使える(2026年9月〜) | 職場/学校アカウントはGoogle カレンダー・Keep・ToDoリストのみ。Gemは音声で使えない | Gmail・Google カレンダー・Google ドキュメント・Slackなど(無料は1つまで) | 職場アカウントは社内データに基づく回答(Microsoft 365 Copilotライセンス) |
| 日本語 | 対応。言語は自動判定で、設定→音声→言語で固定もできる。日本語専用のLive音声あり | 対応(字幕はGeminiの表示言語に従う) | 英語以外はベータ(公式ヘルプに言語の一覧なし)。音声の言語は表示言語とは別に設定 | 対応言語は順次拡大中(公式の対応言語ページで確認) |
| 使える場所 | iOS/Androidアプリ、Web(chatgpt.com)、デスクトップ、CarPlay | **モバイルアプリのみ**(Web版Geminiでは使えない) | iOS/Android、デスクトップ、Web、Apple Watch | Copilotアプリ(Web/Windows/モバイル)、Apple CarPlay |
| 音声データの保存 | 音声・映像クリップは会話記録と一緒に30日保存。オプトインしない限り学習に使わない | 「履歴」がオンなら音声・文字起こし・映像を保存(既定は18か月で自動削除)。「音声とGemini Liveの録音」設定がオフなら学習に使わない(既定はオフ) | 既定では録音を残さない(文字起こしだけ会話履歴に保存) | 職場/学校: 音声はフィードバック用に一時保存し48時間で削除。個人: 文字起こしは通常の会話履歴と同じ扱い |

### 使い分けの判断基準

- **語学学習・ロールプレイを自然なテンポでしたい** → ChatGPTのLive。割り込み・相づち・沈黙への対応が強化されており、日本語用の音声もある。無料でも軽量版を試せる
- **周りの映像や画面を見せながら相談したい**(看板を訳してほしい、設定画面を見ながら手順を聞きたい) → Gemini Live。カメラ・画面共有が無料のスマホアプリで使える。ChatGPTも有料プランならモバイルアプリで可能
- **その場で通訳してほしい** → Google 翻訳アプリのLive Translate(Gemini 4 Live Translate、70以上の言語、手持ちのヘッドホンで使える)。Google Meetでの音声翻訳は対象のGoogle AIサブスクリプションまたはWorkspaceの契約が必要
- **音声のままメール・予定を確認したり、込み入った相談をしたい** → ChatGPT Voice(メール・カレンダー・Slackのプラグイン)か、Claudeの音声モード(Gmail・カレンダー・ドキュメント・Slackの連携。テキストチャットと同じモデルで考えさせられる)
- **社内のOffice文書・メール・会議を踏まえて音声で相談したい、または画面を見せたい** → Microsoft CopilotのCopilot VoiceとVision(Vision・社内データの利用には対象ライセンスが必要)
- **対面の打ち合わせを録音して要約まで残したい** → Microsoft 365 Copilotモバイルアプリの「Record」(後述)。専用の議事録ツールとの比較は[議事録・文字起こしAIの基本](../part08-specialized-ai-tools/meeting-minutes-ai-basics.md)を参照
- **運転中に手を使わず使いたい** → ChatGPTとMicrosoft CopilotはどちらもApple CarPlayに対応
- **会話ではなく、話した文章をそのまま送りたいだけ** → 各ツールの「音声入力(Dictation)」を使う(下表)。音声対話モードより誤変換を直してから送れる

### 「音声対話」と「音声入力」の違い

| ツール | 音声対話(声で会話) | 音声入力(話した内容を文字にして送る) |
|---|---|---|
| ChatGPT | ChatGPT Voice | ChatGPT Dictation(録音→文字起こしを確認・修正→テキストで送信) |
| Gemini | Gemini Live | (このページの調査範囲では未確認) |
| Claude | 音声モード | Dictation(Claude Cowork・Claude Codeでは音声モードは使えず、音声入力のみ) |
| Microsoft Copilot | Copilot Voice | Dictation(入力欄の「ディクテーションを開始」。職場/学校アカウントでは音声も文字も音声入力サービス側に保存しない) |

## 実務での使い方

### 起動手順(画面の場所、2026年12月時点)

- **ChatGPT**: iOS/Androidアプリではメッセージ入力欄にある**音声(波形)アイコン**をタップ。Web版ではchatgpt.comの入力欄で**「Start Voice」**を選ぶ(マイクの「Dictate」は音声入力なので別物)。カメラや画面を見せたいときは、モバイルアプリの音声会話中に、カメラは**ビデオのアイコン**、画面共有は**「+」→「Share screen」**を選ぶ(有料プランのみ)。声の種類は**設定→音声(Voice)→音声**で選び、日本語がうまく聞き取られないときは**設定→音声→言語**で日本語に固定する。残りの利用量とリセット時刻は**設定→Usage**で確認できる。会話が終わると文字起こしがチャットに残るが、一字一句そのままではない
- **Gemini**: スマホでGeminiアプリを開き、画面下部の**「Live」**をタップするか左にスワイプ(Androidは「OK Google、Liveで話そう」でも起動)。2026年12月から順次展開されている新しい画面では、Liveの画面が入力欄と同じ細長い形になり、**「+」メニュー・カメラ・マイクのミュート・閉じる**のボタンが並ぶ。中央の**「Ask Gemini」**をタップすると、Liveを続けたまま文字でも質問できる。画面共有は先にGemini Liveの通知をオンにしてから、Live画面の**「画面共有をオンにする」**をタップする。**PCのWeb版(gemini.google.com)ではGemini Liveは使えない**ので注意
- **Claude**: Web版・デスクトップ版はチャット画面右下の**音波マーク**、モバイルアプリは入力欄のマイクアイコンの隣にある**音波マーク**をタップ。標準はハンズフリー(話の切れ目で自動的に応答)で、周りがうるさい場所ではボタンを押している間だけ聞き取る**プッシュ・トゥ・トーク**に切り替える。音声モードのモデル選択メニューからモデルを切り替えられる。音声の言語は**設定→Capabilities(または設定→一般)**で、アプリの表示言語とは別に設定する。メール・予定を参照させたい場合は、先に連携(コネクタ)を有効にしておく
- **Microsoft Copilot**: Web(copilot.cloud.microsoft)・アプリでは入力欄の**音声(Voice)アイコン**をタップ。Windowsでは**Copilotキー**または**Win+C**からも音声チャットを始められる。画面を見せたいときは音声チャット中にデスクトップなら**画面共有の矢印**、モバイルなら**カメラアイコン**を選ぶ(終了は「共有を停止」。音声チャット自体は続く)。Windowsの「Hey Copilot」は既定でオフで、Copilotアプリの**左メニュー下の「…設定」→全般→「"Hey Copilot"を聞き取る」**でオンにする(呼びかけは英語のみ認識、会話自体は他の言語でも可)。車ではCarPlay画面の**「New voice chat」**、または「Hey Siri, ask Copilot」で起動する(iOS 26.4以降)

### 対面の会話を録音する(Microsoft 365 Copilot「Record」)

Microsoft 365 Copilotライセンスを持つユーザーは、Copilotモバイルアプリ(iOS/Android)のチャット入力欄の**「+」メニュー→「Record」**で、対面の打ち合わせや音声メモを最長120分録音できる。録音が終わると文字起こしと要約がCopilot Chatに表示され、音声は本人のOneDrive for Businessに保存される(2026年8月下旬から世界で順次提供)。ライセンス保有者には既定で有効になっている。Microsoftは録音・文字起こし・要約を基盤モデルの学習に使わないと説明している。一方で、**録音を始めても相手には通知されない**ため、同意を取るのは利用者側の責任になる。使わせたくない組織は、Intuneのアプリ構成ポリシーで無効にできる。

### コピペで使える活用シナリオ例

**商談ロールプレイ練習用の指示文**(ChatGPT/Gemini/Claudeの音声モードで読み上げるか、先にテキストで送ってから音声会話に切り替える)

```
あなたは大手製造業の購買担当者役です。私はベンダーの営業担当として、
新しい在庫管理システムを提案します。
- まず価格について厳しく交渉してください(1回でよい)
- 導入後のサポート体制について鋭い質問を1つしてください
- 最後は「一度社内で検討します」で会話を終えてください
音声で自然に会話してください。私が話し終えたら、
少し間を置いてから落ち着いた口調で返答してください。
```

**語学学習(発音・言い回しの練習)用の指示文**

```
あなたはカフェの店員役です。私は英語を学習中の客として注文します。
会話の途中では発音や文法の指摘をせず、自然な接客のロールプレイを
続けてください。会話が一区切りしたら、気になった発音・文法の誤りを
最大3つだけ、簡潔に日本語でフィードバックしてください。
```

**海外出張・商談前の即席通訳として使う場合**(ChatGPT Voice・Gemini Live・Claudeの音声モード向け。本格的な同時通訳にはGoogle 翻訳アプリのLive Translateが向く)

```
これから英語話者との商談に同席してもらいます。私が日本語で話したら英語に、
相手が英語で話したら日本語に、それぞれ話し終わるたびに素早く訳してください。
訳文だけを読み上げ、あなた自身の意見や補足は挟まないでください。
専門用語(SaaS、KPI、オンボーディングなど)はカタカナ語のニュアンスを保ってください。
```

**音声で予定・メールを確認する指示文**(ChatGPT Voiceのプラグイン、Claudeの連携を有効にしてから)

```
今日の予定を時間順に読み上げて。そのあと、昨日から届いている未読メールのうち、
返信が必要そうなものを3件まで、差出人と用件だけ短く教えて。
返信の下書きは作らなくていい。
```

### 料金・利用時間の考え方

どのツールも「無料プランで試せるが、上限は利用量(計算量)で管理され、分数では示されない」という作りが共通している(2026年12月時点)。ChatGPTは有料プランだと音声がチャットやCodexと同じ上限に計上され、Geminiはアプリ全体の上限、Claudeは通常のチャット上限に含まれる。**長く話すほど、ほかのチャット作業に使える枠が減る**と考えておく。プラン全体の料金・機能は各ツールの個別ページを参照([ChatGPTのモデル一覧と使い分け](chatgpt-model-lineup.md)、[Google Geminiの基本](google-gemini-basics.md)、[Claude(Anthropic)の基本](claude-basics.md)、[Microsoft Copilotの基本](microsoft-copilot-basics.md))。法人向けでは、ChatGPTのEnterpriseで音声1分あたり1.25クレジット、Business(別請求の場合)の追加利用も1分あたり1.25クレジットという従量制の設定がある(2026年12月時点)。

## 注意点・よくある誤解

- **ChatGPTの「Advanced Voice Mode」はもう選べない**: 2026年12月11日に旧来の2方式は選べなくなり、Live(GPT-Live)に自動で切り替わった。古い解説記事にある「青いオーブ=Advanced/黒いオーブ=Standard」という見分け方はもう使えない。カスタムGPTでもAdvanced Voiceは使えなくなっている
- **ChatGPTの映像の読み取りを過信しない**: 2026年12月18日からカメラ・画面共有もGPT-Live-1.2で動くようになり、「映像を使うとAdvanced Voiceに切り替わる」という以前の説明は当てはまらない。ただしOpenAI自身が、速い動きの見逃し、小さな文字の読み違い、飛ばした手順を「完了した」と判断する誤りがありうると説明している。手順の案内では自分の目でも確認する
- **Gemini LiveはPCのブラウザでは使えない**: Web版Geminiのマイクで話しても、Liveの会話にはならない。Liveはスマホ・タブレットのアプリで使う。また、Gem(カスタムAI)はLiveでは呼び出せない
- **「音声対話」と「音声入力」を混同しない**: 話した内容を確認・修正してから送りたいなら音声入力(Dictation)のほうが確実。音声対話の文字起こしは一字一句そのままではない(ChatGPT公式ヘルプも明記)
- **Claude Codeの音声入力とClaudeアプリの音声モードは別機能**: Claude Code・Claude Coworkで使えるのは音声で指示を打ち込む音声入力だけで、双方向の音声モードは使えない
- **Microsoft Copilot Studioの「音声エージェント」と個人が使うCopilot Voiceも別物**: 前者は企業が顧客対応用の音声ボットを作る管理者・開発者向け機能、後者は個人が使うアシスタント機能
- **音声データの保存期間はツールによって大きく違う**(2026年12月時点): ChatGPTは音声・映像クリップを30日保存(チャットを削除すれば30日以内に消える。アーカイブでは消えない)、Geminiは「履歴」がオンなら音声や映像も履歴に残り、既定で18か月保存(人のレビューを経た会話は削除しても最長3年残る)、Claudeは既定で録音を残さず文字起こしだけを保存、Copilotは職場/学校アカウントなら48時間で削除。機密性の高い話をする前に、各ツールのデータ設定を確認する([ChatGPTの初期設定とデータ利用のオプトアウト](chatgpt-initial-setup-and-opt-out.md)も参照)
- **Geminiは「音声」と「文字起こし」で学習利用の設定が分かれている**: 「音声とGemini Liveの録音」をオフにしても、チャット内容の設定がオンなら、Liveの文字起こしや共有した添付は学習に使われうる。両方を確認する
- **録音・同席の同意は自分で取る**: Microsoft 365 CopilotのRecordは相手に通知しない。Googleも、他人を録音したりLiveの会話に入れたりする前に許可を取るよう案内している。社外の人との打ち合わせでは事前に一言断る
- **ウェイクワードは誤作動しうる**: 「Hey Copilot」の聞き取り自体はPC内で処理され、10秒分の音声をメモリに持つだけで保存されないが、会議中や来客時に意図せず起動するおそれはある。使わないときはオフにしておく。Geminiも意図しない起動の際の音声を誤作動の低減に使うことがあると説明している
- **公共の場では会話の中身が周りに聞こえる**: 電車やオフィスの共用スペースでは、質問の中身や社内情報が周囲に漏れる。機密性の高い相談は個室や自宅で行う
- **日本語の自然さはツールや言語によって差がある**: OpenAIもGPT-Liveについて、言語によってはなまりが残る・流暢さに欠ける場合があると認めている。Claudeは英語以外がベータ。業務で本格的に使う前に、短時間試して判断する

## 最初の一歩

いま使っているAIチャットツールのスマホアプリで音声(波形・音波・Live)アイコンをタップし、上の「商談ロールプレイ」の指示文を読み上げて5分だけ練習してみる。終わったら、そのツールの音声データの保存・学習利用の設定(Geminiなら「履歴」と「音声とGemini Liveの録音」)を一度開いて確認しておく。

## 関連トピック

- [ChatGPTのモデル一覧と使い分け](chatgpt-model-lineup.md)
- [Google Geminiの基本](google-gemini-basics.md)
- [Claude(Anthropic)の基本](claude-basics.md)
- [Microsoft Copilotの基本](microsoft-copilot-basics.md)
- [ChatGPTの初期設定とデータ利用のオプトアウト](chatgpt-initial-setup-and-opt-out.md)
- [議事録・文字起こしAIの基本(Notta・Rimo・tl;dv等)](../part08-specialized-ai-tools/meeting-minutes-ai-basics.md)
- [リアルタイム音声API(ボイスエージェント構築)の基本](../part09-api-development/realtime-voice-api-basics.md)

## 更新履歴

### 2026-12-23: ChatGPTのGPT-Live-1.2移行(カメラ・画面共有の一本化)を反映
- **内容**: ChatGPT側の記述をGPT-Live-1.2/GPT-Live-1.2 Quip(2026年12月18日公開)に更新。カメラ・画面共有がAdvanced VoiceではなくGPT-Live-1.2で動くこと、使えるプランと操作場所、映像の読み取りの限界を反映
- **出典**: [OpenAI: Introducing GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/)、[OpenAI Help Center: Voice Mode FAQ](https://help.openai.com/en/articles/8400625-voice-mode-faq)

### 2026-12-16: ChatGPTのGPT-Live一本化・Gemini 4 Live・各社の音声データ保存ルールを反映して最新化
- **内容**: ChatGPT VoiceのGPT-Live(2026年7月)・GPT-Live-1.1への移行と、Advanced/Standard Voiceが2026年12月11日に選べなくなったことを反映し、プラン別の上限・カメラ/画面共有の条件・起動場所・音声入力(Dictation)・音声と映像の30日保存を更新。Gemini 4 Live/Live Translate(12月2日発表)、Live画面の刷新、Web版で使えないこと、履歴と学習利用の設定を追記。Claudeは対応プラン・端末(Apple Watch含む)、テキストと同じモデルを使える仕様、英語以外はベータ、録音を既定で残さないことに改訂。CopilotはVision(画面・カメラ共有)の対象ライセンス、Hey Copilotの設定場所、CarPlayの起動方法、職場アカウントでの音声48時間削除、Microsoft 365 Copilotの「Record」(最長120分、OneDriveに保存)を反映。「音声対話と音声入力の違い」の表と、予定・メール確認のコピペ例を追加。裏取りできなかった数値(対応言語数など)は削除し、タイトルを「ChatGPT Voice・Gemini Live等」に変更
- **出典**: [OpenAI Help Center: ChatGPT Voice](https://help.openai.com/en/articles/20001274-chatgpt-voice) / [OpenAI Help Center: Voice Mode FAQ](https://help.openai.com/en/articles/8400625-voice-mode-faq) / [OpenAI: Introducing GPT-Live](https://openai.com/index/introducing-gpt-live) / [Interesting Engineering: ChatGPT drops two voice modes(2026年11月10日)](https://interestingengineering.com/ai-robotics/chatgpt-drops-two-voice-modes-december-2026) / [Digit: ChatGPT Voice gets agentic features with GPT-6(2026年9月24日)](https://www.digit.in/news/general/chatgpt-voice-gets-agentic-features-with-gpt-6-can-now-create-docs-draft-emails-and-handle-other-tasks.html) / [Google: Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) / [9to5Google: Gemini Live redesign(2026年12月12日)](https://9to5google.com/2026/12/12/gemini-live-redesign-type-talk/) / [Google Gemini ヘルプ: Gemini Liveで自然に会話する(Android)](https://support.google.com/gemini/answer/15274899?hl=en) / [Google Gemini ヘルプ: 同(iPhone・iPad)](https://support.google.com/gemini/answer/15274899?hl=en&co=GENIE.Platform%3DiOS) / [Google Gemini ヘルプ: Gemini アプリの利用上限](https://support.google.com/gemini/answer/16275805?hl=en) / [Google: Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961?hl=en) / [Claude Help Center: Use voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode) / [Microsoft Support: Using Copilot Voice with Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-copilot/using-copilot-voice-with-microsoft-copilot) / [Microsoft Support: Get started with vision capabilities in Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-copilot/using-copilot-vision-with-microsoft-copilot) / [Microsoft Support: How "Hey Copilot" wake word works](https://support.microsoft.com/en-us/microsoft-365-copilot/how-hey-copilot-wake-word-works-in-microsoft-365-copilot) / [Microsoft Support: Use Microsoft 365 Copilot in Apple CarPlay](https://support.microsoft.com/en-us/Microsoft-365-Copilot/voice-apple-carplay) / [Microsoft 365 Message Center MC1437679(Merill.net): Capture voice notes in the Microsoft 365 Copilot mobile app](https://mc.merill.net/message/MC1437679) / [ITmedia Mobile: Gemini Liveの「カメラと画面共有」機能、全てのAndroidとiOS向けに無料提供](https://www.itmedia.co.jp/mobile/articles/2505/21/news132.html)

### 2026-08-09: 各社の翻訳強化・モデル拡張を反映して最新化
- **内容**: OpenAIのGPT-Realtime-2/GPT-Realtime-Translate/GPT-Realtime-Whisper(2026年5月発表)、GoogleのGemini 3.5 Live Translate(2026年6月発表、70言語以上のほぼ同時通訳)、Claudeの音声モードへのOpus/Sonnetモデル追加と連携アプリ拡大(2026年7月更新、無料はHaiku固定のまま)、Microsoft CopilotのApple CarPlay対応・Read Aloudのインタラクティブ化・モバイルRecord機能を反映。比較表・判断基準・起動手順・コピペ例(通訳シナリオ追加)・注意点を更新
- **出典**: [OpenAI: Advancing voice intelligence with new models in the API](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/)、[TechCrunch: Anthropic updates Claude voice mode with more capable models](https://techcrunch.com/2026/07/23/anthropic-updates-claude-voice-mode-with-more-capable-models/)、[Google: Google AI announcements from June 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-june-2026/)、[SiliconANGLE: Google's Gemini 3.5 Live Translate enables realistic translation](https://siliconangle.com/2026/06/09/googles-gemini-3-5-live-translate-enables-realistic-real-time-translation-speed-natural-conversations/)、[Microsoft: What's New in Microsoft 365 Copilot | May 2026](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/what%E2%80%99s-new-in-microsoft-365-copilot--may-2026/4522010)、[Microsoft Support: Use Microsoft 365 Copilot in Apple CarPlay](https://support.microsoft.com/en-us/Microsoft-365-Copilot/voice-apple-carplay)、[Super Simple 365: What's new in Microsoft 365 and Copilot? March 2026](https://supersimple365.com/whats-new-in-microsoft-365-and-copilot-march-2026/)、[felloai: ChatGPT Pricing Guide (August 2026)](https://felloai.com/chatgpt-pricing-guide-free-go-plus-pro-alternatives-october-2025/)

### 2026-07-07: 初版執筆
- **内容**: ChatGPT(Advanced Voice Mode)・Gemini(Gemini Live)・Claude(音声モード)・Microsoft Copilot(Copilot Voice/Microsoft 365 Copilotの音声機能)をツール横断で比較。音声ネイティブ処理への進化の背景、対応言語・無料利用可否・画面/カメラ共有機能の比較表、起動手順、ロールプレイ・語学学習用のコピペ指示文例、音声データの扱いとウェイクワード誤作動などの注意点を整理
- **出典**: [OpenAI Help Center: Voice Mode FAQ](https://help.openai.com/en/articles/8400625-voice-mode-faq)、[Neowin: ChatGPT's Advanced Voice Mode comes to free users with usage limits](https://www.neowin.net/news/chatgpts-advanced-voice-mode-comes-to-free-users-with-usage-limits/)、[マネーフォワード クラウド: ChatGPTのボイスモードとは？使い方・設定・無料版の制限を解説](https://biz.moneyforward.com/ai/basic/3098/)、[9to5Google: What Gemini features you get with Google AI Plus, Pro, & Ultra](https://9to5google.com/2026/05/25/google-ai-plus-pro-ultra-gemini-features/)、[Google Store: How to use Gemini Live with Screen Sharing & Camera Capabilities](https://store.google.com/us/magazine/gemini-camera-updates?hl=en-US)、[ITmedia Mobile: Gemini Liveの「カメラと画面共有」機能、全てのAndroidとiOS向けに無料提供](https://www.itmedia.co.jp/mobile/articles/2505/21/news132.html)、[support.google.com: Gemini Liveで自然に会話する](https://support.google.com/gemini/answer/15274899?hl=ja)、[Simon Willison: Using voice mode on Claude Mobile Apps](https://simonwillison.net/2025/May/31/using-voice-mode-on-claude-mobile-apps/)、[Android Headlines: Claude Voice Mode Will Learn New Languages to Battle ChatGPT and Gemini](https://www.androidheadlines.com/2026/05/anthropic-claude-voice-mode-multilingual-update-push-to-talk.html)、[Android Headlines: Claude App Voice Mode Gets Multi-Language and Push-to-Talk](https://www.androidheadlines.com/2026/06/claude-voice-mode-multilingual-push-to-talk-update.html)、[TechCrunch: Claude Code rolls out a voice mode capability](https://techcrunch.com/2026/03/03/claude-code-rolls-out-a-voice-mode-capability/)、[Microsoft Support: Using Copilot Voice with Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-copilot/using-copilot-voice-with-microsoft-copilot)、[Microsoft Support: How "Hey Copilot" wake word works in Microsoft 365 Copilot](https://support.microsoft.com/ja-jp/microsoft-365-copilot/how-hey-copilot-wake-word-works-in-microsoft-365-copilot)、[窓の杜: 『ヘイ、コパイロット！』をやってみた](https://forest.watch.impress.co.jp/docs/serial/usecopilotpc/2078514.html)
- **注記**: OpenAI/Anthropic/Google/Microsoftの各公式ヘルプページの一部は直接アクセスできなかったため、検索エンジンのプレビューおよび複数の第三者情報のクロスチェックに基づく内容。利用時間の上限・対応言語数は変更が速いため、正確な最新値は各公式アプリの設定画面・料金ページで要確認
