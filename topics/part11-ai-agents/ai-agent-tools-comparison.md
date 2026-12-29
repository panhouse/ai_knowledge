---
title: 主要AIエージェントの比較と選び方
part: 11
chapter: 第4章 エージェントの選び方・比較
tags: [AIエージェント, 比較, 選び方, Devin, Manus, Meta Muse, ツール選定]
created: 2026-08-05
updated: 2026-12-29
---

# 主要AIエージェントの比較と選び方

## これは何か

「AIエージェントを入れたい」と言われたとき、**何を基準にどれを選ぶか**を1ページで判断できるようにする。
2026年時点で製品が乱立しており、名前は違うが同じことをするもの、
名前が似ているが用途が全く違うものが混在しているため、まず地図を作る。

各製品の詳細は個別ページに譲り、ここでは**横並びの比較と選定の判断軸**に集中する。

## 仕組み・背景

### まず3つのタイプに分ける

エージェント選定で最初に間違えやすいのが、**タイプの違う製品を同じ表で比べてしまう**ことである。

| タイプ | 何を任せるか | 代表例 |
|---|---|---|
| **A. コーディングエージェント** | コードを書く・直す・テストする | Claude Code、Codex、Antigravity、Devin(Google Julesは2026年12月31日で提供終了) |
| **B. 業務エージェント** | 調査・分析・資料作成・ファイル整理 | Claude Cowork、Manus、ChatGPT Work / dots(個人の雑務向けにMeta Muse) |
| **C. 組み込み型エージェント** | 自社の業務フローに埋め込む | Dify / n8n / Copilot Studio のエージェント、自作(MCP・A2A) |

**A と B は「誰が使うか」で分かれる**(開発者か、それ以外の職種か)。
C は「既製品を使う」のではなく「自分で組む」話なので、比較軸がそもそも別になる
(→ [ノーコードでのAIエージェント構築](../part10-nocode-lowcode/nocode-ai-agent-building.md)、
[MCPの基本](../part09-api-development/mcp-basics.md))。
Microsoft Copilot Studio も名前に「Copilot」と付くため誤解されやすいが、実態は
GitHub Copilot(後述)とは別物の**業務エージェントをノーコードで組み立てる基盤**であり、
比較の土俵はDify・n8nと同じCに属する。

### 「エージェント」と呼ばれているが違うもの

| 呼び方 | 実態 | 置き場所 |
|---|---|---|
| Geminiのスキル(旧Gem)、Claudeのプロジェクトなど | 指示や資料を持たせたチャット。頼まれた範囲で答えるのが基本(ChatGPTのGPTsは2026年12月11日に退役) | [Part 6](../part06-custom-ai/_index.md) |
| GitHub Copilot の補完・チャット / Cursor | エディタ内の補完・チャット。人が主体 | [Part 8](../part08-specialized-ai-tools/_index.md) |
| ChatGPT Work・dots / スケジュールタスク | チャットツールに付いたエージェント機能 | [Part 3](../part03-ai-chat-tools/ai-chat-tools-agent-tasks-comparison.md) |
| Claude Code / Codex / Cowork / Devin | 委任型のエージェント製品 | このパート |

**GitHub Copilot は少しややこしい。** 主用途はエディタ内の補完・チャット(Part 8)だが、
「Issueをアサインすると自律的にPRを作る」**コーディングエージェント機能**も持っており、
この機能に限っては本ページのタイプAの比較対象になる(→後述)。

## 使いどころ・使い分け

### A-1. 対話しながら進める系(IDE・ターミナル中心、2026年12月時点)

