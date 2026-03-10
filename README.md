# Agentic DevOps

> **English version**: [README.en.md](./README.en.md)

AI コーディングエージェントと GitHub Actions を組み合わせた、自動化 DevOps パイプラインのテンプレートキットです。

PR レビュー、脆弱性修正、E2E テスト失敗のトリアージ、lint/format の自動修正、パッチ検証の 5 つのワークフローを、人が介入する前にエージェントが自動で処理します。

---

## このリポジトリは何をするのか

従来の開発フローでは、以下のような作業を人が手動で行っています:

1. PR が作られたら、誰かがレビューする
2. CodeQL がアラートを出したら、誰かが調査して修正する
3. CI の E2E テストが落ちたら、誰かがログを見て原因を調べる
4. lint エラーが出たら、誰かが `--fix` を実行してコミットする

**Agentic DevOps** は、これらの作業を AI エージェントに委任します。

```
[従来]
  CI が落ちた → Slack通知 → 人がログを見る → 原因を調べる → 修正する

[Agentic DevOps]
  CI が落ちた → GitHub Actions が Issue を作成 → Copilot が自動でトリアージ
              → 人は結果を確認するだけ
```

---

## 2つのレイヤー

このキットは **スキル**（何をするか）と **GitHub Actions**（いつ動かすか）の 2 層で構成されています。

| レイヤー | 役割 | ファイル |
|---------|------|---------|
| **スキル** | エージェントの「手順書」 | `*/SKILL.md` |
| **GitHub Actions** | イベント検知 → Issue 自動作成 | `.github-template/workflows/*.yml` |
| **Copilot Instructions** | リポジトリ固有のルール | `.github-template/copilot-instructions.md` |

**スキルはツール非依存です。** `gh` CLI ベースで記述されているため、以下のどのツールからでも実行できます:

| ツール | ローカル実行 | CI/CD |
|--------|-------------|-------|
| Claude Code | `/pr-review` 等のスラッシュコマンド | - |
| Codex CLI | プロンプトとして入力 | - |
| GitHub Copilot | PR / Issue 上で `@copilot` | Issue assign で自動対応 |

---

## スキル一覧

### 1. PR Review（`pr-review/`）

PR の差分を分析し、リスク・ルール違反・テスト不足を検出してレビューコメントを投稿します。

- **発火ワード**: 「PRレビューして」「PR review」
- **分析観点**: セキュリティ、API互換性、パフォーマンス、テストカバレッジ
- **出力**: Must Fix / Should Fix / Suggestion に分類されたレビューコメント
- **参照資料**: `references/review-checklist.md`（120項目のレビューチェックリスト）

### 2. CodeQL Fix（`codeql-fix/`）

CodeQL の code scanning アラートを分析し、脆弱性の修正パッチを提案します。

- **発火ワード**: 「CodeQLアラート」「脆弱性を修正」「code scanning」
- **処理**: 脆弱性分類 → セキュアコーディングパターンへのマッピング → パッチ生成
- **出力**: 脆弱性サマリー + diff 形式の修正パッチ + 検証手順
- **参照資料**: `references/vulnerability-patterns.md`（8カテゴリの脆弱性パターン集）

### 3. E2E Triage（`e2e-triage/`）

CI の E2E テスト失敗を分析し、根本原因を 4 カテゴリに分類します。

- **発火ワード**: 「CIが落ちた」「E2Eテスト失敗」「triage」
- **分類カテゴリ**:
  - **Product Defect** — 実際のバグ（コード変更が原因）
  - **Test Defect** — テストコードの問題（古いロケーター等）
  - **Flaky Test** — タイミング依存、非決定的
  - **Environment Issue** — CI 環境固有の問題
- **参照資料**: `references/failure-categories.md`（14パターンの失敗分類表）

### 4. Safe Auto-Fix（`safe-autofix/`）

lint エラー・フォーマット違反・import 整理を安全に自動修正します。

- **発火ワード**: 「lintエラーを修正」「autofix」「フォーマット修正」
- **安全ルール**: フォーマット/import 整理のみ自動。ロジック変更は絶対に行わない
- **出力**: 修正済みファイル + 差分サマリー + オプションで PR 作成
- **参照資料**: `references/safe-patterns.md`（安全パターン一覧 + ツール別コマンド）

### 5. Patch Validation（`patch-validation/`）

