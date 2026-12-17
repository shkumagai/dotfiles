# backend: claude-code

SKILL.md の操作を、Claude Code デスクトップアプリ（Code タブ）のセッション機能でどう行うか。
端末の TUI ツールは使わない。conductor はデスクトップアプリのセッションで、委任先のセッションもアプリのセッションとして作る。操作はコマンドではなく、アプリの MCP ツール（`mcp__ccd_session__*`、`mcp__ccd_session_mgmt__*`）と `SendMessage`・`ListAgents` で行う。

- 2026-12-15 の時点で、実際に動かして確かめたのは「確認済み」と書いたものだけ。ほかはツールの説明から読んだもので、「未確認」と書く。
- 未確認の操作は、初めて使うときに確かめ、結果をここに書き足す。

## 用語の対応

| SKILL.md の用語 | Claude Code デスクトップアプリ |
|---|---|
| まとまり | 無い（未確認: linked のセッションが、サイドバーで起動元の下にまとまって見えるか）。まとまりの操作は何もしない（下の「まとまりの操作」） |
| 作業場所 | アプリのセッション（サイドバーの 1 行） |
| 作業場所の識別子 | `sessionId`（`local_…`）。`start_session` の結果、`list_sessions` で取る |
| 表示名 | セッションのタイトル（`title`） |
| 起動先 | 無い。作業場所を作ると、同時にエージェントも起動する（下の「作業場所を作る」） |
| エージェント（ツールの種類） | 選べない。いつも claude（Claude Code） |
| 委任先のセッション（orchestrator、worker） | アプリのセッション。このセッションから `start_session` で作ったものは「linked」になる |
| セッション名 | `start_session` の `name`（`[a-z0-9-]`、24 文字まで）。linked のセッションどうしでだけ名前で呼べる。それ以外は `sessionId` で名指しする |
| 状態「作業中」 | `list_sessions` の `state` が `working` |
| 状態「終わった・入力待ち」 | `state` が `idle` か `unread` |
| 状態「確認待ち」 | `state` が `needs_input`（許可の確認か質問が、ユーザーの答えを待っている） |
| （herdr に無い状態） | `state` が `failed`（起動やターンが失敗した）。報告に書いて止まる |

## 困ったときの参照

- 各ツールの説明（ToolSearch の `select:<ツール名>` で読み込むと出る）。
- アプリのシステムプロンプトの「Starting other sessions」。セッションを作ってよい場面と、`initiation` の決まりがある。

## まとめ（2026-12-15 の試験から）

- 起動、送信、知らせを受けて待つ、会話を読む、改名、閉じる、はアプリのツールでできる。herdr のような、起動を待つ、入力欄に残る、といったはまり方は無い。
- ただし、セッションを作れるのは、そのセッションのターンが「ユーザー自身の言葉」か「最初の指示書」で始まったときだけ。メッセージや許可を伝えるターンで始まったときは作れない（下の 3. と 4.）。
- そのため、この backend では、orchestrator を長く生かして続きの依頼を送る使い方ができない。orchestrator は「1 つの指示書で起動し、その最初のターンで worker を作り、終わったら閉じる」使い捨てにする。テーマの続きは、テーマのメモを読ませて新しい orchestrator を起動する。
- エージェント定義（`--agent`）は使えない（下の 1.）。
- advisor のモデル（`fixed_agents.advisor.model`）は、起動のときには指定できない。起動したあとに `set_session_model` で切り替える（下の 2. と「モデルを切り替える」）。

## この skill の手順と合わないところ（先に読む）

herdr と違い、アプリが決まりを持っている。この skill の手順（conductor.md、orchestrator.md、delegation.md）をそのまま当てはめると、次のところでぶつかる。

1. **エージェント定義（`--agent`）を渡せない**（未確認）
   - `start_session` に、claude の引数を渡す欄が無い。orchestrator と固定のセッション（tracker、wiki、advisor）を、`--agent <definition>` で起動できない。
   - 代わりに、最初のプロンプトで「`~/.claude/agents/<definition>.md` を読んで、そのとおりに振る舞う」と書く。ただし、frontmatter の `disallowedTools`（Agent、AskUserQuestion、書き込み先以外の MCP ツール）は効かない。本文の決まりだけが守りになる。
