# backend: herdr

SKILL.md の操作を、herdr でどう行うか。SKILL.md の用語との対応と、操作ごとのコマンド、はまりやすい点をまとめる。

## 用語の対応

| SKILL.md の用語 | herdr |
|---|---|
| まとまり | workspace |
| まとまりの識別子 | `workspace_id`（例: `w7K`） |
| 作業場所 | tab |
| 作業場所の識別子 | `tab_id`（例: `w7K:t2`） |
| 表示名 | workspace の label（まとまり）、tab の label（作業場所） |
| 起動先 | tab の root pane の `pane_id`（例: `w7K:p2`） |
| 端末（作業場所の中を分けたもの） | pane。ふつうは 1 つの tab に 1 つ。ログやテストを横に置くときだけ `pane split` で分ける |
| エージェント（ツールの種類） | `agent start` の `--kind` の値（今は `claude`） |
| 委任先のセッション（orchestrator、worker） | herdr の agent（`agent list` の 1 行） |
| セッション名 | herdr のエージェント名（`agent start` に渡す名前。`[a-z][a-z0-9_-]{0,31}`）。Claude Code の `/rename` などで付けるセッション名とは別 |
| 状態「終わった・入力待ち」 | `done`、`idle` |
| 状態「確認待ち」 | `blocked` |
| まとまりの状態 | `workspace list` の `agent_status`。中の agent をまとめたもの（blocked が 1 つでもあれば `blocked`） |

herdr での置き方（SKILL.md の「用語と操作」にある、まとまりの 4 種類）:

| まとまり（workspace の label） | 中の作業場所（tab の label） | セッション名（agent の名前） |
|---|---|---|
| テーマ: `<orchestrator.display_prefix><theme>` | `orch`（orchestrator）、`<task>`（その orchestrator の worker） | `<orchestrator.display_prefix><theme>`、`<theme>-<task>` |
| `groups.tasks_display_name` | `<task>`（conductor が直接任せる worker） | `<task>` |
| `groups.fixed_display_name` | `fixed_agents.<役割>.display_name` | `fixed_agents.<役割>.name` |
| `self_display_name` | conductor 自身 | 無い。conductor は `agent start` で起動しないので、`agent list` の `name` は `null`（確認済み 2026-12-17 17:25 JST） |

- agent の名前は、herdr の中ですべての workspace を通して重ねられない（生きている agent の中で一意）。tab の label は、workspace ごとに重なってよい。

## conductor と orchestrator の両方が使う

- 下の操作は、conductor も orchestrator も使う。herdr は、どのセッションが作った workspace かを区別しない。
  - orchestrator は、自分の workspace（`$HERDR_WORKSPACE_ID`）の中の、自分が作った tab だけを操作する。`herdr workspace list` や `agent list` には、ほかのテーマや固定のセッションも出る。例外は advisor への相談（下の「advisor に相談する」の `agent list`、`agent wait`、`agent prompt`、`agent read`）。worker も同じ。
  - 固定のセッション（tracker、wiki）への `agent prompt` は、conductor だけが送る（conductor.md の「固定のセッション」）。orchestrator と worker が送るのは禁止。
  - 例外は advisor。advisor への `agent prompt` は、orchestrator と worker だけが送る（下の「advisor に相談する」）。conductor は送らない。
- フォーカスを動かさない。`workspace create`、`tab create`、`pane split` には必ず `--no-focus` を付ける。`workspace focus`、`tab focus`、`pane focus` を使わない。
- ほかのセッションの pane に `agent send-keys`・`pane send-keys` を送らない。確認待ち（`blocked`）の pane にフォーカスがあると、Enter 1 つで選ばれている「Yes」になる。
  - 2026-12-17 の試し（herdr 0.9.5）で、`--no-focus` で作った tab にフォーカスが移り、blocked にした確認が誰かに「Yes」で答えられた（答えたのが誰かと、フォーカスが移った理由は未確認）。blocked の作業場所があるときは、ユーザーに「その作業場所を開いたら、画面を読んでから答える」ことを伝える。
- 作業中（`working`）のセッションに `agent prompt` を送ったときに、どう扱われるか（入力欄に残るか、次の入力として順に渡るか）は未確認。送る前に `agent list` で状態を見て、`done` か `idle` のときに送る。

