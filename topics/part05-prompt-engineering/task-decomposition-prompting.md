---
title: "タスク分解プロンプティング(複雑な依頼をステップに分ける技法)"
part: 5
chapter: 第4章 エージェント的手法
tags: [プロンプトエンジニアリング, タスク分解, プロンプトチェイニング, 確認ポイント, ワークフロー]
created: 2026-07-06
updated: 2027-01-02
---

# タスク分解プロンプティング(複雑な依頼をステップに分ける技法)

## これは何か

「この決算資料を要約して、課題を洗い出して、改善提案までまとめて」と一度に頼むと、前半の要約の間違いに気づかないまま、提案まで出来上がってしまうことがあります。**タスク分解**は、大きな依頼をいくつかの工程に分け、途中の結果を確かめながら進める方法です。

以前は、AIが一度に多くの仕事をこなせないことへの対策でした。今の主力モデルは、複数の工程を自分で計画して進められます。そのため、分ける目的は**人が途中で確かめること**に移っています。このページでは、どこで分け、何を確かめるかを説明します。

## 仕組み・背景

### 今も分ける理由

Anthropicの公式ガイドは、現行のClaudeは複数の工程にわたる推論の大半を内部で処理するとしたうえで、工程を分けて呼び出す方法が役立つ場面を2つ挙げています。

- 途中の結果を確かめたいとき
- 決まった手順を必ず守らせたいとき

OpenAIのGPT-6の公式ガイドも、細かすぎる手順はかえって結果を悪くすることがあると説明しています。勧めているのは、欲しい成果と完了の条件を先に書き、手順は間違えると困る部分だけ書くことです。

### 分ければよいとは限らない

情報を小出しにすると、AIの精度は落ちます。2025年5月に公開された研究では、20万件を超える会話の模擬実験で、同じ内容を1回で伝えた場合より、何回かに分けて伝えた場合のほうが成績が6種類の作業の平均で39%低くなりました。早い段階で間違った前提を置き、そのまま戻れなくなることが原因の一つとされています。

2025年のモデルでの結果なので、数値は目安です。ここから言えるのは、**分けるのは作業であって、情報ではない**ということです。目的・資料・条件は最初に全部渡し、作業だけを区切ります。

### 似た手法との違い

| 手法 | 分けるもの | 次に進む判断をする人 |
|---|---|---|
| タスク分解 | 依頼(工程と成果物) | 人、または決めておいた条件 |
| [Chain-of-Thought](chain-of-thought-prompting.md) | 1回の回答の中の考え方 | AI |
| [ReAct](react-prompting.md) | 調べる・考えるの繰り返し | AI |

## 使いどころ・使い分け

| 依頼の性質 | 進め方 |
|---|---|
| 言い換え、短い要約など、1回で終わる | 分けない |
| 工程は多いが、間違えてもすぐ直せる(社内の下書きなど) | 分けない。成果と完了の条件を書いて一度に頼む |
| 前の工程の間違いが、後の全部に響く(数字の抽出→分析→提案) | **響く工程の直後で止める** |
| 社外に出す、契約や金額に関わる | 止めて、人が承認してから進める |
| 手順が規程で決まっている | 手順を番号付きで書き、順番を守らせる |
| 同じ流れを毎週・毎月くり返す | ワークフローのツールで工程を固定する |
| 調べてみないと次が決まらない | 分けずに、調査の目的と終わりの条件を渡す |

分ける場所は、次の質問で決めます。**「ここが間違っていたら、後は全部やり直しになるか」**。「はい」と答えた工程の直後だけで止めれば十分です。

## 実務での使い方

### パターン1: 一度に渡し、確認ポイントで止める(基本形)

ふだんの業務では、これが最も使いやすい形です。資料と条件は最初に全部渡し、止まる場所だけを指定します。

```
【目的】来週の役員会で、来期の重点施策を3つに絞るための資料を作ります。
【読む人】役員5名。数字の根拠を必ず聞かれます。
【完了の条件】
・A4で2ページ以内
・すべての数字に、資料のページ番号が付いている
・施策ごとに、費用・効果・リスクがそろっている

【進め方】
1. 資料から、判断に使う数字を表に抜き出す
   → ここで止めて、私の確認を待ってください
2. 確認後、課題を最大5つに整理し、施策を3つ提案する
3. 完了の条件を1つずつ点検し、満たしていない点があれば報告する

資料に書かれていない数字は作らず、「記載なし」としてください。

【資料】
(添付、または貼り付け)
```

