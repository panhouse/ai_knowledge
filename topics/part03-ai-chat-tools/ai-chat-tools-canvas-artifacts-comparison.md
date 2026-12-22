---
title: "主要AIチャットツールのCanvas/Artifacts機能比較(ChatGPT・Gemini・Claude・Copilot)"
part: 3
chapter: 第4章 生成・分析の主要機能
tags: [Canvas, Artifacts, ChatGPT, Gemini, Claude, Copilot, ツール比較, 文書作成, コーディング, 共同編集]
created: 2026-07-07
updated: 2026-12-22
---

# 主要AIチャットツールのCanvas/Artifacts機能比較(ChatGPT・Gemini・Claude・Copilot)

## これは何か

ChatGPT・Gemini・Claude・Microsoft Copilotはいずれも、通常のチャットの流れとは別に「文書・コード・簡易アプリなどの成果物」を専用の編集画面で育てる機能を備えている。名称も体験もツールごとに異なり(Claudeは「Artifacts」、Geminiは「Canvas」、Copilotは「Pages」)、「どのツールならチームで共同編集できるか」「どのツールならOfficeファイルにそのまま書き出せるか」を知らずに使うと、せっかく作った成果物を活用しきれないまま終わってしまう。加えてこの分野は変化が速く、**ChatGPTの独立パネル型Canvasは2026年5月に主力モデルから廃止され、チャット内蔵の「ライティングブロック/コードブロック」に置き換わった**。本ページは現行の4ツールを横並びで比較し、目的別にどれを選ぶべきかの判断材料をまとめる。

## 仕組み・背景

4ツールとも「チャットの応答を、後から参照・再編集しやすい形に切り出して保持する」という発想は共通しているが、切り出す対象と体験の作り込み方には次のような違いがある。

- **ChatGPT(旧Canvas→ライティング/コードブロックへ移行、2024年10月公開〜2026年5月廃止)**: 長文やコードを画面右側の別パネルに表示し、範囲をハイライトして「ここだけ直して」と頼むと、その部分だけが書き換わる機能として2024年に登場した。しかし2026年5月28日、OpenAIはGPT-5.5 Instant/Thinkingへのモデル更新に合わせてCanvasパネルを廃止し、同じ役割をチャット内に直接表示される「ライティングブロック」「コードブロック」に統合した。スマホ・タブレット・Web・デスクトップで表示が揃わない独立パネルの保守負担を減らすことが理由とされる。代表的なレガシーモデルだったo3も2026年8月26日にChatGPTから廃止された。有償プランではレガシーモデル経由で期間限定でCanvasが残るとする解説もあるが、OpenAIは終了日を示しておらず、実務上は「後継のブロック機能を前提に考える」段階にある。2026年12月時点のヘルプでは、ライティングブロックは文字を選択して「変更を依頼(Ask for changes)」で部分修正でき、広く編集したいときは「エディタを開く(Open editor)」で拡大表示できる。ダウンロード・メールアプリで開く・ページとして保存・ライブラリに追加といった操作も、プラン・端末・ワークスペース設定によって表示される。コードブロックは全画面表示、コードとプレビューの切り替え、対応するPythonの実行ができる
- **Claude Artifacts**(2024年6月公開、以降大幅拡張): 会話の横に成果物を開いて作り、すべて「Artifacts」タブ(`claude.ai/artifacts`)に保存する。当初はコードやWebページのプレビューが中心だったが、2026年後半に**用途別のテンプレート**(Docs・Slides・Design・Sheets・Whiteboards・Data・Motionなど)がそろい、文書・表計算・ホワイトボードまで1か所で作れるようになった。12月17日にはSheets(表計算)とWhiteboards(共同ボード)が無料プランを含む全プラン向けに、Motion(アニメーション)がTeam・Enterprise向けに正式提供となった。成果物からClaudeを呼び出す、データを保存する、GoogleカレンダーやSlackなどの連携アプリを読み書きする、といった「小さな業務アプリ」としての使い方もできる。Claude Codeを使えるプランなら、Claude Codeからも公開できる。なお、2026年9月16日より前にチャットで作った旧方式のArtifactは引き続き使えるが、新規作成はできない
- **Gemini Canvas**(2024年12月公開、Gemini 3世代のモデルで動作): 文書・コードに加えて、簡易アプリ・ゲーム・インフォグラフィック・スライドのプロトタイピングまで幅広く対応し、作成した内容をGoogleドキュメント・スプレッドシート・Colabノートブックへそのまま送れる、Google Workspaceとの連携が特徴。2026年に入り、Google検索の「AIモード」内でもCanvasが使えるようになったほか、Google Classroomへの共有ボタンが追加されるなど、教育・検索領域への展開も進んでいる
- **Microsoft Copilot Pages**(2025年1月公開): チャットの回答を「Pagesで編集」ボタン一つでブロック単位の編集可能なページに変換する機能。ページはOneDrive上にLoopファイルとして自動保存され、リンク共有で複数人が同時に共同編集できる、コメント・@メンション・PowerPoint生成などチーム作業への統合が特徴。2026年4月には、社内データ(Work IQ)をもとにダッシュボード・レポートなどの対話型ビジュアルや簡易アプリをPagesの中で生成できるようになり、5月からはCopilot Notebooksのチャットで「ここをこう直して」と頼むだけでPagesを作成・編集できる機能も順次展開された。なお、これとは別に、消費者向けCopilotをサイドバーから「常駐するワークスペース」へ拡張する新機能「Copilot Canvas」が2026年6月のMicrosoft Build 2026で公開デモされた。ファイル・画像・コードスニペット・Webウィジェットをドロップして扱える点や、外部アプリのプラグインマーケットプレイスと組み合わせる構想が示されているが、これは本ページで扱う文書共同編集ツール「Pages」とは別の取り組みであり、業務での文書作成・共同編集に使うのは引き続きPagesである

