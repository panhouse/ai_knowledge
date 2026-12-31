---
title: "コーディング支援AIの選び方・比較(GitHub Copilot・Grok Build〈旧Cursor〉・Devin Desktop・Claude Code・Codex・Cline)"
part: 8
chapter: 第2章 コーディング支援AI
tags: [GitHub Copilot, Grok Build, Cursor, Devin Desktop, Windsurf, Cline, Claude Code, Codex, ツール選定]
created: 2026-07-30
updated: 2026-12-31
---

# コーディング支援AIの選び方・比較

## これは何か

コーディング支援AIは、プログラムを書く・直す・確かめる作業を手伝うAIである。本ページは主要6製品を同じ物差しで並べ、**会社としてどれを契約するか**を決める材料をまとめる。コードを書かない決裁者が、エンジニアと同じ表を見て話せることを目指している。

2026年は名前と持ち主の変化が続いた。まず、社内の資料が古い名前のままになっていないかを確かめたい。

| 以前の名前 | 現在(2026年12月31日時点) |
|---|---|
| Cursor | 11月30日に**Grok Build**へ改称(SpaceX傘下) |
| Windsurf | 6月2日に**Devin Desktop**へ改称(Cognition) |
| Cline | 名前はそのまま。12月16日にReplitへの合流を発表し、**有料サービスは2027年1月15日で終了** |
| Roo Code | 5月15日に提供を終了 |
| Gemini CLI | 個人向けは6月18日で終了し、Antigravity CLIへ移行 |

## 仕組み・背景

### 製品は3つの型に分かれる

| 型 | 使い方 | 主な製品 |
|---|---|---|
| 今のエディタに足す | 使い慣れた画面に機能を加える | GitHub Copilot、Cline |
| エディタごと乗り換える | AIを前提に作られた画面で書く | Grok Build、Devin Desktop |
| 作業を任せる | 指示を渡し、結果を確かめる | Claude Code、OpenAI Codex |

境目は薄れており、どの製品も「任せる」機能を持つようになった。違いが出るのは、**①料金の決まり方、②選べるモデル、③管理機能、④提供元が続くか**の4点である。

## 使いどころ・使い分け

### 比較表(2026年12月31日時点・税別)

| | GitHub Copilot | Grok Build(旧Cursor) | Devin Desktop(旧Windsurf) | Claude Code | OpenAI Codex | Cline |
|---|---|---|---|---|---|---|
| 提供元 | GitHub(Microsoft) | SpaceXSI | Cognition | Anthropic | OpenAI | オープンソース(Replitに合流) |
| 個人の有料プラン | 月10 / 39 / 100ドル | 月8 / 30 / 100 / 200ドル | 月20 / 200ドル | 月20 / 100 / 200ドル | 月20ドル / 100ドル〜 | 本体は無料 |
| 組織向け(1人・月) | 19 / 39ドル | 30 / 100 / 200ドル | 組織で月80ドル(100人まで、使用量は共有) | 25 / 125ドル(年払いは20 / 100ドル) | 25ドル(年払いは20ドル) | なし |
| 料金の決まり方 | 月の枠(AIクレジット)を消費 | 週の枠。**他社モデルは別払い** | 枠+追加分 | 契約に含む枠 | 契約に含む枠 | つないだ先に実費 |
| 選べるモデル | 主要各社。上位モデルはPro+以上 | 自社+主要各社(Premium以上) | 自社+主要各社 | Claude | GPT | 自由に選べる |
| 向いている会社 | GitHubで開発し、管理を一本化したい | AI前提のエディタに移れる | クラウド上のエージェントも併用したい | 作業を任せたい。Claudeを契約済み | 作業を任せたい。ChatGPTを契約済み | 自社契約のモデルや手元のモデルだけで動かしたい |

Copilotの枠は、1クレジットが0.01ドルに当たる。月10ドルのProは1,500、組織向けの19ドルは1人1,900、39ドルは1人3,900クレジットを含む。

個別の説明は、[GitHub Copilot](github-copilot-basics.md)・[Grok Build](cursor-basics.md)・[Devin Desktop](windsurf-basics.md)・[Claude Code](../part11-ai-agents/claude-code-basics.md)・[OpenAI Codex](../part11-ai-agents/openai-codex-basics.md)・[Cline](cline-basics.md)の各ページを参照。

### 迷ったときの決め方

上から順に当てはめ、最初に「はい」となったものを第一候補にする。

1. **ChatGPTかClaudeの法人契約がすでにあるか** → 含まれているCodexかClaude Codeを先に試す
2. **GitHubで課題とレビューを管理しているか** → GitHub Copilot
3. **契約できるのがAWSやAzureのモデルだけか** → Cline。会社で支える体制があることが条件
4. **エディタを変えてもよく、書きながら使いたいか** → Grok BuildかDevin Desktop
5. **どれでもない** → GitHub Copilotの組織向けを数人で始める

**2種類の併用も現実的な選び方になる。** 「書くときの補助」と「任せる作業」で役割を分け、同じ役割のものを重ねて契約しない。

## 実務での使い方

### 10人で始めるときの費用(月払い・税別)

