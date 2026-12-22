---
title: 2026年版・AWSでOpenTelemetryを始めるなら—CloudWatch OTLPサポートを起点に考えてみる
tags:
  - AWS
  - opentelemetry
  - CloudWatch
  - observability
  - otel
private: false
updated_at: '2026-12-22T23:18:07+09:00'
id: 2bf3d733a6318b758a5c
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

:::note
2026年6月に確認した AWS × OpenTelemetry の構成パターンを、ECS Fargate で試した結果と公式ドキュメントを基にまとめました。メトリクスの OTLP 直接取り込みはプレビュー時点の内容を含むため、採用前にリンク先の最新情報も確認してください。

2026年12月：CloudWatch Logs のサブスクリプションフィルターが OTLP の送信先に対応したため、仕様、検証手順、実機での検証結果を第10章に追記しました。
:::

## この記事でわかること

- CloudWatch OTLP 直接送信と Collector 経由の違い
- どの構成を、どんな条件で選ぶべきか
- 導入前に知っておくべき制約・コスト・落とし穴
- CloudWatch Logs から OTLP エンドポイントへログとスパンを送る、サブスクリプションフィルターの確かめ方と、awslogs ドライバのログと OTLP で取り込んだログの届き方の違い（2026年12月追記）

## はじめに：選択肢が増えて、むしろ迷うようになった

社内のシステムに OpenTelemetry（OTel：アプリからトレース・メトリクス・ログを出すための標準仕様と実装群）を導入しようとして、「で、結局どれを使えばいいの？」と迷ったのが、この記事を書いたきっかけです。

少し前まで、「AWS で OpenTelemetry をやる」と言えば答えはほぼ一つでした。ADOT（AWS が提供する OpenTelemetry ディストリビューション）の Collector（アプリとバックエンドの間でテレメトリを集約・加工・転送するコンポーネント）を立て、X-Ray と CloudWatch に送る。それ以外の道は事実上なかったのです。

ところが状況は変わりました。CloudWatch が **トレース・ログ・メトリクスの3シグナルすべてを OTLP（OTel のデータ送信プロトコル）で直接受信できる** ようになり、Collector を一切挟まずに送るという選択肢が現実的になりました。トレース／ログについては [Transaction Search の提供（2024年11月）](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-cloudwatch-visibility-application-transactions/)で OTLP エンドポイント経由の取り込みが可能になり、メトリクスも [2026年4月に OTLP 直接取り込みが追加](https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-cloudwatch-opentelemetry-metrics/)されました（執筆時点ではプレビュー）。これによって CloudWatch はオブザーバビリティの三本柱をオープン標準のプロトコル一本で受けられるようになっています。

つまり今は「ADOT 一択」ではなく、複数の入り口から選べる時代です。選択肢が増えたのは良いことですが、私も最初は「で、結局どれを使えばいいのか」がよくわからなくて困りました（同じように迷っている方は多いんじゃないかなと思います）。この記事はそこを自分なりに整理してみたものです。

## 1. まず決めること：Collector を置くか

私が最初に決められずにいたのは、Collector を置くかどうかでした。この記事では比較しやすいように、試した構成を次の3つに分けます。なお、これは AWS が定義する3分類ではありません。経路Cは経路Bのうち、Collector 自体を自前ビルドする場合を分けたものです。

- **経路A：collector-less（ADOT SDK で直接送信）** — アプリの SDK が CloudWatch / X-Ray の OTLP エンドポイントへ直接送る。最小構成。
- **経路B：Collector 経由（CloudWatch Agent / ADOT Collector / upstream Collector）** — アプリ → Collector → CloudWatch。集約・フィルタ・サンプリング・Prometheus 受信を担う。
- **経路C：カスタム Collector** — 標準に無いコンポーネントが要る、または非 AWS 環境から送るときに自前ビルドの Collector を使う。

今回検証した OTLP 構成では、3経路とも CloudWatch のシグナル別エンドポイントへ送ります。ただし、**経路だけを無条件に差し替えられるわけではありません**。自動・手動計装で作るスパンは再利用しやすい一方、SigV4 認証、exporter、サンプリング、Application Signals 用の processor、ログの送信先は構成ごとに見直します。また、後述する Fluent Bit の CloudWatch Logs output は OTLP エンドポイントを通りません。

**図1（今回比較した構成）**: A は SDK から直接、B/C は Collector を経由して、シグナル別の OTLP エンドポイントへ送ります。

```mermaid
flowchart LR
    SDK["アプリ + OTel SDK<br/>(送信設定は経路ごと)"]

    SDK -->|"経路A：直接送信 (SigV4)"| EP
    SDK --> COLB["経路B<br/>Collector<br/>(CloudWatch Agent /<br/>ADOT / upstream)"]
    SDK --> COLC["経路C<br/>カスタム Collector"]

    COLB -->|"SigV4"| EP
    COLC -->|"traces は SigV4 のみ<br/>logs・metrics は bearer token も可"| EP

    subgraph EP["Amazon CloudWatch：シグナル別 OTLP エンドポイント"]
        direction TB
        XRAY["xray<br/>/v1/traces"]
        LOGS["logs<br/>/v1/logs"]
        MON["monitoring<br/>/v1/metrics（プレビュー）"]
    end
```

### 構成ごとの機能差

| 機能 | 経路A（collector-less / ADOT SDK） | 経路B（Collector 経由） | 経路C（Custom Collector） |
| --- | --- | --- | --- |
| Application Signals（APM・サービス検出・サービスマップ） | ○ | ○（CloudWatch Agent / ADOT Collector 前提。upstream単体は要確認） | △（要 `awsapplicationsignals` プロセッサ。標準の `collector-contrib` イメージには非同梱で、自前ビルドか ADOT Collector が必要。詳細は§8の実機検証） |
| スパン／トレースサマリの検索・分析 | ○ | ○ | ○ |
| ログサマリの検索・分析 | △（ログ送信手順はあるが、言語/SDK・機能差を確認） | ○ | ○ |
| AWS インフラ属性によるエンリッチメント | × | △（Collector種別による） | ○ |
| ランタイムメトリクス（JVM 等）とアプリの相関 | × | ×〜○（Collector種別による） | ○ |
| 対応シグナル | Metrics / Traces中心。Logsは言語/SDK依存 | 構成次第でLogs / Metrics / Traces | 構成次第でLogs / Metrics / Traces |

※ 経路Bの「Collector 経由」は、CloudWatch Agent / ADOT Collector / upstream OpenTelemetry Collector をまとめた呼び方です。Application Signals、AWSインフラ属性によるエンリッチメント、ランタイムメトリクス相関は、どの Collector ディストリビューションを使うかで変わります。実装時は AWS 公式の [feature support 表](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPGettingStarted.html)を確認してください。

ここで注意したいのは、**OTLP のスパンが Transaction Search で検索できることと、Application Signals のサービス指標が生成されることは別**だという点です。Application Signals には対応する ADOT SDK または `awsapplicationsignals` processor が必要です。特に経路Cは upstream Collector の標準イメージだけでは APM 指標が出ません（§8で実機検証）。

## 2. 先に知るべき共通制約

経路を選ぶ前に、全経路に共通でかかる制約を押さえます。

### OTLP エンドポイント（シグナルごとに別ホスト）

CloudWatch の OTLP エンドポイントは **シグナルごとに別ホスト** です（`us-east-1` の例）：

- トレース：`https://xray.us-east-1.amazonaws.com/v1/traces`
- ログ：`https://logs.us-east-1.amazonaws.com/v1/logs`
- メトリクス：`https://monitoring.us-east-1.amazonaws.com/v1/metrics`（[プレビュー](https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-cloudwatch-opentelemetry-metrics/)）

プロトコルは **HTTP のみ（gRPC 非対応）**、OTLP 1.x、ペイロードは binary / json、圧縮は gzip か none。

### エンドポイントのサイズ制限（Collector を挟む理由にもなる）

- traces：1リクエスト最大 5MB / 10,000 spans
- metrics：1リクエスト最大 1MB / 1,000 datapoints
- logs：通常 1MB（リージョンによって Large Log Objects の扱いあり）

量が増えると、batch processor やサンプリングを挟む動機になります。これが経路B/Cの実利の一つです。

### 認証

- AWS 認証情報を使う場合は SigV4。upstream Collector の設定例では `sigv4auth` extension を使う。
- bearer token 認証は **メトリクスとログのみ**（サービスごとに別 API キー）。**トレースは bearer token 非対応で SigV4 のみ**。
- bearer token は長期キーなので、Secrets Manager / Parameter Store / Kubernetes Secret から注入する。設定ファイルへの直書きは全経路で禁止。

### Transaction Search

