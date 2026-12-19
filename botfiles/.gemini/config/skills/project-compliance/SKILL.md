---
name: project-compliance
description: >-
  Audits a codebase against active global and workspace rules and skills (language defaults,
  git hygiene, and domain invariants) and produces a severity-ranked report with remediation
  diffs. Use when the user asks for a compliance review, paradigm audit, or codebase check.
  Don't use for routine feature development, single-file edits, or quick bugfixes unless an
  audit is explicitly requested.
---

# Project Compliance Audit

## Workflow
1. **Stack Scan:** Inspect root manifests and configs (`Cargo.toml`, `go.mod`, `pyproject.toml`, `CMakeLists.txt`, `Dockerfile`, `.git`, `component_definition.json`, `static_inputs.json`) to detect active languages and frameworks.
2. **Load Active Standards:** Match the detected stack against:
   * Global rules in `~/.gemini/config/rules/`
   * Global skills in `~/.gemini/config/skills/`
   * Workspace rules and skills in `.agents/rules/`, `.agents/skills/`, and `AGENTS.md`
3. **Scoped Inspection:** Prioritize entry points, public API boundaries, and recently modified files first rather than dumping the entire repository into context. For large repositories, fan out module-by-module audits using subagents.
4. **Gap Analysis:** Check hard constraints, lifecycle invariants, error/type safety, and git hygiene against the loaded rules and skills.
5. **Report Output:** Produce a structured Markdown report in chat (or as `project_compliance_report.md` if requested) containing:
   * **Summary Table:** Detected stack, matched rules/skills, and pass/warn/fail status.
   * **Violations:** Grouped by rule/skill with severity, verified `file://` path + line range, and concise explanation.
   * **Remediation Diffs:** Syntax-valid proposed patches ready for review.

## Hard Constraints
* **Read-only by default:** Never modify or refactor target codebase files during an audit without explicit user confirmation.
* Verify every cited file path and line number exists before reporting it.
