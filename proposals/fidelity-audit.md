# Fidelity audit: `proposals/decision-memo.md`

Working set read: memo, `problem-statement.md`, `proposal-claude-opus-5-5.md`, `steelman-shadow-dom-web-component-first-deepseek-v4-1-flash.md`, `04-prompt-judge.md` (the memo's own prompt), `proposals/README.md`. No red team, peer review or other proposal exists in `proposals/`. The memo says so.

## 1. Verdict per dimension

| Dimension | Verdict | Reason |
|---|---|---|
| Arithmetic | Pass | All 8 weighted totals recompute exactly (Appendix A). The memo itself shows only the P5 row's criterion scores. |
| Cost reconciliation | Mostly pass | The 23 + 36 + 23 = 82 and 45 + 58 split reconcile. The memo does not state the steelman's total (103). The "Q2" count is given without saying whether it is cumulative. |
| Attribution | Fail | Several objections are attributed to "the proposal itself and the dissenting steelman" but appear in neither (F1–F4). |
| Label normalization | Mostly pass | P1–P6 and P7/P8 are used consistently. One shorthand departs from the canonical label (F8). |
| Citation support | Pass | The memo makes no browser-support or adoption claims of its own. Opus's external claims are not repeated. |
| Process claims | Fail | Several claims about independence and reviewers cannot be verified (F5). |
| Structure | Mostly pass | Missing: "What the dissenters got right." Score table has one row (F6). |
| Overstatement | Mostly pass | One mild case (F9). |

## 2. Findings

| ID | Finding | Document | Severity | Exact correction |
|---|---|---|---|---|
| F1 | Memo says the steelman "identifies the price of that choice: a host can still break exposed markup and styles." The steelman says the opposite: shadow DOM makes the contract "an invariant," and light-DOM access is "refused by design." Its only stated price is that Drupal "loses markup control… True for bespoke theming." | memo ¶1 | High | Attribute the host-breakage risk to Opus (§4 customization, §3 strongest argument against P5, App. B hoisting), not the steelman. Quote the steelman's own price: non-React hosts "pay for this" and lose bespoke markup control. |
| F2 | Ledger row 1 says P4 "does not resolve duplicate element registrations." Neither source says this about P4. Opus lists custom-element collisions as a risk for plugin surfaces generally (§5 risk 2), and the steelman does not mention registrations. Memo attributes the ledger to "the proposal itself and the dissenting steelman." | memo ledger | Medium | Re-attribute to Opus §5 as a risk for any custom-element path. Or label as the memo's inference. |
| F3 | Ledger row 2: "A linter cannot establish usable focus or correct announcements; a shadow base class does not prove external labels reach internal controls." No source says either. Opus §3 argues the linter checks "required ARIA/structure." The steelman claims `ElementInternals` and element references handle labeling. | memo ledger | Medium | Mark as the memo's own challenges, not "surviving objections" from the inputs. The memo also admits "no red-team objections were submitted," so the "surviving" label is inaccurate. |
| F4 | "Facts that would reopen" #2 ("If isolation removes observed collisions… revisit P4") is not an Opus trigger. Opus §10 gives four triggers: `referenceTarget` reaching Firefox/Safari plus 6 months, fewer than ~10 CSS-consuming properties, overlap below ~25%, and a Zag spike. Opus says it would keep the stylesheet contract even then. #1's addendum ("Verify whether component adoption is feasible…") is also not in Opus. Memo closes by calling all three "the author's decision triggers." | memo end | Medium | Mark #2 and the #1 addendum as memo-added. Add the two omitted Opus triggers (`referenceTarget`; Zag spike) or note they were omitted. |
| F5 | Unverifiable process claims: (a) "only independent proposal" and "independent reviewer consensus": the only evidence is Opus's self-label "Independent review" (header). (b) "not an average across reviewers": there is one author, so the phrase implies reviewers that do not exist. (c) "dissenting steelman": the steelman is advocacy and does not dissent from P5. (d) Opus labelled its own per-path "steelmen" (§2); these are not independent advocacy. | memo ¶1, ¶ agreement table, scorecard | Medium | Replace with "the sole proposal." Drop "reviewers" and "dissenting." Artifacts that would verify independence: a run log with prompts, timestamps and context isolation per `proposals/README.md`. |
| F6 | Prompt requires a score table with "proposals as rows." Memo shows one row; P1–P4 and P6–P8 have only totals. Prompt also requires "What the dissenters got right" and a separate agreement map and disagreement map. Memo merges the maps into one table and has no dissenters section. The memo is also longer than "one page." | memo | Medium | Add per-criterion scores for the other seven paths from Opus §2 (all available). Add the missing section or state that no dissenter input exists. |
| F7 | Scores in the table are Opus's own, but the memo's lead-in ("Scores use the charter weights… The row assesses the submitted design") does not say the numbers are copied from Opus §2. The judge prompt asks the judge to score. | memo scorecard | Low | State "criterion scores are Opus's, unchanged." Say whether the memo re-scored. |
| F8 | "tabs as component-only for behavior despite the MVP's 'three models' shorthand" is accurate to Opus §7 versus §8. The memo does not flag that this is an internal inconsistency in the source. The memo also cites "P5 consumers' cost… unmeasured" without noting Opus §8 asserts "Consumers do not absorb it." | memo ledger, cost | Low | Quote Opus §8 and note the conflict. |
| F9 | "One field can rule out a mechanism" is conditional in the memo and acceptable. The sentence "Neither document measures how often consumers need markup control" is true. However, "Confidence in a final choice is low" differs from Opus's "medium" without saying the memo, not the author, assigns it. | memo ¶1 | Low | Mark as the memo's confidence, distinct from Opus's. |
| F10 | Steelman cost total (103) is never stated. Memo gives 45 + 58 only. The steelman's Q1/Q2 component counts (8–10; 20–25) are paired with Opus's "about 25 concepts total" (Q2–Q3) without noting the steelman's own baseline of "~60 consolidated components." | memo cost | Low | Add the total 8 + 12 + 45 + 7 + 7 + 5 + 10 + 9 = 103 with attribution. Note the differing concept baselines (~60 versus ~25). |

## 3. Cost reconciliation notes

- P5 (Opus §7): 6 + 5 + 8 + 4 = 23 for tokens, CSS, core and linter. Components 36. Remainder 6 + 4 + 3 + 4 + 6 = 23. The total is 82, matching the memo. Attributed correctly to Opus §7, with the 6–7 engineers assumption.
- Steelman: 8 + 12 + 45 + 7 + 7 + 5 + 10 + 9 = 103, so 103 − 45 = 58 as the memo says. The memo correctly declines to compare it with 82 (different MVP scopes).
- The 110–450 range is correctly attributed to Opus App. B as a consumer-side scenario. It is not re-summed with the MVP figures.

## Appendix A: Arithmetic

Weights: Migration 0.20, Maintenance 0.20, AI 0.15, A11y 0.15, Browser 0.10, Time 0.10, Learn 0.10. The weights sum to 1.00.

| Path | Terms | Total | Memo/Opus total | Match |
|---|---|---|---|---|
| P1 | 1.00 + 0.40 + 0.30 + 0.30 + 0.50 + 0.50 + 0.50 | 3.50 | 3.50 | Yes |
| P2 | 0.60 + 0.60 + 0.45 + 0.45 + 0.50 + 0.40 + 0.30 | 3.30 | 3.30 | Yes |
| P3 | 0.80 + 0.60 + 0.60 + 0.60 + 0.40 + 0.30 + 0.30 | 3.60 | 3.60 | Yes |
| P4 | 0.40 + 0.60 + 0.45 + 0.30 + 0.30 + 0.40 + 0.30 | 2.75 | 2.75 | Yes |
| P5 | 0.80 + 0.80 + 0.75 + 0.45 + 0.40 + 0.30 + 0.40 | 3.90 | 3.90 | Yes |
| P6 | 0.80 + 0.60 + 0.45 + 0.60 + 0.40 + 0.30 + 0.30 | 3.45 | 3.45 | Yes |
| P7 | 0.60 + 0.60 + 0.60 + 0.45 + 0.50 + 0.40 + 0.40 | 3.55 | 3.55 | Yes |
| P8 | 0.60 + 0.40 + 0.45 + 0.45 + 0.40 + 0.20 + 0.20 | 2.70 | 2.70 | Yes |

The corrected ranking equals the stated ranking: P5 3.90, P3 3.60, P7 3.55, P1 3.50, P6 3.45, P2 3.30, P4 2.75, P8 2.70. The memo's list is in the same order. App. B: 30 × 15 × 0.25 = 112.5 and 30 × 15 × 1 = 450, so "≈110–450" holds.

## Appendix B: Label normalization

Canonical mapping (problem statement; P7/P8 per Opus §2):

| Label | Meaning |
|---|---|
| P1 | Tokens and targeted bridges |
| P2 | React-first shared behavior core |
| P3 | Light-DOM web-component-first |
| P4 | Shadow-DOM web-component-first |
| P5 | CSS-first shared foundation |
| P6 | External headless foundation |
| P7 | PatternFly-next as the spine (added by Opus) |
| P8 | Single-source compiler (added by Opus) |

Deviations:
- The memo never prints "P7" or "P8"; it uses "PatternFly-next" and "compiler" and never links them to the labels. Low. Readers cannot tell these are additions by Opus, not charter paths.
- "P5/P3" and "P3/P4" pairings in "Facts that would reopen" match Opus §10 ("P3 or P4 move up"). No mislabel found.
- The steelman file carries no option number. The memo's assignment of it to P4 is correct by title and content.

## What the audit cannot verify

- Any red team, peer review, or second proposal (none in the working set). The memo's "no red-team report" is consistent with the directory listing.
- Whether Opus's proposal was written without seeing other outputs; whether steelman and proposal runs were isolated.
- External browser claims in Opus (Chrome 152 `referenceTarget`, Firefox 146/147/151 dates, Baseline status). The memo does not rely on them, and no sources were fetched.
- The scorecard `06-scorecard.md` was not compared.
