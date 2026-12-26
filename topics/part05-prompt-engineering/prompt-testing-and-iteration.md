---
title: "プロンプトの検証・反復改善の進め方(テストケース設計とバージョン管理)"
part: 5
chapter: 第5章 評価と改善
tags: [プロンプトエンジニアリング, プロンプトテスト, A/Bテスト, バージョン管理, 回帰テスト, promptfoo, LangSmith]
created: 2026-07-06
updated: 2026-12-26
---

# プロンプトの検証・反復改善の進め方(テストケース設計とバージョン管理)

## これは何か

「前はうまく動いていたプロンプトなのに、いつの間にか出力の質が落ちている」「プロンプトを少し直したら、直した箇所以外の出力までおかしくなった」——これは、プロンプトを毎回1つの入力・1回の目視だけで確認し、変更前後をきちんと比較していないために起きる典型的なトラブルである。プロンプトの検証・反復改善とは、①想定される入力パターンをいくつか集めた「テストケース」の束を用意し、②プロンプトを変更するたびに同じテストケース群に通して新旧を比較し、③AIモデルのバージョンが変わった際にも同じテストケースで再確認する、という一連のワークフローを指す。あわせて、どのプロンプトがいつどう変わったかを追える簡易な記録(バージョン管理)を残すことで、「良くなった/悪くなった」を勘ではなく根拠を持って判断できるようにする。

なお、[点数法(ルーブリック採点)プロンプティング](./rubric-scoring-prompting.md)は「1回の出力の質をどう採点するか」という物差しの作り方を扱う。本ページはその物差しを**複数のテストケース×複数のプロンプト版に繰り返し当てて、劣化や改善を追跡する運用**を扱う点で異なる。両者は組み合わせて使うと効果が高い。

## 仕組み・背景

ソフトウェア開発では、コードを変更したら自動テストを流し、「直したはずの箇所以外が壊れていないか」を確認する「回帰テスト(リグレッションテスト、変更によって既存の正常動作が壊れていないかを確認するテスト)」が当たり前に行われている。プロンプトも実質的には「AIへの指示書」というコードの一種だが、これまでは変更のたびにテストする文化が薄く、書いた人の「なんとなく良さそう」という感覚だけで運用されがちだった。

プロンプトの検証が難しい最大の理由は、同じプロンプトでも実行するたびに文言が微妙に変わる**非決定性(non-determinism、同じ入力でも毎回まったく同じ出力にはならない性質)**にある。そのため、テストの合否判定は「一言一句一致するか」ではなく、「含むべき要素が入っているか」「避けるべき表現(NGワード・トーン違反など)が入っていないか」「文字数や形式の制約を守っているか」といった**満たすべき条件**で行うのが基本になる。

もう1つの要因は、プロンプトを使うAIモデル自体が、ユーザーの知らないうちに更新されることである。ChatGPT・Claude・GeminiなどのチャットツールはPlus/Team/Enterprise問わずデフォルトモデルが定期的に新しくなり、APIも新モデルがリリースされる。モデルが変わると、同じプロンプトでも出力の癖(口調・形式の遵守度・拒否反応の出方など)が変わることがあるため、「プロンプトを変えていないのに結果が変わった」という事態が起こり得る。ベストプラクティスとして、**モデルの入れ替えとプロンプトの変更は同時に行わず、1つずつ検証する(まず新モデル×旧プロンプトを試し、そのあとでプロンプト変更を試す)**という「変数を1つずつ切り分ける」考え方が推奨されている。

## 使いどころ・使い分け

すべてのプロンプトに本格的なテスト運用を敷く必要はない。使う頻度と、間違えたときの影響度で投資レベルを判断する。

| 状況 | 検証・バージョン管理の必要度 | 理由 |
|---|---|---|
| 単発の雑談・その場限りの質問 | 不要 | やり直しのコストが低く、検証の手間に見合わない |
| 何度も使い回すシステムプロンプト・カスタム指示(スキル、プロジェクトの指示欄など) | 高い(簡易版で十分) | 一度作り込めば効果が長く続く一方、劣化に気づきにくい。スプレッドシート1枚の記録でも十分効果がある |
| 顧客対応メール・社外向け文面など、失敗が信用問題に直結するプロンプト | 高い(厳格に) | 出力のブレがそのまま顧客体験・ブランドイメージのリスクになる。複数の代表的な入力で必ず確認してから配布する |
| 新しいモデルへの切り替えを検討している/自動で切り替わった | 高い(再検証必須) | モデルの癖が変わると、これまで安定していたプロンプトが急に破綻することがある |
| APIで大量に呼び出す業務システムのプロンプト | 高い(専用ツール推奨) | 手作業の比較では追いつかない件数になるため、後述のpromptfooやLangSmithのような自動化ツールへの投資が回収しやすい |
| 個人がメモ代わりに使う程度のテンプレート | 低い | 過剰な運用はかえって手間倒れになる。気になったときだけ見直す程度でよい |