つまり、Geminiは「パネルの中で試作してGoogle Workspaceへ渡す」設計、Claudeは「用途別のテンプレートで成果物を作り分け、1か所にためて共有する」設計、Copilotは「作った成果物をチームで共有・共同編集する」ことに寄せた設計であるのに対し、ChatGPTは独立パネルという体験自体をやめてチャットに溶け込ませる方向へ舵を切った、というのが2026年12月時点での4ツールの大まかな性格の違いである。

## 使いどころ・使い分け

### 4ツールの横並び比較表(2026年12月時点)

| | ChatGPT(旧Canvas→ライティング/コードブロック) | Google Gemini(Canvas) | Claude(Artifacts) | Microsoft Copilot(Pages) |
|---|---|---|---|---|
| 表示位置 | チャット内に直接展開する「ライティングブロック/コードブロック」(独立パネル型Canvasは主力モデルで廃止済み) | チャット右側の別パネル | チャット右側の別パネル | Copilot Chatとは別のページ(ブロック単位のドキュメント) |
| 起動方法 | 長文・コードを含む回答を生成すると自動でブロック表示される。広く編集したいときは「エディタを開く」で拡大 | 「ファイルを追加(Add files)」のメニューから「Canvas」を選ぶ | チャットで「〇〇の表を作って」のように頼む、または「Artifacts」タブでテンプレートを選ぶ | 回答の下に出る「Pagesで編集」ボタンをクリック |
| 得意なコンテンツ | 長文・レポートのインライン編集、コードの実行と、HTML・React・SVG・Mermaid・グラフのプレビュー | 文書・コードに加え簡易アプリ・ゲーム・インフォグラフィック・スライドの試作 | 文書・スライド・デザイン・表計算・ホワイトボードに加え、AI呼び出しや外部サービス連携を組み込んだ小さなアプリ | 複数のチャット回答を1つの資料にまとめる、チームでの共同編集 |
| 編集方法 | ブロック内を直接編集、範囲を選択して「変更を依頼」、AIへの再指示で書き換え | プロンプトで指示、生成後にブロック単位で手直し | AIへの再指示に加え、文書・シート・ボードは自分でも直接編集できる | ブロックをドラッグで並べ替え、テキストを直接編集、「提案された編集」でAIレビューも可能 |
| 保存・バージョン管理 | 編集内容は会話と一緒に自動保存され、元に戻す/やり直しが可能。ヘルプに版履歴の記載はない | 生成物をGoogleドキュメント/スプレッドシート/Colabへ書き出して保存 | 「Artifacts」タブに自動保存され、どの会話からでも開ける。既定は自分だけの非公開 | OneDriveにLoopファイルとして自動保存(会話から独立して残る)。過去バージョンへの復元も可能 |
| 共同編集・共有 | ブロック単体の共有リンクはなし(会話の共有、書き出しで対応) | 共有リンク(`g.co/gemini/share`)の発行、またはGoogleドキュメント等に送った先で共同編集 | 「共有(Share)」で相手を指定。編集権限を渡すと共同編集できる。リンクを知る全員に開く設定もあり、Sheetsの場合はClaudeにサインインした人の閲覧のみ。Freeではホワイトボードを共有できない | リンク共有で複数人が同時にリアルタイム共同編集可能。コメント・@メンションにも対応 |
| エクスポート先 | コピー、ダウンロード、メールアプリで開く、ページとして保存、ライブラリに追加(いずれも表示される場合) | Googleドキュメント・Googleスライド・PDF・Google Colab | 文書: Word・PDF・Markdown・Googleドキュメント / スライド: PowerPoint・PDF・Googleスライド / シート: .xlsx・CSV / ボード: PNG | Word/PowerPoint形式での書き出し、Teams/Outlookでの共有 |
| 対応プラン(2026年12月時点) | 全プランで利用可。使える操作はプラン・端末・ワークスペース設定によって異なる(旧Canvasのレガシーアクセスは有償プランのみ・期間限定とされ、終了日は未公表) | 全ユーザーが利用可能(無料プラン含む)。有償のAI Plus/AI Pro/AI Ultraではより高性能なモデル・大きなコンテキストで利用可 | Docs・Slides・Design・Sheets・Whiteboardsは全プラン(SheetsとWhiteboardsは順次展開)。Dataと連携アプリの読み書きはPro以上、MotionはTeam・Enterprise | Microsoft 365 Copilot(Business/Enterprise等の有償ライセンス)が前提。無料の個人向けCopilotでの提供範囲は変更されることがあるため利用前に要確認 |

