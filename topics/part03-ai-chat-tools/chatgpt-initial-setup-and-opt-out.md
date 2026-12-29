---
title: ChatGPTの初期設定とデータ利用のオプトアウト
part: 3
chapter: 第2章 初期設定とデータ保護
tags: [ChatGPT, 初期設定, データ利用, オプトアウト, プライバシー, データ保持, 一時的なチャット, 多要素認証]
created: 2026-07-05
updated: 2026-12-29
---

# ChatGPTの初期設定とデータ利用のオプトアウト

## これは何か

個人向けのChatGPTは、初期状態のままだと**会話の内容がAIモデルの改善(学習)に使われる**設定になっている。仕事の情報を入力する前に、この設定を確認して止めることを「オプトアウト」と呼ぶ。

このページでは、使い始める前に確認したい設定を、約10分で終わる順番でまとめる。口調や回答形式の設定は[カスタム指示の書き方](chatgpt-custom-instructions.md)で扱う。

## 仕組み・背景

次の4つは名前が似ているが、**別々の設定**である。1つをオフにしても、他は変わらない。

| 種類 | 何が起きるか | どこで決まるか |
|---|---|---|
| 学習への利用 | 会話がモデルの改善に使われる | 「データコントロール」の設定、または契約プラン |
| 保存(保持) | 会話がOpenAIのサーバーに残る | 自分で削除するか、会社の保存期間の設定 |
| メモリ | 別のチャットの回答に、自分の情報が反映される | 「パーソナライズ」の設定 |
| 広告のパーソナライズ | 広告の選択に、過去の会話やメモリが使われる | 「Ad Controls」の設定(無料・Goプラン) |

学習への利用の初期値は、プランで分かれる(2026年12月時点)。

| 契約 | 学習への利用の初期値 |
|---|---|
| 個人向け(無料・Go・Plus・Proなど) | **使われる**。自分でオフにする |
| Business・Enterprise・Edu・医療向け | 使われない |
| OpenAI API | 使われない |

有料かどうかではなく、**個人向けか法人向けか**で分かれる。月額の高いProでも、個人契約なら設定が必要になる。

## 使いどころ・使い分け

| 状況 | 取るべき対応 |
|---|---|
| 個人契約で、公開情報や一般的な相談だけに使う | 学習への利用をオフにして使う |
| 個人契約で、社内の情報を扱いたい | 会社のルールを先に確認する。オフにしても、会社が認めたことにはならない |
| 顧客情報や未公表の情報を日常的に扱う | 法人契約(Business以上)に切り替える |
| 一度だけの相談で、履歴に残したくない | 一時的なチャットを使う |
| 保存期間やデータの保存先を会社で決めたい | Enterpriseを検討する([プラン比較](chatgpt-plan-comparison.md)) |

## 実務での使い方

### 使い始める前の5つの確認(2026年12月時点)

パソコンではプロフィールメニューから「設定」を開く。スマートフォンでは、サイドバーのプロフィールアイコンから開く。

1. **学習への利用を止める**
   「設定」→「データコントロール」→**「すべての人のためにモデルを改善する(Improve the model for everyone)」**をオフにする。ログイン中の設定は、パソコンとスマートフォンの両方に反映される。オフにしても履歴は残る
2. **音声の設定も見る**
   音声モードのデータを学習に使うかどうかは、別の項目になっている。同じ画面で確認する
3. **メモリを決める**
   「設定」→「パーソナライズ」→「メモリ」。仕事で複数の顧客の話をするなら、オフから始めると混ざる心配がない([メモリ機能](chatgpt-memory-feature.md))
4. **ログインを守る**
   「設定」→「セキュリティとログイン」で、多要素認証(パスワードに加えてもう1つ確認する仕組み)を有効にする。パスキーも選べる。不正利用が疑われるときは、「アクティブなセッション」から全端末をログアウトする。反映に最大30分かかることがある
5. **広告の設定を見る(無料・Go)**
   「設定」→「Ad Controls」で、パーソナライズをオフにする。オフでも広告は出るが、選択に使われるのは今のチャットの内容だけになる

