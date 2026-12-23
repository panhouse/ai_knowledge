---
title: "推論モデル(Reasoning Model)とは何か"
part: 2
chapter: 第2章 モデルの種類と選び方
tags: [推論モデル, Reasoning Model, Chain-of-Thought, モデル選び, Thinking, effort]
created: 2026-07-06
updated: 2026-12-23
---

# 推論モデル(Reasoning Model)とは何か

## これは何か

数学の応用問題、複数条件が絡む企画書の検討、バグの原因究明のような「多段階で考える必要がある」質問をAIに投げると、瞬時に答えを返すモデルはしばしば早合点し、途中の論理を飛ばして間違った結論を出す。**推論モデル(Reasoning Model、「Thinkingモデル」「思考モデル」とも呼ばれる)**とは、最終的な答えを出す前にモデル内部で段階的な「考える過程」を長く生成してから答えを組み立てるように訓練・調整されたモデルのことだ。

2026年12月時点では、「即答モデル」と「推論モデル」を別々の製品として並べる形はほぼ姿を消し、**1つのモデルに「どれだけ考えさせるか」のつまみ(思考レベル・effort)が付いている**のが主流になった。このつまみの存在と場所を知らないと、複雑な作業を低い思考レベルのまま投げて精度を損ねたり、逆に単純な作業で最大レベルを使って待ち時間とコストを無駄にしたりする。

## 仕組み・背景

推論モデルの「考える過程」は、[Chain-of-Thought(CoT)プロンプティング](../part05-prompt-engineering/chain-of-thought-prompting.md)でユーザーが「ステップバイステップで考えて」と指示していた挙動を、モデル自身が内部処理として自動的に行うように学習させたものだ。モデルは質問を受け取った時点で「論点を洗い出す→検証する→矛盾がないか見直す」といった思考の連鎖を大量のトークン(AIが文章を処理する単位)として生成し、そのうえで最終回答を組み立てる。

この方向性を最初に製品化したのはOpenAIで、2024年9月に発表した「o1」が、内部で長い思考過程を生成してから答える専用モデルとして登場した。その後しばらくは「即答モデル」と「推論モデル」を別名で並べる形が続いたが、各社とも次第に**同じモデルの思考量を段階的に切り替える方式**へ移った。2026年12月時点の主要ベンダーの構成は次のとおり(名称・仕様は数週間〜数か月おきに変わるため、執筆時点の目安)。

| ベンダー | 主なモデル(2026年12月時点) | 思考量の調整 | 特徴 |
|---|---|---|---|
| OpenAI(ChatGPT) | GPT-6 Sol(Instant〜Extra High)、会話向けのGPT-6.2、最上位のGPT-6.3 Astra。無料・Goプランの既定はGPT-6 Luna | 画面: Instant/Medium/High/Extra High/Proの思考レベル。API: `reasoning.effort`(モデルにより`none`/`minimal`/`low`/`medium`/`high`/`xhigh`/`max`のうち対応する値。多くのモデルは既定`medium`)。GPT-6.3 Astra・GPT-6.2 Solは`low`〜`max`のみで、`none`(思考なし)は選べない | プランによって選べる思考レベルが違う(下表)。詳細は[ChatGPTのモデル一覧と使い分け](../part03-ai-chat-tools/chatgpt-model-lineup.md) |
| Anthropic(Claude) | Claude Fable 5.2(最上位)、Opus 5.6、Sonnet 5.6(ともに2026年12月21日公開)、Haiku 5.5 | effort(low/medium/high/xhigh/max)。APIの既定値はOpus 5.6・Sonnet 5.6・Haiku 5.5がmedium、Fable 5.2がhigh。APIでの指定は`output_config.effort` | 現行モデルは「適応的思考(adaptive thinking。必要な分だけ自動で考える方式)」で、claude.aiでは思考をオフにできない。従来の`budget_tokens`による手動指定は新しいモデルでは受け付けない |
| Google(Gemini) | Gemini Helium(普及版。2026年12月18日提供開始)、Gemini 4 Neon(中位)、Carbon(最上位) | API: `thinking_level`。Heliumはminimal/low/medium/high/xhigh(既定high)、Neonはlow/medium/high/xhigh(既定high)、Carbonはlow/medium/high(既定medium) | 2026年秋に「3.x Flash/Pro」から元素名のモデルへ移行。最初に出たGemini 4 Argonは12月15日に廃止済み。アプリでは用途名で表示される。詳細は[Google Geminiの基本](../part03-ai-chat-tools/google-gemini-basics.md) |
| DeepSeek | `deepseek-flash`(DeepSeek-V4.1-Flash)、`deepseek-v4-pro`(DeepSeek-V4-Pro) | thinkingモード/非thinkingモードの切り替え(**既定はthinking**)と`reasoning_effort` | オープンウェイト(モデルの重みを公開)で、自社ホスティングも可能。旧名`deepseek-v4-flash`は受け付けられるが、実体はV4.1-Flashに振り替えられる |