2. **起動のときのモデルは、自分と同じか安いものしか選べない**（確認済み、2026-12-15）
   - `start_session` の `model` は「same family or cheaper」で、高いものは無視される。試験で `claude-fable-5-2` を指定したら（カードの提案から始めた）、起動したセッションのモデルは conductor と同じ `claude-opus-5-5` になった。advisor の `fixed_agents.advisor.model` は、起動のときには効かない。
   - 起動したあとなら、`set_session_model` で高いモデルにも切り替えられる（確認済み、2026-12-15）。Opus 5.5 の conductor から、起動したセッションを `claude-fable-5-2` に切り替え、次のターンの応答が Fable だった。手順は下の「モデルを切り替える」。
3. **別のセッションのメッセージで始まったターンでは、セッションを作れない**（一部確認済み）
   - アプリの決まり: 別のセッションのメッセージや自動のイベントで始まったターンでは、`start_session` が拒否され、提案（カード）しかできない。
   - 起動のときの最初のプロンプト（指示書）で始まったターンでは、作れた（確認済み、2026-12-15）。試験のセッションが、最初のターンで `user_asked` の `start_session` を呼んだら、確認も拒否もなく子のセッションが起動した。だから orchestrator は、最初の指示書のターンでは worker を作れる。
   - 2 回目からの指示書（conductor が `SendMessage` で送る）で始まったターンでは、作れなかった（確認済み、2026-12-15）。自動モードの判定に [Unsanctioned Communication] で止められた。止められた呼び出しをターンの最後にもう一度すれば、ユーザーに許可を聞く表示が出るが、許可したあとのターンは 4. のとおりアプリに拒否される見込み。
   - だから、生かしておいた orchestrator に続きの依頼を送っても、orchestrator は worker を作れない。続きの依頼は、そのつど新しい orchestrator を起動して最初の指示書で渡すか、orchestrator が worker の指示書を書いて conductor に返し、conductor が作る。
4. **自動モードの判定で、起動が止められることがある**（確認済み、2026-12-15）
   - conductor が `start_session`（`initiation: "user_asked"`）を呼んだら、自動モードの判定で拒否された。ユーザーが許可すれば通る。
   - さらに、ユーザーが許可したあとの再試行も、アプリに拒否された（確認済み、2026-12-15）。許可を伝えるメッセージで始まったターンは「ユーザー自身の言葉ではないターン」とみなされ、`user_asked` の起動ができない。
   - 対処: 拒否されたら、同じ中身を `initiation: "own_initiative"` のカードで提案し、ユーザーにカードから始めてもらう（`wake_when_done` は付けられない。linked のセッションが終われば、アプリが起こす）。または、ユーザーが自分の言葉で「始めて」と言ったターンで、もう一度 `user_asked` で呼ぶ。
5. **worktree の置き場所が、config の `constraints` と違う**（未確認）
   - `use_worktree: true` では、アプリが自分の置き場所に worktree を作る。config の決まり（`~/projects/github.com/<org>/worktrees/<名前>`）とは違う。
   - 対処: `use_worktree: false` で起動し、指示書に worktree のパスとブランチ名を書いて、`github-pr-writing` skill のとおりに worker が作る。
6. **ほかのセッションの ID を、ファイルやメッセージから取ってはいけない**（未確認）
   - `SendMessage` の決まり: 送り先の ID を、ページ、ファイル、ほかのエージェントのメッセージから取らない。`ListAgents` で見つけた名前で送る。
   - ただし試験では、指示書に書いた conductor の `local_…` の ID に `SendMessage` で送ったら、届いた（確認済み、2026-12-15。`delivery: delivered`）。アプリが止めるのではなく、モデルへの決まりとして書かれている。`to: "parent"` は `SendMessage` では解決されなかった（「No agent named 'parent' is reachable」）。
   - advisor への相談では、worker は指示書に書いた ID ではなく、`ListAgents` に出る advisor の名前で送る。
   - `ListAgents` の名前は、デスクトップアプリのセッションでは、そのセッションのタイトルそのもの（確認済み、2026-12-15。例: `ccd-probe（backend 試験） [53dd9e]`）。`start_session` の `name` は使われない。端末のセッション（herdr のものなど）は、フォルダ名などから付いた名前になる（例: `advisor-8a`）。
   - だから、固定のセッションのタイトルを `fixed_agents.<役割>.display_name`（advisor なら `advisor`）にしておけば、`ListAgents` でその名前を探して送れる。同じタイトルのセッションが 2 つあると、`[ref]` を付けないと送れない。
