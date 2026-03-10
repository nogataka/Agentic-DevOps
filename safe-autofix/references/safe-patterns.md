# Safe Patterns リファレンス

自動修正の安全性を判断するためのパターン集です。各パターンについて、修正前後の例、リスクレベル、対応ツールを記載しています。

---

## 1. フォーマット修正

### 1.1 インデント（スペース/タブの統一）

**説明**: プロジェクトの設定に従い、インデントをスペースまたはタブに統一します。混在している場合に修正します。

**リスクレベル**: なし

**修正前**:
```typescript
function hello() {
\tconst a = 1;
    const b = 2;
\t  const c = 3;
}
```

**修正後**（2スペース設定の場合）:
```typescript
function hello() {
  const a = 1;
  const b = 2;
  const c = 3;
}
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| Prettier | `tabWidth`, `useTabs` 設定 |
| Biome | `formatter.indentStyle`, `formatter.indentWidth` |
| EditorConfig | `indent_style`, `indent_size` |

---

### 1.2 末尾セミコロン

**説明**: セミコロンの有無をプロジェクトの規約に統一します。

**リスクレベル**: なし

**修正前**（セミコロンあり設定の場合）:
```typescript
const name = "hello"
const age = 30
export default App
```

**修正後**:
```typescript
const name = "hello";
const age = 30;
export default App;
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| Prettier | `semi: true / false` |
| ESLint | `semi` ルール |
| Biome | `javascript.formatter.semicolons` |

---

### 1.3 クォートスタイル（シングル/ダブル）

**説明**: 文字列リテラルのクォートを統一します。テンプレートリテラルやクォートを含む文字列は除外されます。

**リスクレベル**: なし

**修正前**（シングルクォート設定の場合）:
```typescript
const greeting = "hello";
const name = "world";
const message = `${greeting} ${name}`;  // テンプレートリテラルは変更しない
const quote = "it's fine";              // 内部にシングルクォートがある場合は変更しない
```

**修正後**:
```typescript
const greeting = 'hello';
const name = 'world';
const message = `${greeting} ${name}`;
const quote = "it's fine";
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| Prettier | `singleQuote: true / false` |
| ESLint | `quotes` ルール |
| Biome | `javascript.formatter.quoteStyle` |

---

### 1.4 末尾カンマ

**説明**: 配列、オブジェクト、関数パラメータの末尾にカンマを追加または削除します。

**リスクレベル**: なし

**修正前**（末尾カンマあり設定の場合）:
```typescript
const config = {
  host: "localhost",
  port: 3000,
  debug: true
};

function setup(
  host: string,
  port: number,
  debug: boolean
) {}
```

**修正後**:
```typescript
const config = {
  host: "localhost",
  port: 3000,
  debug: true,
};

function setup(
  host: string,
  port: number,
  debug: boolean,
) {}
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| Prettier | `trailingComma: "all" / "es5" / "none"` |
| ESLint | `comma-dangle` ルール |
| Biome | `javascript.formatter.trailingCommas` |

---

### 1.5 改行コード（LF/CRLF）

**説明**: ファイルの改行コードをプロジェクトの規約に統一します。通常はLFに統一します。

**リスクレベル**: なし

**修正前**:
```
const a = 1;\r\n
const b = 2;\n
const c = 3;\r\n
```

**修正後**（LF統一の場合）:
```
const a = 1;\n
const b = 2;\n
const c = 3;\n
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| Prettier | `endOfLine: "lf"` |
| EditorConfig | `end_of_line = lf` |
| Git | `.gitattributes` の `eol=lf` |
| Biome | `formatter.lineEnding` |

---

### 1.6 最大行長

**説明**: 1行の文字数が設定値を超える場合、自動的に改行します。

**リスクレベル**: なし

**修正前**（80文字設定の場合）:
```typescript
const result = someFunction(firstArgument, secondArgument, thirdArgument, fourthArgument);
```

**修正後**:
```typescript
const result = someFunction(
  firstArgument,
  secondArgument,
  thirdArgument,
  fourthArgument,
);
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| Prettier | `printWidth: 80` |
| ESLint | `max-len` ルール（報告のみ、自動修正は限定的） |
| Biome | `formatter.lineWidth` |
| Black (Python) | `--line-length` |
| Ruff | `line-length` |

---

## 2. Import整理

### 2.1 未使用importの削除

**説明**: コード内で参照されていないimport文を削除します。

