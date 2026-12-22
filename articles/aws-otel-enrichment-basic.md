---
title: "AWS で OpenTelemetry のエンリッチメントをどう扱うか ― AWS メトリクスの基本エンリッチメントが無料になった今、整理する"
emoji: "🏷️"
type: "tech"
topics: ["aws", "cloudwatch", "opentelemetry", "promql", "observability"]
published: false
---

<!--
下書きメモ（公開前に消す）
- 検証は 2026-12-22 に us-east-1 で実施済み（検証キットは src/otel-enrichment/）
- 事実は 2026-12-14 時点の公式ドキュメントで確認したもの。公開前にもう一度リンク先を確認する
-->

## はじめに

メトリクスやトレースに「どこの・誰の・どの環境の」データかを示す情報を足しておくと、あとから同じクエリで横断して見られるようになります。OpenTelemetry（以下 OTel）では、この情報の付け足しを一般に「エンリッチメント」と呼びます。

AWS 上でこれを考えると、付けられる場所がいくつもあります。アプリの計装、Collector、そして 2026 年に入って CloudWatch 側にも OTel ネイティブの取り込みと加工の仕組みがそろってきました。さらに 2026 年 11 月 27 日には、AWS サービスのメトリクスを OTel 形式にする「基本エンリッチメント」が追加料金なしになりました。

この記事では、OTel のエンリッチメントを AWS 上でどこで付けるかを 4 つの場所に分けて整理し、そのうえで今回無料になった部分と、有効化するときの料金の落とし穴をまとめます。

:::message
この記事の内容は 2026 年 12 月時点の公式ドキュメントにもとづいています。料金や仕様は変わることがあるので、最新の情報は各リンク先で確認してください。
:::

## OTel のエンリッチメントとは

OTel のテレメトリには、データ点そのものに付く属性（datapoint attributes）とは別に、「このテレメトリを出したもの」を表す **リソース属性** があります。`service.name`、`deployment.environment.name`、`cloud.region`、`host.id` などがその例で、セマンティック規約で名前が決められています。

エンリッチメントは、このリソース属性（や必要に応じて datapoint 属性）を足していくことです。付けられる場所は大きく 3 つあります。

| 場所 | 例 | 向いているもの |
|---|---|---|
| 計装側（SDK・エージェント） | `OTEL_RESOURCE_ATTRIBUTES`、`OTEL_SERVICE_NAME`、SDK のリソース検出 | サービス名、バージョン、環境など、アプリ自身が知っていること |
| Collector 側 | `resource` / `resourcedetection` / `transform` プロセッサ | ホストやクラウドの情報、全アプリ共通のラベル、名前の正規化 |
| バックエンド側 | 取り込み時の加工、リソースタグの付与 | アプリや Collector を触らずに後から足したいもの |
たとえば、以前書いた CloudWatch Profiles の検証環境では、Java アプリの起動時に `OTEL_RESOURCE_ATTRIBUTES=deployment.environment=advent-calendar` を渡していました。これが「計装側のエンリッチメント」のいちばん素朴な形です。

<!-- TODO: アドカレ記事へのリンクを入れる -->

### 何のためにエンリッチメントするのか

エンリッチメントをしないと、メトリクスに付いているのは「どのインスタンスか」「どの関数か」といった最小限の識別子だけです。`CPUUtilization{InstanceId="i-0123..."}` を見ても、それがどのチームの、どの環境の、どのサービスのものかは、別の画面でタグや構成を調べないとわかりません。

属性を足しておくと、次のことがクエリ 1 本でできるようになります。

- **絞り込みと集計**：本番だけ、チームごと、サービスごとに `sum by (...)` で見る
- **相関**：同じキー（サービス名や ARN）でメトリクス・ログ・トレースを結び付ける
- **アラートとダッシュボードの共通化**：インスタンスが入れ替わっても、属性で対象を指定しておけばそのまま使える
- **コストと責任の切り分け**：コストセンターや担当チームの属性で、使用量や障害の持ち主をたどる