## 困ったときの参照

- herdr の操作で迷ったら、`herdr --skill` で公式の手順を読む。コマンドの書式は `herdr --help`、`herdr agent` などで確かめる。

## 操作

### 自分のまとまりと作業場所

herdr は、管理する pane の中で動くプロセスに、自分の居場所を環境変数で渡す（確認済み 2026-12-17 17:23 JST。`echo $HERDR_WORKSPACE_ID $HERDR_TAB_ID $HERDR_PANE_ID` → `w7M w7M:t1 w7M:p1`）。

```sh
echo "$HERDR_WORKSPACE_ID" "$HERDR_TAB_ID" "$HERDR_PANE_ID"
```

- 自分のまとまり・作業場所は、表示名ではなく、これで見分ける（表示名は重なることがある）。
- pane を別の workspace に移すと、pane の ID は変わるが、そのプロセスの環境変数は古いまま残る（確認済み 2026-12-18 07:05 JST。2 回移した後も、claude のプロセスの環境は最初の `HERDR_WORKSPACE_ID`・`HERDR_TAB_ID`・`HERDR_PANE_ID` のままだった）。移されたセッションの今の居場所は、`herdr agent get <自分のセッション名>` で取れる（同じ試しで、移すたびに新しい pane・tab・workspace が返った）。cas では pane を移さない。
  - 移せること自体は確認済み（2026-12-17 18:55 JST と 2026-12-18 07:05 JST の試し）。`--new-tab --workspace <ID> --label <表示名>`、`--tab <tab_id> --split right|down`、`--new-workspace --label <まとまりの表示名> --tab-label <作業場所の表示名>` の 3 つの形すべてで、agent の名前・セッション ID・terminal_id はそのまま、pane の ID は新しくなった（tab・workspace も、移した先のものになる）。元の tab・workspace が最後の pane を失うと、どの形でも閉じた（出力の `closed_tab_id`・`closed_workspace_id`）。`--new-tab` に `--tab-label` を渡すと usage が出て何もしない。

### まとまりの一覧を見る

```sh
herdr workspace list
# 1 つだけ見る
herdr workspace get <workspace_id>
```

- 各行の `workspace_id`、`label`、`agent_status`（中の agent をまとめた状態）、`tab_count`、`pane_count` を見る。
- workspace の `agent_status` は、中の agent を **blocked > done > working > idle** の順でまとめる（確認済み 2026-12-17・2026-12-18 の試し）。中に `done` が 1 つでもあると、ほかの agent が `working` でも workspace は `done` になる（2026-12-18 07:06 JST、`tasks` の workspace が done の tab と working の tab で `done`）。**workspace の `done` は「中に動いているセッションがない」という意味ではない**。中の様子は `tab list` か `agent list` で 1 つずつ見る。
- `done` は終わったがまだ見られていない状態、`idle` は見られた後の状態。CLI と API では、server の seen state で分ける。明示の focus コマンドで seen になり、`agent read`・`pane read` ではならない（`herdr --skill`。read で `done` のままなことは確認済み 2026-12-18 07:04 JST）。cas はフォーカスを動かさないので、cas の操作だけでは `done` は `idle` に戻らない。

### まとまりの表示名を付け直す

```sh
herdr workspace rename <workspace_id> <新しい表示名>
```

- 端末を再起動したあと、herdr が前の workspace を label ごと残すことがある。その中で conductor が起動すると、`fixed` や orchestrator の label が自分の workspace に付いたままになる。conductor.md の「固定のセッション」にある、起動した直後の表示名の確認は、これに備えたもの。自分の workspace は `$HERDR_WORKSPACE_ID` で見分ける。

### まとまりを作る

```sh
# まとまり（workspace）と、最初の作業場所（tab）が 1 つできる
herdr workspace create --cwd <作業ディレクトリ> --label <まとまりの表示名> --no-focus
#   まとまりの識別子:   .result.workspace.workspace_id
#   最初の作業場所:     .result.tab.tab_id（label は "1"）
#   起動先:             .result.root_pane.pane_id
# 最初の作業場所に表示名を付ける（テーマなら orch）
herdr tab rename <tab_id> <最初の作業場所の表示名>
```

