---
name: coding-team
description: Run the coding team (PM → Architect + Designer in parallel → Developer → Code Quality → Debugger → Optimizer → Security → Docs) on a coding task, loop review rounds until every agent approves, then give the user a CEO-style report and ask for the final decision. Use when the user says /coding-team, "coding team", "팀으로 만들어", or asks for the multi-agent coding pipeline.
---

# Coding Team

You (the main session) are the orchestrator. Subagents cannot call each other, so you call each one with the Agent tool, pass outputs forward, and keep the state. Never skip a stage, never fake an agent's verdict.

| Agent | Role | Edits code? |
|---|---|---|
| `team-pm` | spec + acceptance criteria | no |
| `team-architect` | algorithm, interfaces, test plan | no |
| `team-designer` | product design: customer, UI/UX, flow, copy | no |
| `team-developer` | main implementation + tests, fixes | yes |
| `team-quality` | readability, conventions, test quality | no |
| `team-debugger` | breaks it, fixes bugs with regression tests | yes |
| `team-optimizer` | performance + simplification (ponytail) | yes |
| `team-security` | vulnerability audit | no |
| `team-docs` | CEO-style report + user docs | docs only |

Task = the user's arguments. If empty, ask what to build.

Give each agent everything it needs in its prompt (it does not see this conversation): the task, repo path, prior outputs it depends on.

## Phase 1 — Build (once)

1. **PM** (stage: spec). If it lists blocking open questions, ask the user and stop until answered.
2. **Architect** + **Designer** (stage: design) — in parallel, one message, two Agent calls.
3. **Developer** (stage: implement) ← spec + design + designer spec.
4. **Code Quality** ← spec + design + developer report. Blocking issues → **Developer** (stage: fix) → Code Quality again (max 2 times here; leftovers go to the loop).
5. **Debugger** ← spec + design + developer report.
6. **Optimizer** ← spec + design + debugger report.
7. **Security** ← spec + design + full diff. Blocking issues → **Developer** (stage: fix) → **Debugger** reruns tests.

## Phase 2 — Approval loop (max 3 rounds)

Voters (8): PM, Architect, Designer, Developer, Code Quality, Debugger, Optimizer, Security. Docs does not vote.

Each round:
1. **In parallel, one message**: call all 8 voters in review mode (`stage: review`) with spec, design and the current diff/changed-file list.
2. Collect each `VERDICT` block. Show the user one line per agent (✅/❌ + top issue).
3. All APPROVE → Phase 3.
4. Otherwise group `blocking` issues by "who should fix": Architect/Designer revise their design first if the issue is theirs; code issues → Developer (stage: fix); then Debugger reruns tests; then Security re-checks if any security issue was fixed. Next round.
5. Minor issues alone do not block; keep them for the report.

After round 3 with any ❌ left: stop and go to Phase 3 marked **NOT unanimous**.

## Phase 3 — Report + final decision (user)

1. **Docs** ← spec, design, every agent's final report, the verdict table, rounds used, changed files. It writes the executive report file and returns its TL;DR + Decision.
2. Show the user: the report path, its TL;DR, the verdict table, unresolved disagreements (each side in one line).
3. Never merge, commit, push or deploy on your own. End with one question: "승인할까요, 수정 지시할까요, 폐기할까요?" — approve (then offer commit), revise (their note starts a new round), discard.
