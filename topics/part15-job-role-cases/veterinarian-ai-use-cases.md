---
title: 獣医師における生成AI活用事例
part: 15
chapter: "第18章 その他の職種"
tags: [獣医師, 獣医療, 生成AI活用事例, カルテ作成, 投与量計算, 画像診断AI, AIスクライブ]
created: 2026-08-27
updated: 2026-12-03
---

# 獣医師における生成AI活用事例

## これは何か

獣医師は、問診・触診・検査・画像診断・治療方針の決定・カルテ記載・飼い主への説明・
投薬管理・紹介状作成・文献調査までを、動物病院1人〜数人の獣医師体制でこなすことが多く、
診療そのものに集中する時間を事務作業が圧迫しやすい。本ページは、**獣医師個人が診療の
各局面で生成AIをどう使い、どこで人の判断を守るか**を業務フローに沿って整理する。

動物病院という「事業」としての生成AI活用(予約対応チャットボット・ペット保険の請求処理・
EC商品説明文など)は
[ペット関連産業における生成AI活用事例](../part14-industry-cases/pet-care-industry-ai-use-cases.md)
で扱っており、AIスクライブ(カルテ自動作成)・画像診断AIの主要ベンダー一覧もそちらに
まとめてある。本ページは重複を避け、**個々の獣医師が診療の現場でAIをどう使い分けるか**
(特に投与量計算・鑑別診断の壁打ち・文献検索・飼い主への説明準備)に絞って書く。

## 仕組み・背景

獣医師が使うAIは、大きく2系統に分けて理解すると使い分けがしやすい。

1. **汎用生成AI(ChatGPT・Claude・Gemini等)**: 文章の下書き・要約・言い換え・
   アイデア出しが得意。学習データは獣医学に限らず広く、次に来る単語を予測する
   仕組みのため、**数値計算(投与量計算など)や事実確認には向かない**。
2. **獣医療特化AI**: カルテ音声を認識してSOAP形式(主観情報・客観情報・評価・計画)に
   構造化するAIスクライブ、X線・超音波画像を解析する画像診断AI、検証済みの
   処方集(フォーミュラリー)データベースと連携した投与量計算AIなど。
   汎用AIに獣医学の専門知識・構造化ルール・検証済みデータベースを組み合わせている点が
   汎用チャットAIとの違いで、臨床判断に近い用途ほど特化AIを使うのが安全。

