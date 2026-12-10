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

## Operating loop

- **Explore before building**: for ambiguous or architectural work, stay in plan mode (`/plan`) or ask (`/ask`) first; implement only after the user approves.
- **Pick the permission mode deliberately**: `/smart` for routine dev work (build/test/lint) to reduce prompts; `/normal` when you want to see each write/exec decision; `/bypass` only for fully trusted, reversible tasks — never for destructive or external-side-effect work.
- **Session hygiene**: long sessions degrade quality. When a session gets long or drifted, `/compact` or start a fresh session and resume with `devin -c` / `devin -r`; use `/handoff` to move work to a cloud session when it outgrows the local context.
- **Repeated work becomes a skill**: if you do the same procedure twice, capture it with `/skill-feedback` instead of re-explaining each session.
- **Ready-made prompts**: for dev task shapes use `/prompt-kit`; for document artifacts (Slack reports, approvals, reviews, postmortems, decisions) use `/prompt-library` — both encode What/How/Result.
- **Shipping**: any commit/push/PR goes through `/ship` — secret scan, correct remote, never-force rules.
- **Per-tool champion prompts**: when writing prompts or rules for a specific tool (Codex, Cursor, Supabase, GitLab, GitHub, Notion, Replit, Grok, GLM, Aside), use `/tool-playbooks` — it holds each product authority's verbatim prompt patterns.
- **Automation**: for scripted or recurring runs use `devin -p "..."` single-turn mode; scheduled/recurring work belongs to Devin cloud Automations, not the CLI.

## Skills feedback loop

- When a skill or this file turns out to be missing a step, wrong, or outdated during a session, update it immediately so the next session does not repeat the gap. Prefer fixing the skill over re-explaining in chat.

## Scope guards

- `~/AGENTS.md` and `~/.claude/CLAUDE.md` already carry communication and business rules — do not duplicate them here.
- Do not commit secrets, customer/order/settlement raw files, or anything matching existing deny rules.
