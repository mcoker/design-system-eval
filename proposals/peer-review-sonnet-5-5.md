# Peer Review of Anonymized Proposals

Four proposals read (call them P1–P4 in file order: gpt-sol, glm, deepseek, opus filenames ignored). All converge on a "shared CSS + behavior foundation, native renderers, keep HTML/CSS narrowed" answer. That convergence is the main thing to distrust.

## 1. Shared assumptions

1. **Behavior can be written once, framework-neutrally, and reused across React, Lit and vanilla.** Every proposal asserts it. None cites a precedent that did it for ARIA-heavy composites with React reconciliation, SSR hydration and Lit lifecycle. Only P4 and P1 name the conflict, and neither proves it. This is the load-bearing claim.
2. **Duplicate behavior is where the maintenance cost lives.** No one measured defect history, a11y bug overlap between RHDS and PatternFly, or how many components share behavior. P1 flags it as an open question; the others price it as fact.
3. **Engineer-week estimates are credible.** Ranges (42–76 for the MVP, ~124 in one case) come from no baseline, and none uses either team's velocity. Nearly identical totals reflect shared anchoring, not evidence.
4. **A new prefixed, namespaced CSS system coexists safely with PatternFly v5/v6 and RHDS.** Prefixing is treated as sufficient. Nobody examined PatternFly global resets, `:root` variable collisions, load order, or tenant apps injecting CSS.
5. **Teams will adopt a new system voluntarily** and that product teams want a third vocabulary beside two supported ones. No adoption incentive, deprecation lever or demand evidence is offered.
6. **Browser-gate facts "from memory."** Several proposals mark them unverified; all still build on them. Baseline is conflated with the stated 6-months-in-all-four-engines rule in at least one.
7. **Scoring is comparable.** Scores are self-assigned, and the added options are scored by the author who favors the winner. Option 1's score is consistently 3.3–3.5, near the winner; the margins (0.25–0.8) are inside any scoring noise, yet recommendations are stated with medium-high or high confidence.
8. **Agents/generators actually benefit from light-DOM semantic HTML.** Asserted, never tested. No one proposes a pilot measuring generate-run-verify success.

## 2. Blind spots

- **Who owns the behavior layer.** A new cross-team platform team is implied; org structure, on-call, review authority and the RHDS/PatternFly team merger are barely addressed (only one proposal asks).
- **Sunset economics.** Supporting RHDS, PatternFly and the new system concurrently is a *third* codebase's cost. The "maintenance reduction" case ignores the transition period where costs rise.
- **Real consumer constraints:** CSP, SSR frameworks, Next/Remix usage, micro-frontend module federation, and design-token delivery to non-web surfaces.
- **Figma-to-code realism.** The "output contract" is treated as a doc deliverable; handling of designs that don't map to existing components, and how designers keep Figma in sync, is skipped.
- **Accessibility verification.** WCAG 2.2 AA is promised through "audit once", but nobody budgets screen reader/AT matrix testing, high-contrast/forced-colors modes, or focus-appearance and target-size criteria specific to 2.2.
- **Light DOM web components' real downsides:** no slots, composition via manual projection, style leakage in, and need for `<slot>` polyfilling. Two proposals lean on it without cost.
- **Documentation and agent metadata** is largely hand-waved: formats (Custom Elements Manifest, JSON schema), freshness, versioning.
- **Dialog/overlay/portal behavior across shadow roots** and cross-root ARIA is covered by one proposal only.
- **Performance and bundle weight** are explicitly not analyzed.
- **Who the HTML/CSS consumers actually are** — no proposal has data.

## 3. Strongest idea from each