なお推論モデルは「必ず正解に近づく魔法」ではなく、「答えを出す前に検討する時間(計算量)を増やす」仕組みにすぎない。単純な質問に使っても、途中の思考が長くなるだけで結論はほぼ変わらないことが多い。

## 使いどころ・使い分け

判断の軸は「唯一の正解に向けて多段階の論理・計算・検証が必要か」「間違えたときの実害はどれくらいか」の2つ。実害が大きく、多段階の検討が必要なタスクほど思考レベルを上げる。

| タスクの性質 | 向いている思考レベル | 理由 |
|---|---|---|
| 雑談・アイデア出し・メール下書き・要約 | 低(Instant/low) | 待ち時間がほぼなく、コストも安い。多段階の検討が不要 |
| 数学の応用問題・数値計算を含む分析 | 中〜高 | 途中の計算過程を検証しながら進むため誤りが減る |
| プログラムの設計判断・複雑なバグの原因究明 | 高〜最大 | 一発で正解を出しにくく、仮説→検証の反復が効く |
| 複数条件が絡む企画書・契約書の論点整理 | 中〜高 | 見落としがちな条件の矛盾・抜け漏れを拾いやすい |
| 定型文書の作成・トーン調整・言い換え | 低 | 「正解の一意性」が低く、推論の深さが結果に効きにくい |
| リアルタイム性が必要な対話(接客チャット等) | 低 | 思考レベルを上げると数秒〜数分待たされ、対話のテンポを壊す |

判断に迷ったら、まず既定の思考レベルで試し、回答に見落とし・計算ミス・論理の飛躍を感じたら一段上げる、という順番が実務的には無駄が少ない。最初から最大レベルにするのは、間違えたときの損失が大きいタスクに限る。

## 実務での使い方

### 主要ツールでの切り替え場所(2026年12月時点)

| ツール | 切り替え場所 | 補足 |
|---|---|---|
| ChatGPT | Webでは**メッセージ入力欄の中にある思考レベルの表示**(例: 「High ›」)をクリックし、スライダーでInstant/Medium/High/Extra High/Proを選ぶ | 選べるレベルはプランで違う。**Plus**: Medium・High(Extra High・Proは不可)。**Pro/Business/Enterprise**: 全レベル。**無料・Go**: これらのレベルはなく、GPT-6 Lunaに「Think」(モバイルは「+」メニューの「Think harder」)で1通ごとに考えさせる。チャットとWork(成果物づくりのエージェント)が統合された画面では、Light・Maxなど別のレベル名も出る |
| Claude(claude.ai) | **送信ボタンの横に表示されたモデル名**をクリック→「Effort」からLow/Medium/High/Extra high/Maxを選ぶ(モバイルは入力欄のモデル名をタップ) | Fable 5.2・Opus 5.6・Sonnet 5.6・Haiku 5.5などの現行モデルは、claude.aiでは思考をオフにできない。メニュー上で各モデルの既定レベルに「Default」と表示される |
| Gemini | 画面のモデル選択メニューで用途名(Helium・Neon・Carbonなどのモデルに対応)を選ぶ | 無料版は自動選択のみ。上位モデルはGoogle AI Pro・Ultraプラン向け。表示名が変わりやすいため、社内マニュアルでは「用途名(モデル名)」を併記する |
| DeepSeek(API) | リクエストの`thinking`で有効/無効を指定し、`reasoning_effort`で深さを指定 | 何も指定しないとthinkingモードで動く。速さ・安さを優先する処理では明示的に無効化する |

### コピペで使える例(思考レベルを上げたうえで、さらに検討を促す一言)

思考レベルを上げていても、検討してほしい観点を具体的に書くと精度がさらに上がりやすい。

```
この件は複数の前提条件と制約があるため、結論を急がず次の手順で検討してください。
1. 前提条件・制約条件をすべて洗い出す
2. 条件同士に矛盾がないか確認する
3. 複数の解決案を出し、それぞれのメリット・デメリットを比較する
4. 最後に推奨案とその根拠、リスクが残る点を明示する
```

