---
title: "みのるん式の仕事術を AWS Quick の Enterprise プランで続けると何が変わるか調べてみた"
emoji: "🏢"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws","amazonquick","生成ai","aiエージェント","claudecode"]
published: false
---
# はじめに
みなさん、こんにちは。

前回、書籍『[［みのるん式］ビジネスパーソンのためのClaude Code仕事術](https://gihyo.jp/book/2026/978-4-297-15939-9)』の仕事術を、AWS Quick のデスクトップアプリで実践できるかを検証しました。検証したのは個人向けの Plus 相当のプランです。検証の記録は、Zenn の本にまとめています。

https://zenn.dev/nnydtmg/books/aws-quick-minorun-style

3つの仕事術はどれも実践できましたが、毎晩の振り返りや、操作を仕組みで止めるところには課題が残りました。この記事では、組織向けの Enterprise プランにすると、その課題がどう変わるかを調べてみました。

みのるん式の調査をしているときに、プランによって使える機能に差があることが分かりました。そこで、Enterprise プランでは何ができるのかを追加で確認してみようと思いました。

:::message
この記事は、AWS の公式ドキュメントと料金ページを2026年12月31日時点で確認した内容です。Enterprise プランでの動作は検証していません。書籍の著者、出版社、AWS とは関係のない、個人による調査です。
:::

# 前回の検証で残った課題
前回の検証で、Plus 相当のプランでは次の4点が課題として残りました。

1. 毎晩の振り返りのルーチンは、PC とデスクトップアプリが起動していないとスキップされる。スキップされた回は、後から実行されない
2. 「ファイルを削除」を「常に拒否」にしても、止めているのは AWS Quick の判断で、Python を実行する機能は使える状態のまま。フックのように、操作の前後に自作の処理を差し込む仕組みも見つけられなかった
3. 指示や記憶は AWS Quick の中にあり、ファイルとして管理できない。ほかの AI エージェントでも使いたい文脈は、意識してファイルに残す必要がある
4. Free と Plus は使用量の上限が公開されておらず、どれだけ使えるかが分からない

本編の第11章では、企業に導入するときの「セキュリティの壁」も扱っています。この記事では、上の4点に企業での導入を加えて、Enterprise プランでどう変わるかを見ていきます。

# AWS Quick のプランと Enterprise プランの位置づけ
AWS Quick のアカウントには2種類あります。[aws.com/quick](https://aws.amazon.com/quick/) でメールアドレスや Google アカウントを使って作るアカウントと、AWS マネジメントコンソールから作るアカウントです。前者は Free、Plus、Max の3プラン、後者は Essentials、Professional、Enterprise の3プランです。

AWS Quick Sight のダッシュボード、AWS Quick Automate、API は、後者のアカウントだけで使えます（[AWS Quick plans and pricing](https://docs.aws.amazon.com/quick/latest/userguide/standalone-plans.html)）。

組織向けの3プランの違いは次のとおりです（[AWS Quick pricing](https://aws.amazon.com/quick/pricing/)）。

| プラン | 1人あたりの月額 | エージェント時間（1人、月） | 索引ストレージ（1人、組織で共有） | 主に増えるもの |
|---|---|---|---|---|
| Essentials | $3 | 1時間 | 1 GB | SSO、RBAC、ダッシュボードの閲覧 |
| Professional | $20 | 8時間 | 25 GB | プロンプトとデータソースのガードレール、グループ単位の権限と上限 |
| Enterprise | $40 | 18時間 | 50 GB | Quick Automate、ダッシュボードの作成、資産の承認と認定 |

3プランとも、これとは別にアカウントごとに月$250のインフラ料金がかかります。エージェント時間は、チャット、リサーチ、Flows、Automate などの AI 機能が動いた時間を秒単位で数える単位です。

Enterprise プランは月の上限を超えても使い続けられ、超えた分はエージェント時間1時間あたり$3、索引ストレージ1 GB あたり月$5です。管理者は [Limit Profiles](https://docs.aws.amazon.com/quick/latest/userguide/managing-limit-profiles.html) で、ユーザーやグループごとに上限を決められます。

組織向けには30日間の無料トライアルがあり、1アカウント25人まで Enterprise の機能を使えます。30日後には Enterprise プランの課金が自動で始まります。

1人で Enterprise プランを使うと、$40と$250で月$290です。Plus の月$20〜25の10倍以上になるので、個人で乗り換える話ではなく、チームや会社でみのるん式を広げるときの選択肢として読んでください。

# Enterprise プランで増える機能
Plus から Enterprise プランにすると増える機能のうち、みのるん式に関係するものをまとめました。Enterprise プランだけの機能と、AWS マネジメントコンソールから作るアカウントなら Essentials から使える機能が混ざっているので、使えるプランも書いています。

| 機能 | できること | 使えるプラン |
|---|---|---|
| [Quick Automate](https://docs.aws.amazon.com/quick/latest/userguide/using-amazon-quick-automate.html) | 複数のステップの自動化を作る。条件分岐、エラー処理、独自のコード、API の呼び出し、ブラウザーを操作する UI エージェント、人間の承認タスクを組み込める | Enterprise |
| ダッシュボードとデータセットの作成 | Quick Sight でダッシュボード、分析、データセットを作る。Essentials と Professional は閲覧だけ | Enterprise |
| 資産の承認と認定 | 公開した資産を承認、認定して、チームが同じものを使うようにする | Enterprise |
| [ガードレール](https://docs.aws.amazon.com/quick/latest/userguide/managing-guardrails.html) | プロンプトとデータソースのガードレール。Enterprise Guardrails（プレビュー）は、有害な表現、禁止したトピック、禁止語、プロンプト攻撃、29種類の個人情報を入力から検査する | Professional 以上。Enterprise Guardrails はプレビューで、AWS のアカウントチームへの申請が必要 |
| [Custom permissions](https://docs.aws.amazon.com/quick/latest/userguide/managing-custom-permissions.html) | 管理者が、ユーザー、グループ、ロール、アカウントの単位で機能を禁止する | 組織向け |
| [ログの送信](https://docs.aws.amazon.com/quick/latest/userguide/monitoring-with-cloudwatch-logs.html) | 会話、フィードバック、エージェント時間、索引の使用量、ナレッジベースの同期のログを、Amazon CloudWatch Logs、Amazon S3、Amazon Data Firehose に送る | 組織向け |
| [Amazon S3 のナレッジベース](https://docs.aws.amazon.com/quick/latest/userguide/s3-integration.html) | S3 バケットのドキュメントからナレッジベースを作る | 組織向け |
| [リージョンの選択](https://docs.aws.amazon.com/quick/latest/userguide/regions-and-ip-ranges.html) | 東京リージョンでエージェント機能を使える。推論は東京と大阪のリージョンで処理される | 組織向け |

# Quick Automate でできること
Enterprise プランだけの機能のうち、みのるん式との関係が一番深いのが [Quick Automate](https://docs.aws.amazon.com/quick/latest/userguide/using-amazon-quick-automate.html) です。Enterprise プランを契約していないので動かしてはおらず、ここではドキュメントから分かる機能と用途を整理します。

## Flows との違い
Plus でも使える Flows と Quick Automate は、どちらも決まった作業を自動化する機能です。ドキュメントでは、次のように使い分けを説明しています。

| 観点 | Flows | Quick Automate |
|---|---|---|
| 誰の作業か | 個人やチームの作業。利用者が動かす | 組織全体の業務。個人に依存せずに動かす |
| 作業の長さと量 | レポート作成、下書き、チケットへの返信などの短い作業 | 融資の申込、請求書の処理、新しい取引先のコンプライアンス確認などの長時間、大量の業務 |
| 作り方 | ノーコードで組み立てる | 制御構文、ケース管理、エラー処理、独自のコードなども使える |

## 自動化の作り方
業務の手順書をアップロードするか、自然言語で業務を説明すると、Quick Automate がステップとアクションに分けた計画を作ります。計画は Visual Designer という画面で、アクションをドラッグして足したり、直したりできます。

作った自動化はプロジェクトの単位で管理し、バージョンを付けてテスト用と本番用に公開します。実行ごとのログと指標を見て直すと、その変更履歴もプロジェクトに残ります。

## 使えるアクション
[アクションの一覧](https://docs.aws.amazon.com/quick/latest/userguide/automation-actions.html)は、次の種類に分かれています。

| 種類 | 内容 |
|---|---|
| エージェント | ブラウザーを自然言語の指示で操作する UI エージェントと、コネクタをツールとして使うカスタムエージェント |
| 処理の流れ | ステップ、ループ、条件分岐 |
| ケース管理と人間のタスク | 1件ごとの仕事をケースとして管理する。人間の確認や承認が要る所で、ケースを止めてタスクを作る |
| 例外処理 | エラーの種類ごとに、どう対応するかを決める |
| ファイルとデータ | Microsoft Excel、PDF、データテーブル、自動化グループ内で共有するファイル |
| コード | Python で独自の処理を書く |
| 連携 | AWS のサービスや、Salesforce、ServiceNow、Microsoft 365 などの外部サービス。Amazon S3 の操作は Quick Automate だけで使える |

人間のタスクは、[ケース管理の AWS ブログ](https://aws.amazon.com/blogs/machine-learning/scaling-agentic-workflows-with-native-case-management-in-amazon-quick-automate/)に流れが書かれています。タスクを作るとケースは人間の対応待ちになり、そのあいだもほかのケースは処理が進みます。担当者がタスクセンターで判断を入力すると、ケースは処理待ちに戻ります。自動化は最初から実行し直されるので、人間が入力した結果を見て次の処理を分ける作りにします。

## 動かし方
本番用に公開した自動化は、トリガーで起動します（[Deploying automations](https://docs.aws.amazon.com/quick/latest/userguide/deploying-automations.html)）。スケジュールは頻度か cron 式で指定し、実行は指定した時刻から15分以内に始まります。並列で動かせる数は、1つのトリガーで最大10、アカウント内のすべての自動化で最大50です。

Quick Automate の実行もエージェント時間を消費します。エージェント時間のログでは、Quick Automate の分が `AUTOMATION` として記録されます。

## みのるん式での使いどころ
本編の「半自動化」は、途中の工程を AI に任せて、送信や申請などの確定操作は人間が行う考え方です。Quick Automate の人間のタスクを使えば、この「人間→AI→人間」の流れを、個人のチャットではなく組織の業務として固定できそうです。

日々の相談や、うまくいった手順のスキル化は、Plus の機能で足ります。Quick Automate が向いているのは、手順が固まっていて、毎回同じ確認を必ず通したい業務です。

# 残った課題は Enterprise プランでどう変わるか
ここからは、前回残った課題ごとに、Enterprise プランで使える機能を当てはめてみます。どれもドキュメントから考えた使い方で、動かしてはいません。

## 毎晩の振り返り
Quick Automate の自動化は、cron 式のスケジュールで起動できます（[Deploying automations](https://docs.aws.amazon.com/quick/latest/userguide/deploying-automations.html)）。個人のチャットではなく組織の自動化として動くので、前回のルーチンのように、PC とデスクトップアプリの起動に左右されないはずです。

ただし、前回のルーチンは、デスクトップアプリを通して会話や作業フォルダーを読んでいました。Quick Automate から同じものを読む方法は、ドキュメントでは見つけられませんでした。

読む対象を、ログとして S3 に送った会話にするのが一つの案です。会話のログ（`CHAT_LOGS`）を S3 に送り、Quick Automate が毎晩22時にそれを読んで反映候補をまとめ、人間の承認タスクとして翌朝に回します。S3 の操作は、Quick Automate で使えると書かれています。本編の「設定は直接書き換えず、翌朝に人間が決める」という流れにも合います。

会話のログに本文を含めるかは、送る側の設定で決めます。[AWS のブログの手順](https://aws.amazon.com/blogs/machine-learning/build-an-enterprise-observability-solution-for-amazon-quick/)では、既定では本文を送らず、送るかどうかを途中で聞いています。

この組み合わせは、使う機能がドキュメントにあることを確かめただけで、実際に組めるかは試していません。

## 操作を止める仕組み
前回、「ファイルを削除」を「常に拒否」にしてから Python での削除をうながすと、AWS Quick は断り、フォルダーは消えませんでした。ただし、断ったのは AWS Quick の判断で、Python を実行する機能そのものは使える状態のままでした。

Custom permissions には「Execute code locally」という項目があり、デスクトップアプリでコードを実行する機能そのものを禁止できます。Enterprise プランなら、削除以外の手段でファイルを操作する経路を、AI の判断ではなく設定で塞げそうです。

ほかにも、ブラウザーの自動操作、コーディングエージェント（ACP）、スケジュールで起動するトリガー、スキルの共有などを、機能ごとに禁止できます。スキルの共有には、承認を必須にする設定もあります。

一方で、Custom permissions は機能をまるごと禁止する仕組みで、「このフォルダーの削除だけ禁止する」のような条件は指定できません。ほかに条件付きで止める方法も、今回確認したドキュメントでは見つけられませんでした。フックに近いことをするなら、次の2つの方法が考えられます。

- やり直せない操作を Quick Automate の決まった手順に入れ、独自のコードでの検査と、人間の承認タスクを必ず通す
- 会話のログに Amazon CloudWatch Logs のサブスクリプションフィルターを付け、AWS Lambda で気になる内容を見つけて通知する。操作の後で気づく方法なので、止めることはできない

サブスクリプションフィルターは、[OpenTelemetry の記事](https://zenn.dev/nnydtmg/articles/aws-otel-2026)の第10章でも扱いました。

Enterprise Guardrails はプレビューで、検査するのはユーザーの入力だけです。AI が実行する操作を止める仕組みではありません。

## 学んだことの保存先
前回は、学んだことを作業フォルダーの Markdown に残すように頼みました。Enterprise プランでは、S3 のナレッジベースを使って、Git で管理しているファイルを正本にしたまま AWS Quick に読ませられます。Git のリポジトリから GitHub Actions などで S3 に同期し、そのバケットをナレッジベースにすれば、ほかの AI エージェントと同じファイルを参照できます。

会話のログを自分の S3 に送れば、AWS Quick との会話も手元に残ります。ただし、AWS Quick の中の記憶と指示を取り出す方法は、Enterprise プランでも見つけられませんでした。

## 使用量
Enterprise プランでは、エージェント時間が1人月18時間と明記され、超えた分の料金も決まっています。前回は Plus 相当で上限が分からなかったので、ここは計画を立てやすくなります。

エージェント時間のログ（`AGENT_HOURS_LOGS`）には、Flows、Automate、リサーチのどれが何時間使ったかが記録されます。Quick Sight でダッシュボードにすれば、毎晩の振り返りがどれだけ時間を使っているかも見られそうです。ドキュメントの例には、チャットで使った分が出ていませんでした。

## 会社で導入するとき
本編の第11章の「セキュリティの壁」には、次の機能が関係します。

- 東京リージョンでエージェント機能を使え、推論も東京と大阪のリージョンで処理される
- AWS IAM Identity Center でサインインを一元化できる（[Configuring IAM Identity Center](https://docs.aws.amazon.com/quick/latest/userguide/configuring-iam-identity-center.html)）
- API の呼び出しや一部の操作が AWS CloudTrail に記録される
- 会話のログを自社の AWS アカウントに保存できる

東京リージョンで使えない機能もあります。たとえば、Apps in AWS Quick は米国、アイルランド、シドニーのリージョンだけです（[Limitations of apps in Quick](https://docs.aws.amazon.com/quick/latest/userguide/apps-limitations.html)）。

前回の本にも書いたとおり、管理者が会話のログの送信を設定していると、シークレットの会話もログに送られます。ログを送るなら、利用者にもそのことを伝えておく必要があります。

# Plus でも使える Apps in AWS Quick
Enterprise プランを調べる中で、Plus でも使える機能として [Apps in AWS Quick](https://docs.aws.amazon.com/quick/latest/userguide/using-amazon-quick-apps.html) も気になりました。ここもドキュメントで確認した内容で、まだ試していません。

## どんな機能か
Apps in AWS Quick は、作りたいアプリを自然言語で説明すると、エージェントが Web アプリを作る機能です。作っている様子をプレビューで見ながら、チャットで直していけます。できたアプリは公開して、ほかの人に使ってもらえます。料金ページでは、Free と Plus にも「Turn ideas into production-ready web apps」が含まれています。

[What you can build](https://docs.aws.amazon.com/quick/latest/userguide/what-you-can-build.html) によると、アプリには次のものを組み込めます。

- タブ、表、グラフ、フォームなどの画面。利用者ごとに見せる内容を変えることもできる
- アプリ専用の保存領域。自分だけが見られる領域と、アプリを使う全員が見られる領域がある
- 要約、分類、JSON への変換などの AI の処理
- AWS Quick Sight のダッシュボードの表示（1つのアプリに8つまで）
- スペースをナレッジベースにしたチャット
- CSV、JSON、Markdown などのファイルのダウンロード

## Plus と組織向けプランの違い
共有の範囲は、プランによって変わります（[Getting started with apps in Quick](https://docs.aws.amazon.com/quick/latest/userguide/getting-started-apps.html)、[Limitations of apps in Quick](https://docs.aws.amazon.com/quick/latest/userguide/apps-limitations.html)）。

| 項目 | Free、Plus | 組織向けプラン |
|---|---|---|
| インターネットへの公開 | できる。AWS Quick のアカウントがない人も、リンクから使える | できない |
| アプリを見られる人 | 共有した相手 | Professional や Enterprise などのサブスクリプションの利用者。Essentials は見られない |
| 組み込めるデータ | 保存領域と AI の処理。コネクタやスペースは、公開したアプリでは使えない | 加えて、Quick Sight のダッシュボードやデータセットも使える |

公開したアプリで AI の処理を使うと、その分はアプリの持ち主の使用量に数えられます。

このほか、使えるリージョンは米国東部（バージニア北部）、米国西部（オレゴン）、欧州（アイルランド）、アジアパシフィック（シドニー）だけです。アプリのソースコードはダウンロードできず、エージェントに画像を渡すこともできません。

## みのるん式で作れそうなアプリの例
本編の作業に合わせて、作れそうなアプリを2つ考えました。どちらもまだ作っておらず、頼み方の例です。

1つ目は、毎晩の振り返りの反映候補を貯めておくアプリです。反映候補を貼り付けると AI が分類して一覧にし、採用するか見送るかを記録できます。

```text
毎晩の振り返りで出た「設定への反映候補」を管理するアプリを作ってください。
使うのは私だけです。
候補の文章を貼り付けると、スキル、ルール、記憶のどれに関係するかを分類して一覧に追加してください。
各候補に「採用」「見送り」「保留」を付けられるようにし、データは私だけが見られる領域に保存してください。
採用した候補は Markdown でダウンロードできるようにしてください。
```

2つ目は、経費精算の入力内容をまとめるアプリです。前回の本の経費精算の章では、申請画面には自分で貼り付ける運用にしました。領収書の内容をテキストで貼ると、日付、金額、支払先、勘定科目を取り出して表にし、CSV でダウンロードできるようにします。申請画面への入力は、これまでどおり人間が行います。

Plus で試すなら、最初は自分だけが使うアプリにして、公開や共有は中身を確かめてからにするのが安全だと思います。

# まとめ
前回の課題のうち次の3つは、Enterprise プランで解決の手段がそろいそうです。毎晩の振り返りが PC に左右されること、削除を禁止しても Python を実行する機能が使える状態だったこと、使用量が分からないことです。どれも、AWS アカウントにつながることで使える仕組みです。

一方で、条件付きで操作を止めるフックと、記憶や指示をファイルとして持ち出す方法は、今回確認したドキュメントでは Enterprise プランでも見つけられませんでした。どちらも、Claude Code ならフックと CLAUDE.md などのファイルで実現できる部分です。

Plus のままでも、Apps in AWS Quick で、振り返りの反映候補や経費の入力内容を扱う小さなアプリは作れそうです。

1人で月$290を払う理由は薄いので、個人で試すなら Plus、チームや会社でみのるん式を広げるなら Enterprise プランを検討する、という分け方になりそうです。

<!-- TODO(筆者): 調べてみた所感、Enterprise プランで試してみたいことを自分の言葉で書く -->

みのるん式が気になった方は、ぜひ本編を手に取ってみてください！

https://gihyo.jp/book/2026/978-4-297-15939-9
