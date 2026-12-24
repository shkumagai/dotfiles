# 案: Orca を backend にする（見送り）

## 状態と結論

- **追記（2026-12-24）**: 2026-12-23〜24 に Orca 1.4.321 で試験し、選べる backend の 1 つとして `backends/orca.md` を足した。herdr からの移行ではない（`config.example.yaml` の既定は `herdr` のまま）。Orca での操作は `backends/orca.md` を正とする。下は 2026-12-16〜17 の検討の記録で、当時のまま残す。
- 2026-12-16 に、この skill の backend に Orca（https://github.com/stablyai/orca 、GUI の Agent IDE。CLI は `orca`）を足せるかを検討した。
  - ソース（タグ v1.4.311）の同梱ドキュメントと CLI の仕様を読んだ。
  - 手元の Orca 1.4.310 を、使い捨ての試験用リポジトリで動かして確かめた（2026-12-16 13:19〜13:25）。
- **結論: 移行しない（2026-12-16、ユーザーの判断）。** 理由は「いまの使い方からすると、Orca に置き換えるのは移行に掛かるコストが大きすぎる」。どこにコストが掛かるかは、下の「移行のコストが大きい・ぶつかる点」にまとめた。
- このファイルは `backends/` に置く形（そのまま使える backend の定義）ではない。再検討するときの出発点として、調べたことと確かめたこと、決めていないことを残す。
  - 再検討するなら、まず Orca の版を確かめ、下の「確認済み」の項目も `--help` と試験で確かめ直す（Orca は更新が速い。1.4.310 と v1.4.311 のあいだでも、ドキュメントの読みと動きが食い違った点がある）。

## Orca とは（短く）と、ほかの backend との違い

- Orca は、エージェントを並べて動かすための GUI のアプリ。git の worktree の管理、terminal・エディター・ブラウザー・diff のタブ、エージェントの状態の表示、まとめ役のエージェント（orchestration。実験的）、bot（チャット・Slack・GitHub などから仕事を受ける）、定時の実行（automations）、レビューと git の連携（commit、push、PR、課題の紐づけ）まで持っている。CLI（`orca`）は、動いているアプリ（ランタイム）につないで操作する。
- herdr との違い:
  - herdr は「端末と状態と操作の API」だけの薄い層で、workspace はただの入れ物（名前と作業ディレクトリ）。Orca の workspace は、git のプロジェクトでは worktree とブランチそのもの。
  - herdr は `agent start ... -- --agent <definition>` で claude に任意の引数を渡せる。Orca の `agent launch` は渡せない（`terminal create --command` で手当てできる。下の「操作ごとのコマンド」）。
  - herdr はエージェントを名前で名指しできる。Orca は名前で名指しする仕組みが無く、`orca_session_id` か terminal の handle で名指しする。
- Claude Code デスクトップ（`backends/claude-code.md`）との違い:
  - どちらも `--agent` を起動のときにそのまま渡せない点は同じ。Orca は `terminal create --command "claude --agent ..."` で渡せた（確認済み）ので、`disallowedTools` も効く。
  - Claude Code デスクトップは「起動したセッションがさらにセッションを作れない場面がある」が、Orca の CLI はシェルのコマンドなので、その決まりは無い見込み（推測）。
  - `--model` は Orca の `agent launch` で渡せる（ドキュメント）。`terminal create --command` でも渡せた（確認済み）。
  - 終わったことの知らせ: Claude Code デスクトップは `wake_when_done` で起こしてもらえる。Orca は通知（デスクトップ・音・印）はあるが、conductor を起こすのは orchestration の Run の中（`worker_done`・`ask`）だけ（ドキュメント）。

## 用語の対応

### Orca の用語

- 入れ子: project（登録したリポジトリかフォルダ）> workspace（サイドバーの 1 枚）> tab（terminal・エディター・ブラウザー・diff のどれか 1 つ）> agent session（terminal の tab で動く CLI のエージェント 1 つ）。
- git のプロジェクトでは、workspace は 1 つの git worktree そのもの（ブランチ 1 本、ディレクトリ、その中の tab）。git でないフォルダは folder workspace（worktree もブランチも無い）。CLI はどちらも `worktree` のサブコマンドで扱い、`--worktree` でどちらも指せる。
- agent session は「1 つの worktree の、1 つの terminal で動く、1 つの CLI のエージェント」（`model/agents-sessions.mdx`）。`orca agent list` の 1 行。中身は Claude Code のセッションで、Orca がそれに状態を付けて追っている。
  - `orca_session_id` は `/clear` で変わり、terminal の handle は変わらない（確認済み）。
  - handle はランタイムごとで、Orca を再起動すると変わる（ドキュメント）。
- 「Session restore」の session は、アプリ全体の状態（開いていた worktree、tab の並び、画面の履歴）で、エージェントとは別。
- herdr の workspace はただの入れ物だが、Orca の workspace は（git のプロジェクトでは）worktree とブランチそのもの。ここが、下の案 A（1 セッション = 1 workspace）と案 B（1 セッション = 1 tab）の分かれ目になった。

### SKILL.md の用語との対応

作業場所を Orca の何にするかは、決めないまま見送った。

| SKILL.md の用語 | 案 A: 1 セッション = 1 workspace | 案 B: 1 セッション = 1 tab |
|---|---|---|
| 作業場所 | Orca の workspace（git の worktree か、folder workspace） | workspace の中の、エージェントの tab（terminal） |
| 作業場所の識別子 | worktree の selector（`path:<絶対パス>`、`id:<repoId>::<path>`、`name:<表示名>`、`branch:<名前>`） | terminal の handle（`term_<uuid>`。Orca を再起動すると変わる） |
| 表示名 | workspace の表示名（`worktree create --name`、付け直しは `worktree set --display-name`。確認済み 2026-12-16 13:22） | tab の名前（`terminal create --title`、`terminal rename --title`。確認済み 2026-12-16 13:22） |
| エージェント（ツールの種類） | `--agent claude`（`orca agent installed` の `id`。確認済み 2026-12-16 13:19: `claude`（default）と `claude-agent-teams`） | 同じ |
| 委任先のセッション | Orca の terminal agent。`orca agent list` の 1 行 | 同じ |
| セッション名 | 名前で名指しする仕組みは無い。tab の名前（`terminal list --include-visual-layouts` の `visualLayouts[].root.tabs[].title`）から handle を引く | 同じ |
| 状態「作業中」 | `working`（確認済み 2026-12-16 13:21） | 同じ |
| 状態「終わった・入力待ち」 | `done`（確認済み 2026-12-16 13:21。起動直後でプロンプトをまだ受けていない claude も `done`） | 同じ |
| 状態「確認待ち」 | `blocked` か `waiting`（help。どちらも人待ち。どちらになるかは未確認） | 同じ |