### コスト面の意思決定材料

推論モデルの「考える過程」は、画面に表示されない場合でも裏側でトークンを生成しており、**OpenAI・Anthropic・Googleのいずれも思考トークンを出力トークンとして課金する**。Googleは「APIが返すのは思考の要約だけでも、生成された思考の全量に課金される」と明記している。見える回答が短くても裏側の思考トークンがその何倍にも積み上がり、実質的な課金対象トークン数が膨らむことがある。

2026年12月時点のAPI単価(1Mトークンあたり、入力/出力)の例は次のとおり。思考トークンは右側の出力単価で課金される(OpenAIの3モデルは入力27.2万トークン以下の場合の単価)。

| モデル | 入力 | 出力 |
|---|---|---|
| OpenAI gpt-6.3-astra | $8 | $40 |
| OpenAI gpt-6.2-sol | $2 | $10 |
| OpenAI gpt-6-luna | $0.10 | $0.50 |
| Anthropic Claude Fable 5.2 | $8 | $40 |
| Anthropic Claude Opus 5.6 | $4 | $20 |
| Anthropic Claude Sonnet 5.6 | $2 | $10 |
| Google Gemini Helium | $1.50 | $7.50 |
| Google Gemini 4 Neon | $3 | $15 |
| Google Gemini 4 Carbon | $4 | $20 |

effort・思考レベルを上げるほど思考トークンの量とコストは増える。「表示されている回答は短いのに、なぜか利用料が高い」と感じたら、この思考トークンの分量が原因であることが多い。判断の目安は「間違えたときの損失が、思考レベルを上げた際の追加コストより十分に大きいか」で、損失が大きいタスクほど高い思考レベルが割に合う。料金表の全体は[トークンとは何か](what-are-tokens.md)を参照。

## 注意点・よくある誤解

- **「推論モデルだからハルシネーション(もっともらしい誤情報の生成)が起きない」は誤解**: 人物に関する事実確認のような単発の事実想起では、推論モデルの方がかえって誤りが増える傾向も報告されている。思考を深くすれば必ず正確になるわけではなく、効果の向きはタスクの性質(事実の想起か、多段階の論理検証か)で変わる。「考えたから正しいはず」という思い込みの方が危険で、重要な事実確認は推論モデルの回答でも省略しない。なお精度はeffortだけでなくモデルの世代交代でも動く。OpenAIは2026年8月、GPT-5.6 Solでは事実の誤りを含む回答がGPT-5.5 Instantより68%少なかった(財務・医療・法務分野のプロンプトによる社内評価)と説明している。
- **「自信を持って長く説明している=正しい」ではない**: 回答の長さ・断定的な口調は精度の保証にならない。
- **「推論モデルを選ぶ」から「思考レベルを選ぶ」に変わった**: 以前のように「Thinking」という別モデルを探す必要はなくなり、同じモデルのつまみで調整する。逆にいえば、つまみが既定のまま(Claude Opus 5.6・Sonnet 5.6はmedium、Gemini 4 Carbonはmediumなど)だと、重い課題でも考える量が足りない場合がある。
- **モデルを乗り換えたら、思考レベルも選び直す**: 同じ「medium」でも、モデルが違えば考える量は同じではない。Anthropicは、Opus 5.6・Sonnet 5.6のレベルの目盛りは前世代(5.5)と異なるため試し直すよう案内している。APIの既定値も世代で変わり、Sonnetは5.5のhighから5.6でmediumに下がった。APIで組み込んでいる場合は、既定値に任せず明示的に指定する。
- **「最大」にすれば必ず良くなるわけではない**: AnthropicはSonnet 5.6について、mediumで足りなければhigh・xhighを先に試すよう勧め、maxは「トークンが大幅に増えても効果がないことがある」と説明している。
- **モデル名・思考レベルの区分は数週間〜数か月おきに変わる**: 2026年秋だけでも、OpenAIはGPT-6からGPT-6.3 Astraまで、AnthropicはOpus 5.5・Fable 5.2に続いて12月にOpus 5.6・Sonnet 5.6、GoogleはGemini 4ファミリーに続いてGemini Heliumへと、短期間に世代交代した。本ページの名称は執筆時点の目安であり、実際の画面表示・最新モデル名は都度確認する。
- **思考過程の表示(Thinking欄)は「要約」である**: Anthropicは表示される思考ブロックが生の思考過程ではなく要約だと明記しており、Googleも思考の要約を返す。表示された思考過程を鵜呑みにせず、最終的な結論・根拠は別途確認する。

