---
description: Synthesize all design-system proposals into a decision memo
agent: build
subagent: true
---

Read and follow `04-prompt-judge.md`.

Read every `proposal-*.md`, `redteam-*.md`, and optional `steelman-*.md` in
`proposals/`. Use `problem-statement.md` as the shared input.

Write the result to `proposals/decision-memo.md`.

Do not add an architecture preference of your own. Synthesize the evidence that
is present and identify what is missing.

Return only the file path and a 150-word summary to the parent session.
