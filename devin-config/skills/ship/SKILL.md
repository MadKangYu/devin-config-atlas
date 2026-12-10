---
name: ship
description: Safe git/GitHub shipping workflow — pre-push secret scan, correct remote destination, commit/PR conventions, and never-force rules
argument-hint: "[commit|push|pr]"
allowed-tools:
  - read
  - grep
  - glob
  - exec
triggers:
  - user
  - model
---

Ship local work to GitHub safely. Run the gates in order; stop at the first failure.

## 1. Inspect before staging

- `git status --short` and `git diff` — know exactly what is being committed. Leave unrelated dirty files alone; another session's work may be in the tree.
- `git log --oneline -5` — match the repo's existing commit style.

## 2. Secret and data scan (before any push)

- Scan the unpushed range: `gitleaks git --log-opts="origin/main..HEAD"` (or the repo's base branch). If gitleaks is unavailable, grep the diff for token/key patterns and `.env` files.
- Never commit raw customer, order, or settlement files, credentials, or `.env` values.
- If the scan finds anything, stop and report — do not push.

## 3. Pick the right destination

- Default: personal account `MadKangYu`, **private** repo.
- `team-madstamp` only for repos intentionally shared with the company team.
- Third-party code is forked, never re-uploaded.
- Before pushing to a new remote, confirm the remote URL matches the intended owner.

## 4. Commit and push

- Commit message: concise, focused on why. Follow the repo's own style (check `git log`).
- Never force-push, rewrite history, or `git reset --hard`/`git clean` over uncommitted work.
- If push is rejected because the remote has newer commits: push local commits to `wip/local-snapshot-<date>` on the same repo as backup, and leave the merge as an open decision for the user.

## 5. Pull request

- Check for a PR template (`.github/PULL_REQUEST_TEMPLATE*`) and follow it.
- `gh pr create` with a summary + test plan. Do not merge unless the user explicitly asked.

## Report

State: commits created, scan result, remote + visibility, PR URL if any, and anything left unverified.
