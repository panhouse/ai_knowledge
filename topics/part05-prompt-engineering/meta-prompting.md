---
title: "メタプロンプティング"
part: 5
chapter: 第4章 エージェント的手法
tags: [プロンプトエンジニアリング, メタプロンプティング, プロンプト改善, システムプロンプト, カスタム指示]
created: 2026-07-06
updated: 2026-12-26
---

# メタプロンプティング

## これは何か

プロンプトを書いても、最初の一発で満足のいく出力が出ることは少ない。「なんとなく惜しい」結果を前に、どこを直せば良くなるのか分からず、場当たり的に言葉を変えて何度も打ち直す──という経験は多くの人にあるはずだ。メタプロンプティング(meta-prompting、「プロンプトについてのプロンプト」)とは、プロンプトの中身(タスクそのものへの指示)を直接工夫するのではなく、**AI自身に「良いプロンプトとは何か」を判断させ、プロンプトの設計・改善をAIにやらせる**手法である。「AIに仕事を頼む」のではなく「AIに、AIへの指示書の書き方を手伝わせる」、一段上のレイヤーの使い方だと考えるとわかりやすい。

## 仕組み・背景

良いプロンプトには、役割・タスク・背景・出力形式・制約・例示といった型がある([プロンプトの基本構成要素](./prompt-basic-structure.md)を参照)。LLM(大規模言語モデル)はこの「型」自体も学習データから知っているため、次の2つの使い方が可能になる。

1. **プロンプトの生成**: 「〇〇をするプロンプトを書いて」と頼むと、AIが役割・タスク・出力形式などの型を自動で当てはめた下書きを作ってくれる
2. **プロンプトの改善(批評・添削)**: 既存のドラフトプロンプトを渡し、「曖昧な指示・欠けている出力形式・矛盾した制約はどこか」を指摘・修正させる

これは学術的には「メタプロンプティング」という言葉で2つの異なる意味で使われてきた点に注意が必要だ。

- **(a) 実務でよく使われる意味**: タスク用のプロンプトを、AIを使って作成・改善すること。本ページで扱う中心的な意味であり、OpenAIやAnthropicが自社ツールで「meta-prompt」と呼んでいるのもこちらに近い
- **(b) 学術的な意味(タスク非依存の思考の型)**: 2024年にStanford大学の研究者らが発表した論文"Meta-Prompting: Enhancing Language Models with Task-Agnostic Scaffolding"で定義された技法。これは特定タスクのお手本(few-shotの例)を与える代わりに、「1つのモデルに『指揮者』の役割を与え、サブタスクごとに専門家役のインスタンスへ振り分け、検証させながら統合する」という**タスクの内容に関わらず使える汎用の思考の枠組み(scaffolding)**をプロンプトとして与える手法を指す。論文では、Game of 24(4つの数字を24にするパズル)・将棋のチェックメイト問題・Pythonプログラミングパズルの平均で、通常のプロンプトより17.1%、動的な専門家プロンプティングより17.3%高い成績を報告している。この(b)は複数回のAPI呼び出しと役割分担の制御が前提の高度な手法で、チャット画面での一発利用を想定した設計ではない。

ビジネスパーソンが日常的に使えて効果も大きいのは(a)であり、本ページも主にこちらを解説する。(b)は「そういう学術的な概念もある」という程度の理解で十分だ。

なお、メタプロンプティングは[ロール(役割)プロンプティング](./role-prompting.md)や[Chain-of-Thought(CoT)プロンプティング](./chain-of-thought-prompting.md)とは狙う対象のレイヤーが異なる。ロールプロンプティングやCoTは「タスクの答えの質」を上げる工夫であり、プロンプトの本文に直接書き込む。メタプロンプティングは「そのプロンプト自体の設計」を上げる工夫であり、いわば一段上から見て、必要ならロールプロンプティングやCoTの指示を後から追加させる側に立つ。

