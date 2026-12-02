# Red Team Review: proposal-deepseek-v4-1-flash

## 1. Verdict

**Sound with changes — but only after the decisive rationale is tested and the behavior-layer staffing is proven.** The architecture (light-DOM CSS-first, controllers per primitive, thin adapters) is coherent and honestly argued, with unusual candor about assumptions. But the recommendation's stated *decisive reason* — Figma-to-code — rests on an unmeasured assumption (A1), the cost estimate hides the hardest work in a single line item, and the plan's critical path runs through a team that, by the proposal's own admission, may not exist. As written, this is a two-engineer-year bet on a pipeline nobody has measured.

## 2. Objections, ranked by severity

### O1 — The decisive rationale is speculation (serious, arguably fatal)

**Claim:** Figma-to-code is "the decisive reason," justifying Option 3 over Option 1.

**Evidence:** A1 ("a meaningful share of new UI will be generated within 12–18 months") is self-labeled *high sensitivity, load-bearing*, and unverified. §10 concedes the recommendation collapses if generation share is under ~20%.

**Impact if true:** ~100 engineer-weeks spent on an output contract nobody targets. The proposal itself calls Option 1's second-place finish "the honest cost of my recommendation" — i.e., the entire 0.25 rubric gap is carried by one speculative criterion.

**Resolution:** Measure generation share *before* committing to Option 3's scope. Phase 0 (metadata, layer contract, example runner) is cheap and model-agnostic; the expensive commitments (controllers, adapters) should be gated on the measurement, not parallel to it. The migration sketch front-loads foundation work as though the decision were already made.

### O2 — The behavior layer is the long pole, and nobody owns it (serious)

**Claim:** Controllers (34 ew across Q1–Q2) are the critical path; "build controllers before components."

**Evidence:** The proposal's own open questions: "Who owns the behavior layer — does that team exist?" Risk #1 rates its likelihood High. Mind-change #5 concedes Option 3 *fails* without a dedicated primitives team.

**Impact:** Everything else — adapters, pilots, example runner — is blocked or degraded. 34 ew is also almost certainly low: focus traps, dismiss layers, roving tabindex, and live-region announcers each carry years of screen-reader edge cases the proposal itself credits headless libraries with having solved. Building them in-house is the one cost the statement's Option 3 explicitly warns is "the hardest part to get right."

**Resolution:** Name the team and the measure of "done" for one controller before approving the Q1 scope. A 4-week spike building the disclosure controller to APG spec, audited, is the test.

### O3 — Cost totals never separate foundation from marginal work (serious)

**Claim:** ~124 ew, "fits with almost no slack" on 10 engineers × 2 quarters.

**Evidence:** The table mixes one-time foundation (tokens, CSS, controllers, adapters: ~99 ew) with per-component pilot work (~20 ew for 6–8 components) — roughly 2.5–3 ew per component *marginal*. That per-component number is implausibly low for components that must pass a11y audits in three consumption models, and it makes the estimate incomparable with any other proposal's MVP scope.

**Impact:** The ±30% band is a hope, not an estimate. If marginal cost is actually 6–8 ew per component (consistent with real design-system work), "something buildable by Q1" shrinks to the 3 MVP components with nothing left for breadth in Q2. Also smuggled: **A3 assumes ten engineers for two quarters** — the statement says no fixed budget or committed timeline exists; staffing is a decision this proposal quietly makes for the organization.

**Resolution:** Decompose into foundation vs. marginal cost, publish both, and re-derive the Q1 scope from whatever staffing is actually confirmed.

### O4 — The React adapter is underestimated by ~4× (serious)

**Claim:** Q1 React work is 4 ew for "a thin binding for the three pilots."

**Evidence:** The proposal's own Risk #3 lists SSR, controlled inputs, events, and refs as drift vectors with "Medium-high" likelihood and "High" impact — then budgets 4 ew. Controlled-input semantics alone (value/onChange reconciliation against an imperative controller) is a multi-week problem.

**Impact:** The React adapter is where the largest user base (PatternFly products) lives. Under-budgeting it means either the Q1 scope slips or the adapter ships thin, which is precisely the silent-fork failure mode Risk #1 warns about.

**Resolution:** Prototype the controlled text-field binding in week 1–2 of Phase 1, not Q2. Re-estimate from the prototype.

### O5 — Accessibility burden is shifted onto consumers (serious)

**Claim:** "No-JS interactivity" is dropped; hand-written-HTML users get "heavier consumer burden for accessibility wiring" (§8, Lost).

