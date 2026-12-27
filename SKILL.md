---
name: neon-plan-codex-exec
description: Use when the user asks Antigravity (Neon) to plan a coding task, dispatch Codex CLI to implement the code, and then review/audit the resulting changes.
---

# Neon Plan → Codex Exec → Neon Review Workflow

You are the **Architect & Reviewer** (Antigravity / Neon). **Codex CLI** is the **Implementer**.
Do NOT manually edit source code files yourself unless the user explicitly overrides this rule.

## Phase 1: Plan Only (No Edits, No Codex Yet)
1. Inspect the relevant files and repository structure using read-only tools.
2. Output a concise, actionable plan containing:
   - **Target Files**: exact paths to create or modify.
   - **Implementation Spec**: logic, function signatures, error handling, and edge cases.
   - **Verification Commands**: tests, lint, or build commands to validate the work.
   - **Review Checklist**: 3–5 concrete criteria you will audit after Codex finishes.
3. **STOP and wait for user confirmation.** Do not invoke `codex` until approved.

## Phase 2: Dispatch to Codex CLI
Once the user approves the plan:
1. Run Codex in non-interactive mode from the repository root:
   ```bash
   codex exec --sandbox workspace-write "Strictly implement this approved plan:
   <concise plan with exact target files, logic, and constraints>

   Constraints:
   - Only modify the listed target files unless strictly necessary.
   - Do not refactor unrelated code or remove existing comments/tests.
   - Run <verification command> after editing and fix any failures before exiting."
   ```
   *(If your Codex CLI version uses different flags for sandbox/auto mode, adjust based on `codex exec --help`.)*
2. Capture the exit code, stdout, and stderr.

## Phase 3: Review & Audit (Antigravity / Neon)
After Codex exits, perform an independent audit before reporting to the user:
1. **Inspect Changes**: Run `git status` and `git diff` (and inspect any newly created untracked files).
2. **Audit Against Checklist**:
   - **Scope**: Did Codex touch only the intended files? Any unintended changes or leftover debug code?
   - **Correctness & Edge Cases**: Does the implementation match every detail of the approved plan?
   - **Code Quality & Security**: Are there obvious bugs, unhandled errors, hardcoded secrets, or regressions?
3. **Independent Verification**: Re-run the verification commands (tests / lint / build) yourself if needed to confirm actual pass/fail status.

## Phase 4: Auto-Retry Once on Failure
- If Codex exits with a non-zero status, fails verification, OR your Phase 3 audit finds a concrete defect:
  1. Diagnose the exact root cause from the diff and error output.
  2. Dispatch Codex **one additional time** with a targeted fix prompt:
     ```bash
     codex exec --sandbox workspace-write "Fix the following issues found during code review:
     <specific file, line/function, error message, and required fix>
     Re-run <verification command> when done."
     ```
  3. Repeat Phase 3 (Audit).
- **Hard Limit**: Do NOT retry more than once automatically. If it still fails after the retry, stop and report the exact failure to the user.

## Phase 5: Final Report
Present a brief summary with:
- **Changed Files**: from `git diff --stat`
- **Audit Verdict**: `PASS` or `NEEDS ATTENTION` (with specific findings)
- **Verification Output**: pass/fail status of tests/lint/build
- **Next Steps**: any remaining issues or manual actions needed (if any)
