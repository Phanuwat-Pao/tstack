---
name: t3-cut
description: Trigger this if the user mentions 'T3 cut', 'T3 Code cut', or cutting features from a copy of T3 Code.
---

# T3 cut

Build a product on a whole copy of T3 Code, and cut a feature only when one
separate agent has judged the reason good enough. Every feature starts as
kept. A cut with a weak reason does not happen, and one that already happened
is put back.

Two mistakes led to this method. The first was rewriting T3 Code's page and
engine and copying features over one at a time. That lost hundreds of
features, and nobody could say what was missing. The second was letting the
agent that made the cuts decide which ones were fine. It thinks its own
reasons are good.

## What the user is asking for

- **A new product on T3 Code:** all sections, in order.
- **A repo that already has T3 Code in it:** section 1 to find what it was
  copied from, then sections 3 to 7.
- **A repo where T3 Code's page or server was rewritten:** put T3 Code's own
  back whole (section 1) and connect the product to it again. Do not add
  the missing features to the rewrite one by one. Keep the rewrite on a
  branch, and keep the shared branch on the version that works until the new
  one does.
- **A new version of T3 Code to bring in:** section 7.
- **A question about cuts:** answer it from the code and the list of cuts.
  Change nothing.

A path or feature after "T3 cut" narrows it.

"T3 cut" asks for the import, the audit, putting features back and the
commits. Do not stop between them to ask. It does not cover deleting data
that a replaced version left behind, or a release. Pushing follows the
project's own rules.

## 1. Start from everything

1. Fetch T3 Code (`~/t3code`, or github.com/pingdotgg/t3code) and use the
   newest commit of its default branch. For a repo that has it already, take
   the commit its docs name. Without one, find the T3 Code commit that shares
   the most identical files.
2. Copy every tracked file, `LICENSE` and the vendored licences included.
   Change only what the product needs to install beside it.
3. Commit that alone, before connecting anything. Name T3 Code's commit in
   the message, and each file you changed or left out.
4. Prove it is whole. List path and blob hash with `git ls-tree -r` in both
   repos and compare. The only differences are the ones the message names.
   A `.gitignore` in the product can drop files without a word.

That commit is the base for everything after it. `git diff <import> HEAD` on
T3 Code's paths shows every change to its files, and the same comparison of
hashes shows every file that is gone.

## 2. Add the product to it

- Put the product's code in files of its own and call it from T3 Code's files
  in as few lines as possible. New versions of T3 Code then still merge.
- Replacing a part of T3 Code cuts everything the new part does not do. Keep
  T3 Code's part and change what is under it. Its own tests must still pass.
  A test of theirs that you delete or skip is a cut too.
- When you believe something has to go, write it down first: the feature in
  T3 Code's words, who loses it, the file and line, and the reason.
- Switch it off rather than delete it, and only for the people the reason is
  about. Whoever runs the server can often keep what the others cannot have.

## 3. What a good reason is

The test: would the reason convince somebody who uses T3 Code and wants this
feature?

**Good**, with evidence from the code:

- Private data would leave the place it has to stay in.
- People could run commands on, or read the disk of, a server they do not
  run.
- One person's change would change it for everybody without them knowing.
- It would break the product. An update that installs T3 Code's own release
  over it does.
- A licence or the trademark forbids it. T3 Code's `TRADEMARK.md` covers its
  name and logo.
- It needs an account or a service of T3 Code's makers that this product
  cannot have.
- The product has the same ability already. Name the file, and check that it
  does everything the original did.
- No user or operator sees it or relies on it: vendored sources, CI for
  another forge, tests of code that was cut for a good reason.

**Weak:**

- "Our users don't need it", "nobody asked", "simpler".
- "It is for coding", as a label. Shortcuts, the command palette, attached
  files, appearance, notices and diagnostics are used by everybody.
- "It is a lot of work."
- "Something else does roughly that."
- "Nothing uses it", when the thing that used it was cut as well.

**A good reason cuts only as much as it covers.** If a feature has a harmless
part, that part stays. Cloud voices send speech outside, so they go, and the
voices that run on the server stay.

**Is T3 Code the product, or only its structure?** Read what the user asked
for. When people will use T3 Code's page, its coding features stay for
whoever runs the server. When the user wants only its structure for an app
with no agent in it, a feature that has no meaning outside writing code may
go, and the general ones around it stay. If the request does not say, it is
the first.

