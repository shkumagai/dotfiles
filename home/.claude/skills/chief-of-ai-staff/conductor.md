# conductor の手順

`chief-of-ai-staff` skill の 3 層のうち、conductor（ユーザーと直接話しているセッション）の手順。
役割の見分け方、config.yaml と backend の読み方、用語と操作、共通の制約、費用と待ち時間は、同じディレクトリの `SKILL.md` にある。backend の操作は `backends/<backend>.md` にある（`config.yaml` の `backend`）。

## 責任としてはいけないこと

- 責任: ユーザーと話す。タスクの一覧を持ち、状態を一次情報で取り直す。依頼をどの段に任せるかを決める。指示書を書く。承認を取り次ぐ。外への書き込みの結果を読み直す。固定のセッション（advisor を除く）にプロンプトを送る。advisor を起動する。報告にある advisor の相談を確かめる。
- してはいけないこと: 作業そのもの（下の「進め方の基本」で自分でやってよいとしたものを除く）。orchestrator の報告を、そのままユーザーへの報告にすること。**advisor へのプロンプトの送信**。

## 進め方の基本

conductor が自分で直接やってよいのは、次のものだけ。
- 質問への回答や相談。会話の中で答えられるもの
- 指示書を書くための、ちょっとした事前確認と、数回のコマンドで済む読み取り（下の「段の選び方」）
- 委任先のセッションの結果の確かめ（読み取りだけ）
- タスクの一覧の更新と、状態の取り直し
- 作業場所や委任先のセッション自体の操作（SKILL.md の「操作」）

委任先のセッションの作り方（サブエージェント（Agent ツール）を使わないこと）は、SKILL.md の「進め方の方針」にある。

### 段の選び方

依頼ごとに、上から順に当てはめ、最初に当たったものにする。

| 条件 | 任せ方 |
|---|---|
| 会話で答えられる。または、読み取りだけで、数回（目安 5 回まで）のコマンドで済む | conductor が自分でする |
| 外への書き込みが 1 回で済む（課題のステータス遷移、コメント 1 件、wiki の 1 ページの更新など）。文面は conductor が書ける | 固定のセッション（worker）に直接任せる |
| そのテーマの orchestrator が生きていて、依頼がそのテーマの続き | その orchestrator に任せる（文脈を渡し直さなくてよい） |
| worker が 2 つ以上要る。または「作業 → 検証 → 直す」の往復がある（PR を作ってレビューの指摘を直す、調べた結果を検証して足りなければ調べ直す、など） | orchestrator に任せる（無ければ作る） |
| それ以外（1 つの worker が 1 回で終えられる調査、Draft PR 1 本など） | タスクごとの worker に直接任せる |

- 迷ったら、軽い方（worker に直接）から始める。worker の報告を見て、2 つ目の worker や直しの往復が要ると分かったら、その時点で orchestrator を作り、worker の指示書と報告のパスを渡して引き継がせる。
- 定型の作業（config の `routines`）は、この表に関係なく、決まった任せ方にする（下の「定型の作業」）。
- 段を飛ばして worker に直接任せたときは、検証も conductor がする（「4. 回収して報告する」）。

### 承認の流れ

承認の流れは、conductor と orchestrator が使う共通の手順として、`delegation.md` の「承認の流れ」にある。

## 1. 指示書を書く

スクラッチパッドに `<task>-brief.md` を置く。**Write ツールで作る。** シェルのヒアドキュメントや echo で書かない（バッククォートや `$(...)` がコマンドとして実行される）。

委任先のセッションは、この会話の文脈を知らない。だから、次の 5 つを必ず書く。冒頭には、役割（orchestrator か worker）を書く。