## 使いどころ・使い分け

メタプロンプティングは「プロンプトを作る・直す」という追加の一手間が発生するため、すべてのプロンプトに使う必要はない。

| 状況 | メタプロンプティングの価値 | 理由 |
|---|---|---|
| 何度も使い回すシステムプロンプト・カスタム指示(スキル、プロジェクトの指示欄、Copilotのエージェントなど) | 高い | 一度きちんと作り込めば以後ずっと効果が続く。改善の手間を掛ける価値がある |
| 社内で繰り返し使うテンプレート(問い合わせ分類、レポート生成など) | 高い | 精度のばらつきが業務全体に影響するため、事前に磨き込む価値が大きい |
| 一度きりの雑談・単発の質問 | 低い | 改善の手間に対してリターンが小さい。素直に聞き直す方が早い |
| そもそも「何をしたいか」自体が曖昧なタスク | 低い(効果なし) | メタプロンプティングは「プロンプトの書き方」を直すものであり、タスクの目的や成功基準が定まっていない問題は、プロンプトをどれだけ磨いても解決しない。まず人間が要件を明確にすることが先 |
| 出力の精度が伸び悩んでいて、原因がプロンプトの構造にありそうな場合 | 高い | 「役割が抜けている」「出力形式が指定されていない」など、書いた本人が気づきにくい欠落をAIに指摘させられる |

判断の目安は「このプロンプトを今後何度使うか」と「問題はタスクの定義ではなくプロンプトの書き方にあるか」の2点である。

## 実務での使い方

### コピペで使える実例(1): ゼロから書いてもらう(プロンプト生成)

タスクの内容だけ分かっていて、プロンプトの型を考えるのが面倒なときに使う。

```
あなたはプロンプトエンジニアリングの専門家です。
以下のタスクを実行するための、質の高いプロンプトを1つ作成してください。

【実現したいタスク】
[ここに達成したいことを書く]
例)カスタマーサポートに来た問い合わせメールを読んで、
   「請求」「不具合報告」「機能要望」「その他」の4種類に分類し、
   分類理由も一言添えてほしい。

【プロンプトに含めてほしい要素】
- 役割設定
- タスクの具体的な指示
- 期待する出力形式(分類名と理由をセットで返す形)
- 判断に迷った場合の扱い(例: 複数のカテゴリに当てはまる場合はどうするか)
- 2〜3個の例示(few-shot)

作成したプロンプトの後に、「なぜこの構成にしたか」を3行程度で説明してください。
```

### コピペで使える実例(2): 既存プロンプトを添削してもらう(プロンプト改善)

すでに使っているプロンプトの精度が伸び悩んでいるときに使う。ドラフトを貼るだけでよい。

```
あなたはプロンプトエンジニアリングの専門家です。
以下は、私が実際にAIに使っているプロンプトのドラフトです。
このプロンプトを診断し、改善してください。

【診断してほしい観点】
1. 曖昧な指示(複数の解釈ができる表現)はどこか
2. 欠けている要素(役割・出力形式・制約・例示など)はないか
3. 矛盾した指示(例: 「簡潔に」と言いながら「詳しく」も求めている等)はないか
4. 出力形式が明確に指定されているか

【出力してほしい形】
- 上記1〜4の指摘を箇条書きで
- 指摘を反映した改善版プロンプトの全文
- 変更した理由の要約(3行程度)

【診断対象のプロンプト】
"""
[ここに今使っているプロンプトを貼り付ける]
"""
```

### コピペで使える実例(3): 実際の出力を見せてピンポイントで改善させる

メタプロンプティングは「プロンプトの見た目」だけを整えても、実際のAIの出力を見て初めて分かる欠陥がある。ドラフトと一緒に、実際に生成された(理想と違う)出力例も渡すと改善の精度が上がる。

