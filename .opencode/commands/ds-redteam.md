---
description: Red-team a saved design-system proposal
agent: build
subagent: true
---

Read and follow `03-prompt-red-team.md`.

The proposal under review is `$1`. Use `problem-statement.md` as input.

Write the result to `proposals/redteam-<basename>.md`, where `<basename>` is the
proposal filename without its directory or `.md` extension. For example,
`proposals/proposal-glm-5-3.md` becomes
`proposals/redteam-proposal-glm-5-3.md`.

Do not soften the critique. Your job is to find what would break.

Return only the file path and a 100-word summary to the parent session.