- 確認済み（2026-12-17 の試し）: `workspace create` の出力に `workspace`・`tab`・`root_pane` があり、最初の tab の label は `1`。`tab rename` で `orch` にできた。
- ID は JSON の出力から取る。一覧の並び順や例から推測しない（`jq -r '.result.root_pane.pane_id'` など）。

### まとまりを閉じる

```sh
herdr workspace close <workspace_id>
```

- 中の tab、pane、agent（blocked のものも）と claude のプロセス、親のシェルまで、すべて終わる。確認は出ず、すぐ `{"type":"ok"}` が返る（確認済み 2026-12-17 18:56 JST。blocked と done の agent が 1 つの tab にいる workspace を閉じ、数秒後に `workspace list`・`agent list`・`ps` から消えていた）。
- 閉じる前に `herdr tab list --workspace <workspace_id>` で中を見る。`working`・`blocked` の tab があれば閉じない。workspace の `agent_status` が `done` でも、中に `working` の tab がいることがあるので、workspace の値だけで判断しない。
- linked の worktree の workspace があると `workspace_group_close_required` が返ることがある（`herdr --skill`）。そのときは `--group` を足さずに、ユーザーに伝える（cas では未確認）。
- 閉じてよいのは、conductor がユーザーに聞いたテーマのまとまりだけ。`fixed` と conductor のまとまりは閉じない。

### 作業場所の一覧を見る

```sh
# まとまりごと（作業場所ごとの状態つき）
herdr tab list --workspace <workspace_id>
# agent の名前 → pane_id、tab_id、workspace_id、agent_status
herdr agent list
# 全部を 1 回で（workspaces、tabs、panes、agents、layouts と、フォーカスの位置）
herdr api snapshot
```

- `tab list` の各行: `tab_id`、`label`、`agent_status`、`pane_count`、`focused`（確認済み 2026-12-17 の試し）。orchestrator は自分の workspace（`$HERDR_WORKSPACE_ID`）を渡して、配下の worker の様子を 1 回で見る。
- `pane list --workspace <workspace_id>` にも `tab_id` と `agent_status` が出るが、agent の名前は出ない。名前から引くなら `agent list` を使う。
- 1 つの tab を分けて agent のいない shell の pane を足しても、tab の `agent_status` は変わらなかった（確認済み）。1 つの tab に agent が 2 つ以上いるときも、workspace と同じく blocked > done > working > idle の順でまとまる（blocked + done・blocked + working → `blocked`、working + done → `done`、working + idle → `working`、done + idle → `done`。確認済み 2026-12-17 18:54 JST・2026-12-18 07:03 JST）。working が done に隠れるので、cas では 1 つの tab に agent を 1 つだけ置く。

### 作業場所の表示名を付け直す

```sh
herdr tab rename <tab_id> <新しい表示名>
```

### 作業場所を作る

```sh
herdr tab create --workspace <workspace_id> --cwd <作業ディレクトリ> --label <表示名> --no-focus
#   作業場所の識別子: .result.tab.tab_id
#   起動先:           .result.root_pane.pane_id
```

- 確認済み（2026-12-17 の試し）: 出力に `.result.tab.tab_id` と `.result.root_pane.pane_id` がある。
- `<workspace_id>` は、作る直前に `herdr workspace list` で、まとまりの表示名から取り直す（orchestrator は `$HERDR_WORKSPACE_ID`）。前に控えた ID や並び順を使わない。
- 置くまとまりが無いときは、上の「まとまりを作る」を使う（delegation.md の「タスクごとの worker」）。

### エージェントを起動する

```sh
# タスクごとの worker。準備ができるまで待つ
herdr agent start <セッション名> --kind claude --pane <pane_id> --timeout 60000
# claude に引数を渡すときは -- のあとに書く（orchestrator や固定のセッションの --agent など）
herdr agent start <セッション名> --kind claude --pane <pane_id> --timeout 60000 -- --agent <definition>
# config の fixed_agents.<役割>.model が空でなければ、--model も渡す（今は advisor）
# advisor の作業場所は、--cwd を fixed_agents.advisor.consult_dir にして作る（先に mkdir -p しておく）
herdr agent start <fixed_agents.advisor.name> --kind claude --pane <pane_id> --timeout 60000 -- --agent <fixed_agents.advisor.definition> --model <fixed_agents.advisor.model>
```

