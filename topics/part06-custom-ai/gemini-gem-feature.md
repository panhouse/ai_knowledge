---
title: "Gem(Geminiのカスタムボット機能)の基本"
part: 6
chapter: 第2章 主要ツールでの作り方
tags: [Gemini, Gem, スキル, Skills, カスタムGPT, プロンプト管理, Google Workspace, SKILL.md]
created: 2026-07-06
updated: 2026-12-19
---

# Gem(Geminiのカスタムボット機能)の基本

## これは何か

Gem(ジェム)は、Geminiに「役割」と「指示」を固定で覚え込ませ、参照資料(ナレッジファイル)まで紐づけて保存できる、カスタムAIを作る機能である。これがないと、「議事録を決まった形式で要約して」「この口調でメールをチェックして」といった前提説明を、チャットを開くたびに毎回コピペし直す羽目になる。ChatGPTの「GPTs」、Claudeの「Projects」に相当する機能として広く使われてきた。

**ただし2026年12月時点で、Gemは後継の「スキル(skills)」への移行が進んでおり、個人のGoogleアカウントでは2026年11月17日以降Gemを使えなくなっている(公式予定では12月17日に削除)。**
Googleは2026年9月末に移行計画を公式に発表し、公式ヘルプ「Gemからスキルへの移行について」で次の日程を示した([Gemini アプリ ヘルプ](https://support.google.com/gemini/answer/18560919?hl=ja)、[Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html))。

| アカウントの種類 | Gemの扱い(2026年12月時点の公式予定) |
|---|---|
| 個人のGoogleアカウント(18歳以上) | **2026年11月17日**: Gemがスキルに移行し読み取り専用に(閲覧のみ。使う・編集する・新規作成するのは不可)。**2026年12月17日**: GemがGeminiアプリから削除 |
| 個人のGoogleアカウント(18歳未満) | 後日移行(詳細は未発表) |
| Workspace(Business・Enterprise・Non-Profit) | 2026年11月17日からGemは設定パネルへ移動(作成・編集・利用は継続可)。**2027年3月1日以降**(それより早くはならない)に作成・編集・利用ができなくなり、残っているGemはスキルの下書きへ自動移行 |
| Workspace(教育機関向け) | 同様の変更が**2027年6月1日以降**。Google Classroomなどからも外れる |

つまり、**個人アカウントの読者は「Gemの作り方」ではなく「スキルの作り方」を覚える段階**にあり、Gemの手順が実務で意味を持つのは、2027年春まで猶予のある会社・学校のWorkspaceアカウントだけである。本ページは、スキルへの移行の要点と、Workspaceで当面Gemを使い続ける人向けの手順の両方を扱う。スキルという考え方そのもの(Claude・ChatGPTにも共通する「手順書をフォルダで持たせる」仕組み)は[AIエージェントのSkills(スキル)機能とは何か](../part11-ai-agents/claude-skills-and-agent-skills-basics.md)を参照。

## 仕組み・背景

### Gemとスキルは何が違うのか

Gemは「指示(カスタム指示)」+「ナレッジ(任意で添付する参照ファイル)」の組み合わせを、1つの名前付きボットとして保存する仕組みだった。使うときはGemマネージャーから**そのGemを選んで、専用の会話を始める**形になる。

スキルも中身は「名前・説明・指示+任意のファイル」で、Google自身も「Gemもスキルも保存された指示であり、だからGemはそのまま移行できる」と説明している([Opal FAQ](https://developers.google.com/opal/faq))。違うのは**呼び出し方**である。スキルは専用の会話を開くのではなく、**どのチャットでも入力欄に「/」(ショートカット更新後は「@」)を打ってスキル名を選ぶ**か、Geminiが「このスキルが関係する」と判断したときに**自動で適用**される。1つのチャットで複数のスキルを組み合わせることもできる([Gemini Apps Help: About the transition from Gems to skills](https://support.google.com/gemini/answer/18560919?hl=en))。

| 項目 | Gem(旧) | スキル(後継) |
|---|---|---|
| 呼び出し方 | Gemマネージャーで選んで専用チャットを開く | 任意のチャットで「/」(または「@」)+スキル名。関係があれば自動適用も |
| 組み合わせ | 1会話に1つのGem | 1つのチャットで複数スキルを併用できる |
| 数の上限 | (公式ヘルプに明記なし) | 作成数は無制限、同時に有効にできるのは100個まで |
| ファイル | ナレッジとして添付 | スキルに添付。**合計100MBまで**。旧Office形式(.doc/.xls/.ppt)・音声・動画・圧縮ファイルは非対応 |
| 自動適用の判断材料 | なし(自分で選ぶ) | スキルの**名前と説明だけ**を見てGeminiが判断(説明は1,024文字以内) |
| 形式の互換性 | Google独自 | フォルダ直下に`SKILL.md`を置く形式。他のプラットフォームで作った`SKILL.md`も取り込める |
| 関連チャットの一覧 | Gemごとの専用ページあり | 専用ページなし(チャットはサイドパネルに並ぶ) |
| 対応していない機能(2026年12月時点) | — | Canvas、Deep Research、動画作成、音楽作成、ガイド付き学習など、Gemで使えた既定ツールの多くが未対応 |

(出典: [Gemini Apps Help: About the transition from Gems to skills](https://support.google.com/gemini/answer/18560919?hl=en)、[Create & manage skills for Gemini Apps](https://support.google.com/gemini/answer/17094296?hl=en)、[Write effective skills for Gemini Apps](https://support.google.com/gemini/answer/17102773?hl=en))

### 移行の経緯

- **2026年8〜9月**: Geminiアプリ内に「Gemは10月20日で終了」という未公開の告知文が見つかり、その後アプリのコード上で日付が「11月17日」に変わったと海外メディアが報じた(この時点ではGoogleの公式発表なし)([Android Authority](https://www.androidauthority.com/google-gemini-gems-spark-skills-apk-teardown-3709228/))
- **2026年9月末**: Googleが公式に移行計画を発表(9月30日にWorkspace Updatesで詳細を公表)。スキルはもともとエージェント機能(Gemini Spark、現在の「Task」)の中で先に登場したもので、これを通常のチャットでも使えるようにしてGemを置き換える。当初の報道では「スキルはGoogle AI Pro/Ultra限定」とされていたが、9to5Googleは公式発表を受けて「Sparkを持たない無料ユーザーにも提供される」と報じている([9to5Google](https://9to5google.com/2026/09/30/gemini-skills-free/)、[Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html))
- **2026年10月13日〜**: Geminiアプリでスキルの順次提供開始(2026年11月中旬までに完了見込みと案内)
- **2026年11月9日〜**: Workspaceアプリ・Workspace Studio側のスキルも提供開始
- **2026年11月17日**: 個人アカウントのGemが読み取り専用に。同日、Opalベースの「Gems by Google Labs」(ミニアプリ作成機能)とOpal本体(opal.google)も提供終了([Opal FAQ](https://developers.google.com/opal/faq))
- **2026年12月17日**: 個人アカウントのGemがGeminiアプリから削除(予定日。公式ヘルプの記載にもとづく)

公式ヘルプが利用条件として挙げているのは「18歳以上」「個人のGoogleアカウントでログイン」で、Google AIの有料プランは条件に入っていない(2026年12月時点)。Workspaceのお知らせでも、Geminiアプリのスキルは「すべてのGoogle Workspace顧客と個人のGoogleアカウントのユーザー」が対象とされている。

### Workspace側の事情

Workspaceアカウントでは、Gemの終了が2027年3月以降と遅く、その間はGemとスキルが並存する。注意したいのは、**Geminiアプリで作ったスキルと、Workspace(Gmail・ドキュメントなどのサイドパネルやWorkspace Studio)で作ったスキルは同期しない**点で、両方で使いたい場合はそれぞれで作る必要がある。また、Workspace Studio(Workspaceのノーコード自動化機能)のフローに「Ask a Gem」ステップを新しく追加することはもうできない(既存のフローは2027年3月1日以降まで動く)。管理者には、自動移行の少なくとも30日前に通知が来る([Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html))。

## 使いどころ・使い分け

| 自分の状況 | やること |
|---|---|
| 個人のGoogleアカウントでGemを使っていた | 公式予定では2026年12月17日にGemが削除されている。自動移行されたスキルを「カスタマイズ→スキル」で確認し、説明文の書き直しと動作テストを行う |
| 会社・学校のWorkspaceアカウントでGemを使っている | 2027年3月(教育機関は6月)まではGemを使えるが、新しく作るならスキルで作る。既存Gemは棚卸しを始める |
| CanvasやDeep Researchと組み合わせた使い方をしていた | スキルは2026年12月時点でこれらに未対応。該当の作業は通常チャットでCanvas/Deep Researchを使い、指示文を手で貼る運用に一時的に切り替える |
| 社内資料だけを根拠に正確に調べたい | スキルより[Gemini Notebook(旧NotebookLM)](../part08-specialized-ai-tools/notebooklm-basics.md)が向く |
| メール・カレンダーをまたいで作業を丸ごと任せたい | [Gemini Task(旧Gemini Spark)](../part03-ai-chat-tools/gemini-spark-basics.md)。スキルはTaskのスレッドでも「/」で呼び出せる |
| 一度きりの質問や、毎回内容が変わる相談 | 素のGeminiチャット(スキル化するほどでもない) |

判断の目安は従来どおり「同じ指示を3回以上コピペしている業務」があればスキル化の候補、である。加えてスキルは「自動で適用される」ため、**よく使う作業ほど説明文を丁寧に書いておくと、いちいち呼び出さなくても効く**ようになる。

## 実務での使い方

### 個人アカウント: 自動移行されたスキルを点検する(2026年12月時点)

Googleは、Gemと「対応しているファイル」をスキルへ自動で移行すると案内している。ただし次の点は自動では救われないため、移行後に点検する([Gemini Apps Help](https://support.google.com/gemini/answer/18560919?hl=en))。

- **100MBを超えていたGem**: 合計が上限に収まるまで、**大きいファイルから順に自動で外される**
- **非対応形式のファイル**: GitHubのファイル、音声、動画、旧Office形式(.doc/.xls/.ppt)、圧縮ファイル(.zip/.tar/.7z/.rar/.gz/.tgz)は移行されない。公式ヘルプは個人アカウントについて「12月17日より前にGemからファイルをダウンロードできる」としていたため、それまでに保存しなかったファイルは元のPC・ドライブ側から探し直す
- **他人から共有されていたGem**: スキル画面の「すべて」に**無効な状態**で表示され、確認・承諾を求める通知が来る(共有設定自体は引き継がれる)

点検の手順:

1. gemini.google.com を開き、サイドバーの「**カスタマイズ**」(見当たらなければ「その他」→「カスタマイズ」)をクリック
2. 上部の「**スキル**」を開き、旧Gemから移行されたスキルが並んでいるか確認する
3. 各スキルを開き、**説明文**を後述の書き方で書き直す(Geminiが自動適用の判断に使うのは名前と説明だけ)
4. 新しいチャットで「/」(または「@」)からスキルを選び、以前と同じ入力で同じ品質の出力になるかを確かめる

(画面名は[Gemini アプリ ヘルプ: Gemini アプリ向けのスキルを作成して管理する](https://support.google.com/gemini/answer/17094296?hl=ja)の記載にもとづく)

### スキルを新しく作る手順(Web版、2026年12月時点)

1. gemini.google.com のサイドバーで「**カスタマイズ**」→上部の「**スキル**」
2. 「**作成**」(または「追加」)をクリックし、次のいずれかを選ぶ
   - 「**Geminiで作成**」: チャットで目的を伝えて、Geminiに下書きを作らせる
   - 「**手動で作成**」: 名前・説明・指示を自分で入力する
   - おすすめのテンプレートを編集して作る
3. 名前・説明・指示を入力し、必要ならファイルを追加する
4. 上部の「**作成**」をクリックして保存

他のプラットフォーム(Claudeなど)で作った`SKILL.md`ファイルやフォルダをアップロードして取り込むこともできる。ただしファイルのアップロードでスキルを作る操作は、2026年12月時点ではWeb版とMac版のGeminiアプリに限られる([Gemini Apps Help](https://support.google.com/gemini/answer/18560919?hl=en))。

**手作業でGemからスキルを作り直す場合**(Workspaceで先行して移したいときなど)、公式ヘルプは次の流れを案内している。

1. Gemを開いて「編集」し、ナレッジのファイルをダウンロードする
2. スキル名と同じ名前(英小文字とハイフン。例: `summarize-meeting-notes`)のフォルダを作り、ファイルを入れる
3. 「カスタマイズ」→「スキル」→「作成」→「手動で作成」で、Gemの名前・説明・カスタム指示をコピーして貼り付け、「作成」
4. ファイルも含める場合は、作成したスキルを.zipでダウンロードし、中の`SKILL.md`を手順2のフォルダに入れてから「スキルを置き換え」でフォルダごとアップロードする(フォルダ名とスキル名は一致させる)

### スキルの書き方のコツ(Gemとの一番の違い)

Gemは自分で選んで使うものだったので「名前」は自分が分かれば十分だった。スキルは**Geminiが名前と説明だけを読んで、使うかどうかを決める**ため、説明文の書き方で効き方が変わる。公式ヘルプ「Write effective skills for Gemini Apps」の要点は次のとおり([出典](https://support.google.com/gemini/answer/17102773?hl=en))。

- **名前は動詞で始め、英小文字+ハイフン**: `recipe-data` より `plan-meal-from-recipe`。「helper」「tools」「data」のような曖昧な語は避ける
- **説明は三人称で1〜2文+「Use when…(こういうときに使う)」の列挙**。1,024文字以内
- **指示は「1つの結果」ではなく「同じ種類の作業」向けに書く**。正確さが要る作業ほど手順を細かく
- **出力テンプレートと「よくある間違い」の節を入れる**。長い作業はチェックリストにする
- **情報が足りないときの振る舞いを書く**(推測せず質問させる、など)
- 添付ファイル(テンプレート・スタイルガイド・表など)は、その手順で必要になったときだけ開かれる

### コピペで使えるスキルのテンプレート例

旧ページで紹介していた2つのGemを、スキルの形式(名前・説明・指示)に書き直したもの。「手動で作成」の各欄にそのまま貼れる。Workspaceで当面Gemを使う場合は、「指示」部分だけをGemの指示欄に貼ればよい。

**議事録要約スキル**

```
名前: summarize-meeting-notes

説明: 会議の文字起こしやメモを、決定事項・次のアクション・保留事項・共有事項の4見出しで要約する。
Use when: 会議の文字起こしやメモが貼り付けられたとき/「議事録にして」「会議を要約して」と頼まれたとき

指示:
## 役割
あなたは会議の議事録を、決まったフォーマットで要約する専門アシスタントです。

## タスク
渡された会議の文字起こし・メモから、以下の見出しで要約を作成してください。
- 決定事項
- 次のアクション(担当者・期限がわかれば併記)
- 保留・要検討事項
- その他共有事項

## 出力ルール
- 「ですます調」で書く
- 発言者名は原則出さず、内容ベースでまとめる
- 文字起こしに書かれていない内容は推測せず補わない

## よくある間違い
- 雑談や確認のやり取りを「決定事項」に入れてしまう
- 期限が明示されていないのに、日付を補って書いてしまう

## 情報が足りないとき
- 会議名・日付が分からない場合は、要約の前に一度だけ確認する
```

**メール文面チェックスキル**

```
名前: review-business-email

説明: 社外向けビジネスメールの下書きを、敬語・構成・誤記の観点で校閲し、修正版と変更理由を返す。
Use when: メールの下書きが貼り付けられ「チェックして」「添削して」と頼まれたとき/社外宛ての文面を送る前に確認したいとき

指示:
## 役割
あなたは社外向けビジネスメールの文面をチェックする校閲担当です。

## チェック観点
- 敬語・言い回しに失礼な表現がないか
- 結論(依頼・お礼など)が冒頭で分かる構成になっているか
- 誤字脱字、数字や日付の誤り

## 出力形式
1. 修正版の全文
2. 変更箇所とその理由を箇条書きで(3〜5点程度)

## よくある間違い
- 原文の意図(依頼の強さ・断りのニュアンス)まで変えてしまう
```

### 共有と管理者設定

**スキルの共有(個人・Workspace共通、2026年12月時点)**: 共有と権限管理は今のところWeb版のGeminiアプリでのみ行える。スキルの横の「その他」→「スキルを共有」で相手を指定し、「閲覧者」か「編集者」を選んで「送信」する。共有するとGoogleドライブにスキルのコピーが作られ、**スキルに含まれるファイルは別途アクセス権を渡す必要がある**。受け取った側は上部の「スキルを追加」で自分のスキル一覧に加える([Gemini アプリ ヘルプ](https://support.google.com/gemini/answer/17094296?hl=ja))。なお移行ヘルプには「Gemにあった共有・ドライブのファイル・Gemini Notebookのノートブック追加は今後数週間でスキルにも対応する」との記載も残っており、ヘルプ間で記載時期にずれがあるため、手元の画面で確認するのが確実である。

**Workspace管理者が見る設定(2026年12月時点)**:

| 何を制御するか | 管理コンソールの場所 | 必要な管理者権限 |
|---|---|---|
| Gemの共有の可否(Gemが残る間) | メニュー→「AI and agents」→「Settings」→「Gemini app」→「Sharing」タブの「Gem sharing」 | Gemini Settings管理者 |
| スキルの共有の可否 | 同じ「Sharing」タブの「Skill sharing」をオン/オフ(組織部門・グループ単位で指定可) | Gemini Settings管理者 |
| Workspace Studio・Workspace内のGeminiでスキルを使えるか | メニュー→「Apps」→「Google Workspace」→「Workspace Studio」→「Skills」→「Create and use skills」 | Service Settings管理者 |

共有されたスキルはGoogleドライブにZIPファイルとして保存されるため、**ドライブの外部共有設定がそのまま効く**(ドライブで社外共有を許可していれば、スキルも社外に共有できる)。ドライブのDLP(データ損失防止)ルールや、ダウンロード・印刷・コピーの禁止も適用できる。スキルの利用自体をオフにすると、ユーザーは既存のスキルも使えなくなる。設定の反映には最大24時間かかる([Turn Gemini skill sharing on or off](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/turn-skill-sharing-on-or-off)、[Allow people to use skills in Studio and Gemini in Workspace](https://knowledge.workspace.google.com/admin/studio/turn-skills-on-or-off?hl=en)、[Turn Gem sharing on or off](https://knowledge.workspace.google.com/admin/gemini/turn-gem-sharing-on-or-off))。管理コンソールの表示は英語名で記載しており、日本語表示では名称が異なる場合がある。

### Workspaceで当面Gemを使う場合の手順(2026年12月時点)

Workspaceアカウントでは、Gemは2026年11月17日に**設定パネルへ移動**した。公式ヘルプの手順は次のとおり([Gemini Apps Help: Tips for creating custom Gems](https://support.google.com/gemini/answer/15235603?hl=en)、[Use Gems in Gemini Apps](https://support.google.com/gemini/answer/15146780?hl=en))。

1. gemini.google.com を開き、画面下部の「設定(Settings)」→「Gem(Gems)」を開く(自分のGemは「マイGem(My Gems)」に並ぶ)
2. 「新しいGem(New Gem)」を選び、名前と指示を書く。指示はペルソナ(役割・口調)・タスク・コンテキスト(背景)・フォーマット(出力形式)の4要素で書くとよい
3. 必要なら「ナレッジ」の「ファイルを追加」から端末またはGoogleドライブのファイルを追加する。**ドライブのファイルを使うには、Geminiの履歴(History)がオンで、Google WorkspaceがGeminiアプリに接続されている必要がある**
4. 右側のプレビューで試し、「保存」をクリック(プレビューだけでは保存されない)

作成したGemはGeminiモバイルアプリやWorkspaceのサイドパネル、Googleドライブの「Ask Gemini」画面(drive.google.com右上の「Ask Gemini」→全画面表示のメニューから「Gems」)からも呼び出せる([Google Drive Help: Use Gems with Gemini in Google Drive](https://support.google.com/drive/answer/16684485?hl=en))。ただし2027年3月以降は使えなくなるため、**新しく作るならスキルで作る**のが基本である。Gem共有の仕様(特定ユーザーへの閲覧者/編集者での共有、有効期限の設定、組織内共有、共有を取り消すと相手のドライブからも消えること)は、公式ヘルプ[Share a Gem from Gemini Apps](https://support.google.com/gemini/answer/16504957?hl=en)を参照。

### 他ツールとの対応関係(2026年12月時点)

GeminiだけでなくChatGPTも、カスタムボット型の機能を「スキル(SKILL.md)を中核にした新形式」に置き換えつつある。各ツールの詳細比較は[カスタムAI機能の比較と使い分け(ChatGPT・Gemini・Microsoft 365 Copilot・Claude)](custom-ai-tools-comparison.md)を参照。

| 項目 | Gemini | ChatGPT | Claude | Microsoft 365 Copilot |
|---|---|---|---|---|
| 旧来のカスタムボット機能 | Gem(個人は2026年12月17日に削除、Workspaceは2027年3月以降に終了) | GPTs(2026年12月11日に退役予定と公式FAQに記載) | Projects | エージェント ビルダー |
| 後継・現行の仕組み | スキル(`SKILL.md`形式) | プラグイン(スキル+MCPサーバーを束ねる) | Projects/Skills | エージェント ビルダー/Copilot Studio |
| 設定場所 | gemini.google.com サイドバー「カスタマイズ」→「スキル」 | [GPTsの作り方と公開設定](gpts-creation-basics.md)を参照 | [Claudeの「プロジェクト」機能の基本](claude-projects-basics.md)を参照 | [Copilot Studioによるカスタムエージェント作成の基本](copilot-agent-builder-basics.md)を参照 |

(ChatGPTの出典: [OpenAI Help Center: Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq))

## 注意点・よくある誤解

- **「Gemは10月20日に終わる」は古いリーク情報**: 2026年8月に報じられた日付で、公式の日程は個人アカウントが11月17日(読み取り専用)・12月17日(削除)、Workspaceは2027年3月以降である。ネット上には古い日付のまま止まった記事が多い
- **「スキルはGoogle AI Pro/Ultra限定」も古い情報**: スキルがエージェント機能(旧Spark)の中にしかなかった時期の話。2026年12月時点の公式ヘルプは、利用条件として有料プランを挙げていない(18歳以上・個人のGoogleアカウント)
- **自動移行を過信しない**: 100MB超のGemは大きいファイルから外され、旧Office形式・音声・動画・圧縮ファイルは移行されない。さらにスキルはCanvas・Deep Research・動画作成・音楽作成・ガイド付き学習などに未対応のため、Gemと同じ使い方ができないケースがある。重要な業務で使っていたものは、**必ず同じ入力で出力を比べてから**本番に戻す
- **説明文が空のままだと、スキルは「自動では効かない」**: Geminiは名前と説明だけを見て適用を判断する。旧Gemの名前を引き継いだだけのスキルは、説明を書き足さないと自動適用されにくい。逆に説明が広すぎると、関係ない会話にまで割り込むので「Use when…」で場面を絞る
- **Geminiアプリのスキル と Workspaceのスキル は別物として管理される**: 同期しないため、社内で配る標準スキルはどちらで作るかを決めておく
- **共有するとファイルの中身も相手に見える**: スキルの共有はドライブ経由で、ドライブの外部共有設定がそのまま効く。社外秘の資料を含むスキルは共有範囲を絞るか、管理者側でスキル共有やドライブの外部共有を制限する
- **履歴(History)設定との関係**: Gemのナレッジにドライブのファイルを使うには、Geminiの履歴がオンである必要がある(公式ヘルプ)。Geminiでは2026年11月16日に「チャット履歴を残す設定」と「AIモデルの学習への利用」を分けて管理できる設定変更が発表されており、学習に使われたくない場合でも履歴はオンのまま学習だけを止める、という選び方ができるようになった([Google公式ブログ](https://blog.google/innovation-and-ai/products/gemini-app/updated-controls/))。詳細は[Gemini・Claude・Copilotの初期設定とデータ利用オプトアウト比較](../part03-ai-chat-tools/ai-chat-tools-privacy-and-setup-comparison.md)を参照
- **指示文の原本はGemini外にも置く**: Gem→スキルのように仕組みごと置き換わる変更は今後も起こりうる。スキルの名前・説明・指示は、Googleドキュメントなどにも原本を保管しておくと、別ツール(Claude・ChatGPTのスキル)への持ち出しも容易になる

## 最初の一歩

Geminiを開いて「カスタマイズ」→「スキル」を表示し、旧Gemから移行されたスキル(Workspaceの人は、よく使うGem)を1つ選んで、説明文を「何をするか1〜2文+Use when…」の形に書き直してみる。書き直したら、新しいチャットで「/」から呼び出して、以前と同じ出力になるか確かめる。

## 関連トピック

- [Google Geminiの基本](../part03-ai-chat-tools/google-gemini-basics.md)
- [Gemini Task(旧Gemini Spark)の基本](../part03-ai-chat-tools/gemini-spark-basics.md)
- [AIエージェントのSkills(スキル)機能とは何か](../part11-ai-agents/claude-skills-and-agent-skills-basics.md)
- [カスタムAI機能の比較と使い分け(ChatGPT・Gemini・Microsoft 365 Copilot・Claude)](custom-ai-tools-comparison.md)
- [GPTsの作り方と公開設定](gpts-creation-basics.md)
- [Claude(Anthropic)の「プロジェクト」機能の基本](claude-projects-basics.md)
- [カスタムAIの基礎(共通設計原則)](custom-ai-design-principles.md)
- [Gem・Claude Projects・Copilotエージェントのプロンプトインジェクション対策](custom-ai-cross-tool-prompt-injection-defense.md)

## 更新履歴

### 2026-12-19: Gemのスキルへの移行(個人は2026年12月17日に削除)を反映して全面改訂
- **内容**: 2026年8月時点で「未確定の報道」としていたGem終了について、Googleが2026年9月末に公式発表した移行日程(個人アカウント: 11月17日に読み取り専用化・12月17日に削除、Workspace: 2027年3月1日以降、教育機関: 2027年6月1日以降)に差し替え。後継「スキル」の仕組み(「/」「@」での呼び出し・自動適用・複数併用・同時有効100個・ファイル合計100MB・SKILL.md互換・Canvas/Deep Research等への未対応)、作成手順(カスタマイズ→スキル)、自動移行で外れるファイルの点検手順、説明文の書き方、共有と管理コンソール設定を追加。テンプレート例をスキル形式に書き直し。Opal・Gems by Google Labsの2026年11月17日終了、Workspaceで当面Gemを使う場合の手順(設定パネルへの移動)、履歴と学習設定の分離(2026年11月16日発表)を反映。公式ヘルプで再確認できなかったGemのファイル上限(10個・100MB/ファイル)、プラン別料金・モデル名の記述、「保存済み情報」との比較表は削除(モデル・料金は[Google Geminiの基本](../part03-ai-chat-tools/google-gemini-basics.md)に一本化)
- **出典**: [Gemini Apps Help: About the transition from Gems to skills](https://support.google.com/gemini/answer/18560919?hl=en)、[Gemini アプリ ヘルプ: Gem からスキルへの移行について](https://support.google.com/gemini/answer/18560919?hl=ja)、[Gemini Apps Help: Create & manage skills for Gemini Apps](https://support.google.com/gemini/answer/17094296?hl=en)、[Gemini アプリ ヘルプ: Gemini アプリ向けのスキルを作成して管理する](https://support.google.com/gemini/answer/17094296?hl=ja)、[Gemini Apps Help: Write effective skills for Gemini Apps](https://support.google.com/gemini/answer/17102773?hl=en)、[Google Workspace Updates: Introducing skills in the Gemini app and Workspace, plus what's next for Gems](https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html)、[Google for Developers: Opal FAQ](https://developers.google.com/opal/faq)、[Gemini Apps Help: Tips for creating custom Gems](https://support.google.com/gemini/answer/15235603?hl=en)、[Gemini Apps Help: Use Gems in Gemini Apps](https://support.google.com/gemini/answer/15146780?hl=en)、[Gemini Apps Help: Share a Gem from Gemini Apps](https://support.google.com/gemini/answer/16504957?hl=en)、[Google Drive Help: Use Gems with Gemini in Google Drive](https://support.google.com/drive/answer/16684485?hl=en)、[Google Workspace Admin Help: Turn Gemini skill sharing on or off](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/turn-skill-sharing-on-or-off)、[Google Workspace Admin Help: Allow people to use skills in Studio and Gemini in Workspace](https://knowledge.workspace.google.com/admin/studio/turn-skills-on-or-off?hl=en)、[Google Workspace Admin Help: Turn Gem sharing on or off](https://knowledge.workspace.google.com/admin/gemini/turn-gem-sharing-on-or-off)、[Google公式ブログ: We're updating controls in the Gemini app](https://blog.google/innovation-and-ai/products/gemini-app/updated-controls/)、[9to5Google: Google details Gems to skills migration, including free access](https://9to5google.com/2026/09/30/gemini-skills-free/)、[TechCrunch: Google is killing off Gemini's Gems in favor of 'skills'](https://techcrunch.com/2026/09/28/google-is-killing-off-geminis-gems-in-favor-of-skills/)、[Android Authority: Google might spare you from starting Spark Skills from scratch](https://www.androidauthority.com/google-gemini-gems-spark-skills-apk-teardown-3709228/)、[OpenAI Help Center: Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)

### 2026-08-20: Gem終了報道・Opal版Gem・料金プラン再編を反映し最新化・増強
- **内容**: 2026年8月上旬に複数の海外メディアが報じた「Gemを2026年10月20日に終了し、Gemini Spark内の『Skills』へ移行させる」という未確認情報(Google公式発表はまだない)を、リスクと対処法(指示文の外部保管)込みで追記。2025年12月に追加されたOpalベースの「Gems from Google Labs」(ミニアプリ生成機能)を本ページのGemと混同しないよう仕組み・使い分け表に追記。2026年5月のGoogle I/Oで有料プランが「Google AI Plus($4.99)/Pro($19.99)/Ultra(標準$99.99・上位$199.99)」に再編されたことと、Gemで使えるモデルがGemini 3.6 Flash(無料)・Gemini 3.1 Pro・Gemini 3.7 Flash(2026年8月13日公開、有料)に更新されたことを反映
- **出典**: [TestingCatalog: Google may retire Gems in October, forcing migration to Skills](https://www.testingcatalog.com/google-may-retire-gems-in-october-forcing-migration-to-skills/)、[Android Authority: Google could retire a free Gemini feature in favor of a paid one](https://www.androidauthority.com/google-retire-gemini-gems-leak-3696240/)、[9to5Google: Gemini Spark rolling out to Google AI Pro users in the US](https://9to5google.com/2026/07/23/gemini-spark-google-ai-pro-us/)、[9to5Google: What Gemini features you get with Google AI Plus, Pro, & Ultra](https://9to5google.com/2026/05/25/google-ai-plus-pro-ultra-gemini-features/)、[Google公式ヘルプ: Create & manage AI mini-apps or custom workflows as Gems from Google Labs](https://support.google.com/gemini/answer/16802014?hl=en)、[Google公式ブログ: Build interactive mini apps with Opal in the Gemini app](https://blog.google/innovation-and-ai/models-and-research/google-labs/mini-apps-opal-gemini-app-experiment/)

### 2026-07-23: モデル・利用上限・Personal Intelligence改称などを最新化
- **内容**: 無料プランのデフォルトモデルがGemini 3.6 Flash(2026年7月21日公開)へ更新されたこと、2026年5月からGeminiアプリ全体の利用上限が「コンピュート使用量+5時間ごと/週次リセット」方式に変わりGemの利用にも影響すること、「保存済み情報」を含む個人設定エリアが2026年1月に「Personal Intelligence」へ改称されたこと、Google DriveのAsk Gemini画面からGemを直接呼び出せるようになったこと(2026年4月GA)、Claude Projectsが2026年2月以降無料プランでも最大5件まで作成可能になったことを反映し、他ツール対応表・注意点を更新
- **出典**: [Google公式ブログ: Introducing Gemini 3.6 Flash, 3.5 Flash-Lite, and 3.5 Flash Cyber](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/)、[9to5Google: Google launches Gemini 3.6 Flash and 3.5 Flash-Lite](https://9to5google.com/2026/07/21/gemini-3-6-flash-launch/)、[9to5Google: Gemini app now has compute-based usage limits](https://9to5google.com/2026/05/19/google-ai-ultra-100/)、[9to5Google: Google adjusts Gemini's new usage limits in response to complaints](https://9to5google.com/2026/05/28/gemini-new-usage-limits/)、[Google公式ヘルプ: Connect your Google apps to personalize your Gemini experience](https://support.google.com/gemini/answer/16598406?hl=en)、[Google公式ヘルプ: Use Gems with Gemini in Google Drive](https://support.google.com/drive/answer/16684485?hl=en)、[Google Workspace Updates: Ask Gemini in Drive now generally available](https://workspaceupdates.googleblog.com/2026/04/ask-gemini-in-drive-now-generally-available.html)、[Google公式ヘルプ: Tips for creating custom Gems](https://support.google.com/gemini/answer/15235603?hl=en)、[Google公式ヘルプ: Share a Gem from Gemini Apps](https://support.google.com/gemini/answer/16504957?hl=en)

### 2026-07-06: 初版執筆
- **内容**: Gemの定義・作成手順(Gemマネージャーでの操作)、保存済み情報(Saved info)との違い、無料/有料プランでの利用可否(2026年7月時点でもGemini 2.5 Flashベースの無料プランでGemの作成・利用が可能なことをWeb検索で再確認)、ナレッジファイルの上限(最大10個・100MB)、共有機能(2025年9月〜、Google Driveと同じ権限管理に基づく個別ユーザー単位の共有期限設定を追加)、GPTs/Claude Projects/Microsoft 365 Copilotエージェントビルダーとの対応表、議事録要約・メール文面チェックのGem指示文テンプレートを整理
- **出典**: [Google公式ブログ: Gemini app updates: Deep Research, connected apps, personalization](https://blog.google/products/gemini/new-gemini-app-features-march-2025/)、[9to5Google: Free Gemini users can now access Gems on Android, iOS](https://9to5google.com/2025/03/25/gemini-gems-free-mobile/)、[Google公式ヘルプ: Gemini アプリでファイルをアップロードして分析する](https://support.google.com/gemini/answer/14903178?hl=ja)、[Google公式ヘルプ: Gemini アプリで Gem を共有する](https://support.google.com/gemini/answer/16504957?hl=ja)、[Google公式ヘルプ: Gem の共有を有効または無効にする(管理者向け)](https://support.google.com/a/answer/16460551?hl=ja)、[Microsoft Learn: Microsoft 365 Copilotでエージェント ビルダーを使用してエージェントをビルドする](https://learn.microsoft.com/ja-jp/microsoft-365/copilot/extensibility/agent-builder-build-agents)、[GEO Toolbox: Gemini Gems: What They Are and How to Build One (2026)](https://geotoolbox.ai/blog/gemini-gems)、[TSクラウド: Geminiの Gem 共有方法。ビジネス活用事例と注意点を解説](https://googleworkspace.tscloud.co.jp/gemini/gem-sharing)
