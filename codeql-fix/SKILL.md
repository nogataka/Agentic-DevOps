---
name: codeql-fix
description: |
  CodeQLアラートを分析し、脆弱性の修正パッチを提案するスキル。脆弱性分類、セキュアコーディングパターンへのマッピング、パッチ生成を行う。
  「CodeQLアラート」「脆弱性を修正」「code scanning」「セキュリティアラート」で発火。
user-invocable: true
---

# CodeQL Fix スキル

CodeQLのcode scanningアラートを分析し、脆弱性の修正パッチを提案する。

## 前提条件

**実行前に必ず確認する:**

```bash
gh auth status
gh extension list | grep -q "security" || true
```

認証されていない場合は案内する。

## 入力の取得

### 1. アラート一覧の取得

```bash
# openなアラート一覧
gh api repos/{owner}/{repo}/code-scanning/alerts --jq '.[] | select(.state=="open") | {number, rule: .rule.id, severity: .rule.severity, description: .rule.description, path: .most_recent_instance.location.path, start_line: .most_recent_instance.location.start_line, end_line: .most_recent_instance.location.end_line}'
```

リポジトリ名は以下で取得:
```bash
gh repo view --json nameWithOwner -q '.nameWithOwner'
```

### 2. 個別アラートの詳細取得

```bash
gh api repos/{owner}/{repo}/code-scanning/alerts/{alert_number}
```

### 3. 対象コードの読み取り

アラートが指すファイルとその周辺コードを読み取る。

## 処理フロー

### Step 1: 脆弱性分類

アラートのrule_idとseverityから脆弱性のカテゴリを特定:
- **Critical**: SQLインジェクション、コマンドインジェクション、認証バイパス
- **High**: パストラバーサル、安全でないデシリアライゼーション、XSS
- **Medium**: ハードコードされたシークレット、不適切なエラーハンドリング
- **Low**: 情報漏洩、非推奨API使用

### Step 2: セキュアコーディングパターンへのマッピング

`references/vulnerability-patterns.md` を参照し、適切な修正パターンを特定。

### Step 3: パッチ生成

修正コードを生成する。修正は最小限に留め、既存のコーディングスタイルに合わせる。

### Step 4: リスク評価

修正パッチの影響範囲を評価:
- 修正による既存機能への影響
- テストの必要性
- デプロイ時の注意事項

## 出力フォーマット

```markdown
## CodeQL Fix 提案

### アラートサマリー
| 項目 | 値 |
|------|-----|
| アラート番号 | #XXX |
| ルールID | rule/id |
| 重要度 | Critical / High / Medium / Low |
| ファイル | path/to/file.ts:XX |
| カテゴリ | SQLインジェクション等 |

### 脆弱性の説明
[脆弱性の内容と攻撃シナリオの簡潔な説明]

### 修正方針
[どのように修正するかの方針]

### 修正パッチ
\`\`\`diff
- 修正前のコード
+ 修正後のコード
\`\`\`

### 影響範囲
- [影響を受ける機能・テスト]

### 検証手順
1. [確認すべき手順]
```

## PR作成（オプション）

ユーザーが希望する場合、修正をPRとして作成:

```bash
# ブランチ作成
git checkout -b fix/codeql-{alert_number}-{rule_id}

# 修正適用後
git add <modified_files>
git commit -m "fix: resolve CodeQL alert #{alert_number} ({rule_id})"
git push -u origin fix/codeql-{alert_number}-{rule_id}

# PR作成
gh pr create --title "fix: CodeQL alert #{alert_number} - {rule_description}" --body "修正内容のMarkdown"
```

**重要**: PR作成前に必ずユーザーの承認を得ること。

## ガードレール

### 自動修正可能
- ハードコードされたシークレットの環境変数化
- 非推奨APIの代替API置換（1対1の置換の場合）
- エスケープ処理の追加

### 人間の承認が必要
- 認証・認可ロジックの変更
- データフロー全体に影響する修正
- ビジネスロジックに近い箇所の修正

### 絶対に行わないこと
- スキーマ変更
- 決済ロジックの変更
- セキュリティモデル全体の変更

## スキル連携

修正パッチ生成後、`/patch-validation` スキルで検証を推奨する。
