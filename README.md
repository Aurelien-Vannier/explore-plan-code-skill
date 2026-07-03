# explore-plan-code-skill

An agent skill encoding the **Explore, Plan, Code and Test** workflow: gather real
codebase context and produce a reviewable plan *before* writing any code, then
verify the result.

Based on [The Explore, Plan, Code Workflow](https://www.fractionalskill.com/guides/claude-code-explore-plan-code).

## The one rule

> Explore before planning, plan before coding.

Each phase has a hard boundary:

| Phase | Goal | Forbidden |
|-------|------|-----------|
| **Explore** | Map the codebase as it is (files, deps, stack, patterns) | Proposing solutions, writing code |
| **Plan** | Reviewable step-by-step strategy; flag decisions for approval | Writing code |
| **Code** | Execute the approved plan, matching existing style | Improvising past broken assumptions |
| **Test** | Verify no regressions, cover new behavior, exercise the flow | Reporting done on an unverified change |

Optional follow-ups: **Review → Document**.

## Structure

```
SKILL.md                              # the skill (loaded by the agent)
references/prompts.md                 # copy-paste prompts per phase
assets/explore-plan-code-test-command.md   # drop-in /explore-plan-code-test slash command
```

## Install

- **As a skill**: place this directory under `~/.claude/skills/explore-plan-code-test/`
  (or your project's `.claude/skills/`). The agent invokes it automatically when a
  task matches, or on demand via `/explore-plan-code-test`.
- **As a slash command**: copy `assets/explore-plan-code-test-command.md` to
  `.claude/commands/explore-plan-code-test.md` and run `/explore-plan-code-test <task>`.

## When to use

Full workflow for multi-file features, architectural changes, unfamiliar
codebases, or uncertain scope. Skip it for trivial single-file edits.