| | [Claude Code](claude-code-basics.md) | [Codex](openai-codex-basics.md) | [Antigravity](google-antigravity-basics.md) |
|---|---|---|---|
| 提供元 | Anthropic | OpenAI | Google |
| 中心UI | ターミナル / IDE拡張 / デスクトップアプリ | アプリ(ChatGPTデスクトップに統合)/ CLI / IDE拡張 / クラウド | アプリ / CLI / IDE拡張 |
| 並列実行 | サブエージェント | クラウドで多数並列 | バックグラウンドのエージェントを並列実行、サブエージェント |
| ブラウザ操作 | 可(コンピュータ操作) | クラウド実行が中心 | **標準機能として前面** |
| モデル選択 | Claude(Opus / Sonnet / Haiku / Fable) | GPT-6系(Astra / Sol / Terra / Luna) | **Gemini と Claude**(ClaudeはPro以上) |
| 無料枠 | なし | あり(ChatGPT Free。GPT-6 Lunaのみ、デスクトップアプリで順次提供) | **あり**(週次の枠) |
| 課金の紐付け(月額) | Claude Pro $20(年払い$17相当)/ Max $100 / Ultra $200 / Team Standard席$25(年払い$20相当)・Premium席$125(同$100) | ChatGPT Plus $20 / Pro $100・$200・$500 / Business $25(年払い$20) | Google AI Pro $19.99 / Ultra $99.99〜。法人はGemini Team Standard $25(年払い$20)・Premium $125(同$100)など |
| 上限の考え方 | 5時間ごとの枠+週次上限(Ultraは審査済みなら5時間枠なし)。最上位のFableは別扱い | ChatGPTと共通の利用枠。Plusは5時間枠+週次の場合あり、Proは5時間枠なし。超過はクレジット | 無料は週次、Pro以上は5時間ごとの更新+週次。超過はAIクレジット |

**この3製品は「対話しながら進める」使い方が前提**である点で共通している。
人がターミナルやIDEを開いたまま、途中で方針を修正しながら進めるタスクに向く。

### A-2. Issueを渡してPRで受け取る系(非同期委任型、2026年12月時点)

> **2026年12月時点の注記**: この型の代表例だったGoogleの[Jules](google-jules-basics.md)は、2026年10月29日に提供終了が告知され、11月11日以降は読み取り専用、2026年12月31日で終了する。新規の選択肢からは外し、利用中の場合はJulesのページのエクスポート手順に従って移行する。

一方で、**「投げたらその場を離れ、あとでPRだけ確認する」**運用を前提にした製品群がある。
同じ「コーディングエージェント」でも運用の型が違うため、対話型とは分けて比較する。

| | Devin | GitHub Copilot cloud agent(旧コーディングエージェント) |
|---|---|---|
| 提供元 | Cognition | GitHub(Microsoft) |
| 依頼方法 | Slack / Webダッシュボード | GitHub上のCopilotパネル(Issue・PR・ファイルから)/ リポジトリの「Agents」タブ |
| 実行場所 | Devinのクラウド環境 | GitHubのクラウドサンドボックス、またはGitHub Actions上 |
| 無料枠 | あり(少量) | なし(Copilot Freeにはcloud agentが含まれない) |
| 料金(月額、2026年12月時点) | Free $0 / Pro $20 / Max $200 / Teams $80(100人まで) / Enterprise 個別見積もり | Pro $10 / Pro+ $39 / Max $100 / Business $19・人 / Enterprise $39・人 |
| 課金方式 | 個人向けはプラン付属の枠(Proは日次・週次、Maxは週次で更新)+追加クレジット。Teamsは個人枠がなく、**チーム共有のクレジットを使う** | **AIクレジット制**(月あたりPro 1,500 / Pro+ 7,000 / Max 20,000 / Business 1,900・人 / Enterprise 3,900・人)。クラウドの実行時間は別枠 |
| 特徴 | Devin ReviewがPRを自動修正、CI通過まで対応 | 既存のIssue/PRレビューフローにそのまま乗る |

**Devinの古い料金情報に注意する。** 2026年4月までのCore($20+従量)・旧Team($500/月)は廃止され、
いまは上表の構成になっている。作業量の単位「ACU」で請求されるのはEnterprise契約だけである。
Teamsは1人あたりの枠がないため、**1人の重い使い方がチーム全体のクレジットを減らす**。
人数で割った単価ではなく、チーム全体の月間消費で予算を見積もる。

