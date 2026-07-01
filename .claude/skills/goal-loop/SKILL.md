---
name: goal-loop
description: Picks one goal from goals/ and runs one turn of the cycle — plan, implement, deterministic gate, review, live verification, completion judgment. Use this for goal-driven, automated follow-up.
argument-hint: "[goal name (defaults to auto-selecting, in_progress first)]"
---

# goal-loop: the goal-driven loop

Core principle: **whoever implemented it does not verify it**. Implementation is dispatched to
implementer, review to review-fanout, and completion judgment to verifier. This skill itself never
writes code.

## 1. Select a goal

- If a goal name is given as an argument, use it.
- Otherwise choose from `goals/`. Prefer any `in_progress` goal (resuming an interruption);
  if none, pick a `pending` goal whose prerequisites are satisfied.
- If nothing is eligible, report "nothing to do" and stop (silent principle).
- Set the selected goal's status to `in_progress`.

## 2. Plan and break into tasks

- Read the goal file and break it into tasks, tracked as a todo list.
- If the work log already has a breakdown from a previous run, reuse it and resume from the
  incomplete tasks (don't re-decompose).
- Read the goal file exactly once here. From this point on, pass the relevant task text directly
  to subagents (do not have subagents read the goal file themselves).

## 3. Implement

- Dispatch an implementer per task (fresh context, `isolation: "worktree"` recommended).
- Pass only the task description and the completion criteria relevant to that task.
- Independent tasks may be dispatched in parallel. Dependent ones go in sequence.

## 4. Deterministic gate

- Run CLAUDE.md's "Verification commands" **exactly as written**. Never substitute reasoning for a command run.
- For changes that touch the UI, also confirm zero console errors on the affected page by starting the dev server.
- On failure, dispatch the implementer to fix it. **The fix loop runs up to 3 times.**
  If it still fails after 3 tries, go to the failure handling in step 7.

## 5. Review

- Call review-fanout (perspective selection and parallel dispatch are review-fanout's responsibility).
- If there are must-fixes, send them back to the implementer. After a fix, go back to the gate (step 4).
- **Rework is capped at 2 rounds.** If must-fixes remain after 2 rounds, go to the failure handling in step 7.
- Should-fixes and nits are not sent back; they go into the final report and the work log.

## 6. Live verification

- Dispatch the verifier with only the goal file's path.
  Do not pass it a description of the implementation (don't let it be swayed by self-reporting).
- If it returns a fail, pass the failure details to the implementer to fix, then return to step 4
  (the round count from step 5 carries over).

## 7. Completion judgment and failure handling

- If the verifier's overall result is pass: set status to `done`, append a summary of the
  iteration to the work log, and report.
- On failure:
  - Append to the work log: iteration number, what was done, gate result, review result, failure
    details, next action.
  - **If this failure is identical to the previous iteration's, set status to `blocked`** and write
    a handoff to the work log (what was tried, why it's stuck, what needs a human decision), then stop.
  - If this is the first failure, leave status as `in_progress` and stop (the next invocation resumes at step 1).
- If the completion criteria themselves turn out to be flawed (unrunnable, contradictory), **do not
  change them** — set status to `blocked` and write the proposal to the work log (changing completion
  criteria is a human's call).

## 8. Retrospect

- Call retrospect before finishing (whether the outcome was pass or fail).

## On iteration limits

This skill does not manage a maximum iteration count itself. To cap the number of iterations, invoke
it together with `/goal`'s own limit ("stop after N tries"). What this skill owns is stall detection
(blocked after 2 identical failures) and escalation — nothing more.
