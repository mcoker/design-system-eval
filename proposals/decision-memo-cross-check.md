# Decision Memo (Cross-Check): Unified Design System Architecture

*Role: Decision facilitator / cross-check synthesis. Date: 2026-12-01.*
*Inputs reviewed: `problem-statement.md`, `proposals/proposal-claude-opus-5-5.md`, `proposals/steelman-shadow-dom-web-component-first-deepseek-v4-1-flash.md`.*
*Missing inputs in `proposals/`: No additional `proposal-*.md` files (only 1 independent proposal present) and zero `redteam-*.md` files.*

---

## 1. Decision Memo

### Recommendation

**Do not commit to a final architecture yet.** Treat **Path 5 (CSS-first shared foundation with framework-free behavior controllers and thin adapters)**, as specified in `proposals/proposal-claude-opus-5-5.md`, as the **provisional front-runner**, and run a **2-week, low-cost gating experiment + process completion** before funding foundation work (~20–32 engineer-weeks).

### Why

On the evidence currently in `proposals/`, Path 5 outperforms the only other submitted case—the Path 4 steelman (`proposals/steelman-shadow-dom-web-component-first-deepseek-v4-1-flash.md`)—on the weighted rubric (**3.70 vs. 2.75**). Specifically:

1. **Non-negotiable gate evidence:** `proposal-claude-opus-5-5.md` is the only submission that cites primary browser-support data against the six-month rule and directly addresses the inward cross-root ARIA gap (`referenceTarget` shipping only in Chrome 152) by routing form controls and inward-ARIA concepts (~25–30%) to light DOM. The Path 4 steelman provides no external citations and asserts without evidence that `ElementInternals` and element references eliminate cross-root accessibility risk.
2. **Consumer migration and charter alignment:** Path 5 preserves standalone per-component CSS for static and native-interactive components (`<dialog>`, `<details>`, `popover`), aligns directly with the charter's semantic HTML + classes + tokens Figma-to-code target, and explicitly bounds consumer impact. The Path 4 steelman drops standalone component CSS entirely and omits the consumer migration-cost estimate required by `problem-statement.md`.

However, **the evidence base is too thin to support a binding architecture decision**:

- There is only **one** independent comparative proposal; Paths 1, 2, 3, 6 (and added Paths 7–8) were evaluated by a single reviewer with no second perspective.
- There are **zero** `redteam-*.md` critiques, so Path 5's own vulnerabilities (unlayered host tag selectors overriding `@layer ds` in light DOM, multi-major custom-element tag collisions in plugin hosts, hand-maintained 3-model adapter drift, and dual shadow/light WC authoring complexity) have not been adversarially stress-tested.
- Key empirical facts—actual non-React PF CSS usage, true RHDS/PF component overlap, plugin-host runtime ownership, and marketing SSR requirements—are assumed rather than measured.

### Cheapest Experiment to Produce the Missing Evidence

Before committing foundation headcount, execute two parallel steps (~2 weeks, ~2–3 engineers):

1. **Complete the evaluation inputs (2–3 days):** Produce at least one additional independent comparative proposal and run formal red-team critiques (`redteam-*.md`) on `proposal-claude-opus-5-5.md` and the Path 4 steelman.
2. **Inventory + hostile-host spike (2 weeks):**
   - *Week 1 audit:* Count actual non-React properties directly consuming PatternFly CSS (separated into static/native markup vs. JS widgets), measure true concept overlap across the ~48 RHDS and ~90 PF components, confirm plugin-host shell vs. per-plugin loading rules, and verify marketing SSR requirements.
   - *Weeks 1–2 technical spike:* Build two test components—**Card** (static) and **Text Field or Select** (inward ARIA/form)—inside a single test page running **PF v5 + PF v6 + RHDS + a representative Drupal theme reset**. Measure (a) Path 5's `@layer ds` + `@scope` resilience against unlayered tag selectors, (b) Path 4's shadow-DOM + `ElementInternals` screen-reader behavior (NVDA/VoiceOver) across Chrome/Firefox/Safari, (c) multi-major coexistence of two versions of the *new* custom elements, and (d) whether generated React wrappers or Zag.js controllers cut Path 5's adapter/controller maintenance burden.

### Confidence

- **Confidence in Path 5 as provisional lead on current inputs:** **Medium** (clear evidence advantage over the Path 4 steelman, especially on browser-support citations and inward ARIA).
- **Confidence in committing to any architecture today:** **Low** (single independent proposal, zero red-team reviews, and unmeasured organizational/consumer facts).

