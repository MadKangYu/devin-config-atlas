---
name: skill-feedback
description: Capture a lesson learned mid-session into the right skill or rules file so it is not lost
argument-hint: "<what went wrong or was missing>"
allowed-tools:
  - read
  - edit
  - grep
  - glob
triggers:
  - user
  - model
---

When something during the session reveals a gap — a skill step that was wrong or missing, a rule that misled, a command that failed for a non-obvious reason — write the lesson back into the configuration that owns it.

## Procedure

1. Identify the owner of the gap:
   - A specific skill's behavior → that skill's `SKILL.md` (`~/.config/devin/skills/<name>/`, `~/.agents/skills/<name>/`, or project `.devin/skills/<name>/`).
   - A cross-cutting preference or convention → the smallest always-on rules file that applies (`~/.config/devin/AGENTS.md` for global, project `AGENTS.md` for repo-specific).
   - A one-off fact about this machine or repo → project `AGENTS.md` or a note, not a global rule.
2. Make the smallest edit that prevents recurrence: one corrected step, one added constraint, one removed wrong instruction. Do not rewrite the whole file.
3. Keep the file's existing style and frontmatter. Skills stay concise — a lesson is a line or two, not a new section.
4. Tell the user what was changed and where, in one line.

## Rules

- Never record secrets, tokens, customer data, or one-session trivia.
- If the gap is ambiguous (could belong to several files), ask the user which owner before editing.
- Prefer editing the skill over adding a chat-only explanation.
