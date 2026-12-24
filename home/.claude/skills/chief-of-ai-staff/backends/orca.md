# backend: orca

SKILL.md の操作を、Orca（GUI の Agent IDE。CLI は `orca`）でどう行うか。SKILL.md の用語との対応と、操作ごとのコマンド、はまりやすい点をまとめる。

- 「確認済み（日付、版）」は、その版の Orca を macOS で動かして確かめたもの。「help」は `orca <コマンド> --help`（1.4.321）に書いてあること。どちらでもないものには「未確認」と書く。
- Orca は更新が速い。版が変わったら `--help` で形を確かめ直す。
- 検討の経緯と、採らなかった案は `ideas/orca-backend.md` にある。

## 用語の対応

| SKILL.md の用語 | Orca |
|---|---|
| まとまり | folder workspace。`default_cwd` を `--kind folder` で登録した project の下に作る。CLI では `worktree` のサブコマンドで扱うが、git の worktree もブランチもできない |
| まとまりの識別子 | `worktreeId`（`<repoId>::<パス>::workspace:<uuid>`）。`--worktree "id:<worktreeId>"` の形で渡す |
| まとまりの状態 | `orca worktree ps` の `status`。中に確認待ちがあると `permission`。ほかの値の意味は未確認なので、中のセッションを 1 つずつ見る |
| 作業場所 | まとまりの中の terminal の tab。1 つの tab に 1 つのセッション |
| 作業場所の識別子 | terminal の handle（`term_<uuid>`） |
| 表示名 | workspace の `displayName`（まとまり）、tab の名前（作業場所） |
| 起動先 | terminal の handle（作業場所の識別子と同じ） |
| エージェント（ツールの種類） | `terminal create --command` に書くコマンド（今は `claude`） |
| 委任先のセッション（orchestrator、worker） | `orca agent list` の 1 行 |
| セッション名 | 無い。「まとまりの表示名 + tab の名前」で代える（下の「セッション名の読み替え」） |
| 状態「作業中」 | `working` |
| 状態「終わった・入力待ち」 | `done`（起動したばかりで、まだプロンプトを受けていないものも `done`） |
| 状態「確認待ち」 | `waiting`。`blocked` も確認待ちとして扱う（help に、どちらも人を待っている状態で、どちらになるかはエージェントによる、とある） |

- 状態の `working`・`done`・`waiting` は、claude で出ることを確認済み（2026-12-23、1.4.321）。`blocked` は出たことがない。

Orca での置き方（SKILL.md の「用語と操作」にある、まとまりの 4 種類）と、セッション名の読み替え:

| まとまり（workspace の表示名） | 中の作業場所（tab の名前） | SKILL.md などでのセッション名 |
|---|---|---|
| テーマ: `<orchestrator.display_prefix><theme>` | `orch` | `<orchestrator.display_prefix><theme>` |
| 同じ | `<task>`（その orchestrator の worker） | `<theme>-<task>` |
| `groups.tasks_display_name` | `<task>`（conductor が直接任せる worker） | `<task>` |
| `groups.fixed_display_name` | `fixed_agents.<役割>.display_name` | `fixed_agents.<役割>.name` |
| `self_display_name` | conductor 自身 | 無い |

- セッション名の文字列から、まとまりと tab を割り出さない（`<theme>` にも `<task>` にも `-` が入るので、切れ目が決まらない）。自分が持っている `<theme>` と `<task>` から、表の 2 つの名前を組み立てる。
- Orca は、まとまりの表示名も tab の名前も、重なりを断らない（確認済み 2026-12-24、1.4.321）。作る前に、同じ名前が無いことを確かめる。

## 前提と注意

- Orca のアプリが動いていること。`orca status --json` の `.result.runtime.reachable` が `true` なら使える。動いていなければ、ユーザーに起動を頼む。CLI は Orca の外の端末からも使える（確認済み 2026-12-23、1.4.321）。
- Orca は起動すると、`~/.claude/settings.json` に、状態を知るための hook（16 種類のイベント）と `statusLine` を書き込む（確認済み 2026-12-23、1.4.321）。
  - 上の「状態」は、この hook から来る。消すと状態が見えなくなる見込み（未確認）。
  - `settings.json` が dotfiles への symlink だと、dotfiles に差分が出る。同じ場所に `settings.json.bak` もできた。
