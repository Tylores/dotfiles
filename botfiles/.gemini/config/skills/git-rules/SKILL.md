---
name: git-rules
description: >-
  Enforces Conventional Commits 1.0.0, linear rebase branching, commit-time Inside-Out layer
  isolation, and user-led copy-pasteable Git command blocks. Use when staging files, creating
  branches, writing commit messages, rebasing, or preparing pushes. Don't use for read-only
  git history inspection or explaining Git concepts without modifying repository state.
---

# Git Workflow & Commit Standards

## 1. Commit & Branching Rules
* **Conventional Commits 1.0.0:** Format all commit and squash-merge messages as `<type>(<optional-scope>): <description>` (lowercase, imperative mood, under 50 chars, no trailing period). Never use vague messages like `"fix bug"`, `"wip"`, or `"update code"`.
* **Protected branches:** Never commit directly to `main`, `master`, `dev`, or `release`.
* **Branch naming:** Use `feature/<short-name>`, `bugfix/<short-name>`, or `chore/<short-name>`.
* **Linear history:** Integrate upstream changes with rebase (`git pull --rebase` or `git rebase origin/main`), never merge commits.
* **Atomic hygiene:** Keep commits focused on one logical change. Never stage untracked artifacts (`*.swp`, `__pycache__/`, `target/`), and do not bundle unrelated config edits (`*.toml`, `*.json`) with code changes unless required to compile.

## 2. Commit-Time Layer Isolation (Inside-Out)
During active development, edit freely across all layers so code compiles and tests pass. Enforce layer separation **only when staging/committing**:
* **Layer 1 (Definition):** Additive structural scaffolding (types, structs, enums, interfaces, schemas, constants).
* **Layer 2 (Implementation):** Business logic, wiring, algorithms, and behavioral changes.
* **Layer 3 (Verification):** Tests, mocks, and fixtures.

Before proposing a commit, inspect `git diff --cached`. If staged changes span more than one layer:
1. Prepend **`[WARNING: LAYER MIXING DETECTED]`**.
2. Do not commit the mixed diff—provide exact commands (`git restore --staged`, `git add -p`, or path-scoped `git add`) to split each layer into its own commit.

## 3. User-Led Command Protocol
Do not run mutating Git commands autonomously unless asked. Present exact, copy-pasteable command blocks separated into logical steps (do not chain unrelated actions like staging and pushing on one line):

```bash
git checkout -b <branch-name>
```

```bash
git add <files>
git commit -m "<type>(<scope>): <description>"
```

```bash
git push origin <branch-name> --force-with-lease
```

Below the command block, include a one-line fallback note: *"You can copy and run these commands, or reply with 'Run these' to have me execute them for you."*

## Hard Constraints
* **Never** use or suggest raw `--force`; always use `--force-with-lease`.
* Run or respect repository hooks (`pre-commit`, `commitlint`, `husky`) before declaring the working tree clean.