- 案 A は、git のリポジトリでしか worktree を作れない。git でない作業ディレクトリ（`default_cwd`）で動くセッション（調査、固定のセッション）は folder workspace になる。1 つのフォルダに folder workspace を何個も作れるかは未確認（`worktree rm` の help に「several entries can share the same path」とあるので、作れる見込み）。
- 案 A は Orca の作りに合う。案 B は herdr の今の使い方（`default_cwd` の中に多くのセッション）に近い。

## 操作ごとのコマンド

印の意味:
- 「確認済み（日時）」は、2026-12-16 に Orca 1.4.310 で動かして確かめたもの。
- 「help」は `orca <コマンド> --help`（1.4.310）に書いてあること。
- 「ドキュメント」「ソース」は v1.4.311 のドキュメント・ソースで読んだこと。
- 「推測」は推測。どれも付いていないものは未確認。

共通:
- 版に合った手引きは `orca skills get orca-cli`、`orca skills get orchestration`。コマンドの形は `--help` で確かめ直す。
- `orca open` は Orca の窓を前に出すので、失敗したコマンドのやり直しに使わない（`skills/orca-cli/SKILL.md`）。
- CLI はアプリ（ランタイム）が動いていれば使える。`orca status --json` の `runtime.reachable: true` で確かめる（確認済み 2026-12-16 13:19）。`runtime_unavailable` は一時的なことが多い。数秒待って、やり直す前に効いていないかを確かめる。
- Orca は、どのセッションが作った作業場所かを区別しない（未確認）。orchestrator は、表示名の頭（`<theme>-`）で自分のものを見分ける想定だった。`worktree create` は `--no-parent` を付けないと、呼んだところの worktree の子として記録される（help）。
- Orca の orchestration（`orca orchestration ...`）は、使わない前提で書いた。

### リポジトリを Orca に登録する・外す

- 登録: `orca repo add --path <絶対パス> --json`（git のとき。確認済み 2026-12-16 13:20）。結果の `result.repo.id` が repoId。git でないディレクトリは `--kind folder`（未確認）。
- 外す: **`orca repo rm` は無い**（`repo hide` は表示を隠すだけ）。`orca project setup-delete --setup <repoId> --json` で外す（確認済み 2026-12-16 13:24。git のリポジトリでは setup の id は repoId と同じ。`orca project setups --json` で引ける）。
  - その project に「保存された workspace の情報」があると `runtime_error`（「Re-run with --force」）で断られる。terminal を全部閉じ、worktree を消したあとでも、メインの worktree の情報が残っていて断られた。`--force` を付けると外れた（確認済み 2026-12-16 13:24）。
  - 外したあと、`repo list`、`project list`、`project setups`、`worktree list` から消えた（確認済み 2026-12-16 13:24）。リポジトリのディレクトリそのものは残る。

### 作業場所の一覧を見る

- 案 A: `orca worktree list --repo id:<repoId> --json`（確認済み 2026-12-16 13:20。`id`、`path`、`branch`（`refs/heads/<名前>`）、`isMainWorktree`、`displayName` が出る）。全体の要約は `orca worktree ps --json`（未確認）。
- 案 B: `orca terminal list --worktree <selector> --include-visual-layouts --json`（確認済み 2026-12-16 13:22）。tab の名前は `result.visualLayouts[].root.tabs[].title`、handle は `result.terminals[].handle`。`terminals[].title` は動いているプログラムが書き換える題名のこともあるので、名前を探すときは tab の名前を使う（`orca-cli` の手引き）。
- 自分の作業場所: `orca worktree current --json`（シェルの今のディレクトリから。未確認）。Orca の中で動くセッションには `ORCA_TERMINAL_HANDLE`（自分の handle）がある（手引き。中身は未確認）。
- はまりやすい点: terminal の handle はランタイムごと。Orca を再起動したら `terminal list` で取り直す（ドキュメント）。

### 作業場所の表示名を付け直す

- 案 B: `orca terminal rename --terminal <handle> --title <表示名> --json`（確認済み 2026-12-16 13:22。結果に `tabId` と `title`。`terminal list` の tab の名前にも出た。そのあと claude が動いても、1 分ほどのあいだ書き換えられなかった）。
- 案 A: `orca worktree set --worktree <selector> --display-name <表示名> --json`（確認済み 2026-12-16 13:22。ディレクトリ名とブランチ名は変わらない）。
- herdr のような「前の作業場所の表示名が残る」問題があるかは未確認。

### 作業場所を作る

- 案 A（git のリポジトリ）: `orca worktree create --repo id:<repoId> --name <表示名> --branch <ブランチ名> --no-parent --setup skip --json`（確認済み 2026-12-16 13:21。0.85 秒で返り、そのときにはディレクトリができていた）。
  - **worktree の置き場所は `<workspaceDir>/<リポジトリの表示名>/<--name>`**（確認済み 2026-12-16 13:21。既定の `workspaceDir` は `~/orca/workspaces`）。config の `constraints` で決めている worktree の置き場所とは違う。`--name` は表示名とディレクトリ名の両方になる。
  - 作ると、workspace の名前の付いたシェルの tab が 1 つ開く（確認済み 2026-12-16 13:21）。
  - `--base-branch` を付けないと、リポジトリの既定の起点から作る（help）。`--branch` を付けないと、設定の接頭辞（`branchPrefix`。手元は `git-username`）でブランチ名を作る。同じ名前があると末尾に数字を足す（help）。
  - `--agent claude --prompt "<文>"` を付けると、作るのと同時にエージェントを起動する（help。未確認）。
  - 置き場所を `constraints` に合わせられなければ、Orca に worktree を作らせず、指示書に worktree のパスとブランチ名を書き、worker が `github-pr-writing` skill で作る。Orca の外で作った worktree は、設定 `worktreeVisibilityDefaults.external: hide` のとき Orca には出ない（手元の値。確認済み 2026-12-16 13:20）。
