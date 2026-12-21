---
title: "ChatGPTの音声会話機能(ChatGPT Voice/GPT-Live)"
part: 3
chapter: 第4章 生成・分析の主要機能
tags: [ChatGPT, 音声, ChatGPT Voice, GPT-Live, GPT-Live-1.2, ライブビデオ, 画面共有, 音声会話, 同時通訳, 語学学習, マルチモーダル]
created: 2026-07-06
updated: 2026-12-21
---

# ChatGPTの音声会話機能(ChatGPT Voice/GPT-Live)

## これは何か

移動中や作業中は、画面を見て文字を打つこと自体が面倒でChatGPTを開かない、という機会損失が起きがちである。ChatGPTの音声会話機能「ChatGPT Voice」は、文字を打たずに話しかけるだけで、電話で人と話すような感覚でやり取りできる機能である。2026年12月時点の既定エンジンは、聞きながら同時に話せる音声モデル「GPT-Live」の最新版「GPT-Live-1.2」(2026年12月18日公開)。スマホアプリでは、カメラ映像やスマホの画面を見せながら話すこともできる。語学練習の相手、運転中・家事中の壁打ち、外国語の通訳、「この設定画面、次はどこを押せばいい?」といった画面を見ながらの相談など、「文字を打てない/打ちたくない」場面での活用を想定した機能である。

## 仕組み・背景

### 「音声認識+読み上げ」→「音声を理解するモデル」→「聞きながら話して、見るモデル」

初期のChatGPTの音声会話は、①音声を文字に変換(音声認識)→②文字でChatGPTが応答を生成→③その文章を読み上げる(音声合成)、という3段階の処理を直列に行っていた。この方式では、抑揚・間・感情といった「声に乗る情報」が文字に変換した時点で失われ、返ってくる声も機械的になりやすかった。

2024年に登場した「Advanced Voice Mode(高度な音声モード)」は、音声を直接理解し直接音声で応答するマルチモーダル(文字・音声・画像など複数の種類の情報を扱える)方式に切り替え、遅延の短縮と感情のこもった応答を実現した。ただし「相手が話し終えるのを待ってから応答する」半二重(half-duplex)方式だった。

2026年7月8日、OpenAIは**聞きながら話す**全二重(full-duplex)方式の音声モデル「GPT-Live」を投入し、ChatGPT Voiceの既定エンジンにした。ユーザーが話している途中でも内容を処理し続けるため、相づちを打つ、話の途中で割り込まれても自然に対応する、といった人同士に近いやり取りができる。検索や込み入った推論が必要な質問は、会話を続けたまま裏側で上位のテキストモデルに処理を任せ、その結果を会話に組み込んで返す仕組みである。全二重を生かしたリアルタイム翻訳(通訳)も目玉の一つとされた。その後、改良版のGPT-Live-1.1を経て、2026年12月18日に**GPT-Live-1.2**が公開された。

### 2026年12月の変化: Advanced Voiceの退役と、映像対応の一本化

- **Advanced Voice/Standard Voiceの退役(2026年12月11日)**: 設定→音声(Voice)から旧来の2方式が選べなくなり、選んでいた人は自動でLiveに移行した。ChatGPT VoiceはLiveに一本化された
- **カメラ・画面共有もGPT-Live-1.2で動くように(2026年12月18日)**: GPT-Liveは当初カメラ映像・画面共有に対応しておらず、これらを使うときは旧Advanced Voiceが裏で使われていた。GPT-Live-1.2では「聞く・話す・見る」を同時にこなす全二重の映像対応になり、ライブビデオ・画面共有もGPT-Live-1.2で動くようになった
- **GPT-Live-1.2の改良点(OpenAI公表)**: 推論力・指示への従い方、応答の詳しさやタイミングの制御が向上した。多言語でのアクセントの一貫性が増し、騒がしい場所でも話者を聞き分けて、自分に話しかけられているかを判断できるとしている
- **声の追加**: ChatGPTでは新たに15種類の声が加わり、11言語で計41種類になった(OpenAI公表)。日本語専用のLive用の声として「Himari」「Rindō」がある

