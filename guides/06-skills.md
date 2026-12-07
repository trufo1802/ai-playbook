# Skills

Source: Anthropic, [Equipping agents with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) (October 2025). Paraphrased.

A skill is a folder with a `SKILL.md` that has `name` and `description` at the top. Template: [SKILL.md](../templates/SKILL.md).

- Only name and description are loaded up front. The body is read when relevant, bundled files only when needed.
- The description decides whether the skill is used. Write it with the words you actually say.
- Keep the body lean; move rare material into separate files.
- Put repeatable mechanical work in scripts, and say whether to run or read them.
- Build skills for gaps you observed, one at a time.
- Install third-party skills only after reading every file, especially anything that touches the network.