- 案 A（git でないディレクトリ）: `orca repo add --path <絶対パス> --kind folder --json`（未確認）。
- 案 B: 作らない。既にある workspace に、下の「エージェントを起動する」で tab を足す。
- ユーザーのフォーカスを奪わない: `worktree create`、`agent launch`、`terminal create` は、どれも `--focus`・`--activate` を付けなければ前に出ない（help）。試験のあいだ、窓が前に出たかは見ていない。

### エージェントを起動する

- 指示書で動く worker（定義なし）:
  ```sh
  orca agent launch --agent claude --worktree <selector> --surface terminal --prompt "指示書 <brief の絶対パス> を読んで、そのとおりに作業してください。終わったら報告を <report の絶対パス> に書いてください。" --json
  ```
  - 確認済み 2026-12-16 13:21: 結果は `result.outcome.kind: "terminal"`、`result.outcome.handle`（`term_<uuid>`）、`result.outcome.paneKey`（`<tabId>:<leafId>`）、`result.receipt.detail`（「Started a terminal agent, as requested.」）、`result.prompt.outcome: "handed-to-terminal"`、`result.operationId`。
  - プロンプトは claude の起動引数（`-- <プロンプト>`）として渡る（確認済み 2026-12-16 13:21。`ps` で見た）。
  - `agent list` に出るまで 3〜7 秒（確認済み 2026-12-16 13:21。短いプロンプトは出たときにはもう `done`）。
  - 起動した claude は、`~/.claude/CLAUDE.md` と skill を読めていた（確認済み 2026-12-16 13:21）。
  - 返事が失われたら、同じディレクトリ・同じホストから `--retry-launch <operationId>` を付けて出し直す（help。2 つ目を起動しない）。
- **`agent launch` では claude に任意の引数を渡せない**（help: `--agent`、`--worktree`、`--prompt`、`--model`、`--effort`、`--surface`、`--focus`、`--retry-launch` だけ。ソース `src/cli/specs/agent-launch.ts`）。Settings の claude の「Arguments」は、すべての claude の起動に付く 1 つだけ。エージェント定義（`--agent <definition>`）で動かすセッション（advisor、tracker-sync、wiki-writer、orchestrator）は、`terminal create` で起動する:
  ```sh
  orca terminal create --worktree <selector> --title <表示名> --command "claude --agent <definition> --model <model>" --json
  # 起動したら、プロンプトを送る（下の「プロンプトを送る」）
  ```
  - 確認済み 2026-12-16 13:22〜13:23（advisor、`--model claude-fable-5-2`）:
    - 結果は `result.terminal.handle`、`tabId`、`paneKey`、`processId`、`title`。
    - `agent list` に 3 秒以内に出た（状態 `done`）。Orca の hook が `~/.claude/settings.json` から効くので、エージェントの選択から起動しなくても状態が出る。
    - 画面に `@advisor`、モデル `Fable 5.2`、auto モードが出た。
    - `disallowedTools` が効いていた。「使えるツールを並べて」への答えに、`Edit`、`Agent`、`Workflow`、`AskUserQuestion`、`SendMessage`、`slack_send_message` が無かった（`Write`、`Read`、`Bash` はあった）。
    - 本人は、自分の定義の名前を「文脈に無いので未確認」と答えた（役割は advisor と認識していた）。
  - `--command` は、Orca が開いたログインシェルに打ち込まれる（help）。
  - Orca は `agent launch` のとき、claude にエージェントのビュー用のプラグイン（`orca-agent-view`）を `--plugin-dir` で足す。`terminal create --command` で起動したときは足されない（確認済み 2026-12-16 13:21〜13:22）。
- はまりやすい点:
  - 起動したセッションが `done` でも、プロンプトを受ける前のことがある。プロンプトを渡したかは、`agent read` で見る。
  - 権限のモードは、下の「試験で分かったこと」の 1. を参照。

### セッションの一覧を見る

- `orca agent list --json`（`--worktree <selector>`、`--state working|blocked|waiting|done` で絞れる）。確認済み 2026-12-16 13:21: 1 行に `orcaSessionId`、`kind`、`agent`、`state`、`worktreeId`、`workspace`、`repo`、`paneKey`、`title`、`lastAssistantMessage`、`updatedAt`。
- terminal の handle と結びつけるには、`agent list` の `paneKey`（`<tabId>:<leafId>`）を、`terminal list` の `tabId`・`leafId` に合わせる（手引き）。`agent launch` の結果にも `paneKey` がある。
- `orca agent show orca_session_id:<id> --json` は、そのエージェントがどこにいるか（`places`）。閉じたものは `places: []`（確認済み 2026-12-16 13:22）。
- はまりやすい点:
  - **`/clear` のあと、terminal agent の `orcaSessionId` は変わる。handle は変わらない**（確認済み 2026-12-16 13:22。8 秒以内に新しい ID で出た）。古い ID では `agent read` が `agent_no_transcript` で失敗し、`agent show` は `places: []` を返す。
  - terminal agent は、最初に状態を知らせるまで ID が無い（ドキュメント）。
  - terminal を閉じると、そのエージェントは `agent list` からすぐ消える（確認済み 2026-12-16 13:24）。
  - ほかのホストのエージェントは出ない（help）。

### プロンプトを送る

