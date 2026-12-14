---
title: Gemini・Claude・Copilotの初期設定とデータ利用オプトアウト比較
part: 3
chapter: 第2章 初期設定とデータ保護
tags: [Gemini, Claude, Copilot, 初期設定, データ利用, オプトアウト, プライバシー, カスタム指示]
created: 2026-07-07
updated: 2026-12-14
---

# Gemini・Claude・Copilotの初期設定とデータ利用オプトアウト比較

## これは何か

ChatGPT以外のAIチャットツール(Gemini・Claude・Microsoft Copilot)にも、「入力した会話をモデルの学習に使わせない」オプトアウト設定と、「毎回の前提を教える」カスタム指示の仕組みがある。ただし呼び方も設定場所も、個人向け・法人向けでの既定値(デフォルト)もツールごとにバラバラで、しかも2026年後半にGeminiとCopilotで仕組みそのものが変わった。ChatGPTの感覚や古い解説記事のまま他ツールを触ると「どこにあるか分からない」「実は学習に使われていた」という事故が起きやすい。本ページは、ChatGPTの詳細を扱った[ChatGPTの初期設定とデータ利用のオプトアウト](chatgpt-initial-setup-and-opt-out.md)・[ChatGPTの初期設定とカスタム指示の書き方](chatgpt-custom-instructions.md)の対になる、Gemini・Claude・Copilot版の設定ガイド兼、4ツール横断の比較表である。

## 仕組み・背景

4ツールに共通するのは、「①学習利用のオプトアウト」「②カスタム指示(自分専用の前提)」「③会話から自動で溜まる記憶」という3層構造がある点である(③の記憶は[主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)](ai-chat-tools-memory-and-context-comparison.md)で詳述)。本ページで扱う①と②について、2026年12月時点の実装は次のように整理できる。

- **Gemini**: 2026年11月16日にGoogleが発表した変更で、以前の「アクティビティを保存(Keep Activity)」が**「履歴(History)」と「学習への利用」の2つの設定に分かれた**。設定名は「Geminiの履歴(Gemini History)」で、その中に「テキストやアップロードを含むチャット コンテンツ」を学習に使うかのチェックボックスがある。これにより「履歴は残したまま学習だけ止める」ことが可能になった。18歳以上の個人アカウントでは、履歴・チャット コンテンツの学習利用ともに既定でオン。音声・Gemini Liveの動画と画面共有は既定で学習に使われない(新設定は数週間かけて世界に順次展開されたため、古い「Keep Activity」画面が残っている場合もある)
- **Claude**: プライバシー設定内に学習利用の個別トグルがある(ヘルプでの表記は「Help improve our AI models」。以前の画面表記は「Help improve Claude」)。2025年10月の規約変更で、個人向け(Free/Pro/Max/Ultra)は「学習に使うかどうかをユーザーが選ぶ」仕組みになっている。学習を許可すると保持期間は最長5年、許可しなければ30日
- **Microsoft Copilot(個人向け)**: 2026年8月18日に提供が始まった新しいCopilotアプリ(Web・デスクトップ・モバイル)では、Microsoftのヘルプが「プロンプト・応答・ファイルの内容は基盤モデルの学習に使われない」と明記しており、オプトアウトのトグル自体がプライバシー設定の一覧から消えている。旧アプリでは「会話アクティビティのトレーニング」が既定オンの独立トグルとして残っている
- **共通する非対称構造**: 「個人向けプランは既定で学習利用オン(要オプトアウト)」「法人・エンタープライズ向けプランは契約上、既定で学習利用オフ(オプトアウト操作が不要、またはトグル自体が表示されない)」という構図はChatGPT・Gemini・Claudeで共通。Copilotは新アプリで個人向けも学習なしに転じた

## 使いどころ・使い分け

| 利用者像 | まず確認すべきこと |
|---|---|
| 個人でGemini/Claudeを無料または個人課金プランで使っている | 学習利用のオプトアウトを必ず自分で確認する(どちらも既定は学習利用オン) |
| 個人のMicrosoftアカウントでCopilotを使っている | 新アプリ(2026年8月18日〜)に更新済みかを確認する。旧アプリのままなら「会話アクティビティのトレーニング」をオフにする |
| 会社のGoogle Workspace / Claude for Work(Team・Enterprise) / Microsoft 365(Entra ID)アカウントで使っている | 契約上すでに学習非利用が既定。それより、個人アカウントを併用していないかを確認する |
| Gemini・Claudeのカスタム指示を初めて使う | 「自分について」「どう応答してほしいか」を書く。GeminiもClaudeも1つの指示欄にまとめる方式 |
| 機密性の高い相談を一度きりでしたい | Geminiは「一時チャット」、Claudeは右上のおばけアイコンから入る「シークレット(Incognito)チャット」、Microsoft 365 Copilotは「一時チャット(Temporary chat)」を使う。いずれも学習には使われないが、**履歴に見えないだけで一定期間は保持される**(Geminiは約2か月、Claudeは30日) |