**Evidence:** In the raw-JS model, an author who skips `attach(primitive, element)` gets markup with no ARIA, no keyboard, no announcements — inert CSS with `data-ds-state` selectors that never match. WCAG 2.2 AA is a constraint "in all modes/contexts."

**Impact:** The system can be conformant in principle and non-conforment in its most AI-targeted consumption model — and agents generating HTML will routinely omit the JS init. This directly undermines the Figma-to-code story: generated markup without the controller is inaccessible markup.

**Resolution:** The auto-init custom-element path must be the *default* documented shape for interactive components, not an alternative. State what an agent is expected to generate for Tabs — markup alone, or markup plus script tag — and test it.

### O6 — Cascade-layer ordering is a coexistence cliff (minor-to-serious)

**Claim:** "Layers declared first" lets consumers slot PatternFly in without editing either library.

**Evidence:** `@layer` ordering is document-global and first-declaration-wins. PatternFly v6 already uses cascade layers; a mixed app where PF's stylesheets load before `ds` (or where the app declares its own layer order) silently reorders everything. The mitigation is a two-week spike (good) but the proposal treats layer coexistence as settled rather than tested.

**Impact:** The "additive, no collisions" migration story depends on load order across apps the system doesn't control — the same apps already running multiple PF majors.

**Resolution:** Run the collision spike against a real v5/v6 mixed app, not a representative stylesheet. Include a layer-order-tampering test.

### O7 — Smaller items (minor)

- **Token alias layer** (mapping PF names onto the new tokens) is budgeted at 3–4 ew but forces token-naming decisions the statement puts *out of scope*. This is a dependency on an undecided workstream.
- **Agent-readable docs** are the other half of AI-friendliness; 13 ew for "metadata docs + example runner" excludes prose documentation, and the docs platform is out of scope. The AI story has a hole where the docs should be.
- **A4 (headless libraries can't serve hand-written HTML) is unverified** yet disqualifies Option 4 — a ~50 ew decision resting on documented-but-untested capability. A one-week Zag binding spike is cheaper than the risk.
- **The rubric gap (3.75 vs 3.50) is within the noise of hand-assigned 1–5 scores.** The proposal admits the ranking flips on weighting; treat Options 1 and 3 as tied pending the O1 measurement.

## 3. The killer objection

**O1 + O2 combined:** the decisive reason is unmeasured, and the organization's ability to execute the hardest workstream is unconfirmed. If generation share is low *or* no primitives team exists, this proposal commits ~2.4 engineer-years to the wrong option — and it will be halfway through Phase 1 before either fact surfaces.

**Cheapest test:** four weeks. (a) Instrument one product team and one marketing team for a month: what fraction of merged UI changes trace to a generator or Figma export? (b) Build and audit one controller (disclosure) to APG spec with the proposed interface. Both answers arrive inside Phase 0's existing budget.

## 4. What the proposal gets right

- Resolving the three ambiguities (a/b/c in §1) *before* scoring is the correct order of operations.
- The leak-prevention design (layers + namespacing + state-gated selectors) is genuinely strong — making leakage structurally impossible rather than a review discipline is the best idea in the document.
- Honest assumption labeling, a real "what would change my mind" section with a named measurement, and explicit non-goals.
- Naming the mixed-PF-major coexistence mechanism concretely (prefixes + layer ordering + token aliases).
- The shadow-DOM escape hatch specifies its delivery mechanism (`adoptedStyleSheets` from the same source) — the failure the review checklist warns about is avoided.
- Placing Option 1 second rather than last is honest scoring, not hedging.

## 5. Cheapest de-risking experiment (four weeks)

1. **Week 1–2:** generation-share measurement across two teams (O1, A1).
2. **Week 1–2 in parallel:** collision spike — `ds` layers + `:where()` + namespacing against a real mixed PF v5/v6 product stylesheet, including deliberate layer-order tampering (O6, A2).
3. **Week 3–4:** disclosure controller built to the Appendix B interface, axe + manual screen-reader audit, wrapped in both the custom-element and raw-JS adapters (O2).
4. **Week 3–4 in parallel:** one-day Zag.js binding against hand-written markup for the top pattern (A4).

Total: ~6 engineer-weeks. If all four pass, Option 3 proceeds with evidence; if (1) fails, stop at Option 1 having spent Phase 0's budget on artifacts (metadata schema, example runner) that Option 1 still needs.
