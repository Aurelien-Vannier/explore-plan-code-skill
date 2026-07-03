---
name: explore-plan-code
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

# The Explore, Plan, Code Workflow

## Purpose

Prevent the agent from fabricating context it should first discover. Instead of
jumping from a vague request straight to code, enforce a deliberate sequence:

**gather information → produce a reviewable plan → execute with full context.**

The single rule that never bends: **explore before planning, plan before coding.**
Each phase has a hard boundary. Do not cross it early.

## When to use this workflow

Run the **full** workflow when:
- The feature touches multiple files.
- The change is architectural or affects shared/core code.
- You are working in an unfamiliar codebase.
- You are porting a pattern across clients/modules.
- The scope or number of affected files is uncertain.

**Skip** it (go straight to code) only for genuinely trivial, obvious edits: a
label change, a font tweak, a one-line fix in a single file you already understand.

Decision heuristic: *if you're unsure how the task will be interpreted or how many
files it will touch, exploration will surface the hidden dependencies — so explore.*

---

## Phase 1 — EXPLORE (information only, no solutions)

Goal: build an accurate map of reality. **Propose nothing. Write no code. Suggest
no design.** If you catch yourself proposing a solution, stop — you are in the
wrong phase.

Do:
- Read the files relevant to the request and the code they depend on.
- Trace dependencies, call sites, and data flow.
- Identify the real stack: database, auth mechanism, framework, conventions,
  directory layout, naming patterns, test setup.
- Note existing patterns the change should follow.
- Flag anything ambiguous or contradictory in the request.

For broad searches across many files, delegate to a read-only search agent (e.g.
the `Explore` subagent) and keep only the conclusions — don't flood context with
file dumps.

Explore is complete when you can answer: *What exists today, where, and how is it
wired together?* — with evidence (`file:line`), not assumptions.

See `references/prompts.md` for a ready-to-paste exploration prompt.

---

## Phase 2 — PLAN (reviewable strategy, still no code)

Goal: turn concrete findings into a step-by-step implementation strategy that a
human can review and correct **before** any code is written. The plan is a
checkpoint where misunderstandings get caught cheaply.

The plan must specify:
1. **Files to modify** — each with what changes and why.
2. **New files to create** — path, purpose, and what goes in them.
3. **Ordered steps** — the concrete sequence of edits.
4. **Decisions needing human approval** — trade-offs, ambiguous requirements, or
   anything with more than one reasonable option. Flag these explicitly; don't
   silently pick.
5. **Risks & impacts** — what could break, migrations, backward compatibility.

Ground every step in exploration findings — reference real files and patterns, not
invented ones. Then **stop and get the plan approved.** Do not start coding until
the human signs off. In Claude Code, this is the natural place to present the plan
via plan mode and wait for approval.

See `references/prompts.md` for a planning prompt template.

---

## Phase 3 — CODE (execute the approved plan)

Goal: implement the approved plan, one step at a time, with the full context
gathered in phases 1–2.

Do:
- Follow the plan's steps in order.
- Match the existing code's style, naming, and idioms (discovered in Explore).
- If reality diverges from the plan (an assumption proves wrong), **stop, report
  the divergence, and re-plan** rather than improvising around it.
- Keep changes scoped to the plan; note anything you deliberately deferred.

Because context and sequencing were established up front, this phase produces
fewer false starts and output that fits the actual codebase.

---

## Phase 4 — TEST (verify the change actually works)

Goal: prove the implementation does what the plan said, and that nothing else
broke. Code isn't done until it's verified — don't report success on an unverified
change.

Do:
- Run the existing test suite and confirm no regressions.
- Add coverage for the new behavior, including edge cases surfaced during Explore.
- Exercise the affected flow end-to-end where practical, not just unit tests —
  observe real behavior.
- Check the result against the original spec/request.
- Report results honestly: if tests fail, say so with the output; if a step was
  skipped, say that.

If tests reveal the implementation is wrong, return to the relevant phase (Code,
or Plan if an assumption was flawed) rather than patching around the failure.

---

## Optional extension phases

Beyond the core four phases, add these when the task warrants it:

- **Review** — self-assess the diff against the project's style guide and standards.
- **Document** — for regulated work or clients needing audit trails and change logs.

The core sequence never changes: explore → plan → code → test, then optionally
review → document.

A drop-in slash command implementing all phases lives in
`assets/explore-plan-code-command.md` — copy it to `.claude/commands/` to invoke
the workflow with `/explore-plan-code`.

---

## Why it works (and how to sell it)

- The plan document is a durable artifact: it records architectural decisions,
  onboards new teammates, and gives clients accountability on implementation
  rationale.
- Reliability comes from **disciplined sequencing, not longer prompts.** The
  operators who get the most out of an agent aren't the ones typing the most —
  they're the ones who force good sequencing every time.

## Anti-patterns to avoid

- Proposing solutions during Explore.
- Writing or editing code during Plan.
- Skipping approval and jumping from Plan straight into large edits.
- Planning against assumed files/APIs instead of explored ones.
- Silently resolving an ambiguous decision instead of flagging it for the human.
- Improvising past a broken assumption mid-Code instead of re-planning.
- Reporting a change as done without running Phase 4 to verify it actually works.