### 判断基準

| やりたいこと | 向いているツール |
|---|---|
| 長文の提案書・報告書を、ChatGPTのチャットの流れの中でインラインに仕上げたい | ChatGPT(ライティングブロック) |
| 文書・スライド・表計算・ホワイトボードを1つの会話から作り分け、WordやExcel形式で書き出したい。外部サービスと連携する小さなアプリまで作りたい | Claude Artifacts |
| Excelのマクロ・VBA・Power Queryが必要な表を作りたい | どのCanvas系機能も不向き。Excel本体(CopilotやClaudeのExcel向け機能)を使う |
| ドキュメントだけでなく簡易アプリ・インフォグラフィック・スライドまで試作し、Googleドキュメント/スプレッドシートに引き継ぎたい | Gemini Canvas |
| 複数人のチームで、AIとのやり取りから生まれた内容を1つの資料に育てて共同編集し、最終的にWord/PowerPointにしたい | Microsoft Copilot Pages |

判断の目安は「すでに使っているエコシステム」と「成果物をどこに持って行きたいか」。Google WorkspaceやMicrosoft 365など既存の業務基盤に成果物を持ち出したいならGemini/Copilot、チャットの中だけで完結する試作・レビューならChatGPT、文書から表計算まで1か所で作り分けたいならClaudeが手早い。なお「独立したパネルでじっくり編集したい」という用途は、現時点ではGemini CanvasかClaude Artifactsの2択になっている点に注意(ChatGPTは廃止、Copilot Pagesは別ページ遷移が前提)。

## 実務での使い方

### 起動方法(画面の場所)

- **ChatGPT**: 通常のチャットで長文・コードの生成を依頼するだけで、回答内に「ライティングブロック」「コードブロック」として表示される。部分的に直したいときは、ブロック内の文字を選択して「変更を依頼」を押し、直したい内容を入力する。広い画面で編集したいときはブロックの「エディタを開く」を選ぶ。以前のような「+」ボタンからのCanvas起動は2026年5月のGPT-5.5更新以降の主力モデルでは廃止済みで、レガシーモデル経由のCanvasも終了日未公表の期間限定扱いのため、長期利用は前提にしない
- **Gemini**: gemini.google.comで「ファイルを追加(Add files)」を開き、「Canvas」を選んでから指示を送る。書き出しと共有は、Canvas右上の「共有とエクスポート(Share & export)」から行う。共有リンクは、モバイルアプリではなくブラウザで開く
- **Claude**: 通常のチャットで「〇〇の管理表を作って」「ホワイトボードに整理して」のように頼むか、「Artifacts」タブで「Sheets」「Whiteboard」などのタイルを選ぶ。作れないときは、「設定→Capabilities」の「コード実行とファイル作成(Create and edit files)」がオンかを確認する(Team・Enterpriseは「組織設定→Capabilities」)
- **Microsoft Copilot**: Copilot Chatで回答を受け取った後、回答下に表示される「Pagesで編集」ボタンをクリックすると、その内容がページ化される。ページはブロック単位で編集でき、上部の共有アイコンからリンクを発行してチームメンバーに送れる