**Copilot cloud agentは、AIクレジットのほかにクラウドの実行時間も使う。** 実行時間はGitHubアカウントの
月間枠から引かれるため、CI(自動テスト)でGitHub Actionsを多く使う組織は枠の取り合いに注意する。

### B. 業務エージェントの比較(2026年12月時点)

| | [Claude Cowork](claude-cowork-basics.md) | [Manus](manus-basics.md) | [ChatGPT Work / dots](../part03-ai-chat-tools/chatgpt-agent-mode-feature.md) |
|---|---|---|---|
| 得意 | ローカルファイルを扱う業務 | 長時間の自律リサーチ | Web操作を伴う作業と成果物づくり(Work)、継続的な見張り役(dots) |
| ファイル操作 | **指定フォルダを読み書き** | クラウド上で生成 | クラウド上で生成。デスクトップアプリでは許可したフォルダも扱える |
| 実行場所 | 手元のPCまたはクラウド(通常のClaudeチャットが入口) | クラウド | クラウド(クラウドブラウザ、dotsは専用クラウドコンピュータ) |
| 料金(月額) | Claude Pro $20(年払い$17相当)以上に含まれる | Free $0 / Pro $20〜(4,000クレジット〜)・$40〜(8,000クレジット〜)/ Team 1席$20〜 | ChatGPTプランに含まれる(クラウドブラウザは有料プランのみ、dotsはPlus以上) |
| 権限モデル | フォルダ・ツール単位で明示指定 | クラウド内で完結 | サイト単位の許可、重要操作の前に確認。dotsは操作ごとのカスタムルール |

**「手元のファイルを触らせるか」が最大の分岐点**である。
社内資料が自分のPCや共有ドライブにあるなら Cowork、
Web上の情報収集が主なら ChatGPT Work や Manus が向く。
なおCoworkは2026年9月に通常のClaudeチャットへ統合され、「別アプリを開く」ものから
「チャットにそのまま頼む」ものへ入口が変わった(詳細は[Claude Coworkの基本](claude-cowork-basics.md))。

#### 指示を待たずに動く「常時稼働型」

頼まれた作業だけでなく、メールや予定を継続的に見て動く製品も増えた。上表の「依頼型」とは分けて考える。

| | ChatGPTのdots | Claude Duet | [Meta Muse](meta-muse-basics.md) |
|---|---|---|---|
| 主な対象 | 個人〜法人(管理者の設定に従う) | 個人〜小規模チーム | **個人の生活まわり** |
| 使える契約 | Plus以上(法人はBusinessのPremium席・Enterpriseなど) | Pro・Max・Ultra・Team | 無料から。有料はPower $20・Maximum $100(月額) |
| 提供地域 | 対象のプランで順次提供 | EEA・英国・スイスは対象外 | 日本では2026年10月23日に開始 |
| 会社の業務での利用 | 会社のワークスペースで、管理者が許可した範囲 | 会社の契約で、許可した範囲 | **使わない**。会社が管理・監査できる製品を選ぶ |

メールや予定を見続ける権限を渡すことになるため、依頼型を使いこなしてから検討するのが安全である
(詳しい比較は[主要AIチャットツールのエージェント機能・スケジュールタスク比較](../part03-ai-chat-tools/ai-chat-tools-agent-tasks-comparison.md))。

Museのように無料で始められる製品は、会社が導入を決めなくても、社員が個人で使い始める。
「個人契約のエージェントに会社のメールやカレンダーをつながない」という一文を、先に社内ルールへ入れておく
(文例は[Meta Museの基本](meta-muse-basics.md))。

### 選定フロー

