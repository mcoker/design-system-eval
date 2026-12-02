# Architecture Evaluation — Decision Memo (Cross-Check)

*Judge: Gemini 4 Neon (cross-check). Date: 2026-12-01.*  
*Inputs present in `proposals/`: 1 proposal (`proposal-claude-opus-5-5.md`), 0 red-team critiques (`redteam-*.md`), 0 steelman essays (`steelman-*.md`). Shared input: `problem-statement.md`.*

---

## 1. Decision Memo

### Recommendation
**Do not commit to an architecture yet.** Treat **Path 5 (CSS-first shared foundation)**—as specified in `proposal-claude-opus-5-5.md`—as the **sole current candidate**, not an approved direction, and run two cheap, time-boxed steps in parallel before committing ~82 engineer-weeks:

1. **Complete the missing evaluation inputs (hours–1 day):** Collect at least 2–3 additional independent proposals against the current `problem-statement.md`, cross-model red-team critiques (especially against P5), and steelmans for the top unrepresented alternatives (P3 Light-DOM WC-first, P4 Shadow-DOM WC-first, and P1 Tokens + targeted bridges).
2. **Run a 1–2 week empirical validation gate (~2–4 engineer-weeks):**
   - **Inventory (2–3 days, zero code):** Measure (a) how many non-React/Drupal properties directly consume PatternFly CSS and whether they hand-roll JS widgets, and (b) actual concept overlap across the ~48 RHDS and ~90 PatternFly components, while getting working-group sign-off on the definition of "one experience."
   - **Coexistence & contract spike (1 week, 1–2 engineers):** Build two components—one static (`card`) and one JS-behavior / inward-ARIA (`tabs` or `text field`)—under P5's `@layer ds` + `@scope` + shared stylesheet + plain-TS controller design (testing Zag.js in parallel as a controller backend), and mount them inside a hostile page loading unlayered PF v5, PF v6, RHDS, and a Drupal-like reset stylesheet.

### Why
The evidence currently in `proposals/` cannot support a commitment decision:

- **Single-source evidence base (N=1, zero adversarial review):** Only one proposal exists (`proposal-claude-opus-5-5.md`), with zero competing proposals, zero red-team critiques, and zero steelman essays. There is no independent convergence signal and no adversarial stress test.
- **Narrow internal margin even on the author's own rubric:** On `claude-opus-5-5`'s own scorecard, P5 (3.90) leads P3 (3.60) by only **0.30 weighted points**, and six of eight paths (P1–P3, P5–P7) cluster within a 0.60-point band (3.30–3.90).
- **Evidence-adjusted score and technical gaps:** Scored strictly on provided evidence, `proposal-claude-opus-5-5.md` earns **3.25 / 5.00** (conditional gate pass). Its architecture is coherent and well-cited on cross-root ARIA (`referenceTarget` in Chrome 152 only), but it rests on unmeasured empirical assumptions (non-React consumer count, 40–50% overlap, 6–7 engineers available), omits consumer integration cost for its own narrowed JS-widget CSS policy, leaves three referenced platform features unverified (Popover API, `:state()`, scoped custom element registries), and contains two concrete technical tensions (unlayered host/PF element selectors overriding `@layer ds` in light DOM/React; `:state()` conflicting with its "no `:host`/tag selectors in the shared stylesheet" rule).

### Confidence
- **Confidence in recommending "hold and validate": High.** The input set is structurally incomplete (1 proposal, 0 red teams) and key threshold facts are unmeasured.
- **Confidence in P5 as the ultimate winner: Low–Medium (provisional).** The single author's case for P5 is plausible, especially on cross-root ARIA and semantic-HTML AI targeting, but uncorroborated and untested against competing proposals or a coexistence spike.

### Conditions to Revisit / Commit
Commit to **Path 5** once all four hold: (1) independent proposals and red teams do not surface an unmitigated flaw, (2) non-React direct PF CSS consumption exceeds ~10 properties and RHDS/PF concept overlap exceeds ~25%, (3) the coexistence spike confirms `@layer ds` + `@scope` survives unlayered PF v5/v6 and host resets without excessive reset boilerplate or stylesheet duplication, and (4) the working group accepts "same tokens + same behavior per concept, not same inventory" as "one experience."  
**Pivot instead** to **P1** if overlap is <~25%; to **P3 or P4** if direct non-React PF CSS consumption is <~10 properties (and toward P4 specifically once `referenceTarget` clears the six-month cross-browser rule); or fold **P6 (Zag.js)** into P5's behavior core if the spike shows clean Lit + React integration.