- エージェント定義（`~/.claude/agents/<definition>.md`。作業ディレクトリのリポジトリの `.claude/agents/` でもよい）が要る。無いと、claude は `--agent '<definition>' not found` を出して起動せず、シェルだけの tab が残る（確認済み 2026-12-23、1.4.321）。
- **初めてのディレクトリでは、フォルダを信頼するかの確認で止まることがある。** 答えずに、ユーザーに伝える（下の「エージェントを起動する」）。`default_cwd` と `fixed_agents.advisor.consult_dir` は、使い始める前にユーザーが一度 claude を起動して答えておくとよい。
- **Orca の orchestration（`orca orchestration …`）は使わない。** 待ち方は、報告ファイルと状態を見る形にする（下の「状態を待つ」）。
  - 理由: `worker_done` は届いたが、割り当てた側の claude は 2 回とも自動で起きなかった（約 2 分 20 秒と約 1 分待った。確認済み 2026-12-23、1.4.321。原因と、もっと待てば起きるかは未確認）。
  - Orca の help は、ほかのエージェントへの連絡に `orchestration send` を勧め、`terminal send` を使わないよう書いている。この skill の委任先は Orca の受信箱を読まないので、`terminal send` を使う。
- **`orca agent launch` は使わない。** `--agent <definition>` を claude に渡せず、Orca の Agent permissions の既定が付くため（1.4.310 で `--dangerously-skip-permissions` が付いた。確認済み 2026-12-16）。
- git の worktree は Orca に作らせない（下の「git の worktree を用意する」）。

### conductor と orchestrator の両方が使う

- 下の操作は、conductor も orchestrator も使う。どのセッションが作ったまとまり・作業場所かは、一覧からは見分けられない。表示名と、下の「自分のまとまりと作業場所」で見分ける。
  - orchestrator は、自分のまとまり（`$ORCA_WORKTREE_ID`）の中の、自分が作った tab だけを操作する。例外は advisor への相談（下の「advisor に相談する」）。worker も同じ。
  - 固定のセッション（tracker、wiki）への送信は、conductor だけが行う（conductor.md の「固定のセッション」）。
  - advisor への送信は、orchestrator と worker だけが行う。conductor は送らない。
- 表示を動かさない。`--focus`、`--activate`、`--run-hooks`、`orca open`、`orca terminal switch` を使わない。
  - 付けなければ、`worktree create` と `terminal create` で最前面のアプリは変わらなかった（確認済み 2026-12-23、1.4.321）。
- 確認待ちの tab に、キーも文も送らない。答えるのはユーザー。確認待ちの作業場所があるときは、「その tab を開いたら、画面を読んでから答える」ことをユーザーに伝える。

## 困ったときの参照

- `orca --help`、`orca <コマンド> --help`。版に合った手引きは `orca skills get orca-cli`。
- ドキュメント: https://github.com/stablyai/orca/tree/main/docs/site/content/docs

## 操作

### 共通の関数

handle は Orca の終了のしかたによって使えなくなるので（下の「Orca を再起動したあと」）、控えない。送る・読む・閉じる直前に、名前から引き直す。
次の内容を、Write ツールで自分のスクラッチパッドに `orca-fn.sh` として保存する（`CWD` は `default_cwd` の絶対パスに書き換える）。Bash の呼び出しをまたぐと関数は消えるので、毎回、頭で `. <スクラッチパッド>/orca-fn.sh` と読み込む。