```
Q1. 任せたいのはコードを書く仕事か?
  ├ はい → Q2へ
  └ いいえ → 会社の仕事か、個人の雑務か?
              ├ 個人の雑務 → Meta Museも候補(会社のアカウントはつながない)
              └ 会社の仕事 → 手元のファイルを触らせる必要があるか?
                              ├ はい → Claude Cowork
                              └ いいえ → ChatGPT Work / Manus

Q2. 対話しながら進めたいか、投げて離席したいか?
  ├ 対話しながら進めたい → Q3へ
  └ 投げて離席し、あとでPRだけ見たい → Devin(Slack起点) /
                                        GitHub Copilot cloud agent(既存のIssue運用に乗せたい)

Q3. すでに契約しているAIベンダーはあるか?
  ├ ChatGPT → Codex(追加契約不要)
  ├ Claude  → Claude Code
  ├ Google  → Antigravity(無料枠から試せる)
  └ なし    → Q4へ

Q4. どう管理したいか?
  ├ ターミナルで対話しながら      → Claude Code
  ├ GUIで並列エージェントを俯瞰    → Antigravity
  ├ クラウドで大量並列            → Codex
  └ Slackから頼み、クレジットをチームで共有したい → Devin
```

### 判断軸として効くもの・効かないもの

| 効く軸 | 理由 |
|---|---|
| **既存契約との整合** | 追加契約・稟議が要らないだけで導入速度が変わる |
| **課金方式** | 1人ごとの枠(Claude / Google / ChatGPT)か、チーム共有のクレジット(Devin Teams)かで予算の立て方が変わる |
| **権限モデルの粒度** | 社内の情報管理ルールを満たせるか |
| **レビュー体制に合うか** | 並列で大量に出されても、人が読めなければ意味がない |
| **データの取り扱い条件** | クラウド実行で自社コード・資料が外部に渡るか |

| 効かない軸 | 理由 |
|---|---|
| ベンチマークのスコア | 数か月で入れ替わる。自社の作業での再現性は別問題 |
| 「自律的に完遂できる」という宣伝 | どの製品もレビューは必要。差は出ない |
| 対応モデルの数 | 実際に使うのは1〜2種類に落ち着く |

## 実務での使い方

### 導入前に決めておく5項目

社内展開でつまずくのは製品選定ではなく運用ルールの不在である。以下は選定と同時に決める。

```
1. 権限: 承認なしで実行してよい操作の一覧(取り消せない操作は必ず承認)
2. 対象: エージェントに渡してよいデータの範囲(機密区分ごとに可否を明記)
3. コスト: 1人あたり月額の上限と、超過時の申請フロー
4. レビュー: 誰が何を確認してからマージ・提出するか
5. 記録: 何を実行させたかのログをどこに残すか
```

権限ポリシーの雛形は[AIエージェントとは何か](ai-agent-basics.md)に、
レビュー体制の設計は
[Human in the Loop(人間参加型)の業務設計](../part12-business-practice/human-in-the-loop-basics.md)にある。

### PoC の進め方

1. **1職種・1業務に絞る。** 「全社でエージェント活用」から始めると評価できない
2. **同じタスクを2製品で試す。** 自社のコードベース・資料での差は、ベンチマークでは分からない
3. **時間ではなくレビュー工数を測る。** 「AIが5分で終えた」より
   「人の確認に何分かかったか」が導入効果を決める
4. **失敗パターンを記録する。** どういう指示で外したかが、社内ガイドラインの中身になる

効果測定の枠組みは
[生成AI導入のROI測定・効果測定の考え方](../part12-business-practice/ai-roi-measurement.md)を参照。

## 注意点・よくある誤解

- **製品選定より運用設計のほうが効果を左右する。** どれを選んでも、権限とレビューが
  決まっていなければ「怖くて使えない」か「無審査で通して事故る」のどちらかになる
- **並列実行の本数を増やしても生産性は上がらない。** 律速は人のレビューである
- **無料枠の比較は導入判断に使えない。** 無料枠は試用向けで、業務利用では必ず有料前提になる
- **「定額」でも使い放題ではない。** どの製品にも5時間ごと・週次・月次などの枠があり、
  超えると待つか追加クレジットを買うことになる。プラン選びでは月額だけでなく、
  枠を使い切ったときに業務が止まるかどうかを確認する
