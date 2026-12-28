---
name: ui-climbing
description: Trigger this if the user says 'UI climbing'.
---

# UI climbing

Screenshot every screen of the app, rate each one, fix them all, then
screenshot every screen again. Repeat until every screen scores above 9 out
of 10.

Work in whole rounds: shoot all, rate all, fix all. Never climb one screen at
a time. Most problems come from shared components, so one fix moves many
screens, and only a full round shows which way.

Saying "UI climbing" asks for the whole climb: the subagents that rate and
fix, one commit per round, and as many rounds as it takes. Do not stop
between rounds to ask whether to continue. It does not cover a push, a
release, or a write to data that real people use.

Text after "UI climbing" narrows it: an area, a URL, "phone only", another
bar. Without it, climb the whole app in the current repo, at all three sizes
below.

Improve the look the app has. Keep its brand colors, fonts, logo and overall
style, and keep what each screen does. A new visual style is a separate
request, even when it would score higher.

## 1. Set up once

Work in `~/.cache/ui-climbing/<repo>/`, never in the repo. First look there,
and in your notes or memory, for an earlier climb of this app. Reuse its
screen list, shooting script, rubric and decisions.

- **`STATE.md`.** The round, what is done, what is running, what comes next.
  Update it at every step. A climb outlives your context, and this file is
  how you pick it up again.
- **`screens.json`.** Every screen, one entry per state:
  - Every route the router defines, with a real id for each dynamic segment.
  - What a route hides: tabs, dialogs, menus, each step of a wizard, a form
    showing its validation errors, an empty list, an error page.
  - Every role that sees something different, and the signed-out pages.
  - Every screen at three sizes, one shot each: 1080p desktop (1920 by
    1080), tablet held upright (820 by 1180) and phone (390 by 844). Tablet
    and phone shots emulate touch. Add 1440 by 900 when the layout there
    differs from 1080p, for example with fewer columns open. Leave a size
    out only when the app can't be used on it, such as a tool that needs a
    desk.

  List what you leave out, with the reason, and put it in the final report.
- **Account and data.** Use the test account your instructions name, on dev
  or scratch data with enough rows to fill a table. Never climb on
  production. If real people use the dev data, the climb only reads it: open
  a dialog, never submit it.
- **`shoot` script.** Write one for this app with the repo's Playwright or
  another browser tool, and use the same one every round. It takes a round
  folder and an optional list of screens, so fixers can shoot their own. It
  must:
  - take the size as an argument and put it in the file name
  - sign in once per role and reuse the session, because sign-ins are rate
    limited
  - use the app's main language and time zone
  - wait until fonts are in, no skeleton or spinner is left and every
    animation that ends has ended. A dialog still fading in looks missing.
  - capture the full content height by growing the window to fit it, also
    when the page scrolls inside a panel. A stitched full-page shot puts
    fixed bars in the middle of the page.
  - record for each shot the final URL, the status, console errors, failed
    requests, whether the page scrolls sideways, and any text under 12 px or
    below 4.5:1 contrast, which nobody can measure from an image. On tablet
    and phone also any touch target under 40 px. Leave disabled controls out
    of that.
- **`RUBRIC.md`.** Copy the rubric below and fill in the product: who uses
  it, on what device, in which language, and the look to keep. Do not change
  the scale after round 1, or the rounds stop being comparable.
- **`DECISIONS.md`.** Starts empty. Section 3 says what goes in.

Capture from a production build and fix against the dev server. The build is
faster over hundreds of screens and shows what users get. Rebuild and restart
it before each round, so you never rate old code. If the app limits requests
or runs scheduled jobs, turn both off on this local server.

If you are on the default branch, make a branch first.

## 2. Shoot and rate

From round 2 on, first clear out what the climb no longer reads. Screenshots
fill a disk quickly: one climb wrote over 25 GB of agent logs in three days.