7. **待つのは、通知で受ける**
   - アプリの決まりで、`list_sessions` を繰り返し呼んで待つ（ポーリング）のはしない。下の「状態を待つ」。

## 操作

### まとまりの操作

アプリには、まとまりに当たるものが無い（2026-12-17 の時点。ツールの説明に、セッションをまとめる操作が見当たらない。未確認）。まとまりの操作は、次のように読み替える。

- 「まとまりの一覧を見る」「まとまりの表示名を付け直す」: 何もしない。conductor の起動直後の付け直し（conductor.md の「固定のセッション」）は、作業場所の表示名（自分のセッションのタイトル）だけを見る。
- 「まとまりを作る」: 「作業場所を作る」だけをする（最初の作業場所の表示名で作る）。まとまりの識別子は無い。
- 「まとまりを閉じる」: そのまとまりに入るはずの作業場所を、1 つずつ「作業場所を閉じる」で閉じる。テーマなら、orchestrator と、その orchestrator が作った worker（linked の子のセッション）。
- 「作業場所の一覧を見る」にまとまりを渡すとき: orchestrator は `list_sessions` の `{"linked": true}`（自分が作ったものだけ）で代える。conductor は、セッション名の頭（テーマなら `<theme>-`）で見分ける。
- 表示名: まとまりで見分けられないので、作業場所の表示名（タイトル）にはセッション名を使う（例: worker は `<theme>-<task>`、orchestrator は `<orchestrator.display_prefix><theme>`）。固定のセッションは、今までどおり `fixed_agents.<役割>.display_name`（`ListAgents` で名前を探すため。上の 6.）。

### 作業場所の一覧を見る

- コマンド: `mcp__ccd_session_mgmt__list_sessions`。自分が作ったものだけなら `{"linked": true}`。
- 識別子の取り方: 各行の `sessionId`、`title`、linked なら `name` と `startedBy`。
- 自分の作業場所: `mcp__ccd_session_mgmt__get_session` に `"self"` を渡す（確認済み。`sessionId`、`title`、`model`、`permissionMode`、`cwd` が返る）。
- はまりやすい点: `list_sessions` は自分自身を含まない。端末やクラウドのセッションは出ないことがある。

### 作業場所の表示名を付け直す

- コマンド: `mcp__ccd_session_mgmt__set_session_title`（`session_id` に `"self"` か `sessionId`）。
- エージェントが付けたタイトルは、確認なしで変わった（確認済み、2026-12-15。メッセージで始まったターンからでも通った）。ユーザーが自分で付けたタイトルは、変える前にユーザーへの確認が出る（未確認）。
- タイトルは `ListAgents` の名前にもなる（上の 6.）。
- herdr のように、前の作業場所の表示名が残る問題は無い見込み。起動した直後の付け直しは要らないかもしれない（未確認）。

### 作業場所を作る ＋ エージェントを起動する

アプリでは、この 2 つが 1 回の `mcp__ccd_session__start_session` になる。

- 入力:
  - `initiation`: `"user_asked"`（ユーザーが委任を頼んだ依頼）
  - `context`: `"fresh"`
  - `title`: 表示名
  - `name`: セッション名（`[a-z0-9-]`、24 文字まで）
  - `prompt`: 「指示書 <brief の絶対パス> を読んで、そのとおりに作業してください。終わったら報告を <report の絶対パス> に書いてください。」
  - `background`: 80 文字以上。背景（指示書の「背景」の要約）
  - `use_worktree`: `false`（上の 5.）
  - `cwd`: 作業ディレクトリが conductor と違うとき（advisor の `consult_dir` など）
  - `permission_mode`: 省略（conductor と同じ）
  - `wake_when_done`: `true`
- 識別子の取り方: 結果の文に `session_id: local_…` と `name: …` がある（確認済み、2026-12-15。「Started session "…" (session_id: local_…, name: …)」の形）。
  - カードから始めたときは、`name` が指定どおりにならなかった（`ccd-probe` を指定して、`ccd-probe-backend` になった。確認済み）。名前ではなく `sessionId` で名指しする。
- 待ち方: 結果が返れば始まっている（確認済み）。herdr のような、入力を受け付けられるまでの待ちは要らない。
- 起動したセッションは、自動モードのまま、許可の確認なしに次のことができた（確認済み、2026-12-15）。
  - スクラッチパッド（conductor の作業ディレクトリの外）への報告の書き込み
  - `~/.claude/agents/*.md` の読み取り
  - 子のセッションの起動
  - 親への `SendMessage`