- **P1 (external-kernel/ownership boundary, measurable decision thresholds):** a falsifiable threshold ("≥25% lower kernel-plus-adapter effort", "adapters >50% of effort kills the direction") and a Phase 0 boundary proof inside a real mixed-version shell. Survives because it turns the central assumption into a gated experiment.
- **P2 (behavioral contract per family, machine-readable, with contract tests run against every adapter):** one artifact generates docs, metadata and conformance tests, directly attacking silent forking.
- **P3 (state-gated selectors + measure generation share first):** styles keyed to attributes only the controller emits make leakage structural; and "if <20% of new UI is generated, the Figma rationale collapses" ties the decision to evidence.
- **P4 (render templates separately; unify CSS, behavior, anatomy contract; machine/bind split):** admits templates are rendering and may be duplicated, keeps React rendering ARIA declaratively, and correctly notes unlayered styles beat layered PatternFly styles.

## 4. Weakest reasoning

- **"Light DOM custom elements satisfy the web-component model"** (P2, P3). The inference quietly redefines the model; RHDS's 48 shadow components are an asset being discarded, and slots, encapsulation and host-CSS immunity are lost. Treated as interpretation, then used as the linchpin.
- **"Thin adapters"** (P2, P3). Thinness is asserted from the architecture diagram, not demonstrated. Where adapters bind state, focus effects and lifecycle in three runtimes, they are not thin; P1 and P4 are more honest.
- **Winning by weighting a tiebreaker the rubric under-weights** (P3). Arguing the rubric understates a criterion, then ranking by it, is circular; also the ~100 extra engineer-weeks are paid for a speculative generation share.
- **Cost comparison across options** (P1 sensitivity table, P4 relative multipliers). Option 2 estimated at 0.8× or 48–76 weeks without decomposed basis; relative costs are inconsistent between proposals by a factor of two.
- **Rejecting external kernels** on "React-centric / fights hand-written HTML" (P2, P3) while naming Zag, which is framework-agnostic. A straw option; P1 steelmans it better.
- **Dismissing option 1 as failing a "gate"** (P1, P4) by reading the definition of "unified" as gating. Plausible, but it is the evaluator's text, and option 1's scores still sit ahead or near-tied; treating it as ineligible removes the honest null hypothesis.
- **Prefix = coexistence** (all), see shared assumption 4.

## 5. The question nobody asked

**"What fraction of current duplicated cost is actually behavior that is the same between RHDS and PatternFly, and would those teams jointly own a primitive layer?"** If a one-week audit of the ~48/90 components finds few genuinely identical behaviors, or no team willing to own the layer, the whole family of recommendations loses its economic case and "tokens plus shared CSS/docs/metadata, separate components" wins. Answering this precedes any architecture choice.

## 6. Suggested synthesis

**Keep**
- Shared foundation, separate components; unify tokens, CSS and behavior primitives, not per-component names (all).
- Native-first behavior (`dialog`, `popover`, `inert`) with a pure machine + optional DOM binding split (P4).
- Machine-readable anatomy/behavior contract as source of docs, metadata, Figma target and conformance tests (P2, P4).
- State-attribute-gated, per-family CSS with namespacing and unlayered/low-specificity component CSS (P3, P4).
- HTML/CSS kept, narrowed: guaranteed for static and native or published-primitive behavior; interactive widgets labeled (P4, P2).
- Decision thresholds and a Phase 0 boundary proof in a real mixed-version shell (P1).

**Drop**
- Light-DOM-only as the web-component answer, unless consumers confirm shadow DOM is not needed; keep shadow for marketing, as an explicit choice.
- "Thin adapter" language and identical-looking effort totals presented as confidence.
- Any claim of Option 1 ineligibility; keep it as the baseline against which Phase 0 must beat.
- Remembered browser data; replace with verified dates per feature.

**Test (before committing, ~4–6 weeks)**
1. Audit behavior overlap and defect history across RHDS/PatternFly.
2. Build disclosure, dialog and tabs once as machine+bind and consume in React 18/19 (SSR+hydration), Lit and plain HTML; record adapter size and bugs.
3. Coexistence harness with real PatternFly v5, v6 and RHDS pages, including resets and `:root` variables.
4. An agent task study: generate/run/verify from Figma-derived prompts against HTML vs. custom element vs. React docs.
5. Evaluate Zag/React Aria-style kernels against the same three primitives.
6. Confirm staffing and named ownership of the behavior layer.
