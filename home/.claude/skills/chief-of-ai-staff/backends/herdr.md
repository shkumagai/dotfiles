# backend: herdr

SKILL.md の操作を、herdr でどう行うか。SKILL.md の用語との対応と、操作ごとのコマンド、はまりやすい点をまとめる。

## 用語の対応

| SKILL.md の用語 | herdr |
|---|---|
| 作業場所 | workspace |
| 作業場所の識別子 | `workspace_id` |
| 表示名 | workspace の label |
| 起動先 | workspace の root pane の `pane_id` |
| エージェント（ツールの種類） | `agent start` の `--kind` の値（今は `claude`） |
| 委任先のセッション（orchestrator、worker） | herdr の agent（`agent list` の 1 行） |
| セッション名 | herdr のエージェント名（`agent start` に渡す名前。`[a-z][a-z0-9_-]{0,31}`）。Claude Code の `/rename` などで付けるセッション名とは別 |
| 状態「終わった・入力待ち」 | `done`、`idle` |
| 状態「確認待ち」 | `blocked` |

## conductor と orchestrator の両方が使う

- 下の操作は、conductor も orchestrator も使う。herdr は、どのセッションが作った workspace かを区別しない。
  - orchestrator は、自分が作った workspace（表示名が `<theme>-` で始まるもの）だけを操作する。`herdr workspace list` や `agent list` には、ほかのテーマや固定のセッションも出るので、名前で見分ける。例外は advisor への相談（下の「advisor に相談する」の `agent list`、`agent wait`、`agent prompt`、`agent read`）。worker も同じ。
  - 固定のセッション（tracker、wiki）への `agent prompt` は、conductor だけが送る（conductor.md の「固定のセッション」）。orchestrator と worker が送るのは禁止。
  - 例外は advisor。advisor への `agent prompt` は、orchestrator と worker だけが送る（下の「advisor に相談する」）。conductor は送らない。
- 作業中（`working`）のセッションに `agent prompt` を送ったときに、どう扱われるか（入力欄に残るか、次の入力として順に渡るか）は未確認。送る前に `agent list` で状態を見て、`done` か `idle` のときに送る。

## 困ったときの参照

- herdr の操作で迷ったら、`herdr --skill` で公式の手順を読む。コマンドの書式は `herdr --help`、`herdr agent` などで確かめる。

## 操作

### 作業場所の一覧を見る

```sh
herdr workspace list
```

- 自分の作業場所の識別子と表示名を、ここで確かめる。

### 作業場所の表示名を付け直す

```sh
herdr workspace rename <workspace_id> <新しい表示名>
```

- 端末を再起動したあと、herdr が前の workspace を label ごと残すことがある。その中で conductor が起動すると、固定のセッションや orchestrator の label が自分の workspace に付いたままになる。conductor.md の「固定のセッション」にある、起動した直後の表示名の確認は、これに備えたもの。

### 作業場所を作る

```sh
# 起動先の pane id は、出力の .result.root_pane.pane_id
herdr workspace create --cwd <作業ディレクトリ> --label <表示名> --no-focus
```

- ID は JSON の出力から取る。一覧の並び順や例から推測しない。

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
- `workspace create` の直後は、シェルの起動が終わっていないことがある。pane がプロンプトに戻っていないと、`agent start` は `agent_pane_busy`（pane is not an available shell）をすぐ返す。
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
herdr workspace close <workspace_id>
```

- 自分が作っていない workspace は、ユーザーに言われない限り閉じない。
- orchestrator は、自分が作った worker の workspace を、orchestrator.md の「worker の作業場所を閉じる」の条件をすべて満たすときだけ閉じてよい。`workspace_id` は `herdr workspace list` で表示名（`<theme>-<task>`）から取り直す。前に控えた ID や並び順を使わない。

### advisor に相談する（orchestrator と worker）

`advisor-consult` skill の「相談の形」の手順 3〜4 を、herdr で行う。セッション名は config の `fixed_agents.advisor.name`（今は `advisor`）。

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
- conductor が advisor を作り直すとき（conductor.md の「4. 回収して報告する」の例外。ユーザーに聞いてから）は、`herdr agent list` で `idle` か `done` を確かめ、`herdr workspace list` で表示名 `advisor` の `workspace_id` を取り直して閉じ、同じ手順で作る。

### git の worktree を用意する（任意）

- `herdr worktree` を使う。使わないときは、指示書に worktree のパスとブランチ名を書く。
- `--trust-repository` は、ユーザーがリポジトリを確かめてからだけ使う。