- **ベンダーを1社に統一する必要はない。** 開発は Claude Code、非開発職は Cowork、
  ChatGPT 契約があるチームは Codex、既存のIssue運用に乗せたいなら GitHub Copilot cloud
  agent、という併用は現実的な解である
- **この分野は数か月で変わる。** 2026年だけでも、Devinの料金体系の刷新、GitHub CopilotのAIクレジット制への移行、
  ChatGPT AgentからChatGPT Workへの改称、CoworkのClaudeチャットへの統合、Google Julesの終了告知が起きた。
  **半年前の比較記事は使えない**

## 最初の一歩

いま自社が契約しているAIベンダー(ChatGPT / Claude / Google / GitHub)を確認し、
**その中に含まれているエージェントから試す**。追加契約なしで始められるぶん、
比較検討より先に「自社の仕事でどこまで使えるか」の実感を得られる。

## 関連トピック

- [AIエージェントとは何か](ai-agent-basics.md)
- [Claude Codeの基本](claude-code-basics.md)
- [OpenAI Codexの基本](openai-codex-basics.md)
- [Google Antigravityの基本](google-antigravity-basics.md)
- [Devinの基本(Cognition社の自律コーディングエージェント)](devin-basics.md)
- [Google Julesの基本(非同期コーディングエージェント)](google-jules-basics.md)
- [Claude Coworkの基本](claude-cowork-basics.md)
- [Manusの基本(汎用自律型業務エージェント)](manus-basics.md)
- [Meta Museの基本(個人向けAIエージェント)](meta-muse-basics.md)
- [AIエージェント導入PoCの評価指標・進め方の基本](ai-agent-poc-evaluation-basics.md)
- [主要AIチャットツールのエージェント機能・スケジュールタスク比較](../part03-ai-chat-tools/ai-chat-tools-agent-tasks-comparison.md)
- [コーディング支援AIの選び方・比較](../part08-specialized-ai-tools/coding-assistant-ai-comparison.md)
- [ノーコードでのAIエージェント構築(Dify・n8n・Makeでの実務例)](../part10-nocode-lowcode/nocode-ai-agent-building.md)
- [生成AI導入のROI測定・効果測定の考え方](../part12-business-practice/ai-roi-measurement.md)

## 更新履歴

