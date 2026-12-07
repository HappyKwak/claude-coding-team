# Claude Coding Team

A multi-agent coding team for [Claude Code](https://code.claude.com): every role reviews the work, the loop repeats until all approve, and a human makes the final call from a CEO-style report.

Two ways to run it:

| | `/coding-team` | `/coding-team-live` |
|---|---|---|
| Mechanism | Subagents only | Agent team **+ subagents inside it** |
| Who relays results | Main session (orchestrator) | Teammates message each other directly |
| Parallel | Architect + Designer, review rounds | Same, plus Quality + Security inside QA |
| Requires | Nothing extra | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` |

## Architecture — `/coding-team-live`

```mermaid
flowchart TD
    U([User: final decision]) <--> L[Lead = PM<br/>main session]
    L --> A[architect<br/>teammate]
    L --> D[designer<br/>teammate]
    L --> DEV[dev-lead<br/>teammate]
    L --> QA[qa-lead<br/>teammate]
    DEV --> DBG([team-debugger<br/>subagent])
    DEV --> OPT([team-optimizer<br/>subagent])
    QA --> QUAL([team-quality<br/>subagent])
    QA --> SEC([team-security<br/>subagent])
    A <-.messages.-> DEV
    D <-.messages.-> DEV
    QA <-.issues / fixes.-> DEV
    L --> DOC[docs<br/>CEO report]
```

**Why this split**
- **Teammates** = roles that need back-and-forth (design ↔ code ↔ QA). They talk directly, so the lead does not relay.
- **Subagents** = one-shot focused jobs whose result only their teammate needs (debug, optimize, quality, security).
- Only 4 live teammates → far fewer tokens than 9 teammates.
- Only `dev-lead` edits code; reviewers (quality, security) are read-only, so no one grades their own fix.

**Flow**
1. **Spec** — Lead (PM) writes goal, scope, acceptance criteria.
2. **Design** — architect + designer in parallel → send to dev-lead.
3. **Build** — dev-lead implements → debugger → optimizer (subagents).
4. **Gate** — qa-lead runs quality + security in parallel, loops with dev-lead (max 3).
5. **Final review** — PM + architect + designer + QA verdicts; repeat until all ✅ (max 3 rounds).
6. **Report** — docs writes `docs/team-report-<date>-<slug>.md` (TL;DR, decision, verdict table, risks).
7. **Decision** — user approves / revises / discards. The team never commits, pushes or deploys.

## Architecture — `/coding-team` (subagents only)

```
PM → Architect + Designer (parallel) → Developer ⇄ Code Quality
   → Debugger → Optimizer → Security
   → approval loop: 8 voters in parallel, max 3 rounds
   → Docs (CEO report) → user decision
```

## Roles

| Agent | Role | Edits code |
|---|---|---|
| `team-pm` | Spec, acceptance criteria, scope check | — |
| `team-architect` | Algorithm, complexity, interfaces, test plan | — |
| `team-designer` | Product designer: customer, value, UI/UX flow, copy, accessibility | — |
| `team-developer` | Implementation + tests (subagent version) | ✅ |
| `team-dev-lead` | Code owner teammate; runs debugger/optimizer | ✅ |
| `team-quality` | Conventions, readability, duplication, test quality | — |
| `team-debugger` | Breaks it; root-cause fixes with regression tests | ✅ |
| `team-optimizer` | Performance + simplification (ponytail-review) | ✅ |
| `team-security` | Injection, auth, secrets, deps, unsafe defaults | — |
| `team-qa-lead` | Gate teammate; runs quality + security in parallel | — |
| `team-docs` | CEO-style executive report + user docs | docs only |

Every reviewer ends with the same machine-readable block, so issues route to the right owner:

```
VERDICT: APPROVE | CHANGES_REQUESTED
ISSUES:
- [blocking|minor] <issue> → <who should fix>
```

## Install

```powershell
git clone https://github.com/<you>/claude-coding-team
Copy-Item claude-coding-team\agents\*.md $HOME\.claude\agents\
Copy-Item claude-coding-team\skills\* $HOME\.claude\skills\ -Recurse
```

For `/coding-team-live`, add to `~/.claude/settings.json`:

```json
{ "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" } }
```

Start a new Claude Code session, then:

```
/coding-team add search to the todo app
/coding-team-live add search to the todo app
```

## Known limits

- Agent teams are experimental. Subagents inside teammates run in the foreground only; no nested teams.
- Teammates ignore an agent file's `skills:` field, so the optimizer's preloaded ponytail-review may not load in the live version.
- Whether a teammate's named subagent call stays a subagent is not documented; the live skill falls back to `/coding-team` if not.
- `team-optimizer` expects the [ponytail](https://github.com/DietrichGebert/ponytail) plugin.
- Cost grows with each reviewer and round; loops are capped at 3.