```sh
# orca-fn.sh
CWD=<default_cwd の絶対パス>

# default_cwd の project の repoId。REPO に入れる
orca_repo() {
  orca repo list --json | jq -er --arg p "$CWD" '
    if .ok != true then error("一覧を取れない: \(.error.code)") else . end
    | [.result.repos[] | select(.path == $p and .kind == "folder") | .id]
    | if length == 1 then .[0] else error("project が \(length) 件") end'
}

# orca_group <まとまり> → worktreeId
orca_group() {
  orca worktree list --repo "id:$REPO" --limit 1000 --json | jq -er --arg g "$1" '
    if .ok != true or .result.truncated then error("一覧を取れない: \(.error.code)") else . end
    | [.result.worktrees[] | select(.displayName == $g and (.id | contains("::workspace:"))) | .id]
    | if length == 1 then .[0] else error("まとまりが \(length) 件") end'
}

# orca_find <まとまり> <tab> → "<handle> <paneKey>"
orca_find() {
  local w
  w=$(orca_group "$1") || return 1
  orca terminal list --worktree "id:$w" --limit 1000 --include-visual-layouts --json | jq -er --arg t "$2" '
    if .ok != true or .result.truncated then error("一覧を取れない: \(.error.code)") else . end
    | [(.result.visualLayouts // [])[] | .. | objects | select(has("panes") and .title == $t) | .tabId] as $tabs
    | [.result.terminals[] | select(.tabId as $i | $tabs | index($i)) | "\(.handle) \(.tabId):\(.leafId)"]
    | if length == 1 then .[0] else error("作業場所が \(length) 件") end'
}

# orca_state <まとまり> <tab> → working / done / waiting / blocked。セッションがいなければ none
orca_state() {
  local r st
  r=$(orca_find "$1" "$2") || return 1
  st=$(orca agent list --json | jq -er --arg k "${r#* }" '
    if .ok != true then error("一覧を取れない: \(.error.code)") else . end
    | [.result.agents[] | select(.paneKey == $k) | .state]
    | if length == 1 then .[0] else "none" end') || return 1
  # 起動の途中の確認（フォルダの信頼など）は、agent list に出ないことがある
  if [ "$st" = none ]; then
    st=$(orca terminal show --terminal "${r%% *}" --json | jq -er '
      if .ok != true then error("端末を見られない: \(.error.code)")
      elif (.result.terminal.agentWait.reason // "") | startswith("agent-trust") then "waiting" else "none" end') || return 1
  fi
  echo "$st"
}

# orca_ready <まとまり> <tab> → 起動したばかりのセッションが done になるのを、60 秒まで待つ
orca_ready() {
  local st i
  for i in $(seq 1 30); do
    st=$(orca_state "$1" "$2" 2>/dev/null)
    case $st in
      done) echo "$st"; return 0 ;;
      waiting|blocked) echo "確認待ち: $st"; return 3 ;;
    esac
    sleep 2
  done
  echo "起動を確かめられない: ${st:-引けない}"; return 2
}

# orca_send <まとまり> <tab> <文> → done のときだけ送る
orca_send() {
  local r st
  st=$(orca_state "$1" "$2") || return 1
  if [ "$st" != done ]; then echo "送らない（状態: ${st}）" >&2; return 1; fi
  r=$(orca_find "$1" "$2") || return 1
  orca terminal send --terminal "${r%% *}" --text "$3" --enter --wait-submit 10 --json | jq -e '
    if .ok != true then error("送れない: \(.error.code)")
    else {stages: .result.send.prompt.stages, warnings: .result.warnings} end'
}

# orca_wait <まとまり> <tab> <報告のパス> <上限の秒数> [間隔の秒数]
#   0: 報告があり、done   2: 時間切れ   3: 確認待ち   4: セッションがいない
orca_wait() {
  local st end miss=0 ask=0 gap=${5:-20}
  end=$(( $(date +%s) + $4 ))
  while [ "$(date +%s)" -lt "$end" ]; do
    st=$(orca_state "$1" "$2" 2>/dev/null)
    case $st in
      working) miss=0; ask=0 ;;
      done) miss=0; ask=0; if [ -f "$3" ]; then echo "終わった: $3"; return 0; fi ;;
      waiting|blocked) miss=0; ask=$((ask + 1)); if [ "$ask" -ge 2 ]; then echo "確認待ち: $1 / $2"; return 3; fi ;;
      *) ask=0; miss=$((miss + 1)); if [ "$miss" -ge 3 ]; then
           echo "セッションがいない: $1 / $2"; ls -l "$3" 2>/dev/null || echo "報告なし"; return 4; fi ;;
    esac
    sleep "$gap"
  done
  echo "時間切れ（状態: ${st:-引けない}）"; ls -l "$3" 2>/dev/null || echo "報告なし"; return 2
}

REPO=$(orca_repo) || echo "REPO を引けない。下の操作をしない" >&2
```

- 確かめた範囲（2026-12-24、1.4.321。zsh と macOS の bash 3.2 の両方）:
  - 実物の tab で確かめた: 0 件・1 件・2 件の引き分け、`waiting` と `none` の見分け、`orca_ready` の 3 と 2、`orca_send` が `waiting` と `none` に送らないこと、`orca_wait` の 3 と 4。
  - 実物の claude（エージェント定義なし）で確かめた（`orca_ready` の 0 と `orca_wait` の 0・2 は zsh と bash 3.2。送信は zsh だけ）: `orca_ready` の 0、`orca_send` が `done` に送るところ（`turn_started` まで出た。同じセッションへの 2 回目も）、`orca_wait` の 0 と 2。
  - `--agent orchestrator` と `--agent advisor` を付けた claude でも、起動から報告までの往復を確かめた（zsh。orchestrator が自分のまとまりに worker を作り、待って、検証するところまで）。