### 2つのモデル: GPT-Live-1.2 と GPT-Live-1.2 Quip

| モデル | 位置づけ | 既定となるプラン(2026年12月時点) |
|---|---|---|
| GPT-Live-1.2 | フル版。音声に加えライブビデオ・画面共有に対応 | Plus・Pro・Business(対象ワークスペースへ順次展開)・Enterprise |
| GPT-Live-1.2 Quip | 軽量版。音声のみ。前世代のGPT-Live-1.1より賢く、音声の聞き取りや指示への従い方も改善(OpenAI公表) | Free・Go |

例外として、推論処理をUAE(アラブ首長国連邦)国内に限定する設定のEnterpriseワークスペースでは、提供開始時点でGPT-Live-1.1(音声のみ)が使われ、GPT-Live-1.2・ライブビデオ・画面共有は使えない。

### 生成音声には電子透かしが入る

2026年7月31日以降、GPT-Liveで生成された音声にはGoogle DeepMindの電子透かし技術「SynthID」が埋め込まれている。耳には聞こえない透かしで、OpenAIの判定ツール(openai.com/verify)に音声ファイルをアップロードすると、OpenAIのツールで生成・処理された可能性が高いかを確認できる(10〜60秒のクリップが最も判定しやすい)。ただし、強い圧縮や大幅な加工で検出できなくなることがあり、「透かしが出ない=人間の声」という証明にはならない。

## 使いどころ・使い分け

| 場面 | 音声会話(ChatGPT Voice) | 通常のテキストチャット |
|---|---|---|
| 移動中・運転中・家事をしながらの相談 | 向く(画面操作なしで完結。iPhoneはCarPlayにも対応) | 不向き(操作に手が取られる) |
| 語学の発音練習・ロールプレイ会話 | 向く(日本語を含む言語別の声、話速やトーンの調整を口頭で頼める) | 不向き(声に出す練習にならない) |
| 1対1の会話の通訳 | 向く(全二重で話しながら訳出できる) | 不向き(発話ごとに文章を打ち直す必要がある) |
| スマホの設定画面・アプリ操作を見せながら手順を聞く | 向く(有料プランのスマホアプリで画面共有) | 向く場合もある(スクリーンショット添付で代替) |
| 手元の機器・書類・看板にカメラを向けて質問 | 向く(有料プランのスマホアプリでライブビデオ) | 向く場合もある(写真添付で代替) |
| 込み入った資料の作成・長文の推敲 | 不向き(出力を目で確認・編集する作業に弱い) | 向く(Canvasなど編集機能と相性が良い) |
| 細かい数字・数式・コード・小さな文字の確認 | 不向き(聞き間違い・映像の小さな文字の読み違いが起こりうる) | 向く |
| 3人以上の会議の進行・議事録 | 不向き(1対1の会話向けで、複数話者には最適化されていない) | 不向き(会議録音のアップロードや会議AIを使う) |

判断の目安は次の3つ。

1. **その場で文字を打てるか** — 打てない(手がふさがっている・移動中)なら音声
2. **出力を目で見て編集する必要があるか** — あるならテキスト。音声で相談した後、最後に「今の内容を箇条書きでまとめて」とテキストに落とす
3. **見せたいものがあるか** — スマホの画面や手元の物を見せたいなら、有料プラン(Plus・Pro、許可されたBusiness)のスマホアプリでライブビデオ/画面共有。パソコンの画面はChatGPT Voiceでは共有できない

## 実務での使い方

### 起動方法と設定場所(2026年12月時点)

