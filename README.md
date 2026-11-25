# Design System Evaluation — Agent Proposal Workflow

Everything needed to run a multi-agent evaluation of `problem-statement.md` and
produce comparable proposals, critiques, and a decision memo.

Agents write their output to files in `proposals/`. You never need to copy a
proposal out of the terminal: each command returns only the file path and a
short summary.

## Files

| File | Purpose |
| --- | --- |
| `problem-statement.md` | The problem statement. Single source of truth. |
| `01-prompt-proposal.md` | Main prompt. One independent proposal per agent. |
| `02-prompt-steelman.md` | Prompt to argue the strongest case for one option. |
| `03-prompt-red-team.md` | Prompt to attack a specific proposal. |
| `04-prompt-judge.md` | Prompt to synthesize and score all proposals. |
| `05-prompt-peer-review.md` | Optional anonymous peer critique before judging. |
| `06-scorecard.md` | Score matrix template and aggregation rules. |
| `opencode.jsonc` | Defines the `ds-proposal` agent, which is blocked from reading other proposals. |
| `proposals/` | All outputs. One file per run. |

Commands live in `.opencode/commands/` and are available as `/ds-proposal`,
`/ds-steelman`, `/ds-redteam`, `/ds-peer-review`, and `/ds-judge`.

## Models

Select these with `/models` before each run. Exact IDs, as configured:

| Display name | Model ID | Use |
| --- | --- | --- |
| GLM 5.3 | `enmaas/rits/zai-org/glm-5-3` | Proposal |
| DeepSeek V4.1 Flash | `enmaas/rits/deepseek-ai/DeepSeek-V4.1-Flash-1017` | Proposal, red team |
| Claude Opus 5.5 | `anthropic/claude-opus-5-5` | Proposal, judge |
| Claude Sonnet 5.5 | `anthropic/claude-sonnet-5-5` | Proposal, red team |
| GPT-5.6 | `openai/gpt-5.6` | Optional fifth proposal |

Three proposals is the minimum for a useful distribution; four or five is
better. Do not use one model for everything.

## Full run sheet

Run these in order. Start a fresh OpenCode session for each round if you want
maximum independence. Each command writes to `proposals/` and returns the path
plus a short summary.

### Round 1 — Proposals

```text
/models  → GLM 5.3
/ds-proposal glm-5-3

/models  → DeepSeek V4.1 Flash
/ds-proposal deepseek-v4-1-flash

/models  → Claude Opus 5.5
/ds-proposal claude-opus-5-5

/models  → Claude Sonnet 5.5
/ds-proposal claude-sonnet-5-5

# Optional fifth run
/models  → GPT-5.6
/ds-proposal gpt-5-6
```

Outputs: `proposals/proposal-glm-5-3.md`, `proposal-deepseek-v4-1-flash.md`,
`proposal-claude-opus-5-5.md`, `proposal-claude-sonnet-5-5.md`,
`proposal-gpt-5-6.md`.

### Round 2 — Steelman (optional)

One option per agent, ideally not the option its proposal favored. Use the
option numbers from the statement (`option-1`, `option-2`, `option-3`).

```text
/models  → GLM 5.3
/ds-steelman option-1 glm-5-3

/models  → DeepSeek V4.1 Flash
/ds-steelman option-2 deepseek-v4-1-flash

/models  → Claude Opus 5.5
/ds-steelman option-3 claude-opus-5-5
```

Outputs: `proposals/steelman-<option>-<model>.md`.

### Round 3 — Red teams (cross-model)

Each proposal is reviewed by a different model than its author.

```text
/models  → DeepSeek V4.1 Flash
/ds-redteam proposals/proposal-glm-5-3.md

/models  → Claude Opus 5.5
/ds-redteam proposals/proposal-deepseek-v4-1-flash.md

/models  → GLM 5.3
/ds-redteam proposals/proposal-claude-sonnet-5-5.md

/models  → Claude Sonnet 5.5
/ds-redteam proposals/proposal-claude-opus-5-5.md
```

Outputs: `proposals/redteam-proposal-<name>.md`.

### Round 4 — Peer review (optional)

```text
/models  → GLM 5.3
/ds-peer-review glm-5-3
```

Output: `proposals/peer-review-glm-5-3.md`.

### Round 5 — Judge

Use the strongest reasoning model and a fresh session.

```text
/models  → Claude Opus 5.5
/ds-judge final
```

Output: `proposals/decision-memo.md`.

## Scoring

Fill in `06-scorecard.md` as proposals arrive. The judge also produces a score
table, but doing your own lets you spot where you disagree with the synthesis.

## Anti-contamination rules

1. Round 1 agents see only the problem statement. Never show them another
   agent's output. The `/ds-proposal` command uses the `ds-proposal` agent,
   whose permissions block reading, globbing, grepping, or shelling into
   `proposals/`. It also cannot ask questions, so it will not offer to compare
   later.
2. Do not reuse a Google Doc that contains prior AI feedback. Share a clean copy.
3. Give every agent the same inputs and the same rubric.
4. Vary option order across agents, or relabel options A/B/C, to cancel order
   bias.
5. Do not tell agents which option you expect to win.

## What to look for

- **Convergence** on a recommendation is a confidence signal, not proof.
- **Divergence** usually comes from different assumptions, not different
  reasoning. Check the facts each agent assumed.
- Watch for a unified-architecture recommendation that never costs the behavior
  layer, or a keep-both recommendation that ignores documentation/AI coherence.
  That is pattern-matching.
- The "unit of unification" answer is the sharpest discriminator. An agent that
  cannot answer it is hand-waving.

## Using the prompts outside OpenCode

Paste the contents of `problem-statement.md` where a prompt says "the user will
paste it," then paste the prompt. Ask the agent to return the document as one
markdown block if it cannot write files, and save it under `proposals/`
yourself.
