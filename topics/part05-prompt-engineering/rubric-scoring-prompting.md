---
title: "点数法(ルーブリック採点)プロンプティング"
part: 5
chapter: 第5章 評価と改善
tags: [プロンプトエンジニアリング, ルーブリック, 自己評価, LLM-as-a-judge, 品質管理]
created: 2026-07-06
updated: 2026-12-31
---

# 点数法(ルーブリック採点)プロンプティング

## これは何か

点数法は、「正確さ」「簡潔さ」のような**評価の観点を先に決め、AIに採点と理由を書かせてから直させる**方法である。観点と点数の基準をまとめた表をルーブリックと呼ぶ。

「もっと良くして」と頼むと、AIは何かを変えてくるが、良くなったのかがわからない。原因は、良し悪しの基準をAIにも自分にも示していないことにある。基準を書けば、直す場所が決まり、人が変わっても同じ見方で確認できる。

**先に結論**: 点数そのものは当てにしすぎない。価値があるのは「どの観点が・なぜ足りないか」という指摘のほうである。合否を決めるなら、5段階よりも「満たす / 満たさない」のほうが安定する。

## 仕組み・背景

AIに別の出力を評価させる方法は、研究の分野でLLM-as-a-judge(AIを審査員にする手法)と呼ばれる。効果がある理由は2つある。

1. **不満が具体的になる**: 「なんとなく微妙」が「結論が後ろにある」に変わり、次の指示が書ける
2. **見落としが減る**: 観点を1つずつ確認させるため、全体の印象だけで合格にしにくい

一方、審査員としてのAIには癖がある。

| 癖 | 何が起きるか | 対策 |
|---|---|---|
| 自分びいき | 自分が書いたものを甘く採点する。2026年の研究では、書き手が失敗した項目を「満たしている」と誤って判定する可能性が、自分の出力では50%以上高まった。客観的な基準でも起きた | 書いたAIと別の会話、できれば別の会社のAIに採点させる |
| 長いほど高得点 | 内容が同じでも、長い文章を良いとみなす | 文字数の上限を観点に入れる |
| 順番に引っぱられる | 複数案の並び順で結果が変わる | 順番を入れ替えて2回採点する |
| 前の点数に引っぱられる | 以前の点数を見せると、それに寄った採点になる。「無視して」と書いても影響は減らなかった | 前回の点数や他人の評価を渡さない |

複数のAIに採点させると自分びいきは弱まるが、なくなりはしない。**最後の判断は人が持つ。**

## 使いどころ・使い分け

| 状況 | 向き不向き | 理由 |
|---|---|---|
| メール・議事録・FAQの仕上げ | 向く | 基準を言葉にしやすい |
| 件名やコピーの候補を絞る | 向く | 同じ物差しで並べられる |
| 社内で使う指示文やAIの回答の品質点検 | 向く | 毎回同じ基準で比べられる |
| アイデアを広げる段階 | 向かない | 基準に寄せると無難な案に偏る。先に数を出し、絞る段階で使う |
| 事実・数字・法令の確認 | **使わない** | AIが誤りに気づいていなければ高得点になる。元の資料と照らす |
| 人事評価・採用の合否 | **使わない** | 偏りや説明責任の問題がある |

### 3つの採点方式の選び方

| 方式 | 使う場面 |
|---|---|
| 満たす / 満たさない | 公開前の点検、自動化の合否判定。結果が安定しやすい |
| 2案を比べる | 件名・コピーなど、好みが分かれるもの |
| 5段階 | 改善点を探すとき。点の意味を必ず文章で決める |

OpenAIの公式ガイドも、信頼性の面から「2案の比較」か「合否」をすすめている。

## 実務での使い方

### 手順

1. **良い見本を1つ選ぶ**: 過去にうまくいった文章を出し、「何が良いのか」をAIに分析させる
2. **観点を3〜5個にする**: 1つの観点には1つのことだけを書く
3. **確認できる文にする**: 「読みやすい」ではなく「結論が最初の2文に入っている」
4. **別の会話で採点させる**: 書かせた会話の履歴は見せない
5. **直すのは指摘された所だけ**: 全体を書き直させると、良かった所まで変わる
6. **2回直してもだめなら止める**: 指示か材料が足りていない

