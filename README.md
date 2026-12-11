# Dotfiles

## 入れ方

```bash
git clone https://github.com/Ryooo-k/dotfiles ~/dotfiles
~/dotfiles/install.sh          # シェル・git・vim と Claude の設定をすべてリンクする
~/dotfiles/install-claude.sh   # Claude の設定だけをリンクする
```

`install.sh` は `~/.zshrc` などを上書きするので、手元のほうが新しいときは先に dotfiles へ取り込む。

## Claude Code の個人設定（`.claude/`）

`install-claude.sh` が `~/.claude/` に 1 つずつリンクする。既にある実ファイルは `<名前>.bak-<日時>` に退避する。skill・agent を足した・消したときは、もう一度実行する。

| 種類 | 名前 | 役割 |
|---|---|---|
| 全体 | `CLAUDE.md` | 対話スタイル・書き方・判断の求め方・作業の進め方 |
| skill | `dev-review` | レビューの共通の手順（重要度・セルフレビューが必須になる変更・保守性・指摘の検証） |
| skill | `rails-rules` / `react-rules` | Rails / React のテスト・マイグレーション・レビューの個人の規約（React は使うプロジェクトだけ） |
| skill | `dev-plan` | 計画に書くこと・承認対象・セルフレビューが必須になる変更を含む計画のレビュー・止めて確認する条件 |
| skill | `dev-bugfix` | 再現テストを先に書くバグ修正の注意点 |
| skill | `dev-git-workflow` | ブランチ・コミット・PR |
| agent | `generic-self-reviewer` / `generic-plan-reviewer` | 会話を引き継がない読み取り専用のレビュー役（Fable） |

- 個人の skill は、同じ名前のプロジェクトの skill より優先される。プロジェクトの skill と名前が重ならないよう `dev-`・`rails-`・`react-` などを付ける
- プロジェクトに同じ役割の skill があればそちらを使う（`CLAUDE.md` の「作業の進め方」に 1 か所だけ書く）
- モデルが既に知っている一般的な点検項目は書かない。書くのは、好み・過去の失敗から決めたこと・承認の境界だけ
- セルフレビューの独立性（別セッション・読み取り専用）は、定義とルールによる抑止で、仕組みでは確かめていない。レビュー役は Claude 同士なので、同じ前提を見落とすことがある
- push・PR の作成の確認と、マージの禁止は、`~/.claude/settings.json` の `permissions` で設定している（dotfiles の管理外。端末を替えたら手で入れ直す）
  - `ask`: `Bash(git push *)`、`Bash(git -C * push *)`、`Bash(gh pr create *)`
  - `deny`: `Bash(gh pr merge *)`
  - 全プロジェクトで常に確認が出る。プロジェクトが確認なしを許していても止まる
  - コマンドの書き出しで当てる規則なので、`cd … && git push` の形や `gh api` などの別経路は止めきれない見込み。マージを本当に止めるのは GitHub のブランチ保護
- 公開リポジトリなので、事業・契約・個人の情報は書かない
