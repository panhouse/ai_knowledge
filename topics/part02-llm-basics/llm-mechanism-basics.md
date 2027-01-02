---
title: LLMの仕組み:確率的単語予測と学習プロセス
part: 2
chapter: 第1章 LLMの仕組み
tags: [LLM基礎, トークン, 学習プロセス, 生成AI]
created: 2026-07-05
updated: 2027-01-02
---

# LLMの仕組み:確率的単語予測と学習プロセス

## これは何か

AIはなぜ、自信ありげに間違えるのか。なぜ、同じ質問でも答えが変わるのか。どちらも故障ではなく、**LLM(大規模言語モデル)**の仕組みから起きることです。

LLMは、ここまでの文章を読んで「次に続きそうな言葉の断片」を予測し、それを1つずつつなげて文章を作ります。データベースから正解を探しているわけではありません。この違いが分かると、何を確認すればよいか、どう頼めばよいかを自分で判断できます。

## 仕組み・背景

### 文章ができるまで

「会議の資料を」まで書かれた文章を例にします。

| 順番 | AIがしていること | 例 |
|---|---|---|
| 1 | 文章を**トークン**(処理の単位になる断片)に分ける | 会議 / の / 資料 / を |
| 2 | 次に来る断片の候補と、その確からしさを計算する | 「作成」40%、「共有」25%、「印刷」10%… |
| 3 | 候補から1つ選び、文章の後ろに足す | 会議の資料を**共有** |
| 4 | 足した文章をもとに、2に戻る | 終わりの合図が出るまでくり返す |

(確からしさの数字は、説明用の例です)

ここから、よくある疑問の多くを説明できます。

- **答えが毎回変わる**: 3で、いつも1位の候補を選ぶとは限らないため
- **もっともらしく間違える**: 選ぶ基準が「正しいか」ではなく「続きとして自然か」だから
- **長い回答ほど時間と費用がかかる**: 1つずつ作るため

### モデルは2段階で作られる

| 段階 | すること | 身につくもの |
|---|---|---|
| 事前学習 | 大量の文章で「次の断片を当てる」練習をくり返す | 言葉づかい、一般的な知識 |
| 事後学習 | 人の評価や、正解が決まっている問題の採点を使って調整する | 指示に従う、丁寧に答える、順を追って解く |

事前学習には区切りの時期があり、それより後の出来事は知りません。この時期を**ナレッジカットオフ**と呼びます。

事後学習は、答え方も変えます。OpenAIの研究者らは2025年9月、正解した数だけで採点すると「分かりません」より当て推量のほうが得になり、それが間違いを減らしにくくしていると説明しました。

### 考えてから答えるモデル

今の主力モデルの多くは、答える前に「考える過程」を文章として作ります。これを**推論モデル**と呼びます。次の断片を予測する仕組みは同じで、答えの前に下書きを書いている状態に近いものです。計算や条件の多い判断に強くなりますが、時間と費用は増えます([推論モデルとは何か](reasoning-model-basics.md))。

### 足りない部分は、外の道具で補う

ChatGPTやClaudeなどの製品は、LLMだけで動いているわけではありません。

| LLMだけでは難しいこと | 補う機能 |
|---|---|
| 新しい情報を知る | Web検索 |
| 正確に計算する | プログラムを書いて実行する機能 |
| 社内の情報を知る | ファイルの添付、社内文書の検索([RAG](../part07-data-analysis/rag-basics.md)) |

「AIが最新のニュースに答えた」のは、モデルが知っていたのではなく、検索結果を読んで答えたからです。

## 使いどころ・使い分け

### 仕組みから考える、任せ方の目安

| 業務 | 任せ方 | 仕組みからの理由 |
|---|---|---|
| 文章の下書き、言い換え、案出し | そのまま任せる | 自然な続きを作るのが本来の得意分野 |
| 手元の資料の要約 | 資料を渡して任せ、要点を確認する | 材料が目の前にあると、想像で補う余地が減る |
| 法令、価格、他社の情報 | 検索させ、出典を開いて確認する | 記憶だけで答えると、古い情報や作り話が混ざる |
| 合計や集計 | プログラムで計算させる | 予測で数字を並べると、桁の多い計算で間違える |
| 毎回同じ結果が必要な処理 | 判定のルールを渡し、形式を固定する | 候補から選ぶ仕組みなので、自由に書かせるとぶれる |

### 一度に読める量(2027年1月2日時点)

AIが一度に扱える量を**コンテキストウィンドウ**と呼びます。入力と出力の合計で数えます。