- **スマートフォン(iOS/Android)**: チャット画面の入力欄にある**音声(Voice)アイコン**をタップ → 初回はマイクの利用を許可し、声を選んでから話し始める
- **Web版(chatgpt.com)**: 入力欄の**「Start Voice」**を選ぶ。マイクの「Dictate(音声入力)」は話した内容を文字にして送る別機能なので混同しない
- **デスクトップアプリ(macOS/Windows)**: Work(成果物づくりのエージェント)とCodexの中で音声が使える。タスクの開始・進捗確認・複数エージェントの指示を1つの会話で行える
- **ライブビデオ(カメラ)**: 音声会話中にカメラのボタンを押す(アプリのバージョンによっては**「+」→「Live video」**)。カメラはライブビデオをオンにしている間だけ動く
- **画面共有**: 音声会話中に**「+」→「Share screen」**を選び、端末の確認画面に従う。止めるときはChatGPT側か端末の画面収録コントロールから停止する
- **ライブビデオ・画面共有の条件**: iOS/Androidアプリのバージョン1.2026.314以降(Android版のWorkでは1.2026.335以降)。Web版・デスクトップアプリ・Codex・dots(常時稼働型エージェント)との通話では使えない

主な設定は**設定→音声(Voice)**にまとまっている。

| やりたいこと | 設定場所 |
|---|---|
| 声を変える | 設定→音声(Voice)→音声(Voice)。会話中に変えると同じチャット内で新しい通話になる |
| 日本語の聞き取りが不安定なので言語を固定する | 設定→音声(Voice)→言語(Language)。会話中に「英語で話して」と頼むこともできる |
| ほかのアプリを使いながら・画面ロック中も話し続ける | 設定→音声(Voice)→「Background conversations」をオン |
| アプリを開いたら自動で音声会話を始める | 設定→音声(Voice)→「Start with Voice」をオン(対応するモバイル版) |
| 残りの利用量とリセット時刻を確認する | 設定→使用状況(Usage) |
| 音声・映像クリップを学習に使わせるかを決める | 設定→データコントロール(Data controls) |

Liveはウェブ検索・メモリ・画像・プラグイン(Plugins)・接続済みアプリも使える。メールやカレンダーなどのプラグインを使わせる場合は、先にアプリを接続してサインインしておく。プラグインの操作の承認は画面上で行う必要があり、口頭での承認には対応していない。

### コピペで使える活用例

語学練習の相手をさせる場合(会話の最初に読み上げるか、先にテキストで送ってから音声に切り替える):

```
これから英語で雑談をします。私が話した英文に文法の間違いがあれば、
会話の流れを止めずにさりげなく正しい言い方を織り交ぜて返してください。
明らかな間違いだけを指摘し、細かい言い回しの好みまでは直さないでください。
少しゆっくり、短めの文で話してください。
```

移動中の情報整理・壁打ちに使う場合:

```
今日の商談で話す予定の3つの論点を、私が口頭で説明するので、
聞きながら抜け漏れや弱そうな部分があれば質問して指摘してください。
最後に、指摘した内容をチャットに箇条書きで残してください。
```

1対1の会話でリアルタイム通訳に使う場合:

```
これから私と相手が交互に話します。私が日本語で話した内容は英語に、
相手が英語で話した内容は日本語に、話し終わるのを待たずに通訳してください。
固有名詞や数字は正確に訳し、意訳しすぎないでください。
訳だけを話し、あなた自身のコメントは挟まないでください。
```

画面共有でスマホの操作手順を聞く場合(「+」→「Share screen」で共有してから話す):

```
今からスマホの画面を共有します。この画面で二段階認証をオンにしたいです。
次にどこをタップすればいいかを1ステップずつ教えてください。
私が操作したら画面で確認してから、次の手順に進んでください。
```

### 主要ツールでの対応付け(2026年12月時点)