逆に言えば、目的のない属性はデータ量（＝取り込み料金）とカーディナリティを増やすだけです。「どの単位で絞り込みたいか」「何と結び付けたいか」を先に決めてから付けるのがよいと思います。

## AWS 上でどこで付けるか（4 つの場所）

AWS で OTel を扱う場合、上の 3 か所に AWS 固有の仕組みが加わって、実際には次の 4 つの場所で考えるとわかりやすくなります。

```
[1 自前アプリ／Collector]  ──OTLP──▶  [2 CloudWatch pipelines]  ──▶  CloudWatch（PromQL で参照）
                                                                       ▲
[AWS サービスの標準メトリクス] ──[4 OTel エンリッチメント]────────────────┘
                                    ▲
                        [3 リソースタグのテレメトリ付与]
```

### 1. 自前アプリと Collector で付ける

ADOT（AWS Distro for OpenTelemetry）や OTel Collector、CloudWatch エージェントを使い、送る前にリソース属性を付けます。

- 計装側：`OTEL_RESOURCE_ATTRIBUTES` やリソース検出（EC2 / ECS / EKS / Lambda の detector）で、`cloud.region`、`cloud.account.id`、`host.id` などが付きます。
- Collector 側：`resourcedetection` プロセッサの `ec2` detector などで同じ情報を付けたり、`transform` プロセッサで属性を組み立てたりできます。
- CloudWatch エージェントの OpenTelemetry 形式の設定では、`opentelemetry` セクションの `resource_attributes` に書いた属性がそのまま `@resource.deployment.environment.name` のようなラベルになります（クラシック設定の `append_dimensions` に当たるもの）。

CloudWatch の OTLP エンドポイント（`https://monitoring.<region>.amazonaws.com/v1/metrics`）に送ったメトリクスは、PromQL では次のようなラベルとして見えます。

| OTLP のスコープ | PromQL のラベル | 例 |
|---|---|---|
| リソース属性 | `@resource.<属性名>` | `"@resource.service.name"="checkout"` |
| 計装スコープ | `@instrumentation.<属性名>` | `"@instrumentation.@name"="my-app"` |
| データ点属性 | そのまま（または `@datapoint.<属性名>`） | `method="GET"` |
| AWS 予約 | `@aws.<名前>` | `"@aws.region"="us-east-1"` |

公式ドキュメントのベストプラクティスにも、サービス名・バージョン・環境のような静的な情報はデータ点のラベルではなくリソース属性に入れるよう書かれています。

### 2. CloudWatch pipelines で取り込み時に付ける（2026/6〜）

CloudWatch pipelines は、OTLP で取り込む OTel メトリクスを、保存する前に加工できる仕組みです。アプリや Collector を変えずに、次のことができます。

- `add_attributes`：チームやコストセンター、環境などを足す
- `delete_attributes`：使わない高カーディナリティのラベルを消す
- `rename_attributes` / `rename_metrics` / `substitute_attribute_values`：名前や値をそろえる

```yaml
pipeline:
  source:
    cloudwatch_metrics:
      format: otlp
      selection_criteria:
        - match_all:
            - 'resource.attributes["service.name"] == "payment-service"'
  processor:
    - add_attributes:
        attributes:
          - key: resource.attributes["team"]
            value: "platform-engineering"
  sink:
    - cloudwatch_metrics: {}
```

気をつける点が 2 つあります。

- 対象は OTLP エンドポイントで取り込んだメトリクスだけです。`PutMetricData` や EMF で送ったメトリクスは通りません。
- 消す・書き換える系の処理（`delete_attributes`、`rename_*`、`substitute_attribute_values`、上書きありの `add_attributes`）は、**累積（cumulative）のメトリクスと AWS の vended メトリクスには効きません**。そのまま素通りします。計装スコープ名が `cloudwatch.aws/` で始まるメトリクスは書き換えから保護されています。