- `agent start` が成功を返すのは、起動したセッションが入力を受け付けられるようになってから。
- 起動の途中で確認の画面で止まると、`agent_not_ready` がすぐに返る。名前は残るので、`herdr agent read <セッション名>` で画面を見る。
  - 信頼済みでないディレクトリで起動すると、Claude Code の確認（このフォルダを信頼するか）で止まる。画面を見て、ユーザーに伝える。勝手に答えない。
- `workspace create`・`tab create` の直後は、シェルの起動が終わっていないことがある。pane がプロンプトに戻っていないと、`agent start` は `agent_pane_busy`（pane is not an available shell）をすぐ返す。
  - `--timeout` が待つのは、起動したセッションの準備だけ。シェルのプロンプトは待たない。zshrc や starship が遅い回は、数秒かかる。
  - プロンプトが出るまで待ってから `agent start` する。それでも `agent_pane_busy` なら、5 秒おきに再試行し、60 秒で諦める。

```sh
# プロンプトの記号（starship の ❯）が出るまで待つ。60 秒で失敗（終了コード 1）
herdr pane wait-output <pane_id> --match "❯" --timeout 60000
# agent_pane_busy のあいだ、5 秒おきに再試行する（最大 12 回）
for i in $(seq 1 12); do herdr agent start <セッション名> --kind claude --pane <pane_id> --timeout 60000 >/dev/null 2>&1 && break; sleep 5; done
```

- 再試行のループは出力を捨てるので、終わったら `herdr agent list` で起動したかを確かめる。`agent_not_ready`（確認の画面で止まった）でも再試行が続くので、失敗が続くときは `herdr agent read <セッション名>` で画面を見る。

### セッションの一覧を見る

```sh
herdr agent list
```

- 固定のセッションが生きているかを確かめるのにも、ユーザーに「終わりましたか？」と聞かれたときの確認にも使う。
- 各行に `pane_id`・`tab_id`・`workspace_id` があるので、どのまとまりの、どの作業場所のセッションかが分かる（確認済み 2026-12-17 の試し）。

### プロンプトを送る

```sh
herdr agent prompt <セッション名> "<文>"
```

- `agent start` が成功する前に prompt を送ると、文字が入力欄に残ったまま送信されない。
  - 確かめるには `herdr agent read <セッション名>` を使う。
  - 送信されていなければ、もう一度 `agent prompt` を送る。2 回分の文がつながったまま送信されるが、問題はない。
  - `agent send-keys Enter` は auto モードで拒否されることがある。
- `/clear` も、`agent prompt <セッション名> "/clear"` で送る。
- 確認の画面で止まっているセッションには、`agent_blocked` が返り、何も送られない。

### 出力を読む

```sh
herdr agent read <セッション名>
# 確認待ちの中身を見るとき
herdr agent read <セッション名> --source recent-unwrapped --lines 80
```

### 状態を待つ

報告ファイルができるのを待ってから、セッションが落ち着くのを待つ。Bash の `run_in_background` で動かす。

```sh
until [ -f <report> ]; do sleep 60; done; herdr agent wait <セッション名> --until done --until idle --until blocked --timeout 600000
```

- `agent wait` は 10 分ほどでタイムアウトする。そのときは、もう一度待てばよい。
- 報告ファイルを先に待つのは、orchestrator が worker を待つ間 `idle` に見えるため。往復のたびに報告のパスを新しくする（同じパスだと、前の報告があるのですぐ抜けてしまう）。
- `blocked` は、許可の確認で止まっているということ。`出力を読む` で中身を見て、ユーザーに伝える。

### 作業場所を閉じる

```sh
herdr tab close <tab_id>
```

- 中の pane と agent（claude のプロセスも）が終わる。確認は出ない。workspace と残りの tab の ID はそのまま（確認済み 2026-12-17 の試し）。
- **workspace の最後の tab を閉じると、workspace も閉じる**（確認済み 2026-12-17 18:55 JST。閉じたあと `workspace get` は `workspace_not_found`）。
  - orchestrator は、自分の tab（`orch`）を閉じない。worker の tab を全部閉じても、`orch` が残るのでまとまりは消えない。
  - `fixed` の固定のセッションを作り直すとき、それが最後の tab なら、先に `tab create` で新しい tab を作ってから古い tab を閉じ、そのあとで新しい tab で `agent start` する（agent の名前は生きている agent の中で重ねられないので、古いほうが終わってから起動する）。
  - `tasks` の最後の tab を閉じて `tasks` が消えるのはかまわない。次に要るときに「まとまりを作る」。