現在の変更に対して lint、型チェック、テストを実行し、パッチの安全性を検証します。

- **発火ワード**: 「パッチを検証」「変更を検証」「validate patch」
- **検証項目**: lint → 型チェック → ユニットテスト → （オプション）E2E テスト
- **出力**: PASS / FAIL 判定 + 検証結果サマリー

---

## GitHub Actions ワークフロー

GitHub Copilot Coding Agent を使う設計です。**外部 API Key は不要**です。

各ワークフローの動作パターンは同じです:

```
GitHub イベント発生 → ワークフローが起動 → 情報を収集 → Issue を作成 → Copilot にアサイン
                                                                    ↓
                                                          Copilot が Issue を読んで対応
                                                          （トリアージ / 修正 PR 作成 等）
```

### 自動トリガー（ワークフロー）

| ファイル | トリガー | 動作 |
|---------|---------|------|
| `copilot-e2e-triage.yml` | E2E テストワークフロー失敗 | 失敗ログを収集して Issue 作成 → Copilot がトリアージ |
| `copilot-safe-autofix.yml` | lint/format ワークフロー失敗 or 手動 | lint エラーログを収集して Issue 作成 → Copilot が修正 PR 作成 |
| `copilot-codeql-fix.yml` | CodeQL 完了 / 平日定期 / 手動 | open アラートを収集して Issue 作成 → Copilot が修正 |

### 手動トリガー（Issue テンプレート）

| ファイル | 用途 |
|---------|------|
| `ISSUE_TEMPLATE/copilot-pr-review.md` | PR レビューを Copilot に依頼 |
| `ISSUE_TEMPLATE/copilot-patch-validation.md` | パッチ検証を Copilot に依頼 |

### PR Review について

PR レビューは Copilot の**組み込みコードレビュー機能**で対応できます。ワークフローは不要で、リポジトリ設定で有効にするだけです。より詳細なレビューが必要な場合は Issue テンプレートを使ってください。

---

## セットアップガイド

### Step 1: 前提条件の確認

以下が揃っていることを確認してください:

- [ ] GitHub Copilot が有効なプラン（Business または Enterprise）
- [ ] 対象リポジトリで GitHub Copilot のアクセスが許可されている
- [ ] `gh` CLI がインストール済み（ワークフロー内で使用）

```bash
# gh CLI のインストール確認
gh --version

# GitHub への認証確認
gh auth status
```

### Step 2: Copilot Coding Agent の有効化

Copilot Coding Agent は、Issue にアサインされた Copilot が自動でコードを読み、PR を作成する機能です。

1. 対象リポジトリの **Settings** を開く
2. 左メニューから **Copilot** → **Coding agent** を選択
3. **Enable** にする

> **注意**: Organization で Copilot の設定がポリシーで制限されている場合は、Organization の管理者に有効化を依頼してください。

### Step 3: Copilot Code Review の有効化（推奨）

PR が作成・更新されたときに、Copilot が自動でレビューコメントを付ける機能です。

1. 対象リポジトリの **Settings** を開く
2. 左メニューから **Copilot** → **Code review** を選択
3. **Enable** にする

これにより、`copilot-pr-review.yml` ワークフローなしで PR レビューが自動化されます。

### Step 4: ファイルのコピー

対象リポジトリのルートディレクトリで以下を実行します:

```bash
# Agentic-DevOps リポジトリのパスを設定
AGENTIC_DEVOPS="/path/to/Agentic-DevOps"

# .github ディレクトリの作成
mkdir -p .github/workflows .github/ISSUE_TEMPLATE

# Copilot Instructions（必須）
# → Copilot がコードレビューや Issue 対応する際のルールを定義
cp "$AGENTIC_DEVOPS/.github-template/copilot-instructions.md" .github/copilot-instructions.md

# ワークフロー（必要なものを選択してコピー）
# 全部入り:
cp "$AGENTIC_DEVOPS/.github-template/workflows/"*.yml .github/workflows/

# または個別にコピー:
# cp "$AGENTIC_DEVOPS/.github-template/workflows/copilot-e2e-triage.yml" .github/workflows/
# cp "$AGENTIC_DEVOPS/.github-template/workflows/copilot-safe-autofix.yml" .github/workflows/
# cp "$AGENTIC_DEVOPS/.github-template/workflows/copilot-codeql-fix.yml" .github/workflows/

# Issue テンプレート（手動でCopilotに依頼するためのテンプレート）
cp "$AGENTIC_DEVOPS/.github-template/ISSUE_TEMPLATE/"*.md .github/ISSUE_TEMPLATE/
```

