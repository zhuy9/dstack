---
name: dstack-develop
description: Implement a feature, bug fix, or ticket in small, tested steps with independent review. Use when the user wants code changes, from a local fix through an explicitly requested draft PR.
---

# Develop a change

## Check the scope

- Read the repo instructions, check the current branch and local changes, and
  trace the affected code. Keep unrelated work intact.
- Read the linked ticket and comments, using Linear when available. If the
  ticket is the only brief and you can't access it, ask for the text.
- Map each requirement to the affected apps or variants and a way to verify it.
  Call out what's already covered. If the work would cover only part of the
  request or needs a product decision, settle that before editing.
- State the smallest plan that works. For a risky change, ask an independent
  reviewer to challenge the plan before coding when available.

## Build and review each milestone

1. Confirm the target branch. Follow the repo's branch and worktree rules.
   For a bug, reproduce it first. For a feature, define an observable result.
2. Implement the smallest useful change. If delegating, give one implementer
   the scope, constraints, and expected result. Check the actual changes and
   run the affected units' tests and lint checks.
3. Review the actual diff, including new files. Get a second, independent pass
   where supported. Give reviewers the same requirements and snapshot, without
   your conclusions. Ask them to work read-only and never delegate further.
4. Verify each finding. Fix real gaps and remove unnecessary complexity.
   Preserve recovery paths and required behavior. Rerun the affected checks.
5. After substantial fixes, recheck changed code and open findings. Stop when
   only preferences remain. If reviews keep circling, report the disagreement
   with evidence instead of growing the diff.

Honor the user's choice of models, effort, and solo work. Only switch to an
approved fallback and disclose the change. If a required review can't run,
pause at that step. Label any self-review clearly.

## Finish at the requested point

- Default to local changes. Get explicit permission for ticket updates, commits,
  pushes, PRs, merges, and deployments. Honor permission already given.
  A local commit on main doesn't imply a push. A draft PR stops before merge.
- For an authorized draft PR, check the base and existing PRs first. Use `gh`
  to open or update the draft. Explain the problem, the fix, and how you tested it.
- Report the result, checks run, and any unmet requirements in short bullets.
  For longer jobs, leave a checkpoint in the thread or existing plan after each
  milestone. Include what passed, what's pending, and where to resume.
  Recheck the working tree and remote state before repeating a delivery step.