- 0 件か 2 件以上のときは、エラーを出して 0 以外で終わる。そのときは送らず・閉じずに止まり、一覧を見る。
- tab の名前は `.result.visualLayouts` の中の `title` で探す。`.result.terminals[].title` は、`terminal rename` のあとも古い名前のままのことがあった（確認済み 2026-12-24、1.4.321）。
- まとまりは `path:` で指定しない。同じパスに複数並ぶため、どれを指すか決まらない。
- 1 つの tab を分けて端末を足すと、`orca_find` が 2 件になって止まる。ログやテストを見る端末は、別の名前の tab にする。

### default_cwd を登録する（最初の 1 回だけ）

```sh
orca repo add --path <default_cwd の絶対パス> --kind folder --json
```

- **必ず CLI で、`--kind folder` を付けて登録する。** 画面の「Add project」から親のフォルダを足すと、中の git のリポジトリも取り込み、workspace を作るたびに worktree ができることがある（ドキュメントの読み取り。未確認）。
- 登録すると、フォルダ自体の項目（表示名はフォルダ名）も一覧に 1 つ出る。これは `worktree rm` では消せない（help）。まとまりとしては使わない。
- 登録を外すのは `orca project setup-delete --setup <repoId> --json`。フォルダ自体の項目が残るので `--force` を求められる（確認済み 2026-12-23、1.4.321）。ユーザーに言われない限り外さない。

### 自分のまとまりと作業場所

Orca は、tab の中で動くプロセスに、自分の居場所を環境変数で渡す（確認済み 2026-12-24、1.4.321）。

```sh
echo "$ORCA_WORKTREE_ID" "$ORCA_TERMINAL_HANDLE" "$ORCA_PANE_KEY"
```

- 自分のまとまり・作業場所は、表示名ではなく、これで見分ける。空なら、Orca の外で動いている。
- `orca worktree current` は使わない。同じパスにまとまりが 2 つ以上あると `selector_ambiguous` で失敗する（確認済み 2026-12-24、1.4.321）。
- `env | grep ORCA` の出力を、報告やログに貼らない（hook のトークンが入っている）。

### まとまりの一覧を見る

```sh
orca worktree ps --limit 1000 --json | jq -r --arg r "$REPO" '
  .result.worktrees[] | select(.repoId == $r and (.worktreeId | contains("::workspace:")))
  | [.displayName, .status, .worktreeId] | @tsv'
```

- 自分のまとまりは、`worktreeId` が `$ORCA_WORKTREE_ID` と同じもの。
- `status` が `permission` なら、中に確認待ちのセッションがある（確認済み 2026-12-24、1.4.321）。起動の途中の確認（フォルダの信頼）で止まっていても、`active` のままのことがある。`active`・`inactive` は、セッションが終わったかどうかの判断には使わない。下の「セッションの一覧を見る」で 1 つずつ見る。

### まとまりの表示名を付け直す

```sh
orca worktree set --worktree "id:<worktreeId>" --display-name <新しい表示名> --json
```

- 確認済み（2026-12-24、1.4.321）: folder workspace の表示名が変わり、`worktreeId` と中の tab はそのまま。
- 同じ表示名がすでにあっても、断られずに重なる。先に一覧で確かめる。

### まとまりを作る

```sh
. <スクラッチパッド>/orca-fn.sh
# 1. 同じ表示名が無いことを確かめる（「まとまりが 0 件」なら作ってよい）
orca_group <まとまりの表示名>
# 2. まとまりを作る
W=$(orca worktree create --repo "id:$REPO" --name <まとまりの表示名> --no-parent --json | jq -er '.result.worktree.id') && echo "$W"
# 3. 一緒にできた空のシェルの tab の handle を控える（この呼び出しの続きでだけ使う）
orca terminal list --worktree "id:$W" --json | jq -r '.result.terminals[] | [.handle, .title, .agentIdentity] | @tsv'
# 4. 最初の作業場所を作り、エージェントを起動する（下の「エージェントを起動する」）
# 5. 空のシェルの tab を閉じる
orca terminal show --terminal <3. の handle> --json | jq '.result.terminal | {worktreeId, title, preview}'
orca terminal close --terminal <3. の handle> --tab --json
```

