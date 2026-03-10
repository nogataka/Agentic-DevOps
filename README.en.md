# Agentic DevOps

A template kit that combines AI coding agents with GitHub Actions to automate DevOps workflows.

It automates five key workflows — PR review, vulnerability remediation, E2E test failure triage, lint/format auto-fix, and patch validation — so that an AI agent handles them before a human needs to step in.

---

## What Does This Repository Do?

In a traditional development flow, these tasks are handled manually:

1. When a PR is created, someone reviews it
2. When CodeQL raises an alert, someone investigates and fixes it
3. When E2E tests fail in CI, someone digs through logs to find the cause
4. When lint errors appear, someone runs `--fix` and commits

**Agentic DevOps** delegates these tasks to AI agents.

```
[Traditional]
  CI fails → Slack notification → Human reads logs → Investigates → Fixes

[Agentic DevOps]
  CI fails → GitHub Actions creates Issue → Copilot auto-triages
           → Human just reviews the result
```

---

## Two Layers

This kit is composed of two layers: **Skills** (what to do) and **GitHub Actions** (when to trigger).

| Layer | Purpose | Files |
|-------|---------|-------|
| **Skills** | The agent's "playbook" | `*/SKILL.md` |
| **GitHub Actions** | Event detection → auto-create Issues | `.github-template/workflows/*.yml` |
| **Copilot Instructions** | Repository-specific rules | `.github-template/copilot-instructions.md` |

**Skills are tool-agnostic.** They are written using `gh` CLI commands and work with any AI coding tool:

| Tool | Local Execution | CI/CD |
|------|----------------|-------|
| Claude Code | `/pr-review` slash commands | - |
| Codex CLI | Input as prompt | - |
| GitHub Copilot | `@copilot` on PRs/Issues | Auto-responds when assigned to Issues |

---

## Skills

### 1. PR Review (`pr-review/`)

Analyzes PR diffs to detect risks, rule violations, and missing tests, then posts structured review comments.

- **Trigger phrases**: "Review this PR", "PR review"
- **Analysis**: Security, API compatibility, performance, test coverage
- **Output**: Review comments categorized as Must Fix / Should Fix / Suggestion
- **Reference**: `references/review-checklist.md` (120-item review checklist)

### 2. CodeQL Fix (`codeql-fix/`)

Analyzes CodeQL code scanning alerts and proposes fix patches.

- **Trigger phrases**: "CodeQL alert", "Fix vulnerability", "Code scanning"
- **Process**: Classify vulnerability → Map to secure coding pattern → Generate patch
- **Output**: Vulnerability summary + diff patch + verification steps
- **Reference**: `references/vulnerability-patterns.md` (8 vulnerability categories)

### 3. E2E Triage (`e2e-triage/`)

Analyzes CI E2E test failures and classifies root causes into 4 categories.

- **Trigger phrases**: "CI failed", "E2E test failure", "Triage"
- **Categories**:
  - **Product Defect** — Actual bug caused by code changes
  - **Test Defect** — Test code issue (stale locators, etc.)
  - **Flaky Test** — Timing-dependent, non-deterministic
  - **Environment Issue** — CI environment-specific problem
- **Reference**: `references/failure-categories.md` (14 failure patterns)

### 4. Safe Auto-Fix (`safe-autofix/`)

Safely auto-fixes lint errors, formatting violations, and import organization.

- **Trigger phrases**: "Fix lint errors", "Autofix", "Format code"
- **Safety rule**: Only fixes formatting/imports. Never changes logic.
- **Output**: Fixed files + diff summary + optional PR creation
- **Reference**: `references/safe-patterns.md` (safe pattern catalog + tool commands)

### 5. Patch Validation (`patch-validation/`)

Runs lint, type checks, and tests against current changes to verify patch safety.

- **Trigger phrases**: "Validate patch", "Verify changes"
- **Checks**: Lint → Type check → Unit tests → (optional) E2E tests
- **Output**: PASS / FAIL verdict + validation summary

---

## GitHub Actions Workflows

Designed for **GitHub Copilot Coding Agent**. **No external API keys required.**

Every workflow follows the same pattern:

```
GitHub event occurs → Workflow fires → Collects context → Creates Issue → Assigns to Copilot
                                                                          ↓
                                                                Copilot reads Issue and acts
                                                                (triage / create fix PR / etc.)
```

### Automatic Triggers (Workflows)

| File | Trigger | Action |
|------|---------|--------|
| `copilot-e2e-triage.yml` | E2E test workflow failure | Collects failure logs → Creates Issue → Copilot triages |
| `copilot-safe-autofix.yml` | Lint/format workflow failure or manual | Collects lint errors → Creates Issue → Copilot creates fix PR |
| `copilot-codeql-fix.yml` | CodeQL completion / weekday schedule / manual | Collects open alerts → Creates Issue → Copilot fixes |

### Manual Triggers (Issue Templates)