- terminal agent: `orca terminal send --terminal <handle> --text "<文>" --enter --wait-submit 10 --json`
  - 確認済み 2026-12-16 13:21〜13:22:
    - 終わった（`done`）セッションへ: `result.send.prompt.stages` が `["input_accepted","turn_started"]` で返る（1 秒以内）。
    - 作業中（`working`）のセッションへ: 10 秒待って `["input_accepted"]` だけで返り、`result.warnings` に「input was accepted, but no turn start was observed yet … reissuing the exact command with --retry-request <id> --wait-submit <seconds>」が出る。claude は、その入力を今のターンのあとに処理した。
    - `/clear` も同じコマンドで送れる（`["input_accepted"]` で返り、ID が変わった）。
  - 結果の `stages` に `turn_started` が無いときは、送り直さない。確かめたいときは、警告にある `--retry-request <id> --wait-submit <秒>` を付けて同じコマンドを出す（同じ送信を見るだけで、2 度は送らない。help）。
  - 許可や信頼の確認が出ているあいだは `agent_prompt_blocked` で断られる（手引き。未確認）。
  - Orca の手引きは、「ほかのエージェントへのメッセージに `terminal send` を使わず、`orca orchestration send` を使う」としている。`orchestration send` のメールは、相手が `orca orchestration check` を呼ばないと読まれない（手引き）。この skill の指示書で動く claude は `check` を呼ばないので、`terminal send` を使う想定だった（決めていない。下の「再検討するときに決めること」）。
- chat には `orca agent send`（作業中なら後ろに並ぶ。`--now` で割り込む）と `orca agent wait` を使う（help・ドキュメント。terminal agent には使えない）。terminal で使う想定だったので、試していない。

### 出力を読む

- 会話: `orca agent read orca_session_id:<id> --limit 20 --json`（確認済み 2026-12-16 13:21）。`result.state`（`done` など）と、`result.entries[]`（`kind: message`、`role: user|assistant`、`text`）が出る。画面ではなく会話の記録で、動いていなくても読める（ドキュメント）。
  - **長い返事は、`text` の途中で「… (truncated)」と切られる**（確認済み 2026-12-16 13:23）。全文が要るときは、下の画面の流れを読む。
- 画面: `orca terminal read --terminal <handle> --screen --json`（今の画面。確認済み 2026-12-16 13:21）。`result.terminal.tail[]` に行が並ぶ。
- 流れ: `orca terminal read --terminal <handle> --limit 400 --json`（確認済み 2026-12-16 13:23。エスケープを取り除いた出力の流れ。長いときは `nextCursor` を `--cursor` に渡す）。
- 確認待ちの中身は、`terminal read --screen` で見る見込み（未確認）。

### 状態を待つ

```sh
# 報告ファイルを待ってから、落ち着くのを待つ。Bash の run_in_background で動かす
until [ -f <report> ]; do sleep 60; done; orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 600000 --json
# 確認待ちかを見る
orca agent list --state blocked --json; orca agent list --state waiting --json
```

- `terminal wait --for tui-idle`（確認済み 2026-12-16 13:21〜13:23）: ターンが終わると `result.wait.satisfied: true`、`status: "running"` で返る。短い返事は 4 秒、advisor の長い返事は 22 秒で返った。作業中に送った 2 通目が並んでいたときは、2 通目まで終わってから返った。
- `tui-idle` が「確認待ち」で抜けるかは未確認。
- chat の `agent wait`（`done` で 0、`timed_out` で 2。最大 600 秒。ドキュメント）は、terminal で使う想定では使わない。

### 作業場所を閉じる

- tab: `orca terminal close --terminal <handle> --json`（確認済み 2026-12-16 13:24。`result.close.ptyKilled: true`。claude のプロセスも終わった）。workspace の tab を全部なら `orca terminal close --worktree <selector> --all --json`（未確認。保存したレイアウトと、エージェントの再開の記録も消える。ドキュメント）。
- **`terminal close` のあとも、worktree のディレクトリとブランチは残る**（確認済み 2026-12-16 13:24）。
- workspace そのもの: `orca worktree rm --worktree <selector> --json`（確認済み 2026-12-16 13:24）。
  - **1.4.310 は既定でブランチを残す**（結果 `branchDeleted: false`、`branchDeleteOutcome: "skipped"`）。`--delete-branch` を付けたときだけ、マージ済みと示せたブランチを消す（help）。
  - worktree のディレクトリは消える。親の `<workspaceDir>/<リポジトリの表示名>/` は空のまま残る（確認済み 2026-12-16 13:24）。
  - `--force` は、コミットしていない変更や追跡されていないファイルも捨てる（help）。使わない。
  - orchestrator.md の「worktree そのものは消さない」（「worker の作業場所を閉じる」）に合わせるなら、作業場所を閉じるときは `terminal close` だけを使い、`worktree rm` は使わない。
- 後でまた使う作業場所は、閉じるより workspace の Sleep がよい見込み（help）。

### advisor に相談する（orchestrator と worker）

相談の決まりは `advisor-consult.md` にある。Orca で送るなら、次の流れになる（個々のコマンドは確認済み。この流れ全体は未確認）。

```sh
# 1. advisor が生きているかを見る。tab の名前が advisor の tab の handle を取る
orca terminal list --include-visual-layouts --json
orca agent list --json         # paneKey でその handle の agent を探し、状態を見る
# 2. 落ち着く（done）のを待つ。blocked か waiting なら、送らずに報告に書いて止まる
orca terminal wait --terminal <advisor の handle> --for tui-idle --timeout-ms 600000 --json
# 3. 送る。結果の stages に turn_started があるかを見る
orca terminal send --terminal <advisor の handle> --text "相談 <質問の絶対パス> を読んで、答えを <答えの絶対パス> に書いてください。" --enter --wait-submit 10 --json
# 4. 答えのファイルを待つ。30 秒おきに見て、20 分で諦める
for i in $(seq 1 40); do [ -f <答えの絶対パス> ] && break; sleep 30; done; ls -l <答えの絶対パス>
```