1で止めるのは、数字の間違いが課題と提案のすべてに響くからです。表なら、元の資料と数分で突き合わせられます。

### パターン2: 確かめた結果だけを、新しい会話に渡す

会話が長くなると、途中の誤りや古い案に引きずられます。工程が大きく変わるときは、確定した内容だけを新しい会話に移します。

```
ここまでで確定した内容を、別の会話に引き継げるようにまとめてください。

・目的と完了の条件
・確定した事実と数字(出典のページ番号つき)
・決めたことと、その理由
・まだ決まっていないこと
・採用しなかった案(同じ提案を避けるため)
```

出力を自分で確認してから、新しい会話の最初に貼ります。

### パターン3: 作る役と点検する役を分ける

Anthropicの公式ガイドは、よく使う分け方として「下書き→基準に照らした点検→修正」を挙げています。点検は、下書きを作った会話とは別の会話で行うと、書いた側の前提に引きずられにくくなります。

```
あなたは点検の担当です。次の文書を、下の基準だけで点検してください。
書き直しはせず、問題のある箇所を表にしてください。

【基準】
1. 元の資料にない数字や事実が書かれていないか
2. 「誰が・いつまでに・何をするか」がそろっているか
3. 読む人が知らない略語が、説明なしで使われていないか

| 箇所(原文を引用) | 基準の番号 | 問題 | 直し方の案 |
|---|---|---|---|

問題がなければ「指摘なし」と書いてください。

【元の資料】
【点検する文書】
```

### パターン4: くり返す業務は、ツールで工程を固定する

週次報告や問い合わせの仕分けなど、毎回同じ流れの業務は、[Difyワークフロー](../part10-nocode-lowcode/dify-workflow-basics.md)や[n8n](../part10-nocode-lowcode/n8n-basics.md)で工程ごとに部品(ノード)を分けます。

- **工程ごとにモデルを変えられる**: 分類は安い軽量モデル、提案は上位モデルにする
- **機械的な確認を挟める**: 「金額の欄が空なら止める」のように、AIに頼らず条件で判定する
- **どこで間違えたかが分かる**: 工程ごとの結果が記録に残る

### ツールごとの進め方

| やりたいこと | ChatGPT・Claude・Geminiのチャット | 自動化ツール |
|---|---|---|
| 途中で確かめる | 依頼文に「ここで止めて確認を待つ」と書く | 承認の工程を挟む |
| 計画を先に見る | 「まず計画だけ出してください」と書く。調査機能(Deep Research)では、開始前に計画が表示されることが多い | 画面上の流れ図がそのまま計画になる |
| 点検を分ける | 新しい会話を開く | 点検用の工程を追加する |

AIが出した計画は、次の3点を見て承認します。**抜けている工程はないか、止まる場所は適切か、元に戻せない操作(送信・削除・購入)が承認なしで含まれていないか**。

## 注意点・よくある誤解

- **細かく分けるほど良い、は誤解**: 分けた数だけ、待ち時間と確認の手間が増える。確認しない区切りは、なくしてよい
- **「後で資料を送ります」と言って始めない**: 足りない情報をAIが想像で埋め、その前提が残ることがある。資料がそろってから始める
- **止めたのに確認しなければ意味がない**: 何を見るかを先に決める。数字なら元資料との突き合わせ、方針なら目的とのずれ
- **途中で方針が変わったら、新しい会話にする**: 古い指示と新しい指示が混ざると、どちらに従うかが安定しない
- **細かい手順書を使い回さない**: 以前のモデルに合わせた長い手順は、今のモデルでは妨げになることがある。一度、成果と完了の条件だけで試して比べる

## 最初の一歩

次に工程の多い依頼をするとき、依頼文に「1が終わったら止めて、私の確認を待ってください」と1行加えてください。止める場所は、間違えると後が全部やり直しになる工程の直後にします。

## 関連トピック

