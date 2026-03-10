---
name: pr-review
description: |
  PRレビューを自動実行するスキル。diff分析、リスク検出、ルール違反チェック、テスト不足検出、破壊的変更分析を行い、結果をPRコメントとして投稿する。
  「PRレビューして」「PR review」「PRをチェック」で発火。
user-invocable: true
---

# PR Review スキル

PRの差分を分析し、リスク・ルール違反・テスト不足を検出してレビューコメントを投稿する。

## 前提条件

**実行前に必ず確認する:**

```bash
gh auth status
```

認証されていない場合は「`gh auth login` で認証してください」と案内する。

## 入力の取得

### 1. PR番号の特定

ユーザーが PR 番号を指定しない場合、以下の順序で特定する:

1. 現在のブランチに紐づくPRを検索:
```bash
gh pr view --json number,title,url 2>/dev/null
```
2. 見つからない場合はユーザーに確認する

### 2. PR情報の取得

```bash
# PR概要
gh pr view <PR_NUMBER> --json title,body,author,baseRefName,headRefName,files,additions,deletions,changedFiles

# diff取得
gh pr diff <PR_NUMBER>

# PRのレビューコメント（既存）
gh pr view <PR_NUMBER> --json reviews,comments
```

### 3. リポジトリのルール取得

以下のファイルが存在すれば読み込む（存在しなくてもエラーにしない）:
- `CLAUDE.md` — プロジェクトルール
- `.github/CODEOWNERS` — コードオーナー
- `.eslintrc*`, `biome.json`, `ruff.toml` 等 — lintルール
- `tsconfig.json` — TypeScript設定

## レビュー処理

以下の観点で差分を分析する:

### リスク検出
- セキュリティ関連の変更（認証・認可・暗号化・シークレット）
- API契約の変更（エンドポイント追加/削除、レスポンス形式変更）
- データベーススキーマ変更
- 外部サービス連携の変更
- パフォーマンスに影響する変更（N+1クエリ、大量データ処理）

### ルール違反チェック
- CLAUDE.md / コーディング規約との矛盾
- アーキテクチャパターンからの逸脱
- 命名規則違反
- エラーハンドリングの欠如

### テスト不足検出
- 新規コードに対するテストの有無
- 変更されたロジックのテストカバレッジ
- エッジケースのテスト

### 破壊的変更分析
- 公開APIの互換性
- 設定ファイルフォーマットの変更
- 依存関係の重大な変更

## 出力フォーマット

レビュー結果を以下のフォーマットで構造化する:

```markdown
## 🔍 Agent PR Review

### リスクサマリー
**リスクレベル**: [Low / Medium / High / Critical]
[1-2行の概要]

### Must Fix (修正必須)
- [ ] [ファイル名:行番号] 内容の説明

### Should Fix (修正推奨)
- [ ] [ファイル名:行番号] 内容の説明

### Suggestion (提案)
- 💡 [提案内容]

### Good Points (良い点)
- ✅ [良い点]
```

## PRへのコメント投稿

ユーザーに確認を取ってからコメントを投稿する:

```bash
gh pr comment <PR_NUMBER> --body "レビュー結果のMarkdown"
```

**重要**: コメント投稿前に必ずユーザーの承認を得ること。

## ガードレール

### 自動で判断してよいもの
- フォーマット・スタイルの指摘
- import整理の提案
- typoの指摘

### 人間の判断が必要なもの
- ビジネスロジックの正否
- セキュリティロジックの妥当性
- API設計の適切性
- アーキテクチャ判断

### 絶対に行わないこと
- PRの直接マージ
- ビジネスロジックの書き換え提案（指摘のみ）
- セキュリティクリティカルな変更の承認

## スキル連携

レビューで軽微な修正が見つかった場合、`/safe-autofix` スキルへの連携を提案できる。