- handle はランタイムごとなので、相談のたびに `terminal list` で取り直す。指示書に handle を書かない。
- Agent hibernation（実験的、既定オフ）をオンにすると、終わって 30 分の terminal agent が眠り、メッセージを送れなくなる（ドキュメント）。advisor が眠る。

### Orca の設定（Settings で行う）

設定は `~/Library/Application Support/orca/profiles/local-default/profile-state.db`（SQLite）の `profile_state_documents` の `domain='settings'` の JSON に入っている（確認済み 2026-12-16 13:20。写しを読み取りだけで開いて読んだ）。設定を読む CLI は無い（`agent hooks status` を除く）。

| 設定（キー） | 手元の値（確認済み 2026-12-16 13:20） | この skill で要るもの |
|---|---|---|
| Agent permissions（`agentPermissionDefault`） | `full-access`（Yolo）。`agentPermissionOverrides` は空 | 決めていない（下の「試験で分かったこと」の 1.） |
| Chat UI（`agentDefaultSurface`） | `terminal` | terminal。起動のときにも `--surface terminal` を付ける |
| 既定のエージェント（`defaultTuiAgent`） | `claude` | そのまま |
| Folder trust（`agentWorkspaceTrustEnabled`） | `true` | どちらでもよい（オンなら、フォルダの信頼の確認は出ない見込み。ドキュメント） |
| Agent hibernation（`experimentalAgentHibernation`） | `false` | オフのまま |
| Agent status hooks（`agentStatusHooksEnabled`） | `true` | 要る（状態を見るのに使う） |
| worktree の置き場所（`workspaceDir` / `nestWorkspaces`） | `~/orca/workspaces` / `true` | config の `constraints` とは違う |
| ブランチ名の接頭辞（`branchPrefix`） | `git-username` | `--branch` を必ず渡す |
| Workspace cleanup（`workspaceCleanupPolicy`） | `botWorkspaces` だけオン。ほかはオフ | bot を使わないなら影響なし |
| 作業場所を消したときの履歴の削除（`deleteAgentTranscriptsWithWorkspace` / `deleteChatHistoryWithWorkspace` / `deleteOrcaChatsWithWorkspace`） | `false` / `false` / `true` | Claude Code の履歴（transcript）は消さない設定。`deleteOrcaChatsWithWorkspace` は Orca の chat の履歴で、terminal で使うなら関係しない見込み |
| coordinator が worker の許可の確認に答える（`orchestrationCoordinatorApprovalsEnabled`） | `false` | オフ（orchestrator は許可の確認に答えない） |
| テレメトリー（`telemetry.optedIn`） | `true` | 決めていない |
| bot（`botsEnabled`） | `false` | 使わない |

## 試験で分かったこと

2026-12-16 13:19〜13:25 に、Orca 1.4.310 を、使い捨ての試験用リポジトリ（`git init` と空のコミット 1 つ）で動かした。ドキュメントとソースだけで書いた最初の下書き（r1）の誤りも、ここで直した。

1. **Agent permissions は Yolo（`full-access`）で、Orca は claude を `--dangerously-skip-permissions` 付きで起動する**（`ps` で見た起動のコマンドライン: `claude --plugin-dir <orca-agent-view> --dangerously-skip-permissions -- <プロンプト>`）。
   - ただし、管理者の設定（managed settings）で bypass を禁じている環境では、claude は「Bypass permissions mode was disabled by settings」と出して、`~/.claude/settings.json` の `defaultMode: auto` の auto モードで動いた。
   - 管理者の設定が無い環境や、それが変わった環境では Yolo で動く。確認待ちと承認の流れ（delegation.md「承認の流れ」）の前提が崩れるので、Orca の設定を Auto にするかを決める必要がある。
2. **`terminal create --command "claude --agent advisor --model …"` で、定義どおりの claude が動いた。** Orca の一覧にも状態が出て、`disallowedTools` も効いた。`agent launch` で定義を渡せない問題は、この形で手当てできる。
3. **`worktree rm` は、1.4.310 では既定でブランチを残す。** r1 はドキュメントから「ブランチも消す」と書いていたが、誤りだった。
4. **`orca repo rm` は無い。** リポジトリの登録は `orca project setup-delete --setup <repoId> --force` で外す。`--force` が無いと、worktree を消したあとでも断られた。
5. **worktree の置き場所は `<workspaceDir>/<リポジトリの表示名>/<名前>`**（既定は `~/orca/workspaces/...`）で、config の `constraints` と違う。
6. **workspace の表示名は `worktree set --display-name` で付け直せる。** r1 は「見当たらない」としていた。
7. `/clear` で `orcaSessionId` は変わり、handle は変わらない。作業中のセッションへの `terminal send` は `turn_started` が出ないまま返り、claude は今のターンのあとに処理した。`agent read` は長い返事を切る。
8. `agent launch` で起動した claude は、`~/.claude/CLAUDE.md` と skill を読めていた（「ツールを使わずに答えて」と聞いて、CLAUDE.md の文と skill の名前を正しく返した）。
9. 試験の前後で、Orca は `~/.claude/settings.json` を書き換えなかった（前後の写しの `diff` が空）。Orca の設定の中身も（テレメトリーの欄を除いて）変わらなかった。
10. 片付けは、`terminal close` → `worktree rm` → 残ったブランチを `git branch -D` → 空の親ディレクトリを `rmdir` → `project setup-delete --force` の順で済んだ。Orca の一覧（`repo list`、`project list`、`project setups`、`worktree list`）に試験のものは残らなかった。

## 移行のコストが大きい・ぶつかる点