判断に迷ったら、「学習利用オプトアウト」「履歴の保存」「カスタム指示・記憶」はそれぞれ別スイッチであることを前提に、個別に確認する。片方だけ設定して安心しないことが実務上のポイントになる。

## 実務での使い方

### 1. 4ツール比較表(2026年12月時点)

| ツール | 学習利用の既定(個人向け) | 学習利用の既定(法人向け) | オプトアウトの設定場所 | 学習オフ時・一時チャットの保持 | カスタム指示の設定場所 |
|---|---|---|---|---|---|
| **ChatGPT** | オン(Free/Plus/Proなど個人向け) | オフ(Business/Enterprise/Edu) | プロフィールメニュー→設定→データコントロール→「すべての人のためにモデルを改善する」 | 一時チャットは安全目的で最大30日 | 設定→パーソナライズ→カスタム指示 |
| **Gemini** | オン(18歳以上の個人アカウント) | オフ(Google Workspace。組織外での学習・人間レビューなし) | 設定→「Geminiの履歴」→「テキストやアップロードを含むチャット コンテンツ」のチェックを外す | 履歴オフ・一時チャットとも約2か月保持(Workspaceで履歴オフは最大72時間) | 設定→「パーソナル インテリジェンス」→「Gemini へのカスタム指示」 |
| **Claude** | オン(Free/Pro/Max/Ultra。ユーザーが選択) | オフ(Team/Enterprise/API/Claude Gov/Claude for Education) | 左下の名前→設定→プライバシー→「Help improve our AI models」をオフ | 学習オフで30日、学習オンで最長5年。シークレットチャットは30日 | 左下のイニシャル→設定→「Your Claude」→「Instructions」 |
| **Microsoft Copilot(個人向け)** | 新アプリ(2026年8月18日〜)は基盤モデルの学習に使わない。旧アプリはオン | オフ(Entra IDでサインインした組織アカウント。Enterprise Data Protectionで契約上除外) | 新アプリ: 操作不要。旧アプリ: プロフィールアイコン→プロフィール名→プライバシー→「会話アクティビティのトレーニング」 | 旧アプリの会話履歴は既定18か月保持 | 新アプリ: 設定→パーソナライズ(保存されたメモリ等)。旧アプリ: プロフィールアイコン→プロフィール名→「メモリ」→「パーソナライズと記憶」 |

法人向けの「Microsoft 365 Copilot」「Google Workspace with Gemini」「Claude for Work」の細かな契約条件・料金は、それぞれ[Microsoft Copilotの基本](microsoft-copilot-basics.md)、[Google Geminiの基本](google-gemini-basics.md)、[Claude(Anthropic)の基本](claude-basics.md)を参照。

### 2. Geminiの設定手順

**学習利用のオプトアウト(Geminiの履歴)**

1. パソコンで gemini.google.com を開き、画面下部(左下)の「設定」→「Geminiの履歴」を開く
2. 「テキストやアップロードを含むチャット コンテンツ」のチェックを外して「オフにする」を押す。これで以後のチャット(添付ファイルを含む)は生成AIモデルの学習に使われない。音声を使う人は「音声、Gemini Live の動画と画面共有」も確認する(こちらは既定でオフ)
3. 履歴そのものを残したくない場合は、同じ画面上部の「オン」→「オフにする」または「オフにしてアクティビティを削除」を選ぶ。履歴がオフなら、フィードバックを送らない限り学習にも使われない
4. チェックボックスが選べない場合は、履歴がオフになっている可能性がある(学習の選択肢は履歴オンが前提)
5. 履歴の自動削除期間は既定で18か月。3か月・36か月・無期限に変更できる
6. Google Workspace(仕事用・学校用アカウント)では、履歴の設定は管理者が管理し、本人は変更できない場合がある。組織外への学習利用・人間レビューは契約上行われない。管理者は会話の自動削除を3・18・36か月から選べる(既定18か月)