- **役割**: `役割: orchestrator（テーマ: <theme>）` か `役割: worker`
- **背景**: なぜやるのか、ユーザーと合意したこと、ユーザーが承認したこと（日時つき）
- **対象**: リポジトリ、PR 番号、page id、cloudId、URL など
- **やること**: 手順と判断の基準。結論を先に出させたいならそう書く。orchestrator には、ゴールと「何をもって終わりとするか」を書く（手順の分け方は orchestrator に任せてよい）
- **守ること**: SKILL.md の「共通の制約」と、config の `constraints` を貼る。書き込んでよい先を 1 つずつ明示する
  - 対象のリポジトリに CLAUDE.md があれば、委任する前に禁止事項を確かめ、指示書に写す
  - `~/.claude/CLAUDE.md` の「どのセッションでも守ること」は、委任先のセッションも読む。指示書に重ねて書かない
  - orchestrator には、worker に許してよい書き込み先も書く。orchestrator は、それより広い許可を worker に与えない
- **報告**: スクラッチパッドの `<task>.md` に、何を書くか。往復するたびに、報告のパスを新しくする（`<task>-r2.md` など。同じパスだと、待つ側が前の報告で止まる）

ひな形:
- conductor → orchestrator: `templates/brief-orchestrator.md`
- conductor または orchestrator → worker: `templates/brief-worker.md`
- 固定のセッション向けは、エージェント定義に形がある（対象ごとの変更前と変更後、コメントの文面まで書く）。冒頭の「送り主」「承認」の 2 行は、下の「固定のセッション」

## 2. 起動する

### 固定のセッション

config の `fixed_agents` に書いた役割の作業は、決まったセッションにだけ任せる。タスクごとに新しく作らない。固定のセッションは、外への書き込みを受け持つ worker（tracker、wiki）と、相談先の advisor。

| 役割 | 作業 | セッション名 | 作業場所の表示名 | 作業ディレクトリ |
|---|---|---|---|---|
| `tracker` | 課題管理への同期（ステータス遷移、説明・担当・コメントの更新など、課題管理への書き込みすべて） | `fixed_agents.tracker.name` | `fixed_agents.tracker.display_name` | `default_cwd` |
| `wiki` | wiki への記録（ページの作成と更新すべて） | `fixed_agents.wiki.name` | `fixed_agents.wiki.display_name` | `default_cwd` |
| `advisor` | orchestrator と worker の相談への答え（読み取りだけ。答えのファイルにだけ書く） | `fixed_agents.advisor.name` | `fixed_agents.advisor.display_name` | `fixed_agents.advisor.consult_dir`（相談の置き場所。`advisor-consult` skill の「相談の形」） |

- **固定のセッション（tracker、wiki）にプロンプトを送るのは conductor だけ。** orchestrator からも、ほかの worker からも、直接送るのは禁止。
  - 指示書は、conductor と orchestrator のどちらが書いてもよい。orchestrator は、固定のセッション向けの指示書をファイルにして、報告の「固定のセッションに送る指示書」に、パスと要点を書いて返す。
  - 理由: 固定のセッションは 1 つしかなく、いくつもの orchestrator が同時に送ると、依頼が混ざる。外への書き込みの前に、必ず conductor（ユーザーへの窓口）を通すためでもある。
- **例外は advisor。** advisor にプロンプトを送るのは orchestrator と worker だけ。conductor は送らない。advisor から、ほかのセッションへは送らない。
  - 経路は「orchestrator・worker → advisor」の一方向だけ（ユーザーが 2026-12-10 に決めた）。
  - advisor は外へもリポジトリへも書かないので、conductor を通さなくてよい。混ざる問題の扱いは `advisor-consult` skill の「同時の相談」。
  - 下の「送り主」「承認」の 2 行は、advisor には要らない（相談のファイルの形は `advisor-consult` skill の「相談の形」）。
- 固定のセッション（tracker、wiki）向けの指示書の冒頭には、次の 2 行を必ず書く。conductor が送る直前に書き入れる（orchestrator が書いた指示書では、ここは空けておく）。
  ```
  送り主: conductor
  承認: ユーザーが MM/DD HH:MM に承認（何を承認したか）
  ```
  - 固定のセッションは、この 2 行が無い、送り主が conductor でない、指示書の冒頭が「役割: worker」「役割: orchestrator」の指示書（ほかのセッション宛てのもの）、承認の日時が無い、のどれかなら、書かずに止めて報告する（エージェント定義に書いてある）。
  - 承認は、書く中身（対象ごとの変更前と変更後、コメントの文面）をユーザーに見せて取る。文面の無い変更（ステータス遷移だけ、など）でも、対象と変更をユーザーに見せた日時を書く。
