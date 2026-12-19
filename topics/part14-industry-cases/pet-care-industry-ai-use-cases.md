---
title: ペット関連産業(ペットケア・動物病院)における生成AI活用事例
part: 14
chapter: "第12章 その他・未分類"
tags: [ペット産業, 動物病院, 獣医療, ペット保険, ペットテック, 生成AI活用事例, 画像診断AI]
created: 2026-08-13
updated: 2026-12-01
---

# ペット関連産業(ペットケア・動物病院)における生成AI活用事例

## これは何か

動物病院・ペットホテル・ペットシッター・ペットフード/用品小売といったペット関連産業は、
「人間の医療とよく似た専門業務」と「一般消費者向けの接客・EC業務」が同居する特徴を持つ。
動物病院は診察・カルテ作成・画像診断という医療機関的な業務を抱えながら、
医師のような潤沢な人員配置がされていないクリニックが大半で、獣医師1人が受付から会計まで
兼務することも珍しくない。人手不足と長時間労働が慢性的な課題であるため、
生成AIによる事務・記録業務の効率化ニーズが強い一方、対象が「言葉を話せない患者(動物)」
であることと、飼い主という人間の感情面のケアが必要になることが、人間向けの医療AI活用とは
異なる論点を生む。本ページは、動物病院での画像診断支援・カルテ作成、飼い主向けチャットボット・
予約対応、ペット保険の請求処理AI、ペットショップ/ECでの商品説明生成という、
ペット業界に固有の生成AI活用事例を整理する。

## 仕組み・背景

ペット業界での生成AI・AI活用は、大きく5つの領域に分かれる。

