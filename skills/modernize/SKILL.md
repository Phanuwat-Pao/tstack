---
name: modernize
description: >-
  For getting old prs up to date. Use when asked to rebase or update a pr, or
  to "modernize". Updates the branch by merging the base in, never by rebasing.
---

# Modernize

Modernize the idea, not just the branch. A clean merge does not prove the PR
still belongs.

## Guardrails

- Use a disposable worktree if the active checkout is dirty or in use.
- Modernizing authorizes merging the base branch into the PR branch and a
  plain push. Never rebase or force-push, `--force-with-lease` included. Never
  merge the PR, close, retarget, or post unasked PR comments
  (`leaving-pr-comments` if asked).

## Check intent and drift

Fetch latest base and PR head, record the current head SHA and the merge
base, and read the PR's goal, reviews, and full diff. Inspect commits and
merged/open PRs on the base branch since divergence for conceptual conflicts:

- Was the problem already solved or replaced?
- Did APIs, types, schemas, or ownership boundaries change?
- Was the touched code deleted, moved, or intentionally simplified?
- Would landing this restore old behavior or create two ways to do the same
  thing?

## Choose a disposition before pushing

- **MODERNIZE:** Goal and shape still fit. Merge the fetched base in
  (`git merge origin/<base>`). Resolve conflicts to preserve intent and newer
  invariants: the base wins unless the hunk is the behavior this PR delivers,
  and record which side you kept (reassess if a conflict reveals an
  architecture clash). Compare the PR's diff before the merge
  (`git diff <merge-base>..<old-head>`) with its diff after
  (`git diff origin/<base>...HEAD`) and inspect the final diff, run focused
  checks, and push with a plain `git push`. If the push is rejected, fetch,
  merge the remote branch in too, and reassess.
- **REWORK:** Goal still holds, but a mechanical merge keeps the wrong design.
  Explain the smallest rewrite and stop before pushing unless rework was asked.
- **CLOSE:** Superseded, obsolete, or not worth the cost. Cite concrete
  evidence and stop. Do not update the branch or close the PR without
  permission.

## Report

Lead with `MODERNIZE`, `REWORK`, or `CLOSE` and the reason. Include clickable
PR link, meaningful base-branch changes or conceptual conflicts, merge/push
results and which side each conflict kept, check results, and the remaining
decision or unverified gaps.