- **workspace が worktree とブランチに結びつく。** herdr の workspace はただの入れ物で、`default_cwd` の中に多くのセッションを置ける。Orca に合わせる（案 A）と、セッションごとに worktree とブランチができ、git でない作業（調査、固定のセッション）は folder workspace という別の置き方になる。herdr の今の使い方に寄せる（案 B）と、Orca の作りから外れる。
- **worktree の置き場所が config の `constraints` と合わない。** Orca の `workspaceDir` を合わせるか、Orca に worktree を作らせず worker が `github-pr-writing` で作るかを決める必要がある。後者なら、Orca の外の worktree は既定で Orca に出ない（`worktreeVisibilityDefaults.external: hide`）。
- **既定の権限が Yolo。** Orca の既定は claude を `--dangerously-skip-permissions` で起動する。管理者の設定で bypass を禁じていなければ、確認待ちと承認の流れの前提が崩れる。bot の既定の権限も Full access（ドキュメント）。
- **名前で名指しする仕組みが無く、handle は再起動で変わる。** セッションは tab の名前から handle を引き、`paneKey` で `agent list` と結びつける。`orca_session_id` は `/clear` で変わる。herdr の「エージェント名で送る」に比べて、送るたびに引き直す手間が掛かる。
- **`agent launch` に `--agent` を渡せない。** `terminal create --command "claude --agent <def> ..."` で手当てできた（確認済み）が、起動の形が 2 通りになる（定義なしは `agent launch`、定義つきは `terminal create`）。automations の `--extra-agent-args` も、モデル・effort・`--add-dir` だけで `--agent` を入れられない（ドキュメント）。
- **Orca の手引きは `orchestration send` を勧め、`terminal send` を禁じている。** この skill の指示書で動く claude は `orchestration check` を呼ばないので、`terminal send` を使うことになり、Orca の想定から外れる。
- **Orca の orchestration と 3 層の役割がぶつかる。** worker の質問（`ask`）は coordinator に行く（この skill では、ユーザーに上げるものは conductor まで上げる）。coordinator が許可の確認に答える設定がある（orchestrator は答えない）。worker は既定で深さ 4 まで worker を作れる（この skill の worker は委任しない）。Orca の `orchestration` skill は「並列・分割の作業は Orca の worker で」と言い、入れると chief-of-ai-staff の description とぶつかる（ドキュメント・ソース）。
- **作業場所を消すと会話の履歴を消しうる設定がある。** 「作業場所を消したら Claude Code の履歴を消す」設定は、手元では `false` だったが、ドキュメントの中で既定がページによって食い違っている（`cli/reference.mdx` は新しいインストールで既定オン、`model/worktrees.mdx` は既定オフ）。オンだと、セッション記録を読む skill（日報や振り返り）の材料を消しうる。自動の片付けの規則も同じ心配がある（既定オフ）。
- **`~/.claude/settings.json` に hook が入る。** Agent status hooks を使うと、Orca は 16 種の event（PreToolUse、PostToolUse、Stop、PermissionRequest、UserPromptSubmit、SessionEnd、SubagentStart など）の hook と、自分の statusLine が無ければ Orca の statusLine を書き込む（ソース・手元のファイル）。
  - Orca の外（Orca の環境変数が無いとき）では何もしないで抜ける作り（スクリプトを読んで確認）だが、すべてのセッションの各ツールの呼び出しでシェルが動く。
  - `~/.claude/settings.json` を dotfiles で管理していると、未コミットの差分になり続ける。コミットするか、戻すか、hook を切る（状態が見えなくなる）かを決める必要がある。
- **テレメトリーが既定でオン**（プロンプトや出力は送らないとある。`DO_NOT_TRACK=1` などで止まる。ドキュメント）。
- **終わったときに conductor を起こす仕組みが無い。** 通知はあるが、conductor を起こすのは orchestration の Run の中だけ。報告ファイルとシェルで待つ形は herdr と同じになる。
- **言葉が混ざりやすい。** Orca には「Conductor」（別の製品）から移るためのページがあり、Orca の `orchestration` skill は「coordinator」「worker」の言葉を使う。この skill の conductor・orchestrator・worker と、ドキュメントを読むときに混ざりやすい。

## 再検討するときに決めること

試験のあとに残った「決めてほしいこと」:

1. **作業場所の単位**: 案 A（1 セッション = 1 workspace）か、案 B（1 セッション = 1 tab）か。案 A なら、worktree の置き場所（`<workspaceDir>/<repo>/<name>`）と config の `constraints` をどう合わせるか（Orca の `workspaceDir` を変えるか、Orca に worktree を作らせないか）も決める。
2. **Agent permissions**: Yolo（`full-access`）のままにするか、Auto にするか。管理者の設定で bypass を禁じている環境では auto で動くが、Orca の起動引数には `--dangerously-skip-permissions` が付く。
3. **テレメトリー**: 止めるか。
4. **`terminal send` と `orchestration send`**: ほかのエージェントへのプロンプトに `terminal send` を使ってよいか。Orca の手引きは `orchestration send` を勧めて `terminal send` を禁じているが、指示書で動く claude はメールを読まない。
5. **確認待ちの試験のやり方**: 確認待ちを起こすには、ツールを使うプロンプトを渡す必要がある。(a) `~/.claude/settings.json` の `permissions.ask` に当たるコマンドを頼む、(b) 試験用のリポジトリに `.claude/settings.local.json` を置いて、無害なコマンド（例: `Bash(echo orca-ask-test)`）を `ask` にし、それを頼む。(b) を推していた。
6. **試験の残りの片付け**: 試験で作られたと見られる空の `~/orca/workspaces/` と、試験用のリポジトリを消すか残すか（2026-12-16 の時点では残っている）。

ほかに、決めていなかったこと:

- 役割の定義の渡し方を `terminal create --command` に揃えるか。
- Orca の orchestration（実験的）を使うか。使わずに CLI の端末操作だけで 3 層を回すか、orchestrator → worker の部分だけ Orca の Run・Task・`worker_done` に任せるか。

まだ確かめていないこと:

