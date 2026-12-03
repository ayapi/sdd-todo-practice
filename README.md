# ToDo 練習リポジトリ

仕様駆動開発 (Spec-Driven Development) と AI 駆動開発を、小さな題材で 1 周するためのリポジトリです。
Claude Code と cc-sdd (Kiro 方式のスラッシュコマンド) を使います。

## 準備

- Node.js 24 以上 (`node --version`)
- Claude Code (`claude` が動くこと)
- このフォルダで `git init` 済み (最初のコミットに cc-sdd の設定が入っています)

## 1 周の流れ

Claude Code をこのフォルダで起動し、上から順に打ちます。**各段で人が中身を読んで、直させてから次に進む**のが大事なところです。

| 段 | 打つもの | 人がすること |
|---|---|---|
| 0. 前提 | `/kiro:steering` | プロダクトの目的と技術構成 (`.kiro/steering/`) を読んで直す |
| 1. 始める | `/kiro:spec-init "コマンドラインで ToDo を追加・一覧・完了・削除できる。データは JSON ファイルに保存する"` | 機能の名前 (例 `todo-cli`) を確かめる |
| 2. 要件 | `/kiro:spec-requirements todo-cli` | 「何ができればよいか」を読む。足りない・やりすぎを直させる |
| 3. 設計 | `/kiro:spec-design todo-cli` | 作り方を読む。分からない判断は理由を聞く |
| (任意) 設計の見直し | `/kiro:validate-design todo-cli` | AI の指摘をうのみにせず、本当に問題か確かめる |
| 4. タスク | `/kiro:spec-tasks todo-cli` | 順番と粒度を見る |
| 5. 実装 | `/kiro:spec-impl todo-cli 1` (タスク番号ごと) | テストが通るか、差分を読む。タスクごとにコミット |
| 6. 進み具合 | `/kiro:spec-status todo-cli` | いつでも |

できたら動かしてみます。

```
npm test
npm run todo -- add "牛乳を買う"
npm run todo -- list
```

## 2 周目のお題 (仕様の変更を体験する)

1 周目のあとで、次のような変更を要件から入れ直してみます。
「要件 → 設計 → タスク」のどこを直す必要があるかを AI に聞き、人が判断します。

- 期限日を付けられるようにし、一覧で期限切れを目立たせる
- 完了したものを一覧から隠す (オプションで出す)
- 優先度を 3 段階で付ける

## 3 周目: 同時に並べて作る (git worktree)

2 つの機能を、別々の作業フォルダで 2 つの Claude Code に同時に作らせます。

```
# このフォルダ (main) から、作業フォルダを 2 つ作る
git worktree add ../todo-due -b feature/due
git worktree add ../todo-priority -b feature/priority

# それぞれのフォルダで Claude Code を起動し、別々の機能の仕様から始める
#   ../todo-due      : /kiro:spec-init "ToDo に期限日を付け、一覧で期限切れを目立たせる"
#   ../todo-priority : /kiro:spec-init "ToDo に優先度を 3 段階で付け、一覧を優先度順に並べる"

# 終わったら main に戻って順に取り込む (2 つ目は ぶつかったところを直す)
git merge feature/due
git merge feature/priority

# 片付け
git worktree list
git worktree remove ../todo-due
git worktree remove ../todo-priority
```

- 2 つとも一覧の表示を触るので、取り込むときにぶつかりやすい。ぶつかったら、どちらの仕様に合わせるかを人が決めて、AI に直させる
- 実際の開発では、ぶつかりにくいように共通の土台を先に作り、機能ごとに触るファイルを分けておく

## 困ったとき

- AI が勝手に先へ進もうとしたら止めて、「この段の承認はまだ」と伝える
- 仕様と実装がずれたら、先に仕様 (requirements.md / design.md) を直してから実装を直させる
