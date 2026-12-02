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
| `07-prompt-fidelity-audit.md` | Prompt to audit a memo's arithmetic and claims without issuing a verdict. |
| `opencode.jsonc` | Defines the `ds-proposal`, `ds-redteam`, `ds-judge`, and `ds-audit` agents and their permission boundaries. |
| `proposals/` | All outputs. One file per run. |

Commands live in `.opencode/commands/` and are available as `/ds-proposal`,
`/ds-steelman`, `/ds-redteam`, `/ds-peer-review`, `/ds-judge`, and `/ds-audit`.

## Models

Select these with `/models` before each run. Exact IDs, as configured. Prices
are per million tokens (input / output) and are the provider's own positioning
signal for tier.

| Display name | Model ID | Price | Use |
| --- | --- | --- | --- |
| GLM 5.3 | `enmaas/rits/zai-org/glm-5-3` | — | Proposal, red team |
| DeepSeek V4.1 Flash | `enmaas/rits/deepseek-ai/DeepSeek-V4.1-Flash-1017` | — | Proposal, red team |
| Claude Opus 5.5 | `anthropic/claude-opus-5-5` | $4 / $20 | Proposal, red team |
| Claude Sonnet 5.5 | `anthropic/claude-sonnet-5-5` | $2 / $10 | Proposal, red team, fidelity audit |
| GPT-6.1 Sol | `openai/gpt-6.1-sol` | $2 / $10 | Proposal |
| GPT-6.2 Astra | `openai/gpt-6.2-astra` | $8 / $40 | Judge (primary) |
| GPT-6.2 Astra Pro | `openai/gpt-6.2-astra-pro` | — | Judge (optional third opinion) |
| Gemini 4 Neon | `enmaas/gemini-4-neon` | $3 / $15 | Judge (cross-check) |

Three proposals is the minimum for a useful distribution; four or five is
better. Do not use one model for everything.

Notes:

- **Verify a model before putting it in a run sheet.** Catalog metadata (price,
  context, release date) describes a model's tier but says nothing about
  whether the account is entitled to call it. Probe with a one-line
  `opencode run --model <id>` first. `anthropic/claude-fable-5` and
  `claude-fable-5-1` look available in `/models` and return HTTP 404 in
  practice.
- **Claude is not served by the EnMaaS gateway.** The gateway's model list
  contains zero Claude models; Claude uses a separate subscription path with a
  limited catalog. Opus 5.5 and Sonnet 5.5 work there. The Fable line does not.
- **Gemini 4 is served by the gateway but must be declared** in the global
  `enmaas` provider in `~/.config/opencode/opencode.json`, otherwise it never
  appears in `/models`:
  ```jsonc
  "gemini-4-neon": {
    "name": "Gemini 4 Neon",
    "limit": { "context": 1048576, "output": 65536 }
  }
  ```
- The catalog has three providers: `openai`, `anthropic`, and `enmaas` (GLM,
  DeepSeek, Gemini). Cross-provider diversity is the practical ceiling.
- Avoid `-fast`, `-ultrafast`, and `-healthcare` variants. Gemini Neon needs
  output headroom: its reasoning tokens count against the limit, and a small
  budget can return empty content.

## Full run sheet

Run these in order. Start a fresh OpenCode session for each round if you want
maximum independence. Each command writes to `proposals/` and returns the path
plus a short summary.

### Round 1 — Proposals

Already run. These four produced comparable proposals against the current
problem statement:

```text
/models  → GLM 5.3
/ds-proposal glm-5-3

/models  → DeepSeek V4.1 Flash
/ds-proposal deepseek-v4-1-flash

/models  → Claude Opus 5.5
/ds-proposal claude-opus-5-5

/models  → GPT-6.1 Sol
/ds-proposal gpt-sol-6-1
```

Outputs: `proposals/proposal-glm-5-3.md`,
`proposal-deepseek-v4-1-flash.md`, `proposal-claude-opus-5-5.md`,
`proposal-gpt-sol-6-1.md`.