**リスクレベル**: なし

**修正前**:
```typescript
import { useState, useEffect, useCallback } from "react";
import { format } from "date-fns";
import { Button } from "./components/Button";

export function App() {
  const [count, setCount] = useState(0);
  // useEffect, useCallback, format, Button は未使用
  return <div>{count}</div>;
}
```

**修正後**:
```typescript
import { useState } from "react";

export function App() {
  const [count, setCount] = useState(0);
  return <div>{count}</div>;
}
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| ESLint | `no-unused-vars`（報告）+ `unused-imports/no-unused-imports`（修正） |
| TypeScript | `noUnusedLocals`（報告のみ） |
| Biome | `lint/correctness/noUnusedImports` |
| Ruff | `F401`（unused imports） |

**注意事項**: 副作用importには注意が必要です。`import "./styles.css"` や `import "reflect-metadata"` のようなimportは、未使用に見えても削除してはいけません。ツールが副作用importを正しく検出できない場合は手動確認が必要です。

---

### 2.2 importソート（組み込み → 外部 → 内部）

**説明**: import文をカテゴリごとにグループ化し、アルファベット順にソートします。

**リスクレベル**: なし

**修正前**:
```typescript
import { Button } from "./components/Button";
import { useState } from "react";
import path from "node:path";
import { format } from "date-fns";
import { logger } from "../utils/logger";
import fs from "node:fs";
```

**修正後**:
```typescript
import fs from "node:fs";
import path from "node:path";

import { format } from "date-fns";
import { useState } from "react";

import { logger } from "../utils/logger";
import { Button } from "./components/Button";
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| ESLint | `simple-import-sort/imports` プラグイン |
| Biome | `organizeImports` |
| isort (Python) | `isort .` |
| Ruff | `I001`（isort互換） |

---

### 2.3 重複importのマージ

**説明**: 同じモジュールから複数回importしている場合、1つのimport文にマージします。

**リスクレベル**: なし

**修正前**:
```typescript
import { useState } from "react";
import { useEffect } from "react";
import { useCallback } from "react";
```

**修正後**:
```typescript
import { useCallback, useEffect, useState } from "react";
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| ESLint | `no-duplicate-imports` ルール |
| Biome | `lint/suspicious/noDuplicateImports` |

---

### 2.4 型専用importの分離（TypeScript）

**説明**: 型のみをimportしている場合、`import type` 構文に変換します。ランタイムのバンドルサイズを削減でき、循環参照の回避にも寄与します。

**リスクレベル**: なし

**修正前**:
```typescript
import { User, createUser } from "./models";
import { Config } from "./config";  // Config は型としてのみ使用
```

**修正後**:
```typescript
import { createUser } from "./models";
import type { User } from "./models";
import type { Config } from "./config";
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| TypeScript | `verbatimModuleSyntax: true` |
| ESLint | `@typescript-eslint/consistent-type-imports` |
| Biome | `lint/style/useImportType` |

---

## 3. 軽微なコード修正

### 3.1 末尾空白の削除

**説明**: 行末の不要な空白文字を削除します。

**リスクレベル**: なし

**修正前**:
```typescript
const name = "hello";   ␣␣␣
function greet() {␣
  return name;␣␣
}
```

**修正後**:
```typescript
const name = "hello";
function greet() {
  return name;
}
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| Prettier | 自動的に削除 |
| ESLint | `no-trailing-spaces` ルール |
| EditorConfig | `trim_trailing_whitespace = true` |
| Biome | フォーマッタが自動削除 |

---

### 3.2 ファイル末尾の改行

**説明**: ファイル末尾に改行を追加します。POSIX準拠のテキストファイルには末尾改行が必要です。

**リスクレベル**: なし

**修正前**:
```typescript
export const config = {
  port: 3000,
};⌁ (ファイル終端、改行なし)
```

**修正後**:
```typescript
export const config = {
  port: 3000,
};
⌁ (ファイル終端、改行あり)
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| Prettier | 自動的に追加 |
| ESLint | `eol-last` ルール |
| EditorConfig | `insert_final_newline = true` |
| Biome | フォーマッタが自動追加 |

---

### 3.3 不要な型アサーションの削除

**説明**: TypeScriptコンパイラが型を正しく推論できる場合、冗長な型アサーション（`as` キャスト）を削除します。

**リスクレベル**: 低