### コピペで使える実例(チームでの資料共同編集を想定・Copilot Pages)

```
新製品の社内向け説明資料のたたき台を作成してください。
・対象読者: 営業部門
・含める項目: 製品概要、想定価格帯、競合との違い、FAQ(3問程度)
・分量: A4 1〜2枚相当

作成後、この内容をPagesで編集できる形にしてください。
```

Pages化した後は、上部の共有アイコンからリンクを発行し、チームメンバーに「このページに直接書き込んで」と伝えると、各自がブロック単位で追記・修正できる。

### コピペで使える実例(共同編集できる管理表・Claude Sheets)

```
展示会の準備を管理するシートを作ってください。
・タブ1「タスク」: 作業名、担当者、期限、状態(未着手/進行中/完了のプルダウン)
・タブ2「予算」: 費目、予算額、実績額、差額(数式で自動計算)
・期限を過ぎて完了していない作業は、行の色を変えてください
最初の行には、記入例を1件ずつ入れてください。
```

できたシートは既定で自分だけに見える。右上の「共有(Share)」で相手を招待し、一緒に直すなら編集権限を渡す。Excelで使いたいときは.xlsxで書き出す。

### コピペで使える実例(動くプロトタイプの確認・ChatGPT / Claude共通)

```
入力した2つの数値の税込み価格を計算する、シンプルなReactの
電卓アプリを作ってください。動作するプレビューも見せてください。
```

## 注意点・よくある誤解

- **「同じ機能」ではなく「重心も存続状況も違う機能」**: 見た目が似ていても、Geminiは試作してGoogle Workspaceに渡す設計、Claudeは文書から表計算まで1か所で作り分ける設計、Copilotは資料をチームで育てる設計、ChatGPTはパネル自体を廃止してチャットに溶け込ませる方向、と2026年時点で方向性が分かれている。「Canvas系の機能ならどれも同じ」と考えて選ぶと、共同編集やエクスポート先、そもそも独立パネルの有無で期待した結果にならないことがある
- **ChatGPT Canvasは実質的に廃止済み**: 2026年5月28日のGPT-5.5更新でCanvasパネルは主力モデルから削除され、チャット内蔵の「ライティングブロック/コードブロック」に置き換わった。o3も2026年8月26日にChatGPTから廃止されており、レガシーモデル経由のCanvasは終了日の示されない期間限定扱い。ヘルプには版履歴の記載がないため、重要な文書は「ページとして保存」やダウンロードで会話の外にも残しておく。過去にCanvasの使い方を案内した資料・社内マニュアルがあれば、この移行を踏まえて更新が必要
- **共有の範囲は成果物ごとに確認する(Claude・Gemini)**: ClaudeのArtifactは既定で非公開だが、社外の人をメールで招待したり、リンクを知る人に開いたりできる(Team・Enterpriseのホワイトボードへの社外招待は、管理者が「組織設定→Artifacts」で許可した場合のみ)。GeminiのCanvasで作ったアプリは、公開リンクを知っている人が、そのアプリに紐づくデータを閲覧・編集できる。社外秘を含むものはリンク共有を使わない
- **ClaudeのSheets・Whiteboards・Motionは、Enterpriseで2027年1月6日に既定オンになる**: 管理者が設定を保存していない組織が対象(ゼロデータ保持や自社管理の暗号鍵を使う組織などは除く)。方針が決まっていない場合は、その前に「組織設定→Artifacts」でオン・オフを保存しておく
- **Claude SheetsはExcelの完全な代わりではない**: マクロ・VBA・Power Query・DAX・印刷レイアウトは使えず、PDFへの書き出しもまだない。上限は1シート100万セル
- **AIを呼び出すArtifactは、使った人の利用枠を消費する(Claude)**: 作成者にAPI料金はかからないが、開いて使う人それぞれのプランの上限が減る。Freeの利用者に配ると、すぐ上限に達することがある
- **Copilot Canvas(Build 2026で公開デモ)とPagesを混同しない**: 2026年6月のMicrosoft Build 2026で紹介された「Copilot Canvas」は、消費者向けCopilotをサイドバーから常駐ワークスペースへ拡張する構想であり、本ページで扱う文書共同編集機能の「Copilot Pages」とは別の取り組み。実務で今使えるのはPagesである点に注意する
- **コード実行・プレビューは簡易確認用**: いずれのツールもパネル内・ブロック内のコード実行・プレビューはサンドボックス上の簡易的な動作確認であり、本番相当の環境検証やセキュリティレビューの代わりにはならない
- **業務データを貼る際はプランのデータ利用設定を確認**: これらの機能自体に固有のセキュリティ機能があるわけではなく、通常のチャットと同じデータ取り扱いルールが適用される。社外秘の資料を扱う場合は法人プランの契約内容や、個人プランでのデータ利用オプトアウト設定を事前に確認する

