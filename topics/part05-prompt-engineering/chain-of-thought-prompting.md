---
title: Chain-of-Thought(CoT)プロンプティング
part: 5
chapter: 第3章 思考を引き出す手法
tags: [プロンプトエンジニアリング, CoT, 推論モデル, Zero-shot, 適応的思考]
created: 2026-07-05
updated: 2027-01-01
---

# Chain-of-Thought(CoT)プロンプティング

## これは何か

割引の計算や、条件がいくつも重なる判定をAIに頼むと、根拠なしに結論だけが返り、しかも間違っていることがある。**Chain-of-Thought(CoT、思考の連鎖)**は、答えの前に途中の考えを順に書かせて、間違いを減らす指示のしかたである。「ステップバイステップで考えて」の一言がよく知られている。

ただし、**この一言の価値は大きく下がった**。今の主力モデルは、頼まなくても答える前に考えるからである。このページでは、今も役に立つ場面と、代わりに書くべきことを整理する。

## 仕組み・背景

AIは文章を頭から順に作る。途中の計算を書かずに結論から書くと、検討が足りないまま答えが決まりやすい。先に途中式を書かせると、それを踏まえて結論を出せる。

2024年後半から、この過程をモデルの中で自動的に行う**推論モデル**が広まった。今は、質問の難しさに応じて、考えるかどうかと深さをモデルが決める。利用者は「思考の強さ」を選ぶだけでよい([推論モデルとは何か](../part02-llm-basics/reasoning-model-basics.md))。

指示の効果を測った研究がある。ペンシルベニア大学ウォートン校のチームが2025年6月に公開したもので、大学院レベルの選択問題198問を、条件ごとに25回ずつ解かせた。

| モデルの種類 | 「順に考えて」と頼んだ効果 |
|---|---|
| 考えずに答えるモデル | 平均の正解率は少し上がる。ただし答えのばらつきが増え、もともと解けた問題を間違えることもある |
| 推論モデル | ほとんど変わらない(+3%前後。下がったモデルもある)。回答までの時間は20〜80%長くなる |

2025年時点のモデルでの結果なので、数値は目安である。「推論モデルに重ねて頼んでも、待ち時間が増えるだけになりやすい」という傾向を押さえておく。

## 使いどころ・使い分け

### まず、思考の強さで決める

| 状態 | 「順に考えて」と書くか | 代わりにすること |
|---|---|---|
| 考えるモデルを使っている(今の主力の多く) | **書かない** | 前提・条件・確認してほしい点を書く。足りなければ思考の強さを上げる |
| 速さを優先して、考えない設定で使っている | 書く価値がある | 難しい仕事なら、先に思考の強さを上げることを検討する |
| 自社で動かす小さなモデルなど、考える機能がない | 書く | お手本も付ける |
| 手順が社内の規程で決まっている | 手順そのものを書く | これは「考えさせる」ではなく**業務の手順を渡す**指示で、どのモデルでも有効 |

### 今も価値があるのは「業務の判断基準」を渡すとき

Anthropicの公式ガイドは、細かい手順を人が書くより「よく考えて」のような大まかな指示のほうが、よい考え方を引き出せることが多いとしている。一方で、考え方のお手本を見せること、条件に照らして見直させることは勧めている(見直しの指示が逆に無駄になるモデルもある)。

つまり、一般的な考え方はモデルに任せ、**自社だけの基準と、確認してほしい条件**を人が書く。この分担が今のCoTの使い方である。

## 実務での使い方

### 思考の強さを変える場所(2027年1月1日時点)

| ツール | 場所 |
|---|---|
| ChatGPT | 入力欄の中の、思考の強さの表示(「High」など)を押す。無料・Goは「Think」 |
| Claude | 送信ボタンの横のモデル名を押し、「Effort」を選ぶ。現行モデルは、考えること自体をオフにできない |
| Gemini | モデルの選択メニューで選ぶ |
| API | OpenAIは`reasoning.effort`、Anthropicは`effort` |

### コピペで使える実例(1): 考えるモデル向け — 条件と見直しを書く

「順に考えて」の代わりに、落としてはいけない条件を書く。

```
次の2つの契約プランのどちらが安いかを判断してください。

# 条件
・利用者は現在20名で、半年後に35名になる予定
・契約期間は12か月。途中の人数変更は、変更した月から料金に反映される
・税抜で比べる
# プラン
(ここに料金表を貼る)
# 出力
1. 結論(1行)
2. 12か月の総額の計算(月ごとの人数と単価が分かる表)
3. 結論が逆になる条件(人数や時期がどう変わると入れ替わるか)

答える前に、条件の3つをすべて計算に反映したかを確認してください。
```

計算の過程を**出力として表で出させる**と、人が検算できる。これは「考えさせる」ためではなく、確かめるためである。

### コピペで使える実例(2): お手本で判断基準を渡す

自社の基準で判定させるときは、考え方まで含めたお手本を見せる。