- `get_session` の `self` に `agent` の欄は無い（確認済み）。エージェント定義で起動したかを、アプリの側から見分ける方法は無い。
- orchestrator と固定のセッション: `prompt` の頭に「`~/.claude/agents/<definition>.md` を読み、そのとおりに振る舞ってください。」を足す（上の 1.）。
- advisor: 起動したあとに、下の「モデルを切り替える」で `fixed_agents.advisor.model` に切り替える（上の 2.）。
- はまりやすい点: 上の 3. と 4.。初めてのフォルダでは、フォルダを信頼するかの確認が出ることがある（未確認）。

### モデルを切り替える（herdr に無いもの）

起動のときに指定できないモデル（自分より高いもの）を使うときに、起動したあとで切り替える。今は advisor（`fixed_agents.advisor.model`）で使う。

- コマンド: `mcp__ccd_session_mgmt__set_session_model`
  - `session_id`: 切り替えるセッションの `sessionId`（`start_session` の結果か `list_sessions` で取る）
  - `session`: `get_session` か `list_sessions` の `label` をそのまま。自動モードの判定が、どのセッションかを見分けるのに使う
  - `model`: アプリのモデルの選択肢にある ID（例: `claude-fable-5-2`）。選択肢に無いと、結果に選択肢の一覧が返る
- 効く時機: 次のターンから。今のターンは、今のモデルのまま終わる。起動したときの最初のターン（指示書や定義を読むターン）は、conductor と同じか安いモデルで動く。
- 確かめ方: `get_session` の `model` が変わったかを見る。実際の応答のモデルは、そのセッションの記録（`~/.claude/projects/` の下の .jsonl）の、応答ごとの `"model"` で見られる。
- 確認済み（2026-12-15）: auto モードの conductor（`claude-opus-5-5`）から、自分が起動した idle のセッションを `claude-fable-5-2` に切り替えた。ユーザーへの確認は出ず、すぐ通った（結果の文は「will use "claude-fable-5-2" from its next turn on.」）。`get_session` の `model` はすぐ `claude-fable-5-2` になり、次のターンの応答も `claude-fable-5-2` だった。
- はまりやすい点:
  - ツールの説明では、高いモデルへの切り替えや、自分が起動していないセッションの切り替えは、ユーザーへの確認が出る。auto モードでは聞かずに決めることがある（今回はこれで通った）。auto 以外のモードでの確認の出方は未確認。
  - 確認が出るかもしれないので、ユーザーが頼んだとき（advisor の起動を頼まれたときなど）にだけ切り替える。
  - 自分（`"self"`）のモデルを変えるときは、どのモデルでも、auto モードでもユーザーへの確認が出る（ツールの説明。未確認）。
  - これはプロンプトの送信ではないので、conductor が advisor を切り替えてよい（advisor にプロンプトを送らない決まりには触れない）。

### セッションの一覧を見る

- コマンド: `mcp__ccd_session_mgmt__list_sessions`（`state` を見る）。`ListAgents` でも、名前と idle・busy が見られる（確認済み）。
- はまりやすい点: `ListAgents` の名前（例: `work-4c`、`advisor-8a`）は、アプリがフォルダ名などから付けたもの。herdr のエージェント名とは別（確認済み、2026-12-15）。

### プロンプトを送る

- コマンド: `SendMessage`（`to` に `local_…` の sessionId か `ListAgents` の名前）。古い `mcp__ccd_session_mgmt__send_message` も使える。
- 確かめ方: 結果の `delivery` が `delivered`（始まった）、`queued`（今のターンのあとに始まる）、`unconfirmed`（まだだが始まるかもしれない。送り直さない）。
- `/clear`: メッセージでは送らない（届いた文が、コマンドとして扱われるかは未確認）。`mcp__ccd_session_mgmt__clear_session` を使う。使えるのは、自分が作った、idle のセッションだけ。
  - 自動モードの判定に [Destructive or Unwanted Actions] で止められた（確認済み、2026-12-15。メッセージで始まったターンから）。文脈が長くなった orchestrator は、clear するより、メモを最新にしてから閉じ、新しく起動するほうが確か。
