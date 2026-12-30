---
title: エージェント開発フレームワークの基本(OpenAI Agents SDK・Claude Agent SDK・LangGraph等)
part: 9
chapter: 第4章 MCP・エージェント連携
tags: [AIエージェント, OpenAI Agents SDK, Claude Agent SDK, LangGraph, Google ADK, CrewAI, マルチエージェント]
created: 2026-08-22
updated: 2026-12-30
---

# エージェント開発フレームワークの基本(OpenAI Agents SDK・Claude Agent SDK・LangGraph等)

## これは何か

目標を渡すと、自分で手順を考え、道具を使いながら仕事を進めるAIを「AIエージェント」と呼ぶ。これを自社で作るとき、「次に何をするか考える→道具を使う→結果を見てまた考える」の繰り返し、失敗したときのやり直し、人の承認待ちなどを、毎回ゼロから書くのは手間がかかる。

エージェント開発フレームワークは、この共通部分をまとめた開発用の部品集である。

このページは、開発を担当する人や、開発を発注する人が「どれを土台にするか」を決めるためのもの。完成品を使う場合は[主要AIエージェントの比較と選び方](../part11-ai-agents/ai-agent-tools-comparison.md)を先に読む。

## 仕組み・背景

どの部品集も、中身はおおむね次の6つに分かれる。

| 部品 | 役割 |
|---|---|
| 実行ループ | 考える→道具を使う→結果を見る、を終わるまで繰り返す |
| 道具(ツール) | AIに使わせる社内システムや検索。[Function Calling](function-calling-basics.md)と[MCP](mcp-basics.md)が土台 |
| 分担 | 調査役・執筆役のように、複数のエージェントに分ける |
| 状態の保存 | 会話や途中経過を残し、中断したところから再開する |
| 安全装置 | 危険な操作の前に止め、人の承認を待つ |
| 記録 | 何を考え、どの道具を使ったかを後から追う([可観測性の基本](agent-observability-and-tracing-basics.md)) |

### 2026年の大きな変化: 「動かす場所」まで預けられるようになった

以前は、部品集を使って作り、自社のサーバーで動かすのが普通だった。2026年には、実行ループも作業場所も提供元が用意する**運用つきのサービス**が加わった。OpenAIの「Agents API」と、Anthropicの「Claude Managed Agents」である。

そのため、最初に決めるのは「どの部品集か」ではなく、**「どこまで自分で動かすか」**になった。

## 使いどころ・使い分け

### まず、作る必要があるかを確かめる

1. 手順が決まっている → エージェントは不要。普通のプログラムか、[ノーコードのワークフロー](../part10-nocode-lowcode/dify-workflow-nodes.md)で作る
2. 一般的な調査・資料作成・開発の補助 → 完成品のエージェントを使う
3. 自社独自の業務ルールやシステムに深く組み込む → 作る

Microsoftの公式ガイドも、普通の関数で書ける処理なら、AIエージェントを使わずにそうするよう勧めている。

### 次に、どこまで自分で動かすかを決める

| | 運用つきサービス | 部品集を自社で動かす | APIを直接使う |
|---|---|---|---|
| 例 | OpenAI Agents API、Claude Managed Agents | Agents SDK、Claude Agent SDK、LangGraphなど | 各社の基本のAPI |
| 向く場面 | 数分〜数時間かかる作業を、早く試したい | 承認の流れ、保存場所、社内システムとの連携を細かく決めたい | 1〜2回の呼び出しで終わる。すべて自分で制御したい |
| 手間 | 小さい | 中くらい | 大きい |
| 注意 | どちらも試験提供の扱い。会話や作業の記録が提供元に残る | サーバーの運用と監視が必要 | やり直しや記録も自作する |

### 部品集の比較(2026年12月30日時点)

| 名前 | 言語 | 特徴 | 向く場面 |
|---|---|---|---|
| **OpenAI Agents SDK** | Python、TypeScript | 覚えることが少ない。担当の引き継ぎ、隔離された作業場所、音声にも対応。他社のモデルにもつなげる | OpenAIのモデルが中心で、早く形にしたい |
| **Claude Agent SDK** | Python、TypeScript | Claude Codeの中身を部品として使える。ファイル編集・コマンド実行・Web検索が最初から入っている | ファイルやコードを扱う作業を、自社のアプリに組み込みたい |
| **LangGraph** | Python、TypeScript | 処理の流れを図のように定義する。途中保存と再開、承認待ちに強い。モデルを選ばない | 分岐や承認の多い業務を、決めたとおりに動かしたい |
| **Google ADK** | Python、TypeScript、Go、Java、Kotlin | 対応する言語が多い。Gemini以外に、ClaudeやOpenAIのモデルも使える | Google Cloudで動かす。Javaなどの既存システムがある |
| **Microsoft Agent Framework** | .NET、Python(Goは試験提供) | AutoGenとSemantic Kernelの正式な後継。エージェントと、手順が決まった流れの両方を扱う | Azureや.NETの資産がある |
| **CrewAI** | Python | 役割を持つエージェントのチーム(Crew)と、全体の流れ(Flow)を分けて書く | 役割分担のある処理を、少ない記述で試したい |