Optional additional runs, only if you want more spread:

```text
/models  → Claude Sonnet 5.5
/ds-proposal claude-sonnet-5-5

/models  → GPT-6.2 Astra
/ds-proposal gpt-astra-6-2
```

Do not add a fifth and sixth proposal casually. Each one costs a judge slot:
whoever authors a proposal is disqualified from judging.

### Round 2 — Steelman (optional)

The value here is arguing the options the proposals rejected. All four
proposals converge on Option 3, so a steelman of Option 3 tells you nothing.
Use the option names from the statement (`option-1`, `option-2`, `option-3`).

```text
/models  → DeepSeek V4.1 Flash
/ds-steelman option-2 deepseek-v4-1-flash

/models  → GLM 5.3
/ds-steelman option-1 glm-5-3
```

Outputs: `proposals/steelman-<option>-<model>.md`.

Never assign a steelman to a model you intend to use as judge. Writing one
gives it a prior, which is exactly what the judge must not have.

### Round 3 — Red teams (cross-model)

Each proposal is reviewed by a model that did not write it. This mapping is a
four-cycle, so no reviewer reviews its own work:

```text
/models  → Claude Opus 5.5
/ds-redteam proposals/proposal-gpt-sol-6-1.md

/models  → DeepSeek V4.1 Flash
/ds-redteam proposals/proposal-claude-opus-5-5.md

/models  → GLM 5.3
/ds-redteam proposals/proposal-deepseek-v4-1-flash.md

/models  → Claude Sonnet 5.5
/ds-redteam proposals/proposal-glm-5-3.md
```

Outputs: `proposals/redteam-proposal-<name>.md`.

The prompt already directs each red team at the two places the four proposals
actually diverge:

- The shadow-DOM split: light-DOM-only web components (GLM, DeepSeek) versus two
  native renderers with Lit in shadow DOM (Opus, GPT).
- Estimates that never separate one-time foundation cost from marginal
  per-component cost, making the MVP totals incomparable.

### Round 4 — Peer review (optional)

```text
/models  → GLM 5.3
/ds-peer-review glm-5-3
```

Output: `proposals/peer-review-glm-5-3.md`.

### Round 5 — Judge

Two frontier judges from different providers, in separate sessions. Neither may
see the other's memo. The judge must not have authored a proposal or a steelman.

```text
/models  → GPT-6.2 Astra
/ds-judge final
```

Done: `proposals/decision-memo.md` (GPT-6.2 Astra). Next:

```text
/models  → Gemini 4 Neon
/ds-judge cross-check
```

Output: `proposals/decision-memo-cross-check.md`. A third opinion is available
from `openai/gpt-6.2-astra-pro` via `/ds-judge third`, though that shares a
provider with the primary.

Read the memos side by side:

- **Both agree on the recommendation.** The conclusion is robust to judging.
  Ship the memo.
- **They diverge.** Read the disagreement, not the verdict. It is almost
  certainly the light/shadow split or cost normalization, which the red teams
  are attacking anyway.
- **A memo reproduces one proposal's framing without engaging the dissent.**
  Treat it as a heredity artifact and weight the other memo more. The primary
  memo already separates "evidenced" from "proposed," so reproduce that
  distinction when comparing.

### Round 6 — Fidelity audit (optional)

A cheap, literal pass. Sonnet 5.5 is well suited to this and not to judging.
It runs as its own agent so it cannot rewrite the memo it is checking.

```text
/models  → Claude Sonnet 5.5
/ds-audit
```

For the cross-check memo:

```text
/ds-audit cross-check
```

Give it one job: recompute the arithmetic, check every claim against what each
proposal actually said, and flag anything that is not supported by the inputs.
The `ds-audit` agent can only write `*fidelity-audit*.md`, so it cannot edit a
memo, a proposal, or the scorecard. It must not issue a verdict.

