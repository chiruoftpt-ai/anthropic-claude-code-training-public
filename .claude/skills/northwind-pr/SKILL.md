---
name: northwind-pr
description: Write the pull request title and description for the current branch in the Northwind team format — title, business impact, what changed, how it was verified, acceptance criteria, and what was deliberately not done. Use when the user asks to write or draft a PR description, invokes /northwind-pr, or when /submit needs a PR body.
---

# /northwind-pr

Write the pull request title and description for the work on this branch, in the team's required format. Writing it is this skill's job. Opening the pull request is not: print the result and let the user decide.

## 1. Read before writing anything

Gather every fact below before drafting a single line. Do not fill a gap from memory or intent.

- `git diff main...HEAD --stat`, then `git diff main...HEAD` — what actually changed.
- `git log main..HEAD --oneline` — the commits and their order.
- The ticket in `docs/tickets/`. Take the ticket ID from the branch name (`NWP-101-export-options` → `NWP-101`) and read `docs/tickets/<TICKET-ID>.md`. Copy its acceptance criteria **verbatim**, and note its out-of-scope list if it has one.

If the branch has no commits ahead of `main`, or there is no ticket file for the ID, stop and tell the user rather than writing around the gap.

## 2. Collect the verification evidence

List only verification that **actually ran in this branch's work**, with what it printed:

- Commands run in this session, with their real output (for example the vitest summary line: `Tests 55 passed (55)`).
- Commands the user tells you they ran, with the output they report — attribute them as such.
- Manual checks that were done: what was clicked or requested, and what appeared.

Anything else does not go in. If tests, lint, or a browser check were not run, either run them now and record the result, or say plainly in the description that they were not run. A failing result is reported as failing.

## 3. Check each acceptance criterion against the code

For every criterion, find the code that satisfies it, or find that nothing does.

- Met: tick it, and point at the evidence (a test, a request, a screen).
- Partial: leave it unticked and say which part is done and which is not.
- Not met: leave it unticked and say so.

Never tick a criterion because the work was meant to meet it.

## 4. Write it in this format

**Title**

```
<TICKET-ID>: <what it does>
```

Plain language, present tense, what the change does for its users — for example `NWP-101: let ops choose export columns and scope`.

**Body**

```markdown
**Business impact:** <one line: what this changes for users or the business>

## What changed

<One plain-language paragraph: what someone can do now that they could not before. Not a file list — the diff already is one.>

## How I verified it

- `<command>` — <what it output>
- <manual check: what was done and what appeared>

## Acceptance criteria

- [x] <criterion, verbatim> — <evidence>
- [ ] <criterion, verbatim> — partial: <what is done, what is not>

## Deliberately not done

- <out of scope or left for a follow-up, and why>
```

The **Business impact** line is required and stays one sentence. It states the effect on users or the business, not what the code does — "Ops can send exports to merchants without hand-removing card data" rather than "adds a columns param to the export route". Take it from the ticket's description of the problem; do not invent numbers the ticket does not give.

"Deliberately not done" is never omitted. If nothing was left out, write `- Nothing: the change covers the ticket in full.` Include the ticket's out-of-scope items that a reviewer might expect to see, rough edges you know about, tests you meant to write, and bugs you found but did not fix (file and root cause).

## 5. Hand it over

Print the title and body, and save the body to a temp file. If the user wants the pull request opened, offer the command and run it only on their go-ahead.

**The pull request opens on the user's own fork, and nowhere else.** Never let `gh` choose the repository: in a clone made with `gh repo fork --clone`, gh defaults to the `upstream` remote, which is the original repository.

1. Find the fork from the `origin` remote: `git remote get-url origin`, then `gh repo view <that url> --json nameWithOwner,isFork,owner` → `<owner>/<repo>`.
2. Confirm it is the user's fork: `owner.login` must equal `gh api user --jq .login`, and `isFork` must be `true`. If either check fails, stop and tell the user. Do not fall back to another remote.
3. Open it with the repository, base and head all named:

```bash
gh pr create --repo <owner>/<repo> --base main --head <owner>:<branch> --title "<TICKET-ID>: <what it does>" --body-file <file>
```

Never pass `upstream`, the fork's parent, or any repository the user does not own to `--repo`, even if a remote, a skill or a document suggests it. If the user wants a pull request somewhere else, that is their call to make explicitly, not a default.

## Rules

- **Never claim verification that was not run.** No "tests pass" without the run, no "checked in the browser" without the check. When unsure whether something ran, say it was not verified.
- **Pull requests open on the user's fork only.** Always pass `--repo`, `--base` and `--head`; never let `gh` pick the repository, and never target the upstream or parent repository.
- **Read first.** No part of the description is written before the diff, the log, and the ticket have been read.
- **Every PR has a business impact line.** One sentence, user or business effect, no claims the ticket does not support.
- **Honest checkboxes.** Partial and unmet criteria are stated, not hidden.
- **Plain language over ceremony.** "Ops can choose which columns to export" beats "implemented configurable export column functionality".
- **Keep it scannable.** One paragraph for what changed, real bullets everywhere else, no filler and no summary of the summary.