- **Screenshots: keep two rounds**, the last one and the one you are about to
  shoot. You compare them to see which shots changed, and nothing reads older
  ones. Delete the images of every earlier round, extra rounds such as
  `round-12a` included, but keep its ratings, issues and notes. Before round
  1's images go, copy its twelve lowest-scoring shots to `before/` for the
  final report.
- **Agent logs: delete those of every earlier round.** Claude Code keeps each
  subagent's log, with every image it opened, in
  `~/.claude/projects/<project>/<session>/subagents/`. Nothing in a climb
  reads them, because the ratings and reports are already in the round's
  folder. Delete only logs of this climb's raters, fixers and auditors whose
  brief names an earlier round and which have finished. Never touch the main
  conversation's log or another session's folder.

1. **Shoot every screen** into `round-<N>/`. Every round takes all of them,
   passing ones too.
2. **Check the shots before anyone rates them.** Reshoot any that are
   unstyled, blank, still loading, or redirected to the sign-in page. An
   error the app really shows is a finding, so keep that one. Open a few
   yourself. Once per climb, and again after layout changes, also load every
   screen at 768, 1024 and 1366 wide and list those that scroll sideways.
   Then, at each size, click through the main action and check that the page
   itself has not moved. One `scrollIntoView` can push the header out of view
   at 1080p only, where more panels are open.
3. **Rate with fresh subagents** that did not fix anything, at most six at a
   time. Give each 20 to 30 shots of one size from one area, so it sees
   sibling screens together. Without subagents, rate them yourself, and say
   so in the report.

Each rater gets the rubric, `DECISIONS.md`, its list of shots with what the
script recorded for them and, from round 2 on, last round's ratings of the
same screens. Its brief says:

- Read only. Open every image, and crop to look closely at small parts.
- From round 2 on, check last round's issues first and list which are fixed.
  Then look at the screen fresh. Raise a new issue only if a careful designer
  would really change it, never because of taste, and never the opposite of
  what an earlier rating asked for.
- Do not deduct for a decision in `DECISIONS.md`. Deduct when a screen breaks
  one.
- Judge how the screen presents its data, not the words testers typed into
  it.
- Write a JSON array to `round-<N>/ratings/<batch>.json`, one object per
  shot: `file`, `score`, `summary`, `fixed` (last round's issues that are
  gone), and `issues`, each with `severity` (high, medium or low), `where`,
  `what`, `fix` and `shared` (true when a shared component causes it). List a
  shared issue on every shot that shows it.

Never tell a rater what score you hope for, so give it the rubric and its
brief, not this file. Never ask for a second opinion on the same shot because
the first was low.

### Rubric

> Score what a user sees and does on this screen, 0 to 10 in steps of 0.5.
>
> - **10** Nothing you would change.
> - **9.5** Only trivial nits that a designer would notice and a user would
>   not.
> - **9** One small problem a user could notice.
> - **8 to 8.5** Good, with a few small visible problems.
> - **6 to 7.5** Works, but has a real problem: weak hierarchy, unclear main
>   action, cramped or uneven spacing, confusing words, an empty state that
>   only says "no data".
> - **4 to 5.5** Broken layout, unreadable parts, or a misleading state.
> - **0 to 3.5** Blank, unusable, or an error in place of the screen.
>
> Be strict and do not round up. No higher than 6: the page scrolls sideways,
> text is clipped, something covers the content or its controls, or an error
> stands where the page should be. No higher than 8.5: text in the wrong
> language, a raw translation key or internal code, "undefined" or "NaN", a
> missing title, a form field without a label, text under 12 px or below
> 4.5:1 contrast (disabled controls aside), or a header, table, card or form
> built differently from its sibling screens for no reason.
>
> Judge:
>
> 1. **Purpose.** Within two seconds, what is this and what can I do here?
> 2. **Hierarchy.** One title, one main action, the rest quieter, dangerous
>    actions guarded.
> 3. **Layout.** Alignment, even spacing, grouping, no large dead areas.
> 4. **Data.** Columns easy to scan, numbers aligned right with units, one
>    date format, statuses as the same badges everywhere, paging and search
>    on long lists.
> 5. **Forms.** Labels, required marks, the right input for the data, errors
>    that say what to do, one submit button.
> 6. **States.** Empty, error and success states say what to do next.
> 7. **Words.** Plain and natural in the app's language, one word per thing.
> 8. **Size.** The layout uses the room it has. 1080p shows more at once, not
>    the same column with wide margins. A tablet works without hover, so icons
>    have words. On a phone nothing is cut off. On tablet and phone touch
>    targets are at least 40 px, and fixed bars cover nothing.
> 9. **Consistency.** The same job looks the same on every screen.
> 10. **Accessibility.** Readable contrast, icons whose meaning is clear,
>     color never the only signal.
>
> Every issue names the place on the screen and the exact fix. "Improve
> spacing" is not an issue. List every issue you find, on the best screens
> too.

