---
title: "CloudWatch Observations はプロファイルがあると関数名まで指せるのか試してみた"
emoji: "🔭"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "cloudwatch", "opentelemetry", "observability", "profiling"]
published: false
---

## はじめに

とある SIer でインフラの設計・構築をしている ryosaan（@hr0hr57）です。

12 月 22 日の AWS Community Builders Advent Calendar で「[CloudWatch Profiles で「どの関数が重いか」まで追ってみた](https://zenn.dev/nnydtmg/articles/aws-cloudwatch-profiles)」を書きました。そこでは、遅くなった時間帯と普段の時間帯を差分ビューで比べたり、遅いトレースから 1 リクエスト分のプロファイルを開いたりして、原因の関数を探しました。どちらも探す場所と時間帯を決めるのは人です。

CloudWatch Omni には異常を自動で見つけてまとめる **Observations**（プレビュー）があります。ドキュメントには、プロファイルを送っていると、Observations が CPU やメモリを使う関数や、遅さの原因になる関数を指せると書かれています。今回はこれを確かめます。

この記事で確かめることは次の 1 つです。

- 同じ「遅い処理」を、プロファイラありとなしで 1 回ずつ起こしたとき、Observations が原因の関数名まで出すか

最初の 1 回では observation どころか anomaly も出なかったので、遅延の入れ方を変えて 1 週間試しました。それでも遅延の間に observation は出ませんでした。そこで遅延にエラーを重ね、さらにサービスを 2 つにして試すと、4 回とも observation が出ました。ただし、プロファイラを動かしていた 2 回でも、原因の関数名は出ていません。

## CloudWatch Observations とは

Observations は CloudWatch に送っているテレメトリを継続的に分析して、異常をまとめて知らせる機能です。2026 年 12 月時点でプレビューで、us-east-1、us-west-2、eu-west-1 で使えます。プレビュー中は追加料金がかかりません（[Observations in CloudWatch Omni](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-observations.html)）。

ドキュメントの説明を、今回の検証に関係するところだけまとめます。

- サービスごとに、どのシグナル（メトリクス、ログのパターン、トレースの操作）を見るかを CloudWatch が決め、基準（baseline）を学習します。閾値やルールは書きません
- 基準から外れたシグナルが **anomaly** です。約 2 時間の学習で anomaly が出始め、基準が安定するのは約 24 時間後です
- 関連する anomaly をまとめたものが **observation** です。タイトル、要約、推論、影響を受けたサービス、証拠が付きます
- 変更イベント、リポジトリのコード、プロファイルがあると、anomaly 同士の関連付けが強くなります

[Turn on Observations](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-observations-turn-on.html) の「Enrich your observations」には、プロファイルについての説明があります。要約すると、プロファイルを送っていれば、問題が起きている間に CPU やメモリを最も使う関数や、遅さの原因になる関数を、observation が指せるようになるという内容です。

一方で、API の `ListAnomalies` が返す anomaly の種類（`signalType`）は `logs`、`metrics`、`traces` の 3 つだけです。プロファイルそのものが anomaly になるわけではなく、observation を説明する材料として使われるという位置付けだと読みました。

## 検証の組み立て

前回の検証キット（[nnydtmg/cloudwatch-profiles-verify](https://github.com/nnydtmg/cloudwatch-profiles-verify)）を使います。EC2 1 台で Java のサンプルアプリを動かし、負荷スクリプトが常にリクエストを送っています。`./mode.sh java slow` に切り替えると、`/api/report` が遅い実装に変わります。遅い実装の関数は 1 行ごとに `Pattern.compile` する `sumOrdersSlow` と、String の `+` 連結を繰り返す `buildCsvSlow` です。

今回はこのアプリから、トレースとメトリクスも CloudWatch に送ります。Observations が anomaly を見つける材料にするためです。1 週間の検証では、ログは送っていません。

比べる条件は次のとおりです。

| | 1 回目 | 2 回目 |
| --- | --- | --- |
| 遅い処理 | `./mode.sh java slow` を 60 分 | 同じ |
| プロファイラ | あり（ADOT と eBPF profiler） | なし（両方止める） |
| トレースとメトリクス | 送る | 送る |

2 回目で eBPF profiler も止めるのは、前回の検証で、eBPF profiler の Java のデータも `profiles-demo-java` に入っていたためです。ADOT Java エージェントのプロファイラだけを止めても、Java のプロファイルはなくなりません。

ADOT Java エージェント 2.32.0 の起動ログには、次の警告が出ていました。

```
OTEL_AWS_SERVICE_EVENTS_FUNCTION_INSTRUMENT_ENABLED=true but OTEL_AWS_SERVICE_EVENTS_PACKAGES_INCLUDE is empty — no functions will be instrumented. Set PACKAGES_INCLUDE to opt in.
```

関数単位のスパンは作られず、スパン名は `GET /api/report` のような操作名だけです。そのため、observation に `sumOrdersSlow` などの関数名が出れば、その出どころはプロファイルだと判断できます。この設定は比べる条件を崩さないよう変えていません。

### 1 週間の追加検証

最初の 1 回で anomaly が出なかったので、遅延の大きさ、長さ、トラフィックを変えたパターンを足しました。プロファイラなしの 2 回目は各パターンの中で行っています。どのパターンもプロファイラありで 1 回、プロファイラを止めて 3 時間後にプロファイラなしで 1 回、同じことを行っています。

| パターン | やること | 確かめること |
| --- | --- | --- |
| P1 | slow と、Java の CPU 上限 10%（systemd の CPUQuota）を 60 分 | 遅延が 100ms を超えれば出るか |
| P2 | slow だけを 3 時間 | 小さい遅延でも長く続けば出るか |
| P1 の繰り返し | P1 をもう一度 | 同じ結果になるか |
| P3 | 負荷を 3 倍にして 1 日半ほどたってから slow を 60 分 | リクエスト数が少ないことが理由か |
| P4 | CPU 上限 3%、負荷 3 倍、slow を同時に 60 分 | `/api/report` と `/api/wait` が同時に遅くなれば出るか |

負荷 3 倍は負荷スクリプトのワーカーを 1 から 3 に増やしたものです。P3 の前（12 月 19 日）に 3 倍にし、P3 の後（12 月 21 日）に 1 に戻しました。

## 構成

```
EC2（Amazon Linux 2023、t4g.medium、us-east-1）
├─ Java アプリ ＋ ADOT Java エージェント 2.32.0
│    トレース・メトリクス・プロファイル ─┐
├─ eBPF profiler 0.167.0（プロファイル）─┤ OTLP/HTTP（127.0.0.1:4318）
└─ CloudWatch エージェント 1.300075.0 ◀──┘
      ├─ トレース   → Transaction Search（aws/spans）
      ├─ メトリクス → CloudWatch（OTLP）
      └─ プロファイル → CloudWatch Profiles
```

### Java アプリの設定

前回の systemd ユニットはそのままにして、次の drop-in を足しました。送り先は同じホストの CloudWatch エージェントで、署名はエージェントがします。

```ini
[Service]
Environment=OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=cw-observations-verify
Environment=OTEL_TRACES_EXPORTER=otlp
Environment=OTEL_METRICS_EXPORTER=otlp
Environment=OTEL_LOGS_EXPORTER=none
Environment=OTEL_TRACES_SAMPLER=parentbased_always_on
Environment=OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf
Environment=OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://127.0.0.1:4318/v1/traces
Environment=OTEL_EXPORTER_OTLP_METRICS_PROTOCOL=http/protobuf
Environment=OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://127.0.0.1:4318/v1/metrics
Environment=OTEL_METRIC_EXPORT_INTERVAL=60000
```

- 前回と同じく、全シグナル共通の `OTEL_EXPORTER_OTLP_ENDPOINT` は使いません。プロファイルの送り先も変わってしまうためです
- `deployment.environment.name` は、Application Signals のサービス一覧で Environment として表示されました

### CloudWatch エージェントの設定

`otlp` に `span_metrics_enabled` を足しました。受け取ったトレースから、リクエスト数、エラー、所要時間のメトリクスをエージェントが作ります（[Receive OTLP data](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-OpenTelemetry-config-applications.html)）。

```json
{
  "agent": { "region": "us-east-1" },
  "opentelemetry": { "collect": { "otlp": { "http_endpoint": "127.0.0.1:4318", "span_metrics_enabled": true } } }
}
```

トレースを OTLP で送るには Transaction Search を有効にしておく必要があります。私のアカウントの us-east-1 では前回の検証から有効のままでした。

![Transaction Search の設定画面。構造化ログとしての取り込みが有効、インデックス率 1%](/images/aws-cloudwatch-observations-profiles/01_transaction_search.jpg)
*Transaction Search の設定画面*

## Omni と Observations の設定

Observations は Omni のスペースの機能です。前回作った Omni のドメインとスペースは削除していたので、us-east-1 で作り直しました。CloudWatch コンソールの Omni から **開始方法** を選ぶと、ドメインとスペースの設定画面が開きます。

![Omni のドメインとスペースの設定画面](/images/aws-cloudwatch-observations-profiles/02_omni_setup_domain.jpg)
*Omni のドメインとスペースの設定画面*

**デフォルト設定を変更** を開くと、「観察結果」の **観測を有効にする** が最初からオンになっていました。ドキュメントのとおり、新しいスペースでは Observations が既定で有効です。

![デフォルト設定の Observations のトグル](/images/aws-cloudwatch-observations-profiles/03_omni_setup_observations.jpg)
*デフォルト設定の Observations のトグル*

今回の検証に関係しないものはオフにしました。

- Bedrock AgentCore オンライン評価ロール、「テストを作成」実行ロール
- スペースアクセスロールの追加権限（カスタムエバリュエーター、DevOps エージェント、リソース検出）
- アラートにデフォルトのアクセスプロファイルの使用を許可する
- リソースタグ強化（有料。既定でオフ）

![スペースアクセスロールの追加権限をオフにした状態](/images/aws-cloudwatch-observations-profiles/04_omni_setup_role_options.jpg)
*スペースアクセスロールの追加権限をオフにした状態*

**スペースを作成** を押すと、進み具合が表示されます。「観測が有効」の行が出ています。

![スペース作成の進み具合](/images/aws-cloudwatch-observations-profiles/05_omni_setup_progress.jpg)
*スペース作成の進み具合*

作成後、CLI でも Observations が有効になっていることを確かめました。

```bash
aws cloudwatchomni get-intelligence-configuration --region us-east-1
# "intelligenceEnabled": true
```

:::message
[Turn on Observations](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-observations-turn-on.html) には `aws cloudwatch get-intelligence-configuration` と書かれています。AWS CLI 2.44.0 では `aws cloudwatch` にこのコマンドはなく、`aws cloudwatchomni` にありました。また、2.32.28 には `cloudwatchomni` 自体がなかったので、CLI を更新しました。
:::

## 手順

検証キットは続編用の構成を環境変数で切り替えられるようにしました。何も付けなければ前回の記事と同じ構成です。

https://github.com/nnydtmg/cloudwatch-profiles-verify/tree/observations-article

```bash
export STACK=cw-observations-verify OBSERVATIONS=on
./deploy.sh                 # 作成（10〜15 分）
./status.sh                 # observations mode: on、profilers が on であること
# 24 時間、何も変えずに基準を取る
./mode.sh java slow         # 1 回目（プロファイラあり）。60 分後に戻す
./mode.sh java fast
./observations.sh 6         # 直近 6 時間の observation と、関数名が出ているか
./profiler.sh off           # プロファイラを止める（Java アプリは再起動）。2 時間空ける
./mode.sh java slow         # 2 回目（プロファイラなし）。60 分後に戻す
./mode.sh java fast
./observations.sh 6
./destroy.sh                # 削除
```

1 週間の追加検証では、CPU の上限と負荷の倍率も切り替えました。切り替えはインスタンス上のタイマーで予定どおりに実行しましたが、この仕組みは検証のための一時的なもので、公開するキットには入れていません。

後半の「エラーを重ねた追加検証」（V1、V2）の条件も、`OBSERVATIONS=extended` でデプロイし、`./inject.sh` で手動で切り替えて試せます（手順はキットの `RUNBOOK-observations.md`）。

`./observations.sh` は `ListObservations` と `ListAnomalies` で結果を取り出すスクリプトです。タイトル、要約、推論、anomaly の説明に `sumOrdersSlow` や `buildCsvSlow` が出ているかを表示します。読み取りだけで、AWS の設定は変えません。

デプロイから約 3 分で、Application Signals のサービス一覧に `profiles-demo-java` が出ました。Environment は `cw-observations-verify` です。Transaction Search の `aws/spans` にも `GET /api/report` と `GET /api/wait` のスパンが届いています。

![Application Signals のサービス一覧。ほかのサービスは隠しています](/images/aws-cloudwatch-observations-profiles/06_appsignals_services.jpg)
*Application Signals のサービス一覧（ほかのサービスは隠しています）*

一方、Omni のサービス一覧の画面にはデプロイから約 45 分たっても何も出ませんでした。そこで、Omni がサービスの関係を持っているコンテキストグラフを CLI で見ました。

```bash
aws cloudwatchomni get-context-graph --region us-east-1 \
  --start-time $(($(date +%s)-3600)) --end-time $(date +%s) --include-metadata
```

`profiles-demo-java` は SERVICE のノードとして入っていて、`signalTypes` は `PROFILES`、`TRACES`、`METRICS` の 3 つでした。メトリクスには、エージェントがスパンから作った `traces.span.metrics.calls` と `traces.span.metrics.duration` が入っていました。ADOT が送った `http.server.request.duration` もあります。操作は `GET /api/report`、`GET /api/wait`、`GET /health` です。

Observations が使う材料は Omni に届いていると判断して、このまま基準取りを進めました。

デプロイから約 1 時間 20 分後（2026 年 12 月 15 日 14:11 UTC）に見直しました。期間が既定の「Past 30 minutes」のままでは空でしたが、「Past 1 day」に広げると `profiles-demo-java` が出ていました。Requests は 15,220、Error rate は 0.0% です。eBPF profiler のプロファイルだけを送っている `profiles-demo-node` と `profiles-demo-python` も並んでいます。

![Omni のサービス一覧（Past 1 day）](/images/aws-cloudwatch-observations-profiles/07_omni_services.jpg)
*Omni のサービス一覧（Past 1 day）*

## 結果

この節の検証期間は 2026 年 12 月 15 日から 23 日です。そのあとの検証は「エラーを重ねた追加検証」の節に書きます。時刻は UTC で書きます。CLI の出力は日本時間（+09:00）で返ってきたので、引用ではそのままにしています。

### 最初の slow 60 分

12 月 16 日 13:03〜14:04 に、プロファイラありで `./mode.sh java slow` を 60 分入れました。Application Signals の Latency（GET /api/report、10 分ごと）を見ると、平均は 1.5ms から 12.5ms に上がりました。p99 は 3.5ms から 28ms です。リクエストは 1 秒に約 1.6 件です。

observation は出ませんでした。`list-anomalies` を時間範囲で呼んでも、anomaly は 0 件でした。プロファイラなしの 2 回目に進んでも比べるものがないので、ここで計画を変え、「検証の組み立て」の 1 週間の追加検証に切り替えました。

### 1 週間の追加検証

| パターン | プロファイラ | 遅延を入れた時刻 | GET /api/report の p99 | anomaly | observation |
| --- | --- | --- | --- | --- | --- |
| P1 | あり | 12/17 01:07〜02:07 | 189ms（上限 4.3ms） | latency_spike 1 件 | なし |
| P1 | なし | 12/17 10:07〜11:07 | 245ms（上限 4.4ms） | latency_spike 1 件 | なし |
| P2 | あり | 12/18 00:07〜03:07 | 26〜31ms | 0 件 | なし |
| P2 | なし | 12/18 11:07〜14:07 | 22〜24ms | 0 件 | なし |
| P1 の繰り返し | あり | 12/19 01:07〜02:07 | 535ms（上限 6.0ms） | latency_spike 1 件 | なし |
| P1 の繰り返し | なし | 12/19 10:07〜11:07 | 267ms（上限 3.9ms） | latency_spike 1 件 | なし |
| P3 | あり | 12/21 01:07〜02:07 | 34ms | 0 件 | なし |
| P3 | なし | 12/21 10:07〜11:07 | 28ms | 0 件 | なし |
| P4 | あり | 12/22 01:07〜02:07 | 13,193ms（上限 5.3ms） | latency_spike 2 件（/api/wait にも） | なし |
| P4 | なし | 12/22 10:07〜11:07 | 3,922ms（上限 5.4ms） | latency_spike 2 件（/api/wait にも） | なし |

- p99 は、anomaly が出た回は anomaly の説明に書かれた 5 分間の値、出なかった回は CloudWatch メトリクスの値です（P3 は 1 時間ごと）。上限は anomaly の説明にある「normal upper bound」です
- anomaly はすべて `traces` の `latency_spike` で、severity は medium でした
- P4 では `/api/wait` の p99 も上がり（プロファイラあり 1,166ms、なし 693ms。上限は約 216ms）、同じ時間に 2 本の anomaly が出ました

遅延を入れた 10 回のうち、anomaly が出たのは P1 と P4 の 6 回です。observation は 1 回も出ませんでした。

![GET /api/report の Latency。P1 の 4 回は p99 が 250〜530ms、P2 の 2 回は 20〜30ms](/images/aws-cloudwatch-observations-profiles/08_cw_latency_p1_p2.jpg)
*GET /api/report の Latency（p99 と平均、5 分ごと）。12/17〜12/19 の 62 時間*

![P4 の 2 回。/api/report と /api/wait の p99 と平均](/images/aws-cloudwatch-observations-profiles/09_cw_latency_p4.jpg)
*P4 の Latency（左がプロファイラあり、右がなし）*

### anomaly は CLI で見る

Omni の画面には anomaly の一覧がなく、observation の詳細の中でしか見られません。observation にまとまらなかった anomaly は、CLI で時間範囲を指定して取り出しました。P4（プロファイラあり）の `/api/wait` の anomaly を抜粋します（ID などは省いています）。

```bash
aws cloudwatchomni list-anomalies --region us-east-1 \
  --time-range "start=2026-12-21T23:32:11Z,end=2026-12-22T13:32:11Z"
```

```json
{
  "service": "profiles-demo-java",
  "signalType": "traces",
  "anomalyType": "latency_spike",
  "severity": "medium",
  "description": "profiles-demo-java / GET /api/wait: p99 latency over a 5-minute window rose to 1166 ms, above its normal upper bound of 216 ms",
  "firstSeenAt": "2026-12-22T10:05:00+09:00",
  "lastSeenAt": "2026-12-22T11:08:00+09:00",
  "occurrenceCount": 1
}
```

`evidenceSamples` には上限を超えた 5 分間の p99 と上限の値が入っていました。関数名やプロファイルを指す項目はありません。

### 1 件だけ出た observation

observation が出たのは、遅延を入れていないときでした。12 月 19 日 16:12 に負荷スクリプトのワーカーを 1 から 3 に増やし（slow なし）、16:48:59 に observation が作られました。

```bash
aws cloudwatchomni list-observations --region us-east-1 \
  --filters '{"timeRange":{"start":"2026-12-19T11:47:00Z","end":"2026-12-19T17:48:00Z"}}'
```

```json
{
  "title": "Telemetry span load surge on profiles-demo-java raising CPU use and queue backlog",
  "summary": "The profiles-demo-java service handled a sharp rise in processed spans. JVM CPU use rose first, then the span queue grew, and span throughput peaked last. No errors or failed calls were seen. The root cause is not confirmed.",
  "severity": "LOW",
  "status": "ACTIVE",
  "createdAt": "2026-12-20T01:48:59+09:00"
}
```

まとめられた anomaly は 3 件で、どれも `metrics` です。

| メトリクス | severity | 内容 |
| --- | --- | --- |
| jvm.cpu.recent_utilization | medium | 0.0273（想定 0.0087、範囲 0.0025〜0.0124） |
| queueSize | medium | 44（想定 8、範囲 2〜14） |
| processedSpans | critical | 579（想定 192、範囲 177〜195） |

Severity が Low なので、Omni の Observations 一覧の既定のフィルター（Active、Visible、High と Medium）では表示されません。Low にチェックを入れて、初めて一覧に出ました。

![Observations 一覧。Severity の Low にチェックを入れると 1 件出る](/images/aws-cloudwatch-observations-profiles/10_observations_list_low.jpg)
*Observations 一覧（Past 7 days、すべてのフィルターにチェック）*

詳細の「What happened」には、CPU、キュー、span 数の順に推論が並び、それぞれに anomaly が 1 件ずつ付いていました。最後の行は「エラーも失敗した呼び出しもなく、ほかのサービスも動いていない」という内容です。

![observation の What happened](/images/aws-cloudwatch-observations-profiles/11_observation_what_happened.jpg)
*observation の What happened*

推論の行を開くと、そのメトリクスのグラフで anomaly の区間が赤く塗られます。

![ProcessedSpans の anomaly。約 200 から約 580 に上がった直後の 30 分ほどが赤い区間](/images/aws-cloudwatch-observations-profiles/12_observation_anomaly_processedspans.jpg)
*ProcessedSpans の anomaly*

このとき Java アプリは速い実装のままなので、原因になる遅い関数はありません。observation の詳細を Open で全体表示しても、関数名やプロファイルの証拠はありませんでした。詳細には「Investigate」ボタンもありますが、押すと調査が始まるため押していません。

負荷を戻したときは、observation は出ませんでした。12 月 21 日 16:12 にワーカーを 3 から 1 に戻すと、anomaly が 3 件出ました。`traces` の `rate_drop`（medium）が `/api/report` と `/api/wait` に 1 件ずつと、`metrics` の processedSpans の低下です。

processedSpans の anomaly は severity が info でした。`details` には `demoted_from: critical` と `uncorroborated: true` が付いていました。

### プロファイラあり・なしの比較

| 見るところ | プロファイラあり | プロファイラなし |
| --- | --- | --- |
| observation | 0 回（5 回中） | 0 回（5 回中） |
| anomaly が出た回 | P1、P1 の繰り返し、P4 | 同じ |
| P1 の Latency の平均（5 分ごと） | 44〜47ms | 18〜22ms |
| 関数名（`sumOrdersSlow` / `buildCsvSlow`） | 出ない | 出ない |

Omni の出力にはプロファイラの有無による差がありませんでした。差が出たのは遅延の大きさです。CPU 上限 10% の P1 では、プロファイラありのほうが平均で 2 倍以上遅くなりました。CPU が足りない状態では、プロファイラ自身の CPU 使用も遅延に加わったとみています（推測。プロファイラの CPU 使用は測っていません）。

## うまくいかなかった原因の推定

1 週間の検証では、この記事の問い（プロファイルがあると Observations が関数名まで指すか）に答えが出ませんでした。遅い関数が動いている間に observation が 1 回も出なかったためです。うまくいかなかった部分を 3 つに分けて、観測したことと推定を書きます。推定はこの時点のもので、ドキュメントに根拠はありません。observation にまとまる条件の推定は、次の節の追加検証の結果と合いませんでした。

### 遅延を入れても anomaly が出なかった回

最初の 1 回、P2、P3 では、p99 は上限の約 5〜8 倍（上限 4〜6ms に対して 22〜34ms）まで上がっていましたが、anomaly は出ませんでした。上限の 40 倍以上になった P1 と P4 では、毎回 anomaly が出ています。P2 は 3 時間続け、P3 はリクエストを 3 倍にしましたが、どちらも出ませんでした。

このことから、遅延が続いた時間やリクエスト数ではなく、上限からどれだけ離れたかで anomaly になるかが決まると推定しています。上限を超えても、超えた幅（割合か ms の差）が小さければ anomaly にしないようです。ドキュメントには「基準を外れた状態が十分長く続くと anomaly になる」とだけあり、倍率や時間の数値は書かれていません。

### anomaly が observation にまとまらなかった

ドキュメントでは、observation は関連する anomaly のグループです。そこで途中までは「同じ時間に複数のシグナルがずれればまとまる」と考えて P4 を足しました。しかし P4 では 2 つの操作に同時に anomaly が出てもまとまらず、負荷を戻したときも 3 件が同時に出てまとまりませんでした。この考えは外れです。

まとまった 1 件とまとまらなかった回を比べると、違いは次の 2 つです。

- まとまった 1 件には severity が critical の anomaly（processedSpans）が入っていました。まとまらなかった回の anomaly は、どれも medium 以下です。負荷を戻したときの processedSpans は、critical から info に下げられ（`demoted_from: critical`）、`uncorroborated: true`（裏付けなし）と付いていました
- まとまった 1 件では原因側のシグナルとして、CPU が上がり、キューがたまり、span 数が増えるという順序のある 3 つのメトリクスがずれていました。遅延を入れた回にずれたのは、応答時間（traces の latency_spike）だけです。CPU などのメトリクスに anomaly は出ていません

ここから、critical の anomaly があり、それを別のシグナルが裏付けるときに observation になるのではないかと推定しています。応答時間の anomaly は結果側のシグナルで、原因側のメトリクスが動かなければ、何本出ても medium のまま単独で残るという見方です。

ほかに、今回の環境には次の条件がありました。

- サービスが `profiles-demo-java` の 1 つだけで、ほかのサービスとのつながりがない
- `./mode.sh` の切り替えは Omni から見えるデプロイや変更のイベントではない。AWS のイベントや GitHub もつないでいない

ドキュメントでは、サービスのつながり（context graph）や変更イベントは anomaly 同士の関連付けを強める材料とされています。どちらもない環境だったこともまとまらなかった理由の候補です。

### 関数名が出なかった

直接の理由は、遅い関数が動いている間に observation が出なかったことです。出た 1 件は速い実装のときのものなので、関数名が出ないのは当然です。

そのため、observation が出ればプロファイルから関数名を指すのかは、1 週間の検証では確かめられませんでした。関数名がどの段階で出るのかも確認できていません。observation の要約や推論に出るのか、「Investigate」で始める調査の中で出るのかは、ドキュメントからは読み取れませんでした。

## エラーを重ねた追加検証

### 追加した条件

遅延だけでは observation にまとまらなかったので、同じ時間にずれるシグナルを増やし、サービスのつながりも足しました。12 月 24 日から 26 日（UTC）に、次の 2 つをプロファイラありとなしで 1 回ずつ、60 分ずつ行っています。

| パターン | やること | 確かめること |
| --- | --- | --- |
| V1 | P1（slow と CPU 上限 10%）に、`/api/report` の 20% を 500 にするエラーを重ねる | 遅延、エラー率、エラーのログが同時にずれれば出るか |
| V2 | Java アプリを呼び出すサービス `profiles-demo-gateway` を足し、24 時間以上たってから V1 と同じことをする | 呼び出し元にもずれが出れば、2 つのサービスがまとまるか |

P1 との違いは、エラーとログです。エラーを返すときに SEVERE のログを出し、Java アプリのログも CloudWatch に送るようにしました。gateway は `GET /api/checkout` を受けて Java アプリの `/api/report` を呼び、エラーが返ると 502 を返します。

### 追加検証の結果

4 回とも、severity が MEDIUM の observation が出ました。

| パターン | プロファイラ | 入れた時刻 | observation が出るまで | サービス | まとめられた anomaly | 関数名 |
| --- | --- | --- | --- | --- | --- | --- |
| V1 | あり | 12/24 13:07〜14:07 | 22 分 | java | 5 件（エラー率、遅延、CPU、メモリ、ログの処理数） | なし |
| V1 | なし | 12/24 22:07〜23:07 | 22 分 | java | 4 件（エラー率、遅延、CPU、ログの処理数） | なし |
| V2 | あり | 12/26 04:07〜05:07 | 6 分 | java、gateway | 11 件（2 つのサービスのエラー率と遅延、gateway のテレメトリの送信量など） | なし |
| V2 | なし | 12/26 13:07〜14:07 | 7 分 | java、gateway | 6 件（2 つのサービスのエラー率と遅延） | なし |

V1（プロファイラあり）の observation は Medium なので、ACTIVE の間は既定のフィルターでも一覧に出ます。次の画面は INACTIVE になったあとのもので、下の Low の 1 件は、負荷を増やしたときのものです。

![Observations 一覧。Medium の 1 件と、12 月 19 日の Low の 1 件が並ぶ](/images/aws-cloudwatch-observations-profiles/13_v1_observations_list.jpg)
*V1（プロファイラあり）のあとの Observations 一覧*

詳細には、CPU とメモリ、エラー率と遅延、ログの処理数の順に推論が並びました。最後の行は、CPU やメモリの上昇とエラーのつながりは時間の一致だけが根拠で、原因のコードパスは確認できていないという内容です。

![V1（プロファイラあり）の observation の詳細。影響を受けたサービスは profiles-demo-java](/images/aws-cloudwatch-observations-profiles/14_v1_observation_detail.jpg)
*V1（プロファイラあり）の observation の詳細*

![エラー率と遅延のグラフ。エラーを入れた時間が赤い区間](/images/aws-cloudwatch-observations-profiles/15_v1_errors_latency.jpg)
*V1（プロファイラあり）のエラー率と遅延の anomaly*

![CPU とメモリのグラフ。エラーを入れた時間に両方とも上がっている](/images/aws-cloudwatch-observations-profiles/16_v1_cpu_memory.jpg)
*V1（プロファイラあり）の CPU とメモリの anomaly*

プロファイラなしでも、メモリの anomaly がないことを除けば、ほぼ同じ内容でした。

![V1（プロファイラなし）の observation の詳細](/images/aws-cloudwatch-observations-profiles/17_v1_no_profiler_detail.jpg)
*V1（プロファイラなし）の observation の詳細*

V2 では、2 つのサービスの anomaly が 1 件の observation にまとまりました。Affected resources には、gateway から Java アプリへの矢印が出ています。タイトルは次のとおりで、Java アプリが原因、gateway が影響を受けた側と読めます。

```
Slow and Failing Java Backend Report Endpoint Causing Gateway Checkout Errors and Latency
```

![V2（プロファイラあり）の observation の詳細。profiles-demo-gateway から profiles-demo-java への矢印が出ている](/images/aws-cloudwatch-observations-profiles/19_v2_two_services.jpg)
*V2（プロファイラあり）の observation の詳細*

推論に書かれた根拠は 2 回で違いました。プロファイラありの回は「Java アプリが先に遅くなった」という順序です。プロファイラなしの回は 2 つのサービスの異常が同時に始まったとされ、向きの根拠は呼び出しの関係でした。どちらも、Java アプリの中の原因は確認できていないとしています。

### プロファイルと関数名

プロファイラを動かしていた V1 と V2 の 2 回とも、observation に `sumOrdersSlow` と `buildCsvSlow` は出ませんでした。API の出力と詳細画面の両方で確かめています。プロファイラなしの回と比べても、observation が出たかどうかは同じで、出るまでの時間の差も 1 分以内です。まとめられた anomaly の件数は違いますが、関数やプロファイルを示すものはありませんでした。今回の条件では、プロファイルを送っていることによる違いは observation から読み取れませんでした。

### まとまる条件の見直し

前の節では、critical の anomaly があり、CPU などの原因側のメトリクスも動いたときに observation になると推定しました。この推定は V1 と V2 の結果に合いません。

- V1（プロファイラあり）の anomaly は high と medium だけで、critical はありませんでした
- V2（プロファイラなし）の anomaly 6 件はすべて `traces` で、メトリクスの anomaly はありませんでした

4 回に共通していたのは、遅延に加えて `/api/report` のエラー率の anomaly（high）が出たことです。遅延だけの回との違いから、エラー率のずれが observation にまとまるきっかけになったとみています。ただし、エラーとログは同時に足したので、どちらの影響かは分けて確かめていません。同じ CPU 上限 10% の P1 では出なかった CPU の anomaly が V1 では出ていて、その理由も分かっていません。

出るまでの時間は、V1 の 22 分に対して V2 では 6〜7 分でした。サービスのつながりが加わったためかもしれませんが、gateway を足すと Java アプリへのリクエストも増えます。`/api/report` は 3 分間で約 250〜270 回から約 780〜1,050 回になっていて、どちらの理由で早くなったかは区別できません。

### observation の状態の変化

エラーと遅延を止めてから INACTIVE になるまでは、3 回が約 1 時間 10 分、V1（プロファイラなし）だけが約 2 時間 10 分でした。

V1（プロファイラなし）の observation は、INACTIVE になったあと、エラーも遅延も入れていないのに、また ACTIVE になりました。V2 の準備で gateway を起動し、プロファイラをオンに戻した約 30 分後です。新しい observation は作られず、同じ observation のタイトルと anomaly が、span の処理数とキューの増加を含む内容に変わっています。INACTIVE に戻ったのは、gateway の起動から約 6 時間 20 分後です。

![gateway の起動後に ACTIVE に戻った observation の詳細](/images/aws-cloudwatch-observations-profiles/18_gateway_started_detail.jpg)
*gateway の起動後に ACTIVE に戻った observation の詳細*

## 検証の限界

- パターンごとに、プロファイラありとなしで 1 回ずつ（P1 は 2 回ずつ）の結果です。順番（あり → なし）の影響もありえます
- `./profiler.sh off` で Java アプリを再起動するので、プロファイラなしの回の前に数時間空けて、再起動による変化と混ざらないようにしています
- 遅い実装への切り替えは、デプロイなど Omni から見える変更として行っていません。変更イベントやリポジトリのコードをつないだときに関数名が出るかは確かめていません
- 「Investigate」の調査は試していません
- Observations はプレビューです。出力の形や判断は変わる可能性があります

## 費用

- Observations：プレビュー中は追加料金なし
- EC2（t4g.medium）、パブリック IPv4、EBS：およそ 1 日 $1（前回と同じ構成）
- トレース：負荷スクリプトの Java のリクエストをすべて記録するので、Transaction Search のスパンの取り込み料金がかかります
- メトリクス：OTLP で送る Java のメトリクスと、スパンから作るメトリクスに、CloudWatch のメトリクスの料金がかかります

Omni のドメインとスペース、IAM ロール、AWS Config のサービスリンクレコーダーはアカウントに残ります。スタックを消しても消えないので、検証用のアカウントで試すのがよいと思います。

## まとめ

- 2026 年 12 月 16〜22 日に、遅い処理を 11 回入れました（最初の 1 回と、追加の 10 回）。遅延だけ（一部は CPU 上限や負荷の変更も併用）では、その間に observation は 1 回も出ませんでした
- 12 月 24〜26 日に、P1 の条件へエラー率 20% とエラーのログを重ねると、4 回とも MEDIUM の observation が出ました。呼び出し元のサービスを足した 2 回では、2 つのサービスの異常が 1 件にまとまりました
- プロファイラがあってもなくても、observation に関数名は出ませんでした。今回の範囲では、Observations でどのサービスのどの操作がおかしいかまで分かり、関数は前回の記事のように Profiles の画面で探すことになります
- 1 週間の検証で anomaly は、p99 が上限の 40 倍以上になった 6 回だけ出ました。どれも `latency_spike`（medium）で、observation にはまとまりませんでした。observation にまとまらない anomaly は Omni の画面に出ないので、`aws cloudwatchomni list-anomalies` で時間範囲を指定して見ます
- 1 週間の検証で observation が出たのは、遅延のない負荷の増加で、CPU、キュー、span 数のメトリクスがまとまった 1 回だけでした。Severity が Low なので、既定のフィルターでは一覧に出ません
- 遅延だけの回との違いから、エラー率のずれが observation にまとまるきっかけになったとみています。遅い実装への切り替えをデプロイなどの変更イベントとして行ったときに、関数名まで出るかはまだ試していません

## 参考

- [CloudWatch Profiles で「どの関数が重いか」まで追ってみた](https://zenn.dev/nnydtmg/articles/aws-cloudwatch-profiles)
- [Observations in CloudWatch Omni（Amazon CloudWatch ユーザーガイド）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-observations.html)
- [Turn on Observations（Amazon CloudWatch ユーザーガイド）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-observations-turn-on.html)
- [Observations API（Amazon CloudWatch ユーザーガイド）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-observations-api.html)
- [Receive OTLP data（Amazon CloudWatch ユーザーガイド）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-OpenTelemetry-config-applications.html)
