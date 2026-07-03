---
description: Run the Explore → Plan → Code → Test workflow on a task
argument-hint: <task description>
---

You will complete the task **$ARGUMENTS** using the Explore → Plan → Code → Test
workflow. Follow the phases strictly and never cross a phase boundary early.

## Phase 1 — EXPLORE (no solutions, no code)

Gather information only. Read the relevant files and their dependencies, trace
data flow and call sites, and identify the stack, conventions, and existing
patterns. Delegate broad searches to a read-only search subagent when useful.
Report findings with `file:line` evidence and list any ambiguities. Do NOT
propose a design or write code.

## Phase 2 — PLAN (no code yet)

From the exploration findings only, produce a reviewable plan:
- Files to modify (what and why)
- New files to create (path, purpose)
- Ordered implementation steps
- Decisions needing approval (options + recommendation — do not decide alone)
- Risks, migrations, backward-compatibility impacts

Present the plan and **wait for approval** before coding.

## Phase 3 — CODE (only after approval)

Implement the approved plan step by step, matching the codebase's style and
naming. If an assumption proves wrong, stop and re-plan rather than improvising.

## Phase 4 — TEST (verify it works)

Run the existing test suite (no regressions), add coverage for the new behavior
and its edge cases, and exercise the affected flow end-to-end where practical.
Check the result against the original request and report results honestly — if
tests fail, say so with the output. If the implementation is wrong, return to
Code or Plan rather than patching around the failure.

## Optional: REVIEW / DOCUMENT

If the task warrants it, follow up with a self-review against project standards
and documentation of the decisions made.