| 構成 | 計算 | 月額 |
|---|---|---|
| Copilot Business | 19ドル × 10人 | 190ドル |
| Copilot Enterprise | 39ドル × 10人 | 390ドル |
| Grok Build(Premium席) | 30ドル × 10人 | 300ドル+他社モデルの実費 |
| Claude Team(標準席) | 25ドル × 10人 | 250ドル |
| ChatGPT Business | 25ドル × 10人 | 250ドル |
| Devin Teams | 組織で80ドル | 80ドル+使った分 |

**基本料だけで比べない。** 枠を超えた分の扱い(止まる・待つ・追加で払う)が製品ごとに違う。Claude TeamとChatGPT Businessは、文章作成や調査にも使える契約である点も含めて考える。

### 2週間の試し方

1. **製品を2つに絞る**: 上の決め方で選ぶ
2. **同じ仕事を3つ用意する**: 小さな不具合の修正、テストの追加、既存コードの説明
3. **測るものを先に決める**: 完了までの時間、レビューでの指摘の数、使った費用
4. **使う範囲を決める**: 本番の鍵や個人情報がない環境に限る
5. **最終日に、続けるかを決める**: 「速く感じた」ではなく、測った数字で話す

### コピペで使える評価シート

```
製品名:            プラン:            期間:
試した人(人数・経験年数):

| 仕事 | かかった時間 | AIなしの見積もり | レビューの指摘数 | 費用 |
|---|---|---|---|---|
| 不具合の修正 | | | | |
| テストの追加 | | | | |
| コードの説明 | | | | |

確認したこと
- コードが学習に使われない設定になっているか:
- 利用額の上限を設定できるか:
- 退職者の利用をすぐ止められるか:
- 提供元やモデルが変わったとき、乗り換えられるか:

結論(続ける / 条件つき / やめる)と理由:
```

### 共通ルールの置き場所

社内の規約や禁止事項をファイルに書いておくと、AIが読んで従う。

| 製品 | 置き場所 |
|---|---|
| GitHub Copilot | `.github/copilot-instructions.md` |
| Grok Build(旧Cursor) | `.cursor/rules/` |
| Claude Code | `CLAUDE.md` |
| OpenAI Codex | `AGENTS.md` |
| Cline | `.clinerules` |

中身は共通の1つの文書を元にして、各ファイルへ写す。製品を乗り換えても使い回せる。

## 注意点・よくある誤解

- **「OpenAIのモデルはCursorで使えなくなった」は古い**: 8月に終了が発表されたが、12月2日の新しい契約で提供が続くことになった
- **「Clineは終わった」も不正確**: 終わるのは有料サービスで、自分のAPIキーや手元のモデルでは使い続けられる
- **月額が同じでも、できる量は違う**: 上位モデルほど枠が早く減る。普段のモデルを決めておく
- **個人契約の持ち込みを放置しない**: 学習の設定や退職時の停止を会社が管理できない。使ってよい製品と契約を一覧にする
- **年払いの前に、変化の速さを考える**: この1年で、6製品のうち3つで持ち主か名前が変わった。最初は月払いにし、更新日を予定に入れておく
- **速くなった分、確かめる仕事が増える**: レビューする人の時間を計画に入れないと、そこで詰まる
- **人気の調査だけで決めない**: 自社のコードと仕事で試した結果を優先する

## 最初の一歩

エンジニアに「今、仕事で使っているコーディングAIと、その契約者は誰か」を聞いて一覧にする。会社の契約と個人の契約が混ざっていたら、新しい製品を選ぶ前にそこから整える。

## 関連トピック

- [GitHub Copilotの基本(コーディング支援AI)](github-copilot-basics.md)
- [Grok Build(旧Cursor)の基本(AIコードエディタ)](cursor-basics.md)
- [Windsurf(Devin Desktop)の基本](windsurf-basics.md)
- [Clineの基本(コーディング支援AI)](cline-basics.md)
- [主要AIエージェントの比較と選び方](../part11-ai-agents/ai-agent-tools-comparison.md)
- [エンジニア・開発職における生成AI活用事例](../part15-job-role-cases/engineer-development-ai-use-cases.md)

## 更新履歴