### コピペで使える指示文

**① 公開前の点検(別の会話で使う)**

```
あなたは社外向け文書の点検担当です。次の文章を、基準ごとに判定してください。

【基準】
1. 結論が最初の2文に入っている
2. 相手にしてほしいこと・期限・連絡先が書かれている
3. 数字に単位と時点がある
4. 専門用語に説明がある
5. 全体が400字以内である

【出し方】
- 基準ごとに「満たす / 満たさない / 判断できない」と、根拠になる文の引用
- 満たさない項目だけ、直し方を1文で示す
- 事実が正しいかどうかは判定しない。確認が必要な数字と固有名詞を最後に並べる
- 全文の書き直しはしない

【文章】
(ここに貼り付け)
```

**② 2案を比べる**

```
次の2案を、下の基準だけで比べてください。

基準: ①何の案内かが一読でわかる ②誇張がない ③30字以内

基準ごとに、AとBのどちらが良いかと理由を書き、最後に1案を選んでください。
差がなければ「差なし」としてください。長さは良し悪しの理由にしないでください。

A:
B:
```

順番の影響を避けるため、AとBを入れ替えて新しい会話でもう一度試す。結果が変わったら「差はない」とみなし、人が選ぶ。

**③ 見本から基準を作る**

```
次の文章は、社内で評価の高かった案内文です。
良い点を分析し、ほかの案内文の点検に使える基準を5つ作ってください。

- 1つの基準に1つの内容だけを書く
- 誰が見ても同じ判定になる書き方にする
- 「わかりやすい」「丁寧」などのあいまいな言葉は使わない
- 基準ごとに、満たす例と満たさない例を1つずつ付ける

(ここに見本を貼り付け)
```

### 使い回す場所

| ツール | 置き場所 |
|---|---|
| ChatGPT / Claude | プロジェクトの指示に基準を入れ、点検専用のプロジェクトとして分ける。繰り返す作業はスキルにする |
| Gemini | スキルに基準を入れる(以前のGemは、個人アカウントではスキルへ移行済み) |
| Dify・n8nなど | 「書く」→「別のAIで判定」→「満たさなければ戻す」の順につなぐ。戻す回数に上限をつける |
| Claudeの開発者向け機能(Outcomes、ベータ版) | 基準を渡すと、作業役とは別の採点役が判定し、満たすまで直す。やり直しは標準3回、最大20回 |

### 採点が信用できるかを確かめる

自動化に組み込む前に、過去の文章を20件ほど用意し、**先に人が判定してから**AIの判定と比べる。食い違ったら、まず基準の文を直す。それでも合わない観点は、人が見る項目として残す。

## 注意点・よくある誤解

- **「4.2点だから合格」と決めない**: 同じ文章でも採点のたびに点は動く。点の上下より、指摘の中身を見る
- **同じ会話での自己採点は、下書きを直す程度にとどめる**: 手軽だが甘くなる。社外に出すものは別の会話で点検する
- **基準を増やしすぎない**: 10個を超えると、大事な指摘が埋もれる
- **基準をAIに何度も書き換えさせない**: 物差しが動くと、前回と比べられなくなる。変えるときは人が決め、日付を残す
- **「判断できない」を認める**: 必ず判定させると、根拠のない判定が混ざる
- **点検を増やしすぎない**: 自動のやり直しは、そのたびに利用料と時間がかかる

## 最初の一歩

最近送った社外向けのメールを1通選び、相手の名前などを伏せて、新しい会話で①の指示文にかけてみる。納得できた指摘だけを、自分用の基準として残す。

## 関連トピック

- [メタプロンプティング](./meta-prompting.md) — 出力ではなく、指示文のほうを直す方法
- [自己整合性(Self-Consistency)プロンプティング](./self-consistency-prompting.md) — 答えが1つに決まる問題の確かめ方
- [RAGの評価方法(RAGAS・LLM-as-a-Judgeなど)](../part07-data-analysis/rag-evaluation-basics.md)
- [生成AIの出力検証(出力側ガードレール)の基本](../part04-risk-security/ai-output-validation-basics.md)

## 更新履歴