Output: `proposals/fidelity-audit.md`, or `proposals/fidelity-audit-<name>.md`.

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
6. The judge must not have authored a proposal or a steelman. Prefer a
   different provider from every author. With the current catalog, "did not
   author" is the achievable rule; "different family" is not, because only
   three providers exist.
7. Two judges beat one, provided they are independent sessions from different
   providers. Do not show either the other's memo.
8. Do not delete a proposal to free up a judge slot. Proposals carry evidence;
   judges are cheap and replaceable.
9. Red teams write exactly one file. `/ds-redteam` runs as the `ds-redteam`
   agent, which cannot question, cannot run shell, cannot enumerate or grep the
   directory, and can write only files matching `redteam-*.md`. This exists
   because a red team run once produced an unrequested `decision-memo.md`:
   having read every proposal, it started synthesizing. Never treat a red-team
   session's extra output as a judge result.
10. `/ds-judge` runs as the `ds-judge` agent and can write only
    `decision-memo*.md`, so it cannot leave stray artifacts either.

## Known model tics

Observed once or twice per model in this run. Not general claims about the
models; check whether they recur before trusting the label.

| Model | Observed | How to handle |
| --- | --- | --- |
| Claude Sonnet 5.5 | Claims light DOM means "no slots, composition via manual projection, `<slot>` polyfilling." `<slot>` is inert outside a shadow root, and light-DOM composition is ordinary nesting, so this overstates the cost of light DOM and tilts toward shadow DOM. | Discount that objection to its real core: host CSS leaks in and encapsulation is lost. |
| DeepSeek V4.1 Flash | Argues both sides of multi-major custom elements depending on role: rejects the coexistence claim when red-teaming, asserts it when steelmanning Option 2. | Read its advocacy and its critique as separate documents; do not let one launder the other. |
| GLM 5.3 | Reliable at catching arithmetic and internal contradictions. Can inflate ratios: called 22–32 engineer-weeks "a quarter" of a 51-week option. | Trust the inconsistencies it finds; recheck the multipliers. |
| Claude Opus 5.5 | Produces the most complete structure, and the most internally inconsistent cost models (prices templates at 60% of component effort while its sensitivity table stakes the recommendation on 10–20%). | Read its §7 tables against its §9 assumptions before accepting a score. |
| All models | Ignore stated word limits by 0–47%. | Cosmetic; do not re-run over length alone. |

## What to look for

- **Convergence** on a recommendation is a confidence signal, not proof.
- **Divergence** usually comes from different assumptions, not different
  reasoning. Check the facts each agent assumed.
- Watch for a unified-architecture recommendation that never costs the behavior
  layer, or a keep-both recommendation that ignores documentation/AI coherence.
  That is pattern-matching.
- The "unit of unification" answer is the sharpest discriminator. An agent that
  cannot answer it is hand-waving.
- Compare costs only after separating one-time foundation work from marginal
  per-component work. Totals across different MVP scopes are not comparable.
- Treat steelman cost figures as advocacy, not estimates. Compare only
  decomposed costs from proposals and red teams.

## Using the prompts outside OpenCode

Paste the contents of `problem-statement.md` where a prompt says "you will
paste it," then paste the prompt. Ask the agent to return the document as one
markdown block if it cannot write files, and save it under `proposals/`
yourself.

## Fork reviews

`docs/reply-to-andrew-2026-12-01.md` reviews two branches of a fork
(`codex/workflow-fairness`, `problem-framing`). It separates the workflow
mechanisms worth adopting — randomized option order, deterministic scoring,
blind-matrix-first judging, fidelity audit — from a problem-statement rewrite
that drops clauses this repository's statement depends on (parity-optional, the
definition of "Unified", the HTML/CSS mandate framing, the Q1/Q2 and staffing
assumptions, and the concrete AI-friendliness criteria).

Two conclusions from that review are reflected in `executive-brief.md`:

- The direction survived an independently framed second evaluation. That
  convergence is stronger evidence than either run alone.
- Adopt **a versioned component contract plus conformance examples** as the
  stated unit of unification. It is more testable than "shared primitives."