判断の目安は「**使う頻度 × 間違えたときの影響度**」である。この掛け算が大きいプロンプトほど、テストケースの数を増やし、バージョン管理の粒度を細かくする価値がある。

## 実務での使い方

### ステップ1: テストケース(代表的な入力の束)を作る

まず、実際に来た問い合わせ・過去に使った依頼文などから、5〜10件程度の「代表的な入力パターン」を集める。網羅すべき類型は次の3つ。

- **典型的な入力**: 最も頻度の高いパターン(例: 標準的な問い合わせメール)
- **エッジケース**: 空欄・極端に長い文章・別の言語が混ざる・情報が不足しているなど、崩れやすい入力
- **過去に失敗した入力**: 一度誤った分類・不適切なトーン・事実誤認などが起きた実例(同じ失敗を繰り返していないか確認する定点観測になる)

### コピペで使えるテストケース表テンプレート

スプレッドシートやドキュメントにそのまま貼って使える。

```
| ID | 入力(そのまま貼る) | 満たすべき条件(NG例も) | 現行版の出力結果 | 判定(OK/NG) | メモ |
|----|----------------------|--------------------------|--------------------|--------------|------|
| 1  | (典型的な問い合わせ文) | ・分類名が4種類のいずれかである ・理由が1文で添えられている ・敬語が崩れていない | | | |
| 2  | (情報が一部欠けた問い合わせ文) | ・不明点を確認する一言が含まれる ・勝手に情報を補って断定しない | | | |
| 3  | (長文・複数の要件が混ざった問い合わせ文) | ・要件を漏れなく拾えている ・500字以内に収まっている | | | |
```

### ステップ2: バリアント比較(A/Bテスト)の進め方

プロンプトを直したら、旧版(バージョンA)と新版(バージョンB)の両方を、同じテストケース群に通して比較する。チャット画面だけで完結させる場合は、2つの会話タブでそれぞれのプロンプトを試し、出力を並べて記録する。比較を効率化したいときは、以下のように点数法プロンプティング([点数法(ルーブリック採点)プロンプティング](./rubric-scoring-prompting.md)を参照)と組み合わせて、AIに採点を手伝わせるとよい。

```
以下は、同じ入力に対する「プロンプトA」と「プロンプトB」それぞれの出力です。
下記のルーブリックで両方を採点し、どちらが優れているか、理由とともに判定してください。

【入力】
"""
[テストケースの入力文]
"""

【プロンプトAの出力】
"""
[出力A]
"""

【プロンプトBの出力】
"""
[出力B]
"""

【ルーブリック(各5点満点)】
- 正確性
- 指示された出力形式の遵守
- トーン([想定読者を記載])

表形式で採点し、末尾にどちらを採用すべきか一言で結論を書いてください。
```

複数のテストケースに対してこれを繰り返し、**Bが明確にAを上回るテストケースが多数派である場合のみ採用する**のが安全な運用。1件だけ良く見えて採用すると、他のケースで劣化していることに気づけない。

### ステップ3: モデルアップグレード時の再検証

利用中のツールでデフォルトモデルが切り替わった、あるいは自分でモデルを切り替えたときは、プロンプト文言を変えずにステップ1のテストケース群だけを再実行し、結果が変わっていないかを確認する。ここでプロンプトも同時に直してしまうと、「モデルのせいで変わったのか、プロンプトを直したせいで変わったのか」が分からなくなるため、**まずモデルだけを切り替えて確認し、必要ならその後で改めてプロンプトを調整する**という順番を守る。

### ステップ4: 軽量バージョン管理(個人・小規模チーム向け)

専用ツールを使わなくても、スプレッドシートやドキュメントに以下のような表を作るだけで十分な効果がある。

```
| バージョン | 更新日 | 変更点 | テスト結果の要約 | 採用可否 |
|-----------|--------|--------|-------------------|----------|
| v1 | 2026-06-01 | 初版 | テストケース8件中7件OK | 採用 |
| v2 | 2026-06-20 | 「敬語を崩さない」の指示を追加 | 8件中8件OK。v1でNGだったケース3が解消 | 採用 |
| v3 | 2026-07-05 | モデルを新バージョンに切替(プロンプト文言は変更なし) | 8件中8件OK。挙動に変化なしを確認 | 採用 |
```