```
経費申請の一次チェックをしてください。お手本と同じ観点で判定します。

【お手本1】
申請: 23時に退社し、タクシーで帰宅。3,200円
確認: 22時以降の退社か → はい/金額は通常の範囲か → はい
判定: 承認

【お手本2】
申請: 定時退社後に購入した書籍。1,800円
確認: 業務用か → 記載なし/事前申請はあるか → なし
判定: 差し戻し(理由: 業務用かどうかの記載と、事前申請が必要)

【判定する申請】
(ここに貼る)

基準に当てはまらない場合は、推測で判定せず「担当者確認」としてください。
```

お手本の書き方は[Zero-shot・Few-shotプロンプティング](zero-shot-and-few-shot-prompting.md)を参照。

### コピペで使える実例(3): 考える機能がないモデル向け

```
次の問題に答えてください。
先に、使う数字と計算の順序を書き出し、最後の行に「結論:」として答えだけを書いてください。

(ここに問題)
```

## 注意点・よくある誤解

- **AIに「頭の中を全部書いて」と頼まない**: 以前は`<thinking>`というタグの中に考えを書かせる指示がよく使われた。しかしAnthropicの公式ガイドは、安全のための判定機能を持つモデルでは、**考えの過程を書かせる指示が断られることがある**としている。根拠がほしいときは「結論の理由を3点」「計算を表で」のように、成果物として頼む
- **画面に出る「思考」の文章は、根拠にならない**: 多くは要約で、実際の処理をそのまま表したものではない。社内で説明するときは、資料の該当箇所と計算で示す
- **途中が正しく見えても、結論が合っているとは限らない**: 逆も同じである。重要な数字は表計算ソフトで検算する
- **考えさせるほど費用と時間がかかる**: 考えた分も出力として課金される。分類や言い換えには使わない
- **古いプロンプト集は見直す**: 「深呼吸して」「順に考えて」で始まるテンプレートは、考えるモデルでは外して比べ、結果が変わらなければ削る
- **型の乱れは、考えさせても直らない**: 出力の形や口調が揺れるのが問題なら、お手本を見せる

## 最初の一歩

普段使っているテンプレートから「ステップバイステップで考えて」を1つ外し、代わりに「必ず反映する条件」を3つ書いて、同じ依頼の結果を比べてみる。

## 関連トピック

- [推論モデル(Reasoning Model)とは何か](../part02-llm-basics/reasoning-model-basics.md)
- [Zero-shot・Few-shotプロンプティング](zero-shot-and-few-shot-prompting.md)
- [自己整合性(Self-Consistency)プロンプティング](self-consistency-prompting.md)
- [Tree of Thought(ToT)プロンプティング](tree-of-thought-prompting.md)
- [タスク分解プロンプティング](task-decomposition-prompting.md)

## 更新履歴

