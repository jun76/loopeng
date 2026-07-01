---
name: babysit
description: Minds your open PRs. Responds to CI failures, handles unaddressed review comments, and rebases on conflicts. Meant to run under /loop on a recurring interval. Stays silent when there is nothing to act on.
---

# babysit: PR caretaker

This skill is meant for recurring invocation like `/loop 10m /babysit`.
**If there is nothing to act on, end the turn without reporting anything** (the silent principle —
reporting "all clear" on every tick of a recurring loop is spam).

## 1. Enumerate targets

```
gh pr list --author "@me" --state open --json number,title,mergeable,statusCheckRollup
```

If there are no open PRs, stop silently.

## 2. Handle each PR (in priority order)

For each PR, check the following in order and act on it.

1. **Conflicts** (mergeable is CONFLICTING):
   Pull in the base branch and resolve (rebase or merge, following the repo's convention).
   Leave conflicts that require real judgment (meaningful changes on both sides) untouched, and
   hand off to a human via a PR comment.
2. **CI failure** (statusCheckRollup has a failure):
   Identify the cause via `gh pr checks <number>` and logs, fix it, and push.
   If the same fix has been tried twice without success, stop trying and report the situation
   in a PR comment instead.
3. **Unaddressed review comments**:
   Fetch review comments via `gh api` and act on any that are unaddressed (no reply of yours,
   no commit addressing them). Fix and push for anything a code change can resolve, and reply to
   the comment. For anything requiring a spec decision, don't change code — just reply with a
   clarifying question.

## 3. Report

- Only if something was acted on, report per PR what was detected and what was done.
- For anything left for a human to decide, state that explicitly along with the reason.
- If nothing was acted on, output nothing.
