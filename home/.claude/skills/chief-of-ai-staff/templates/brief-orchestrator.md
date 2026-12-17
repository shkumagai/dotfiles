# conductor → orchestrator の指示書のひな形

`{...}` を埋めて、conductor のスクラッチパッドに `<theme>-<NN>-brief.md` として、Write ツールで置く（ヒアドキュメントで書かない）。報告は `<theme>-<NN>.md`。`<NN>` は依頼ごとに増やす。

---

# {依頼の題名}

役割: orchestrator（テーマ: {theme}）
{続きの依頼なら「テーマ {theme} の続きの依頼」。前の依頼と切り離すなら「前の作業とは別の依頼」}

## 背景
- {なぜやるのか}
- ユーザーと合意したこと: {…}
- ユーザーが承認したこと: {MM/DD HH:MM に、何を（文面はそのまま貼る）。無ければ「無し」}

## 対象
- {リポジトリ、PR、課題キー、ページ、URL}
- テーマのメモ: {orchestrator.themes_dir}/{theme}.md

## やること
- ゴール: {何をもって終わりとするか}
- {判断の基準、先に出してほしい結論など。手順の分け方は任せてよい}
- 決めてほしいことや外に出る文面が出たら、報告に書いて止まる。worker にも先へ進ませない。

## 守ること
- `chief-of-ai-staff` skill の orchestrator.md の「してはいけないこと」「守ること」と、SKILL.md の「共通の制約」に従う。
- worker に許してよい書き込み先: {例: `<repo>` への Draft PR の作成（github-pr-writing skill に従う）。無ければ「無し（読み取りだけ）」}
- 課題管理と wiki への書き込みは、固定のセッション向けの指示書にして返す。固定のセッション（tracker、wiki）にプロンプトを送るのは禁止（送るのは conductor だけ。worker にも送らせない）。
- 技術的な判断で迷ったら、advisor（{fixed_agents.advisor.name}）に相談してよい（同じ skill の `advisor-consult.md` に従う）。worker にも、ひな形の「相談」のとおりに許してよい。質問のファイルは相談の置き場所（`fixed_agents.advisor.consult_dir`）に書いてよい。外に出る文面、外への書き込みの承認、ユーザーが決めた仕様を変えること、範囲を広げることは相談せず、報告に書いて止まる。{advisor を使わせないなら「advisor に相談しない」と書く}
- worker の作業場所は、自分のテーマのまとまり（{<orchestrator.display_prefix><theme>}。自分の作業場所 `orch` が入っているもの）の中に作る。自分が作った worker の作業場所は、orchestrator.md の「worker の作業場所を閉じる」の条件をすべて満たすときだけ閉じてよい。自分の作業場所 `orch` とまとまりは閉じない。
- {config の constraints を貼る}
- {対象のリポジトリの CLAUDE.md の禁止事項}

## 報告
- {報告の絶対パス} に、orchestrator.md の「報告」の形で書く。報告ファイルは、返すときに最後に書く。advisor に相談したら、「advisor への相談」に並べる。
- {このほかに入れてほしいもの}
