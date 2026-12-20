---
title: "みのるん式の仕事術を AWS Quick で実践できるか調べてみた"
emoji: "🗂️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws","amazonquick","生成ai","aiエージェント","claudecode"]
published: false
---
# はじめに
みなさん、「みのるん式」はご存じでしょうか？

みのるんさん（御田稔さん、KDDIアジャイル開発センター）の書籍『[［みのるん式］ビジネスパーソンのためのClaude Code仕事術](https://gihyo.jp/book/2026/978-4-297-15939-9)』（技術評論社、2026年9月24日発売）で紹介されている仕事術です。コーディングエージェントを「使うほど育つ自分専用のAI秘書」にして、日常業務をこなします。

<!-- TODO(筆者): 書籍を読んだきっかけ、AWS Quick で試そうと思った理由を自分の言葉で書く -->

書籍は Claude Code を前提にしていますが、書評では「内容の8割以上は他のAIエージェントでも使える考え方」と紹介されています（[karaage. さんの書評](https://karaage.hatenadiary.jp/entry/2026/09/14/224114)）。みのるんさん本人も、同じ仕事術を Kiro Crew で実践した LT をされています。

https://speakerdeck.com/minorun365/kiro-crew-de-minoru-nshiki-shigotojutsu-ya-te-mita

そこで今回は、みのるん式の各ポイントを **AWS Quick** に当てはめると、どこまで実践できそうかを公式ドキュメントで調べてみました。

:::message
この記事はドキュメントをもとにした事前調査です。実機での検証はまだで、「要検証」と書いた部分は、30日間の無料トライアルで試してから追記する予定です。
:::

# 先に結論
みのるん式の3つの仕事術は、AWS Quick のデスクトップアプリでもおおむね回せそうです。ただし **「学びをどこに貯めるか」** が Claude Code と大きく違います。

みのるん式では、学びを作業フォルダーの Markdown に追記していきます。一方 AWS Quick は、記憶やナレッジグラフ、指示をクラウド側に持つ設計です。デスクトップアプリはそこにローカルフォルダー、ブラウザー操作、ローカル MCP を足す位置づけになっています（[What is AWS Quick on desktop?](https://docs.aws.amazon.com/quick/latest/userguide/what-is-desktop.html)）。

Kiro Crew 版の LT では、みのるん式に必要なエージェントの機能を次の3つに整理しています。

| みのるん式の仕事術 | エージェントに必要な機能 | AWS Quick の状況 |
|---|---|---|
| 何でも相談する | ノンエンジニアでも使える GUI アプリ | [デスクトップアプリ](https://docs.aws.amazon.com/quick/latest/userguide/what-is-desktop.html)がある |
| 半自動化のサイクル | 毎回の承認が不要な自動承認モード | ツールごとの許可設定と [Smart Approvals](https://docs.aws.amazon.com/quick/latest/userguide/managing-smart-approvals.html) がある |
| コンテキストの複利 | モノレポの Markdown に学びを追記できること | ローカルフォルダーは読み書きできるが、指示しないと AWS Quick 内部の記憶に貯まる |

3つ目をどう両立させるかが、AWS Quick で実践するときの分かれ目になると思います。

# みのるん式のポイント
書籍の目次と [flier の要約](https://www.flierinc.com/summary/4756)、本人のスライドから、みのるん式のポイントを10個に整理しました。後の対応表の番号と揃えています。

**3つの仕事術**

1. **何でもAIに相談する癖をつける**：AIを「入社初日の優秀な中途社員」とみなし、作業フォルダーを作って、音声で自己紹介と仕事の文脈を渡す。仕事を始める前に段取りから相談する
2. **「半自動化」のサイクルを回す**：「人間→AI→人間」の流れで、途中工程はAIに任せ、送信、申請、承認などの確定操作は人間が行う。うまくいった流れを手順ファイル（スキル）に残す
3. **モノレポで「コンテキストの複利」を生かす**：仕事を1つの作業フォルダー（モノレポ）にまとめ、目的、判断基準、作業記録を貯める。過去の失敗が注意事項に、繰り返した作業が手順になり、指示が短くなっていく

**それを支える仕組み**（[Claude Codeを「使うほど育つ」AI秘書にするノウハウ](https://speakerdeck.com/minorun365/claude-code-o-tsukau-hodo-sodatsu-ai-hisho-ni-suru-nouhau)）

4. **仕事場に置く4つの設定**：CLAUDE.md、ルール、スキル、コネクタ。中身はAI自身に書かせ、「学習しといて」で追記する
5. **記録ファイル**：`tasks/`（案件ごとの作業ログ）、`routine/`（定常業務）、引き継ぎ.md、プロジェクトの現在地ファイル
6. **定期実行の振り返り**：毎晩22時にその日のセッションを見直させ、設定への反映候補をレポートにする。設定の直接書き換えは禁止し、翌朝に人間が確認して反映する
7. **外部ツール連携**：コネクタ（MCP）でカレンダーやチャットにつなぎ、ブラウザー拡張でフォームを入力する
8. **音声入力**：雑な話し言葉のまま全部渡す

**ガードレール**

9. **可逆か不可逆かで分ける**：下書きや表作りは自動でよく、メール送信、申請、削除、社外公開は人間が確認して確定する
10. **自動承認モード＋機械的な制限**：自動承認で止まらずに動かし、破られて困る禁止事項は文章のルールではなくパーミッションやフックで強制する

# AWS Quick に当てはめるとどうなるか
10個のポイントを AWS Quick の機能に当てはめた結果です。「実現度」は、ドキュメントを読んだうえでの私の見立てです。

| # | みのるん式のポイント | AWS Quick での対応 | 実現度 |
|---|---|---|---|
| 1 | 何でも相談 | [チャット](https://docs.aws.amazon.com/quick/latest/userguide/chat-in-aws-quick.html)（デスクトップ、Web、[モバイル](https://docs.aws.amazon.com/quick/latest/userguide/amazon-quick-mobile.html)）、[メモリー](https://docs.aws.amazon.com/quick/latest/userguide/knowledge-graph.html) | 実現しやすい |
| 2 | 半自動化（手順ファイル） | [Skills](https://docs.aws.amazon.com/quick/latest/userguide/working-with-skills.html)、[Flows](https://docs.aws.amazon.com/quick/latest/userguide/working-with-flows.html) | 実現しやすい |
| 3 | モノレポでコンテキストの複利 | ローカルフォルダー、[ナレッジグラフと長期メモリー](https://docs.aws.amazon.com/quick/latest/userguide/knowledge.html) | 工夫が要る |
| 4 | 4つの設定 | [Instructions](https://docs.aws.amazon.com/quick/latest/userguide/settings.html)、[カスタムエージェント](https://docs.aws.amazon.com/quick/latest/userguide/custom-agents.html)、Skills、[Connectors](https://docs.aws.amazon.com/quick/latest/userguide/integrations-connectors.html) | 実現しやすい |
| 5 | 記録ファイル | ローカルフォルダーへの書き込み | 工夫が要る |
| 6 | 毎晩の振り返り | [Routines](https://docs.aws.amazon.com/quick/latest/userguide/working-with-routines.html) | 工夫が要る |
| 7 | 外部ツール連携 | コネクタ、[ローカル MCP](https://docs.aws.amazon.com/quick/latest/userguide/local-connectors.html)、[ブラウザー拡張](https://docs.aws.amazon.com/quick/latest/userguide/browser-extension-user-guide.html) | 実現しやすい |
| 8 | 音声入力 | [Voice mode](https://docs.aws.amazon.com/quick/latest/userguide/using-voice-mode.html)（プレビュー） | 工夫が要る |
| 9 | 確定は人間 | [Smart Approvals](https://docs.aws.amazon.com/quick/latest/userguide/managing-smart-approvals.html) | 実現しやすい |
| 10 | 自動承認＋機械的な制限 | [ツールごとの許可設定](https://docs.aws.amazon.com/quick/latest/userguide/system-tools.html)、Enterprise の [Custom permissions](https://docs.aws.amazon.com/quick/latest/userguide/managing-custom-permissions.html) | 工夫が要る |

ここからは、実現しやすいものと工夫が要るものに分けて見ていきます。

## 実現しやすいもの
### 1. 何でも相談する
デスクトップアプリ、Web、[モバイルアプリ](https://docs.aws.amazon.com/quick/latest/userguide/amazon-quick-mobile.html)のどれからでも[チャット](https://docs.aws.amazon.com/quick/latest/userguide/chat-in-aws-quick.html)でき、日本語もエージェント機能に対応しています（[言語の設定](https://docs.aws.amazon.com/quick/latest/userguide/choosing-a-language-in-quicksight.html)）。自己紹介や仕事の文脈を話すと、その内容は「Told」のメモリーとして保存されます（[メモリー](https://docs.aws.amazon.com/quick/latest/userguide/knowledge-graph.html)）。

注意点として、メモリーはエージェントごとに分かれています。秘書役のエージェントを1つに決めて、そこに話しかけ続けるのがよさそうです。

### 2. 半自動化と 4. 4つの設定
みのるん式の4つの設定は、AWS Quick では次のように対応します。

| みのるん式（Claude Code） | AWS Quick |
|---|---|
| CLAUDE.md、ルール | [Settings > Chat の Instructions](https://docs.aws.amazon.com/quick/latest/userguide/settings.html)、[カスタムエージェント](https://docs.aws.amazon.com/quick/latest/userguide/custom-agents.html)の指示（最大50,000字、[上限](https://docs.aws.amazon.com/quick/latest/userguide/usage-limits.html)） |
| スキル | [Skills](https://docs.aws.amazon.com/quick/latest/userguide/working-with-skills.html) |
| コネクタ | [Connectors](https://docs.aws.amazon.com/quick/latest/userguide/integrations-connectors.html)、[ローカル MCP](https://docs.aws.amazon.com/quick/latest/userguide/local-connectors.html) |

Skills はチャットのやりとりや SKILL.md を含むフォルダーから作れます。公開すると共有先にも反映されます（[Skills](https://docs.aws.amazon.com/quick/latest/userguide/working-with-skills.html)、[How skills and agents work in AWS Quick](https://aws.amazon.com/blogs/machine-learning/how-skills-and-agents-work-in-aws-quick/)）。決まった手順を繰り返すだけなら [Flows](https://docs.aws.amazon.com/quick/latest/userguide/working-with-flows.html) も使えます。

Claude Code との違いは、指示がファイルではなく設定画面にある点です。Git でバージョン管理したり、他のエージェントにそのまま持っていったりはしにくくなります。また、「学習しといて」と頼んだときにスキルが更新されるかどうかと、ドラフトから公開までの手順がどう挟まるかは、実際に試して確かめたいと思います。

### 7. 外部ツール連携
Slack、Microsoft 365、Google などの[コネクタ](https://docs.aws.amazon.com/quick/latest/userguide/integrations-connectors.html)、[ローカル MCP](https://docs.aws.amazon.com/quick/latest/userguide/local-connectors.html)、自分のブラウザーを使ったブラウザー操作が用意されています（[料金ページ](https://aws.amazon.com/quick/pricing/)）。[ブラウザー拡張](https://docs.aws.amazon.com/quick/latest/userguide/browser-extension-user-guide.html)と Microsoft 365 の拡張は Plus プラン以上が対象で、Free プランでは使えません。

### 9. 確定操作は人間が行う
みのるん式と考え方がいちばん近いと感じたのが **Smart Approvals** です。社外への送信、権限変更、削除、支払いなど影響の大きい操作を人間の承認に回し、低リスクな操作は自動で通します（[Smart Approvals](https://docs.aws.amazon.com/quick/latest/userguide/managing-smart-approvals.html)）。

みのるん式の「可逆か不可逆かで分ける」を、自分で設定しなくても最初から備えている形です。

## 工夫が要るもの
### 3. モノレポでコンテキストの複利
デスクトップアプリでは、許可したローカルフォルダーを読み書き、検索、索引できます。加えて、ナレッジグラフと長期メモリーが自動で蓄積されます（[Knowledge](https://docs.aws.amazon.com/quick/latest/userguide/knowledge.html)）。

何もしないと、複利の本体は AWS Quick 内部の記憶に貯まっていきます。みのるん式のように手元の Markdown に学びを残すには、「学びは作業フォルダーの Markdown に追記して」と指示しておく必要がありそうです。メモリーとファイルの両方にうまく残るかは要検証です。また、Git の操作は標準機能には見当たりませんでした。

### 5. 記録ファイル
`tasks/` や引き継ぎ.md は、ローカルフォルダーへの書き込みで実現できそうです。会話履歴は365日保持され、公式ドキュメントでも新しい話題は新しいチャットで始めることが推奨されています（[使用量](https://docs.aws.amazon.com/quick/latest/userguide/standalone-usage.html)）。

会話が長くなったら引き継ぎ.md を作らせて新しいチャットで再開する、というみのるん式の運用は、AWS Quick では使用量の節約にもつながると思います。

### 6. 毎晩の振り返り
**Routines**（スケジュール実行）で設定できます。最短15分間隔、1人20件までで、クラウドで動きます（[Routines](https://docs.aws.amazon.com/quick/latest/userguide/working-with-routines.html)）。

ただし、ローカルファイルを使う回は、デスクトップアプリが起動していないとスキップされます。「その日の全会話を見直す」ことがスケジュール実行からできるかも、ドキュメントからは分かりませんでした。実行ごとにエージェント時間を消費する点も気にしておきたいところです。

### 8. 音声入力
2026年12月に発表された Voice mode があります（[Voice mode](https://docs.aws.amazon.com/quick/latest/userguide/using-voice-mode.html)、[発表](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-talk-preview/)）。ただしプレビューで、対象はバージニア北部とオレゴンのリージョンのみです。デスクトップアプリには音声入力の設定もあります。

日本語の認識精度は未確認なので、うまくいかなければ OS の音声入力で代用するつもりです。

### 10. 自動承認＋機械的な制限
個人プランを含む全プランで、組み込みツール（Web 検索、ブラウザー操作、コード実行など）とコネクタの操作ごとに許可を設定できます。選択肢は Always allow / Ask each time / Always deny です。書き込み系の操作は既定で Ask each time になっていて、この設定は定期実行にも適用されます（[System tools](https://docs.aws.amazon.com/quick/latest/userguide/system-tools.html)）。

Enterprise プランでは、さらに管理者が機能やローカルコネクタを禁止する [Custom permissions](https://docs.aws.amazon.com/quick/latest/userguide/managing-custom-permissions.html) や、プロンプトを検査する [Guardrails](https://docs.aws.amazon.com/quick/latest/userguide/managing-guardrails.html)（プレビュー）が使えます。

一方で、Claude Code のフックのように、操作の前後に自作の処理を差し込んで止める仕組みは Enterprise を含めて見当たりませんでした。「このフォルダーの削除だけ禁止」のような条件付きの止め方はできない前提で運用を考える必要があります。

## 発展編の対応
書籍第10章の発展的な使い方も、AWS Quick での対応を確認しました。

- 並行作業: 同時に進められるチャットは3本まで
- スマホからの指示: [モバイルアプリ](https://docs.aws.amazon.com/quick/latest/userguide/amazon-quick-mobile.html)から可能
- チームでの共有: [Shared Spaces](https://docs.aws.amazon.com/quick/latest/userguide/working-with-spaces.html) とスキルの共有（Plus プラン以上）
- 別エージェントへの持ち運び: SKILL.md 形式のスキルとローカルの Markdown は持ち出せるが、AWS Quick 内のメモリーと指示は持ち出しにくい

# AWS Quick だから楽になるところ
ここまでは「みのるん式をどこまで再現できるか」の視点でしたが、逆に AWS Quick のほうが楽な部分もあります。書籍でノンエンジニアがつまずきやすいとされる導入、定期実行、チームへの展開、会社のセキュリティ対応で差が出そうです。

| AWS Quick で楽になること | 内容 | 対応する書籍の章 |
|---|---|---|
| 始めるまでが軽い | メールや Google アカウントで登録でき、AWS アカウントもクレジットカードも不要。デスクトップ、Web、モバイルで会話と記憶が同期される（[FAQ](https://aws.amazon.com/quick/faqs/)） | 第3章 セットアップ |
| 文脈が自動で貯まる | 話したことや推測したことを Told / Learned のメモリーとして保存し、メールやカレンダーから人と案件のナレッジグラフを作る。中身は My context で確認・修正できる（[メモリー](https://docs.aws.amazon.com/quick/latest/userguide/knowledge-graph.html)） | 第8章 自分専用の設定を育てる |
| 自分の文体を覚える | Engram Builder が、メッセージや会話での自分の文章から書き方の癖を学ぶ（[System tools](https://docs.aws.amazon.com/quick/latest/userguide/system-tools.html)） | 第10章 生成AI臭さを消す |
| PC を閉じても定期実行が動く | [Routines](https://docs.aws.amazon.com/quick/latest/userguide/working-with-routines.html) はクラウドで動き、時刻のほかメール受信や AWS Quick 内のイベントでも起動できる。メール、チャット、予定をまとめるフィードはエージェント時間を消費しない（[フィード](https://docs.aws.amazon.com/quick/latest/userguide/working-with-feed.html)） | 第8章 定期実行 |
| 安全設定が最初から入っている | 書き込み系の操作は既定で毎回確認。Smart Approvals が社外送信、削除、支払いを人間に回す。設定ファイルを書かずに画面で変えられる（[Smart Approvals](https://docs.aws.amazon.com/quick/latest/userguide/managing-smart-approvals.html)） | 第6章 ガードレール |
| 資料をそのまま作れる | 会話から Word、Excel、PowerPoint などの成果物を作れる。録音の文字起こしも組み込まれている | 第5章・第9章 資料作成、議事の整理 |
| チームに広げやすい | [Shared Spaces](https://docs.aws.amazon.com/quick/latest/userguide/working-with-spaces.html) で知識やエージェントを共有でき、[スキル](https://docs.aws.amazon.com/quick/latest/userguide/working-with-skills.html)は公開すると共有先にも反映される | 第10章 仕事場をチームの資産に |
| 会社で導入しやすい | AWS の請求にまとまる。SSO、RBAC、管理者による権限制御があり、データは学習に使われない（[AI and agent security](https://docs.aws.amazon.com/quick/latest/userguide/ai-and-agent-security.html)） | 第11章 セキュリティの壁 |

みのるん式では、記憶の置き場所（CLAUDE.md などのファイル）、毎晩の振り返りの定期実行、人間が確認する操作の線引きを、自分で用意します。AWS Quick では、これらがメモリー、Routines、Smart Approvals として最初から用意されているので、その準備を省けるのがいちばんのメリットだと思います。ただ、先に書いたとおり、学びがファイルとして手元に残らず他のエージェントに持ち出しにくい点はトレードオフになります。

# 無料で試せる期間と料金
個人で試すなら、[aws.com/quick](https://aws.amazon.com/quick/) からメールアドレスか Google・GitHub などのアカウントで新規登録すると、**30日間 Plus プランを無料**で使えます。AWS アカウントもクレジットカードも不要で、デスクトップアプリと増量されたエージェント時間も含まれます（[FAQ](https://aws.amazon.com/quick/faqs/)、[発表](https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-quick-free-plus/)）。トライアル終了後は Free プランに移れます。

通常の料金は次のとおりです（[料金ページ](https://aws.amazon.com/quick/pricing/)）。

| 対象 | プラン | 料金（1人あたり月額） | インフラ料金 |
|---|---|---|---|
| 個人 | Free | $0 | なし |
| 個人 | Plus | $20（年払い）、$25（月払い） | なし |
| 個人 | Max | $100（年払い）、$125（月払い） | なし |
| 組織 | Essentials | $3 | アカウントごとに月$250 |
| 組織 | Professional | $20 | アカウントごとに月$250 |
| 組織 | Enterprise | $40 | アカウントごとに月$250 |

個人でみのるん式を続けるなら、ブラウザー拡張も使える Plus の月$20〜25が目安になりそうです。上限を超えた分の追加利用は既定でオフになっていて、オンにする場合は月の支出上限を自分で決めます。

Free プランでもチャット、Spaces、カスタムエージェント、Flows、コネクタは使えます。ただし索引ストレージは1GBで、ブラウザー拡張、Microsoft 365 の拡張、Shared Spaces は使えません。月ごととセッションごとの使用量上限もありますが、具体的な数値は公開されていません（[使用量](https://docs.aws.amazon.com/quick/latest/userguide/standalone-usage.html)）。

:::message alert
料金ページでは Free プランにもデスクトップアプリが含まれていますが、FAQ では「デスクトップアプリを含む Plus トライアル」と書かれています。トライアル終了後に Free プランでデスクトップアプリを使えるかは、実際に確かめてから追記します。
:::

# 30日のトライアルで検証すること
調べた範囲で分からなかったことを、30日の Plus トライアル内で次の順に試してみる予定です。

1. aws.com/quick で個人アカウントを作り、デスクトップアプリに作業フォルダーを1つだけ許可する
2. 音声かテキストで自己紹介し、「この仕事、君を最大限活用して効率化するには？」と聞く（LT の始め方をそのまま再現）
3. 実際の業務を1つ（たとえばブログ記事の下調べ）半自動化し、うまくいった流れをスキルにする
4. 「学びは作業フォルダーの Markdown に追記して」と指示し、メモリーとファイルの両方に残るかを比べる
5. 毎晩の振り返りを Routines で設定し、翌朝の結果を見る
6. Always deny にした操作が、定期実行中にも止まるかを確かめる
7. メール送信など不可逆な操作で Smart Approvals が止まるかを確かめる
8. 最後に [Mission Control](https://docs.aws.amazon.com/quick/latest/userguide/mission-control.html) で消費したエージェント時間を記録する

<!-- TODO(筆者): 検証後、各項目の結果をここか別記事に追記する -->

# 最後に
みのるん式の3つの仕事術は、AWS Quick のデスクトップアプリでもおおむね実践できそうだと分かりました。とくに Smart Approvals や Routines のように、みのるん式で自分で組み立てる部分を AWS Quick が最初から持っているのは心強いと思います。

一方で、コンテキストの複利をどこに貯めるかは、Claude Code と考え方が違います。ここは実際に30日間使ってみて、手元の Markdown と AWS Quick の記憶をどう使い分けるのがよいかを確かめたいと思います。

<!-- TODO(筆者): 締めの所感、読者への呼びかけを自分の言葉で書く -->

みのるん式が気になった方は、ぜひ書籍も手に取ってみてください！

https://gihyo.jp/book/2026/978-4-297-15939-9