## 最初の一歩

今すでに使っているAIチャットツール1つを選び、直近で作った長めの文章・コードを、そのツールのCanvas/Artifacts/Pages(またはChatGPTならライティングブロック/コードブロック)に切り出してみる。その上で、他のメンバーに共有したりOffice/Googleファイルに書き出したりできるかを実際に試し、自分の業務フローに合うかを確認する。

## 関連トピック

- [ChatGPTのCanvas機能](chatgpt-canvas-feature.md)
- [Google Geminiの基本](google-gemini-basics.md)
- [Claude(Anthropic)の基本](claude-basics.md)
- [Microsoft Copilotの基本](microsoft-copilot-basics.md)
- [Claude(Anthropic)の「プロジェクト」機能の基本](../part06-custom-ai/claude-projects-basics.md)

## 更新履歴

### 2026-12-22: Claudeのテンプレート型Artifacts(Sheets・Whiteboards・Motion)を反映し、比較表を更新
- **内容**: 2026年12月17日に正式提供となったSheets・Whiteboards・Motionを中心にClaudeの説明・対応プラン・書き出し先・共有方法を書き換え。旧方式のArtifact(公開・埋め込み・版管理)の説明を現行に差し替え、Geminiの起動方法と共有リンク、ChatGPTのプレビュー対応を公式ヘルプに合わせて更新。Claude Sheetsのコピペ例を追加
- **出典**: [Claude Sheets is generally available(Claude Changelog)](https://claude.com/changelog/claude-sheets-is-generally-available) / [Claude Whiteboards is now generally available](https://claude.com/changelog/claude-whiteboards-is-now-generally-available) / [Claude Motion is now generally available](https://claude.com/changelog/claude-motion-is-now-generally-available) / [Claude Sheetsヘルプ](https://support.claude.com/en/articles/18324300) / [Get started with Claude Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) / [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) / [Working with writing blocks and code blocks in ChatGPT](https://help.openai.com/en/articles/20001246-working-with-writing-blocks-and-code-blocks-in-chatgpt) / [Canvasヘルプ(Gemini)](https://support.google.com/gemini/answer/16047321)

### 2026-12-08: 2026年12月時点の各ツールの状況に合わせて最新化
- **内容**: ChatGPTのライティング/コードブロックの現行操作(「変更を依頼」「エディタを開く」、ダウンロード・ページとして保存などの書き出し、コードブロックの全画面・プレビュー・Python実行)とo3のChatGPT廃止(2026年8月26日)を反映し、版履歴の記述を訂正。ClaudeはClaude CodeからのArtifact公開(2026年6月18日、Team/Enterprise向けベータ、組織内限定・版履歴・ギャラリー)、Copilot PagesはWork IQによる対話型ビジュアル・アプリ生成(2026年4月)とNotebooksのチャットからのPages作成・編集(2026年5月展開)を追記し、比較表・起動方法・注意点を更新
- **出典**: [Working with writing blocks and code blocks in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001246-working-with-writing-blocks-and-code-blocks-in-chatgpt)、[Model Release Notes | OpenAI Help Center](https://help.openai.com/en/articles/9624314-model-release-notes)、[OpenAI gives GPT-5.5 Instant a readability upgrade while phasing out two older models | The Decoder](https://the-decoder.com/openai-gives-gpt-5-5-instant-a-readability-upgrade-while-phasing-out-two-older-models/)、[What happened to ChatGPT canvas? | ColdIQ](https://coldiq.com/university/chatgpt/chatgpt-canvas)、[Claude Code now supports artifacts | Claude](https://claude.com/blog/artifacts-in-claude-code)、[What's New in Microsoft 365 Copilot | April 2026 | Microsoft Tech Community](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/what%27s-new-in-microsoft-365-copilot--april-2026/4510935)

### 2026-08-05: 各ツールの最新状況に合わせて全面改訂
- **内容**: ChatGPTの独立パネル型Canvasが2026年5月28日のGPT-5.5更新で廃止され、チャット内蔵の「ライティングブロック/コードブロック」に統合されたことを反映。Claude Artifactsの永続ストレージ・AIパワードArtifacts・MCP連携・Live Artifacts(2026年4月)などプラン別の新機能、Gemini CanvasのGoogle検索AIモード・Google Classroom連携、Microsoft Build 2026で公開デモされた「Copilot Canvas」(Pagesとは別物)の位置付けを追記し、比較表・判断基準・注意点を全面的に更新
- **出典**: [OpenAI Drops Canvas From GPT-5.5, Bakes Writing and Coding Into Chat | Krasa.ai](https://www.krasa.ai/news/openai-gpt-5-5-instant-writing-coding-blocks-canvas-removed-may-2026)、[ChatGPT Canvas sunset: key dates, impacts, migration guidance | AI CERTs News](https://www.aicerts.ai/news/chatgpt-canvas-sunset-key-dates-impacts-migration-guidance/)、[Model Release Notes | OpenAI Help Center](https://help.openai.com/en/articles/9624314-model-release-notes)、[Turn ideas into interactive AI-powered apps | Claude by Anthropic](https://claude.com/blog/build-artifacts)、[Are Claude Artifacts Free? Free vs Pro Features (2026) | ShareDuo](https://www.shareduo.com/blog/claude-artifacts-free)、[Use live artifacts in Claude Cowork | Claude Help Center](https://support.claude.com/en/articles/14729249-use-live-artifacts-in-claude-cowork)、[Educators and students can now share Gemini Canvas creations directly to Google Classroom | Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/06/educators-and-students-can-now-share-Gemini-Canvas-creations-directly-to-Google-Classroom.html)、[Gemini's Canvas in AI Mode Available in Google Search in US | AI Business](https://aibusiness.com/generative-ai/gemini-s-canvas-in-ai-mode-available-in-us)、[Microsoft Copilot Is Now a Super App | ChatForest](https://chatforest.com/builders-log/microsoft-copilot-super-app-plugin-marketplace-builder-guide/)

### 2026-07-07: 初版執筆
- **内容**: ChatGPT Canvas・Gemini Canvas・Claude Artifacts・Microsoft Copilot Pagesの4機能を、表示位置・起動方法・得意なコンテンツ・共同編集/共有・エクスポート先・対応プランで横並び比較。目的別の判断基準、画面操作の手順、共同編集とプロトタイプ確認それぞれのコピペ用プロンプト例、Copilot Canvas(Project Firenze)との違いなどの注意点を執筆
- **出典**: [Introducing canvas | OpenAI](https://openai.com/index/introducing-canvas/)、[What is the canvas feature in ChatGPT and how do I use it? | OpenAI Help Center](https://help.openai.com/en/articles/9930697-what-is-the-canvas-feature-in-chatgpt-and-how-do-i-use-it)、[Gemini Canvas — write, code, & create in one space with AI | Google](https://gemini.google/overview/canvas/)、[Canvas でドキュメントやアプリなどを作成する | Gemini アプリ ヘルプ](https://support.google.com/gemini/answer/16047321)、[What are artifacts and how do I use them? | Claude Help Center](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)、[Publish and share artifacts | Claude Help Center](https://support.claude.com/en/articles/9547008-publish-and-share-artifacts)、[Get started with Microsoft 365 Copilot Pages | Microsoft Support](https://support.microsoft.com/en-us/microsoft-365-copilot/get-started-with-microsoft-365-copilot-pages)、[Microsoft Copilot Canvasのリーク報道 | Windows Latest](https://www.windowslatest.com/2026/03/01/microsofts-copilot-canvas-leak-reveals-an-ai-powered-whiteboard-with-image-generation-ai-streaming-and-more/)