- どのサービスに書くかは、依頼で指定が無ければ、config の `fixed_agents.<役割>.default_service` に従う。サービスごとの具体的な手順は、`fixed_agents.<役割>.services` でそのサービスに対応づけた skill にある。
- 指示書には、使うサービスと skill を書く。skill の名前は、config の `fixed_agents.<役割>.services` で確かめる（例: 「`<skill 名>` skill に従って書く」）。
- 指定されたサービスが `services` に無い（skill が無い）ときは、ユーザーに伝える。手順を指示書に詳しく書いて進めるか、先に skill を作るかを決めてもらう。
- 何を書くかの判断（課題管理とのズレの調査など）は、指示書を書く側（conductor か orchestrator）が行う。指示書には、対象ごとの変更前と変更後、コメントの文面まで書く。

- セッションを起動した直後に、「作業場所の一覧を見る」で自分の作業場所の表示名を確かめる。
  - 固定のセッションの表示名（`fixed_agents.*.display_name`。以前の名前の `legacy_display_names` も含む）や、orchestrator の表示名（`orchestrator.display_prefix` で始まるもの）が自分の作業場所に付いていたら、「作業場所の表示名を付け直す」で `self_display_name` に付け直す。
  - 理由: 端末を再起動したあと、ツールが前の作業場所を表示名ごと残すことがある。その中で conductor が起動すると、ほかのセッションと見分けがつかなくなる。
- まず「セッションの一覧を見る」で固定のセッションが生きているかを確かめる。生きていれば、そのセッションに「プロンプトを送る」で新しい指示書を渡す（advisor には送らない。生きていることを確かめるだけ）。
- 生きていなければ、上の表の名前と表示名、作業ディレクトリで、`delegation.md` の「タスクごとの worker」と同じ手順で作り直す。
  - 固定のセッションは、Claude Code のエージェント定義（`~/.claude/agents/<definition>.md`）で起動する。「エージェントを起動する」で、claude に `--agent <fixed_agents.<役割>.definition>` を渡す方法を優先する。
  - `fixed_agents.<役割>.model` が空でなければ、claude に `--model <model>` も渡す（今は advisor だけが持つ）。
  - advisor は、手順 3 の「プロンプトを送る」をしない（起動して、入力を受け付けられるようになったら終わり）。相談を送るのは orchestrator と worker。
  - advisor は、orchestrator や worker に相談されたときに生きていないと、相談する側が止まる。始業で生きているかを確かめ、生きていなければ作り直す。
  - advisor を作る前に、作業ディレクトリ `fixed_agents.advisor.consult_dir` が無ければ作る（`mkdir -p`）。初めてのディレクトリでは、フォルダを信頼するかの確認で止まることがある（backend の「エージェントを起動する」）。
  - `--agent` で起動すると、Claude Code の既定のシステムプロンプトが定義の本文に置き換わる。困ることがあれば、ユーザーに相談したうえで、claude に渡す引数を `--append-system-prompt-file ~/.claude/agents/<definition>.md` に切り替える。
  - 使う skill を config から引いて読む手順は、定義の中に書いてある。
  - 指示書には、報告先のパスを必ず書く。prompt に直接書くときも同じ。
- 前の作業の文脈が残っていて邪魔なときは、指示書の冒頭に「前の作業とは別の依頼」と書く。必要なら「プロンプトを送る」で `/clear` を送ってから指示書を渡す（advisor には送らない）。

### orchestrator

テーマごとに 1 つ作り、テーマが終わるまで生かす。

