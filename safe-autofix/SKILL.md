---
name: safe-autofix
description: |
  lintエラー・フォーマット修正・import整理など、安全な自動修正を実行するスキル。ロジック変更は行わず、formatting/import整理のみ自動修正する。
  「lintエラーを修正」「フォーマット修正」「自動修正」「autofix」で発火。
user-invocable: true
---

# Safe Auto-Fix スキル

lintエラー、フォーマット違反、import整理など、低リスクの定型修正を安全に自動実行する。

## 前提条件

**実行前に必ず確認する:**

1. 現在のブランチの状態:
```bash
git status
git stash list
```

2. 未コミットの変更がある場合は、先にstashするか確認する。

## 入力の取得

### 1. lintエラーの収集

プロジェクトのlintツールを検出して実行:

```bash
# package.json からlintスクリプトを検出
cat package.json | jq '.scripts | to_entries[] | select(.key | test("lint")) | {key, value}'

# または直接実行
npx eslint . --format json 2>/dev/null
npx biome check . --reporter json 2>/dev/null
ruff check . --output-format json 2>/dev/null
```

### 2. フォーマット違反の検出

```bash
npx prettier --check . 2>/dev/null
npx biome format . --reporter json 2>/dev/null
ruff format --check . 2>/dev/null
```

### 3. TypeScript/型エラーの検出

```bash
npx tsc --noEmit 2>/dev/null
```

## 安全性の判定

### Auto Allowed（自動修正可能）

以下のパターンは確認なしで修正してよい:

- **フォーマット修正**: インデント、末尾セミコロン、クォート統一、末尾カンマ
- **import整理**: 未使用importの削除、import順の整理
- **空白・改行**: trailing whitespace、EOF改行
- **trivialな型修正**: 明示的な型アノテーション追加（推論可能な場合）

### Human Approval Required（要確認）

以下のパターンはユーザーに確認を取る:

- **変数名変更**: lint推奨のリネーム
- **nullチェック追加**: optional chainingへの変換
- **非推奨API置換**: deprecatedな関数の新関数への置換
- **anyの型付け**: any型の具体的型への変更

### Never Auto（絶対に自動修正しない）

以下は修正せず、報告のみ行う:

- **ロジック変更**: 条件分岐の変更、アルゴリズムの変更
- **セキュリティ関連**: 認証・認可ロジック
- **API契約**: リクエスト/レスポンスの型変更
- **スキーマ変更**: DBマイグレーション
- **決済ロジック**: 金額計算、課金処理

## 処理フロー

### Step 1: 問題の収集と分類

すべてのlint/format問題を収集し、上記の安全性カテゴリに分類する。

### Step 2: 安全な修正の適用

Auto Allowedな問題のみ自動修正:

```bash
# フォーマット修正
npx prettier --write . 2>/dev/null
npx biome format --write . 2>/dev/null
ruff format . 2>/dev/null

# lint autofix（safe rulesのみ）
npx eslint . --fix 2>/dev/null
npx biome check --fix --safe . 2>/dev/null
ruff check --fix . 2>/dev/null
```

### Step 3: 検証

修正後に再度lint/formatを実行し、問題が解消されたか確認:

```bash
# 再チェック
npx eslint . 2>/dev/null
npx tsc --noEmit 2>/dev/null
```

### Step 4: 差分の確認

```bash
git diff --stat
git diff
```

修正内容をユーザーに提示し、問題ないか確認。

## 出力フォーマット

```markdown
## Safe Auto-Fix 結果

### 修正サマリー
| カテゴリ | 修正数 | 状態 |
|---------|-------|------|
| フォーマット | X件 | 自動修正済み |
| import整理 | X件 | 自動修正済み |
| lint (safe) | X件 | 自動修正済み |
| lint (要確認) | X件 | 要承認 |
| lint (対象外) | X件 | 手動対応 |

### 自動修正した内容
- [ファイル名]: [修正内容]

### 要確認の修正
- [ファイル名:行番号]: [修正内容と理由]

### 手動対応が必要な問題
- [ファイル名:行番号]: [問題内容]
```

## PR作成（オプション）

ユーザーが希望する場合:

```bash
git checkout -b fix/autofix-$(date +%Y%m%d-%H%M%S)
git add -A
git commit -m "style: auto-fix lint and formatting issues"
git push -u origin HEAD
gh pr create --title "style: auto-fix lint and formatting issues" --body "修正内容のMarkdown"
```

## ガードレール

- ロジック変更は絶対に行わない
- 修正前に `git stash` またはブランチ切り替えで安全策を講じる
- 修正後は必ず差分を確認する
- 大量の修正（50ファイル以上）の場合はユーザーに警告する

## スキル連携

修正適用後、`/patch-validation` スキルで検証を実行することを推奨する。