## 最初の一歩

普段使っているAIツールで、思考レベル(effort)のつまみがどこにあり、自分のプランでどのレベルまで選べるかを確認する。次に、最近「精度が足りない」と感じた質問を1つ選び、思考レベルを一段上げて同じ質問を投げ、回答の違いを見比べてみる。

## 関連トピック

- [LLMの得意・不得意と挙動の特性](llm-strengths-and-limitations.md)
- [トークンとは何か](what-are-tokens.md)
- [Chain-of-Thought(CoT)プロンプティング](../part05-prompt-engineering/chain-of-thought-prompting.md)
- [ChatGPTのモデル一覧と使い分け](../part03-ai-chat-tools/chatgpt-model-lineup.md)
- [Claudeの基本](../part03-ai-chat-tools/claude-basics.md)
- [Google Geminiの基本](../part03-ai-chat-tools/google-gemini-basics.md)

## 更新履歴

### 2026-12-23: Claude 5.6世代・GPT-6.3 Astra・Gemini Heliumの思考レベルを反映
- **内容**: ベンダー別の表・切り替え場所・API単価表を最新モデルに更新。Sonnetの既定effortが5.5のhighから5.6でmediumに下がった点、モデル乗り換え時に思考レベルを試し直す点、maxが必ずしも有効でない点を注意点に追加。ChatGPT無料・Goの既定をGPT-6 Lunaに訂正し、廃止されたGemini 4 Argonを表から削除
- **出典**: [Claude Docs: Effort](https://platform.claude.com/docs/en/build-with-claude/effort)、[Claude Docs: Models overview](https://platform.claude.com/docs/en/models/overview)、[Claude Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings)、[OpenAI Help Center: GPT-6 and other models in ChatGPT](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt)、[OpenAI API: Models](https://developers.openai.com/api/docs/models)、[OpenAI API: Pricing](https://developers.openai.com/api/docs/pricing)、[Google AI Studio: Gemini thinking](https://aistudio.google.com/docs/thinking)、[Google AI Studio: pricing](https://aistudio.google.com/docs/pricing)

### 2026-12-11: 2026年12月時点のモデル世代(GPT-6・GPT-6.2、Claude 5.5世代・Fable 5.2、Gemini 4ファミリー、DeepSeek V4.1)と思考レベルの設定場所に全面更新
- **内容**: 「即答モデルと推論モデルを並べる」構成から「1つのモデルの思考レベル(effort)を選ぶ」構成への移行に合わせて本文を書き直した。ChatGPTの思考レベルの場所(入力欄内)とプラン別の選択可否、claude.aiのeffortの場所(送信ボタン横)と思考オフ不可のモデル、GeminiのAPI `thinking_level`のモデル別段階、DeepSeekの新モデル名と既定のthinkingモード、思考トークンの課金方法と主要モデルのAPI単価を更新。公式情報で確認できなかった記述(第三者集計のハルシネーション率、OpenAIの「ultra」モード、自動切り替え機能名、DeepSeek R2の状況など)は削除した
- **出典**: [OpenAI Help Center: GPT-6 and other models in ChatGPT](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt)、[OpenAI API: Reasoning models](https://developers.openai.com/api/docs/guides/reasoning.md)、[OpenAI API: gpt-6.2-astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra.md)、[OpenAI API: gpt-6.2-sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol.md)、[OpenAI API: gpt-6-luna](https://developers.openai.com/api/docs/models/gpt-6-luna.md)、[OpenAI: Improving GPT-5.6 Sol in ChatGPT](https://openai.com/index/improving-gpt-5-6-sol-in-chatgpt/)、[Claude Docs: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)、[Claude Docs: Effort](https://platform.claude.com/docs/en/build-with-claude/effort)、[Claude Docs: Extended thinking](https://platform.claude.com/docs/en/build-with-claude/thinking)、[Claude Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings)、[Google: Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)、[Google: Gemini 4 Neon](https://blog.google/intl/ja-jp/company-news/technology/introducing-gemini-4-neon/)、[Google AI Studio: Gemini thinking](https://aistudio.google.com/docs/thinking)、[DeepSeek API Docs: Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing)、[DeepSeek API Docs: Thinking Mode](https://api-docs.deepseek.com/guides/thinking_mode)

### 2026-08-14: 直近3週間の世代交代(ChatGPTの思考スライダー統一、Claude Opus 5・Fable 5、Gemini 3.7 Flash)を反映して最新化
- **内容**: OpenAIが2026年8月6日にGPT-5.6 Solのモデルピッカーを「Instant/Medium/High/Extra High/Pro」の単一モデル+思考スライダー方式に統一したこと(旧来のThinking/Proという別モデル名表記を廃止)、7月30日のTerra(20%減)・Luna(80%減)値下げ、AnthropicがClaude Opus 5(7月24日公開、価格はOpus 4.8から据え置き)を投入しさらに上位の「Mythos級」Claude Fable 5(6月9日公開、Opusの2倍価格)・承認制のMythos 5が新設されたこと、GoogleがGemini 3.6 Flashからわずか3週間でGemini 3.7 Flash(8月13日公開)に世代交代し即答系がPro系のベンチマークに迫りつつある一方でフラグシップ「Gemini 3.5 Pro」の一般提供遅延が8月時点でも続いていること、DeepSeek R2が8月時点でも技術詳細未確定で未リリースのままであることを反映し、仕組み・背景/実務での使い方/コスト面の意思決定材料/注意点の各節を更新。OpenAIのモデル更新だけで財務・医療・法務プロンプトの誤りが68%減ったという事例も注意点に追記した
- **出典**: [Benzinga: OpenAI Expands GPT-5.6 Access as ChatGPT Gets New Reasoning Features](https://www.benzinga.com/markets/private-markets/26/08/61015300/openai-expands-gpt-5-6-access-as-chatgpt-gets-new-reasoning-features)、[OpenAI: Improving GPT-5.6 Sol in ChatGPT](https://openai.com/index/improving-gpt-5-6-sol-in-chatgpt/)、[9to5Mac: OpenAI updating ChatGPT with a smarter GPT-5.6 Sol and unlimited free chats](https://9to5mac.com/2026/08/06/openai-updating-chatgpt-with-a-smarter-gpt-5-6-sol-and-unlimited-free-chats/)、[explainx.ai: GPT-5.6 Luna Price Cut 80%](https://explainx.ai/blog/openai-gpt-5-6-luna-terra-price-cuts-july-2026)、[eesel AI: GPT-5.6 pricing](https://www.eesel.ai/blog/gpt-5-6-pricing)、[MarkTechPost: Meet the New Claude Opus 5](https://www.marktechpost.com/2026/07/24/meet-the-new-claude-opus-5-frontier-class-agentic-coding-and-computer-use-at-unchanged-opus-pricing/)、[codersera: Claude Fable 5 launch guide](https://codersera.com/blog/claude-fable-5-launch-guide-2026/)、[Anthropic: Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5)、[9to5Google: Gemini 3.7 Flash launches three weeks after last model](https://9to5google.com/2026/08/13/gemini-3-7-flash-launch/)、[SiliconANGLE: Google launches Gemini 3.7 Flash](https://siliconangle.com/2026/08/13/google-launches-gemini-3-7-flash-coding-ai-agent-projects/)、[eesel AI: Gemini 3.5 Pro: is it out yet?](https://www.eesel.ai/blog/gemini-3-5-pro)、[The Agent Report: Google Gemini 3.5 Pro Delayed to July 2026](https://the-agent-report.com/2026/07/google-gemini-3-5-pro-delayed-july-2026/)、[decodethefuture: DeepSeek R2 Release Date: Status & Rumors](https://decodethefuture.org/en/deepseek-r2-explained/)

### 2026-07-27: 主要ベンダーの推論モデル世代交代(GPT-5.6 Sol/Claude Sonnet 5・Opus 4.8/Gemini 3.6 Flash・Deep Think/DeepSeek V4)を反映して最新化
- **内容**: OpenAIのGPT-5.6(Sol/Terra/Luna、一般提供は2026年7月9日)への交代とreasoning effortがnone〜maxの6段階+複数エージェントに分担させる「ultra」モードへ拡張されたこと、Anthropicの適応的思考が既定化されたClaude Sonnet 5(2026年6月30日公開)・Opus 4.8、GoogleのGemini 3.6 Flash登場とフラグシップ「Gemini 3.5 Pro」がパートナー限定テストにとどまり一般提供が遅延している現況・Gemini 3 Deep Thinkの位置づけ、DeepSeekがR1相当のthinkingモードをV4(V4-Flash/V4-Pro)に統合し`deepseek-chat`/`deepseek-reasoner`という旧名称が2026年7月24日で廃止されたことを反映し、仕組み・背景/実務での使い方/コスト面の意思決定材料の各節を更新。ハルシネーションの注意点も、タスクの性質(事実想起か多段階の論理検証か)によって推論の深さがプラスにもマイナスにも効くという2026年の複数ベンチマークの知見を踏まえて書き直した
- **出典**: [OpenAI: GPT-5.6](https://openai.com/index/gpt-5-6/)、[OpenAI Help Center: A preview of GPT-5.6 (Sol, Terra, and Luna)](https://help.openai.com/en/articles/20001325-a-preview-of-gpt-56-sol-terra-and-luna)、[Artificial Analysis: GPT-5.6 has landed](https://artificialanalysis.ai/articles/gpt-5-6-has-landed)、[eesel AI: GPT-5.6 pricing](https://www.eesel.ai/blog/gpt-5-6-pricing)、[Developers Digest: Claude Sonnet 5 Developer Guide](https://www.developersdigest.tech/blog/claude-sonnet-5-developer-guide-2026)、[codersera: Claude Sonnet 5 vs Claude Opus 4.8](https://codersera.com/blog/claude-sonnet-5-vs-opus-4-8-2026/)、[TechCrunch: Google releases three new Gemini models — but no 3.5 Pro](https://techcrunch.com/2026/07/21/google-releases-three-new-gemini-models-but-no-3-5-pro/)、[9to5Google: Gemini 3 Deep Think gets 'major upgrade'](https://9to5google.com/2026/02/12/gemini-3-deep-think-upgrade/)、[DeepSeek: DeepSeek V4 GA — Legacy Aliases Retire July 24](https://deepseek.ai/blog/deepseek-v4-ga-surge-pricing-migration)、[DeepSeek API Docs: DeepSeek V4 Preview Release](https://api-docs.deepseek.com/news/news260424/)、[decodethefuture: DeepSeek R2 Release Date: Status & Rumors](https://decodethefuture.org/en/deepseek-r2-explained/)、[digitalapplied: AI Model Hallucination Rate Benchmarks 2026](https://www.digitalapplied.com/blog/ai-model-hallucination-rate-benchmarks-2026-study)

### 2026-07-06: 初版執筆
- **内容**: 推論モデル(Reasoning Model)を「答えを出す前に内部で段階的な思考過程を生成するモデル」として即答モデルと対比して定義し、OpenAI o1(2024年9月)を起点とする経緯、2026年7月時点のOpenAI/Anthropic/Google/DeepSeekの即答・推論モデル対応表、タスク別の使い分け表、主要ツールでの切り替え場所、思考トークンの課金の仕組み、推論モデルでもハルシネーションが減らない(むしろ増える場合がある)という注意点をまとめた
- **出典**: [Claude Platform Docs: Extended thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)、[Claude Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings)、[Anthropic: Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6)、[MarkTechPost: Claude Sonnet 5 vs Sonnet 4.6 vs Opus 4.8](https://www.marktechpost.com/2026/06/30/anthropic-claude-sonnet-5-vs-sonnet-4-6-vs-opus-4-8-agentic-coding-benchmarks-api-pricing-and-cost-performance-tradeoffs-compared/)、[4aiworld: Gemini 3 Explained: Fast, Thinking, Pro](https://4aiworld.com/gemini-3-fast-thinking-pro-models/)、[9to5Google: Gemini app rolling out 'Extended' thinking level](https://9to5google.com/2026/05/17/gemini-app-thinking-level/)、[BentoML: The Complete Guide to DeepSeek Models: V3, R1, V4 and Beyond](https://www.bentoml.com/blog/the-complete-guide-to-deepseek-models-from-v3-to-r1-and-beyond)、[The AI Rankings: DeepSeek in 2026](https://theairankings.com/deepseek/)、[ai-souken.com: DeepSeek-R1とは？使い方や料金、安全性について徹底解説](https://www.ai-souken.com/article/what-is-deepseek-r1)、[Humai: Reasoning Models Hallucinate More, Not Less — ICLR 2026 Paper](https://www.humai.blog/reasoning-made-ai-smarter-it-also-tripled-the-hallucinations/)、[Developers Digest: Extended Thinking in Claude](https://www.developersdigest.tech/blog/extended-thinking-claude-production-guide)、[Value Add VC: OpenAI API Pricing 2026](https://valueaddvc.com/blog/openai-api-pricing-2026-gpt-4o-o3-and-gpt-5-cost-breakdown-for-developers)