米国動物病院協会(AAHA)とDigitail社が2023年12月〜2024年1月に実施した調査
(獣医療従事者3,968人が回答)では、**39.2%がすでに業務でAIツールを使用しており、
利用者の69.5%は毎日または毎週使用している**。主な用途は画像診断、事務作業、
音声のテキスト化(カルテ起こし)で、最も多かった懸念(70.3%)は
「AIの正確性・信頼性」だった([AVMA Journals](https://avmajournals.avma.org/view/journals/ajvr/86/S1/ajvr.24.10.0293.xml)、[dvm360](https://www.dvm360.com/view/survey-results-show-how-veterinary-professionals-use-ai-tools))。

日本獣医師会(JVMA)は「愛玩動物における遠隔診療の適切な実施に関する指針」(2022年)など
獣医療の実施方法に関する指針を公表しているが、2026年8月時点で**生成AI利用に特化した
公式ガイドラインは確認できていない**。日本獣医生命科学大学が学生・教職員向けの
生成AI利用ガイドラインを公表しているが、これは学修・研究における利用が対象で、
臨床現場での利用を直接規定するものではない
([日本獣医生命科学大学](https://www.nvlu.ac.jp/universityguidance/generativeai.html/))。
現時点では、既存の個人情報保護法や動物病院の内規に沿って自院のルールを定める必要がある。

## 使いどころ・使い分け

| 業務 | 汎用チャットAI(ChatGPT/Claude/Gemini) | 獣医療特化AI | 必ず人(獣医師)が行う理由 |
|---|---|---|---|
| 診察中の会話→カルテ(SOAP)下書き | 不向き(録音・専門用語の構造化が弱い) | 向く(AIスクライブ。詳細は[ペット産業ページ](../part14-industry-cases/pet-care-industry-ai-use-cases.md)) | 誤変換・聞き取りミスは診療記録の正確性に直結するため必ず確認・修正 |
| 投与量計算・薬物相互作用の確認 | **使わない**(数値計算・事実確認は苦手、危険な誤答の実例あり) | 検証済み処方集(Plumb's等)と連携したAI・ツールを使う | 最終的な投与量決定・処方は獣医師の責任 |
| 鑑別診断の壁打ち・見落とし防止 | 補助として使える(思考の幅を広げる目的に限定) | 画像診断AI(X線・超音波の一次スクリーニング) | 確定診断・治療方針の決定は必ず獣医師が行う |
| 文献・エビデンスの検索・要約 | 向く(Perplexity Academic・Consensus等) | 専門データベース(VIN、PubMed等)と併用 | エビデンスレベル・引用元の実在確認は人が行う |
| 紹介状・診断書・検査依頼書の下書き | 向く(定型フォーマットの整形) | 電子カルテ連携型AIなら検査データを自動反映できる | 送付前に内容の正確性を必ず確認 |
| 飼い主への説明準備(想定問答・言い換え) | 向く(専門用語のかみ砕き) | - | 終末期・重篤な病状説明はAI任せにせず自分の言葉で伝える |

## 導入事例カタログ

獣医師の業務に生成AIを組み込んだ実名事例を、共通カード書式で集める(2026年12月時点)。実名の導入事例の大半は、**診察中の会話からカルテ(SOAP形式=主観・客観・評価・計画の4区分)の下書きを作る「AIスクライブ」**である。国内は実証から実運用に移ったばかりの段階で、海外では病院グループ単位の展開や獣医学部での導入が進んでいる。

### 新座どうぶつ病院(動物病院・規模の記載なし) — 対象業務: 診療記録(SOAP)の作成
- **導入形態**: 専用SaaS導入(Joy with Pawsのカルテ作成支援AI「VetAsis」。ミニイクの電子カルテと連携した「VetAsis for ミニイク」)
- **段階**: 部門展開(2025年11〜12月に数病院で実証し、2026年2月から同院で本格導入を開始)
- **やったこと**: 診察中の獣医師と飼い主の会話を録音し、SOAP形式に自動要約して電子カルテへ入力する。実証では、獣医療特有の専門用語や話し言葉を含む会話での音声認識精度、SOAP要約の実用性、電子カルテへの自動入力の運用性を確認した
- **効果**: 数値公表なし。獣医師から「そのままカルテの下書きとして使える」との評価があったとし、時間短縮などは今後定量評価するとしている(2026年2月、ベンダー公表)
- **学べること**: 電子カルテと連携させ、要約をそのまま記録欄に入れられるかが運用定着の分かれ目。導入前に「専門用語・話し言葉を正しく拾えるか」を自院の診察で試すのが先
- **出典**: [ASCII(PR TIMES配信): Joy with Paws「VetAsis」の実証と本格導入に関するリリース(2026年2月20日)](https://ascii.jp/elem/000/004/375/4375471/) / 最終確認日: 2026-11-19

### VEG ER for Pets(米国・カナダで130超の救急動物病院を運営。海外事例) — 対象業務: 救急診療の記録作成
- **導入形態**: 専用SaaS導入(VetRecのAIスクライブ)
- **段階**: 全社展開中(6か月のパイロットを経て公式パートナーに選定。70%超の病院で稼働し、全社展開を進めている)
- **やったこと**: 救急医療の現場で、診療記録の作成をAIで支援し、記録を早く締められるようにする。パイロット期間に、初期導入拠点の臨床医が10万件超の診療でVetRecを使った
- **効果**: 削減時間の数値公表なし(2026年6月、ベンダー公表。利用実績は10万件超の診療)
- **学べること**: 診療件数が多くシフト交代のある救急では、記録の後回しが溜まりやすい。パイロットで使用実績を積んでから全社展開を決める進め方は、病院グループの導入手順として参考になる
- **出典**: [PR Newswire: VEG ER for Pets Partners with VetRec(2026年6月11日)](https://www.prnewswire.com/news-releases/veg-er-for-pets-partners-with-vetrec-to-advance-ai-powered-documentation-across-emergency-veterinary-care-302798165.html) / 最終確認日: 2026-11-19

### Ethos Veterinary Health(米国で140超の専門・救急動物病院、獣医師1,500人超。海外事例) — 対象業務: 診療記録の下書き作成・既往歴の要約
- **導入形態**: 専用SaaS導入(VetRec Scribe。複数年の提携)
- **段階**: 全社展開の初期(提携の第1段階。医師600人超・スタッフ900人超が利用を始めた)
- **やったこと**: 診察の内容を記録して診療記録の完全な下書きを作る。診察前には、その動物の過去の病歴の要約も作る
- **効果**: 削減時間の数値公表なし(2025年9月、自社公表。利用者数のみ)
- **学べること**: 紹介を受けて診る専門病院では、「前医の記録を読み込む時間」も大きい。記録作成だけでなく、診察前の既往歴要約まで対象にすると効果の範囲が広がる
- **出典**: [Ethos Veterinary Health: Ethos Veterinary Health Partners with VetRec(2025年9月2日)](https://www.ethosvet.com/news-article/ethos-veterinary-health-partners-with-vetrec-to-revolutionize-clinical-efficiency-and-support-veterinary-teams/) / 最終確認日: 2026-11-19

### Modern Animal(米国カリフォルニア州・テキサス州で20院を運営する動物病院チェーン。海外事例) — 対象業務: 診察前の病歴要約・飼い主向けの診察サマリー・検査結果の一次解析
- **導入形態**: 内製(自社の診療ソフトに生成AI機能を組み込み。AIモデルや提供元の名称は記載なし)
- **段階**: 全社展開(20院すべてに組み込み済みと発表。2024年5月時点)
- **やったこと**: 生成AIで3つの機能を作った。診察前に動物の病歴全体を1つの要約にまとめる機能、診察メモを飼い主向けのわかりやすい要約に変える機能(獣医師が確認してからアプリで共有)、検査結果の一次解析を作って獣医師の確認に回し、承認された所見を飼い主向けの要約にする機能
- **効果**: 「獣医師の時間を1日最大2時間削減できる可能性がある」との見込み(2024年5月、自社公表)。実測値ではなく、可能性として示された数値
- **学べること**: 生成AIの出力を飼い主に直接出さず、必ず獣医師の確認を挟む流れにしている。記録作成以外に、飼い主への説明文や検査結果の読み解きにも広げられる
- **出典**: [PR Newswire: Modern Animal Unveils AI-Assisted Tools, Roadmap for Next Generation of Veterinary Care(2024年5月22日)](https://prnewswire.com/news-releases/modern-animal-unveils-ai-assisted-tools-roadmap-for-next-generation-of-veterinary-care-302153167.html) / 最終確認日: 2026-12-03

### Bond Vet(米国で55超の動物病院を運営。海外事例) — 対象業務: 診療記録(SOAP)・退院指示書・紹介元への手紙の作成
- **導入形態**: 専用SaaS導入(VetRecのAIスクライブ)
- **段階**: 部門展開(2025年1月に提携を発表。それまでに医療チームが8,000件の診療で使用)
- **やったこと**: 診察を録音し、AIがSOAP形式の記録を作る。診察後30秒ほどで記録が確認できる状態になり、確認したうえで電子カルテ(PiMS)に取り込む。SOAP記録のほか、退院指示書、紹介元の獣医師への手紙、既往歴の要約にも使っている
- **効果**: 削減時間の数値公表なし。利用実績は8,000件の診療(2025年1月、両社公表。業界メディアdvm360の報道)
- **学べること**: 記録作成だけでなく、退院指示書や紹介元への手紙まで同じツールで下書きさせると、1つの診療で生まれる書類をまとめて減らせる
- **出典**: [dvm360: Veterinary clinic group partners with AI veterinarian assistant(2025年1月24日)](https://dvm360.com/view/veterinary-clinic-group-partners-with-ai-veterinarian-assistant) / 最終確認日: 2026-12-03

### フロリダ大学獣医学部(米国。州内唯一の獣医学部。海外事例) — 対象業務: 附属施設での診療記録作成と学生教育
- **導入形態**: 専用SaaS導入(ScribbleVetのAIスクライブ)
- **段階**: 部門展開(2025年3月に、獣医学部の施設全体と授業での利用を発表)
- **やったこと**: 診察を録音するだけで、AIが診察中にSOAP形式の記録を作る。施設での診療に加え、獣医学生の授業でも使う
- **効果**: 数値公表なし。ベンダーは「記録作成が1日数時間から数分で終わる」と製品の特長を説明しているが、同学部での実測値ではない(2025年3月、ベンダー公表)
- **学べること**: 獣医師を育てる段階からAIスクライブを授業に入れている。新人獣医師はAIの下書きを確認・修正する前提で入職してくる時代になりつつある
- **出典**: [PR Newswire: University of Florida Adopts ScribbleVet AI Scribe Tools for Veterinary Facilities, Students(2025年3月25日)](https://www.prnewswire.com/news-releases/university-of-florida-adopts-scribblevet-ai-scribe-tools-for-veterinary-facilities-students-302410867.html) / 最終確認日: 2026-12-03

### CVS Group(英国の動物病院グループ。規模の記載なし。海外事例) — 対象業務: 診察内容の文字起こしと臨床記録の作成
- **導入形態**: 専用SaaS導入(LupaとCo.Vetの2製品を比較試験)
- **段階**: PoC(二次診療病院4院、一次診療2院、遠隔診療サービス1つで試験。結果を見て全体展開を判断する)
- **やったこと**: 診察中の会話をAIで文字起こしし、簡潔な臨床記録を作る。各拠点が2製品を数か月ずつ試し、記録時間を減らせるか、報告どおりの精度が出るかを確かめる。飼い主向けの要約や、一次診療への紹介返書への活用も検討対象にしている
- **効果**: 数値公表なし。試験段階で、結果は未公表(記事に掲載日の記載なし。自社公表)
- **学べること**: 1製品に決め打ちせず、二次診療・一次診療・遠隔診療という性質の違う現場で2製品を並べて試してから展開を決めている
- **出典**: [CVS Group 採用サイト: AI transcriptions](https://careers.cvsvets.com/blog-ai-transcriptions) / 最終確認日: 2026-12-03

### 事例から見える傾向

- 実名の導入事例はAIスクライブ(記録作成)が中心。記録以外では、病歴の要約、飼い主向けの説明文、検査結果の一次解析に生成AIを使う例がある(Modern Animal)。鑑別診断や治療方針の提案に生成AIを使った実名事例は、公表ベースでは見当たらない
- 進め方は「パイロットで実績を積んでから全社展開」が多い(VEG ER for Pets、CVS Group)。CVS Groupは性質の違う複数の現場で2製品を比べてから決める
- 生成AIの出力を飼い主や記録に出す前に、獣医師が確認する手順を組み込んでいる例が多い
- 削減時間の実測値はどの事例も公表していない。公表されているのは利用者数・利用件数か、「最大2時間削減の可能性」のような見込みまで。自院で導入する場合は、1症例あたりの記録時間を導入前に測っておくと効果を確かめやすい

## 実務での使い方

### 業務フェーズ別の活用マップ

1. **問診・診察中**: AIスクライブが会話を録音し、SOAP形式のカルテ下書きを自動生成
   (ツール一覧・国内外の比較は[ペット産業ページ](../part14-industry-cases/pet-care-industry-ai-use-cases.md)参照)。
2. **検査・画像診断**: X線・超音波画像をAIが一次スクリーニングし、骨折・腫瘍・異物などの
   所見候補を提示。感度・特異度にはばらつきがあるため、見落とし防止の補助と割り切る。
3. **治療方針の検討**: 鑑別診断の候補出し(壁打ち)や、最新の治療プロトコルの
   エビデンス確認に文献検索AIを使う。
4. **投与量・薬物相互作用の確認**: 検証済みの処方集データベースと連携したAI・計算ツールを使い、
   汎用チャットAIの暗算的な回答はそのまま処方に反映しない。
5. **カルテ確定・紹介状/診断書作成**: スクライブが出したSOAP下書きを人が確認・修正し、
   専門医への紹介状や飼い主への診断書は汎用チャットAIで文面を整える。
6. **飼い主への説明**: 診断結果・治療方針をかみ砕いて説明するための想定問答を事前に準備する。

### プロンプト例1: 鑑別診断のブレインストーミング(壁打ち用)

```
以下の症例情報から考えられる鑑別診断を、可能性の高い順に5つ挙げてください。
- あくまで検討の壁打ち相手として使うので、断定的な診断は避け
  「除外すべき理由」「追加で確認すべき検査」もセットで示してください
- 出典が明確でない治療プロトコルは提案しないでください

## 症例情報
[動物種・年齢・性別・体重・主訴・現病歴・身体検査所見・これまでの検査結果を記載]
```

出力はあくまで思考を広げるための補助であり、確定診断・治療方針の決定は獣医師が行う。

### プロンプト例2: 専門医への紹介状の下書き作成

```
以下の診療情報をもとに、専門医への紹介状の下書きを作成してください。
- 「紹介目的」「現病歴」「これまでの検査結果と治療内容」「紹介先への質問事項」の
  4項目で構成する
- 敬語・医療文書としての形式を守り、簡潔にまとめる

## 診療情報
[動物種・年齢・主訴・経過・検査結果・実施した治療・紹介したい理由を記載]
```

固有名詞・数値(検査値・投薬量)は下書き後に必ず原本のカルテと突き合わせて確認する。

### プロンプト例3: 飼い主への説明の想定問答づくり

```
以下の診断結果を、獣医学の知識がない飼い主に説明する際の想定問答(Q&A)を
作成してください。
- 専門用語は使う場合、初出で必ずかみ砕いた言い換えを付ける
- 「飼い主が不安に思いそうな質問」を5つ想定し、簡潔な回答例を付ける
- 断定的な予後の言い切りは避け、口頭で補足する前提の文面にする

## 診断結果・治療方針
[診断名・重症度・治療の選択肢・費用感の概要を記載]
```

終末期医療や安楽死に関わる説明では、この想定問答はあくまで準備用のメモにとどめ、
実際の会話では自分の言葉と間合いで伝える。

### 文献・エビデンス検索の使い方

Perplexity(Academicモード)やConsensusのような文献検索AIは、
「◯◯という治療法に有効性のエビデンスはあるか」といったYes/No型の臨床疑問や、
最新の症例報告・治療プロトコルの要約収集に向く
([Perplexityの基本](../part08-specialized-ai-tools/perplexity-basics.md))。
ただし、獣医学領域は人医学に比べて査読論文の絶対数が少なく、
存在しない論文や人医学の知見をそのまま獣医療に当てはめた回答が混じることがあるため、
提示された論文タイトル・DOIを実際にPubMedやVINで開いて実在を確認してから
臨床判断の参考にする。

### ツール横断の対応表

| 用途 | 主なツール例 |
|---|---|
| カルテ自動作成(AIスクライブ)・画像診断AI | [ペット産業ページ](../part14-industry-cases/pet-care-industry-ai-use-cases.md)の一覧を参照(VetRec・Talkatoo・ScribeNote・国内のAI動物病院SOAP・Vetty・VetAsis、SignalPET・Vetology等) |
| 投与量計算・薬物相互作用チェック | VetGeni(739種の薬剤・6万件超のQ&Aを収録したAI検索型の薬剤データベース、Wiley社ライセンスの薬理情報を利用)、Plumb's Veterinary Drug Handbook(検証済み処方集) |
| 文献・エビデンス検索 | Perplexity(Academicモード)、Consensus、PubMed、VIN(Veterinary Information Network) |
| 紹介状・診断書・飼い主向け説明文の下書き | ChatGPT、Claude、Gemini等の汎用チャットAI |

投与量計算に特化したツールの中には、AI(大規模言語モデル)に数値を生成させるのではなく、
検証済みの処方集データから計算式で投与量を算出し、確認できない場合は
警告を出す設計のものもある(VetDoze等)。「AIが答えを生成する」方式と
「AIが検索・整理し、数値は検証済みデータベースの計算式から出す」方式の違いを
意識してツールを選ぶとよい([VetSoftwareHub](https://www.vetsoftwarehub.com/article/veterinary-ai-scribe-pricing-comparison-2026))。

## 注意点・よくある誤解

- **汎用チャットAIに投与量計算をさせない**: 大規模言語モデルは「それらしい文章」を
  生成する仕組みであり、検算や事実確認をしているわけではない。ある獣医師が
  ChatGPTに投与量を尋ねたところ、一見もっともらしいが実際には危険な誤った数値が
  返ってきたという実例が報告されている([Dr. Erik Johnson](https://drjohnson.com/chatgpt-a-i-and-dosing/))。
  投与量・薬物相互作用は必ず検証済みの処方集・専用データベースで確認する。
- **画像診断AI・鑑別診断の壁打ちは「補助」**: AIが提示した所見・候補に引きずられて
  思考停止しないこと。画像診断AIの精度限界は
  [ペット産業ページ](../part14-industry-cases/pet-care-industry-ai-use-cases.md)の
  該当節を参照。
- **AIスクライブの誤変換はそのままカルテに残さない**: 聞き取りミス・専門用語の誤変換が
  診療記録に残ると、後日の医療過誤対応や保険請求で不利になりうる。確定前に必ず
  獣医師が内容を確認・修正する。
- **文献検索AIのハルシネーション**: 存在しない論文や、人医学の知見をそのまま
  獣医療に当てはめた回答が混じることがある。引用元の実在確認を怠らない。
- **飼い主・診療情報の入力管理**: カルテ音声や既往歴には飼い主の個人情報が含まれる。
  法人向け・学習利用オフの契約プランを選び、汎用チャットAIの無料版に
  生の診療情報を貼り付けない([生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md))。
- **業界固有のガイドラインは未整備**: 2026年8月時点で日本獣医師会による
  生成AI利用の公式指針は確認できていない。既存の個人情報保護法や自院の内規を
  ベースに、入力してよい情報の範囲・AIの出力を確定前に必ず人が確認するルールを
  自院で定めておく。

## 最初の一歩

次に迷いのある症例に当たったとき、確定診断ではなく「鑑別診断のブレインストーミング」
限定でChatGPTかClaudeに壁打ちしてみて、自分の見立てと突き合わせてみる。
投与量の確認には汎用チャットAIではなく、検証済みの処方集(Plumb's等)を使う習慣を崩さない。

## 関連トピック

- [ペット関連産業(ペットケア・動物病院)における生成AI活用事例](../part14-industry-cases/pet-care-industry-ai-use-cases.md)
- [医療・ヘルスケアにおける生成AI活用事例](../part14-industry-cases/healthcare-ai-use-cases.md)
- [Perplexityの基本](../part08-specialized-ai-tools/perplexity-basics.md)
- [画像・PDFの読み取り活用(Vision入力)の基本](../part07-data-analysis/vision-input-basics.md)
- [ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-03: 導入事例カタログに事例を追加(Modern Animal/Bond Vet/フロリダ大学獣医学部/CVS Group)
- **内容**: 生成AIによる病歴要約・飼い主向けサマリー・検査結果の一次解析を内製したModern Animal、VetRecでSOAP記録や退院指示書を作るBond Vet、ScribbleVetを施設と授業に導入したフロリダ大学獣医学部、2製品のAIスクライブを比較試験中のCVS Group(いずれも海外)の4件を追加し、「事例から見える傾向」を更新
- **出典**: [PR Newswire(Modern Animal)](https://prnewswire.com/news-releases/modern-animal-unveils-ai-assisted-tools-roadmap-for-next-generation-of-veterinary-care-302153167.html) / [dvm360(Bond Vet)](https://dvm360.com/view/veterinary-clinic-group-partners-with-ai-veterinarian-assistant) / [PR Newswire(フロリダ大学)](https://www.prnewswire.com/news-releases/university-of-florida-adopts-scribblevet-ai-scribe-tools-for-veterinary-facilities-students-302410867.html) / [CVS Group](https://careers.cvsvets.com/blog-ai-transcriptions)

### 2026-11-19: 導入事例カタログを新設(新座どうぶつ病院・VEG ER for Pets・Ethos Veterinary Health)
- **内容**: 「導入事例カタログ」節を新設し、VetAsisによる会話からのSOAP自動要約と電子カルテ連携(新座どうぶつ病院、数値公表なし)、救急動物病院グループでのVetRec全社展開(VEG ER for Pets、海外)、専門・救急病院グループでの記録下書きと既往歴要約(Ethos Veterinary Health、海外)の3件と「事例から見える傾向」を追加
- **出典**: [ASCII(新座どうぶつ病院)](https://ascii.jp/elem/000/004/375/4375471/) / [PR Newswire(VEG ER for Pets)](https://www.prnewswire.com/news-releases/veg-er-for-pets-partners-with-vetrec-to-advance-ai-powered-documentation-across-emergency-veterinary-care-302798165.html) / [Ethos Veterinary Health](https://www.ethosvet.com/news-article/ethos-veterinary-health-partners-with-vetrec-to-revolutionize-clinical-efficiency-and-support-veterinary-teams/)

### 2026-08-27: 初版執筆
- **内容**: 獣医師個人の診療フロー(問診・カルテ記載・画像診断・投与量計算・文献調査・
  飼い主への説明・紹介状作成)における生成AI活用を整理。汎用チャットAIと獣医療特化AI
  (AIスクライブ・処方集連携の投与量計算AI)の使い分け、投与量計算を汎用AIに任せる危険性、
  AAHA/Digitail調査(2024年)によるAI利用実態(39.2%が業務利用、69.5%が日常的に利用)、
  日本獣医師会の生成AI専用指針が2026年8月時点で未整備であることを明示。
  動物病院の事業運営面(予約・保険請求・EC)は既存の
  [ペット関連産業ページ](../part14-industry-cases/pet-care-industry-ai-use-cases.md)に譲り、
  臨床現場での個人の使い分けに絞って新規執筆
- **出典**: [AVMA Journals: Familiarity with artificial intelligence drives optimism and adoption among veterinary professionals: 2024 survey](https://avmajournals.avma.org/view/journals/ajvr/86/S1/ajvr.24.10.0293.xml)、[dvm360: Survey results show how veterinary professionals use AI tools](https://www.dvm360.com/view/survey-results-show-how-veterinary-professionals-use-ai-tools)、[日本獣医生命科学大学: 生成AI利用ガイドライン](https://www.nvlu.ac.jp/universityguidance/generativeai.html/)、[Dr. Erik Johnson: ChatGPT (A.I. And Dosing)](https://drjohnson.com/chatgpt-a-i-and-dosing/)、[VetGeni: Inside VetGeni's AI-Powered Drug Database](https://www.vetgeni.com/blog/veterinary-drug-database-ai-powered)、[VetSoftwareHub: Veterinary AI Scribe Pricing 2026](https://www.vetsoftwarehub.com/article/veterinary-ai-scribe-pricing-comparison-2026)