---

## 2. Agreement Map

**Status: No independent multi-reviewer agreement exists yet.** Because `proposals/` contains only one proposal (`proposal-claude-opus-5-5.md`), there is zero cross-reviewer convergence signal.

To keep proposed claims distinct from settled facts, the table below separates what is **given by the problem statement** from what is **proposed by the single reviewer (uncorroborated)**:

| Topic | Source | Status |
| --- | --- | --- |
| Scope constraints (~48 RHDS Lit/shadow-DOM components, ~90 PF React/CSS components, PF v5+v6 coexistence, WCAG 2.2 AA, 6-month cross-browser rule, prune-not-port, 7 AI criteria) | `problem-statement.md` | **Shared input (given)** |
| Recommended path: P5 (CSS-first shared foundation) with narrowed CSS-only guarantee (static + native interactive only; WCs for JS widgets) | `proposal-claude-opus-5-5.md` only | **Proposed (N=1, uncorroborated)** |
| Unit of unification: per-component markup-and-class CSS contract + plain-TS behavior controllers + thin WC/React adapters | `proposal-claude-opus-5-5.md` only | **Proposed (N=1, uncorroborated)** |
| "One experience" = same tokens, same keyboard/focus/announcement model, same visual output per config (not identical inventory across marketing and product) | `proposal-claude-opus-5-5.md` only | **Proposed (N=1, unsettled in problem statement)** |
| Hybrid WC rendering: shadow DOM (~70–75%) where ARIA is internal/outward; light DOM (~25–30%) where inward ARIA or native form participation is required | `proposal-claude-opus-5-5.md` only | **Proposed (N=1, uncorroborated)** |
| External browser checks (`@scope` Baseline 2025-12-09; reflected ARIA Baseline 2025-04-04; style queries Firefox 151 2026-05-19; `referenceTarget` Chrome 152 only; anchor positioning "limited") | `proposal-claude-opus-5-5.md` (cited primary sources) | **Cited by 1 reviewer (unverified by a second reviewer)** |

---

## 3. Disagreement Map

**Status: No inter-reviewer disagreements exist yet** because no second proposal, red team, or steelman is present in `proposals/`.

However, the inputs expose **four substantive fault lines**—separating fact-driven splits from value-driven splits—where additional reviewers or empirical data are most likely to diverge from `proposal-claude-opus-5-5.md`:

| Fault line | Type | Current position (`claude-opus-5-5`) | Competing position (from `problem-statement.md` / other candidate paths) |
| --- | --- | --- | --- |
| **Non-React CSS consumer footprint & migration cost** | **Fact** | Assumes 30 non-React properties × 15 patterns → Path 4 shifts ≈110–450 ew onto consumers; keeping CSS for static/native components avoids this. | Unknown actual count. If <~10 properties directly consume PF CSS (or if agent helpers cut migration cost materially), standalone CSS loses much of its justification and P3/P4 rise. |
| **RHDS / PatternFly concept overlap** | **Fact** | Assumes 40–50% overlap; justifies ~23–32 ew foundation + consolidated contracts. | Unknown actual overlap. If real overlap is <~25%, consolidation yields limited maintenance savings and P1 (tokens + bridges) dominates. |
| **Marketing vs. product divergence & "one experience"** | **Value (and product policy)** | Assumes one normative contract per concept across marketing and product (same behavior/tokens, optional regions); inventory may differ only when a concept has no consumer on the other surface. | Problem statement explicitly flags this as *"an assumption under test, not a settled rule."* Product and marketing teams may legitimately want diverging component contracts or inventories. |
| **Encapsulation vs. standalone CSS & agent target** | **Value** | Prioritizes semantic HTML + classes + tokens as the primary AI/Figma target and non-React CSS continuity, accepting weaker a11y enforcement in CSS-only mode and a 25–30% light-DOM WC split. | P4 prioritizes hard encapsulation (no host style leakage, restricted slots/`::part`/custom properties, no unguarded CSS-only markup) and accepts consumer template migration plus 3–6 light-DOM hoisting escape hatches. |
| **Build-vs-buy behavior core & adapter count** | **Value / Fact** | Prefers bespoke plain-TS controllers over external headless libraries (P6) to avoid upstream churn, and 3 thin surfaces over a single-DOM-model WC core (P3) or compiler (P8). | P6 argues state machines for combobox/menu/tabs are too error-prone to hand-roll; P3 argues light-DOM WCs avoid maintaining a separate React renderer and shadow/light split. |

---

## 4. Score Table

