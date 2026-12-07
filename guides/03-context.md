# Context engineering

Source: Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (September 2025). Paraphrased.

Context is finite, and recall degrades as the window fills. Aim for the smallest set of high-value tokens.

- Write instructions at the right level: not brittle if-else rules, not vague wishes. Use headed sections.
- Start minimal on the best model, then add instructions only for failures you actually see.
- Give a few varied, representative examples, not every edge case.
- Keep tools few and non-overlapping, with compact output.
- Keep references (paths, queries, links) and load content when needed.
- Long conversations: summarise and restart. Clearing old tool output is the cheapest version.
- Milestone work: have the agent keep a notes file and read it back.
- Broad research: use subagents that return short summaries.
- Prefer the simplest thing that works.
