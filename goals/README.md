# goals/ conventions

One goal per file. Name files with a short English slug (e.g. `sample-todo-cli.md`).
Copy `_TEMPLATE.md` to create a new one.

## Status (frontmatter `status`)

- **pending**: not yet started. Eligible for goal-loop to pick up.
- **in_progress**: underway. goal-loop resumes this before picking any pending goal.
- **blocked**: needs a human decision (e.g. the same failure repeated twice in a row).
  goal-loop will not pick a blocked goal. The reason is recorded in the last entry of the work log.
  Once a human resolves it, set status back to pending.
- **done**: all completion criteria have been confirmed by the verifier.

## How to fill in each section

- **Purpose**: what to achieve, in one paragraph. Do not describe how to implement it (that's the planning step's job).
- **Completion criteria**: pairs of a machine-checkable "verification command" and its "expected result". The verifier runs these as written.
- **Verification procedure**: only for goals that include UI. List the viewports and color schemes to check, and the checklist items. Anything that can't be checked mechanically belongs here.
- **Prerequisites**: if another goal must be done first, name that goal's file.
- **Out of scope**: explicitly state what not to do. This is what keeps the agent's work bounded.
- **Work log**: goal-loop appends to this on every iteration. Humans only need to read it.

## Write permissions

- Only goal-loop updates status and the work log (a human is the one who moves blocked back to pending).
- Only a human can change the purpose, completion criteria, or out-of-scope sections.
  If an agent wants to change the completion criteria, it must not change them directly —
  it marks the goal blocked and writes the proposal instead.