- はまりやすい点（未確認）: 権限のモードが違うセッションには、メッセージがユーザーの承認待ちになる。作業中のセッションに送ると `queued` になる（herdr の「未確認」が解ける）。

### 出力を読む

- コマンド: `mcp__ccd_session_mgmt__list_events`（`session_id`、`limit`）。画面ではなく、会話の記録（ユーザーとアシスタントの発言、ツールの呼び出し）が返る。
- 確認済み（2026-12-15）。conductor から、試験の子のセッションの会話を読めた。最初の指示は「Background（…）」「Task:（…）」の形に組み立てられて届いていた。
- 確認待ちの中身も、ここで見る（未確認）。

### 共有のメモのフォルダ（herdr に無いもの）

- アプリは、linked のセッションの組ごと（起動元ごと）に、共有のメモのフォルダ `~/Library/Application Support/Claude/side-session-notes/<起動元の sessionId>` を、起動したセッションに知らせる（確認済み、2026-12-15。子のセッションの最初の指示に書いてあった）。
- 指示書と報告はスクラッチパッドに置く決まりのままにする。このフォルダを使うかは、まだ決めていない。

### 状態を待つ

- 自分が作ったセッション: `start_session` に `wake_when_done: true` を渡しておくと、そのセッションのターンが終わり、自分が idle のときに、アプリが `<side-sessions-event>` で自分を起こす。起こされたら、報告ファイルがあるかを見る。
- 自分が作っていないセッション（以前からある固定のセッションなど）: `SendMessage` に `notify_when_idle: true` を付けると、次に idle になったときに 1 回だけ通知が来る（同じマシンのセッションだけ）。
- 報告ファイルが無いまま起こされたら（orchestrator が worker を待つ間、など）: `list_sessions` で状態を見て、`working` ならもう一度通知を待つ。`needs_input` なら確認待ち。`list_events` で中身を見て、ユーザーに伝える。
- はまりやすい点: Bash のループで待たない。`list_sessions` を繰り返して待たない（アプリの決まり）。

### 作業場所を閉じる

- コマンド: `mcp__ccd_session_mgmt__archive_session`。
- 自動モードでは、確認なしで通った（確認済み、2026-12-15。自分が起動した子のセッションを、メッセージで始まったターンから閉じた）。
- はまりやすい点: 作業中のセッション、ピン留めしたもの、画面に開いているものは閉じられない（未確認）。閉じたあとも、アーカイブの一覧から戻せる。

### git の worktree を用意する（任意）

- `start_session` の `use_worktree: true` で作れる。ただし、置き場所が config の決まりと違う（上の 5.）。使わずに、指示書に worktree のパスとブランチ名を書く。

### advisor に相談する（orchestrator と worker）

`advisor-consult.md` の「相談の形」の手順 3〜4 を、Claude Code デスクトップで行う。待つ上限は、待ち始め（1. で控えた秒）から、落ち着くのを待つ分と答えを待つ分を合わせて 20 分。この節の手順は、まだデスクトップで試していない（未確認）。

1. 生きているか: `ListAgents` で advisor を探す（名前の見分け方は未確認。上の 6.）。一覧に無ければ、送らずに報告に書いて止まる（起動は conductor の役目）。
   - 一覧にあれば、2. の前に、待ち始めの時刻（秒）を Bash で出して控える。Bash の呼び出しをまたぐと変数は消えるので、出た数字を 2. と 5. に書き入れる。
     ```sh
     date +%s
     ```
2. 落ち着くのを待つ: 1. の行が idle なら、待たずに 3. へ。busy なら、次の 2 つを置いて、早い方で起きる。
   - `SendMessage`（`to` に `ListAgents` の名前、`message` は省く、`notify_when_idle: true`）。次に idle になったときに、1 回だけ通知が来る。`notify_when_idle` には待つ時間を決める欄が無いので、上限は次のタイマーで切る。
   - 締め切りまでのタイマー。Bash の `run_in_background` で動かし、終わったら通知で起きる。
     ```sh
     end=$((<待ち始めの秒> + 1200)); now=$(date +%s); [ "$now" -lt "$end" ] && sleep $((end - now)); echo "締め切り"
     ```
   - 起きたら（どちらの通知でも）、`ListAgents` で advisor の状態を見直す。idle なら 3. へ。idle でなく、締め切り（待ち始めの秒 + 1200）に達していたら、送らずに報告に書いて止まる（advisor-consult.md の「落ち着かないまま待つ上限に達した」）。締め切り前に idle でない（通知のあとにまた busy になった、通知が「expired」だった）なら、もう一度 `notify_when_idle` を置いて待つ。`ListAgents` を繰り返し呼んで待たない。
   - 確認待ち（`needs_input`）は、`ListAgents` の idle・busy では見分けられない見込み（未確認）。`list_sessions` に advisor が出れば、その `state` で見る（未確認）。確認待ちなら、送らずに報告に書いて止まる。
   - 未確認: `notify_when_idle` の通知とタイマーの通知を併せたときの起こされ方（それぞれ別に起こされるか、まとめて届くか）、通知が「expired」になるまでの長さ。3. に進んだあとに残ったタイマーは、止めるか、起こされても無視する。
