---
name: verify-loop
description: Run the project's verification steps and iterate until green before declaring work done
allowed-tools:
  - read
  - grep
  - glob
  - exec
triggers:
  - user
  - model
---

After implementing changes, verify them before reporting completion.

## Procedure

1. Discover the verification commands for this project, in priority order:
   - Project-documented checks (AGENTS.md, README, package.json scripts, Makefile, CI config).
   - Fastest meaningful check first: lint/typecheck, then targeted tests, then full suite or build.
2. Run each check. Capture the exact command and result.
3. If a check fails:
   - Fix the root cause, not the symptom.
   - Re-run that check, then re-run any earlier checks the fix could have affected.
   - Repeat until green or until the failure is clearly external (missing credentials, network, third-party outage) — report which.
4. If the project has no verification mechanism, create the smallest one that proves the change works (a smoke script, a single test) and run it.

## Report format

- List each command run and pass/fail.
- List any check that could not run and why.
- State explicitly: verified / partially verified / unverified, and what remains.

## Forbidden

- Do not claim completion based on "it should work" or code review alone.
- Do not weaken or delete tests to make checks pass without telling the user.