### Conditions to Revisit

Revisit and re-rank if the gating experiment finds any of the following:

- **Overlap across RHDS (~48) and PF (~90) is below ~25%:** Consolidation yields minimal leverage; **Path 1 (Tokens + targeted bridges)** becomes the default candidate.
- **Direct non-React PF CSS consumption is small (e.g., <10 properties) AND cross-root ARIA / AT testing passes in Chrome, Firefox, and Safari (or `referenceTarget` clears the six-month bar):** **Path 4 (Shadow-DOM WC-first)** becomes viable and competitive.
- **Unlayered host tag selectors break `@layer ds` in Drupal/legacy hosts OR dual shadow/light WC authoring proves too complex:** Re-evaluate **Path 3 (Light-DOM WC-first)** or **Path 4** with stronger CSS isolation mechanics.
- **Marketing pages require full SSR/no-JS hydration parity that Lit/DSD or light DOM handles differently:** Re-scope MVP cost and re-compare Paths 3, 4, and 5 with SSR included in all estimates.
- **Zag.js integrates cleanly with Lit and React in the 2-week spike:** Fold **Path 6 (External headless core)** into Path 5's behavior layer rather than authoring custom controllers from scratch.

---

## 2. Extracted Proposal Summary

| Source File | Role | Recommended Path | Unit of Unification | Stated Confidence | Paths Evaluated |
|---|---|---|---|---|---|
| `proposals/proposal-claude-opus-5-5.md` | Independent proposal | **Path 5** (CSS-first shared foundation + TS behavior controllers + hybrid shadow/light WC + React adapters) | Shared foundation: DTCG tokens + per-component markup/CSS contract + framework-free TS behavior controllers (adapter code not shared) | **Medium** (claims high on architecture, medium on cost) | All 6 listed + 2 added (P7 PF-next spine, P8 Mitosis compiler) |
| `proposals/steelman-shadow-dom-web-component-first-deepseek-v4-1-flash.md` | Single-option steelman (advocacy) | **Path 4** (Shadow-DOM Lit web components + generated React wrappers + tokens/layout utilities) | DTCG tokens (shared byte-for-byte) + encapsulated Lit shadow-DOM custom element (owns markup, styles, and behavior once) | **Not stated** (gives "clearly right / clearly wrong" conditions) | Path 4 only |

---

## 3. Agreement Map

*Confidence caveat: Because only one independent comparative proposal and one single-option steelman exist in `proposals/`, agreement below reflects convergence between two documents of different roles—not multi-reviewer independent consensus.*

Both submissions independently converge on eight points:

1. **Single DTCG token source compiled to CSS custom properties:** Tokens inherit across shadow boundaries and are the shared baseline across every delivery model.
2. **Narrowing the styles deliverable is justified:** Neither document supports shipping standalone component CSS for JS-dependent interactive widgets (tabs, menus, comboboxes); both rely on web components for interactive non-React usage.
3. **Restricted, governed customization surface:** Both restrict styling customization to documented CSS custom properties, named slots, and an allowlisted/versioned `::part` surface, refusing ad-hoc overrides and gating new hooks through an explicit request/governance process.
4. **Shadow DOM cannot encapsulate every component:** Both agree platform primitives (Popover API, `<dialog>`) cover part of the overlay surface, while a small exception set—`proposal-claude-opus-5-5.md` estimates **3–6 concepts** for Path 4; `steelman-deepseek-v4-1-flash.md` estimates **5–8 of ~60 components**—requires light-DOM escape hatches (e.g., RHDS-style tooltip hoisting).
5. **Per-component distribution plus a convenience bundle:** Both reject a single monolithic-only artifact (Path 5: per-component CSS + all-in-one bundle; Path 4: per-component ESM + bundle).
6. **AI-readiness primitives:** Both prioritize `custom-elements.json` metadata, DTCG tokens, stable naming, and single-file no-bundler runnable CDN examples.
7. **Gradual, opt-in coexistence with PF v5/v6 and RHDS:** Both assume explicit migration bridges rather than forced immediate product migration.
8. **Initial Q1 component scope:** Both target roughly **8–10 priority components** in Q1 alongside foundational token and base infrastructure.

---

## 4. Disagreement Map (Facts vs. Values)

