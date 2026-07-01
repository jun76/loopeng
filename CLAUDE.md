# loopeng

A reference implementation of loop engineering. Goals live in `goals/` and are worked through with `/goal-loop`.

## Verification commands (deterministic gate)

goal-loop runs these commands, in this order. Command results are never approximated by reasoning.

```
# 1. Syntax check (for each changed .js file)
node --check <file>

# 2. Tests (if tests/ exists)
node --test tests/
```

For changes that touch the UI, the gate also requires zero console errors on the affected page,
checked with the dev server started via `.claude/launch.json`'s `dev` config.

<!-- When adopting this template in another project, replace this with that project's build / lint / test commands. -->

## Mistake-to-rule protocol

- When a human corrects a mistake, or when retrospect detects a recurring failure pattern,
  append the correction to the "Learned rules" section below before continuing work.
- Write each rule as a single line in imperative form ("do X" / "never do Y"), with the reason in parentheses.
- Do not record impressions or generic observations. At most 2 entries may be added per loop iteration.

## Learned rules

(None yet. Retrospect and human corrections append here.)
