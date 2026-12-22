---
title: "コーディングエージェントにつなぐ"
---
:::message
本編には対応する章がありません。AWS Quick ならではの機能を試した章です。
:::

みのるん式は、Claude Code を秘書にする仕事術です。AWS Quick のデスクトップアプリからは、その Claude Code や Kiro などのコーディングエージェントに作業を渡せます（[Coding agents](https://docs.aws.amazon.com/quick/latest/userguide/coding-agents.html)）。調べものや計画は AWS Quick、ファイルを書き換える作業は手元のエージェント、という分担ができるかを試しました。

## 仕組み
AWS Quick は、Agent Client Protocol（ACP）という共通の手順で、Mac に入っているコーディングエージェントとやり取りします。エージェントは自分の Mac の上で動くので、使えるのはデスクトップアプリだけで、Mac の電源が入っているときに限られます。モバイルアプリからは使えません。

ドキュメントによると、エージェントに渡るのは、AWS Quick がまとめた依頼内容と、自分が足した指示だけです。AWS Quick の記憶やつないだサービスのデータは渡りません。エージェントの側は、自分の設定ファイルや MCP の設定をそのまま使います。

## Claude Code をつなぐ
「カスタマイズ」→「コネクタ」→「作成」→「コーディングエージェント」を選ぶと、組み込みのエージェントが並びます。Mac に入っているものには「検出済み」と表示されます。今回の Mac では、Kiro は接続済み、Claude Code と Codex は検出済み、Copilot は未インストールでした。

![コーディングエージェントの追加画面。Kiro、Claude Code、Codex、Copilot が並んでいる](/images/aws-quick-minorun-style/coding-agent-add.png)

Claude Code のカードには、`npx @agentclientprotocol/claude-agent-acp@0.107.0` で起動すると書かれています。Claude Code と AWS Quick をつなぐ中継のプログラムを npm から取ってきて動かす、という意味です。モデルや設定は、手元の Claude Code のものが使われます。

「Claude Code に接続」を押すと、コネクタの一覧に追加されます。一覧の行を開くと、次の設定があります。

![ClaudeCode の編集画面。Claude Code は ACP の権限の強制に対応しておらず、フルアクセスで動くと表示されている](/images/aws-quick-minorun-style/coding-agent-settings.png)

| 設定 | 内容 |
|---|---|
| コマンド、引数 | 起動するコマンド |
| 環境変数 | 起動時に渡す値 |
| 作業ディレクトリ（オーバーライドパス） | 空のときは、チャットのワークスペースで動く |
| MCP サーバー転送 | AWS Quick の MCP サーバーをエージェントにも渡すか。初期値は渡さない |

「テスト接続」を初めて押したときに、macOS の確認が出ました。ACP のエージェントは、ファイルとネットワークにフルアクセスで動く、という警告です。

![ACP エージェント ClaudeCode を許可するかの確認。ファイルとネットワークへのフルアクセスで動くと書かれている](/images/aws-quick-minorun-style/coding-agent-allow.png)

許可すると、テスト接続は成功しました。

## 作業するフォルダーを決める
編集画面には「Claude Code は ACP 権限の強制をサポートしていません。フルアクセスで実行されます」と書かれています。AWS Quick の側から、Claude Code の操作を「読み取りだけ」のように絞ることはできません。

そこで、オーバーライドパスに作業用のフォルダーを指定しました。今回は `quick-work` の中に、架空の経費集計のコードだけを置いた `coding-demo` フォルダーを作り、そこを指定しています。操作の種類は絞れませんが、どこで動くかは決められます。

## 作業を渡す
`expense.py` にテストを足す作業を頼みました。

> coding-demo にある expense.py にテストを追加したいです。まずファイルを読んで、必要なテストケースの計画を立ててください。計画ができたら、Claude Code に作業を渡してください。条件: 作業は coding-demo フォルダーの中だけで行う。標準ライブラリの unittest を使い、test_expense.py を新しく作る。expense.py とほかのファイルは変更しない。最後に python3 -m unittest を実行して、結果を報告する。

AWS Quick はファイルを読み、境界値や空のリストを含むテストの計画を立てました。画面の右に「コーディングエージェント」の欄が開き、計画が Claude Code に送られます。ところが、Claude Code は「エラーが発生したため停止しました」で止まりました。

![コーディングエージェントの欄。計画は送られているが、Claude Code はエラーで停止している](/images/aws-quick-minorun-style/coding-agent-error.png)

送り直しても、オーバーライドパスを設定しても、チャットから頼んだときは同じエラーでした。Kiro に送っても同じです。アプリのログを見ても、原因は分かりませんでした。

このときに動いたのは、先にセッションを始めておく方法です。

1. 「コーディングエージェント」の欄の「＋」から「Claude Code との新しいセッション」を選ぶ
2. 入力欄に `@ClaudeCode` が入るので、そのまま話しかける

試しに、作業フォルダーとファイル名を聞くだけの依頼を送ると、セッションが始まりました。欄の上に「この Mac・~/Desktop/quick-work/coding-demo」と表示され、指定したフォルダーで動いていることも分かります。

続けて AWS Quick が「テスト追加の依頼を、このセッションに送りますか？」と聞いてきたので、送りました。Claude Code は `test_expense.py` を作り、16件のテストがすべて通ったと報告しました。

![Claude Code の報告。16件のテストを実行し、すべて成功している](/images/aws-quick-minorun-style/coding-agent-done.png)

手元でも `python3 -m unittest` を実行し、16件が通ることを確かめました。`expense.py` は変更されていません。`__pycache__` フォルダーはできていました。

### アプリを更新したら、チャットからも動いた
後日、アプリを v1.2.5120 に更新してから、チャットでもう一度頼みました。今度は、テストを実行して結果を報告してもらうだけの依頼です。

> @ClaudeCode ~/Desktop/quick-work/coding-demo で python3 -m unittest を実行して、結果を教えてください。ファイルは変更しないでください。

今度はエラーになりません。「コーディングエージェント」の欄に「新しい Claude Code セッションを開始」という承認の確認が出ました。チャットの側にも「Claude Code が承認を求めています」と表示されます。

![セッション開始の承認。「拒否」と「一度だけ許可」を選べる](/images/aws-quick-minorun-style/coding-agent-chat-approve.png)

「一度だけ許可」を押すと、Claude Code がテストを実行し、16件すべて成功と報告しました。チャットの側にも、AWS Quick がまとめた結果が返ってきます。手元で確かめると、ファイルは変わっていませんでした。

![チャットとコーディングエージェントの欄の両方に、テストの結果が返っている](/images/aws-quick-minorun-style/coding-agent-chat-done.png)

更新前に試すなら、先にセッションを始めておく方法が確実です。更新後は、チャットから `@ClaudeCode` で頼めば、セッションを始める前に承認を求められます。

## Claude Code と Kiro の違い
権限の扱いは、エージェントによって違います。

| | Claude Code | Kiro |
|---|---|---|
| AWS Quick からの権限の制御 | できない（フルアクセス） | ツールごとに「オフ」「確認する」「自動」 |
| まとめての設定 | なし | 「監視下」「すべてを信頼する」「読み取り専用」 |
| 確認なしで編集できるフォルダー | 指定できない | 「許可されたパス」で指定 |

Claude Code に任せるなら、作業するフォルダーを分け、Claude Code の側の設定（許可するコマンドなど）で絞っておくのがよさそうです。

### Kiro に渡す
Kiro でも試しました。Kiro を使うには、先に Kiro へのサインインが必要です。

Kiro のコネクタの「ツール」は、最初から「監視下」になっていました。ファイルの閲覧は「自動」、ファイルの書き込みとシェルは「確認する」です。シェルには「読み取りだけのコマンドは確認なしで実行する」という設定もあり、オンになっていました。`ls` や `git status` は確認なしで動き、ファイルを変えるコマンドや出力をリダイレクトするコマンドは確認を求めます。

![Kiro のツールの設定。「監視下」で、書き込みとシェルは「確認する」](/images/aws-quick-minorun-style/coding-agent-kiro-tools.png)

作業ディレクトリには、Claude Code と同じ `coding-demo` を指定しました。「許可されたパス」は空のままです。空なら、編集のたびに確認を求められます。

今度はファイルを書き換える作業を頼みました。

> @Kiro coding-demo の expense.py にある2つの関数に、日本語の docstring を追加してください。処理の中身とほかのファイルは変更しないでください。最後に python3 -m unittest を実行して、結果を報告してください。

Kiro は `expense.py` を書き換える前に、承認を求めてきました。選べるのは「拒否」「一度だけ許可」「このセッション」「常に許可する」の4つです。「このセッション」は12時間続き、「常に許可する」にすると、どのフォルダーのどのファイルも確認なしで変えられるようになると書かれています。

![Kiro がファイルの編集の承認を求めている](/images/aws-quick-minorun-style/coding-agent-kiro-approve.png)

「一度だけ許可」を選ぶと、関数ごとに承認を求められました。2つの関数なので2回です。テストを実行するときにも、もう一度承認を求められました。`python3 -m unittest 2>&1` のように出力をリダイレクトしているので、読み取りだけのコマンドとは扱われなかったようです。

![テストを実行する前にも承認を求めている](/images/aws-quick-minorun-style/coding-agent-kiro-shell.png)

Kiro は docstring を書き足し、16件のテストがすべて通ったと報告しました。AWS Quick は結果をまとめたうえで、報告の中の記号の数が16件と合わないことに気づき、手元でも確かめるよう書き添えていました。

![Kiro の報告と、AWS Quick のまとめ](/images/aws-quick-minorun-style/coding-agent-kiro-done.png)

手元で実行すると、16件が通りました。変わったのは docstring だけで、処理は変わっていません。

Claude Code は一度承認すると、最後まで確認なしで進みます。Kiro は書き込みとコマンドのたびに止まり、私が中身を見て決められます。手間は増えますが、何をしようとしているかを、操作のたびに確かめられます。

## Quick の外で始めたセッション
Claude Code を接続すると、コネクタの一覧に「Quick 外で作成されたセッション」という項目が増え、オンになっていました。ドキュメントによると、AWS Quick の外で始めたコーディングのセッションを、AWS Quick から再開できる機能です。手元の Claude Code の会話を AWS Quick から扱えるようになるので、使わない場合はオフにしておくと安心です。

オンのとき、AWS Quick から何が見えるかを確かめました。会話の中身は開かず、件数とエージェントの種類だけを聞いています。

最初に「Listing your coding agent sessions」の承認が出ました。説明には、Quick の外で動かした Claude Code、Codex、Copilot、Cursor、Gemini CLI、Kiro のセッションを、一覧にし、読み、続きを進められる、と書かれています。「一度だけ許可」を選ぶと、Claude Code が24件、Kiro が1件、合わせて25件が一覧に出ました。25件は一覧の上限で、それより古いセッションもあるかもしれない、とのことです。Kiro のセッションは読めても、AWS Quick から続きを進めることはできないそうです。

![Quick の外で始めたセッションの件数。マシン名は黒塗りにしている](/images/aws-quick-minorun-style/coding-agent-external.png)

手元で Claude Code を仕事に使っていると、その会話がすべて AWS Quick から読める状態になります。読ませたくない会話があるなら、このコネクタはオフにしておくのが安全です。