料金は、pipelines での処理そのものには追加料金がかからず、OTel メトリクスの通常の取り込み料金と保存料金だけがかかります（[CloudWatch pipelines の Pricing](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-pipelines.html)）。ただし、`add_attributes` で足した属性もデータ点のサイズに含まれるので、そのぶん取り込み量は増えます。

### 3. リソースタグをテレメトリに付ける

アカウント単位の設定「Resource tags for telemetry」を有効にすると、CloudWatch が Resource Explorer のインデックスを使って、AWS のインフラのメトリクスやログに、そのリソースのタグを付けてくれます。

```bash
aws observabilityadmin start-telemetry-enrichment
```

- 設定そのものは **追加料金なし** と公式ドキュメントに書かれています。
- 有効にすると Resource Explorer のインデックスとマネージドビューが作られます（必要な権限に `resource-explorer-2:CreateIndex` などが含まれます）。
- タグは Metrics Insights のクエリやアラーム、Logs Insights（`@aws.tag.env` のようなフィールド）で使えるようになります。

この設定は、次の 4 の「タグ付きレベル」の前提にもなっています。

自前の OTLP メトリクスにもタグが付くかについては、AWS のブログ（Introducing OpenTelemetry and PromQL support in Amazon CloudWatch）に「OTLP エンドポイントから取り込んだメトリクスに AWS のリソース情報が自動で付く」という説明と、EKS の Container Insights の例があります。一方で、CloudWatch のユーザーガイドには自前のメトリクスへの付与条件や料金の扱いがはっきり書かれていませんでした。

今回の検証ではこの設定を有効にしていないので、自前のメトリクスにタグが付くかは確かめていません（後述の「試してみた」では、設定なしの状態で `@aws.tag.*` が付かないことだけを確認しています）。

### 4. AWS の標準メトリクスを OTel にする（OTel エンリッチメント）

EC2 の `CPUUtilization` や Lambda の `Invocations` のような、AWS サービスがクラシックの名前空間とディメンションで出しているメトリクス（vended メトリクス）を、OTel のデータ点に変換して PromQL で扱えるようにする機能です。

変換されたメトリクスには次の情報が付きます。

| PromQL のラベル | 内容 | 例 |
|---|---|---|
| `InstanceId` など | 元のディメンション（データ点属性として残る） | `i-0123456789abcdef0` |
| `"@resource.cloud.resource_id"` | リソースの ARN | `arn:aws:ec2:us-east-1:123456789012:instance/i-0123...` |
| `"@resource.cloud.provider"` | クラウド | `aws` |
| `"@resource.cloud.region"` | メトリクスの発生リージョン | `us-east-1` |
| `"@resource.cloud.account.id"` | メトリクスの発生アカウント | `123456789012` |
| `"@instrumentation.@name"` | 元のサービス | `cloudwatch.aws/ec2` |
| `"@aws.tag.<キー>"` | リソースタグ（タグ付きレベルのみ） | `production` |

元のクラシックのメトリクスはそのまま残り、既存のダッシュボードやアラーム、API にも影響しません。

```promql
# チームごとの Lambda 呼び出し数（タグ付きレベルの場合）
sum by ("@aws.tag.Team")(
  {"Invocations", "@instrumentation.@name"="cloudwatch.aws/lambda"}
)
```

## アップデート：基本レベルが無料に（2026/11/27）

2026 年 11 月 27 日の発表で、この OTel エンリッチメントに 2 つのレベルができ、ARN などだけを付ける「基本」が追加料金なしになりました。

| レベル | 付くもの | 料金 |
|---|---|---|
| 基本エンリッチメント | ARN（`cloud.resource_id`）、クラウド、リージョン、アカウント ID、計装スコープ | 追加料金なし |
| リソースタグエンリッチメント | 基本の内容＋リソースタグ（`@aws.tag.*`） | OTel Vended Metric Enrichment として課金（$0.50/GB）。タグが 1 つ以上付いたデータ点だけが対象で、タグが付かなかったデータ点は無料で通る |
以前は有効にすると、対象のメトリクスすべてのデータ点に取り込み料金がかかっていました。今回のアップデートで、タグが要らなければ無料で AWS のメトリクスを PromQL の世界に持ってこられるようになりました。タグを付ける場合も、名前空間やメトリクス名で対象を絞れます（`IncludeFilters` / `ExcludeFilters`）。