| Split | `proposal-claude-opus-5-5.md` (Path 5) | `steelman-deepseek-v4-1-flash.md` (Path 4) | Root Cause |
|---|---|---|---|
| **Cross-root ARIA & forms under the 6-month rule** | Cites `referenceTarget` as Chrome 152 only (flagged in Firefox/Safari) and Red Hat's `rh-select` issue; concludes inward ARIA requires light DOM (~25–30% of concepts). | Asserts `ElementInternals`, form-associated custom elements, and element references solve forms and cross-boundary labeling once in the base class; provides no citations or `referenceTarget` analysis. | **Facts** (verifiable browser-support and AT testing question) |
| **Non-React consumer migration cost** | Assumes ~30 non-React properties × 15 patterns = **~110–450 ew** borne by consumers under Path 4 (possibly cut 30–50% by agents); keeps standalone CSS for static/native components to avoid this cost. | Acknowledges non-React hosts pay a one-time cost and assumes agent helpers/skills offset it; provides no quantitative estimate. | **Facts** (unmeasured consumer inventory) + **Values** (who absorbs transition cost) |
| **Multi-major coexistence mechanics** | Uses prefix isolation + `@layer ds` + `@scope` + root resets for CSS; flags global `CustomElementRegistry` collisions in plugin hosts as High likelihood. | Claims shadow DOM makes two majors coexist "like two npm packages"; ignores global `CustomElementRegistry` tag-name collisions. | **Facts** (platform behavior of CSS cascade vs. global custom-element registry) |
| **MVP SSR / Declarative Shadow DOM** | Assumes product consoles are mostly client-rendered; excludes SSR/DSD from MVP and lists marketing SSR as an open question. | Budgets 5 ew for DSD/SSR + polyfill strategy across Q1–Q2 (DSD prototype Q1, Lit SSR Q2). | **Facts** (unverified marketing/Drupal SSR requirements) |
| **Root cause of fragmentation & enforcement vs. flexibility** | Treats duplicated CSS/behavior contracts and broken cross-root a11y as primary risks; preserves standalone CSS for static/native HTML and uses an opt-in linter. | Treats global advisory CSS itself as the root failure mode; prefers Shadow DOM as a hard platform invariant even at the cost of removing standalone component CSS. | **Values** (enforced encapsulation vs. host-native flexibility) |
| **Figma-to-code AI target** | Treats semantic HTML + DS classes + tokens as the literal consumer output target; Path 5's contract matches it 1:1. | Treats custom element tags (`<rh-card>`) as the cleanest, lowest-hallucination agent unit, with semantic HTML living inside the shadow root. | **Values / Charter interpretation** (consumer-visible semantic HTML vs. component tag abstraction) |
| **React delivery mechanism** | Hand-authored thin React adapters rendering the shared HTML/CSS contract and calling shared TS controllers (native React ergonomics, 3 adapters to maintain). | React wrappers **generated** from `custom-elements.json` (single authoring surface, avoids manual React drift, introduces wrapper/SSR ergonomics risk). | **Values / Architecture tradeoff** (native React ergonomics vs. single-source generation) |
| **Definition of "one experience" & overlap** | Explicitly defines "one experience" (same tokens, keyboard/focus/announcement model, visual output per concept; different inventories allowed), one normative contract per concept; assumes 40–50% overlap. | Does not explicitly define "one experience" or take a position on marketing-vs-product divergence; implies ~60 consolidated components out of ~138. | **Facts** (actual overlap) + **Values** (working-group policy on surface divergence) |

---

## 5. Score Table & Normalized Cost Comparison

### Rubric Scores (Judge Assessment Based Strictly on Provided Evidence)

Scale: 1–5 (5 = lowest risk/cost or strongest fit). Weights from `problem-statement.md`. *Note: The two rows are not symmetric peer proposals—`steelman-deepseek-v4-1-flash.md` is a single-option advocacy brief rather than a full comparative proposal, though it still lacked required Path 4 evidence (browser citations, inward-ARIA handling, and consumer migration-cost estimate).*