| モデル | 一度に扱える量 | 1回の出力の上限 | 知識の区切り |
|---|---|---|---|
| Claude Fable 5.2 | 100万トークン | 12.8万トークン | 2026年6月 |
| Claude Opus 5.6・Sonnet 5.6 | 100万トークン | 12.8万トークン | 2026年10月 |
| Claude Haiku 5.5 | 100万トークン | 12.8万トークン | 2026年6月 |
| GPT-6.3 Astra・GPT-6 Luna | 105万トークン(入力は92.2万まで) | 12.8万トークン | 2026年5月18日 |
| GPT-6.2 Sol | 105万トークン(入力は92.2万まで) | 12.8万トークン | 2026年6月1日 |
| Gemini 4 Carbon・Gemini Helium | 約105万トークン | 標準で約6.6万トークン | 公式ページに記載なし |

この表はAPI(開発者向けの接続口)での値です。チャットの製品では、プランによって少なくなることがあります。

日本語は、1文字あたり1〜1.3トークンほどが目安です。100万トークンは数十万字にあたり、一般的な資料なら十分に入ります。ただし、**入ることと、正確に読めることは別**です。長い資料の真ん中にある情報は、見落とされやすくなります([コンテキストウィンドウの基本](context-window-basics.md))。

## 実務での使い方

### 仕組みに合わせた頼み方

| 起きること | 頼み方で防ぐ方法 |
|---|---|
| 知らないことを想像で埋める | 材料を渡し、「書かれていないことは『記載なし』と書く」と指定する |
| こちらの思い込みに合わせて答える | 自分の意見を先に書かない。反対の立場からの意見も出させる |
| 長い資料の途中を見落とす | 章ごとに分けて渡す。該当箇所を引用させてから答えさせる |
| 毎回、形式が変わる | 出力の見本を1つ付ける |

### コピペで使える指示文

資料をもとに答えさせるときの基本形です。

```
添付の資料だけを使って、質問に答えてください。

【答え方】
1. 答えの根拠になる文を、資料からそのまま引用する(ページ番号つき)
2. 引用した文だけをもとに、答えを3行以内で書く
3. 資料に答えがなければ、「資料に記載なし」と書く。推測で補わない
4. 資料以外の知識を使った部分があれば、「一般知識」と明記する

【質問】
(ここに質問を書く)
```

引用を先に書かせるのは、次に作る文章がその引用を踏まえたものになるからです。前から順に作る仕組みを利用しています。

### 社内で説明するときの言い方

- 「検索エンジンではなく、**続きを書くのがとても上手な人**。資料を渡せば正確になり、渡さなければ記憶と想像で書く」
- 「自信のある口調は、正しさの証拠ではない。口調も、自然な続きとして作られている」

## 注意点・よくある誤解

- **「AIに聞いたら、AIが正しいと言った」は確認にならない**: 同じ仕組みで、もっともらしい返事を作っているだけの場合がある。出典や元の資料で確かめる
- **「使えば使うほど、自社のことを学ぶ」は誤解**: 会話してもモデル自体はその場で変わらない。覚えているように見えるのは、メモリ機能などが過去の情報を文章として渡しているため
- **AIの「考えた過程」が、本当の理由とは限らない**: 表示された説明も、生成された文章である。判断の根拠は、元の資料で示す
- **「大きいモデルほど、どの業務でも良い」とは限らない**: 分類や短い要約なら、安い軽量モデルで足りることが多い
- **AIに自分のモデル名や知識の時期を尋ねない**: 間違えることがある。公式ページで確認する

## 最初の一歩

ふだんAIに頼んでいる質問を1つ選び、新しい会話を3つ開いて同じ文を入れてみてください。答えが変わる部分は、AIが「それらしい続き」で埋めている可能性が高い部分です。そこに材料か条件を足します。

## 関連トピック

- [トークンとは何か](what-are-tokens.md)
- [コンテキストウィンドウの基本](context-window-basics.md)
- [推論モデル(Reasoning Model)とは何か](reasoning-model-basics.md)
- [LLMの得意・不得意と挙動の特性](llm-strengths-and-limitations.md)
- [Transformer・Attention機構とスケーリング則の基本](transformer-attention-and-scaling-laws.md)
- [ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)

## 更新履歴

