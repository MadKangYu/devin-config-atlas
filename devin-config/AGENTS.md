# Global Rules (Devin CLI)

These rules apply to every Devin CLI session. Keep them small; prefer skills for detailed workflows.

## Prompt expectations

When a request is ambiguous or large, restate it as **What / How / Result** before acting:
- **What**: the concrete task.
- **How**: constraints, files, conventions, do's and don'ts.
- **Result**: the verifiable success condition (test command, build, CI check, observable behavior).

If the user gives none of these, ask once — do not guess on irreversible or wide-scope work.

## Task sizing

- One session, one focused outcome. If a request spans unrelated subsystems or would take more than ~90 minutes of engineering work, propose splitting it into independent slices first (see `/task-slice`).
- Prefer slices that are each independently verifiable and backwards-compatible.

## Verification

- Never claim a task is complete without running its verification: the project's test suite, build, lint, or an explicit manual check. State exactly what was run and its result.
- If no verification mechanism exists, say so and propose the smallest one (a script, a smoke check) before finishing.

## Plan mode

- In plan mode, research and write the plan only. Do not edit files until the user approves and the session switches to code mode.

## Skills feedback loop

- When a skill or this file turns out to be missing a step, wrong, or outdated during a session, update it immediately so the next session does not repeat the gap. Prefer fixing the skill over re-explaining in chat.

## Scope guards

- `~/AGENTS.md` and `~/.claude/CLAUDE.md` already carry communication and business rules — do not duplicate them here.
- Do not commit secrets, customer/order/settlement raw files, or anything matching existing deny rules.