- 確認待ちのときの状態（`blocked` か `waiting` か）、`terminal wait --for tui-idle` が確認待ちで抜けるか、`terminal send` が `agent_prompt_blocked` で断られるか。
- `worktree create --agent claude --prompt`、`terminal close --worktree … --all`、`worktree ps`、`worktree current`。
- folder workspace（同じフォルダに 2 つ目を作れるか）。
- Orca を再起動したあとに、handle と tab の名前がどうなるか（herdr のように前の表示名が残るか）。
- chat 用の `agent send`・`agent wait`。Orca の Chat UI で、claude がエージェント定義・CLAUDE.md・skill・auto モードをどう扱うか。
- `--dangerously-skip-permissions` で動いたときに、`~/.claude/settings.json` の `permissions.deny` が効くか。
- Orca が作業場所の作り手（どのセッションが作ったか）を区別するか。自分の作業場所の見分け方（`ORCA_TERMINAL_HANDLE` などの環境変数の中身）。
- `worktree create`・`agent launch`・`terminal create` がフォーカスを奪わないこと（help ではそう読めるが、見ていない）。

## 定義の置き場所の整理（backend に依らない部分）

Orca を見据えて、「今は chief-of-ai-staff の SKILL として定義しているが、独立した skill やエージェント定義（`~/.claude/agents/*.md`）に寄せるべきもの」も整理した。Orca を見送っても、この整理は backend に依らずに使える。

### 前提: エージェント定義が効く backend

| backend | `--agent` を渡せるか |
|---|---|
| herdr | 渡せる（`agent start ... -- --agent <def>`）。frontmatter の `disallowedTools` も効く |
| Claude Code デスクトップ | 渡せない。最初のプロンプトで定義を読ませる。`disallowedTools` は効かない |
| Orca | `agent launch` では渡せない。`terminal create --command "claude --agent <def>"` なら渡せて、`disallowedTools` も効いた（確認済み 2026-12-16） |

- エージェント定義に寄せた決まりのうち、frontmatter（`disallowedTools`、`model`）に頼るものは、`--agent` を渡せる起動の形でしか効かない。本文（Markdown）は、どの backend でも「パスで読ませる」ことで届く。
- そのため、役割ごとの決まりは「パスで読ませられるファイル」に置き、`disallowedTools` は補助と割り切るのが筋、という整理になった。
- `--agent` が効かない backend でツールの制限を効かせる手として、作業ディレクトリのプロジェクトの設定（`<cwd>/.claude/settings.json` の `permissions.deny`）が考えられる（推測）。advisor のように作業ディレクトリが決まっているものなら使える見込み。

### 済んだこと

- 2026-12-16 に、advisor への相談の決まり（相談してよいもの・しないもの、相談の形、答えの形、相談する側の決まり、同時の相談）を、`advisor-consult` skill に切り出した（このリポジトリのコミット 78eddee）。SKILL.md には conductor の役目と指し先だけを残し、backend ごとのコマンドは `backends/*.md` に残した。
- 2026-12-17 に、`advisor-consult` skill を、この skill の中のファイル `advisor-consult.md` に戻した（cas の config、backends、`state/advisor/` に頼り単独では使えないため。SKILL.md を役割ごとのファイルに分けたので、切り出した理由も無くなった）。

### 決まっていない案

- **orchestrator.md をエージェント定義に寄せるか。** 役割の振る舞いそのもので、エージェント定義の考え方に合う。今は「定義は要点と指し先、手順は skill」と 2 か所にあり、要点の写しがずれる危険がある。ただし、寄せても `--agent` が効かない backend では、パスで読ませることになる。
- **共通の制約と一次情報の決まりを `~/.claude/CLAUDE.md` に寄せるか。** 「状態は一次情報で取り直し時刻を付ける」「名前を根拠にしない」などは、SKILL.md、orchestrator.md、daily-workstyle、advisor の定義など 4 か所以上にある。CLAUDE.md の「どのセッションでも守ること」に寄せれば、`--agent` の有無に関係なく全部の claude のセッションに届く。ただし CLAUDE.md は conductor にも効き、claude 以外のエージェントには届かない。
- **「指示書の書き方」を独立した skill に切り出すか。** 指示書の 5 項目、Write ツールで作る、報告のパスを毎回新しくする、などの決まりと `templates/brief-*.md`。daily-workstyle の始業の指示書も同じ形を使っている。
- **worktree の置き場所の決まりの正本を `github-pr-writing` に寄せるか。** 同じ置き場所が config の `constraints` と github-pr-writing の config の 2 か所にある。config には「github-pr-writing に従う」だけを残す案。
- 移すときの進め方の案: 1 回に動かすのは 1 つの節（または 1 つの決まり）まで。1 回ごとにコミットし、herdr で 1 往復を通してから次へ進む。移したら、指し先の切れを grep で確かめる。生きている固定のセッションと orchestrator は古い版で動き続けるので、作り直すか読み直させる。

## 概念の比較から見た herdr backend との差（2026-12-17）

herdr（v0.9.5 の公式ドキュメント）と Orca（v1.4.311 のドキュメント）の構成要素を並べて比べ直し、backend の差をどう定義できるかを整理した。まだ決めたことではなく、再検討するときの出発点。

### 要点

- この skill の「作業場所」は、「セッションを置いて見分ける入れ物」と「git の作業を隔てる worktree」の 2 つを兼ねている。herdr ではこの 2 つは別々で、Orca では git のプロジェクトだと 1 つにくっついている。
- だから、backend の差は「作業場所を作る」と「作業場所を閉じる」に集まる。ほかの操作は、ほぼ言い換えで済む見込み。
- herdr にも worktree の workspace がある（`herdr worktree create`。git の worktree を作って workspace として開き、元のリポジトリの workspace とまとめて並べる）。上の「Orca とは（短く）」の「herdr の workspace はただの入れ物」は、今の使い方の話で、herdr の機能としては worktree を持たせることもできる。

### 構成要素の対応