そのほかの要点です。

- CloudWatch Omni を設定したときは、基本エンリッチメントが既定で有効になります。
- アカウント × リージョン単位の設定です。複数リージョンで使うなら、リージョンごとに有効にします。
- CloudWatch の OTel メトリクスに対応しているすべてのリージョンで使えます。

### 何が「基本」で、どこからが課金なのか

付くラベルで分けると、境目は「リソースタグ（`@aws.tag.*`）を付けるかどうか」の 1 点です。

```
基本エンリッチメント（追加料金なし）
  元のディメンション          InstanceId など
  @resource.cloud.resource_id  ARN
  @resource.cloud.provider     aws
  @resource.cloud.region       リージョン
  @resource.cloud.account.id   アカウント ID
  @instrumentation.@name       cloudwatch.aws/ec2 など
────────────── ここから下が課金対象 ──────────────
リソースタグエンリッチメント（OTel Vended Metric Enrichment, $0.50/GB）
  @aws.tag.<キー>              Team, Env などのリソースタグ
```

課金の単位にも注意が要ります。タグ付きレベルでも、課金されるのは **タグのラベルが 1 つ以上付いたデータ点** だけです。タグの付いていないリソースのメトリクスは、タグ付きレベルのままでも料金がかかりません。

この機能とは別に、関係する料金を並べておきます（2026 年 12 月時点の料金ページ）。

| 項目 | 料金 |
|---|---|
| 基本エンリッチメント | 追加料金なし |
| リソースタグエンリッチメント | $0.50/GB（タグが付いたデータ点のみ） |
| リソースタグをテレメトリに付ける設定（前提設定） | 追加料金なし |
| 自前の OTLP メトリクスの取り込み | $0.50/GB（属性やリソース情報も含めたサイズ） |
| PromQL のクエリ | コンソールは無料、API とアラームは 100 万サンプルあたり $0.01 |

### どういう目的でどちらを選ぶか

| やりたいこと | レベル |
|---|---|
| AWS のメトリクスを、自前の OTel メトリクスと同じ PromQL で見たい | 基本 |
| ARN・アカウント・リージョンで自前メトリクスと結び付けたい | 基本 |
| 複数アカウント・リージョンのメトリクスを、ラベルで区別しながらまとめて見たい | 基本 |
| チームや環境などのタグで AWS のメトリクスを集計したい、アラームを分けたい | タグ付き |

まずは基本で始めて、タグでの集計が本当に必要になったら、`IncludeFilters` で対象の名前空間を絞ったうえでタグ付きに上げる、という順番がコストを読みやすいと思います。

## 試してみた

### 構成

us-east-1 に小さな EC2（t4g.micro）を 1 台置き、次の 2 種類のメトリクスを同じ PromQL で並べます。

```
EC2（Amazon Linux 2023, t4g.micro）
├─ Python のデモアプリ（OTel SDK 1.46.2）
│    OTEL_SERVICE_NAME=enrich-demo
│    OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=blog-verify,team=from-sdk            ← 1 の計装側
├─ OTel Collector（otelcol-contrib 0.167.0）
│    hostmetrics（system.cpu.utilization）
│    resourcedetection/ec2 で cloud.* と host.id を付ける                                      ← 1 の Collector 側
│    transform で cloud.resource_id（EC2 の ARN）を組み立てる                                   ← 1 の Collector 側
│    └─ SigV4 で CloudWatch の OTLP エンドポイントへ
└─（AWS が出す）EC2 の CPUUtilization ── 基本エンリッチメント ──▶ PromQL                       ← 4
```

:::message
最初は t4g.nano（メモリ 512MB）で試しましたが、起動時の `dnf install python3.12` がメモリ不足で強制終了しました。スワップを足しても CPU クレジットの制限で終わらなかったため、t4g.micro（1GB）に変えています。
:::

