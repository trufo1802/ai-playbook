# Claude Code habits

Source: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices). Paraphrased; check `/help` on your version.

## Instructions versus enforcement

Prompts, `CLAUDE.md` and skills are followed by the model but not guaranteed. Hooks and deny rules are enforced. Put "never" rules in the second group.

## CLAUDE.md

- Only what cannot be learned from the repo: exact test, lint and type-check commands, how to run one test file.
- Keep it short (under about 200 lines). `/init` makes a starter.
- Path-specific rules go in `.claude/rules/` with a `paths:` glob.

## Verification

- Give the agent a pass/fail check it can run and ask for the output as evidence.
- `/code-review` reviews the diff with fresh context.
- A Stop hook can block completion until checks pass; a PostToolUse hook can format edited files.

## Safety

- Deny rules such as `Read(./.env)` protect secrets from the read tool, but not from a script that opens the file. Use the sandbox for stronger isolation.

## Cost and steering

- `/usage` to see spend, `/clear` between unrelated tasks, `/compact <focus>` to shrink.
- `/effort` sets how hard it thinks; keep the maximum for hard problems.
- Use a small model for simple subagent jobs.
- `Esc` stops, `/rewind` rolls back. After two failed corrections, start fresh with a better prompt.
