# Decision: test the need for standalone component CSS before funding the foundation

**Use CSS-first (P5) as the pilot hypothesis; defer the architecture commitment.** The [only independent proposal](proposal-claude-opus-5-5.md) ranks it first because a Drupal template can keep semantic markup and a stylesheet for static and native controls, while React and web components share keyboard and focus logic for widgets. The [shadow-first steelman](steelman-shadow-dom-web-component-first-deepseek-v4-1-flash.md) identifies the price of that choice: a host can still break exposed markup and styles. Neither document measures how often consumers need markup control or how often it causes failures. Confidence in a final choice is low. There is one ranked submission, one advocacy brief and no red-team report.

**Cheapest next step.** Ask a Drupal owner and a console/plugin owner to show the templates they would actually migrate and the last mixed-version collision they had to fix. Count direct stylesheet dependencies and distinguish CSS collisions from runtime conflicts. If that evidence leaves the choice open, port one externally labelled field from those templates both ways on a page loading PF v5, PF v6 and RHDS. Record consumer edits, time including QA, and host overrides; check accessible name, help text, focus and form submission in the required browsers and with assistive technology. Check the six-month feature rule separately. One field can rule out a mechanism; it cannot certify the catalogue.

### Agreement and disagreement

| Question | Where the inputs agree | Where the decision turns |
|---|---|---|
| What is shared? | Both documents specify one token source, one home for behavior, documented customization hooks and runnable examples. This is overlap with advocacy, not independent reviewer consensus. | **Values:** P5 makes semantic markup, classes and a framework-free controller the contract; P4 makes the custom element the contract, with generated React wrappers, slots, parts and tokens. P5 preserves author control; P4 prioritizes isolation. |
| What is one experience? | Both seek consistent behavior across hosts. | P5 specifies matching keyboard, focus, announcements and visuals for the same configuration, allowing different inventories. Neither the steelman nor the [charter](../problem-statement.md) establishes working-group acceptance. |
| Who pays? | Both narrow standalone CSS: P5 excludes JS-dependent widgets; P4 replaces component CSS with elements plus token CSS and layout utilities. | **Facts:** direct CSS usage, rewrite effort and the frequency of collisions are unknown. **Values:** retaining template autonomy versus accepting conversion costs for enforceable internals. An agent productivity offset is unmeasured. |

### Scorecard and cost basis

Scores use the [charter weights](../problem-statement.md#evaluation-criteria), higher is better. The row assesses the submitted design on its author's evidence (§§2, 4–8); it is not an average across reviewers. Author confidence: medium overall, high on architecture, medium on cost. The steelman supplies no rubric scores or confidence rating.

| Proposal | Gate | Migration 20% | Maintenance 20% | AI 15% | Accessibility 15% | Browser 10% | First component 10% | Learning/reversibility 10% | Weighted /5 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Opus: P5 CSS-first | Claimed pass; unverified | 4 | 4 | 5 | 3 | 4 | 3 | 4 | **3.90** |

The score rests on retained CSS, shared controllers and one documented generator target; hand-authored accessibility and startup effort count against it. Next in the same author's ranking: light-DOM-first 3.60, PatternFly-next 3.55, bridges 3.50, headless 3.45, React-first 3.30, shadow-first 2.75, compiler 2.70. The gate requires coexistence, WCAG 2.2 AA and browser stability; delivery-model narrowing is a tradeoff, not disqualification.

**Engineer-weeks, not comparable bids.** P5 §7 allocates 23 to tokens/CSS/core/linter, 36 marginal (six simple concepts at 4 each, two complex at 6 each) and 23 to metadata, audit, coexistence, pilots and coordination: 82 for eight concepts, assuming 6–7 engineers. P4's steelman allocates 45 to component work and 58 to other work including base, wrappers, SSR and bridges. It lists 8–10 concepts in Q1 and 20–25 in Q2 without assigning the 45 to a definite count; marginal cost is unknown. Separately, P5 Appendix B estimates P4 **consumer** effort at roughly 110–450 weeks assuming 30 properties × 15 patterns × 0.25–1 week. This is a scenario, not observed demand or an MVP expense. P5 consumers' cost for changing JS widgets is likewise unmeasured.

### Objection ledger: what to carry into the pilot

No red-team objections were submitted. These challenges come from the proposal itself and the dissenting steelman.

| Surviving objection | Required response |
|---|---|
| P5 prefixes and cascade layers do not isolate light DOM from host selectors. P4 isolates internal CSS but does not resolve duplicate element registrations. | Exercise actual host styles and plugin load order; verify the loaded runtime implements the expected contract, not merely that registration succeeded. |
| A linter cannot establish usable focus or correct announcements; a shadow base class does not prove external labels reach internal controls. | Use the field test above. For a P5 widget, check the same behavior fixture in both adapters; explicitly mark tabs as component-only for behavior despite the MVP's “three models” shorthand. |
| Separate adapters can drift; shadow escape hatches can erode isolation. | Carry over the steelman's published parts and exception registry. Record every adapter-only fix or style that must leave a shadow root, alongside its consumer use case. |

### Facts that would reopen the ranking

1. **How many properties require standalone CSS, and at what conversion cost?** The proposal would reconsider P3/P4 below roughly ten direct non-React CSS consumers. Verify whether component adoption is feasible even for a small number of critical sites.
2. **Which failures dominate in real hosts?** If isolation removes observed collisions and the labelled-field and runtime checks pass, revisit P4. If markup must remain public or required cross-root relationships fail, retain P5/P3 for evaluation.
3. **How many priority concepts genuinely overlap?** Compare required behavior, not legacy component names. Below roughly 25% overlap the proposal would favor targeted bridges. These thresholds are the author's decision triggers, not measured cutoffs.
