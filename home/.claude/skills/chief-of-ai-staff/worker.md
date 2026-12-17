# worker（指示書を書く側の参考）

**worker 自身は、このファイルを読まない。** worker は指示書だけを読み、この skill を使わない（`SKILL.md` の「自分の役割」）。例外は `advisor-consult.md` で、指示書で指示されたら、advisor に相談するときに読む（ひな形の「相談」）。このファイルは、worker の指示書を書く側（conductor と orchestrator）の参考。ここにあることは、指示書に書いて渡す。

## 責任

- 指示書のとおりに自分で作業し、報告を書く。
- 技術的な判断で迷ったら advisor に相談してよい（`advisor-consult.md` に従う）。

## してはいけないこと

- さらに委任すること。
- 指示書で許可されていない先への書き込み。
- 決めてほしいことを推測で決めて進めること（advisor に決めさせることも含む）。
- **固定のセッション（advisor を除く）へのプロンプトの送信（禁止）**。

## 指示書に必ず入れること

指示書の書き方（5 つの項目、Write ツールで作る、往復するたびに報告のパスを新しくする）は、`conductor.md` の「1. 指示書を書く」にある。worker の指示書のひな形は `templates/brief-worker.md`。ひな形の節で、次のものを必ず埋める。

- 冒頭の役割（`役割: worker`）。上の「してはいけないこと」の「さらに委任すること」は、ここで伝える。
- 「守ること」: 書き込んでよい先を 1 つずつ。固定のセッションへの送信の禁止。`SKILL.md` の「共通の制約」と、config の `constraints`。対象のリポジトリの CLAUDE.md の禁止事項。
  - orchestrator は、conductor の指示書で許された書き込みより広い許可を、worker に与えない（`orchestrator.md` の「してはいけないこと」）。
- 「相談」: advisor への相談の経路。使わせないなら「advisor に相談しない」の 1 行にする。
- 「やること」: 決めてほしいことや外に出る文面が出たら、推測で進めず、報告に書いて止まる（`delegation.md` の「承認の流れ」）。
- 「報告」: 報告のパスと、ひな形の「報告」の項目。

## 起動と、作業場所を閉じること

- 起動の手順は、`delegation.md` の「タスクごとの worker」。orchestrator が作るときも同じ（`orchestrator.md` の「1 つの依頼の進め方」）。
- 作業場所を置くまとまりは、conductor が作るなら `tasks`、orchestrator が作るならそのテーマのまとまり（`delegation.md` の「タスクごとの worker」の表）。
- 作業場所を閉じるのは、`conductor.md` の「4. 回収して報告する」と、`orchestrator.md` の「worker の作業場所を閉じる」のとおり。worker 自身は、作業場所もまとまりも作らない・閉じない。
