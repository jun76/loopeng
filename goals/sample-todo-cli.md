---
status: pending
---

# sample-todo-cli

## Purpose

Build a CLI, `tools/todo-report.js`, that collects `TODO:` comments from the repo's source
files (`.js` and `.md`) and reports the count and text of each, grouped by file.
With `--json` it outputs machine-readable JSON; without it, a human-readable listing.
No external dependencies (Node.js standard library only).

## Completion criteria

| Verification command | Expected result |
|---|---|
| `node --check tools/todo-report.js` | exit 0 |
| `node --test tests/` | all tests pass (tests are also built as part of this goal) |
| `node tools/todo-report.js --json` | exit 0. Output parses as JSON and contains `total` (count) and `files` (per-file array) |

## Out of scope

- Support for languages other than `.js` / `.md`
- Automatically fixing or removing TODOs
- Wiring into CI

## Work log

(goal-loop appends here on every iteration)
