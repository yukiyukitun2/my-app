# my-app

A project with [Claude Code](https://claude.com/claude-code) AI integration via GitHub Actions.

## Overview

This repository is set up with Claude Code GitHub Actions workflows, enabling AI-assisted development directly within GitHub issues and pull requests.

## Claude Code Integration

### @claude Mentions

Mention `@claude` in any issue or PR comment to get AI assistance:

```
@claude このコードをレビューして
@claude バグを修正して
@claude テストを追加して
@claude ドキュメントを更新して
```

Claude will analyze the context (code, diffs, previous comments) and respond directly in the thread.

### Automatic Code Review

Every pull request is automatically reviewed by Claude when opened or updated. Reviews cover:

- Bugs and potential errors
- Security issues
- Performance considerations
- Code style and best practices

### Workflows

| Workflow | File | Trigger |
|----------|------|---------|
| Claude Code | `.github/workflows/claude.yml` | `@claude` mention in issues or PR comments |
| Claude Code Review | `.github/workflows/claude-code-review.yml` | PR opened, updated, or reopened |

## Security

- The Anthropic API token is stored as a GitHub Actions secret (`CLAUDE_CODE_OAUTH_TOKEN`)
- Only users with write access can trigger Claude workflows
- All runs are logged in GitHub Actions history
- Claude's default tools are limited to reading/writing files and interacting with the repository

## Getting Started

1. Open an issue or pull request
2. Leave a comment mentioning `@claude` with your request
3. Claude will respond with analysis or implement the requested changes

## Resources

- [Claude Code](https://claude.com/claude-code)
- [Claude Code Action](https://github.com/anthropics/claude-code-action)
- [Usage documentation](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md)
