# Seven-part agent system

Source: Greg Isenberg, [How to get dangerously good with AI agents](https://x.com/gregisenberg/status/2128546860163879229) (X article, December 2026). This is a paraphrased summary.

The core claim: people with an edge use the same models as everyone else, but have built a setup around them. Keep that setup in plain files so it survives a change of tool or model.

## 1. Brief it like a new hire

State the goal and why it matters, the context and files to read, what finished looks like, what to avoid (including what already failed), and how to check the work. Ask the agent to question you before it starts. Template: [brief.md](../templates/brief.md).

- Approve a plan first for anything large.
- Show one example you like and one you dislike.
- Ask for disagreement on purpose.
- When output misses, fix the brief and rerun instead of hand-patching.

## 2. Give it a memory

A folder of short text files: rules, who you are, writing voice, verified facts, decisions, one page per project.

- Keep each file to about a page; split when longer.
- End tasks by asking the agent to record what it learned, dated.
- Clean up weekly: stale, contradictory and duplicate entries.
- One session per task. Before switching, have it write a one-page handoff: decisions, status, key files, dead ends.

## 3. Write your own skills

Do a job once with the agent, correct it until right, then have it write the steps down. Include when to use it, steps with reasons, final checks, and every correction you made. One job per skill. Test it in a fresh session. See [06-skills](06-skills.md).

## 4. Test with evals

- Read about 30 past runs first and mark pass or fail.
- Collect about 20 real cases, at least a third hard ones.
- Grade with 3 to 6 pass/fail questions, using a different model as judge. Check the judge against your own grades.
- Change one thing, rerun, keep it only if the score rises.
- Hold back 5 cases you never tune on. Run cases 3 times to see variance. Log cost and time.
- Once the test is trustworthy, an agent can run the improve loop, editing only the skill, never the cases or grader, with an iteration cap.

## 5. Taste and agency

- Keep a file of work you like and dislike with reasons; add a line on every rejection.
- Keep a list of recurring annoyances and fix the costliest one each week.
- Write down which decisions the agent may take alone (easy to undo) and which always come to you (money, external messages).

## 6. Run more than one agent

Independent tasks only, each in its own git worktree, reviewed by a second model. Start with two or three. Your review time is the real limit.

## 7. Connect tools and schedule

Add one connection at a time, read-only first. Do a job by hand, turn it into a skill, then schedule it. Keep new routines draft-only for a couple of weeks. A nightly review can propose memory and skill changes for you to approve. Passwords never go in chat; anything irreversible needs your confirmation.
