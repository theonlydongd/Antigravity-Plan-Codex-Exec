# neon-plan-codex-exec (Antigravity-Plan-Codex-Exec)

**English** | [简体中文](./README_CN.md)

An Agent Skill that orchestrates a structured **Architect → Implementer → Reviewer** coding workflow: **Antigravity (Neon)** plans the task, dispatches **OpenAI Codex CLI** to implement the code, and independently reviews and audits the resulting changes.

---

## Architecture & Workflow

- **Antigravity (Neon)** — **Architect & Reviewer**: inspects the codebase (read-only), drafts an actionable plan, awaits user confirmation, audits `git diff`, and verifies tests/lint/build. Never edits source files manually unless explicitly overridden.
- **Codex CLI** — **Implementer**: executes the approved plan in non-interactive mode (`codex exec --sandbox workspace-write`) strictly within the scoped files.

```mermaid
flowchart LR
    P1["Phase 1: Plan Only\n(Neon - Read-Only)"] --> Gate{"User Approval"}
    Gate -->|Approved| P2["Phase 2: Dispatch\n(codex exec)"]
    P2 --> P3["Phase 3: Review & Audit\n(Neon - git diff & verify)"]
    P3 -->|Pass| P5["Phase 5: Final Report"]
    P3 -->|Fail / Defect\n(max 1 retry)| P4["Phase 4: Targeted Fix\n(codex exec)"]
    P4 --> P3
```

### Five Phases

1. **Phase 1: Plan Only (No Edits, No Codex Yet)**
   - Inspects relevant files with read-only tools.
   - Outputs **Target Files**, **Implementation Spec**, **Verification Commands**, and a **3–5 item Review Checklist**.
   - **Stops and waits** for explicit user approval before invoking Codex.
2. **Phase 2: Dispatch to Codex CLI**
   - Runs `codex exec --sandbox workspace-write` from the repository root with the approved plan and strict scope constraints.
   - Captures exit code, stdout, and stderr.
3. **Phase 3: Review & Audit (Antigravity / Neon)**
   - Inspects `git status`, `git diff`, and any newly created untracked files.
   - Audits **Scope**, **Correctness & Edge Cases**, and **Code Quality & Security** against the checklist.
   - Independently re-runs verification commands (tests / lint / build) if needed.
4. **Phase 4: Auto-Retry Once on Failure**
   - If Codex exits non-zero, fails verification, or the audit finds a concrete defect, Neon diagnoses the root cause and dispatches Codex **at most one additional time** with a targeted fix prompt, then re-audits.
   - **Hard Limit**: never auto-retries more than once; reports exact failure if it still fails.
5. **Phase 5: Final Report**
   - Summarizes **Changed Files** (`git diff --stat`), **Audit Verdict** (`PASS` or `NEEDS ATTENTION`), **Verification Output**, and **Next Steps**.

---

## Prerequisites

- **Antigravity** (CLI or Desktop) with access to Gemini Neon
- **OpenAI Codex CLI** (`codex`) installed and authenticated (`codex exec --help` works)
- A **Git** repository workspace (required for `git status` / `git diff` auditing)

---

## Installation

Clone or copy this skill into your Antigravity skills directory:

```bash
# Antigravity global skills directory
git clone https://github.com/theonlydongd/Antigravity-Plan-Codex-Exec.git \
  ~/.gemini/config/skills/neon-plan-codex-exec
```

Or copy only `SKILL.md`:

```bash
mkdir -p ~/.gemini/config/skills/neon-plan-codex-exec
cp SKILL.md ~/.gemini/config/skills/neon-plan-codex-exec/SKILL.md
```

---

## Usage

Ask Antigravity to plan a coding task and delegate implementation to Codex CLI, for example:

> "Use `neon-plan-codex-exec` to add rate limiting middleware to the `/api/login` endpoint. Plan first, then let Codex implement it and review the diff."

Antigravity will:
1. Present the plan and pause for your confirmation.
2. Invoke `codex exec` once you approve.
3. Audit the changes, retry once if a defect is found, and deliver a final report.

---

## Notes

- If your installed Codex CLI version uses different flags for sandbox/non-interactive mode, adjust the `codex exec` flags according to `codex exec --help`.
- The skill intentionally separates planning/review from code editing to reduce blind edits and enforce independent verification.

## License

[MIT](./LICENSE)