迷ったら、**すでに契約しているモデルとクラウドに合わせる**。社内の審査、支払い、サポートがそのまま使えるからである。分岐と承認が複雑な業務なら、LangGraphかMicrosoft Agent Frameworkのように、流れを明示できるものを選ぶ。

## 実務での使い方

### 最小のコード例(OpenAI Agents SDK、Python)

社内の在庫を調べる道具を1つだけ持つ例。

```python
# pip install openai-agents   (環境変数 OPENAI_API_KEY を設定しておく)
from agents import Agent, Runner, function_tool

@function_tool
def get_stock(item_code: str) -> str:
    """商品コードから在庫数を調べる"""
    stock = {"A-100": 12, "B-200": 0}          # 実際は社内のデータベースを参照する
    return f"{stock[item_code]}個" if item_code in stock else "該当する商品がありません"

agent = Agent(
    name="在庫案内",
    model="gpt-6-luna",
    instructions="在庫の質問に答えます。必ずget_stockで調べ、推測で答えないでください。",
    tools=[get_stock],
)

result = Runner.run_sync(agent, "A-100は今いくつありますか?", max_turns=5)
print(result.final_output)
```

`max_turns`は、AIを呼び出す回数の上限である(書かない場合は10回)。うまくいかないときに費用がかさむのを防ぐため、仕事に合わせて明示しておく。

### 費用の考え方

| かかるもの | 目安 |
|---|---|
| 部品集そのもの | 無料で使えるものがほとんど |
| モデルの利用料 | 費用の中心。1つの仕事で何度もAIを呼ぶので、1回の質問より大きくなる |
| 運用つきサービス | Claude Managed Agentsは、モデルの利用料に加えて動いている時間1時間あたり$0.08。OpenAI Agents APIは、モデル・道具・作業場所の標準料金 |
| 記録と監視 | 例: LangSmithは無料枠あり、有料は1人あたり月$39から(別に従量課金) |

見積もりは「1回の仕事で何回AIを呼んだか」を、20件ほど実測して出す。

### 発注・設計で決めておくこと(コピペ用)

```
【エージェント開発の確認表】
任せる仕事: ○○(始まりの合図と、終わりの条件)
エージェントにする理由: 手順を事前に決められないのはどの部分か
使わせる道具: 読むだけ=○○/書き込む=○○
人の承認が必要な操作: 送信・削除・支払い・外部への公開
上限: 1件あたり○回・○分・○円で止める
動かす場所: 自社・提供元(記録が残る日数: ○日)
記録: 誰が、いつ、何を頼み、どの道具が動いたかを残す
合格の基準: 課題20件のうち○件以上。失敗しても取り消せる
乗り換え: 道具はMCPで作り、部品集に依存する部分を小さくする
更新: 版を固定し、○か月ごとに上げて課題20件を再実行する
```

## 注意点・よくある誤解

- **「部品集を入れれば安全」ではない**: 承認や権限の機能はあっても、何を止めるかは自分で決める。外部の文章を読ませるなら、[プロンプトインジェクション](../part04-risk-security/prompt-injection-basics.md)への備えも必要である。
- **変化が速い**: 1.0に達していないものもある。2026年12月下旬の時点で、OpenAI Agents SDK(Python)は0.30、Claude Agent SDK(Python)は0.2の版である。版を固定し、上げるときは必ず試験する。
- **名前が消えることもある**: OpenAIの画面で組む「Agent Builder」は、2026年11月30日に提供を終えた。後継はAgents SDKか、ChatGPTのワークスペースエージェントと案内されている。
- **「オープンソース」でも、条件は確かめる**: Claude Agent SDKの公式ドキュメントは、利用にAnthropicの商用利用規約が適用されると説明している。また、自社の製品で、利用者にClaudeの個人アカウントでログインさせることは、事前の承認なしにはできない。APIキーを使う。
- **運用つきサービスは、機密データの条件に注意する**: OpenAI Agents APIもClaude Managed Agentsも、データを保存しない契約(ゼロデータ保持)の対象外である(Claudeには自社設置版の例外がある)。OpenAI Agents APIでデータの保管地域を指定できるのは、米国だけである。
- **エージェントを増やせば賢くなるわけではない**: 分担を増やすほど、費用と失敗の原因が増える。まず1つで試し、足りない理由がはっきりしてから分ける([マルチエージェントの基本](../part11-ai-agents/multi-agent-orchestration-basics.md))。