### 一時的なチャットの使い方

新しいチャットで「一時的(Temporary)」を選び、画面に表示が出たことを確かめてから入力する。

- 履歴に残らず、学習に使われず、メモリも作られない
- いつもの設定も外したいときは、最初の送信前に「Unpersonalized」を選ぶ
- 安全対策のため、最長30日間は保管されることがある
- 保存すると通常のチャットに変わり、以後は通常の設定が適用される

### 消したときにどうなるか

| 操作 | 結果 |
|---|---|
| チャットを削除 | 画面からすぐ消え、30日以内に完全に削除される予定になる(安全・法律上の理由などによる例外あり)。元には戻せない |
| チャットをアーカイブ | 一覧から隠れるだけで、保存は続く。学習への利用も変わらない |
| 添付ファイル | ライブラリやSpaceに保存した分は、チャットを消しても自動では消えない。削除時に「ファイルも削除する」を選ぶか、個別に消す |
| 学習への利用をオフ | チャットは消えない |

### 会社で配れる設定案内の例

```
【ChatGPTを使う前の設定(個人契約の方)】
1. 設定 → データコントロール →「すべての人のためにモデルを改善する」をオフ
2. 同じ画面で、音声データの学習利用もオフ
3. 設定 → セキュリティとログイン → 多要素認証をオン
4. 回答の「高評価・低評価」ボタンは、業務の会話では押さない
5. 顧客名・個人情報・未公表の数字は入力しない(設定にかかわらず禁止)
設定が終わったら、1の画面の写しを[担当部署]に送ってください。
```

### 法人契約で管理者が確認すること

- 個人アカウントでの業務利用を禁止し、会社のワークスペースに集約する
- メモリ・Web検索・プラグインなどを、役割ごとに使えるようにするか決める
- 会話とファイルの保存期間を、社内の文書管理の決まりに合わせる(設定できる範囲は契約による)
- 退職者のアカウントを止める手順を決める
- 多要素認証は、ChatGPTのワークスペース側では強制できない。強制したい場合は、自社のログイン基盤(SSO)側で行う

他社ツールの設定場所は[初期設定とデータ利用の比較](ai-chat-tools-privacy-and-setup-comparison.md)にまとめている。

## 注意点・よくある誤解

- **評価ボタンは例外になる**: 学習への利用をオフにしていても、高評価・低評価を送ると、**その会話全体が学習に使われる**ことがある。業務の会話では押さない
- **オフは「保存されない」という意味ではない**: 会話はサーバーに残る。履歴に残したくないなら一時的なチャットを使い、そもそも書いてはいけない情報は入力しない
- **オプトアウトは社内ルールの代わりにならない**: 個人情報や取引先の秘密情報は、契約や法律の面から入力できない場合がある([情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)、[個人情報保護](../part04-risk-security/personal-data-protection-risks-in-generative-ai.md))
- **ログインせずに使うと、設定はそのブラウザにしか残らない**: 別の端末やブラウザでは、初期値に戻っている
- **連携したサービスは別の規約で動く**: プラグインなどを通じて外部に渡った情報は、相手先の方針で扱われる
- **設定名は変わることがある**: 見当たらないときは、公式ヘルプの「Data controls」で最新の場所を確認する

## 最初の一歩

今すぐ「設定」→「データコントロール」を開き、「すべての人のためにモデルを改善する」がオフになっているかを確かめる。

## 関連トピック

