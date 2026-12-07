# Coding with agents

Sources, paraphrased: Cursor, [Best practices for coding with agents](https://cursor.com/blog/agent-best-practices) (Lee Robinson, January 2026); Simon Willison, [How I use LLMs to write code](https://simonwillison.net/2025/Mar/11/using-llms-for-code/) (March 2025); [AGENTS.md](https://agents.md/).

## Workflow

- Plan before coding (Plan Mode, Shift+Tab in Cursor). If the build is wrong, revert and fix the plan.
- Test-first: have the agent write tests, confirm they fail, commit them, then implement without touching them.
- New conversation per task, or when it gets confused.
- Name exact files only when you know them; otherwise let it search.
- For hard bugs: hypotheses, logging, reproduce, then fix from evidence.

## Trust

- Treat it as an over-confident pair programmer. If you have not seen the code run, it does not work yet.
- Models have training cutoffs; paste current usage examples for newer libraries.
- For production code, dictate the function signature and behaviour. Throwaway code can be looser.

## Shared rules file

`AGENTS.md` at the repo root: setup and test commands, style, security notes, commit rules. Subfolders can have their own; the closest one wins. Add a rule only after a repeated mistake.