**修正前**:
```typescript
const count = 0 as number;  // numberリテラルは推論可能
const items = [] as Array<string>;  // 文脈から推論可能な場合
```

**修正後**:
```typescript
const count = 0;
const items: string[] = [];
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| ESLint | `@typescript-eslint/no-unnecessary-type-assertion` |
| Biome | `lint/complexity/noExtraBooleanCast` 等 |

**注意事項**: 型アサーションの削除はコンパイラの型推論に依存します。複雑なジェネリクスや条件型が絡む場合は、削除後にtscでの再検証が必須です。

---

### 3.4 明示的な戻り値型アノテーション

**説明**: 関数の戻り値に明示的な型アノテーションを追加します。公開APIの関数に対して推奨されます。

**リスクレベル**: 低

**修正前**:
```typescript
export function getUser(id: string) {
  return db.users.findOne({ id });
}

export const formatDate = (date: Date) => {
  return date.toISOString();
};
```

**修正後**:
```typescript
export function getUser(id: string): Promise<User | null> {
  return db.users.findOne({ id });
}

export const formatDate = (date: Date): string => {
  return date.toISOString();
};
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| ESLint | `@typescript-eslint/explicit-function-return-type` |
| ESLint | `@typescript-eslint/explicit-module-boundary-types` |

**注意事項**: 戻り値型が複雑なジェネリクスやユニオン型になる場合、自動追加された型が冗長または不正確な場合があります。tscでの再検証が必要です。

---

### 3.5 console.logの削除（設定による）

**説明**: デバッグ用に残された `console.log` を削除します。`console.warn` や `console.error` は通常残します。

**リスクレベル**: 低

**修正前**:
```typescript
export function processOrder(order: Order) {
  console.log("Processing order:", order);  // デバッグ用
  const result = calculateTotal(order);
  console.log("Result:", result);           // デバッグ用
  console.error("Failed to process");       // これは残す
  return result;
}
```

**修正後**:
```typescript
export function processOrder(order: Order) {
  const result = calculateTotal(order);
  console.error("Failed to process");
  return result;
}
```

**対応ツール**:
| ツール | コマンド/ルール |
|--------|---------------|
| ESLint | `no-console` ルール（`allow: ["warn", "error"]`） |
| Biome | `lint/suspicious/noConsoleLog` |

**注意事項**: 意図的なログ出力（ユーザー向けCLI出力等）を削除しないよう注意が必要です。`// eslint-disable-next-line no-console` コメントがある行は修正対象外とします。プロジェクトによっては専用のloggerを使用するルールがあり、その場合はloggerへの置換が推奨されますが、自動修正の範囲は削除のみとします。

---

## 4. 自動修正禁止パターン（Never Auto-Fix）

以下のパターンは、コードの動作やセキュリティに影響を与える可能性があるため、自動修正を行ってはいけません。lintツールがautofix対応であっても、手動確認を必須とします。

### 4.1 ロジック変更

**説明**: 条件分岐、ループ、アルゴリズムなど、プログラムの実行パスを変更する修正です。

**該当するlintルールの例**:
- `prefer-const`: `let` → `const` の変換（変数の再代入がないことの保証が必要）
- `no-else-return`: else句の削除（制御フローの変更）
- `prefer-optional-chaining`: `&&` チェーン → `?.` への変換（短絡評価の挙動が変わる場合がある）
- `no-nested-ternary`: 三項演算子のリファクタリング

**危険な例**:
```typescript
// Before: && による短絡評価
const name = user && user.profile && user.profile.name;

// After: optional chaining（falsy値の扱いが異なる場合がある）
const name = user?.profile?.name;
// user.profile.name が "" (空文字) の場合、&& は "" を返すが
// ?. も "" を返す。ただし 0 や false の場合に挙動が変わるケースがある
```

---

### 4.2 エラーハンドリングの変更

**説明**: try-catch、エラー型、エラーメッセージなど、エラー処理に関わる修正です。

**該当するlintルールの例**:
- `no-throw-literal`: throw文の式変更
- `@typescript-eslint/no-floating-promises`: async関数のawait追加
- `prefer-promise-reject-errors`: reject引数の型変更

**危険な例**:
```typescript
// Before
throw "Something went wrong";

// After（lintが推奨する修正）
throw new Error("Something went wrong");
// Error オブジェクトに変わることで stack trace が追加され、
// catch 側のエラーハンドリングが影響を受ける可能性がある
```

