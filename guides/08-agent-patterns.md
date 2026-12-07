# Agent design patterns

Sources, paraphrased: Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (December 2024; tooling has moved on since); Andrej Karpathy, [autoresearch](https://github.com/karpathy/autoresearch).

Start with one good model call. Add structure only when measured results improve.

| Pattern | Use when |
|---------|----------|
| Chaining | Fixed steps, with a check between them |
| Routing | Different input types need different prompts or models |
| Parallel | Independent parts, or several opinions wanted |
| Orchestrator and workers | Subtasks are not known in advance |
| Generator and evaluator | Criteria are clear and feedback helps |
| Autonomous loop | Open-ended work with real feedback, a stop limit and a sandbox |

## The overnight loop

autoresearch shows the minimal safe shape: the evaluation code is fixed, the agent edits one file, a human writes the instructions, every run has the same time budget, and one number decides. Its README mentions running the agent with permissions disabled; do that only on a disposable machine, never a work machine.
