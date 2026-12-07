---
name: coding-team-live
description: Run the coding team as a real Claude Code agent team (teammates that message each other) with subagents inside it. Lead = PM; teammates = architect, designer, dev-lead, qa-lead; dev-lead runs debugger/optimizer subagents, qa-lead runs quality/security subagents. Loops until all approve, then a CEO-style report and the user's final decision. Use when the user says /coding-team-live or asks for the agent-team version of the coding team. Needs CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1.
---

# Coding Team — Live (agent team + subagents)

Check first: if agent teams are not enabled in this session (no way to spawn teammates), say so, tell the user to set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` and start a new session, or offer `/coding-team` (subagent version) instead. Stop.

## Structure

```
You = team lead (PM)
├─ architect   (teammate, team-architect)  ── design, then reviews
├─ designer    (teammate, team-designer)   ── product/UX design, then reviews
├─ dev-lead    (teammate, team-dev-lead)   ── code owner
│    ├─ team-debugger   (subagent)
│    └─ team-optimizer  (subagent)
└─ qa-lead     (teammate, team-qa-lead)    ── gate
     ├─ team-quality    (subagent)  ┐ in parallel
     └─ team-security   (subagent)  ┘
At the end: docs (teammate, team-docs) ── CEO report
```

Why this split: teammates = roles that need back-and-forth (they message each other directly); subagents = one-shot focused jobs whose result only their teammate needs. Fewer live teammates = fewer tokens.

## Phase 0 — Spec (you, as PM)
Read `~/.claude/agents/team-pm.md` and do its "spec" stage yourself. Blocking open questions → ask the user, stop until answered.
Create shared tasks: design, UI design, implement, QA gate, final review, report.

## Phase 1 — Spawn and build
Spawn 4 teammates, each named and with its agent type: `architect` (team-architect), `designer` (team-designer), `dev-lead` (team-dev-lead), `qa-lead` (team-qa-lead). Give every spawn prompt: task, repo path, the spec, the teammate names, and this rule: **"End every review with a VERDICT block; message other teammates directly when you need something from them."**

1. `architect` + `designer` design in parallel and send their designs to `dev-lead` and to you.
2. `dev-lead` implements → its debugger + optimizer subagents → tells `qa-lead`.
3. `qa-lead` runs quality + security subagents and loops with `dev-lead` directly (max 3 cycles), then sends you the QA VERDICT.

Do not relay messages between teammates; they talk directly. Step in only on a stalemate or a question for the user.

## Phase 2 — Final review (max 3 rounds)
Ask `architect` and `designer` to review the result (`stage: review`), and review it yourself against the acceptance criteria (PM). Together with the QA VERDICT, that is 4 verdicts.
- All APPROVE → Phase 3.
- Blocking issues → the reviewer messages `dev-lead`; `dev-lead` fixes and pings `qa-lead` for a re-gate; repeat.
- After 3 rounds → Phase 3 marked **NOT unanimous**.

## Phase 3 — Report and decision
1. Spawn `docs` (team-docs) with: spec, designs, dev-lead changelog, all verdicts, rounds used, changed files. It writes the CEO report file.
2. Shut down all teammates.
3. Show the user: report path, TL;DR, verdict table (PM, architect, designer, QA: quality + security), unresolved disagreements.
4. Never merge, commit, push or deploy. End with: "승인할까요, 수정 지시할까요, 폐기할까요?"

## Known limits
- Subagents inside teammates run in the foreground only.
- Teammates ignore `skills:` in agent files, so the optimizer's preloaded ponytail-review may not load when nested; whether a teammate's named subagent call stays a subagent is not documented — if one turns into a teammate or errors, tell the user and fall back to `/coding-team`.
- `/resume` and `/rewind` do not restore in-process teammates.