```
以下のプロンプトを、実際にAIに投げたときの出力に問題がありました。
プロンプトのどこが原因でこの問題が起きたのかを分析し、
プロンプトを改善してください。

【使ったプロンプト】
"""
[プロンプト本文]
"""

【実際の出力】
"""
[実際に返ってきた出力]
"""

【期待していた出力との違い】
[例: 出力が長すぎた/口調が硬すぎた/分類が漏れていた 等]

改善版のプロンプト全文と、変更点の説明をお願いします。
```

### コピペで使える実例(4): うまくいったやり取りから、使い回せる指示書を作らせる

何度かやり直してようやく満足な出力が出たら、そのチャットの最後に続けて送る。
修正のやり取りの中に、自分でも言葉にしていなかった基準が残っているためである。

```
ここまでのやり取りをもとに、次回から一度で同じ品質を出すための指示書を作ってください。

- 私が途中で直しを頼んだ点は、最初から守るべきルールとして書く
- 今回限りの情報(固有名詞・日付・数値)は [ ] の空欄に置き換える
- 「どういうときに使う指示書か」を冒頭に2文以内で書く
- 私の好みか、一般的なルールか判断できない点は、書き込まずに質問する

最後に、この指示書だけを渡された別のAIが迷いそうな箇所を3つ挙げてください。
```

できた指示書は、下の表の「スキル」や、プロジェクトの指示欄に保存すると次から貼り付けずに済む。

### ツール横断の対応付け(2026年12月時点)

「AIに指示書を書かせる」機能は、2026年に置き場所が大きく変わった。
**GPTs・Gem・旧Workbenchを前提にした古い手順は、そのままでは動かない**。

**一般ユーザー向け(チャット画面)**

| ツール | いま使う機能 | 場所・使い方 |
|---|---|---|
| ChatGPT | スキル作成(skill-creator) | プラグインの一覧で「Skills」タブ→「Add」→「Create with chat」。チャットで「スキルを作って」と頼んでもよい。質問に答えていくと指示書ができる。公式ヘルプの対象はBusiness・Enterprise・Healthcare・Edu |
| Gemini | スキル | gemini.google.com のサイドバー「カスタマイズ」→「スキル」→「作成」。手動で書く方法のほか、チャットで「次の手順に沿ってスキルを作成して」と頼む方法がある。個人アカウントは18歳以上が対象 |
| Claude | スキル、またはプロジェクトの指示欄 | 上のコピペ例をチャットに送り、できた指示文を保存する。スキルは全プランで使える(コード実行の有効化が必要) |
| Microsoft 365 Copilot | エージェントビルダー | 作りたいものを会話で説明すると、名前・説明・指示の下書きができる |

どの器を選ぶかは[カスタムAI機能の比較と使い分け](../part06-custom-ai/custom-ai-tools-comparison.md)を参照。
**専用の画面がなくても、上のコピペ例(1)〜(4)を普通のチャットに貼れば同じことができる。**

**開発者向け(API)**

| 提供元 | いま使えるもの | 終了したもの |
|---|---|---|
| OpenAI | Playgroundの「Generate」ボタン。タスクの説明から、プロンプト・関数の定義・出力の型を作る。中で使っているメタプロンプトの全文も公式ドキュメントで読める | 保存したプロンプトをIDで呼び出す機能(`/v1/prompts`)と、評価画面のプロンプト最適化機能は2026年11月30日に終了。公式は、プロンプトをコードの中で版管理するよう案内している |
| Anthropic | 公式の手順書(Claude Cookbookの「metaprompt」ノートブック)。タスクの説明から最初の下書きを作る | 旧Workbenchと、プロンプトの生成・改善・ひな形化のAPIは2026年8月17日に終了。後継の「playground」では、プロンプトや変数の保存ができない |
| Google Cloud | プロンプト オプティマイザー。①その場で1つ直す方式、②うまくいかなかった例と指摘を渡して直す方式、③正解データを使って繰り返し調整する方式の3つがある | — |

