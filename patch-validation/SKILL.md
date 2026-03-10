---
name: patch-validation
description: |
  現在の変更（staged/unstaged）を検証するスキル。lint、ユニットテスト、影響範囲のE2Eテストを実行し、パッチの安全性を確認する。
  「パッチを検証」「変更を検証」「validate patch」「検証して」で発火。
user-invocable: true
---

# Patch Validation スキル

現在の変更に対してlint、テスト、型チェックを実行し、パッチの安全性を検証する。

## 前提条件

**実行前に必ず確認する:**

```bash
git status
```

変更がない場合は「検証対象の変更がありません」と報告して終了。

## 検証フロー

### Step 1: 変更の把握

```bash
# 変更されたファイル一覧
git diff --name-only
git diff --cached --name-only

# 変更の統計
git diff --stat
git diff --cached --stat
```

### Step 2: lint チェック

プロジェクトのlintツールを検出して実行:

```bash
# package.json のlintスクリプト検出
cat package.json 2>/dev/null | jq -r '.scripts | keys[] | select(test("lint"))'

# 検出されたスクリプトで実行
npm run lint 2>/dev/null || npx eslint . 2>/dev/null || npx biome check . 2>/dev/null

# Python
ruff check . 2>/dev/null || flake8 . 2>/dev/null

# Go
go vet ./... 2>/dev/null
```

### Step 3: 型チェック

```bash
# TypeScript
npx tsc --noEmit 2>/dev/null

# Python
mypy . 2>/dev/null || pyright . 2>/dev/null

# Go
go build ./... 2>/dev/null
```

### Step 4: ユニットテスト

変更されたファイルに関連するテストを特定して実行:

```bash
# 変更ファイルから関連テストを推定
# 例: src/utils/foo.ts → src/utils/__tests__/foo.test.ts, tests/utils/test_foo.py

# JavaScript/TypeScript
npx jest --passWithNoTests --changedSince=main 2>/dev/null || npx vitest run --changed 2>/dev/null

# Python
pytest --co -q 2>/dev/null  # テスト一覧を先に確認
pytest 2>/dev/null

# Go
go test ./... 2>/dev/null
```

全テストの実行が重い場合は、変更に関連するテストのみ実行する。

### Step 5: E2Eテスト（影響範囲のみ）

変更がUI/APIに影響する場合のみ:

```bash
# Playwright
npx playwright test --grep "関連テスト" 2>/dev/null

# Cypress
npx cypress run --spec "関連spec" 2>/dev/null
```

E2Eテストは実行に時間がかかるため、ユーザーに実行するか確認する。

### Step 6: セキュリティチェック（オプション）

変更に依存関係の変更が含まれる場合:

```bash
npm audit 2>/dev/null
pip audit 2>/dev/null
```

## 出力フォーマット

```markdown
## ✅ Patch Validation 結果

### 総合判定: PASS ✅ / FAIL ❌

### 検証結果
| チェック | 結果 | 詳細 |
|---------|------|------|
| Lint | ✅ PASS / ❌ FAIL | エラー X件、警告 Y件 |
| 型チェック | ✅ PASS / ❌ FAIL | エラー X件 |
| ユニットテスト | ✅ PASS / ❌ FAIL | X/Y passed |
| E2Eテスト | ✅ PASS / ❌ FAIL / ⏭️ スキップ | 結果 |
| セキュリティ | ✅ PASS / ⚠️ 警告 / ⏭️ スキップ | 脆弱性 X件 |

### 変更対象ファイル
- [ファイル一覧と変更行数]

### エラー詳細（FAILの場合）
[エラーの詳細と修正方針]

### 推奨アクション
- [次のステップ]
```

## 判定基準

### PASS 条件
- lint エラーが0件（警告は許容）
- 型チェックエラーが0件
- ユニットテストが全件パス
- E2Eテスト実行時は全件パス

### FAIL 条件
- 上記のいずれかでエラーがある場合

### 部分PASS
- 一部スキップしたチェックがある場合は明示する

## ガードレール

- 検証のみ行い、コードの変更は行わない
- テスト結果を改竄しない（テストをスキップして通過させるなど）
- 長時間かかるテスト（5分以上）は事前にユーザーに確認する
- CI環境でないことを考慮し、環境依存のテストは明示的にスキップする

## スキル連携

- `/safe-autofix` で修正した後の検証に使用
- `/codeql-fix` で生成したパッチの検証に使用
- 検証がPASSした場合、コミット・PR作成を提案できる