ポイントは、自前のメトリクスにも `cloud.resource_id` を Collector で付けておくことです。vended メトリクス側の ARN は `"@resource.cloud.resource_id"`、元のディメンションは `InstanceId` というラベルになります。一方、OTel の EC2 リソース検出は `host.id`（インスタンス ID）や `cloud.region` は付けますが、`cloud.resource_id` は付けません。そのままだとラベル名が合わず、2 つを結び付けられません。

結び付け方は 2 通り考えられます。

1. Collector の `transform` で `cloud.resource_id` を組み立てて、ラベル名と値をそろえる（今回はこちら）
2. クエリ側で `label_replace` を使い、`InstanceId` を `"@resource.host.id"` にコピーしてから `on(...)` で結ぶ

Collector の設定のうち、エンリッチメントに関わるのは次の部分です。

```yaml
processors:
  resourcedetection/ec2:
    detectors: [ec2]
  transform/arn:
    error_mode: ignore
    metric_statements:
      - context: resource
        statements:
          - set(attributes["cloud.resource_id"], Concat(["arn:aws:ec2:", attributes["cloud.region"], ":", attributes["cloud.account.id"], ":instance/", attributes["host.id"]], "")) where attributes["host.id"] != nil and attributes["cloud.resource_id"] == nil
```

otelcol-contrib 0.167.0 では、この設定のまま起動してメトリクスを送れました。ただし起動ログには次の注意が出ます。

- `resourcedetection` と `hostmetrics` という名前は非推奨の別名で、`resource_detection` と `host_metrics` に変わっている
- OTTL のパスは `resource.attributes[...]` のようにコンテキストを付けて書くよう求められる（今回は自動で補われた）
- `batch` プロセッサは非推奨で、exporter 側のバッチ設定に移るよう案内される

### 手順

1. 基本エンリッチメントを有効にする（レベルを必ず明示）

   ```bash
   aws cloudwatch get-otel-enrichment --region us-east-1   # 先に今の状態を見る
   aws cloudwatch start-otel-enrichment --no-enable-tag-enrichment --region us-east-1
   ```

   検証したアカウントでは一度も有効にしていなかったので、`get-otel-enrichment` の結果は `"Status": "Stopped"` でした。有効化したあとは次のようになります。

   ```json
   {
       "Status": "Running",
       "EnableTagEnrichment": false
   }
   ```

