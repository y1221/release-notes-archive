---
product: VSCode
version: 1.148.0
release_title: Visual Studio Code 1.148
release_date: 2026-11-25
source_url: "https://code.visualstudio.com/updates/v1_148"
archived_at: 2026-11-26
---

# Visual Studio Code 1.148

# Visual Studio Code 1.148

リリース日: 2026年11月25日 安定版

## 1.148.0 のダウンロード

Windows

[x64](https://update.code.visualstudio.com/1.148.0/win32-x64-user/stable)[Arm64](https://update.code.visualstudio.com/1.148.0/win32-arm64-user/stable)

macOS

[ユニバーサル](https://update.code.visualstudio.com/1.148.0/darwin-universal-dmg/stable)[Intel](https://update.code.visualstudio.com/1.148.0/darwin-x64-dmg/stable)[Apple Silicon](https://update.code.visualstudio.com/1.148.0/darwin-arm64-dmg/stable)

Linux

[.deb](https://update.code.visualstudio.com/1.148.0/linux-deb-x64/stable)[.rpm](https://update.code.visualstudio.com/1.148.0/linux-rpm-x64/stable)[.tar.gz](https://update.code.visualstudio.com/1.148.0/linux-x64/stable)[Arm 向け手順](https://code.visualstudio.com/docs/supporting/faq#_previous-release-versions)[Snap](https://update.code.visualstudio.com/1.148.0/linux-snap-x64/stable)

## リリースのハイライト

席を離れていても、エージェントの作業を継続できます。今週のアップデートにより、チャットへの応答がより迅速になり、アクティブなエージェントはホストをスリープ状態にさせずに維持できるようになりました。 タスクごとに専用のDev Containerを割り当て、ウィンドウを切り替えることなく古いワークツリーからディスク容量を解放できます。

-   [エージェントの稼働維持 (プレビュー)](#_prevent-idle-sleep-while-an-agent-works-preview): エージェントが稼働している間、対応ホストでのシステムのアイドル時のスリープを防止します。
    
-   [ワークツリーのクリーンアップ](#_worktree-cleanup-on-remote-hosts): リモートホスト上の非アクティブなエージェントのワークツリーからディスク容量を解放します。
    
-   [サンドボックスプロファイル（実験的）](#_sandbox-profiles-for-remote-environments-experimental): 再利用可能なプロファイルを使用して、各リモートエージェントホストに合わせてサンドボックスルールを調整します。
    
-   [開発用コンテナの作成（実験的機能）](#_create-dev-containers-for-agent-sessions-experimental): コンテナ設定を記述することなく、エージェントに隔離された Linux ワークスペースを提供します。
    
-   [エージェントのチャットパフォーマンス](#_improved-chat-performance): エージェントホストからのチャット応答が始まるまでの待ち時間を短縮します。
 

リリースのハイライトを見る

すでにインストール済みですか？ VS Code の **更新の確認** をご利用ください。 今後の機能については、[Insiders ビルド](https://code.visualstudio.com/insiders)をご利用ください。

* * *

## エージェント

### チャットのパフォーマンス向上

今週、エージェントホストのチャットのパフォーマンスにいくつかの改善を加えました。 平均して、以前の安定版と比較して、応答開始が 30% 速くなると見込まれます。

ハネスを [Agent Host](https://code.visualstudio.com/docs/agents/concepts/agent-host）への移行にあたり、皆様からいただいたフィードバックに感謝いたします。旧ハネスとのパフォーマンスの差は、繰り返し議論されていたトピックでした。今回のリリースでは、チャットの開始時間が旧ハネスと比較して約5%以内の差に収まっており、今後のリリースでもさらなる改善策を模索していきます。

### エージェントの動作中のアイドル時のスリープ防止（プレビュー）

**設定**: sessions.keepAwakeWhileWorking VS Codeで開く VS Codeで開く Insiders

エージェントを実行しているマシンがアイドル状態になってスリープしてしまう場合に、作業が中断されるのを防ぎます。対応しているエージェントホストは、ウィンドウを閉じた後も含め、アクティブなターン中はマシンをスリープさせずに維持し、作業終了直後にスリープ状態に戻すことができます。

モードを選択してください：

-   `whenPluggedIn`（既定値）：ホストが電源に接続されている間、アイドル時のスリープを防止します。
-   `always`：バッテリー駆動時を含め、エージェントの動作中はアイドル時のスリープを防止します。
-   `never`：エージェントの動作中もアイドル時のスリープを許可します。

### 受信トレイのナビゲーションと整理（実験的機能）

**設定**: sessions.list.inboxAutoAdvance VS Codeで開く VS Code Insidersで開く

[受信トレイモード](https://code.visualstudio.com/docs/agents/run/sessions/organize-sessions#_triage-sessions-with-inbox-mode) では、エージェントウィンドウのセッションを、対応が必要な順にグループ化します。これを使用するには、`sessions.list.inboxEnabled` を有効にしてください。VS Code で開く VS Code で開く Insiders

インボックスのセッションに返信した後、どこで続行するかを選択できます：

-   `auto`（デフォルト）：次のインボックスの会話を開くか、残っていない場合はインボックスの見出しにフォーカスを移します。スクリーンリーダーが接続されている場合は、代わりに現在の会話にとどまります。
-   `on`：スクリーンリーダーを使用している場合も含め、常にインボックス内の会話を順次進めます。
-   `off`：現在の会話のまま留まります。
-   `newSession`：他のインボックスの会話が残っている場合でも、**新しいセッション**を開き、その入力フィールドにフォーカスを合わせます。

* * *

## リモートエージェント

### 再設計された「リモート環境」エディタ

「エージェント」ウィンドウ内の「リモート環境」エディタは、エージェントセッションが実行されるマシンを管理する場所です。再設計されたテーブルには、各環境のステータス、最後のアクティビティ、およびオペレーティングシステムが表示されるため、どの環境が接続され、使用中であるかを一目で確認できます。

**接続**と**新しいセッション**は各行に表示されたままですが、エージェントの実行動作の設定や古いサーバーの更新などのその他の操作は、**その他のアクション**にあります。検索ボックスの**フィルター**を使用して、テーブルを並べ替えたり、タイプやステータスごとに環境をグループ化したりできます。

![SSHホスト、WSLディストリビューション、Dev Containers、Dev Tunnel、GitHub環境がそれぞれステータス、最後のアクティビティ、オペレーティングシステムとともに表示された「リモート環境」エディタのスクリーンショット。](/assets/updates/1_148/remote-environments-table.webp)

### リモート接続のトラブルシューティング

接続に失敗した場合、原因が設定、ネットワーク、またはリモートマシンのいずれにあるかを特定するのは難しい場合があります。接続失敗の通知で **トラブルシューティング** を選択するか、任意の環境の **その他のアクション** > **接続のトラブルシューティング...****を選択すると、何が問題だったかを説明し、再試行、SSH設定の確認、WSLディストリビューションの再起動などの解決策を提示するページが開きます。また、このページでは、確認や共有が可能な診断レポートを収集することもできます。

![認証に失敗した SSH ホストの「接続のトラブルシューティング」ページを示すスクリーンショット。接続の詳細、説明、接続をテストするためのコマンド、再試行や診断レポートのコピーを行うためのアクションが表示されています。](/assets/updates/1_148/remote-environments-troubleshoot.webp)

[リモート セッションのトラブルシューティング](https://code.visualstudio.com/docs/agents/run/remote-agent-sessions#_troubleshoot-remote-sessions)の詳細については、こちらをご覧ください。

### リモートホストでのワークツリーのクリーンアップ

[ワークツリーのクリーンアップ](https://code.visualstudio.com/docs/agents/run/sessions/manage-sessions#_clean-up-session-worktrees) を使用して、接続されたリモートエージェントホストのディスク領域を解放できます。クリーンアップエディタには、クリーンアップをサポートするホスト上のワークツリーが表示されます。各行と確認画面には所有ホストが明示されるため、異なるマシン上の同一パスでも区別されます。 接続されていないホストやクリーンアップに対応していないホストは、クリーンアップの対象外となります。

以前は、エージェントウィンドウからのみワークツリーのクリーンアップを実行できました。現在は、チャットビューやコマンドパレットからも直接アクセスできるようになりました。**Chat: コマンドパレットから **ワークツリーのクリーンアップを開く** を実行するか、チャットビューのメニューから **ワークツリーのクリーンアップを開く** を選択します。

[ワークツリーのクリーンアップとその安全上の制約](https://code.visualstudio.com/docs/agents/run/worktrees#_clean-up-session-worktrees) について詳しくは、こちらをご覧ください。

### エージェント セッション用の Dev コンテナの作成 (実験的機能)

**設定**: chat.agentHost.devContainer.environments.enabled VS Code で開く VS Code Insiders で開く、chat.agentHost.devContainer.handoff.enabled VS Code で開く VS Code Insiders で開く

事前にDev Containerの設定を作成することなく、隔離されたLinuxコンテナ内でエージェントセッションを実行できます。これらのDev Containerは、内部にエージェントホストを含むUbuntuコンテナであり、ファイルはDockerボリュームに保存されます。 このコンピュータ上、または Docker がインストールされている接続済みの SSH ホスト、WSL ディストリビューション、Dev Tunnel 上で作成できます。

「リモート環境」で、接続済みのホストの **その他のアクション**で**Dev Container**を選択します。このコンピュータ上で作成するには、テーブルをタイプ別にグループ化（**フィルタ** > **グループ化** > **タイプ**）し、**Dev Containers**グループの**Dev Containerを作成**を選択します。 次に、環境ピッカーでそのDevコンテナを選択し、そのコンテナ内でセッションを開始します。

![「リモート環境」エディタをタイプ別にグループ化したスクリーンショット。このコンピュータ上およびWSLディストリビューション上のDevコンテナ、および「Devコンテナ」グループ内の「Devコンテナの作成」アクションが表示されています。](/assets/updates/1_148/remote-environments-dev-containers.webp)

さらに、chat.agentHost.devContainer.handoff.enabled を有効にすると、エージェントは既存のセッションから Dev Container を作成できるようになります。たとえば、隔離された環境で何かを試すようエージェントに指示した場合などです。 これにより、セッションが実行されているホスト上にコンテナが作成され、コンテナ内の新しいセッションでタスクが継続されます。タスクが完了すると、コンテナから結果が報告されます。

![エージェントが「このコンピュータ」上で Dev Container を作成し、その中の新しいセッションで最新の Python を試すチャットを示すスクリーンショット。](/assets/updates/1_148/dev-container-handoff.webp)

### リモート環境用のサンドボックスプロファイル（実験的機能）

**設定**: chat.agent.sandbox.profiles.enabled VS Codeで開く VS Code Insidersで開く

リモートエージェントホストを使用する場合、ホストごとに異なる [サンドボックス](https://code.visualstudio.com/docs/agents/run/agent-sandboxing) ルールを設定したい場合があります。たとえば、ビルドサーバーにはネットワークへのアクセスを開放し、共有マシンは厳重に制限するといった具合です。 サンドボックスプロファイルを使用すると、エージェントのサンドボックス設定一式を名前付きで保存し、各リモートエージェントホストに割り当てることができます。

**Sandbox: Manage Sandbox Profiles** コマンドでプロファイルを管理し、[リモート環境](Remote Environments) エディターでリモートに割り当てます。この割り当てはリモート側に保存されるため、そのリモートに接続するすべてのデバイスで同じプロファイルが使用されます。組織のサンドボックス ポリシーは引き続き適用され、リモート側には最新の VS Code Server が必要です。

* * *

## MCP

### フルスクリーン MCP アプリのサポート

MCP アプリに「フルスクリーン」ボタンが追加されました。このボタンをクリックすると、アプリがエディタウィンドウのエディタ領域、またはエージェントウィンドウのセカンダリサイドバーに移動します。

* * *

## 統合ブラウザ

### デフォルトのユーザーエージェントの設定

**設定**: workbench.browser.userAgent VS Code で開く VS Code Insiders で開く

統合ブラウザが使用するユーザーエージェントを設定できるようになりました。 たとえば、ワークスペースの設定でこれを設定することで、他のプロジェクトの設定を変更することなく、特定のユーザーエージェントに対してサイトがどのように反応するかをテストできます。

### HTTP Basic 認証を使用するサイトへのサインイン

組み込みブラウザで、HTTP Basic 認証を使用するサイトにサインインできるようになりました。

![ユーザー名とパスワードのフィールドが空の状態で、組み込みブラウザの HTTP ベーシック認証ログインプロンプトが表示されているスクリーンショット。](/assets/updates/1_148/browser-basic-auth-sign-in-2026112301.webp)

統合ブラウザの詳細については、[統合ブラウザのドキュメント](https://code.visualstudio.com/docs/editor/integrated-browser)をご覧ください。

* * *

## エディタの操作性

### 新規タブの操作 (実験的機能)

**設定**: workbench.editor.newTabButton VS Code で開く VS Code Insiders で開く

エディタのタブバーに実験的な「新しいタブ」ボタンを導入しています。また、workbench.editor.newTabButton VS Code で開く VS Code Insiders で開く を直接有効にすることもできます。

**+** を選択すると、メニューが開き、タイトルのないテキストファイル、Markdown ドキュメント、チャットエディタ、または統合ブラウザタブを作成できます。このボタンは前回の選択内容を記憶しているため、**+** を再度選択すると同じ種類のタブが作成されます。

![エディタタブバーの「新しいタブ」ボタンメニューのスクリーンショット。「新しいMarkdownドキュメント」が最近使用した項目としてマークされています。](/assets/updates/1_148/new-tab-button-menu.webp)

### 新しい未タイトルのファイルに対するアクション（実験的機能）

**設定**: workbench.editor.experimental.emptyEditorHintActions VS Code で開く VS Code Insiders で開く

新しい未タイトルのファイルに対して、再設計された空のエディタ画面の体験を順次提供しています。また、workbench.editor.experimental.emptyEditorHintActions を直接有効にすることも可能です。

1行目のインラインにあるクリック可能なリンクの代わりに、1行目の下に中央揃えでアクションのリストが表示されます。これには、コードの生成、チャットエディタの起動、言語の選択、またはMarkdownエディタなどの別のエディタでファイルを再度開くといったアクションが含まれます。 アクションを1行目から移動させたことで、新しいファイルをクリックして入力を開始する際に、誤ってクリックしてしまうことが少なくなりました。入力を開始すると、リストは非表示になります。このリストが従来のヒントに取って代わるのは、`workbench.editor.empty.hint` が `text`（デフォルト設定）に設定されている場合のみです。

変更後

変更前

![新しい空の未タイトルエディタのスクリーンショット。タブバー、上部の1行目が空白、その下に中央揃えで表示されたアクションリスト（コード生成、チャットエディタの起動、言語の選択、Markdownエディタでの開く）が示されています。](/assets/updates/1_148/untitled-file-hint-actions.webp)

![以前の空の「未タイトル」エディタのスクリーンショット。1行目にインラインでクリック可能なヒントリンクが表示されています。](/assets/updates/1_148/untitled-file-hint-classic.webp)

### Rust ベースの WebAssembly 差分アルゴリズム

**設定**: diffEditor.diffAlgorithm VS Code で開く VS Code Insiders で開く

実験の一環として、WebAssembly にコンパイルされた Rust ベースの差分アルゴリズム (`@vscode/diff`) を段階的に展開しています。 また、diffEditor.diffAlgorithm [VS Codeで開く] [VS Code Insiders] を `advanced-wasm` に設定することで、直接試すこともできます。初期の展開時の測定結果によると、WebAssembly バックエンドは、すべての差分の中央値において、差分の計算速度が 2 倍以上高速であり、スローテールのタイムアウトも著しく減少しています。 単一の小さなファイルでは違いに気づかないかもしれませんが、マルチファイル差分エディタで、大幅に変更された複数のファイルを一度にレビューする際にはその差が明らかになります。

### フローティングコメントの制御（実験的機能）

**設定**: comments.thread.experimental.style VS Codeで開く VS Code Insiders、chat.experimental.agentsWindowEditorComments VS Codeで開く VS Code Insiders

現在のコメントコントロールはコード内にインラインで表示されるため、コードが分散して読みづらくなる場合があります。フローティングコメントコントロールでは、代わりにコードの横に表示されることでこの問題を解決します。コメントは参照する行と同じ順序で表示され、サイズ変更、展開、折りたたみが可能です。

* * *

## ターミナル

### チャット内のエージェントシェルコマンドでパスワードを入力する

**設定**: chat.agentHost.copilot.shellAuthentication.enabled VS Code で開く VS Code で開く Insiders

以前は、 [Copilot harness](https://code.visualstudio.com/docs/agents/run/agent-harnesses#_copilot) セッションでは、`sudo`、`ssh`、`git` などのパスワードを必要とするコマンドは、エージェントがデフォルトで対話型ターミナルを使用せずにコマンドを実行するため、失敗していました。

`sudo -A`、`ssh`、または`git`がパスワード、パスフレーズ、または確認を求めた場合、プロンプトがチャット内の質問として表示されるようになりました。あなたの回答はそのプログラムにのみ送信され、モデルには送信されません。

![チャット内に「sudo にはパスワードが必要です」という質問が表示され、回答がモデルに送信されない旨の注記と、マスクされたパスワード入力欄が示されたスクリーンショット。](/assets/updates/1_148/shell-authentication-sudo-password.webp)

Autopilot など、誰も回答できないプロンプトはキャンセルされます。この動作を無効にするには、chat.agentHost.copilot.shellAuthentication.enabled を `false` に設定してください。VS Code で開く VS Code で開く Insiders。

* * *

## 拡張機能の開発

### Agent Host Protocol 1.1.0

エージェントシステムを支えるプロトコルであり、独自のツールに統合したり、ホストしたりできる「Agent Host Protocol」のバージョン 1.1.0 をリリースしました。 このバージョンには、[多くの改善点](https://github.com/microsoft/agent-host-protocol/blob/main/CHANGELOG.md#110--2026-11-12)が含まれており、具体的には以下の通りです：

-   ネットワーク上のトラフィック制御のためのTCPポートフォワーディングおよびウィンドウ制御機能のサポート
-   セッション間のチャット移動機能およびチャットごとのハーネス選択機能
-   MCP経由でのSEP-2640スキルの表現サポート
-   部分読み取りおよびHTTPS相互運用性のサポート

また、プロトコルおよびエージェントアーキテクチャの背景と開発プロセスについては、[ブログ記事](https://github.blog/engineering/engineering-principles/building-the-agent-host-protocol-for-sessions-that-continue-across-devices/)でも紹介しています。

* * *

## エンジニアリング

### VS Code CLI のサイズが 40% 縮小

Rust ベースの VS Code CLI は、プラットフォームごとに若干のばらつきはあるものの、サイズが約 40% 縮小しました。 CLIはスタンドアロンの実行ファイルとしてダウンロード可能で、「エージェント」ウィンドウからリモートSSH接続、一部のWSL接続、およびリモートエージェントホストの初期化にも使用されます。その結果、接続速度の向上とリソース使用量の削減が期待できます。

* * *

## 非推奨の機能と設定

### 今回のリリースで新たに非推奨となった機能

なし

### 今後非推奨となる機能

-   [Local ハーネスは非推奨となりました](https://code.visualstudio.com/updates/v1_146#_copilot-harness-and-deprecation-of-the-local-harness) 2027年2月に削除される予定です。

* * *

## 謝辞

### 課題管理

課題管理への貢献者：

-   [@gjsjohnmurray (John Murray)](https://github.com/gjsjohnmurray)
-   [@RedCMD (RedCMD)](https://github.com/RedCMD)
-   [@IllusionMH (Andrii Dieiev)](https://github.com/IllusionMH)
-   [@albertosantini (Alberto Santini)](https://github.com/albertosantini)

### プルリクエスト

`vscode`への貢献：

-   [@amv146 (Alex Vallone)](https://github.com/amv146): タブのフォーカスモードを切り替える際の設定イベントを修正 [PR #345251](https://github.com/microsoft/vscode/pull/345251)
-   [@ayushkrsingh946 (Ayush Kr Singh)](https://github.com/ayushkrsingh946): webview: 保留中のフレームがアンマウントされた際にロードハンドラをスキップ (#\_344744) [PR #344773](https://github.com/microsoft/vscode/pull/344773)
-   [@SimonSiefke (Simon Siefke)](https://github.com/SimonSiefke): 修正: メニュー非表示時のデフォルト設定におけるメモリリーク [PR #348413](https://github.com/microsoft/vscode/pull/348413)

* * *

新機能が利用可能になり次第、ぜひお試しいただければ幸いです。定期的にこのページをチェックして、新機能についてご確認ください。

> 以前の VS Code バージョンのリリースノートをご覧になりたい場合は、[code.visualstudio.com](https://code.visualstudio.com) の [アップデート](https://code.visualstudio.com/updates) をご覧ください。

[](# "ページトップへ")
