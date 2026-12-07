# AI playbook

Notes on getting more out of AI agents. Everything is written to be read on GitHub alone, for machines that cannot reach the original sites.

These are **summaries in my own repo's words, not copies** of the articles. Each page links its source. Gathered December 2026; tool commands change, so verify against your installed version.

## Read in this order

| # | Page | What you get |
|---|------|--------------|
| 1 | [Seven-part agent system](guides/01-agent-system.md) | The main frame: brief, memory, skills, evals, taste, parallel agents, schedules |
| 2 | [Work machine setup](guides/02-work-machine-setup.md) | One prompt to paste, plus safety rules |
| 3 | [Context engineering](guides/03-context.md) | Why long sessions get worse and what to do |
| 4 | [Claude Code habits](guides/04-claude-code.md) | Commands, hooks, permissions, cost |
| 5 | [Coding with agents](guides/05-coding-with-agents.md) | Plan, test, review; Cursor and AGENTS.md |
| 6 | [Skills](guides/06-skills.md) | Writing instructions that get reused |
| 7 | [Evals](guides/07-evals.md) | Knowing whether a change helped |
| 8 | [Agent design patterns](guides/08-agent-patterns.md) | When to chain, route, parallelise or loop |

Copy-paste files are in [templates/](templates/).

## If you only do one thing

Write an `AGENTS.md` (or `CLAUDE.md`) with your test commands and your rules, and add a line each time the agent repeats a mistake.
