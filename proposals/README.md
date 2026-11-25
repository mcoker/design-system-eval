# Proposals

Outputs from each run go here. Nothing in this folder should be read by a
Round 1 agent.

## Naming

| Round | Pattern | Example |
| --- | --- | --- |
| Proposal | `proposal-<model>.md` | `proposal-claude-opus-5.5.md` |
| Proposal, repeat run | `proposal-<model>-2.md` | `proposal-claude-opus-5.5-2.md` |
| Steelman | `steelman-<option>-<model>.md` | `steelman-option-3-glm-5.3.md` |
| Red team | `redteam-<proposal-name>.md` | `redteam-proposal-claude-opus-5.5.md` |
| Peer review | `peer-review-<model>.md` | `peer-review-gpt-6.1-sol.md` |
| Judge | `decision-memo.md` | `decision-memo.md` |

## Rules

- Never overwrite an existing proposal. Number repeat runs.
- Save raw output. Do not fix formatting or remove hedging; that is signal.
- Keep the model name in the filename. Anonymize copies only for peer review.
- Fill in `../06-scorecard.md` as files arrive.
