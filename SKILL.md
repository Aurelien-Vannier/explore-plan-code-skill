---
name: explore-plan-code-test
description: >-
  Structured Explore → Plan → Code workflow that forces an agent to gather real
  codebase context and produce a reviewable plan BEFORE writing any code. Use for
  features touching multiple files, architectural changes, unfamiliar codebases,
  porting patterns across clients, or any task where the scope or number of
  affected files is uncertain. Skip only for trivial single-file edits (label
  changes, font tweaks). Triggers: "explore plan code", "make a plan first",
  "don't touch the code yet", "understand the codebase before", multi-file
  feature work, "how should we implement X".
---

# The Explore, Plan, Code and Test Workflow

The one rule that never bends: **explore before planning, plan before coding.**
Each phase has a hard boundary — don't cross it early.

## When to use

Run the full workflow when the change touches multiple files, is architectural or
affects shared/core code, is in an unfamiliar codebase, ports a pattern across
clients, or has uncertain scope. Skip it (go straight to code) only for trivial,
obvious edits: a label change, a font tweak, a one-line fix you already understand.
If unsure how many files a task touches, explore.

## Phase 1 — EXPLORE (information only)

Build an accurate map of reality. **Propose nothing, write no code, suggest no
design** — if you catch yourself proposing a solution, you're in the wrong phase.

- Read the relevant files and the code they depend on; trace dependencies, call
  sites, and data flow.
- Identify the real stack and conventions (db, auth, framework, layout, naming,
  tests) and existing patterns the change should follow.
- Flag anything ambiguous or contradictory in the request.
- For broad searches, delegate to a read-only agent (e.g. `Explore`) and keep only
  the conclusions.

Done when you can answer *what exists today, where, and how it's wired* — with
evidence (`file:line`), not assumptions. See `references/prompts.md` for a prompt.

## Phase 2 — PLAN (reviewable strategy, still no code)

Turn findings into a step-by-step strategy a human can correct before code exists.
Ground every step in real explored files/patterns, never invented ones. Specify:

1. **Files to modify** — each with what changes and why.
2. **New files** — path, purpose, contents.
3. **Ordered steps** — the concrete edit sequence.
4. **Decisions needing approval** — flag trade-offs and ambiguities; don't silently pick.
5. **Risks & impacts** — what could break, migrations, backward compatibility.

Then **stop and get the plan approved** before coding (in Claude Code, use plan
mode). See `references/prompts.md` for a template.

## Phase 3 — CODE (execute the approved plan)

Follow the plan's steps in order, matching the existing style/naming/idioms found
in Explore. Keep changes scoped to the plan. If an assumption proves wrong, **stop,
report the divergence, and re-plan** rather than improvising around it.

## Phase 4 — TEST (verify it works)

Code isn't done until verified — don't report success on an unverified change.

- Run the existing suite; confirm no regressions.
- Add coverage for the new behavior and edge cases surfaced in Explore.
- Exercise the affected flow end-to-end where practical; check against the original spec.
- Report honestly — failures with output, skipped steps as skipped.

If tests reveal the implementation is wrong, return to Code (or Plan, if an
assumption was flawed) rather than patching around the failure.

## Optional extensions

Add when warranted: **Review** (self-assess the diff vs. project standards) and
**Document** (audit trails / change logs for regulated work). Core sequence never
changes.

A drop-in slash command lives in `assets/explore-plan-code-test-command.md` — copy it to
`.claude/commands/` to invoke with `/explore-plan-code-test`.
