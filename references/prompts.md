# Ready-to-use prompts for each phase

These are copy-paste prompts that enforce the phase boundaries. Fill in the
`{{TASK}}` placeholder.

---

## Explore prompt

```
EXPLORE PHASE — information gathering only.

Task under consideration: {{TASK}}

Do NOT propose a solution, design, or any code. Your only job right now is to
understand the codebase as it exists today. Specifically:

- Read the files relevant to this task and the code they depend on.
- Trace call sites, data flow, and dependencies.
- Identify the stack in use: framework, database, auth, testing, conventions.
- Surface existing patterns this change should follow.
- Flag anything ambiguous or contradictory in the request.

Report your findings with concrete evidence (file:line). End with the open
questions and ambiguities you found. Wait — do not plan yet.
```

---

## Plan prompt

```
PLAN PHASE — reviewable strategy, still no code.

Using ONLY the findings from exploration, produce an implementation plan:

1. Files to modify — each with what changes and why.
2. New files to create — path, purpose, contents.
3. Ordered implementation steps.
4. Decisions that need my approval — list each option and your recommendation,
   but do NOT decide unilaterally.
5. Risks, migrations, and backward-compatibility impacts.

Reference real files/patterns from exploration. Then STOP and wait for my
approval before writing any code.
```

---

## Code prompt

```
CODE PHASE — execute the approved plan.

Implement the approved plan step by step. Match the existing code's style and
naming. If any assumption from the plan turns out to be wrong, STOP, tell me what
diverged, and propose a re-plan instead of improvising. Keep changes scoped to
the plan.
```

---

## Test prompt

```
TEST PHASE — verify the change actually works.

Run the existing test suite and confirm no regressions. Add coverage for the new
behavior, including the edge cases surfaced during exploration. Exercise the
affected flow end-to-end where practical, not just unit tests. Check the result
against the original request. Report results honestly — if tests fail, show the
output; if you skipped a step, say so. If the implementation is wrong, return to
the Code or Plan phase instead of patching around the failure.
```

---

## Optional extension prompts

**Review**
```
REVIEW PHASE — self-review the diff against the project's style guide and
standards. Flag anything that doesn't fit and fix it.
```

**Document**
```
DOCUMENT PHASE — record the change: what changed, why, and the decisions made,
suitable for an audit trail / changelog.
```