**注意しておきたい保持の扱い**

- 履歴をオフにしても、以後のチャットは回答・フィードバック処理・安全対策のため約2か月保持される
- 一時チャットも約2か月保持される。学習には使われない
- 人間のレビュアーが確認したチャットは最長3年保持される
- フィードバック(高評価・低評価など)を送った会話は、学習オフでも学習に使われ得る

**カスタム指示(Gemini へのカスタム指示)**

1. gemini.google.com のメニューから設定を開き、「パーソナル インテリジェンス」→「Gemini へのカスタム指示」を選ぶ
2. 「+ 追加」を選び、すべてのチャットに適用したい指示を入力して「送信」する
3. カスタム指示はすべてのユーザーが使える。一方、過去のチャットからの自動的な記憶(メモリ)は、仕事用・学校用・管理対象のアカウントでは使えない(詳細は[主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)](ai-chat-tools-memory-and-context-comparison.md))

コピペで使える記入例(Gemini へのカスタム指示欄に貼る内容):

```
私は中堅の製造業で購買・調達を担当しています。
専門用語は使ってよいですが、法務・会計の専門用語は初出で一言説明してください。
回答は結論を最初の1〜2行でまとめてから、理由を箇条書きで示してください。
断定できない情報は「推測ですが」と明示してください。
```

### 3. Claudeの設定手順

**学習利用のオプトアウト**

1. 左下の自分の名前→「設定」→「プライバシー」を開く(直接 `claude.ai/settings/data-privacy-controls` を開いてもよい)。モバイルアプリも名前→設定→プライバシー
2. 「Help improve our AI models」のトグルをオフにする(画面によっては「Help improve Claude」と表示される)
3. オフにすると、以後の会話に加えて過去の会話も今後の学習には使われなくなる。ただし、すでに進行中の学習や学習済みのモデルに含まれた分は取り消されない。保持期間は30日(学習オンなら最長5年)
4. 個人向けのFree・Pro・Max・Ultra(個人プランで使うClaude Codeを含む)が対象。Team・Enterprise・API・Claude Gov・Claude for Educationは商用規約の扱いで、既定で学習利用の対象外

**一度きりの相談に使うシークレット(Incognito)チャット**

1. プロジェクトの外で新規チャットを開き、右上のおばけアイコンを押す。黒い枠と「Incognito chat」の表示が出れば有効。右上の「x」で閉じる(プロジェクト内では使えない)
2. Free・Pro・Max・Ultra・Team・Enterpriseの全プランで使え、チャット履歴に表示されず、既存のメモリを使わず、新しい記憶も作らず、学習にも使われない。プロフィールの指示(Instructions)やスタイルは反映される
3. ただし「アカウントから見えない」だけで、安全目的で30日間は保持される。Enterpriseでは組織のデータ保持設定によってさらに長くなり、オーナーのデータエクスポートやCompliance APIの対象にもなる
4. 一度閉じたシークレットチャットは開き直せず、通常チャットにも変換できない。新しいClaude画面では、シークレットチャット内でファイル作成やコード実行はできない

**カスタム指示(Your Claude → Instructions)**

1. 左下のイニシャル→「設定」→「Your Claude」を開く(旧レイアウトでは「設定→Account」)
2. 「Instructions」欄(旧レイアウトでは「Instructions for Claude」)に記入する。全チャット共通で適用される
3. 案件ごとに変えたい場合は、プロジェクト機能の指示欄を使う(プロジェクトは無料プランでも5個まで作れる)

コピペで使える記入例(Instructions欄に貼る内容):

```
## 私について
- 職種: 経営企画部門の担当者(中堅メーカー)
- 主な業務: 経営会議資料のドラフト作成、業界動向のリサーチ要約
- 前提知識: 財務諸表は読めるが、統計・データサイエンス用語は初心者向けに説明してほしい

## 回答の形式
- 結論を最初の1〜2行でまとめてから詳細を続ける
- 見出しと箇条書きを積極的に使う
- 断定できない場合は「推測ですが」と明示する
- 日本語の丁寧語(です・ます調)で回答する
```

### 4. Microsoft Copilot(個人向け)の設定手順

**学習利用の扱い**