| File | Purpose |
|------|---------|
| `ISSUE_TEMPLATE/copilot-pr-review.md` | Request PR review from Copilot |
| `ISSUE_TEMPLATE/copilot-patch-validation.md` | Request patch validation from Copilot |

### About PR Review

PR review can be handled by Copilot's **built-in code review feature**. No workflow needed — just enable it in repository settings. Use the Issue template when you need more detailed, structured reviews.

---

## Setup Guide

### Step 1: Verify Prerequisites

Ensure the following are in place:

- [ ] GitHub Copilot enabled plan (Business or Enterprise)
- [ ] GitHub Copilot access permitted for the target repository
- [ ] `gh` CLI installed (used in workflows)

```bash
# Verify gh CLI installation
gh --version

# Verify GitHub authentication
gh auth status
```

### Step 2: Enable Copilot Coding Agent

The Copilot Coding Agent allows Copilot to automatically read code and create PRs when assigned to Issues.

1. Go to the target repository's **Settings**
2. Navigate to **Copilot** → **Coding agent** in the left menu
3. Set to **Enable**

> **Note**: If Copilot settings are restricted by Organization policy, ask your Organization admin to enable it.

### Step 3: Enable Copilot Code Review (Recommended)

This feature enables Copilot to automatically post review comments when PRs are created or updated.

1. Go to the target repository's **Settings**
2. Navigate to **Copilot** → **Code review** in the left menu
3. Set to **Enable**

This automates PR review without needing a separate workflow file.

### Step 4: Copy Files

Run the following from the root of your target repository:

```bash
# Set the path to the Agentic-DevOps repository
AGENTIC_DEVOPS="/path/to/Agentic-DevOps"

# Create .github directories
mkdir -p .github/workflows .github/ISSUE_TEMPLATE

# Copilot Instructions (required)
# → Defines rules for Copilot during code review and Issue handling
cp "$AGENTIC_DEVOPS/.github-template/copilot-instructions.md" .github/copilot-instructions.md

# Workflows (copy what you need)
# All workflows:
cp "$AGENTIC_DEVOPS/.github-template/workflows/"*.yml .github/workflows/

# Or copy individually:
# cp "$AGENTIC_DEVOPS/.github-template/workflows/copilot-e2e-triage.yml" .github/workflows/
# cp "$AGENTIC_DEVOPS/.github-template/workflows/copilot-safe-autofix.yml" .github/workflows/
# cp "$AGENTIC_DEVOPS/.github-template/workflows/copilot-codeql-fix.yml" .github/workflows/

# Issue templates (for manual Copilot requests)
cp "$AGENTIC_DEVOPS/.github-template/ISSUE_TEMPLATE/"*.md .github/ISSUE_TEMPLATE/
```

### Step 5: Customize Workflows

Check the `⚠️` comments in each workflow YAML and update them for your repository.

#### `copilot-e2e-triage.yml`

```yaml
# Before (template default)
workflows: ["E2E Tests"]

# After (match your actual workflow name)
workflows: ["Playwright Tests"]  # example
```

This workflow name must match the `name:` field of your existing E2E test workflow.

#### `copilot-safe-autofix.yml`

```yaml
# Before
workflows: ["Lint and Format"]

# After
workflows: ["CI"]  # example: if lint is part of your CI workflow
```

#### `copilot-codeql-fix.yml`

```yaml
# Before
workflows: ["CodeQL"]

# After (match your CodeQL workflow name)
workflows: ["CodeQL Analysis"]  # example
```

> **How to find workflow names**: Check the `name:` field in YAML files under your repository's `.github/workflows/` directory.

### Step 6: Create Labels

The workflows assign labels when creating Issues. Create these labels beforehand:

```bash
# Run in the target repository
gh label create "agent" --description "Issues created/handled by AI agent" --color "7057ff"
gh label create "triage" --description "Needs triage" --color "d73a4a"
gh label create "e2e" --description "E2E test related" --color "0075ca"
gh label create "autofix" --description "Auto-fix target" --color "0e8a16"
gh label create "style" --description "Code style/formatting" --color "fef2c0"
gh label create "security" --description "Security related" --color "b60205"
gh label create "codeql" --description "CodeQL alert related" --color "e4e669"
gh label create "review" --description "Review request" --color "fbca04"
gh label create "validation" --description "Validation request" --color "c2e0c6"
```

### Step 7: Customize Copilot Instructions

`.github/copilot-instructions.md` tells Copilot repository-specific rules. Customize the template for your project.

Consider adding:

- Project-specific coding conventions
- Framework/library-specific guidelines
- How to run tests (`npm test`, `pytest`, `go test`, etc.)
- Branch strategy (`main` / `develop` / feature branches)

### Step 8: Verify Setup

#### Verify Automatic Workflows

1. Intentionally fail an E2E test to check if `copilot-e2e-triage.yml` creates an Issue
2. Push a commit with lint errors to check if `copilot-safe-autofix.yml` fires

