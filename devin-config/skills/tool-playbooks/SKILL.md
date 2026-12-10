---
name: tool-playbooks
description: Champion prompting methods per tool — the exact prompt patterns used by each product's top authority (Devin/Walden Yan, Codex/Embiricos, Cursor-Lee Robinson, Supabase docs team, GitLab/GitHub/Notion official, Replit, Grok, GLM, Aside). Use when writing prompts or AGENTS.md rules for a specific tool.
argument-hint: "<tool: devin|codex|cursor|supabase|gitlab|github|notion|replit|grok|glm|aside>"
triggers:
  - user
  - model
---

Use the champion pattern for the named tool. These are verbatim patterns from each product's recognized authority — do not paraphrase the structure away.

## devin — Cognition (authority: Walden Yan, CPO)

Work order, not chat turn. Blocks: **Outcome → Procedure → Specifications → Advice → Forbidden → Required from user**.

- One session per verifiable slice; never parallel writers that can't see each other's decisions.
- Name the check in the prompt (test/screenshot/command); machine-checkable first, human only at the gate.
- Encode your own review taste as a skill; run it *before* reading the PR.
- Recurring work → playbook/skill, not retyped prompts.

Verbatim examples:

```
You own the Android app now. Keep it at feature parity with iOS.
```

```
In the repo, build X. Do: 1) ... 2) ... 3) ...
Success: <exact command/test that must pass>
Forbidden: commits to main, new dependencies
Required from user: <tokens/env only you can provide>
```

## codex — OpenAI (authority: Alexander Embiricos, Codex product lead)

Match prompt size to task; big work = living plan file, then implement in a NEW chat.

Verbatim demo pattern:

```
using Plans.md make a plan to build a Python SDK based off our TypeScript SDK. put it in sdk_plan.md
```

then, new chat:

```
implement the plan in sdk_plan.md
```

Rules in `AGENTS.md`; parallel agents isolated in git worktrees; keep a human review surface (diff/tests/PR).

## cursor / grok build — (authority: Lee Robinson, Cursor agent how-to author)

Plan first; if build is wrong, revert and refine the plan — don't patch in chat. File-grounded, specific prompts; tests/types/linters are the loop.

Verbatim example:

```
Write a test case for auth.ts covering the logout edge case, using the patterns in __tests__/ and avoiding mocks.
```

Grok Build twin (docs.grok.com):

```
Add a user settings page. Look at the existing profile page in src/app/profile/page.tsx for our layout pattern. Use the same form components from src/components/ui/Form.tsx. Settings should include: Display name (text input); Email notifications (toggle); Theme preference (dropdown: light, dark, system). Store settings using our existing useUserPreferences hook. Follow the same API route pattern as src/app/api/user/profile/route.ts.
```

## supabase — (authority: Supabase Docs team)

"Your schema is your API." Publishable key in browser, secret key server-only. Authorization is data — RLS policies, not app logic. One policy per select/insert/update/delete; never `FOR ALL`; use `auth.uid()` not `current_user`.

Verbatim RLS prompt (official ai-prompts):

```
You're a Supabase Postgres expert in writing row level security policies.
```

Policy skeleton:

```sql
CREATE POLICY "My descriptive policy." ON books FOR INSERT TO authenticated
WITH CHECK ((select auth.uid()) = author_id);
```

## gitlab — (authority: GitLab Engineering Handbook)

"The handbook is the process." Issue → MR from issue → green pipeline → risk-based review → merge. Default branch `main`, merge trains, delete source branch.

MR template (`.gitlab/merge_request_templates/Default.md`): What does this MR do and why? · References · Screenshots · How to set up and validate locally · MR acceptance checklist.

## github — (authority: GitHub Docs team)

GitHub flow: branch → changes → PR → address review → merge → delete branch. PR is the unit of review; protected branches + required checks + CODEOWNERS enforce it.

## notion — (authority: Notion Help Center/Academy)

Pick the surface: one-off chat → Notion Agent; repeated prompt → Skill; always-on rules → Instructions; recurring scheduled work → Custom Agent; row-level fill → Autofill.

Custom Agent template (official):

```
Create a Q&A agent for #product-ask that answers questions using @Help Center and @Product FAQ.
If the answer exists in the Help Center, reply with a short summary and a link. If it doesn't, say you don't know and tag the support team.
```

Rules: `@`-mention specific pages, not "my knowledge base"; grant Tools/access separately; write outcome-first instructions; click Run before activating triggers.

## replit — (authority: official docs; no named educator)

Be specific: goal, constraints, what must not change; prefer positive language. Plan (`/plan`) then approve; build in small steps with Checkpoints; you test Preview; rollback beats forever-fixing.

## glm — Zhipu/Z.AI (authority: official docs; no named celebrity)

Input = Goal + Context + Constraints + Done when; context beats prompt tricks. Complex work: plan before code. Durable rules in `CLAUDE.md`/`AGENTS.md`; only current task in prompt. One session per task; full loop edit→tests→lint→review.

## grok bot — xAI (authority: unsigned docs.grok.com)

One job + sources + finish line + explicit non-action. Example:

```
Sum up what changed since yesterday in my inbox, calendar, Slack, and docs, and flag what needs me. Draft it as a post for #team; don't send it.
```

## aside — Aside Computer Inc. (authority: official docs; CEO Jun Kim for harness design)

Outcome first: sites/accounts + comparison rules + output shape. Explicit stop boundary ("don't send", "do not start checkout"). Pair with Guard/Ask-first for send/pay/delete.

Verbatim example (official Get started):

```
Find round-trip nonstop flights from SFO to Tokyo (HND or NRT) departing May 10 and returning May 18 in economy. Compare total price including one checked bag across United, ANA, and JAL, and put the top five options in a table. Do not start checkout.
```

## 규칙

- The authority's *structure* is the asset — copy the block order and the verbatim example shape, fill slots with the user's real values.
- For tools not listed, fall back to `/prompt-kit` (What/How/Result).
- Source date for all patterns: 2026-12-11 research pass.
