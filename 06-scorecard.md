# Scorecard

Use this to aggregate proposals. Score each criterion 1–5 using the rubric in
`problem-statement.md`. Weighted total = sum(score × weight).

| Criterion | Weight |
| --- | --- |
| Breaking impact and migration cost | 20% |
| Long-term maintenance burden | 20% |
| AI-friendliness | 15% |
| Accessibility risk | 15% |
| Browser-support risk | 10% |
| Time to first production component | 10% |
| Team learning cost and reversibility | 10% |

"Fits the non-negotiable constraints" is a gate: an option that fails it is not
scored, it is eliminated.

## Per-proposal template

Copy this block for each proposal file.

```markdown
### <proposal file>

Recommendation:
Unit of unification:
Confidence (author's):

| Criterion | Score (1–5) | Weight | Weighted | One-line rationale |
| --- | --- | --- | --- | --- |
| Breaking impact / migration cost | | 20% | | |
| Long-term maintenance burden | | 20% | | |
| AI-friendliness | | 15% | | |
| Accessibility risk | | 15% | | |
| Browser-support risk | | 10% | | |
| Time to first production component | | 10% | | |
| Team learning cost / reversibility | | 10% | | |
| **Weighted total** | | | **/5.00** | |

Gate check (pass / fail + reason):
Strongest valid red-team objection:
What would change this score:
```

## Aggregate table

| Proposal | Migration 20% | Maintenance 20% | AI 15% | A11y 15% | Browser 10% | Time 10% | Learning 10% | Total | Rank |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | |
| | | | | | | | | | |
| | | | | | | | | | |

## Reading the scores

- A spread of more than ~0.75 weighted points between the top two is meaningful.
  Less than that is noise; lean on the qualitative case.
- If the ranking flips when you change one assumption (e.g., number of
  consuming teams), the decision is assumption-driven. Resolve that fact before
  committing.
- Do not average scores across reviewers who scored different option sets. Map
  added options to the nearest listed option first, or score them separately.