**トレースを OTLP エンドポイントに送る前に Transaction Search を有効化** しておくこと。これが有効でないとスパンが X-Ray OTLP エンドポイントに届きません。

### サンプリングとコスト（最重要の落とし穴）

collector-less で traces を直接送る場合、使用する ADOT SDK の既定値によっては **100% サンプリング** になります。X-Ray の集中サンプリングを使うには、対応する ADOT SDK とサンプリングルール取得先の設定が必要です。`xray` sampler は upstream の全言語 SDK で共通に使える設定ではありません。**PoC 後は、利用言語・エージェントの公式手順を確認してサンプリングを見直してください**。取り込み量とコストに直結します。

例としてローカルサンプリングで5%にする場合：

```bash
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.05
```

ADOT Java で X-Ray 集中サンプリングを使う場合の設定例（CloudWatch Agent など、サンプリングルールを提供するコンポーネントが別途必要）：

```bash
OTEL_TRACES_SAMPLER=xray
OTEL_TRACES_SAMPLER_ARG=endpoint=http://cloudwatch-agent.amazon-cloudwatch:2000
```

## 3. 先にアプリを計装する

経路をどれにするかと関係なく、まずアプリを計装します。OTel SDK を入れ、自動計装で HTTP・DB・各種クライアントのスパンを取れるようにするのが基本です。

### 言語別の自動計装の現況

- **Java / Node.js / Python / .NET** — エージェント型の自動計装が整っており、コードをほぼ変えずにスパンとメトリクスを取得できます。
- **Go** — Go は Java / Node.js / Python / .NET のような一般的な言語エージェント型 auto-instrumentation ではなく、eBPF ベースの zero-code instrumentation（OpenTelemetry Go Automatic Instrumentation / OBI）が進行中（work in progress）です。`net/http`・`database/sql`・gRPC など対応パッケージはコード変更なしで取れますが、対応範囲・制約を確認し、必要に応じて手動計装を併用するのが現実的です。本番では eBPF のオーバーヘッドやシンボル情報を残したビルドが要る点にも注意します。

### リソース属性が可視化の質を決める

計装時に設定する **リソース属性** が、後の可視化での見え方を大きく左右します。特に重要なのが次の3つです。

- `service.name` — Application Signals のダッシュボードでサービス名として表示。未設定だと `UnknownService`。
- `deployment.environment` — アプリが動く環境。Application Signals の「Hosted In」として表示。
- `aws.log.group.names` — メトリクス↔ログ相関を有効化（複数なら `&` 区切り）。

これらは ADOT SDK では `OTEL_RESOURCE_ATTRIBUTES` で渡します。X-Ray のトレースアノテーションや CloudWatch メトリクスのディメンションにも変換されるため、最初に丁寧に設計しておくと後の検索・フィルタが楽になります。

**コードサンプル①（最小計装・Java）**：ADOT Java エージェントを取得してアタッチする最小例。

```bash
curl -L -O https://github.com/aws-observability/aws-otel-java-instrumentation/releases/latest/download/aws-opentelemetry-agent.jar

JAVA_TOOL_OPTIONS="-javaagent:./aws-opentelemetry-agent.jar" \
OTEL_RESOURCE_ATTRIBUTES="service.name=my-java-svc" \
java -jar my-app.jar
```

## 4. 経路A：CloudWatch に直接送る（collector-less / ADOT SDK）

最速で始められる道です。Collector を運用しないぶん、構成要素はアプリと IAM だけです。

AWS 公式の [collector-less 手順](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLP-UsingADOT.html)は、アプリから直接送る方法として ADOT SDK を案内しています。CloudWatch の OTLP エンドポイントへ AWS 認証情報で送る場合は、公式の[認証仕様](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPEndpoint.html)にあるとおり **SigV4 署名**が必要なため、本記事のコードサンプルと実機検証も ADOT Java エージェントを使います。ADOT が OTLP の必須条件というわけではなく、upstream SDK でも、トレースは SigV4 対応の送信処理を用意すれば直接送信できます。ログとメトリクスは SigV4 のほか bearer token でも直接送信できます。upstream SDK の標準 OTLP exporter をそのまま使って3シグナルを送るなら、Collector の `sigv4auth` extension で署名する **経路B** が自然です。

### 始める前の必須チェック

- **Transaction Search を有効化**（トレースを送るなら必須）。
- 重複コストを避けるため、ADOT SDK 側の Application Signals は無効（`OTEL_AWS_APPLICATION_SIGNALS_ENABLED=false`、デフォルト）のまま。
- **traces のサンプリングを確認**（デフォルト 100% の可能性。第2章参照）。
- ログ送信時は `x-aws-log-group` / `x-aws-log-stream` ヘッダで送信先を指定。**LogGroup / LogStream は事前作成が必要**。
- collector-less でもログ送信手順は用意されていますが、対応言語・バージョン・制約があるため、ログまで含める場合は利用言語ごとの ADOT SDK ドキュメントを確認してください。
- IAM は、トレースなら `AWSXrayWriteOnlyPolicy`、ログなら `logs:PutLogEvents` / `logs:DescribeLogGroups` / `logs:DescribeLogStreams`。認証情報は ADOT SDK が AWS SDK 経由で自動探索。
- 最低バージョン（Java）：ADOT Java エージェント 2.11.2 以降。

**図2（経路Aの最小構成）**: アプリ（ADOT Java エージェント同梱）が、3本のエンドポイントへ直接 SigV4 で送ります。間に Collector はありません。

```mermaid
flowchart LR
    APP["アプリ<br/>(ADOT Java エージェント同梱)<br/>※ Collector なし"]

    APP -->|"SigV4 / 直接"| XRAY["xray<br/>/v1/traces"]
    APP -->|"SigV4 / 直接"| LOGS["logs<br/>/v1/logs"]
    APP -->|"SigV4 / 直接"| MON["monitoring<br/>/v1/metrics（プレビュー）"]

    subgraph CW["Amazon CloudWatch"]
        direction TB
        XRAY
        LOGS
        MON
    end
```

**コードサンプル②（経路A 環境変数フルセット・Java）**：トレース＋ログを us-east-1 へ直接送る起動例。

```bash
JAVA_TOOL_OPTIONS="-javaagent:./aws-opentelemetry-agent.jar" \
OTEL_METRICS_EXPORTER=none \
OTEL_TRACES_EXPORTER=otlp \
OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf \
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://xray.us-east-1.amazonaws.com/v1/traces \
OTEL_LOGS_EXPORTER=otlp \
OTEL_EXPORTER_OTLP_LOGS_PROTOCOL=http/protobuf \
OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=https://logs.us-east-1.amazonaws.com/v1/logs \
OTEL_EXPORTER_OTLP_LOGS_HEADERS=x-aws-log-group=MyLogGroup,x-aws-log-stream=default \
OTEL_TRACES_SAMPLER=parentbased_traceidratio \
OTEL_TRACES_SAMPLER_ARG=0.05 \
OTEL_RESOURCE_ATTRIBUTES="service.name=my-java-svc" \
java -jar my-app.jar
```

> ※スパンは `aws/spans` ロググループに、ログは指定した LogGroup に入ります。

**経路Aが向くケース**：PoC、小〜中規模、AWS に閉じてよい構成、Collector の運用人員を割きたくないチーム。ECS / EC2 の小規模アプリは経路Aから始めやすいです。