| Submission (Recommended Path) | Gate (Coexistence, WCAG 2.2 AA, Browser 6-mo) | Breaking / Migration (20%) | Maintenance Burden (20%) | AI-Friendliness (15%) | Accessibility Risk (15%) | Browser Support Risk (10%) | Time to First Component (10%) | Learning & Reversibility (10%) | **Weighted Total** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **`proposal-claude-opus-5-5.md`** (Path 5: CSS-first shared foundation) | **Conditional Pass** *(unverified `:state()`/Popover/scoped registries; light-DOM tag-selector gap)* | **4** *(0.80)* | **3** *(0.60)* | **4** *(0.60)* | **4** *(0.60)* | **4** *(0.40)* | **3** *(0.30)* | **4** *(0.40)* | **3.70** |
| **`steelman-deepseek-v4-1-flash.md`** (Path 4: Shadow-DOM WC-first — *steelman*) | **Unverified / At Risk** *(zero citations; inward cross-root ARIA & tag-collision gaps)* | **2** *(0.40)* | **4** *(0.80)* | **3** *(0.45)* | **2** *(0.30)* | **2** *(0.20)* | **3** *(0.30)* | **3** *(0.30)* | **2.75** |

**Scoring rationale highlights (evidence-only):**
- **Path 5 (`proposal-claude-opus-5-5.md`):** Gains points for cited browser-support analysis, conservative handling of `referenceTarget` and anchor positioning, alignment with the semantic HTML + classes + tokens Figma target, explicit AT audit budgeting (4 ew), and reversibility of plain CSS/TS. Loses points on **Maintenance (3)** because hand-maintaining 3 delivery artifacts per component + 2 WC DOM modes (shadow and light) + custom controllers + custom HTML linter is not shown to stay low-cost; loses points on **Time (3)** for upfront foundation gating (~20–32 ew) and omitted SSR/overlays.
- **Path 4 (`steelman-deepseek-v4-1-flash.md`):** Gains on **Maintenance (4)** via a single Lit authoring stack and React wrappers generated from `custom-elements.json`. Loses heavily on **Migration (2)** for omitting the required consumer-cost estimate, on **A11y (2)** for dismissing inward cross-root ARIA without evidence and omitting an AT audit line item, and on **Browser (2)** for citing zero browser-release evidence.

**Unchallenged single-reviewer scores for remaining paths:** Only `proposal-claude-opus-5-5.md` scored the full candidate field (self-reported weighted totals, arithmetic verified: **P5 3.90**, **P3 3.60**, **P7 3.55**, **P1 3.50**, **P6 3.45**, **P2 3.30**, **P4 2.75**, **P8 2.70**). Because no second reviewer independently evaluated P1, P2, P3, P6, P7, or P8, those rankings cannot be treated as corroborated.

### Normalized Cost Comparison (Foundation vs. Marginal Per-Component Work)

Headline totals (**82 ew** vs. **103 ew**) are **not directly comparable** because MVP scopes, component counts, and included workstreams differ:

| Cost Bucket | `proposal-claude-opus-5-5.md` (Path 5) | `steelman-deepseek-v4-1-flash.md` (Path 4) | Comparability Notes |
|---|---:|---:|---|
| **One-time foundation & platform** | **32 ew** *(tokens/bridges 6, CSS arch 5, initial behavior core 8, contract linter 4, AI pipeline 6, coexistence harness 3)* | **58 ew** *(tokens 8, base element/mixins/part registry 12, React wrapper gen 7, styles/utilities/docs 7, DSD/SSR 5, PF v5/v6 bridges 10, agent tooling 9)* | Path 4 includes DSD/SSR (5 ew) and agent evaluators (within 9 ew) that Path 5 excludes from MVP; Path 5 states ~20 ew needed before first component work starts. |
| **Marginal component authoring** | **36 ew** for **8 components × 3 models** *(6 simple × 4 ew + 2 complex × 6 ew = **4.5 ew/component** blended)* | **45 ew** for **unspecified count** *(Q1 lists 8–10 components; Q2 lists 20–25; prose cites ~60)* | If 45 ew covers 20–25 components, Path 4's marginal cost is **1.8–2.25 ew/component** (reflecting generated React wrappers and no standalone component CSS). If it covers Q1's 8–10 components, it is **4.5–5.6 ew/component**—no cheaper than Path 5. |
| **Audit, pilot, & leadership overhead** | **14 ew** *(AT a11y audit 4, pilot support 4, tech lead/design liaison 6)* | **0 ew budgeted** *(omitted from table)* | Adding Path 5's 14 ew overhead to Path 4 would raise Path 4's comparable total to **117 ew**. |
| **Stated / summed system-team total** | **82 ew** *(stated: ≈6–7 engineers for Q1)* | **103 ew** *(sum of line items; total and headcount not stated; spans Q1–Q2 roadmap)* | Different calendar horizons (1 quarter vs. 2 quarters) and different inclusions (SSR/DSD vs. AT audit/pilot/lead). |
| **Unpriced / deferred system costs** | Future behavior controllers (overlays/combobox/table), SSR/DSD | AT accessibility testing, pilot support, ongoing part-registry & 5–8 exception governance | Both leave out post-MVP complex widgets. |
| **Consumer-borne migration cost** | Lower for static/native HTML; unquantified for Drupal/HTML teams currently styling JS widgets with PF CSS | Admitted as consumer-borne; **unestimated** in steelman (`proposal-claude-opus-5-5.md` estimates **~110–450 ew** assumed, before unverified 30–50% agent reduction) | Largest unmeasured variable in the entire evaluation. |

