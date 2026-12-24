---
title: AIエージェント運用のガバナンス設計(権限ポリシー・監査ログ・コスト管理)
part: 11
chapter: 第5章 運用・ガバナンス
tags: [AIエージェント, ガバナンス, 権限管理, 監査ログ, コスト管理, MCP, プロンプトインジェクション, DS-930]
created: 2026-08-06
updated: 2026-12-24
---

# AIエージェント運用のガバナンス設計(権限ポリシー・監査ログ・コスト管理)

## これは何か

Claude Code・GitHub Copilotのコーディングエージェント・Google Antigravity・Claude Coworkのような「委任型」のAIエージェント製品は、導入すること自体は簡単だが、**どこまで承認なしで動かせるようにするか**を決めないまま使い始めると、意図しないファイル削除・機密情報の送信・想定外のコスト発生といった事故につながる。本ページは、各製品が実際にどんな権限設定・監査ログ・コスト管理の機能を持っているか、そして企業として何を追加で決めておくべきかを整理する。個別ツールの基本機能は[Claude Codeの基本](claude-code-basics.md)等の各論ページに譲り、ここでは**運用として何を設計すべきか**に絞る。

## 仕組み・背景

AIエージェントのガバナンスが必要になる理由は単純で、エージェントは「チャットに答えるだけ」の生成AIと違い、**実際にファイルを編集し、コマンドを実行し、時にはメール送信や決済のような取り消せない操作まで行う**ためである。OWASP(Webアプリケーションセキュリティの国際コミュニティ)が2025年12月に公開した「Top 10 for Agentic Applications 2026」は、この分野のリスクを整理した業界標準的なチェックリストで、**「最小権限の原則(principle of least agency)」**――エージェントに与える自律性・ツールアクセス・認証情報のスコープを、その作業に必要な最小限にとどめる――を軸に据えている([出典](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/))。

ガバナンス設計は大きく3つの要素に分かれる。

1. **権限ポリシー**: どの操作を自動実行してよく、どこで人の承認を挟むか
2. **監査ログ**: 誰が・いつ・何を実行したかを後から追跡できるか
3. **コスト管理**: エージェントはチャットの数倍〜数十倍のトークンを消費しうるため、使いすぎをどう防ぐか

これに加えて、エージェントがWebページやメール・ドキュメントを自律的に読み込む場合は、悪意ある指示が紛れ込む「間接プロンプトインジェクション」というエージェント特有のセキュリティリスクも生じる(詳細は後述)。

## 使いどころ・使い分け

### 組織として固定できる設定(2026年12月時点)

利用者が選ぶ権限モード(手動承認・自動審査・全許可など)の製品別の対応表は[自律度レベルと権限設計](ai-agent-autonomy-levels-and-permission-design.md)にまとめている。ガバナンスで見るべきなのは、そのうち**管理者が固定でき、利用者が緩められないもの**である。