![アプリケーションマップ](https://static.zenn.studio/user-upload/8dbd9df1c408-20260801.png)

![アプリケーションシグナルでの依存関係](https://static.zenn.studio/user-upload/cd722e2ae707-20260801.png)

![トランザクション検索でのトランザクション一覧](https://static.zenn.studio/user-upload/d7a67ffc8d6b-20260801.png)

## 5. 経路B：Collector / Fluent Bit を挟む（CloudWatch Agent / ADOT / upstream Collector）

経路A に Collector を1段足すと、何が解けるのか。ここでいう Collector は主に OpenTelemetry Collector を指しますが、ログ収集では Fluent Bit を組み合わせる構成も実務上よく使われます（後述）。

- **複数アプリ・ホストの集約** — CloudWatch への接続数を1本にまとめる。
- **送信前の加工** — 属性の付け外し、バッチ化、サンプリングを Collector 側で。アプリを再デプロイせずに量・中身を制御。
- **Prometheus 受信** — Prometheus receiver などで取り込んだメトリクスを、CloudWatch 側の対応機能で PromQL ライクに扱える構成を取りやすい（CloudWatch の OpenTelemetry メトリクス／PromQL 対応は[プレビュー](https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-cloudwatch-opentelemetry-metrics/)）。

なお、AWS で最も無難に始める Collector 経由の構成は、CloudWatch Agent に含まれる pre-packaged OpenTelemetry setup を使う方法です。この記事では理解しやすさのため「Collector」と表現しますが、実装時は CloudWatch Agent / ADOT Collector / upstream Collector のどれを使うかを明示して選んでください。

### 設定の肝：otlphttp exporter + sigv4auth extension

送り先は経路A と同じ OTLP エンドポイントです。`otlphttp` exporter に `sigv4auth` extension を組み合わせ、シグナルごとに `service` を変えて認証します（ログ→`logs`、トレース→`xray`、メトリクス→`monitoring`）。IAM は EC2 / EKS いずれも `CloudWatchAgentServerPolicy`。EKS なら IRSA でロールをサービスアカウントに紐づけます。

**図3（経路Bの集約・加工構成）**: 複数のアプリ → 1つの Collector → 3エンドポイントへ。Collector 内に sigv4auth とパイプラインがあります。

```mermaid
flowchart LR
    A1["アプリ1"] --> COL
    A2["アプリ2"] --> COL
    A3["アプリ3"] --> COL

    subgraph COL["OpenTelemetry Collector<br/>(CloudWatch Agent / ADOT / upstream)"]
        direction TB
        PIPE["receivers → processors<br/>(batch / サンプリング)"]
        AUTH["sigv4auth extension"]
    end

    COL -->|"SigV4 / 1本に集約"| XRAY["xray<br/>/v1/traces"]
    COL -->|"SigV4 / 1本に集約"| LOGS["logs<br/>/v1/logs"]
    COL -->|"SigV4 / 1本に集約"| MON["monitoring<br/>/v1/metrics（プレビュー）"]

    subgraph CW["Amazon CloudWatch"]
        direction TB
        XRAY
        LOGS
        MON
    end
```

**コードサンプル③（Collector YAML、logs + traces を us-east-1 へ）**：

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
exporters:
  otlphttp/logs:
    compression: gzip
    logs_endpoint: https://logs.us-east-1.amazonaws.com/v1/logs
    headers:
      x-aws-log-group: MyApplicationLogs
      x-aws-log-stream: default
    auth:
      authenticator: sigv4auth/logs
  otlphttp/traces:
    compression: gzip
    traces_endpoint: https://xray.us-east-1.amazonaws.com/v1/traces
    auth:
      authenticator: sigv4auth/traces
extensions:
  sigv4auth/logs:
    region: "us-east-1"
    service: "logs"
  sigv4auth/traces:
    region: "us-east-1"
    service: "xray"
service:
  extensions: [sigv4auth/logs, sigv4auth/traces]
  pipelines:
    logs:
      receivers: [otlp]
      exporters: [otlphttp/logs]
    traces:
      receivers: [otlp]
      exporters: [otlphttp/traces]
```

> メトリクス用は exporter の endpoint を `https://monitoring.us-east-1.amazonaws.com/v1/metrics`、`sigv4auth` の `service` を `monitoring` にし、`batch` プロセッサ（例：`send_batch_size: 200`, `timeout: 10s`）を挟みます。

補足：Application Signals で確実に100%のスパンを記録したい重要アプリでは、SDK 側のサンプラーを `always_on` にしておくことが公式に推奨されています（コストとのトレードオフに注意）。

**経路Bが向くケース**：複数サービスを集約したい、本番でコスト・ノイズを制御したい、Prometheus 資産を活かしたい、AWS サポート付きにしたいチーム。EKS / 複数サービスなら経路Bが自然です。

![アプリケーションマップ](https://static.zenn.studio/user-upload/b0ac03ccf7e7-20260801.png)

![アプリケーションシグナルでの依存関係](https://static.zenn.studio/user-upload/6c46d79979d6-20260801.png)

![トランザクション検索でのトランザクション一覧](https://static.zenn.studio/user-upload/4b89822d4fbf-20260801.png)

![トレースマップ](https://static.zenn.studio/user-upload/658d62c0393a-20260801.png)

### Fluent Bit はログ収集の現実解

ここで、AWS のログ収集でよく登場する **Fluent Bit** にも触れておきます。OpenTelemetry Collector がトレース・メトリクス・ログをまとめて扱える汎用パイプラインなのに対し、Fluent Bit はもともと **ログ収集・転送に強い軽量エージェント** です。EKS / ECS / EC2 では、アプリの標準出力やコンテナログを Fluent Bit で集めて CloudWatch Logs に送る構成がよく使われます。

すべてを OpenTelemetry Collector に寄せる必要はありません。実務では役割で分担する構成も自然です。ただし、Fluent Bit の `cloudwatch_logs` output は CloudWatch Logs API へ送るため、前章までの「CloudWatch OTLP へ送る経路」とは別経路です。

| 役割 | よく使うコンポーネント | 向いている用途 |
| --- | --- | --- |
| トレース | ADOT Java Agent + OTel Collector | X-Ray / Application Signals へ送る |
| メトリクス | OTel Collector / CloudWatch Agent | ランタイムメトリクス、Prometheus 受信、CloudWatch Metrics |
| ログ | Fluent Bit / CloudWatch Agent / OTel Collector | コンテナログ、標準出力、CloudWatch Logs |

ログだけを Fluent Bit に任せると、構成は次のようになります。

```text
Java App + ADOT Java Agent
  ├── traces → OTel Collector → X-Ray / Application Signals
  └── stdout logs → Fluent Bit → CloudWatch Logs
```

この構成の利点は、ログ収集を既存の Fluent Bit 運用に乗せつつ、トレースは OpenTelemetry の文脈で扱えることです。EKS では DaemonSet として Fluent Bit を配置し、各ノードのコンテナログを集める構成が取りやすく、ECS では FireLens 経由で Fluent Bit を使えます。

Fluent Bit から CloudWatch Logs に送る最小イメージは次のとおりです。

```yaml
pipeline:
  outputs:
    - name: cloudwatch_logs
      match: '*'
      region: us-east-1
      log_group_name: my-application-logs
      log_stream_prefix: from-fluent-bit-
      auto_create_group: on
```

実運用では、LogGroup を自動作成するか IaC で事前作成するか、ロググループ／ストリーム名を Kubernetes metadata から組み立てるか、retention policy をどこで管理するか、JSON で構造化して送るか、トレース相関のため trace id / span id をログに含めるか、といった点を検討します。

> Fluent Bit は OpenTelemetry Collector の完全な代替というより、ログ収集に強い軽量エージェントです。トレースやメトリクスまで含めて OpenTelemetry のパイプラインで統一したい場合は OTel Collector、ログ収集を堅実に運用したい場合は Fluent Bit、という役割分担で考えるとわかりやすいです（CloudWatch OTLP エンドポイントへ OpenTelemetry 形式で送る OpenTelemetry output plugin もありますが、まずは「ログは Fluent Bit、トレースは OTel Collector / ADOT SDK」と分けて考えるのが理解しやすいです）。

## 6. 経路C：カスタム Collector とマルチクラウド

標準ディストリビューションに無いレシーバ／プロセッサ／エクスポータが要る、または **AWS の外（他クラウド、オンプレ、CI/CD）からも送りたい** ときは、カスタム Collector を使います。

### bearer token 認証という逃げ道

AWS 認証情報を持たせられない環境では bearer token（API キー）認証が使えます。ただし制約があります。

- bearer token が使えるのは **メトリクスとログのエンドポイントのみ**（サービスごとに別 API キー）。
- **トレースは bearer token 非対応で SigV4 のみ**。

bearer token なら AWS SDK 依存も認証情報ファイルも要らないので、非 AWS プラットフォームでも Collector を動かせます。

**コードサンプル④（bearer token で metrics を送る、抜粋）**：

```yaml
extensions:
  bearertokenauth:
    filename: "/etc/otel/cw-api-key"
exporters:
  otlphttp:
    metrics_endpoint: "https://monitoring.us-east-1.amazonaws.com/v1/metrics"
    auth:
      authenticator: bearertokenauth
service:
  extensions: [bearertokenauth]
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp]
```

:::note alert
API キーを設定ファイルに直書きしない。`filename` でマウントしたシークレットを読むか、`${env:VAR}` でシークレットマネージャから注入します。
:::

**経路Cが向くケース**：マルチクラウド／ハイブリッド前提、将来 Grafana など AWS 外のバックエンドにも分岐させたい、標準に無いコンポーネントが要るチーム。オンプレ / 他クラウド / CI から送る場合も経路C（ただし traces は SigV4 が必要）。

## 7. 可視化レイヤ：どの経路でも CloudWatch でどう見えるか

経路A〜Cのどれを選んでも、可視化の入り口は基本的に共通です。

### Application Signals（APM の中心）

Transaction Search を有効にして OTLP で送ったスパンは検索・分析できます。一方、Application Signals のサービスマップやサービス指標を使うには、対応する ADOT SDK または Collector の `awsapplicationsignals` processor による追加処理が必要です。OTLP エンドポイントへ送るだけで自動的に有効になるわけではありません。

- **サービスマップ** — 検出したサービスと依存関係を自動マッピング。依存先のヘルスやデプロイ時刻も見える。
- **SLO / SLI** — 自動収集される Latency と Availability を SLI として、宣言的に SLO を定義できる。Availability は `(1 - Fault Rate) × 100`（Fault は 5xx）。エラーバジェットの消費が速いとアラートが上がる。
- **トラブルシューティングドロワー** — エラー率が高いサービスノードをクリックすると、指標・直近のデプロイ・依存先のヘルスが1か所に出る。

### トレース ↔ ログ の相関

Application Signals の trace to log correlation を有効にすると、トレース ID とスパン ID がアプリログに自動注入され、トレース詳細画面の下部に対応するログが出ます。

有効化はロギング設定側で行います。Java（Logback）なら encoder の pattern に次を挿入します：

```text
trace_id=%mdc{trace_id} span_id=%mdc{span_id} trace_flags=%mdc{trace_flags} %5p
```

トレース ID の MDC 注入やログ収集方法は、言語、ロギングライブラリ、EKS / ECS / EC2 の実行環境で手順が異なります。メトリクスからログへ移動できるようにする場合も、`aws.log.group.names` を付けるだけでなく、対象のロググループ名と実際の送信先が一致していることを確認します。

トレース詳細とアプリログに同じ `trace_id` / `span_id` が表示され、対象リクエストのログへ移動できれば、相関情報が保たれています。

## 8. 実機検証メモ：3経路を動かしてわかったこと

ここまでの内容を確かめるため、3経路すべてを実際にデプロイ**して検証しました（Java アプリ＋ADOT Java エージェント 2.11.2-aws、DynamoDB を叩く最小ワークロード。経路は CDK の context フラグで切り替え）。ドキュメントだけでは気づきにくい落とし穴がいくつかあったので共有します。

### Transaction Search の有効化＝「送信先を CloudWatch Logs に切り替える」こと

第2章で触れた「トレース送信前に Transaction Search を有効化」の実体は、**トレースセグメントの送信先を CloudWatch Logs に変更すること**でした。

```bash
aws xray update-trace-segment-destination --destination CloudWatchLogs
# ACTIVE になるまで数分。確認：
aws xray get-trace-segment-destination
#   → Destination: CloudWatchLogs / Status: ACTIVE
```

X-Ray Insights の有効化とは別物です。ここを `CloudWatchLogs` にしていないと、OTLP で送ったスパンは `aws/spans` に取り込まれず、コンソールにも CLI にも出てきません（「送れているはずなのに見えない」の典型原因）。

デモをデプロイしてリクエストを送った後、Transaction Search でデモアプリの `service.name` を検索します。トレース ID、HTTP ステータス、所要時間が表示されていれば、スパンは CloudWatch に取り込まれています。

検索は Transaction Search の UI から `service.name` を指定してもいいですが、スパンは `aws/spans` ロググループに入るので、CloudWatch Logs Insights でも同じことを確認できます。

```
fields @timestamp,
       resource.attributes.service.name as service,
       traceId,
       attributes.http.response.status_code as status,
       durationNano / 1000000 as duration_ms
| filter resource.attributes.service.name = 'my-java-svc'
| sort @timestamp desc
| limit 50
```

エラーだけ拾いたいときは `| filter attributes.http.response.status_code >= 400` を足します。ただし `aws/spans` のフィールド名は OTel の属性がドット区切りで平坦化されて入っており、SDK・言語・セマンティック規約のバージョンで `http.response.status_code` と `http.status_code` のようにブレます。まず `fields @message | sort @timestamp desc | limit 5` で実データのキー名を確認してから、上のクエリのフィールド名を合わせるのが確実でした。

![トランザクション検索例](https://static.zenn.studio/user-upload/63301ace65d2-20260801.png)

### collector-less はメトリクスを明示的に止める（`OTEL_METRICS_EXPORTER=none`）

ADOT エージェントの既定は `OTEL_METRICS_EXPORTER=otlp`（送信先 `localhost:4318`）です。Collector が居ない collector-less でそのまま起動すると、毎リクエスト「メトリクス送信に失敗（`localhost:4318` に接続不可）」の WARN/ERROR がログを埋めます。**コードサンプル②のように `OTEL_METRICS_EXPORTER=none` を明示**するのが正解でした（送りたいシグナルだけを有効化する）。

### 検証のときだけサンプリングを 100% にする

第2章のサンプリングの話は実感を伴いました。注意したいのは向きが2つあることです。ADOT SDK で **サンプラーを何も設定しなければ既定は 100%（`parentbased_always_on`）** で、こちらは PoC のまま放置すると取り込み量とコストが跳ねます（第2章の警告どおり）。一方、今回の検証では第2章のサンプルにならって **明示的に 5%（`parentbased_traceidratio` / `0.05`）を設定**していたため、逆に Lambda を数十回叩いた程度では `aws/spans` にスパンがほとんど出ず、「壊れている？」と勘違いしました。**動作確認の間だけ 100%（`1.0`）にして、確認できたら本来のレートに戻す**のが安全でした。要するに「既定は 100%」「サンプルの推奨は 5%」の両方を意識し、検証フェーズと本番フェーズで意図的に使い分けるのがポイントです。

### 経路C（カスタム Collector）の Application Signals は「そのままでは出ない」

ここが最大の発見でした。upstream の `otel/opentelemetry-collector-contrib` イメージには、**スパンから Application Signals 指標を生成する `awsapplicationsignals` プロセッサが含まれていません**（イメージの `components` サブコマンドで確認済み。同梱されるのは `awsemf` / `awsxray` / `awscloudwatchlogs` などのエクスポータのみ）。これは AWS マネージドの ADOT Collector 専用コンポーネントです。

加えて、ADOT Java エージェントは既定でメトリクスを OTLP 送信するため、カスタム Collector の設定に **metrics パイプラインが無いと `localhost:4318/v1/metrics` が HTTP 404 を返し続けます**（トレースとログは正常に流れます）。

したがって経路Cで Application Signals の APM（サービスマップ・SLO）まで見たいなら、次のいずれかが必要です。

- OpenTelemetry Collector Builder（`ocb`）で `awsapplicationsignals` を含む **独自ディストリビューションをビルド**する
- 素直に **AWS マネージドの ADOT Collector** を使う（ただし「カスタム Collector」の趣旨とは相反）
- APM は割り切り、トレース（Transaction Search）＋ログで運用し、`OTEL_METRICS_EXPORTER=none` で 404 を止める

一方で、**AWS インフラ属性でのエンリッチメントはカスタム Collector で問題なく効きました**。`attributes` プロセッサで全スパンに独自属性（例：`demo.version` / `demo.pattern`）を確実に付与できることを確認しています。比較表で経路Cが「エンリッチメント ○」なのは実機でもその通りでした。

CloudWatch のトレース詳細で `demo.version` / `demo.pattern` がスパン属性として表示されていれば、経路Cの `attributes` プロセッサを通過したデータが届いています。

> まとめると、経路Cは「トレース＋ログ＋属性エンリッチメント」までは標準イメージで完結しますが、**Application Signals の APM だけは追加のビルド作業（または ADOT Collector 併用）が要る**、というのが実機で得た結論です。比較表の経路C・Application Signals を「○」ではなく「△」に直したのはこのためです。

## 9. どの構成を選ぶか

| 軸 | 経路A（直接） | 経路B（Collector 経由） | 経路C（カスタム Collector） |
| --- | --- | --- | --- |
| 導入の速さ | ◎ 最速 | ○ | △ |
| 既存アプリへの初期導入コスト | ○ エージェント追加と送信設定 | △ 左記に加えてCollectorの配置・接続設定 | × 左記に加えてビルド・配布・更新手順の整備 |
| アプリごとの変更 | △ SigV4・送信先・サンプリングを各アプリに設定 | ○ 送信先をCollectorにそろえやすい | ○ 経路Bと同様（Collector側の検証は増える） |
| 運用負荷 | ◎ 低い（Collector なし） | △ Collector 運用が要る | △ 自前ビルド＋運用 |
| インフラ属性エンリッチメント | × | ○ | ○ |
| サンプリング／フィルタ制御 | △ アプリ側のみ | ◎ Collector 側で柔軟 | ◎ |
| 認証の柔軟性 | SigV4 | SigV4 | SigV4 ＋ bearer token（非AWS可） |
| 移植性／マルチクラウド | △ AWS 寄り | ○ | ◎ |
| 想定環境 | ECS / EC2 の小規模 | EKS / 複数サービス | オンプレ / 他クラウド / CI |

指針はシンプルです。

- **とにかく速く試したい / AWS に閉じてよい** → 経路A。
- **複数サービスを集約したい / 本番でコスト・ノイズを制御したい** → 経路B。
- **非 AWS 環境からも送る / 将来 AWS 外のバックエンドへ逃がしたい / 標準に無い部品が要る** → 経路C。

### 既存アプリに入れるときのコストも考える

1サービスだけに試すなら、経路AはCollectorを用意しないぶん早く始められます。ただし、既存アプリごとにADOTエージェントやSDKを追加し、IAM、OTLPエンドポイント、SigV4、サンプリングを設定します。サービス数が増えるほど設定の展開と変更管理が積み上がる点は見落としやすいところでした。

経路Bは、Collectorのデプロイ、可用性、リソース見積もり、アプリからCollectorへの通信経路を最初に用意する必要があります。その代わり、すでにOTLPで計装されているアプリなら、基本的には送信先をCollectorにそろえ、認証や加工をCollector側へ集約できます。既存のCloudWatch AgentやADOT Collectorを運用している環境では、この初期コストを下げられる場合もあります。

経路Cは経路Bの作業に加え、必要なコンポーネントを選び、Collectorをビルド、脆弱性対応、配布、更新する仕組みまで必要です。既存アプリ側の変更量が経路Bより大きいとは限りませんが、プラットフォーム側の導入コストは最も高くなります。

そのため、小さく試すなら経路Aは有力ですが、対象サービスが多い、ログ収集、tail sampling、複数送信先、Application Signalsが最初から要件にある、といった場合は経路Bから始める方が全体の移行コストを抑えられることがあります。経路Cは「非AWS環境だから」ではなく、標準ディストリビューションにないコンポーネントが本当に必要かを確認してから選ぶのがよいと思います。

## 10. 追記：サブスクリプションフィルターから OTLP エンドポイントへ送る

ここまでは CloudWatch へ「入れる」経路の話でした。2026年12月16日のアップデートで、逆向きの経路も OTLP でそろいました。CloudWatch Logs の **サブスクリプションフィルターが、ログとスパンを OTLP/HTTP のエンドポイントへ直接配信できるようになった**のです（[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-logs-otlp-delivery/)）。

第6章では「将来 AWS 外のバックエンドにも分岐させたいなら経路C」と書きました。ログとトレースについては、CloudWatch に一度取り込んだデータを CloudWatch 側から外へ出す方法も選べるようになります。この章では、アップデートの内容を公式ドキュメントで確認し、読者が手元で同じことを確かめられる検証手順をまとめます。

:::note
この章の仕様は 2026年12月19日時点の公式ドキュメントで確認した内容です。検証は 2026年12月22日に `ap-northeast-1` で行いました。
:::

### アップデートの内容

公式ドキュメント（[Concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/subscription-concepts.html)、[PutSubscriptionFilter](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutSubscriptionFilter.html)、[OpenTelemetry attributes added to exported logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Subscriptions-otlp-attributes.html)）で確認できたことは次のとおりです。

**送信先と送り方**

- サブスクリプションフィルターの送信先として、これまでの `destinationArn`（Kinesis Data Streams、Firehose、Lambda）の代わりに `otlpDestination` を指定できます。指定できるのはどちらか一方です。
- `endpoint` にベース URL を指定すると、ログは `/v1/logs`、スパンは `/v1/traces` を付けた URL に送られます。`logsEndpoint`、`tracesEndpoint` を指定すると、その URL がそのまま使われます。
- 振り分けの基準は `@data_format` です。値が `AWS-OTEL-TRACE-V1`（OpenTelemetry のスパン）のイベントは traces 側、それ以外はすべて logs 側に送られます。
- ペイロードは gzip 圧縮した OTLP の protobuf です。1リクエストの非圧縮サイズは既定で 1MiB、`maxPayloadSizeInBytes` で 64KiB〜4MiB に変更できます。
- 対応リージョンは、中東（バーレーン）と中東（UAE）を除くすべての商用リージョンです。

**認証**

- 送信先への認証情報は Secrets Manager のシークレットに保存し、フィルターにはシークレットの ARN だけを持たせます。方式は API キー（任意のヘッダ名）、Bearer トークン、Basic 認証の3つから選びます。
- シークレットは **カスタマーマネージドキー（CMK）で暗号化** する必要があります。AWS マネージドキー `aws/secretsmanager` はキーポリシーで CloudWatch Logs に権限を渡せないため使えません。
- 既存の宛先で使う `roleArn`（IAM ロール）は使いません。CloudWatch Logs はシークレットのリソースポリシーと KMS のキーポリシーで許可された範囲で読み取ります。
- フィルターを作る IAM プリンシパル自身にも、シークレットの `secretsmanager:GetSecretValue` と キーの `kms:Decrypt` が必要です。読めないシークレットを外部へ送らせないための確認です。

**作成時の検証と制約**

- フィルターの作成時と更新時に、シークレットを読めるかと、各 URL へのテスト送信（2xx の応答）を確認します。どれかが失敗すると作成できません。テストのレコードは送信先に残ることがあります。
- 送信先は HTTPS（TLS 1.2 以上）、ポートは 443 か 4318 だけです。IP アドレスの直接指定、プライベートアドレスに解決されるホスト、CloudWatch Logs や X-Ray のエンドポイントは指定できず、リダイレクトにも従いません。
- 対象は Standard ログクラスのロググループだけです。`emitSystemFields` は OTLP の送信先では使えません。
- 作成方法はコンソール、AWS CLI、SDK です。執筆時点の CloudFormation の [`AWS::Logs::SubscriptionFilter`](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-logs-subscriptionfilter.html) には OTLP の送信先を指定するプロパティがまだないため、この章では CLI で作ります。

**送られるデータの形**

- OTLP エンドポイント経由で取り込んだログ（`AWS-OTEL-LOG-V1`）は、元の resource、scope、attributes を保ったまま送られます。
- それ以外のログ（`PutLogEvents`、ECS の awslogs ドライバ、AWS サービスのログなど）は OTLP のログレコードに変換されます。元のメッセージは文字列のまま `body` に入り、JSON でもパースされません。severity、trace ID、span ID は設定されません。
- どちらの場合も、`aws.log.group.names` や `aws.log.stream.names` などの属性がリソースに追加されます。Lambda、EC2、ECS、EKS 由来のログには `cloud.*` も追加されます。すでに同じ接頭辞の属性を持っている場合は上書きしません。

### どんなときに使うか

ログとスパンを AWS 外のバックエンドへ送る方法は、これで2つになりました。

| 観点 | Collector で分岐（経路B/C） | CloudWatch からサブスクリプションフィルターで送る |
| --- | --- | --- |
| 追加で運用するもの | Collector と、その exporter 設定 | なし（CloudWatch 側の設定と Secrets Manager、KMS） |
| 対象シグナル | logs、traces、metrics | logs、traces（metrics は対象外） |
| CloudWatch への取り込み | 送り先ごとに選べる | 一度 CloudWatch に取り込んでから送る |
| awslogs などで入れたログ | Collector 側で加工できる | `body` に文字列のまま入る。trace ID は付かない |

上の表の最後の行は、外部のバックエンドでトレースとログを関連付けたい場合に関係します。ドキュメントのとおりなら、awslogs ドライバで取り込んだログは、本文に `trace_id=...` を書いていても OTLP の `traceId` フィールドは空のまま送られます。経路A/B のようにログも OTLP で CloudWatch に入れておけば、トレースコンテキストを保ったまま外へ出せます。次の検証では、実際にこの違いが出ることを確かめました（「確認すること」の表を参照）。

### 検証の構成

第8章の検証環境（`ap-northeast-1` の ECS Fargate、ADOT Java エージェント 2.11.2-aws、経路A）に、受信側を足して確かめます。アプリには VPC 内の別タスクから5秒ごとに `GET /work` を送り、1リクエストで DynamoDB の PutItem と GetItem を呼ぶスパンが出るようにしています。

外部の SaaS のアカウントがなくても試せるよう、受信側は **Lambda 関数 URL で作った OTLP の受け口** にしました。届いたリクエストを gzip 展開して S3 に保存するだけの関数です。保存した protobuf を手元でデコードすれば、何が届いたかをそのまま見られます。

この環境では、ADOT Java エージェントが OTLP で送るログ（ログストリーム `otel-ecs`）と、awslogs ドライバが送る標準出力のログ（ログストリーム `app/app/<タスク ID>`）が、同じロググループ `/otel-demo/app` に入ります。サブスクリプションフィルターはロググループ単位で付けるので、このロググループに1つ付ければ両方のログが送られます。

```mermaid
flowchart LR
    APP["ECS Fargate<br/>Java + ADOT Java エージェント"]

    APP -->|"OTLP（経路A）<br/>ストリーム otel-ecs"| LG
    APP -->|"awslogs ドライバ<br/>ストリーム app/app/..."| LG
    APP -->|"OTLP（経路A）"| SP["aws/spans"]

    subgraph CW["Amazon CloudWatch Logs"]
        LG["ロググループ<br/>/otel-demo/app"]
        SP
    end

    LG -->|"サブスクリプションフィルター<br/>/v1/logs"| URL
    SP -->|"サブスクリプションフィルター<br/>/v1/traces"| URL

    URL["Lambda 関数 URL<br/>（API キーを確認）"] --> S3["S3<br/>protobuf を保存"]
```

確かめることは次の3つです。

- OTLP で取り込んだログと、awslogs ドライバで取り込んだログが、それぞれどんな OTLP ログレコードになって届くか
- `aws/spans` のスパンが traces 側の URL に届くか
- 作成時のテスト送信と認証が、ドキュメントのとおりに動くか

:::note alert
受信用 Lambda 関数のロググループ（`/aws/lambda/...`）にはサブスクリプションフィルターを付けないでください。関数のログがまた関数に送られ、ループします。
:::

### 手順0：変数の準備

以降のコマンドで使う変数です。`APP_LOG_GROUP` には、経路Aで `x-aws-log-group` に指定したロググループを入れます。検証した環境では、awslogs ドライバの出力先も同じ `/otel-demo/app` です。

```bash
export AWS_REGION=ap-northeast-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export PREFIX=otlp-subfilter-verify
export APP_LOG_GROUP=/otel-demo/app

# --otlp-destination が出てこなければ、AWS CLI を更新する
aws logs put-subscription-filter help | grep -- --otlp-destination
```

`--otlp-destination` は AWS CLI v2 の 2.44.2 で追加されました（[CHANGELOG](https://github.com/aws/aws-cli/blob/v2/CHANGELOG.rst)）。2026年12月22日時点で Homebrew の `awscli` はまだ 2.44.0 で、このオプションがありませんでした。AWS CLI v1 の最新版（1.46.3）にもまだこのオプションがなく、`--destination-arn` を求めるエラーになりました。CLI を更新できない場合は、SDK の `put_subscription_filter` に同じ値を `otlpDestination` として渡せば作れます。この章の検証では、boto3 1.45.6 で作成しました。

### 手順1：KMS キーとシークレットを作る

まず CMK を作り、キーポリシーに CloudWatch Logs からの `kms:Decrypt` を足します。`put-key-policy` はポリシー全体を置き換えるので、アカウントのルートに権限を渡す既定の文も一緒に書きます。

```bash
KEY_ID=$(aws kms create-key --description "$PREFIX" \
  --query KeyMetadata.KeyId --output text)
KEY_ARN=arn:aws:kms:${AWS_REGION}:${ACCOUNT_ID}:key/${KEY_ID}
aws kms create-alias --alias-name alias/$PREFIX --target-key-id $KEY_ID

cat > key-policy.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableRootPermissions",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowCloudWatchLogsToDecryptOtlpSecret",
      "Effect": "Allow",
      "Principal": { "Service": "logs.amazonaws.com" },
      "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "secretsmanager.${AWS_REGION}.amazonaws.com",
          "aws:SourceAccount": "${ACCOUNT_ID}"
        }
      }
    }
  ]
}
JSON
aws kms put-key-policy --key-id $KEY_ID --policy-name default \
  --policy file://key-policy.json
```

次に、受信側と共有する API キーをシークレットとして作ります。値は画面にもファイルにも出さず、ランダムな文字列を直接保存します。受信用の Lambda 関数も同じシークレットを読みます。

```bash
SECRET_ARN=$(aws secretsmanager create-secret \
  --name $PREFIX-api-key \
  --kms-key-id $KEY_ID \
  --secret-string "$(openssl rand -hex 32)" \
  --query ARN --output text)

cat > secret-policy.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "logs.amazonaws.com" },
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "*",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "${ACCOUNT_ID}" },
        "ArnLike": { "aws:SourceArn": "arn:aws:logs:${AWS_REGION}:${ACCOUNT_ID}:log-group:*" }
      }
    }
  ]
}
JSON
aws secretsmanager put-resource-policy \
  --secret-id $SECRET_ARN \
  --resource-policy file://secret-policy.json
```

`aws:SourceAccount` と `aws:SourceArn` の条件は、ドキュメントの例と同じく混乱した代理問題（confused deputy）を防ぐためのものです。

### 手順2：受信用の Lambda 関数と関数 URL を作る

受信側の関数は Python の標準ライブラリと boto3 だけで書きます。`x-api-key` ヘッダがシークレットの値と一致したときだけ、本文を gzip 展開して S3 に保存し、200 を返します。

```python:receiver.py
import base64
import gzip
import json
import os
import time
import uuid

import boto3

s3 = boto3.client("s3")
BUCKET = os.environ["BUCKET"]
API_KEY = boto3.client("secretsmanager").get_secret_value(
    SecretId=os.environ["SECRET_ID"]
)["SecretString"]


def handler(event, context):
    headers = {k.lower(): v for k, v in (event.get("headers") or {}).items()}
    path = event.get("rawPath", "")
    if headers.get("x-api-key") != API_KEY:
        print(json.dumps({"path": path, "result": "unauthorized"}))
        return {"statusCode": 401}

    body = event.get("body") or ""
    raw = base64.b64decode(body) if event.get("isBase64Encoded") else body.encode()
    if headers.get("content-encoding") == "gzip":
        raw = gzip.decompress(raw)

    signal = "traces" if path.endswith("/v1/traces") else "logs"
    key = f"{signal}/{time.strftime('%Y%m%dT%H%M%S')}-{uuid.uuid4().hex[:8]}.pb"
    s3.put_object(Bucket=BUCKET, Key=key, Body=raw)

    # API キーの値は出力しない
    print(json.dumps({
        "path": path,
        "content_type": headers.get("content-type"),
        "content_encoding": headers.get("content-encoding"),
        "bytes": len(raw),
        "s3_key": key,
    }))
    # 空の Export*ServiceResponse は 0 バイトの protobuf になる
    return {"statusCode": 200, "headers": {"Content-Type": "application/x-protobuf"}, "body": ""}
```

S3 バケット、実行ロール、関数、関数 URL を作ります。関数 URL は CloudWatch Logs から SigV4 なしで呼ばれるため、認証タイプは `NONE` にして、関数側で API キーを確認します。2025年10月以降に作る関数 URL には、`lambda:InvokeFunctionUrl` と `lambda:InvokeFunction` の両方の許可が必要です（[Control access to Lambda function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html)）。そのため `add-permission` を2回実行します。

```bash
BUCKET=$PREFIX-$ACCOUNT_ID
aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

cat > trust.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
JSON
ROLE_ARN=$(aws iam create-role --role-name $PREFIX-receiver \
  --assume-role-policy-document file://trust.json \
  --query Role.Arn --output text)
aws iam attach-role-policy --role-name $PREFIX-receiver \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

cat > receiver-policy.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:PutObject", "Resource": "arn:aws:s3:::${BUCKET}/*" },
    { "Effect": "Allow", "Action": "secretsmanager:GetSecretValue", "Resource": "${SECRET_ARN}" },
    { "Effect": "Allow", "Action": "kms:Decrypt", "Resource": "${KEY_ARN}" }
  ]
}
JSON
aws iam put-role-policy --role-name $PREFIX-receiver \
  --policy-name receiver --policy-document file://receiver-policy.json

sleep 10  # ロールが使えるようになるまで少し待つ

zip receiver.zip receiver.py
aws lambda create-function --function-name $PREFIX-receiver \
  --runtime python3.13 --handler receiver.handler \
  --role $ROLE_ARN --zip-file fileb://receiver.zip --timeout 10 \
  --environment "Variables={BUCKET=$BUCKET,SECRET_ID=$SECRET_ARN}"

FUNCTION_URL=$(aws lambda create-function-url-config \
  --function-name $PREFIX-receiver --auth-type NONE \
  --query FunctionUrl --output text)
aws lambda add-permission --function-name $PREFIX-receiver \
  --statement-id FunctionURLAllowPublicAccess \
  --action lambda:InvokeFunctionUrl --principal '*' \
  --function-url-auth-type NONE
aws lambda add-permission --function-name $PREFIX-receiver \
  --statement-id FunctionURLInvokeAllowPublicAccess \
  --action lambda:InvokeFunction --principal '*' \
  --invoked-via-function-url

# 末尾の / を外す（CloudWatch Logs が /v1/logs などを付ける）
OTLP_BASE=${FUNCTION_URL%/}

# API キーなしで呼ぶと 401 が返ることを確認
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$OTLP_BASE/v1/logs"
```

### 手順3：サブスクリプションフィルターを作る

送信先の設定は2つのフィルターで共通です。`endpoint` にベース URL を渡すので、ログは `$OTLP_BASE/v1/logs`、スパンは `$OTLP_BASE/v1/traces` に届きます。

```bash
OTLP_DEST=$(cat <<JSON
{
  "endpoint": "${OTLP_BASE}",
  "authentication": {
    "apiKey": { "headerName": "x-api-key", "secretArn": "${SECRET_ARN}" }
  }
}
JSON
)

# アプリのログ（OTLP で取り込んだログと awslogs ドライバのログ）
aws logs put-subscription-filter \
  --log-group-name "$APP_LOG_GROUP" \
  --filter-name $PREFIX-app-logs \
  --filter-pattern "" \
  --otlp-destination "$OTLP_DEST"

# Transaction Search のスパン（スパンだけを送る）
aws logs put-subscription-filter \
  --log-group-name "aws/spans" \
  --filter-name $PREFIX-spans \
  --filter-pattern "" \
  --field-selection-criteria '@data_format = "AWS-OTEL-TRACE-V1"' \
  --otlp-destination "$OTLP_DEST"

aws logs describe-subscription-filters --log-group-name "$APP_LOG_GROUP"
```

OTLP で取り込んだログと awslogs ドライバのログを別のロググループに入れている場合は、それぞれのロググループにフィルターを付けます。

`describe-subscription-filters` の結果に `otlpDestination` があり、`destinationArn` がなければ設定は入っています。シークレットの値は返らず、ARN だけが表示されます。検証では、指定しなかった `maxPayloadSizeInBytes` に既定値の `1048576`（1MiB）が入っていました。

コンソールでも、ロググループの「サブスクリプションフィルター」タブで確認できます。送信先の列には関数 URL が表示されます。`aws/spans` のフィルターには、フィールド選択基準の列に `@data_format = "AWS-OTEL-TRACE-V1"` が入っています。

![/otel-demo/app のサブスクリプションフィルター](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-otel-2026/14_console_filter_app.png)

![aws/spans のサブスクリプションフィルター](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-otel-2026/15_console_filter_spans.png)

`aws/spans` のロググループの詳細では、「サブスクリプションフィルター」の欄が「サポートされていません」と表示されていました。それでも、タブの一覧にはフィルターが表示され、スパンも配信されています。2026年12月22日時点のコンソールの表示で、配信には影響しませんでした。

コンソールの「作成」メニューには、OTLP 用の「Create OTLP endpoint destination subscription filter」が追加されていました（2026年12月22日時点では英語の表示です）。この章では CLI と SDK で作ったため、コンソールからの作成は試していません。

![サブスクリプションフィルターの作成メニュー](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-otel-2026/16_console_create_menu.png)

作成は1秒前後で終わり、その間に受け口へテスト送信が届きました。届いたのは本文（スパンの場合はスパン名）が `CWL CONTROL MESSAGE: Checking health of destination OTLP endpoint.` のログレコードかスパンで、受け口が 2xx を返すとそのまま S3 に保存されます。外部のバックエンドに送る場合も、このテストのレコードが残ります。

作成が `Could not deliver test message to HTTP endpoint` で失敗したときは、テスト送信が届かなかったか、2xx 以外が返っています。Lambda 関数のログで `unauthorized` が出ていないか、シークレットのリソースポリシーに `logs.amazonaws.com` が入っているかを確認します。

第8章と同じく、確認の間だけアプリのサンプリングを 100% にしておくと、スパンが少なくて判断に迷うことを避けられます。

### 手順4：届いたデータを確認する

アプリにリクエストを送ってから、受信側のログと S3 を確認します。

```bash
aws logs tail /aws/lambda/$PREFIX-receiver --since 10m
aws s3 sync s3://$BUCKET ./otlp-dump
```

コンソールで見る場合は、受信用 Lambda 関数のロググループ `/aws/lambda/$PREFIX-receiver` で `"path"` を検索します。下の画像では、`/v1/traces` への配信を1件展開しています。

![受信用 Lambda 関数のログ（コンソール）](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-otel-2026/17_console_receiver_log.png)

保存したファイルは OTLP の protobuf そのままなので、`opentelemetry-proto` でデコードして JSON にします。`traceId` と `spanId` は protobuf では bytes 型で、`MessageToDict` のままだと base64 の文字列になります。CloudWatch のコンソールや X-Ray と見比べやすいように、16進数に直して出力します。

```python:decode_otlp.py
import json
import sys

from google.protobuf.json_format import MessageToDict
from opentelemetry.proto.collector.logs.v1.logs_service_pb2 import ExportLogsServiceRequest
from opentelemetry.proto.collector.trace.v1.trace_service_pb2 import ExportTraceServiceRequest

path = sys.argv[1]
is_traces = "/traces/" in path
msg = ExportTraceServiceRequest() if is_traces else ExportLogsServiceRequest()
with open(path, "rb") as f:
    msg.ParseFromString(f.read())
out = MessageToDict(msg)

# traceId、spanId、parentSpanId を base64 から16進数に直す
ids = {"trace_id": "traceId", "span_id": "spanId", "parent_span_id": "parentSpanId"}
if is_traces:
    groups = zip(msg.resource_spans, out.get("resourceSpans", []))
    pairs = [(r, d) for rs, drs in groups
             for ss, dss in zip(rs.scope_spans, drs.get("scopeSpans", []))
             for r, d in zip(ss.spans, dss.get("spans", []))]
else:
    groups = zip(msg.resource_logs, out.get("resourceLogs", []))
    pairs = [(r, d) for rl, drl in groups
             for sl, dsl in zip(rl.scope_logs, drl.get("scopeLogs", []))
             for r, d in zip(sl.log_records, dsl.get("logRecords", []))]
for record, d in pairs:
    for field, key in ids.items():
        if getattr(record, field, b""):
            d[key] = getattr(record, field).hex()

print(json.dumps(out, ensure_ascii=False, indent=2))
```

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install opentelemetry-proto

# リソース属性（どのロググループ、ストリームから来たか）
python decode_otlp.py ./otlp-dump/logs/<ファイル名>.pb \
  | jq -c '.resourceLogs[].resource.attributes[] | {(.key): (.value.stringValue // [.value.arrayValue.values[].stringValue])}'

# 1件目のログレコードの body、severity、trace ID
python decode_otlp.py ./otlp-dump/logs/<ファイル名>.pb \
  | jq '.resourceLogs[].scopeLogs[0].logRecords[0] | {body, severityText, traceId, spanId}'

# スパン
python decode_otlp.py ./otlp-dump/traces/<ファイル名>.pb \
  | jq -c '.resourceSpans[].scopeSpans[].spans[] | {name, traceId, spanId}'
```

### 確認すること

ドキュメントから読み取れる想定と、実機の結果を並べます。結果は 2026年12月22日に `ap-northeast-1` で、上の構成を約15分動かして確認したものです。

| 確認項目 | ドキュメントから読み取れる想定 | 結果 |
| --- | --- | --- |
| 作成時のテスト送信 | フィルターの作成時に `/v1/logs` と `/v1/traces` へテスト送信が届く | `/otel-demo/app` のフィルターでは両方に届いた。`@data_format` で絞り込んだ `aws/spans` のフィルターでは `/v1/traces` だけに届いた |
| リクエストの形 | gzip 圧縮した OTLP の protobuf。API キーは `x-api-key` ヘッダ | 想定どおり。`Content-Type: application/x-protobuf`、`Content-Encoding: gzip` で、`x-api-key` ヘッダの値はシークレットの値と一致した |
| 届くまでの時間 | 数秒以内（What's New の記載） | ログはタイムスタンプから 1.6〜2.6 秒、スパンは終了時刻から 4〜5 秒で受け口に届いた。スパンの時間には、アプリが CloudWatch へ送るまでのバッチの待ち時間も含まれる |
| awslogs ドライバのログ | `body` に元のメッセージの文字列。JSON はパースされず、severity、trace ID、span ID は空 | 想定どおり。Spring Boot のログ1行が、時刻やログレベルを含んだまま `body` の文字列に入った。`severityText`、`traceId`、`spanId` は空 |
| awslogs ドライバのログの属性 | `aws.log.group.names` などに加え、ECS 由来なので `cloud.platform=aws_ecs` などが付く | `aws.log.group.names`、`aws.log.stream.names` と各 ARN、`cloud.provider`、`cloud.platform=aws_ecs`、`cloud.account.id`、`cloud.region`、`aws.ecs.cluster.arn` の9つが付いた。scope とログレコードの attributes は空 |
| OTLP で取り込んだログ | 元の resource、attributes、trace ID、span ID を保ったまま `aws.log.*` が追加される | resource、scope、severity、trace ID、span ID は保たれた。resource の属性はアプリが送ったスパンと完全に同じで、CloudWatch が追加した属性はなかった（後述） |
| `aws/spans` のスパン | traces 側の URL に届き、`service.name` などのリソース属性が保たれる | 想定どおり。`GET /work`、`DynamoDb.PutItem`、`DynamoDb.GetItem` の3スパンが1リクエストで届き、`service.name=otel-demo-ecs` などのリソース属性も保たれた |
| `@data_format` での絞り込み | `aws/spans` のフィルターからは traces 側だけに届く | `/v1/logs` に `aws/spans` 由来のデータは届かなかった。ただし検証中の `aws/spans` にスパン以外のイベントがあったかは確認していない |

受信用 Lambda 関数のログです。23:02:45 の `unauthorized` は手順2の最後に curl で送ったもの、23:04:18 の `unauthorized` は後述のヘッダ名を間違えたテストです。

![受信用 Lambda 関数のログ](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-otel-2026/10_receiver_log.png)

awslogs ドライバのログ（1件目）、OTLP で取り込んだログ（2件目）、同じリクエストのスパンを並べました。OTLP で取り込んだログの `traceId` と `spanId` は、スパンの `GET /work` と一致しています。awslogs ドライバのログは同じ内容の出力でも `traceId` が空なので、外部のバックエンドではトレースと結び付きません。

![ログレコードとスパンの比較](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-otel-2026/11_log_records.png)

![awslogs ドライバのログのリソース属性](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-otel-2026/12_awslogs_resource.png)

### 検証して気づいたこと

**OTLP で取り込んだログの `aws.log.stream.names` は、実際のログストリームを指さない**

OTLP で取り込んだログは、CloudWatch Logs ではログストリーム `otel-ecs` に保存されています。ところが、届いたログの `aws.log.stream.names` は awslogs ドライバのストリーム `app/app/<タスク ID>` でした。ADOT Java エージェントの ECS 用のリソース検出が、タスクメタデータの awslogs の設定から `aws.log.*` と `cloud.*` を先に付けていて、CloudWatch Logs は同じ接頭辞の属性を上書きしないためです。この挙動はドキュメントの記載どおりですが、外部のバックエンドで「どのストリームのログか」を `aws.log.stream.names` で判断すると、取り違えることがあります。

**作成時の検証で弾かれる条件**

フィルターの作成時に、次の3つは作成に失敗しました。ヘッダ名の誤りは受け口が 401 を返したことで、テスト送信の失敗として扱われています。`http://` とポート 8443 は、テスト送信の前の入力チェックで弾かれました。

![作成時の検証で失敗した例](https://raw.githubusercontent.com/nnydtmg/zenn-articles/main/images/aws-otel-2026/13_create_errors.png)

**テストのレコードは送信先に残る**

フィルターを作成・更新するたびに、`CWL CONTROL MESSAGE: Checking health of destination OTLP endpoint.` のログレコードやスパンが送信先に届きます。リソース属性は空でした。外部のバックエンドでは、このメッセージを除外するフィルターを用意しておくとよさそうです。

### 後片付け

作ったものを逆順に消します。KMS キーはすぐには消せず、最短でも7日の削除待機期間を経てから削除されます。

```bash
aws logs delete-subscription-filter --log-group-name "$APP_LOG_GROUP" --filter-name $PREFIX-app-logs
aws logs delete-subscription-filter --log-group-name "aws/spans" --filter-name $PREFIX-spans

aws lambda delete-function --function-name $PREFIX-receiver
aws logs delete-log-group --log-group-name /aws/lambda/$PREFIX-receiver
aws iam delete-role-policy --role-name $PREFIX-receiver --policy-name receiver
aws iam detach-role-policy --role-name $PREFIX-receiver \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name $PREFIX-receiver

aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET

aws secretsmanager delete-secret --secret-id $SECRET_ARN --force-delete-without-recovery
aws kms delete-alias --alias-name alias/$PREFIX
aws kms schedule-key-deletion --key-id $KEY_ID --pending-window-in-days 7
```

費用の目安：この章で足したもののうち、月額で課金されるのは CMK（1キー月額1ドル）とシークレット（1件月額0.40ドル）で、どちらも使った時間で按分されます。Lambda と S3 は、検証程度の量ならわずかです。サブスクリプションフィルターの OTLP 配信そのものの料金は、2026年12月22日時点で [CloudWatch の料金ページ](https://aws.amazon.com/cloudwatch/pricing/)にも What's New にも記載がありませんでした。本番で使う前に、料金ページと請求で確認してください。

## 最後に

私自身、3経路を動かしたことで、Collector の有無よりも「どのシグナルを送り、CloudWatch で何を見たいか」を先に決める方が選びやすいと感じました。トレース検索だけなのか、Application Signals まで使うのか、ログ相関やサンプリングをどこで行うのかを書き出してから、上の早見表に当てはめるのがおすすめです。

AWS の OpenTelemetry 対応はまだ進化中なので、今後さらに選択肢が整理されていくんじゃないかなと思います。まずは一度試してみていただければ嬉しいです！

## 参照した公式ドキュメント

- [OTLP Endpoints](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPEndpoint.html)
- [Getting started（経路比較表）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPGettingStarted.html)
- [collector-less / ADOT SDK](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLP-UsingADOT.html)
- [OpenTelemetry Collector 設定例](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPSimplesetup.html)
- [OpenTelemetry Go zero-code instrumentation](https://opentelemetry.io/docs/zero-code/go/)
- [Fluent Bit CloudWatch output plugin](https://docs.fluentbit.io/manual/data-pipeline/outputs/cloudwatch)
- [Fluent Bit OpenTelemetry output plugin](https://docs.fluentbit.io/manual/data-pipeline/outputs/opentelemetry)
- [AWS for Fluent Bit](https://github.com/aws/aws-for-fluent-bit)
- [CloudWatch Logs subscription filters: Concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/subscription-concepts.html)
- [Log group-level subscription filters（Example 5: OTLP endpoint）](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html)
- [OpenTelemetry attributes added to exported logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Subscriptions-otlp-attributes.html)
- [PutSubscriptionFilter（API リファレンス）](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutSubscriptionFilter.html)
- [Control access to Lambda function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html)

### 関連アップデート記事

- [Amazon CloudWatch launches full visibility into application transactions（AWS What's New, 2024-11）](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-cloudwatch-visibility-application-transactions/)
- [Amazon CloudWatch now supports OpenTelemetry metrics in public preview（AWS What's New, 2026-04）](https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-cloudwatch-opentelemetry-metrics/)
- [Introducing OpenTelemetry and PromQL support in Amazon CloudWatch（AWS Cloud Operations Blog）](https://aws.amazon.com/blogs/mt/introducing-opentelemetry-promql-support-in-amazon-cloudwatch/)
- [AWS Observability ICYMI: Jan-May 2026（AWS Cloud Operations Blog）](https://aws.amazon.com/blogs/mt/aws-observability-icymi-jan-may-2026/)
- [Amazon CloudWatch Logs subscription filters now support OpenTelemetry Protocol delivery（AWS What's New, 2026-12）](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-logs-otlp-delivery/)

---

*本記事の技術的記述は、CloudWatch OTLP エンドポイント仕様、collector-less / ADOT SDK 手順、OpenTelemetry Collector 設定例、Application Signals のトレース↔ログ相関・サンプリング、OpenTelemetry Go 計装の各公式ドキュメント（2026年6月時点）を参照して裏取りしています。加えて第8章の内容は、3経路を ECS Fargate 上で `ap-northeast-1` に実際にデプロイして確認した実機検証に基づきます（ADOT Java エージェント 2.11.2-aws、`otel/opentelemetry-collector-contrib:0.119.0` で検証）。メトリクスの OTLP 直接取り込みおよび Go の zero-code 計装はいずれも進行中／プレビューのため、本番採用前に最新の提供状況を確認してください。第10章（2026年12月追記）の仕様は、2026年12月19日時点のサブスクリプションフィルター関連の公式ドキュメントで確認し、2026年12月22日に第8章と同じ ECS Fargate の環境（経路A）で実機検証しています。*
