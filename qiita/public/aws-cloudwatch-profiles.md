---
title: CloudWatch Profiles で「どの関数が重いか」まで追ってみた
tags:
  - AWS
  - CloudWatch
  - opentelemetry
  - observability
  - Profiling
private: false
updated_at: '2026-12-21T08:09:45+09:00'
id: 9939903e38fb4ab9e9e0
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

この記事は [AWS Community Builders Advent Calendar 2026](https://qiita.com/advent-calendar/2026/aws-community-builders) の 22日目の記事です。

とある SIer でインフラの設計・構築をしている ryosaan（@hr0hr57）です。AWS Community Builder（Cloud Operations）として活動していて、OpsJAWS の運営もしています。好きな AWS サービスは CloudWatch です。

エージェント関連の発表が目立った今年の re:Invent ですが、CloudWatch 好きとして見逃せなかったのが **CloudWatch Profiles**（パブリックプレビュー）です。

今年の夏に「[2026年版・AWSでOpenTelemetryを始めるなら—CloudWatch OTLPサポートを起点に考えてみる](https://zenn.dev/nnydtmg/articles/aws-otel-2026)」という記事を書きました。そこではトレース・ログ・メトリクスを「どの経路で CloudWatch に送るか」を整理しました。今回はその続編として、OTel でトレース・メトリクス・ログに続くシグナルとして仕様化が進んでいるプロファイルを CloudWatch で見てみます。

この記事で分かることは次の 3 つです。

- トレースの先まで追う方法：トレースで分かる「どのスパンが遅いか」から、さらにスパンの中の「どの関数が重いか」まで CloudWatch で確認する流れ
- プロファイルの送り方：ADOT Java エージェントと eBPF profiler の設定、それぞれのデータを CloudWatch エージェント経由で送る構成
- ランタイムごとの見え方：EC2 上の Java・Python・Node.js でフレームグラフに何が出るか、差分ビューで遅くなった関数を見つける手順

## CloudWatch Profiles とは

CloudWatch Profiles はアプリケーションを動かしたまま継続的にプロファイルを取り、「どの関数が CPU やメモリを使っているか」を CloudWatch のコンソールで見られる機能です。2026年11月29日に[パブリックプレビューとして公開](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-profiles-preview/)されました。

ここでいうプロファイルは OpenTelemetry（OTel）で仕様化が進んでいるシグナルの 1 つです。OTel のドキュメントによると、ログ・メトリクス・トレースはそれぞれ「何が起きたか」「システム全体で何が起きているか」「リクエストがどう流れたか」に相当します。これに対してプロファイルは「どのコードがリソースを消費しているか」に相当するシグナルです。[仕様のステータス](https://opentelemetry.io/docs/specs/otel/profiles/)は 2026年12月時点でまだ Alpha です。CloudWatch で扱ううれしさは後述の「なぜ運用者にうれしいのか」で説明します。

扱えるプロファイルは次のとおりです。

- CPU：CPU サンプリング、または Wall-clock サンプリング。Wall-clock では I/O 待ちやロック待ち、スリープも見えます
- Heap：いま使われているメモリがどの呼び出し経路で確保されたか
- Allocations：解放されたかどうかに関係なく、どこでメモリを確保しているか

コンソールではフレームグラフ、Top Functions、Call tree で確認でき、2 つの時間帯を比べる差分ビューもあります。

## なぜ運用者にうれしいのか

CloudWatch Profiles は、OpenTelemetry で仕様化が進んでいるプロファイルのデータを OTLP で受け取ります。AWS が提供する ADOT Java エージェントだけでなく、OpenTelemetry の eBPF profiler で取ったデータも同じコンソールで見られます。

私の現場では、トレースで「このスパンが遅い」までは分かっても、「スパンの中のどの処理が遅いのか」は結局アプリの担当者がローカルで再現してプロファイラを当てるという流れになりがちでした。

ADOT Java エージェントでプロファイルとトレースの両方を有効にしていれば、サンプリングされたトレースから、対応するプロファイルのサンプルにたどれます。アラーム → メトリクス → トレース → プロファイルと、同じ CloudWatch の中で原因の関数まで追えるのは、運用側としてかなりうれしいポイントです。

## 仕組み

プロファイラは次の3つから選べます。

| プロファイラ | 対象 | 備考 |
| --- | --- | --- |
| ADOT Java エージェント | Java のみ。Linux 上の HotSpot JVM（x86_64 / arm64） | v2.32.0 以降 |
| async-profiler | JVM | v4.6 以降。自分でリクエストに署名できない |
| OpenTelemetry eBPF profiler | Linux ホスト上の全プロセス | Python・Node.js など Java 以外はこれ。アプリの変更不要、on-CPU のみ。自分で動かす（otelcol-ebpf-profiler） |

プロファイルデータの送り先は次の3通りです。

- CloudWatch エージェント（v1.300075.0 以降）：IAM ロールで署名して送信
- OpenTelemetry Collector：SigV4 認証を設定して送信
- エンドポイントへ直接送信：SigV4 署名、または CloudWatch の API キー

エンドポイントが受け付けるのは OTLP/HTTP のみです（プロファイラとエージェント・Collector の間は gRPC でも構いません）。送信側には `cloudwatch:PutProfileRecords` の権限が必要です。

## やってみた

### 構成

EC2 1 台（Amazon Linux 2023）で、注文データからレポートを作る小さな Web アプリを Java・Python・Node.js の 3 つで動かし、プロファイラの違いを比べました。どのアプリにも、同じレポートを作る速い実装と遅い実装を用意しています。

- Java：ADOT Java エージェント 2.32.0（wall-clock とメモリ割り当て）
- Python / Node.js：OpenTelemetry eBPF profiler 0.167.0（on-CPU）。ADOT の profiler は Java 専用なので、Java 以外はこれを使います
- 送信はどちらも同じホストの CloudWatch エージェント経由（OTLP/HTTP を 127.0.0.1:4318 で受信し、インスタンスロールで署名）
- 負荷スクリプトが常に 3 つのアプリを叩き、コマンド 1 つで速い実装から遅い実装に切り替えて、処理が遅くなる時間帯を作れるようにしました

![検証環境の構成図](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/00_architecture.png)
*検証環境の構成*

### アプリケーション側の設定ポイント

どのランタイムも、送り先は同じホストの CloudWatch エージェント（`localhost:4318`）にそろえています。アプリから直接 AWS に送らないので、アプリ側に認証情報やエンドポイントの設定はいりません。

#### Java の設定

アプリのコードは変えず、起動時に `-javaagent` で ADOT Java エージェント（2.32.0 以降）を付け、環境変数でプロファイラを有効にします。今回は systemd のユニットに次のように書きました。

```
Environment=OTEL_SERVICE_NAME=profiles-demo-java
Environment=OTEL_AWS_PROFILER_ENABLED=true
Environment=OTEL_AWS_PROFILER_MEMORY_ENABLED=true
Environment=OTEL_AWS_PROFILER_DATA_DIR=/opt/profiles-demo/java/profiler-data
Environment=OTEL_TRACES_EXPORTER=none
Environment=OTEL_METRICS_EXPORTER=none
Environment=OTEL_LOGS_EXPORTER=none
ExecStart=/usr/bin/java -javaagent:/opt/aws-opentelemetry-agent/aws-opentelemetry-agent.jar -cp /opt/profiles-demo/java/classes ProfilesDemo
```

- `OTEL_SERVICE_NAME` がそのままコンソールのサービス名になります
- `OTEL_AWS_PROFILER_ENABLED` で CPU（wall-clock）、`OTEL_AWS_PROFILER_MEMORY_ENABLED` でメモリ割り当てを取ります
- `OTEL_AWS_PROFILER_DATA_DIR` はプロファイラが一時ファイルを書く場所です。アプリの実行ユーザーが書き込めるディレクトリを指定します
- 今回はプロファイルだけを見たいのでトレース・メトリクス・ログの送信は止めています。トレースからプロファイルにたどる場合の設定は「トレースからプロファイルにたどる」の節に書きます

#### Python・Node.js の設定

eBPF profiler はホスト上の全プロセスを外から見るので、アプリのコードも起動オプションも変えません。サービス名を付けたいプロセスにだけ、環境変数を 1 つ足せば済みます。

```
Environment=PROFILES_SERVICE_NAME=profiles-demo-python
```

この環境変数を eBPF profiler（otelcol-ebpf-profiler）側の設定で `service.name` に変換します。

```yaml
receivers:
  profiling:
    include_env_vars: PROFILES_SERVICE_NAME
processors:
  resource/service_name:
    attributes:
      - key: service.name
        from_attribute: process.environment_variable.PROFILES_SERVICE_NAME
        action: insert
exporters:
  otlp_http:
    profiles_endpoint: http://localhost:4318/v1development/profiles
service:
  pipelines:
    profiles:
      receivers: [profiling]
      processors: [resource/service_name]
      exporters: [otlp_http]
```

- `include_env_vars` で、プロファイルに載せる環境変数を指定します。指定した変数だけが `process.environment_variable.*` という属性になります
- `resource` processor でその属性を `service.name` にコピーします。付かなかったプロセスは `unknown_service` に入ります
- プロファイルの送り先は `/v1development/profiles` です（OTLP のプロファイル形式がまだ開発版のため）
- 起動時に `--feature-gates=+service.profilesSupport` を付けないと、profiles のパイプラインが動きません
- eBPF を使うので profiler は root で動かします。ホスト上の全プロセスのメモリと環境変数を読める点は、本番に入れるときに意識しておきたいところです

#### CloudWatch エージェントの設定

CloudWatch エージェントは OTLP を受けるだけの設定です。

```json
{
  "agent": { "region": "us-east-1" },
  "opentelemetry": { "collect": { "otlp": { "http_endpoint": "127.0.0.1:4318" } } }
}
```

- プロファイルを受けられるのは 1.300075.0 以降です。Amazon Linux 2023 の dnf で入るバージョンでは足りないことがあり、その場合は S3 の最新バージョンを入れます
- 受信は `127.0.0.1` だけにして、ホストの外から OTLP を受けないようにしています
- インスタンスロールには `CloudWatchAgentServerPolicy` を付けました。`cloudwatch:PutProfileRecords` はこのポリシーに含まれています

### 手順

検証環境は CloudFormation とシェルスクリプトにまとめて [nnydtmg/cloudwatch-profiles-verify](https://github.com/nnydtmg/cloudwatch-profiles-verify) に置きました。AWS CloudShell ならそのまま動きます。

1. `./deploy.sh` で作成（us-east-1、t4g.medium。セットアップ完了まで 10〜15 分）
2. `./status.sh` で各アプリとプロファイラが動いているか確認
3. 15 分ほど流して平常時のフレームグラフを見る
4. `./mode.sh all slow` で遅い実装に切り替え、15〜20 分後に `./mode.sh all fast` で戻す
5. 差分ビューで slow の時間帯と fast の時間帯を比べる
6. `./destroy.sh` で削除

費用はプレビュー中の CloudWatch Profiles が無料で、EC2・パブリック IPv4・EBS を合わせておよそ 1 日 $1 です（us-east-1、2026 年 12 月時点）。後述の `./trace.sh on` でトレースを送っている間は、スパンの取り込みと保存の料金が別にかかります。SSH もインバウンド通信の許可も不要で、切り替えは SSM Run Command で行います。

### 見えたもの

3 つのランタイムとも、デプロイから 15 分ほどでサービス一覧に出てきました。一覧にあるのは profiles-demo-java / -python / -node と、service.name の付かないホストのプロセスが入る unknown_service です。Java だけ、ADOT 由来の wall・メモリ割り当てと eBPF 由来の cpu が並んでいます。

![プロファイリングされたサービスの一覧](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/01_services.png)
*プロファイリングされたサービスの一覧*

#### Java（ADOT、wall-clock）

何もしていないスレッドの待ち時間が大半を占め、そのままではアプリの処理が埋もれました（後述）。

![Java の wall-clock フレームグラフ（ADOT）](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/03_java_wallclock.png)
*Java の wall-clock フレームグラフ（ADOT）*

#### Python（eBPF、on-CPU）

フレームグラフで `generate_orders` → `<listcomp>` → `randrange` が太く出て、関数名まで普通に読めました。

![Python のフレームグラフ（eBPF、on-CPU）](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/02_python_flamegraph.png)
*Python のフレームグラフ（eBPF、on-CPU）*

#### Node.js（eBPF、on-CPU）

`buildReport` や `generateOrders` のような JS の関数名は読めましたが、一部 `libnode.so.127+0x274aa73` のようにアドレスのまま表示されるものがありました。

![Node.js のフレームグラフ（eBPF、on-CPU）](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/04_node_flamegraph.png)
*Node.js のフレームグラフ（eBPF、on-CPU）*

#### 差分ビューで遅くなった関数を探す

3 つのアプリを遅い実装に切り替えて 15 分ためてから、Python のサービスで比較をオンにし、直近 5 分と 1 時間前を比べました。CPU コアのグラフは約 0.01 から約 0.09 に上がっています。

![比較をオンにした Python のプロファイル（直近 5 分と 1 時間前）](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/05_compare_python.png)
*比較をオンにした Python のプロファイル（直近 5 分と 1 時間前）*

差分のフレームグラフでは、遅い実装の `unique_customers_slow` が Added（新しく出てきた関数）として表示されました。呼び出し元の `build_report` までの経路は Grew、もともとの `generate_orders` は全体に占める割合が下がったので Shrank です。コードを読まなくても「どの関数が増えたか」がひと目で分かります。

![差分フレームグラフ。unique_customers_slow が Added で表示](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/06_diff_flamegraph.png)
*差分フレームグラフ。unique_customers_slow が Added で表示*

### トレースからプロファイルにたどる

最後に、遅いリクエストのトレースから、そのリクエストで動いていた関数まで追えるかを確かめました。対象は Java だけです。今回の構成でサンプルにトレース ID とスパン ID を付けられるのは、ADOT Java エージェントだけです（[Go from a trace to a profile](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-profiles-traces.html)）。eBPF profiler はアプリの外からスタックを読むので、単体ではどのリクエストの処理中なのかが分かりません。

先に通常の CloudWatch コンソールでの見え方、続いて CloudWatch Omni での見え方を書きます。

#### トレースを送る設定

止めていたトレースの送信を、次の環境変数で有効にします。検証環境では `./trace.sh on` で切り替わります。

```
Environment=OTEL_TRACES_EXPORTER=otlp
Environment=OTEL_TRACES_SAMPLER=parentbased_always_on
Environment=OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf
Environment=OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://xray.us-east-1.amazonaws.com/v1/traces
Environment=OTEL_EXPORTER_OTLP_TRACES_HEADERS=x-aws-log-group=/cw-profiles-verify/spans,x-aws-log-stream=profiles-demo-java
```

- 送り先は X-Ray の OTLP エンドポイントです。ADOT Java エージェントが SigV4 で署名するので、インスタンスロールの権限だけで送れます
- `x-aws-log-group` と `x-aws-log-stream` を付けると、スパンは指定したロググループに入ります。この方法では Transaction Search を有効にする必要がありません。ロググループは先に作っておきます
- `OTEL_EXPORTER_OTLP_PROTOCOL` のような全シグナル共通の変数はプロファイルの送信にも使われるので、トレース専用の `OTEL_EXPORTER_OTLP_TRACES_*` で指定します

なお、`OTEL_TRACES_EXPORTER=none` でも、サンプルにはトレース ID が付いていました。止まるのはスパンの送信だけなので、ID は分かっても対応するトレースを開けません。

#### CloudWatch コンソールで絞り込む

`GET /api/report` のようなリクエストの種類ごとなら、プロファイル画面の「その他のサンプルラベル」にある `operation` で絞り込めます。`GET /api/report` を選ぶと、アイドルスレッドの待ち時間が除かれ、時間の約 75% が `buildCsvSlow`、約 20% が `sumOrdersSlow` だと分かりました。どちらも遅い実装の関数です。

![operation で GET /api/report に絞り込んだ Java の wall-clock プロファイル](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/07_operation_filter.png)
*operation で GET /api/report に絞り込んだ Java の wall-clock プロファイル*

1 つのトレースに絞るには、Label に `__trace_id__`、値にトレース ID を入力します。次の画面は 13 ミリ秒かかった 1 リクエストのメモリ割り当てです。88.5 MB のうち 92.66% を `buildCsvSlow` が占めています。

![トレース ID で 1 リクエストに絞り込んだ Java のメモリ割り当て](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/08_trace_id_console.png)
*トレース ID で 1 リクエストに絞り込んだ Java のメモリ割り当て*

`__trace_id__` は入力候補に出ず、確認した範囲では公式ドキュメントにも記載がありません。プレビュー中に変わる可能性があります。

プロファイルのクエリ API でも、同じラベルで絞り込めました。紐付いたトレース ID の一覧は [SelectHeatmap](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Profiles-query-heatmap.html) で取得できます。検証環境の `./spans.sh` はこの API を使っています。

ここまでの絞り込みに CloudWatch Omni は必要ありません。Omni のスペースがなく Transaction Search も無効な環境で確認してみました。CloudWatch コンソールと API の両方で、1 つのトレースに絞り込めています。

一方、トレースの画面から直接プロファイルへ移るリンクは、CloudWatch コンソールでは見つかりませんでした。[Amazon CloudWatch のよくある質問](https://aws.amazon.com/cloudwatch/faqs/)には、X-Ray の遅いトレーススパンからフレームグラフへ移動できると書かれています。今回はトレース詳細、スパン詳細、アクションメニューを確認しましたが、プロファイルへのリンクはありませんでした。ユーザーガイドで手順が説明されているのは Omni だけです。

#### CloudWatch Omni で見る

CloudWatch Omni で見ると、入り口と見えるものが変わります。CloudWatch コンソールではプロファイル画面にトレース ID を手入力しましたが、Omni ではトレースの画面からそのままプロファイルへ移れます。トレースの画面にはリクエストの所要時間とスパンのタイムラインが並び、**Analyze** メニューにはプロファイルのほかにログとメトリクスの分析もあります。

プロファイルを見るには、トレースを開いて **Analyze** → **Analyze profiles** と進みます。

![CloudWatch Omni のトレース画面と Analyze メニュー](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/09_omni_analyze_menu.png)
*CloudWatch Omni のトレース画面と Analyze メニュー*

ただし、ここまでの `wall` の構成ではフレームグラフが開かず、Omni のエージェントがサービス全体のプロファイルを分析する動作になりました。公式ドキュメントによると、これはプロファイルがトレースに紐付いていない場合の動作です。

原因はプロファイルタイプにあると考えています。この構成で ADOT が送るのは `wall` とメモリ割り当てで、トレース ID はこの 2 つに付きます。一方、`process_cpu` は eBPF profiler のデータだけなので、トレース ID がありません。Omni が見ているのは `process_cpu` の紐付けだけで、`wall` とメモリ割り当ての紐付けでは開けないようです。

そこで、ADOT からも `process_cpu` を送るように、プロファイラを `cpu` モードに切り替えます。

1. Java アプリの systemd のユニットに、次の環境変数を足して再起動します。検証環境では `./trace.sh on cpu` で、トレースの送信と合わせて切り替わります

   ```
   Environment=OTEL_AWS_PROFILER_MODE=cpu
   ```

2. 切り替えたあとのリクエストのトレースを Omni で開き、もう一度 **Analyze** → **Analyze profiles** と進みます

今度は、このトレースのフレームグラフが開きました。条件には CloudWatch コンソールで手入力したのと同じ `__trace_id__` が自動で入り、このトレースに紐付いたサンプルだけを表示しているという案内も出ます。

![CloudWatch Omni でトレースから開いたプロファイル](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-cloudwatch-profiles/10_omni_trace_profile.png)
*CloudWatch Omni でトレースから開いたプロファイル*

このリクエストは Java アプリを再起動した直後のもので、クラスの読み込みが多く出ています。

なお、`cpu` の間は `wall` を取れません。wall-clock を見たいときは `OTEL_AWS_PROFILER_MODE` を外して、既定の `wall` に戻します。検証環境では `./trace.sh on` で戻ります。

#### CloudWatch コンソールと Omni の違い

1 つのトレースに絞って見るだけなら、CloudWatch コンソールで足ります。トレースの画面から直接プロファイルへ移りたいときに Omni を使います。

| やりたいこと | CloudWatch コンソール | クエリ API | CloudWatch Omni |
| --- | --- | --- | --- |
| リクエストの種類で絞る（`operation`） | できる | できる | 未確認 |
| 1 つのトレースに絞る | できる（`__trace_id__` を手入力） | できる | できる |
| トレースの画面からプロファイルへ移る | 導線が見つからなかった | 対象外 | できる |

Omni を設定すると、ドメインとスペース、IAM ロール、AWS Config のサービスリンクレコーダーが作られ、Transaction Search などのアカウント設定も変わります。これらは検証環境のスタックを消しても残るので、検証用のアカウントで試すのがよいと思います。

## ハマりどころ・注意点

- Wall-clock プロファイルはそのままだと、何もしていないスレッドの待ち時間が大半を占めてアプリの処理が埋もれ、読みにくくなります。`thread.state`（例：RUNNABLE）で絞り込むと読めるようになります
- OTLP のプロファイル形式はまだ開発版で、受け付けるのは development version 1 のみです。仕様の変更に追従が必要になる可能性があります
- async-profiler は署名ができないため単体では送れず、CloudWatch エージェントか Collector を経由させます（libcurl も必要）
- 今回の構成では、Python と Node.js で見られるのは CPU を使っている時間だけです。eBPF profiler は on-CPU のみなので、I/O 待ちやメモリ割り当ては分かりません。トレース ID も付かないため、1 つのトレースにも絞れません
- Java は 2 つのプロファイラのデータが同じサービスに入りました。eBPF profiler はホスト上の全プロセスを見るので Java も対象になります。eBPF 側には別のサービス名を付けたつもりでしたが、実際は ADOT 側と同じ profiles-demo-java に入り、cpu のプロファイルタイプが増えました。eBPF 側の cpu はほぼ libjvm のフレームなので、Java の関数名は ADOT 側で見るのがよさそうです

## 運用目線で思うこと

### 常時有効にするか

私は常時有効にしておくのが良いと思います。問題が起きてから有効にすると、正常だったときのデータがないので、前後で何が変わったのかを比べられません。データがたまるのを待つことになり、すぐに確認できないのも困ります。有効にするために再デプロイが必要になることもあります。たとえば EKS のアドオンで有効にした場合、対象になるのは新しい Pod だけなので、[ワークロードの再起動が必要](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Profiles-getting-started-kubernetes.html)です。

オーバーヘッドは、公式では CPU 約 2% とされています。料金は、プレビュー中は CloudWatch Profiles 自体に追加料金がかかりません。GA 後の料金はまだ分かりませんが、送るデータの量で決まるなら、ADOT Java エージェントでは次の設定でコストを調整できると見込んでいます。

- 取得する種類：メモリ割り当ての有無（`OTEL_AWS_PROFILER_MEMORY_ENABLED`）と、`wall` か `cpu` か（`OTEL_AWS_PROFILER_MODE`）
- 1 つのプロファイルにまとめる時間：`OTEL_AWS_PROFILER_WINDOW_SECONDS`（既定 60 秒）。[長くまとめるほど送るデータは減ります](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Profiles-overview.html#CloudWatch-Profiles-overview-aggregation)が、1 つのプロファイルに入るサンプルは 16,000 個までです

CloudWatch Profiles 側でサンプリングのレートを変えることには、2026 年 12 月時点では対応していないようです。今は送る側で制御する必要があると思います。今後更新されるかもしれないので、最新の設定は[公式ドキュメント](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Profiles-publish-generate.html)を確認してください。

### 公式に手順がある環境

2026 年 12 月時点で、ユーザーガイドに手順が公開されているのは [Amazon EC2](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Profiles-getting-started-ec2.html) と [Amazon EKS（Kubernetes）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Profiles-getting-started-kubernetes.html) の 2 つです。どちらも ADOT Java エージェントのプロファイラを使い、CloudWatch エージェント経由で送る構成です。ECS など、ほかの環境の手順はまだありません。

### Application Signals との組み合わせ

EKS では、すでに Application Signals が注入している ADOT Java エージェントに設定を足す形で有効にできます。今回は EC2 だけで試したので EKS では未確認ですが、Application Signals を使っている環境なら導入のハードルはかなり低そうです。

### これからに期待すること

Lambda や ECS にも対応すれば、より幅広いワークロードに適用できると期待しています。

## まとめ

- CloudWatch Profiles で、OTel のプロファイルを CloudWatch に集めて「どの関数が重いか」まで見られるようになった
- 差分ビューで、遅くなった時間帯に増えた関数をコードを読まずに特定できた
- Java は ADOT で関数名まで、Python は eBPF でも関数名まで読めた一方、Node.js は一部アドレスのまま表示されるものがあった
- Java は Omni を使わなくても CloudWatch コンソールで 1 つのトレースのプロファイルに絞り込めた。トレースの画面から直接開くには Omni を使う
- まだプレビューで、形式や料金は今後の発表を確認したい

プロファイルを使うと、どこに問題があるのかを具体的に確認できます。アプリの担当者だけでなく、AI も含めて広く課題解決に向き合えるようになるのが、とても良い点だと感じました。

## 参考

- [［アップデート］CloudWatch が profiles をサポートしました（DevelopersIO）](https://dev.classmethod.jp/articles/cloudwatch-profiles/)
- [Amazon CloudWatch now supports profiles (preview)（AWS What's New）](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-profiles-preview/)
- [Profiles in Amazon CloudWatch（Amazon CloudWatch ユーザーガイド）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Profiles.html)
- [Go from a trace to a profile（Amazon CloudWatch ユーザーガイド）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-profiles-traces.html)
- [Sending spans to your own log group（Amazon CloudWatch ユーザーガイド）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Transaction-Search-custom-log-group.html)
- [Set up Omni for a single account（Amazon CloudWatch ユーザーガイド）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-set-up-omni-for-a-single-account.html)
- [Profiles（OpenTelemetry ドキュメント）](https://opentelemetry.io/docs/concepts/signals/profiles/)
- [2026年版・AWSでOpenTelemetryを始めるなら—CloudWatch OTLPサポートを起点に考えてみる（Zenn）](https://zenn.dev/nnydtmg/articles/aws-otel-2026)