- [Chain-of-Thought(CoT)プロンプティング](chain-of-thought-prompting.md)
- [ReAct(Reasoning and Acting)プロンプティング](react-prompting.md)
- [Difyワークフローの基本](../part10-nocode-lowcode/dify-workflow-basics.md)
- [n8nの基本](../part10-nocode-lowcode/n8n-basics.md)
- [Human-in-the-Loopの基本](../part12-business-practice/human-in-the-loop-basics.md)
- [AIエージェントとは何か](../part11-ai-agents/ai-agent-basics.md)

## 更新履歴

### 2027-01-02: 「人が途中で確かめるために分ける」を軸に全面改訂
- **内容**: 現行モデルは複数の工程を内部で処理できるという公式ガイドの説明に合わせ、分ける目的を見直し。情報を小出しにすると精度が落ちるという研究を踏まえ、「資料と条件は最初に全部渡し、確認ポイントで止める」を基本形に変更。会話の引き継ぎ・点検役を分けるプロンプトを追加し、提供状況を確認できないChatGPT WorkのPlan modeの記述を削除
- **出典**: [Claude Platform Docs: Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)、[OpenAI: A model guide for the GPT-6 family](https://openai.com/index/practical-guide-building-gpt-6/)、[Laban et al.: LLMs Get Lost In Multi-Turn Conversation](https://arxiv.org/abs/2505.06120)、[Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

### 2026-08-04: 自律型AIエージェントとの関係を追記・最新化

- **内容**: 「自律型AIエージェントとタスク分解の関係」の節を新設し、ChatGPT Work(旧ChatGPT Agent)のPlan mode、Gemini Deep Researchの協調的な計画立案、Claude Agent SDKのサブエージェント・orchestrator-workersパターンなど、AI側が工程分解を自動で提示・実行する2026年時点の機能を整理。手動でのタスク分解プロンプティングが不要になったわけではなく、自動生成された計画のレビュー判断にも同じ考え方が要ることを明記。ツール横断の対応付け表と注意点にも自動計画レビューの観点を追加し、関連トピックにChatGPTのエージェント機能ページ・AIエージェント基礎ページへのリンクを追加
- **出典**: [Subagents in the SDK - Claude Agent SDK Docs (Anthropic)](https://code.claude.com/docs/en/agent-sdk/subagents)
- **出典**: [Building Effective AI Agents - Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- **出典**: [OpenAI introduces ChatGPT Work, a cloud-based AI agent that manages tasks across email, Slack and calendars - VentureBeat](https://venturebeat.com/technology/openai-introduces-chatgpt-work-a-cloud-based-ai-agent-that-manages-tasks-across-email-slack-and-calendars)
- **出典**: [ChatGPT agent | OpenAI Help Center](https://help.openai.com/en/articles/11752874-chatgpt-agent)
- **出典**: [Gemini Deep Research Agent | Gemini API - Google AI for Developers](https://ai.google.dev/gemini-api/docs/deep-research)
- **出典**: [Next-generation Gemini Deep Research - Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/next-generation-gemini-deep-research/)

### 2026-07-06: 初版執筆
- **内容**: タスク分解プロンプティングの定義(困りごとの起点)、分解が必要な理由(コンテキストウィンドウ・注意力の限界、途中経過の検証可能性)、CoT・ReActとの粒度の違いを整理した比較表、1メッセージ内で明示する型・複数ターンで段階的に依頼する型・Dify/n8nでノードとして分解する型の3パターン、使いどころの判断基準、分解しすぎ・確認省略による誤り連鎖などの注意点を執筆
- **出典**: [Prompt chaining - Claude Docs (Anthropic)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts)
- **出典**: [Building Effective AI Agents - Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- **出典**: [Least-to-Most Prompting Enables Complex Reasoning in Large Language Models (arXiv:2205.10625)](https://arxiv.org/abs/2205.10625)
- **出典**: [Decomposed Prompting (DecomP): Breaking Down Complex Tasks for LLMs - Learn Prompting](https://learnprompting.org/docs/advanced/decomposition/decomp)
- **出典**: [Prompt Chaining - Prompt Engineering Guide](https://www.promptingguide.ai/techniques/prompt_chaining)
- **出典**: [第59回:複雑なタスクをどう分割・実行させるか? - Shikata Ga Nai](https://cysec148.hatenablog.com/entry/2025/07/06/114718)
