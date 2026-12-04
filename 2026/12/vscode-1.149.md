---
product: VSCode
version: 1.149.0
release_title: Visual Studio Code 1.149
release_date: 2026-12-02
source_url: "https://code.visualstudio.com/updates/v1_149"
archived_at: 2026-12-04
---

# Visual Studio Code 1.149

# Visual Studio Code 1.149

リリース日: 2026年12月2日 安定版

## 1.149.0のダウンロード

Windows

[x64](https://update.code.visualstudio.com/1.149.0/win32-x64-user/stable)[Arm64](https://update.code.visualstudio.com/1.149.0/win32-arm64-user/stable)

macOS

[ユニバーサル](https://update.code.visualstudio.com/1.149.0/darwin-universal-dmg/stable)[Intel](https://update.code.visualstudio.com/1.149.0/darwin-x64-dmg/stable)[Apple silicon](https://update.code.visualstudio.com/1.149.0/darwin-arm64-dmg/stable)

Linux

[.deb](https://update.code.visualstudio.com/1.149.0/linux-deb-x64/stable)[.rpm](https://update.code.visualstudio.com/1.149.0/linux-rpm-x64/stable)[.tar.gz](https://update.code.visualstudio.com/1.149.0/linux-x64/stable)[Arm アーキテクチャ](https://code.visualstudio.com/docs/supporting/faq#_previous-release-versions)[Snap](https://update.code.visualstudio.com/1.149.0/linux-snap-x64/stable)

## リリースのハイライト

あらゆるワークフローの中核となる、より高速で高性能なエディタ。今週は、よりスムーズなスクロールと、高速かつ軽量な構文ハイライト機能を利用できるようになり、VS Code内で直接PDFをプレビューできるようになりました。レビューの際は、agenticのセキュリティレビュー機能で隠れた問題点を見つけ出しましょう。

リリースのハイライトを見る

-   [エディタのパフォーマンス](#_editor-performance): GPU アクセラレーションによるレンダリングでよりスムーズなスクロールを体験し、WebAssembly による高速で軽量な構文ハイライトをお試しください。
    
-   [PDF プレビュー](#_preview-pdf-files): VS Code 内で直接 PDF 文書を開き、テキスト検索、アウトラインナビゲーション、ズーム、およびソースコントロールでの並列比較機能を利用できます。
    
-   [モデルルーター](#_model-router-configuration-editor-experimental): YAMLを記述せずにモデルルーターを作成・管理できます。
    
-   [Dev Containers](#_agents-in-dev-containers): Gitの認証情報を再利用したり、エディタチャットを最初からやり直さずに継続したり、Dockerを使わずにWSLコンテナを試したりできます。
    
-   [変更の確認](#_change-the-base-branch-for-branch-changes): エージェントの作業を比較するために、別のベースブランチを選択できます。
 
-   [シークレットの検出](#_detect-secrets-with-security-review-preview): `/security-review` を使用して、パスワードなどの構造化されていない認証情報を検出します。
 

すでにインストール済みですか？ VS Code の **更新の確認** をご利用ください。今後の機能については、[Insiders ビルド](https://code.visualstudio.com/insiders) をご利用ください。

* * *

## エディタのパフォーマンス

コアエディタは、VS Code でスムーズかつ応答性の高い操作体験を実現するための鍵となります。今回のリリースでは、構文の強調表示とレンダリングのパフォーマンスを改善しました。

### WebAssembly によるシンタックスハイライトの高速化（実験的機能）

**設定**: editor.textMateWebAssembly VS Code で開く VS Code Insiders で開く

大規模なファイルの場合、ファイル全体がハイライトされるまでに時間がかかることがあります。 今回のリリースでは、TextMate 文法を用いてコードをハイライトするライブラリである [vscode-textmate](https://github.com/microsoft/vscode-textmate) の新しい WebAssembly ビルドを有効にできます。これは、新たに Rust へ移植されたバージョンからコンパイルされたものです。

この新しい機能では、以前と同じ色付けが行われ、ほとんどの言語で**2～3倍高速**に動作し、各行の追跡に要するメモリ使用量は**約半分**になります。このパフォーマンス向上のうち一部はRustポートによるものですが、大部分はTextMate文法で使用される正規表現ライブラリ「Oniguruma」への変更によるものです。 これらの変更により、検索結果に影響を与えることなく検索速度が向上しました。[Rust移植版のプルリクエスト](https://github.com/microsoft/vscode-textmate/pull/315)には、これらの変更点の説明と、さらなる測定結果が記載されています。

![vscode-textmateのJavaScriptおよびWebAssemblyビルドにおける、各言語のファイルのトークン化時間を比較した棒グラフのスクリーンショット：Rustは3.1倍高速、TypeScriptは2.7倍、シェルスクリプトは2.6倍、 JavaScriptは2.6倍（201,040行で9.0秒から3.5秒へ）、HTMLは2.5倍、PowerShellは2.4倍、Pythonは2.2倍、Markdownは2.1倍、YAMLは1.8倍、 JSONは1.6倍、C++は1.5倍、CSSは1.3倍です。](/assets/updates/1_149/textmate-webassembly-speed-2026120101.webp)

![vscode-textmateのJavaScriptビルドとWebAssemblyビルドのメモリ使用量を比較した棒グラフのスクリーンショット：201,040行のJavaScriptファイルの全行の状態を維持するのに、130 MBではなく70 MBしかかからず、 46％少なく、58言語の123ファイルをトークン化した後の処理全体では、937 MBではなく446 MBを使用し、52％少なくなっています。](/assets/updates/1_149/textmate-webassembly-memory-2026120101.webp)

試してみるには、editor.textMateWebAssembly を有効にし、VS Code Insiders で開いて、**Developer: Reload Window** を実行してください。VS Code はこの設定をウィンドウの起動時に読み込み、そのウィンドウ内のすべての言語に適用されます。

この設定を有効にした際に、ファイルのハイライト表示が通常と異なる場合は、[イシューを報告](https://github.com/microsoft/vscode/issues)してください。

### エディタでの GPU レンダリング（実験的機能）

**設定**: editor.experimentalGpuAcceleration VS Code で開く VS Code Insiders で開く

このリリースでは、フレームごとの CPU 負荷を軽減し、大規模または高密度なエディタでもスムーズなスクロールを維持する、実験的な GPU アクセラレーション対応レンダラーをお試しいただけます。Rust で記述され WebAssembly にコンパイルされたこのレンダラーは、DOM の代わりに GPU を使用してエディタを描画します。

通常のファイルでは違いを感じないでしょう。DOMレンダリングはすでに非常に高速であり、最初の動画では、どちらのレンダラーも1秒あたり120フレームでスクロールしています。変化するのは、各フレームにかかる処理量です。GPUレンダリングでは、通常のファイルをスクロールする際のCPU時間が27%短縮され、 また、行が長く、ワードラップがオフになっているファイルでは、DOMレンダリングが各行ごとに多くの要素を必要とするため、CPU時間を57％削減しました。どちらの場合もGPU時間も短縮されましたが、大きなファイルでスクロールバーをドラッグするなど、毎フレーム新しいコード画面が表示される場合は、GPU時間がより多く消費されました。

エディタが描画すべき量が多ければ多いほど、GPUレンダリングの効果が顕著になります。5Kディスプレイサイズのウィンドウを、10ピクセルフォントのコードで埋め尽くし、空白のレンダリング、括弧ペアのガイド、インレイヒント、そして数千件の検索一致を表示させました。どちらのレンダラーも依然として毎秒120フレームでスクロールし、 GPUレンダリングはCPU時間の半分で済みました。しかし、スクロールバーをドラッグしたときのように、フレームごとにそのコードの新しい画面が表示される場合、DOMレンダリングは毎秒68フレームに低下したのに対し、GPUレンダリングは毎秒115フレームを維持しました。 また、低スペックのコンピュータを模擬するためにウィンドウのメインスレッドの速度を4分の1に低下させたところ、DOMレンダリングのスクロール速度は毎秒43フレーム、GPUレンダリングは毎秒114フレームとなりました。

_両方の動画は、MacBook Pro（M5 Pro、120 Hz）で測定されました。_

試してみるには、VS Codeの「editor.experimentalGpuAcceleration」を`on`に設定してください。開いているエディタはすぐに新しいレンダラーに切り替わります。 ウィンドウ内でレンダラーに障害が発生した場合、ウィンドウを再読み込みするまでエディタはDOMレンダリングに戻ります。動作状況については、[イシューを登録](https://github.com/microsoft/vscode/issues)してご報告ください。

* * *

## エージェント

### Dev Containers 内のエージェント

**設定**: chat.agentHost.devContainer.credentialForwarding.enabled VS Code で開く VS Code Insiders で開く、chat.agentHost.devContainer.discovery.enabled VS Code で開く VS Code Insiders で開く、chat.agentHost.devContainer.containerEngine VS Code で開く VS Code Insiders で開く

このリリースでは、[Dev Containers](https://code.visualstudio.com/docs/agents/run/dev-containers) でのエージェント セッションの実行に関するいくつかの改善が追加されました:

-   **Git 認証情報の使用** ( chat.agentHost.devContainer.credentialForwarding.enabled VS Code で開く VS Code Insiders で開く ): Dev Containers セッションでは、Git の設定、認証情報、SSH および GPG エージェントが自動的に引き継がれるため、エージェントは再ログインすることなく、プッシュ操作やプライベートリポジトリへのアクセス、コミットの署名を行うことができます。[ターミナルサンドボックス](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_use-sandboxing-in-dev-containers) を使用するセッションでは、Git のユーザー名とメールアドレスのみが受け取られます。[Dev Containers における Git 認証情報](https://code.visualstudio.com/docs/agents/run/dev-containers#_git-configuration-and-credentials) について詳しくはこちらをご覧ください。
    
-   **Dev Container のエディタウィンドウからチャットを継続する**: チャットビューの **...** メニューから **「エージェントウィンドウで開く」** を選択すると、新しいチャットを開始する代わりに、現在のチャットを継続できます。 実験的な設定である `chat.agentHost.devContainer.discovery.enabled` を有効にすると、これらのチャットもエージェントウィンドウに表示されるようになります。詳細については、[Dev Container チャットの継続](https://code.visualstudio.com/docs/agents/run/dev-containers#_continue-chats-from-dev-container-editor-windows)を参照してください。
    
-   **WSL コンテナでの実行 (実験的)** ( chat.agentHost.devContainer.containerEngine VS Code で開く VS Code で開く Insiders ): Windows では、「エージェント」ウィンドウの Dev Containers を、Docker の代わりに [WSL コンテナ]（https://learn.microsoft.com/windows/wsl/wsl-container）（WSL 2.9.3 以降では `wslc`）を使用して実行できます。この設定を `wslc` に設定するか、両方が利用可能な場合は `ask` に設定して選択するようにします。Docker を使用しない場合、 自動的に WSL コンテナが使用されます。[コンテナエンジンの選択](https://code.visualstudio.com/docs/agents/run/dev-containers#_choose-a-container-engine-experimental) について詳しくは、こちらをご覧ください。
    

### 「ブランチの変更」のベースブランチを変更する

[エージェント]ウィンドウの**「ブランチの変更」**チェンジセットは、セッションの作業内容を、セッション開始時に記録されたベースブランチと比較します。そのベースブランチが、レビューに常に適切なブランチであるとは限りません。

[変更ビュー](https://code.visualstudio.com/docs/agents/run/review-code-edits#_review-changes-in-the-agents-window)でチェンジセットのドロップダウンを開き、 **Branch** 行にカーソルを合わせ、ペンアイコンを選択することで、「ブランチの変更」用に別のベースブランチを選択できるようになりました。

### キーボードでセッションを並べ替える

**設定**: sessions.splitSizing VS Code で開く VS Code Insiders で開く

「エージェント」ウィンドウに複数のセッションが並んでいる場合、キーボード操作でそれらの配置を変更できるようになりました。これらは、エディタグループですでに使用しているショートカットと同じものです。macOS では、Ctrl の代わりに Cmd を使用してください。

-   Ctrl+K の後に矢印キー：そのセッションと隣接するセッションを入れ替えます。
-   Ctrl+K、その後 Shift キーと矢印キー：セッションを隣のセッションと入れ替えます。
-   Ctrl+K、その後 \=：すべてのセッションを同じサイズにします。これはエディタグループでも機能します。
-   Ctrl+K Ctrl+M：1つのセッションがすべてのスペースを占めるようにします。 もう一度押すと元の状態に戻ります。

また、セッションのタイトルをドラッグして別のセッションの上にドロップすることで、セッションを入れ替えることもできます。

セッションを開閉する際にすべてのセッションのサイズを均一に保つには、`sessions.splitSizing`（VS Code で開く VS Code Insiders で開く）を `distribute` に設定してください。

### 「エージェント」ウィンドウからプルリクエストへのコメントを追加する（実験的機能）

**設定**: chat.experimental.agentsWindowPRComments VS Code で開く VS Code Insiders で開く 、chat.experimental.agentsWindowEditorComments VS Code で開く VS Code Insiders で開く

以前は、セッションのプルリクエストにレビューコメントを残すには、GitHub に切り替える必要がありました。chat.experimental.agentsWindowPRComments（VS Code で開く、VS Code Insiders）および chat.experimental.agentsWindowEditorComments VS Codeで開く VS Codeで開く Insiders を有効にすると、Agentsウィンドウのプルリクエストの差分表示内の行にコメントを書き、**PRコメントを追加**を選択することで、エージェントに送信する代わりにプルリクエストに投稿できるようになります。

![「Agents」ウィンドウの「Changes」ビューで、変更された行に「New Comment」ウィジェットが表示され、「Add PR Comment」および「Add Feedback」ボタンがあるスクリーンショット。](/assets/updates/1_149/pr-comment-in-agents-window.webp)

### 「Changes」ビューでのテストファイルの分離

**設定**: sessions.changes.testFilePatterns VS Codeで開く VS Code Insidersで開く

「エージェント」ウィンドウでエージェントの変更内容をレビューする際、「変更」ビューおよびマルチファイル差分エディタでは、テストファイルが実装ファイルとアルファベット順に混在して表示されます。テストファイルを分離することで、実装の変更内容のレビューを簡素化できるようになりました。

**[詳細の切り替え]** ドロップダウン、**[ファイルビュー]** サブメニュー、または **[変更]** ビューのタイトルメニューから **[テストファイルを分離]** を選択します:

-   一致するテストファイルは、リストビュー、ツリービュー、フローティングディテール、およびモーダル差分サイドバーにおいて、ファイル数のバッジが付いた折りたたみ可能な **テストファイル** セクションにグループ化されます。
-   マルチリポジトリ セッションでは、テスト ファイルは各リポジトリ内でグループ化されます。
-   「変更」のマルチファイル差分エディタでは、差分の順序が調整され、テストの差分がソースファイルの後に配置されます。

`sessions.changes.testFilePatterns` のデフォルトパターン（VS Code で開く、VS Code Insiders で開く）は、TypeScript、JavaScript、Python、Go、Rust、C、C++、Ruby、C#、Java、Kotlin、PHP、Swift、および標準的なテストフォルダーに共通するテストの慣例を網羅しています。 この設定は、files.exclude（VS Codeで開く VS Codeで開く Insiders）と同じグロブマップ形式を使用しているため、ユーザー設定やワークスペース設定でプロジェクト固有のパターンを追加したり、任意のデフォルトパターンを `false` に設定したりできます。 [テストファイルの分離とパターンのカスタマイズ](https://code.visualstudio.com/docs/agents/run/review-code-edits#_separate-test-files) について詳しくはこちらをご覧ください。

* * *

## チャット

### モデルルーター設定エディタ（実験的機能）

**設定**: chat.copilot.modelRouter.enabled VS Codeで開く VS Code Insidersで開く

バージョン 1.147 で [モデルルーター](https://code.visualstudio.com/updates/v1_147#_decision-model-based-model-routers-experimental) を導入して以来、 モデルルーターの検索、作成、理解がより簡単になりました。[モデルルーター](https://code.visualstudio.com/docs/agent-customization/automatic-model-selection#_use-model-routers)を使用すると、 どの種類の作業にどのモデルを使用したいかを指定すると、ルーターがそれらのルートからチャットに適したモデルを選択します。

モデルピッカーには、ルーター専用の **Routers** タブが追加されました。ここでルーターを選択したり、詳細を開いてルートを確認したり、**New Router** を選択してチャット画面を離れることなくルーターを追加したりできます。モデルピッカーで検索すると、モデルとともにルーターも検索結果に表示されます。 新しいチャットをすべて特定のルーターで開始するには、`chat.defaultModel`（VS Codeで開く VS Code Insidersで開く）を `model-router:` の後に `.model-router.yaml` を除いたルーターのファイル名（例: `model-router:daily-driver`）が続くように設定します。

また、ルーターを YAML ファイルとして記述する必要もなくなりました。コマンドパレットから **Chat: Manage Language Models** を実行し、新しい **Model Routers** タブを選択すると、すべてのルーターとそのルートを確認・検索できます。**ルーターの追加**を選択してフォームから作成できます。名前と説明を入力し、各ルートごとにモデルを選択して、使用すべき場面を記述し、必要に応じてエージェントへのガイダンスを追加します。 同じリストから、**ルート切り替え**を有効にすることで、業務内容が明らかに変化した際にチャットを別のルートに移行させたり、**AIで編集**を使用してルーターを微調整したりできます。

![名前、説明、ルート設定のフィールドがある「新しいモデルルーター」フォームを示すスクリーンショット。](/assets/updates/1_149/model-router-form-2026113001.webp)

また、ルーターがなぜ特定のルートを選んだのか疑問に思った場合、その理由を確認できるようになりました。応答の上にあるルーティング行には、ルーターが選択したルートとモデルが表示されます。これを選択すると、チャットの横にルーターの判断内容が表示されます。具体的には、提示されたルート、決定モデルが各ルートに付けたスコア、メッセージと共に送信された内容、および決定にかかる時間などが確認できます。

モデルルーターは現在も実験段階にあり、皆様からのフィードバックが今後の開発の方向性を決定します。どのルートが有効だったか、またルーターが誤ったルートを選択したと思われる場合は、[イシューを登録](https://github.com/microsoft/vscode/issues)してご報告ください。

### セキュリティレビューによる機密情報の検出（プレビュー）

**設定**: chat.copilot.securityReview.secretDetection.enabled VS Codeで開く VS Code Insidersで開く

Copilotハネスセッションで `/security-review` を使用してエージェント型セキュリティレビューを実行する際、GitHubの専用シークレット検出モデルを使用して、パスワードなど、認識可能なトークン形式を持たない認証情報も検出するように設定できます。この設定は新規および再開されたセッションに適用され、組織側でプレビュー機能の使用が許可されている必要があります。 [シークレットスキャン](https://docs.github.com/code-security/concepts/secret-security/secret-scanning)の詳細については、こちらをご覧ください。

このスキャンはデフォルトで無効になっており、「Secret Protection AI Credit」SKUの下でAIクレジットを消費します。

### リアルタイムチャット応答統計 (実験的)

**設定**: chat.responseStats VS Codeで開く VS Code Insidersで開く、chat.responseStatsTokens VS Codeで開く VS Code Insidersで開く

エージェントが長時間のタスクを処理している場合、処理が開始されてからどのくらいの時間が経過しているか、あるいはまだ出力を生成し続けているかどうかを判断するのは困難です。

応答の実行中は、応答下部の [進行状況インジケーター](https://code.visualstudio.com/docs/chat/chat-overview#_customize-the-chat-display) に、進行状況メッセージの後に処理時間と出力トークン数（例: `ハムスターへの賄賂 · 47s · 879 tokens`といった形式で表示されます。処理時間には、ユーザーの確認を待っていた時間は含まれません。

以下の設定を使用して、統計情報の表示方法を変更できます：

-   chat.responseStats VS Codeで開く VS Codeで開く Insiders：進捗メッセージの後に統計情報を表示する（`progressWithMessage`、デフォルト）、進捗メッセージの代わりに表示する（`progress`）、チャットタイトルの横に表示する（`title`）、または一切表示しない （`off`）。
-   chat.responseStatsTokens VS Codeで開く VS Codeで開く Insiders：最新のモデル呼び出しの出力速度を、1秒あたりのトークン数（`speed`、Stable版でのデフォルト）で表示します（例：`62 tk/s`）。または、動画のように、これまでの応答の出力トークン数 （`count`、Insiders 版でのデフォルト）を表示します（動画参照）。速度は、エージェントがモデル呼び出しのタイミングを報告した場合にのみ表示されます。

* * *

## エディターの操作性

### PDF ファイルのプレビュー

PDF ファイルは、ファイルがバイナリであるというメッセージが表示される代わりに、読み取り専用のプレビューで開かれるようになりました。このプレビューは [PDF.js](https://mozilla.github.io/pdf.js/) を使用しており、デスクトップ版および Web 版の VS Code で動作します。PDF ファイルを開く拡張機能をインストールしている場合は、引き続きその拡張機能でファイルが開かれます。

-   Ctrl+F でドキュメント内を検索できます。一致した箇所がハイライト表示され、件数がカウントされます。
-   Ctrl+G でページ番号やラベルを指定してそのページに移動したり、Ctrl+Shift+O でドキュメントのアウトライン内のセクションに移動したりできます。
-   エディタのタイトルバーやステータスバーから、または Ctrl キーを押しながらマウスホイールを操作してズームできます。
-   テキストを選択・コピーしたり、ドキュメント内のリンクをたどったりできます。

macOS では、Ctrl+G を除き、Ctrl の代わりに Cmd を使用してください。

ディスク上のファイルが変更されると、プレビューが再読み込みされ、表示位置が保持されます。ソース管理ビューから変更された PDF を開くと、2 つのバージョンが並べて表示されます。

### 統合ブラウザのタブの複製

[統合ブラウザ](https://code.visualstudio.com/docs/debugtest/integrated-browser)のタブを右クリックし、**タブの複製**を選択すると、同じページをその隣の新しいタブで開くことができます。

### Wayland 環境でのキーボードショートカットがキーボードレイアウトに一致するようになりました

**設定**: keyboard.waylandKeymap VS Code で開く VS Code Insiders で開く

Linux の Wayland セッションにおいて、キーボードレイアウトが US レイアウトでない場合、キーボードショートカットが誤ったコマンドを実行することがありました。 VS Code は XWayland からレイアウト情報を取得していましたが、XWayland はしばしば US レイアウト、あるいは以前に使用したレイアウトを報告していました。たとえば、フランス語の AZERTY レイアウトでは、Ctrl+Z で元に戻す代わりにエディタが閉じられ、Programmer Dvorak では、**ターミナルの切り替え** ショートカットで画面が拡大されてしまいました。

今回のリリースでは、VS Code は Wayland コンポジターからレイアウト情報を取得するようになりました。ショートカットは割り当てられたコマンドを正しく実行し、メニューや「キーボードショートカット」エディタには、現在のレイアウトの文字でショートカットが表示されます。 VS Code の実行中に、たとえばフランス語からドイツ語へとキーボードレイアウトを変更した場合でも、再起動することなくショートカットは新しいレイアウトに従います。VS Code が [キーボードレイアウト](https://code.visualstudio.com/docs/configure/keybindings#_keyboard-layouts) をどのように扱うかについては、こちらをご覧ください。

これは、キーマップに 1 つのレイアウトのみが含まれている場合に適用されます。`us,ru` のように複数のレイアウトを含むキーマップは、従来通り XWayland から読み込まれます。GNOME では、システム言語のレイアウトがキーマップに追加されるため、GNOME 環境では、レイアウトがシステム言語と一致する場合（例：両方ともドイツ語の場合）にこの動作が適用されます。

XWaylandからレイアウトを読み取るようにするには、keyboard.waylandKeymap Open in VS Code Open in VS Code Insiders を `false` に設定し、VS Code を再起動してください。VS Code はこの設定を起動時に読み込むため、ウィンドウの再読み込みだけでは不十分です。

* * *

## 非推奨の機能と設定

### このリリースでの新たな非推奨項目

なし

### 今後非推奨となる項目

-   [Local ハーネスは非推奨](https://code.visualstudio.com/updates/v1_146#_copilot-harness-and-deprecation-of-the-local-harness) となっており、2027年2月に削除される予定です。

* * *

## 謝辞

`vscode` への貢献者：

-   [@jimmylewis (Jimmy Lewis)](https://github.com/jimmylewis): 拡張機能に対するマーケットプレイス固有の非推奨処理のサポート [PR #346881](https://github.com/microsoft/vscode/pull/346881)
-   [@wasim-builds (MOHAMMED WASIM KHAN)](https://github.com/wasim-builds): fix(terminal): マルチフォルダワークスペースでターミナルを作成する際、期限切れの ServicesAccessor が発生しないように修正 [PR #350912](https://github.com/microsoft/vscode/pull/350912)
-   [@rparth07 (Parth Raiyani)](https://github.com/rparth07): 新機能: タブの複製機能のサポートを追加 [PR #340912](https://github.com/microsoft/vscode/pull/340912)

### 課題管理

課題管理への貢献：

-   [@gjsjohnmurray (John Murray)](https://github.com/gjsjohnmurray)
-   [@RedCMD (RedCMD)](https://github.com/RedCMD)
-   [@IllusionMH (Andrii Dieiev)](https://github.com/IllusionMH)
-   [@albertosantini (Alberto Santini)](https://github.com/albertosantini)

* * *

新機能が利用可能になり次第、すぐに試してくださる皆様に心より感謝いたします。ぜひ定期的にこのページをチェックして、新機能についてご確認ください。

> 過去の VS Code バージョンのリリースノートをご覧になりたい場合は、[code.visualstudio.com](https://code.visualstudio.com) の [更新情報](https://code.visualstudio.com/updates) をご覧ください。

[](# "ページトップへ")