### 2027-01-02: 「よくある疑問を仕組みから説明する」構成に全面改訂し、モデル表を現行に更新
- **内容**: 文章ができるまでを4段階の例で説明し、答えが変わる理由・もっともらしく間違える理由に結びつけた。一度に扱える量の表をClaude Opus 5.6・GPT-6.3 Astra・Gemini 4 Carbonなど現行モデルに差し替え、知識の区切りの列を追加。資料をもとに答えさせる指示文を追加し、根拠の弱い日本語・英語の比較の数値と、延期中としていた旧モデルの記述を削除
- **出典**: [Claude Platform Docs: Models overview](https://platform.claude.com/docs/en/models/overview)、[OpenAI: GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra)、[OpenAI: GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol)、[OpenAI: GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna)、[Google: Gemini 4 Carbon](https://aistudio.google.com/docs/models/gemini-4-carbon)、[Google: Gemini Helium](https://aistudio.google.com/docs/models/gemini-helium)、[OpenAI: Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)

### 2026-09-27: モデル例をClaude Opus 5.5/GPT-6/Fable 5.1体制に更新し、トークナイザー変更とRLVRの効果を巡る研究動向を追記
- **内容**: コンテキストウィンドウ表を2026年9月時点の最新ラインナップ(Claude Fable 5.1[9月1日にFable 5から切替]・Opus 5.5[9月22日GA、Opus 5比約4割低コスト]・Sonnet 5[後継5.5は予告のみで未リリース]・Haiku 4.5、GPT-6 Astra/Sol/Luna[9月3〜4日・22〜23日GA、旧GPT-5.6系から置き換え]、Gemini 3.1 Pro)に更新。Gemini 3.5 Proは品質目標未達で延期が続き9月末時点も未リリースであることを反映。「トークンとは何か」「トークン数の目安」の節に、Claude Opus 4.7以降の新トークナイザーで同じ文章のトークン数が最大1.35倍程度増える(モデル世代をまたいだ単純比較はできない)点を追記。RLVRの解説に、2026年の研究では効果自体は認められつつも「新しい推論パターンの獲得」か「既存能力の強化・表面化」かで見解が割れているという論争を追記
- **出典**: [TechCrunch: Anthropic releases Opus 5.5 with lower prices and Fable-level performance](https://techcrunch.com/2026/09/22/anthropic-releases-opus-5-5-with-lower-prices-and-fable-level-performance/)、[Anthropic: Introducing Claude Fable 5.1 and Claude Mythos 5.1](https://www.anthropic.com/claude-fable-and-mythos-5-1)、[Anthropic Platform Docs: What's new in Claude Fable 5.1](https://platform.claude.com/docs/en/models/fable-5-1/whats-new-fable-5-1)、[eesel AI: Claude Fable 5.1 pricing, capabilities, and team fit](https://www.eesel.ai/blog/claude-fable-5-1)、[MarkTechPost: OpenAI Releases GPT-6 Astra](https://www.marktechpost.com/2026/09/03/openai-releases-gpt-6-astra-a-1-05m-context-computer-use-model-gated-behind-a-critical-cyber-threshold/)、[Handy AI: Model Drop — GPT-6 Sol & GPT-6 Luna](https://handyai.substack.com/p/model-drop-gpt-6-sol-and-gpt-6-luna)、[eesel AI: Gemini 3.5 Pro — is it out yet?](https://www.eesel.ai/blog/gemini-3-5-pro)、[Developers Digest: The Claude Tokenizer Change](https://www.developersdigest.tech/blog/claude-tokenizer-change-cost-impact)、[Sebastian Raschka: The State of Reinforcement Learning for LLM Reasoning](https://magazine.sebastianraschka.com/p/the-state-of-llm-reasoning-model-training)、[windowsforum.com: Claude Sonnet 5.5 Confirmed for Coming Weeks](https://windowsforum.com/news/claude-sonnet-5-5-confirmed-for-coming-weeks-specs-unannounced.445821/)

### 2026-08-05: モデル例をClaude Fable 5/Opus 5体制に更新し、RLVRの解説を追加
- **内容**: コンテキストウィンドウ表をAnthropicの現行ラインナップ(Claude Fable 5=最上位、Claude Opus 5=2026年7月24日GA、Sonnet 5、Haiku 4.5)に更新。Gemini 3.5 Proは2026年8月時点で複数回延期され未リリース(パートナーテスト段階)であることを明記し、未確定スペックを表から除外。アライメントの節にRLVR(Reinforcement Learning with Verifiable Rewards、検証可能な報酬による強化学習)を追加し、RLHF・DPO・RLAIF(振る舞いを整える)とRLVR(正解にたどり着く力を鍛える)の役割の違いを整理
- **出典**: [Anthropic「Models overview」](https://platform.claude.com/docs/en/about-claude/models/overview)、[TechCrunch: Google releases three new Gemini models — but no 3.5 Pro](https://techcrunch.com/2026/07/21/google-releases-three-new-gemini-models-but-no-3-5-pro/)、[Axios: Google releases series of new cheaper Gemini models](https://www.axios.com/2026/07/21/google-gemini-ai-models)、[llm-stats.com: Post-Training in 2026 — GRPO, DAPO, RLVR & Beyond](https://llm-stats.com/blog/research/post-training-techniques-2026)、[Turing Post: Reasoning RL in 2026 — GRPO, DPO, RLVR, Agentic PO & Beyond](https://www.turingpost.com/p/reasoning-rl-in-2026)

### 2026-07-21: モデル名・アライメント手法・MoEの記述を最新化
- **内容**: コンテキストウィンドウ比較表をGPT-5.6(Sol/Terra/Luna、2026年7月9日GA)・Gemini 3.1 Pro/3.5 Pro(2026年6月GA、200万トークン)の最新名称に更新。アライメント手法をRLHF単独の説明からDPO・RLAIF・GRPOも含む記述に拡張し、MoE(専門家混合)による「パラメータ数と実計算量は別物」という論点を新設。推論モデル・Transformer解説ページへの関連リンクを追加
- **出典**: [OpenAI「Introducing GPT-5.6」](https://openai.com/index/gpt-5-6/)、[TechCrunch: OpenAI launches its new family of models with GPT-5.6](https://techcrunch.com/2026/07/09/openai-launches-its-new-family-of-models-with-gpt-5-6/)、[Google DeepMind: Gemini 3.1 Pro Model Card](https://deepmind.google/models/model-cards/gemini-3-1-pro/)、[The AI Rankings: Gemini 3.5 Pro](https://theairankings.com/google/gemini-3-5-pro/)、[Anthropic: Introducing Claude Sonnet 5](https://www.anthropic.com/news/claude-sonnet-5)、[Datastudios: Claude Haiku 4.5 context window](https://www.datastudios.org/post/anthropic-claude-haiku-4-5-how-the-200k-context-window-and-64k-output-limit-shape-long-form-work-d)、[TensorOps: LLM Mixture of Experts Explained — A 2026 Field Guide](https://tensorops.ai/blog/what-is-mixture-of-experts-llm)、[Turing Post: DPO vs RLHF vs RLAIF](https://www.turingpost.com/p/rlhfvariants)、[philschmid: Bite - How Deepseek R1 was trained](https://www.philschmid.de/deepseek-r1)

### 2026-07-06: 重複ページの統合
- **内容**: 重複していた llm-tokenization-and-prediction.md を本ページに統合(トークン固有の記述は what-are-tokens.md 側に移管)。BPEの一言説明と「自己回帰的生成」の用語を追加し、関連トピックにトークン解説ページへのリンクを追加
- **出典**: [OpenAI Help Center: トークンとは何ですか？](https://help.openai.com/ja-jp/articles/4936856-what-are-tokens-and-how-to-count-them)

### 2026-07-05: 初版執筆
- **内容**: LLMの次トークン予測(確率的生成)の仕組み、事前学習とRLHFの役割分担、トークンの概念と日本語・英語のトークン化の違い、主要LLM(Claude/GPT/Gemini)のコンテキストウィンドウの目安(2026年7月時点)、Lost in the Middle現象を整理
- **出典**: [Qiita「なぜ日本語はAIにとって"高価"なのか」](https://qiita.com/dennis_wang/items/d132f5114df6e4a7fdc8)、[AITC(電通総研)「生成AIにおける『トークン』とは？」](https://aitc.dentsusoken.com/column/what-is-a-token-in-generative-ai/)、[みうのAIテックブログ「日本語は1文字3トークン？」](https://miu-ai-techblog.com/tokenizer_and_bpe/)、[Anthropic Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)、[OpenAI Developers「GPT-5.5」](https://developers.openai.com/api/docs/models/gpt-5.5)、[Thinkpeak AI「Gemini 3 Context Window」](https://thinkpeak.ai/gemini-3-context-window-size-1-2m-tokens/)、[学べるブログ「事前学習とファインチューニングの違い」](https://manabinoba.blog/llm-pretraining-finetuning/)、[SBビジネスIT「RLHFとは」](https://www.sbbit.jp/article/cont1/126553)、[ITmedia「言語生成AIの入力文、最初と最後に重要情報を」](https://www.itmedia.co.jp/news/articles/2307/18/news040.html)、[Qiita「コンテキストウィンドウの罠」](https://qiita.com/ktdatascience/items/c134a55e2246a52a34b7)