- [ChatGPTの初期設定とカスタム指示の書き方](chatgpt-custom-instructions.md)
- [ChatGPTのメモリ(Memory)機能](chatgpt-memory-feature.md)
- [ChatGPTのプラン比較](chatgpt-plan-comparison.md)
- [初期設定とデータ利用の比較](ai-chat-tools-privacy-and-setup-comparison.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-29: データ保護に絞って書き直し、評価ボタンの例外を追加
- **内容**: カスタム指示の説明を専用ページに譲り、学習・保存・メモリ・広告の4つの設定の違いを中心に整理。評価ボタンを押すと会話全体が学習に使われうる点、音声データの別設定、チャット削除後の扱い(30日以内)とファイルの残り方、多要素認証の場所、社内配布用の案内文を追加。一時的なチャットでは既存のメモリが必ず外れるとしていた説明と、廃止された口調の選択肢を訂正。公式に確認できなかったプラン別のメモリの初期値と、訴訟に関する経緯は削除
- **出典**: [Data Controls FAQ | OpenAI Help Center](https://help.openai.com/en/articles/7730893-data-controls-faq)、[Chat and file retention policies in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/8983778-chat-and-file-retention-policies-in-chatgpt)、[Temporary chat FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8914046-temporary-chat-faq)、[Ads in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001047-ads-in-chatgpt)、[Multi-factor authentication | OpenAI Help Center](https://help.openai.com/en/articles/7967234-keeping-your-openai-account-secure)

### 2026-09-14: 広告(Ad Controls)設定の追加とZDRに関する誤解を訂正
- **内容**: 2026年から展開されている広告(Ads)とその管理タブ「Ad Controls」(対象はFree/Goプランのみ、2026年9月時点は米国先行展開)を新設して解説を追加。メモリ機能について、会話単位で記憶・履歴保存の可否を指定できる新機能(2026年8月、Androidベータ先行)を追記。従来「Zero Data Retention(ZDR)が契約ベースでEnterpriseのChatGPT会話を保持ゼロにする」という誤解を招く記述だった箇所を訂正し、ZDRは基本的にOpenAI APIのエンドポイントに適用されるものでChatGPT製品のブラウザ会話そのものを保持ゼロにする機能ではないこと、ChatGPT Enterpriseで保持期間を短縮したい場合は管理コンソールのカスタム保持設定(30日単位・最低90日)を使うことを明記。設定タブ一覧の表に「広告」タブを追加し、日付を2026年9月時点に更新
- **出典**: [Help Net Security: Free ChatGPT users get ads picked from whatever they just asked about](https://www.helpnetsecurity.com/2026/08/31/chatgpt-ads-privacy-policy/)、[Proton: ChatGPT ads are coming](https://proton.me/blog/chatgpt-ads)、[Search Engine Land: A preview of ChatGPT's ad controls just surfaced](https://searchengineland.com/a-preview-of-chatgpts-ad-controls-just-surfaced-468580)、[Search Engine Roundtable: OpenAI ChatGPT Ads Go Live With User Ad Controls](https://www.seroundtable.com/openai-chatgpt-ad-controls-40901.html)、[cryptonomist: ChatGPT personalization update adds per-chat memory control on Android beta](https://en.cryptonomist.ch/2026/08/20/chatgpt-personalization-update-memory/)、[Witness AI: Does ChatGPT Store Your Data? Retention by Tier Explained](https://witness.ai/blog/does-chatgpt-store-your-data/)、[Teleskope: Zero Data Retention: What It Means for AI Security](https://www.teleskope.ai/post/zero-data-retention)、[OpenAI: Global Admin Console for ChatGPT Enterprise, Edu, and Business](https://help.openai.com/en/articles/12289294-global-admin-console-for-chatgpt-enterprise-edu-and-business)、[Stitchflow: ChatGPT (OpenAI) SCIM Provisioning: Pricing & Limitations](https://www.stitchflow.com/scim/chatgpt-openai)

### 2026-07-29: 人格プリセット名と訴訟由来のデータ保全に関する記述を最新化
- **内容**: パーソナライズの人格プリセットを実際の名称(デフォルト・皮肉屋・ロボット・聞き役・オタク)に修正。NYTとの訴訟に伴う全件データ保全命令が2025年10月9日に解除され、2025年9月26日以降は通常の削除運用に戻っている(NYT指定アカウントを除く)ことを反映。Zero Data RetentionがEnterprise Agreement経由の契約オプションである点を明記。データコントロール・メモリ・一時チャットまわりの既存記述は現行の仕様と一致することを確認済み
- **出典**: [OpenAI Help Center: Data Controls FAQ](https://help.openai.com/en/articles/7730893-data-controls-faq)、[Engadget: OpenAI no longer has to preserve all of its ChatGPT data, with some exceptions](https://www.engadget.com/ai/openai-no-longer-has-to-preserve-all-of-its-chatgpt-data-with-some-exceptions-192422093.html)、[Simon Willison: OpenAI no longer has to preserve all of its ChatGPT data, with some exceptions](https://simonwillison.net/2025/Oct/23/openai-no-longer-has-to-preserve/)、[Threads @nozom__ai: ChatGPTの性格プリセット一覧](https://www.threads.com/@nozom__ai/post/DNK6u-bTiU7)、[OpenAI Help Center: Global Admin Console](https://help.openai.com/en/articles/12289294-global-admin-console)、[developers.openai.com: Data controls in the OpenAI platform](https://developers.openai.com/api/docs/guides/your-data)

### 2026-07-06: 重複ページの統合
- **統合元**: chatgpt-initial-setup-and-data-controls.md / chatgpt-initial-setup-and-data-opt-out.md / chatgpt-initial-setup-data-opt-out.md(本ページをベースに、ツール横断の対応表、一時チャットのカスタム指示反映(2026年1月)、メモリの「Dreaming」方式への移行(2026年6月)、訴訟に伴う保全命令の経緯などを統合)
- **出典**: [OpenAI Help Center: Data Controls FAQ](https://help.openai.com/en/articles/7730893-data-controls-faq)、[Anthropic Privacy Center: How do I change my model improvement privacy settings?](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings)、[Google Gemini アプリ ヘルプ: アクティビティを管理、削除する](https://support.google.com/gemini/answer/13278892?hl=ja)、[マイナビニュース: ChatGPTの一時チャットがアップデート、返信のパーソナライズに対応](https://news.mynavi.jp/techplus/article/20260127-4043563/)、[Tech Times: ChatGPT Memory Dreaming Update](https://www.techtimes.com/articles/317840/20260605/chatgpt-memory-dreaming-update-openai-rewrites-personalization-engine-limits-audit-trail.htm)、[Terms.Law: OpenAI v. New York Times 訴訟に関する保全命令の経緯](https://www.terms.law/2025/11/12/openai-v-new-york-times-stopped-being-just-a-copyright-case-the-moment-the-court-turned-to-your-chatgpt-logs/)

### 2026-07-05: 初版執筆
- **内容**: ChatGPTの設定画面の構成、データ利用の学習オプトアウト(トグルの場所・意味・プラン別既定値・保持期間)、カスタム指示の記入例、メモリ機能の設定、法人向け管理者設定の概要を整理
- **出典**: [OpenAI Help Center: What if I want to keep my history on but disable model training?](https://help.openai.com/en/articles/8983130-what-if-i-want-to-keep-my-history-on-but-disable-model-training)、[OpenAI Help Center: Memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq)、[OpenAI: Memory and new controls for ChatGPT](https://openai.com/index/memory-and-new-controls-for-chatgpt/)、[OpenAI Help Center: ChatGPT Custom Instructions](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions)、[OpenAI Help Center: 一時チャット FAQ](https://help.openai.com/ja-jp/articles/8914046-temporary-chat-faq)、[OpenAI Help Center: SSO for ChatGPT Business FAQ](https://help.openai.com/en/articles/11489188-sso-for-chatgpt-business-faq)、[OpenAI: Business data privacy, security, and compliance](https://openai.com/business-data/)、[taskhub.jp: ChatGPT「すべての人のためにモデルを改善する」とは？](https://taskhub.jp/useful/chatgpt-improve-model-for-everyone/)、[AI総合研究所: ChatGPTパーソナライズとは？](https://www.ai-souken.com/article/what-is-personalized-chatgpt)
- **注記**: OpenAI公式ヘルプセンターへの直接アクセスが環境の制約で一部できなかったため、細部の画面名称・文言は検索結果の要約および複数の第三者情報のクロスチェックに基づく。契約・運用前に必ず実際の設定画面で最新の表記を確認すること