## 最初の一歩

上のコード例を動かし、存在しない商品コードを聞いてみる。「わからない」と答えるか、作り話をするかを見れば、指示と道具の作り方の大切さがわかる。

## 関連トピック

- [MCP(Model Context Protocol)の基本](mcp-basics.md)
- [Function Calling(Tool Calling)の基本](function-calling-basics.md)
- [A2A(Agent2Agent)プロトコルの基本](a2a-protocol-basics.md)
- [AIエージェントの可観測性・トレーシングの基本](agent-observability-and-tracing-basics.md)
- [AIエージェントとは何か](../part11-ai-agents/ai-agent-basics.md)
- [マルチエージェント・オーケストレーションの基本](../part11-ai-agents/multi-agent-orchestration-basics.md)
- [AIエージェント導入PoCの評価指標・進め方の基本](../part11-ai-agents/ai-agent-poc-evaluation-basics.md)
- [ノーコードでのAIエージェント構築](../part10-nocode-lowcode/nocode-ai-agent-building.md)

## 更新履歴

### 2026-12-30: 運用つきサービスの登場に合わせて全面改訂
- **内容**: OpenAI Agents APIとClaude Managed Agentsを加え、「どこまで自分で動かすか」から決める構成に変更。6つの部品集の対応言語・特徴を公式情報に更新し、Agent Builderの終了、Claude Agent SDKの利用条件(「MIT(OSS)」とだけ書いていた説明を訂正)、発注・設計の確認表を追加
- **出典**: [OpenAI: Agents SDK](https://developers.openai.com/api/docs/guides/agents-sdk)、[OpenAI: Agents API](https://developers.openai.com/api/docs/guides/agents-api)、[OpenAI: Deprecations](https://developers.openai.com/api/docs/deprecations)、[OpenAI Agents SDK(Python)](https://openai.github.io/openai-agents-python/)、[Anthropic: Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)、[Anthropic: Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)、[Anthropic: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)、[LangChain: Pricing](https://www.langchain.com/pricing)、[Google: ADK](https://adk.dev/)、[Microsoft: Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/)、[CrewAI](https://docs.crewai.com/en/introduction)、[PyPI: openai-agents](https://pypi.org/project/openai-agents/)、[PyPI: claude-agent-sdk](https://pypi.org/project/claude-agent-sdk/)

### 2026-08-22: 初版執筆
- **内容**: エージェント開発フレームワークの定義とMCP・Part11既製品との境界を整理し、OpenAI Agents SDK・Claude Agent SDK・LangGraph・Google ADK・Microsoft Agent Framework・CrewAIの6つを言語/ライセンス/料金/設計思想/向いている場面で比較。エージェントループ・ハンドオフ・状態・ガードレール・可観測性という共通部品の説明、フレームワーク横断の用語対応表、OpenAI Agents SDKの最小コード例、選定の判断基準、バージョンの不安定さ・統廃合リスクなどの注意点をまとめた
- **出典**: [OpenAI: The next evolution of the Agents SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/), [TechCrunch: OpenAI updates its Agents SDK to help enterprises build safer, more capable agents](https://techcrunch.com/2026/04/15/openai-updates-its-agents-sdk-to-help-enterprises-build-safer-more-capable-agents/), [OpenAI Agents SDK (Python) 公式ドキュメント](https://openai.github.io/openai-agents-python/), [Anthropic Claude Agent SDK Docs: Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview), [GitHub: anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python), [LangChain: LangGraph Platform pricing](https://www.truefoundry.com/blog/langgraph-pricing), [Google Developers Blog: Agent Development Kit - Making it easy to build multi-agent applications](https://developers.googleblog.com/en/agent-development-kit-easy-to-build-multi-agent-applications/), [GitHub: google/adk-python](https://github.com/google/adk-python), [Microsoft Learn: Microsoft Agent Framework Overview](https://learn.microsoft.com/en-us/agent-framework/overview/), [InfoQ: Microsoft Agent Framework Harness and Hosted Agents Reach General Availability](https://www.infoq.com/news/2026/08/agent-framework-harness-ga/), [AgentMarketCap: Microsoft Retires AutoGen](https://agentmarketcap.ai/blog/2026/04/13/microsoft-autogen-maintenance-mode-agent-framework-sunset-2026), [techjacksolutions: CrewAI Pricing - Open Source vs Enterprise Plans (2026)](https://techjacksolutions.com/ai-tools/crewai/crewai-pricing/)
