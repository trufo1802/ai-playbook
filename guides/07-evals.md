# Evals

Source: Hamel Husain and Shreya Shankar, [AI Evals: Everything You Need to Know](https://hamel.dev/blog/posts/evals-faq/). Paraphrased from a partial read of a long page.

- Start by reading outputs, not by building tooling.
- Write free-text notes on each failure, then group them into types and count.
- Let the grading rubric come out of that review.
- Use code checks for objective rules; a model judge only where judgement is needed.
- Prefer pass/fail to 1-5 scores, and one judge per failure type.
- Check the judge against human labels, on both good and bad examples.
- A suite that always passes tells you nothing.
- Repeat the review after major changes.

For research or backtests, the same discipline applies: fix the test and the kill criteria before searching, count every trial, and keep untouched holdout data.
