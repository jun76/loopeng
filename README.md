# loopeng

A reusable **loop engineering** template for [Claude Code](https://claude.com/claude-code).

Instead of prompting an agent turn by turn, you define a goal with verifiable completion
criteria and let a loop drive the agent: plan → implement → deterministic gate → multi-perspective
review → live verification → completion judgment. The loop follows up across as many turns as it
takes, and escalates to you only when it is genuinely stuck.

The idea follows the workflow popularized by Claude Code's creator ("I don't prompt Claude
anymore. I have loops that prompt Claude.") — see Anthropic's
[Getting Started with Loops](https://claude.com/blog/getting-started-with-loops) for background.

## How it works

Three layers, each replaceable on its own:

```
[Trigger]         when to run
  /goal-loop (one-shot) · /loop (local interval) · /schedule (cloud cron)
        │
[Orchestration]   what happens, in what order        .claude/skills/
  goal-loop · review-fanout · babysit · retrospect
        │
[Specialists]     who does the work                  .claude/agents/
  implementer · 4 static reviewers · ui-reviewer · verifier
```

One turn of `goal-loop`:

1. **Select** a goal from `goals/` (resumes `in_progress` goals first).
2. **Plan** — break the goal into tasks. Reuses a previous breakdown if resuming.
3. **Implement** — a fresh `implementer` subagent per task, given only that task's text.
4. **Deterministic gate** — run the verification commands from `CLAUDE.md` exactly as written
   (build / lint / test; zero console errors for UI changes). Fix loop capped at 3 tries.
5. **Review fan-out** — dispatch reviewers in parallel: design, security, performance,
   readability, and (only when the diff touches UI files) a `ui-reviewer` that actually renders
   the page at 3 viewports × light/dark and measures for overflow, overlap, and legibility.
   Only `must-fix` findings go back to the implementer; rework capped at 2 rounds.
6. **Live verification** — an independent `verifier` runs the goal's completion criteria for real.
   It never sees the implementer's report, so it can't be swayed by self-reporting.
7. **Judge** — on pass, the goal is marked `done`. On a repeated identical failure, the goal is
   marked `blocked` with a written handoff for you. Otherwise it stays `in_progress` and the next
   invocation resumes where it left off.
8. **Retrospect** — recurring failure patterns are written back to `CLAUDE.md` as rules
   (max 2 per iteration), so every future session benefits.

## Repository layout

```
CLAUDE.md                  Verification commands (the deterministic gate) + learned rules
goals/                     One file per goal: purpose, completion criteria, out-of-scope, work log
  _TEMPLATE.md             Copy this to define a new goal
  sample-todo-cli.md       Sample goal: a TODO-comment report CLI
  sample-todo-ui.md        Sample goal: a small web UI (exercises the UI review path)
.claude/
  agents/                  7 specialist agents (implementer, 5 reviewers, verifier)
  skills/                  4 orchestration skills (goal-loop, review-fanout, babysit, retrospect)
  settings.json            Permission allowlist so loops don't stall on prompts
  launch.json              Dev-server definition used by ui-reviewer and verifier
```

## Quick start

Requirements: Claude Code. The sample goals also use Node.js (≥ 20, standard library only), and
`babysit` uses the GitHub CLI (`gh`).

```bash
claude
```

Then, inside the session:

```
# Run one turn of the loop against a sample goal
/goal-loop sample-todo-cli

# Cap iterations by combining with /goal
/goal mark goals/sample-todo-cli.md done. stop after 5 tries
/goal-loop sample-todo-cli

# Keep your open PRs healthy every 10 minutes (silent when there's nothing to do)
/loop 10m /babysit

# Unattended nightly progress (cloud cron)
/schedule every night at 2am: pick the next pending goal in goals/ and run /goal-loop.
/goal: don't stop until the selected goal is done or blocked. stop after 15 tries.
```

To define your own goal, copy `goals/_TEMPLATE.md` and fill in:

- **Purpose** — what to achieve, one paragraph.
- **Completion criteria** — verification commands + expected results. The verifier runs these
  *as written*, so make them machine-checkable.
- **Verification procedure** (UI goals only) — viewports, color schemes, and a checklist for
  anything that can't be checked mechanically.
- **Out of scope** — this is what keeps the agent from over-reaching.

When a goal ends up `blocked`, read the handoff at the end of its work log, resolve the issue,
set its status back to `pending`, and the next run resumes it.

## Design principles baked into the template

- **Maker and checker are separate.** An agent grading its own work is consistently too lenient,
  so implementation, review, and verification are three different agents with three different inputs.
- **Deterministic gates come first.** Don't spend judgment-based review on code that doesn't
  compile or pass tests. Commands are run as written — never simulated by reasoning.
- **State lives in files, not in the conversation.** Each iteration starts with fresh context;
  goals, work logs, and git history carry the state (the "Ralph loop" principle).
- **Every loop can end.** Fix loops and review rounds are capped; two identical failures in a row
  escalate to a human instead of burning tokens.
- **Silence is a feature.** Recurring loops report only when they acted. No "all clear" spam.
- **Mistakes become rules, not chat corrections.** Corrections are appended to `CLAUDE.md` so they
  propagate to every future session — capped at 2 per iteration to keep the file from rotting.

## Adopting this in your own project

Copy:

- `.claude/agents/` and `.claude/skills/` (the whole directories)
- `.claude/settings.json` and `.claude/launch.json`
- `goals/README.md` and `goals/_TEMPLATE.md`
- The three sections of `CLAUDE.md` (verification commands, mistake-to-rule protocol, learned
  rules) — merge into your existing `CLAUDE.md` if you have one

Then rewrite four things:

1. **Verification commands in `CLAUDE.md`** — your project's build / lint / test. This *is* the
   deterministic gate, so get it right first.
2. **`.claude/launch.json`** — your dev-server command and port. Projects without a UI can ignore
   it (review-fanout won't dispatch the ui-reviewer anyway).
3. **The allowlist in `.claude/settings.json`** — match it to your verification commands, so the
   loop never stalls waiting for a permission prompt. `/fewer-permission-prompts` can generate
   this from your session history.
4. **UI-file detection in `review-fanout`** — adjust the extensions/directories to your layout.

To add a review perspective (e.g. accessibility, API compatibility): create
`.claude/agents/<perspective>-reviewer.md` following the shape of the existing reviewers
(scoped lenses, must-fix/should-fix/nit severities, "stay in your lane" rule, one-line report
format), and add one dispatch line to `review-fanout`'s step 2. Removing one is the reverse.

## Cost notes

- `/usage` shows token consumption per skill and agent. The usual top spender is `ui-reviewer`
  (dev server + 6 render conditions), which is why review-fanout only dispatches it when the
  diff actually touches UI files.
- Match loop intervals to how fast the watched thing changes: PR feedback every 10 minutes,
  dependency freshness weekly. Polling something that doesn't change is pure waste.
- Deterministic work (aggregation, diffing, bulk rewrites) belongs in scripts under `tools/`,
  not in repeated agent reasoning.