- まとまりを作ると、フォルダ名の付いた空のシェルの tab が 1 つ付く（確認済み 2026-12-23、1.4.321）。最初の作業場所には使わず、エージェントの tab を作ってから閉じる。
  - 閉じる前に、3. で出たのが 1 つだけで、`agentIdentity` が空、`preview` がプロンプトだけであることを確かめる。違っていたら閉じない。
- 作業ディレクトリは、どのまとまりも `default_cwd` になる。違うディレクトリで動かすセッションは、起動のコマンドで `cd` する。
- `--no-parent` を付ける。付けないと、呼んだところの workspace の子として記録される（help）。

### まとまりを閉じる

```sh
. <スクラッチパッド>/orca-fn.sh
W=$(orca_group <まとまりの表示名>) && echo "$W"
# 1. 中の状態を見る
orca agent list --worktree "id:$W" --json | jq -r '.result.agents[] | [.title, .state] | @tsv'
orca terminal list --worktree "id:$W" --json | jq -r '.result.terminals[] | [.handle, .title] | @tsv'
# 2. 閉じてよければ、中の tab を全部閉じてから、まとまりを消す
orca terminal close --worktree "id:$W" --all --json
orca worktree rm --worktree "id:$W" --json
```

- 起動の途中の確認で止まっているセッションは、1. の `agent list` に出ないことがある。出ていない tab は `orca_state` で見る。
- 中のセッションは、確認なしで終わる。`working`・`waiting`・`blocked` のものがあれば閉じない。
- まとまりを消した直後に、フォルダ自体の項目（表示名はフォルダ名）に、空のシェルの tab が 1 つできていたことがある（1 回。2026-12-24、1.4.321。画面でそのまとまりを開いていたためかは未確認）。中のセッションはいない。まとまりとは別なので、そのままでよい。
- フォルダも、同じフォルダのほかのまとまりも残る。git には触らない（確認済み 2026-12-23、1.4.321）。
- **`--force` を付けない。** 断られたら、理由をユーザーに伝える。
- 閉じてよいのは、conductor がユーザーに聞いたテーマのまとまりだけ。`fixed` と conductor のまとまりは閉じない。

### 作業場所の一覧を見る

```sh
. <スクラッチパッド>/orca-fn.sh
# まとまり 1 つ。orchestrator は W="$ORCA_WORKTREE_ID" でよい
W=$(orca_group <まとまりの表示名>)
orca terminal list --worktree "id:$W" --limit 1000 --include-visual-layouts --json | jq -r '
  (.result.visualLayouts // [])[] | .. | objects | select(has("panes")) | [.title, .tabId] | @tsv'
orca agent list --worktree "id:$W" --json | jq -r '.result.agents[] | [.paneKey, .state, .title] | @tsv'
```

- 作業場所と状態は、`tabId` と `paneKey`（`<tabId>:<leafId>`）の頭で結びつける。名前が分かっていれば `orca_state <まとまり> <tab>` で済む。
- `agent list` に出ない tab は、シェルだけの tab（claude が起動していないか、終わった）か、起動の途中の確認で止まっている tab。`orca_state` で見分ける。
- 全部を見るときは、`--worktree` を外す。ユーザーが自分で開いた workspace や tab も出る。
- 自分の作業場所は、`$ORCA_TERMINAL_HANDLE` で見分ける。

### 作業場所の表示名を付け直す

```sh
orca terminal rename --terminal <handle> --title <新しい表示名> --json
```

- 結果の `.result.rename.title` を見る。一覧で確かめるときは `visualLayouts` の側を見る（上の「共通の関数」）。
- 同じまとまりに同じ名前の tab があっても、断られずに重なる（確認済み 2026-12-24、1.4.321）。

### 作業場所を作る

**次の「エージェントを起動する」と 1 つのコマンドにまとまる。** `terminal create` が tab を作り、`--command` でエージェントを起動する。起動先だけを先に作る手順は無い。

- 作る前に `orca_group` でまとまりを引き直し、`orca_find <まとまり> <tab>` が「作業場所が 0 件」になることを確かめる。
- 結果の `.result.terminal.handle` が、作業場所の識別子で起動先。
- 作業ディレクトリは `default_cwd`。変えるときは `--command` の頭で `cd` する。

### エージェントを起動する

