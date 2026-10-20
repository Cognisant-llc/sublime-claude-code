# Claude Code IDE for Sublime Text

[English](./README.md) | **日本語**

**Claude Code を 6 セッション並列で走らせても、「どこで何が変わったか」を見失わない。** [Claude Code](https://claude.com/product/claude-code) を Sublime Text 4 にネイティブ統合するプラグインです。**Recent Activity** ペインが各セッションの触ったファイルをプロジェクト → セッション → ファイルの順に一覧し、ワンクリックで開けます。加えて、エディタ内 diff レビュー（Accept/Reject）、選択範囲のリアルタイム共有、`@`-mention に対応。公式の VS Code / JetBrains 拡張と同じ WebSocket/MCP プロトコルを実装しています。

> **非公式のコミュニティプラグインです** — Anthropic とは無関係であり、承認を受けたものではありません。「Claude」および「Claude Code」は Anthropic, PBC の商標です。

![6 つの Claude Code セッションが 6 つのプロジェクトで文書を書き、Sublime Text の Recent Activity ペインにプロジェクト・セッション別にファイルが並んでいき、クリックで開く様子](docs/demo.gif)

**ステータス: 0.3.x・全機能が動作します** — コンテキスト共有付きの IDE サーバー、エディタ内 diff レビュー、複数セッション並列接続、Recent Activity ペインまで、実際の Claude Code クライアントに対して E2E 検証済み（[リリース一覧](https://github.com/Cognisant-llc/sublime-claude-code/releases)）。Package Control への掲載は申請中で、下記の手動インストールは今すぐ使えます。

## なぜ今 Sublime Text か

エージェントがコードの大半を書く時代に、エディタに求められるものは何か。私たちの答え:

- **一瞬で開いて軽い。** エージェントのセッション・ターミナル・ブラウザが RAM を食う中、コードを「読んで判断する」場所であるエディタは重くあるべきではない
- **自分で拡張できる。** Claude が Sublime プラグインを数分で書ける今、スクリプタブルな Python API は既製機能のマーケットプレイスに勝る。このプラグイン自体がその証明
- **AI を同梱しない、という選択。** AI ネイティブ IDE はエージェントとエディタを密結合にする。Claude Code はエディタ非依存 — 足りなかったのは Sublime と「会話する」薄いプロトコル層だけ

この思想の詳しい構造論: **[エディタを替えるな、エージェントを繋げ（日本語・Cognisant Insights）](https://cognisant.io/insights/editor-agent-decoupling)** ／ EN: [Don't Switch Your Editor — Connect the Agent](docs/dont-switch-your-editor.md)

## できること

Claude Code が接続すると（`/ide` または自動接続）:

- **エディタ内 diff レビュー** — Claude の編集提案を side-by-side diff で表示。Accept / Reject / 手直しして Accept
- **コンテキスト共有** — 現在の選択範囲、開いているタブ、ワークスペースフォルダ、未保存状態
- **`selection_changed` ストリーミング** — 今見ている場所を Claude が常に把握
- **`@`-mention** — 選択範囲をプロンプトへ送る
- **表示用 CLI** — `scripts/open_file.py <path>` でターミナルやエージェント自身からファイルをサイドペインに表示 —「Claude、成果物を見せて」のためのチャネル（FAQ 参照）
- **lock ファイル探索** — Sublime 内の Terminus からでも外部ターミナルからでも接続可能

## Recent Activity パネル

複数の Claude セッションをプロジェクト横断で並列に走らせると、「今どこで何が変わったか・どのセッションがやったか」が分からなくなります。このパネルはそれを一目で示します。直近に変更されたファイルを **プロジェクト → セッション → ファイル** の 3 階層・新しい順で、各ウィンドウのサイドバー隣に自動で開くペインに常駐表示し、クリック 1 回で開きます（テキスト・画像は Sublime、PDF / Office / 動画は OS 既定アプリ）。

既定では文書・メディアのみ（md, txt, html, pdf, xlsx/docx/pptx, csv, 画像, 動画, 音声）。コードの表示はパネルごとに切り替えられます。前回パネルを見てから変わったファイルには `*`、セッションの稼働状態は `●`（busy）/`○`（idle）、同じファイルへの連続更新は `×N` にまとめて表示します。

**プロジェクトの単位は「`claude` を開いたディレクトリ」**（そのセッションの作業ディレクトリ）です。ツール呼び出しがサブディレクトリへ `cd` してもプロジェクトは分裂せず、git worktree は親リポジトリに畳んで表示します。不要なプロジェクトはパネルから隠せます（隠したプロジェクトを復元するまで永続）。常に隠したいディレクトリは `activity_panel.hide_projects` に basename（例 `"demo"`）かフルパスで指定します。

- **何が変わったか**: 稼働中セッションの作業ディレクトリをファイルシステム監視（Windows `ReadDirectoryChangesW`、`node_modules` 等は除外）。シェルコマンドやスクリプト、手編集による変更も拾います
- **誰が変えたか**: Claude Code の hook が Edit/Write のパスと Bash の実行区間をセッション別に記録。`~/.claude/settings.json` に一度だけ登録します（macOS/Linux は `py -3` を `python3` に）:

```json
"hooks": {
  "PreToolUse":  [{ "matcher": "Bash",
                    "hooks": [{ "type": "command", "command": "py -3 \"<path-to-package>/scripts/activity_hook.py\"", "timeout": 5 }] }],
  "PostToolUse": [{ "matcher": "Bash|Edit|Write|MultiEdit|NotebookEdit",
                    "hooks": [{ "type": "command", "command": "py -3 \"<path-to-package>/scripts/activity_hook.py\"", "timeout": 5 }] }]
}
```

**操作**: シングルクリックでポインタ下のファイルを開きます（プロジェクト行は折り畳み）。このマウス操作は同梱設定で最初から有効です。すべての操作はコマンドパレットの *Claude Code IDE: Recent Activity — …* にあります: Open Panel / Quick List（画面を使いたくない時のあいまい検索一覧）/ Refresh / Toggle Code Files / Hide Project Under Caret / Show Hidden Projects / Edit Always-Hidden List / Window 1h・6h・24h・3 days・7 days。パネル内のショートカット（`Enter` 開く、`r` 再読込、`c` コード表示切替、`h` カーソル下のプロジェクトを隠す、`Shift+H` 隠したプロジェクトを全復元、`1`〜`5` 期間）と、どこからでもパネルを開く `Ctrl+Alt+A` は「提案」であり既定では無効です。`Example.sublime-keymap` からユーザーキーマップ（Preferences › Package Settings › Claude Code IDE › Key Bindings）へコピーして有効化してください（Package Control の方針: パッケージはキーを提案するだけで占有しない）。

**設定**は `activity_panel` ブロック: `auto_open`、`group` と `min_width_chars`（ペインの位置と幅）、`window_hours`、`show_code`、`scope`（`"all"` = 稼働中セッション全部のプロジェクト／`"window"` = このウィンドウのフォルダ配下のみ）、`hide_projects`、`prune`（一覧にも監視にも含めないディレクトリ名）、`keep_days`、`fit_to_view`。`fit_to_view`（既定 on）ではツリーをペインの高さに合わせます: 全プロジェクトの行を必ず残し、どのセッションも最新 1 件を出してから 2 件目に進み、行が足りなければ古いプロジェクトから 1 行に畳みます（`▷`。クリックで「フォーカス」`◆` になり、そのプロジェクトだけ `max_files_per_session` まで展開、他は残りを分け合う）。ログは `~/.claude/logs/file-activity*.jsonl` の 2 本で、30 分ごとに圧縮し、年齢（`keep_days`・既定 7 日）と件数の両方で上限を掛けます。ファイル監視側のログには文書・メディアの記録だけを残します。1 プロジェクトで 10 秒に 100 件を超える変更（`git checkout` や rebase がツリーを書き換えた時）はセッションの作業ではなく「嵐」として捨て、件数はパネル先頭に `⚡` で出します。ファイル監視は現状 Windows のみ（他 OS では hook 記録のみ表示）。

### セッション別タブ（0.3.8）

Claude セッションが開いた・書いたタブにはそのセッションが記録され、ブラウザのタブグループのように**色で見分けて、まとめて扱える**ようになります。

- **色付きタブ**: タブを開いているセッションごとに 8 色（等間隔の鮮やかな色。`session_tabs.palette: "scheme"` でお使いのスキームのパレット色）を割り当て、そのセッションのタブを同じ色で塗ります（非選択時は薄く）。Sublime はタブを「そのタブ自身のカラースキームの背景色」で塗るため、プラグインが hidden スキーム 8 本（お使いのスキーム＋色付き背景）を `Packages/User/Claude Code IDE Sessions/` に書き出してセッションごとに割り当てます。そのタブのエディタ背景も同じ色味になります（強さは `session_tabs.tint`）。非選択タブに色を出すテーマ規則を Default / Default Dark / Adaptive 用に同梱。
- **セッション名の表示**: タブバーに文字は出せないので、色＋左パネルの行（セッション名・同色の下線）で。

- **同じセッションのタブを隣接させる**: セッション経由で開いたタブ（Recent Activity のクリック・`openFile`・`scripts/open_file.py`・そのセッションが書いたファイル）は、同セッションのタブの隣に置かれます。手でドラッグしたタブは以後動かしません。*Session Tabs — Regroup All Tabs by Session* でペイン全体を並べ直せます。
- **パネル**: セッション行に同色の下線と `① ⧉3`（バッジ・開いているタブ数）・`⊟2`（折りたたみ中のタブ数）を表示。行をクリックするとそのセッションの最新タブへ移動（折りたたみ中なら一括で開き直し）。
- **セッションメニュー**: タブ（またはパネルのセッション行）を右クリック → *Session Tabs*: 最新タブへ移動／タブのパスを一括コピー／ペインの先頭・末尾へまとめて移動／折りたたみ（閉じてウィンドウに記憶・行から開き直し）／一括で閉じる（未保存タブは残す）。コマンドパレットからは「アクティブなタブのセッション」に対して同じ操作ができます。

`scripts/open_file.py` は `$CLAUDE_CODE_SESSION_ID` を自動で付けます（`--session <id>` で上書き）。設定: `session_tabs.colors`・`palette`・`tint`・`badges`・`group`。

### 開くだけで使う（パネル・色なし）

Claude にファイルを開いて差分を見せてもらうだけなら、*Preferences › Package Settings › Claude Code IDE › Settings* で残りを切れます:

```json
{
	"activity_panel": { "enabled": false },
	"session_tabs": { "colors": false }
}
```

この時は監視も定期確認も動きません。前回のセッションから戻ったパネルは起動時に閉じ（パネルだけがいた左の列もたたむ）、セッションのタブの色も外れます。activity フックは登録しないでください（パネルにしか使いません）。

## インストール（手動 — Package Control 掲載は申請中）

1. このリポジトリを任意の場所に clone
2. Sublime の `Packages` に `Claude Code IDE` という名前でリンク（import は相対なのでどんな名前でも動きますが、Package Control インストールと同名にすると Preferences メニューのリンクが正しく解決します）:
   - **Windows**: `mklink /J "%APPDATA%\Sublime Text\Packages\Claude Code IDE" "C:\path\to\repo"`
   - **macOS**: `ln -s /path/to/repo "$HOME/Library/Application Support/Sublime Text/Packages/Claude Code IDE"`
   - **Linux**: `ln -s /path/to/repo "$HOME/.config/sublime-text/Packages/Claude Code IDE"`
3. Sublime Text を再起動。ステータスバーに `Claude ○:<port>` が出れば待受中で、各ウィンドウに Recent Activity ペインが開きます
4. 任意のターミナルで `claude` を起動し、`/ide` で **Sublime Text** を選択
5. 任意: [Recent Activity パネル](#recent-activity-パネル) の hook を登録すると、ペインが「どのセッションが変えたか」を表示できます

## 開発

プロトコルコア（`claudeide/`)は依存ゼロの純 Python 3.8 で、`sublime` を一切 import しないため Sublime の外で単体テストできます:

```bash
uv venv --python 3.8
uv pip install pytest
uv run pytest
```

Sublime 連携層は `adapters/sublime_bridge.py` + `plugin_main.py`。プロトコル実装の知見・Windows の罠は [docs/dev-notes.md](./docs/dev-notes.md) に記録しています。

## プロトコル

Claude Code の IDE 統合プロトコル（WebSocket + [MCP](https://modelcontextprotocol.io) 2025-03-26）を実装: `~/.claude/ide/<port>.lock` の lock ファイル、localhost 限定 WebSocket（`x-claude-code-ide-authorization` 認証）、標準ツールセット（`openFile`, `openDiff`, `getCurrentSelection`, `getOpenEditors`, …）。

プロトコルリファレンス: [coder/claudecode.nvim PROTOCOL.md](https://github.com/coder/claudecode.nvim/blob/main/PROTOCOL.md) — ドキュメント化してくれた同プロジェクトに感謝します。

## FAQ

### Claude Code は Sublime Text で使えますか？

使えます — このプラグインで。Claude Code に Sublime Text の組み込みサポートはありません（公式拡張は VS Code と JetBrains のみ）が、IDE 統合は WebSocket/MCP のプロトコルとして実装されています。本プラグインはそのプロトコルを Sublime にネイティブ実装しているため、エディタ内 diff レビュー・選択範囲コンテキスト・`@`-mention が公式拡張と同じ仕組みで動きます。

### Anthropic 公式のプラグインですか？

いいえ。非公式のコミュニティプラグインで、Anthropic とは無関係・未承認です。プロトコルは [claudecode.nvim](https://github.com/coder/claudecode.nvim/blob/main/PROTOCOL.md) プロジェクトがドキュメント化したものに準拠しています。

### どうやって接続しますか？

2通りあります:

1. **手動**: 任意のターミナルで `claude` を起動し、`/ide` で **Sublime Text** を選択
2. **自動接続**: プラグイン設定で固定 `"port"` を指定し、マシン全体の環境変数に `CLAUDE_CODE_SSE_PORT=<port>` と `ENABLE_IDE_INTEGRATION=true` を登録。以後、新しく起動した `claude` セッションはどのターミナルからでも（Sublime 内の Terminus 含む）起動 約2秒で自動接続します

### Claude がファイルを編集すると何が起きますか？

編集提案が Sublime 内に side-by-side diff タブとして開きます。提案ペインの ✓/✗ ボタン（コマンドパレットからも可。キーバインドは `Example.sublime-keymap` にコピペ用の見本を同梱）で Accept / Reject、または提案を手直ししてから Accept。あなたが判断するまで Claude は待機し、既定の権限設定ではレビューなしにディスクへ書き込まれることはありません。レビュー中は既定でウィンドウが 2 列になります。`diff_layout` を `"split"` にすると、そのファイルのあるペインだけを左右に割ります。最後のレビューを閉じると、元のレイアウトと各タブの位置が戻ります（グリッドや複数行のレイアウトも）。

### Claude に成果物ファイルを開いて見せてもらえますか？

MCP 経由では不可能です — Claude Code がモデルに公開する ide サーバーのツールは `getDiagnostics`/`executeCode` の2つだけで、接続中でもモデルは `openFile` を呼べません。同梱の CLI がそのためのチャネルです。Claude Code と同じ lock 探索＋認証付き WebSocket 接続でプラグインの `openFile` を直接呼ぶため、サイドグループ配置や `--preview`（transient タブ・フォーカスを奪わない）もそのまま効きます。`/ide` を実行していないセッションからでも、任意のターミナルから使えます:

```bash
python scripts/open_file.py path/to/report.html            # 表示してフォーカス
python scripts/open_file.py path/to/notes.md --preview     # ちら見せ・フォーカス奪わず
```

あとはエージェントに教えるだけです（例: CLAUDE.md に「見せるべき成果物は `scripts/open_file.py` で開く」）— 成果物が作られるそばから Sublime に現れるようになります。

この CLI はインストールパッケージに含まれません（`scripts/` のうち同梱されるのは activity hook だけです）。clone した checkout から実行してください — 上記の手動インストール構成ならそのまま使えます。

### コードはどこかに送信されますか？

プラグイン自体は何もネットワークに送りません。`127.0.0.1`（localhost 限定・トークン認証）の WebSocket サーバーとして、同じマシン上の Claude Code プロセスと通信するだけです。Claude Code 自体が Anthropic に送る内容は、IDE 統合なしで使う場合と同じで Claude Code 側の管理下にあります。

### 複数の Claude Code セッションを同時に使えますか？

使えます。サーバーは同時接続に対応しており、複数の claude セッション（プロジェクト別・タスク別など）が同じ Sublime に並列アタッチできます。各セッションの diff レビューは独立して管理され、Recent Activity ペインにはどのセッションがどのファイルを変えたかが出ます。

### 対応プラットフォームは？

プロトコルコアは依存ゼロの Python 3.8（Sublime Text 4 のプラグインホスト。build 4213 以降は Python 3.14 で動き、こちらも検証済み）。Windows で開発・E2E 検証済み。macOS / Linux も同一コードパスで動作する想定です — 動作報告・issue 歓迎。

**Windows で WinGet から入れた場合:** WinGet の `SublimeHQ.SublimeText.4` は*ポータブル版*の zip です。本体のフォルダから起動すると exe の隣の空の `Data` を設定に使い（`%APPDATA%\Sublime Text` を見ない）、`PATH` の `subl` は `WinGet\Links` の symlink で、そこから起動した Sublime は同梱のパッケージを見つけられません（Default のテーマ・メニューもプラグインの実行役も無く、プラグインが動かない）。公式のインストーラーをおすすめします。WinGet のまま使うなら、`Data` フォルダの名前を変え、`WinGet\Links` の symlink の代わりにパッケージのフォルダ自体を `PATH` に置き、更新で `Data` が戻らないようパッケージを固定してください（`winget pin add --id SublimeHQ.SublimeText.4 --blocking`）。

### AI ネイティブ IDE ではなく Sublime を使い続ける理由は？

エージェントはエディタの中に住む必要がないからです。Claude Code はターミナルで動き、エディタの仕事は「エージェントの提案を読み、判断し、時々手直しする」こと — Sublime が一瞬で、RAM 100–300 MB でこなす仕事です。疎結合ならエージェントとエディタを独立に更新でき、抱き合わせのサブスクもロックインもありません。

## 開発元

[Cognisant合同会社](https://cognisant.io)（Cognisant LLC）が開発・保守しています — AI エージェントを、チームがいま使っているツールへ接続する取り組みの一環です。関連する考察: [Cognisant Insights](https://cognisant.io/insights)

## ライセンス

MIT
