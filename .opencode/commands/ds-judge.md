---
description: Synthesize all design-system proposals into a decision memo
agent: ds-judge
subagent: true
---

Read and follow `04-prompt-judge.md`.

Read every `proposal-*.md`, `redteam-*.md`, and optional `steelman-*.md` in
`proposals/`. Use `problem-statement.md` as the shared input.

Write the result to the output path named in `04-prompt-judge.md`, with these
overrides:

- If `$1` is empty or `final`, write to `proposals/decision-memo.md`.
- Otherwise write to `proposals/decision-memo-$1.md`. For example,
  `/ds-judge cross-check` writes `proposals/decision-memo-cross-check.md`.

Never overwrite an existing memo. If your target path already exists, append a
numeric suffix instead of replacing it.

Do not add an architecture preference of your own. Synthesize the evidence that
is present and identify what is missing.

Return only the file path and a 150-word summary to the parent session.
