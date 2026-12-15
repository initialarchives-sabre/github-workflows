# github-workflows

複数リポジトリから再利用する共通 GitHub Actions ワークフロー集です。

## `issue-release-label.yml`

PR マージ時に、関連 Issue のリリース状況ラベルを自動更新します。

- `dev` へのマージ時：PR 本文・コミットメッセージ内の `Closes #N` / `Fixes #N` / `Resolves #N` / `refs #N` を対象に `dev反映済` ラベルを付与
- `main` へのマージ時：`dev反映済` ラベルが付いている Issue（および直接参照 Issue）を `リリース済` ラベルへ付け替え
- ラベル未作成のリポジトリでは初回実行時に自動でラベルを作成

### 呼び出し側での設定例

各リポジトリの `.github/workflows/issue-release-label.yml` に以下を配置します。

```yaml
name: Issue リリース状況ラベル自動更新

on:
  pull_request:
    types: [closed]
    branches:
      - dev
      - main

permissions:
  issues: write
  pull-requests: read

jobs:
  update-issue-labels:
    uses: initialarchives-sabre/github-workflows/.github/workflows/issue-release-label.yml@main
```
