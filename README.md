# tstack

The agent skills I use every day, cleaned up so anyone can use them. They work
in Claude Code and Codex. Some use [T3 Code](https://github.com/pingdotgg/t3code)
features when they are available and fall back to native tools when they are
not.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Takes a change to a merged PR with nobody watching: proves it, files it, babysits it through CI and review bots, merges it. |
| `full-stop` | "full stop" | Same as `full-send`, but stops when the PR is ready for you to merge. |
| `council` | "council" | Gets review from three models from different providers, and loops until they agree. |
| `sol-loop` | "sol loop" | Reviews a change with GPT Sol in a loop until both agents agree. |
| `file-pr` | "file a PR" | Files a short PR that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Merges the base into an old PR and decides if it should still exist. |
| `catch-up` | "catch up" | Gets you back into an old thread: drops and cleans up obsolete work, or modernizes it and summarizes where it stands. |
| `line-message` | "line message" | Writes one Thai LINE message in a copy block, checks every line against its evidence, and counts it to fit LINE's 5,000-character limit. |
| `stack-audit` | "stack audit" | Checks a repo against its template stack: dependencies and tooling, shadcn data tables on TanStack Table with server-side page-number paging, TanStack Form, and skeletons while pages load, compared with the loaded page in screenshots. Changes nothing. |
| `ui-climbing` | "UI climbing" | Screenshots every screen of an app at 1080p, tablet and phone size, rates each one out of 10, fixes them all in one batch, and repeats in full rounds until every screen scores above 9. |
| `t3-cut` | "T3 cut" | Builds a product on a whole copy of T3 Code. Every feature starts as kept, one separate agent judges each cut, and whatever was cut for a weak reason goes back in. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |

Some skills call others. Install the ones they need too:

- `full-send` and `full-stop` use `babysit-pr`.
- `catch-up` uses `modernize`.
- `takeover` uses `modernize`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `file-pr`, `babysit-pr`, `modernize`, and `catch-up` use `leaving-pr-comments`.

## Install

```bash
git clone https://github.com/Phanuwat-Pao/tstack
cp -R tstack/skills/* ~/.claude/skills/   # Claude Code
cp -R tstack/skills/* ~/.codex/skills/    # Codex
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `stack-audit` compares against a template repo. Name yours in your
  `CLAUDE.md` or `AGENTS.md`; without one it uses `~/create-t3-turbo`. Its
  skeleton check runs the app and needs a browser tool, such as the repo's
  Playwright.
- `ui-climbing` runs the app and needs a browser tool, such as the repo's
  Playwright, and works best with subagents, so the agent that rates a screen
  is not the one that fixed it.
- `t3-cut` needs a checkout of [T3 Code](https://github.com/pingdotgg/t3code),
  `~/t3code` unless your instructions name another, and a subagent to judge
  the cuts.
- `council` and `sol-loop` need subagents on other providers' models. T3 Code
  does this with `delegate_task`. Otherwise you need a harness that can run
  those models.

## Make them yours

These are starting points. Edit them. Put personal settings, like which models
sit on your council, in your `CLAUDE.md` or `AGENTS.md`, so you can update the
skills without losing them.

## License

[MIT](LICENSE)
