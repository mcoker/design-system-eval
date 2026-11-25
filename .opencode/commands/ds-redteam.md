---
description: Red-team a saved design-system proposal
agent: ds-redteam
subagent: true
---

Read and follow `03-prompt-red-team.md`.

The proposal under review is `$1`. Use `problem-statement.md` as input.

Write the result to `proposals/redteam-<basename>.md`, where `<basename>` is the
proposal filename without its directory or `.md` extension. For example,
`proposals/proposal-glm-5-3.md` becomes
`proposals/redteam-proposal-glm-5-3.md`.

Write exactly that one file and nothing else. Do not create a decision memo, a
score table, a ranked comparison, or a synthesis across proposals. Reading
another proposal to compare against yours is out of scope: critique the one you
were given.

Do not soften the critique. Your job is to find what would break.

Return only the file path and a 100-word summary to the parent session.