### 4a. Proposal Extraction & Cost Decomposition

Because `04-prompt-judge.md` requires separating one-time foundation work from marginal per-component work before comparing costs, `proposal-claude-opus-5-5.md`'s 82 engineer-week MVP (8 components × 3 delivery models: `button`, `card`, `alert`, `label/badge`, `text field` [light DOM], `disclosure/accordion` [`<details>`], `dialog` [`<dialog>`], `tabs` [controller]) decomposes as follows:

| Proposal | Rec. | Unit of unification | Author confidence | One-time foundation (ew) | Marginal component build (ew) | Verification, pilot & lead (ew) | Stated total (ew) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `proposal-claude-opus-5-5.md` | **P5** (CSS-first shared foundation) | Tokens + per-component CSS markup/class contract + plain-TS behavior controllers; thin WC & React adapters | Medium (high on architecture, medium on cost) | **23 ew** core (tokens 6 + CSS arch 5 + behavior core 8 + linter 4); **26–32 ew** incl. coexistence harness (3) & AI pipeline/artifacts (6) *(§3 cites ≈20 ew)* | **36 ew** (6 simple × 4 ew + 2 complex × 6 ew; avg **4.5 ew/component** across 3 models) | **14 ew** (AT audit 4 + pilot support 4 + tech lead/liaison 6) | **82 ew** (≈6–7 eng × 1 quarter) |

*Note on comparability:* No other proposals exist in `proposals/`, and `proposal-claude-opus-5-5.md` does not provide decomposed cost estimates for P1–P4 or P6–P8 (other than its consumer-cost formula for P4). Cost comparisons across paths are therefore not yet possible.

### 4b. Judge Score Table (Evidence-Based, Proposals as Rows)

Rubric weights from `problem-statement.md`: Migration 20%, Maintenance 20%, AI 15%, A11y 15%, Browser 10%, Time-to-first 10%, Learning/reversibility 10%. Scale 1–5 (5 = best evidenced fit / lowest risk or cost).

| Proposal | Gate | Migration (20%) | Maintenance (20%) | AI (15%) | A11y (15%) | Browser (10%) | Time (10%) | Learning (10%) | **Weighted Total** | Author Self-Score |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `proposal-claude-opus-5-5.md` (P5) | **Conditional Pass** | 3 (0.60) | 3 (0.60) | 4 (0.60) | 3 (0.45) | 4 (0.40) | 3 (0.30) | 3 (0.30) | **3.25 / 5.00** | 3.90 / 5.00 |
| *(Other proposals)* | *Missing* | — | — | — | — | — | — | — | *None in `proposals/`* | — |