上の「作業場所を作る」と 1 つのコマンドにまとまる。

```sh
. <スクラッチパッド>/orca-fn.sh
W=$(orca_group <まとまりの表示名>) && echo "$W"
# タスクごとの worker
orca terminal create --worktree "id:$W" --title <task> --command "claude --permission-mode auto" --json
# orchestrator（tab の名前は orch）、固定のセッション
orca terminal create --worktree "id:$W" --title <表示名> --command "claude --permission-mode auto --agent <definition>" --json
# config に model があれば、--model も渡す。作業ディレクトリが違う advisor は、cd してから起動する（先に mkdir -p しておく）
orca terminal create --worktree "id:$W" --title <fixed_agents.advisor.display_name> --command "cd <consult_dir の絶対パス> && claude --permission-mode auto --agent <fixed_agents.advisor.definition> --model <fixed_agents.advisor.model>" --json
# 入力を受け付けられるようになるのを待つ
orca_ready <まとまりの表示名> <tab の名前>
```

- 確認済み（2026-12-23・24、1.4.321）: 書いた引数のまま起動し、`--dangerously-skip-permissions` は付かない。Orca が `--plugin-dir <orca-agent-view>` を足す。`cd` も効く。
- `terminal create` は、claude の準備を待たずに返る。`orca_ready` が 0 で終わってから送る。
- `orca_ready` が 3 で終わったら、確認の画面で止まっている。画面を読み（下の「出力を読む」）、ユーザーに伝える。勝手に答えない。
  - フォルダの信頼の確認は「No, exit」が選ばれた状態で出る。そのまま Enter を押すと claude が終わることも、ユーザーに伝える。答えたあとは、もう一度 `orca_ready` で待つ（確認済み 2026-12-24、1.4.321、claude 2.1.352。答えが済んだフォルダでは、2 つ目の claude は止まらなかった）。
  - 信頼済みでないディレクトリでは「Quick safety check」（このフォルダを信頼するか）で止まり、`agent list` に `waiting` と出るときと、一覧に出ないときがあった。どちらでも `terminal show` の `agentWait.reason` は `agent-trust-workspace` になるので、`orca_state` はこれも見て `waiting` を返す（確認済み 2026-12-24、1.4.321）。前の日の試験では同じ形のフォルダで出なかった。違いの理由は未確認。
- 2 で終わったら、画面を読む。claude が起動に失敗していると、シェルだけの tab が残っている。その tab を閉じてから作り直す。

### セッションの一覧を見る

```sh
orca agent list --json | jq -r '.result.agents[] | [.workspace, .title, .state, .paneKey] | @tsv'
```

- 固定のセッションが生きているかは、`orca_state <groups.fixed_display_name> <表示名>` で見る。`none` か「0 件」なら生きていない。
- claude が終わると、tab が残っていても、この一覧からはすぐ消える（確認済み 2026-12-24、1.4.321）。
- 休止（Sleep）させた workspace のセッションは、`done` のまま一覧に残る（help。未確認）。一覧の `done` だけで、送れるとは決めない。

### プロンプトを送る

```sh
. <スクラッチパッド>/orca-fn.sh
orca_send <まとまりの表示名> <tab の名前> "<文>"
```

- 送るのは `done` のときだけ。`none` の tab に送ると、文がシェルに打ち込まれて実行されるので、`orca_send` は送らずに止まる。
- 結果の `stages` に `turn_started` があれば、始まっている。`input_accepted` だけのときは、送り直さずに「出力を読む」で確かめる。
  - 相手がすぐに始めても `input_accepted` だけのことがある。そのとき `warnings` は `--retry-request` を付けた送り直しを勧めるが、従わない。3 回とも文は届いていた（確認済み 2026-12-24、1.4.321。1 回は、送った直後に相手が許可の確認で止まったとき）。
- 確認待ちの相手には `agent_prompt_blocked` で断られ、何も届かない（確認済み 2026-12-23・24、1.4.321）。答えずに、ユーザーに伝える（orchestrator は報告に書いて止まる）。
- 作業中のセッションに送ると、今のターンのあとに処理された（確認済み 2026-12-16、1.4.310）。それでも `done` を待ってから送る。
- `/clear` も同じ方法で送る（確認済み 2026-12-16、1.4.310。handle は変わらず、`orcaSessionId` は変わる）。

### 出力を読む