2. 検証用スタックをデプロイする（CloudFormation テンプレートと Collector の設定は [nnydtmg/zenn-articles の src/otel-enrichment](https://github.com/nnydtmg/zenn-articles/tree/main/src/otel-enrichment) に置いています）
3. 10〜15 分ほど待って、Query Studio で確認する

### 結果

#### AWS の EC2 メトリクス（基本エンリッチメント）

```promql
histogram_avg({"CPUUtilization", "@instrumentation.@name"="cloudwatch.aws/ec2"})
```

![Query Studio で vended の CPUUtilization を表示したところ](/images/otel-enrichment/query-studio-vended-cpu.png)

返ってきたラベルは次のとおりです（アカウント ID とインスタンス ID は伏せています）。

```
@aws.account                          123456789012
@aws.region                           us-east-1
@instrumentation.@name                cloudwatch.aws/ec2
@instrumentation.cloudwatch.solution  CloudWatchOTelEnrichment
@instrumentation.cloudwatch.source    aws.ec2
@resource.cloud.account.id            123456789012
@resource.cloud.provider              aws
@resource.cloud.region                us-east-1
@resource.cloud.resource_id           arn:aws:ec2:us-east-1:123456789012:instance/i-0xxxxxxxxxxxxxxxx
InstanceId                            i-0xxxxxxxxxxxxxxxx
__temporality__                       delta
```

ドキュメントの表にある ARN・クラウド・リージョン・アカウント ID・計装スコープが付き、元のディメンション `InstanceId` も残っていました。インスタンスには `Team=blog-verify` タグを付けていますが、基本レベルなので `@aws.tag.Team` は付いていません。ほかに `@instrumentation.cloudwatch.solution="CloudWatchOTelEnrichment"` というラベルも付いていて、エンリッチメントで変換されたデータだと見分けられます。

:::message alert
メトリクス名は `"CPUUtilization"` のように引用符で囲みます。`{CPUUtilization, ...}` と書くと `invalid label matcher, expected label matching operator after 'CPUUtilization'` というエラーになりました。波かっこの中にメトリクス名を書く UTF-8 形式では、引用符が必要です（`CPUUtilization{...}` と外に出す書き方なら引用符なしでも書けます）。
:::

同じメトリクスに `max` を当てると、結果は空で、`PromQL info: ignored histogram in` という警告が返りました。EC2 の `CPUUtilization` はヒストグラムとして保存されているため、ドキュメントどおり `histogram_avg` などを使う必要があります。

#### Collector から送った自前メトリクス

```promql
(1 - avg by ("@resource.cloud.resource_id")(
  {"system.cpu.utilization", "@resource.service.name"="enrich-demo-host", state="idle"}
)) * 100
```

![Query Studio で自前の system.cpu.utilization を表示したところ](/images/otel-enrichment/query-studio-hostmetrics.png)

`"@resource.cloud.resource_id"` に、Collector で組み立てた EC2 の ARN が入りました。値は vended 側の ARN と同じ文字列です。

デモアプリのメトリクス（`demo.requests`）には、次のように 2 か所で付けた属性がそろって付いていました。

| 付けた場所 | ラベル |
|---|---|
| 計装側（`OTEL_SERVICE_NAME` / `OTEL_RESOURCE_ATTRIBUTES`） | `@resource.service.name="enrich-demo"`、`@resource.deployment.environment.name="blog-verify"`、`@resource.team="from-sdk"` |
| 計装側（SDK が自動で付ける） | `@resource.telemetry.sdk.language="python"`、`@resource.telemetry.sdk.version="1.46.2"` など |
| Collector 側（`resourcedetection/ec2`） | `@resource.cloud.*`、`@resource.host.id`、`@resource.host.type`、`@resource.host.image.id` など |
| Collector 側（`transform/arn`） | `@resource.cloud.resource_id` |
| CloudWatch が付ける | `@aws.account`、`@aws.region` |

```promql
sum by ("@resource.deployment.environment.name", "@resource.team", "@resource.host.id")(
  rate({"demo.requests"}[5m])
)
```

OTel SDK の既定どおり累積（`__temporality__="cumulative"`）で入っていて、`rate` で 1 秒あたり約 0.41 件（2 秒に 1 回のリクエストとほぼ一致）が返りました。

一方、自前のメトリクスに `@aws.tag.*` は付いていません。今回は「リソースタグをテレメトリに付ける」設定（3）を有効にしていないので、これは想定どおりです。3 を有効にしたときに自前のメトリクスにもタグが付くか、付いた場合の課金の扱いは、今回は確かめていません。

#### 2 つを ARN で並べる

```promql
  avg by ("@resource.cloud.resource_id")(
    histogram_avg({"CPUUtilization", "@instrumentation.@name"="cloudwatch.aws/ec2"})
  )
- on("@resource.cloud.resource_id")
  (1 - avg by ("@resource.cloud.resource_id")(
    {"system.cpu.utilization", "@resource.service.name"="enrich-demo-host", state="idle"}
  )) * 100
```

![ARN で結び付けて差を出したところ](/images/otel-enrichment/query-studio-join.png)

`on("@resource.cloud.resource_id")` で 1 対 1 に結び付き、結果が返りました。ある時点の値は vended が 0.34%、hostmetrics が 0.23% で、直近 1 時間の差は 0.05〜0.26 ポイントの間で動いていました。vended はいつも少し高めに出ますが、ほぼアイドルの小さなインスタンスなので、測り方（ハイパーバイザー側か OS 内か）と収集タイミングの違いが出た程度の差です。

最初は idle を除かずに `avg` を取ったため、差が -12 ポイントになりました。hostmetrics の `system.cpu.utilization` は `state`（`idle`、`user`、`system` など 8 種類）ごとの系列なので、そのまま平均すると値がほぼ 1/8（12.5%）になります。比べるときは「1 − idle」を使うか、idle 以外を足し合わせます。単位も、vended は %（0〜100）、hostmetrics は比率（0〜1）なので、100 倍してそろえます。

#### label_replace 版（方法 2）

```promql
label_replace(
  histogram_avg({"CPUUtilization", "@instrumentation.@name"="cloudwatch.aws/ec2"}),
  "@resource.host.id", "$1", "InstanceId", "(.*)"
)
```

CloudWatch の PromQL でもエラーにならず、`"@resource.host.id"` のような `@` やドットを含むラベル名を新しく作れました。これで vended 側にも `"@resource.host.id"` が付くので、Collector で ARN を組み立てなくても `on("@resource.host.id")` で自前のメトリクスと結び付けられます。ただしクエリが長くなるので、普段から使うなら Collector で `cloud.resource_id` をそろえておくほうが楽です。

## 料金の落とし穴

### レベルを指定しないと有料のタグ付きになる

ここがいちばん大事です。公式ドキュメントに「Resource tag enrichment is the default, and it's charged」とはっきり書かれています。

| やり方 | 指定しないと | 基本にするには |
|---|---|---|
| CLI | タグ付き（有料） | `--no-enable-tag-enrichment` |
| SDK / API | タグ付き（有料） | `EnableTagEnrichment=false` |
| CloudFormation（`AWS::CloudWatch::OTelEnrichment`） | タグ付き（有料） | `EnableTagEnrichment: false` |
| Terraform（`aws_cloudwatch_otel_enrichment`） | タグ付き（有料） | 2026-12-14 時点で、引数にレベルの指定がない（使えるのは `include_filters` / `exclude_filters` など） |
| コンソール | 選んだほう | 「Basic enrichment」だけをオンにする |

Terraform は、公式ドキュメントの例でもタグ付きレベルとして説明されていて、前提の `aws_observabilityadmin_telemetry_enrichment` も必要です。基本レベルだけを使いたい場合は、いまのところ CloudFormation か CLI で有効にするのが確実です。

<!-- 公開前に Terraform Registry の aws_cloudwatch_otel_enrichment を再確認（Pulumi の同じリソースのページで引数を確認した） -->

### すでに有効なら start は何もしない

レベルを変えるときは `update-otel-enrichment` を使います。すでに有効なアカウントで `start-otel-enrichment` を呼んでも何も起きず、`EnableTagEnrichment` は無視されます。11 月 27 日より前に有効にしていたアカウントは、有料のタグ付きレベルのままになっている可能性があるので、`get-otel-enrichment` で今のレベルを確認しておくと安心です。

```bash
aws cloudwatch get-otel-enrichment --region us-east-1
```

### update はフィルタを丸ごと置き換える

`update-otel-enrichment` で `EnableTagEnrichment` を省くと、レベルはそのまま残ります。一方で、`IncludeFilters` と `ExcludeFilters` は毎回丸ごと置き換わります。フィルタを使っているなら、レベルだけ変えるときも今のフィルタを一緒に渡します。

```bash
aws cloudwatch update-otel-enrichment \
  --no-enable-tag-enrichment \
  --include-filters '[{"Namespace": "AWS/EC2"}]'
```
基本レベルに切り替えると、約 6 分で新しいデータにタグのラベルが付かなくなります。タグで絞ったり集計したりしているクエリ、ダッシュボード、アラームは、新しいデータに当たらなくなる点に注意です。

### PromQL を API から呼ぶと別料金

コンソール（Query Studio やダッシュボード）からのクエリは無料ですが、PromQL の HTTP API で問い合わせると、スキャンしたサンプル 100 万件あたり $0.01 かかります。Grafana などから定期的に問い合わせる場合や、PromQL を評価するアラームにはこの料金がかかります。

### 自前の OTel メトリクスは通常の取り込み料金

基本エンリッチメントが無料なのは、AWS の vended メトリクスを変換する部分です。自前アプリや Collector から OTLP で送るメトリクスは、通常どおり $0.50/GB の取り込み料金がかかります。ラベルやリソース属性もバイト数に含まれるので、Collector や pipelines で付けた属性の分だけ量は増えます。

### 名前と型の違い

- 一部のメトリクスは名前が変わります（例：API Gateway の `4XXError` を `Method` ディメンション付きで見ると `4XXErrorByMethod`）。
- EC2 の `CPUUtilization` など、一部の vended メトリクスはヒストグラムとして保存されます。`min` / `max` はヒストグラムを無視して空の結果を返すので、`histogram_avg` や `histogram_quantile` を使います。

今回の検証でも、EC2 の `CPUUtilization` に `max` を当てると結果が空になり、`PromQL info: ignored histogram in` という警告が返りました。

## まとめ

どの場所で何を付けるかを表にまとめます。

| 付けたいもの | おすすめの場所 | 理由 |
|---|---|---|
| サービス名、バージョン、環境 | 1 計装側（`OTEL_RESOURCE_ATTRIBUTES`） | アプリ自身が一番よく知っている |
| リージョン、アカウント、ホスト、ARN | 1 Collector 側（`resourcedetection` / `transform`） | 全アプリ共通で付けられ、AWS 側のラベルとそろえられる |
| チーム、コストセンターなど後から決まるもの | 2 CloudWatch pipelines | アプリや Collector を触らずに足せる |
| AWS リソースのタグ | 3 リソースタグのテレメトリ付与 | タグ運用をそのまま使える（設定自体は無料） |
| AWS サービスの標準メトリクスを PromQL で | 4 OTel エンリッチメント（基本） | 11/27 から無料。レベルの明示だけは忘れずに |

AWS のメトリクスを PromQL で扱いたいだけなら、基本エンリッチメントを `--no-enable-tag-enrichment` 付きで有効にするのが今いちばん手軽です。タグでの集計が必要になったら、フィルタで対象を絞ったうえでタグ付きレベルに上げる、という順番がよさそうです。

実際に試してみると、基本エンリッチメントを有効にして 10 分ほどで、EC2 の `CPUUtilization` が ARN 付きの OTel メトリクスとして PromQL から見えるようになりました。Collector で `cloud.resource_id` をそろえておけば、自前のメトリクスとも `on(...)` 1 つで結び付けられます。詰まったのは、メトリクス名を引用符で囲まないとパースエラーになる点と、hostmetrics の CPU 使用率が状態ごとの系列になっている点の 2 つでした。どちらもエンリッチメントそのものではなく PromQL 側の話なので、クエリを書くときに気をつければ済みます。

## 参考

- [Amazon CloudWatch announces basic OpenTelemetry enrichment at no additional cost（2026/11/27）](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-opentelemetry-enrichment/)
- [AWS vended metrics in OpenTelemetry format](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTelEnrichment.html)
- [PromQL querying](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-PromQL-Querying.html)
- [Enable resource tags on telemetry](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/EnableResourceTagsOnTelemetry.html)
- [Resource tags for telemetry](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/resource-tags-for-telemetry.html)
- [Metrics pipeline processors](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-pipeline-processors.html)
- [Publish custom metrics with OpenTelemetry](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-otel-send.html)
- [OTel metrics pricing and storage](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-otel-pricing.html)
- [Introducing OpenTelemetry and PromQL support in Amazon CloudWatch（AWS Cloud Operations Blog）](https://aws.amazon.com/blogs/mt/introducing-opentelemetry-promql-support-in-amazon-cloudwatch/)
- [Amazon CloudWatch 料金](https://aws.amazon.com/cloudwatch/pricing/)
- [CloudWatch の AWS 提供メトリクスに基本エンリッチメントの概念が生まれ…（DevelopersIO）](https://dev.classmethod.jp/articles/cloudwatch-aws-vended-basic-metric-free/)