### 2026-12-31: 採点の癖と対策を2026年の研究で更新し、「合否・比較」を軸に全面改訂
- **内容**: 自分びいき・前の点数の影響に関する2026年の研究結果と、OpenAI・Anthropicの公式ガイドの内容を反映。3方式の選び方、別の会話で使う点検用の指示文、人の判定と照らす手順を追加し、置き場所の表を現行のツールに合わせて更新
- **出典**: [arXiv:2604.06996(ルーブリック評価での自分びいき)](https://arxiv.org/abs/2604.06996), [arXiv:2608.25869(前の点数の影響)](https://arxiv.org/abs/2608.25869), [OpenAI「Evaluation best practices」](https://developers.openai.com/api/docs/guides/evaluation-best-practices), [Anthropic「Develop tests」](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests), [Anthropic「Define outcomes」](https://platform.claude.com/docs/en/managed-agents/define-outcomes)

### 2026-08-02: 「生成と採点を分離する仕組み」の節を追加・最新化
- **内容**: Anthropicが2026年5月に発表したClaude Managed Agentsの「Outcomes」機能(生成役と採点役を別コンテキストに分離し、ルーブリック未達なら自動で差し戻す仕組み。Word生成品質+8.4%、PowerPoint生成品質+10.1%という社内検証結果)と、OpenAIのGraders API(`score_model`グレーダー)を実務での使い方に追加。あわせて「OpenAI Evals」画面が2026年10月31日に読み取り専用化・11月30日に提供終了予定であることを明記。注意点に採点者の位置バイアス・長さバイアスの知見を追加し、ツール横断の対応表を2026年8月時点に更新
- **出典**: [Outcomes: agents that verify their own work - Claude Cookbook](https://platform.claude.com/cookbook/managed-agents-cma-verify-with-outcome-grader)
- **出典**: [Claude Outcomes Feature Improved PowerPoint Quality 10.1%: How Rubric-Grading Agents Work - MindStudio](https://www.mindstudio.ai/blog/claude-outcomes-feature-rubric-grading-agent-powerpoint-quality)
- **出典**: [Claude's Outcomes Feature: Rubric Grading That Knows When an Agent Is Done - InventiveHQ](https://inventivehq.com/blog/claude-agents-outcomes-rubric-grading)
- **出典**: [Graders | OpenAI API](https://developers.openai.com/api/docs/guides/graders)
- **出典**: [Evaluation best practices | OpenAI API](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- **出典**: [LLM-as-Judge Best Practices in 2026: Calibration, Bias, and Cost - FutureAGI](https://futureagi.com/blog/llm-as-judge-best-practices-2026)

### 2026-07-06: 初版執筆
- **内容**: 点数法(ルーブリック採点プロンプティング)の定義、LLM-as-a-judgeとの関係とG-Evalの知見(CoTによる段階評価が人間評価との相関を高める)、使いどころ・不向きな場面の判断基準、自己採点・比較採点・基準作成の3つのコピペプロンプト例、ChatGPT/Dify/n8nでの実装イメージ、自己評価バイアス(自分の出力を甘く採点する傾向)やルーブリック修正の不安定化に関する研究知見を整理
- **出典**: [G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment (arXiv:2303.16634)](https://arxiv.org/abs/2303.16634)
- **出典**: [Self-Preference Bias in Rubric-Based Evaluation of Large Language Models (arXiv:2604.06996)](https://arxiv.org/pdf/2604.06996)
- **出典**: [LLM-as-Judge Best Practices in 2026: Calibration, Bias, and Cost - FutureAGI](https://futureagi.com/blog/llm-as-judge-best-practices-2026)
- **出典**: [LLM-as-a-Judge in 2026: Top evaluation techniques and best practices - DeepEval](https://deepeval.com/blog/llm-as-a-judge)
- **出典**: [Reflective Prompt Engineering for Assessment Rubric Optimization - Technology, Knowledge and Learning (Springer)](https://link.springer.com/article/10.1007/s10758-026-09979-2)
- **出典**: [ChatGPTによるルーブリック生成及びレポート自動採点の検討](https://sojo-u.repo.nii.ac.jp/record/2000157/files/02_Hiroki%20MIZOKAMI_P075-084.pdf)