1. **画像診断支援AI(X線・皮膚症状など)**: 犬猫の胸部・腹部X線画像をAIが解析し、
   骨折・腫瘍・異物・臓器の異常などの所見を自動検出してレポート化するサービスが
   米国を中心に普及している。SignalPETは2,300以上のクリニックで利用され、
   週5万枚以上のX線画像を処理しており、AIのみのレポートを5分以内、
   専門医(DACVR)によるレポートをオンデマンドで提供する3階層のプラットフォーム
   「SignalPET 360」を展開している([SignalPET](https://www.signalpet.com/articles/ai-radiology-services-reshaping-veterinary-diagnostics/))。
   競合のVetologyは660万枚超の画像データベースと89以上の分類器を持ち、
   800以上のクリニック・法人グループで利用されている([Veterian Key](https://veteriankey.com/7-top-ai-software-for-vet-radiology-for-2026/))。
   皮膚科領域では、皮膚細胞診・便検査・血液塗抹などの顕微鏡画像を解析する
   院内アナライザーがX線AIを補完する形で普及しつつある。
2. **AIスクライブ(カルテ自動作成)**: 診察中の獣医師と飼い主の会話を録音し、
   SOAP形式(主観情報・客観情報・評価・計画)のカルテを自動生成するサービス。
   米国ではVetRec・Talkatoo・Scribenote・HappyDocなどが主要プレイヤーで、
   VetRecは10以上の動物病院向け電子カルテ(PIMS)と連携している
   ([HappyDoc](https://happydoc.ai/blog/which-veterinary-ai-scribe-is-the-most-accurate-a-2026-guide-to-time-savings-and-documentation-quality))。
   国内でも「AI動物病院SOAP」「Vetty」「VetAsis」など、診察音声からSOAPカルテを
   自動生成し、アニレセ・Ahmics・わん太郎・パトラ・ハロペといった主要な動物病院向け
   電子カルテにコピペで反映できる国産サービスが登場している。
3. **飼い主向けチャットボット・電話自動応答**: 診療時間・診療可能な動物種・予約状況といった
   定型的な問い合わせをAIチャットボットやAIボイスボット(IVR)が一次対応する仕組み。
   国内では「AIスミズミ」「NOMOCa-AI chat」「AIさくらさん」などのサービスが動物病院に
   導入されている。
4. **ペット保険の請求処理・査定AI**: 診療明細書の形式が病院ごとに異なるため、
   従来は査定担当者が目視で確認していた保険金査定業務にAI-OCR・AI査定を導入する動きが
   進んでいる。国内ではSBIいきいき少額短期保険が紙の請求書をAIで数秒査定する仕組みを
   導入し、アニマライフは保険金請求アプリ「アニカル」でシナモンAIのAI-OCR
   「Flax Scanner」を用いて診療明細書をテキスト化している。米国ではEmbrace Pet Insuranceが
   Apollo社のAIで書類処理・データ抽出・査定を自動化し、従来より75%以上高速な処理を
   実現しているとされる([dvm360](https://www.dvm360.com/view/an-ai-solution-is-speeding-up-insurance-claims-processing))。
5. **ペットショップ/ECでの商品説明生成**: ペットフード・ペット用品のECサイトで、
   商品名・価格・サイズ・素材などの基本情報から商品説明文の下書きを生成AIで作成する
   活用が広がっている。小規模ECでも、AI導入後に1日あたりの商品説明文作成件数が
   10件程度から30件以上に増えた事例が報告されている。

## 使いどころ・使い分け

| 業務 | 生成AI・AIが向く | 向かない/慎重にすべき理由 |
|---|---|---|
| X線・画像診断の一次スクリーニング | 向く(見落とし防止の補助、緊急度トリアージ) | 最終診断は必ず獣医師が行う。2026年のJAVMA査読前研究では、犬の腹部X線を6種の商用AIに読ませたところ、所見分類の感度は28〜78%とばらつきが大きく、腸閉塞などの重篤所見の感度も23〜69%にとどまった([Today's Veterinary Practice](https://todaysveterinarypractice.com/technology/is-ai-accurate-a-validation-study-on-ai-radiology-interpretation)) |
| 診察の音声からのカルテ(SOAP)下書き作成 | 向く(記録時間の短縮) | 誤変換・聞き取りミスがあるため、獣医師が内容を必ず確認・修正してから確定する |
| 診療時間・予約・基本的な問い合わせへの一次対応 | 向く(定型的なFAQ、電話対応の負荷軽減) | 症状の緊急度判断・診断に関わる相談はAIで完結させず、有人窓口に引き継ぐ |
| ペット保険の定型的な請求の査定・書類処理 | 向く(OCR+ルールベースで判定できる単純な請求) | 高額請求・既往症の判定など複雑な案件は人による確認が必要。海外では自動査定の40〜60%が人の目を通さず自動拒否されているとの指摘もあり、拒否理由の透明性が課題になっている([Insurnest](https://insurnest.com/blog/ai-in-pet-insurance-for-claims-vendors/)) |
| EC商品説明文・SNS投稿文の下書き作成 | 向く(定型フォーマットの量産) | 誇大広告・薬機法/景品表示法に抵触する効能表現(「病気が治る」等)は人がチェックする |
| 飼い主への終末期・重篤な病状説明の文面 | 慎重に扱う | ペットロス(死別の悲嘆)という繊細な感情に関わるため、AIの下書きをそのまま使わず、獣医師自身の言葉で伝えることを基本とする |

## 実務での使い方

### ツール横断の対応表

| 用途 | 主なツール例 |
|---|---|
| X線・画像診断支援 | SignalPET(3階層プラットフォーム、1件あたり75ドル以下からの価格帯)、Vetology(660万枚超の画像DB、89以上の分類器) |
| AIスクライブ・カルテ自動作成(海外) | VetRec、Talkatoo、Scribenote、HappyDoc |
| AIスクライブ・カルテ自動作成(国内) | AI動物病院SOAP、Vetty、VetAsis(いずれもアニレセ等の主要電子カルテと連携) |
| 予約・問い合わせ対応チャットボット/IVR(国内) | AIスミズミ、NOMOCa-AI chat、AIさくらさん |
| ペット保険の請求・査定AI(国内) | アニマライフ「アニカル」(シナモンAI Flax Scanner連携)、SBIいきいき少額短期保険の自動査定、アニコム損保(LINE請求・どうぶつホットライン)、アイペット損保(WEB保険金請求・AIボイスボット) |
| ペット保険の請求・査定AI(海外) | Embrace Pet Insurance × Apollo |
| EC商品説明文・広報文作成 | ChatGPT、Gemini、Claude等の汎用チャットAI |

国内の動物病院向けチャットボット導入では、東京都内のある動物病院で年間約1.5万件の
電話問い合わせのうち約6割をAIチャットボットの自動応答で解決し、リピーター率が5%上昇、
カスタマーハラスメントの報告件数が年間20%減少したという事例が報告されている
([デジタルレクリム](https://www.digital-reclame.co.jp/blog/ai-sumizumi-vet-clinic-cashara-tokyo/))。

## 導入事例カタログ

動物病院以外のペット関連企業(ペット用品小売・EC、ペットフード、ペット保険まわり)が
生成AIを自社サービスに組み込んだ事例を、実名で集めた。対象は、飼い主からの相談への回答、
フードの配合の2つ。本文で紹介した保険金査定AI
(SBIいきいき少額短期保険・アニマライフ・Embrace)や動物病院向けチャットボットとは別の取り組みに絞っている。
動物病院のカルテ作成(AIスクライブ)の事例は、職種別の
[獣医師の生成AI活用事例](../part15-job-role-cases/veterinarian-ai-use-cases.md)にまとめている。
いずれの事例も効果の数値はほとんど公表されておらず、「始めた」段階の公表が中心である。

### Petbarn(オーストラリアのペット用品小売大手。Greencross Pet Wellness Company傘下。海外事例) — 対象業務: 飼い主からのペットケア相談への回答と商品提案
- **導入形態**: 内製(Microsoft・Insight Enterprisesと共同開発)
- **段階**: 全社展開(自社Webサイトで公開し、自社アプリにも搭載)
- **やったこと**: 生成AIのアシスタント「PetAI」を開発し、2024年10月に自社Webサイトで公開した。予防接種・食事・しつけなどの質問に答え、ペットに合った商品を提案する。回答の根拠には、グループが持つ独自のケア情報や商品情報を使う。Azure OpenAI ServiceとAzure AI Searchを使ったRAG(社内資料を検索してから回答を生成する仕組み)と、複数のAIエージェントを組み合わせた構成で、予約や商品管理の作業にも対応できるように設計した。その後、新しいPetbarnアプリにも組み込んだ
- **効果**: 数値公表なし(2024年12月時点で「数千人の顧客が利用」との記載のみ・ベンダー公表)
- **学べること**: 自社が持つケア情報・商品情報をRAGで回答の根拠にすると、一般論ではなく「自社の売場ならではの相談窓口」を作れる
- **出典**: [Microsoft Australia News Centre(2024年12月4日)](https://news.microsoft.com/en-au/features/petbarn-creates-first-of-its-kind-generative-ai-solution-to-make-pet-care-easier-for-australian-owners/) / 最終確認日: 2026-12-01

### Rowls(フレッシュペットフード「ベイブフード」を展開・規模の記載なし) — 対象業務: 犬用フレッシュフードの個別配合
- **導入形態**: 内製
- **段階**: PoC(2024年7月時点でβ版)
- **やったこと**: 飼い主の悩み・愛犬の好み・アレルギーや病気による制限をLINEで聞き取り、獣医学博士と犬の管理栄養士が食材を選んだうえで、生成AIが米国AAFCO(米国飼料検査官協会)の「総合栄養食」の基準を満たすように配合を決める、フルオーダーメイド型のフレッシュペットフードのβ版を出した。すべての注文を獣医学博士と管理栄養士が監修する。将来は専用ツールを作り、ECサイト上での聞き取りから食材選び・配合比率の計算までを生成AIで行う計画としている
- **効果**: 数値公表なし(2024年7月時点)。現在の提供状況は未確認
- **学べること**: 生成AIに配合案を作らせる場合も、専門家の監修を全件に入れる設計にしておくと、健康に関わる商品でも出しやすくなる
- **出典**: [ECのミカタ(2024年7月18日)](https://ecnomikata.com/ecnews/43830/) / 最終確認日: 2026-12-01

### アニポス(ペット保険の保険金請求アプリを保険会社向けに提供するインシュアテック企業。代表は獣医師) — 対象業務: 保険金請求時の飼い主向け診療アドバイス
- **導入形態**: 内製
- **段階**: PoC(期間限定の試験提供。2024年5月時点で「一部を除き終了」)
- **やったこと**: 2023年6月、保険金請求アプリ「アニポス」に「AI診療アドバイス」を期間限定・無料で追加した。飼い主がいつもどおり保険金を請求すると、登録されたペットの情報と請求内容の傷病をもとに、生成AIが注意点や家庭でのケアなど「知っておくとよい情報」を個別に作る。獣医師の診断を補う位置づけで、アドバイスの生成には利用者の個人情報を使わないとしている。AI機能へのニーズを確かめ、サービスへの組み込みを素早く試すことが目的だった
- **効果**: AI診療アドバイスの効果は数値公表なし。参考として、請求アプリは損害保険会社3社・少額短期保険会社2社に導入(2024年5月時点・自社公表)
- **学べること**: 保険金請求のように「飼い主が必ず通る手続き」に生成AIのアドバイスを付けると、手続きを顧客接点に変えられる。まずは期間限定で試し、反応を見てから続けるかを決めるやり方が取れる
- **出典**: [ASCII STARTUP(2023年6月1日・PR TIMES配信)](https://ascii.jp/elem/000/004/139/4139310/) / [ASCII STARTUP(2024年5月28日・PR TIMES配信)](https://ascii.jp/elem/000/004/201/4201070/) / 最終確認日: 2026-12-01

### 事例から見える傾向

- **飼い主の「相談」に答える使い方が中心**: Petbarn・アニポスはいずれも、飼い主からの質問や手続きの場面で生成AIが情報を返している。社内の事務効率化より先に、顧客接点で使う事例が目立つ
- **健康に関わる回答には線引きを入れる**: アニポスは「獣医師の診断を補う」位置づけを明示し、Rowlsは全注文を専門家が監修する。動物の健康に関わる内容をAIだけで完結させない設計が共通している
- **効果の数値はまだ乏しい**: 3件とも効果の数値は公表されていない。国内は2023〜2024年の試験提供・β版が中心で、その後の展開状況は確認できなかった

## 注意点・よくある誤解

- **画像診断AIは「補助」であり最終診断ではない**: 2026年にJAVMAへ掲載された査読前研究では、
  犬の腹部X線を6種の商用AI画像診断サービスに読ませたところ、所見分類の感度は28〜78%、
  F1スコアは28〜51%にとどまり、見落としが多いという結果が出ている
  ([Asteris](https://www.asteris.com/blog/vet-ai-radiology-accuracy-javma-study/))。「AIが異常なしと判定したから大丈夫」という誤解は禁物で、
  最終的な診断・治療方針の決定は必ず獣医師が行う。
- **動物は症状を言葉で説明できない**: 人間の医療AIと違い、問診チャットボットが患者本人から
  症状のヒアリングを行うことができない。飼い主からの伝聞情報だけで判断せざるを得ないため、
  AIチャットボットに緊急度や重症度の判断をさせず、「症状がある場合は来院・電話相談」に
  誘導する設計にとどめるのが安全である。
- **保険金の自動査定・自動拒否の透明性**: 海外の一部保険会社では、AIによる自動査定のうち
  40〜60%が人の目を通さずに自動で拒否されているとの指摘がある([Insurnest](https://insurnest.com/blog/ai-in-pet-insurance-for-claims-vendors/))。既往症判定や高額請求など、
  飼い主が納得できない査定結果につながりやすい案件は、必ず人による再確認の経路を用意する。
- **飼い主の感情面への配慮**: 終末期医療の説明、安楽死の相談、ペットロス(死別の悲嘆)への
  対応など、感情的な負荷が大きい場面でAI生成の定型文をそのまま使うと、
  飼い主の心情を損ねるリスクがある。こうした場面ではAIは下書き・整理の補助にとどめ、
  最終的な言葉は獣医師・スタッフ自身が選ぶ。
- **薬機法・景品表示法への抵触**: ペットフード・サプリメント等のEC商品説明文で、
  AIが生成した文章に「病気が治る」「必ず健康になる」といった効能を断定する表現が
  紛れ込むことがある。公開前に人が必ずチェックする。
- **カルテ・診療録の個人情報(飼い主情報)の扱い**: AIスクライブに録音した診察音声には
  飼い主の氏名・連絡先等の個人情報が含まれる。データの保存先・学習利用の有無を
  契約前に確認する([生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md))。

## 最初の一歩

自院・自社で発生している定型業務(予約対応の電話、カルテのメモ起こし、EC商品説明文の作成)を
1つ選び、まずは低リスクな範囲(FAQ回答の下書き、退院案内文の下書きなど)から
生成AIやAIスクライブ・チャットボットの試験導入を検討する。

## 関連トピック

- [医療・ヘルスケアにおける生成AI活用事例](healthcare-ai-use-cases.md)
- [小売・流通・ECにおける生成AI活用事例](retail-ai-use-cases.md)
- [画像・PDFの読み取り活用(Vision入力)の基本](../part07-data-analysis/vision-input-basics.md)
- [ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-01: 導入事例カタログを新設(Petbarn/Rowls/アニポス)
- **内容**: 動物病院以外のペット関連企業が生成AIを自社サービスに組み込んだ実名事例3件(PetbarnのRAG型アシスタント「PetAI」、Rowlsの生成AIによるフード配合、アニポスの保険金請求時の「AI診療アドバイス」)をカードで追加し、「事例から見える傾向」を新設。Petbarnはベンダー公表、Rowls・アニポスは2023〜2024年の試験提供で現在の状況は未確認であることを明記した。ChewyのAIアシスタント「Cai」は出典で生成AIと明示されていないため見送った
- **出典**: [Microsoft Australia News Centre(2024年12月4日)](https://news.microsoft.com/en-au/features/petbarn-creates-first-of-its-kind-generative-ai-solution-to-make-pet-care-easier-for-australian-owners/)、[ECのミカタ(2024年7月18日)](https://ecnomikata.com/ecnews/43830/)、[ASCII STARTUP(2023年6月1日)](https://ascii.jp/elem/000/004/139/4139310/)、[ASCII STARTUP(2024年5月28日)](https://ascii.jp/elem/000/004/201/4201070/)

### 2026-08-13: 初版執筆
- **内容**: 動物病院での画像診断支援AI(SignalPET・Vetology)、AIスクライブによるカルテ自動作成(VetRec・Talkatoo・国内のAI動物病院SOAP等)、飼い主向けチャットボット・予約対応、ペット保険の請求・査定AI(アニコム損保・アイペット損保・SBIいきいき少額短期保険・アニマライフ)、EC商品説明生成の5領域を整理。2026年のJAVMA査読前研究による画像診断AIの精度限界、保険自動査定の透明性、飼い主の感情面への配慮など業界固有の注意点を明示
- **出典**: [SignalPET: How AI Radiology Services Are Reshaping Veterinary Diagnostic Workflows](https://www.signalpet.com/articles/ai-radiology-services-reshaping-veterinary-diagnostics/)、[Veterian Key: 7 Top AI Software for Vet Radiology for 2026](https://veteriankey.com/7-top-ai-software-for-vet-radiology-for-2026/)、[Today's Veterinary Practice: Is AI Accurate? A Validation Study on AI Radiology Interpretation](https://todaysveterinarypractice.com/technology/is-ai-accurate-a-validation-study-on-ai-radiology-interpretation)、[Asteris: Vet AI Radiology Accuracy - What the 2026 JAVMA Study Found](https://www.asteris.com/blog/vet-ai-radiology-accuracy-javma-study/)、[HappyDoc: Which Veterinary AI Scribe Is the Most Accurate? A 2026 Guide](https://happydoc.ai/blog/which-veterinary-ai-scribe-is-the-most-accurate-a-2026-guide-to-time-savings-and-documentation-quality)、[dvm360: An AI solution is speeding up insurance claims processing](https://www.dvm360.com/view/an-ai-solution-is-speeding-up-insurance-claims-processing)、[Insurnest: AI in Pet Insurance for Claims Vendors](https://insurnest.com/blog/ai-in-pet-insurance-for-claims-vendors/)、[デジタルレクリム: 動物病院向けAIチャットボット導入の全貌](https://www.digital-reclame.co.jp/blog/ai-sumizumi-vet-clinic-cashara-tokyo/)、[AIsmiley: ペット保険の請求書査定業務を効率化](https://aismiley.co.jp/ai_news/support-pet-insurance-invoice-assessment/)、[モビルス: アニコム損害保険株式会社の事例](https://mobilus.co.jp/case/anicom-2/)、[VOIX: アイペット損保がトゥモロー・ネットの「CAT.AI」を導入](https://voix.jp/business-cards/aipet-insurance-adopts-cat-ai/)