#### Verify Manual Triggers

1. Go to repository **Issues** → **New Issue** and select a template
2. Choose "Copilot: PR Review" template, fill in a PR number, and create
3. Verify that Copilot responds automatically

#### Verify Copilot Code Review

1. Create a PR with a small change
2. Check if Copilot automatically posts review comments

---

## Guardrails (Safety Rules)

All skills and workflows have a three-tier safety model:

| Level | Scope | Agent Behavior |
|-------|-------|----------------|
| **Auto Allowed** | Formatting, import cleanup, typo fixes | Auto-fix and create PR |
| **Human Approval** | Auth logic, API contracts, business logic | Report via Issue only. Human decides. |
| **Never Auto** | DB schema changes, payment logic, security model | Out of scope. Agent does not touch. |

---

## Architecture

```
[GitHub Event]                             [Copilot Action]
   │
   ├─ E2E test failure
   │   └─ copilot-e2e-triage.yml
   │       └─ Issue with failure logs     → Copilot analyzes and triages
   │
   ├─ Lint/Format check failure
   │   └─ copilot-safe-autofix.yml
   │       └─ Issue with lint errors      → Copilot creates safe fix PR
   │
   ├─ CodeQL scan completed
   │   └─ copilot-codeql-fix.yml
   │       └─ Issue with alert details    → Copilot creates fix PR
   │
   ├─ PR opened/updated
   │   └─ Copilot Code Review (built-in)  → Auto-posts review comments
   │
   └─ @copilot mention
       └─ Copilot responds                → Interactive assistance
```

### Chained Flows

```
Lint/format failure
  └─ Copilot → Creates fix PR
      └─ Copilot Code Review → Auto-validates
          ├─ Clean → Ready to merge
          └─ Issues found → Notifies

CodeQL alert
  └─ Copilot → Creates fix PR
      └─ Copilot Code Review → Security-focused review

E2E test failure
  └─ Copilot → Posts triage result as Issue comment
      ├─ Product Defect → Suggests bug fix
      ├─ Test Defect → Creates test fix PR
      ├─ Flaky Test → Suggests stabilization
      └─ Environment → Suggests infra investigation
```

---

## Directory Structure

```
Agentic-DevOps/
│
├── README.md                              ← Japanese documentation
├── README.en.md                           ← This file (English)
│
├── .github-template/                      ← Templates to copy to target repos
│   ├── copilot-instructions.md            ← Copilot rule definitions
│   ├── workflows/
│   │   ├── copilot-e2e-triage.yml         ← E2E failure → Issue creation
│   │   ├── copilot-safe-autofix.yml       ← Lint failure → Issue creation
│   │   └── copilot-codeql-fix.yml         ← CodeQL → Issue creation
│   └── ISSUE_TEMPLATE/
│       ├── copilot-pr-review.md           ← PR review request template
│       └── copilot-patch-validation.md    ← Patch validation request template
│
├── pr-review/                             ← PR Review skill
│   ├── SKILL.md
│   └── references/
│       └── review-checklist.md            ← 120-item review checklist
│
├── codeql-fix/                            ← CodeQL Fix skill
│   ├── SKILL.md
│   └── references/
│       └── vulnerability-patterns.md      ← 8-category vulnerability patterns
│
├── e2e-triage/                            ← E2E Triage skill
│   ├── SKILL.md
│   └── references/
│       └── failure-categories.md          ← 14 failure pattern categories
│
├── safe-autofix/                          ← Safe Auto-Fix skill
│   ├── SKILL.md
│   └── references/
│       └── safe-patterns.md              ← Safe pattern catalog
│
└── patch-validation/                      ← Patch Validation skill
    └── SKILL.md
```

---

## FAQ

### Q: Do I need an API key?

**No.** It works with a GitHub Copilot subscription (Business or Enterprise). The workflows only use `GITHUB_TOKEN`, which is automatically provided by GitHub Actions.

### Q: Can I use this with Claude Code or Codex CLI?

**Yes.** The skills (SKILL.md) are written using `gh` CLI commands and are tool-agnostic. In Claude Code, they fire via slash commands like `/pr-review`. In Codex CLI, you input them as prompts. The GitHub Actions workflows are designed for Copilot, but the skills themselves work with any tool.

### Q: Will the workflows create too many Issues?

`copilot-codeql-fix.yml` has built-in duplicate detection — it skips creating a new Issue if one with the same labels is already open. E2E triage and safe-autofix only create Issues on failure, so their frequency is tied to your CI failure rate.

### Q: Can I add custom review criteria?

Add project-specific rules to `.github/copilot-instructions.md`. Copilot reads this file and applies the rules during code review and code generation.

### Q: Will this affect my existing CI/CD pipeline?

**No.** These workflows only observe `workflow_run` events from your existing workflows — they don't interfere with their execution. They perform lightweight operations: creating Issues and assigning them to Copilot.