## 4. One agent judges every cut

Start it when the product runs on T3 Code and your list of cuts is written.
Use one fresh subagent. It must not be a fork of you, because a fork has your
reasons in its head. It reads and changes nothing. Give it:

- the user's own words about cuts, quoted
- that it is the only judge, the default is keep, and the burden of proof is
  on the cut
- section 3 in full, with your answer to its last question and the user's
  words that show it
- the import commit and the `git diff` command for everything since
- who signs in, and what each kind of person should have
- your list of cuts, with the warning not to trust it as complete or correct
- the places below where cuts hide, with this repo's paths
- T3 Code's guide in `docs/user`, to be read whole, also the pages that sound
  like they are only about code

It goes through the guide, the settings pages, the calls and the commands
item by item and works out from the code, not the comments, what each kind of
person has. It reports:

- **A. Weak cuts.** The feature, who lost it, the file and line, why the
  reason fails, and the smallest safe way to give it back, with what must
  still be refused.
- **B. Half-cuts.** On the page, but it fails or does nothing. What the
  person would see.
- **C. Cuts missing from the list that are justified,** each with its reason.
- **D. Reasons in the list that are untrue or claim too much,** with the
  right wording.
- **E. Cuts that stand,** one line each.
- What it did not read, and what it could not decide from the code.

### Where cuts hide

- a call, endpoint or command that a list of allowed ones leaves out
- a capability or setting that is not passed on to the page, or is shown but
  locked
- slash commands, palette actions, shortcuts, menu entries, sidebar entries
  and right panel buttons that a filter removes
- a default in a form that the server refuses, so every save fails
- what the product's own model or provider cannot do and T3 Code's providers
  can: files, pictures, drawing, scheduling, compaction
- size limits that drop something without saying so
- settings that are gone after signing out
- a content policy that blocks a font, a picture or a sound
- links that still open T3 Code's public site, and may carry private text
  there
- a prompt or a script that names a file or database the product no longer
  has
- texts that were not translated in a product with more than one language

## 5. Do what it says

1. Check each finding in the code before you act on it. The auditor ran
   nothing, so some will be wrong. Say which.
2. Put back every weak cut, all of them, now. Do not send the user a list of
   weak cuts to choose from, and do not ask for a go-ahead. When you and the
   auditor disagree about a reason, the feature stays.
3. Where a feature cannot come back whole because of a good reason, bring
   back the part that reason does not cover, and write down what is still
   refused.
4. Fix the half-cuts. Something on the page works, or it is not on the page
   and has its line in the list.
5. Settle what the auditor could not decide by running it as that person. If
   it stays unclear, keep the feature.
6. A cut you come to want later goes to a fresh judge with the same brief
   and the earlier report.

Then use it. Sign in as each kind of person and open every screen, run every
palette action and slash command, change every setting and reload, attach a
file, and watch for calls the server refuses. Reading code does not show that
a button works.

## 6. Write every cut down

Keep `docs/t3code-import.md` in the repo, with:

- T3 Code's commit, the import commit, and how to bring a new version over
- a section "Every cut": one table for what everybody lost and one for each
  kind of person who has less, with the feature and the reason in each row
- what was never built, such as abilities the product's own model lacks, in
  its own section. That is not a cut with a reason, so do not dress it up as
  one.

Add the rule to the repo's `AGENTS.md`: T3 Code stays whole, and a cut needs
a reason that a separate agent accepted.

## 7. A new version of T3 Code

Apply the diff between the two T3 Code commits with
`git apply --3way`, then change the commit in the docs. Where the product
allows calls, settings or capabilities by name, everything new is refused
until somebody lists it. Each of those is a cut nobody decided on. Go through
the new names one by one: allow it, or give it a reason and send it to the
judge.

## Another project built the same way

One audit per project, with its own import commit and its own answer to the
question at the end of section 3. If another session is working in that repo,
write the report to a file, send that thread its path and the user's words,
and change nothing there yourself.

## Report

Lead with what works now and how you know. Then:

- every cut that stands, with its reason, grouped by who lost it
- how many weak cuts came back and how many half-cuts you fixed
- which findings of the auditor were wrong
- what was checked: how many screens, settings and commands, as which kinds
  of people, and what was not

Say "nothing is missing" only with the count of what was compared. The only
thing left for the user to decide is what this skill does not cover, such as
deleting old data.