## 注意点・よくある誤解

- **タスクの定義が曖昧なままでは効果が出ない**: メタプロンプティングはあくまで「プロンプトの書き方」を直す技術であり、「何を達成したいか」自体が定まっていないタスクには効かない。まず自分の中で「成功とは何か」を一言で言えるようにしてから、AIに改善を頼む方が近道
- **改善を繰り返すほど良くなるわけではない**: 「もっと詳しく」「もっと厳密に」と改善を重ねると、プロンプトが過剰に長く複雑になり(いわゆるオーバーエンジニアリング)、逆に指示が読みにくくなって精度が落ちることがある。1〜2回の改善サイクルで一度実際の出力を確認し、それ以上は「本当に必要な変更か」を見極める
- **プロンプト単体の見た目の良さで判断しない**: メタプロンプティングで作った・直したプロンプトが「型として整っている」ことと、「実際のタスクで良い出力が出る」ことは別問題。上のコピペ例(3)のように、実際に生成させた出力を見せてフィードバックさせるサイクルを1〜2回挟むと実務での精度が上がりやすい
- **改善後のプロンプトを鵜呑みにしない**: AIが提案した改善版プロンプトにも、意図と違う制約や余計な前提が混ざることがある。特に業務で繰り返し使うシステムプロンプト・カスタム指示は、採用前に人間が一度読み通し、業務の実態と食い違う指示がないか確認する
- **繰り返し使わないプロンプトにまで使うのは非効率**: 単発の質問1つのためにプロンプトを生成・添削させると、往復の手間と処理コストがかえって増える。使い回す前提のプロンプトに絞って使うのがコスト対効果の良い運用

## 最初の一歩

今使っている中で「何度も使い回しているのに、なんとなく精度が安定しない」プロンプト(問い合わせ分類、メール下書き用のカスタム指示など)を1つ選び、上のコピペ例(2)の添削プロンプトに貼り付けて、AIが指摘した欠落・矛盾を確認してみるとよい。

## 関連トピック

- [プロンプトの基本構成要素](./prompt-basic-structure.md) — メタプロンプティングがチェックする「型」そのものの解説
- [ロール(役割)プロンプティング](./role-prompting.md) — タスク本文への工夫。メタプロンプティングはこれを後から追加させる側
- [Chain-of-Thought(CoT)プロンプティング](./chain-of-thought-prompting.md) — タスク本文への工夫。メタプロンプティングの改善結果に含まれることがある
- [Tree of Thought(ToT)プロンプティング](./tree-of-thought-prompting.md)

## 更新履歴