| 製品 | 管理者が固定できる主な設定 | 注意 |
|---|---|---|
| Claude Code | 管理設定(managed settings)で、組織の権限ルールだけを有効にする(`allowManagedPermissionRulesOnly`)、全許可モードを使えなくする(`permissions.disableBypassPermissionsMode`)、Autoモードを外す(`permissions.disableAutoMode`)、承認したMCPサーバーだけに絞る(`allowManagedMcpServersOnly`) | ターミナルとVS Code(v2.1.283以降)はAutoモードが既定。手動承認から始めたい組織は、管理設定で明示する必要がある([出典](https://code.claude.com/docs/en/permission-modes)) |
| Claude Cowork | Team・Enterpriseではコネクタのツール権限で組織設定が優先される。Web検索やClaude in Chromeも無効化できる | Enterpriseの既定は手動承認(Manual)、TeamはAuto |
| GitHub Copilot cloud agent | 外部への通信を許可リストに絞るファイアウォールを組織全体に強制できる([出典](https://github.blog/changelog/2026-04-03-organization-firewall-settings-for-copilot-cloud-agent/)) | エージェントは自分のPRを承認・マージできない。本番への反映は、GitHub Actionsの環境保護ルールで別に止める |

CodexやAntigravityなど、上の表にない製品の設定は[OpenAI Codexの基本](openai-codex-basics.md)・[Google Antigravityの基本](google-antigravity-basics.md)を参照。

### 何を自動実行させ、何を人の承認に残すか

判断の軸は「取り消せるか、取り消せないか」である。ファイルの下書き作成・調査・ドラフト生成のような**やり直しが効く操作**は自動化の余地があるが、削除・送信・課金・本番環境へのpush・契約行為のような**取り消せない操作**は、必ず人の承認を残す。

## 実務での使い方

### 1. 権限ポリシーの最小設計(小さな企業でもすぐ決められる項目)

- **自動承認してよい操作**: ファイルの読み取り、ドラフト作成、ローカル環境でのテスト実行
- **都度確認させる操作**: ファイルの上書き・削除、外部ネットワークへのアクセス、Gitへのpush
- **原則禁止する操作**: 本番データベースへの書き込み、決済・契約行為、社外への一括送信

Claude Codeであれば、これを`settings.json`に次のような形で書ける(実際のプロジェクト構成に応じて調整する)。

```json
{
  "permissions": {
    "allow": ["Read(*)", "Bash(npm test)"],
    "ask": ["Edit(*)", "Bash(git push*)"],
    "deny": ["Bash(rm -rf*)", "Read(./.env)"]
  }
}
```

### 2. 監査ログ: 使い方に応じて残す量を変える

すべての利用に同じ記録を求めると続かない。デジタル庁の「AI駆動開発実践ガイドブック」(DS-930、2026年12月17日公表)は、開発でのAI利用について、記録の水準を段階で分ける例を示している。開発以外の業務にも置き換えやすい。

| 使い方 | 残す記録(DS-930の例示) | 業務エージェントでの置き換え例 |
|---|---|---|
| 低リスクの利用(コード補完など) | 使ったツール・モデルと、関連するプルリクエスト | 使ったツールと成果物の保存先 |
| 設計・仕様の判断に影響する利用 | 上に加え、判断の根拠になったやり取りの概要 | 稟議・提案の根拠に使ったやり取りの要点 |
| 機密情報を扱う利用 | 上に加え、入力した情報の区分と講じた措置 | 顧客情報の有無と、マスキングの内容 |
| ファイル変更・コマンド実行をさせる利用 | 上に加え、実行の記録と、人が承認した操作の記録 | 送信・更新・削除の実行履歴と承認者 |

DS-930は保管のしかたにも触れている。企業の規程にそのまま使える要点は4つ。

- 指示1回ごとではなく、**作業の単位(タスクなど)ごと**に残せばよい
- 個人の端末の中だけに置かず、組織が管理する場所に集める
- 変更・削除には管理者権限と理由の記録を求める
- 入出力の全文を保存する場合は、ログ自体が機密情報になる。閲覧できる人と保存期間を絞る

製品側で取れるログには差がある(2026年12月時点)。

| 製品 | 取れるもの | 対象・制約 |
|---|---|---|
| Claude Enterprise: Compliance API | チャット・ファイル・プロジェクトに加え、**CoworkとClaude Codeのセッション全文**(指示、応答、ツールの呼び出しと結果)を取得できる。端末上のセッションは既定で6年保存(組織が保存期間を決めていればその期間) | セッションの取得はEnterpriseのみ。データを保持しない契約(ZDR)のセッションは対象外。トークン数と費用は含まれない([出典](https://platform.claude.com/docs/en/manage-claude/compliance-sessions)) |
| Claude Team・Enterprise: OpenTelemetry | Coworkの指示、ツール実行、ファイルアクセス、人の承認・却下、トークン数と概算費用を、自社の監視基盤へリアルタイムに送る | 受け取る側の基盤は自社で用意する。Claude Duetのチャットの記録には使えない([出典](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry)) |
| GitHub Copilot | エージェントのセッション記録を、ログ分析基盤(SIEM)へ流し続けられる | 2026年7月にパブリックプレビューとして公開。対象は、会社がアカウントを管理するEnterprise Cloud([出典](https://github.blog/changelog/2026-07-02-copilot-agent-session-streaming-is-now-in-public-preview/)) |
| Microsoft Copilot Studio | Microsoft Purviewと連携した監査ログと保持ポリシー | 開発→検証→本番の段階的な公開と組み合わせられる([出典](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)) |

### 3. コスト管理: 「止まる上限」と「知らせるだけの上限」を区別する

エージェントは並列実行や長時間の繰り返しで、チャットより多くのトークンを消費する。主要製品には、上限に達すると利用を止める機能がそろってきた。ただし**既定では止まらない設定**が残っているので、展開前に確認する(2026年12月時点)。

| 製品 | 上限を置ける単位 | 達したときの動き | 既定で注意する点 |
|---|---|---|---|
| Claude Enterprise | 組織全体・グループ・個人。グループで1つの予算を分け合う設定もある | 実行中のリクエストは完了し、次から止まる。CoworkやClaude Codeの作業は途中で止まることがある。毎月1日0時(UTC)に再開 | どの上限も当てはまらず、席の既定が「Unlimited」だと上限なし。SlackのClaude Tag(チャンネル利用)は個人・グループの上限の対象外で、別に設定する([出典](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide)) |
| ChatGPT Enterprise・Edu | ワークスペースの既定・グループ・個人 | その人の対象機能が使えなくなる。実行中の作業は少し超えて終わることがある | クレジット制の契約では、共有クレジットを使い切った後の超過利用の上限が「No limit」から始まる。通知だけでは止まらない([出典](https://help.openai.com/en/articles/20001001-manage-usage-limits-and-overages-in-chatgpt-enterprise-and-edu)) |
| GitHub Copilot | 個人・コストセンター・組織・エンタープライズ | 個人の予算は必ず止まる | 個人以外の予算は「Stop usage when budget limit is reached」が**既定でオフ**。オンにしないと超過分が課金され続ける([出典](https://docs.github.com/en/copilot/concepts/billing/budgets-for-usage-based-billing)) |

実務では、①組織全体に「止まる上限」を1つ置く、②部門やグループに上限を割り振る、③増額の申請先を決める、の順に設定すると、想定外の請求と「締め切り前に止まって困る」の両方を減らせる。予算の決め方は[生成AI利用コストの管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)を参照。

### 4. サンドボックス化と本番環境の分離

複数のエージェントを並行して動かす場合、Gitのワークツリー(作業ディレクトリを分けて複数ブランチを同時に扱う仕組み)は手軽だが、OSパッケージや環境変数、認証情報は共有されたままのため、**セキュリティ境界にはならない**点に注意が必要である。より確実な分離が必要な場合は、コンテナ単位での分離(ファイルシステム・プロセス・ネットワークを個別に隔離する仕組み)を追加で組み合わせる。本番環境への書き込み権限は、GitHub Actionsの環境保護ルールのように「必須レビュアーの設定」「自己承認の禁止」を製品側の機能として設定できる仕組みを活用するのが、現時点で最も具体的に実装しやすい方法の1つである。

### 5. 間接プロンプトインジェクションへの備え

エージェントがWebページやメール・ドキュメントを自律的に読み込む場合、そのコンテンツに人間には見えない(CSSで隠す、ゼロサイズのフォントを使う、HTMLコメント内に埋め込む等の)悪意ある指示が仕込まれ、エージェントがそれに従ってしまうリスクがある(間接プロンプトインジェクション)。ReAct型のエージェントを対象にした研究では、こうした攻撃が24〜47%の確率で成功したという報告もある([出典](https://www.sentinelone.com/cybersecurity-101/cybersecurity/indirect-prompt-injection-attacks/))。対策の基本は「エージェントがどの情報源を信頼できる指示として扱ってよいか」を制限する設計であり、Webブラウジングや外部ドキュメント読み込みを許可する範囲は、業務上必要な最小限にとどめる。

### 6. 外部連携(MCP)を承認するときの確認項目

MCP(Model Context Protocol)は、AIツールを社内外のサービスやデータにつなぐ標準的な仕組みである。DS-930は、MCPの仕様上のセキュリティ対策は発展途上で、安全性は実装と運用に大きく左右されるとして、12の確認観点を挙げている。社内の申請書に使えるよう、質問の形に直した。

```
【MCP・コネクタ利用申請の確認項目】
□ 1. 提供元は信頼でき、今も保守されているか
□ 2. バージョンを固定し、更新時に機能や要求権限の変化を確認するか
□ 3. 読む・書く・消す・送る・実行する、を個別に許可できるか
□ 4. 本番環境につながっていないか(検証用か読み取り専用か)
□ 5. 機密情報を扱う連携を、公開情報だけの連携と分けているか
□ 6. 外部への通信先を必要なものに絞っているか
□ 7. 連携先からの応答を「指示」ではなく「データ」として扱うか
□ 8. アクセストークンの権限は最小限か
□ 9. 担当部門の承認を受けた連携だけを使っているか
□ 10. 外部から取得した設定ファイルやスクリプトの中身を確認したか
□ 11. 送信されるデータ、保存条件、操作ログの有無を確認したか
□ 12. やめるときに、連携解除・権限削除・トークン失効まで行うか
```

承認して終わりにせず、許可した連携とトークンを定期的に棚卸しする。承認済みのサーバーが後から機能やアクセス範囲を変えた例が報告されていると、DS-930は注意を促している。

### 7. エージェントを「社員」と呼ばない

エージェントに名前や役職を付けて組織図に載せる会社がある。ボストン大学のEmma Wiles氏らとボストン コンサルティング グループの研究は、この見せ方が確認の質に影響しうることを示した。人事・財務の管理職1,261人に、誤りを仕込んだ同じ文書を「AIツール」「AI社員」「人間の社員」の作成物として見せた実験である。

- 全体では、誤りの発見への影響は小さかった
- ただし、**すでにAIエージェントを組織図に載せている会社の管理職**では、「AI社員」と示されると、「AIツール」の場合より見つけた誤りの割合が17%低かった。他人に確認を回すことが増え、自分の責任と感じる度合いも下がった

著者のサイトで「進行中の研究」に分類されている段階で、対象も限られる。それでも、運用ルールに入れる価値のある対策ははっきりしている。エージェントの出力には**確認する人の名前を1人書く**。社内での呼び方は「担当者」ではなく「ツール」にそろえる。

### 日本国内の動向(2026年12月時点)

**① AI事業者ガイドライン第1.2版(総務省・経済産業省、2026年3月31日)**: 法的拘束力のないソフトローだが、国内でAIを開発・提供・利用する事業者の事実上の基準になっている。第1.2版では、AIエージェントとフィジカルAI(ロボットなど現実世界で動くAI)について、定義・便益・リスク・留意事項・システム例が付属資料に追加された。報道によれば、リスクとして「人間の意図しない商品の注文やファイル削除」などの動作を挙げ、重要な意思決定への人間の関与、適切な権限設定、継続的な監視、操作履歴や入出力のログを管理する体制づくりを留意事項に挙げている。具体的な条文は一次資料で確認したうえで社内規程に引用する。

**② デジタル庁「源内基準」第1版(2026年10月)**: デジタル庁が政府職員向けの生成AI利用環境「源内」にAIエージェント(エージェントチャット・源内工房)を導入するのに合わせ、AISI(AIセーフティ・インスティテュート)の協力を得て定めた基準。デジタル庁は自治体や企業の参考モデルになることを期待するとしており、**国内で公開されている、エージェント運用ルールの最も具体的なひな形**として使える。要点は次のとおり。

| 項目 | 源内基準での扱い | 企業で置き換えると |
|---|---|---|
| 想定リスク | 誤った判断の連続実行、作業ファイルの誤消去・改変、権限を超えた処理、機密情報の不適切な取扱い | 本ページの「取り消せない操作」の洗い出しと同じ |
| 利用者の条件 | 特性・能力・限界を理解し、実行内容や権限、出力を確認・判断できるリテラシーを持つ職員の利用を基本とする | 研修の受講や社内認定を利用開始の条件にする |
| 統制措置 | 利用目的と実行権限の限定、重要な処理での職員の確認・承認、ログの保存、利用停止機能、定期的な性能評価、スキルの審査、責任主体の明確化 | 権限ポリシー・承認フロー・監査ログ・緊急停止手順・定期レビューの各規程に対応させる |
| 役割分担 | 「利用者」「管理者」(各府省庁の管理担当)「源内開発者」(デジタル庁)ごとに責務と遵守事項を定める | 利用部門・情報システム部門・基盤の運用担当に分けて責任を書く |
| 共有スキルの扱い | 職員が作ったスキル(業務手順や判断基準をAIエージェントが実行できる形にまとめたもの)を無条件に共有せず、審査・品質評価・セキュリティ確認・版管理・廃止手続きの仕組みを整備する | 社内で配布するスキル・プロンプト集にも承認と版管理を入れる |
| 高リスク業務の記録 | 一定の高リスク業務では、通常のアクセスログとは別に「AI利用記録」(入力データ、プロンプト、参照したデータ、生成された回答、使用した基盤モデル、処理時刻など)を必須にする機能の実装を検討 | 監査ログの「最低ライン」に加えて、重要業務だけは判断過程まで残す |

民間製品の利用について、源内基準は「提供事業者が定める機能、権限体系、ログ…の範囲内で利用することが基本」になるため、管理者から見て挙動や利用実態がブラックボックス化するおそれがあると指摘している。企業が既製のエージェント製品を選ぶときも、**取得できるログの粒度と権限設定の細かさを、導入前に製品ごとに確認する**という本ページの考え方と一致する。

**③ デジタル庁「AI駆動開発実践ガイドブック」(DS-930、2026年12月17日)**: 政府情報システムの開発でAIを使うときの参考文書。本ページのログの段階分けとMCPの確認項目はここから引いた。LLMアプリの代表的なリスク集「OWASP Top 10 for LLM Applications」(2025年版)の各項目に、開発での対策を対応させた表も載っている。たとえば「過剰な権限」には、許可レベルを決める、本番環境と認証情報に触れさせない、サンドボックスで通信範囲を絞る、の3つを当てている。開発を外部に委託する場合の契約条項は[AIコーディングエージェントを使う開発のルール作り](ai-coding-agent-rules-for-outsourced-development.md)で扱う。

**④ 企業の体制づくりの例**: LINEヤフーは2023年の経営統合時に「AI倫理ガバナンス部門」を新設し、人事総務領域のAI活用ではこの部門と各事業部門が業務内容・データの機微性・影響範囲に応じて利用可否を判断する体制を敷いている([出典](https://www.lycorp.co.jp/ja/sustainability/esg/social/responsible-ai/))。

## 注意点・よくある誤解

- **「エージェント製品にガバナンス機能がある」と「組織にガバナンス体制がある」は別**: 各製品はそれぞれの安全機能(権限モード、ファイアウォール、監査ログ)を持つが、それらを組み合わせて「誰が・どの業務で・どこまでの権限を与えるか」を決める全体設計は、製品が代わりにやってくれるわけではない。自社で権限ポリシーの一覧表を作り、定期的に見直す運用が必要になる。
- **「サンドボックス」という言葉の粒度に注意する**: Gitワークツリーによる分離とコンテナによる分離は、どちらも「サンドボックス」と呼ばれることがあるが、安全性のレベルが大きく異なる。前者は複数エージェントの作業衝突を防ぐ程度の分離であり、認証情報の漏洩やホスト環境への影響を防ぐセキュリティ境界にはならない。
- **「上限を設定した」だけでは止まらないことがある**: 通知だけの上限、既定でオフの停止設定、上限の対象外になる機能がある。設定後に、テスト用のグループへ小さな上限を置いて、本当に止まるかを確かめる。
- **監査ログの対象範囲は変わる**: Claude Coworkは以前Compliance APIの対象外とされていたが、2026年12月時点の公式ドキュメントでは対象に入っている。逆に、契約形態やプランで取れないログもある。古い比較記事で判断せず、導入時と年1回は公式ドキュメントで対象範囲を確認する。
- **「自律的にできる」という宣伝文句をそのまま信じない**: 各社のマーケティングは自律性の高さを強調しがちだが、実際にどこまで人の確認なしで進められるかは、権限設定・組織のリスク許容度次第で変わる。導入時は保守的な設定から始め、実績を見ながら緩めていく方が事故が少ない。

## 最初の一歩

自社で使っている(または導入予定の)エージェント製品について、「取り消せない操作(削除・送信・課金・本番デプロイ)」を1つ書き出し、それが自動承認の対象になっていないか設定を確認する。なっていた場合は、都度確認(ask)または禁止(deny)に変更する。

## 関連トピック

- [Claude Codeの基本](claude-code-basics.md)
- [AIエージェントの自律度レベルと権限設計の基本](ai-agent-autonomy-levels-and-permission-design.md)
- [AIコーディングエージェントを使う開発のルール作り(内製・外部委託)](ai-coding-agent-rules-for-outsourced-development.md)
- [主要AIエージェントの比較と選び方](ai-agent-tools-comparison.md)
- [MCPの基本](../part09-api-development/mcp-basics.md)
- [AIエージェントとは何か](ai-agent-basics.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)
- [プロンプトインジェクションとは何か(仕組みと対策)](../part04-risk-security/prompt-injection-basics.md)
- [生成AI利用コストの管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)
- [公共・自治体における生成AI活用事例](../part14-industry-cases/public-sector-ai-use-cases.md)(源内のAIエージェント利用環境)

## 更新履歴

### 2026-12-24: 監査ログ・コスト上限・組織設定を最新化し、MCPの確認項目を追加
- **内容**: Claude Coworkが「Compliance APIの対象外」、主要製品に「予算上限で自動停止する機能は一般的でない」という古い記述を、2026年12月時点の公式情報に合わせて訂正。デジタル庁DS-930のログの段階分けとMCPの確認観点12項目、「AI社員」という見せ方の影響を調べた研究を追加。製品別の権限モード表は自律度レベルのページに一本化した
- **出典**: [デジタル庁「AI駆動開発実践ガイドブック」(DS-930)](https://www.digital.go.jp/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79) / [Claude Docs: Retrieve session transcripts](https://platform.claude.com/docs/en/manage-claude/compliance-sessions) / [Claude Help: Monitor Cowork with OpenTelemetry](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry) / [Claude Help: Enterprise consumption guide](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide) / [Claude Code Docs: Permission modes](https://code.claude.com/docs/en/permission-modes) / [Claude Code Docs: Admin setup](https://code.claude.com/docs/en/admin-setup) / [OpenAI Help: Manage usage limits and overages](https://help.openai.com/en/articles/20001001-manage-usage-limits-and-overages-in-chatgpt-enterprise-and-edu) / [GitHub Docs: Budgets for usage-based billing](https://docs.github.com/en/copilot/concepts/billing/budgets-for-usage-based-billing) / [Emma Wiles: Research(論文要旨)](https://www.emmawiles.com/research/) / [HBR: Why You Shouldn't Treat AI Agents Like Employees(2026年5月6日、冒頭のみ確認)](https://hbr.org/2026/05/research-why-you-shouldnt-treat-ai-agents-like-employees)

### 2026-11-19: 「日本国内の動向」を最新化(源内基準・AI事業者ガイドライン第1.2版)
- **内容**: デジタル庁「源内基準」第1版(2026年10月)のAIエージェント統制措置・役割分担・スキル審査・AI利用記録を、企業の規程に置き換える対応表として追加。AI事業者ガイドライン第1.2版の記述を、出典で確認できたAIエージェント関連の追加内容(リスク例と留意事項)に差し替え、一次資料で確認できなかった「事前申請・承認」の記述を削除
- **出典**: [デジタル庁「ガバメントAI 源内 ガバナンス・セキュリティ・セーフティに関する基準」第1版(2026年10月)](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/b033337d-dad1-4493-9316-d929597e4667/9bbaf559/20261020_policies_genai_guideline_02.pdf) / [Digital Agency: GENAI Standards(2026年11月6日更新)](https://www.digital.go.jp/en/policies/genai/agent-safety-standard) / [総務省・経済産業省「AI事業者ガイドライン(第1.2版)概要」(2026年3月31日)](https://www.soumu.go.jp/main_content/001064299.pdf) / [トラベルボイス: AI事業者ガイドライン第1.2版の解説(2026年3月31日)](https://www.travelvoice.jp/20260331-159520)

### 2026-08-06: 初版執筆
- **内容**: Part 11第5章「運用・ガバナンス」の未執筆枠として、Claude Code・OpenAI Codex・GitHub Copilotコーディングエージェント・Google Antigravity・Claude Coworkの権限モデル比較、監査ログの実装状況(Claude Compliance API、GitHub Agent-Logs-Url等)、コスト管理(Anthropic Console・OpenAI管理コンソールの支出制御)、サンドボックス化と本番分離、間接プロンプトインジェクションへの備え、AI事業者ガイドライン第1.2版・LINEヤフーの国内動向を整理
- **出典**: [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)、[Claude Code Docs: Settings](https://code.claude.com/docs/en/settings)、[GitHub Changelog: Organization firewall settings](https://github.blog/changelog/2026-04-03-organization-firewall-settings-for-copilot-cloud-agent/)、[GitHub Changelog: Agent session streaming](https://github.blog/changelog/2026-07-02-copilot-agent-session-streaming-is-now-in-public-preview/)、[Claude Platform Docs: Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-api)、[Microsoft Learn: Security and governance in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)、[OpenAI: New usage analytics and spend controls for enterprises](https://openai.com/index/chatgpt-enterprise-spend-controls/)、[SentinelOne: Indirect Prompt Injection](https://www.sentinelone.com/cybersecurity-101/cybersecurity/indirect-prompt-injection-attacks/)、[LY Corporation: 責任あるAIへの取り組み](https://www.lycorp.co.jp/ja/sustainability/esg/social/responsible-ai/)
