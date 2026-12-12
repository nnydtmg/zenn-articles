---
title: "CloudWatch Profiles を触ってみた：OpenTelemetry で「どの関数が重いか」まで CloudWatch で追う"
emoji: "🔥"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "cloudwatch", "opentelemetry", "observability", "profiling"]
published: false
---

<!-- AWS Community Builders Advent Calendar 2026（12/22）の下書きです。【実体験を追記】【要検証】の箇所はご自身で埋めてください。画像はアカウント ID が写るヘッダーを切り取ってあります。 -->

## はじめに

この記事は [AWS Community Builders Advent Calendar 2026](https://qiita.com/advent-calendar/2026/aws-community-builders) の 22日目の記事です。

とある SIer でインフラの設計・構築をしている ryosaan（@hr0hr57）です。AWS Community Builder（Cloud Operations）として活動していて、OpsJAWS の運営もしています。好きな AWS サービスは CloudWatch です。

エージェント関連の発表が目立った今年の re:Invent ですが、CloudWatch 好きとして見逃せなかったのが **CloudWatch Profiles**（パブリックプレビュー）です。

今年の夏に「[2026年版・AWSでOpenTelemetryを始めるなら—CloudWatch OTLPサポートを起点に考えてみる](https://zenn.dev/nnydtmg/articles/aws-otel-2026)」という記事を書きました。そこではトレース・ログ・メトリクスを「どの経路で CloudWatch に送るか」を整理しましたが、プロファイルには触れていません。今回はその続きとして、OTel でトレース・メトリクス・ログに続くシグナルとして仕様化が進んでいるプロファイルを CloudWatch で見てみます。

この記事で分かることは次の 3 つです。

- **トレースの先まで追う方法**：トレースで分かる「どのスパンが遅いか」から、さらにスパンの中の「どの関数が重いか」まで CloudWatch で確認する流れ
- **プロファイルの送り方**：ADOT Java エージェントと eBPF profiler の設定、それぞれのデータを CloudWatch エージェント経由で送る構成
- **ランタイムごとの見え方**：EC2 上の Java・Python・Node.js でフレームグラフに何が出るか、差分ビューで遅くなった関数を見つける手順

## CloudWatch Profiles とは

CloudWatch Profiles は、アプリケーションを動かしたまま継続的にプロファイルを取り、「どの関数が CPU やメモリを使っているか」を CloudWatch のコンソールで見られる機能です。2026年11月29日に[パブリックプレビューとして公開](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-profiles-preview/)されました。

ここでいうプロファイルは、OpenTelemetry（OTel）で仕様化が進んでいるシグナルの 1 つです。OTel のドキュメントによると、ログ・メトリクス・トレースはそれぞれ「何が起きたか」「システム全体で何が起きているか」「リクエストがどう流れたか」に答えます。これに対してプロファイルは「どのコードがリソースを消費しているか」に答えるシグナルです。仕様のステータスは 2026年12月時点でまだ Alpha です。CloudWatch で扱ううれしさは、後述の「なぜ運用者にうれしいのか」で説明します。

扱えるプロファイルは次のとおりです。

- **CPU**：CPU サンプリング、または Wall-clock サンプリング。Wall-clock では I/O 待ちやロック待ち、スリープも見えます
- **Heap**：いま使われているメモリが、どの呼び出し経路で確保されたか
- **Allocations**：解放されたかどうかに関係なく、どこでメモリを確保しているか

コンソールではフレームグラフ、Top Functions、Call tree で確認でき、2 つの時間帯を比べる差分ビューもあります。

## なぜ運用者にうれしいのか

OpenTelemetry では、メトリクス・ログ・トレースに続くシグナルとしてプロファイルの仕様化が進んでいます。CloudWatch Profiles は、この OTLP のプロファイルデータを受け取れるのが大きな特徴です。

運用の現場では、トレースで「このスパンが遅い」までは分かっても、「スパンの中のどの処理が遅いのか」は、結局アプリの担当者がローカルで再現してプロファイラを当てる、という流れになりがちでした。

CloudWatch Profiles では、トレースを有効にしている場合、サンプリングされたトレースから対応するプロファイルのサンプルにたどれます。アラーム → メトリクス → トレース → プロファイルと、同じ CloudWatch の中で原因の関数まで追えるのは、運用側としてかなりうれしいポイントです。

## 仕組み

プロファイラは次の3つから選べます。

| プロファイラ | 対象 | 備考 |
| --- | --- | --- |
| ADOT Java エージェント | Java のみ。Linux 上の HotSpot JVM（x86_64 / arm64） | v2.32.0 以降 |
| async-profiler | JVM | v4.6 以降。自分でリクエストに署名できない |
| OpenTelemetry eBPF profiler | Linux ホスト上の全プロセス | Python・Node.js など Java 以外はこれ。アプリの変更不要、on-CPU のみ。自分で動かす（otelcol-ebpf-profiler） |

プロファイルデータの送り先は次の3通りです。

- **CloudWatch エージェント**（v1.300075.0 以降）：IAM ロールで署名して送信
- **OpenTelemetry Collector**：SigV4 認証を設定して送信
- **エンドポイントへ直接送信**：SigV4 署名、または CloudWatch の API キー

エンドポイントが受け付けるのは OTLP/HTTP のみです（プロファイラとエージェント・Collector の間は gRPC でも構いません）。送信側には `cloudwatch:PutProfileRecords` の権限が必要です。

## やってみた

### 構成

EC2 1 台（Amazon Linux 2023）に、同じ「遅い処理」を持つ小さな Web アプリを Java・Python・Node.js の 3 つで動かし、プロファイラの違いを比べました。

- **Java**：ADOT Java エージェント 2.32.0（wall-clock とメモリ割り当て）
- **Python / Node.js**：OpenTelemetry eBPF profiler 0.167.0（on-CPU）。ADOT の profiler は Java 専用なので、Java 以外はこれを使います
- 送信はどちらも同じホストの CloudWatch エージェント経由（OTLP/HTTP を 127.0.0.1:4318 で受信し、インスタンスロールで署名）
- 負荷スクリプトが常に 3 つのアプリを叩き、コマンド 1 つで「遅い実装」に切り替えて問題期間を作れるようにしました

![検証環境の構成図](/images/aws-cloudwatch-profiles/00_architecture.png)
*検証環境の構成*

### アプリケーション側の設定ポイント

どのランタイムも、送り先は同じホストの CloudWatch エージェント（`localhost:4318`）にそろえています。アプリから直接 AWS に送らないので、アプリ側に認証情報やエンドポイントの設定はいりません。

#### Java：ADOT Java エージェントを付けて環境変数で有効にする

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
- 今回はプロファイルだけを見たいのでトレース・メトリクス・ログの送信は止めています。トレースからプロファイルにたどるなら、`OTEL_TRACES_EXPORTER` は止めずに X-Ray へ送る設定にします【要検証】

#### Python・Node.js：アプリは環境変数を 1 つ足すだけ

eBPF profiler はホスト上の全プロセスを外から見るので、アプリのコードも起動オプションも変えません。サービス名を付けたいプロセスにだけ環境変数を足します。

```
Environment=PROFILES_SERVICE_NAME=profiles-demo-python
```

この環境変数を、eBPF profiler（otelcol-ebpf-profiler）側の設定で `service.name` に変換します。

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

#### CloudWatch エージェント：OTLP を受けるだけ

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

費用はプレビュー中の CloudWatch Profiles が無料で、EC2・パブリック IPv4・EBS を合わせておよそ 1 日 $1 です（us-east-1、2026 年 12 月時点）。SSH もインバウンドの穴も不要で、切り替えは SSM Run Command で行います。

### 見えたもの

3 つのランタイムとも、デプロイから 15 分ほどでサービス一覧に出てきました（profiles-demo-java / -python / -node と、service.name の付かないホストのプロセスが入る unknown_service）。Java だけ、ADOT 由来の wall・メモリ割り当てと eBPF 由来の cpu が並んでいます。

![プロファイリングされたサービスの一覧](/images/aws-cloudwatch-profiles/01_services.png)
*プロファイリングされたサービスの一覧*

**Python（eBPF、on-CPU）**：フレームグラフで `generate_orders` → `<listcomp>` → `randrange` が太く出て、関数名まで普通に読めました。

![Python のフレームグラフ（eBPF、on-CPU）](/images/aws-cloudwatch-profiles/02_python_flamegraph.png)
*Python のフレームグラフ（eBPF、on-CPU）*

**Java（ADOT、wall-clock）**：何もしていないスレッドの待ち時間が大半を占め、そのままではアプリの処理が埋もれました（後述）。

![Java の wall-clock フレームグラフ（ADOT）](/images/aws-cloudwatch-profiles/03_java_wallclock.png)
*Java の wall-clock フレームグラフ（ADOT）*

**Node.js（eBPF、on-CPU）**：大半は `libnode` のアドレス表示で、JS の関数名（`buildReport`、`generateOrders` など）は一部だけでした。

![Node.js のフレームグラフ（eBPF、on-CPU）](/images/aws-cloudwatch-profiles/04_node_flamegraph.png)
*Node.js のフレームグラフ（eBPF、on-CPU）*

**差分ビューで「遅くなった関数」を探す**：3 つのアプリを遅い実装に切り替えて 15 分ためてから、Python のサービスで比較をオンにし、直近 5 分と 1 時間前を比べました。CPU コアのグラフは約 0.01 から約 0.09 に上がっています。

![比較をオンにした Python のプロファイル（直近 5 分と 1 時間前）](/images/aws-cloudwatch-profiles/05_compare_python.png)
*比較をオンにした Python のプロファイル（直近 5 分と 1 時間前）*

差分のフレームグラフでは、遅い実装の `unique_customers_slow` が Added（新しく出てきた関数）として表示されました。呼び出し元の `build_report` までの経路は Grew、もともとの `generate_orders` は全体に占める割合が下がったので Shrank です。コードを読まなくても「どの関数が増えたか」がひと目で分かります。

![差分フレームグラフ。unique_customers_slow が Added で表示](/images/aws-cloudwatch-profiles/06_diff_flamegraph.png)
*差分フレームグラフ。unique_customers_slow が Added で表示*

【要検証：トレースからプロファイルにたどれるか（今回の環境はトレース未設定）】

## ハマりどころ・注意点

- **Wall-clock プロファイルはそのままだと読みにくい**：何もしていないスレッドの待ち時間が大半を占めて、アプリの処理が埋もれます。`thread.state`（例：RUNNABLE）で絞り込むと読めるようになります
- **OTLP のプロファイル形式はまだ開発版**：受け付けるのは development version 1 のみです。仕様の変更に追従が必要になる可能性があります
- **async-profiler は単体で送れない**：署名ができないため、CloudWatch エージェントか Collector を経由させます（libcurl も必要）
- **Java 以外は eBPF profiler を自分で動かす**：ADOT の profiler は Java 専用です。eBPF profiler は署名しないので CloudWatch エージェント経由で送り、`service.name` が付かないプロセスは `unknown_service` に入ります。既定は on-CPU 時間だけなので、待ちやメモリを見たい場合は Java 側のプロファイラを使います。Collector の resource processor でプロセスの環境変数から service.name を付ける設定は効き、Python・Node.js とも狙ったサービス名で表示されました
- **Java は 2 つのプロファイラのデータが同じサービスに入った**：eBPF profiler はホスト上の全プロセスを見るので Java も対象になります。eBPF 側には別のサービス名を付けたつもりでしたが、実際は ADOT 側と同じ profiles-demo-java に入り、cpu のプロファイルタイプが増えました。eBPF 側の cpu はほぼ libjvm のフレームなので、Java の関数名は ADOT 側で見るのがよさそうです

## 運用目線で思うこと

**常時有効にするか**：継続プロファイリングは、障害が起きてから仕込むのではなく、普段から取っておけることに価値があります。一方でオーバーヘッドと料金は気になるところです。GA 後の料金体系は変わる可能性があるので注意が必要です。なお、プレビュー中は CloudWatch Profiles 自体に追加料金はかからず、公式ではオーバーヘッドは CPU 約 2% とされています。

**Application Signals との組み合わせ**：EKS ではすでに Application Signals が注入している ADOT Java エージェントに設定を足す形で有効にできます。Application Signals を使っている環境なら導入のハードルはかなり低そうです。

**これからに期待すること**：今後 Lambda や複数ランタイムの統合など、もう少し検証やアップデートを待ちたいと思います。

## まとめ

- CloudWatch Profiles で、OTel のプロファイルを CloudWatch に集めて「どの関数が重いか」まで見られるようになった
- 差分ビューで、遅くなった時間帯に増えた関数をコードを読まずに特定できた
- Java は ADOT で関数名まで、Python は eBPF でも関数名まで読めた一方、Node.js は一部にとどまった
- まだプレビューで、形式や料金は今後の発表を確認したい

## 参考

- [［アップデート］CloudWatch が profiles をサポートしました（DevelopersIO）](https://dev.classmethod.jp/articles/cloudwatch-profiles/)
- [Amazon CloudWatch now supports profiles (preview)（AWS What's New）](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-profiles-preview/)
- [Profiles in Amazon CloudWatch（Amazon CloudWatch ユーザーガイド）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Profiles.html)
- [Profiles（OpenTelemetry ドキュメント）](https://opentelemetry.io/docs/concepts/signals/profiles/)
- [2026年版・AWSでOpenTelemetryを始めるなら—CloudWatch OTLPサポートを起点に考えてみる（Zenn）](https://zenn.dev/nnydtmg/articles/aws-otel-2026)