```sh
. <スクラッチパッド>/orca-fn.sh
r=$(orca_find <まとまりの表示名> <tab の名前>) && orca terminal read --terminal "${r%% *}" --screen --json | jq -r '.result.terminal.tail[]'
# 画面より前の出力も見るとき
r=$(orca_find <まとまりの表示名> <tab の名前>) && orca terminal read --terminal "${r%% *}" --limit 400 --json | jq -r '.result.terminal.tail[]'
```

- 確認待ちの中身は `--screen` で読める（確認済み 2026-12-23、1.4.321）。
- `--screen` を付けないと、描き直しの断片が混ざる（help）。

### 状態を待つ

Bash の `run_in_background` で動かす。

```sh
. <スクラッチパッド>/orca-fn.sh
orca_wait <まとまりの表示名> <tab の名前> <報告の絶対パス> 3600
```

- 報告ファイルがあり、状態が `done` になったら 0 で終わる。報告が無いあいだは `done` でも待ち続ける（orchestrator は worker を待つ間 `done` に見えるため）。
- 上限（4 つ目の引数。秒）は、作業の長さに合わせる。2（時間切れ）なら、もう一度待てばよい。
- 3（確認待ち）は、続けて 2 回見えたとき。「出力を読む」で中身を見て、ユーザーに伝える。
- 4（セッションがいない）は、続けて 3 回引けなかったとき。tab が閉じた、claude が終わった、Orca が止まった、のどれか。`orca status --json` と作業場所の一覧で見分ける。
  - Orca を再起動した直後は、作業中の claude が生きていても 4 になることがある（下の「Orca を再起動したあと」）。作り直す前に、画面を読んで確かめる。
- 往復のたびに、報告のパスを新しくする（同じパスだと、前の報告ですぐ抜ける）。
- `orca terminal wait --for tui-idle` は使わない。確認待ちのあいだは抜けず、時間切れ（`timeout`）になる（確認済み 2026-12-23、1.4.321）。

### 作業場所を閉じる

```sh
. <スクラッチパッド>/orca-fn.sh
orca_state <まとまりの表示名> <tab の名前>
r=$(orca_find <まとまりの表示名> <tab の名前>) && orca terminal close --terminal "${r%% *}" --tab --json
```

- 中のセッションも終わる。確認は出ない。状態が `working`・`waiting`・`blocked` なら閉じない。
- **最後の tab を閉じても、まとまりは残る**（確認済み 2026-12-24、1.4.321。空のまとまりに、また tab を作れる）。
  - だから、`fixed` の固定のセッションを作り直すときは、古い tab を閉じてから新しい tab を作る（conductor.md の「固定のセッション」にある、先に新しい作業場所を作る順は要らない）。
  - `tasks` は、空になっても残しておき、次に使う。
- 自分が作っていない tab とまとまりは、ユーザーに言われない限り閉じない。
- orchestrator は、自分の tab（`orch`）を閉じない。自分が作った worker の tab は、orchestrator.md の「worker の作業場所を閉じる」の条件をすべて満たすときだけ閉じてよい。

### Orca を再起動したあと

終了のしかたで変わる。まとまりは、どちらでも表示名も `worktreeId` も残る。

| 終了のしかた | tab と、中の claude |
|---|---|
| 通常の終了（Cmd+Q） | 残る。daemon が端末を持ち続け、作業中の claude も動き続ける。起動し直すと、同じ tab と会話に戻る（確認済み 2026-12-24、1.4.321。2 回。Cmd+Q と同じ終了を、AppleScript の `quit` で行った。handle も `paneKey` も変わらなかった） |
| 「完全に終了…」（Quit Completely） | 残らない。全部の tab を閉じ、claude を止めてから終わる（公式の文書 `model/session-restore.mdx`。自分では試していない） |
| Mac の再起動 | tab は戻るが、claude は終わっている（公式の文書。未確認） |

- 2026-12-23 の試験で tab と claude が残らなかったのは、「完全に終了…」と同じ終わり方だったためとみられる。daemon のログに、終了の直前に全部の端末を閉じた記録（`operator_close`）と、daemon 自身の終了がある。どの操作で終了したかの記録は無い。このときは、前の handle が `terminal_handle_stale` で失敗した（確認済み 2026-12-23、1.4.321）。
- **委任先のセッションを残したいときは、「完全に終了…」を使わないよう、ユーザーに伝える。**
- 通常の終了のあとでも、作業中だった claude は、次に状態が変わるまで `agent list` に出ず、`orca_state` が `none`、`orca_wait` が 4 になることがある（確認済み 2026-12-24、1.4.321。起動から約 17 秒は `none` で、約 25 秒後には `working` に戻り、報告もできた）。`none` でも、すぐに作り直さない。「出力を読む」で画面を見て、claude の画面なら待ち直す。
- 画面にも claude がいなければ、残っているまとまりの中に作業場所を作り直す。orchestrator には、テーマのメモを読ませて再開させる。
- まとまりは作り直さない（同じ表示名が重なる）。