---

## 6. Objection Ledger (Against Provisional Front-Runner: Path 5)

*Transparency notice: Because **zero `redteam-*.md` files exist in `proposals/`**, no formal adversarial red-team objections were submitted. The ledger below compiles surviving objections from (a) the Path 4 steelman's direct counter-case against global-CSS models, (b) `proposal-claude-opus-5-5.md`'s own disclosed risks, and (c) direct technical verification gaps identified during synthesis. A dedicated red-team pass remains mandatory before commitment.*

| # | Surviving Objection Against Path 5 | Source | Severity | How the Plan Must Address It |
|---|---|---|---|---|
| **O1** | **Unlayered host tag selectors beat `@layer ds` in light DOM.** `proposal-claude-opus-5-5.md` states unlayered PF CSS can win "only for inherited properties," overlooking that in CSS Cascade Layers, *any* unlayered selector—including Drupal theme or legacy reset element selectors (`button`, `input`, `h3`, `ul`)—overrides `@layer ds` rules regardless of specificity in HTML, React, and light-DOM WC modes. | Technical verification + Steelman (global-CSS patching argument) | **High** | Test Path 5's CSS inside a real PF v5 + PF v6 + Drupal host during the 2-week spike. Either ship unlayered/higher-precedence component layers where required, add explicit property resets on targeted elements, or verify whether shadow DOM / isolation boundaries are needed more broadly. |
| **O2** | **Multi-major custom-element tag collisions are unsolved.** Path 5 flags `NotSupportedError: already defined` as High likelihood in plugin hosts, but a define-if-absent guard does not allow two *breaking majors* of the new system to coexist on one page (the second major silently receives the first major's element class), and scoped custom element registries are unverified. | `proposal-claude-opus-5-5.md` (§5) + `problem-statement.md` coexistence constraint | **High** | Define an explicit multi-major versioning strategy before MVP (e.g., major-versioned tag prefixes or enforced shell-owned single runtime with documented plugin contract) and test two concurrent versions in the coexistence harness. |
| **O3** | **3-model maintenance + dual shadow/light WC complexity risks adapter drift and high marginal cost.** Hand-authoring a CSS contract, a WC adapter (split across ~70–75% shadow DOM and ~25–30% light DOM), and a React adapter—plus custom TS controllers and a custom HTML linter—multiplies authoring surface compared to Path 4's generated React wrappers. | Steelman (single-source generation) + `proposal-claude-opus-5-5.md` (§4, §5) | **Medium–High** | Benchmark React wrapper generation (from CEM) and/or an external headless behavior core (Zag.js) during the spike before committing to hand-written React adapters and custom controllers. Keep automated cross-model visual + axe/keyboard parity CI as a hard release gate. |
| **O4** | **CSS-only consumers can ship inaccessible static/native markup—and Drupal teams using PF CSS for JS widgets still face migration.** An opt-in contract linter does not stop unmanaged HTML hosts from omitting ARIA on `<dialog>`, alerts, or headings; meanwhile, narrowing CSS-only support off JS widgets still imposes rewrite cost on non-React hosts that currently style tabs/menus with PF CSS. | Steelman (enforced WCAG invariant) + `proposal-claude-opus-5-5.md` (§3, §8) | **Medium** | Measure during the Week 1 audit how many non-React hosts use PF CSS for JS widgets vs. static/native markup; document fallback behavior and ship zero-config CI/IDE linting + runnable copy-pasteable contracts. |
| **O5** | **Unverified browser primitives and omitted SSR/DSD.** Path 5 leaves `:state()`, Popover API, and scoped custom element registries explicitly unverified, omits SSR/DSD from MVP, and relies on 6–7 engineers for Q1. | `proposal-claude-opus-5-5.md` (§7, §9, Appendix A) | **Medium** | Verify exact Chrome/Edge/Firefox/Safari stable release dates for `:state()`, Popover API, `@scope`, and container style queries against the 6-month bar before Phase 0; resolve marketing SSR requirements so MVP cost reflects real hosting needs. |
| **O6** | **No independent red-team review or second comparative proposal exists.** Relying on a single author's unchallenged evaluation creates severe blind-spot and anchoring risk. | Process gap (`proposals/` inventory) | **High** | Run at least 1–2 additional independent proposals and formal red-team passes (`redteam-*.md`) before approving Phase 0 spend. |

---

## 7. What the Dissenters Got Right

Even with Path 4 scoring lower on current evidence, `steelman-shadow-dom-web-component-first-deepseek-v4-1-flash.md` surfaced five concrete improvements that should be carried into the Path 5 (or hybrid) plan:

1. **Generate React wrappers where possible instead of defaulting to hand-authored React adapters.** If generated wrappers from `custom-elements.json` can cover the ~70–75% of components that cleanly use shadow DOM (leaving native React adapters only where React ergonomics or light-DOM composition genuinely require them), Path 5 can substantially cut its ongoing 3-adapter maintenance burden. Test this directly in the 2-week spike.
2. **Maintain an explicit, versioned `::part` registry and exception registry.** Path 5 proposes allowlisting up to 3 `::part` hooks per component and routing ~25–30% of concepts to light DOM; adopting the steelman's formal **versioned part-name registry** and **published exception registry** makes those boundaries auditable for both consumers and AI agents.
3. **Treat global-CSS style overrides in hostile hosts as a first-class failure mode, not an afterthought.** The steelman's core thesis—that global CSS contracts degrade into perpetual patching in Drupal and multi-version apps—directly exposes Path 5's unverified assumption that `@layer ds` + root resets suffice against unlayered host CSS. The coexistence harness must include realistic hostile Drupal/legacy CSS resets from day one.
4. **Include SSR / Declarative Shadow DOM evaluation in Phase 0 rather than deferring it blindly.** Because Path 5 uses shadow DOM by default for ~70–75% of web components, excluding SSR/DSD from MVP leaves marketing-site adoption unverified. Clarifying SSR requirements and prototyping DSD early (as the steelman budgets 5 ew to do) prevents a late architectural surprise.
5. **Pair agent-readable metadata with automated agent evaluators.** Beyond emitting CEM/DTCG/prop JSON, the steelman's inclusion of an **automated agent evaluator** (testing whether agents reliably generate valid, accessible single-file examples against the contract) directly operationalizes the charter's AI-first mandate and should be included in the AI workstream.

---

## 8. Open Questions (Factual Resolution Needed Before Committing)

Resolving these three factual questions would settle the biggest architectural disagreements:

1. **What is the actual non-React PF CSS footprint, and what components does it touch?**
   How many Drupal and plain-HTML properties consume PatternFly CSS directly, how many template patterns do they maintain, and what share of those patterns are static/native markup vs. JS-dependent widgets (tabs, dropdowns, menus)? *(Directly decides whether Path 5's standalone CSS layer saves 100–450 ew of consumer work or serves a small tail that Path 4 can absorb.)*
2. **What is the true concept overlap between RHDS (~48) and PatternFly (~90), and what does the working group require for "one experience"?**
   If genuine overlap is below ~25%—or if marketing and product components must diverge substantially—building a shared multi-model foundation buys little over Path 1 (tokens + bridges). Conversely, high overlap (~40–60%) validates shared consolidation investment.
3. **What are the real runtime constraints for plugin hosts and marketing pages (multi-major custom elements, hostile CSS resets, and SSR)?**
   Do plugin hosts require two breaking majors of the *new* system on one page (or can the shell enforce a single runtime)? Do marketing/Drupal surfaces require server-side rendering without FOUC (forcing light DOM or DSD/SSR into MVP)? And in a live test across Chrome, Edge, Firefox, and Safari, how do (a) Path 5's `@layer ds` + `@scope` behave under unlayered host tag selectors and (b) Path 4's `ElementInternals` behave with screen readers for inward ARIA references?

### Additional Verification Needed Before Phase 0

- Verify six-month cross-browser stability dates for `:state()`, Popover API, container style queries, `@scope`, and scoped custom element registries directly against primary browser release notes (both documents leave multiple features unverified or uncited).
- Confirm actual team staffing and skill mix (Path 5 assumes 6–7 dedicated engineers for Q1; Path 4 states 103 ew with no headcount).