### Step 5: ワークフローのカスタマイズ

各ワークフロー YAML 内の `⚠️` コメントを確認し、リポジトリに合わせて修正してください。

#### `copilot-e2e-triage.yml`

```yaml
# 変更前（テンプレートのデフォルト）
workflows: ["E2E Tests"]

# 変更後（実際のワークフロー名に合わせる）
workflows: ["Playwright Tests"]  # 例
```

このワークフロー名は、E2E テストを実行している既存のワークフローの `name:` フィールドと一致させてください。

#### `copilot-safe-autofix.yml`

```yaml
# 変更前
workflows: ["Lint and Format"]

# 変更後
workflows: ["CI"]  # 例: lint が CI ワークフローに含まれる場合
```

#### `copilot-codeql-fix.yml`

```yaml
# 変更前
workflows: ["CodeQL"]

# 変更後（CodeQL のワークフロー名に合わせる）
workflows: ["CodeQL Analysis"]  # 例
```

> **ワークフロー名の確認方法**: リポジトリの `.github/workflows/` にある YAML ファイルの `name:` フィールドを確認してください。

### Step 6: ラベルの作成

ワークフローが Issue 作成時にラベルを付与します。以下のラベルを事前に作成してください:

```bash
# 対象リポジトリで実行
gh label create "agent" --description "AI エージェントが作成/対応する Issue" --color "7057ff"
gh label create "triage" --description "トリアージが必要" --color "d73a4a"
gh label create "e2e" --description "E2E テスト関連" --color "0075ca"
gh label create "autofix" --description "自動修正対象" --color "0e8a16"
gh label create "style" --description "コードスタイル/フォーマット" --color "fef2c0"
gh label create "security" --description "セキュリティ関連" --color "b60205"
gh label create "codeql" --description "CodeQL アラート関連" --color "e4e669"
gh label create "review" --description "レビュー依頼" --color "fbca04"
gh label create "validation" --description "検証依頼" --color "c2e0c6"
```

### Step 7: Copilot Instructions のカスタマイズ

`.github/copilot-instructions.md` はリポジトリ固有のルールを Copilot に伝えるファイルです。テンプレートの内容をベースに、プロジェクトに合わせてカスタマイズしてください。

追加を検討すべき項目:

- プロジェクト固有のコーディング規約
- 使用しているフレームワーク/ライブラリの注意点
- テストの実行方法（`npm test`, `pytest`, `go test` 等）
- ブランチ戦略（`main` / `develop` / feature branches）

### Step 8: 動作確認

#### 自動ワークフローの確認

1. E2E テストを意図的に失敗させて、`copilot-e2e-triage.yml` が Issue を作成するか確認
2. lint エラーを含むコミットをプッシュして、`copilot-safe-autofix.yml` が動作するか確認

#### 手動トリガーの確認

1. リポジトリの **Issues** → **New Issue** からテンプレートを選択
2. 「Copilot: PR Review 依頼」を選択し、PR 番号を記入して作成
3. Copilot が自動で応答するか確認

#### Copilot Code Review の確認

1. 小さな変更で PR を作成
2. Copilot が自動でレビューコメントを付けるか確認

---

## ガードレール（安全性ルール）

すべてのスキルとワークフローに、以下の 3 段階の安全性ルールが組み込まれています:

| レベル | 対象 | エージェントの動作 |
|-------|------|-----------------|
| **Auto Allowed** | フォーマット修正、import 整理、typo 修正 | 自動で修正し、PR を作成する |
| **Human Approval** | 認証/認可ロジック、API 契約変更、ビジネスロジック | Issue で報告のみ。修正は人が判断する |
| **Never Auto** | DB スキーマ変更、決済ロジック、セキュリティモデル変更 | 対象外。エージェントは触れない |

---

## アーキテクチャ