**Scoring rationale (strictly from evidence in `proposal-claude-opus-5-5.md`):**
- **Gate — Conditional Pass:** Addresses coexistence, WCAG 2.2 AA, and the 6-month browser rule with primary citations, but relies on three explicitly unverified platform features (Popover API, `:state()`, scoped custom element registries) and contains an inaccurate CSS cascade-layer coexistence claim (see §5).
- **Migration (3 vs. author's 4):** Preserves CSS for static/native components and adds opt-in token bridges, but leaves non-React consumer counts uninventoried, omits consumer integration cost for narrowed JS-widget HTML/Drupal users, does not price unlayered-CSS reset friction, and leaves future multi-major WC coexistence unsolved.
- **Maintenance (3 vs. author's 4):** Single CSS contract + single TS behavior core is structurally sound, but still maintains 3 surfaces (CSS, React, and a shadow/light-DOM split WC layer) plus `*.wc.css` and a custom linter; §4 contains a `:state()` vs. no-`:host` stylesheet tension; 40–50% overlap is unverified.
- **AI-friendliness (4 vs. author's 5):** Directly hits the semantic-HTML + tokens Figma-to-code target and budgets CEM/prop JSON/DTCG/runnable CDN examples, but omits one of the seven required criteria (*graceful degradation on unknown attributes/props*) and does not test agent error rates across its multi-mode (CSS vs. shadow WC vs. light WC vs. React) routing rules.
- **Accessibility risk (3, matches author):** Strong primary-source cross-root ARIA analysis (`referenceTarget` Chrome 152 only) and single-source controllers + AT audit, balanced by hand-authored HTML risk in CSS-only mode and underspecified light-DOM WC mechanics.
- **Browser-support risk (4, matches author):** Best-evidenced dimension (primary sources for `@scope`, reflected ARIA, style queries, anchor positioning, `referenceTarget`), held from 5 by three explicitly unverified features and a minor scoring inconsistency against P4 on container style queries (cited 2026-05-19, which passed the 6-month mark on 2026-11-19).
- **Time to first component (3, matches author):** Transparent 82-ew breakdown, but carries a 6-week / 23+ ew up-front foundation gate, high sensitivity to an assumed 6–7 engineer allocation, and a minor calendar discrepancy (Dec–Mar = 4 months in §6 vs. "one quarter" in §7 and "≈20 ew" foundation in §3 vs. 23–32 ew in §7).
- **Learning & reversibility (3 vs. author's 4):** Plain CSS/TS avoids framework lock-in and makes swapping controllers (e.g., to Zag.js) reversible, but both RHDS and PatternFly teams face non-trivial retraining, and a public HTML/class contract is difficult to change once adopted across non-React hosts.

*Context on the author's internal per-path ranking:* All eight weighted sums in `proposal-claude-opus-5-5.md` §2 verify arithmetically: **P5 (3.90)**, P3 (3.60), P7 (3.55), P1 (3.50), P6 (3.45), P2 (3.30), P4 (2.75), P8 (2.70). However, several cells for P6–P8 lack rationales, and per-path delivery/customization mechanics requested by `problem-statement.md` are only fully worked out for P5.

---

## 5. Objection Ledger

**Red-team status: Zero `redteam-*.md` files exist in `proposals/`.** No independent adversarial critique has been conducted yet.

The ledger below therefore combines (a) objections the author explicitly acknowledged and (b) concrete technical and evidentiary objections surfaced by auditing `proposal-claude-opus-5-5.md` against `problem-statement.md`. Every surviving item must be addressed in the spike or plan before committing to P5:

| # | Objection | Source | Severity | How the plan / spike must address it |
| --- | --- | --- | --- | --- |
| 1 | **Unlayered PF/host element selectors override `@layer ds` in light DOM & React.** §6 claims unlayered PF CSS can only win for *inherited* properties. In CSS Cascade Layers, *any* unlayered rule (e.g., PF v5/v6 or Drupal `button`, `h3`, `input`, or `*` rules) beats `@layer ds` regardless of specificity, affecting HTML, React, and light-DOM WC consumers. | Judge audit of §6 | **High** | Test in the coexistence spike against real PF v5, PF v6, and Drupal stylesheets. Either move component declarations out of `@layer` (or use `all: revert-layer` / explicit property resets on component roots) and measure bundle/specificity impact. |
| 2 | **Internal CSS contract contradiction (`:state()` vs. single shared stylesheet).** §4 mandates one identical stylesheet per component with *no `:host` or tag selectors* adopted into shadow DOM, yet also specifies `:state()` for WC JS states. `:state()` targets the host, so it cannot live in a `:host`-free shared file without duplicating state selectors in `*.wc.css` or unifying on internal attributes (`data-ds-ctl` / `data-state`). | Judge audit of §4 | **Medium–High** | Resolve in the 2-component spike: choose one state-hook mechanism that works identically in light DOM, React, and shadow DOM without duplicating state CSS. |
| 3 | **Unspecified light-DOM WC customization & composition contract (~25–30% of concepts).** §4 guarantees named slots and allowlists `::part`, neither of which works in light DOM. It is unstated how `ds-text-field` and other light-DOM WCs project children, defend against host styles, or expose an equivalent customization API. | Judge audit of §4 & §7 | **High** | Prototype `ds-text-field` (light DOM) in the spike; publish the explicit light-DOM composition/customization rules and verify whether host CSS leaks break it. |
| 4 | **Multi-major WC coexistence in plugin surfaces is unsolved.** §5 rates custom-element collisions High likelihood and relies on a define-if-absent guard plus unverified scoped custom element registries. Define-if-absent silently forces a second plugin running a different major version of the new system onto the first plugin's implementation. | Author (§5) + Judge audit | **High** | Verify scoped custom element registries' shipping status across all 4 browsers; if not Baseline+6 months, specify a concrete versioning strategy (e.g., major-versioned tag prefix or mandatory host-shell single-version contract) and confirm plugin hosts can enforce it. |
| 5 | **CSS-only consumers can hand-author inaccessible HTML.** Narrowing CSS-only to static/native components removes JS widgets, but consumers can still omit required semantics/ARIA; the 4-ew contract linter is only effective if adopted in consumer CI. | Author (§3, §8) | **Medium** | Clarify enforcement boundary in the charter (e.g., WCAG guarantee applies to validated contract markup or component wrappers), ship linter as an easy CI/editor plugin, and document native `<details>`/`<dialog>` accessibility gaps if any. |
| 6 | **Unpriced consumer cost for narrowed JS widgets in Drupal/HTML.** §8 claims consumers do not absorb the cost of dropping CSS-only JS widgets because they can use WCs, but does not estimate asset loading, CMS template changes, or SSR/FOUC impact for Drupal/marketing pages. | Judge audit of §8 & §9 | **Medium** | Include Drupal/CMS integration effort and marketing SSR requirements in the 2–3 day consumer inventory before finalizing the styles-narrowing rule. |
| 7 | **Unverified platform dependencies & missing AI criterion.** Popover API, `:state()`, and scoped registries are explicitly unverified in Appendix A; graceful degradation for unknown attributes/props is omitted. | Judge audit of §7 & App. A | **Low–Medium** | Verify Baseline+6-month dates for Popover, `:state()`, `<dialog>`, `<details>`, `adoptedStyleSheets`, and scoped registries against primary browser release tables; add unknown-attribute/prop behavior to the contract spec. |

---

## 6. What the Dissenters Got Right

**Status: No dissenting proposals, red teams, or steelman files exist in `proposals/` yet.**

Drawing strictly from the competing positions defined in `problem-statement.md` and the steelmans/sensitivity thresholds conceded inside `proposal-claude-opus-5-5.md` (§2, §10), four concrete elements should be carried forward regardless of which path ultimately wins:

1. **From P1 (Tokens + targeted bridges):** Do not fund a unified component architecture unless empirical concept overlap exceeds ~25% and justifies the ongoing foundation cost. Shipping the shared token source + PF v5/v6/RHDS bridge outputs first (Phase 0) is a no-regret deliverable valuable under *every* path.
2. **From P4 (Shadow-DOM WC-first):** Keep the customization surface deliberately narrow and governed (documented custom properties, slots, allowlisted `::part`s, formal request process—never ad-hoc internal selectors), and track `referenceTarget` cross-browser shipping so shadow-DOM coverage can expand safely once the 6-month rule is met.
3. **From P6 (External headless foundation):** Test an external state-machine core (e.g., Zag.js) behind an internal adapter contract during the spike before committing engineering weeks to writing and maintaining bespoke keyboard/focus/combobox controllers from scratch.
4. **From P3 (Light-DOM WC-first):** Require concrete proof that maintaining two native component renderers (WC + React) plus a hybrid shadow/light-DOM split beats a simpler light-DOM-only WC core once React 19 custom-element support and real non-React host constraints are measured.

---

## 7. Open Questions

Resolve these **three decisive factual questions** (plus the unverified browser-feature check) before committing to an architecture:

1. **How many non-React properties directly consume PatternFly CSS, how many template patterns do they maintain, and how many involve JS-dependent widgets (plus what are marketing's SSR requirements)?**
   - *Why it decides the architecture:* If direct non-React PF CSS consumption is <~10 properties, standalone CSS loses much of its migration-cost advantage and **P3 or P4** become substantially more competitive. If Drupal/marketing properties heavily depend on SSR without JS hydration, shadow-DOM WC delivery without Declarative Shadow DOM (explicitly out of scope in P5's MVP) becomes a blocker.
2. **What is the actual concept overlap between the ~48 RHDS and ~90 PatternFly components, and will the working group ratify "same tokens + same behavior per concept, not same inventory" as the definition of "one experience"?**
   - *Why it decides the architecture:* If true overlap is <~25%, a shared component foundation buys little over **P1 (tokens + targeted bridges)**. Conversely, if marketing and product legitimately require divergent component contracts, "one normative contract per concept" fails by policy rather than engineering.
3. **Does a `@layer ds` + `@scope` shared stylesheet survive unlayered PatternFly v5, PatternFly v6, and Drupal host stylesheets in light DOM/React without stylesheet duplication, and how do plugin hosts isolate or share custom-element runtimes across versions?**
   - *Why it decides the architecture:* If unlayered host/PF element selectors break `@layer ds` in light DOM and require heavy resets or forked WC/light-DOM CSS, P5's core "one stylesheet" premise erodes toward either P4 (shadow encapsulation) or P1/P2. Similarly, plugin custom-element registration policy determines whether any WC-heavy path (P3, P4, P5) can safely support future multi-major coexistence without scoped custom element registries.

**Prerequisite process gap to close in parallel:** Generate independent proposals from additional models (at minimum 2–3 more proposals), run cross-model red teams against every proposal, and verify Baseline+6-month dates for Popover API, `:state()`/`CustomStateSet`, and scoped custom element registries.
