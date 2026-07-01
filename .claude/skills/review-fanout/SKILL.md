---
name: review-fanout
description: Dispatches perspective-specific reviewers (design, security, performance, readability, UI) against a diff in parallel, merges their findings, and returns the must-fixes. Used as the review stage of goal-loop, or for a standalone review request.
argument-hint: "[diff range (defaults to git diff HEAD)]"
---

# review-fanout: parallel review dispatch and merge

## 1. Get the diff

Use the given range if an argument was passed; otherwise take `git diff HEAD` (all uncommitted changes).
If the diff is empty, report "nothing to review" and stop.

## 2. Select perspectives (classify-and-act)

Always dispatch the four static reviewers: architect-reviewer, security-reviewer, performance-reviewer, quality-reviewer.

Dispatch ui-reviewer only if the diff touches UI-related files: `.html`, `.css`, `.scss`,
components (`.jsx`, `.tsx`, `.vue`, `.svelte`), anything under `public/`, `components/`, `styles/`,
and browser-executed `.js`.
ui-reviewer involves starting a dev server and rendering multiple viewports, which is more expensive
than the other reviewers, so it is never dispatched unconditionally.

## 3. Dispatch in parallel

Dispatch the selected reviewers via the Agent tool **in a single message, at the same time** (fan-out).
Give each reviewer the diff body and the list of changed files. Do not give them the goal or the
implementation history (so they see only the change, without preconceptions).

## 4. Merge (synthesize)

Once all reviewer reports are in, merge them.

- Merge findings on the same spot that make the same point into one (take the higher severity).
- If findings conflict across perspectives, present both sides and defer to a human (don't arbitrate yourself).
- Produce a list sorted into must-fix / should-fix / nit.

## 5. Output

- **must-fix list**: what gets sent back. The caller (goal-loop) only passes this to the implementer.
- **should-fix and nit list**: kept in the report, but does not block the loop.
- If every perspective reports "no findings", return "no findings".