### 2026-12-26: 終了した機能を取り除き、ツール対応表を全面更新
- **内容**: GPTsの作成画面、GemのGem作成画面、Anthropicの旧Workbench(プロンプト生成・改善ツール、2026年8月17日終了)を前提にした記述を削除し、スキルを中心にした2026年12月時点の対応表に差し替え。OpenAIの保存プロンプトと最適化機能の終了(11月30日)も反映。うまくいったやり取りから指示書を作らせる実例(4)を追加
- **出典**: [Skills in ChatGPT(OpenAI Help)](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) / [Creating and editing GPTs(OpenAI Help)](https://help.openai.com/en/articles/8554397-creating-a-gpt) / [Prompt generation(OpenAI)](https://developers.openai.com/api/docs/guides/prompt-generation) / [Deprecations(OpenAI)](https://developers.openai.com/api/docs/deprecations) / [Release notes(Claude Platform)](https://platform.claude.com/docs/en/release-notes/overview) / [Prompt engineering overview(Claude)](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) / [Gem からスキルへの移行(Google)](https://support.google.com/gemini/answer/18560919?hl=ja) / [Optimize prompts(Google Cloud)](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/prompt-optimizer)

### 2026-08-03: 「ツール横断の対応付け」を最新化
- **内容**: 各社の専用機能の2026年8月時点の状況を確認して更新。OpenAIはChat PlaygroundがPrompts Playgroundに改称され、Generate機能の土台となるMeta-Promptが2026年4月に刷新されたことを追記。Anthropic Consoleは2026年7月に追加された「例示管理(Examples)」機能(Workbenchで入出力ペアを構造化管理)を追記。Vertex AI Prompt Optimizerが2026年8月時点で一般提供(GA)済みであることと、データ駆動型最適化(正解データを使う方式)がゼロショット最適化と並ぶ2方式目として提供されていることを追記。ChatGPT GPT Builderへの導線表記を実際の画面遷移(「GPTを探す」→「作成」)に合わせて修正。Claudeの現状(専用ボタン未提供)は2026年8月時点でも変わらないことを確認
- **出典**: [Improve your prompts in the developer console - Claude by Anthropic](https://claude.com/blog/prompt-improver)
- **出典**: [Prompt generation - OpenAI API Platform Docs](https://developers.openai.com/api/docs/guides/prompt-generation)
- **出典**: [The Chat Playground is now the Prompts Playground - OpenAI Developer Community](https://community.openai.com/t/the-chat-playground-is-now-the-prompts-playground/1142740)
- **出典**: [Data-driven prompt optimizer - Google Cloud Vertex AI Docs](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/data-driven-optimizer)
- **出典**: [Optimize prompts for text generation with Vertex AI - Google Cloud Docs](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/samples/generativeaionvertexai-prompt-optimizer)
- **出典**: [カスタム Gem 作成のヒント - Gemini アプリ ヘルプ](https://support.google.com/gemini/answer/15235603?hl=ja)

### 2026-07-06: 初版執筆
- **内容**: メタプロンプティングの定義(実務的な「プロンプト生成・改善」と学術的な「タスク非依存の思考の枠組み」の2つの意味を整理)、使いどころの判断基準、コピペで使える生成・改善・出力フィードバック型の3プロンプト例、OpenAI Playground/Anthropic Console/Vertex AI Prompt Optimizer/ChatGPT GPT Builder/Gemini Gemの「魔法の杖」の対応表、オーバーエンジニアリングやタスク定義の曖昧さに関する注意点を執筆
- **出典**: [Meta-Prompting: Enhancing Language Models with Task-Agnostic Scaffolding (arXiv:2401.12954)](https://arxiv.org/abs/2401.12954)
- **出典**: [Prompt generation - OpenAI API Platform Docs](https://platform.openai.com/docs/guides/prompt-generation)
- **出典**: [Enhance your prompts with meta prompting - OpenAI Cookbook](https://developers.openai.com/cookbook/examples/enhance_your_prompts_with_meta_prompting)
- **出典**: [Improve your prompts in the developer console - Anthropic](https://www.anthropic.com/news/prompt-improver)
- **出典**: [Generate better prompts in the developer console - Anthropic](https://www.anthropic.com/news/prompt-generator)
- **出典**: [Use our prompt improver to optimize your prompts - Claude Platform Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-improver)
- **出典**: [Announcing Vertex AI Prompt Optimizer - Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/announcing-vertex-ai-prompt-optimizer)
- **出典**: [A Complete Guide to Meta Prompting - PromptHub](https://www.prompthub.us/blog/a-complete-guide-to-meta-prompting)
- **出典**: [Creating a GPT - OpenAI Help Center](https://help.openai.com/en/articles/8554397-creating-a-gpt)
- **出典**: [Tips for creating custom Gems - Gemini Apps Help (Google)](https://support.google.com/gemini/answer/15235603?hl=en)
- **出典**: [Anthropic's new AI tools promise to simplify prompt writing and boost accuracy by 30% - VentureBeat](https://venturebeat.com/ai/anthropic-new-ai-tools-promise-to-simplify-prompt-writing-and-boost-accuracy-by-30)