### 2027-01-01: 「順に考えてと書くべきか」を軸に全面改訂し、考えを書かせる指示の注意を追加
- **内容**: 効果を測った研究の結果を追加し、思考の強さごとの使い分けに整理。`<thinking>`タグに考えを書かせる実例は、断られるモデルがあると公式ガイドに記載されたため削除し、条件と見直しを書く実例に差し替え。終了した旧モデルの説明を削除
- **出典**: [Prompting Science Report 2(arXiv:2506.07142)](https://arxiv.org/abs/2506.07142)、[Prompting best practices | Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)、[Reasoning models | OpenAI](https://developers.openai.com/api/docs/guides/reasoning)

### 2026-08-22: ChatGPTのモデル統合(GPT-5.6 Sol/Luna)とClaude/Gemini/Grokの最新ラインアップを反映して最新化
- **内容**: 2026年8月6日にChatGPTが「Instant/Thinking/Pro」というモデル選択自体を廃止し、単一モデル(Plus/Pro向けGPT-5.6 Sol、無料/Go向けGPT-5.6 Luna)+「reasoning slider」/「Think」ボタンに統合されたことを反映。OpenAI APIの`reasoning.effort`がeffortを「思考の上限(ceiling)」として扱う仕様(高effortでも簡単な質問では思考トークンゼロになりうる)を追記。Claude Sonnet 5(公開日を2026年7月→6月30日に訂正)・Claude Opus 5(7月24日公開、Maxの既定モデル)の最新状況、Gemini 3.1 Pro・Gemini 3.7 Flash(8月13日公開)の`thinking_level`、Grok 4.1/4.5の「Auto」自動判定モードを追加し、仕組み・背景/使いどころ・使い分け(モデル種類→設定強度の軸に変更)/ツール横断の対応付け(Grok行を新設)/料金トレードオフ/注意点/最初の一歩の各節を全面的に更新
- **出典**: [GPT-5.6 Sol update adds reasoning slider to ChatGPT - Digital Watch Observatory](https://dig.watch/updates/gpt-5-6-sol-update-chatgpt-free-users)
- **出典**: [Improving GPT-5.6 Sol in ChatGPT—and expanding access to GPT-5.6 Luna for free users - OpenAI](https://openai.com/index/improving-gpt-5-6-sol-in-chatgpt/)
- **出典**: [Reasoning models - OpenAI API Docs](https://developers.openai.com/api/docs/guides/reasoning)
- **出典**: [What's new in Claude Sonnet 5 - Claude Platform Docs](https://platform.claude.com/docs/en/about-claude/models/whats-new-sonnet-5)
- **出典**: [Introducing Claude Opus 5 - Anthropic](https://www.anthropic.com/news/claude-opus-5)
- **出典**: [Anthropic releases 'more efficient' Claude Opus 5 AI model - InfoWorld](https://www.infoworld.com/article/4201551/anthropic-releases-more-efficient-claude-opus-5.html)
- **出典**: [Gemini 3.1 Pro - Model Card - Google DeepMind](https://deepmind.google/models/model-cards/gemini-3-1-pro/)
- **出典**: [Gemini app rolling out 'Extended' thinking level - 9to5Google](https://9to5google.com/2026/05/17/gemini-app-thinking-level/)
- **出典**: [Grok 4.1 - xAI](https://x.ai/news/grok-4-1)

### 2026-07-24: 推論モデルの進化(effortダイヤル・適応的思考)を反映して最新化
- **内容**: Claude Sonnet 5(2026年7月公開)で「適応的思考」が既定化され旧来の拡張思考(budget_tokens指定)が廃止されたこと、OpenAI GPT-5.5の`reasoning.effort`とAnthropicの`effort`パラメータが「CoTを書く」から「思考の深さをダイヤルで指定する」への移行を体現していることを反映し、仕組み・背景/使いどころ・使い分け/ツール横断の対応付け/料金トレードオフ/注意点/最初の一歩の各節を更新
- **出典**: [Extended thinking - Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- **出典**: [Steering thinking (adaptive thinking, effort levels) - Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost)
- **出典**: [Claude Sonnet 5の新機能(適応的思考が既定で有効) - Claude Platform Docs](https://platform.claude.com/docs/ja/about-claude/models/whats-new-sonnet-5)
- **出典**: [Reasoning best practices - OpenAI API](https://developers.openai.com/api/docs/guides/reasoning-best-practices)
- **出典**: [GPT-5.5 in ChatGPT - OpenAI Help Center](https://help.openai.com/en/articles/11909943)
- **出典**: [推論モデルに「think step by step」は、もういらない - Qiita](https://qiita.com/akira_papa_AI/items/8bd363fa218de466c581)
- **出典**: [Gemini App Gets New Thinking Levels - Beebom](https://gadgets.beebom.com/news/google-gemini-app-thinking-levels-app-integrations-roll-out)

### 2026-07-06: 重複ページの統合
- **内容**: Zero-shot/Few-shot/CoTを扱う重複6ページを本ページ(CoT)とZero-shot・Few-shotページの2本に統合。考える手順を番号付きで示すと安定するコツと、Few-shotページへの使い分け導線を追記した。統合元: prompting-techniques-basics.md / zero-few-shot-and-cot-prompting.md / zero-shot-few-shot-cot-prompting.md / zero-shot-few-shot-cot.md
- **出典**: [Chain of thought - Claude Docs (Anthropic)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-of-thought)

### 2026-07-05: 初版執筆
- **内容**: CoTプロンプティングの定義・仕組み・使い分け(手動CoT vs 推論モデルの内蔵Thinking)・Zero-shot/Few-shot/構造化の実例プロンプト・ChatGPT/Claude/Geminiの対応付けと料金トレードオフを執筆
- **出典**: [Chain of thought - Claude Docs (Anthropic)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-of-thought)
- **出典**: [Let Claude think (chain of thought prompting) - Anthropic](https://docs.anthropic.com/en/docs/let-claude-think)
- **出典**: [Extended thinking - Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- **出典**: [GPT-5 prompting guide - OpenAI Cookbook](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide)
- **出典**: [Reasoning best practices - OpenAI API](https://developers.openai.com/api/docs/guides/reasoning-best-practices)
- **出典**: [GPT-5.5 in ChatGPT - OpenAI Help Center](https://help.openai.com/en/articles/11909943-gpt-5-in-chatgpt)
- **出典**: [Change the model, effort, and thinking settings - Claude Help Center](https://support.claude.com/en/articles/10574485-using-extended-thinking)
- **出典**: [Gemini thinking - Gemini API Docs (Google)](https://ai.google.dev/gemini-api/docs/thinking)
- **出典**: [Gemini app rolling out 'Extended' thinking level - 9to5Google](https://9to5google.com/2026/05/17/gemini-app-thinking-level/)
- **出典**: [Fast, Thinking, and Pro: A Guide to Google's Gemini Models - Devoteam](https://www.devoteam.com/expert-view/gemini-model-fast-vs-thinking-vs-pro/)
- **出典**: [Large Language Models are Zero-Shot Reasoners (Kojima et al., 2022)](https://machelreid.github.io/resources/kojima2022zeroshotcot.pdf)
