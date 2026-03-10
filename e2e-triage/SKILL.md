---
name: e2e-triage
description: |
  E2Eテスト失敗をトリアージするスキル。CIログ、テスト出力、スクリーンショット、最近のcommit diffを分析し、失敗の根本原因を特定する。
  「E2Eテスト失敗」「CIが落ちた」「テスト分析」「triage」「CI失敗」で発火。
user-invocable: true
---

# E2E Triage スキル

CIのE2Eテスト失敗を分析し、根本原因の特定と次のアクションを提案する。

## 前提条件

**実行前に必ず確認する:**

```bash
gh auth status
```

## 入力の取得

### 1. 失敗したWorkflow Runの特定

ユーザーが Run ID を指定しない場合:

```bash
# 最新の失敗したRunを取得
gh run list --status failure --limit 5 --json databaseId,name,conclusion,createdAt,headBranch
```

ユーザーにどのRunを分析するか確認する。

### 2. CIログの取得

```bash
# Run全体のログ
gh run view <RUN_ID> --log-failed

# Job一覧
gh run view <RUN_ID> --json jobs --jq '.jobs[] | {name, conclusion, steps: [.steps[] | select(.conclusion=="failure") | {name, conclusion}]}'
```

### 3. テストアーティファクトの取得

```bash
# アーティファクト一覧
gh run view <RUN_ID> --json artifacts

# アーティファクトダウンロード（スクリーンショット、trace等）
gh run download <RUN_ID> -D /tmp/ci-artifacts/
```

### 4. 最近のコミットdiff

```bash
# このRunに含まれるコミット
gh run view <RUN_ID> --json headSha -q '.headSha'

# 最近のdiff（mainとの差分）
git diff main...<HEAD_SHA> --stat
git diff main...<HEAD_SHA>
```

## 失敗分類

以下の4カテゴリに分類する:

### 1. プロダクト欠陥 (Product Defect)
- 実際のバグ。コードの変更が原因で機能が壊れている
- **特徴**: 最近のコミットで関連コードが変更されている、一貫して再現する
- **アクション**: バグ修正が必要

### 2. テスト欠陥 (Test Defect)
- テストコード自体の問題。ロケーターの変更、テストデータの不整合など
- **特徴**: UIの変更後にロケーターが古い、テストの前提条件が変わった
- **アクション**: テストコードの修正が必要

### 3. Flaky テスト (Flaky Test)
- タイミング依存、非決定的な振る舞い
- **特徴**: 再実行で成功する場合がある、waitが不十分、ネットワーク依存
- **アクション**: テストの安定化（適切なwait、リトライ戦略）

### 4. 環境問題 (Environment Issue)
- CI環境固有の問題。リソース不足、ネットワーク問題、依存サービスのダウン
- **特徴**: ローカルでは再現しない、タイムアウト、接続エラー
- **アクション**: インフラ/環境の調査

## 分析処理

### Step 1: エラーメッセージの解析
CIログからエラーメッセージ、スタックトレース、失敗したテスト名を抽出。

### Step 2: 失敗パターンのマッチング
`references/failure-categories.md` の既知パターンとマッチング。

### Step 3: 最近の変更との相関分析
失敗したテストに関連するファイルが最近変更されたか確認。

### Step 4: Flaky判定
同じテストが過去に不安定だった履歴があるか確認:
```bash
# 過去のRunで同じテストが失敗しているか
gh run list --limit 20 --json databaseId,conclusion,createdAt
```

### Step 5: 根本原因の推定
上記の情報を総合して、最も可能性の高い原因を特定。

## 出力フォーマット

```markdown
## E2E Failure Triage

### サマリー
| 項目 | 値 |
|------|-----|
| Workflow Run | #RUN_ID |
| ブランチ | branch-name |
| 失敗テスト数 | X / Y |
| 失敗カテゴリ | Product Defect / Test Defect / Flaky / Environment |
| 確信度 | High / Medium / Low |

### 失敗したテスト一覧
| テスト名 | エラー概要 | カテゴリ |
|----------|-----------|---------|
| test_name | error message | カテゴリ |

### 根本原因分析
[根本原因の詳細な説明]

### 関連する最近の変更
- [commit hash] [commit message] -- [関連性の説明]

### 推奨アクション
1. [次に取るべきステップ]

### 担当者候補
- [CODEOWNERSやgit blameから特定した担当者]
```

## ガードレール

- テスト結果の分析のみ行う。ソースコードの変更は行わない
- 修正が必要な場合は `/safe-autofix` や手動修正を提案する
- Flaky判定は慎重に行い、根拠を明示する