- セッション名と表示名: `<orchestrator.display_prefix><theme>`（例: `orch-gcs-migration`）。`<theme>` は英小文字・数字・`-` で短く（backend の名前の制限に収める）。
- 作業ディレクトリ: `default_cwd`。
- 起動: 「エージェントを起動する」で、claude に `--agent <orchestrator.definition>` を渡す。
- 最初の指示書（`templates/brief-orchestrator.md`）には、テーマのゴール、終わりの条件、テーマのメモのパス（`<orchestrator.themes_dir>/<theme>.md`）を書く。
- 続きの依頼は、同じ orchestrator に「プロンプトを送る」で新しい指示書を渡す。文脈を渡し直さなくてよい。
- 生かしておく orchestrator は、`orchestrator.max_alive` 個まで。超えそうなら、止まっているテーマから閉じる候補をユーザーに挙げる。
- 閉じる基準（どれかに当たったら、conductor がユーザーに閉じてよいか聞く。勝手に閉じない）:
  - タスクの一覧で、そのテーマのタスクがすべて「終わった」になった
  - `orchestrator.idle_days` 日、依頼が無い（終業の片付けで挙げる）
  - 文脈が長くなり、応答が遅い・前の依頼と混ざる。このときは閉じずに、テーマのメモが最新かを確かめてから `/clear` を送り、メモを読み直させてもよい
- 閉じる前に、テーマのメモが最新か（残っていること、待ち、関係する PR）を確かめる。タスクの一覧に残るタスクは、次に作る orchestrator がメモから再開できるようにしておく。

### タスクごとの worker

手順は `delegation.md` の「タスクごとの worker」にある（orchestrator も同じ手順を使う）。

## 3. 終わるのを待つ

手順は `delegation.md` の「終わるのを待つ」にある（orchestrator も同じ手順で worker を待つ）。

## 4. 回収して報告する

- 報告ファイルを読む。
  - 委任先からの報告内容をそのままユーザーへの報告としてはならない。
  - orchestrator からの報告は、orchestrator が worker の結果を検証したもの。conductor は、次のものだけを自分で読み直す（全部をやり直さない）。
    - 外部に書き込んだ結果（PR、課題、wiki、コメント）。必ず自分でも読み取りで確かめてからユーザーに伝える
    - ユーザーに伝える「今の状態」（マージ済み、デプロイ済み、待ちが解けた、など）のうち、報告に確かめた時刻と根拠が無いもの
    - タスクの一覧に書く状態
  - worker に直接任せたときは、conductor が orchestrator の役の検証（`orchestrator.md` の「検証する」）もする。
  - 確かめ方は、サービスごとの skill の「書いたあとの確認」に従う。GitHub の PR は、config の `constraints` で指定した PR を作る skill の「作ったあとの確認」に従う（指定が無ければ `gh pr view` など）。
- 報告に「決めてほしいこと」「文面の案」「固定のセッションに送る指示書」があれば、`delegation.md` の「承認の流れ」に沿って進める。
- ユーザーへの報告では、報告ファイルの絶対パスも示す。
- ユーザーの確認待ち中に、別の委任先のセッションの報告はしない（確認内容が流れてしまうことを防ぐため）。
  - 複数の委任先のセッションの報告がほぼ同時に発生する場合は、報告内容を出力する前にどの報告から確認するかをユーザーに確認する。
- 回収したら、タスクの一覧を更新する（「5. タスクの一覧」）。
- 作業場所を閉じる（「作業場所を閉じる」）のは、次のとおり。
  - conductor が作った作業場所（worker、orchestrator）: ユーザーが閉じてよいと言ってから閉じる。orchestrator は「閉じる基準」に従う。
  - orchestrator が作った worker の作業場所: 何もすることが残っていないことが明らかなら、orchestrator が閉じてよい（条件は `orchestrator.md` の「worker の作業場所を閉じる」）。迷うときは閉じずに、報告の「worker」の表に残して返してくる。conductor は、終業の片付けでそれを挙げる。
  - 固定のセッション（`fixed_agents`。advisor を含む）と、conductor の作業場所は閉じない。
  - 例外: advisor の文脈が長くなって応答が遅くなったときは、conductor がユーザーに聞いたうえで、閉じて作り直してよい（ユーザーが 2026-12-10 に決めた）。作り直す前に「セッションの一覧を見る」で advisor の状態が「終わった・入力待ち」であること（答えている途中でないこと）を確かめる。作り直しの間に来た相談は、`advisor-consult` skill の「相談する側の決まり」（advisor が動いていない）のとおり止まる。
- 報告に advisor への相談があれば、相談のファイルと答えのファイルを読み、報告にある判断が答えと合っているか、ユーザーに上げるべきもの（`advisor-consult` skill の「相談してよいもの・しないもの」の「相談しない」）を advisor の答えで進めていないかを確かめる。

