# 更新ログ

毎朝のルーティンによる執筆・改訂の記録。新しい日付が上。過去分は削除しない。

<!-- 新しいエントリはこの行のすぐ下に追加する -->

## 2027-01-02
- [生成AI利用コストの管理・予算配分](topics/part12-business-practice/ai-cost-management-and-budgeting.md): 2027年1月の料金改定に合わせて全面改訂し、OpenAIの上限設定の記述を「強制停止も選べる」に訂正、3社の上限設定の比較表・モデル別の月額試算・月次報告のひな形を追加
- [建設・不動産業における生成AI活用事例](topics/part14-industry-cases/construction-realestate-ai-use-cases.md): 導入事例カタログに大成建設・朝日工業社・三菱地所リアルエステートサービスの3件を追加し、効果の数字を比べるときの注意を追記
- [人材育成・研修(L&D)担当における生成AI活用事例](topics/part15-job-role-cases/learning-development-ai-use-cases.md): 導入事例カタログに商工中金・関西みらい銀行・オリックス生命保険の3件を追加し、研修の効果を業績で測る比べ方を追記
- [銀行員(窓口・融資担当)における生成AI活用事例](topics/part15-job-role-cases/bank-teller-loan-officer-ai-use-cases.md): 導入事例カタログに群馬銀行・第四北越銀行・東邦銀行の3件を追加し、稟議書の前の工程(情報収集・比較資料・聞き漏れの確認)に広がる傾向を追記
- [ローカルLLMの基本(自社PC・サーバーで動かす生成AI)](topics/part08-specialized-ai-tools/local-llm-basics.md): 「自社に必要か」の判断を軸に全面改訂し、PCの条件別のモデル表を2026年12月時点に更新、Ollamaのクラウドモデルで入力が社外に送られる点と無効にする設定を追加
- [オープンソースAIモデルのライセンス比較(商用利用時の論点)](topics/part08-specialized-ai-tools/open-source-model-license-comparison.md): 各社のライセンス原文をもとに全面改訂し、売上10億ドル超の企業は社内利用でも別契約が必要なMistral 5、GLM-5.4・Kimi K3系・Qwen3.8-Maxの条件を追加
- [タスク分解プロンプティング(複雑な依頼をステップに分ける技法)](topics/part05-prompt-engineering/task-decomposition-prompting.md): 「人が途中で確かめるために分ける」を軸に全面改訂し、情報は最初に全部渡して確認ポイントで止める基本形・引き継ぎ用と点検用のプロンプトを追加
- [Computer Use(画面操作エージェント)の仕組みと実務の基本](topics/part09-api-development/computer-use-basics.md): 3社の現行仕様に合わせて全面改訂し、RPAとの違い・操作の手数と費用の関係・開発依頼用の要件メモ・指示文の例を追加
- [LLMの仕組み:確率的単語予測と学習プロセス](topics/part02-llm-basics/llm-mechanism-basics.md): 「よくある疑問を仕組みから説明する」構成に全面改訂し、一度に扱える量の表を現行モデルに更新(知識の区切りを追加)、資料をもとに答えさせる指示文を追加
- [LLMの得意・不得意と挙動の特性](topics/part02-llm-basics/llm-strengths-and-limitations.md): 知識の区切り(ナレッジカットオフ)を現行モデルの一覧表に差し替え
- [AIの分類と生成AIの位置づけ](topics/part01-ai-basics/ai-classification-and-generative-ai.md): 「目的から種類を選ぶ」を軸に全面改訂し、5種類の整理・よくある選び間違い・組み合わせの例・整理用プロンプトを追加、代表的な製品を現行に更新
- [IT・情報通信における生成AI活用事例](topics/part14-industry-cases/it-telecom-ai-use-cases.md): NTTドコモのネットワーク保守AIエージェントの効果を2026年6月の説明会の内容に更新(あわせて候補台帳に本日の調査結果を記録)

## 2027-01-01
- [認識系AIの応用(画像認識・音声認識・従来型自然言語処理)](topics/part01-ai-basics/recognition-ai-applications.md): 音声認識の節を書き直し、OpenAIの音声APIの終了(2027年1月6日〜2月26日)と移行先・後継にない機能・用途別の候補を追加
- [Azure OpenAI Service・Amazon Bedrock経由でのLLM API利用の基本(直接契約との違い)](topics/part09-api-development/enterprise-cloud-llm-api-basics.md): 現行モデルに合わせて全面改訂し、日本から使うときの処理場所・上位モデルの30日保存の条件・情シス向けの質問票を追加
- [モデルの種類と選び方(マルチモーダル・パラメータ数・SLM・VLM)](topics/part02-llm-basics/model-types-and-selection-basics.md): 現行モデルに合わせて全面改訂し、データの種類ごとの対応表・公開モデルに必要なメモリ・軽いモデルで足りるかを確かめる依頼文を追加
- [店舗・販売スタッフ職における生成AI活用事例](topics/part15-job-role-cases/retail-store-staff-ai-use-cases.md): 導入事例カタログにLowe's・Ace Hardware・The Home Depotの3件を追加し、「事例から見える傾向」を更新
- [保険営業(生命保険・損害保険)における生成AI活用事例](topics/part15-job-role-cases/insurance-agent-ai-use-cases.md): 導入事例カタログに住友生命・エヌエヌ生命・バリュー・エージェントの3件を追加し、「事例から見える傾向」に対話練習の評価のしかたの違いを追記
- [自動車業界における生成AI活用事例](topics/part14-industry-cases/automotive-industry-ai-use-cases.md): 導入事例カタログにマツダ・ホンダ・フォルクスワーゲン グループの3件を追加し、「事例から見える傾向」を更新
- [医療・ヘルスケアにおける生成AI活用事例](topics/part14-industry-cases/healthcare-ai-use-cases.md): 導入事例カタログに京都岡本記念病院・九州大学病院・亀田総合病院の3件を追加し、「事例から見える傾向」を更新
- [臨床開発・治験担当者(CRA・CRC)における生成AI活用事例](topics/part15-job-role-cases/clinical-trial-cra-crc-ai-use-cases.md): 導入事例カタログに琉球大学病院・化合物安全性研究所・Merckの3件を追加し、「事例から見える傾向」を更新
- [画像・PDFの読み取り活用(Vision入力)の基本](topics/part07-data-analysis/vision-input-basics.md): 「間違い方の違い」を軸に全面改訂し、手書きの精度に関する研究・各社の現行の上限・読めない文字を明示させる指示文を追加
- [Chain-of-Thought(CoT)プロンプティング](topics/part05-prompt-engineering/chain-of-thought-prompting.md): 「順に考えてと書くべきか」を軸に全面改訂し、効果を測った研究と、考えを書かせる指示が断られるモデルの注意を追加
- [Zero-shot・Few-shotプロンプティング](topics/part05-prompt-engineering/zero-shot-and-few-shot-prompting.md): 考えの過程を書かせる例の案内を削除して代わりの書き方を追加し、推奨の例の数を現行の公式ガイドに合わせて訂正
- [生成AIの最新モデル動向と乗り換えの判断基準](topics/part13-ai-trends/ai-model-trends-basics.md): 「いつ乗り換えるか」を軸に全面改訂(ページ名も変更)し、値下がり・提供期間・振り替えの傾向、2027年1〜4月の終了予定、台帳と検証シートを追加
- [ファインチューニング・RAG・プロンプトの使い分け](topics/part02-llm-basics/finetuning-vs-rag-vs-prompting.md): OpenAIの追加学習サービスの終了日を2026年12月15日に訂正し、各社の対象モデルと学習済みモデルの置き換え手順を追加(あわせて候補台帳に本日の調査結果を記録)

## 2026-12-31
- [Grok Build(旧Cursor)の基本(AIコードエディタ)](topics/part08-specialized-ai-tools/cursor-basics.md): 改称・新料金・他社モデルの別払いに合わせて全面改訂し、OpenAIモデル終了の旧記述を提供継続に訂正、費用の試算と社内案内文を追加
- [DeepSeekの基本](topics/part03-ai-chat-tools/deepseek-basics.md): V4.1-Flash世代と現行料金に合わせて全面改訂し、使い方ごとのデータの行き先・他社の小型モデルとの費用比較・米国の排除命令・社内ルール文を追加
- [造園・エクステリア業界における生成AI活用事例](topics/part14-industry-cases/landscaping-exterior-industry-ai-use-cases.md): 導入事例カタログを新設して首藤造園・タケダ造園・那覇造園土木・Good Earth Landscapingの4件を追加し、「事例から見える傾向」を新設
- [エンジニア・開発職における生成AI活用事例](topics/part15-job-role-cases/engineer-development-ai-use-cases.md): 導入事例カタログにみずほ証券・博報堂テクノロジーズ・ラッコの3件を追加し、「事例から見える傾向」に調査業務からの着手と定着の支援を追記
- [動画生成AIの基本(Google Flow・Runway・Kling・Luma・Adobe Fireflyの選び方)](topics/part08-specialized-ai-tools/video-generation-ai-basics.md): Soraの終了・VeoからGemini Omniへの移行・Kling 4.0に合わせて全面改訂し、作り直しを含めた費用の試算・指示文・公開前の確認表を追加
- [音声・音楽生成AIの基本(Suno・ElevenLabs・Google Lyriaなどの選び方)](topics/part08-specialized-ai-tools/audio-music-generation-ai-basics.md): 「誰が・何に使えるか」を軸に全面改訂し、Suno v6系・Lyria 4・ElevenLabs Musicの人数制限・声の保護の動きを反映、声の同意書の項目を追加
- [画像生成AIの基本(ChatGPT・Gemini・Midjourney・Adobe Firefly・Stable Diffusionの選び方)](topics/part08-specialized-ai-tools/image-generation-ai-basics.md): Nano Banana 3・Images 2.6世代に合わせて全面改訂し、会社の売上による利用条件と公開範囲の比較・指示の6項目・API費用の試算を追加
- [ゲーム業界における生成AI活用事例](topics/part14-industry-cases/game-industry-ai-use-cases.md): 導入事例カタログにスクウェア・エニックス(QA)・カプコン(検証)・ネクストニンジャの3件を追加し、「事例から見える傾向」を更新
- [点数法(ルーブリック採点)プロンプティング](topics/part05-prompt-engineering/rubric-scoring-prompting.md): 採点の癖と対策を2026年の研究と公式ガイドで更新し、「合否・比較」を軸に全面改訂、別の会話で使う点検用の指示文と人の判定との照合手順を追加
- [自己整合性(Self-Consistency)プロンプティング](topics/part05-prompt-engineering/self-consistency-prompting.md): 効果の頭打ちと間違いの集中を示す研究を反映し、「人が見る件を見つける」方法として全面改訂、割れ方ごとの扱いと分類用の指示文を追加
- [Clineの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/cline-basics.md): Replitへの合流と有料サービスの終了(2027年1月15日)に合わせて全面改訂し、止まるもの・残るもの、切り替え手順、社内案内文を追加
- [コーディング支援AIの選び方・比較](topics/part08-specialized-ai-tools/coding-assistant-ai-comparison.md): 改称・買収・現行料金に合わせて全面改訂し、Claude Code・Codexを加えた6製品の比較、10人で始める費用、2週間の試し方と評価シートを追加
- [特化型AIツールの選び方(用途別マップと比較)](topics/part08-specialized-ai-tools/specialized-ai-tools-selection-guide.md): Cursorの改称・Clineの有料サービス終了・Soraの終了などを用途別の表と料金表に反映
- [点数法(ルーブリック採点)プロンプティング](topics/part05-prompt-engineering/rubric-scoring-prompting.md): Geminiの置き場所の記述をスキルに訂正(あわせて候補台帳に本日の調査結果を記録)

## 2026-12-30
- [ストリーミング応答(Streaming)の基本](topics/part09-api-development/streaming-api-basics.md): 3社の現行APIに合わせて全面改訂し、途中で切れたときの見分け方・再開方法と開発者向けの要件メモを追加
- [バッチ処理(Batch API)の基本](topics/part09-api-development/batch-api-basics.md): 4社の現行仕様に合わせて全面改訂し、OpenAIの保存期間の誤りを訂正、費用の試算と確認表を追加
- [リアルタイム音声API(ボイスエージェント構築)の基本](topics/part09-api-development/realtime-voice-api-basics.md): GPT-Live・Gemini Live Duplex 1を加えて3つの方式に整理し、料金表を現行値に差し替え、費用の見積もり方と電話受付の指示文を追加
- [保育・幼児教育における生成AI活用事例](topics/part14-industry-cases/childcare-early-education-ai-use-cases.md): 導入事例カタログに仙台市の児童館・加賀市・狛江市の3件を追加し、「傾向のまとめ」を更新
- [教育における生成AI活用事例](topics/part14-industry-cases/education-ai-use-cases.md): 文部科学省ガイドラインの改定素案(Ver.2.1、2026年12月23日)の要点を立場別の表で追加
- [記者・編集者における生成AI活用事例](topics/part15-job-role-cases/journalist-editor-ai-use-cases.md): 導入事例カタログに北海道文化放送・TBSテレビ・東奥日報社の3件を追加し、「事例から見える傾向」を書き直し
- [GAS(Google Apps Script)からのAI API連携](topics/part09-api-development/gas-ai-api-integration.md): 現行モデルに合わせて全面改訂し、メニューで実行する構成と3社共通のコードに差し替え、終了予定のモデルを追記
- [エージェント開発フレームワークの基本(OpenAI Agents SDK・Claude Agent SDK・LangGraph等)](topics/part09-api-development/agent-development-framework-basics.md): 運用つきサービス(OpenAI Agents API・Claude Managed Agents)を加えて「どこまで自分で動かすか」から選ぶ構成に全面改訂し、発注・設計の確認表を追加
- [ハルシネーションとは何か・対策](topics/part04-risk-security/hallucination-and-countermeasures.md): 裁判例と評価ランキングを2026年11〜12月時点に更新し、対策を4段階に整理して全面改訂、点検用の指示と確認の記録を追加
- [ケアマネジャー(介護支援専門員)における生成AI活用事例](topics/part15-job-role-cases/care-manager-ai-use-cases.md): 導入事例カタログにおはなリハ・浅井ヘルスケアグループ・多可町の3件を追加し、「事例から見える傾向」を更新

## 2026-12-29
- [ChatGPTのCanvas機能](topics/part03-ai-chat-tools/chatgpt-canvas-feature.md): 終了したパネルの説明を縮め、ライティングブロックとSpaceの「ページ」の使い分け・現行の手順に書き直し
- [ChatGPTのメモリ(Memory)機能](topics/part03-ai-chat-tools/chatgpt-memory-feature.md): 公式ヘルプの現行仕様で書き直し、新旧2方式の違い・完全に消す手順・一時的なチャットの選択肢を追加(カスタム指示の適用に関する誤りを訂正)
- [ChatGPTのWeb検索機能](topics/part03-ai-chat-tools/chatgpt-web-search-feature.md): 公式ヘルプの現行仕様で書き直し、OpenAIのクローラー3種の役割と robots.txt の設定例を追加(第三者推計の数値は削除)
- [ChatGPTの画像生成機能](topics/part03-ai-chat-tools/chatgpt-image-generation-feature.md): Images 2.6(GIF・参照写真の保存)に合わせて書き直し、編集操作・残り回数の確認場所・API料金を公式情報に更新
- [ChatGPTの初期設定とデータ利用のオプトアウト](topics/part03-ai-chat-tools/chatgpt-initial-setup-and-opt-out.md): データ保護に絞って書き直し、評価ボタンの例外・削除後の扱い・社内配布用の案内文を追加
- [上下水道(水道インフラ)業界における生成AI活用事例](topics/part14-industry-cases/water-utility-industry-ai-use-cases.md): 導入事例カタログに名古屋市上下水道局×KK Generation・Regional Water Authority・DC Waterの3件を追加し、「事例から見える傾向」を更新
- [証券・資産運用業界における生成AI活用事例](topics/part14-industry-cases/asset-management-securities-industry-ai-use-cases.md): 導入事例カタログにみずほ証券・大和証券(AIオペレーター)・大和アセットマネジメントの3件を追加し、「事例から見える傾向」を更新
- [AIエージェント導入PoCの評価指標・進め方の基本](topics/part11-ai-agents/ai-agent-poc-evaluation-basics.md): 出典に記載のない目安値を削除して全面改訂し、課題集の作り方・PoC計画書の雛形・失敗分析の依頼文を追加
- [OpenAI APIの基本](topics/part09-api-development/openai-api-basics.md): 現行4モデル(GPT-6.3 Astra〜GPT-6 Luna)と料金に合わせて全面改訂し、費用の試算・上限設定・終了予定の一覧(2027年1月14日のGPT-4o・GPT-4.1系など)を追加
- [教員・保育士における生成AI活用事例](topics/part15-job-role-cases/teacher-childcare-worker-ai-use-cases.md): 導入事例カタログに八丈町・かすみがうら市・Oak National Academy(英国の比較試験)の3件を追加し、新座市・宝塚市の効果と「事例から見える傾向」を更新
- [主要LLM APIの横断比較(OpenAI・Anthropic・Google)](topics/part09-api-development/llm-api-cross-tool-comparison.md): 3社の現行モデル・料金に差し替え、単価が上がる境目の違い・月1万件の試算・選定の手順を追加
- [主要AIエージェントの比較と選び方](topics/part11-ai-agents/ai-agent-tools-comparison.md): 常時稼働型(dots・Claude Duet・Meta Muse)の比較表を新設し、選定フローに個人の雑務向けの分岐を追加

## 2026-12-28
- [Claude Codeの基本](topics/part11-ai-agents/claude-code-basics.md): モデルの節をOpus 5.6・Sonnet 5.6世代に更新し、必要バージョン・消費量の増加・旧モデルへの自動切り替えの注意点を追加
- [Google Geminiの基本](topics/part03-ai-chat-tools/google-gemini-basics.md): 法人向けの節にWorkspace不要の「Gemini Team」を加えて3つの入口に整理し、Mac・Windows版アプリの新機能を日本での利用可否つきで追加
- [Claude Coworkの基本](topics/part11-ai-agents/claude-cowork-basics.md): クラウド実行への一本化(10月6日)とチャット統合後の画面に合わせて全面改訂し、承認モード・定期タスク・管理者設定の節を新設
- [JSONモード・Structured Outputsの基本](topics/part09-api-development/json-mode-structured-outputs.md): Claude Opus 5.6・Sonnet 5.6でスキーマ一致の保証がなくなった点と対処手順・実例を追加し、3社の対応表とスキーマの書き方の違いを更新
- [生成AIの出力検証(出力側ガードレール)の基本](topics/part04-risk-security/ai-output-validation-basics.md): Bedrockの個人情報フィルタの種類数を訂正してツールの引数が検査されない点を追加し、Azureの根拠確認機能の終了とClaude 5.6世代の変更を反映
- [ChatGPTの初期設定とカスタム指示の書き方](topics/part03-ai-chat-tools/chatgpt-custom-instructions.md): 終了したPulse・GPTsの記述を整理し、設定手順・文字数・メモリ・一時的なチャットの説明を公式ヘルプの現行内容に更新
- [総務職における生成AI活用事例](topics/part15-job-role-cases/general-affairs-ai-use-cases.md): 導入事例カタログに電通・三菱重工業・日立社会情報サービスの3件を追加し、「事例から見える傾向」に問い合わせ窓口の一本化を追記
- [研究開発(R&D)職における生成AI活用事例](topics/part15-job-role-cases/rd-ai-use-cases.md): 導入事例カタログに日本ペイントグループ・沢井製薬・住友ゴム工業の3件を追加し、「事例から見える傾向」に検索対象の分け方を追記
- [スポーツ業界における生成AI活用事例](topics/part14-industry-cases/sports-industry-ai-use-cases.md): 導入事例カタログにPGA TOUR・Bundesliga・スポーツナビ(LINEヤフー)の3件を追加し、「事例から見える傾向」を新設
- [Function Calling(Tool Calling)の基本](topics/part09-api-development/function-calling-basics.md): Claudeの新しいモデルでツール使用の強制指定がエラーになる点を追加し、3社の対応表を現行APIに更新、ツール説明文の良い例・悪い例を新設

## 2026-12-27
- [主要AIチャットツールのプラン・料金・モデル横断比較(ChatGPT/Gemini/Claude/Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-plan-model-comparison.md): Workspace不要の法人プラン「Gemini Team」を追加して3社比較表を新設し、Claude 5.6世代と年末年始に切れる割引を反映
- [プロンプトの基本構成要素](topics/part05-prompt-engineering/prompt-basic-structure.md): 設定場所の表をGPTs・Gem前提から「全体の指示・プロジェクト・スキル」に書き直し、「ステップバイステップ」の扱いを各社の現行ガイドに合わせて更新
- [システムプロンプトの役割と書き方](topics/part05-prompt-engineering/system-prompt-basics.md): GPTs・Gem前提の記述を外して設定場所を更新し、各社APIの現行仕様と「ルールを崩させない一文」を追加
- [ロール(役割)プロンプティング](topics/part05-prompt-engineering/role-prompting.md): 役割の保存先をGPTs・Gemからプロジェクト・スキルに差し替え、役割入りスキルの例を追加
- [AIエージェントのSkills(スキル)機能とは何か](topics/part11-ai-agents/claude-skills-and-agent-skills-basics.md): ChatGPT・Gemini・Copilotの作成場所を加えて非エンジニア向けに全面改訂し、持ち運び時の制限値・悪意あるスキルへの備えを新設(Claudeの対象プランと組織配布の誤りも訂正)
- [ChatGPTの「プロジェクト」機能](topics/part03-ai-chat-tools/chatgpt-projects-feature.md): GPTsの終了に合わせて使い分け表を書き直し、GPTsからの移し方を新設(Eduのファイル上限も訂正)
- [RAGの評価方法(RAGAS・LLM-as-a-Judgeなど)](topics/part07-data-analysis/rag-evaluation-basics.md): 指標の対応と正解データの要否の誤りを訂正し、採点プロンプト・RAGAS 0.4.4の脆弱性修正・OpenAI Evals終了を反映
- [看護師・医療従事者における生成AI活用事例](topics/part15-job-role-cases/nurse-medical-staff-ai-use-cases.md): 導入事例カタログに橘病院・台北医学大学の附属系3病院・Mercyの3件を追加し、「事例から見える傾向」を更新
- [調剤薬局・ドラッグストア業界における生成AI活用事例](topics/part14-industry-cases/pharmacy-drugstore-industry-ai-use-cases.md): 導入事例カタログにスギ薬局(2件)・ふたば薬局・日本調剤の計4件を追加し、「事例から見える傾向」を新設
- [パチンコ・アミューズメント業界における生成AI活用事例](topics/part14-industry-cases/amusement-pachinko-industry-ai-use-cases.md): 導入事例カタログを新設して善都・大井ニュー東京・GENDAの3件を追加し、来店告知と生成AI広告の注意点を追記
- [ガードレール(生成AIの入出力安全対策)の基本](topics/part04-risk-security/ai-guardrails-basics.md): ツール別の既定値を追加してCopilot Studioの誤りを訂正し、Azureの機能終了(2027年4月30日)と判定モデルの見逃し率を反映
- [ジェイルブレイク(脱獄)とは何か・対策](topics/part04-risk-security/jailbreak-basics.md): Gemini・Copilot Studioの既定値を反映し、防御指示の雛形に例外要求への備えを追加してGPTs・Gem前提の記述を削除

## 2026-12-26
- [廃棄物処理・リサイクル業界における生成AI活用事例](topics/part14-industry-cases/waste-management-recycling-ai-use-cases.md): 導入事例カタログに調布市・高松市・鎌ケ谷市の3件を追加し、福岡市を2026年11月の本番提供に合わせて更新
- [プロンプトテンプレート化(変数管理・再利用のコツ)](topics/part05-prompt-engineering/prompt-templating.md): 保存先をGPTs・Gemからスキル中心に差し替え、テンプレートをスキルに書き換える実例を追加
- [プロンプトの検証・反復改善の進め方(テストケース設計とバージョン管理)](topics/part05-prompt-engineering/prompt-testing-and-iteration.md): 終了したAnthropic・OpenAIの評価機能を整理してツール対応表を更新し、テスト表の一括判定プロンプトを追加
- [メタプロンプティング](topics/part05-prompt-engineering/meta-prompting.md): 終了したGPTs・Gem・旧Workbenchの記述を削除し、スキル中心の対応表に差し替え、やり取りから指示書を作らせる実例を追加
- [非エンジニアのための「バイブコーディング」実践ガイド](topics/part11-ai-agents/vibe-coding-for-non-engineers.md): 公開範囲の確認場所・主要4ツールの料金表・依頼文2本を新設し、無関係な脆弱性を例に挙げていた誤りを削除
- [マルチエージェント・オーケストレーションの基本](topics/part11-ai-agents/multi-agent-orchestration-basics.md): 5つの協調パターン・分ける条件・コスト比較を追加し、Claude Code・Codex・Antigravityの機能を最新化、依頼文2本を新設
- [会計事務所・税理士法人における生成AI活用事例](topics/part14-industry-cases/accounting-tax-firm-industry-ai-use-cases.md): 導入事例カタログにベンチャーサポート税理士法人・SEVENRICH会計事務所・アイユーコンサルティンググループの3件を追加し、「事例から見える傾向」を新設
- [鉄鋼・金属加工業における生成AI活用事例](topics/part14-industry-cases/steel-metal-processing-ai-use-cases.md): 導入事例カタログにJFEスチール・一菱金属・岡田研磨の3件を追加し、「事例から見える傾向」を新設
- [広報・PR職における生成AI活用事例](topics/part15-job-role-cases/pr-communications-ai-use-cases.md): 導入事例カタログに電通・いえらぶGROUP・クラスターの3件を追加し、「事例から見える傾向」を更新
- [経営者・管理職における生成AI活用事例](topics/part15-job-role-cases/executive-management-ai-use-cases.md): 導入事例カタログにNTTドコモビジネス・GMOインターネットグループ・三谷産業の3件を追加し、「事例から見える傾向」を更新

## 2026-12-25
- [ノーコードでのAIエージェント構築(Dify・n8n・Makeでの実務例)](topics/part10-nocode-lowcode/nocode-ai-agent-building.md): 料金表を公式の現行値に差し替えて試算例を追加し、Dify・n8n・Makeの2026年秋の変更を反映(n8nの課金説明の誤りも訂正)
- [海外の経理・会計AI企業一覧](topics/part17-overseas-ai-companies/finance-accounting-ai-companies-overseas.md): Rillet・Basis・Rogo(12月10日に4億ドル調達)の3社を追加し、Ramp・BILLの業績を最新化
- [内部監査職における生成AI活用事例](topics/part15-job-role-cases/internal-audit-ai-use-cases.md): 導入事例カタログに国立大学・Grupo Bimbo・Capital Oneの3件を追加し、監査役等の生成AI利用調査(71%が利用)を追記
- [製造業における生成AI活用事例](topics/part14-industry-cases/manufacturing-ai-use-cases.md): 導入事例カタログに日本精工・日東工業・アルプスアルパインの3件を追加し、「事例から見える傾向」を更新
- [金融・保険における生成AI活用事例](topics/part14-industry-cases/finance-insurance-ai-use-cases.md): 導入事例カタログに三菱UFJ銀行・損害保険ジャパン・ライフネット生命・コモンウェルス銀行の4件を追加し、「事例から見える傾向」を更新
- [Difyワークフローの基本](topics/part10-nocode-lowcode/dify-workflow-basics.md): v1.18〜v1.21の変更(出力ルート・チャットツール承認・外部AIからのMCP接続)を追加し、料金と上限を公式の現行値に訂正
- [Meta AIの基本](topics/part03-ai-chat-tools/meta-ai-basics.md): Meta Oneの日本価格(Core 949円・Premium 2,900円など)を反映し、別製品「Muse」との違いを追加
- [Meta Museの基本(個人向けAIエージェント)](topics/part11-ai-agents/meta-muse-basics.md): 新規執筆(Meta AIとの違い、安全設計、料金、日本で使える範囲、個人契約エージェントへの社内ルール例)

## 2026-12-24
- [Zapierの基本](topics/part10-nocode-lowcode/zapier-basics.md): MCP課金(2027年1月5日まで無料、以後1タスク)とタスク上限到達時の動きを訂正し、モデル別のタスク消費表とNext Gen Zapsを追加
- [n8n・Make・Zapierの比較と使い分け](topics/part10-nocode-lowcode/automation-tools-comparison.md): 公式価格での料金表と試算例を新設し、ZapierのMCP課金(2027年1月5日まで無料、以後1タスク)とn8nの機能を最新化
- [生成AIに向く業務・向かない業務の切り分け](topics/part12-business-practice/ai-task-suitability.md): アイデア出しで案が似通う問題と対策・プロンプト例を新設し、BCG実験とMETR計測の数値を一次情報に合わせて訂正
- [n8nの基本](topics/part10-nocode-lowcode/n8n-basics.md): n8n 3.0の更新前チェック(npm起動の廃止など)・プレビュー中のAgents・現行料金(Businessはセルフホスト専用)を反映して最新化
- [地方銀行・信用金庫業界における生成AI活用事例](topics/part14-industry-cases/regional-bank-credit-union-ai-use-cases.md): 導入事例カタログにしんきん共同センター・大光銀行・京葉銀行の3件を追加し、碧海信用金庫の効果(月間約1,800時間)を反映
- [営業職における生成AI活用](topics/part15-job-role-cases/sales-ai-use-cases.md): 導入事例カタログにみずほ銀行・Microsoft・Lumen Technologiesの3件を追加し、「事例から見える傾向」を更新
- [データアナリスト/BIアナリスト職における生成AI活用事例](topics/part15-job-role-cases/data-analyst-ai-use-cases.md): 導入事例カタログに楽天グループ・東京電力エナジーパートナー・OpenAIの3件を追加し、「事例から見える傾向」を更新
- [AIエージェント運用のガバナンス設計](topics/part11-ai-agents/ai-agent-governance-basics.md): 監査ログ(Coworkのセッション取得)と費用上限の古い記述を訂正し、DS-930のログの段階分け・MCPの確認12項目・「AI社員」表現の研究を追加
- [学習塾・予備校における生成AI活用事例](topics/part14-industry-cases/cram-school-tutoring-industry-ai-use-cases.md): 個別指導学院サクシードの運営元の誤りを訂正し、同社のスクールAI全教室導入を事例カードに追加

## 2026-12-23
- [OpenAI Codexの基本](topics/part11-ai-agents/openai-codex-basics.md): GPT-6世代のモデル・クレジット単価・プラン別の枠に全面更新し、権限の節をサンドボックス×承認ポリシーの2軸で書き直し
- [引越し業界における生成AI活用事例](topics/part14-industry-cases/moving-relocation-industry-ai-use-cases.md): MOTA「YUIE引越し見積もり」の仕組みの誤りを訂正し、配信停止中のアプリと裏付けの取れない需要予測の記述を修正
- [フードデリバリー業界における生成AI活用事例](topics/part14-industry-cases/food-delivery-industry-ai-use-cases.md): 導入事例カタログにZomato・iFood・Uber Eatsの海外3件を追加し、「事例から見える傾向」を更新
- [秘書・エグゼクティブアシスタント職における生成AI活用事例](topics/part15-job-role-cases/executive-assistant-ai-use-cases.md): 導入事例カタログにLINEヤフー・Commercial Bank of Dubai・Würth ITの3件を追加し、「事例から見える傾向」を新設
- [人材紹介エージェント(キャリアアドバイザー)における生成AI活用事例](topics/part15-job-role-cases/recruiting-agent-career-advisor-ai-use-cases.md): 導入事例カタログにZERO TALENT・テンプスタッフフォーラム・テクノブレーンの3件を追加し、「事例から見える傾向」を新設
- [AIコーディングエージェントを使う開発のルール作り(内製・外部委託)](topics/part11-ai-agents/ai-coding-agent-rules-for-outsourced-development.md): 新規執筆(デジタル庁DS-930をもとに、入力情報・権限・委託契約・納品物・ログの決め方と申請書/条項のたたき台を整理)
- [主要AIチャットツールの音声対話機能比較](topics/part03-ai-chat-tools/ai-chat-tools-voice-comparison.md): ChatGPTのGPT-Live-1.2移行(カメラ・画面共有の一本化)を比較表・起動手順・注意点に反映
- [コンテキストウィンドウの基本](topics/part02-llm-basics/context-window-basics.md): モデル比較表をClaude 5.6世代・GPT-6.3 Astra・Gemini Heliumに更新し、Claudeの画面別(チャット/Cowork)の上限の違いを追記
- [推論モデル(Reasoning Model)とは何か](topics/part02-llm-basics/reasoning-model-basics.md): Claude 5.6世代・GPT-6.3 Astra・Gemini Heliumの思考レベルと既定値を反映し、モデル乗り換え時の注意点を追加
- [トークンとは何か](topics/part02-llm-basics/what-are-tokens.md): 料金表をClaude Opus 5.6・Sonnet 5.6、GPT-6.3 Astra、Gemini Heliumに合わせて更新し、キャッシュ料金とFast modeの補足を最新化

## 2026-12-22
- [主要AIチャットツールのCanvas/Artifacts機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-canvas-artifacts-comparison.md): Claude Sheets・Whiteboards・Motionの正式提供(12月17日)を反映し、共有方法・書き出し先・対応プランの比較表とコピペ例を更新
- [ChatGPTのエージェント機能(ChatGPT Work・dots)とスケジュールタスク](topics/part03-ai-chat-tools/chatgpt-agent-mode-feature.md): PC画面を操作するSkydive(12月14日公開)の節を新設し、ChatとWorkの統合・GPT-6.3 Astra・dotsへのメール依頼を反映
- [主要AIエージェントの比較と選び方](topics/part11-ai-agents/ai-agent-tools-comparison.md): 3つの比較表の料金・モデル・上限を2026年12月時点の公式情報に更新し、ChatGPT Work/dots・Claude Duet(常時稼働型)の位置づけを反映
- [Anthropic API(Claude API)の基本](topics/part09-api-development/anthropic-api-basics.md): Claude Opus 5.6・Sonnet 5.6(12月21日公開)に合わせてモデル・料金・レート制限を最新化し、「5.5から5.6へ移行するときの確認点」を新設
- [Claude(Anthropic)の基本](topics/part03-ai-chat-tools/claude-basics.md): Claude Opus 5.6・Sonnet 5.6(12月21日公開)、Claude Duetの正式提供、Sheets・Whiteboards・Motionの正式提供を反映し、料金・モデル表とArtifactsのテンプレート別対応プランを最新化
- [デザイナー・クリエイティブ職における生成AI活用事例](topics/part15-job-role-cases/designer-creative-ai-use-cases.md): 導入事例カタログにDMM.com・MIXI デザイン本部・アイディの国内3件を追加し、「事例から見える傾向」を更新
- [経営コンサルティング業界における生成AI活用事例](topics/part14-industry-cases/management-consulting-industry-ai-use-cases.md): 導入事例カタログにTISI×アットストリームコンサルティング・BCG・PwC・KPMGの4件を追加し、「事例から見える傾向」を新設
- [医療・ヘルスケアにおける生成AI活用事例](topics/part14-industry-cases/healthcare-ai-use-cases.md): 導入事例カタログに竹田綜合病院・興生総合病院・三枚橋病院の3件を追加し、「事例から見える傾向」に電子カルテ連携の選び分けを追記
- [証券・資産運用業界における生成AI活用事例](topics/part14-industry-cases/asset-management-securities-industry-ai-use-cases.md): 導入事例カタログにニッセイアセットマネジメント・大和証券×大和総研・野村グループの3件を追加し、「事例から見える傾向」を新設

## 2026-12-21
- [AIエージェントの自律度レベルと権限設計の基本](topics/part11-ai-agents/ai-agent-autonomy-levels-and-permission-design.md): 主要エージェント製品(Claude Code・Codex・Antigravity・Cowork・ChatGPT Work/dots・Copilot cloud agent)の権限モード対応表を2026年12月時点に最新化し、AI審査付き自動実行(L2+)と「モード+ルール」の2層構造の節を新設
- [情報システム(IT)部門における生成AI活用事例](topics/part15-job-role-cases/information-systems-ai-use-cases.md): 導入事例カタログにMicrosoft(海外)・SBI生命保険・松尾研究所の3件を追加し、ServiceNowカードの数値(デフレクション14%・50 FTEは年換算の見込み)を公式表記に合わせて訂正
- [Claude Codeの基本](topics/part11-ai-agents/claude-code-basics.md): 2026年12月時点の公式情報で全面最新化(Free以外の全プラン・Team全席に含まれる料金表、既定モデルOpus 5.5とエイリアス・Fableのクレジット課金、Auto既定化と2027年2月16日のサーバー側安全チェック必須化、Claude Tag・クラウドセッション・音声/コンピュータ操作ベータ、設定ファイルの置き場所とコピペ用settings.json)
- [カスタマーサポート職における生成AI活用事例](topics/part15-job-role-cases/customer-support-ai-use-cases.md): 導入事例カタログにミサワホーム・品川区×SHIFT・港区×グラファー・豊中市の4件を追加し、かんぽ生命保険の事例を2026年の本番利用開始に合わせて最新化
- [ChatGPTの音声会話機能(ChatGPT Voice/GPT-Live)](topics/part03-ai-chat-tools/chatgpt-voice-mode-feature.md): GPT-Live-1.2公開(12/18、映像・画面共有対応)とAdvanced Voice退役(12/11)を反映し、プラン別提供状況・設定場所・データ扱いを全面改訂(タイトル変更)
- [Microsoft Copilotの基本](topics/part03-ai-chat-tools/microsoft-copilot-basics.md): 2026年12月の変更点(Frontierのプレビュー一本化とTargeted release廃止予定、Researcherの出力形式追加、CoworkのSales/Customer Serviceプラグイン、モバイルRecord)と料金・支出ポリシー設定を最新化
- [エネルギー・電力・インフラにおける生成AI活用事例](topics/part14-industry-cases/energy-infrastructure-ai-use-cases.md): 導入事例カタログに大阪ガス・中国電力・J-POWERの3件を追加し、「事例から見える傾向」を新設
- [ホームセンター(DIY小売)業界における生成AI活用事例](topics/part14-industry-cases/home-center-diy-retail-ai-use-cases.md): 導入事例カタログにコメリ・西村ジョイ・Kingfisher(海外)・Bunnings(海外)の4件を追加し「事例から見える傾向」を新設
- [エンジニア・開発職における生成AI活用事例](topics/part15-job-role-cases/engineer-development-ai-use-cases.md): 導入事例カタログにソニー銀行・富士通(勘定系開発へのClaude Code適用)、ちばぎんコンピューターサービス(Devin検証)、atama plus(AIコードレビュー)、Stripe(海外)の4件を追加

## 2026-12-20
- [理学療法士・作業療法士(リハビリ専門職)における生成AI活用事例](topics/part15-job-role-cases/pt-ot-rehabilitation-therapist-ai-use-cases.md): 導入事例カタログに3件追加(Healthia・KidsAbility・京都民医連あすかい病院)、「事例から見える傾向」を改訂
- [GenSparkの基本](topics/part08-specialized-ai-tools/genspark-basics.md): 2026年9月の料金体系改定(週ごとの無料利用枠・旧契約者の使い放題終了)、Team/Enterprise料金、Super Agent・Claw・Gen-1・Call for Me等の主要機能、日本法人・ソースネクスト円建て販売・個人プランのモデル改善利用初期オンを反映して最新化
- [ChatGPTのプラン比較](topics/part03-ai-chat-tools/chatgpt-plan-comparison.md): 2026年12月時点の公式料金・ヘルプに合わせて全面改訂(Free/GoのGPT-6 Luna、Pro 3段階とAPIクレジット、Business Standard/Premium席の利用枠・1〜200席・APIクレジット、Enterpriseのデータレジデンシー10地域、チャットとWorkの統合、GPTs退役)
- [主要AIチャットツールのプラン・料金・モデル横断比較(ChatGPT/Gemini/Claude/Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-plan-model-comparison.md): Gemini Helium・Gemのスキル移行、ChatGPTのチャット/Work統合・GPT-6.3 Astra・Business Premium席、Claude・Copilotの公式料金を反映して最新化
- [Google Gemini APIの基本](topics/part09-api-development/google-gemini-api-basics.md): Gemini Helium(2026年12月18日GA)の追加、Carbonの導入価格終了(入力$4/出力$20)、Gemini 4 Argonの廃止、thinking_level、キャッシュ課金変更(2027年1月12日)、レート制限ティア・請求上限を最新化
- [出版・印刷業における生成AI活用事例](topics/part14-industry-cases/publishing-printing-ai-use-cases.md): 導入事例カタログに3社(総合商研・ラクスル・VistaPrint)を追加し「事例から見える傾向」を新設
- [自動車ディーラー(新車販売・アフターサービス)業界における生成AI活用事例](topics/part14-industry-cases/car-dealership-industry-ai-use-cases.md): 導入事例カタログに4件を追加(ダイハツ工業の販売会社網・ウエインズトヨタ神奈川・Benzel-Busch Mercedes-Benz・The Niello Company)し、「事例から見える傾向」を新設
- [BPO・コールセンター運営業界における生成AI活用事例](topics/part14-industry-cases/bpo-call-center-industry-ai-use-cases.md): 導入事例カタログに日本生協連×トランスコスモス・東京電力エナジーパートナー・西濃運輸×アルティウスリンクの3件を追加し、「事例から見える傾向」を新設
- [大学教員・研究者における生成AI活用事例](topics/part15-job-role-cases/university-faculty-researcher-ai-use-cases.md): 導入事例カタログに3件追加(近畿大学・藤田医科大学のPaperpal導入、The University of SydneyのCognitiによる採点フィードバック支援)し、「事例から見える傾向」節を新設

## 2026-12-19
- [経理・財務職における生成AI活用事例](topics/part15-job-role-cases/finance-accounting-ai-use-cases.md): 導入事例カタログにMIXI(FP&A)・三菱商事(支払調書判定、実証)・キャスター(月次決算チェック)・Microsoft(海外、売掛金回収)の4件を追加し、「事例から見える傾向」を新設
- [Google Geminiの基本](topics/part03-ai-chat-tools/google-gemini-basics.md): Gemのスキル移行(個人は2026年12月17日削除予定)を反映して「無料でもGem作成可」等の記述を差し替え、Gemini Helium・Carbonの価格・Nano Banana 3・Gemini Notebook・Task無料提供・Workspace向けGemini for businessを2026年12月時点に最新化
- [カスタムAI機能の比較と使い分け(ChatGPT・Gemini・Microsoft 365 Copilot・Claude)](topics/part06-custom-ai/custom-ai-tools-comparison.md): GPTs退役(2026年12月11日)・Gemのスキル移行・Claudeの新しいプロジェクトを反映し、「会話の箱/呼び出す部品(スキル)/エージェント」の3分類で比較表と使い分けを全面改訂(旧題: GPTs・Gem・Copilot Agent・Claude Projectsの比較と使い分け)
- [Gem(Geminiのカスタムボット機能)の基本](topics/part06-custom-ai/gemini-gem-feature.md): Gemの終了と後継「スキル」への移行(個人: 2026年11月17日読み取り専用・12月17日削除予定、Workspace: 2027年3月以降)を公式情報で確定させ、スキルの作り方・移行後の点検手順・テンプレートを中心に全面改訂
- [Claude(Anthropic)の「プロジェクト」機能の基本](topics/part06-custom-ai/claude-projects-basics.md): 新しいプロジェクト(コーディネーター+並行スレッド、ベータ)とクラシックプロジェクトの区別、Team/Enterpriseでの有効化・共有権限・プロジェクトタグ・プラン表を2026年12月時点に全面改訂
- [人材紹介・人材サービス業における生成AI活用事例](topics/part14-industry-cases/staffing-recruiting-industry-ai-use-cases.md): 導入事例カタログにディップ・ウィルオブ・ワーク・オープンアップグループの3件を追加し、「事例から見える傾向」を新設
- [字幕翻訳・ローカライズ担当における生成AI活用事例](topics/part15-job-role-cases/subtitle-localization-specialist-ai-use-cases.md): 導入事例カタログに国内事例として関西テレビ放送・セガ・グリーの3件を追加し、「事例から見える傾向」を国内の動きを含めて書き直し
- [士業・専門サービスにおける生成AI活用事例](topics/part14-industry-cases/professional-services-ai-use-cases.md): 導入事例カタログに社会保険労務士法人プロセスコア・弁理士法人朝日特許事務所・Grant Thornton UK(海外)・BDO USA(海外)の4件を追加し、「事例から見える傾向」を新設
- [決済・フィンテック業界における生成AI活用事例](topics/part14-industry-cases/payment-fintech-industry-ai-use-cases.md): 導入事例カタログにクレディセゾン・JCB・PayPayカード・Nubank(海外)・Block(海外)の5件を追加し、「事例から見える傾向」を新設

## 2026-12-18
- [ブラウザ操作型AIエージェントの基本(Claude in Chrome・ChatGPT・Comet等)](topics/part11-ai-agents/browser-agent-basics.md): 主要製品の提供状況・日本での利用可否・設定場所・承認モード・安全対策を2026年12月時点に最新化(Atlas・Copilot Mode終了を反映、タイトル変更)
- [海外のAI推論・モデル運用基盤企業一覧](topics/part17-overseas-ai-companies/ai-inference-platform-companies-overseas.md): 新規執筆(Baseten・Together AI・Fireworks AI・Modal・Replicate・CoreWeave・Lambdaの7社と、推論基盤の選び方の比較表)
- [半導体・電機業界における生成AI活用事例](topics/part14-industry-cases/semiconductor-electronics-ai-use-cases.md): 導入事例カタログに太陽誘電・SK hynix・Samsung Electronics・Infineon Technologiesの4件を追加し、「事例から見える傾向」を新設
- [ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](topics/part07-data-analysis/chatgpt-advanced-data-analysis.md): アップロード上限・インタラクティブ表/グラフ・ライブラリ/Space・Google Drive/SharePoint連携・ファイル保持を2026年12月時点に最新化
- [自動車部品サプライヤー(ティア1・ティア2)業界における生成AI活用事例](topics/part14-industry-cases/auto-parts-supplier-industry-ai-use-cases.md): 導入事例カタログにデンソー(人事部門)・ジェイテクト・トヨタ紡織・Valeoの4件を追加し、「事例から見える傾向」を新設
- [ケアマネジャー(介護支援専門員)における生成AI活用事例](topics/part15-job-role-cases/care-manager-ai-use-cases.md): 導入事例カタログに青祥会(厚労省実証)・ツクイ・SOMPOケアの3件を追加し、「事例から見える傾向」を新設
- [薬剤師における生成AI活用事例](topics/part15-job-role-cases/pharmacist-ai-use-cases.md): 導入事例カタログにウエルシア薬局・フィオーレ(薬局あこーれ)・岡山旭東病院 薬剤部の3件を追加し、「事例から見える傾向」を新設
- [化学・素材業界における生成AI活用事例](topics/part14-industry-cases/chemical-materials-industry-ai-use-cases.md): 導入事例カタログにAGC(ChatAGC)・レゾナック(現場発AIエージェントの全社展開)・三菱ケミカル×日立(プラント設備故障診断AIエージェント)の3件を追加し、「事例から見える傾向」を新設

## 2026-12-17
- [Grok(xAI)の基本](topics/part03-ai-chat-tools/grok-basics.md): 新料金体系「The X Subscription」(2026年10月〜)・Grok 4.7・CursorのGrok Build改称・Grok Bot・学習オプトアウト設定を反映して最新化
- [Perplexityの基本](topics/part08-specialized-ai-tools/perplexity-basics.md): モデル一覧・料金/上限・Projects(旧Spaces)・ComputerのPro開放・Teammates・Focus廃止・データ学習方針・ソフトバンク特典を2026年12月時点に最新化
- [不動産管理(プロパティマネジメント)担当者における生成AI活用事例](topics/part15-job-role-cases/property-management-ai-use-cases.md): 導入事例カタログにLENZ DX(入居者アプリの生成AIチャット)・日本エイジェント(ChatGPT APIによるオーナー向け報告書作成)・ユーミーClass(オーナー提案資料作成の時短)の3件を追加し、「事例から見える傾向」を新設
- [生成AI導入による組織構造・マネジメントへの影響](topics/part13-ai-trends/generative-ai-organizational-impact.md): デロイト トーマツ2026年調査の配置転換データ(実施46.7%、増員はIT部門、減員は経理・財務/人事・総務)を追加
- [栄養士・調理師における生成AI活用事例](topics/part15-job-role-cases/dietitian-cook-ai-use-cases.md): 導入事例カタログに足立区立第九中学校(給食献立表の紹介文)・タウンドクター(栄養指導後レポート、見込み値)・神戸松蔭女子学院大学ほか(献立データRAGによる献立生成、研究段階)の3件を追加し、「事例から見える傾向」を更新
- [広告代理店業界における生成AI活用事例](topics/part14-industry-cases/advertising-agency-industry-ai-use-cases.md): 導入事例カタログにサイバーエージェント・博報堂DYグループ・オプト・WPP(海外)の4件を追加し、「事例から見える傾向」を新設
- [商社・卸売業における生成AI活用事例](topics/part14-industry-cases/trading-wholesale-ai-use-cases.md): 導入事例カタログに三井物産(貿易書類入力の自動化)・アルフレッサ(医薬品卸の社内問い合わせAI)・タキヒヨー(繊維専門商社のAmazon Bedrock活用)の3件を追加し、「事例から見える傾向」を新設
- [SIer業界における生成AI活用事例](topics/part14-industry-cases/system-integrator-industry-ai-use-cases.md): 導入事例カタログに富士通・大和総研・BIPROGY・Cognizant(海外)の4件を追加し、PoC・限定範囲の数値が中心であることなど「事例から見える傾向」を新設
- [生成AI導入の社内展開・浸透のすすめ方](topics/part12-business-practice/ai-adoption-rollout-basics.md): デロイト トーマツ2026年調査(全社導入62.1%・ほとんどの社員が利用33.8%)と、利用回数ノルマが数合わせを生むという研究(arXiv、2026年9月)を注意点に追加
- [主要AIチャットツールのエージェント機能・スケジュールタスク比較](topics/part03-ai-chat-tools/ai-chat-tools-agent-tasks-comparison.md): 法人向け「Gemini agent」の段階展開(2026年12月9日〜)とminis・管理コンソールを反映
- [ファッション・アパレルAI企業一覧(需要予測・バーチャル試着)](topics/part16-japan-ai-companies/fashion-apparel-ai-companies-japan.md): データグリッド「kitemiru」の導入先ONWARD CROSSETの運営会社の誤記(ワールド→オンワードグループ/オンワードデジタルラボ)を訂正

## 2026-12-16
- [鉄道業界における生成AI活用事例](topics/part14-industry-cases/railway-industry-ai-use-cases.md): 導入事例カタログにJR九州・阪神電気鉄道・神戸電鉄・相模鉄道・Deutsche Bahn(海外)の5件を追加し、「事例から見える傾向」を新設
- [アパレル・ファッション業界における生成AI活用事例](topics/part14-industry-cases/apparel-fashion-ai-use-cases.md): 導入事例カタログにアダストリア・オンワードデジタルラボ・TSIの3件を追加し、「事例から見える傾向」を新設
- [SRE・インフラエンジニアにおける生成AI活用事例](topics/part15-job-role-cases/sre-infrastructure-engineer-ai-use-cases.md): 導入事例カタログにKDDI・弁護士ドットコム・クラスメソッドオペレーションズ・Google(海外)の4件を追加し、カタログ冒頭の傾向整理を8件ベースに更新
- [百貨店業界における生成AI活用事例](topics/part14-industry-cases/department-store-industry-ai-use-cases.md): 導入事例カタログに三越伊勢丹ホールディングス・ロッテ百貨店(海外)・現代百貨店(海外)・Nordstrom(海外)の4件を追加し、「事例から見える傾向」を新設
- [生成AIと個人情報保護法の実務 ― 顧客情報を入力してよいか、匿名加工・仮名加工の考え方](topics/part04-risk-security/personal-data-protection-risks-in-generative-ai.md): 令和8年改正法の施行時期(主要部分は2028年7月16日までの政令で定める日、罰則関係は2027年1月17日)・PPCの政令規則案(統計作成等・委託契約の記載事項)・16歳未満の規律を最新化
- [主要AIチャットツールの音声対話機能比較(ChatGPT Voice・Gemini Live等)](topics/part03-ai-chat-tools/ai-chat-tools-voice-comparison.md): ChatGPT VoiceのGPT-Live一本化・Gemini 4 Live・Claude/Copilotの音声データ保存とVision・Record機能を2026年12月時点に最新化

## 2026-12-15
- [農業における生成AI活用事例](topics/part14-industry-cases/agriculture-ai-use-cases.md): 導入事例カタログにJA全農ひろしま・JA共済連・JA鹿児島県中央会・九州農政局 土地改良技術事務所・ITC(海外)の5件を追加し、「事例から見える傾向」を新設
- [塾講師・家庭教師における生成AI活用事例](topics/part15-job-role-cases/tutor-cram-school-instructor-ai-use-cases.md): 導入事例カタログにナガセ・サクシード×みんがく・河合塾・FEV Tutor×スタンフォード大学(海外)の4件を追加し、「事例から見える傾向」を追記
- [生産技術者(プロセス・設備エンジニア)における生成AI活用事例](topics/part15-job-role-cases/production-engineer-process-technology-ai-use-cases.md): 導入事例カタログに日立パワーソリューションズ・旭化成・Schaeffler(海外)・Georgia-Pacific(海外)の4件を追加し、「事例から見える傾向」を追記
- [食品製造業における生成AI活用事例](topics/part14-industry-cases/food-manufacturing-ai-use-cases.md): 導入事例カタログにキリンホールディングス・カルビー・サントリーホールディングス・伊藤園の4件を追加し、「事例から見える傾向」を新設
- [地方銀行・信用金庫業界における生成AI活用事例](topics/part14-industry-cases/regional-bank-credit-union-ai-use-cases.md): 導入事例カタログに北洋銀行・碧海信用金庫・静岡銀行・横浜銀行の4件を追加し、「事例から見える傾向」を新設
- [Claudeの基本](topics/part03-ai-chat-tools/claude-basics.md): Artifactsの有効化手順を現行の「コード実行とファイル作成」に訂正し、ビジュアル(設定不要)・Artifactsタブ・Claude Designのチャット統合(独立版は2026年12月14日終了)を比較表で整理
- [主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-memory-and-context-comparison.md): Geminiの一時チャット保持期間(約2か月)と「Geminiの履歴」への名称変更を反映して訂正

## 2026-12-14
- [Gemini・Claude・Copilotの初期設定とデータ利用オプトアウト比較](topics/part03-ai-chat-tools/ai-chat-tools-privacy-and-setup-comparison.md): 2026年12月時点の公式ヘルプで最新化(Geminiの履歴と学習設定の分離・保持約2か月、ClaudeのYour Claude/シークレットチャット/安全レビュー例外、Copilot新アプリの学習非利用)
- [主要AIチャットツールの画像生成機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-image-generation-comparison.md): ChatGPT Images 2.6・Gemini Nano Banana 3・Copilot MAI-Image-2・Claude Designのチャット統合を反映し、画面の場所・プラン別の枚数/解像度・透かし(SynthID/C2PA)・補償の比較表を最新化
- [宿泊・観光業における生成AI活用事例](topics/part14-industry-cases/hospitality-tourism-ai-use-cases.md): 導入事例カタログに実名事例5件(城崎温泉 但馬屋・ホテルフォーシーズン徳島・魚と貝のうまい宿 玉川・安中市観光機構・海外Airbnb)を追加し、傾向を更新
- [市場調査アナリスト(マーケットリサーチャー)における生成AI活用事例](topics/part15-job-role-cases/market-research-analyst-ai-use-cases.md): 導入事例カタログに日本ハム・電通・Ipsosの3件を追加し、インテージの提供状況を訂正、「事例から見える傾向」を改訂
- [大学・高等教育機関における生成AI活用事例](topics/part14-industry-cases/higher-education-industry-ai-use-cases.md): 導入事例カタログに日本大学・近畿大学・カリフォルニア州立大学システム(海外)の3件を追加し、「事例から見える傾向」節を新設
- [Anthropic API(Claude API)の基本](topics/part09-api-development/anthropic-api-basics.md): モデル(Fable 5.2/Opus 5.5/Sonnet 5.5/Haiku 5.5)・料金・レート制限を2026年12月時点に最新化し、async tools・サブスク付属APIクレジット・APIバージョン2026-10-21を追加
- [ゲーム業界における生成AI活用事例](topics/part14-industry-cases/game-industry-ai-use-cases.md): 導入事例カタログにCygames・カプコン・コロプラ・レベルファイブの4件を追加し、「事例から見える傾向」節を新設
- [データエンジニアにおける生成AI活用事例](topics/part15-job-role-cases/data-engineer-ai-use-cases.md): 導入事例カタログにUbie・Vodafone Czech Republic・Grabの3事例を追加し、傾向・ツール横断表・注意点を更新

## 2026-12-13
- [通関士・貿易事務担当者における生成AI活用事例](topics/part15-job-role-cases/customs-broker-trade-operations-ai-use-cases.md): 導入事例カタログにFedEx・Flexport(いずれも海外)・日新の3件を追加し、「事例から見える傾向」を追記
- [ITプロジェクトマネージャー(システム開発PM)における生成AI活用事例](topics/part15-job-role-cases/it-project-manager-ai-use-cases.md): 導入事例カタログに東京ガスiネット・西日本新聞社・Presidio(海外)の3件を追加し、「事例から見える傾向」を追記
- [GitHub Copilotの基本](topics/part08-specialized-ai-tools/github-copilot-basics.md): 料金表(AI Creditsのベース+フレックス構成・Maxプラン・Business/Enterpriseのクレジット数)、Copilot Fusion、cloud agentへの改称とクラウド体験の一本化、モデル一覧・学習利用設定を2026年12月時点に最新化
- [法律事務所・弁護士法人における生成AI活用事例](topics/part14-industry-cases/law-firm-legal-services-ai-use-cases.md): 導入事例カタログに長島・大野・常松・渥美坂井・大江橋・A&O Shearman(海外)・Linklaters(海外)の5件を追加し、「事例から見える傾向」を新設
- [航空業界における生成AI活用事例](topics/part14-industry-cases/airline-industry-ai-use-cases.md): 導入事例カタログにシンガポール航空・ユナイテッド航空・エミレーツ・ニュージーランド航空(いずれも海外)・JAL(FALCON)の5件を追加し、「事例から見える傾向」を新設
- [海外の主要基盤モデル企業一覧(フロンティアAI企業)](topics/part17-overseas-ai-companies/foundation-model-companies-overseas.md): AnthropicのNasdaq上場完了(公開価格83ドル・約810億ドル調達)と、アモデイCEOによる次期モデル事前学習の延期・一般公開の一時停止の表明を反映して最新化

## 2026-12-12
- [ChatGPTのモデル一覧と使い分け](topics/part03-ai-chat-tools/chatgpt-model-lineup.md): チャットへのGPT-6.2提供、Free/GoのGPT-6 Luna化、Work・CodexのGPT-6.3 Astra、GPT-5.6 Sol・Terraの12月23日終了予定を反映して最新化
- [生成AI業界の主要プレイヤーと動向(資金調達・提携・戦略)](topics/part13-ai-trends/ai-industry-major-players-trends.md): AnthropicのNasdaq上場完了、Anthropic・OpenAIによる開発ペースの自主的な減速表明、Menlo Venturesの企業API支出シェア調査を反映して最新化
- [バックオフィス職における生成AI活用](topics/part15-job-role-cases/backoffice-ai-use-cases.md): 導入事例カタログにPSソリューションズ・カコムス・KDDIアイレットの3件(部門横断の試験導入・社内問い合わせ窓口のRAG統合)を追加し、「事例から見える傾向」を追記
- [eスポーツ業界における生成AI活用事例](topics/part14-industry-cases/esports-industry-ai-use-cases.md): 導入事例カタログを新設し、Team Liquid・FlyQuest・LaLiga×HUDstats(いずれも海外)・広島 TEAM iXAの4件を追加し、「事例から見える傾向」を新設
- [測量・ドローン点検業界における生成AI活用事例](topics/part14-industry-cases/surveying-drone-inspection-industry-ai-use-cases.md): 導入事例カタログを新設し、アジア航測・溝田設計事務所×NTTドコモ(橋梁アセスタ)・八千代エンジニヤリングの3件を追加し、「事例から見える傾向」を新設
- [製薬MR(医薬情報担当者)における生成AI活用事例](topics/part15-job-role-cases/pharma-mr-ai-use-cases.md): 導入事例カタログに参天製薬・エーザイ・旭化成セラピューティクスの3件(生成AIの医師役ロールプレイ)を追加し、既存カード(武田の38%の対象、中外製薬の業務報告アプリの提供元)を訂正
- [海外のコーディング支援AI企業一覧](topics/part17-overseas-ai-companies/coding-assistant-ai-companies-overseas.md): Cognition(評価額780億ドル・ARR14億ドル超)・Cursor(Grok Buildへ改称)・Replit(Chroma合流)の動向を最新化

## 2026-12-11
- [推論モデル(Reasoning Model)とは何か](topics/part02-llm-basics/reasoning-model-basics.md): 「推論モデルを選ぶ」から「思考レベル(effort)を選ぶ」への移行に合わせて全面更新し、2026年12月時点のモデル世代・各ツールの設定場所・プラン別の選択可否・思考トークンの課金と単価を反映
- [中間管理職(マネージャー)における生成AI活用事例](topics/part15-job-role-cases/middle-manager-ai-use-cases.md): 導入事例カタログに竹中工務店・日本ピザハット・Waterford.org(海外)・Delta Air Lines(海外)の4件を追加し、「事例から見える傾向」を追記
- [IT・情報通信における生成AI活用事例](topics/part14-industry-cases/it-telecom-ai-use-cases.md): 導入事例カタログにソフトバンク・SCSK・Telstra(海外)・Orange(海外)の4件を追加し、「事例から見える傾向」を新設
- [人事(HR)職における生成AI活用事例](topics/part15-job-role-cases/hr-ai-use-cases.md): 導入事例カタログにコスモ石油販売・日立製作所(米州)・東京電力エナジーパートナー・エクサウィザーズの4件を追加し、「事例から見える傾向」を追記
- [法務職における生成AI活用事例](topics/part15-job-role-cases/legal-ai-use-cases.md): 導入事例カタログに大創産業・竹中工務店・YKK AP・Repsol(海外)・The Adecco Group(海外)の5件を追加し、「事例から見える傾向」を更新
- [建設・不動産における生成AI活用事例](topics/part14-industry-cases/construction-realestate-ai-use-cases.md): 導入事例カタログに大豊建設・鉄建建設・シノケングループ・JLLの4件を追加し、「事例から見える傾向」を新設

## 2026-12-10
- [トークンとは何か](topics/part02-llm-basics/what-are-tokens.md): 主要モデルの料金表を2026年12月時点(Claude 5.5世代・GPT-6.2・Gemini 4)に最新化し、長文コンテキスト料金の切り替わりラインとキャッシュ割引率の違いを補足
- [製造・建設現場の作業員・現場監督における生成AI活用事例](topics/part15-job-role-cases/frontline-worker-supervisor-ai-use-cases.md): 導入事例カタログに朝日工業社・石川樹脂工業・旭鉄工の3件を追加し、「事例から見える傾向」を新設
- [金融アドバイザー・FP(ファイナンシャルプランナー)における生成AI活用事例](topics/part15-job-role-cases/financial-advisor-ai-use-cases.md): 導入事例カタログにGAIA(面談のコンプライアンス審査)・UBS・JPMorgan Chase・Raymond James(いずれも海外)の4件を追加し、「事例から見える傾向」を新設
- [小売・流通・ECにおける生成AI活用事例](topics/part14-industry-cases/retail-ai-use-cases.md): 導入事例カタログにMonotaRO・オイシックス・ラ・大地・ベルーナ・良品計画の4件を追加し、「事例から見える傾向」を新設
- [メディア・広告・エンタメにおける生成AI活用事例](topics/part14-industry-cases/media-entertainment-ai-use-cases.md): 導入事例カタログにフジテレビ・関西テレビ・日本経済新聞社・新潟日報社・山形新聞社の5件を追加し、「事例から見える傾向」を新設
- [公共・自治体における生成AI活用事例](topics/part14-industry-cases/public-sector-ai-use-cases.md): 導入事例カタログに千代田区・鹿嶋市・奈良市・尼崎市・直方市・埼玉県と県内15市町の6件を追加し、「事例から見える傾向」を新設
- [主要AIチャットツールのデータ分析機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-data-analysis-comparison.md): 2026年12月時点に最新化(Claudeの分析ツールのPython実行への置き換えと全プラン対応、ChatGPTの上限値・インタラクティブグラフ、Copilot in ExcelのAgent Mode一般提供・個人向けプラン対応・モデル切り替え)し、設定場所のツール横断表を新設

## 2026-12-09
- [主要AIエージェントの比較と選び方](topics/part11-ai-agents/ai-agent-tools-comparison.md): Google Julesの提供終了(2026年12月31日)を反映し、非同期委任型の比較表・判断フローからJulesを外して終了の注記を追加
- [消防・防災機関における生成AI活用事例](topics/part14-industry-cases/fire-disaster-prevention-agency-ai-use-cases.md): 導入事例カタログを新設し、横須賀市×NTT東日本(机上演習)・東京消防庁×東洋大学(研究段階)・デジタル庁(ガバメントAI 源内の被災自治体への緊急提供)の3件を追加し、「事例から見える傾向」を新設
- [動物園・水族館業界における生成AI活用事例](topics/part14-industry-cases/zoo-aquarium-industry-ai-use-cases.md): 導入事例カタログを新設し、仙台うみの杜水族館・マドリード動物園水族館(海外)・Mandai Wildlife Group(海外)の3件を追加し、「事例から見える傾向」を新設
- [コンサルタント・リサーチャー職における生成AI活用事例](topics/part15-job-role-cases/consultant-researcher-ai-use-cases.md): 導入事例カタログにBain(海外)・Deloitte(海外)・野村総合研究所・インテージの4件を追加し、「事例から見える傾向」を更新
- [不動産営業(仲介・売買)における生成AI活用事例](topics/part15-job-role-cases/real-estate-agent-ai-use-cases.md): 導入事例カタログに野村不動産ソリューションズ・GA technologies・Keller Williams(海外)・Coldwell Banker(海外)の4件を追加し、「事例から見える傾向」を更新
- [測量・地図(地理空間情報)業界における生成AI活用事例](topics/part14-industry-cases/geospatial-mapping-industry-ai-use-cases.md): 導入事例カタログを新設し、アジア航測・ゼンリン・インフォマティクス・Esri(海外)の4件を追加し、「事例から見える傾向」を新設
- [Manusの基本(汎用自律型業務エージェント)](topics/part11-ai-agents/manus-basics.md): 企業状況・機能・料金の節を2026年12月時点に最新化(Meta買収解消後の独立運営再開、5億ドル超の資金調達、Manus 2.0・Manus Flex、公式ヘルプ準拠の料金表)
- [Google Julesの基本(非同期コーディングエージェント)](topics/part11-ai-agents/google-jules-basics.md): 2026年12月31日の提供終了(10月29日告知・11月11日以降は読み取り専用)を反映し、エクスポート手順と移行先の選び方を中心とする移行ガイドとして2026年12月時点に全面改訂
- [GPTsのナレッジファイルとアクション連携](topics/part06-custom-ai/gpts-knowledge-and-actions.md): GPTs退役(2026年12月11日、全プラン対象)の公式日程に訂正し、Pluginsへの移行時にナレッジファイル・指示文・Apps・Actionsがどう扱われるかの表を新設
- [GPTsの作り方と公開設定](topics/part06-custom-ai/gpts-creation-basics.md): 退役日(2026年12月11日、全プラン対象)直前の公式FAQに合わせて日程を訂正し、「プラグインへ移行」の手順と引き継がれる/引き継がれない要素の表を新設

## 2026-12-08
- [主要AIチャットツールのCanvas/Artifacts機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-canvas-artifacts-comparison.md): 2026年12月時点に最新化(ChatGPTライティング/コードブロックの現行操作とo3廃止、Claude CodeからのArtifact公開、Copilot PagesのWork IQビジュアル生成とNotebooksからのチャット編集)
- [情報セキュリティ担当者(SOC/CISO)における生成AI活用事例](topics/part15-job-role-cases/information-security-ai-use-cases.md): 導入事例カタログにSCSKセキュリティ(自社SOCでの検証値)・Elastic(自社公表)・ASM Front-End Manufacturing・Toyota Leasing Thailand(いずれもベンダー公表)の4件を追加し、「事例から見える傾向」を新設
- [特許事務所・弁理士事務所における生成AI活用事例](topics/part14-industry-cases/patent-attorney-firm-ai-use-cases.md): 導入事例カタログを新設し、IPTech弁理士法人・弁理士法人朝日特許事務所・Sughrue Mion(海外)・Page White Farrer(海外)の4件を追加し、「事例から見える傾向」を新設。本文の朝日特許事務所の所要日数の記述を訂正
- [税務署・国税庁など税務行政における生成AI活用事例](topics/part14-industry-cases/tax-administration-agency-ai-use-cases.md): 導入事例カタログを新設し、国税庁(判例検索・業界情報収集)・神戸市税務部(生成AIボイスエージェント、試験導入値・ベンダー公表)・HMRC・CRA・韓国国税庁(いずれも海外)の5件を追加し、「事例から見える傾向」を新設
- [プロダクトマネージャー(PdM)職における生成AI活用事例](topics/part15-job-role-cases/product-manager-ai-use-cases.md): 導入事例カタログにUber(AIプロトタイピング、海外)・Anthropic(プロトタイプでの仕様検証と分析エージェント、海外・数値公表なし)・Exa Enterprise AI(Claude Codeで日報・チケット起票、数値公表なし)の3件を追加

## 2026-12-07
- [Claude(Anthropic)の基本](topics/part03-ai-chat-tools/claude-basics.md): Memory機能の節を現行仕様(エントリー方式・チャット/Cowork間の共有・設定→Your Claude・プロジェクトメモリ・法人プランの既定値)に書き換え、常時稼働型エージェント「Claude Duet」(2026年10月リサーチプレビュー)の節を新設
- [主要AIチャットツールのエージェント機能・スケジュールタスク比較](topics/part03-ai-chat-tools/ai-chat-tools-agent-tasks-comparison.md): 常時稼働型エージェントの節と対応表にClaude Duet(2026年10月リサーチプレビュー)を追加し、dotsのChatGPT Plus開放(2026年12月2日)を反映
- [医師における生成AI活用事例](topics/part15-job-role-cases/physician-ai-use-cases.md): 導入事例カタログに国立病院機構 名古屋医療センター(退院サマリ、試験導入値・ベンダー公表)・慶應義塾大学病院(診療科別プロンプト、数値公表なし)・東北大学病院(NECのLLMで経過要約、PoC)・Stanford Health Care(ChatEHR、海外・査読前論文)の4件を追加し、「事例から見える傾向」を新設
- [社会保険労務士(社労士)における生成AI活用事例](topics/part15-job-role-cases/labor-social-security-consultant-ai-use-cases.md): 導入事例カタログに社会保険労務士法人Next Partners・社労士事務所altruloop・主治医のような社会保険労務士法人(いずれも第三者取材)の3件を追加し、「事例から見える傾向」を改訂
- [ChatGPTのエージェント機能(ChatGPT Work・dots)とスケジュールタスク](topics/part03-ai-chat-tools/chatgpt-agent-mode-feature.md): dotsのPlus提供開始・EEA/英国/スイス対応・Activity view(2026年12月2日)を反映し、対象プランの説明を最新化
- [宇宙・衛星産業における生成AIの活用事例](topics/part14-industry-cases/satellite-space-industry-ai-use-cases.md): 導入事例カタログを新設し、JAXA(PoC)・スペースシフト(PoC)・デジオン(実証値・ベンダー公表)・Planet Labs(海外)・NASA(海外、PoC)・ESA(海外)の6件を追加し、「事例から見える傾向」を新設。本文のJAXA Earth APIの公開時期・MCP対応の記述とGoogle Earth AIの出典を訂正
- [障害福祉サービス事業者における生成AI活用事例](topics/part14-industry-cases/disability-welfare-services-ai-use-cases.md): 導入事例カタログを新設し、C.A.R.E.(ベンダー公表)・パパゲーノ Work & Recovery(自社試算)・デコボコベース ハッピーテラスキッズ中野ルーム(厚労省事業の試行)・LITALICO(自社公表)・Scope(海外)の5件を追加し、「事例から見える傾向」を新設。本文のAura AI 2.0の未確認数値を削除
- [リフォーム・リノベーション業界における生成AI活用事例](topics/part14-industry-cases/home-renovation-remodeling-ai-use-cases.md): 導入事例カタログを新設し、ミサワホーム・アイニコグループ・グッドハウス・Lowe's(海外)・The Home Depot(海外)の5件を追加し、「事例から見える傾向」を新設。代表事例のSBホーム・ObotAI・ANDPAD・ダンドリワーク・LegalOnの記述を出典に合わせて訂正

## 2026-12-06
- [ドライバー・配送スタッフにおける生成AI活用事例](topics/part15-job-role-cases/driver-delivery-staff-ai-use-cases.md): 導入事例カタログにDoorDash・Grab・Evri・Deliveroo(いずれも海外)の4件を追加し、Part 14にカードがある事例への参照と「事例から見える傾向」を新設
- [林業・水産業における生成AI活用事例](topics/part14-industry-cases/forestry-fisheries-ai-use-cases.md): 導入事例カタログを新設し、日本森林技術協会・福一漁業・マルカ高橋水産・ハチヨウ・布施商店・Korea Fisheries Infrastructure Public Agency(海外)の6件を追加し、「事例から見える傾向」を新設。本文の水産加工会社名・事業名を出典に合わせて訂正し、リンク切れの記述を削除
- [労務・給与担当者における生成AI活用事例](topics/part15-job-role-cases/payroll-labor-administration-staff-ai-use-cases.md): 導入事例カタログにデンソー(問い合わせ履歴からFAQ作成)・コスモ石油販売・俺の株式会社(SmartHR AIアシスタント)・Osaka Metro(PKSHA AIヘルプデスクの人事部展開)の4件を追加し、「事例から見える傾向」を新設
- [主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-memory-and-context-comparison.md): 主要ツールのメモリ・プロジェクト機能の節を2026年12月時点に最新化(GeminiのMemory summary・他社AIからの記憶インポート、Claudeのチャット/Cowork間メモリ共有と設定パス「Your Claude」、CopilotのメモリGA再延期とNotebooks→Workspaces/Projects改称を反映)
- [美容業界(理美容・エステ・ネイル)における生成AI活用事例](topics/part14-industry-cases/beauty-industry-ai-use-cases.md): 導入事例カタログを新設し、資生堂ジャパン・ミルボン(研究開発段階)・ロレアル パリ(海外)・Ulta Beauty(海外)・The Estée Lauder Companies(海外)の5件を追加し、「事例から見える傾向」を新設。本文のSTOREPAD事例を一次情報に合わせて訂正
- [生産管理・SCM(サプライチェーンマネジメント)担当における生成AI活用事例](topics/part15-job-role-cases/production-management-scm-ai-use-cases.md): 導入事例カタログにサンフーズジャパン(生成AIで賞味期限ラベルを読み取る原材料管理)・中村海産(生産計画AIエージェントの実証、PoC)・レノボ(iChainの受注対応エージェント、海外)の3件を追加し、「事例から見える傾向」を新設

## 2026-12-05
- [介護職員における生成AI活用事例](topics/part15-job-role-cases/caregiver-eldercare-worker-ai-use-cases.md): 導入事例カタログに社会福祉法人隼人会(ChatGPTで研修資料を多言語化)・上越5e協議会×丸互×NTT東日本(tsuzumiによる介護記録、PoC)・Bluebird Care(海外)・Bupa(海外、数値公表なし)の4件を追加し、「事例から見える傾向」を新設
- [生成AI利用における情報漏洩対策](topics/part04-risk-security/information-leakage-prevention.md): 主要ツールの学習・保持設定を2026年12月時点に最新化(Geminiの履歴/学習設定の分離、Claude個人向けの学習選択制と保持期間、Claude法人向け保持期間の訂正、Copilot DLPの提供状況など)し、パナソニック・RIZAPの外部生成AIへの個人情報アップロード事案とIPA・デジタル庁の資料を追記
- [リユース・二次流通業界における生成AI活用事例](topics/part14-industry-cases/secondhand-resale-industry-ai-use-cases.md): 導入事例カタログを新設し、メルカリ(AI出品サポート、ベンダー公表)・大黒屋(AI査定アバター、PoC)・アワバリュー(RAGによる高級時計の即時査定)・ストックラボ(Claudeでの出品文作成、PoC)・ThredUp(海外)の5件を追加し、「事例から見える傾向」を新設。本文の公表主体・運営会社名を発表資料に合わせて訂正
- [自動車整備・鈑金業界における生成AI活用事例](topics/part14-industry-cases/auto-repair-bodyshop-industry-ai-use-cases.md): 導入事例カタログを新設し、オートバックスセブン(Geminiで本部の資料作成・ナレッジ共有、ベンダー公表)・ATC Auto Center・Carfix・Pronto Body Shop・LBM Automotive(いずれも海外、数値公表なし)の5件を追加し、「事例から見える傾向」を新設

## 2026-12-04
- [倉庫管理・在庫管理担当者における生成AI活用事例](topics/part15-job-role-cases/warehouse-inventory-manager-ai-use-cases.md): 導入事例カタログにAmazon・GXO Logistics・DHL Supply Chain(いずれも海外、効果の数値公表なし)の3件を追加し、「事例から見える傾向」を新設
- [生成AIは人間をどこまで超えたか:主要ベンチマークで見る到達点と限界(2026年時点)](topics/part13-ai-trends/ai-benchmark-performance-research.md): 主要ベンチマークのスコアを2026年12月時点に最新化(FrontierMath Tier 4の飽和、ARC-AGI-3のハーネス別スコア、METR TH2、SWE-bench Proの「Flawed」評価など)
- [医療事務・クリニック受付職における生成AI活用事例](topics/part15-job-role-cases/medical-office-clerk-ai-use-cases.md): 導入事例カタログに前橋赤十字病院・新古賀病院・札幌東徳洲会病院・恵寿総合病院・NHS England(海外)の5件を追加し、「事例から見える傾向」を新設
- [婚活・マッチングサービス業界における生成AI活用事例](topics/part14-industry-cases/matchmaking-dating-industry-ai-use-cases.md): 導入事例カタログを新設し、タップル・IBJ・オーネット・Hinge(海外)・Grindr(海外)の5件を追加し、「事例から見える傾向」を新設。本文のタップル・IBJの提供開始日を公式発表に合わせて訂正
- [暗号資産・仮想通貨取引所業界における生成AI活用事例](topics/part14-industry-cases/crypto-exchange-industry-ai-use-cases.md): 導入事例カタログを新設し、コインチェック(MCPによる全社AI活用基盤)・ビットバンク(AIエージェント向けMCPサーバーの実証)・Coinbase2件(Claudeによるサポート自動化/サポートAIの自動検証、海外)・Binance(生成AI KYC、海外)の5件を追加し、「事例から見える傾向」を新設
- [フリーランス・ギグワーカープラットフォーム業界における生成AI活用事例](topics/part14-industry-cases/gig-economy-platform-industry-ai-use-cases.md): 導入事例カタログを新設し、タイミー2件(AIかんたん入力・KARAKURI chatbot)・ランサーズ(生成AI使用許可・制限機能)・クラウドワークス(PKSHAとのLLMマッチング、PoC)・ココナラ(発注AIアシスタント、テスト提供)・Upwork(海外)・Fiverr(海外)の7件を追加し、「事例から見える傾向」を新設。本文のタイミー×カラクリの日付訂正と、一次情報で確認できない記述を削除

## 2026-12-03
- [プロンプトインジェクションとは何か(仕組みと対策)](topics/part04-risk-security/prompt-injection-basics.md): 仕組み・背景/実務での使い方/注意点の節を最新化(OWASP LLM Top 10 2026・Agentic Top 10、総務省ガイドライン・AISI評価観点ガイド第1.20版・IPA AIセキュリティ短信、2026年10月のAGENTS.md仕込み/EMBRACE/Copilot CLI攻撃、Claude in Chrome・OpenAI・Chromeの最新防御、コーディングエージェント利用ルール例)
- [コンテキストウィンドウの基本(なぜ大切か・モデル別の違い)](topics/part02-llm-basics/context-window-basics.md): 主要モデル比較・プラン別上限の節を最新化(GPT-6.2/Claude 5.5世代/Gemini 4への更新、長文料金の節を新設)
- [イベント・展示会業界における生成AI活用事例](topics/part14-industry-cases/event-exhibition-industry-ai-use-cases.md): 導入事例カタログを新設し、CEATEC 2024(SELFBOT)・アドコム・メディア(画像センシング展/HelpNAVi)・アイスマイリー(AI博覧会/PRizmo)・Eventbrite(海外)の4件を追加し、「事例から見える傾向」を新設
- [鉱業・資源開発における生成AI活用事例](topics/part14-industry-cases/mining-resource-industry-ai-use-cases.md): 導入事例カタログを新設し、Codelco・Ma'aden・Roy Hill・INPEX・Rio Tintoの5件を追加し、「事例から見える傾向」を新設
- [語学学校業界における生成AI活用事例](topics/part14-industry-cases/language-school-industry-ai-use-cases.md): 導入事例カタログを新設し、イーオン・リクルート「スタディサプリENGLISH」・Duolingo(海外)・Preply(海外)の4件を追加し、「事例から見える傾向」を新設
- [獣医師における生成AI活用事例](topics/part15-job-role-cases/veterinarian-ai-use-cases.md): 導入事例カタログにModern Animal・Bond Vet・フロリダ大学獣医学部・CVS Group(いずれも海外)の4件を追加し、「事例から見える傾向」を更新

## 2026-12-02
- [知財・特許担当者における生成AI活用事例](topics/part15-job-role-cases/ip-patent-ai-use-cases.md): 導入事例カタログにコニカミノルタ(Azure OpenAIで内製した先行例調査アプリを全社展開、月間約500回実行)・Google(社内ドラフティングツールを外部代理人に配布し初期測定で効率20%向上、海外・講演発言)・日本工作機械工業会(Copilotで日米特許リストを分析する試行、PoC・数値公表なし)の3件を追加し、「事例から見える傾向」を新設
- [冠婚葬祭業(結婚式・葬儀)における生成AI活用事例](topics/part14-industry-cases/wedding-funeral-industry-ai-use-cases.md): 導入事例カタログを新設し、ウエディングパーク(生成AI推進室)・itowa(いとわAI)・The Knot Worldwide(ChatGPT内アプリ、海外)・Zola(海外)・Tribute Technology(訃報文作成AI、海外)の5件を追加し、「事例から見える傾向」を新設(5件とも生成AI機能の効果の数値は公表なし)。本文のitowaの記述を発表資料に合わせて修正
- [テーマパーク・レジャー施設業界における生成AI活用事例](topics/part14-industry-cases/theme-park-leisure-facility-ai-use-cases.md): 導入事例カタログを新設し、東京ドーム(生成AIチャットボット「SELFBOT」、数値公表なし)・東京ドーム×Hakuhodo DY ONE(「AI東京ドームシティ新聞」、期間限定施策)・Vail Resorts(Gemini搭載アプリ内アシスタント、海外・ベンダー公表)・Six Flags(Google Cloud生成AIのゲストサービス対応、海外・ベンダー公表)の4件を追加し、「事例から見える傾向」を新設
- [フードデリバリー・宅配代行業界における生成AI活用事例](topics/part14-industry-cases/food-delivery-industry-ai-use-cases.md): 導入事例カタログを新設し、出前館(生成AIの部門展開とライセンス利用率95%以上の運用)・DoorDash(Claude 3 Haikuによる配達員向け音声サポート、海外・ベンダー公表)・Swiggy(Databricks上のサポートAIエージェント、海外・対象範囲不明)・Delivery Hero(自律型コーディングエージェントHerogen、海外・ベンダー公表)の4件を追加し、「事例から見える傾向」を新設
- [日本における生成AI動向(採用状況・主要プレイヤー・政策)](topics/part13-ai-trends/japan-generative-ai-landscape.md): 政策動向の節を最新化(源内の国産基盤モデルを2027年度に有償調達する公募の予告と応募条件、AISIビジョンペーパー第2.0版、AI事業者ガイドライン次版の検討開始)
- [生成AIの規制・ガバナンス動向(企業が押さえるべきポイント)](topics/part04-risk-security/ai-regulation-and-governance-trends.md): 日本の節を最新化(AI事業者ガイドライン第1.2版が12月時点でも最新であることを確認し、10月30日のAIガバナンス検討会で示された次版の論点と、デジタル庁「源内基準」を追記)

## 2026-12-01
- [品質管理・QA職における生成AI活用事例](topics/part15-job-role-cases/quality-assurance-ai-use-cases.md): 導入事例カタログに日立ハイテク(設計製造ナレッジプラットフォームの実証、効果は実証値)・トヨタ自動車(品質管理AI「Qubee」、トライアル段階・数値公表なし)・MSD(逸脱調査のRAG、海外・検討段階・数値公表なし)・GE Aerospace(不適合品の処置判定支援、海外・定性的効果のみ)の4件を追加し、「事例から見える傾向」を新設
- [ペット関連産業(ペットケア・動物病院)における生成AI活用事例](topics/part14-industry-cases/pet-care-industry-ai-use-cases.md): 導入事例カタログを新設し、Petbarn(PetAI・ベンダー公表)・Rowls(β版)・アニポス(期間限定の試験提供)の3件を追加し、「事例から見える傾向」を新設
- [フィットネス・スポーツクラブ業界における生成AI活用事例](topics/part14-industry-cases/fitness-industry-ai-use-cases.md): 導入事例カタログを新設し、Life Time(海外、会員向けAIアシスタント「L•AI•C」)・Equinox(海外、ワークアウト・栄養提案は社員限定の試験運用)・GymNation(海外、AIエージェントで問い合わせ対応・見学予約、数値はベンダー公表)・JOYFIT(生成AIによる広告モデル・専属キャラクター)の4件を追加し、「事例から見える傾向」を新設
- [人材育成・研修(L&D)担当における生成AI活用事例](topics/part15-job-role-cases/learning-development-ai-use-cases.md): 導入事例カタログにりそな銀行(新入社員研修のAIロープレ、数値公表なし)・サンブリッジ(採用担当向け育成AIコーチ、ベンダー公表)・コプロス(新入社員Excel研修を生成AI自習に置き換え、25%の算出方法は非公表)・Workday(海外、コース制作のAI化、自社製品の紹介記事)の4件を追加し、「事例から見える傾向」を新設
- [家具・インテリア業界における生成AI活用事例](topics/part14-industry-cases/furniture-interior-industry-ai-use-cases.md): 導入事例カタログを新設し、ニトリ(生成AIによるコンタクトセンター改革)・Wayfair(OpenAIモデルによる商品データ点検とサプライヤー対応、海外)・アダル(別注家具の3Dデータ生成)・堀田木工所(生成AIを使った配置シミュレーションの自社開発)の4件を追加し、「事例から見える傾向」を新設(ニトリ・Wayfairの数値はベンダー公表、アダルは自社公表の事例ベース、堀田木工所は数値公表なし)

## 2026-11-30
- [データセンター運営業界における生成AI活用事例](topics/part14-industry-cases/data-center-operation-industry-ai-use-cases.md): 導入事例カタログを新設し、AWS(海外、生成AIでサーバー配置を予測、12%は施策全体の数値)・Google(海外、AlphaEvolveでBorgの割り当て改善、計算資源0.7%回収)・Equinix(海外、LOA自動入力とFabric Super Agent〈プレビュー〉)の3件を追加し、「事例から見える傾向」を新設
- [太陽光発電・再生可能エネルギー事業における生成AI活用事例](topics/part14-industry-cases/solar-renewable-energy-ai-use-cases.md): 導入事例カタログを新設し、Avangrid(海外、風車トラブル対応の音声手順書AI)・EDP(海外、O&Mナレッジ・コパイロット)・Ørsted(海外、洋上風力の入札書類、数百時間の節約は自社公表)・EnBW(海外、監視データへのチャット問い合わせ)の4件を追加し、「事例から見える傾向」を新設
- [マーケティング職における生成AI活用](topics/part15-job-role-cases/marketing-ai-use-cases.md): 導入事例カタログにサントリーHD(VOCの生成AI自動分類)・花王(AIペルソナ調査のPoC、99%削減は可能性の段階)・サンコー(Geminiでメルマガ・LINE配信、開封率約20%→45%)・フェズ(オウンドメディアの初稿作成)の4件を追加し、「事例から見える傾向」に追記
- [営業職における生成AI活用](topics/part15-job-role-cases/sales-ai-use-cases.md): 導入事例カタログにKDDI(上司役レビューAI「A-BOSS」)・日野出(Agentforceで商談前ロールプレイ、新規商談127%はベンダー公表)・ジャロック(商談要約・スコアリング、受注率15ポイントは導入前を含む2年間)・KPN(海外、Copilot for Sales、パイロット段階)の4件を追加し、「事例から見える傾向」に追記
- [フリマ・C2Cマーケットプレイス運営業界における生成AI活用事例](topics/part14-industry-cases/c2c-marketplace-platform-industry-ai-use-cases.md): 導入事例カタログを新設し、Yahoo!フリマ(らくらくAI出品・らくらくAI査定)・Depop(海外、写真1枚から出品作成、数値はテスト段階)・Etsy(海外、algotorial curation、数値はベンダー公表)・eBay(海外、自社LLM e-Llama、ベンチマーク上の数値)の4件を追加し、「事例から見える傾向」を新設

## 2026-11-29
- [建築士・設計士における生成AI活用事例](topics/part15-job-role-cases/architect-ai-use-cases.md): 導入事例カタログにHOK(2本立てのAIポリシー)・Foster + Partners(自社専用AI)・C.F. Møller(Photoshop利用80%減は推計)・White Arkitekter(施主との打ち合わせで案を可視化)の海外4件を追加し、「事例から見える傾向」を新設
- [中古車販売・オークション業界における生成AI活用事例](topics/part14-industry-cases/used-car-sales-auction-industry-ai-use-cases.md): 導入事例カタログを新設し、IDOM(Agentforceの自動追客AIエージェント、60億円は目標値)・CarMax(海外、着信の100%をAI音声エージェント経由に)・Cox Automotive(海外、Claudeで掲載文作成、数値はベンダー公表)の3件を追加し、「事例から見える傾向」を新設
- [郵便・信書便業界における生成AI活用事例](topics/part14-industry-cases/postal-service-industry-ai-use-cases.md): 導入事例カタログを新設し、Royal Mail(Copilotで大量文書の読み込み)・Swiss Post(Copilot利用前の研修必須化)・USPS(DaiSE・AskSV・Agentforce)・PostNL(返信文作成15分→2分未満はベンダー公表)の4件を追加し、「事例から見える傾向」を新設
- [教員・保育士における生成AI活用事例](topics/part15-job-role-cases/teacher-childcare-worker-ai-use-cases.md): 導入事例カタログに嬉野市(文科省2025年度実証・週1回以上の校務活用55%)・枚方市(スタディポケット実証、アンケート分析60分→5分は個別報告)・ハイパーネットワーク社会研究所×大分市内の保育所(月間指導計画1週間→30〜40分は実証値)の3件を追加し、「事例から見える傾向」を新設

## 2026-11-28
- [税理士における生成AI活用事例](topics/part15-job-role-cases/tax-accountant-ai-use-cases.md): 導入事例カタログに辻・本郷 税理士法人(Geminiで仕訳チェック補助)・税理士法人アイフロント(職員がGemini+GASで自動化、削減時間は自己申告)・HSP GRUPPE(海外、ChatGPT Enterpriseの共有エージェント)の3件を追加し、「事例から見える傾向」を新設
- [公認会計士・監査法人職員における生成AI活用事例](topics/part15-job-role-cases/cpa-external-auditor-ai-use-cases.md): 導入事例カタログに仰星監査法人(Difyで固有リスク要因の洗い出し作業87%削減)・RSM US(海外、Ask Luca)・Grant Thornton UK(海外、Claude全社導入計画)の3件を追加し、「事例から見える傾向」を新設
- [レンタル・リース業界における生成AI活用事例](topics/part14-industry-cases/rental-leasing-industry-ai-use-cases.md): 導入事例カタログを新設し、三井住友ファイナンス&リース(SMFL-GAI・Replitで業務アプリ開発、3分の1は見込み)・みずほリース(exaBase 生成AIのトライアル)・Hertz(海外、パイロットで解決時間15%超短縮)の3件を追加し、「事例から見える傾向」を新設
- [ビル管理・ファシリティマネジメント業界における生成AI活用事例](topics/part14-industry-cases/facility-management-ai-use-cases.md): 導入事例カタログを新設し、日本管財HD(NK-AIbot、1日平均約350回利用)・三菱電機ビルソリューションズ(保守技術者向けRAGアプリ、運用開始前)・三井不動産×日立(SLMのオフライン災害対策支援、実証段階)の3件を追加し、「事例から見える傾向」を新設
- [保険営業(生命保険・損害保険)における生成AI活用事例](topics/part15-job-role-cases/insurance-agent-ai-use-cases.md): 導入事例カタログに第一生命(デジタルバディ・約3万5000人で本格稼働)・明治安田生命(MYパレット)・東京海上日動パートナーズ×Finatext(TNP Navi)・あいおいニッセイ同和損保×DNP(代理店向けFAQチャットボット、照会半減は目標値)の4件を追加し、「事例から見える傾向」を新設

## 2026-11-27
- [内部監査職における生成AI活用事例](topics/part15-job-role-cases/internal-audit-ai-use-cases.md): 導入事例カタログにマツダ(内部監査のAIエージェント化PoC、数値公表なし)・Banco Bradesco(海外、計画フェーズ65%削減など)・Uniper(海外、50〜80%は見込み値)の3件を追加し、「事例から見える傾向」を新設
- [スーパーマーケット業界における生成AI活用事例](topics/part14-industry-cases/supermarket-industry-ai-use-cases.md): 導入事例カタログにPLANT(チラシ自動生成の実証、閲覧数1.3倍・来店回数1.8倍)・サンエー(Amazon Bedrockで旧システムのコード解析、見込み値)・Albertsons Companies(海外、数値公表なし)の3件を追加し、「事例から見える傾向」を新設
- [製薬業界における生成AI活用事例](topics/part14-industry-cases/pharmaceutical-industry-ai-use-cases.md): 導入事例カタログに参天製薬(M365 Copilot全社展開1年・月間アクティブ率95%)・第一三共(内製基盤DS-GAI)・中外製薬(PV手順書のRAG検索)・小野薬品工業(生成AIの品質監視)の4件を追加し、塩野義製薬×日立はCRA・CRCページへリンク、「事例から見える傾向」を新設
- [研究開発(R&D)職における生成AI活用事例](topics/part15-job-role-cases/rd-ai-use-cases.md): 導入事例カタログに三井化学(構造式を読む生成AIエージェント、文献調査80%以上削減は実証段階)・花王(ChatSenseで研究報告書を探索、数値公表なし)・ライオン(RAG型LINK Chat)の3件を追加し、「事例から見える傾向」を新設
- [銀行員(窓口・融資担当)における生成AI活用事例](topics/part15-job-role-cases/bank-teller-loan-officer-ai-use-cases.md): 導入事例カタログに宮崎銀行(稟議書作成95%削減・本番利用)・あいち銀行(指摘数約25%減は試行、13,400時間は見込み)・横浜銀行(PoCの見込み値)・碧海信用金庫(営業店照会のRAG化、数値公表なし)の4件を追加し、「事例から見える傾向」を新設

## 2026-11-26
- [総務職における生成AI活用事例](topics/part15-job-role-cases/general-affairs-ai-use-cases.md): 導入事例カタログにラック(株主総会の想定問答生成)・日立製作所(株主総会Q&A選定エージェント、正答率80%)・三井物産×MBKデジタル(検索特化の質疑応答支援)・東芝デジタルエンジニアリング(社内規程Q&A)の4件を追加し、「事例から見える傾向」を新設
- [コンビニエンスストア業界における生成AI活用事例](topics/part14-industry-cases/convenience-store-industry-ai-use-cases.md): 導入事例カタログにファミリーマート(本部業務50%削減見込み・RAGのPoC)・GSリテール(ChatGPT連携の商品推薦、海外)・Casey's(契約管理、海外)の4件を追加し、「事例から見える傾向」を新設
- [カスタマーサクセス職における生成AI活用事例](topics/part15-job-role-cases/customer-success-ai-use-cases.md): 導入事例カタログにWorkato(日本法人、Claude+MCPで打ち合わせ準備)・DLPO(Salesforce連携のヘルススコア内製)・HiBob(海外)の3件を追加し、「事例から見える傾向」を新設(Workatoの3〜4倍は取材での発言、HiBobはベンダー公表)
- [外食・フードサービス業における生成AI活用事例](topics/part14-industry-cases/food-service-ai-use-cases.md): 導入事例カタログにトリドールHD(AIレコメンド・AI粟田さん)・かつや/8番らーめん(LLM音声の電話テイクアウト受付)・Wendy's(海外)の4件を追加し、「事例から見える傾向」を新設(電話テイクアウト80%自動化はβ版実証の値)
- [店舗・販売スタッフ職における生成AI活用事例](topics/part15-job-role-cases/retail-store-staff-ai-use-cases.md): 導入事例カタログにツルハHD(店舗マニュアル検索・1カ月で1,000店超)・ヒマラヤ(AI副店長)・Target(海外)・Walmart(海外)の4件を追加し、「事例から見える傾向」を新設(Walmartの90分→30分は初期結果の見積もり)

## 2026-11-25
- [翻訳・通訳担当における生成AI活用事例](topics/part15-job-role-cases/translation-interpretation-ai-use-cases.md): 導入事例カタログにWFS(LLM翻訳の内製)・住友商事(DeepL for Enterprise)・Atlassian(海外)の3件を追加し、「事例から見える傾向」を新設(住友商事はベンダー公表、Atlassianの費用50%削減は見込み)
- [記者・編集者における生成AI活用事例](topics/part15-job-role-cases/journalist-editor-ai-use-cases.md): 導入事例カタログに北海道新聞社(D-ai)・時事通信社(英文AI校正)・熊本朝日放送(StoryHub)・The Philadelphia Inquirer(海外)の4件を追加し、「事例から見える傾向」を新設(熊本朝日放送はベンダー公表、Inquirerはプロトタイプ段階)
- [上下水道(水道インフラ)業界における生成AI活用事例](topics/part14-industry-cases/water-utility-industry-ai-use-cases.md): 導入事例カタログを新設し、横浜市下水道河川局(Copilotでマクロ作成、報告作業75%減)・名古屋市上下水道局・Southern Water(海外)・Balibago Waterworks(海外)の4件を追加(名古屋市はPoC、Balibagoは試行段階の値)
- [造船業における生成AI活用事例](topics/part14-industry-cases/shipbuilding-industry-ai-use-cases.md): 導入事例カタログを新設し、今治造船・HD現代三湖(海外)・HD韓国造船海洋(海外)・ハンファオーシャン(海外)の4件を追加(今治造船・ハンファオーシャンはPoC段階、いずれも効果数値の公表なし)

## 2026-11-24
- [家電量販店業界における生成AI活用事例](topics/part14-industry-cases/consumer-electronics-retail-industry-ai-use-cases.md): 導入事例カタログを新設し、MediaMarktSaturn(海外)・Best Buy(海外)・ヤマダHD×avatarin・上新電機の4件を追加(国内2件は数値公表なし)
- [自動車業界における生成AI活用事例](topics/part14-industry-cases/automotive-industry-ai-use-cases.md): 導入事例カタログにトヨタ自動車(O-Beya)・SUBARU(GenU内製)・GM(海外)の3件を追加し、「事例から見える傾向」を新設
- [看護師・医療従事者における生成AI活用事例](topics/part15-job-role-cases/nurse-medical-staff-ai-use-cases.md): 導入事例カタログに橋本市民病院・恵寿総合病院・東京都済生会向島病院・相澤病院の4件を追加し、「事例から見える傾向」を新設(橋本市民病院は実証期間の値、済生会向島病院は数値公表なし)
- [企画職における生成AI活用](topics/part15-job-role-cases/planning-ai-use-cases.md): 導入事例カタログにローソン(AI発案商品の本格発売)・花王×NTTデータ(AI生活者の実証)・Nestlé USA(海外)の3件を追加し、「事例から見える傾向」を新設
- [広報・PR職における生成AI活用事例](topics/part15-job-role-cases/pr-communications-ai-use-cases.md): 導入事例カタログにフェズ・BCG(海外)・北海道当別町・コロプラの4件を追加し、「事例から見える傾向」を新設(当別町の広報分野・コロプラは数値公表なし)
- [生成AI導入のROI測定・効果測定の考え方](topics/part12-business-practice/ai-roi-measurement.md): 国内企業の全社KPIの実例としてパナソニック コネクトの2025年度実績(総労働時間の3.4%・78.8万時間削減、2030年10%目標)を追加

## 2026-11-23
- [購買・調達職における生成AI活用事例](topics/part15-job-role-cases/procurement-ai-use-cases.md): 導入事例カタログに静岡県湖西市・BMWグループ(海外)・ソフトバンクの3件を追加し、「事例から見える傾向」を新設(湖西市は試行段階、ソフトバンクはPoCと明記)
- [デザイナー・クリエイティブ職における生成AI活用事例](topics/part15-job-role-cases/designer-creative-ai-use-cases.md): 導入事例カタログに楽天・Findable(海外)・Klarna(海外)の3件を追加し、UI/UXデザインの事例と「事例から見える傾向」を補強
- [経営者・管理職における生成AI活用事例](topics/part15-job-role-cases/executive-management-ai-use-cases.md): 導入事例カタログに第一三共ヘルスケア・パーソルホールディングス・Zoom(海外)・三井住友フィナンシャルグループの4件を追加し「事例から見える傾向」を新設、本文のAI-CEOの記述を一次情報に合わせて訂正
- [物流・運輸における生成AI活用事例](topics/part14-industry-cases/logistics-transportation-ai-use-cases.md): 導入事例カタログにヤマトコンタクトサービス・鴻池運輸・SGシステムの国内3件を追加(鴻池運輸は体感値、SGシステムは実証段階の数値と明記)
- [教育における生成AI活用事例](topics/part14-industry-cases/education-ai-use-cases.md): 導入事例カタログに東京都教育委員会・愛媛大学・California State University(海外)・北アイルランド教育庁C2k(海外)の4件を追加し、「事例から見える傾向」を新設(北アイルランドの数値はパイロット段階の自己申告と明記)
- [主要AIチャットツールのプラン・料金・モデル横断比較](topics/part03-ai-chat-tools/ai-chat-tools-plan-model-comparison.md): ChatGPT(GPT-6/GPT-6.2)・Gemini(Gemini 4、無料版の自動選択化、AI Plus値下げ)・Claude(5.5世代・Fable 5.2、Max/Ultra改称)の2026年11月時点の料金・モデルに更新
- [Google Gemini APIの基本](topics/part09-api-development/google-gemini-api-basics.md): モデル指定と料金表をGemini 4ファミリー(Hydrogen・Neon・Carbon・Argon)に更新し、3.x系・2.5系の非推奨と自動振り替え予定を反映
- [ChatGPTのモデル一覧と使い分け](topics/part03-ai-chat-tools/chatgpt-model-lineup.md): チャットはGPT-6 Sol/GPT-6 Pro、Work・CodexはGPT-6.2 Astra・Solという2026年11月時点の構成に合わせて全面改訂(プラン別の選べる段階・利用上限・社内マニュアル用ひな形)
- [Google Geminiの基本](topics/part03-ai-chat-tools/google-gemini-basics.md): Gemini 4ファミリー(Hydrogen・Neon・Carbon)への世代交代、無料版の自動選択一本化、Gemini SparkのTask改称を反映し、プラン表(Google AI Plusの月額を訂正)と注意点を最新化
- [Google Geminiの基本](topics/part03-ai-chat-tools/google-gemini-basics.md): 同日改訂で誤って¥1,200としたGoogle AI Plusの月額を¥725(2026年6月値下げ後)に訂正

## 2026-11-22
- [BACKLOG.md](BACKLOG.md): Gemini SparkのTask改称を比較ページ等へ反映する候補を追加し、美容業界(理美容)の事例追加を見送りとして記録
- [Gemini Task(旧Gemini Spark)の基本](topics/part03-ai-chat-tools/gemini-spark-basics.md): 2026年10月の「Task」への改称・通常チャットへの統合と、日本など6か国での有料プランなしの提供を反映して全面改訂(利用条件・同時実行上限・確認が必要な操作・スケジュールの挙動・依頼文の例)
- [化粧品業界における生成AI活用事例](topics/part14-industry-cases/cosmetics-industry-ai-use-cases.md): 導入事例カタログに花王(AI生活者による調査)・ロレアル(海外)・セフォラ(海外)の3件を追加(花王は実証段階の値、ロレアルはベンダー公表、セフォラは試験提供中で数値公表なし)
- [製造業における生成AI活用事例](topics/part14-industry-cases/manufacturing-ai-use-cases.md): 導入事例カタログに日本ペイントグループ・旭化成・村田製作所・本田技研工業の4件を追加し、「事例から見える傾向」を新設(日本ペイントは実証実験の値、ホンダの40%以上短縮は見込み、村田製作所の月約3時間は全社基盤全体の値)
- [データアナリスト/BIアナリスト職における生成AI活用事例](topics/part15-job-role-cases/data-analyst-ai-use-cases.md): 導入事例カタログにGrab(海外)・DeNA・BASE・Salesforce(海外)の4件を追加し、「事例から見える傾向」を新設(Grabは自社公表の実測値、DeNA・BASEは時間削減の数値公表なし、Salesforceは公開当初の正答率のみ)
- [司法書士・行政書士における生成AI活用事例](topics/part15-job-role-cases/judicial-administrative-scrivener-ai-use-cases.md): 導入事例カタログを新設し、司法書士法人みつ葉グループ・司法書士法人丸山洋一郎事務所・司法書士事務所えみち・サンシアスの4件を追加(みつ葉・丸山は数値公表なし、えみちはベンダー公表の体感値、サンシアスは支援会社公表。行政書士単独の実名事例は確認できず)
- [金融・保険における生成AI活用事例](topics/part14-industry-cases/finance-insurance-ai-use-cases.md): 導入事例カタログに三井住友カード・京都銀行・北洋銀行・BBVA(海外)の4件を追加し、「事例から見える傾向」を新設(三井住友カードの生産性約2倍はベンダー公表の本番運用後の値、京都銀行は試行段階の値と見込み、北洋銀行の約4割減は体感、BBVAの週2.8時間は自己申告)
- [主要AIチャットツールのエージェント機能・スケジュールタスク比較](topics/part03-ai-chat-tools/ai-chat-tools-agent-tasks-comparison.md): 常時稼働型エージェント(OpenAI dots・Microsoft Autopilot〈旧Scout〉)の節と対応表の行を追加し、Claude Coworkの通常チャットへの統合(2026年9月16日)とTeam・Enterpriseでの一般提供を反映

## 2026-11-21
- [情報システム(IT)部門における生成AI活用事例](topics/part15-job-role-cases/information-systems-ai-use-cases.md): 導入事例カタログにソフトバンク・日鉄興和不動産・CAMPFIRE・グリーホールディングスの国内4件を追加し、「事例から見える傾向」を新設(日鉄興和不動産の40〜50%削減は導入時の見込みで、ベンダー公表を報道したもの。ソフトバンクの約3人分の工数削減は担当者の体感。CAMPFIREの約20%減は実測値だが、AIと関係のない減少分を含む。グリーは数値公表なし)
- [NPO・非営利団体における生成AI活用事例](topics/part14-industry-cases/npo-nonprofit-ai-use-cases.md): 導入事例カタログを新設し、NPO法人eboard・NPO法人セイエン・International Rescue Committee(海外)・Infoxchange(海外)・Epilepsy Foundation(海外)の5件を追加(eboard・IRCの数値は実証/試験運用段階の値、Infoxchangeはベンダー公表、セイエン・Epilepsy Foundationは数値公表なし)。出典で確認できなかった匿名NPOの採択率事例・AI利用ポリシー未整備76%・Claude Teamの価格/最低シート数/対象モデル等の記述を削除・修正し、OpenAI for Nonprofitsの開始時期を訂正
- [図書館・博物館業界における生成AI活用事例](topics/part14-industry-cases/library-museum-industry-ai-use-cases.md): 導入事例カタログを新設(横浜市立図書館・兵庫津ミュージアム/福岡市博物館・日本科学未来館・メトロポリタン美術館・クリーブランド美術館の5件)、裏取りできない本文記述を修正・削除
- [カスタマーサポート職における生成AI活用事例](topics/part15-job-role-cases/customer-support-ai-use-cases.md): 導入事例カタログにJCOM・三井住友銀行・かんぽ生命保険・三井住友海上火災保険の4件を追加し、「事例から見える傾向」を更新(JCOMの月約1,500時間削減は説明会での担当者の報告値、かんぽ生命の後処理短縮はPoC段階の値で日本IBM提供記事による。三井住友銀行・三井住友海上は数値公表なし)
- [ChatGPTのエージェント機能(ChatGPT Work・dots)とスケジュールタスク](topics/part03-ai-chat-tools/chatgpt-agent-mode-feature.md): 常時稼働型エージェント「dots」の節とWork/dotsの使い分け表を追加し、Workのモデル・利用上限・クラウドブラウザ設定、スケジュールタスクの仕様を2026年11月時点に最新化
- [Human in the Loop(人間参加型)の業務設計](topics/part12-business-practice/human-in-the-loop-basics.md): ワークスロップ(workslop)対策の節を新設(送り手側のセルフチェック・AI使用メモ・受け渡しルール)し、全体を最新化
- [エンジニア・開発職における生成AI活用事例](topics/part15-job-role-cases/engineer-development-ai-use-cases.md): 導入事例カタログにサイバーエージェント・DeNA・マネーフォワード・freeeの事例を追加し、「事例から見える傾向」を更新

## 2026-11-20
- [栄養士・調理師における生成AI活用事例](topics/part15-job-role-cases/dietitian-cook-ai-use-cases.md): 導入事例カタログを新設し、シニアライフクリエイト・Manchester Royal Infirmary・Thomas Jefferson University・東京大学ほか「匠2」の4件を追加(シニアライフクリエイトの削減時間は見込み値、Jefferson・匠2は研究段階で本番展開後の数値ではない)
- [廃棄物処理・リサイクル業界における生成AI活用事例](topics/part14-industry-cases/waste-management-recycling-ai-use-cases.md): 導入事例カタログを新設し、文京区「文京ごみナビ」・福岡市×LINEヤフーコミュニケーションズ・三豊市×東大松尾研・Veolia×Mistral AI(海外)の4件を追加(福岡市・三豊市の数値は実証段階の値、文京区・Veoliaは数値公表なし)。出典で確認できなかった別府市・佐賀市・横浜市の記述を修正
- [AIエージェントとは何か](topics/part11-ai-agents/ai-agent-basics.md): 常時稼働型エージェント(OpenAI dots・Gemini Spark・Microsoft Scout)の分類を追加し、ClaudeのCowork統合を反映して最新化
- [医療・ヘルスケアにおける生成AI活用事例](topics/part14-industry-cases/healthcare-ai-use-cases.md): 導入事例カタログに長野市民病院(SecuAiGent・年5,472時間の試算)・相澤病院・武蔵ヶ丘病院の3事例を追加し、「事例から見える傾向」を新設
- [保育・幼児教育における生成AI活用事例](topics/part14-industry-cases/childcare-early-education-ai-use-cases.md): 導入事例カタログを新設し、ハイパーネットワーク社会研究所(大分市の保育所での月間指導計画の原案作成)・ちとせ交友会(職員向け理念伴走AI「AIちこちゃん」)・木の葉こども園(生成AIによる行事の企画・制作)の3件を追加(数値は大分市のPoC段階の自社公表のみ、他2件は数値公表なし)
- [理学療法士・作業療法士(リハビリ専門職)における生成AI活用事例](topics/part15-job-role-cases/pt-ot-rehabilitation-therapist-ai-use-cases.md): 導入事例カタログを新設し、蘇生会総合病院・生和会グループ・正幸会病院・Confluent Health(海外)の4件を追加(生和会・正幸会の数値は実証期間中のもの、蘇生会は院内研究、Confluent Healthは数値公表なし)
- [産業用ロボット・FA(ファクトリーオートメーション)メーカーにおける生成AI活用事例](topics/part14-industry-cases/industrial-robotics-fa-ai-use-cases.md): AISI「AIロボティクスに関するセーフティ評価観点ガイド」(v1.0、2026年7月)の9評価観点とFA現場での読み替えチェック例を追加(対象は飲食店搬送・遠隔操作型配送ロボットでFAセル向けではない点を明記)

## 2026-11-19
- [AIエージェント運用のガバナンス設計(権限ポリシー・監査ログ・コスト管理)](topics/part11-ai-agents/ai-agent-governance-basics.md): 「日本国内の動向」を最新化。デジタル庁「源内基準」第1版の統制措置を企業の規程に置き換える対応表を追加し、AI事業者ガイドライン第1.2版の記述を出典で確認できた内容に差し替え
- [動画配信・OTTプラットフォーム業界における生成AI活用事例](topics/part14-industry-cases/video-streaming-ott-industry-ai-use-cases.md): 導入事例カタログを新設し、Netflix(『エテルナウタ』の生成AI VFX)・Amazon Prime Video(アニメのAI吹き替えとあらすじ動画の撤回)・Crunchyroll(委託先によるAI字幕の無断使用)の3件を追加。Video Recapsの本文に取り下げの経緯を追記
- [獣医師における生成AI活用事例](topics/part15-job-role-cases/veterinarian-ai-use-cases.md): 導入事例カタログを新設し、新座どうぶつ病院(VetAsisによるSOAP自動要約と電子カルテ連携)・VEG ER for Pets(救急動物病院グループでのAIスクライブ全社展開)・Ethos Veterinary Health(記録下書きと既往歴要約)の3件を追加(海外2件。いずれも削減時間の数値公表なしと明記)
- [アニメ・映像制作業界における生成AI活用事例](topics/part14-industry-cases/anime-video-production-industry-ai-use-cases.md): 導入事例カタログを新設し、Netflix×WIT STUDIO×rinna(背景美術に画像生成AIを使った実験作『犬と少年』)・WIT STUDIO(OP映像での方針外の生成AI使用と謝罪・差し替え)・DeNA×Utopai Studios(AIアニメ制作ワークフローの検証)の3件を追加(いずれも効率化の数値公表なし)
- [社会保険労務士(社労士)における生成AI活用事例](topics/part15-job-role-cases/labor-social-security-consultant-ai-use-cases.md): 導入事例カタログを新設し、シンカ社会保険労務士法人(専用AIで助成金チェック約80%削減)・BIZARQ社会保険労務士法人(NotebookLM・Notion AIによる社内Q&Aとノウハウ共有)・プロセスコア(研修による定着とコラム執筆時間の短縮)の3件を追加(いずれもベンダー公表で、シンカは導入初期の数値と明記)
- [学習塾・予備校における生成AI活用事例](topics/part14-industry-cases/cram-school-tutoring-industry-ai-use-cases.md): 導入事例カタログを新設し、ナガセ(GPT-4による英作文の即時添削)・河合塾(社内マニュアル検索による職員の学習提案準備)・明光ネットワークジャパン(AIアバターによる社員研修ロールプレイのトライアル)の3件を追加(学習効果・削減時間の数値はいずれも公表なしと明記)

## 2026-11-18
- [公共・自治体における生成AI活用事例](topics/part14-industry-cases/public-sector-ai-use-cases.md): 源内のAIエージェント利用環境(エージェントチャット・源内工房・源内ライブラリ)の展開と、デジタル庁「源内基準」第1版のAIエージェント統制項目を、自治体のルール作りの参考として反映
- [介護職員における生成AI活用事例](topics/part15-job-role-cases/caregiver-eldercare-worker-ai-use-cases.md): 導入事例カタログを新設し、やさしい手(Bedrockによる介護記録の報告書化)・社会福祉法人みのり(Copilotによる事故報告・外国人職員の記録支援)・社会福祉法人恵仁会(介護ソフトのAIサマリ機能)の3件を追加(やさしい手の30%はベンダー公表、みのりは試行で実測値なし、恵仁会はβ版で数値公表なしと明記)
- [医療事務・クリニック受付職における生成AI活用事例](topics/part15-job-role-cases/medical-office-clerk-ai-use-cases.md): 導入事例カタログを新設し、九州がんセンター(医師事務作業補助者による初診カルテ下書き)・山陽病院(クラーク・地域連携室の書類下書き)・吉田病院附属脳血管研究所(医事課の症状詳記)の3件を追加(九州がんセンターの年600時間は換算試算、他2件は数値公表なしと明記)
- [製造・建設現場の作業員・現場監督における生成AI活用事例](topics/part15-job-role-cases/frontline-worker-supervisor-ai-use-cases.md): 導入事例カタログを新設し、東急建設(朝礼・KYの要約とABC評価)・鉄建建設(申し送りの自動生成PoC)・沼田土建(図面からのKY資料作成)・AGC(音声の作業記録を伝承資料化)の4件を追加(東急建設・AGCの数値は実証段階、他2件は数値公表なしと明記)
- [スポーツ業界における生成AI活用事例](topics/part14-industry-cases/sports-industry-ai-use-cases.md): 導入事例カタログを新設し、三遠ネオフェニックス(スカウティングレポート自動生成)・Seattle Seahawks・Sevilla FC・Premier League(いずれも海外)の4件を追加(Seahawksの短縮効果はベンダー公表、他3件は数値公表なしと明記)
- [訪問看護・在宅医療における生成AI活用事例](topics/part14-industry-cases/home-nursing-care-ai-use-cases.md): 導入事例カタログを新設し、新潟県内の訪問看護ステーション6事業所(アルム「Team」のAI要約)・船塚クリニック(Copilot+ PCによる記録と計画書の下書き)・Choice Health at Home(海外)の3件を追加(新潟の42%は実証値、Choiceの数値はベンダー公表で公表日なしと明記)
- [Microsoft Copilotの基本](topics/part03-ai-chat-tools/microsoft-copilot-basics.md): Ignite 2026(Home・Office in CopilotのGA、Autopilot/WorkspacesのFrontier提供など)と10月の月次アップデートを提供段階つきで追加し、Copilot Businessアドオンの割引期間延長(2026年12月31日まで)を反映

## 2026-11-17
- [倉庫管理・在庫管理担当者における生成AI活用事例](topics/part15-job-role-cases/warehouse-inventory-manager-ai-use-cases.md): 導入事例カタログを新設し、三井倉庫HD(生成AI出荷検品アプリ)・大塚倉庫(生成AIによる倉庫侵入検知PoC)・Walmart(物流センターの例外対応、海外)の3件を追加(三井倉庫の効果は見込み、他2件は数値公表なしと明記)
- [不動産管理(プロパティマネジメント)担当者における生成AI活用事例](topics/part15-job-role-cases/property-management-ai-use-cases.md): 導入事例カタログを新設し、クラスコ・旭化成不動産レジデンス・東京ディフェンス・日本賃貸保証(管理業務の周辺事例)の4件を追加(数値は自社公表、全社合計値と管理業務の数値を区別して記載)
- [警備業界における生成AI活用事例](topics/part14-industry-cases/security-services-industry-ai-use-cases.md): 導入事例カタログを新設し、セコム(通話要約)・ALSOK(tsuzumiによる応対ログ要約、PoC)・ADT(Sierra AIエージェント、海外)・Securitas Technology(生成AI映像検索、海外)の4件を追加(数値はADTの決算説明会発言の報道のみ、他は数値公表なしと明記)
- [臨床開発・治験担当者(CRA・CRC)における生成AI活用事例](topics/part15-job-role-cases/clinical-trial-cra-crc-ai-use-cases.md): 導入事例カタログを新設し、IQVIAサービシーズ ジャパン・近畿大学病院ほか・国立がん研究センター中央病院・塩野義製薬・シミックの5件を追加(国がん・塩野義は研究/PoC段階の数値、シミックの75%はBluenoteの目標値と明記)。本文の国がんCSR事例の未確認数値を確認済みの数値に差し替え
- [Claudeの基本](topics/part03-ai-chat-tools/claude-basics.md): Fable 5.2/Mythos 5.2の公開、Opus・Sonnet・Haiku 5.5へのAPIラインナップ刷新、Max/Ultraへのプラン改称とプラン別のFableの扱いを反映して最新化
- [海運・港湾業界における生成AI活用事例](topics/part14-industry-cases/maritime-shipping-ai-use-cases.md): 導入事例カタログを新設し、川崎汽船・商船三井・日本郵船(2件)・Maersk(海外)の5件を追加(日本郵船のRAGはPoC段階、MaerskのCX-Email 90%は目標値と明記)。DNV RuleAgentの発表日と規模の記述を原文どおりに訂正
- [鉄鋼・金属加工業における生成AI活用事例](topics/part14-industry-cases/steel-metal-processing-ai-use-cases.md): JFEスチールのコーディング支援AIの効果を日刊産業新聞の報道で再確認し、68%は検証結果・全体20%は見込み値と訂正、出典を確認できない「2027年度末に約3割」の記述を削除

## 2026-11-16
- [大学教員・研究者における生成AI活用事例](topics/part15-job-role-cases/university-faculty-researcher-ai-use-cases.md): 導入事例カタログを新設し、京都大学・立命館大学・物質・材料研究機構・Virginia Tech・University of Oxfordの5件を追加(数値はトライアル・パイロットの利用者アンケートで、本番展開後の効果ではない)
- [金融アドバイザー・FP(ファイナンシャルプランナー)における生成AI活用事例](topics/part15-job-role-cases/financial-advisor-ai-use-cases.md): 導入事例カタログを新設し、大和証券・肥後銀行・Morgan Stanley・Merrillの4件を追加(肥後銀行は試行時のベンダー公表値、Merrillは自社の見込み値、Morgan Stanleyの時間削減は個人コメントと注記)
- [旅客輸送(バス・タクシー・ライドシェア)業界における生成AI活用事例](topics/part14-industry-cases/passenger-transport-ai-use-cases.md): 導入事例カタログを新設し、newmo/未来都・神姫観光・Lyft・Grabの4件を追加(効果数値はいずれも自社公表。神姫観光は数値公表なし、Grabは利用規模のみ)
- [自動車部品サプライヤー(ティア1・ティア2)業界における生成AI活用事例](topics/part14-industry-cases/auto-parts-supplier-industry-ai-use-cases.md): 導入事例カタログを新設し、デンソー・住友電気工業・Continental・Boschの4件を追加(Continentalの80%は仕様書分析工程の「最大」値、住友電工・Boschの利用者数はグループ全体の数値)
- [鉄鋼・金属加工業における生成AI活用事例](topics/part14-industry-cases/steel-metal-processing-ai-use-cases.md): 導入事例カタログを新設し、日本製鉄・神戸製鋼所・ポスコ・タタ・スチールの4件を追加(日本製鉄の時間削減はパイロットからの試算、神戸製鋼所はPoC段階、タタ・スチールはベンダーとの共同発表の数値)

## 2026-11-15
- [秘書・エグゼクティブアシスタント職における生成AI活用事例](topics/part15-job-role-cases/executive-assistant-ai-use-cases.md): 導入事例カタログを新設し、共同ピーアール(会長秘書業務を担うAIエージェント)・バッキンガムシャー州議会(EAのCopilot利用で作業時間20%短縮)・南フロリダ大学(議事録作成エージェント)の3件を追加(英国の数値はEA6名の初期観察、他2件は数値公表なしと明記)
- [労務・給与担当者における生成AI活用事例](topics/part15-job-role-cases/payroll-labor-administration-staff-ai-use-cases.md): 導入事例カタログを新設し、みずほフィナンシャルグループ(人事照会のAIヘルプデスク)・NTT-ME(問い合わせ記録とRAGによる窓口対応)・日本アイ・ビー・エム(AskHRのAIエージェント統合)の3件を追加(NTT-MEの約40%は担当者の見立て、IBMは経団連報告書の推計値と明記)
- [歯科業界における生成AI活用事例](topics/part14-industry-cases/dental-industry-ai-use-cases.md): 導入事例カタログを新設し、とし歯科クリニック(全職員のChatGPT研修)・ハートフル歯科医院とアスター歯科(AI電話による受付自動化)・Bedford Dental Group(アンビエント音声AIの診療記録)・ソウル大学校歯科病院(AI型電子カルテの試験導入)の5件を追加(AI電話2件は出典に生成AIの記載がないこと、数値はベンダー公表であることを明記)
- [医療機器製造業における生成AI活用事例](topics/part14-industry-cases/medical-device-manufacturing-ai-use-cases.md): 導入事例カタログを新設し、テルモ(全社員へのCopilot配布と市民開発)・シスメックスRA(現場発の不良解析AIエージェント)・Medtronic(苦情処理の生成AIパイロット)・Insulet(カスタマーケア)の4件を追加(いずれも数値公表なし、MedtronicはPoC段階と明記)
- [会計事務所・税理士法人における生成AI活用事例](topics/part14-industry-cases/accounting-tax-firm-industry-ai-use-cases.md): 導入事例カタログを新設し、矢﨑会計事務所(Gemini全社開放とデータ移行の効率化)・東日本税理士法人(業務別のツール使い分け)・山下会計事務所(所内資料の専用チャットボット)・あさひ会計事務所(解説資料・外国語資料の作成)の4件を追加(いずれもベンダー公表または代表者の発信で、数値は取材時点の定性的な値を含むと明記)

## 2026-11-14
- [ドライバー・配送スタッフにおける生成AI活用事例](topics/part15-job-role-cases/driver-delivery-staff-ai-use-cases.md): 導入事例カタログを新設し、ココネット(同僚AIによるドライバーの相談ケア)・Amazon(生成AI地図システムWellspring)・Uber(ドライバー向け対話アシスタント)の3件を追加(いずれも実証・テスト段階で、生産性の数値公表なしと明記)
- [生成AI業界の主要プレイヤーと動向(資金調達・提携・戦略)](topics/part13-ai-trends/ai-industry-major-players-trends.md): OpenAIの新ラウンド第1回クロージング(評価額1.25兆ドル・約110億ドル、報道ベース)とAnthropicのS-1公開・IPO仮条件(最大644億ドル、11月19日取引開始予定)を反映し、シリーズH評価額の桁の誤記を訂正
- [人材紹介エージェント(キャリアアドバイザー)における生成AI活用事例](topics/part15-job-role-cases/recruiting-agent-career-advisor-ai-use-cases.md): 導入事例カタログを新設し、アデコ・ウィルオブ・ワーク(いずれもMiiTel Meetings)・マスメディアン(MENDAN)・アイランド・ブレイン(SalesDockのAI活用支援)の4件を追加(いずれもベンダー公表、アデコの応募数増は増員の影響を含むと明記)
- [経営コンサルティング業界における生成AI活用事例](topics/part14-industry-cases/management-consulting-industry-ai-use-cases.md): 導入事例カタログを新設し、船井総研グループ(Gemini全社展開)・デロイト トーマツ コンサルティング(資料作成支援ツールの内製)・McKinsey(AIエージェントの全社活用)・Bain(ChatGPT EnterpriseとカスタムGPT)の4件を追加(McKinseyはCEO発言ベース、デロイトは2024年3月時点の公表と明記)
- [化粧品業界における生成AI活用事例](topics/part14-industry-cases/cosmetics-industry-ai-use-cases.md): 導入事例カタログを新設し、資生堂ジャパン(Gemini全社展開と原料探索エージェント)・ファイントゥデイ(在庫調整などのAIエージェント試行)・I-ne(Snowflake Intelligenceによる全社データ分析)の3件を追加(ファイントゥデイはパイロット段階の値、I-neは数値公表なしと明記)
- [SRE・インフラエンジニアにおける生成AI活用事例](topics/part15-job-role-cases/sre-infrastructure-engineer-ai-use-cases.md): 導入事例カタログを新設し、アスケン(AWS DevOps Agentによるアラート一次調査)・サイバーエージェント(Claude Codeによるオンコール調査のMVP)・カカクコム(Slack上の障害対応エージェント)・PLAY(全社共通MCP基盤)の4件を追加(アスケンの約91.6%短縮は経過時間ベースの自社公表値、他3件は数値公表なしと明記)
- [海外の主要基盤モデル企業一覧(フロンティアAI企業)](topics/part17-overseas-ai-companies/foundation-model-companies-overseas.md): OpenAIの評価額1.25兆ドルでの約110億ドル調達(第1回クロージング、報道ベース)と、AnthropicのS-1公開・IPO仮条件(最大644億ドル、上限で約1.4兆ドル、11月19日取引開始予定)を反映

## 2026-11-13
- [生産管理・SCM(サプライチェーンマネジメント)担当における生成AI活用事例](topics/part15-job-role-cases/production-management-scm-ai-use-cases.md): 導入事例カタログを新設し、ヤンマー建機(生産計画の素案作成)・中部鋼鈑(判断基準の言語化を含む生産計画AIのPoC)・NVIDIA(AI Planner)の3件を追加(中部鋼鈑は数値公表なし、NVIDIAは自社公表値と明記)
- [医療・ヘルスケアにおける生成AI活用事例](topics/part14-industry-cases/healthcare-ai-use-cases.md): AISI「ヘルスケア領域におけるAIセーフティ評価観点ガイド」(2026年4月)の10評価観点を、導入側がベンダーに確認したい項目と対応付けて注意点に追加
- [知財・特許担当者における生成AI活用事例](topics/part15-job-role-cases/ip-patent-ai-use-cases.md): 導入事例カタログを新設し、島津製作所(Genzo AI)・NEC(知財DXツール)・オムロン(RD Buddy上の知財AIエージェント)の3件を追加(島津・NECは外販製品の自社公表値、オムロンは数値公表なしと明記)
- [証券・資産運用業界における生成AI活用事例](topics/part14-industry-cases/asset-management-securities-industry-ai-use-cases.md): 導入事例カタログを新設し、三井住友DSアセットマネジメント(運用部門のAIR)・アセットマネジメントOne(OneQの利用定着)・マネックス証券(MONEX MCP Server)の3件を追加(AIRの年5万時間は見込み値、OneQは利用率指標と明記)
- [産業用ロボット・FA(ファクトリーオートメーション)メーカーにおける生成AI活用事例](topics/part14-industry-cases/industrial-robotics-fa-ai-use-cases.md): 導入事例カタログを新設し、キーエンス(PLC専用AIエージェント)・ファナック(AI溶接エージェント)・Siemens(Eigen Engineering Agent)の3件を追加(国内2件は数値公表なし、Siemensはメーカー公表値と明記)
- [経理・財務職における生成AI活用事例](topics/part15-job-role-cases/finance-accounting-ai-use-cases.md): 導入事例カタログに味の素フィナンシャル・ソリューションズ(経費精算承認のAIエージェント)・JBCCグループ(新リース会計の契約書判定)・東急(生成AIによる伝票起票の検証)の3件を追加(東急は試算・目標値、味の素FSの1万時間は試算と明記)

## 2026-11-12
- [人材育成・研修(L&D)担当における生成AI活用事例](topics/part15-job-role-cases/learning-development-ai-use-cases.md): 導入事例カタログを新設し、損害保険ジャパン・エーザイ・明治のAIロールプレイ研修の3件の事例を追加(効果は受講者評価・スコアの前後比較で、業績効果ではないと明記)
- [日本における生成AI動向(採用状況・主要プレイヤー・政策)](topics/part13-ai-trends/japan-generative-ai-landscape.md): 総務省「令和8年版情報通信白書」のデータで個人利用率(58.8%)と企業の活用方針・業務利用・組織的取組の国際比較を最新化
- [AIレッドチーミングの基本(実施体制・頻度・外部ベンダー活用)](topics/part04-risk-security/ai-red-teaming-basics.md): AISI評価観点ガイド第1.20版(AIエージェント向け評価観点の拡充)とOSS評価ツールaisevを反映し、エージェント向けテストの対応表とチェック項目を追加
- [介護業界における生成AI活用事例](topics/part14-industry-cases/eldercare-ai-use-cases.md): 導入事例カタログを新設し、SOMPOケア・シーユーシー・アズパートナーズの3件の事例を追加(シーユーシーは2拠点の実証値、アズパートナーズは入力・転記時間を含まない自社公表値、SOMPOケアは数値公表なしと明記)
- [品質管理・QA職における生成AI活用事例](topics/part15-job-role-cases/quality-assurance-ai-use-cases.md): 導入事例カタログを新設し、日本精工・TIS・アルダグラムの3件の事例を追加(TISの約42%削減は検証段階の値、他2件は効果の数値公表なしと明記)

## 2026-11-11
- [内部監査職における生成AI活用事例](topics/part15-job-role-cases/internal-audit-ai-use-cases.md): 導入事例カタログを新設し、NEC・Ally Financial・The Exeterの3件の事例を追加(NECは数値公表なし、海外2件は見込み値・計画値と明記)
- [小売・流通・ECにおける生成AI活用事例](topics/part14-industry-cases/retail-ai-use-cases.md): 導入事例カタログを新設し、イオンリテール・LINEヤフー(Yahoo!ショッピング)・アスクルの3件の事例を追加(LINEヤフーの30%削減は見込み値、他は数値公表なしと明記)

## 2026-11-06
- [ケアマネジャー(介護支援専門員)における生成AI活用事例](topics/part15-job-role-cases/care-manager-ai-use-cases.md): 導入事例カタログを新設し、静岡県・チャーム・ケア×NTT DXパートナー・沼津市の3件の事例を追加(いずれも実績数値の公表は確認できず、見込み値・主観評価と明記)

## 2026-11-05
- [研究開発(R&D)職における生成AI活用事例](topics/part15-job-role-cases/rd-ai-use-cases.md): 導入事例カタログを新設し、旭化成・中外製薬・参天製薬の3件の事例を追加(中外製薬は実測値の公表なし、参天製薬は全社対象の数値と明記)

## 2026-11-03
- [総務職における生成AI活用事例](topics/part15-job-role-cases/general-affairs-ai-use-cases.md): 導入事例カタログを新設し、NTT-ME・LINEヤフー・朝日生命の3件の事例を追加(NTT-MEは推定値、LINEヤフーは見込み値、朝日生命は数値公表なしと明記)

## 2026-11-01
- [建築士・設計士における生成AI活用事例](topics/part15-job-role-cases/architect-ai-use-cases.md): 導入事例カタログを新設し、大林組(法令調査・断面設計AI)・竹中工務店(構造設計AI)の3件を追加(断面設計AIは開発段階の見込み値と明記。本文のゼネコン事例の日付・数値を一次情報に合わせて訂正)

## 2026-10-30
- [銀行員(窓口・融資担当)における生成AI活用事例](topics/part15-job-role-cases/bank-teller-loan-officer-ai-use-cases.md): 導入事例カタログを新設し、京都銀行・ふくおかFG・百五銀行の3件の事例を追加(いずれも試行・実証段階または見込みの数値と明記)

## 2026-10-28
- [石油製品・LPガス販売業界における生成AI活用事例](topics/part14-industry-cases/petroleum-lpgas-retail-ai-use-cases.md): 導入事例カタログを新設し、ENEOS・コスモ石油マーケティング・出光興産の3件の事例を追加(コスモ石油の導入時期を一次情報に合わせて訂正、出光の25%短縮は見込み値と明記。いずれも実績の数値公表なし)

## 2026-10-27
- [店舗・販売スタッフ職における生成AI活用事例](topics/part15-job-role-cases/retail-store-staff-ai-use-cases.md): 導入事例カタログを新設し、ファミリーマート(募集原稿作成・売場スコアリング)・ローソン×KDDIの3件の事例を追加(募集原稿のみ数値あり、他は実証段階で数値公表なし)

## 2026-10-25
- [保険営業(生命保険・損害保険)における生成AI活用事例](topics/part15-job-role-cases/insurance-agent-ai-use-cases.md): 導入事例カタログを新設し、アイリック×住友生命×Finatext・三井住友海上×hokan・日本生命の3件の事例を追加(いずれも数値公表なし。日本生命N-Chatを内務職員向けに訂正)

## 2026-10-24
- [教員・保育士における生成AI活用事例](topics/part15-job-role-cases/teacher-childcare-worker-ai-use-cases.md): 導入事例カタログを新設し、文科省実証事業の岩倉市・石垣市・新座市・宝塚市の3件の事例を追加(実証段階の値で、保育士の公表事例は確認できず)
- [税理士における生成AI活用事例](topics/part15-job-role-cases/tax-accountant-ai-use-cases.md): 導入事例カタログを新設し、PwC税理士法人×三菱商事・TKC・コミクスの3件の事例を追加(PwCは実証実験の値、TKCは方針表明で数値公表なし)
- [薬剤師における生成AI活用事例](topics/part15-job-role-cases/pharmacist-ai-use-cases.md): 導入事例カタログを新設し、カケハシ・日本調剤・ウィーメックス・トモズの4件の事例を追加(日本調剤の「7割削減」は原文で確認できず削除)

## 2026-10-23
- [カスタマーサクセス職における生成AI活用事例](topics/part15-job-role-cases/customer-success-ai-use-cases.md): 導入事例カタログを新設し、Greenlight Guru・Lunit International・ABBYYの3件の海外事例を追加(いずれもベンダー公表、国内の数値付き事例は確認できず)
- [出版・印刷業界における生成AI活用事例](topics/part14-industry-cases/publishing-printing-ai-use-cases.md): 導入事例カタログを新設し、Springer Nature・ブックオフ・旺文社の3件の事例を追加(いずれも効果の数値は公表確認できず「数値公表なし」)
- [半導体・電機業界における生成AI活用事例](topics/part14-industry-cases/semiconductor-electronics-ai-use-cases.md): 導入事例カタログを新設し、村田製作所・ローム・東京エレクトロンの3件の事例を追加(ロームは見込み値、東京エレクトロンは検証段階の数値と明記)

## 2026-10-22
- [エネルギー・電力・インフラにおける生成AI活用事例](topics/part14-industry-cases/energy-infrastructure-ai-use-cases.md): 導入事例カタログを新設し、関西電力・九州電力・中部電力の3件の事例を追加(いずれも効果の数値は公表確認できず「数値公表なし」)

## 2026-10-20
- [化学・素材業界における生成AI活用事例](topics/part14-industry-cases/chemical-materials-industry-ai-use-cases.md): 導入事例カタログを新設し、住友化学・三井化学×日立・三菱マテリアルの3件の事例を追加
- [看護師・医療従事者における生成AI活用事例](topics/part15-job-role-cases/nurse-medical-staff-ai-use-cases.md): 導入事例カタログを新設し、織田病院・大阪国際がんセンター・関西医科大学の3件の事例を追加

## 2026-10-19
- [広告代理店業界における生成AI活用事例](topics/part14-industry-cases/advertising-agency-industry-ai-use-cases.md): 導入事例カタログを新設し、dentsu Japan・Hakuhodo DY ONE・ソウルドアウトグループの3件の事例を追加(電通の「4,500エージェント」・ADK「トラポケ」の記述を一次情報で確認できないため削除、ADK×DAIVIDの記述を訂正)

## 2026-10-18
- [SIer・システムインテグレーション業界における生成AI活用事例](topics/part14-industry-cases/system-integrator-industry-ai-use-cases.md): 導入事例カタログを新設し、日立製作所・SCSK・TISの3件の事例を追加(日立の記述を一次情報に合わせて訂正)
- [公認会計士・監査法人職員における生成AI活用事例](topics/part15-job-role-cases/cpa-external-auditor-ai-use-cases.md): 導入事例カタログを新設し、あずさ監査法人/KPMG・デロイト トーマツ・EY新日本の3件の事例を追加(KPMGの「35%削減」の記述を一次情報で確認できないため削除)
- [BPO・コールセンター運営業界における生成AI活用事例](topics/part14-industry-cases/bpo-call-center-industry-ai-use-cases.md): 導入事例カタログを新設し、SBIいきいき少短・阪急電鉄×アルティウスリンク・JR西日本カスタマーリレーションズの3件の事例を追加(東京ガス・レオパレス21の記述を一次情報に合わせて訂正)

## 2026-10-17
- [自動車ディーラー業界における生成AI活用事例](topics/part14-industry-cases/car-dealership-industry-ai-use-cases.md): 導入事例カタログを新設し、トヨタモビリティ新大阪・ホンダカーズ埼玉西・三重トヨペットの3件の事例を追加

## 2026-10-16
- [ホームセンター(DIY小売)業界における生成AI活用事例](topics/part14-industry-cases/home-center-diy-retail-ai-use-cases.md): 導入事例カタログを新設し、Lowe's・The Home Depot・グッデイの3件の事例を追加

## 2026-10-15
- [決済・フィンテック業界における生成AI活用事例](topics/part14-industry-cases/payment-fintech-industry-ai-use-cases.md): 導入事例カタログを新設し、三井住友カード・Mastercard・Stripeの3件の事例を追加

## 2026-10-14
- [商社・卸売業における生成AI活用事例](topics/part14-industry-cases/trading-wholesale-ai-use-cases.md): 導入事例カタログを新設し、住友商事・国分グループ・豊田通商の3件の事例を追加

## 2026-10-13
- [食品製造業における生成AI活用事例](topics/part14-industry-cases/food-manufacturing-ai-use-cases.md): 導入事例カタログを新設し、アサヒビール・明治・日本ハムの3件の事例を追加

## 2026-10-11
- [鉄道業界における生成AI活用事例](topics/part14-industry-cases/railway-industry-ai-use-cases.md): 導入事例カタログを新設し、京王電鉄(身だしなみ評価・KEIO AI-Hub)・JR東海の3件の事例を追加

## 2026-10-10
- [調剤薬局・ドラッグストア業界における生成AI活用事例](topics/part14-industry-cases/pharmacy-drugstore-industry-ai-use-cases.md): 導入事例カタログを新設し、日本調剤・アインHD・コスモファーマ・クリエイトエス・ディーの4件の事例を追加(早見表の日本調剤の数値表現を公式発表に合わせて修正)
- [医師における生成AI活用事例](topics/part15-job-role-cases/physician-ai-use-cases.md): 導入事例カタログを新設し、The Permanente Medical Group・藤田医科大学病院・兵庫医科大学病院・済生会二日市病院の4件の事例を追加
- [地方銀行・信用金庫業界における生成AI活用事例](topics/part14-industry-cases/regional-bank-credit-union-ai-use-cases.md): 導入事例カタログを新設し、めぶきFG・京都銀行・北國銀行・七十七銀行の4件の事例を追加

## 2026-10-09
- [メディア・広告・エンタメにおける生成AI活用事例](topics/part14-industry-cases/media-entertainment-ai-use-cases.md): 導入事例カタログを新設し、テレビ朝日×AI model・読売テレビ・電通/電通デジタル/SB Intuitionsの3件の事例を追加
- [人材紹介・人材サービス業における生成AI活用事例](topics/part14-industry-cases/staffing-recruiting-industry-ai-use-cases.md): 導入事例カタログを新設し、Adecco Group・パーソルテンプスタッフ・Randstadの3件の事例を追加
- [広報・PR職における生成AI活用事例](topics/part15-job-role-cases/pr-communications-ai-use-cases.md): 導入事例カタログを新設し、共同ピーアール(PR総研)・ビルコム・PR TIMESの3件の事例を追加
- [企画職における生成AI活用](topics/part15-job-role-cases/planning-ai-use-cases.md): 導入事例カタログを新設し、キリンHD/キリンビール・セブン-イレブン・ジャパン・PepsiCoの3件の事例を追加
- [アパレル・ファッション業界における生成AI活用事例](topics/part14-industry-cases/apparel-fashion-ai-use-cases.md): 導入事例カタログを新設し、ワークマン・Mango・Walmartの3件の事例を追加

## 2026-10-08
- [記者・編集者における生成AI活用事例](topics/part15-job-role-cases/journalist-editor-ai-use-cases.md): 導入事例カタログを新設し、朝日新聞社・毎日新聞社・信濃毎日新聞社の3件の事例を追加
- [ゲーム業界における生成AI活用事例](topics/part14-industry-cases/game-industry-ai-use-cases.md): 導入事例カタログを新設し、スクウェア・エニックス・バンダイナムコ研究所・セガの3件の事例を追加

## 2026-10-07
- [大学・高等教育機関における生成AI活用事例](topics/part14-industry-cases/higher-education-industry-ai-use-cases.md): 導入事例カタログを新設し、追手門学院大学・名古屋工業大学・立教学院・千葉工業大学の4件の事例を追加

## 2026-10-05
- [百貨店業界における生成AI活用事例](topics/part14-industry-cases/department-store-industry-ai-use-cases.md): 導入事例カタログを新設し、東武百貨店・東急百貨店・そごう・西武の3件の事例を追加
- [スーパーマーケット業界における生成AI活用事例](topics/part14-industry-cases/supermarket-industry-ai-use-cases.md): 導入事例カタログを新設し、アオキスーパー・ヤオコー・サミットの3件の事例を追加

## 2026-10-04
- [翻訳・通訳担当における生成AI活用事例](topics/part15-job-role-cases/translation-interpretation-ai-use-cases.md): 導入事例カタログを新設し、日本経済新聞社・Deutsche Bahn・Paysendの3件の事例を追加
- [法律事務所・弁護士法人における生成AI活用事例](topics/part14-industry-cases/law-firm-legal-services-ai-use-cases.md): 導入事例カタログを新設し、アンダーソン・毛利・友常・Clifford Chance・Latham & Watkinsの3件の事例を追加

## 2026-10-03
- [農業における生成AI活用事例](topics/part14-industry-cases/agriculture-ai-use-cases.md): 導入事例カタログを新設し、Bayer・Digital Green(Farmer.Chat)・Syngenta(Cropwise AI)の3件の事例を追加

## 2026-10-02
- [購買・調達職における生成AI活用事例](topics/part15-job-role-cases/procurement-ai-use-cases.md): 導入事例カタログを新設し、NEC・ウォルマート・ハネウェルの3件の事例を追加
- [自動車業界における生成AI活用事例](topics/part14-industry-cases/automotive-industry-ai-use-cases.md): 導入事例カタログを新設し、現代自動車グループ・フォード販売店(Impel)・日産自動車の3件の事例を追加

## 2026-10-01
- [航空業界における生成AI活用事例](topics/part14-industry-cases/airline-industry-ai-use-cases.md): 導入事例カタログを新設し、エア・インディア・ANAグループ(しゃべログ等)・JAL(JAL-AI Report、PoC)の3件の事例を追加

## 2026-09-30
- [公共・自治体における生成AI活用事例](topics/part14-industry-cases/public-sector-ai-use-cases.md): 導入事例カタログを新設し、東京都「A1」・デジタル庁「源内」・シンガポール政府「Pair」の3件の事例を追加
- [製造業における生成AI活用事例](topics/part14-industry-cases/manufacturing-ai-use-cases.md): 導入事例カタログを新設し、ダイセル・thyssenkrupp Automation Engineering・Schaefflerの3件の事例を追加

## 2026-09-29
- [経営者・管理職における生成AI活用事例](topics/part15-job-role-cases/executive-management-ai-use-cases.md): 導入事例カタログを新設し、キリンHD・旭鉄工・Shopifyの3件の事例を追加
- [コンサルタント・リサーチャー職における生成AI活用事例](topics/part15-job-role-cases/consultant-researcher-ai-use-cases.md): 導入事例カタログを新設し、McKinsey・PwC・BCG(HBS共同実験)・アクセンチュアの4件の事例を追加

## 2026-09-28
- [Reranking(再ランク付け)の基本](topics/part07-data-analysis/reranking-basics.md): Jina Reranker v3.5・Qwen3-Rerankerシリーズ・クラウド内蔵リランキング機能を反映して最新化
- [DifyのAPI連携(作ったアプリを外部システムから呼び出す)](topics/part10-nocode-lowcode/dify-api-integration.md): トリガー機能の3分類・プラン別上限・Zapier公式連携を反映して最新化
- [AI生成コンテンツの検出・電子透かし(C2PA・SynthIDなど)の基本](topics/part04-risk-security/ai-content-detection-and-watermarking-basics.md): Anthropic/ClaudeのSynthID-Text採用、C2PA 2.4、SynthID解読事例、米SB 942等を反映して最新化
- [サイバーセキュリティ業界における生成AI活用事例](topics/part14-industry-cases/cybersecurity-industry-ai-use-cases.md): 導入事例カタログを新設し、Blackbaud・NOV, Inc.・St. Luke's University Health Network・GMO Flatt Security・NTTセキュリティ・ジャパンの5件の事例を追加
- [生成AIによるプレゼン資料・ドキュメント作成の実務活用](topics/part12-business-practice/ai-presentation-and-document-creation.md): Copilotのエージェント モード一般提供、ClaudeのMicrosoft 365書き込みコネクタ、ChatGPTのCanvas廃止等を反映して全面更新
- [不動産営業(仲介・売買)における生成AI活用事例](topics/part15-job-role-cases/real-estate-agent-ai-use-cases.md): 導入事例カタログを新設し、東急リバブル・三井不動産リアルティ・Compass・JLL・Redfinの5件の事例を追加

## 2026-09-27
- [建設・不動産における生成AI活用事例](topics/part14-industry-cases/construction-realestate-ai-use-cases.md): 導入事例カタログを新設し、大林組・三井不動産・Turner Constructionなど4社の事例を追加
- [プロダクトマネージャー(PdM)職における生成AI活用事例](topics/part15-job-role-cases/product-manager-ai-use-cases.md): 導入事例カタログを新設し、LaunchDarkly・Autodesk・CallRail・BigChangeの4社の事例を追加
- [ReAct(Reasoning and Acting)プロンプティング](topics/part05-prompt-engineering/react-prompting.md): Claude/ChatGPT/Geminiの現行モデル・製品名(Fable 5.1・Opus 5.5・Cowork統合・GPT-6 Sol/Luna・Gemini 3.7 Flash)を反映して最新化
- [フレーム問題・シンボルグラウンディング問題とチューリングテスト](topics/part01-ai-basics/classic-ai-problems-and-turing-test.md): 2025年11月〜2026年6月の新しい学術論文3本を追記して最新化
- [士業・専門サービスにおける生成AI活用事例](topics/part14-industry-cases/professional-services-ai-use-cases.md): 導入事例カタログを新設し、あずさ監査法人(KPMG)・トーマツ(デロイト トーマツ)・司法書士法人丸山洋一郎事務所の3件の事例を追加
- [IT・情報通信における生成AI活用事例](topics/part14-industry-cases/it-telecom-ai-use-cases.md): 導入事例カタログを新設し、AT&T・Vodafone・IBM・Ciscoの4社の事例を追加
- [情報セキュリティ担当者(SOC/CISO)における生成AI活用事例](topics/part15-job-role-cases/information-security-ai-use-cases.md): 導入事例カタログを新設し、Elanco・Blackbaud・Apex Fintech Solutions・Boyne Resorts・東洋紡の5社の事例を追加
- [社内AI利用ガイドラインの作り方](topics/part04-risk-security/ai-internal-guideline-basics.md): 管理者設定の最新動向(ChatGPT/Gemini/Claude/Copilotのコスト可視化・アクセス制御機能)とAI事業者ガイドライン活用の手引き・統計を反映して最新化
- [Gem・Claude Projects・Copilotエージェントのプロンプトインジェクション対策](topics/part06-custom-ai/custom-ai-cross-tool-prompt-injection-defense.md): Copilot Studioの実インシデント(ShareLeak/CVE-2026-21520)、GeminiJackの修正状況、AnthropicのInference Hooksを反映して最新化
- [GraphRAG・Agentic RAGの基本(発展形RAGの選び方)](topics/part07-data-analysis/graphrag-and-agentic-rag-basics.md): Microsoft本家GraphRAGのメンテナンスモード移行、Dify/Neo4j/Azure/Google Cloudの最新動向を反映して最新化
- [ノーコードでのAIエージェント構築(Dify・n8n・Makeでの実務例)](topics/part10-nocode-lowcode/nocode-ai-agent-building.md): Difyの新しい独立型Agent(ベータ)・n8nのHITL/MCP Client Tool・Make AI Agent(New)を反映して最新化
- [生成AIによる情報収集・リサーチの実務活用(Deep Research機能)](topics/part12-business-practice/ai-research-and-information-gathering.md): 2026年9月時点の料金・回数上限・Microsoft Researcherの新モード等を反映して最新化
- [生成AI導入による組織構造・マネジメントへの影響](topics/part13-ai-trends/generative-ai-organizational-impact.md): Metaのスパン・オブ・コントロール見直し事例、GitLabの組織フラット化事例、2026年9月時点のAI起因レイオフ集計、日本の人員計画データを追加し最新化
- [量子化(モデル軽量化)の基本](topics/part08-specialized-ai-tools/quantization-basics.md): EXL2アーカイブ化・Unsloth Dynamic量子化・MLX形式を追記して最新化
- [LLMの仕組み:確率的単語予測と学習プロセス](topics/part02-llm-basics/llm-mechanism-basics.md): モデル例を2026年9月時点(Opus 5.5/GPT-6/Fable 5.1)に最新化し、トークナイザー変更とRLVR研究動向を追記

## 2026-09-26
- [デザイナー・クリエイティブ職における生成AI活用事例](topics/part15-job-role-cases/designer-creative-ai-use-cases.md): 導入事例カタログを新設し、IBM・株式会社アドバン・Monksの3社の事例を追加
- [物流・運輸における生成AI活用事例](topics/part14-industry-cases/logistics-transportation-ai-use-cases.md): 導入事例カタログを新設し、C.H. Robinson・Kuehne+Nagel・UPSの3社の事例を追加
- [Devinの基本(Cognition社の自律コーディングエージェント)](topics/part11-ai-agents/devin-basics.md): ACU従量課金からクォータ制への移行(2026年3月)、新プラン体系、新モデル「SWE-2」を反映して最新化
- [Computer Use(画面操作エージェント)の仕組みと実務の基本](topics/part09-api-development/computer-use-basics.md): Anthropicの新ツールセット、OpenAI computer-use-previewの廃止とChatGPT Workへの統合、Google Project Marinerの終了とGemini 2.5 Computer Useを反映して最新化

## 2026-09-25
- [金融・保険における生成AI活用事例](topics/part14-industry-cases/finance-insurance-ai-use-cases.md): 導入事例カタログを新設し、野村ホールディングス・JPMorgan Chase・Klarnaの3社の事例を追加
- [医療・ヘルスケアにおける生成AI活用事例](topics/part14-industry-cases/healthcare-ai-use-cases.md): 導入事例カタログを新設し、Abridge・湘南鎌倉総合病院・Tempus AIの3事例を追加
- [教育における生成AI活用事例](topics/part14-industry-cases/education-ai-use-cases.md): 導入事例カタログを新設し、Arizona State University・渋谷区教育委員会・N高等学校/S高等学校の3事例を追加
- [データアナリスト/BIアナリスト職における生成AI活用事例](topics/part15-job-role-cases/data-analyst-ai-use-cases.md): 導入事例カタログを新設し、LinkedIn・Uber・メルカリの3社の事例を追加
- [情報システム(IT)部門における生成AI活用事例](topics/part15-job-role-cases/information-systems-ai-use-cases.md): 導入事例カタログを新設し、Moderna・ServiceNow・Amazonの3社の事例を追加
- [海外のコーディング支援AI企業一覧](topics/part17-overseas-ai-companies/coding-assistant-ai-companies-overseas.md): 新規執筆(Anysphere(Cursor)・Cognition(Devin/Windsurf)・Replitの3社を収録)
- [海外の画像・動画生成AI企業一覧](topics/part17-overseas-ai-companies/image-video-generation-ai-companies-overseas.md): 新規執筆(Midjourney・Runway・Luma AIの3社を収録)
- [A2A(Agent2Agent)プロトコルの基本](topics/part09-api-development/a2a-protocol-basics.md): A2AがMCPと同じAgentic AI Foundation(AAIF)に参加した統治体制の変化(2026年8月20日)を反映して最新化
- [不動産・建設AI企業一覧](topics/part16-japan-ai-companies/realestate-construction-ai-companies-japan.md): ANDPADの導入実績・estieの農林中央金庫との資本業務提携を反映して最新化
- [海外の音声・音声合成AI企業一覧](topics/part17-overseas-ai-companies/voice-ai-companies-overseas.md): 新規執筆(ElevenLabs・Deepgram・Cartesiaの3社を収録)

## 2026-09-24
- [海外のマーケティングAI企業一覧](topics/part17-overseas-ai-companies/marketing-ai-companies-overseas.md): 新規執筆(Jasper・Writer・HubSpot(Breeze)の3社を収録)
- [海外の人事・採用AI企業一覧](topics/part17-overseas-ai-companies/hr-recruiting-ai-companies-overseas.md): 新規執筆(Eightfold AI・Paradox(Workdayグループ)・HireVueの3社を収録)
- [生成AIによる文章作成・編集の実務活用](topics/part12-business-practice/ai-writing-and-editing.md): ツール横断の対応付けの節を2026年9月時点の状況(ChatGPT Writing Blocksへの一本化、Gemini in Docsの新機能、Copilotのエージェント機能GA・Claude Fable 5.1提供開始)に最新化
- [生成AI時代の働き方とスキルの変化](topics/part13-ai-trends/ai-era-work-and-skills.md): PwC Japan(2026年9月)の日本企業の賃金還元ギャップとStanford Digital Economy Lab(2026年8月)の若年層雇用ギャップのデータを追加して最新化
- [製薬業界における生成AI活用事例](topics/part14-industry-cases/pharmaceutical-industry-ai-use-cases.md): 導入事例カタログを新設し、Moderna・アステラス製薬・Pfizerの3社の事例を追加
- [経理・財務職における生成AI活用事例](topics/part15-job-role-cases/finance-accounting-ai-use-cases.md): 導入事例カタログを新設し、帝国ホテル・中日ドラゴンズ・freee株式会社の3社の事例を追加
- [海外のデータ分析・BI AI企業一覧](topics/part17-overseas-ai-companies/data-analytics-bi-ai-companies-overseas.md): 新規執筆(Databricks・Snowflake・ThoughtSpotの3社を収録)
- [認識系AIの応用(画像認識・音声認識・従来型自然言語処理)](topics/part01-ai-basics/recognition-ai-applications.md): 音声認識(ASR)の新モデル動向(Qwen3-ASR・Cohere Transcribe)を反映して最新化
- [海外の経理・会計AI企業一覧](topics/part17-overseas-ai-companies/finance-accounting-ai-companies-overseas.md): 新規執筆(Ramp・BILL(Bill.com)・Brex(Capital Oneグループ)の3社を収録)
- [海外の会議・文字起こしAI企業一覧](topics/part17-overseas-ai-companies/meeting-minutes-ai-companies-overseas.md): 新規執筆(Otter.ai・Fireflies.ai・Fathom(Superhumanグループ)の3社を収録)

## 2026-09-23
- [外食・フードサービス業における生成AI活用事例](topics/part14-industry-cases/food-service-ai-use-cases.md): 導入事例カタログを新設し、すかいらーくホールディングス・リンガーハット・鳥貴族の3社の事例を追加
- [カスタマーサポート職における生成AI活用事例](topics/part15-job-role-cases/customer-support-ai-use-cases.md): 導入事例カタログを新設し、ソフトバンク・KDDI・アフラック生命保険の3社の事例を追加
- [NotebookLM(Gemini Notebook)の基本](topics/part08-specialized-ai-tools/notebooklm-basics.md): 利用上限方式の変更(9月2日〜)とモバイル新機能5種(9月15日発表)を反映して最新化
- [Makeの基本](topics/part10-nocode-lowcode/make-basics.md): 2025年11月のプラン・料金調整(クレジット追加購入の割増統一、Core/Proのクレジット上限変更、カスタムAIプロバイダーの全有料プラン解放)を反映して最新化
- [コンビニエンスストア業界における生成AI活用事例](topics/part14-industry-cases/convenience-store-industry-ai-use-cases.md): 導入事例カタログを新設し、ファミリーマート・ローソン・セブン-イレブンの3社の事例を追加
- [Windsurfの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/windsurf-basics.md): 新モデル「SWE-2」(2026年9月10日投入)を反映して最新化

## 2026-09-22
- [エンジニア・開発職における生成AI活用事例](topics/part15-job-role-cases/engineer-development-ai-use-cases.md): 導入事例カタログを新設し、NTTドコモ・日立製作所・ソフトバンクの3社の事例を追加
- [宿泊・観光業における生成AI活用事例](topics/part14-industry-cases/hospitality-tourism-ai-use-cases.md): 導入事例カタログを新設し、星野リゾート・倉敷アイビースクエア・楽天トラベル・じゃらんリサーチセンター×熱海市・小田急ホテルセンチュリーサザンタワーの5事例を追加
- [ディープラーニング(深層学習)の基礎](topics/part01-ai-basics/deep-learning-basics.md): NVIDIA決算実績(2026年8月発表)とH200対中出荷の実態を反映して最新化
- [GPTsにおけるプロンプトインジェクション対策](topics/part06-custom-ai/gpts-prompt-injection-defense.md): GPTs廃止・Plugins移行の影響とOWASP LLM Top 10 2026を反映して最新化
- [セマンティック検索の基本](topics/part07-data-analysis/semantic-search-basics.md): NotebookLMの「Gemini Notebook」改称等を反映して最新化
- [Zero-shot・Few-shotプロンプティング](topics/part05-prompt-engineering/zero-shot-and-few-shot-prompting.md): 推論モデルとFew-shotの関係を3社の公式ガイドで裏取りし訂正
- [GAS(Google Apps Script)からのAI API連携](topics/part09-api-development/gas-ai-api-integration.md): コード例のモデル名を実値に更新し、Googleスプレッドシート組み込みAI関数との使い分けを追記
- [バックオフィス職における生成AI活用](topics/part15-job-role-cases/backoffice-ai-use-cases.md): 導入事例カタログを新設し、ニップン・吉田海運・ヨネックス・鹿児島銀行の4事例を追加

## 2026-09-21
- [生成AIのマルチモーダル化の動向(Omniモデル・統合マルチモーダルAI)](topics/part13-ai-trends/multimodal-ai-trends.md): GPT-6 Astra・Qwen3.8-Omni-Flashなど2026年9月時点の各社動向に最新化
- [小売・流通・ECにおける生成AI活用事例](topics/part14-industry-cases/retail-ai-use-cases.md): ファミリーマート「AIレコメンド発注」・楽天市場「セマンティックサーチ」の事例を追加
- [Embedding(埋め込み)とは何か](topics/part07-data-analysis/embedding-basics.md): Googleのマルチモーダル対応新モデル「gemini-embedding-2」を追加して最新化
- [物流・SCM AI企業一覧](topics/part16-japan-ai-companies/logistics-scm-ai-companies-japan.md): Hacobu「MOVO Contract」・オプティマインドとQuanmaticの提携・日本通運「BI LLM Chat」を反映して最新化
- [マーケティング・広告AI企業一覧](topics/part16-japan-ai-companies/marketing-advertising-ai-companies-japan.md): Faber Companyの「AI検索シェアモニタリング」機能拡張とGEO対策実態調査を追加

## 2026-09-20
- [海外のAI半導体・インフラ企業一覧](topics/part17-overseas-ai-companies/ai-chip-infrastructure-companies-overseas.md): 新規執筆(NVIDIA・AMD・Broadcom・Groq・Cerebras Systemsの5社を収録)
- [欧州発の新興基盤モデル企業一覧](topics/part17-overseas-ai-companies/emerging-foundation-model-companies-europe-overseas.md): 新規執筆(Mistral AI・Cohere・AI21 Labsの3社を収録)
- [中国発の基盤モデル企業一覧](topics/part17-overseas-ai-companies/china-foundation-model-companies-overseas.md): 新規執筆(DeepSeek・Alibaba(Qwen)・Moonshot AI(Kimi)・Zhipu AI(Z.ai)の4社を収録)
- [海外の契約書・法務AI企業一覧](topics/part17-overseas-ai-companies/legal-contract-ai-companies-overseas.md): 新規執筆(Harvey・Legora・Ironcladの3社を収録。Part17第3章の初ページ)
- [海外の営業支援AI企業一覧](topics/part17-overseas-ai-companies/sales-support-ai-companies-overseas.md): 新規執筆(Clay・Apollo.io・Gongの3社を収録)
- [海外のカスタマーサポートAI企業一覧](topics/part17-overseas-ai-companies/customer-support-ai-companies-overseas.md): 新規執筆(Sierra・Fin(旧Intercom)・Decagonの3社を収録)

## 2026-09-19
- 体系変更: [Part 17: 海外AI企業マップ](topics/part17-overseas-ai-companies/_index.md) を新設(4章構成)。Part 16「国内AI企業マップ」の海外版で、Part 3・Part 9の個別ツールページと重複しないよう「企業としてのプロフィール(資金調達・戦略・提携)」に絞ったカタログとして運用する(CLAUDE.mdの体系マップも合わせて更新)
- [海外の主要基盤モデル企業一覧(フロンティアAI企業)](topics/part17-overseas-ai-companies/foundation-model-companies-overseas.md): 新規執筆(OpenAI・Anthropic・Google・Microsoft・Amazon・Meta・xAIの7社を収録。数値・固有名詞はPart13「生成AI業界の主要プレイヤーと動向」で確認済みの出典に基づく)
- [RAG(検索拡張生成)の基本](topics/part07-data-analysis/rag-basics.md): NotebookLMの「Gemini Notebook」改称・ロングコンテキスト最新事情・Gemini APIのマネージドRAG機能を反映して最新化
- [モデルの種類と選び方(マルチモーダル・パラメータ数・SLM・VLM)](topics/part02-llm-basics/model-types-and-selection-basics.md): オープンウェイトの大型MoEモデル(Alibaba Qwen3.8シリーズ)の動向を追記
- [主要AIエージェントの比較と選び方](topics/part11-ai-agents/ai-agent-tools-comparison.md): Devinのクォータ制移行・GitHub Copilot/Google Julesを比較に追加して最新化
- [システムプロンプトの役割と書き方](topics/part05-prompt-engineering/system-prompt-basics.md): Claudeの個人向け指示欄「Instructions for Claude」とGPTs廃止・Plugins移行の節を最新化
- [MCP(Model Context Protocol)の基本](topics/part09-api-development/mcp-basics.md): レジストリ急拡大・Microsoft Copilot対応GA・ChatGPT Developer mode条件を反映して最新化
- [生成AI利用コストの管理・予算配分](topics/part12-business-practice/ai-cost-management-and-budgeting.md): 料金プラン・API単価・課金方式の変化を最新化
- [ベクトルデータベースの基本(Embeddingとの関係)](topics/part07-data-analysis/vector-database-basics.md): Amazon S3 Vectors・クラウド純正勢を追加し、Pinecone/Weaviate/Zillizの最新動向を反映
- [生成AIの規制・ガバナンス動向(企業が押さえるべきポイント)](topics/part04-risk-security/ai-regulation-and-governance-trends.md): EU規則番号確定・新期限、日本のプリンシプル・コード正式決定、米国新法を反映して最新化
- [生成AIの最新モデル動向](topics/part13-ai-trends/ai-model-trends-basics.md): GPT-6 AstraのPlus展開・Gemini 3.8 Flash・GLM-5.2を反映して最新化
- [生成AI業界の主要プレイヤーと動向(資金調達・提携・戦略)](topics/part13-ai-trends/ai-industry-major-players-trends.md): GPT-6 Astra投入・Anthropic IPO日程後退・SpaceXのCursor買収完了等を反映して最新化

## 2026-09-18
- [Anthropic API(Claude API)の基本](topics/part09-api-development/anthropic-api-basics.md): Claude Fable 5.1の登場とSonnet 5の価格恒久化、Fast modeを反映して最新化
- [Claude Coworkの基本](topics/part11-ai-agents/claude-cowork-basics.md): Coworkとチャットの統合(「one Claude」化)とClaude Docs/Slides/Designの登場を反映して最新化
- [OpenAI Codexの基本](topics/part11-ai-agents/openai-codex-basics.md): ChatGPTデスクトップアプリへの統合とクレジットレートカード改定を反映して最新化
- [Google Antigravityの基本](topics/part11-ai-agents/google-antigravity-basics.md): GA(正式提供)移行とGemini 3.8/3.7 Flashのモデル追加を反映して最新化
- [Difyとは何か](topics/part10-nocode-lowcode/dify-basics.md): v1.17.0/v1.17.1の新機能(E2Bサンドボックス・統合トレーシング・データセットスコープAPIキー)を反映して最新化
- [GPTsの作り方と公開設定](topics/part06-custom-ai/gpts-creation-basics.md): GPTs廃止(Pluginsへの移行)の公式発表と確定スケジュールを反映して最新化

## 2026-09-17
- [OpenAI APIの基本](topics/part09-api-development/openai-api-basics.md): GPT-6 Astraの登場と料金体系を反映して最新化
- [Clineの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/cline-basics.md): Cline SDK・Cline Kanbanの登場を反映して最新化
- [主要AIチャットツールのWeb検索機能比較](topics/part03-ai-chat-tools/ai-chat-tools-web-search-comparison.md): GPT-6 Astraの検索対応とMicrosoft 365 Copilot「Deep citations」のGA化を反映して最新化
- [n8n・Make・Zapierの比較と使い分け](topics/part10-nocode-lowcode/automation-tools-comparison.md): Zapier Agentsの独立課金化(アクティビティ課金)を反映して最新化

## 2026-09-16
- [Hugging Faceの基本(AIモデル・データセットのハブ)](topics/part08-specialized-ai-tools/huggingface-basics.md): 料金プランを公式サイトの最新表記(推論クレジット制度など)に更新

## 2026-09-15
- [法律事務所・弁護士法人における生成AI活用事例](topics/part14-industry-cases/law-firm-legal-services-ai-use-cases.md): 新規執筆(大手法律事務所の知見製品化・弁護士法72条・判例ハルシネーション懲戒事例を中心に整理)
- [税務署・国税庁など税務行政における生成AI活用事例](topics/part14-industry-cases/tax-administration-agency-ai-use-cases.md): 新規執筆(税務相談チャットボット「ふたば」・AI-OCR・KSK2による税務調査リスクスコアリングを中心に整理)
- [ChatGPTのCanvas機能](topics/part03-ai-chat-tools/chatgpt-canvas-feature.md): パネル型Canvasの完全終了(o3退役)とGPT-6 Astra登場、最新プラン体系を反映して最新化
- [消防・防災機関における生成AI活用事例](topics/part14-industry-cases/fire-disaster-prevention-agency-ai-use-cases.md): 新規執筆(119番通報AI・火災調査/救急報告書作成支援・避難所運営DXを整理)
- [経営コンサルティング業界における生成AI活用事例](topics/part14-industry-cases/management-consulting-industry-ai-use-cases.md): 新規執筆(McKinsey Lilli・BCG Deckster/GENE・Bain・Big4の社内AI活用とNRI等国内ファームの動向を整理)
- [特許事務所・弁理士事務所における生成AI活用事例](topics/part14-industry-cases/patent-attorney-firm-ai-use-cases.md): 新規執筆(IPTech弁理士法人・朝日特許事務所・みらい翻訳等の事務所単位でのAI導入事例を整理)
- [GPTs・Gem・Copilot Agent・Claude Projectsの比較と使い分け](topics/part06-custom-ai/custom-ai-tools-comparison.md): GPTs新規作成終了・Gem終了報道・各ツールの料金/モデルを反映して最新化
- [コーディング支援AIの選び方・比較(Cursor・GitHub Copilot・Cline・Windsurf)](topics/part08-specialized-ai-tools/coding-assistant-ai-comparison.md): SpaceXによるCursor買収完了とOpenAIのモデル提供終了予定、各ツールの料金・モデル一覧を最新化
- [ノーコード・エージェント基盤系の国内AI企業一覧](topics/part16-japan-ai-companies/nocode-agent-platform-ai-companies-japan.md): 掲載企業の情報を最新化し、インターセクト株式会社(Askhub)を新規追加
- [研修・人材育成系の国内AI企業一覧](topics/part16-japan-ai-companies/ai-training-hr-development-companies-japan.md): 掲載企業7社の情報を最新化(社名変更2件を反映)し、DMM生成AI CAMPを新規追加。frontmatterの`chapter`欠落も修正
- [Zapierの基本](topics/part10-nocode-lowcode/zapier-basics.md): Zapier Agentsの独立アドオン化・アクティビティ課金への移行を反映して最新化
- [業務システム・SaaSとのAI API連携の基本(kintone・Slack・Excel/Power Automate等)](topics/part09-api-development/business-system-api-integration-basics.md): SalesforceのSlack Actions追加を反映して最新化

## 2026-09-14
- [衛星データ解析・宇宙関連AI企業一覧(国内)](topics/part16-japan-ai-companies/satellite-earth-observation-ai-companies-japan.md): 新規執筆(Synspective・QPS研究所/iQPS・Ridge-i・天地人・Axelspaceの5社を収録)
- [宇宙・衛星産業における生成AIの活用事例](topics/part14-industry-cases/satellite-space-industry-ai-use-cases.md): 新規執筆(衛星データ解析・軌道上衝突回避へのAI活用事例)
- [カスタマーサポートAI企業一覧](topics/part16-japan-ai-companies/customer-support-ai-companies-japan.md): 既存7社の情報を最新化しAI Shiftを新規追加
- [ChatGPTの「プロジェクト」機能](topics/part03-ai-chat-tools/chatgpt-projects-feature.md): 共有プロジェクトの全プラン展開とプロジェクト記憶の切り替え、ChatGPT Workの拡張を反映して最新化
- [暗号資産・仮想通貨取引所業界における生成AI活用事例](topics/part14-industry-cases/crypto-exchange-industry-ai-use-cases.md): 新規執筆(eKYC・AML不正検知・多言語カスタマーサポートを中心に整理)
- [営業支援AI企業一覧](topics/part16-japan-ai-companies/sales-support-ai-companies-japan.md): 既存8社の最新動向を反映し、Sales Markerを新規追加して最新化
- [ChatGPTの初期設定とデータ利用のオプトアウト](topics/part03-ai-chat-tools/chatgpt-initial-setup-and-opt-out.md): 広告(Ad Controls)設定の追加とZDRに関する誤解の訂正を反映して最新化
- [ChatGPTのメモリ(Memory)機能](topics/part03-ai-chat-tools/chatgpt-memory-feature.md): Dreaming V3・メモリソース機能・法人プランの既定値を反映して最新化
- [主要LLM APIの横断比較(OpenAI・Anthropic・Google)](topics/part09-api-development/llm-api-cross-tool-comparison.md): 料金表・モデル一覧(Claude Fable 5.1、Gemini 3.8 Flash等)とレート制限比較を2026年9月時点に最新化
- [国産基盤モデル・研究開発系AI企業一覧](topics/part16-japan-ai-companies/foundation-model-companies-japan.md): 資金調達・新モデル・政府調達動向を反映して最新化し、新興2社(NEC、カスタマークラウド)を追加

## 2026-09-13
- [AIの3つのブームと「冬の時代」――生成AIブームは何が違うのか](topics/part01-ai-basics/ai-boom-history-and-ai-winters.md): 現在のAIバブル論の節を最新化
- [Tree of Thought(ToT)プロンプティング](topics/part05-prompt-engineering/tree-of-thought-prompting.md): 推論モデルの世代交代(GPT-6 Astra・Claude Opus 5・Gemini 3.1 Pro)を踏まえて使いどころ・実務例の節を最新化
- [生成AIの著作権リスクと実務での注意点](topics/part04-risk-security/copyright-risks-in-generative-ai.md): 海外の訴訟動向・ベンダー補償規約・司法判断の節を最新化
- [人事・採用AI企業一覧](topics/part16-japan-ai-companies/hr-recruiting-ai-companies-japan.md): 掲載企業の情報を最新化
- [ChatGPTの音声(Advanced Voice Mode)機能](topics/part03-ai-chat-tools/chatgpt-voice-mode-feature.md): 料金プラン(Pro二段階化・Team→Business改称)とSynthID電子透かしの節を2026年9月時点に最新化
- [特化型AIツールの選び方(用途別マップと比較)](topics/part08-specialized-ai-tools/specialized-ai-tools-selection-guide.md): 料金・モデル動向とWindsurf/Devin Desktop、Sora終了、Suno・Udio訴訟和解の節を最新化
- [GPTsのナレッジファイルとアクション連携](topics/part06-custom-ai/gpts-knowledge-and-actions.md): ◯◯の節を最新化
- [ChatGPTの画像生成機能](topics/part03-ai-chat-tools/chatgpt-image-generation-feature.md): GPT Image 2.5(ChatGPT Images 2.5)の節を最新化
- [生成AI導入のROI測定・効果測定の考え方](topics/part12-business-practice/ai-roi-measurement.md): 調査データの節を最新化
- [経理・会計AI企業一覧](topics/part16-japan-ai-companies/accounting-ai-companies-japan.md): 掲載企業の情報を最新化

## 2026-09-12
- [シャドーAI(無許可利用)対策](topics/part04-risk-security/shadow-ai-basics.md): 2026年後半の最新調査・検知ツール動向を反映して最新化・増強
- [ファインチューニング・RAG・プロンプトの使い分け](topics/part02-llm-basics/finetuning-vs-rag-vs-prompting.md): 主要サービスの提供状況の節を最新化・増強
- [ChatGPTの初期設定とカスタム指示の書き方](topics/part03-ai-chat-tools/chatgpt-custom-instructions.md): 既存チャットへの即時反映・GPT-6 Astra・ChatGPT Pulse・Claudeメモリ導入を反映して最新化・増強
- [動画配信・OTTプラットフォーム業界における生成AI活用事例](topics/part14-industry-cases/video-streaming-ott-industry-ai-use-cases.md): 新規執筆
- [測量・地図(地理空間情報)業界における生成AI活用事例](topics/part14-industry-cases/geospatial-mapping-industry-ai-use-cases.md): 新規執筆(衛星画像・空中写真のAI変化検出、対話型AIによる地図作成、住所データのLLMクレンジング)
- [マテリアルズインフォマティクス(材料開発AI)企業一覧(国内)](topics/part16-japan-ai-companies/materials-informatics-ai-companies-japan.md): 新規執筆(MI-6・EAGLYS・SCSK・NTTデータ数理システム・HPCシステムズの5社を収録)
- [自動車部品サプライヤー(ティア1・ティア2)業界における生成AI活用事例](topics/part14-industry-cases/auto-parts-supplier-industry-ai-use-cases.md): 新規執筆(技術文書解析・品質検査・需要予測・技能伝承・全社基盤・予知保全の事例カタログ)
- [求荷求車・配送マッチングAI企業一覧](topics/part16-japan-ai-companies/freight-matching-logistics-ai-companies-japan.md): 新規執筆(収録5社)
- [ジェイルブレイク(脱獄)とは何か・対策](topics/part04-risk-security/jailbreak-basics.md): OWASP LLM Top 10 2026・UK AISIの実評価事例・Anthropicバグバウンティ公開などを反映して最新化・増強

## 2026-09-11
- [営業職における生成AI活用](topics/part15-job-role-cases/sales-ai-use-cases.md): 実名の導入事例カタログ(5件)を新設し、活用パターンと節を分離
- [マーケティング職における生成AI活用](topics/part15-job-role-cases/marketing-ai-use-cases.md): 実名の導入事例カタログ(5件)を新設し、活用パターンと節を分離
- [人事(HR)職における生成AI活用事例](topics/part15-job-role-cases/hr-ai-use-cases.md): 実名の導入事例カタログ(5件)を新設し、活用パターンと節を分離
- [法務職における生成AI活用事例](topics/part15-job-role-cases/legal-ai-use-cases.md): 実名の導入事例カタログ(5件)を新設し、活用パターンと節を分離
- [データセンター・AIインフラ運用AI企業一覧(国内)](topics/part16-japan-ai-companies/datacenter-ai-infrastructure-companies-japan.md): 新規執筆(ソフトバンク・KDDI・NTTグローバルデータセンター・さくらインターネット・GMOの国内AIデータセンター/GPUクラウド5社を収録)
- [ビル管理・スマートビル(BEMS)AI企業一覧](topics/part16-japan-ai-companies/facility-management-smart-building-ai-companies-japan.md): 新規執筆(BEMS空調最適化・エレベーターAI予知保全・スマートビルOS・建物管理クラウドを手がける国内6社)
- [データセンター運営業界における生成AI活用事例](topics/part14-industry-cases/data-center-operation-industry-ai-use-cases.md): 新規執筆(冷却最適化・予知保全・巡回点検自動化・NOC/SRE向けAIOps・GPUキャパシティ計画の事例)
- [スケジュール調整・日程管理AI企業一覧(国内)](topics/part16-japan-ai-companies/scheduling-appointment-coordination-ai-companies-japan.md): 新規執筆(Jicoo・immedio・AIさくらさん・PKSHA×トライアンフ・TimeRexなど生成AI機能を持つ日程調整サービスを整理)
- [コンテンツモデレーション・不正利用検知AI企業一覧(国内)](topics/part16-japan-ai-companies/content-moderation-fraud-detection-ai-companies-japan.md): 新規執筆(SNS・CGM・マーケットプレイスのUGCモデレーションとアドフラウド検知AI企業を整理)
- [カラオケ・ネットカフェ・複合カフェ業界における生成AI活用事例](topics/part14-industry-cases/karaoke-internet-cafe-amusement-facility-ai-use-cases.md): 新規執筆
- [百貨店業界における生成AI活用事例](topics/part14-industry-cases/department-store-industry-ai-use-cases.md): 新規執筆(外商・インバウンド・VMD等、百貨店特有のAI活用事例)
- [生産技術者(プロセス・設備エンジニア)における生成AI活用事例](topics/part15-job-role-cases/production-engineer-process-technology-ai-use-cases.md): 新規執筆(設備故障診断・PLC/ラダー生成・予知保全アラート解釈の事例カタログ)
- [ITプロジェクトマネージャー(システム開発PM)における生成AI活用事例](topics/part15-job-role-cases/it-project-manager-ai-use-cases.md): 新規執筆(見積もり・WBS・ステアリングコミッティ報告・議事録要約・リスク管理・RFP評価。TIS・NTTデータ・日立情報通信エンジニアリング・SCSK・PMIの5事例を収録)
- [塾講師・家庭教師における生成AI活用事例](topics/part15-job-role-cases/tutor-cram-school-instructor-ai-use-cases.md): 新規執筆(個別指導・家庭教師の診断・記録・保護者報告の実名事例カタログ)

## 2026-09-10
- [会計事務所・税理士法人における生成AI活用事例](topics/part14-industry-cases/accounting-tax-firm-industry-ai-use-cases.md): 新規執筆(業種別事例カタログ)
- [SIer・システムインテグレーション業界における生成AI活用事例](topics/part14-industry-cases/system-integrator-industry-ai-use-cases.md): 新規執筆(業種別事例カタログ)
- [図書館・博物館業界における生成AI活用事例](topics/part14-industry-cases/library-museum-industry-ai-use-cases.md): 新規執筆(業種別事例カタログ)
- [郵便・信書便業界における生成AI活用事例](topics/part14-industry-cases/postal-service-industry-ai-use-cases.md): 新規執筆(業種別事例カタログ)
- [地方銀行・信用金庫業界における生成AI活用事例](topics/part14-industry-cases/regional-bank-credit-union-ai-use-cases.md): 新規執筆(業種別事例カタログ)
- [AI半導体・アクセラレータ開発企業一覧(国内)](topics/part16-japan-ai-companies/ai-chip-accelerator-companies-japan.md): 新規執筆(企業ディレクトリ)
- [データエンジニアにおける生成AI活用事例](topics/part15-job-role-cases/data-engineer-ai-use-cases.md): 新規執筆(職種別事例カタログ)
- [中間管理職(マネージャー)における生成AI活用事例](topics/part15-job-role-cases/middle-manager-ai-use-cases.md): 新規執筆(職種別事例カタログ)
- [字幕翻訳・ローカライズ担当における生成AI活用事例](topics/part15-job-role-cases/subtitle-localization-specialist-ai-use-cases.md): 新規執筆(職種別事例カタログ)
- [市場調査アナリスト(マーケットリサーチャー)における生成AI活用事例](topics/part15-job-role-cases/market-research-analyst-ai-use-cases.md): 新規執筆(職種別事例カタログ)

## 2026-09-09
- [機械学習の基礎(教師あり学習・教師なし学習・強化学習)](topics/part01-ai-basics/machine-learning-basics.md): 実務ツール(ノーコードML・BIツール)の最新名称・異常検知の判断基準を最新化・増強
- [ロール(役割)プロンプティング](topics/part05-prompt-engineering/role-prompting.md): 推論モデルでの効果に関する2026年の研究知見(USCの定量データ)と使い分け基準を最新化・増強
- [ガードレール(生成AIの入出力安全対策)の基本](topics/part04-risk-security/ai-guardrails-basics.md): 各社の最新アップデート(OpenAI Guardrails・Azure Prompt ShieldsのMCP/A2A対応・Llama Guard 4/Prompt Guard 2・Anthropic Enterprise Frontier Safeguards)を反映して最新化・増強
- [Microsoft Copilot Studioによるカスタムエージェント作成の基本](topics/part06-custom-ai/copilot-agent-builder-basics.md): アプリ統合・料金・知識源の仕様変更を反映して最新化・増強
- [バッチ処理(Batch API)の基本](topics/part09-api-development/batch-api-basics.md): Mistral Batch API・xAI Grokの割引実態を追記し、各社の上限・機能を2026年9月時点に最新化
- [RAGの精度を上げる方法](topics/part07-data-analysis/rag-accuracy-improvement.md): チャンクオーバーラップ・コンテキスト崖の最新研究とHyDEを反映し最新化・増強
- [AGI(汎用人工知能)とは何か](topics/part13-ai-trends/what-is-agi.md): OpenAI「GPT-6 Astra」のAGI宣言と独立系ベンチマークとの食い違いを反映して最新化・増強
- [DifyでのRAG実装(ナレッジベースの作成とワークフロー連携)](topics/part10-nocode-lowcode/dify-rag-implementation.md): ナレッジパイプラインとサマリーインデックスを追記して最新化
- [建設現場の安全管理・危険予知AI企業一覧(国内)](topics/part16-japan-ai-companies/construction-site-safety-ai-companies-japan.md): 新規執筆(不安全行動検知カメラ・熱中症ウェアラブル・AIリスク予測の5社を収録)
- [保育・こども見守りAI企業一覧(国内)](topics/part16-japan-ai-companies/nursery-childcare-monitoring-ai-companies-japan.md): 新規執筆(保育現場のオペレーション向けAI企業5社を整理)

## 2026-09-08
- [防犯・監視カメラ映像解析AI企業一覧(国内)](topics/part16-japan-ai-companies/video-surveillance-analytics-ai-companies-japan.md): 新規執筆(防犯・監視カメラ映像解析AI企業一覧)
- [動物園・水族館業界における生成AI活用事例](topics/part14-industry-cases/zoo-aquarium-industry-ai-use-cases.md): 新規執筆(動物園・水族館業界の生成AI活用事例)
- [eスポーツ業界における生成AI活用事例](topics/part14-industry-cases/esports-industry-ai-use-cases.md): 新規執筆(eスポーツ業界の生成AI活用事例)
- [フリーランス・ギグワーカープラットフォーム業界における生成AI活用事例](topics/part14-industry-cases/gig-economy-platform-industry-ai-use-cases.md): 新規執筆(ギグワーカープラットフォーム業界の生成AI活用事例)
- [家電量販店業界における生成AI活用事例](topics/part14-industry-cases/consumer-electronics-retail-industry-ai-use-cases.md): 新規執筆(家電量販店業界の生成AI活用事例)
- [美容師・理容師における生成AI活用事例](topics/part15-job-role-cases/hairdresser-barber-ai-use-cases.md): 新規執筆(美容師・理容師の生成AI活用事例)

## 2026-09-07
- [生成AIの出力検証(出力側ガードレール)の基本](topics/part04-risk-security/ai-output-validation-basics.md): 新規執筆(システムプロンプト漏洩・PII漏洩の検知、構造化出力/スキーマ検証、人間による承認ゲート)
- [カスタムAIの基礎(共通設計原則)](topics/part06-custom-ai/custom-ai-design-principles.md): 「Skills」の台頭とGemini Gem終了報道を反映して最新化・増強
- [契約書・法務AI企業一覧](topics/part16-japan-ai-companies/legal-contract-ai-companies-japan.md): 全社の情報を2026年9月時点に最新化し、マネーフォワードを新規追加
- [Difyワークフローの主要ノードと組み立て方](topics/part10-nocode-lowcode/dify-workflow-nodes.md): 「終了」→「出力」ノードへの名称・仕様変更、エージェントノードの拡張、変数代入・ドキュメント抽出・リスト操作ノード等を反映して最新化・増強
- [コンサル・SIer系のAI企業一覧](topics/part16-japan-ai-companies/consulting-sier-ai-companies.md): 全社の情報を最新化・増強し、三菱総合研究所(MRI)を追加
- [議事録・文字起こしAI企業一覧](topics/part16-japan-ai-companies/meeting-minutes-ai-companies-japan.md): 既存8社の料金・最新動向の節を最新化・増強
- [主要AIチャットツールのエージェント機能・スケジュールタスク比較(ChatGPT Work/Tasks・Gemini Spark・Copilot Cowork・Claude Cowork)](topics/part03-ai-chat-tools/ai-chat-tools-agent-tasks-comparison.md): ChatGPT Tasksのイベントトリガー・Gemini SparkのGoogle AI Pro拡大・Copilot Coworkの「Automations」改称等を反映して最新化・増強
- [オープンソースAIモデルのライセンス比較(商用利用時の論点)](topics/part08-specialized-ai-tools/open-source-model-license-comparison.md): Gemma4のApache 2.0全面移行、GLM/Kimiの追加、国内モデルのライセンス状況を反映して最新化・増強

## 2026-09-06
- [外国人材紹介・技能実習/特定技能支援業界における生成AI活用事例](topics/part14-industry-cases/foreign-worker-staffing-industry-ai-use-cases.md): 新規執筆(技能実習/特定技能支援業界のAI活用マップと制度移行の最新状況)
- [アニメ・映像制作業界における生成AI活用事例](topics/part14-industry-cases/anime-video-production-industry-ai-use-cases.md): 新規執筆(中割り・背景生成・AI吹替・著作権/労働問題の論点整理)
- [電話自動応答・音声AI受付(ボイスボット)企業一覧(国内)](topics/part16-japan-ai-companies/voicebot-phone-reception-ai-companies-japan.md): 新規執筆(IVRy・ミライAI・fondesk IVR・Switch・AI Worker VoiceAgentの計5社を収録)
- [障害福祉サービス事業者における生成AI活用事例](topics/part14-industry-cases/disability-welfare-services-ai-use-cases.md): 新規執筆(就労継続支援・放課後等デイサービス・グループホーム・相談支援など障害福祉サービス事業者の生成AI活用事例)
- [ペットテック(ペット関連)AI企業一覧(国内)](topics/part16-japan-ai-companies/pettech-ai-companies-japan.md): 新規執筆(見守りデバイス・痛み検知AI・保険金査定AIの国内5社を収録)
- [フリマ・C2Cマーケットプレイス運営業界における生成AI活用事例](topics/part14-industry-cases/c2c-marketplace-platform-industry-ai-use-cases.md): 新規執筆(出品支援・検索・信頼安全・カスタマーサポートの4領域でメルカリ等の事例を整理)
- [自動車ディーラー(新車販売・アフターサービス)業界における生成AI活用事例](topics/part14-industry-cases/car-dealership-industry-ai-use-cases.md): 新規執筆(来店予約チャットボット・下取り査定AI・F&I与信AI・多言語対応など店舗の顧客対応フローに焦点)
- [通関士・貿易事務担当者における生成AI活用事例](topics/part15-job-role-cases/customs-broker-trade-operations-ai-use-cases.md): 新規執筆(HSコード・税番判定支援、通関書類AI-OCR・NACCS連携、貿易書類翻訳の活用事例)
- [製薬MR(医薬情報担当者)における生成AI活用事例](topics/part15-job-role-cases/pharma-mr-ai-use-cases.md): 新規執筆(薬機法・製薬協コード下でのMR業務における生成AI活用事例カタログ)

## 2026-09-05
- [LLMの得意・不得意と挙動の特性](topics/part02-llm-basics/llm-strengths-and-limitations.md): ナレッジカットオフの節を最新化・増強
- [リアルタイム音声API(ボイスエージェント構築)の基本](topics/part09-api-development/realtime-voice-api-basics.md): OpenAI/Google/ElevenLabsの最新モデル・料金・機能の節を最新化・増強
- [動画生成AIの基本(Sora・Runway・Luma Dream Machine・Klingなどの選び方)](topics/part08-specialized-ai-tools/video-generation-ai-basics.md): Sora API終了目前の状況・Runway Aleph 2.0/Edit Studio・Kling 3.0系ライン・Veo 3.1の4K対応・Grok Imagine等新興ツールを反映して最新化・増強
- [ChatGPTのWeb検索機能](topics/part03-ai-chat-tools/chatgpt-web-search-feature.md): 検索クエリのfan-out化・広告の選定ロジック・Atlas終了を反映して最新化・増強
- [JSONモード・Structured Outputsの基本](topics/part09-api-development/json-mode-structured-outputs.md): Anthropicパラメータ移行・OpenAI GPT-5.6・Gemini新API(Interactions API)登場を反映して最新化・増強
- [モデルの種類と選び方(マルチモーダル・パラメータ数・SLM・VLM)](topics/part02-llm-basics/model-types-and-selection-basics.md): 主要モデルの世代・料金・オープンウェイト動向を2026年9月時点に最新化・増強
- [Claude Codeの基本](topics/part11-ai-agents/claude-code-basics.md): 権限モデル(Autoモードの既定化)・料金・機能を2026年9月時点に最新化・増強
- [生成AI業界の主要プレイヤーと動向(資金調達・提携・戦略)](topics/part13-ai-trends/ai-industry-major-players-trends.md): OpenAI/AnthropicのIPO時期観・GoogleのDeepMind指揮系統刷新・100社超のAIサイバー攻撃警戒声明などを反映して最新化・増強
- [音声・音楽生成AIの基本(Suno・Udio・ElevenLabsなどの選び方)](topics/part08-specialized-ai-tools/audio-music-generation-ai-basics.md): 著作権訴訟の進展(GEMA勝訴・Sony新訴訟)とGoogle Lyria/ElevenLabs Musicの新規参入を反映し最新化・増強
- [ChatGPTのエージェント機能(旧ChatGPT Agent→ChatGPT Work)とスケジュールタスク(Tasks)](topics/part03-ai-chat-tools/chatgpt-agent-mode-feature.md): クラウドブラウザ化・ログイン機能・Atlas終了・GPT-6 Astraを反映して最新化・増強

## 2026-09-04
- [生成AIの最新モデル動向(2026年:主要モデルの進化とベンチマークの見方)](topics/part13-ai-trends/ai-model-trends-basics.md): GPT-6 Astra・Claude Fable 5.1の投入を反映して最新化・増強
- [DeepSeekの基本](topics/part03-ai-chat-tools/deepseek-basics.md): モデルラインナップ(V4 GA移行の正確な経緯・マルチモーダル実験モデル追加)と料金・規制動向の節を2026年9月時点に最新化・増強
- [画像生成AIの基本(Midjourney・Stable Diffusion・GPT Image/DALL-E 3などの選び方)](topics/part08-specialized-ai-tools/image-generation-ai-basics.md): ChatGPTのプラン再編・Adobe新ティア・Ideogram新料金を反映し、「SD4」情報の未確認である旨を明記する節を最新化・増強
- [Cursorの基本(AIコードエディタ)](topics/part08-specialized-ai-tools/cursor-basics.md): SpaceXによる買収完了・OpenAIのモデル提供終了予定・Bugbot・Self-Hosted Machinesを反映して最新化・増強
- [ChatGPTのモデル一覧と使い分け](topics/part03-ai-chat-tools/chatgpt-model-lineup.md): GPT-6 Astra発表・ロールアウト開始とo3終了を反映して最新化・増強
- [Google Geminiの基本](topics/part03-ai-chat-tools/google-gemini-basics.md): モデルラインナップ(Gemini 3.8 Flash/3.8 Flash Cyber)・Gemini 3.5 Pro/Gemini 4の状況・Gemini Notebookの利用上限を2026年9月時点に最新化
- [Claude(Anthropic)の基本](topics/part03-ai-chat-tools/claude-basics.md): モデルラインナップ(Fable 5.1/Mythos 5.1)とCoworkの内蔵ブラウザ機能を最新化・増強
- [ChatGPTのプラン比較](topics/part03-ai-chat-tools/chatgpt-plan-comparison.md): Business座席のStandard/Premium分化を最新化・増強

## 2026-09-03
- [婚活・マッチングサービス業界における生成AI活用事例](topics/part14-industry-cases/matchmaking-dating-industry-ai-use-cases.md): 新規執筆
- [司法書士・行政書士における生成AI活用事例](topics/part15-job-role-cases/judicial-administrative-scrivener-ai-use-cases.md): 新規執筆
- [AML・取引不正検知AI企業一覧](topics/part16-japan-ai-companies/aml-fraud-detection-ai-companies-japan.md): 新規執筆
- [税理士における生成AI活用事例](topics/part15-job-role-cases/tax-accountant-ai-use-cases.md): 新規執筆
- [IR・決算開示支援AI企業一覧](topics/part16-japan-ai-companies/ir-disclosure-support-ai-companies-japan.md): 新規執筆
- [大学教員・研究者における生成AI活用事例](topics/part15-job-role-cases/university-faculty-researcher-ai-use-cases.md): 新規執筆
- [AIレッドチーミングの基本](topics/part04-risk-security/ai-red-teaming-basics.md): 新規執筆(実施体制・頻度・外部ベンダー活用)
- [AIエージェントのSkills(スキル)機能とは何か](topics/part11-ai-agents/claude-skills-and-agent-skills-basics.md): 新規執筆(MCP・カスタムボットとの違い)
- [コンテキストエンジニアリングとは何か](topics/part02-llm-basics/context-engineering-basics.md): 新規執筆(コンテキストウィンドウに何を入れるかを設計する実務)
- [AIエージェントの可観測性・トレーシングの基本](topics/part09-api-development/agent-observability-and-tracing-basics.md): 新規執筆(LangSmith・Langfuse等の比較と選び方)

## 2026-09-02
- [中古車販売・オークション業界における生成AI活用事例](topics/part14-industry-cases/used-car-sales-auction-industry-ai-use-cases.md): 新規執筆(AI画像査定・相場分析・仕入れ価格予測・輸出書類処理の活用事例)
- [不動産管理(プロパティマネジメント)担当者における生成AI活用事例](topics/part15-job-role-cases/property-management-ai-use-cases.md): 新規執筆(入居者対応・滞納督促・空室対策・修繕見積比較・重説チェックの活用事例)
- [電力需給最適化・エネルギーAI企業一覧(国内)](topics/part16-japan-ai-companies/energy-grid-demand-optimization-ai-companies-japan.md): 新規執筆(TRENDE・Looop・デジタルグリッド・アイ・グリッド・ソリューションズ・Shizen Connect・エナリス・Yanekaraの7社を収録)
- [スーパーマーケット業界における生成AI活用事例](topics/part14-industry-cases/supermarket-industry-ai-use-cases.md): 新規執筆(生鮮食品の需要予測・自動発注、ダイナミックプライシング、セルフレジ不正検知、チラシ自動生成の活用事例)
- [労務・給与担当者における生成AI活用事例](topics/part15-job-role-cases/payroll-labor-administration-staff-ai-use-cases.md): 新規執筆(給与計算チェック・年末調整・勤怠異常検知・社会保険手続き案内・社内規程Q&Aの活用事例)

## 2026-09-01
- [オンライン診療・遠隔医療プラットフォームAI企業一覧](topics/part16-japan-ai-companies/telemedicine-ai-companies-japan.md): 新規執筆(MICIN・メドレー・ファストドクター・カラダメディカ・CROSS SYNCの5社を収録)
- [人材紹介エージェント(キャリアアドバイザー)における生成AI活用事例](topics/part15-job-role-cases/recruiting-agent-career-advisor-ai-use-cases.md): 新規執筆(RA/CA個人の業務フェーズ別のAI活用マップ・MENDAN等の専業ツール・プロンプト例・職業安定法/個人情報上の留意点を整理)
- [ファッション・アパレルAI企業一覧(需要予測・バーチャル試着)](topics/part16-japan-ai-companies/fashion-apparel-ai-companies-japan.md): 新規執筆(データグリッド・Bodygram Japan・SENSY・VRC・ワンダフルフライの5社を収録)
- [産業用ロボット・FA(ファクトリーオートメーション)メーカーにおける生成AI活用事例](topics/part14-industry-cases/industrial-robotics-fa-ai-use-cases.md): 新規執筆(ファナック×Google/AWS・安川電機×Google DeepMind・三菱電機Maisart等、自然言語操作・ティーチング高速化・予知保全の活用事例)
- [太陽光発電・再生可能エネルギー事業における生成AI活用事例](topics/part14-industry-cases/solar-renewable-energy-ai-use-cases.md): 新規執筆(発電量予測・O&M異常検知・FIT/FIP収益最適化の活用事例)
- [AIアバター・バーチャルヒューマン企業一覧(国内)](topics/part16-japan-ai-companies/ai-avatar-virtual-human-companies-japan.md): 新規執筆(AVITA・ティファナ・ドットコム・AIdeaLab・Sally・JetB・ソフトバンクロボティクスの6社を収録)

## 2026-08-31
- [生成AIの電力消費・データセンター投資とエネルギー動向(2026年時点)](topics/part13-ai-trends/ai-energy-and-datacenter-trends.md): 新規執筆(ハイパースケーラーのcapex・原子力/ガス電力調達・電力ボトルネックとレート制限への影響を整理)
- [Azure OpenAI Service・Amazon Bedrock経由でのLLM API利用の基本(直接契約との違い)](topics/part09-api-development/enterprise-cloud-llm-api-basics.md): 新規執筆(クラウド経由のLLM API利用と直接契約の違い)
- [生成AIによる翻訳・多言語化の実務活用](topics/part12-business-practice/ai-translation-and-localization-for-business.md): 新規執筆(汎用LLMとDeepL・Google翻訳の使い分け、用語集・スタイルガイドをプロンプトに組み込む運用)
- [生成AIと個人情報保護法の実務 ― 顧客情報を入力してよいか、匿名加工・仮名加工の考え方](topics/part04-risk-security/personal-data-protection-risks-in-generative-ai.md): 新規執筆(個人情報保護法の観点から顧客情報の入力可否・匿名加工/仮名加工の使い分けを整理)

## 2026-08-30
- [理学療法士・作業療法士(リハビリ専門職)における生成AI活用事例](topics/part15-job-role-cases/pt-ot-rehabilitation-therapist-ai-use-cases.md): 新規執筆(リハビリ記録・AI歩行分析アプリ・自主トレ指導箋作成・多職種連携文書の活用事例)
- [害虫駆除・特殊清掃業界における生成AI活用事例](topics/part14-industry-cases/pest-control-specialty-cleaning-industry-ai-use-cases.md): 新規執筆(見積もり自動化・害虫画像診断・作業報告書生成・発生予測の活用事例)
- [コンビニエンスストア業界における生成AI活用事例](topics/part14-industry-cases/convenience-store-industry-ai-use-cases.md): 新規執筆(単品管理・発注AI、売場分析・省人化、本部業務、多言語対応の活用事例)
- [ホームセンター(DIY小売)業界における生成AI活用事例](topics/part14-industry-cases/home-center-diy-retail-ai-use-cases.md): 新規執筆(カインズの発注自動化・DCMのDアドバイザー・画像生成AIによるインテリア提案などの活用事例)
- [社会保険労務士(社労士)における生成AI活用事例](topics/part15-job-role-cases/labor-social-security-consultant-ai-use-cases.md): 新規執筆(就業規則ドラフト・給与計算/手続き書類チェック・労務相談一次対応・助成金リサーチの活用事例と独占業務の線引き)
- [スマートファクトリー・産業用IoT AI企業一覧](topics/part16-japan-ai-companies/smart-factory-industrial-iot-ai-companies-japan.md): 新規執筆(日立製作所・ファナック・三菱電機・i Smart Technologies・NTTドコモビジネス・オプティムの6社を収録)
- [自動車整備・鈑金業界における生成AI活用事例](topics/part14-industry-cases/auto-repair-bodyshop-industry-ai-use-cases.md): 新規執筆(故障診断支援・AI鈑金見積もり・整備マニュアル検索・顧客説明文生成・部品在庫最適化・技術伝承の活用事例)
- [語学学校業界における生成AI活用事例](topics/part14-industry-cases/language-school-industry-ai-use-cases.md): 新規執筆(AI英会話アプリとの競合/併用・発音評価AI・復習支援・資格試験対策の活用事例)
- [倉庫自動化・物流ロボットAI企業一覧](topics/part16-japan-ai-companies/warehouse-robotics-logistics-automation-ai-companies-japan.md): 新規執筆(ラピュタロボティクス・Mujin・LexxPluss・プラスオートメーション・Preferred Robotics・TELEXISTENCE・京セラコミュニケーションシステムの7社を収録)
- [eKYC・本人確認AI企業一覧](topics/part16-japan-ai-companies/ekyc-identity-verification-ai-companies-japan.md): 新規執筆(TRUSTDOCK・Liquid・ポラリファイ・NEC・xID・ネクスウェイ・ショーケースの7社を収録)

## 2026-08-28
- [フードデリバリー・宅配代行業界における生成AI活用事例](topics/part14-industry-cases/food-delivery-industry-ai-use-cases.md): 新規執筆(配達員ルート最適化・需要予測・注文トラブル対応チャットボット等の活用事例)
- [ケアマネジャー(介護支援専門員)における生成AI活用事例](topics/part15-job-role-cases/care-manager-ai-use-cases.md): 新規執筆(ケアプラン作成支援・モニタリング記録の音声入力・給付管理業務効率化の活用事例)
- [造園・エクステリア業界における生成AI活用事例](topics/part14-industry-cases/landscaping-exterior-industry-ai-use-cases.md): 新規執筆(造園・エクステリア業界における画像生成AIでの外構デザイン提案・見積作成・技能伝承等の活用事例)
- [画像・PDFの読み取り活用(Vision入力)の基本](topics/part07-data-analysis/vision-input-basics.md): 各ツールの添付枚数・サイズ上限と料金プランの節を最新化
- [議事録・文字起こしAIの基本(Notta・Rimo・tl;dv等)](topics/part08-specialized-ai-tools/meeting-minutes-ai-basics.md): 料金プラン(tl;dv・Fireflies.ai)とTeams Copilot/Google Meet/Zoom AI Companionの機能・言語対応の節を最新化
- [測量・ドローン点検業界における生成AI活用事例](topics/part14-industry-cases/surveying-drone-inspection-industry-ai-use-cases.md): 新規執筆(ドローン画像解析による橋梁・道路・太陽光パネル点検、点群データの3Dモデル化・報告書自動生成の活用事例)
- [栄養士・調理師における生成AI活用事例](topics/part15-job-role-cases/dietitian-cook-ai-use-cases.md): 新規執筆(献立作成・栄養計算自動化・アレルギー対応チェック・栄養指導資料作成の活用事例)
- [生成AI利用コストの管理・予算配分](topics/part12-business-practice/ai-cost-management-and-budgeting.md): ChatGPT Business Premiumシート新設・Claude Teamシート下限緩和・FinOps for AI最新統計を反映して最新化
- [社会インフラ点検・保守AI企業一覧](topics/part16-japan-ai-companies/infrastructure-inspection-ai-companies-japan.md): 新規執筆(BIPROGY・応用地質・パスコ・NTT e-Drone Technology・Fracta Japan・PAL構造の6社を収録)
- [医療画像診断支援AI企業一覧](topics/part16-japan-ai-companies/medical-imaging-diagnosis-ai-companies-japan.md): 新規執筆(エルピクセル・AIメディカルサービス・メドメイン・富士フイルム・キヤノンメディカルシステムズ・エムスリーAIの6社を収録)

## 2026-08-27
- [モビリティ・自動運転AI企業一覧](topics/part16-japan-ai-companies/mobility-autonomous-driving-ai-companies-japan.md): 新規執筆(ティアフォー・Turing・T2・日産自動車・トヨタ自動車/ウーブン・バイ・トヨタ・本田技研工業/ソニー・ホンダモビリティの6社を収録)
- [広告代理店業界における生成AI活用事例](topics/part14-industry-cases/advertising-agency-industry-ai-use-cases.md): 新規執筆(電通AI For Growth 3.0・博報堂DY生活者発想プラットフォーム・ADKトラポケ等、代理店の提案・メディアバイイング・効果測定の活用事例)
- [獣医師における生成AI活用事例](topics/part15-job-role-cases/veterinarian-ai-use-cases.md): 新規執筆(投与量計算・鑑別診断の壁打ち・文献検索・飼い主説明準備など臨床現場での使い分け)
- [決済・フィンテックAI企業一覧](topics/part16-japan-ai-companies/payment-fintech-ai-companies-japan.md): 新規執筆(GMOペイメントゲートウェイ・セカンドサイトアナリティカ・UPSIDER・Paidy・Smartpay・メルペイ・Finatextの7社を収録)
- [データアノテーション・ラベリングAI企業一覧](topics/part16-japan-ai-companies/data-labeling-annotation-ai-companies-japan.md): 新規執筆(FastLabel・ブライセン・データ・タング・Nextremer・ヒューマンサイエンス・LTSグループの6社を収録)
- [証券・資産運用業界における生成AI活用事例](topics/part14-industry-cases/asset-management-securities-industry-ai-use-cases.md): 新規執筆(リサーチ支援・運用提案書ドラフト・ロボアドバイザーの生成AI化・営業コンプライアンス監視・バックオフィス事務の活用事例)
- [サイバーセキュリティ業界における生成AI活用事例](topics/part14-industry-cases/cybersecurity-industry-ai-use-cases.md): 新規執筆(AI SOC・LLMフィッシング検知・AIペネトレーションテスト自動化・攻撃側のAI悪用という業界動向の整理)
- [大学・高等教育機関における生成AI活用事例](topics/part14-industry-cases/higher-education-industry-ai-use-cases.md): 新規執筆(研究支援・学生支援チャットボット・学術的誠実性・入試でのAI取り扱い・AIリテラシー教育必修化の事例整理)

## 2026-08-26
- [医療機器製造業における生成AI活用事例](topics/part14-industry-cases/medical-device-manufacturing-ai-use-cases.md): 新規執筆(薬事申請・ISO13485/QMS文書管理・添付文書多言語化・PMS・外観検査の活用事例)
- [臨床開発・治験担当者(CRA・CRC)における生成AI活用事例](topics/part15-job-role-cases/clinical-trial-cra-crc-ai-use-cases.md): 新規執筆(CRA・CRCの業務フェーズ別活用マップ、CSR自動作成AI・RBM・DCTの事例)
- [公認会計士・監査法人職員における生成AI活用事例](topics/part15-job-role-cases/cpa-external-auditor-ai-use-cases.md): 新規執筆(外部監査における生成AI活用と独立性・自己レビューの論点整理)
- [銀行員(窓口・融資担当)における生成AI活用事例](topics/part15-job-role-cases/bank-teller-loan-officer-ai-use-cases.md): 新規執筆(窓口・融資担当の業務フェーズ別活用事例)
- [気象・防災AI企業一覧](topics/part16-japan-ai-companies/weather-disaster-prevention-ai-companies-japan.md): 新規執筆(Spectee・ウェザーニューズ・JX通信社・建設技術研究所・応用地質・日本工営・日本気象株式会社の7社を収録)
- [人事評価・タレントマネジメントAI企業一覧](topics/part16-japan-ai-companies/talent-management-ai-companies-japan.md): 新規執筆(カオナビ・タレントパレット・あしたのチーム・Wevox・モチベーションクラウド・KAKEAIの6社を収録)
- [カーボンニュートラル・ESG(GHG算定・報告)AI企業一覧](topics/part16-japan-ai-companies/carbon-esg-reporting-ai-companies-japan.md): 新規執筆(アスエネ・ゼロボード・e-dash・booost technologies・サステナブル・ラボ・シェルパ・アンド・カンパニー・ウイングアーク1stの7社を収録)
- [上下水道(水道インフラ)業界における生成AI活用事例](topics/part14-industry-cases/water-utility-industry-ai-use-cases.md): 新規執筆(漏水検知・管路劣化予測・浄水場運転支援・スマートメーター・顧客対応・広域化における活用事例)

## 2026-08-25
- [IT運用監視(AIOps)AI企業一覧](topics/part16-japan-ai-companies/aiops-it-operations-ai-companies-japan.md): 新規執筆(はてな・NRI・ヘッドウォータース・インフォメーション・ディベロプメント・NTTデータグループの5社を収録)
- [テーマパーク・レジャー施設業界における生成AI活用事例](topics/part14-industry-cases/theme-park-leisure-facility-ai-use-cases.md): 新規執筆(混雑予測・多言語チャットボット・周遊プラン提案・ダイナミックプライシング・スタッフマニュアル生成・SNSプロモーションの活用事例)
- [歯科業界における生成AI活用事例](topics/part14-industry-cases/dental-industry-ai-use-cases.md): 新規執筆(電子カルテ・SOAP作成支援、予約・リコール自動化、レセプトAIチェック、患者向け説明資料、口腔内画像・レントゲン診断支援、多言語対応、歯科技工所連携の7領域を整理)
- [決済・フィンテック業界における生成AI活用事例](topics/part14-industry-cases/payment-fintech-industry-ai-use-cases.md): 新規執筆(決済代行・BNPL・送金特化の不正検知・チャージバック・KYC・カスタマーサポート事例)
- [イベント・展示会業界における生成AI活用事例](topics/part14-industry-cases/event-exhibition-industry-ai-use-cases.md): 新規執筆(出展社向け提案資料生成・来場者チャットボット・動線分析・SNS告知・名刺リード要約とフォローメール・ブースデザイン生成の活用事例)
- [与信審査・融資AI企業一覧](topics/part16-japan-ai-companies/credit-screening-lending-ai-companies-japan.md): 新規執筆(マネーフォワード、フリーファイナンスラボ、H.I.F.、MILIZE、LINE Credit、アライズイノベーションの6社を収録)
- [カスタマーサクセス(CS)AI企業一覧](topics/part16-japan-ai-companies/customer-success-ai-companies-japan.md): 新規執筆(ユニリタ/Growwwing、HiCustomer、KiZUKAI、STANDS/Onboarding、クラウドサーカス/Fullstarの5社を収録)
- [医療事務・クリニック受付職における生成AI活用事例](topics/part15-job-role-cases/medical-office-clerk-ai-use-cases.md): 新規執筆(予約受付・電話対応、問診票要約、レセプト作成支援、多言語案内、保険資格確認の活用事例)
- [倉庫管理・在庫管理担当者における生成AI活用事例](topics/part15-job-role-cases/warehouse-inventory-manager-ai-use-cases.md): 新規執筆(需要予測・発注点算出、棚卸差異分析、欠品/過剰在庫アラートの要約、多言語作業手順書生成の活用事例)
- [SRE・インフラエンジニアにおける生成AI活用事例](topics/part15-job-role-cases/sre-infrastructure-engineer-ai-use-cases.md): 新規執筆(インシデント対応・IaC生成・AIOps連携の活用事例)

## 2026-08-24
- [パチンコ・アミューズメント業界における生成AI活用事例](topics/part14-industry-cases/amusement-pachinko-industry-ai-use-cases.md): 新規執筆(稼働予測・出玉データ分析・会員AIレコメンド・プライズ在庫最適化と、風営法・広告ガイドラインの規制論点を整理)
- [リフォーム・リノベーション業界における生成AI活用事例](topics/part14-industry-cases/home-renovation-remodeling-ai-use-cases.md): 新規執筆(AIパース生成・劣化診断・見積書自動化・補助金適合診断・職人スケジュール調整・施主向けチャットボット・契約書チェックの活用事例)
- [記者・編集者における生成AI活用事例](topics/part15-job-role-cases/journalist-editor-ai-use-cases.md): 新規執筆(取材メモの文字起こし・記事構成案生成・ファクトチェック補助・校正校閲の活用事例)
- [フードテックAI企業一覧(国内)](topics/part16-japan-ai-companies/foodtech-ai-companies-japan.md): 新規執筆(NEC・トライエッティング・ブレインパッド・Laboro.AI・AI CROSSの5社を収録)
- [介護職員における生成AI活用事例](topics/part15-job-role-cases/caregiver-eldercare-worker-ai-use-cases.md): 新規執筆(音声入力による介護記録・申し送り要約・家族向け報告・見守りセンサー連携・夜勤シフトの活用事例)
- [薬剤師における生成AI活用事例](topics/part15-job-role-cases/pharmacist-ai-use-cases.md): 新規執筆(薬歴記録・疑義照会・医薬品情報検索・患者説明の平易化/多言語化・在庫予測の活用事例)
- [不動産営業(仲介・売買)における生成AI活用事例](topics/part15-job-role-cases/real-estate-agent-ai-use-cases.md): 新規執筆(業務フェーズ別のAI活用マップと、重要事項説明はAI代行不可などの職種特有の注意点を整理)
- [ゲーム開発支援AI企業一覧(国内)](topics/part16-japan-ai-companies/game-development-ai-companies-japan.md): 新規執筆(モリカトロン・AIQVE ONE・monoAI technology・Spellbrush Japan・Cygames AI Studioの5社を収録)
- [創薬AI企業一覧(国内)](topics/part16-japan-ai-companies/drug-discovery-ai-companies-japan.md): 新規執筆(Preferred Networks・Elix・MOLCURE・エクサウィザーズ・FRONTEOの5社を収録)
- [保険営業(生命保険・損害保険)における生成AI活用事例](topics/part15-job-role-cases/insurance-agent-ai-use-cases.md): 新規執筆(ヒアリング・提案書・告知書確認・既契約者フォロー・保険金請求・募集文書コンプライアンスの活用事例)

## 2026-08-23
- [レンタル・リース業界における生成AI活用事例](topics/part14-industry-cases/rental-leasing-industry-ai-use-cases.md): 新規執筆(需要予測AI・AIチャットボット・見積書処理AI・危険運転検知AI・スタイリングAIの活用事例)
- [化粧品業界における生成AI活用事例](topics/part14-industry-cases/cosmetics-industry-ai-use-cases.md): 新規執筆(資生堂・花王・ポーラ等の処方開発AI、パーソナライズ肌診断、需要予測AIエージェント等の活用事例)
- [建築士・設計士における生成AI活用事例](topics/part15-job-role-cases/architect-ai-use-cases.md): 新規執筆(コンセプトパース・BIM連携レンダリング・確認申請事前チェック・施主提案の活用事例)
- [RPA・AI-OCR企業一覧(国内)](topics/part16-japan-ai-companies/rpa-ai-ocr-companies-japan.md): 新規執筆(AI inside、NTTアドバンステクノロジ(WinActor)、オープン(BizRobo!)、Cogent Labs、キヤノンマーケティングジャパン、UiPathの6社を収録)
- [家具・インテリア業界における生成AI活用事例](topics/part14-industry-cases/furniture-interior-industry-ai-use-cases.md): 新規執筆(IKEA Kreativ・ニトリ×燈の部屋シミュレーション・Wayfair Decorify・ミサワホームInterior Makerの活用事例整理)
- [スポーツ・フィットネス業界向けAI企業一覧(国内)](topics/part16-japan-ai-companies/sports-fitness-ai-companies-japan.md): 新規執筆(ユーフォリア・ライブリッツ・asken・hacomono・Sportip・MY TRAINERの6社を収録)
- [金融アドバイザー・FP(ファイナンシャルプランナー)における生成AI活用事例](topics/part15-job-role-cases/financial-advisor-ai-use-cases.md): 新規執筆(資産配分提案書・ライフプランシミュレーション説明文のドラフト作成と、断定的判断の提供禁止・適合性の原則など規制リスクの整理)
- [研究開発・特許調査AI企業一覧(国内)](topics/part16-japan-ai-companies/rd-patent-research-ai-companies-japan.md): 新規執筆(AI Samurai・リーガルテック株式会社(Tokkyo.Ai)・FRONTEO・Elix・Preferred Computational Chemistry・MOLCUREの6社を収録)
- [鉱業・資源開発における生成AI活用事例](topics/part14-industry-cases/mining-resource-industry-ai-use-cases.md): 新規執筆(資源探査AI・自律運搬・商社の資源先物AI・社内知識エージェントの活用事例)
- [医師における生成AI活用事例](topics/part15-job-role-cases/physician-ai-use-cases.md): 新規執筆(音声入力によるSOAPカルテ下書き・AI問診・文献検索・患者説明文書の活用事例)

## 2026-08-22
- [日本における生成AI動向(採用状況・主要プレイヤー・政策)](topics/part13-ai-trends/japan-generative-ai-landscape.md): 政策動向・企業導入率・主要プレイヤーの節を最新化・増強
- [調剤薬局・ドラッグストア業界における生成AI活用事例](topics/part14-industry-cases/pharmacy-drugstore-industry-ai-use-cases.md): 新規執筆(薬歴記録支援・OTC接客・在庫発注最適化・電子処方箋連携の活用事例)
- [Chain-of-Thought(CoT)プロンプティング](topics/part05-prompt-engineering/chain-of-thought-prompting.md): ◯◯の節を最新化・増強
- [Meta AIの基本](topics/part03-ai-chat-tools/meta-ai-basics.md): 新規執筆(WhatsApp/Instagram/Facebook/Messenger連携とMuse Spark移行、データ利用方針の要点)
- [ローカルLLMの基本(自社PC・サーバーで動かす生成AI)](topics/part08-specialized-ai-tools/local-llm-basics.md): Ollama/LM Studioの最新版・Meta「Muse Glimmer」の登場・ハードウェア選定目安の節を最新化・増強
- [Transformer・Attention機構とスケーリング則の基本](topics/part02-llm-basics/transformer-attention-and-scaling-laws.md): MoE・Mamba/SSMハイブリッド構成の主流化(Qwen3.8-Max・Mamba-3等)の節を最新化・増強
- [旅行・観光業界向けAI企業一覧(国内)](topics/part16-japan-ai-companies/travel-tourism-ai-companies-japan.md): 新規執筆(tripla・ビースポーク・メトロエンジン・AVA Intelligence・ナビタイムジャパン・Kotozna・楽天グループの7社を収録)
- [エージェント開発フレームワークの基本(OpenAI Agents SDK・Claude Agent SDK・LangGraph等)](topics/part09-api-development/agent-development-framework-basics.md): 新規執筆(OpenAI Agents SDK・Claude Agent SDK・LangGraph・Google ADK・Microsoft Agent Framework・CrewAIの比較)
- [ベクトルデータベースの基本(Embeddingとの関係)](topics/part07-data-analysis/vector-database-basics.md): 主要製品の料金・ハイブリッド検索のRRF既定値・Embeddingモデルの新版を最新化・増強
- [ハルシネーションとは何か・対策](topics/part04-risk-security/hallucination-and-countermeasures.md): Vectara定番リーダーボードの最新値・GPT-5.6の評価手法・2026年8月の法的トラブル事例とEUの無過失責任規制の節を最新化・増強

## 2026-08-21
- [クリーニング業界における生成AI活用事例](topics/part14-industry-cases/dry-cleaning-industry-ai-use-cases.md): 新規執筆(画像認識AIによるシミ・汚れ判定、宅配クリーニングのチャットボット受付、需要予測・配送ルート最適化の活用事例)
- [官公庁・自治体向けGovTech AI企業一覧(国内)](topics/part16-japan-ai-companies/govtech-ai-companies-japan.md): 新規執筆(グラファー・トラストバンク・Polimill・内田洋行・NEC・富士通Japan・JAPAN AIの7社を収録)
- [訪問看護・在宅医療における生成AI活用事例](topics/part14-industry-cases/home-nursing-care-ai-use-cases.md): 新規執筆(訪問記録・看護サマリー音声入力、多職種連携、訪問ルート最適化、状態変化予測、家族向け説明資料生成の活用事例)
- [音声合成・音声認識AI企業一覧(国内)](topics/part16-japan-ai-companies/voice-synthesis-recognition-ai-companies-japan.md): 新規執筆(エーアイ・CoeFont・テクノスピーチ・ReadSpeaker Japan(旧HOYA VoiceText)・NTTテクノクロス・Human Dataware Labの6社を収録)
- [学習塾・予備校における生成AI活用事例](topics/part14-industry-cases/cram-school-tutoring-industry-ai-use-cases.md): 新規執筆(AI個別指導・志望校判定・保護者面談資料生成・講師向け教材支援・生徒募集マーケティングの活用事例)
- [引越し業界における生成AI活用事例](topics/part14-industry-cases/moving-relocation-industry-ai-use-cases.md): 新規執筆(AI見積もり・LINEチャットボット・需要予測・AIマッチング・LLMO対策の活用事例)
- [看護師・医療従事者における生成AI活用事例](topics/part15-job-role-cases/nurse-medical-staff-ai-use-cases.md): 新規執筆(音声入力による看護記録・申し送り、患者説明資料のやさしい日本語化、外国人患者対応、シフト調整、院内研修Q&A化の活用事例)
- [農業テック(アグリテック)AI企業一覧(国内)](topics/part16-japan-ai-companies/agritech-ai-companies-japan.md): 新規執筆(サグリ・inaho・AGRIST・ベジタリア・ルートレック・ネットワークス・ファームノート・オプティムの7社を収録)

## 2026-08-20
- [主要AIチャットツールのプラン・料金・モデル横断比較(ChatGPT/Gemini/Claude/Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-plan-model-comparison.md): GPT-5.6 Sol統合・Claude Opus 5・Gemini 3.7 Flash・Copilotバンドル恒久化を反映して最新化・増強
- [医療・ヘルスケアにおける生成AI活用事例](topics/part14-industry-cases/healthcare-ai-use-cases.md): 患者向け説明の節にChatGPT Healthを追加、OPTiM AIホスピタル・Insilico Medicineの新機能を反映、改正個人情報保護法を踏まえて規制動向の節を最新化・増強
- [Gem(Geminiのカスタムボット機能)の基本](topics/part06-custom-ai/gemini-gem-feature.md): Gem終了報道・Opal版Gem・料金プラン再編の節を最新化・増強
- [n8nの基本](topics/part10-nocode-lowcode/n8n-basics.md): 公式MCPサーバー機能(AIにワークフローを作らせる仕組み)の節を最新化・増強
- [生成AIによるBPR(業務プロセス再構築)](topics/part12-business-practice/generative-ai-bpr.md): エージェント型AIの普及実態とプロセスマイニングとの融合の節を最新化・増強
- [AIプロジェクトの進め方と評価指標の基礎](topics/part01-ai-basics/ai-project-and-evaluation-basics.md): AIエージェントの評価軸(タスク成功率・トラジェクトリ評価)とLLM-as-a-Judgeの2026年実務ポイントを最新化・増強
- [GenSparkの基本](topics/part08-specialized-ai-tools/genspark-basics.md): GenOffice(無料オープンソース版デスクトップオフィス)を反映して最新化・増強
- [Difyワークフローの基本](topics/part10-nocode-lowcode/dify-workflow-basics.md): MCP対応・キャンバスUX改善・料金プラン上限値の節を最新化・増強
- [Function Calling(Tool Calling)の基本](topics/part09-api-development/function-calling-basics.md): 組み込みツールとの違い・Assistants API廃止直前情報・Anthropicの大規模エージェント向け拡張を反映して最新化・増強
- [プロンプトにおけるMarkdown活用](topics/part05-prompt-engineering/prompt-markdown-structuring.md): OpenAI系(GPT-5.1・GPT-5.2)の出力Markdown既定動作の変化を反映して最新化・増強

## 2026-08-19
- [Microsoft Copilotの基本](topics/part03-ai-chat-tools/microsoft-copilot-basics.md): 個人・法人Copilotアプリ統合、Cowork(GA)、GPT-5.6化を反映して最新化
- [知財・特許担当者における生成AI活用事例](topics/part15-job-role-cases/ip-patent-ai-use-cases.md): 新規執筆(発明発掘・先行技術調査/FTO・クレーム/明細書ドラフト・拒絶理由通知対応・商標調査・IPランドスケープの活用事例)
- [Grok(xAI)の基本](topics/part03-ai-chat-tools/grok-basics.md): モデル世代交代(Grok 4.6)・Cursor買収完了・利用上限の週次共有枠化を反映して最新化
- [Perplexityの基本](topics/part08-specialized-ai-tools/perplexity-basics.md): モデル・Perplexity Computer・Comet Plus・料金・セキュリティ(PleaseFix/PerplexedComet)を最新化
- [Claude(Anthropic)の「プロジェクト」機能の基本](topics/part06-custom-ai/claude-projects-basics.md): Opus 5の登場とCowork統合を反映して最新化
- [IT・情報通信における生成AI活用事例](topics/part14-industry-cases/it-telecom-ai-use-cases.md): NTTデータ「AIネイティブ開発」(人月型契約の見直し)とDeutsche Telekom・Bharti Airtelなど海外キャリアの自律型ネットワーク運用事例を追加し最新化
- [税理士・社労士向けAI SaaS企業一覧](topics/part16-japan-ai-companies/tax-labor-consultant-ai-companies-japan.md): 新規執筆(TKC・freee・ミロク情報サービス・日本デジタル研究所・OBC・エムケイシステムの6社を収録)
- [プロンプトインジェクションとは何か(仕組みと対策)](topics/part04-risk-security/prompt-injection-basics.md): 新型攻撃ADI(Agent Data Injection)・裁判所での隠しプロンプト事例・Claude Chrome拡張機能の脆弱性再発・ChatGPT Atlas終了後の状況を反映して最新化
- [ストリーミング応答(Streaming)の基本](topics/part09-api-development/streaming-api-basics.md): 新規執筆(SSEベースの逐次応答の仕組み、OpenAI/Anthropic/Geminiの実装比較、JSONモード・Function Calling・Batch APIとの使い分け)
- [生成AIの発展の歴史](topics/part01-ai-basics/ai-history-and-evolution.md): 中国発オープンウェイトモデルの追い上げ(Kimi K3・DeepSeek V4)を反映して最新化

## 2026-08-18
- [石油製品・LPガス販売業界における生成AI活用事例](topics/part14-industry-cases/petroleum-lpgas-retail-ai-use-cases.md): 新規執筆(LPガス配送最適化・AI給油監視解禁・タンクローリー配車AI化の活用事例)
- [旅客輸送(バス・タクシー・ライドシェア)業界における生成AI活用事例](topics/part14-industry-cases/passenger-transport-ai-use-cases.md): 新規執筆(タクシー配車AI・AIオンデマンドバス・自動運転レベル4実証の活用事例)
- [飲食店経営支援AI企業一覧](topics/part16-japan-ai-companies/restaurant-management-ai-companies-japan.md): 新規執筆(ジャストプランニング・EBILAB・ダイニー・トレタ・TableCheck・AI Shift・シフオプの7社を収録)
- [保険(インシュアテック)AI企業一覧](topics/part16-japan-ai-companies/insurance-insurtech-ai-companies-japan.md): 新規執筆(justInCase Technologies・hokan・Tractable・Shift Technology・損保ジャパン・第一生命の6社を収録)
- [教員・保育士における生成AI活用事例](topics/part15-job-role-cases/teacher-childcare-worker-ai-use-cases.md): 新規執筆(授業準備・採点・所見・保育日誌・連絡帳の活用事例)
- [ドライバー・配送スタッフにおける生成AI活用事例](topics/part15-job-role-cases/driver-delivery-staff-ai-use-cases.md): 新規執筆(音声入力日報・多言語対応・ギグワーカーのAIマッチング・2024年問題の活用事例)
- [ビル管理・ファシリティマネジメント業界における生成AI活用事例](topics/part14-industry-cases/facility-management-ai-use-cases.md): 新規執筆(設備予知保全・点検・スマートビルOS・入居者対応・省エネ・清掃の活用事例)
- [リユース・二次流通業界における生成AI活用事例](topics/part14-industry-cases/secondhand-resale-industry-ai-use-cases.md): 新規執筆(真贋判定AI・AI査定・状態グレーディング・不正検知の活用事例と古物営業法の論点)
- [製造・建設現場の作業員・現場監督における生成AI活用事例](topics/part15-job-role-cases/frontline-worker-supervisor-ai-use-cases.md): 新規執筆(KY活動・多言語作業指示・音声入力日報・設備点検・ヒヤリハット報告の活用事例)
- [ブラウザ操作型AIエージェントの基本(Perplexity Comet・OpenAI Atlas等)](topics/part11-ai-agents/browser-agent-basics.md): 新規執筆(Comet・Atlas終了・Edge・Chrome・Dia・Opera Neonの比較とプロンプトインジェクションのリスク)

## 2026-08-17
- [鉄鋼・金属加工業における生成AI活用事例](topics/part14-industry-cases/steel-metal-processing-ai-use-cases.md): 新規執筆(技能伝承チャットボット・コーディング支援AI・マテリアルズインフォマティクスの事例整理)
- [造船業における生成AI活用事例](topics/part14-industry-cases/shipbuilding-industry-ai-use-cases.md): 新規執筆(設計エージェント・技能伝承AI・多言語マニュアル生成の事例整理)
- [小売・EC特化AI企業一覧(国内)](topics/part16-japan-ai-companies/retail-ec-ai-companies-japan.md): 新規執筆(シルバーエッグ・テクノロジー、Sprocket、プレイド、SUPER STUDIO、楽天、ソニーネットワークコミュニケーションズの6社を収録)
- [データ分析・BI AI企業一覧(国内)](topics/part16-japan-ai-companies/data-analytics-bi-ai-companies-japan.md): 新規執筆(ウイングアーク1st・エクサウィザーズ・Sansan・HEROZ・FRONTEO・Nintの6社を収録)
- [画像・動画生成AI企業一覧(国内)](topics/part16-japan-ai-companies/image-video-generation-ai-companies-japan.md): 新規執筆(AI Picasso・データグリッド・Aww・サイバーエージェント極予測AI・NectAIの5社を収録)

## 2026-08-16
- [DeepSeekの基本](topics/part03-ai-chat-tools/deepseek-basics.md): API料金の再改定(値上げ)・R2の状況・イタリア/日本の規制動向の節を最新化・増強
- [林業・水産業における生成AI活用事例](topics/part14-industry-cases/forestry-fisheries-ai-use-cases.md): 新規執筆(森林資源解析・獣害対策・木材検収と、漁場予測・養殖給餌・赤潮検知・生成AIによる漁業日誌/研修資料作成支援の事例整理)
- [フィットネス・スポーツクラブ業界における生成AI活用事例](topics/part14-industry-cases/fitness-industry-ai-use-cases.md): 新規執筆(パーソナルトレーニングメニュー生成・退会予測・フォーム分析・会員向けチャットボット等の活用事例)
- [冠婚葬祭業(結婚式・葬儀)における生成AI活用事例](topics/part14-industry-cases/wedding-funeral-industry-ai-use-cases.md): 新規執筆(結婚式のプランニング提案・招待状デザイン生成・プロフィールムービー自動編集、葬儀の生前相談チャットボット・遺影加工・AI故人対話の事例整理)
- [ChatGPTのプラン比較](topics/part03-ai-chat-tools/chatgpt-plan-comparison.md): Free・Goのテキストチャット無制限化(GPT-5.6 Luna)、ChatGPT Workの全プラン展開、Enterprise価格帯の精緻化を反映して最新化・増強
- [Human in the Loop(人間参加型)の業務設計](topics/part12-business-practice/human-in-the-loop-basics.md): EU AI Act延期の正式発効・AIエージェント評価環境の脱出事例・n8n機能更新を反映して最新化・増強
- [セキュリティ(サイバーセキュリティ)AI企業一覧](topics/part16-japan-ai-companies/security-ai-companies-japan.md): 新規執筆(脅威検知・脆弱性診断・SOC運用にAIを活用する国内6社を収録)
- [製造業向け画像検査・予知保全AI企業一覧](topics/part16-japan-ai-companies/manufacturing-inspection-ai-companies-japan.md): 新規執筆(外観検査・予知保全を提供する国内7社を収録)
- [翻訳・多言語化AI企業一覧](topics/part16-japan-ai-companies/translation-ai-companies-japan.md): 新規執筆(ロゼッタ・みらい翻訳・Mantra・Wovn Technologies・Yaraku・ソースネクストの6社を収録)
- [AI専業コンサルティングファーム一覧](topics/part16-japan-ai-companies/ai-specialized-consulting-firms-japan.md): 新規執筆(大手コンサル・SIerとは異なる国内AI専業ファーム7社を整理)

## 2026-08-15
- [ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](topics/part07-data-analysis/chatgpt-advanced-data-analysis.md): インタラクティブチャート・GPT-5.6の8月更新・ChatGPT Go価格の節を最新化・増強
- [システムプロンプトの役割と書き方](topics/part05-prompt-engineering/system-prompt-basics.md): XMLタグ構造化・few-shot例示のコツ、Gemini Gemの無料開放、Assistants API廃止直前情報を反映して最新化・増強
- [画像生成AIの基本(Midjourney・Stable Diffusion・GPT Image/DALL-E 3などの選び方)](topics/part08-specialized-ai-tools/image-generation-ai-basics.md): Midjourney V8.2・Nano Bananaファミリー再編・Imagen終了・Firefly Image Model 5・SD4の節を最新化・増強
- [Google Geminiの基本](topics/part03-ai-chat-tools/google-gemini-basics.md): モデルラインナップ(Gemini 3.6/3.7 Flash)・Gemini Sparkの提供拡大・Gemini 3.5 Pro/Gemini 4の状況を最新化・増強
- [Claude(Anthropic)の基本](topics/part03-ai-chat-tools/claude-basics.md): Claude Opus 5の登場・Sonnet 5価格恒久化・Cowork/Artifacts/Projectsの機能拡張を反映して最新化
- [生産管理・SCM(サプライチェーンマネジメント)担当における生成AI活用事例](topics/part15-job-role-cases/production-management-scm-ai-use-cases.md): AIエージェント化(Kinaxis/o9/SAP IBP/Blue Yonder)の動向を反映して最新化・増強
- [人材育成・研修(L&D)担当における生成AI活用事例](topics/part15-job-role-cases/learning-development-ai-use-cases.md): AIロープレのマルチモーダル解析化・国内新規参入とLMSのスキルギャップ分析AIの節を最新化・増強
- [製薬業界における生成AI活用事例](topics/part14-industry-cases/pharmaceutical-industry-ai-use-cases.md): 創薬提携・規制動向・ファーマコビジランスの節を最新化・増強
- [NPO・非営利団体における生成AI活用事例](topics/part14-industry-cases/npo-nonprofit-ai-use-cases.md): 非営利団体向け割引プログラム(Claude for Nonprofits・OpenAI for Nonprofits等)と災害支援(令和8年熊本地震)の事例を最新化・増強
- [海運・港湾業界における生成AI活用事例](topics/part14-industry-cases/maritime-shipping-ai-use-cases.md): 日本3社(商船三井・日本郵船・川崎汽船)の実運用事例、自動運航船(MEGURI2040)、船級協会AI(DNV RuleAgent)の節を追加して最新化・増強

## 2026-08-14
- [ChatGPTのモデル一覧と使い分け](topics/part03-ai-chat-tools/chatgpt-model-lineup.md): モデル選択がスライダー型に変わったこと(GPT-5.6 Sol統合・GPT-5.6 Luna既定化)を反映して最新化・増強
- [生成AIの最新モデル動向(2026年:主要モデルの進化とベンチマークの見方)](topics/part13-ai-trends/ai-model-trends-basics.md): 主要モデルの系譜・価格・ベンチマーク動向を最新化・増強
- [Cursorの基本(AIコードエディタ)](topics/part08-specialized-ai-tools/cursor-basics.md): モデル世代交代(Claude Sonnet 5/Opus 5/Fable 5、Grok 4.6)・Cursor Router・iOSアプリ・買収動向の節を最新化・増強
- [生成AIの規制・ガバナンス動向(企業が押さえるべきポイント)](topics/part04-risk-security/ai-regulation-and-governance-trends.md): EUデジタル・オムニバスの正式発効・透明性義務の適用開始・米国コロラド州法を巡る訴訟合戦を反映して最新化・増強
- [MCP(Model Context Protocol)の基本](topics/part09-api-development/mcp-basics.md): 2026-07-28仕様の正式版確定・Enterprise Managed Authorization・AAIF加盟拡大を反映して最新化
- [AIエージェントとは何か](topics/part11-ai-agents/ai-agent-basics.md): MCP仕様更新(2026年7月28日付・ステートレス化)とMeta Muse Codeの新規参入を反映して最新化・増強
- [推論モデル(Reasoning Model)とは何か](topics/part02-llm-basics/reasoning-model-basics.md): ChatGPTの思考スライダー統一・Claude Opus 5/Fable 5・Gemini 3.7 Flashなど直近3週間の世代交代を反映して最新化・増強
- [RAG(検索拡張生成)の基本](topics/part07-data-analysis/rag-basics.md): 発展形RAGの節を関連ページへの誘導に整理し、「コンテキストエンジニアリング」の呼称を反映して最新化

## 2026-08-13
- [店舗・販売スタッフ職における生成AI活用事例](topics/part15-job-role-cases/retail-store-staff-ai-use-cases.md): 新規執筆(シフト作成・発注・POP作成・接客ロールプレイ・クレーム対応振り返り・新人教育の活用事例)
- [医療・ヘルスケアAI企業一覧](topics/part16-japan-ai-companies/healthcare-ai-companies-japan.md): 新規執筆(AI問診・画像診断支援・治療アプリ等を提供する国内6社を収録)
- [教育・EdTech AI企業一覧](topics/part16-japan-ai-companies/edtech-ai-companies-japan.md): 新規執筆(すららネット・atama plus・COMPASS・モノグサ・リクルートの5社を収録)
- [BPO・コールセンター運営業界における生成AI活用事例](topics/part14-industry-cases/bpo-call-center-industry-ai-use-cases.md): 新規執筆(受託事業者視点でのオペレーター支援・音声認識・自動応答・QA自動化・シフト最適化の活用整理)
- [警備業界における生成AI活用事例](topics/part14-industry-cases/security-services-industry-ai-use-cases.md): 新規執筆(識別系AI・警備ロボット・生成AIによるシフト作成/報告書作成の事例整理)
- [商社・卸売業における生成AI活用事例](topics/part14-industry-cases/trading-wholesale-ai-use-cases.md): 新規執筆(トレーディング・事業投資・貿易事務のB2B事例)
- [廃棄物処理・リサイクル業界における生成AI活用事例](topics/part14-industry-cases/waste-management-recycling-ai-use-cases.md): 新規執筆(選別AI・収集ルート最適化・マニフェスト作成・ごみ分別チャットボット)
- [ペット関連産業(ペットケア・動物病院)における生成AI活用事例](topics/part14-industry-cases/pet-care-industry-ai-use-cases.md): 新規執筆(動物病院の画像診断支援AI・カルテ自動作成・飼い主対応チャットボット・ペット保険査定AI・EC商品説明生成)

## 2026-08-12
- [鉄道業界における生成AI活用事例](topics/part14-industry-cases/railway-industry-ai-use-cases.md): 予知保全・画像認識・多言語対応・需要予測・海外事例の節を最新化・増強
- [ゲーム業界における生成AI活用事例](topics/part14-industry-cases/game-industry-ai-use-cases.md): 企業スタンスの分裂(任天堂・カプコンの不使用方針とソニーの全スタジオ活用宣言)・Steam開示ルール改定・NPC対話/QA最新事例を反映して最新化・増強
- [出版・印刷業における生成AI活用事例](topics/part14-industry-cases/publishing-printing-ai-use-cases.md): KADOKAWA・DTP自動化・やさしい日本語アクセシビリティを追加し、翻訳・校正・オーディオブック事例を最新化・増強
- [デザイナー・クリエイティブ職における生成AI活用事例](topics/part15-job-role-cases/designer-creative-ai-use-cases.md): Figma Design Agentのベータ運用・Adobe Firefly Image 5/料金体系変更・Framer AI/Uizard・EU AI法第50条の開示義務を反映して最新化・増強
- [内部監査職における生成AI活用事例](topics/part15-job-role-cases/internal-audit-ai-use-cases.md): 国内企業(コインチェック・Visional)の内部監査AI活用事例とIIA基準10.3・金融庁AIディスカッションペーパーを反映して最新化・増強
- [総務職における生成AI活用事例](topics/part15-job-role-cases/general-affairs-ai-use-cases.md): 株主総会想定問答(東急・GMO・AvaTwin Chatbot)、GMOサインのMCPサーバー連携、Sansan最新実績を反映して最新化・増強
- [情報セキュリティ担当者(SOC/CISO)における生成AI活用事例](topics/part15-job-role-cases/information-security-ai-use-cases.md): エージェント型SOC(Agentic SOC)の最新動向と国内新事例(NRIセキュア)を反映して最新化・増強
- [半導体・電機業界における生成AI活用事例](topics/part14-industry-cases/semiconductor-electronics-ai-use-cases.md): EDAエージェント型ツール(AgentEngineer™・ChipStack AI Super Agent)の進化とサプライチェーン・国内新事例(Advanced Vision Solutions等)を反映して最新化・増強
- [翻訳・通訳担当における生成AI活用事例](topics/part15-job-role-cases/translation-interpretation-ai-use-cases.md): DeepL料金体系・リアルタイム通訳(Timekettle X1等)・字幕吹き替え(mimidub追加)を最新化・増強
- [化学・素材業界における生成AI活用事例](topics/part14-industry-cases/chemical-materials-industry-ai-use-cases.md): 材料開発の最新事例(三菱マテリアル・自律実験)とプラント運転支援AI(予知保全・故障診断エージェント)の節を最新化・増強

## 2026-08-11
- [スポーツ業界における生成AI活用事例](topics/part14-industry-cases/sports-industry-ai-use-cases.md): MLB「Scout Insights」・国内NPB+・NBA Inside the Game・Wimbledon・WSC Sports・Niiva Talk・ダイナミックプライシング・MLBロボット審判/W杯2026のSAOTを2026年8月時点の最新情報に更新・増強
- [食品製造業における生成AI活用事例](topics/part14-industry-cases/food-manufacturing-ai-use-cases.md): 2026年4月のアレルゲン表示改正(カシューナッツ義務化等)・味の素「未来献立」終了・ChatSense/日清食品の最新実績等を反映して最新化・増強
- [美容業界(理美容・エステ・ネイル)における生成AI活用事例](topics/part14-industry-cases/beauty-industry-ai-use-cases.md): Perfect Corp「AI Hair & Beard API」・ECILA・花王Kirei肌AI・AIカルテ(音声認識)・来客予測AIなど2026年8月時点の新事例を反映して最新化
- [プロダクトマネージャー(PdM)職における生成AI活用事例](topics/part15-job-role-cases/product-manager-ai-use-cases.md): ツール料金(Notion AI・Atlassian Intelligence/Rovo等)とPdMのAI活用統計を最新化、ChatPRD・Aha!を追加
- [秘書・エグゼクティブアシスタント職における生成AI活用事例](topics/part15-job-role-cases/executive-assistant-ai-use-cases.md): AI日程調整アシスタントの料金(Reclaim.ai/Motion)とMicrosoft 365 Copilotのエージェントモード・GmailのAI受信トレイ展開を反映して最新化
- [データアナリスト/BIアナリスト職における生成AI活用事例](topics/part15-job-role-cases/data-analyst-ai-use-cases.md): Power BI Copilot(Fabric F2緩和)・Amazon Quick Suite(旧Amazon Q in QuickSight)・Tableau+・ThoughtSpot Spotterの料金/機能と、新ツールClaude for Excelを反映し最新化
- [保育・幼児教育における生成AI活用事例](topics/part14-industry-cases/childcare-early-education-ai-use-cases.md): こどもストーリーの1EdTech Japan賞受賞、ルクミー「すくすくレポート」、hinaryの全国私立保育連盟提携、こども家庭庁「保育ICTラボ事業」を反映して最新化・増強
- [航空業界における生成AI活用事例](topics/part14-industry-cases/airline-industry-ai-use-cases.md): ANA neoAI Chat・JALカードX-Ghost本格導入・デルタAI価格設定の規制動向(2026年8月米上院公聴会)・AVIATARのLATAM導入を追記し最新化
- [カスタマーサクセス職における生成AI活用事例](topics/part15-job-role-cases/customer-success-ai-use-cases.md): Gainsightのエージェント基盤化(Staircase AI買収・MCP対応)、ChurnZero/HubSpot/Totangoの料金・新機能、Sansan最新調査を反映して最新化
- [品質管理・QA職における生成AI活用事例](topics/part15-job-role-cases/quality-assurance-ai-use-cases.md): エージェンティックQAの動向・料金表(GitHub Copilot AI Credits化、Xray Sembi IQ、mablプラン再編)・パナソニックコネクト/日立の国内新事例を反映して最新化

## 2026-08-10
- [介護業界における生成AI活用事例](topics/part14-industry-cases/eldercare-ai-use-cases.md): Google「ケア記録アシスト」・オムロン「With.Ai」・あおぞらケアG×ケアchat「AI介護事務」など大手プラットフォーマーの参入事例と、むすぼなAI・SOINの最新統計、導入補助金情報を反映して最新化・増強
- [人材紹介・人材サービス業における生成AI活用事例](topics/part14-industry-cases/staffing-recruiting-industry-ai-use-cases.md): ビズリーチAI・パーソルキャリア・LinkedIn Hiring Assistant・Indeedの各事例を最新化・増強
- [自動車業界における生成AI活用事例](topics/part14-industry-cases/automotive-industry-ai-use-cases.md): Mastertech.aiのAutoVitals買収、GM Gemini展開拡大と自社開発アシスタント投入発表、BMW/Rivianの車載AI動向、ホンダ「AIカーライフアドバイザー」の詳細を反映して最新化
- [購買・調達職における生成AI活用事例](topics/part15-job-role-cases/procurement-ai-use-cases.md): SAP Ariba・Leaner・自動交渉AI(Walmart/Maersk/Vodafone)の最新動向を反映して最新化
- [研究開発(R&D)職における生成AI活用事例](topics/part15-job-role-cases/rd-ai-use-cases.md): 学術論文の捏造引用に関する統計を追加・最新化
- [エネルギー・電力・インフラにおける生成AI活用事例](topics/part14-industry-cases/energy-infrastructure-ai-use-cases.md): 東北電力×Helpfeelの新事例追加、TEPCO EPコンタクトセンター続報、データセンター電力消費のIEA最新数値・GX戦略地域の動向を反映して最新化
- [アパレル・ファッション業界における生成AI活用事例](topics/part14-industry-cases/apparel-fashion-ai-use-cases.md): Google Doppl終了・検索統合、Stitch Fix Vision機能拡張、Zalando通期実績、H&Mデジタルツイン運用開始、NY州の新規制動向を反映して最新化
- [情報システム(IT)部門における生成AI活用事例](topics/part15-job-role-cases/information-systems-ai-use-cases.md): IPA10大脅威2026・AIOps最新動向・Copilot/Claude/Geminiの管理者機能を反映して最新化
- [広報・PR職における生成AI活用事例](topics/part15-job-role-cases/pr-communications-ai-use-cases.md): 導入率統計(日本広報学会の最新調査で77.0%)・危機管理広報の実証事例(PR総研)・Muck Rack「AI Visibility Badges」等を反映して最新化
- [外食・フードサービス業における生成AI活用事例](topics/part14-industry-cases/food-service-ai-use-cases.md): インバウンド最新統計・新サービス(ジャストプランニング「AI来客予測」)・補助金情報を反映して最新化

## 2026-08-09
- [コンテキストウィンドウの基本(なぜ大切か・モデル別の違い)](topics/part02-llm-basics/context-window-basics.md): Claude Opus 5・GPT-5.6のChatGPT既定化・Grok 4.5などモデル別比較表を2026年8月時点に最新化、Chroma社のcontext rot検証を反映
- [生成AIに向く業務・向かない業務の切り分け](topics/part12-business-practice/ai-task-suitability.md): METR Time Horizon 1.1の50%/80%信頼水準の差、スタンフォードAI Index 2026、MIT NANDA GenAI Divide調査、Gartnerのエージェント型AI中止予測を反映して最新化
- [Google Gemini APIの基本](topics/part09-api-development/google-gemini-api-basics.md): Flashラインナップの世代交代(Gemini 3.6 Flash/3.5 Flash-Lite)・レート制限のティア表・グラウンディング課金の詳細を反映して最新化
- [「強いAI・弱いAI」とAI効果、特化型/汎用型AIの基本](topics/part01-ai-basics/strong-weak-ai-and-ai-effect-basics.md): AGI到達時期予測(Hassabis/Anthropic)・推論モデルの理解論争・AIウォッシング事例を最新化
- [AIが扱いやすいデータ形式](topics/part07-data-analysis/ai-friendly-data-formats.md): ファイルアップロード上限比較にMicrosoft Copilotを追加し、Claude for ExcelのGAとRAGチャンク化の最新手法(階層的チャンク化・contextual retrieval)を反映して最新化
- [農業における生成AI活用事例](topics/part14-industry-cases/agriculture-ai-use-cases.md): JA向け生成AI基盤「報徳Hub」「日農AI金次郎」の全国展開やAGRIST・補助金制度名変更等を反映して最新化
- [GitHub Copilotの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/github-copilot-basics.md): Kimi K3の一般提供・9月のモデル一斉非推奨予告・請求管理の窓口変更・Cursor買収の進展を反映して最新化
- [プロンプトの基本構成要素](topics/part05-prompt-engineering/prompt-basic-structure.md): ツール横断の対応表を最新化(Claudeのプロフィール指示・Gemini Saved Info・Microsoft 365 Copilotのカスタム指示を追加)
- [法務職における生成AI活用事例](topics/part15-job-role-cases/legal-ai-use-cases.md): 法務特化AIツール(LegalOn Cloud/OLGA/Harvey)の2026年最新動向、弁護士法72条ガイドライン見直し、ハルシネーション訴訟統計を最新化
- [主要AIチャットツールの音声対話機能比較(Advanced Voice Mode・Gemini Live等)](topics/part03-ai-chat-tools/ai-chat-tools-voice-comparison.md): GPT-Realtime-Translate・Gemini 3.5 Live Translate・ClaudeのOpus/Sonnet音声モード対応・Copilot CarPlay対応を反映して最新化

## 2026-08-08
- [主要AIチャットツールの画像生成機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-image-generation-comparison.md): Claude Designの追加・料金体系の改定・電子透かしの広がりを反映して最新化・増強
- [Gemini・Claude・Copilotの初期設定とデータ利用オプトアウト比較](topics/part03-ai-chat-tools/ai-chat-tools-privacy-and-setup-comparison.md): Geminiの設定名変更(Keep Activity)・Claude/Copilotの一時チャット機能などを最新化・増強
- [メディア・広告・エンタメにおける生成AI活用事例](topics/part14-industry-cases/media-entertainment-ai-use-cases.md): 著作権・肖像権を巡る訴訟の本格化(Disney/Universal/Warner Bros.×Midjourney、国内新聞3社×Perplexity、Sora 2のオプトイン転換)と国内新事例(電通沖縄のCM制作実証実験、mimidub)を反映して最新化
- [経理・財務職における生成AI活用事例](topics/part15-job-role-cases/finance-accounting-ai-use-cases.md): freee Agent Hub・freee-mcp・マネーフォワード AI Coworkの最新動向、電帳法完全義務化(2026年1月)、インボイス登録番号の自動照合を反映して最新化・増強
- [生成AIによる画像・ビジュアル作成の実務活用(資料・広告・SNS用画像)](topics/part12-business-practice/ai-image-and-visual-creation-for-business.md): ツール横断対応表(GPT Image 2・Gemini新プラン体系・Canva AI 2.0・Adobe Fireflyの料金階層・Claude Design)と注意点(EU AI法第50条の透明性義務)を最新化・増強
- [マーケティング職における生成AI活用](topics/part15-job-role-cases/marketing-ai-use-cases.md): LLMO/GEOの位置づけ・ペルソナ運用のコツ・マーケティング特化AIツールの動向を最新化
- [カスタマーサポート職における生成AI活用事例](topics/part15-job-role-cases/customer-support-ai-use-cases.md): Zendesk/Fin(旧Intercom)/Salesforce Agentforceの料金体系(アウトカム課金化)・買収動向とハルシネーション対策の節を最新化・増強
- [士業・専門サービスにおける生成AI活用事例](topics/part14-industry-cases/professional-services-ai-use-cases.md): Harvey・LegalOn・EY新日本・PwC・McKinsey Lilliの各事例と業界団体のAIガイドライン動向を最新化・増強
- [企画職における生成AI活用](topics/part15-job-role-cases/planning-ai-use-cases.md): Deep Research系機能のツール横断比較・新規事業事例を反映して最新化
- [宿泊・観光業における生成AI活用事例](topics/part14-industry-cases/hospitality-tourism-ai-use-cases.md): AIエージェント時代の予約導線シフト・パスポートOCR無人チェックイン解禁・星野リゾートのフレボル等を反映して最新化・増強

## 2026-08-07
- [物流・SCM AI企業一覧](topics/part16-japan-ai-companies/logistics-scm-ai-companies-japan.md): 新規執筆(Hacobu・オプティマインド・GROUND・日本通運の4社を収録)
- [AIエージェント導入PoCの評価指標・進め方の基本](topics/part11-ai-agents/ai-agent-poc-evaluation-basics.md): 新規執筆(フェーズ別KPI、信頼性/定着率/ROIの3本柱、PoC地獄を避けるゲート設計)
- [非エンジニアのための「バイブコーディング」実践ガイド](topics/part11-ai-agents/vibe-coding-for-non-engineers.md): 新規執筆(向くツールの整理、レビューチェックリスト、シャドーIT対策)
- [Google Julesの基本(非同期コーディングエージェント)](topics/part11-ai-agents/google-jules-basics.md): 新規執筆(GitHub連携・非同期実行フロー・Antigravityとの使い分け)
- [マーケティング・広告AI企業一覧](topics/part16-japan-ai-companies/marketing-advertising-ai-companies-japan.md): 新規執筆(デジタルレシピ・サイバーエージェント・WACUL・Shirofune・Faber Companyの5社を収録)
- [不動産・建設AI企業一覧](topics/part16-japan-ai-companies/realestate-construction-ai-companies-japan.md): 新規執筆(ANDPAD・フォトラクション・スパイダープラス・GA technologies・いえらぶGROUP・estieの6社を収録)
- [Manusの基本(汎用自律型業務エージェント)](topics/part11-ai-agents/manus-basics.md): 新規執筆(サンドボックス環境・Meta買収騒動の経緯・Claude Coworkとの比較)
- [Devinの基本(Cognition社の自律コーディングエージェント)](topics/part11-ai-agents/devin-basics.md): 新規執筆(Slack連携・Devin Review・ACU従量課金)
- [マルチエージェント・オーケストレーションの基本](topics/part11-ai-agents/multi-agent-orchestration-basics.md): 新規執筆(オーケストレーター・ワーカー型、トークンコスト、向く作業/向かない作業の切り分け)
- [AIエージェントの自律度レベルと権限設計の基本](topics/part11-ai-agents/ai-agent-autonomy-levels-and-permission-design.md): 新規執筆(自律度L0〜L4分類、HITL/HOTL、権限設計の3ステップ)
- [Computer Use(画面操作エージェント)の仕組みと実務の基本](topics/part09-api-development/computer-use-basics.md): 新規執筆(エージェントループ・対応アクション・Function Calling/MCPとの使い分け)
- [Gemini Spark(Google)の基本](topics/part03-ai-chat-tools/gemini-spark-basics.md): 新規執筆(Google版の委任型エージェント。Antigravity基盤・承認モデル・Claude Cowork/ChatGPT Workとの比較)

## 2026-08-06
- [AIエージェント運用のガバナンス設計(権限ポリシー・監査ログ・コスト管理)](topics/part11-ai-agents/ai-agent-governance-basics.md): 新規執筆(Part11第5章の未執筆枠。各製品の権限モデル・監査ログ・コスト管理・間接プロンプトインジェクション対策を整理)
- [経営者・管理職における生成AI活用事例](topics/part15-job-role-cases/executive-management-ai-use-cases.md): 新規執筆(Part15第17章の未執筆枠。壁打ち・レッドチーム、機密情報漏洩・訴訟リスクを整理)
- [エンジニア・開発職における生成AI活用事例](topics/part15-job-role-cases/engineer-development-ai-use-cases.md): 新規執筆(Part15第11章の未執筆枠。SDLC工程別の活用マップ、DORA 2025・Veracode/Snykのセキュリティ統計を整理)
- [コンサルタント・リサーチャー職における生成AI活用事例](topics/part15-job-role-cases/consultant-researcher-ai-use-cases.md): 新規執筆(Part15第16章の未執筆枠。Deep Research・イシューツリー・NDA/クライアント機密情報のリスクを整理)
- [AIの分類と生成AIの位置づけ](topics/part01-ai-basics/ai-classification-and-generative-ai.md): エージェントAIの位置づけを日本政府「AI事業者ガイドライン(第1.2版)」の公式定義に更新し、テキスト生成の代表例をGPT-5.6系列に最新化
- [生成AI業界の主要プレイヤーと動向(資金調達・提携・戦略)](topics/part12-ai-trends/ai-industry-major-players-trends.md): 政府による輸出管理の実例・安全性協調・オープンウェイト陣営分裂・中国AI知財摩擦などを反映して最新化
- [GPTsの作り方と公開設定](topics/part06-custom-ai/gpts-creation-basics.md): ChatGPT Work・Apps/Actionsの仕様変更・GPTストア収益化の実態を反映して最新化
- [主要AIチャットツールのデータ分析機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-data-analysis-comparison.md): Claudeのコード実行とファイル作成(Freeプラン開放)、Gemini in Sheetsのシート構築機能、ChatGPT Business改称・料金改定、Copilot in ExcelのPython統合を反映して最新化
- [主要AIチャットツールのCanvas/Artifacts機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-canvas-artifacts-comparison.md): ChatGPT Canvas廃止(GPT-5.5でブロック統合)、Claude Artifactsの永続ストレージ・MCP・Live Artifacts、Gemini/Copilot Canvasの最新動向を反映し全面最新化
- [トークンとは何か](topics/part02-llm-basics/what-are-tokens.md): モデルラインナップと料金の節を最新化
- [Anthropic API(Claude API)の基本](topics/part09-api-development/anthropic-api-basics.md): Claude Opus 5の登場を反映し、モデルラインナップ・料金・レート制限の節を最新化
- [LLMの仕組み:確率的単語予測と学習プロセス](topics/part02-llm-basics/llm-mechanism-basics.md): モデル例の節をClaude Fable 5/Opus 5体制・Gemini 3.5 Pro延期の実態に最新化し、RLVRの解説を追加
- [Difyとは何か](topics/part10-nocode-lowcode/dify-basics.md): エージェント機能(Dify Agent)とMCPサーバー機能の新機能、Cloud版プラン詳細を最新化・増強
- [プロンプトの検証・反復改善の進め方(テストケース設計とバージョン管理)](topics/part05-prompt-engineering/prompt-testing-and-iteration.md): ツール横断の対応付けを最新化(Anthropic Console旧Workbench廃止予定・OpenAI Evals移行導線・promptfoo/LangSmith料金・Dify実行結果自動保存を反映)

## 2026-08-05
- [AIエージェントとは何か](topics/part11-ai-agents/ai-agent-basics.md): Part 13(AI動向)第1章から Part 11 第1章へ移設(参照19ファイルのリンクを追随)
- [Claude Codeの基本](topics/part11-ai-agents/claude-code-basics.md): 新規執筆(委任型コーディングエージェントの位置づけ、動作する場所6種、サブエージェント/ルーティン/MCP、コピペ用 CLAUDE.md、常時許可してよい操作の権限表、プラン別料金、レビュー3点確認)
- [OpenAI Codexの基本](topics/part11-ai-agents/openai-codex-basics.md): 新規執筆(ChatGPT契約に含まれる点とクラウド並列実行、アプリ/CLI/IDE拡張/クラウドの4入口、クレジット制とモデル別単価、5時間ローリング上限、実質 月$100〜200/人の目安、コスト管理4施策)
- [Google Antigravityの基本](topics/part11-ai-agents/google-antigravity-basics.md): 新規執筆(Agent Manager・Artifacts・ブラウザ操作、IDE/CLI/SDKの4形態、マルチモデル対応、2026年6月18日の Gemini CLI 統合、2026年5月改定後の料金)
- [Claude Coworkの基本](topics/part11-ai-agents/claude-cowork-basics.md): 新規執筆(非コーディングの知識労働向け、フォルダ・ツール単位の権限モデル、Claude Code との対比、コピペ用の依頼文テンプレート、成果物レビュー4観点)
- [主要AIエージェントの比較と選び方](topics/part11-ai-agents/ai-agent-tools-comparison.md): 新規執筆(コーディング型/業務型/組み込み型の3分類、Claude Code・Codex・Antigravity・Devin の比較表、Devin の ACU 従量課金、選定フローチャート、効く判断軸と効かない判断軸、導入前に決める5項目)

## 2026-08-04
- [建設・不動産における生成AI活用事例](topics/part13-industry-cases/construction-realestate-ai-use-cases.md): 施工計画書AI(ANDPAD・NITACO・Procore)、物件動画生成(LIFULL)、重説作成AI(Aiスマート重説)、Zillow AI mode、現場監視AI(GRIFFY×ソラコム)を追加して最新化
- [金融・保険における生成AI活用事例](topics/part13-industry-cases/finance-insurance-ai-use-cases.md): 各社の最新動向(MUFG×Sakana AI実案件フェーズ、みずほ・SMBCのコールセンターAI、SOMPOのGemini Enterprise全社導入、Allianz Nemoの拡張)を反映し、第一生命グループの生成AI-OCR・不正請求検知の事例を追加
- [生成AI導入の社内展開・浸透のすすめ方](topics/part11-business-practice/ai-adoption-rollout-basics.md): 利用率統計・IBM/MIT NANDA調査・ガイドライン整備の節を最新化・増強
- [物流・運輸における生成AI活用事例](topics/part13-industry-cases/logistics-transportation-ai-use-cases.md): 日本通運「DCX」AI出荷予測の機能強化とNIPPON EXPRESSホールディングス「NX-Tech HUB」×Cloud Shiftの多言語SOP自動作成事例を反映して最新化・増強
- [自己整合性(Self-Consistency)プロンプティング](topics/part05-prompt-engineering/self-consistency-prompting.md): 2026年の実証研究(効果の薄れ・派生手法CoT-PoT/DeepConf等)を反映して最新化・増強
- [バックオフィス職における生成AI活用](topics/part11-business-practice/backoffice-ai-use-cases.md): LINEヤフー人事総務AI活用・経費精算AIエージェント(freee/TOKIUM)・契約書レビューAI(LegalOn/OLGA)・AI事業者ガイドライン第1.2版・採用AIの職業安定法留意点を反映して最新化
- [人事(HR)職における生成AI活用事例](topics/part11-business-practice/hr-ai-use-cases.md): タレントマネジメント系AI機能・離職予測AI・個人情報保護法改正を最新化・増強
- [教育における生成AI活用事例](topics/part13-industry-cases/education-ai-use-cases.md): Khanmigoの2026年リニューアル、atama+の学習塾向け生成AI質問対応、文科省ガイドラインVer.2.1改訂検討など各事例を最新化・増強
- [タスク分解プロンプティング(複雑な依頼をステップに分ける技法)](topics/part05-prompt-engineering/task-decomposition-prompting.md): 自律型AIエージェント(ChatGPT WorkのPlan mode、Gemini Deep Research、Claude Agent SDKのサブエージェント)との関係の節を最新化・増強
- [プロンプトテンプレート化(変数管理・再利用のコツ)](topics/part05-prompt-engineering/prompt-templating.md): ツール横断の対応付けを最新化(ChatGPTカスタム指示の文字数拡張、Claudeカスタムスキル、PromptLayer/LangSmith等のプロンプト管理ツールを追加)

## 2026-08-03
- [営業職における生成AI活用](topics/part11-business-practice/sales-ai-use-cases.md): 料金・機能面を最新化・増強
- [公共・自治体における生成AI活用事例](topics/part13-industry-cases/public-sector-ai-use-cases.md): 総務省の最新導入率データ・神戸市の事例・国のガイドライン施行日等を最新化・増強
- [主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-memory-and-context-comparison.md): Gemini(欧州展開)・Claude(メモリ表示方式刷新・Reflect追加)・Microsoft Copilot(Notebooks GA・ライセンス緩和)の節を最新化・増強
- [生成AIは人間をどこまで超えたか:主要ベンチマークで見る到達点と限界(2026年時点)](topics/part12-ai-trends/ai-benchmark-performance-research.md): 主要ベンチマークの節を最新化・増強
- [NotebookLM(Gemini Notebook)の基本](topics/part08-specialized-ai-tools/notebooklm-basics.md): Gemini 3.5への切り替え・チャットからのソース自動収集・Office形式エクスポート・料金プランの節を最新化
- [生成AI利用における情報漏洩対策](topics/part04-risk-security/information-leakage-prevention.md): AIエージェント権限暴走の新事例(OpenAI/Hugging Face)とClaude最新モデルのZDR除外を反映して最新化・増強
- [RAGの評価方法(RAGAS・LLM-as-a-Judgeなど)](topics/part07-data-analysis/rag-evaluation-basics.md): ツール動向の節を最新化・増強
- [OpenAI APIの基本](topics/part09-api-development/openai-api-basics.md): 料金体系・モデル廃止スケジュールの節を最新化・増強
- [Makeの基本](topics/part10-nocode-lowcode/make-basics.md): Make AI Agent(New)のオープンベータ公開とクレジット消費ルールの節を最新化・増強
- [メタプロンプティング](topics/part05-prompt-engineering/meta-prompting.md): ツール横断の対応付けの節を最新化・増強

## 2026-08-02
- [フレーム問題・シンボルグラウンディング問題とチューリングテスト](topics/part01-ai-basics/classic-ai-problems-and-turing-test.md): チューリングテストのPNAS正式掲載・学術的批判とシンボルグラウンディング問題の最新論文(認識論的寄生)を反映して最新化
- [製造業における生成AI活用事例](topics/part13-industry-cases/manufacturing-ai-use-cases.md): 設計・保守・技能伝承の節を最新化し、サプライチェーン・調達の節を新設
- [生成AIのマルチモーダル化の動向(Omniモデル・統合マルチモーダルAI)](topics/part12-ai-trends/multimodal-ai-trends.md): GPT-5.6/GPT-Live・Gemini Omni・Claude Opus 5系・xAIのモデル分割型構成を反映して最新化
- [DifyのAPI連携(作ったアプリを外部システムから呼び出す)](topics/part10-nocode-lowcode/dify-api-integration.md): 料金プラン(メッセージクレジット制)・Webhookトリガー・公式SDK・Make/n8n/Zapier経由の連携を最新化
- [生成AIによるプレゼン資料・ドキュメント作成の実務活用](topics/part11-business-practice/ai-presentation-and-document-creation.md): ツール横断の対応表・料金を最新化(Claudeのファイル直接生成・Office連携アドイン、ChatGPT for PowerPointの一般提供、Gemini in Google Slidesの編集可能化を反映)
- [Reranking(再ランク付け)の基本](topics/part07-data-analysis/reranking-basics.md): モデル・料金の節を最新化(Cohere Rerank v4系への移行、Jina Reranker v3、Difyのハイブリッド検索方式)
- [主要AIチャットツールのWeb検索機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-web-search-comparison.md): Claudeの動的フィルタリング・Copilotの Deep citations とドメイン除外設定・Geminiの料金体系変更などを反映して最新化
- [AI生成コンテンツの検出・電子透かし(C2PA・SynthIDなど)の基本](topics/part04-risk-security/ai-content-detection-and-watermarking-basics.md): C2PA普及状況・SynthIDの拡大(OpenAI画像/音声対応)・EU AI Act第50条(2026年8月2日施行の透明性義務)を反映して最新化
- [点数法(ルーブリック採点)プロンプティング](topics/part05-prompt-engineering/rubric-scoring-prompting.md): 生成と採点を分離する仕組み(Claude Outcomes・OpenAI Graders API)の節を追加して最新化
- [量子化(モデル軽量化)の基本](topics/part08-specialized-ai-tools/quantization-basics.md): 方式比較(AWQ/GPTQ/EXL2/MXFP4)とGGUFのIQ量子化の節を最新化

## 2026-08-01
- [ReAct(Reasoning and Acting)プロンプティング](topics/part05-prompt-engineering/react-prompting.md): ChatGPT Work・Claude Opus 5/Sonnet 5のadaptive thinking・Gemini Sparkなど、エージェント機能への内製化を踏まえて最新化
- [Gem・Claude Projects・Copilotエージェントのプロンプトインジェクション対策](topics/part06-custom-ai/custom-ai-cross-tool-prompt-injection-defense.md): 各社の防御機能・設定名(Copilot Studio「extended threat protection」GA化・メーカー資格情報の管理、Claude ProjectsのMCPコネクタ組織承認、Googleの多層防御の実際の構成)を最新化
- [認識系AIの応用(画像認識・音声認識・従来型自然言語処理)](topics/part01-ai-basics/recognition-ai-applications.md): YOLO26・Whisper large-v3・時系列基盤モデル(Chronos-2等)を反映して最新化
- [生成AI導入による組織構造・マネジメントへの影響](topics/part12-ai-trends/generative-ai-organizational-impact.md): 2026年の組織フラット化・人員削減の実データ/企業事例(Monday.com等)とCAIO新設事例、日本の管理職の使いこなし格差データを反映して最新化
- [ノーコードでのAIエージェント構築(Dify・n8n・Makeでの実務例)](topics/part10-nocode-lowcode/nocode-ai-agent-building.md): Dify/n8n/Makeの料金比較表を新設し、n8n 2.0のセキュリティ既定値変更・Make credit制移行・Zapier Agents動向を反映して最新化
- [生成AIによる情報収集・リサーチの実務活用(Deep Research機能)](topics/part11-business-practice/ai-research-and-information-gathering.md): 各社の料金・回数上限を2026年8月時点に最新化し、Microsoft 365 Copilot「Researcher」を比較表に追加
- [A2A(Agent2Agent)プロトコルの基本](topics/part09-api-development/a2a-protocol-basics.md): 2026年7月時点の普及状況(GitHubスター・組織数)とMCP側の統治団体AAIF・仕様更新の最新実績を反映して最新化
- [GraphRAG・Agentic RAGの基本(発展形RAGの選び方)](topics/part07-data-analysis/graphrag-and-agentic-rag-basics.md): LightRAG・Neo4j公式パッケージ・Azure AI Searchのエージェント検索/Foundry IQ・Google Cloud Agent Search等を反映して最新化
- [社内AI利用ガイドラインの作り方](topics/part04-risk-security/ai-internal-guideline-basics.md): 主要公的資料のバージョン更新有無を確認し、ChatGPT/Gemini/Claude/Copilotの管理者設定によるエンフォースメントの節を追加して最新化
- [Windsurfの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/windsurf-basics.md): 新モデルSWE-1.7・新機能Spaces・Teams料金の詳細・Cognitionの資金調達状況を反映して最新化

## 2026-07-31
- [小売・流通・ECにおける生成AI活用事例](topics/part13-industry-cases/retail-ai-use-cases.md): 需要予測(トライアルAI発注最適化)・問い合わせ対応(松屋フーズ・セブン&アイ)の節を最新化・増強
- [Clineの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/cline-basics.md): Cline CLI 2.0・ACPによるエディタ横断対応・対応モデル拡充の節を最新化・増強
- [生成AI時代の働き方とスキルの変化](topics/part12-ai-trends/ai-era-work-and-skills.md): AI Divideの実態(総務省情報通信白書・帝国データバンク調査)とプロンプトエンジニアリングに続く「コンテキストエンジニアリング」の台頭を反映して最新化
- [Embedding(埋め込み)とは何か](topics/part07-data-analysis/embedding-basics.md): 主要モデル比較表とVoyage AIの制約解説を最新化・増強
- [GAS(Google Apps Script)からのAI API連携](topics/part09-api-development/gas-ai-api-integration.md): UrlFetchApp・トリガーの実行上限の具体的な数値、OpenAI/Geminiのモデル世代交代を反映して最新化・増強
- [n8n・Make・Zapierの比較と使い分け](topics/part10-nocode-lowcode/automation-tools-comparison.md): MCP対応・AI機能の方向性・料金モデルの節を最新化・増強
- [GPTsにおけるプロンプトインジェクション対策](topics/part06-custom-ai/gpts-prompt-injection-defense.md): OpenAIの自動レッドチーム「GPT-Red」とGPT-5.6の頑健性向上実績を反映して最新化・増強
- [生成AIによる文章作成・編集の実務活用](topics/part11-business-practice/ai-writing-and-editing.md): ツール横断の対応付け(ChatGPT Writing Blocks・Gemini in Docs新機能・Copilot Claude Sonnet 5統合・Claude Opus 5)の節を最新化・増強
- [ディープラーニング(深層学習)の基礎](topics/part01-ai-basics/deep-learning-basics.md): スケーリング則の曲がり角(推論時計算へのシフト)・Transformer後継アーキテクチャ・NVIDIA業績とGPU地政学リスクの節を最新化
- [Zero-shot・Few-shotプロンプティング](topics/part05-prompt-engineering/zero-shot-and-few-shot-prompting.md): ツール横断の対応表と注意点(推論モデルでの逆効果・文脈内学習の研究知見)を最新化・増強

## 2026-07-30
- [国産基盤モデル・研究開発系AI企業一覧](topics/part16-japan-ai-companies/foundation-model-companies-japan.md): Preferred Networks(PLaMo)の節にパラメータ規模・ベンチマーク情報を追記
- [ChatGPTのCanvas機能](topics/part03-ai-chat-tools/chatgpt-canvas-feature.md): パネル型Canvas終了(GPT-5.5でのブロック統合・o3レガシー退役予定)とChatGPT Workとの違いの節を最新化
- [Zapierの基本](topics/part10-nocode-lowcode/zapier-basics.md): AI連携機能の節を最新化(旧「AI Actions」の開発終了とZapier MCPへの移行、料金プランの年払い/月払い明記、超過課金の上限を反映)
- [主要LLM APIの横断比較(OpenAI・Anthropic・Google)](topics/part09-api-development/llm-api-cross-tool-comparison.md): 新規執筆(3社のLLM APIを認証・料金・モデル命名の観点で横並び比較)
- [業務システム・SaaSとのAI API連携の基本(kintone・Slack・Excel/Power Automate等)](topics/part09-api-development/business-system-api-integration-basics.md): kintone AI正式提供・Slack MCPサーバー・Power Automate AI Builderクレジット移行・Agentforce Builder刷新を反映して最新化
- [Hugging Faceの基本(AIモデル・データセットのハブ)](topics/part08-specialized-ai-tools/huggingface-basics.md): トレンドモデル動向・Inference Providers・料金プランの節を最新化
- [コーディング支援AIの選び方・比較(Cursor・GitHub Copilot・Cline・Windsurf)](topics/part08-specialized-ai-tools/coding-assistant-ai-comparison.md): 新規執筆(コーディング支援AI4ツールの横断比較ページ)
- [セマンティック検索の基本](topics/part07-data-analysis/semantic-search-basics.md): Google Cloud Agent Search・Gleanの料金、Microsoft 365 Copilot Retrieval APIやNotion連携拡大などツール横断の対応付けを最新化
- [GPTs・Gem・Copilot Agent・Claude Projectsの比較と使い分け](topics/part06-custom-ai/custom-ai-tools-comparison.md): 新規執筆(4ツールの機能・プラン要件・料金の横断比較と使い分けガイド)
- [Tree-of-Thought(ToT)プロンプティング](topics/part05-prompt-engineering/tree-of-thought-prompting.md): 推論モデルの効果レベルダイヤル(reasoning_effort/thinking_budget等)の標準化を反映して最新化
- [AIの3つのブームと「冬の時代」――生成AIブームは何が違うのか](topics/part01-ai-basics/ai-boom-history-and-ai-winters.md): 現在のAIバブル論の節を最新化(2026年のハイパースケーラー設備投資規模、Altman/Bezos/Huangの発言、スケーリング則の壁論争を反映)

## 2026-07-29
- [生成AI導入のROI測定・効果測定の考え方](topics/part12-business-practice/ai-roi-measurement.md): McKinsey・BCG・Deloitte・Gartner・PwC Japan等の最新調査データでEBIT影響率・ROI達成率・日本企業の実態を最新化
- [AGI(汎用人工知能)とは何か](topics/part13-ai-trends/what-is-agi.md): ARC-AGI-3の登場と経営者(Jensen Huang氏・Sam Altman氏)の相次ぐAGI/シンギュラリティ発言を反映して最新化
- [DifyでのRAG実装(ナレッジベースの作成とワークフロー連携)](topics/part10-nocode-lowcode/dify-rag-implementation.md): メタデータフィルタリング・外部ナレッジAPI・料金プラン表・マルチモーダル検索を追記して最新化
- [特化型AIツールの選び方(用途別マップと比較)](topics/part08-specialized-ai-tools/specialized-ai-tools-selection-guide.md): 第6章「会議・議事録AI」を選定マップ・比較表に追加し、Sora提供終了・Windsurf→Devin Desktop改名・各種料金を2026年7月時点に最新化
- [バッチ処理(Batch API)の基本](topics/part09-api-development/batch-api-basics.md): OpenAI/Anthropic/Google Geminiの3社比較表・料金/上限・結果保存期間を最新化し、Google Gemini Batch APIの節を新設
- [RAGの精度を上げる方法](topics/part07-data-analysis/rag-accuracy-improvement.md): コンテキスト付与(Contextual Retrieval)・late chunking・エージェント型RAGを追加して最新化
- [GPTsのナレッジファイルとアクション連携](topics/part06-custom-ai/gpts-knowledge-and-actions.md): OpenAIのワークスペースエージェント発表(2026年4月)を踏まえてGPTsの位置づけを最新化
- [ChatGPTの初期設定とデータ利用のオプトアウト](topics/part03-ai-chat-tools/chatgpt-initial-setup-and-opt-out.md): 人格プリセット名の修正とNYT訴訟由来のデータ保全命令解除(2025年10月)を反映して最新化
- [ロール(役割)プロンプティング](topics/part05-prompt-engineering/role-prompting.md): 研究知見(2026年の新しいペルソナプロンプティング論文)とツール横断の対応表(ChatGPTのカスタム指示文字数分岐・Gemini Gemsの無料開放・Claude Projectsの無料枠)を最新化
- [機械学習の基礎(教師あり学習・教師なし学習・強化学習)](topics/part01-ai-basics/machine-learning-basics.md): 強化学習の節にRLHF以降の発展(DPO・GRPO・RLVR)と推論モデルとの関係を追記して最新化

## 2026-07-28
- [Microsoft Copilot Studioによるカスタムエージェント作成の基本](topics/part06-custom-ai/copilot-agent-builder-basics.md): 2026年7月のCopilot Studio全面リビルドとコネクタ数・M365ライセンス値上げを反映して最新化
- [生成AIの著作権リスクと実務での注意点](topics/part04-risk-security/copyright-risks-in-generative-ai.md): 海外の著作権訴訟動向(Anthropic和解承認・Google新規提訴等)を追記して最新化
- [シャドーAI(無許可利用)対策](topics/part04-risk-security/shadow-ai-basics.md): WatchGuardの2026年7月調査データを追加して最新化
- [ジェイルブレイク(脱獄)とは何か・対策](topics/part04-risk-security/jailbreak-basics.md): ワークフロー型ジェイルブレイクと攻撃の商用化事例を反映して最新化
- [ガードレール(生成AIの入出力安全対策)の基本](topics/part04-risk-security/ai-guardrails-basics.md): 新しい回避手口(Sockpuppeting)と防御側の誤検知事例を反映して最新化
- [ファインチューニング・RAG・プロンプトの使い分け](topics/part02-llm-basics/finetuning-vs-rag-vs-prompting.md): OpenAIの段階的終了スケジュールの中間締め切りとGemini 3系の提供状況を反映して最新化
- [LLMの得意・不得意と挙動の特性](topics/part02-llm-basics/llm-strengths-and-limitations.md): 最新モデルのナレッジカットオフとチャート読み取りベンチマークを反映して最新化
- [ChatGPTの初期設定とカスタム指示の書き方](topics/part03-ai-chat-tools/chatgpt-custom-instructions.md): 文字数上限が1,500文字→5,000文字(有料プラン)に引き上げられたことを反映して最新化
- [ChatGPTの「プロジェクト」機能](topics/part03-ai-chat-tools/chatgpt-projects-feature.md): 新エージェント機能「ChatGPT Work」との連携とデスクトップアプリ対応を反映して最新化
- [ChatGPTのメモリ(Memory)機能](topics/part03-ai-chat-tools/chatgpt-memory-feature.md): Claude/Copilotの記憶機能アップデートと広告パーソナライズの注意点を反映して最新化

## 2026-07-27
- [主要AIチャットツールのエージェント機能・スケジュールタスク比較(ChatGPT Agent/Tasks・Gemini Spark・Copilot Cowork・Claude Cowork)](topics/part03-ai-chat-tools/ai-chat-tools-agent-tasks-comparison.md): ◯◯の節を最新化・増強
- [ChatGPTのエージェント機能(ChatGPT Agent)とスケジュールタスク(Tasks)](topics/part03-ai-chat-tools/chatgpt-agent-mode-feature.md): 2026年7月9日のChatGPT Work改名・3モード再編を反映して全面最新化・増強
- [ChatGPTの画像生成機能](topics/part03-ai-chat-tools/chatgpt-image-generation-feature.md): モデル世代(GPT Image 1.5・GPT Image 2/ChatGPT Images 2.0・DALL-E 3完全終了)とプラン別上限の節を最新化・増強
- [動画生成AIの基本(Sora・Runway・Luma Dream Machine・Klingなどの選び方)](topics/part08-specialized-ai-tools/video-generation-ai-basics.md): Runway Media Router・Kling料金体系・Luma Ray3.14・Google Gemini Omni/Veo 3.1・ByteDance Seedance 2.5などの節を最新化・増強
- [ChatGPTのWeb検索機能](topics/part03-ai-chat-tools/chatgpt-web-search-feature.md): 検索エンジン構成(Bing/Google)・広告表示・チャット内検索との違いの節を最新化・増強
- [推論モデル(Reasoning Model)とは何か](topics/part02-llm-basics/reasoning-model-basics.md): 主要ベンダーの推論モデル世代交代(GPT-5.6 Sol/Claude Sonnet 5・Opus 4.8/Gemini 3.6 Flash・Deep Think/DeepSeek V4)の節を最新化・増強
- [ChatGPTの音声(Advanced Voice Mode)機能](topics/part03-ai-chat-tools/chatgpt-voice-mode-feature.md): 新モデル「GPT-Live」への刷新の節を最新化・増強
- [モデルの種類と選び方(マルチモーダル・パラメータ数・SLM・VLM)](topics/part02-llm-basics/model-types-and-selection-basics.md): ◯◯の節を最新化・増強
- [音声・音楽生成AIの基本(Suno・Udio・ElevenLabsなどの選び方)](topics/part08-specialized-ai-tools/audio-music-generation-ai-basics.md): ◯◯の節を最新化・増強
- [研修・人材育成系の国内AI企業一覧](topics/part16-japan-ai-companies/ai-training-hr-development-companies-japan.md): 新規執筆(生成AI研修・AI人材育成を提供する国内企業7社のカタログ)
- [ノーコード・エージェント基盤系の国内AI企業一覧](topics/part16-japan-ai-companies/nocode-agent-platform-ai-companies-japan.md): 新規執筆(Part14第4章の初回ページ、Yoom・Anyflow・アステリア・JAPAN AI・エクサウィザーズを収録)

## 2026-07-26
- [人事・採用AI企業一覧](topics/part16-japan-ai-companies/hr-recruiting-ai-companies-japan.md): 新規執筆(人事・採用AI企業一覧)
- [経理・会計AI企業一覧](topics/part16-japan-ai-companies/accounting-ai-companies-japan.md): 新規執筆(経理・会計AI企業一覧)
- [営業支援AI企業一覧](topics/part16-japan-ai-companies/sales-support-ai-companies-japan.md): 新規執筆(営業支援AI企業一覧)
- [カスタマーサポートAI企業一覧](topics/part16-japan-ai-companies/customer-support-ai-companies-japan.md): 新規執筆(カスタマーサポートAI企業一覧)
- [議事録・文字起こしAI企業一覧](topics/part16-japan-ai-companies/meeting-minutes-ai-companies-japan.md): 新規執筆(議事録・文字起こしAI企業一覧)
- [契約書・法務AI企業一覧](topics/part16-japan-ai-companies/legal-contract-ai-companies-japan.md): 新規執筆(契約書・法務AI企業一覧)

## 2026-07-25
- [生成AI利用コストの管理・予算配分](topics/part12-business-practice/ai-cost-management-and-budgeting.md): 新規執筆
- [議事録・文字起こしAIの基本(Notta・Rimo・tl;dv等)](topics/part08-specialized-ai-tools/meeting-minutes-ai-basics.md): 新規執筆
- [国産基盤モデル・研究開発系AI企業一覧](topics/part16-japan-ai-companies/foundation-model-companies-japan.md): 新規執筆
- [リアルタイム音声API(ボイスエージェント構築)の基本](topics/part09-api-development/realtime-voice-api-basics.md): 新規執筆
- [コンサル・SIer系のAI企業一覧](topics/part16-japan-ai-companies/consulting-sier-ai-companies.md): 新規執筆
- [オープンソースAIモデルのライセンス比較(商用利用時の論点)](topics/part08-specialized-ai-tools/open-source-model-license-comparison.md): 新規執筆
- [画像・PDFの読み取り活用(Vision入力)の基本](topics/part07-data-analysis/vision-input-basics.md): 新規執筆

## 2026-07-24
- [日本における生成AI動向(採用状況・主要プレイヤー・政策)](topics/part13-ai-trends/japan-generative-ai-landscape.md): ガバメントAI「源内」の国産クラウド実証・国産LLM各社の動き・政府予算の節を最新化・増強
- [Chain-of-Thought(CoT)プロンプティング](topics/part05-prompt-engineering/chain-of-thought-prompting.md): 推論モデルの進化(適応的思考・effortダイヤル)を反映して最新化・増強
- [ベクトルデータベースの基本(Embeddingとの関係)](topics/part07-data-analysis/vector-database-basics.md): 主要製品の料金・機能を最新化し、Milvus/Zilliz・Elasticsearch/OpenSearchを追加
- [Difyワークフローの主要ノードと組み立て方](topics/part10-nocode-lowcode/dify-workflow-nodes.md): ループノード・ヒューマン入力ノードなどの節を最新化・増強
- [AIプロジェクトの進め方と評価指標の基礎](topics/part01-ai-basics/ai-project-and-evaluation-basics.md): 生成AI(LLM)特有の評価手法(LLM-as-a-Judge・ゴールデンセット)の節を新設し、PoC頓挫の最新データを更新
- [ローカルLLMの基本(自社PC・サーバーで動かす生成AI)](topics/part08-specialized-ai-tools/local-llm-basics.md): Ollama/LM Studioの最新版とオープンウェイトモデル一覧の節を最新化・増強
- [カスタムAIの基礎(共通設計原則)](topics/part06-custom-ai/custom-ai-design-principles.md): ツール横断の対応付け・料金条件とシャドーAIリスクの節を最新化・増強
- [JSONモード・Structured Outputsの基本](topics/part09-api-development/json-mode-structured-outputs.md): Anthropic GA化・OpenAI Responses API・Gemini最新状況を反映して最新化
- [Transformer・Attention機構とスケーリング則の基本](topics/part02-llm-basics/transformer-attention-and-scaling-laws.md): MoE・Mamba/SSMハイブリッドの実用化動向とスケーリングの壁論争の節を最新化・増強
- [ハルシネーションとは何か・対策](topics/part04-risk-security/hallucination-and-countermeasures.md): ベンチマーク数値(Vectara次世代版・OpenAIの幻覚率削減)と法的トラブル事例を最新化・増強

## 2026-07-23
- [生成AIの規制・ガバナンス動向(企業が押さえるべきポイント)](topics/part04-risk-security/ai-regulation-and-governance-trends.md): EU AI Actのデジタル・オムニバス最終合意、米国州法(コロラド・テキサス・カリフォルニア)の施行状況、日本のプリンシプル・コード動向を反映して最新化・増強
- [医療・ヘルスケアにおける生成AI活用事例](topics/part14-industry-cases/healthcare-ai-use-cases.md): 2026年前半の最新動向(Dragon Copilotのエージェント化・OpenEvidenceのEHR統合導入拡大・国内新事例OPTiM AIホスピタル等)を反映して最新化・増強
- [n8nの基本](topics/part10-nocode-lowcode/n8n-basics.md): AI関連機能(LangChainネイティブ統合・MCP対応・Human-in-the-Loop)と料金・会社動向の節を最新化・増強
- [ChatGPTのモデル一覧と使い分け](topics/part03-ai-chat-tools/chatgpt-model-lineup.md): GPT-5.6(Sol/Terra/Luna)導入によるモデル交代・レガシーモデル終了スケジュール・ChatGPT Work新設を反映して最新化
- [生成AIの最新モデル動向(2026年:主要モデルの進化とベンチマークの見方)](topics/part13-ai-trends/ai-model-trends-basics.md): 主要モデルの系譜・価格・ベンチマーク動向を最新化・増強
- [GenSparkの基本](topics/part08-specialized-ai-tools/genspark-basics.md): ◯◯の節を最新化・増強
- [主要AIチャットツールのプラン・料金・モデル横断比較(ChatGPT/Gemini/Claude/Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-plan-model-comparison.md): 料金・モデルラインナップの節を2026年7月時点の最新状況に最新化・増強
- [Gem(Geminiのカスタムボット機能)の基本](topics/part06-custom-ai/gemini-gem-feature.md): モデル・利用上限・Personal Intelligence改称などを最新化・増強
- [Cursorの基本(AIコードエディタ)](topics/part08-specialized-ai-tools/cursor-basics.md): 料金・モデル・買収動向の節を最新化・増強
- [MCP(Model Context Protocol)の基本](topics/part09-api-development/mcp-basics.md): 2026-07-28仕様改定・A2Aとの関係・認証セキュリティ実態の節を最新化・増強

## 2026-07-22
- [プロンプトインジェクションとは何か(仕組みと対策)](topics/part04-risk-security/prompt-injection-basics.md): ◯◯の節を最新化・増強
- [AIエージェントとは何か](topics/part11-ai-agents/ai-agent-basics.md): ChatGPT Work・Claude Cowork・Microsoft Autopilots等の新製品とセキュリティインシデント実態を反映して最新化
- [Difyワークフローの基本](topics/part10-nocode-lowcode/dify-workflow-basics.md): ◯◯の節を最新化・増強
- [RAG(検索拡張生成)の基本](topics/part07-data-analysis/rag-basics.md): 「ロングコンテキスト vs RAG」論争や各ツールの2026年アップデートを反映して最新化
- [生成AIによるBPR(業務プロセス再構築)](topics/part12-business-practice/generative-ai-bpr.md): これは何か・仕組み・使いどころ・注意点の節を最新化・増強
- [Function Calling(Tool Calling)の基本](topics/part09-api-development/function-calling-basics.md): OpenAI Responses APIへの移行とGemini 3のthought signatureを反映して最新化・増強
- [Claude(Anthropic)の「プロジェクト」機能の基本](topics/part06-custom-ai/claude-projects-basics.md): プラン別料金・Fable 5のアクセス条件の節を最新化・増強
- [プロンプトにおけるMarkdown活用](topics/part05-prompt-engineering/prompt-markdown-structuring.md): 各社の最新モデル・公式ガイド(GPT-5系・Gemini 3・Claude最新モデル)の推奨内容を最新化・増強
- [コンテキストウィンドウの基本(なぜ大切か・モデル別の違い)](topics/part02-llm-basics/context-window-basics.md): 主要モデルのコンテキストウィンドウ比較の節を最新化・増強
- [生成AIの発展の歴史](topics/part01-ai-basics/ai-history-and-evolution.md): 2026年7月のモデル発表(Grok 4.5・GPT-5.6・Gemini 3.6 Flash)とモデル命名の階層化の節を最新化・増強

## 2026-07-21
- [生成AIに向く業務・向かない業務の切り分け](topics/part12-business-practice/ai-task-suitability.md): AIエージェントの自律性・ガバナンスの節を最新化・増強(ジャギッド・フロンティアの平準化とAI事業者ガイドライン第1.2版を反映)
- [Human in the Loop(人間参加型)の業務設計](topics/part12-business-practice/human-in-the-loop-basics.md): EU AI Actの高リスク義務延期(2027年12月/2028年8月)、日本のAI事業者ガイドライン第1.2版のHITL要求、Meta社内エージェント事故・エージェント型ランサムウェア事例を反映して最新化・増強
- [ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](topics/part07-data-analysis/chatgpt-advanced-data-analysis.md): ファイル「ライブラリ」機能・GPT-5.6・ChatGPT Goを反映して最新化
- [プロンプトの基本構成要素](topics/part05-prompt-engineering/prompt-basic-structure.md): PTCFフレームワークの追加、推論モデルでのステップバイステップ指示の要否、ツール横断の対応表を最新化・増強
- [AIが扱いやすいデータ形式](topics/part07-data-analysis/ai-friendly-data-formats.md): 主要ツールのファイル上限とRAGメタデータのベストプラクティスの節を最新化・増強
- [システムプロンプトの役割と書き方](topics/part05-prompt-engineering/system-prompt-basics.md): ツール横断の対応表とAPI実装の記述を最新化
- [トークンとは何か](topics/part02-llm-basics/what-are-tokens.md): 主要モデルの料金・コンテキストウィンドウ表とAnthropic新トークナイザーの節を最新化(Claude Fable 5・GPT-5.6一般提供などを反映)
- [LLMの仕組み:確率的単語予測と学習プロセス](topics/part02-llm-basics/llm-mechanism-basics.md): 仕組み・背景と実務での使い方の節を最新化・増強(GPT-5.6/Gemini 3.5 Proへのモデル名更新、DPO・RLAIF・MoEの記述を追加)
- [「強いAI・弱いAI」とAI効果、特化型/汎用型AIの基本](topics/part01-ai-basics/strong-weak-ai-and-ai-effect-basics.md): LLM時代の「理解しているか」論争(確率的オウム対創発的能力)とAIウォッシングのリスクを追記して最新化
- [AIの分類と生成AIの位置づけ](topics/part01-ai-basics/ai-classification-and-generative-ai.md): モダリティ別の代表サービス例を現行世代に更新し、エージェントAIとの関係を追加

## 2026-07-20
- [IT・情報通信における生成AI活用事例](topics/part14-industry-cases/it-telecom-ai-use-cases.md): 事例を最新化(Verizon「Claude Code」全社配布・ソフトバンク「SoftVoice」・NTTドコモビジネス×三菱UFJ銀行・NTTデータ×NVIDIAを追加)
- [Anthropic API(Claude API)の基本](topics/part09-api-development/anthropic-api-basics.md): モデルラインナップ・料金・レート制限の節を最新化
- [Perplexityの基本](topics/part08-specialized-ai-tools/perplexity-basics.md): 仕組み・料金・注意点を最新化(Comet無料化とエージェント化、Model Council、Internal Knowledge Search、利用上限騒動を反映)
- [Google Gemini APIの基本](topics/part09-api-development/google-gemini-api-basics.md): モデルラインナップ・料金・無料枠・Vertex AI改称を最新化
- [生成AI業界の主要プレイヤーと動向(資金調達・提携・戦略)](topics/part13-ai-trends/ai-industry-major-players-trends.md): 各社の戦略・提携・資金調達を2026年7月時点に最新化
- [Microsoft Copilotの基本](topics/part03-ai-chat-tools/microsoft-copilot-basics.md): 料金プランの節を最新化(GitHub Copilot Max追加、Copilot Chat無料枠の組織規模別制限を反映)
- [画像生成AIの基本(Midjourney・Stable Diffusion・GPT Image/DALL-E 3などの選び方)](topics/part08-specialized-ai-tools/image-generation-ai-basics.md): モデル世代交代(GPT Image 2・Midjourney V8.1・Nano Banana 2 Lite)を反映して最新化
- [GitHub Copilotの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/github-copilot-basics.md): モデル・料金・競合動向の節を最新化
- [Grok(xAI)の基本](topics/part03-ai-chat-tools/grok-basics.md): SpaceXAIへの再編・Grok 4.5・料金プラン・ディープフェイク問題の進展を反映して最新化
- [DeepSeekの基本](topics/part03-ai-chat-tools/deepseek-basics.md): V4のGA移行・ピーク時課金・他国規制動向の節を最新化

## 2026-07-19
- [GPTsの作り方と公開設定](topics/part06-custom-ai/gpts-creation-basics.md): 作成可能プランの訂正(Team→Business、Go不可)、Canvas・ナレッジ上限、Workspace Agentsとの関係を反映して最新化
- [NotebookLM(Gemini Notebook)の基本](topics/part08-specialized-ai-tools/notebooklm-basics.md): 「Gemini Notebook」への改称(2026-07-16)、料金プランの4段階再編、2026年の新機能を反映して最新化
- [生成AI利用における情報漏洩対策](topics/part04-risk-security/information-leakage-prevention.md): 各ツールの法人向けデータ保護機能、MetaのAIエージェント権限暴走事例、国内最新調査データを反映して最新化
- [Claude(Anthropic)の基本](topics/part03-ai-chat-tools/claude-basics.md): Sonnet 5の既定モデル化、Team席の料金、Claude Cowork・Memory・適応的な推論などを反映して最新化
- [ChatGPTのプラン比較](topics/part03-ai-chat-tools/chatgpt-plan-comparison.md): GPT-5.6(Sol/Terra/Luna)投入とChatGPT Work、日本での広告展開を反映して最新化
- [Google Geminiの基本](topics/part03-ai-chat-tools/google-gemini-basics.md): プラン体系再編(Ultra 5x/20x化等)、モデルラインナップ、NotebookLMの「Gemini Notebook」への改称を反映して最新化
- [OpenAI APIの基本](topics/part09-api-development/openai-api-basics.md): GPT-5.6(Sol/Terra/Luna)へのモデル刷新と料金体系を反映して最新化
- [Difyとは何か](topics/part10-nocode-lowcode/dify-basics.md): Cloud版料金の確定額化、セルフホスト3層構成(Community/Premium/Enterprise)、MCP対応・Agent App等の新機能を反映して最新化

## 2026-07-18
- [海運・港湾業界における生成AI活用事例](topics/part14-industry-cases/maritime-shipping-ai-use-cases.md): 新規執筆(船舶運航最適化・港湾ターミナル自動化・通関書類作成支援を物流・運輸ページと切り分けて整理)
- [NPO・非営利団体における生成AI活用事例](topics/part14-industry-cases/npo-nonprofit-ai-use-cases.md): 新規執筆(助成金申請書作成・ファンドレイジング・多言語相談対応・議事録自動化と非営利団体向け割引プログラムを整理)
- [化学・素材業界における生成AI活用事例](topics/part14-industry-cases/chemical-materials-industry-ai-use-cases.md): 新規執筆(マテリアルズインフォマティクスによる材料開発と、三井化学の生成AIによる新規用途探索・特許検索の事例を整理)
- [製薬業界における生成AI活用事例](topics/part14-industry-cases/pharmaceutical-industry-ai-use-cases.md): 新規執筆(創薬・治験文書作成支援・MR/MSLの実務における生成AI活用を医療・ヘルスケアページと切り分けて整理)
- [ゲーム業界における生成AI活用事例](topics/part14-industry-cases/game-industry-ai-use-cases.md): 新規執筆(NPC対話生成・プロシージャル生成・QAテスト自動化・ローカライズの4領域とGDC 2026調査による業界の否定的な受け止め方を整理)
- [人材育成・研修(L&D)担当における生成AI活用事例](topics/part15-job-role-cases/learning-development-ai-use-cases.md): 新規執筆(研修構成案・ナレーション原稿・ロールプレイ台本のプロンプト例、AIロープレツールとの使い分けを整理)
- [生産管理・SCM(サプライチェーンマネジメント)担当における生成AI活用事例](topics/part15-job-role-cases/production-management-scm-ai-use-cases.md): 新規執筆(専用SCM/需要予測AIと汎用チャットAIの使い分け、特急対応シミュレーション・予実差異コメント・サプライヤーリスクスクリーニングのプロンプト例を整理)

## 2026-07-17
- [美容業界(理美容・エステ・ネイル)における生成AI活用事例](topics/part14-industry-cases/beauty-industry-ai-use-cases.md): 新規執筆(ヘアスタイル・ネイルデザインの提案画像生成、LINE×AIチャットボット予約対応、SNS投稿文生成、口コミ返信、肌診断・パーソナライズ、インバウンド多言語対応を整理)
- [出版・印刷業における生成AI活用事例](topics/part14-industry-cases/publishing-printing-ai-use-cases.md): 新規執筆(原稿校正・海外ライセンス向けマンガ翻訳・表紙デザイン生成・印刷会社の校正審査支援・電子書籍アクセシビリティ・AIナレーションオーディオブックを整理)
- [半導体・電機業界における生成AI活用事例](topics/part14-industry-cases/semiconductor-electronics-ai-use-cases.md): 新規執筆(Part13第1章 製造業。チップ設計支援(EDA AIツール)・ウェハ欠陥検出・ファブ予知保全・データシート生成・サプライチェーン枯渇予測・設計データの機密保護を整理)
- [鉄道業界における生成AI活用事例](topics/part14-industry-cases/railway-industry-ai-use-cases.md): 新規執筆(設備・車両の予知保全、インシデント復旧支援、みどりの窓口・チャットボット、多言語対応、ダイヤ最適化、社内マニュアルの6領域を整理)
- [内部監査職における生成AI活用事例](topics/part15-job-role-cases/internal-audit-ai-use-cases.md): 新規執筆(リスクベース監査計画・証跡サンプリング・監査報告書ドラフト・J-SOX文書化・継続的監査/異常検知と、監査対象部門と同じAIベンダーを使う独立性リスクを整理)
- [総務職における生成AI活用事例](topics/part15-job-role-cases/general-affairs-ai-use-cases.md): 新規執筆(会議室・備品管理のFAQボット化、契約書ファイリング・更新期限管理、来客・郵便物対応の自動化、防災マニュアル改訂などを整理)
- [食品製造業における生成AI活用事例](topics/part14-industry-cases/food-manufacturing-ai-use-cases.md): 新規執筆(異物検査AI・需要予測・新商品開発・食品表示/HACCP文書ドラフト作成を整理)
- [情報セキュリティ担当者(SOC/CISO)における生成AI活用事例](topics/part15-job-role-cases/information-security-ai-use-cases.md): 新規執筆(アラート一次トリアージ、フィッシング解析、インシデントレポート作成、脆弱性優先順位付け、意識向上研修の5シーンとSecurity Copilot等のAI SOCツール比較を整理)
- [デザイナー・クリエイティブ職における生成AI活用事例](topics/part15-job-role-cases/designer-creative-ai-use-cases.md): 新規執筆(ムードボード・Figma AI・ワイヤーフレーム下書き・フィードバック整理・クライアント向けナラティブなどデザイナーの制作フロー特有の活用事例を整理)
- [翻訳・通訳担当における生成AI活用事例](topics/part15-job-role-cases/translation-interpretation-ai-use-cases.md): 新規執筆(DeepL用語集・ポストエディット・Zoom/Teams/Google Meetのリアルタイム通訳機能・字幕/吹き替えツールを整理)

## 2026-07-15
- [プロダクトマネージャー(PdM)職における生成AI活用事例](topics/part15-job-role-cases/product-manager-ai-use-cases.md): 新規執筆(PRDドラフト・フィードバック要約・ユーザーストーリー作成など、企画職と切り分けたPdM特有のAI活用シーンを整理)
- [秘書・エグゼクティブアシスタント職における生成AI活用事例](topics/part15-job-role-cases/executive-assistant-ai-use-cases.md): 新規執筆(日程調整メール・AI日程調整アシスタント・会議前ブリーフィング・受信トレイのトリアージ・お礼状・出張旅程整理・議事録フォローアップ)
- [データアナリスト/BIアナリスト職における生成AI活用事例](topics/part15-job-role-cases/data-analyst-ai-use-cases.md): 新規執筆(text-to-SQL・ダッシュボードのナレーティブ要約・BIツール組み込みAI機能の比較)
- [航空業界における生成AI活用事例](topics/part14-industry-cases/airline-industry-ai-use-cases.md): 新規執筆(顧客対応・収益管理・整備・クルースケジューリング・混雑予測の業種別事例カタログ)
- [保育・幼児教育における生成AI活用事例](topics/part14-industry-cases/childcare-early-education-ai-use-cases.md): 新規執筆(保育記録要約・連絡帳/おたより作成・指導案下書き・シフト作成のAI活用事例カタログ)
- [スポーツ業界における生成AI活用事例](topics/part14-industry-cases/sports-industry-ai-use-cases.md): 新規執筆(MLB Statcast・NBA Inside the Game・Wimbledon×IBM watsonx・楽天AI解説者・Jリーグ/NPB/Bリーグのダイナミックプライシング・ロボット審判/SAOTなどスポーツ業界の実名事例を整理)

## 2026-07-14
- [カスタマーサクセス職における生成AI活用事例](topics/part15-job-role-cases/customer-success-ai-use-cases.md): 新規執筆(ヘルススコア算出・解約予兆検知・QBR資料作成などCS特有の活用シーンとGainsight/ChurnZero等の比較を整理)
- [品質管理・QA職における生成AI活用事例](topics/part15-job-role-cases/quality-assurance-ai-use-cases.md): 新規執筆(ソフトウェアQA・製造業QAの双方における生成AI活用シーンとプロンプト例)
- [アパレル・ファッション業界における生成AI活用事例](topics/part14-industry-cases/apparel-fashion-ai-use-cases.md): 新規執筆(トレンド予測・AI生成モデル画像・バーチャル試着・パーソナルスタイリングの業界特有事例を整理)
- [人材紹介・人材サービス業における生成AI活用事例](topics/part14-industry-cases/staffing-recruiting-industry-ai-use-cases.md): 新規執筆(人材紹介・人材サービス業がAIマッチング・スカウト文面生成・面接調整に生成AIを活用する事例)
- [自動車業界における生成AI活用事例](topics/part14-industry-cases/automotive-industry-ai-use-cases.md): 新規執筆(ディーラーの商談支援・車載AIアシスタント・整備支援・スペックシート作成の実例整理)
- [介護業界における生成AI活用事例](topics/part14-industry-cases/eldercare-ai-use-cases.md): 新規執筆(介護記録・ケアプラン作成支援・家族報告・シフト作成における生成AI活用事例カタログ)

## 2026-07-13
- [情報システム(IT)部門における生成AI活用事例](topics/part15-job-role-cases/information-systems-ai-use-cases.md): 新規執筆(社内ヘルプデスクのRAG型FAQボット化、障害対応のログ解析・インシデント要約、シャドーAIの可視化・OAuth棚卸し、手順書自動生成、ライセンス・コスト管理を整理)
- [広報・PR職における生成AI活用事例](topics/part15-job-role-cases/pr-communications-ai-use-cases.md): 新規執筆(プレスリリース・Q&A作成・メディアモニタリング・危機管理広報・IR資料等のプロンプト例とマーケティング職とのすみ分け)
- [エネルギー・電力・インフラにおける生成AI活用事例](topics/part14-industry-cases/energy-infrastructure-ai-use-cases.md): 新規執筆(Part13第12章「その他・未分類」、電力・ガス事業者の設備保全・需要予測・顧客対応・規制対応事例)
- [購買・調達職における生成AI活用事例](topics/part15-job-role-cases/procurement-ai-use-cases.md): 新規執筆(RFP/RFQ作成、見積比較、サプライヤーリスク評価、契約一次レビュー、価格交渉準備、支出分析のプロンプト例と主要調達プラットフォームのAI機能比較)
- [農業における生成AI活用事例](topics/part14-industry-cases/agriculture-ai-use-cases.md): 新規執筆(Part13第12章その他・未分類。営農相談チャットボット・病害虫診断の説明生成・補助金申請書類ドラフト・需要予測レポート・EC商品説明文の5領域を整理)
- [外食・フードサービス業における生成AI活用事例](topics/part14-industry-cases/food-service-ai-use-cases.md): 新規執筆(電話予約対応・需要予測に基づく発注量算出・シフト作成・メニュー開発・多言語メニュー/口コミ返信/SNS販促文の5領域を整理)

## 2026-07-11
- [生成AIは人間をどこまで超えたか:主要ベンチマークで見る到達点と限界(2026年時点)](topics/part13-ai-trends/ai-benchmark-performance-research.md): 未整形のまま放置されていたベンチマーク調査メモを教材ページの型に再構成し、2026年7月時点の最新スコアに更新

## 2026-07-07
- [フレーム問題・シンボルグラウンディング問題とチューリングテスト](topics/part01-ai-basics/classic-ai-problems-and-turing-test.md): 新規執筆(AI哲学の古典的3問題とAIエージェント・ハルシネーション・GPT-4.5のチューリングテスト合格報告との関連整理)
- [主要AIチャットツールのエージェント機能・スケジュールタスク比較(ChatGPT Agent/Tasks・Gemini Spark・Copilot Cowork・Claude Cowork)](topics/part03-ai-chat-tools/ai-chat-tools-agent-tasks-comparison.md): 新規執筆(4社のエージェントモード・スケジュールタスクの名称・対応プラン・料金比較表、Gemini Sparkの日本未提供、「Cowork」名称の重複に関する注意点)
- [主要AIチャットツールのCanvas/Artifacts機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-canvas-artifacts-comparison.md): 新規執筆(4ツールの表示位置・起動方法・共同編集/共有・エクスポート先・対応プランの比較表、Copilot Canvas(Project Firenze)との違い)
- [主要AIチャットツールのデータ分析機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-data-analysis-comparison.md): 新規執筆(ChatGPT/Gemini/Claude/Copilotのデータ分析機能をツール横断で比較)
- [主要AIチャットツールの画像生成機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-image-generation-comparison.md): 新規執筆(ChatGPT/Gemini/Copilot内蔵の画像生成機能とClaudeの非対応・代替手段の横並び比較、プラン別の生成枚数・解像度・商用利用補償、日本語対応度、コピペ用プロンプトの型、専業画像生成AIとの使い分け軸)
- [主要AIチャットツールのメモリ・プロジェクト機能比較(Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-memory-and-context-comparison.md): 新規執筆(Gemini/Claude/Microsoft Copilotのメモリ・プロジェクト系機能の横断比較)
- [Gemini・Claude・Copilotの初期設定とデータ利用オプトアウト比較](topics/part03-ai-chat-tools/ai-chat-tools-privacy-and-setup-comparison.md): 新規執筆(Gemini/Claude/Copilotの学習利用オプトアウトとカスタム指示の設定場所・既定値を整理し、ChatGPTを含む4ツール横断の比較表を追加)
- [主要AIチャットツールの音声対話機能比較(Advanced Voice Mode・Gemini Live等)](topics/part03-ai-chat-tools/ai-chat-tools-voice-comparison.md): 新規執筆(ChatGPT/Gemini/Claude/Copilotの音声対話機能をツール横断で比較、対応言語・無料利用可否・画面共有機能の比較表、起動手順、ロールプレイ用コピペ指示文)
- [主要AIチャットツールのWeb検索機能比較(ChatGPT・Gemini・Claude・Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-web-search-comparison.md): 新規執筆(4ツールの検索エンジン・手動切替場所・利用制限・出典表示方法の比較表、Perplexity等の検索特化型AIとの使い分け)
- [AI生成コンテンツの検出・電子透かし(C2PA・SynthIDなど)の基本](topics/part04-risk-security/ai-content-detection-and-watermarking-basics.md): 新規執筆(C2PA/Content Credentialsとの来歴方式、SynthIDの透かし方式、AI検出ツールの誤判定リスクを整理)
- [社内AI利用ガイドラインの作り方](topics/part04-risk-security/ai-internal-guideline-basics.md): 新規執筆(AI事業者ガイドライン第1.2版・JDLA生成AI利用ガイドライン・IPAテキスト生成AI導入運用ガイドラインの使い分け、盛り込むべき項目、コピペ用見出し骨子)
- [Gem・Claude Projects・Copilotエージェントのプロンプトインジェクション対策](topics/part06-custom-ai/custom-ai-cross-tool-prompt-injection-defense.md): 新規執筆(ナレッジファイル経由・接続先経由の2つの攻撃経路、GeminiJack等の実例、防御的指示文テンプレート)
- [RAGの評価方法(RAGAS・LLM-as-a-Judgeなど)](topics/part07-data-analysis/rag-evaluation-basics.md): 新規執筆(検索と生成の失敗を切り分ける評価の考え方、RAGAS/LLM-as-a-judgeの使い分け)
- [量子化(モデル軽量化)の基本](topics/part08-specialized-ai-tools/quantization-basics.md): 新規執筆(GGUF/GPTQ/AWQ等の方式比較、Q4_K_M等の表記の読み方、PTQ/QATの違い、用途別の量子化レベル選定基準)
- [A2A(Agent2Agent)プロトコルの基本](topics/part09-api-development/a2a-protocol-basics.md): 新規執筆(エージェント間連携の標準規格、MCPとの役割分担)
- [法務職における生成AI活用事例](topics/part15-job-role-cases/legal-ai-use-cases.md): 新規執筆(契約書レビュー・ドラフト作成・法令調査・社内FAQ・研修資料・平易な要約のプロンプト例、LegalOn Cloud/GVA assist(OLGA)/Harvey/Robin AIと汎用AIの使い分け、法律分野特有のハルシネーションと情報漏洩の注意点)
- [研究開発(R&D)職における生成AI活用事例](topics/part15-job-role-cases/rd-ai-use-cases.md): 新規執筆(文献調査・実験計画補助・データ分析・特許調査・特許明細書ドラフト等の活用シーン別プロンプト例、Elicit/Consensus/SciSpaceの比較、学術論文の捏造引用増加と未公開発明情報入力による特許新規性喪失リスクを整理)
- [生成AIの最新モデル動向(2026年:主要モデルの進化とベンチマークの見方)](topics/part13-ai-trends/ai-model-trends-basics.md): 新規執筆(主要ラボのモデル系譜と更新頻度、ベンチマークの読み方、乗り換え判断チェックリスト)
- [生成AIのマルチモーダル化の動向(Omniモデル・統合マルチモーダルAI)](topics/part13-ai-trends/multimodal-ai-trends.md): 新規執筆(GPT-4oを起点としたネイティブ・マルチモーダルの経緯、2026年のGemini Omni・Qwen3.5-Omniなど「Omniモデル」の動向、統合モデルと専門特化ツールの使い分け基準)

## 2026-07-06
- [AIの3つのブームと「冬の時代」――生成AIブームは何が違うのか](topics/part01-ai-basics/ai-boom-history-and-ai-winters.md): 新規執筆(ダートマス会議・フレーム問題・エキスパートシステム・シンボルグラウンディング問題による2度のAIの冬と、生成AIブームへの教訓)
- [AIプロジェクトの進め方と評価指標の基礎](topics/part01-ai-basics/ai-project-and-evaluation-basics.md): 新規執筆(教師データ・アノテーションの内製/外注、過学習の原因と対策、正解率/適合率/再現率/F1の業務目線での使い分け、PoCの進め方とよくある失敗パターン)
- [認識系AIの応用(画像認識・音声認識・従来型自然言語処理)](topics/part01-ai-basics/recognition-ai-applications.md): 新規執筆(画像認識の4タスク・音声認識・従来型NLP・異常検知・需要予測の仕組みと業務活用事例、生成AIとの使い分け)
- [「強いAI・弱いAI」とAI効果、特化型/汎用型AIの基本](topics/part01-ai-basics/strong-weak-ai-and-ai-effect-basics.md): 新規執筆(サールの中国語の部屋論法、AI効果、特化型/汎用型AIの整理と現行LLMの位置づけ)
- [Transformer・Attention機構とスケーリング則の基本](topics/part02-llm-basics/transformer-attention-and-scaling-laws.md): 新規執筆(RNN/LSTMの限界とAttention機構による並列処理・長文脈対応、Self-Attention/Multi-Head Attention/Positional Encodingの役割、Chinchilla則とテスト時計算という第4の軸、2026年時点の「スケーリングの壁」論争)
- [主要AIチャットツールのプラン・料金・モデル横断比較(ChatGPT/Gemini/Claude/Copilot)](topics/part03-ai-chat-tools/ai-chat-tools-plan-model-comparison.md): 新規執筆(4ツールの無料・個人有料・法人プランの料金とモデルラインナップの横並び比較、乗り換え判断基準)
- [ChatGPTの音声(Advanced Voice Mode)機能](topics/part03-ai-chat-tools/chatgpt-voice-mode-feature.md): 新規執筆(音声ネイティブモデルによる低遅延・感情表現、起動方法、Gemini Live/Copilot Voice/Claudeとのツール横断比較、プラン別利用制限)
- [ジェイルブレイク(脱獄)とは何か・対策](topics/part04-risk-security/jailbreak-basics.md): 新規執筆(DAN・Skeleton Key等のロールプレイ型、Crescendo攻撃・Many-shot jailbreaking等の段階的攻撃、エンコーディング型手口とChatGPT/Claude/Gemini/Copilotの防御機能比較)
- [シャドーAI(無許可利用)対策](topics/part04-risk-security/shadow-ai-basics.md): 新規執筆(無許可利用が起きる背景、ガートナージャパン等の実態調査データ、対応アプローチの比較、可視化・承認・分業の3ステップとコピペ用ガイドライン文面)
- [プロンプトの検証・反復改善の進め方(テストケース設計とバージョン管理)](topics/part05-prompt-engineering/prompt-testing-and-iteration.md): 新規執筆(テストケース設計、A/Bでのバリアント比較、モデルアップグレード時の再検証、軽量バージョン管理の進め方)
- [システムプロンプトの役割と書き方](topics/part05-prompt-engineering/system-prompt-basics.md): 新規執筆(通常プロンプトとの違い、OpenAI/Anthropic/Gemini APIの実装比較、ChatGPT/Claude/Gemini/Copilot/Difyの設定場所とコピペ用テンプレート)
- [Microsoft Copilot Studioによるカスタムエージェント作成の基本](topics/part06-custom-ai/copilot-agent-builder-basics.md): 新規執筆(エージェントビルダーとCopilot Studioの違い、作成手順、Copilotクレジット料金体系、GPTs/Gem/Claude Projectsとの対応表)
- [カスタムAIの基礎(共通設計原則)](topics/part06-custom-ai/custom-ai-design-principles.md): 新規執筆(GPTs/Gem/Claude Projects/Copilot Agent Builder共通の設計原則、作るべきか否かの判断基準、野良AI乱立対策、ツール横断の指示文テンプレート)
- [GraphRAG・Agentic RAGの基本(発展形RAGの選び方)](topics/part07-data-analysis/graphrag-and-agentic-rag-basics.md): 新規執筆(通常RAGとの3方向比較表、導入判断チェックリスト、Microsoft GraphRAG/LangGraph/Difyでの実装手段)
- [Reranking(再ランク付け)の基本](topics/part07-data-analysis/reranking-basics.md): 新規執筆(bi-encoder/cross-encoderの違い、Cohere Rerank・Jina・Voyage・BGE・日本語OSSリランカーの比較、Difyでの設定手順)
- [セマンティック検索の基本](topics/part07-data-analysis/semantic-search-basics.md): 新規執筆(キーワード検索とセマンティック検索の比較、ハイブリッド検索の考え方と業務での使い分け)
- [音声・音楽生成AIの基本(Suno・Udio・ElevenLabsなどの選び方)](topics/part08-specialized-ai-tools/audio-music-generation-ai-basics.md): 新規執筆(音楽生成AIと音声合成・音声クローンAIの違い、Suno/Udio/ElevenLabsの2026年7月時点の料金・機能比較、研修ナレーション・広告BGM・多言語吹き替えの業務活用、著作権訴訟の現況と音声なりすまし詐欺への注意点)
- [Clineの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/cline-basics.md): 新規執筆(OSS・BYOKというCopilotとは異なる料金構造、Plan/Actモード、GitHub Copilot/Cursor/Windsurfとの比較)
- [Cursorの基本(AIコードエディタ)](topics/part08-specialized-ai-tools/cursor-basics.md): 新規執筆(Tab補完・Chat・Agent・Composer等の主要機能、複数モデル対応、2026年6月時点の料金プラン、GitHub Copilot/Windsurf/Clineとの比較、SpaceXによる買収動向)
- [Hugging Faceの基本(AIモデル・データセットのハブ)](topics/part08-specialized-ai-tools/huggingface-basics.md): 新規執筆(Models/Datasets/Spacesの3構成、モデルカードでのライセンス・Gated確認、ローカルLLMツールとの関係、Free/PRO/Team/Enterpriseの料金プラン)
- [画像生成AIの基本(Midjourney・Stable Diffusion・GPT Image/DALL-E 3などの選び方)](topics/part08-specialized-ai-tools/image-generation-ai-basics.md): 新規執筆(主要ツールの比較・プロンプト例・料金・DALL-E3のGPT Imageへの移行を整理)
- [特化型AIツールの選び方(用途別マップと比較)](topics/part08-specialized-ai-tools/specialized-ai-tools-selection-guide.md): 新規執筆(Part8各章の代表ツールを課題の入口から逆引きできる用途別選定マップ、カテゴリ間比較表、汎用チャットAIとの機能対応表)
- [動画生成AIの基本(Sora・Runway・Luma Dream Machine・Klingなどの選び方)](topics/part08-specialized-ai-tools/video-generation-ai-basics.md): 新規執筆(Sora/Runway/Luma Dream Machine/Kling AIの最新モデル・料金比較、Soraのサービス終了スケジュール、著作権・肖像権の注意点)
- [Windsurfの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/windsurf-basics.md): 新規執筆(OpenAI買収交渉決裂→Google技術ライセンス→Cognition買収という経緯、2026年6月のDevin Desktopへの改称、最新料金プラン、Cursor/Copilot/Clineとの比較)
- [業務システム・SaaSとのAI API連携の基本(kintone・Slack・Excel/Power Automate等)](topics/part09-api-development/business-system-api-integration-basics.md): 新規執筆(3つの連携経路の使い分け、kintone/Slack/Power Automateの実装例、Salesforceでの公式AI機能優先の考え方)
- [Google Gemini APIの基本](topics/part09-api-development/google-gemini-api-basics.md): 新規執筆(Gemini.appとAPIの違い、Google AI Studio/Vertex AI経由の2入口、APIキー取得手順、モデル指定(Pro/Flash/Flash-Lite)、料金体系、OpenAI/Anthropic APIとの3社比較表)
- [n8n・Make・Zapierの比較と使い分け](topics/part10-nocode-lowcode/automation-tools-comparison.md): 新規執筆(料金モデル・セルフホスト可否・学習コスト・AI機能・日本語対応の横並び比較表、「うちの会社ならどれ」判断チェックリストと業務シーン別のおすすめ)
- [ノーコードでのAIエージェント構築(Dify・n8n・Makeでの実務例)](topics/part10-nocode-lowcode/nocode-ai-agent-building.md): 新規執筆(Dify/n8n/MakeそれぞれのAIエージェント構築方法の比較、問い合わせ自動振り分け・社内ITヘルプデスクの実務例)
- [生成AI導入の社内展開・浸透のすすめ方](topics/part12-business-practice/ai-adoption-rollout-basics.md): 新規執筆(段階的ロールアウト設計、AIチャンピオン制度の作り方、研修設計、利用ガイドラインとの連携、利用率・継続率のモニタリング)
- [生成AIによる画像・ビジュアル作成の実務活用(資料・広告・SNS用画像)](topics/part12-business-practice/ai-image-and-visual-creation-for-business.md): 新規執筆(スライド表紙・SNSバナー・アイコンセット・製品モックアップ等、業務での画像生成活用とツール横断の商用利用条件・著作権注意点を整理)
- [バックオフィス職における生成AI活用](topics/part15-job-role-cases/backoffice-ai-use-cases.md): 新規執筆(人事・総務・経理・法務の職種別ユースケースとコピペ用プロンプト例)
- [カスタマーサポート職における生成AI活用事例](topics/part15-job-role-cases/customer-support-ai-use-cases.md): 新規執筆(RAG一次対応チャットボット、エージェントアシスト、通話要約とCRM入力、感情分析・エスカレーション、多言語対応、応対品質レビューの6場面とプロンプト例)
- [経理・財務職における生成AI活用事例](topics/part15-job-role-cases/finance-accounting-ai-use-cases.md): 新規執筆(AI-OCRによる証憑データ化、予実差異コメント・契約書レビューのプロンプト例、電帳法・インボイス制度対応の留意点)
- [人事(HR)職における生成AI活用事例](topics/part15-job-role-cases/hr-ai-use-cases.md): 新規執筆(求人票・面接質問・オンボーディング資料作成、社内規程Q&Aチャットボット、評価コメント支援、候補者個人情報・差別リスクの留意点)
- [Human in the Loop(人間参加型)の業務設計](topics/part12-business-practice/human-in-the-loop-basics.md): 新規執筆(HITL/HOTL/HOOTLの自動化スペクトラム、リスク×精度による確認強度の設計、Dify Human InputノードやSlack承認フローの実装)
- [マーケティング職における生成AI活用](topics/part15-job-role-cases/marketing-ai-use-cases.md): 新規執筆(マーケティング業務フェーズ別のAI活用マップと広告コピー・SNS投稿・ペルソナ設計・記事構成案のプロンプト例)
- [企画職における生成AI活用](topics/part15-job-role-cases/planning-ai-use-cases.md): 新規執筆(発散/収束フェーズ別のAI活用マップ、SCAMPER法での壁打ち、TAM/SAM/SOMでの市場規模仮説作成、シナリオ分析プロンプト例)
- [営業職における生成AI活用](topics/part15-job-role-cases/sales-ai-use-cases.md): 新規執筆(商談準備→提案→フォロー→CRM管理の業務フェーズ別AI活用マップ、商談解析ツール・SFA組み込みAIの整理)
- [生成AI導入による組織構造・マネジメントへの影響](topics/part13-ai-trends/generative-ai-organizational-impact.md): 新規執筆(スパン・オブ・コントロールの拡大と組織フラット化、CAIO等の新設役職、管理職の関与度が活用度を左右するというGallup調査、日本企業のAIチャンピオン制度事例)
- [建設・不動産における生成AI活用事例](topics/part14-industry-cases/construction-realestate-ai-use-cases.md): 新規執筆(施工計画書・物件広告文・契約書チェック・顧客対応・安全管理の5領域を実在企業の事例で整理)
- [教育における生成AI活用事例](topics/part14-industry-cases/education-ai-use-cases.md): 新規執筆(教材作成・個別指導・採点自動化・学校事務/入試業務の実例カタログ)
- [金融・保険における生成AI活用事例](topics/part14-industry-cases/finance-insurance-ai-use-cases.md): 新規執筆(融資審査・コンプライアンス不正検知・コールセンター・レポート作成・保険査定の実名事例カタログ)
- [医療・ヘルスケアにおける生成AI活用事例](topics/part14-industry-cases/healthcare-ai-use-cases.md): 新規執筆(アンビエントAIスクライブ・エビデンス検索・患者対応・画像診断支援・医薬品開発の実名事例カタログ)
- [宿泊・観光業における生成AI活用事例](topics/part14-industry-cases/hospitality-tourism-ai-use-cases.md): 新規執筆(多言語コンシェルジュ・口コミ返信・旅程提案・レベニューマネジメントの事例カタログ)
- [IT・情報通信における生成AI活用事例](topics/part14-industry-cases/it-telecom-ai-use-cases.md): 新規執筆(社内ヘルプデスク・コーディング支援AI全社展開・カスタマーサポート・ナレッジ管理・ネットワーク保守の実名事例カタログ)
- [物流・運輸における生成AI活用事例](topics/part14-industry-cases/logistics-transportation-ai-use-cases.md): 新規執筆(配送最適化・問い合わせ対応・マニュアル整備の3業務別に、Amazon「DeepFleet」・日本通運「DCX」出荷予測・ヤマト運輸「AIオペレータ」・DHL「myDHLi」/HappyRobot・NIPPON EXPRESSホールディングスのグループ内生成AI導入事例を整理)
- [製造業における生成AI活用事例](topics/part14-industry-cases/manufacturing-ai-use-cases.md): 新規執筆(Part13の最初のページ。設計・生産計画・品質管理・保守・技能伝承の5工程別にトヨタ・キッコーマン・日本精工・ダイキン工業/日立製作所・コニカミノルタの実事例を整理)
- [メディア・広告・エンタメにおける生成AI活用事例](topics/part14-industry-cases/media-entertainment-ai-use-cases.md): 新規執筆(電通デジタル・WPP・朝日新聞・AP通信・Ubisoft・Netflix・Lionsgate・TBS×ElevenLabs等の実名事例と、Sora 2問題・Studio Ghibli騒動を巡る著作権議論を整理)
- [士業・専門サービスにおける生成AI活用事例](topics/part14-industry-cases/professional-services-ai-use-cases.md): 新規執筆(法務・会計監査・コンサルティングの3分野別に、LegalOn Technologies「LegalForce」・Harvey・EY新日本「Document Intelligence Platform」・PwC Japan有限責任監査法人のJ-SOX生成AI活用・McKinsey「Lilli」の導入事例を整理)
- [公共・自治体における生成AI活用事例](topics/part14-industry-cases/public-sector-ai-use-cases.md): 新規執筆(住民対応・議事録/行政文書作成・議会答弁作成・政策リサーチ・職員向け業務効率化の実在事例カタログ)
- [小売・流通・ECにおける生成AI活用事例](topics/part14-industry-cases/retail-ai-use-cases.md): 新規執筆(Part13の最初のページ。楽天RMS AIアシスタント・メルカリAIアシスト・トライアルホールディングスのリテールAIカメラ・Amazon Rufus・Walmart Sparky・ZOZOの生成AI全社活用の6事例を業務領域別に整理)
- [Claude(Anthropic)の「プロジェクト」機能の基本](topics/part06-custom-ai/claude-projects-basics.md): 新規執筆(カスタム指示・ナレッジ・会話履歴の統合、容量上限とRAGモードへの自動切り替え、GPTs/Gemとの比較表、Team/Enterpriseでの共有設定)
- [日本における生成AI動向(採用状況・主要プレイヤー・政策)](topics/part13-ai-trends/japan-generative-ai-landscape.md): 新規執筆(帝国データバンクの企業導入率34.5%調査、総務省の個人利用率国際比較、NTT/富士通/NEC/ソフトバンク/Sakana AI等の国内主要プレイヤーの位置づけ、海外製汎用ツールとの使い分け判断軸)
- [GitHub Copilotの基本(コーディング支援AI)](topics/part08-specialized-ai-tools/github-copilot-basics.md): 新規執筆(コード補完→Chat→Agent Mode→自律型coding agentへの機能進化、2026年6月のAI Credits従量課金移行後の料金プラン、Cursor/Windsurf/Clineとの比較、非エンジニア向け導入判断ポイント)
- [モデルの種類と選び方(マルチモーダル・パラメータ数・SLM・VLM)](topics/part02-llm-basics/model-types-and-selection-basics.md): 新規執筆(パラメータ数と性能・コストのトレードオフ、SLMが選ばれる理由、マルチモーダル/VLMの業務活用、主要モデルの規模・料金比較表、モデル名から世代を読み取るコツ)
- [機械学習の基礎(教師あり学習・教師なし学習・強化学習)](topics/part01-ai-basics/machine-learning-basics.md): 新規執筆(教師あり/教師なし/強化学習の違いと業務での使い分け、代表アルゴリズムの概要、LLMが3手法を工程ごとに組み合わせて作られている位置づけ)
- [ディープラーニング(深層学習)の基礎](topics/part01-ai-basics/deep-learning-basics.md): 新規執筆(ニューラルネットワーク・活性化関数・誤差逆伝播・勾配消失・GPUの役割・CNN/RNNの登場、生成AIブームとGPU投資競争へのつながり)
- [ファインチューニング・RAG・プロンプトの使い分け](topics/part02-llm-basics/finetuning-vs-rag-vs-prompting.md): 新規執筆(3手法の比較表と判断フロー、OpenAIのFine-tuning API終了(2026年5月)等の最新動向、ファインチューニングは知識追加ではなく口調・形式の矯正に向くという実務上の誤解の整理)
- [ガードレール(生成AIの入出力安全対策)の基本](topics/part04-risk-security/ai-guardrails-basics.md): 新規執筆(入力フィルタ・システムプロンプト制約・出力フィルタ・専用分類モデルの4分類、OpenAI Moderation API/Azure AI Content Safety/Llama Guard/NeMo Guardrails/Anthropic Constitutional Classifiersの比較、多層防御の考え方)
- [自己整合性(Self-Consistency)プロンプティング](topics/part05-prompt-engineering/self-consistency-prompting.md): 新規執筆(複数回答の多数決による精度向上の仕組み、1チャット完結版・複数回投げる版・API並列版の3つの再現方法、推論モデル台頭による位置づけの変化)
- [Anthropic API(Claude API)の基本](topics/part09-api-development/anthropic-api-basics.md): 新規執筆(Claude.aiとAPIの契約の違い、Messages APIの呼び出し方とAPIキー取得手順、料金体系、Tool Use/Extended Thinking/Prompt Caching/Batch APIの概要、OpenAI APIとの比較表)
- [ChatGPTのエージェント機能(ChatGPT Agent)とスケジュールタスク(Tasks)](topics/part02-chatgpt-basics/chatgpt-agent-mode-feature.md): 新規執筆(Operator・Deep Researchが統合された経緯、仮想ブラウザでの自律操作とTasks(スケジュール実行)の違い、対応プラン・クレジット制の利用上限、プロンプトインジェクションが「解決しきれない」とするOpenAIの見解を含む注意点)
- [Embedding(埋め込み)とは何か](topics/part06-data-analysis/embedding-basics.md): 新規執筆(文章を意味の近さで比較できる数値ベクトルに変換する仕組み、セマンティック検索・重複検知・クラスタリングへの応用、埋め込みモデル間の非互換性という落とし穴、OpenAI/Google/Cohere等の主要モデル比較表)
- [Zapierの基本](topics/part09-nocode-lowcode/zapier-basics.md): 新規執筆(Zapという基本単位と9,000以上のアプリ連携、Zapier Copilot・Zapier Agents(旧Zapier Central)・AI ActionsといったAI関連機能、n8n/Make/Difyとの比較表、タスク課金の料金プラン、フォーム回答のAI分類→Slack通知の実装例)
- [Grok(xAI)の基本](topics/part07-other-llm-tools/grok-basics.md): 新規執筆(xAIのGrokの位置づけとX連携、モデレーション方針を巡る過去の炎上事例、SuperGrok等の料金プラン、ChatGPT/Claude/Geminiとの比較表、日本での利用状況)
- [生成AI導入のROI測定・効果測定の考え方](topics/part10-business-practice/ai-roi-measurement.md): 新規執筆(MIT NANDA「95%のパイロットが測定可能なリターンを生んでいない」調査とGartner・McKinseyの導入率/価値創出率ギャップの整理、個人・チーム/プロセス・組織の3階層ROI測定フレームワーク、先行指標と遅行指標の使い分け、コピペで使えるROI測定ワークシート、ベースライン欠如・隠れコスト・生存者バイアスなどの測定上の落とし穴)
- [コンテキストウィンドウの基本(なぜ大切か・モデル別の違い)](topics/part01-ai-llm-basics/context-window-basics.md): 新規執筆(コンテキストウィンドウの定義とトークン・RAGとの関係、Lost in the Middle/コンテキスト腐敗(context rot)という精度劣化現象、OpenAI/Anthropic/Google/xAI/Metaのモデル別コンテキストウィンドウ比較表、モデル上限とアプリ・契約プラン上限の違い、限界を見分けるサインと対処法)
- [プロンプトインジェクションとは何か(仕組みと対策)](topics/part03-risk-security/prompt-injection-basics.md): 新規執筆(直接的/間接的プロンプトインジェクションの区別とジェイルブレイクとの違い、Simon Willisonの「悪の三要素」によるリスク判断基準、EchoLeak(Microsoft 365 Copilot)の実例、ChatGPT/Claude/Copilot/Geminiの防御機能と確認ポイント)
- [推論モデル(Reasoning Model)とは何か](topics/part01-ai-llm-basics/reasoning-model-basics.md): 新規執筆(即答モデルとの対比による定義、OpenAI o1を起点とする経緯、2026年7月時点のOpenAI/Anthropic/Google/DeepSeekの即答・推論モデル対応表、タスク別使い分け表、主要ツールでの切り替え場所、思考トークンの課金の仕組み、推論モデルでもハルシネーションが減らない点の注意)
- [生成AI業界の主要プレイヤーと動向(資金調達・提携・戦略)](topics/part11-ai-trends/ai-industry-major-players-trends.md): 新規執筆(OpenAI・Google・Anthropic・Microsoft・Amazon・Meta・xAIの立ち位置の違い、2026年4〜5月の主要提携(Microsoft-OpenAI・Google-Anthropic・Amazon-Anthropic・SoftBank-OpenAI・SpaceX-xAI等)、資金調達の規模感、ベンダー選定の判断軸)
- [生成AI時代の働き方とスキルの変化](topics/part11-ai-trends/ai-era-work-and-skills.md): 新規執筆(代替されやすい/されにくい業務タスクの傾向、AI Divide(AI活用格差)の実態、プロンプトエンジニアリングの基礎リテラシー化、職種別の変化の比較表、個人のリテラシー向上策と企業のリスキリング支援制度)
- [Makeの基本](topics/part09-nocode-lowcode/make-basics.md): 新規執筆(シナリオ・モジュールという基本単位、Integromatからのリブランド経緯、AIモジュールとMake AI Agents、n8n/Dify/Zapierとの比較表、2025年8月のオペレーション→クレジット課金変更、フォーム回答のAI分類→スプレッドシート記録の実装例)
- [DifyのAPI連携(作ったアプリを外部システムから呼び出す)](topics/part09-nocode-lowcode/dify-api-integration.md): 新規執筆(APIキー発行手順、chat-messages/completion-messages/workflows/runの使い分け、curl・GAS連携の実装例、埋め込みウィジェット・n8n連携との違い、APIキー管理とレート制限の注意点)
- [ローカルLLMの基本(自社PC・サーバーで動かす生成AI)](topics/part07-other-llm-tools/local-llm-basics.md): 新規執筆(オープンウェイトモデルを自社機材で動かす仕組み、Ollama/LM Studioの使い方、パラメータ数とPCスペックの目安、クラウドAPIとの比較表、Llama/Gemma/Mistral/DeepSeek/Qwen/gpt-ossのライセンス比較)
- [GenSparkの基本](topics/part07-other-llm-tools/genspark-basics.md): 新規執筆(Mixture-of-Agentsアーキテクチャ、Sparkpage・Super Agent・AI Slides/Sheets/Docs・Call For Me等の機能、Perplexity/ChatGPT/Geminiとの比較表、料金プラン、日本語対応状況と注意点)
- [プロンプトテンプレート化(変数管理・再利用のコツ)](topics/part04-prompt-engineering/prompt-templating.md): 新規執筆(変数プレースホルダーによるプロンプトの再利用・属人化防止、議事録要約/メール返信/レビューのコピペ用テンプレート3種、ChatGPT/Claude/Gemini/Difyの対応表)
- [タスク分解プロンプティング(複雑な依頼をステップに分ける技法)](topics/part04-prompt-engineering/task-decomposition-prompting.md): 新規執筆(巨大な依頼を工程に分けて段階処理する技法。CoT/ReActとの粒度の違い、1メッセージ内明示型・複数ターン型・Dify/n8nノード分解型の実例)
- [ベクトルデータベースの基本(Embeddingとの関係)](topics/part06-data-analysis/vector-database-basics.md): 新規執筆(キーワード検索との違い、コサイン類似度・近似最近傍探索(ANN)の仕組み、Pinecone/Weaviate/Qdrant/Chroma/pgvector/Dify内蔵DBの比較表、自分で構築が必要なケースと意識不要なケースの区別、料金モデル、Embeddingモデル変更時の再ベクトル化に関する注意点)
- [点数法(ルーブリック採点)プロンプティング](topics/part04-prompt-engineering/rubric-scoring-prompting.md): 新規執筆(評価観点を数値基準化して自己採点・改善させる技法、LLM-as-a-judgeとG-Evalの知見、使いどころ判断基準、自己採点・比較採点・基準作成のコピペ例、Dify/n8nでの生成→採点→分岐の実装イメージ、自己評価バイアスの注意点)
- [GAS(Google Apps Script)からのAI API連携](topics/part08-api-development/gas-ai-api-integration.md): 新規執筆(UrlFetchApp・PropertiesServiceによるAPIキー管理、カスタム関数の実装例、OpenAI/Gemini/Claude呼び出しの違い、Gmail自動下書き・Docs要約への応用、実行時間制限・再計算による予期しない課金への注意点)
- [RAGの精度を上げる方法](topics/part06-data-analysis/rag-accuracy-improvement.md): 新規執筆(チャンキング・ハイブリッド検索・リランキング・クエリ書き換え・メタデータフィルタリングの5レバーと症状別診断テーブル、Difyでの具体的な設定手順、ゴールデンセットによる精度評価の方法)
- [JSONモード・Structured Outputsの基本](topics/part08-api-development/json-mode-structured-outputs.md): 新規執筆(JSONモードとStructured Outputsの違い、制約付きデコーディングの仕組み、Function Callingとの役割の区別、OpenAI/Anthropic/Geminiのパラメータ対応表とコピペ用最小例)
- [n8nの基本](topics/part09-nocode-lowcode/n8n-basics.md): 新規執筆(ノードベースのワークフロー自動化、AI Agentノード・LangChain統合、セルフホスト/クラウドの違い、Dify/Zapier/Makeとの比較表、Gmail要約→Slack通知の実装例)
- [ReAct(Reasoning and Acting)プロンプティング](topics/part04-prompt-engineering/react-prompting.md): 新規執筆(Thought→Action→Observationループの仕組みと原論文の評価結果、CoT/ToTとの比較表、コピペ用テンプレート2種、ChatGPT/Claude/Gemini/LangChainでの対応付け)
- [Perplexityの基本](topics/part07-other-llm-tools/perplexity-basics.md): 新規執筆(検索特化型AIというカテゴリの位置づけ、Sonarモデル・Pro Search・Focus・Deep Research・Spaces・Cometブラウザ、料金プラン、ChatGPT/Gemini検索機能との使い分け)
- [ChatGPTのWeb検索機能](topics/part02-chatgpt-basics/chatgpt-web-search-feature.md): 新規執筆(Bing・OAI-SearchBotによる仕組み、自動判定と手動オンの手順、Deep Researchとの使い分け、Gemini/Copilot/Perplexityとの対応表)
- [ChatGPTの画像生成機能](topics/part02-chatgpt-basics/chatgpt-image-generation-feature.md): 新規執筆(DALL-E 3からGPT Image 2への進化、会話形式での反復編集、C2PAによる出所証明、プラン別上限、業務用プロンプト例、Gemini/Copilot/Midjourneyとの比較)
- [DeepSeekの基本](topics/part07-other-llm-tools/deepseek-basics.md): 新規執筆(オープンウェイト戦略と低コスト開発の主張の信頼性、V4-Pro/V4-Flashのラインナップ、チャット・API・自社ホスティングの使い方、日本のデジタル庁・個人情報保護委員会の注意喚起と他国の利用制限動向)
- [メタプロンプティング](topics/part04-prompt-engineering/meta-prompting.md): 新規執筆(実務的な「プロンプト生成・改善」と学術的な「タスク非依存の思考の枠組み」の整理、コピペ用の生成・改善・出力フィードバック型プロンプト例、OpenAI Playground/Anthropic Console/Vertex AI Prompt Optimizer/GPT Builder/Gemini Gemの対応表)
- [Gem(Geminiのカスタムボット機能)の基本](topics/part07-other-llm-tools/gemini-gem-feature.md): 新規執筆(Gemの作成手順、Saved infoとの違い、GPTs/Claude Projects/Copilot Studioとの比較)
- [AGI(汎用人工知能)とは何か](topics/part11-ai-trends/what-is-agi.md): 新規執筆(定義が定まらない理由、主要研究機関のスタンスの違い、ベンダーのAGI発言を読み解くための判断軸)
- [GPTsにおけるプロンプトインジェクション対策](topics/part05-gpts-customization/gpts-prompt-injection-defense.md): 新規執筆(システムプロンプト抽出・Actions悪用等の攻撃シナリオ、防御用指示文の実例、公開前チェックリスト)
- [DifyでのRAG実装(ナレッジベースの作成とワークフロー連携)](topics/part09-nocode-lowcode/dify-rag-implementation.md): 新規執筆(ナレッジベース作成手順、チャンク・検索設定、知識取得ノードの組み込み、社内FAQボットの実装例)
- [生成AIの規制・ガバナンス動向(企業が押さえるべきポイント)](topics/part03-risk-security/ai-regulation-and-governance-trends.md): 新規執筆(EU AI Actのリスク階層と2026年時点の適用時期、日本のAI推進法・AI事業者ガイドライン第1.2版、米国州法動向、企業向けチェックリスト)
- [バッチ処理(Batch API)の基本](topics/part08-api-development/batch-api-basics.md): 新規執筆(OpenAI/Anthropic/GeminiのBatch API比較、JSONLでの実行例、リアルタイムAPIとの使い分け)
- [生成AIによる情報収集・リサーチの実務活用(Deep Research機能)](topics/part10-business-practice/ai-research-and-information-gathering.md): 新規執筆(ChatGPT/Gemini/Perplexity/ClaudeのDeep Research比較、業務ユースケース、出典検証ワークフロー)
- [ChatGPTのCanvas機能](topics/part02-chatgpt-basics/chatgpt-canvas-feature.md): 新規執筆(部分編集・ショートカットコマンド・バージョン履歴、GPT-5.5系でのライティングブロック統合、Claude Artifacts/Gemini Canvas/Copilot Pagesとの比較)
- [Tree of Thought(ToT)プロンプティング](topics/part04-prompt-engineering/tree-of-thought-prompting.md): 新規執筆(CoTとの違い、単発プロンプトでの実践パターン、推論モデル時代における位置づけ)
- [LLMの得意・不得意と挙動の特性](topics/part01-ai-llm-basics/llm-strengths-and-limitations.md): 新規執筆(計算ミス・ナレッジカットオフ・コンテキストウィンドウ劣化等の構造的原因と業務での信頼度早見表)
- [ChatGPTの初期設定とカスタム指示の書き方](topics/part02-chatgpt-basics/chatgpt-custom-instructions.md): 新規執筆(カスタム指示の設定手順・記入例・メモリ機能との使い分け)
- [Difyワークフローの主要ノードと組み立て方](topics/part09-nocode-lowcode/dify-workflow-nodes.md): 新規執筆(主要ノードの役割と問い合わせ分類チャットボットの組み立て例)
- [「AIエージェント」とは何か(チャットボットとの違いと代表製品)](topics/part11-ai-trends/ai-agent-basics.md): 新規執筆(AIエージェントの定義・チャットボットとの違い・代表製品の整理)
- [ChatGPTのメモリ(Memory)機能](topics/part02-chatgpt-basics/chatgpt-memory-feature.md): 新規執筆(メモリの仕組み・確認/削除手順・カスタム指示との使い分け・Claude/Geminiとの対応関係)
- [ChatGPTの「プロジェクト」機能](topics/part02-chatgpt-basics/chatgpt-projects-feature.md): 新規執筆(プロジェクトの仕組み・普通のチャット/カスタムGPTとの使い分け・作成手順・プラン別ファイル数上限)
- [生成AIの著作権リスクと実務での注意点](topics/part03-risk-security/copyright-risks-in-generative-ai.md): 新規執筆(著作権法30条の4・類似性/依拠性の考え方、用途別リスク早見表、公開前チェックリスト、主要ベンダーの補償規定比較)
- [ロール(役割)プロンプティング](topics/part04-prompt-engineering/role-prompting.md): 新規執筆(役割設定が効くタスク/効きにくいタスクの整理、業務別コピペ用プロンプト5例、ツール横断の設定場所)
- [RAG(検索拡張生成)の基本](topics/part06-data-analysis/rag-basics.md): 新規執筆(チャンク化・埋め込み・検索・生成の基本フロー、直接貼り付け/RAG/ファインチューニングの使い分け、主要ツールでの設定手順)
- [Microsoft Copilotの基本](topics/part07-other-llm-tools/microsoft-copilot-basics.md): 新規執筆(乱立する「Copilot」各製品の整理、料金プラン、Microsoft Graphによるグラウンディングとデータ保護)
- [MCP(Model Context Protocol)の基本](topics/part08-api-development/mcp-basics.md): 新規執筆(ホスト・クライアント・サーバーの構成、Function Callingとの違い、Claudeでのコネクタ有効化手順)
- [生成AIによるプレゼン資料・ドキュメント作成の実務活用](topics/part10-business-practice/ai-presentation-and-document-creation.md): 新規執筆(ツール別の使い分け、箇条書きメモをスライド構成に変換するプロンプト例、Copilot/Gemini/Gamma等の具体手順)

## 2026-07-05
- [トークンとは何か](topics/part01-ai-llm-basics/what-are-tokens.md): 新規執筆
- [ChatGPTのモデル比較](topics/part02-chatgpt-basics/chatgpt-model-lineup.md): 新規執筆
- [生成AIのハルシネーション対策](topics/part03-risk-security/hallucination-and-countermeasures.md): 新規執筆
- [Zero-shot・Few-shot・Chain-of-Thoughtプロンプティング](topics/part04-prompt-engineering/zero-shot-and-few-shot-prompting.md): 新規執筆
- [GPTsのナレッジファイルとアクション連携](topics/part05-gpts-customization/gpts-knowledge-and-actions.md): 新規執筆
- [ChatGPTのデータアナリスト機能の使い方](topics/part06-data-analysis/chatgpt-advanced-data-analysis.md): 新規執筆
- [NotebookLMの基本](topics/part07-other-llm-tools/notebooklm-basics.md): 新規執筆
- [Function Calling(Tool Calling)の基本](topics/part08-api-development/function-calling-basics.md): 新規執筆
- [生成AIによる文章作成・編集の実務活用](topics/part10-business-practice/ai-writing-and-editing.md): 新規執筆
- [AIエージェントとは何か](topics/part11-ai-trends/ai-agent-basics.md): 新規執筆(Part 11の初回ページ)
- [トークンとは何か:LLMの単位とコストへの影響](topics/part01-ai-llm-basics/what-are-tokens.md): 新規執筆
- [ChatGPTの初期設定とデータ利用のオプトアウト](topics/part02-chatgpt-basics/chatgpt-initial-setup-and-opt-out.md): 新規執筆
- [ハルシネーションの仕組みと対策](topics/part03-risk-security/hallucination-and-countermeasures.md): 新規執筆
- [Zero-shot/Few-shot/Chain-of-Thoughtプロンプティング](topics/part04-prompt-engineering/zero-shot-and-few-shot-prompting.md): 新規執筆
- [ChatGPTのデータ分析機能(Advanced Data Analysis)の使い方](topics/part06-data-analysis/chatgpt-advanced-data-analysis.md): 新規執筆
- [Claude(Anthropic)の基本](topics/part07-other-llm-tools/claude-basics.md): 新規執筆
- [Difyワークフローの基本](topics/part09-nocode-lowcode/dify-workflow-basics.md): 新規執筆
- [生成AIによる文章作成・編集の実践](topics/part10-business-practice/ai-writing-and-editing.md): 新規執筆
- [LLMの仕組み:確率的単語予測と学習プロセス](topics/part01-ai-llm-basics/llm-mechanism-basics.md): 新規執筆
- [ChatGPTの初期設定とデータ学習オプトアウト](topics/part02-chatgpt-basics/chatgpt-initial-setup-and-opt-out.md): 新規執筆
- [ハルシネーションとは何か・対策](topics/part03-risk-security/hallucination-and-countermeasures.md): 新規執筆
- [Function Calling(Tool Use)の基本](topics/part08-api-development/function-calling-basics.md): 新規執筆
- [AIエージェントとは何か](topics/part11-ai-trends/ai-agent-basics.md): 新規執筆
- [ChatGPTの初期設定とデータ利用のオプトアウト設定](topics/part02-chatgpt-basics/chatgpt-initial-setup-and-opt-out.md): 新規執筆
- [Chain-of-Thought(CoT)プロンプティング](topics/part04-prompt-engineering/chain-of-thought-prompting.md): 新規執筆
- [GPTsのナレッジファイル活用](topics/part05-gpts-customization/gpts-knowledge-and-actions.md): 新規執筆
- [トークンとは何か(仕組みと数え方)](topics/part01-ai-llm-basics/what-are-tokens.md): 新規執筆
- [Zero-shot・Few-shotプロンプティング](topics/part04-prompt-engineering/zero-shot-and-few-shot-prompting.md): 新規執筆
- [LLMの仕組み:トークン化と次単語予測](topics/part01-ai-llm-basics/llm-mechanism-basics.md): 新規執筆
- [ChatGPTのデータ分析機能(Advanced Data Analysis)](topics/part06-data-analysis/chatgpt-advanced-data-analysis.md): 新規執筆
- [生成AIの発展の歴史](topics/part01-ai-llm-basics/ai-history-and-evolution.md): 新規執筆
- [ChatGPTのモデル一覧と使い分け](topics/part02-chatgpt-basics/chatgpt-model-lineup.md): 新規執筆
- [プロンプトにおけるMarkdown活用](topics/part04-prompt-engineering/prompt-markdown-structuring.md): 新規執筆
- [生成AIによるBPR(業務プロセス再構築)](topics/part10-business-practice/generative-ai-bpr.md): 新規執筆

## 2026-07-04
- [AIの分類と生成AIの位置づけ](topics/part01-ai-llm-basics/ai-classification-and-generative-ai.md): 新規執筆
- [ChatGPTのプラン比較](topics/part02-chatgpt-basics/chatgpt-plan-comparison.md): 新規執筆
- [生成AI利用における情報漏洩対策](topics/part03-risk-security/information-leakage-prevention.md): 新規執筆
- [プロンプトの基本構成要素](topics/part04-prompt-engineering/prompt-basic-structure.md): 新規執筆
- [GPTsの作り方と公開設定](topics/part05-gpts-customization/gpts-creation-basics.md): 新規執筆
- [AIが扱いやすいデータ形式](topics/part06-data-analysis/ai-friendly-data-formats.md): 新規執筆
- [Google Geminiの基本](topics/part07-other-llm-tools/google-gemini-basics.md): 新規執筆
- [OpenAI APIの基本](topics/part08-api-development/openai-api-basics.md): 新規執筆
- [Difyとは何か](topics/part09-nocode-lowcode/dify-basics.md): 新規執筆
- [生成AIに向く業務・向かない業務の切り分け](topics/part10-business-practice/ai-task-suitability.md): 新規執筆