---

### 4.3 APIレスポンスの変更

**説明**: リクエスト/レスポンスの型、ステータスコード、ヘッダーなど、API契約に関わる修正です。

**該当するlintルールの例**:
- `@typescript-eslint/no-explicit-any`: APIレスポンス型の `any` を具体型に変更
- `@typescript-eslint/strict-boolean-expressions`: レスポンス値のチェック方法変更

**危険な例**:
```typescript
// Before
app.get("/users", (req, res) => {
  const users: any = db.getUsers();
  res.json(users);
});

// After（anyを型付けすると、実行時のデータと型定義の不整合が起きる可能性がある）
app.get("/users", (req, res) => {
  const users: User[] = db.getUsers();
  res.json(users);
});
```

---

### 4.4 認証・認可コード

**説明**: 認証トークンの検証、権限チェック、セキュリティヘッダーなど、セキュリティに直結する修正です。

**理由**: セキュリティコードの修正は、たとえlintルール準拠であっても、セキュリティレビューなしに変更してはいけません。

**該当するファイル/ディレクトリパターン**:
- `**/auth/**`
- `**/middleware/auth*`
- `**/security/**`
- `**/permissions/**`
- `**/guards/**`

**危険な例**:
```typescript
// 認証ミドルウェア内の等値比較の変更
// Before
if (token == expectedToken) {  // == は型変換を行う

// After（lint推奨）
if (token === expectedToken) {  // === は厳密比較
// 通常は正しい修正だが、認証コードでは予期しない挙動変更のリスクがある
```

---

### 4.5 データベースクエリ

**説明**: SQLクエリ、ORMメソッド、マイグレーションスクリプトなど、データ永続化に関わる修正です。

**理由**: クエリの変更はデータの整合性に直結し、本番データに不可逆な影響を与える可能性があります。

**該当するファイル/ディレクトリパターン**:
- `**/migrations/**`
- `**/seeds/**`
- `**/queries/**`
- `**/*.sql`
- `**/prisma/schema.prisma`
- `**/drizzle/**`

**危険な例**:
```typescript
// Before
const users = await db.query("SELECT * FROM users WHERE active = 1");

// After（テンプレートリテラル化を推奨するlintルール）
const users = await db.query(`SELECT * FROM users WHERE active = 1`);
// 一見安全だが、SQLインジェクション対策のパラメータ化が必要な場合、
// テンプレートリテラルへの変換が安全とは限らない
```

---

## 5. リスクレベル早見表

| リスクレベル | 分類 | 修正方針 | 例 |
|------------|------|---------|---|
| なし | フォーマット | 自動修正 | インデント、クォート、セミコロン、カンマ |
| なし | import整理 | 自動修正 | 未使用import削除、ソート、マージ |
| なし | 空白 | 自動修正 | trailing whitespace、EOF改行 |
| 低 | 型アノテーション | 自動修正（tsc再検証必須） | 戻り値型追加、不要アサーション削除 |
| 低 | デバッグコード | 自動修正（設定による） | console.log削除 |
| 中 | コードスタイル | 要確認 | 変数リネーム、optional chaining変換 |
| 中 | 非推奨API | 要確認 | deprecated関数の置換 |
| 高 | ロジック | 手動修正 | 条件分岐、エラーハンドリング |
| 高 | セキュリティ | 手動修正（レビュー必須） | 認証、認可 |
| 高 | データ | 手動修正（レビュー必須） | DB、API契約 |

---

## 6. ツール別コマンドリファレンス

### JavaScript/TypeScript

```bash
# Prettier: フォーマット修正
npx prettier --write .

# ESLint: 安全なautofix
npx eslint . --fix

# Biome: 安全なチェック＆修正
npx biome check --fix --safe .

# TypeScript: 型チェック（修正はしない）
npx tsc --noEmit
```

### Python

```bash
# Ruff: lint + format
ruff check --fix .
ruff format .

# Black: フォーマット
black .

# isort: import整理
isort .

# mypy: 型チェック（修正はしない）
mypy .
```

### Go

```bash
# gofmt: フォーマット
gofmt -w .

# goimports: import整理 + フォーマット
goimports -w .

# golangci-lint: lint（一部autofix対応）
golangci-lint run --fix
```

### Rust

```bash
# rustfmt: フォーマット
cargo fmt

# clippy: lint（一部autofix対応）
cargo clippy --fix --allow-dirty
```