1. まず使っているアプリが新しいCopilotアプリ(2026年8月18日に提供開始のWeb・デスクトップ・モバイル版)かどうかを確認する。新アプリについてMicrosoftのヘルプは「プロンプト・応答・ファイルの内容は基盤モデルの学習に使われない」と明記しており、オプトアウト操作は不要。フィードバックの送信は任意で、Copilotの改善に使われることがある(基盤モデルの学習には使われない)
2. 旧アプリのままの場合は、copilot.comでプロフィールアイコン→プロフィール名→「プライバシー」、Windows/macOS版でプロフィールアイコン→「設定」→「プライバシー」、モバイルアプリでメニュー→プロフィールアイコン→「アカウント」→「プライバシー」を開き、「会話アクティビティのトレーニング」「音声会話のトレーニング」の両方をオフにする
3. 旧アプリでも、組織のEntra IDでサインインした人・サインインしていない人・18歳未満の人・一部の国(ブラジル・中国(香港を除く)・イスラエル・ナイジェリア・韓国・ベトナム)の利用者は、もともと学習対象外。会話履歴は既定で18か月保持される(個別削除・全削除も可能)
4. 法人向け(組織アカウントで使うMicrosoft 365 Copilot・Copilot Chat)は、Enterprise Data Protection(企業向けデータ保護)により、プロンプト・応答・Microsoft Graph経由で参照した社内データが基盤モデルの学習に使われない契約になっている(詳細は[Microsoft Copilotの基本](microsoft-copilot-basics.md))
5. 一度きりの相談には「一時チャット(Temporary chat)」を使う。メモリには残らないが、法人向けでは組織の保持ポリシーによってデータが保持され、管理者がアクセスできる場合がある

**カスタム指示・パーソナライズ**

1. 新アプリ: 設定→「パーソナライズ」で、「保存されたメモリ(Saved memories)」のオン/オフ、「管理」→「すべてのメモリを削除」、広告のパーソナライズ(Allow ads personalization)などを設定する。メモリをオフにしても既存の記憶は消えないので、消したい場合は別途削除する
2. 旧アプリ: プロフィールアイコン→プロフィール名→「メモリ」→「パーソナライズと記憶」を開く(モバイルはメニュー→プロフィールアイコン→「メモリ」)
3. Microsoft 365 Copilot(法人向け)では、Copilotアプリの設定→「パーソナライゼーション」から「カスタム指示」「作業プロファイル(Work profile)」を設定する(メモリの扱いは[主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)](ai-chat-tools-memory-and-context-comparison.md))

## 注意点・よくある誤解

- **「学習利用オフ」と「会話が残らない」は別物**: いずれのツールも、学習利用をオフにしても安全対策・法令対応・サービス提供のための保持は別枠で行われる(Geminiは履歴オフでも約2か月、Claudeは30日、ChatGPTの一時チャットは最大30日)
- **Geminiの一時チャット・履歴オフの保持は「72時間」ではなくなった**: 以前は「履歴オフなら72時間程度」と説明されることが多かったが、2026年12月時点の個人向けプライバシーハブでは、履歴オフ・一時チャットとも約2か月保持と案内されている(72時間はGoogle Workspaceで履歴をオフにした場合の値)。古い社内資料はこの数字を直しておく
- **Geminiは「履歴を残す=学習される」ではなくなった**: 2026年11月の変更で、履歴を残したまま学習だけ止められる。逆に、古い解説の「アクティビティを保存をオフにすれば学習されない」という手順だけを覚えていると、新画面で学習のチェックボックスを見落とす。展開は段階的なので、自分の画面がどちらの方式かをまず確認する
- **Claudeの学習オプトアウトには例外がある**: Anthropicのプライバシーポリシー(2026年12月10日発効版)は、オプトアウトしていても「会話やアカウントが安全性レビューの対象としてフラグを立てられた場合」と「フィードバック等で自ら報告した場合」は、有害コンテンツの検知能力向上などのためにモデル改善に使うことがあると明記している。フラグが立った会話は入出力が最長2年、分類スコアが最長7年保持され得る。オプトアウト設定を過信せず、機密情報を書き込まないという前提は変わらない
- **フィードバックボタンは学習オプトアウトの抜け道**: Geminiはフィードバックを送った会話を学習に使い得るし、Claudeも高評価・低評価やバグ報告に紐づくデータを5年保持する。機密を含む会話で評価ボタンを押さない
- **「Copilot」という名前だけで判断しない**: 無料の個人向けCopilot、Microsoft 365 Copilot(法人向け)、GitHub Copilot(開発者向け)は別物の製品で、学習利用の扱いもそれぞれ異なる(GitHub Copilot Free/Pro/Pro+は2026年4月24日からコード関連の対話データが既定で学習対象)。さらに個人向けCopilotは新旧アプリで扱いが違う。[Microsoft Copilotの基本](microsoft-copilot-basics.md)で製品の切り分けを確認してから設定を案内する
- **法人向けプランでも個人アカウントの併用には無力**: 会社がGoogle Workspace・Claude for Work・Microsoft 365 Copilotを契約していても、従業員が個人アカウントでGemini/Claudeを使えば、その分は個人向けの既定(学習利用オン)のまま使われる。社内ルールで個人アカウント利用を制限し、法人契約に一本化することが前提になる
- **画面名称・設定場所は頻繁に変わる**: 2026年だけでも、Geminiは「Keep Activity」から「Geminiの履歴」へ、Claudeはカスタム指示の場所が「プロフィール」から「Your Claude」へ、Copilotは新アプリへと、設定画面が相次いで変わった。本ページは2026年12月時点の各社公式ヘルプに基づくが、展開が段階的なため画面が一致しない場合がある。社内向け手順書を作るときは、実際の設定画面で最新の表記を確認すること