### advisor に相談する（orchestrator と worker）

`advisor-consult.md` の「相談の形」の手順 3〜4 を、Orca で行う。先に、上の「共通の関数」を自分のスクラッチパッドに保存する（worker は、この節と「共通の関数」「出力を読む」だけを読めばよい）。
`<fixed>` は config の `groups.fixed_display_name`、`<advisor>` は `fixed_agents.advisor.display_name`。

```sh
. <スクラッチパッド>/orca-fn.sh
# 1. advisor が生きているかを見る。none か 0 件なら、送らずに報告に書いて止まる（起動は conductor の役目）
orca_state <fixed> <advisor>
# 2. 待ち始めの時刻（秒）を出して控える。Bash の呼び出しをまたぐと変数は消えるので、出た数字を 3. と 5. に書き入れる
date +%s
# 3. done になるのを、待ち始めから 20 分まで待つ。最後に出た状態が done でなければ（空は、引けなかった）、送らずに報告に書いて止まる
end=$((<待ち始めの秒> + 1200)); while [ "$(date +%s)" -lt "$end" ]; do st=$(orca_state <fixed> <advisor>); [ "$st" = working ] || break; sleep 15; done; echo "$st"
# 4. 送る。stages に turn_started があるかを見る。無ければ、「出力を読む」で確かめる（送り直さない）
orca_send <fixed> <advisor> "相談 <質問の絶対パス> を読んで、答えを <答えの絶対パス> に書いてください。"
# 5. 答えのファイルを待つ。30 秒おきに見て、待ち始めから 20 分で諦める。advisor が続けて 2 回、確認待ちか、いない状態なら、そこで止まる
end=$((<待ち始めの秒> + 1200)); n=0; while [ "$(date +%s)" -lt "$end" ]; do [ -f <答えの絶対パス> ] && break; st=$(orca_state <fixed> <advisor> 2>/dev/null); case $st in working|done) n=0 ;; *) n=$((n + 1)); [ "$n" -ge 2 ] && break ;; esac; sleep 30; done; ls -l <答えの絶対パス> 2>/dev/null || echo "答えなし（advisor の状態: ${st:-引けない}）"
```

- 確認済み（2026-12-24、1.4.321。`--agent advisor` で起動し、`fixed` にあたる別のまとまりに置いた）:
  - worker の claude から、質問のファイル、送信、答えのファイルまで通った。
  - advisor が作業中なら、3. が `done` になるまで待ってから送れた（91 秒待った）。
  - 2 つの worker が同時に待つと、ほぼ同時に送り、advisor の 1 つのターンにまとまって届いた。答えはそれぞれのファイルに分かれて書かれ、混ざらなかった（1 回）。
  - 送ったあとに advisor が許可の確認で止まると、5. は約 30 秒で止まった。すでに確認待ちなら、3. ですぐ分かり、`orca_send` も送らない。
- 3. と 5. は、Bash の `run_in_background` で動かしてよい。
- `orca_send` が `agent_prompt_blocked` か「送らない」で終わったら、報告に書いて止まる。advisor の確認待ちに答えない。
- 1 つの相談につき、送るのは 1 回だけ。続けて聞きたいことは、番号を 1 つ増やした新しい質問のファイルにする。
- conductor が advisor を作り直すとき（conductor.md の「4. 回収して報告する」の例外。ユーザーに聞いてから）は、`done` を確かめ、「作業場所を閉じる」→「エージェントを起動する」の順で行う。起動のあとに送らない。

### git の worktree を用意する（任意）

- Orca の worktree の機能は使わない。指示書に worktree のパスとブランチ名を書き、worker が `github-pr-writing` skill で作る（config の `constraints` の置き場所に従う）。
- git のリポジトリを Orca の project に登録しない。登録した project で `worktree create` をすると、Orca の置き場所（既定は `~/orca/workspaces/…`）に git の worktree とブランチができる（確認済み 2026-12-16、1.4.310）。