Googleスプレッドシートであれば「ファイル→変更履歴」からも過去の状態を復元できるため、表による記録と組み合わせるとさらに安心できる([ChatGPT・Claude・Geminiのプロンプト管理 - GLASS BLOG](https://glass-inc.jp/media/ai-prompt-management-guide/))。

### コピペで使えるプロンプト: テストケース表をまとめて判定させる

ステップ1の表に出力結果まで貼り終えたら、判定の一次チェックをAIに任せられる。
表の「満たすべき条件」がそのまま合格基準になる。

```
添付の表は、あるプロンプトのテスト結果です。1行ずつ判定してください。

判定のルール:
- 「満たすべき条件」の各項目を、出力結果の該当部分を引用しながら確認する
- すべて満たせばOK、1つでも外れたらNG、読み取れなければ「要確認」とする
- 条件に書かれていない理由でNGにしない。気になる点は「参考」として分ける

出力:
1. ID・判定・根拠の引用を並べた表
2. NGに共通する原因の仮説を最大3つ
3. プロンプトを直すなら最初に試す変更を1つだけ

プロンプトの書き直しはしないでください。
```

NGと「要確認」の行、それにOKの行からも2〜3件は人が読む。AIの判定が自分の感覚とずれるなら、
条件の書き方が曖昧なので、表の条件のほうを直す。

### ツール横断の対応付け(2026年12月時点)

2026年後半に、**OpenAIとAnthropicの管理画面に付いていた評価機能はどちらも終了した**。
いまの選択肢は、スプレッドシートで回すか、独立した評価ツールを使うかの2つに整理できる。

| 用途 | ツール・機能名 | できること | 対象ユーザー |
|---|---|---|---|
| 手軽に2案を見比べたい | ChatGPT / Claude / Gemini のチャット + 上記のスプレッドシート | 2つの会話タブで同じ入力を試し、結果を表に記録する。追加費用なし | 非エンジニアの一般利用者 |
| Geminiのモデルを横並びで比べたい | Google AI Studio の「Compare」 | プロンプト画面の右上のボタンから、同じプロンプトへの回答をモデルごとに並べて見る。システム指示の違いによる変化も試せる | API利用者・プロンプト設計担当 |
| 正解例とも比べたい(Google Cloud利用者) | Google Cloud(旧Vertex AI)のプロンプト比較機能 | プロンプト・モデル・設定値の違いを並べて比べ、正解例を加えて評価できる。画像などを含むプロンプトは非対応 | Google Cloudの利用者 |
| テストを自動で繰り返したい | promptfoo(オープンソース。現在はOpenAIの一部) | プロンプト×モデルの組み合わせに同じテストを流し、合否を一覧にする。コードの変更時に自動で走らせ、質の低下を検知できる。評価機能はすべて無料のCommunity版に含まれる。チームでの共有や権限管理はEnterprise(料金は要問い合わせ) | 開発者・エンジニアリングチーム |
| 版の管理と評価を一体で行いたい | LangSmith(LangChain) | プロンプトの版を保存して差分を見比べ、まとまった件数のデータで評価する。Developerは無料(1席、月5,000トレース=実行記録、保存14日)、Plusは1席 月$39(月10,000トレース込み)。超過分は従量課金 | 開発者・エンジニアリングチーム |
| ノーコードで作ったワークフローを検証したい | Dify のプレビュー・デバッグ機能、ステップ実行 | ワークフロー編集画面で変数を入れて試し、「このステップのみ実行」で部分ごとに確認する。各ノードは直近の実行結果を自動で保存する | Difyでアプリを作る担当者 |

**終了した機能(古い手順書に残っていたら差し替える)**

| 終了したもの | 終了日 | 代わり |
|---|---|---|
| Anthropic Consoleの旧Workbench(「Evaluate」タブ、プロンプトの保存を含む) | 2026年8月17日 | 後継の「playground」は試し打ち専用で、履歴の保存も評価もできない。評価は上の表のツールで行う |
| OpenAIのEvals・Datasets・プロンプト最適化機能 | 2026年11月30日 | OpenAIはpromptfooへの移行を案内 |
| OpenAIの保存プロンプト(`/v1/prompts`、IDで呼び出す方式) | 2026年11月30日 | プロンプトをアプリのコードの中に置き、コードと同じ手順で版を管理する |

## 注意点・よくある誤解

- **テストケースを1〜2件で済ませない**: 1件だけ試して「うまくいった」と判断すると、たまたま相性の良い入力に当たっただけの可能性がある。典型パターン・エッジケース・過去の失敗例を組み合わせて最低でも5件前後は用意したい
- **モデルの切り替えとプロンプトの変更を同時に行わない**: 両方を同時に変えると、結果が変わった原因を切り分けられなくなる。「まずモデルだけ切り替えて確認」→「その後でプロンプトを調整」の順番を守る
- **判定基準は完全一致ではなく「満たすべき条件」で作る**: プロンプトの出力は毎回文言が変わるため、「一言一句同じか」ではなく「必須要素が入っているか」「NG表現がないか」といったチェックリスト形式にする
- **モデルは黙って新しくなることがある**: ChatGPT・Claude・Geminiのようなチャットツールはデフォルトモデルが定期的に更新される。プロンプトを変えていないのに出力の傾向が変わったと感じたら、まずモデルが変わっていないかを疑う
- **点数法(ルーブリック採点)との役割の違いを混同しない**: ルーブリック採点は「1回の出力をどう採点するか」という物差しであり、本ページのテスト運用は「その物差しを複数ケース・複数バージョンに繰り返し当てて追跡する仕組み」である。物差し(採点基準)を先に固め、それをテストのたびに使い回すと安定する
- **本格的なツールはいきなり導入しない**: promptfooやLangSmithは開発者向けの機能が中心で、非エンジニアがいきなり触るとハードルが高い。まずはスプレッドシート運用で慣れ、呼び出し頻度や重要度が上がってから専用ツールへの移行を検討するのが現実的な順序
- **テストケースの原本は手元に置く**: 2026年は、AnthropicのWorkbench(8月17日)とOpenAIのEvals(11月30日)が相次いで終了し、画面の中にだけテストを置いていたチームは作り直しを迫られた。テストケース・合格の条件・過去の出力は、どのツールを使う場合も自社のスプレッドシートやリポジトリに写しを残す

## 最初の一歩

今よく使っているプロンプトを1つ選び、過去に実際使った入力を5件集めて、上のテストケース表テンプレートの「入力」「満たすべき条件」の2列だけ埋めてみる。それだけで、次にプロンプトを直したときに何と何を比べればよいかの基準ができる。

## 関連トピック

- [点数法(ルーブリック採点)プロンプティング](./rubric-scoring-prompting.md) — 個々の出力を採点する物差しの作り方。本ページはその物差しを複数ケース・複数バージョンに反復適用する運用の話
- [メタプロンプティング](./meta-prompting.md) — プロンプトの改善案そのものをAIに作らせる技法。本ページの「バリアントを作る」工程と組み合わせて使える
- [プロンプトの基本構成要素](./prompt-basic-structure.md) — 検証対象となるプロンプトの型の基礎

## 更新履歴

### 2026-12-26: 終了した評価機能を整理し、ツール対応表を更新
- **内容**: Anthropic旧Workbench(8月17日)とOpenAIのEvals・Datasets・保存プロンプト(11月30日)の終了を反映し、代わりの手段を表にした。promptfooの料金区分(月額50ドルのTeamプランは料金ページから消えている)、Google AI StudioとGoogle Cloudの比較機能の混同を訂正。テストケース表をまとめて判定させるプロンプトを追加
- **出典**: [Deprecations(OpenAI)](https://developers.openai.com/api/docs/deprecations) / [Evals(OpenAI)](https://developers.openai.com/api/docs/guides/evals) / [Get started with Promptfoo(OpenAI)](https://developers.openai.com/api/docs/guides/promptfoo-codex) / [How do I use the playground?(Claude Help Center)](https://support.claude.com/en/articles/8606378-how-do-i-use-playground) / [Release notes(Claude Platform)](https://platform.claude.com/docs/en/release-notes/overview) / [Promptfoo Pricing](https://www.promptfoo.dev/pricing/) / [LangSmith Pricing](https://www.langchain.com/pricing) / [Google AI Studio の比較モード](https://developers.googleblog.com/ja/compare-mode-in-google-ai-studio) / [Compare prompts(Google Cloud)](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/compare-prompts)

### 2026-08-05: ツール横断の対応付けと注意点を最新化
- **内容**: 「ツール横断の対応付け」節を2026年8月時点の状況に更新。特にAnthropic Consoleの旧Workbench(Evaluateタブ含む)が2026年8月17日に廃止され、後継の刷新版Workbenchには保存済みプロンプト・バージョン履歴・evals結果が引き継がれないことを明記し、廃止前のエクスポートを促す注意点を追加。OpenAI Datasets(旧Evals)の項に、旧Evals画面からpromptfoo設定ファイルへ直接エクスポートできる公式移行導線があることを追記。promptfoo・LangSmithの料金・提供条件の文言を裏取りし直して確認済みである旨を明確化。Difyの項にv1.5.0で強化されたノード単位の実行結果自動保存(再実行なしでのステップ試行)を追記。「クラウド上のテスト環境は永続しない」という注意点を新設
- **出典**: [How do I use the Workbench? - Claude Help Center](https://support.claude.com/en/articles/8606378-how-do-i-use-the-workbench)
- **出典**: [Anthropic Revamps Workbench with New Build UI - TheWinCentral](https://thewincentral.com/anthropic-workbench-build-ui-update-claude-fable-5-fallback/)
- **出典**: [Deprecation notice: Evals will be shut down on November 30th, 2026 - OpenAI Developer Community](https://community.openai.com/t/deprecation-notice-evals-will-be-shut-down-on-november-30th-2026/1385537)
- **出典**: [Moving from OpenAI Evals to Promptfoo - OpenAI Cookbook](https://developers.openai.com/cookbook/examples/evaluation/moving-from-openai-evals-to-promptfoo)
- **出典**: [OpenAI to Acquire AI Security Startup Promptfoo - SecurityWeek](https://www.securityweek.com/openai-to-acquire-ai-security-startup-promptfoo/)
- **出典**: [LangSmith Pricing Explained (2026) - Inference.net](https://inference.net/content/langsmith-pricing/)
- **出典**: [Dify 1.5.0: Real-Time Workflow Debugging That Actually Works - Dify Blog](https://dify.ai/blog/dify-1-5-0-real-time-workflow-debugging-that-actually-works)

### 2026-07-06: 初版執筆
- **内容**: プロンプトの検証・反復改善ワークフロー(テストケース設計、A/Bでのバリアント比較、モデルアップグレード時の再検証、軽量バージョン管理)を整理。回帰テストの考え方とモデル・プロンプト変更を同時に行わない原則、コピペで使えるテストケース表・比較プロンプトのテンプレート、ChatGPT/Claude/Gemini(チャット)/Google AI Studio Compareモード/Anthropic Console Evaluateタブ/OpenAI Datasets(旧Evals、2026年11月終了予定)/promptfoo(2026年3月OpenAIが買収)/LangSmith/Difyの対応表を作成
- **出典**: [Evaluate prompts in the developer console - Anthropic](https://www.anthropic.com/news/evaluate-prompts)
- **出典**: [Using the Evaluation Tool - Claude Platform Docs](https://docs.anthropic.com/en/docs/test-and-evaluate/eval-tool)
- **出典**: [Working with evals - OpenAI API](https://developers.openai.com/api/docs/guides/evals)
- **出典**: [Getting started with datasets - OpenAI API](https://developers.openai.com/api/docs/guides/evaluation-getting-started)
- **出典**: [OpenAI Evals Platform, Agent Builder, and Reusable Prompts Deprecated: November 2026 Shutdown - TheRouter.ai](https://therouter.ai/news/openai-evals-agent-builder-prompts-deprecation-november-2026/)
- **出典**: [Compare Mode in Google AI Studio - Google Developers Blog](https://developers.googleblog.com/compare-mode-in-google-ai-studio/)
- **出典**: [Compare prompts - Vertex AI, Google Cloud Docs](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/compare-prompts)
- **出典**: [Promptfoo is joining OpenAI - Promptfoo Blog](https://www.promptfoo.dev/blog/promptfoo-joining-openai/)
- **出典**: [OpenAI to acquire Promptfoo - OpenAI](https://openai.com/index/openai-to-acquire-promptfoo/)
- **出典**: [Promptfoo Pricing](https://www.promptfoo.dev/pricing/)
- **出典**: [LangSmith Plans and Pricing - LangChain](https://www.langchain.com/pricing)
- **出典**: [Build prompts faster and compare in LangSmith Playground - LangChain Changelog](https://changelog.langchain.com/announcements/build-prompts-faster-and-compare-in-langsmith-playground)
- **出典**: [Manage prompts - Docs by LangChain](https://docs.langchain.com/langsmith/manage-prompts)
- **出典**: [プレビューとデバッグ - Dify Docs](https://docs.dify.ai/ja-jp/guides/workflow/debug-and-preview)
- **出典**: [ステップ実行 - Dify Docs](https://docs.dify.ai/ja-jp/guides/workflow/debug-and-preview/step-run)
- **出典**: [AIプロンプト管理方法まとめ - GLASS BLOG](https://glass-inc.jp/media/ai-prompt-management-guide/)
- **出典**: [Prompt Regression Testing 101 - Break the Build](https://www.breakthebuild.org/prompt-regression-testing-101-how-to-keep-your-llm-apps-from-quietly-breaking/)
