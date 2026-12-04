---
name: babysit-pr
description: Monitor a pull request through review and CI. Use when the user asks to monitor, watch, or babysit a PR.
---

# Babysit PR

Many repos have AI review bots. They're helpful, even if they are not always
right.

## Waiting

Never write your own watcher, polling loop, or `sleep` loop. Use one watcher
per PR: `watch_pull_request` in T3 Code, `gh pr checks --watch` everywhere
else. Never run both on the same PR. Every watcher on a GitHub account shares
one rate limit.

### In T3 Code: `watch_pull_request`

Handle the existing checks and comments first. Then call
`watch_pull_request` and end your turn. T3 Code wakes you with a message when
a check fails, the required checks pass, someone comments or reviews, or the
branch conflicts.

- **Only the thread that owns the PR watches it.** If you are a delegated
  child task (a reviewer, a Sol round, any `delegate_task` child), never call
  `watch_pull_request`. The parent owns the PR. Do not watch PRs you are not
  working on.
- **A wake is news, not a merge decision.** Check the merge gate yourself.
- **Unwatch when you hand off.** A watched thread stays in Working and out of
  the user's inbox. When you stop (ready, blocked, or asking the user a question),
  call `unwatch_pull_request` first. A merge or close ends the watch on its
  own.
- **"Stopped watching, could not read it"** usually means GitHub's rate limit
  is used up. Run `gh api rate_limit --jq .resources.graphql` before you
  watch again. If `remaining` is near 0, wait for `reset` with one background
  command, then watch again. Never watch again in a tight loop.

### Everywhere else: `gh pr checks --watch`

Wait for CI with one background command, so its exit wakes you:

```bash
gh pr checks <pr> --watch --fail-fast --required
```

Leave out `--required` when the base branch requires no checks. It exits 0
when the checks pass and non-zero when one fails; read a failure with
`gh run view <run> --log-failed`. Start it again after every push.

When it exits, read the PR once:

- `gh pr view <pr> --json state,mergeStateStatus,headRefOid,reviews,comments`
- unresolved review threads:
  `gh api graphql -F owner=<owner> -F name=<repo> -F pr=<n> -f query='query($owner:String!,$name:String!,$pr:Int!){repository(owner:$owner,name:$name){pullRequest(number:$pr){reviewThreads(last:100){nodes{isResolved path comments(first:1){nodes{author{login} body}}}}}}}'`

The PR is ready when the required checks pass on the latest head, Greptile or
Macroscope has reviewed that head (if the repo uses one), no thread is
unresolved, and `mergeStateStatus` is neither `BEHIND` nor `DIRTY`. A review
bot that posts a check has reviewed the head when its check finished. One
that does not has reviewed it when its review names the head commit or its
summary comment names the head's short SHA. If a bot has not finished, wait
for its check with `gh pr checks <pr> --watch` (without `--required`). A bot
with no check gives that command nothing to wait on. Where the account has
`gh event listen` (in preview), wait for its review with
`gh event listen --resource <PR URL> --event com.github.pull_request.review.submitted.v1`.
Otherwise report the PR as green and waiting for that bot. Skip
comments from CI and deploy bots such as github-actions and Vercel; the
checks already carry that news.

With either watcher: when an event needs no action, end your turn without a
message. Never post or say "still waiting".

## GitHub rate limits

`gh pr create`, `gh pr view`, and `gh pr checks` use GraphQL. When GraphQL is
used up, the REST limit is separate and usually still has room. Use
`gh api repos/<owner>/<repo>/pulls/<n>` to read a PR, and
`gh api repos/<owner>/<repo>/commits/<sha>/check-runs` for checks.

## Reviews

Only act on checks and comments newer than the latest push. Verify every bot
finding against the source before changing code. Fix real findings and CI
failures, distinguish repository failures from infrastructure flakes, and reply
with a written reason when dismissing false positives.

If the repo has `.macroscope/check-run-agents/*.md`, read those rules before you
reply to a Macroscope finding. Its findings cite them.

CodeRabbit is advisory. Treat its findings like any other finding, but never
wait for it and never hold a merge for it.

If a review bot's finding is wrong, or asks for something that is not a bug
and the change does not need, reply with a written reason and resolve the
comment. A real bug is never in that group. Fix it. Use the
`leaving-pr-comments` skill for every comment posted on the user's behalf.

Screenshots and videos help as well, when you have a way to upload them.

Keep the PR at the size the user's goal needs. Review loops tend to grow a
PR one cheap-looking fix at a time. Fix every real bug a finding points to,
in this pass, including bugs outside the intended case. Never list a finding
as a follow-up or leave it for later. Suggestions that are not bugs are
different: unneeded tests, guards for cases that cannot happen, extra
integration or compatibility, and small performance costs. Decline those
with a written reason why the change does not need them. Prefer the fix that
deletes or narrows code.

## Base branch and merging

Keep an eye on changes to `main` and merge it into the PR branch when needed
(`git merge origin/main`, then a plain push). Never rebase or force-push. In a
conflict `main` wins unless the hunk is the change this PR delivers; say which
side you kept. Neither watcher reports a BEHIND branch or base commits that
touch this PR's files, so check both before you call the PR ready: the
`mergeStateStatus`, and `git fetch` then `git diff --name-only HEAD...origin/main`
against `gh pr diff <pr> --name-only`.
If an overlapping PR makes this one obsolete, stop monitoring, report it to the
user, and ask before closing the PR unless closure was explicitly authorized.

If nothing has changed, stay quiet rather than posting filler comments. Stop
when the PR is ready on the latest head, or in T3 Code when the merge gate
passes on it. Merge only when the user explicitly requested it;
otherwise report that the PR is ready. Right before a merge, run `git fetch` and
check the PR again. Never merge when it is BEHIND or DIRTY, or when base commits
that landed after the last green run touch this PR's files. Merge the base in,
push, and wait for green again.