### 2026-12-29: 常時稼働型の比較表を新設し、Meta Museを追加
- **内容**: 依頼型と分けて、dots・Claude Duet・Meta Museの対象・契約・業務利用の可否を比較する表を追加。選定フローに「会社の仕事か、個人の雑務か」の分岐を入れ、個人契約のエージェントに関する社内ルールの注意を加えた
- **出典**: [Muse、日本で提供開始 | Meta](https://about.fb.com/ja/news/2026/10/muse-personal-ai-agent-launches-in-japan/)、[ChatGPT release notes | OpenAI Help Center](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

### 2026-12-22: 料金・モデル・提供形態を2026年12月時点に全面更新
- **内容**: A-1・A-2・Bの3つの比較表を公式の料金ページに合わせて更新(ClaudeのMax/Ultra、ChatGPT Proの3段階、Antigravityの法人プラン、DevinのTeams共有クレジット、CopilotのAIクレジット量、Manusの新プラン)。ChatGPT Agentを現行のChatGPT Work/dotsに改め、常時稼働型(dots・Claude Duet)の位置づけを追記
- **出典**: [Claude Pricing](https://claude.com/pricing) / [Pricing(ChatGPT Learn)](https://learn.chatgpt.com/docs/pricing) / [Google Antigravity Pricing](https://antigravity.google/pricing) / [Devin Pricing](https://devin.ai/pricing) / [Devin Docs: Billing](https://docs.devin.ai/admin/billing) / [Plans for GitHub Copilot(GitHub Docs)](https://docs.github.com/en/copilot/get-started/plans) / [About Copilot cloud agent(GitHub Docs)](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent) / [Manus membership pricing](https://help.manus.im/en/articles/11711111-what-is-the-current-membership-pricing-for-manus) / [Claude Duet is out of research preview](https://claude.com/changelog/claude-duet-out-of-research-preview) / [ChatGPT Work and Codex(OpenAI Help Center)](https://help.openai.com/en/articles/20001275)

### 2026-12-09: Google Julesの提供終了を反映
- **内容**: Julesが2026年12月31日で提供終了する(10月29日告知、11月11日以降は読み取り専用)ことを受け、非同期委任型の比較表(A-2)・分類表・判断フローからJulesを外し、終了の注記と移行手順ページへのリンクを追加した(Devin・GitHub Copilotの料金は2026年9月時点の記載のまま)
- **出典**: [Jules Changelog(Jules公式)](https://jules.google/docs/changelog/)

### 2026-09-19: Devinのクォータ制移行、GitHub Copilot・Julesを比較に追加
- **内容**: コーディングエージェントの比較を「対話しながら進める系(Claude Code / Codex /
  Antigravity)」と「Issueを渡してPRで受け取る非同期委任型(Devin / Jules / GitHub Copilot
  コーディングエージェント)」の2表に再編。Devinが2026年4月14日にCore/旧Teamプランを廃止し、
  Free / Pro $20 / Max $200 / Team($80+シート$40)へ刷新、あわせて2026年3月からACU従量課金を
  日次・週次のトークン枠(クォータ)制に切り替えたことを反映(Enterprise契約はACU課金を継続)。
  GitHub Copilotのコーディングエージェント機能(Issueアサインで自律的にPR作成、2026年6月に
  PRUからAIクレジット課金へ移行)とGoogle Julesを新たに比較・関連トピックに追加。Manusの料金を
  Free / Standard $20 / Customizable $40 / Extended $200のクレジット制に更新。Microsoft Copilot
  Studioを「組み込み型(タイプC)」の例として明記し、GitHub Copilotとの混同を防ぐ注記を追加
- **出典**: [Devin Pricing(公式)](https://devin.ai/pricing) /
  [New self-serve plans for Devin(Cognition公式ブログ)](https://cognition.com/blog/new-self-serve-plans-for-devin) /
  [Manus membership pricing(公式ヘルプセンター)](https://help.manus.im/en/articles/11711111-what-is-the-current-membership-pricing-for-manus) /
  [GitHub Copilot premium requests / billing(GitHub公式ドキュメント)](https://docs.github.com/en/copilot/reference/copilot-billing/request-based-billing-legacy/copilot-requests) /
  [Assigning and completing issues with coding agent(GitHub Blog)](https://github.blog/ai-and-ml/github-copilot/assigning-and-completing-issues-with-coding-agent-in-github-copilot/) /
  [Google Jules Pricing 2026(Agentcode)](https://agentcode.ai/google-jules-pricing) /
  [Microsoft Copilot Studio pricing(CloudZero)](https://www.cloudzero.com/blog/copilot-studio-pricing/)

### 2026-08-05: 初版執筆
- **内容**: エージェント製品をコーディング型・業務型・組み込み型の3タイプに分ける整理、
  「エージェント」と呼ばれるが実態が違うもの(GPTs・エディタ補完・チャット機能)の置き場所、
  Claude Code / Codex / Antigravity / Devin の比較表(UI・並列・課金方式・無料枠)、
  Devin の ACU 従量課金の具体額、Cowork / Manus / ChatGPT Agent の業務エージェント比較、
  選定フローチャート、効く判断軸と効かない判断軸、導入前に決める5項目、PoC の進め方を整理
- **出典**: [Claude Cowork(公式)](https://claude.com/product/cowork) /
  [Claude Code(公式)](https://claude.com/product/claude-code) /
  [Codex pricing(OpenAI)](https://learn.chatgpt.com/docs/pricing) /
  [Antigravity 料金改定(公式ブログ)](https://antigravity.google/blog/changes-to-antigravity-plans) /
  [Devin・Manus の料金は各社公開情報にもとづく比較記事を参照](https://www.firecrawl.dev/blog/best-ai-coding-agents)
