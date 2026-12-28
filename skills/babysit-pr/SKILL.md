---
name: babysit-pr
description: Monitor a pull request through review and CI. Use when the user asks to monitor, watch, or babysit a PR.
---

# Babysit PR

## Waiting

Never write your own polling or `sleep` loop. Use one watcher per PR:

- **In T3 Code:** Handle current checks and comments first, then call
  `watch_pull_request` and end your turn. Call `unwatch_pull_request` before
  handing off, blocking, or asking the user a question.
- **Outside T3 Code:** Run `gh pr checks <pr> --watch --fail-fast --required`
  as one background command, so its exit wakes you. Leave out `--required`
  when the base branch requires no checks. Start it again after every push.
  Read a failure with `gh run view <run> --log-failed`. When it exits, read
  the PR once: `gh pr view <pr> --json state,mergeStateStatus,headRefOid,reviews,comments`,
  plus unresolved review threads through `gh api graphql`
  (`pullRequest.reviewThreads`, `isResolved`).

If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low.

## Reviews and CI

- Act only on checks and comments newer than the latest push. Verify every bot
  finding against the code before changing anything, and separate real breaks
  from CI flakes.
- A review bot has reviewed the head when its check finished on that head, or
  when its review or summary comment names the head commit. A bot with no
  check gives `gh pr checks` nothing to wait on; report the PR as green and
  waiting for that bot.
- Read `.macroscope/check-run-agents/*.md` if present before replying to
  Macroscope findings.
- CodeRabbit is advisory: fix real bugs it catches, but never wait for it or
  hold a merge on it.
- Fix every real bug a finding points to, in this pass, including bugs outside
  the intended case. Never list a finding for later.
- Dismiss false positives and asks that are not bugs (unneeded tests, guards
  for cases that cannot happen, extra compatibility, small performance costs)
  with a written reason, and resolve the thread (`leaving-pr-comments`). A
  real bug is never in that group.
- Keep the PR small: prove each fix, keep a permanent test only if it clears
  the repo's testing bar, and prefer deleting or narrowing code. If review
  grew the diff with anything other than bug fixes, cut that first.

## Base branch and merge

- `<base>` is the branch the PR merges into, which is not always `main`:
  `gh pr view <pr> --json baseRefName`.
- Run `git fetch` and check `<base>` before calling the PR ready or merging
  (neither watcher reports `BEHIND`). Merge the base in if the PR is `BEHIND`
  or `DIRTY`, or if new base commits touch this PR's files
  (`git diff --name-only HEAD...origin/<base>` against
  `gh pr diff <pr> --name-only`).
- Update the branch with `git merge origin/<base>` and a plain push. Never
  rebase or force-push, `--force-with-lease` included. In a conflict the base
  wins unless the hunk is the change this PR delivers; say which side you kept.
- If another PR makes this one obsolete, unwatch, report it, and ask before
  closing unless closure was authorized.
- Merge only if explicitly requested; otherwise unwatch and report that the PR
  is ready. Right before a merge, fetch and check the PR again.