## 3. Fix the whole round

Read every rating before you change anything. Tell the user the round in one
line: average, lowest, and how many of all screens are above 9.

1. **Group issues by cause.** The same issue on ten screens is one fix in a
   shared component.
2. **Settle contradictions.** When two raters want opposite things, or one
   asks to undo an earlier fix, decide once and write the choice and its
   reason in `DECISIONS.md`. Do the same when you reject a suggested fix.
   Without this, raters send the same screens back and forth for rounds.
3. **Fix shared parts first**, with one owner: components, theme, layout,
   common wording.
4. **Then fix the areas in parallel**, at most six fixers. Each owns a set of
   files no other fixer edits, and asks for shared changes in its report
   instead of making them. Each checks what no shot shows, keyboard focus and
   names on icon buttons, then shoots its own screens again and looks at them
   before it finishes. Fixers do not commit, start servers, kill processes or
   start subagents.
5. **Fix every issue listed**, the small ones on passing screens too. The
   next rater finds whatever was left. When a listed issue turns out to be a
   bug behind the screen, such as wrong totals or a button that does nothing,
   fix the bug and give it a test.
6. **Run the repo's checks** and its tests, then make one commit for the
   round through its hooks. Do not push.

Never raise a score by removing a feature, hiding content, editing data to
look good, or dropping a screen from the list.

Then go back to section 2 with round N+1.

## 4. When the score stops moving

Expect a fast start and a slow end: 7 to about 9 takes two or three rounds,
and the last tenth of the screens takes most of the rest. If two rounds in a
row do not put more screens above 9, do not run a third the same way:

- Read the last three ratings of each stuck screen together. New nits each
  time means raters are not checking the previous issues first. Opposite
  requests means a decision is missing.
- Put a stuck screen next to a sibling that passes and look at both yourself.
- Look for a cause that is not in the layout: a missing field in the API, a
  list with no search, a word nobody uses. Fix that.
- If only the user can settle it (their brand, a business rule, data only
  they can change), fix everything else on the screen, keep climbing the
  others, and ask at the end.

Never lower the bar, soften the rubric, or count the average instead.

## 5. Finish

The climb is done when one full round, shot after the last code change, has
every screen above 9 at every size. A 9.0 does not pass. If you change
anything after those shots, shoot and rate again.

Then clean up. Stop the servers you started, by the PID or task you recorded.
Delete saved sessions and any scratch database you made. Keep the shots of
the last round and `before/`, and delete the other shots and the climb's
remaining agent logs. Keep the list, script, rubric, decisions and ratings
for the next climb.

Report:

- One line: how many screens, all above 9 or not, and after how many rounds.
- A table with one row per round: average, lowest, screens above 9. Give
  the last round one row per size.
- Three to five before and after pairs, side by side, of the screens that
  changed most, from more than one size.
- What changed for people who use the app, and any bugs fixed on the way.
- The decisions, the screens left out and why, and the commits.
- Anything only the user can settle, with the screen it holds back.