| ツール | 音声会話の機能名 | 映像(カメラ・画面)を見せられるか |
|---|---|---|
| ChatGPT | ChatGPT Voice(GPT-Live-1.2/Free・GoはGPT-Live-1.2 Quip) | Plus・Pro・許可されたBusinessのiOS/Androidアプリでライブビデオ・スマホ画面の共有 |
| Google Gemini | Gemini Live | カメラ・画面共有に対応(スマホアプリ) |
| Claude(Anthropic) | 音声モード(全プラン。英語以外はベータ) | 公式ヘルプに記載なし |
| Microsoft Copilot | Copilot Voice | Copilot Voiceの会話中に「Vision」で画面・カメラを共有(対象ライセンスが必要) |

各ツールのプラン条件・音声データの保存期間・起動手順の違いは[主要AIチャットツールの音声対話機能比較](ai-chat-tools-voice-comparison.md)で横並びに整理している。

### プラン別の提供状況・利用上限(2026年12月時点)

| プラン | 既定のモデル | 音声の利用上限 | ライブビデオ・画面共有 |
|---|---|---|---|
| Free($0) | GPT-Live-1.2 Quip | 制限付き(上限は変わることがある) | 使えない(音声のみ) |
| Go($8/月) | GPT-Live-1.2 Quip | 3時間 | 使えない(音声のみ) |
| Plus($20/月) | GPT-Live-1.2 | 拡大枠。チャット・Work・Codexと共有する「5時間ごと」「週ごと」の利用枠に音声も計上 | 使える(iOS/Android) |
| Pro($100/$200/$500の3段階) | GPT-Live-1.2 | ChatGPTとCodexで共有する週ごとの利用枠に計上(5時間枠なし) | 使える(iOS/Android) |
| Business Standard席 | GPT-Live-1.2(対象ワークスペースへ順次展開) | 共有の5時間枠と週枠に計上 | ワークスペースの権限設定による |
| Business Premium席 | 同上 | 共有の週枠のみに計上 | ワークスペースの権限設定による |
| Enterprise・Edu(クレジット制) | GPT-Live-1.2 | 1分あたり1.25クレジット | Enterpriseは管理者設定「Share screen and video in Voice」による |
| Enterprise(米ドルの従量制) | GPT-Live-1.2 | 接続1分あたり$0.05+モデルのトークン料金。ビデオをオンにしている間は1分あたり$0.02を追加 | 同上 |

- Plus・Pro・Businessでは、ビデオをオンにしても利用枠の減り方は速くならない
- 「設定→使用状況(Usage)」に出る残りの割合は「あと何分話せるか」を示すものではない(公式ヘルプ)
- プラン全体の料金・利用枠の仕組みは[ChatGPTの料金プラン比較](chatgpt-plan-comparison.md)を参照

