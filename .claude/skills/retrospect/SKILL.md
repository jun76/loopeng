---
name: retrospect
description: Called at the end of a goal-loop iteration to write recurring failure patterns back into CLAUDE.md's "Learned rules" section. At most 2 entries per iteration.
---

# retrospect: writing lessons back

## What to look for

From this iteration's work log and review results, extract only these two kinds of pattern:

1. **The same kind of fix was made twice or more** (e.g. a gate failure was fixed for the same root cause twice)
2. **Reviewers raised the same point twice or more** (within this iteration, or repeating something already in the goal file's past log)

Do not record a one-off failure. Only repetition is worth turning into a rule.

## Rules for writing back

- Append to the end of CLAUDE.md's "Learned rules" section. Do not touch any other section.
- Format: `- YYYY-MM-DD: <one line in "do X" / "never do Y" form> (reason: <which goal, which failure>)`
- **At most 2 entries per iteration.** If more than 2 patterns qualify, pick the 2 most costly to repeat.
  Writing without limit pollutes CLAUDE.md and ends up hurting quality across every future session.
- If an existing rule already covers it, don't add a duplicate. If an existing rule wasn't followed,
  sharpen its wording instead (this revision counts toward the 2-entry limit).
- If no pattern qualifies, **write nothing and report nothing**.

## Output

Only if something was appended, report the rule(s) that were added.
