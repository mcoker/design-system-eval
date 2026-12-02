---
description: Audit a decision memo for arithmetic, attribution, and unsupported claims
agent: ds-audit
subagent: true
---

Read and follow `07-prompt-fidelity-audit.md`.

The memo to audit is `proposals/decision-memo.md` when `$1` is empty. Otherwise
`$1` selects the memo: `/ds-audit cross-check` audits
`proposals/decision-memo-cross-check.md`.

Read that memo, then read the proposals, red teams, steelmen, and peer review it
cites. Use `problem-statement.md` for the rubric weights and the option labels.

Write the result to:

- `proposals/fidelity-audit.md` when `$1` is empty.
- `proposals/fidelity-audit-$1.md` otherwise.

Never overwrite an existing audit. If the target path exists, append a numeric
suffix.

Do not issue a verdict on the recommendation and do not propose an architecture.
Report defects and their corrections only.

Return only the file path and a 120-word summary to the parent session.