上限や条件は頻繁に変わるため、使う前に公式ヘルプ([Voice Mode FAQ](https://help.openai.com/en/articles/8400625-voice-mode-faq))で確認すること。

### 管理者向け: 組織での設定

- **Enterprise**: 対象ワークスペースでは、管理者設定「Share screen and video in Voice」でメンバーにカメラ・画面共有のボタンを出すかを決められる。オフにしても音声会話は使える
- **Business**: ワークスペースの権限設定で、メンバーが映像を共有できるかが決まる
- 音声から使うプラグイン・接続アプリにも、既存のアプリ権限とワークスペースの制限がそのまま適用される

## 注意点・よくある誤解

- **「Advanced Voice Modeを選ぶ」はもうできない**: 2026年12月11日に旧来のAdvanced/Standard Voiceは退役した。「カメラを使うならAdvanced Voiceに切り替える」と書いた古い解説記事・社内マニュアルは更新が必要
- **映像を見せられるのは有料プランのスマホアプリだけ**: Free・Goは音声のみ。Plus・Proでも、Web版・デスクトップアプリではライブビデオ・画面共有は使えない。共有できるのはスマホの画面で、パソコンの画面ではない
- **映像の読み取りは完璧ではない**: OpenAIもGPT-Live-1.2の限界として、速い動きを見逃す、小さな文字を読み違える、ユーザーが飛ばした手順を「完了した」と思い込むことがあると認めている。設定変更などの手順案内では、各ステップを自分の目でも確認する
- **画面共有中の映り込みに注意**: 画面共有では通知や他のアプリの内容も映りうる。機密情報を含むアプリを開いたまま共有しない。業務端末では、Enterprise・Businessの管理者設定で映像共有を許可するかを先に決めておく
- **音声・映像クリップは30日保存される**: LiveやAdvancedの会話の音声クリップ(過去のAdvancedの会話では映像クリップも)は、文字起こしと一緒に30日間保存される。チャットを削除すれば30日以内に消える(安全・法的理由で保持が必要な場合を除く)が、**アーカイブでは消えない**
- **学習利用は「音声」「映像」「文字起こし」で設定が分かれる**: 音声・映像クリップは、設定→データコントロールの「Include your audio recordings」「Include your video recordings」をオンにした場合のみ学習に使われる。一方、会話の文字起こしは「Improve the model for everyone(すべての人のためにモデルを改善する)」がオンなら、プランや設定に応じて学習に使われうる。機密情報を話す前に両方を確認する([ChatGPTの初期設定とデータ利用のオプトアウト](chatgpt-initial-setup-and-opt-out.md)、[生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md))
- **文字起こしは一字一句そのままではない**: 通話後にチャットへ文字起こしが残るが、実際の発話と完全には一致しない。契約条件や数字など正確さが要る内容は、最後にテキストで整理させて目で確認する
- **通訳は完璧ではない**: 固有名詞・専門用語・数字の訳し間違いは起こりうる。Liveは1対1の会話向けで、複数話者には最適化されていない。商談・交渉など訳語の正確さが重要な場面では、後で文字起こしを見返す運用にする
- **プリセットの「性格(パーソナリティ)」は音声には効かない**: ChatGPTの性格設定は現時点でLiveに適用されない。話し方・テンポ・トーンは会話中に口頭で頼む(正確な再生速度の指定機能はない)
- **長く話すほど他の作業の枠が減る**: Plus・Pro・Businessでは音声がチャットやCodexと共通の利用枠に計上される。業務の山場の前に長時間の音声会話で枠を使い切らないよう、設定→使用状況で残量を確認する
- **生成音声の透かしは万能ではない**: GPT-Liveの音声にはSynthIDの透かしが入るが、加工で検出できなくなることがある。透かしが検出されないからといって人間の声と断定はできない
- **周囲に聞こえる環境では使いにくい**: オフィスでは会話内容が周りに聞こえる。イヤホンを使う、静かな場所に移動するなど運用上の工夫が要る
- **「音声会話=文字起こし機能」ではない**: 会議の録音を後から要約したい場合は、録音ファイルのアップロードや会議・議事録AIを使う。音声会話はリアルタイムの対話用の機能

## 最初の一歩

スマホのChatGPTアプリで音声アイコンをタップし、明日の予定の整理を1つ声に出して相談してみる。有料プランなら、続けて「+」→「Share screen」でスマホの設定画面を共有し、「ここで通知をオフにする手順を教えて」と聞いて、映像を見ながら案内してもらう感覚を確かめる。

## 関連トピック

- [主要AIチャットツールの音声対話機能比較(ChatGPT Voice・Gemini Live等)](ai-chat-tools-voice-comparison.md)
- [ChatGPTの料金プラン比較](chatgpt-plan-comparison.md)
- [ChatGPTの初期設定とデータ利用のオプトアウト](chatgpt-initial-setup-and-opt-out.md)
- [ChatGPTのエージェント機能(ChatGPT Agent)とスケジュールタスク(Tasks)](chatgpt-agent-mode-feature.md)
- [Google Geminiの基本](google-gemini-basics.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)
- [リアルタイム音声API(ボイスエージェント構築)の基本](../part09-api-development/realtime-voice-api-basics.md)

## 更新履歴

### 2026-12-21: GPT-Live-1.2の公開とAdvanced Voiceの退役を反映して全面改訂(タイトル変更)
- **内容**: 2026年12月18日公開のGPT-Live-1.2(全二重の映像対応、Plus・Pro・Business・Enterpriseで既定、Free・GoはGPT-Live-1.2 Quip)と、12月11日のAdvanced/Standard Voice退役を反映。カメラ・画面共有がGPT-Live-1.2で動くようになった点、その対象プラン・アプリ版数・起動手順と、Web・デスクトップでは使えない点を追記。プラン別の上限表を公式ヘルプの値(Go 3時間、Plus/Pro/Businessの共有枠、Enterpriseのクレジット・従量料金)に置き換え、設定→音声の各項目(Background conversations・Start with Voice等)、プラグイン利用、管理者設定、音声・映像クリップの30日保存と学習利用の設定、GPT-Live-1.2の既知の限界を追加。Claudeが音声モードを提供済みである点を反映し、旧来の「インテリジェンス設定」「Mac版でのウィンドウ参照」など公式で確認できない記述と二次情報由来の記述を削除。タイトルを「ChatGPTの音声会話機能(ChatGPT Voice/GPT-Live)」に変更
- **出典**: [OpenAI: Introducing GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/)、[OpenAI Help Center: Voice Mode FAQ](https://help.openai.com/en/articles/8400625-voice-mode-faq)、[OpenAI Help Center: ChatGPT Voice](https://help.openai.com/en/articles/20001274-chatgpt-voice)、[OpenAI: Introducing GPT-Live](https://openai.com/index/introducing-gpt-live)、[OpenAI Help Center: Provenance signals in OpenAI-generated content](https://help.openai.com/en/articles/8912793-provenance-signals-in-openai-generated-content)、[Claude Help Center: Use voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)、[Google Gemini ヘルプ: Gemini Liveで自然に会話する](https://support.google.com/gemini/answer/15274899?hl=en)、[Microsoft Support: Get started with vision capabilities in Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-copilot/using-copilot-vision-with-microsoft-copilot)

### 2026-09-13: 料金体系・電子透かしなど2026年9月時点の状況に更新
- **内容**: カメラ・画面共有はGPT-Liveでも2026年9月時点でまだ非対応であることを再確認して記述を更新。2026年4月に新設された$100のPro枠(従来の$200枠と併存、差はCodex利用量が中心)を料金表に反映。「Team」プランが「Business」に改称された点を反映。2026年7月31日からGPT-Live/Audio APIの生成音声にSynthID電子透かしが付与されるようになった点を注意点に追加。Windows版デスクトップアプリへのGPT-Live展開、ファイルアップロード・プロジェクト連携対応を追記
- **出典**: [GPT-Live vs Advanced Voice Mode: What Changed | Apidog](https://apidog.com/blog/gpt-live-vs-advanced-voice-mode/)、[GPT-Liveとは｜チャットGPTライブの使い方・料金【2026年9月】 | Uravation](https://uravation.com/media/gpt-live-openai-guide-2026/)、[ChatGPTの音声モードの違い｜GPT-Live・Advanced・Standardの使い分け | keieiax](https://keieiax.jp/blog/chatgpt-gpt-live/)、[OpenAI Adds SynthID Watermarking to GPT-Live Voice Audio | Globe Market Research](https://www.globemarketresearch.com/industry-news/openai-adds-synthid-watermarking)、[ChatGPT finally offers $100/month Pro plan | TechCrunch](https://techcrunch.com/2026/04/09/chatgpt-pro-plan-100-month-codex/)、[ChatGPT Business Pricing 2026 | Justin McKelvey](https://justinmckelvey.com/blog/chatgpt-business-pricing)

### 2026-07-27: 新モデル「GPT-Live」への刷新を反映
- **内容**: 2026年7月8日にOpenAIが音声会話の既定エンジンを「Advanced Voice Mode」から全二重(聞きながら話せる)方式の「GPT-Live-1/GPT-Live-1 mini」に刷新した内容を反映。リアルタイム同時通訳の使い方、裏側での検索・推論モデルへの委譲、カメラ・画面共有が現時点でGPT-Live自体には非対応で旧Advanced Voice Modeの選択が必要な点、Goプラン($8/月)を含む料金・利用制限表、使いどころ表・コピペ例・注意点を更新
- **出典**: [OpenAI releases new voice models for more natural live conversations | TechCrunch](https://techcrunch.com/2026/07/08/openai-releases-new-voice-models-for-more-natural-live-conversations/)、[ChatGPT's new voice mode will slow down if you tell it to | Engadget](https://www.engadget.com/2210651/chatgpt-new-voice-mode-will-slow-down-if-you-tell-it-to/)、[OpenAI's next-generation ChatGPT Voice will make Advanced Voice Mode look outdated | Neowin](https://www.neowin.net/news/openais-next-generation-chatgpt-voice-will-make-advanced-voice-mode-look-outdated/)、[GPT Live Voice Mode: Real-Time Translation and Natural Conversation Explained | MindStudio](https://www.mindstudio.ai/blog/gpt-live-voice-mode-real-time-translation-explained)、[I used ChatGPT's new voice mode to translate the World Cup in real time | Tom's Guide](https://www.tomsguide.com/ai/i-used-chatgpts-new-voice-mode-to-translate-the-world-cup-in-real-time-heres-what-happened)、[ChatGPT already listens and speaks. Soon it may see as well | Yahoo Tech](https://tech.yahoo.com/computing/articles/chatgpt-already-speaks-soon-may-185644092.html)、[ChatGPT音声モードが進化、聞きながら話せるように――同時通訳も可能「GPT-Live-1」公開 | CNET Japan(Yahoo!ニュース)](https://news.yahoo.co.jp/articles/49614b7e9d20a5aefb7be5f31f20937d78e5d80a)、[GPT-Liveとは？OpenAIの全二重リアルタイム音声モデル | AI革命株式会社メディア](https://ai-revolution.co.jp/media/what-is-gpt-live/)、[ChatGPT Pricing Guide: Free, Go, Plus, Pro (July 2026) | FelloAI](https://felloai.com/chatgpt-pricing-guide-free-go-plus-pro-alternatives-october-2025/)

### 2026-07-06: 初版執筆
- **内容**: ChatGPTのAdvanced Voice Modeの仕組み(音声ネイティブモデルによる低遅延・感情表現)、起動方法、使いどころの判断基準、コピペ用プロンプト例、Gemini Live/Copilot Voice/Claudeとのツール横断比較、プラン別利用制限の目安、注意点を整理
- **出典**: [Voice Mode FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8400625-voice-mode-faq)、[ChatGPT Voice Mode: Complete Guide (2026) | ToolChase](https://toolchase.com/blog/chatgpt-voice-mode-guide/)、[How to Use ChatGPT Advanced Voice Mode | All About AI](https://www.allaboutai.com/ai-how-to/use-chatgpt-advanced-voice-mode/)、[OpenAI finally brings humanlike ChatGPT Advanced Voice Mode | VentureBeat](https://venturebeat.com/ai/openai-finally-brings-humanlike-chatgpt-advanced-voice-mode-to-u-s-plus-team-users)、[ChatGPTの音声会話機能「高度な音声モード」とは | chatsense](https://chatsense.jp/blog/chatgpt-advanced-vice-mode)、[ChatGPTの音声機能とは | DX/AI研究所](https://ai-kenkyujo.com/news/chatgpt-onsei-kinou/)、[Using Copilot Voice with Microsoft Copilot | Microsoft Support](https://support.microsoft.com/en-us/microsoft-copilot/using-copilot-voice-with-microsoft-copilot)、[Claude vs Gemini 2026 | tech-insider.org](https://tech-insider.org/claude-vs-gemini-2026-2/)
