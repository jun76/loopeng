---
status: pending
---

# sample-todo-ui

## Purpose

Build a single-page web UI that displays the output of `tools/todo-report.js --json`.
It consists of `public/index.html` (a table view with a filename substring filter, no dependencies)
and `server.js` (Node.js standard library only), which serves `public/` and returns the aggregated
JSON at `/api/todos`. Support both light and dark color schemes (`prefers-color-scheme`).

## Completion criteria

| Verification command | Expected result |
|---|---|
| `node --check server.js` | exit 0 |
| `node --test tests/` | all tests pass |

## Verification procedure

- Viewports: mobile (375x812), tablet (768x1024), desktop (1280x800)
- Color scheme: light / dark
- Checklist:
  - No horizontal scrolling occurs under any of the 6 conditions (the table stays readable without breaking at narrow widths)
  - Zero console errors
  - Typing a partial filename into the filter narrows the rows
  - An empty filter result shows a "no results" message
  - Text is legible against the background in dark scheme (verify via computed style)

## Prerequisites

- sample-todo-cli must be done

## Out of scope

- Sorting, pagination
- Introducing a build tool or framework
- Changes to todo-report itself

## Work log

(goal-loop appends here on every iteration)
