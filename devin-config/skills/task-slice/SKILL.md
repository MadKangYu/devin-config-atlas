---
name: task-slice
description: Break a large or vague request into small, independently verifiable work slices before implementing
argument-hint: "<request or plan>"
allowed-tools:
  - read
  - grep
  - glob
triggers:
  - user
  - model
---

Split the user's request into execution slices. Do this before writing code when the request is large, spans multiple subsystems, or lacks a clear success criterion.

## Procedure

1. Restate the request as What / How / Result. If Result is missing, propose one and confirm before slicing.
2. Identify the smallest atomic units of work (file, module, endpoint, script — whatever the project treats as a unit).
3. For each candidate slice, check:
   - Independently verifiable: it has its own test, build, or observable check.
   - Backwards-compatible: it can land without breaking slices that run in parallel.
   - Bounded: roughly under 90 minutes of engineering work.
4. Mark dependencies between slices and group independent slices that can run in parallel (separate sessions or subagents).
5. Present the slice list to the user: number, title, files touched, verification command, dependencies, and suggested order.

## Output format

```
Slice N: <title>
- Files: ...
- Verify: <command or check>
- Depends on: <slice numbers or none>
- Parallel-safe with: <slice numbers>
```

End with a recommended execution order and which slices can run concurrently.

## Rules

- Do not start implementing until the user approves the slice plan.
- If the request is already small and verifiable, say so and skip slicing.