## 最初の一歩

今使っているGemini・Claudeのどちらかを開き、上記の手順で学習利用の設定(Geminiは「Geminiの履歴」のチャット コンテンツのチェック、Claudeは「Help improve our AI models」)が意図どおりになっているかを確認する。

## 関連トピック

- [ChatGPTの初期設定とデータ利用のオプトアウト](chatgpt-initial-setup-and-opt-out.md)
- [ChatGPTの初期設定とカスタム指示の書き方](chatgpt-custom-instructions.md)
- [主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)](ai-chat-tools-memory-and-context-comparison.md)
- [Claude(Anthropic)の基本](claude-basics.md)
- [Google Geminiの基本](google-gemini-basics.md)
- [Microsoft Copilotの基本](microsoft-copilot-basics.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-14: 4ツールの学習利用・保持期間・設定場所を2026年12月時点の公式ヘルプで最新化
- **内容**: Geminiの「Keep Activity」が2026年11月16日発表の変更で「Geminiの履歴」と学習用チェックボックスに分かれたこと、履歴オフ・一時チャットの保持が約2か月であること、カスタム指示の場所(パーソナル インテリジェンス→Gemini へのカスタム指示)を反映。Claudeはトグル表記・設定パス、カスタム指示の「Your Claude→Instructions」への移動、Ultraプラン、シークレットチャットの仕様(30日保持・Enterpriseのエクスポート対象)、安全レビュー例外の根拠を2026年12月10日発効のプライバシーポリシーに差し替え(旧記載の「2026年7月7日発効」は公式の改定一覧で確認できなかったため削除)。Copilotは2026年8月18日の新アプリで基盤モデル学習に使わない旨と、旧アプリのトグル・学習対象外の条件を整理。比較表に保持期間の列を追加
- **出典**: [Google Blog: Updated controls for Gemini chat history](https://blog.google/innovation-and-ai/products/gemini-app/updated-controls/)、[Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961?hl=en)、[Geminiアプリヘルプ: Gemini の履歴を管理・削除する](https://support.google.com/gemini/answer/13278892?hl=ja)、[Geminiアプリヘルプ: カスタム指示](https://support.google.com/gemini/answer/16598625?hl=ja)、[Google Workspace: Generative AI in Google Workspace Privacy Hub](https://knowledge.workspace.google.com/admin/generative-ai/generative-ai-in-google-workspace-privacy-hub)、[Anthropic Privacy Center: How do I change my model improvement privacy settings?](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings)、[Anthropic Privacy Center: How long do you store my data?](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data)、[Anthropic Privacy Center: Updates to our Privacy Policy](https://privacy.claude.com/en/articles/10301952-updates-to-our-privacy-policy)、[Anthropic: Privacy Policy](https://www.anthropic.com/legal/privacy)、[Anthropic: Updates to Consumer Terms and Privacy Policy](https://www.anthropic.com/news/updates-to-our-consumer-terms)、[Claude Help Center: Use incognito chats](https://support.claude.com/en/articles/12260368-use-incognito-chats)、[Claude Help Center: Understanding Claude's personalization features](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features)、[Microsoft Support: Microsoft Copilot activity history](https://support.microsoft.com/en-us/privacy/microsoft-copilot/activity-history)、[Microsoft Support: Microsoft Copilot privacy controls and choices](https://support.microsoft.com/en-us/privacy/microsoft-copilot/privacy-controls)、[Microsoft Support: Microsoft Copilot privacy controls(旧アプリ)](https://support.microsoft.com/en-us/microsoft-copilot/microsoft-copilot-privacy-controls)、[Microsoft Support: Privacy FAQ for Microsoft Copilot(旧アプリ)](https://support.microsoft.com/en-us/microsoft-copilot/privacy-faq-for-microsoft-copilot)、[Microsoft Learn: Enterprise data protection in Microsoft Copilot and Microsoft Copilot Chat](https://learn.microsoft.com/en-us/microsoft-365/copilot/enterprise-data-protection)、[OpenAI Help Center: Data Controls FAQ](https://help.openai.com/en/articles/7730893-data-controls-faq)

### 2026-08-08: Geminiの設定名変更・Claudeの一時チャット・オプトアウト適用日を最新化
- **内容**: Geminiの学習利用オプトアウト設定が2025年9月に「Gemini Appsアクティビティ」から「アクティビティを保存(Keep Activity)」に改称され、対象がアップロードしたファイル・写真にも拡大したことを反映。Claudeの個人向けオプトアウト既定オン化の適用日を「2025年8月予告・同年10月8日適用」に精緻化し、一度きりの相談に使えるGeminiの「一時チャット」・Claudeの「Incognito」・Copilotの「Temporary chat」の名称と挙動を追記した
- **出典**: [Google Blog: Gemini app personalizes responses based on past chats, plus new privacy controls](https://blog.google/products/gemini/temporary-chats-privacy-controls/)、[jetstream.blog: Gemini アプリ アクティビティ「アクティビティを保存」変更展開](https://jetstream.blog/2025/09/08/gemini-app-activity-renamed-to-keep-activity-rollout/)、[Anthropic: Updates to Consumer Terms and Privacy Policy](https://www.anthropic.com/news/updates-to-our-consumer-terms)、[Cape: Claude AI Privacy Policy: Takeaways for Everyday Users](https://www.cape.co/blog/claude-ai-privacy-policy)、[vibecodingacademy.ai: Claude Incognito Mode: Privacy Features and Limits](https://www.vibecodingacademy.ai/blog/claude-incognito-mode)、[office365itpros.com: Copilot's Temporary Chat](https://office365itpros.com/2025/11/14/temporary-chat-copilot/)、[Microsoft Support: Privacy FAQ for Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-copilot/privacy-faq-for-microsoft-copilot)

### 2026-07-07: 初版執筆
- **内容**: Gemini・Claude・Microsoft Copilot(個人向け)の学習利用オプトアウトとカスタム指示の設定場所・既定値を整理し、ChatGPTを含む4ツール横断の比較表、コピペ用のカスタム指示例、Anthropicの2026年7月7日発効の安全レビュー例外条項などの最新動向をまとめた
- **出典**: [Google Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961?hl=en)、[Google Gemini Apps ヘルプ: カスタム指示でGeminiの回答をカスタマイズする](https://support.google.com/gemini/answer/16598625?hl=ja)、[Google Workspace ヘルプ: Generative AI in Google Workspace Privacy Hub](https://knowledge.workspace.google.com/admin/generative-ai/generative-ai-in-google-workspace-privacy-hub)、[Anthropic Privacy Center: How do I change my model improvement privacy settings?](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings)、[Anthropic Privacy Center: Updates to our Privacy Policy](https://privacy.claude.com/en/articles/10301952-updates-to-our-privacy-policy)、[techcoffeehouse.com: Anthropic Said You Could Opt Out of Claude's Training Data. Its Own Privacy Policy Says Otherwise.](https://techcoffeehouse.com/2026/06/09/claude-training-data-opt-out-carve-out/)、[Claude Help Center: Understanding Claude's personalization features](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features)、[Microsoft Support: Privacy FAQ for Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-copilot/privacy-faq-for-microsoft-copilot)、[Microsoft Support: Microsoft Copilot privacy controls](https://support.microsoft.com/en-us/microsoft-copilot/microsoft-copilot-privacy-controls)、[Microsoft Learn: Enterprise data protection in Microsoft 365 Copilot and Microsoft 365 Copilot Chat](https://learn.microsoft.com/en-us/microsoft-365/copilot/enterprise-data-protection)、[Microsoft Support: Customize how Microsoft 365 Copilot responds to you](https://support.microsoft.com/en-us/microsoft-365-copilot/customize-how-microsoft-365-copilot-responds-to-you)