```
[GitHub Event]                          [Copilot の動き]
   │
   ├─ E2E テスト失敗
   │   └─ copilot-e2e-triage.yml
   │       └─ 失敗ログ付き Issue 作成    → Copilot がログを分析しトリアージ
   │
   ├─ Lint/Format チェック失敗
   │   └─ copilot-safe-autofix.yml
   │       └─ lint エラー付き Issue 作成  → Copilot が安全な修正のみ PR 作成
   │
   ├─ CodeQL スキャン完了
   │   └─ copilot-codeql-fix.yml
   │       └─ アラート付き Issue 作成    → Copilot が修正パッチ付き PR 作成
   │
   ├─ PR 作成/更新
   │   └─ Copilot Code Review（組込）   → 自動でレビューコメント投稿
   │
   └─ @copilot メンション
       └─ Copilot が応答               → インタラクティブに対応
```

### 連携フロー

```
lint/format 失敗
  └─ Copilot → 修正 PR 作成
      └─ Copilot Code Review → 自動検証
          ├─ 問題なし → マージ可能
          └─ 問題あり → 修正必要を通知

CodeQL アラート
  └─ Copilot → 修正 PR 作成
      └─ Copilot Code Review → セキュリティ観点でレビュー

E2E テスト失敗
  └─ Copilot → トリアージ結果を Issue にコメント
      ├─ Product Defect → バグ修正の提案
      ├─ Test Defect → テスト修正 PR 作成
      ├─ Flaky Test → テスト安定化の提案
      └─ Environment → インフラ調査の提案
```

---

## ディレクトリ構成

```
Agentic-DevOps/
│
├── README.md                              ← このファイル（日本語）
├── README.en.md                           ← 英語版
│
├── .github-template/                      ← 対象リポジトリにコピーするテンプレート
│   ├── copilot-instructions.md            ← Copilot のルール定義
│   ├── workflows/
│   │   ├── copilot-e2e-triage.yml         ← E2E 失敗 → Issue 作成
│   │   ├── copilot-safe-autofix.yml       ← lint 失敗 → Issue 作成
│   │   └── copilot-codeql-fix.yml         ← CodeQL → Issue 作成
│   └── ISSUE_TEMPLATE/
│       ├── copilot-pr-review.md           ← PR レビュー依頼テンプレート
│       └── copilot-patch-validation.md    ← パッチ検証依頼テンプレート
│
├── pr-review/                             ← PR Review スキル
│   ├── SKILL.md                           ← スキル定義
│   └── references/
│       └── review-checklist.md            ← 120項目のレビューチェックリスト
│
├── codeql-fix/                            ← CodeQL Fix スキル
│   ├── SKILL.md
│   └── references/
│       └── vulnerability-patterns.md      ← 8カテゴリの脆弱性パターン集
│
├── e2e-triage/                            ← E2E Triage スキル
│   ├── SKILL.md
│   └── references/
│       └── failure-categories.md          ← 14パターンの失敗分類表
│
├── safe-autofix/                          ← Safe Auto-Fix スキル
│   ├── SKILL.md
│   └── references/
│       └── safe-patterns.md              ← 安全パターン一覧
│
└── patch-validation/                      ← Patch Validation スキル
    └── SKILL.md
```

---

## よくある質問

### Q: API Key は必要ですか？

**不要です。** GitHub Copilot のサブスクリプション（Business / Enterprise）があれば動作します。ワークフロー内では `GITHUB_TOKEN`（自動提供）のみ使用しています。

### Q: Claude Code や Codex CLI でも使えますか？

**使えます。** スキル（SKILL.md）は `gh` CLI ベースで記述されているため、ツールに依存しません。Claude Code では `/pr-review` のようにスラッシュコマンドで発火し、Codex CLI ではプロンプトとして入力します。GitHub Actions のワークフローは Copilot 向けですが、スキル自体はどのツールでも動作します。

### Q: ワークフローが Issue を作りすぎませんか？

`copilot-codeql-fix.yml` には重複チェックが組み込まれています。同じラベルの open Issue が既にある場合は新規作成をスキップします。E2E triage と safe-autofix も、失敗時のみ Issue を作成するため、頻度は CI の失敗頻度に連動します。

### Q: カスタムのレビュー観点を追加できますか？

`.github/copilot-instructions.md` にプロジェクト固有のルールを追記してください。Copilot はこのファイルを読み込んでレビューやコード生成に反映します。

### Q: 既存の CI/CD パイプラインに影響しますか？

**影響しません。** これらのワークフローは既存のワークフローの `workflow_run` イベントを監視するだけで、既存のワークフローの実行には干渉しません。Issue を作成して Copilot にアサインするという軽量な処理のみ行います。