### 2026-12-31: 改称・買収・現行料金に合わせて全面改訂し、比較の対象を6製品に拡大
- **内容**: CursorのGrok Buildへの改称、Clineの有料サービス終了、各社の現行料金を反映。Claude CodeとOpenAI Codexを比較に加え、10人で始める費用、2週間の試し方、評価シートを追加。「CursorでOpenAIのモデルが終了する」という旧記述を訂正
- **出典**: [GitHub Copilot プラン(公式)](https://docs.github.com/en/copilot/get-started/plans), [Grok Build Models & Pricing(公式)](https://docs.grok.com/build/agents-window/models-and-pricing), [Grok Build Team Pricing(公式)](https://docs.grok.com/build/agents-window/account/teams/pricing), [Devin 料金(公式)](https://devin.ai/pricing), [Claude 料金(公式)](https://claude.com/pricing), [Codex 料金(公式)](https://learn.chatgpt.com/docs/pricing), [Cline公式サイト](https://cline.bot/), [HarnessMap(2026年に変わった6製品)](https://dev.to/harnessmap/six-ai-coding-tools-that-changed-in-2026-roo-code-continue-cline-gemini-cli-windsurf-and-1lmo), [ForkLog(OpenAIとSpaceXの新契約)](https://forklog.com/en/openai-reverses-decision-to-disconnect-ai-models-from-elon-musks-grok-build/)

### 2026-09-15: SpaceXによるCursor買収完了・OpenAIのモデル提供終了予定と、各ツールの料金・モデル一覧を最新化
- **内容**: CursorがSpaceX傘下「SpaceXAI」として2026年8月14日に買収完了したこと、OpenAIが買収を理由に2026年11月12日付でCursorへのモデル提供を終了すると通告した件を追記。比較表・料金表をCursor(Pro+ 60ドル追加、Ultra 200ドル)・GitHub Copilot(Pro+値上げ、AI Credits制への移行と8月末のプロモーション終了、Kimi K3のGA)・Cline(BYOK実費レンジの再計測)・Windsurf/Devin Desktop(SWE-2、Teams料金)で最新化し、GitHub Agent HQや組織ガバナンス手順、判断フローチャート・注意点にモデル依存度リスクを追加
- **出典**: [SpaceX officially closes its Cursor acquisition - TechCrunch](https://techcrunch.com/2026/08/15/spacex-officially-closes-its-cursor-acquisition/), [Cursor is now a part of SpaceX - Cursor Blog](https://cursor.com/blog/joining-spacex), [OpenAI to end model access to Cursor after acquisition by Elon Musk's SpaceX - CNBC](https://www.cnbc.com/2026/08/29/openai-cursor-spacex-model-access.html), [Cursor Pricing 2026: $20 Pro, $60 Pro+, $200 Ultra - DevTools Review](https://devtoolsreview.com/pricing/cursor-pricing/), [GitHub Copilot Enterprise pricing 2026: seats, AI credits, and the September cliff - CloudZero](https://www.cloudzero.com/blog/github-copilot-enterprise-pricing/), [GitHub Copilot is moving to usage-based billing - GitHub Blog](https://github.blog/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/), [Kimi K3 is now available in GitHub Copilot - GitHub Changelog](https://github.blog/changelog/2026-08-06-kimi-k3-is-now-available-in-github-copilot/), [Cline Pricing 2026 - Automation Atlas](https://automationatlas.io/answers/cline-pricing-explained-2026), [Windsurf Pricing: 5 Plans and the Hidden Quota Cost - Emergent](https://emergent.sh/learn/windsurf-pricing), [AI Models - Devin Docs](https://docs.devin.ai/desktop/models), 公式料金ページ(cursor.com/pricing、github.com/features/copilot/plans、cline.bot/pricing)

### 2026-07-30: 初版執筆
- **内容**: Cursor・GitHub Copilot・Cline・Windsurf(現Devin Desktop)を料金・使えるモデル・自律度・エディタ形態・対象ユーザーの軸で横並び比較し、判断フローチャート、プロジェクト共通指示ファイルのコピペ実例(ツールごとの保存場所対応表付き)、GitHub Copilotの組織ガバナンス設定手順、市場シェア・満足度調査の数値、業界再編(買収)の注意点をまとめた初版を執筆
- **出典**: [AI Coding Assistant Market Share (2026 Survey) - Ideaplan](https://www.ideaplan.io/blog/ai-coding-assistant-market-share-2026), [GitHub Copilot Under Pressure: Cursor and Claude Code Are Eating Its Lunch (2026)](https://pasqualepillitteri.it/en/news/3392/github-copilot-cursor-claude-code-ai-coding-showdown-2026), [Cursor vs Windsurf vs Cline vs Copilot (2026): AI Coding Agent Comparison - AppScale Blog](https://appscale.blog/en/blog/cursor-vs-windsurf-vs-cline-vs-copilot-ai-coding-agents-2026), [Cursor Teams Upgrades Pricing for Predictability - StartupHub.ai](https://www.startuphub.ai/ai-news/technology/2026/cursor-teams-upgrades-pricing-for-predictability), [Kimi K2.7 now available for Copilot Business and Enterprise - GitHub Changelog](https://github.blog/changelog/2026-07-07-kimi-k2-7-now-available-for-copilot-business-and-enterprise/), [Windsurf Is Now Devin Desktop: Devin Local, ACP, and What the Rebrand Actually Changes - ChatForest](https://chatforest.com/builders-log/windsurf-devin-desktop-rebrand-devin-local-acp-builder-guide/), [SpaceX to acquire the AI coding startup Cursor for $60 billion - CNBC](https://www.cnbc.com/2026/06/16/spacex-spcx-cursor-acquisition-ipo.html), 各ツールの詳細な料金・機能は本リポジトリ内[Cursorの基本](cursor-basics.md)・[GitHub Copilotの基本](github-copilot-basics.md)・[Clineの基本](cline-basics.md)・[Windsurfの基本](windsurf-basics.md)の各出典を参照
