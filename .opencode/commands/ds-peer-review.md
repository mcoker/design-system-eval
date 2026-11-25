---
description: Anonymized peer review of all saved design-system proposals
agent: build
subagent: true
---

Read and follow `05-prompt-peer-review.md`.

Read every `proposal-*.md` in `proposals/`. Ignore model names in filenames and
do not try to identify the authors. Use `problem-statement.md` as the shared
input.

Write the result to `proposals/peer-review-$1.md`.

If `$1` is empty, use a short kebab-case name for yourself.

Return only the file path and a 100-word summary to the parent session.
