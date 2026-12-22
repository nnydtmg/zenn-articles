---
title: "みのるん式と AWS Quick の基礎"
---
:::message
対応する本編: 第1章、第2章
:::

## 3つの仕事術
みのるん式の柱は、次の3つです。

1. 何でもAIに相談する癖をつける
2. 「人間→AI→人間」の流れで半自動化し、うまくいった手順を残す
3. 仕事を1つの作業フォルダー（モノレポ）にまとめ、文脈を貯めていく

著者の LT では、この3つに必要なエージェントの機能として、GUI アプリ、自動承認モード、Markdown に学びを追記できることが挙げられています。この本でも、この3つを確認の軸にします。

## AWS Quick とは
[AWS Quick](https://aws.amazon.com/quick/) は、チャットで仕事を頼める AWS の AI アシスタントです。Web、デスクトップアプリ、モバイルアプリから使えます。

Claude Code との大きな違いは、文脈の置き場所です。Claude Code は、作業フォルダーの CLAUDE.md などのファイルを読んで動きます。AWS Quick は、記憶やナレッジグラフ、指示をクラウド側に持ちます。デスクトップアプリは、そこにローカルフォルダー、ブラウザー操作、ローカル MCP を足します（[What is AWS Quick on desktop?](https://docs.aws.amazon.com/quick/latest/userguide/what-is-desktop.html)）。

本編に出てくる仕組みと、AWS Quick の機能の対応は次のとおりです。

| みのるん式（Claude Code） | AWS Quick | この本の章 |
|---|---|---|
| CLAUDE.md、ルール | [Instructions](https://docs.aws.amazon.com/quick/latest/userguide/settings.html)、[メモリー](https://docs.aws.amazon.com/quick/latest/userguide/knowledge-graph.html) | 相談する癖、コンテキストの複利 |
| スキル | [Skills](https://docs.aws.amazon.com/quick/latest/userguide/working-with-skills.html) | 半自動化のサイクル |
| コネクタ | [Connectors](https://docs.aws.amazon.com/quick/latest/userguide/integrations-connectors.html)、[ローカル MCP](https://docs.aws.amazon.com/quick/latest/userguide/local-connectors.html) | セットアップ |
| パーミッション | [操作ごとの許可設定](https://docs.aws.amazon.com/quick/latest/userguide/system-tools.html)、[Smart Approvals](https://docs.aws.amazon.com/quick/latest/userguide/managing-smart-approvals.html) | 半自動化のサイクル |
| 定期実行 | [Routines](https://docs.aws.amazon.com/quick/latest/userguide/working-with-routines.html) | コンテキストの複利 |

## 料金プラン
個人向けは、[aws.com/quick](https://aws.amazon.com/quick/) から新規登録すると、**30日間 Plus プランを無料**で使えます。AWS アカウントもクレジットカードも不要です（[FAQ](https://aws.amazon.com/quick/faqs/)）。

通常の料金は次のとおりです（[料金ページ](https://aws.amazon.com/quick/pricing/)）。

| 対象 | プラン | 料金（1人あたり月額） | インフラ料金 |
|---|---|---|---|
| 個人 | Free | $0 | なし |
| 個人 | Plus | $20（年払い）、$25（月払い） | なし |
| 個人 | Max | $100（年払い）、$125（月払い） | なし |
| 組織 | Essentials | $3 | アカウントごとに月$250 |
| 組織 | Professional | $20 | アカウントごとに月$250 |
| 組織 | Enterprise | $40 | アカウントごとに月$250 |

個人でみのるん式を続けるなら、ブラウザー拡張も使える Plus が目安になると思います。

使用量には上限がありますが、具体的な数値は公開されていません（[使用量](https://docs.aws.amazon.com/quick/latest/userguide/standalone-usage.html)）。アプリでは、設定のプロフィール画面に月間使用量が割合で表示されます。

本編では、トークンの消費を意識して使い方を決めます。AWS Quick でも、何に使用量がかかるかは気にしておきたいところです。検証の途中でアプリを更新したあとは、左下のプロフィールのメニューに「1時間20分 used」のように、時間で表示されるようになりました。

![プロフィールのメニュー。月間使用量が時間で表示されている](/images/aws-quick-minorun-style/usage-menu.png)

ナレッジグラフの設定には、月間の利用枠に対する割合も出ていました。この時点で13%を使っていて、25%に達するとナレッジグラフへの取り込みを一時停止する設定になっています。調べものやスライド作成、コーディングエージェントへの依頼を一晩でまとめて試した後の数字です。どの作業でどれだけ増えたかまでは分かりませんでした。