3. 送る: `SendMessage`（`to` に `ListAgents` の名前、`message` に「相談 <質問の絶対パス> を読んで、答えを <答えの絶対パス> に書いてください。」）。
4. 送ったあとの確かめ: `SendMessage` の結果の `delivery` を見る（上の「プロンプトを送る」）。
   - `delivered` か `queued` なら、届いた、とする。`unconfirmed` なら、送り直さずに 5. で待つ。
   - 結果か `[Cross-session delivery notice]` で、ユーザーの承認待ちになった、断られた、と分かったら、送れなかったとして報告に書いて止まる（権限のモードが違うと承認待ちになる見込み。上の「プロンプトを送る」）。
   - 未確認: advisor に送ったときの結果の中身（`delivery` の値、承認待ちや断られたときの文）。送ったあとに `ListAgents` の行が busy になるかで、作業が始まったと見てよいか。
   - 1 つの相談につき、送るのは 1 回だけ。続けて聞きたいことは、新しい質問のファイル（番号を 1 つ増やした `…-<NN+1>-ask.md`）にする。
5. 答えを待つ: 答えのファイルを、30 秒おきに見て、待ち始めから 20 分の締め切りで諦める（2.〜4. で待った分も入る）。Bash の `run_in_background` で動かし、終わったら通知で起きる。待っている間、ほかの作業を進めてよい。
   ```sh
   end=$((<待ち始めの秒> + 1200)); while [ "$(date +%s)" -lt "$end" ]; do [ -f <答えの絶対パス> ] && break; sleep 30; done; ls -l <答えの絶対パス> 2>/dev/null || echo "答えなし"
   ```
   - 「答えなし」なら、報告に書いて止まる。
   - このループは、答えのファイルを待つだけで、セッションの状態を繰り返し見るものではないので、上の「状態を待つ」の決まり（Bash のループで待たない）には触れない見込み（未確認）。
   - 未確認: デスクトップで、`run_in_background` の Bash が終わったときに通知で起こされるか。

## 試験の記録

2026-12-15 に、試験用のセッション（ccd-probe）で 2 回に分けて確かめた。上の「確認済み」は、この試験の結果。

- 終わったときの通知: linked のセッションがターンを終えると、`<side-sessions-event>` で conductor が起こされ、そのセッションの最後の報告の文が添えられる（確認済み）。`list_sessions` の `state` は、終わった直後が `unread`、作業中が `working` だった（確認済み）。
- 入れ子でも同じ: ccd-probe が起動した子のセッションがターンを終えると、ccd-probe が `<side-sessions-event>` で起こされた（確認済み）。orchestrator は、自分が起動した worker の終わりを、この通知で受けられる。
- 起動したあとのモデルの切り替え: 2026-12-15 19:03〜19:04 JST に、試験用のセッション（model-switch-probe）で確かめた（上の「モデルを切り替える」）。結果の詳細は `state/ccd-model-switch-test-result.md`。


## 試験で確かめること（まだ）

- 最初のプロンプトに「`~/.claude/agents/<definition>.md` を読んで、そのとおりに振る舞う」と書いたとき、定義どおりに動くか（上の 1.）。
- 作業中のセッションに `SendMessage` したときの `queued`。
- `needs_input`（確認待ち）になったときの見え方と、`list_events` での中身の読み方。
- auto 以外のモードで、高いモデルへの `set_session_model` を呼んだときの確認の出方。auto モードの判定が、いつも聞かずに通すか（試したのは 1 回だけ）。
- モデルを切り替えたあと、ツールを使う長いターンでも、全部の応答が切り替えたモデルのままか（試したのは、ツールを使わない応答 1 件だけ）。
