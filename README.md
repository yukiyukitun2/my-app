# my-app

## 概要

このリポジトリは **Claude Code** との統合を備えたアプリケーションのテンプレートです。  
GitHub Issues や Pull Request のコメントで `@claude` をメンションするだけで、AI コーディングエージェントがタスクを自動実行します。

## 機能

- **Claude Code 連携** — PR・Issue のコメントで `@claude` を呼び出してタスクを依頼できます
- **自動コードレビュー** — Pull Request が作成されると Claude が自動でレビューを行います
- **GitHub Actions 統合** — すべての実行履歴が Actions の実行ログに残ります

## はじめに

### 前提条件

- GitHub リポジトリへの書き込みアクセス権
- Anthropic API キー（GitHub Secrets に `ANTHROPIC_API_KEY` として設定済み）

### Claude Code の使い方

PR または Issue のコメントで `@claude` をメンションしてタスクを依頼します。

```
@claude このバグを修正して
@claude テストを追加して
@claude このコードをリファクタリングして
```

Claude が対応できる主なタスク：

| タスク | 例 |
|---|---|
| バグ修正 | `@claude このエラーを直して` |
| 機能追加 | `@claude ログイン機能を実装して` |
| コードレビュー | `@claude このPRをレビューして` |
| テスト作成 | `@claude ユニットテストを書いて` |
| ドキュメント | `@claude READMEを更新して` |
| リファクタリング | `@claude このコードをきれいにして` |

### ワークフローファイル

```
.github/workflows/
├── claude.yml              # @claude メンションへの応答
└── claude-code-review.yml  # PR 自動レビュー
```

## セキュリティ

- Anthropic API キーは GitHub Actions のシークレットとして安全に管理されています
- ワークフローをトリガーできるのは、リポジトリへの書き込み権限を持つユーザーのみです
- すべての Claude の実行は GitHub Actions の実行履歴に記録されます

## 参考リンク

- [Claude Code](https://claude.ai/code)
- [Claude Code Action リポジトリ](https://github.com/anthropics/claude-code-action)
- [Anthropic ドキュメント](https://docs.anthropic.com)