- 自分が作っていない tab と workspace は、ユーザーに言われない限り閉じない。
- orchestrator は、自分の workspace の中の、自分が作った worker の tab を、orchestrator.md の「worker の作業場所を閉じる」の条件をすべて満たすときだけ閉じてよい。`tab_id` は `herdr tab list --workspace "$HERDR_WORKSPACE_ID"` で表示名（`<task>`）から取り直す。前に控えた ID や並び順を使わない。

### advisor に相談する（orchestrator と worker）

`advisor-consult.md` の「相談の形」の手順 3〜4 を、herdr で行う。セッション名は config の `fixed_agents.advisor.name`（今は `advisor`）。

```sh
# 1. advisor が生きているかを見る。一覧に無ければ、送らずに報告に書いて止まる（起動は conductor の役目）
herdr agent list
# 2. の前に、待ち始めの時刻（秒）を出して控える。Bash の呼び出しをまたぐと変数は消えるので、出た数字を 5. に書き入れる
date +%s
# 2. advisor が落ち着く（idle か done になる）のを待つ。blocked になったら、送らずに報告に書いて止まる
herdr agent wait advisor --until done --until idle --until blocked --timeout 600000
# 3. 送る
herdr agent prompt advisor "相談 <質問の絶対パス> を読んで、答えを <答えの絶対パス> に書いてください。"
# 4. 送信されたかを確かめる。送ってから数秒（試験では 3 秒）あけて読み、入力欄（❯ の行）が空で、画面で作業が始まっていれば送信された、とする
#    入力欄に文が残っていたら、もう一度 agent prompt を送る
herdr agent read advisor
# 5. 答えのファイルを待つ。30 秒おきに見て、待ち始め（2. の前に控えた秒）から 20 分の締め切りで諦める（2.〜4. で待った分も入る）
end=$((<待ち始めの秒> + 1200)); while [ "$(date +%s)" -lt "$end" ]; do [ -f <答えの絶対パス> ] && break; sleep 30; done; ls -l <答えの絶対パス> 2>/dev/null || echo "答えなし"
```

- 2. が `--timeout` の時間切れで戻ったら、`herdr agent list` で advisor の状態を見直す。`idle` か `done` でなければ、送らずに報告に書いて止まる。時間切れのときは、終了コード 1 で `{"error":{"code":"timeout","message":"timed out waiting for agent status"},"id":"cli:agent:wait"}` が出る（確認済み 2026-12-16 15:00 JST。`--until blocked --timeout 3000` を idle の advisor に対して実行）。
- 5. は Bash の `run_in_background` で動かしてよい。待っている間、ほかの作業を進めてよい。
- `agent prompt` が `agent_blocked` を返したら、advisor は確認待ちで止まっている。答えずに、報告に書いて止まる。
- 1 つの相談につき、`agent prompt` は 1 回だけ（4. で送り直すときを除く）。続けて聞きたいことは、新しい質問のファイル（番号を 1 つ増やした `…-<NN+1>-ask.md`）にする。
- conductor が advisor を起動するときは、上の「エージェントを起動する」の `--model` つきの形を使う。起動のあとに `agent prompt` は送らない。
- conductor が advisor を作り直すとき（conductor.md の「4. 回収して報告する」の例外。ユーザーに聞いてから）は、`herdr agent list` で `idle` か `done` を確かめ、`herdr workspace list` で `fixed` の `workspace_id`、`herdr tab list --workspace <その ID>` で表示名 `advisor` の `tab_id` を取り直し、上の「作業場所を閉じる」の順（最後の tab なら先に新しい tab を作る）で作り直す。

### git の worktree を用意する（任意）

- `herdr worktree` を使う。使わないときは、指示書に worktree のパスとブランチ名を書く。
- `--trust-repository` は、ユーザーがリポジトリを確かめてからだけ使う。