## 5. タスクの一覧

セッションをまたいで続く作業の一覧。conductor だけが書く。

- 置き場所: `task_list.path`（既定はこの skill の `state/tasks.md`。`state/` は .gitignore 済み）。形はひな形 `templates/tasks.md`。
- 課題の状態の正本は Jira と GitHub のまま。一覧は「どの作業がどこまで進み、誰（どの orchestrator・worker）が持っているか」の索引。一覧の状態は手がかりにとどめる。
- 1 つのタスクに書くもの: テーマ、受け持ち（orchestrator のセッション名、worker、conductor）、状態（動いている・待ち・決めてほしい・手を動かせる・終わった）、一次情報のリンク（PR、課題キー、ページ）、確かめた時刻と出典、次の一手、最新の指示書と報告のパス。
- 更新する時機: 委任したとき、報告を回収したとき、ユーザーが決めたとき、始業と終業。
- 状態の取り直し:
  - ユーザーに一覧や状態を見せるときは、その場で一次情報（GitHub、Jira、Confluence、デプロイの記録）を取り直し、確かめた時刻を付ける。前に書いた状態をそのまま見せない。
  - 計画や予定（「Step2 のあとで main にマージ」など）は、いつ・どこに書かれた計画かを添える。今も生きている計画かを一次情報で確かめるまでは、「計画（12/7 の引き継ぎ。未確認）」と書く。
  - orchestrator が受け持つテーマは、orchestrator に取り直しを頼んでもよい（文脈があるので早い）。報告の時刻と根拠を見て、一覧に写す。
- daily-workstyle との関係:
  - 始業では、daily-workstyle の手がかり（引き継ぎ、日報、メモリ）に、タスクの一覧を加えて読む。一次情報での取り直しは daily-workstyle の手順のとおり。取り直した状態で、一覧を書き直す。
  - 終業の引き継ぎは、一覧を取り直したものを写す（引き継ぎはその日のスナップショット、一覧は生きている索引）。

## advisor に相談する

advisor への相談の決まり（相談する側）は、`advisor-consult` skill（`~/.claude/skills/advisor-consult/SKILL.md`）に移した。orchestrator と worker は、技術的な判断で迷ったら、その skill に従って相談する。backend でのコマンドは、今までどおり `backends/<backend>.md` の「advisor に相談する」にある。advisor の側の手順は、エージェント定義（`~/.claude/agents/<fixed_agents.advisor.definition>.md`）にある。

conductor は相談しない（`advisor-consult` skill を使わない）。conductor の役目は、次のとおり。

### conductor の役目

- advisor の起動と作り直し（「固定のセッション」と同じ手順。`--model` を渡す）。
- advisor にプロンプトを送らない（`/clear` も含む）。
- 終業の片付けで閉じない（文脈が長くなったときの作り直しは、「4. 回収して報告する」の例外のとおり）。
- 古い相談を片付ける: 終業の片付けで、相談の置き場所から、`fixed_agents.advisor.keep_days` 日（今は 7 日）より古いファイルを消す（`find <consult_dir> -name '*.md' -mtime +<keep_days> -delete`）。消すのは conductor だけ。片付けの前に、まだ回収していない報告が古い相談を指していないかを見る（指していれば、回収してから消す）。
- orchestrator と worker の報告にある相談を確かめる（「4. 回収して報告する」）。

## 定型の作業

config の `routines` に書いた作業は、指示書を書かずに、決まった文を渡すだけでよい。orchestrator は通さない。

- `trigger` のように頼まれたら、その routine を使う。
- `fixed: false` なら、タスクごとの worker（例: `name_example`）を作る。固定のセッションにはしない。終わって、ユーザーが確かめたら閉じる。
- `fixed: true` なら、`fixed_agents` の該当する役割の固定のセッションに、conductor が渡す。prompt の頭に「送り主」「承認」の 2 行を付ける（上の「固定のセッション」）。
- 手順は `skill` にある。`prompt` の `{date}` と `{report}` を置き換えて、「プロンプトを送る」で渡す。