| 役目 | herdr | Orca |
|---|---|---|
| 端末を生かし続ける | session（永続する server の名前空間。client を外しても動く。server を止めると pane のプロセスは終わり、レイアウトと作業ディレクトリは戻る） | daemon（アプリを閉じても動かし続ける。マシンの再起動で終わる） |
| リポジトリのまとまり | worktree の workspace を、元のリポジトリの workspace とまとめる | project |
| 作業の単位 | workspace（リポジトリ・作業・調査ごとの入れ物。worktree は任意） | workspace（git なら worktree とブランチそのもの。それ以外は folder workspace） |
| 見る目的ごとの束 | tab（workspace の中のレイアウト） | pane（tab group。分割で並べる） |
| 中身 1 つ | pane（実際の端末） | tab（terminal・editor・browser・diff・PR） |
| エージェント | agent（`agent start` で付けた名前か pane ID で名指し） | agent session（handle で名指し。名前では引けない） |
| 作業場所を消すと | `workspace close` は herdr の状態だけ閉じる。checkout は `worktree remove`、ブランチは消さない | worktree のディレクトリとブランチも消える（確認あり） |

### SKILL.md の言葉との対応

| SKILL.md の言葉 | herdr backend（今） | Orca backend の候補 |
|---|---|---|
| 作業場所（入れ物） | workspace（`default_cwd` に何個でも作れる） | 案 A: workspace ／ 案 B: folder workspace の中の tab |
| git の worktree を用意する（任意の操作） | 作業場所とは別。worker が作る（`herdr worktree create` でも作れる） | 案 A: 作業場所を作ることそのもの ／ 案 B: 別の操作 |
| 起動先 | root pane の ID | terminal の handle |
| セッション名 | `agent start <name>` の名前で直接名指し | 名前の仕組みが無い。tab の名前 → handle → `paneKey` と、送るたびに引き直す |
| 状態 | working ／ blocked ／ done・idle | working ／ blocked・waiting ／ done |
| 再起動のあと | server を止めるとプロセスは終わる | handle が変わる。プロセスは daemon が持ち続ける |
| 作業場所を閉じる | git に触らない | 案 A: worktree とブランチも消える |

### 定義のしかたの候補

- **案 A（1 セッション = 1 workspace。Orca の作りに寄せる）**: 調査・固定のセッション・orchestrator は `default_cwd` の folder workspace、PR を作る worker は worktree の workspace。
  - 閉じるとブランチが消えるので、共通の制約「マージされていないブランチは削除しない」とぶつかる。backend に「閉じる前にマージ済みかを確かめる」か「ブランチを残す設定にする」手順が要る。
  - worktree の置き場所が config の `constraints` と合わない。同じフォルダに folder workspace を何個も作れるかは未確認。
- **案 B（1 セッション = 1 tab。今の herdr の使い方に寄せる）**: `default_cwd` の folder workspace を 1 つ作り、その中にセッションごとの tab を並べる。worktree は今どおり worker が `github-pr-writing` で作る。
  - 今の herdr にいちばん近い。ただし Orca の tab は herdr の pane と同じ「中身 1 つ」の層で、セッションのまとまりが見えにくく、Orca の作りから外れる。
- **案 C（役割で分ける。2026-12-17 に新しく考えた案）**: SKILL.md の「作業場所を作る」に、入力「ブランチ（任意）」を足す。
  - ブランチがあれば worktree の workspace（herdr は `herdr worktree create`、Orca は `orca worktree create`）。無ければ入れ物（herdr は `herdr workspace create`、Orca は folder workspace の中の tab）。
  - herdr にも worktree の workspace があるので、2 つの backend を同じ言葉で書ける。SKILL.md 側の差は入力 1 つだけ。
  - herdr 側も、今の運用（worktree は worker が作る）から少し変わる。閉じるときのブランチの扱い（herdr は git に触らない、Orca は消える）は backend ごとに書き分けが要る。
- 2026-12-17 の時点で推すなら案 C。ただし 12/16 の「移行しない」の理由のうち、workspace の扱い・権限・名指しの 3 つは、この整理でもまだ効く。

### 概念の比較からは出てこない差

backend に書く必要があるが、構成要素の比較では見えない差。詳しくは上の「移行のコストが大きい・ぶつかる点」。

- 権限: Orca の既定は claude を `--dangerously-skip-permissions` で起動する。確認待ちを conductor に上げる流れの前提が崩れる。
- `--agent` の渡し方: `agent launch` では渡せず、`terminal create --command` になる（起動の形が 2 通り）。
- Orca の orchestration: coordinator と worker の仕組みが 3 層とぶつかる。使わないと backend に明記する必要がある。
- `~/.claude/settings.json` への hook の書き込みと、作業場所を消すと会話の履歴を消しうる設定: 日報や振り返りの材料に関わる。

## 出典

Orca のドキュメントとソース（タグ v1.4.311）:

- 用語: https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/model/worktrees.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/model/agents-sessions.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/model/tabs-panes-splits.mdx
- CLI: https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/cli/reference.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/cli/orchestration.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/cli/automations.mdx
- エージェントと権限・hook: https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/agents/supported.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/agents/claude-code.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/agents/hooks-memory.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/agents/hibernation.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/agents/native-chat.mdx
- 設定・通知・テレメトリー・bot: https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/settings.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/notifications.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/telemetry.mdx 、https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/bots/security.mdx
- 言葉が混ざる点: https://github.com/stablyai/orca/blob/v1.4.311/docs/site/content/docs/migrate-from-conductor.mdx
- ソース: https://github.com/stablyai/orca/blob/v1.4.311/src/cli/specs/agent-launch.ts 、https://github.com/stablyai/orca/blob/v1.4.311/src/cli/specs/terminal-send.ts 、https://github.com/stablyai/orca/blob/v1.4.311/src/main/claude/hooks/hook-settings.ts
- Orca 同梱の skill: https://github.com/stablyai/orca/blob/v1.4.311/skills/orca-cli/SKILL.md 、https://github.com/stablyai/orca/blob/v1.4.311/skills/orchestration/SKILL.md

herdr の公式ドキュメント（v0.9.5。「概念の比較から見た herdr backend との差」で使った）:

- https://github.com/herdrdev/herdr/blob/v0.9.5/docs/next/website/src/content/docs/concepts.mdx 、https://github.com/herdrdev/herdr/blob/v0.9.5/docs/next/website/src/content/docs/cli-reference.mdx 、https://github.com/herdrdev/herdr/blob/v0.9.5/docs/next/website/src/content/docs/session-state.mdx
