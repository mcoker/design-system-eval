# Proposal: A Unified Design System

**Author:** DeepSeek V4.1 Flash (independent review)

## 0. Executive summary

**Recommendation: Option 3, refined — CSS-first. The canonical artifact is light-DOM semantic HTML plus `ds-*` classes, `data-ds-*` attributes, and token references. One vanilla-JS state-machine controller per behavior primitive, consumed by three thin adapters: light-DOM custom elements, React bindings, and raw JS for hand-written HTML. Unify tokens, styling primitives, and behavior primitives — not per-component contracts.**

The decisive reason is Figma-to-code, not maintenance. The statement demands a *published output contract*: meaningful elements, design-system classes and attributes, token references — reviewable, diffable, portable across all three models. Only a light-DOM CSS-first system makes that artifact the product. Shadow DOM hides it behind an encapsulation boundary; React components never emit it. One artifact then serves as Figma target, agent example, HTML author's contract, and render target for both adapters. Maintenance and accessibility consistency follow as consequences, not justifications.

Confidence: **high** in direction; **medium** in the Q1 timeline, because the behavior layer is the long pole and this team has not built one together.

## 1. Review of the problem statement

**(a) Is HTML/CSS droppable or only reviewable?** Resolved: *narrowable, not droppable*. It alone yields the Figma-to-code artifact and single-file, no-bundler examples — both stated priorities. High sensitivity: if truly optional, Option 1 wins.

**(b) Must one component name map to one implementation?** The definition of "unified" explicitly does not require it. Resolved: unify at the primitive layer; implement once only where behavior is materially identical. Hence my rejection of per-component contracts.

**(c) How long is dual-running?** "At least a year" is a floor, and PF v5/v6 coexistence reads as ongoing. Resolved: budget a *permanent* legacy maintenance tax, which justifies paying near-term cost to cut steady-state cost at 20% weight.

## 2. Per-option evaluation

### Option 1 — Share only tokens

**Steelman.** Breaks nothing and ships in weeks. Each system keeps its cadence, audience-appropriate features, and team expertise. The token layer delivers the visible win — one colour, type, and spacing language — and preserves the option to unify later.

| Criterion | Score | Why |
|---|---|---|
| Migration (20%) | 5 | Nothing breaks; additive |
| Maintenance (20%) | 2 | Two libraries, suites, docs; duplicated fixes |
| AI (15%) | 2 | Two metadata surfaces; no output contract |
| A11y (15%) | 2 | Same bug fixed twice, then drifting |
| Browser (10%) | 5 | No new dependency |
| First component (10%) | 5 | Already exists |
| Learning/reversibility (10%) | 5 | No new skills; reversible |
| **Weighted** | **3.50** | |

### Option 2 — Web-component-first (Lit, shadow DOM)

**Steelman.** One framework-agnostic implementation with a genuine single-file story: a module script plus markup runs interactively with no bundler, the strongest answer to "agents run and verify examples." RHDS already has this skill and 48 components of precedent. Encapsulation is a real asset with distributed contributors.

| Criterion | Score | Why |
|---|---|---|
| Migration (20%) | 2 | Large user base moves light → shadow DOM |
| Maintenance (20%) | 3 | One library, but `::part` surface and wrappers |
| AI (15%) | 3 | Great WC examples; no inspectable HTML target |
| A11y (15%) | 4 | One implementation; complex PF ports at risk |
| Browser (10%) | 3 | Core stable; SSR, React interop friction |
| First component (10%) | 2 | React integration is its own project |
| Learning/reversibility (10%) | 2 | Both teams relearn; hard to unwind |
| **Weighted** | **2.75** | |

### Option 3 — CSS-first, in-house *(recommended)*

**Steelman.** The CSS *is* the product, so what users and generators write is what we publish — one shape to review, diff, test, and hand to an agent. Behavior lives in one controller per primitive, so a focus or ARIA fix lands once and reaches all three models. Light DOM, PatternFly's model and the larger user base, is the native path rather than a translation layer.

| Criterion | Score | Why |
|---|---|---|
| Migration (20%) | 3 | Matches PF light DOM; new vocabulary |
| Maintenance (20%) | 4 | One behavior layer, one CSS source |
| AI (15%) | 5 | Semantic HTML + classes + tokens is the target |
| A11y (15%) | 4 | Single source of truth; execution risk |
| Browser (10%) | 4 | Plain CSS, vanilla JS, custom elements |
| First component (10%) | 3 | Behavior layer gates first interactive one |
| Learning/reversibility (10%) | 3 | New model; additive, so abandonable |
| **Weighted** | **3.75** | |

### Option 4 — CSS-first on an external headless library (added)

**Steelman.** Zag.js and React Aria have already solved focus traps, dismiss layers, typeahead, and announcements. Adopting one removes roughly half the build cost and borrows a decade of screen-reader edge cases. The light-DOM artifact survives, so AI and Figma-to-code benefits are kept while the hardest workstream goes to specialists.

| Criterion | Score | Why |
|---|---|---|
| Migration (20%) | 3 | Same additive model as Option 3 |
| Maintenance (20%) | 3 | Less to build; version coupling |
| AI (15%) | 4 | Good artifact; second vocabulary |
| A11y (15%) | 4 | Battle-tested; gaps where PF diverges |
| Browser (10%) | 3 | Upstream support matrix not ours |
| First component (10%) | 4 | Behavior largely pre-built |
| Learning/reversibility (10%) | 3 | Two vocabularies; real exit cost |
| **Weighted** | **3.43** | |

Disqualifier: headless libraries own the DOM contract, which fights hand-written HTML. Zag's core can bind to existing elements, so it is solvable — but only for patterns it covers.

### Option 5 — Shared foundation, separate components (added)

**Steelman.** Unify tokens, styling primitives, and behavior primitives, then let each domain build its own components. This honours the statement most literally — parity optional, divergence legitimate — and eliminates the expensive part. It is the lowest-risk increment, because no component changes owner.

| Criterion | Score | Why |
|---|---|---|
| Migration (20%) | 4 | Additive; no component displaced |
| Maintenance (20%) | 3 | Primitives deduplicated; contracts doubled |
| AI (15%) | 3 | Two surfaces, two metadata sets |
| A11y (15%) | 3 | Shared primitives; twice the audits |
| Browser (10%) | 4 | Nothing exotic |
| First component (10%) | 3 | Fast per component, slow to coherence |
| Learning/reversibility (10%) | 4 | Familiar; easily reversed |
| **Weighted** | **3.43** | |

Its failure mode is the one that kills design systems: primitives get adopted, component layers drift, and two more libraries emerge — sharing a dependency, which is worse than either being independent.

## 3. Ranked recommendation

| Rank | Option | Weighted |
|---|---|---|
| 1 | **3 — CSS-first, in-house (light DOM)** | **3.75** |
| 2 | 1 — Share tokens only | 3.50 |
| 3 | 4 — CSS-first on headless library | 3.43 |
| 4 | 5 — Shared foundation, separate components | 3.43 |
| 5 | 2 — Web-component-first | 2.75 |

Option 1 ranking second is not hedging; it is the honest cost of my recommendation. The 0.25 gap is one criterion, and it becomes decisive only through the Figma-to-code requirement, which the rubric under-weights.

**Decisive tradeoff:** ~90–110 extra engineer-weeks and a slower first interactive component, in exchange for one reviewable output shape serving Figma, agents, HTML authors, and both adapters.

**Strongest argument against:** Option 1 delivers the visible outcome this quarter at near-zero risk, and the Figma benefit is speculative until generators produce code at volume. If agent-authored UI stays a minority workflow, we spend two engineer-years on a pipeline nobody runs. §10 names the measurement that settles it.

## 4. Unit of unification

**Unify tokens, styling primitives, and behavior primitives. Do not unify per-component contracts.** Tokens alone buy only visual coherence. Per-component contracts are where legitimate divergence lives — the statement allows a marketing table and an application table to differ — so unifying them forces a lowest common denominator or a configuration matrix. Behavior primitives are the right altitude: focus trap, dismiss layer, roving tabindex, disclosure machine, anchored positioning, live-region announcer. Each is identical across marketing and product and expensive to get right twice.

For components this *is* "shared foundation with separate components," with one exception: where two components have materially the same contract, implement once and adapt. The rule: **unify by primitive, deduplicate by observed sameness, never by name.** Model-specific components carry a `data-ds-model` marker so docs and agents label them honestly.

**Crossing light and shadow DOM.** Mostly it need not, which is the point: shipping light DOM means one stylesheet applies wherever the markup appears.

1. **Custom properties are the only styling channel that inherits through a shadow boundary.** Tokens on `:root` therefore reach inside all 48 RHDS shadow trees unchanged.
2. **New-system elements nested inside an RHDS shadow tree remain in the document's light DOM**, so document CSS applies; slotted content is styled by the outer document.
3. **Styling into RHDS** is limited to `::part`; we do not depend on it.

If a component later needs a shadow variant, build it from the *same source* as a constructable stylesheet via `adoptedStyleSheets`, never a fork. Inherited properties (font, line-height, colour) do not cross the boundary, so the root needs a token-derived reset.

**One bundle or per-component?** One source, three build targets, manifest-driven. `foundation.css` (reset, layers, typography, tokens) is mandatory and small; `components.css` is the combined bundle for a single `<link>` and agent single-file examples; per-component and per-feature entries are generated from the manifest for payload control. The same manifest feeds machine-readable metadata, so bundling and AI metadata cannot drift.

**Leak prevention**, three layers; the third is what satisfies "cannot leak into components that do not implement the behavior":

1. **Cascade layers:** `@layer ds.reset, ds.tokens, ds.primitives, ds.components, ds.overrides;` declared once. Consumers and PatternFly slot into earlier layers without specificity escalation. No `!important` in component CSS.
2. **Namespacing:** `ds-*` classes and elements, `data-ds-*` attributes, no bare element selectors below `ds.reset`. PatternFly's `pf-v5-c-*` / `pf-v6-c-*` cannot collide, so mixed-version apps need no selector surgery.
3. **State-gated selectors:** every model- or feature-specific style is written against an attribute only the controller emits — `.ds-c-menu[data-ds-state="open"]`, `.ds-c-field[data-ds-invalid="true"]`. Feature styles ship in their own manifest entry, each selector carrying its `data-ds-feature-*`. With no controller attached the attribute never exists, the selector never matches, and the styles are inert. Leakage becomes structural, not a review discipline.

Root-rule specificity sits at zero via `:where()`, so applications and themes override without `!important`.

## 5. Top three risks

| # | Risk | Likelihood | Impact | Mitigation | Early warning |
|---|---|---|---|---|---|
| 1 | Behavior layer under-built; teams re-implement ARIA in app code — the silent fork | High | High | Build controllers before components; adapters structurally cannot hold DOM/ARIA logic (lint, contract tests); controller registry is the only sanctioned source | `keydown`/`aria-*` in product code; consumer patches to component ARIA |
| 2 | Light-DOM CSS collides with host app CSS and PatternFly | High | Medium | Layers declared first; zero specificity; no `!important`; two-week collision spike on a real product stylesheet before committing | `!important` in consumer overrides; load-order diffs |
| 3 | React adapter drifts on SSR, controlled inputs, events, refs, and the React team forks | Medium-high | High | Adapter owns binding only; `useSyncExternalStore` over the same controller; SSR test in CI from week one | React-only fixes that never touch the controller |

## 6. Migration sketch

| Phase | Ships | Coexistence | Done when |
|---|---|---|---|
| **0 — Contracts** (wk 0–4) | Metadata schema, CSS layer contract, controller interface, example runner | Layer order published; no runtime presence | An agent generates and runs a Button example from docs alone |
| **1 — Foundation** (Q1) | Token build, CSS foundation + primitives, 3 controllers, custom-element adapter, 3 components | Separate stylesheet; no PF interaction | 3 components work in all three models; a11y audit passes |
| **2 — React + breadth** (Q2) | React package, 3 more controllers, 3–5 more components | Token alias layer so a mixed PF v6 + new screen has one palette | One real product screen and one marketing page built entirely in the new system |
| **3 — Adoption** (Q3+) | Components by demand; deprecation guidance | Permanent: legacy stays supported; new work defaults to the new system | A team builds a new screen without PF or RHDS and can replace an RHDS component in place |

Distinct prefixes prevent collisions; `@layer` ordering lets a product place `pf-v6` before `ds` without editing either library; the token build emits an alias layer mapping PatternFly names onto ours so a mixed screen has one palette. Multiple PF majors already coexist by prefixing, so this adds a third prefix, not a new problem.

## 7. MVP and cost

**MVP (end of Q1, extendable to Q2):** token build to CSS custom properties plus JSON metadata; CSS foundation with the layer contract and five styling primitives (reset, typography, focus ring, layout, visually-hidden); three controllers (disclosure, dismiss/focus-trap overlay, form-field/validation with live region); the custom-element adapter with `data-ds-behavior` auto-init; three components end to end (Button, Text field, Tabs); a manifest-driven example runner producing single-file HTML and copy-paste React; a thin React binding for the three pilots. **Not** a complete React package.

| Workstream | Q1 (ew) | Q2 (ew) |
|---|---|---|
| Token build + metadata manifest | 4 | 3 |
| CSS foundation and styling primitives | 10 | 4 |
| Behavior controllers | 16 | 18 |
| Custom-element adapter | 6 | 3 |
| React adapter package | 4 | 10 |
| Metadata docs + example runner | 7 | 6 |
| Pilot components (3, then 3–5) | 10 | 10 |
| Accessibility harness (axe in CI + manual protocol) | 3 | 3 |
| Coexistence, token aliases, migration docs | 3 | 4 |
| **Total** | **63** | **61** |

**≈124 engineer-weeks (~2.4 engineer-years).** Ten engineers over two quarters gives ~130 weeks: it fits with almost no slack. That is the schedule risk, not an architecture risk.

**Non-goals:** parity with all 90 PatternFly components; shadow-DOM support; SSR data fetching; versioning policy; docs platform; i18n/RTL; theming; icons; data visualization; Figma Code Connect; codemods; deprecating PF or RHDS.

## 8. HTML/CSS mandate

**Keep — narrowed.** CSS is a supported product with a published HTML contract; vanilla JS behavior is opt-in and needed only where a pattern requires it; no no-JS interactivity promise for complex components; the stable surface is classes, `data-ds-*` attributes, and tokens — internal structure is not API.

**Gained:** the only model producing the Figma-to-code artifact; single-file no-bundler examples; the lowest breaking change for PatternFly's larger user base; a framework escape hatch that outlives React.

**Lost:** no-JS interactivity; heavier consumer burden for accessibility wiring; an expensive public contract that resists change.

**If dropped,** nothing replaces it adequately: web components cover HTML consumers but reintroduce the encapsulation that kills the Figma-to-code target; React-only strands marketing and every non-React consumer.

## 9. Assumptions and open questions

**Facts (from the statement):** RHDS is ~48 Lit/shadow-DOM components; PatternFly is ~90 React components with a separate CSS package and supported hand-written HTML; both teams are staffed; no fixed budget or timeline; WCAG 2.2 AA, APG preferred; parity optional.

**Assumptions (mine, unverified):**

- **A1.** A meaningful share of new UI will be generated, not hand-written, within 12–18 months. *High sensitivity — load-bearing.*
- **A2.** A namespaced CSS system can match PatternFly's light DOM without unacceptable collisions. *Medium; falsifiable in a two-week spike.*
- **A3.** Ten engineers are available for two quarters. *High sensitivity to schedule only.*
- **A4.** A headless library cannot cleanly serve hand-written HTML for our top five patterns. *Medium; if false, Option 4 wins.*

**Open questions:** What fraction of new UI originates from Figma or an agent today, and what is the trend? Which five components carry the most usage? Do product stylesheets use `!important` at scale? Who owns the behavior layer — does that team exist? Is one versioning surface hard or aspirational?

## 10. What would change your mind

1. **Generation share.** If under ~20% of new UI traces to a generator after a measured quarter, the decisive reason collapses. Switch to Option 1 and save ~100 weeks. *The most important measurement.*
2. **Collision spike fails.** If layers cannot coexist with a real product stylesheet without `!important`, Option 2 is correct — hard isolation is needed, and shadow DOM is the only kind available.
3. **Headless library proves out.** If Zag or React Aria meets the six-month rule *and* drives hand-written HTML for our top five patterns, Option 4 saves ~50 weeks for the same architecture.
4. **Agent React parity.** If generated React passes review as often as generated HTML, a React-first system with a CSS sidecar becomes defensible.
5. **No behavior team.** If a dedicated primitives team cannot be staffed for two quarters, Option 3 fails at its hardest point; Option 1 is then responsible, not a compromise.

---

## Appendix

### A. Score arithmetic

Weighted = Σ(score × weight). Weights: migration .20, maintenance .20, AI .15, a11y .15, browser .10, time .10, learning .10.

- O1: 1.00 + 0.40 + 0.30 + 0.30 + 0.50 + 0.50 + 0.50 = **3.50**
- O2: 0.40 + 0.60 + 0.45 + 0.60 + 0.30 + 0.20 + 0.20 = **2.75**
- O3: 0.60 + 0.80 + 0.75 + 0.60 + 0.40 + 0.30 + 0.30 = **3.75**
- O4: 0.60 + 0.60 + 0.60 + 0.60 + 0.30 + 0.40 + 0.30 = **3.43**
- O5: 0.80 + 0.60 + 0.45 + 0.45 + 0.40 + 0.30 + 0.40 = **3.43**

The rubric folds the Figma-to-code output contract into AI-friendliness at 15%. If it carried its stated priority, O3's lead would widen and O1 would fall. I flag this rather than re-weight, because the rubric is given.

### B. Controller interface

```
createController(host, { onStateChange })
  → { connect(), disconnect(), setState(patch), destroy(), getState() }
```

One controller per primitive, framework-free, emitting transitions as attribute writes on `host`. Custom elements wrap it thinly; React binds with `useSyncExternalStore`; the raw JS API exposes `attach(primitive, element)`. A lint rule rejects `aria-*`, `keydown`, and `focus()` outside the controller package.

### C. Why `@layer` and not `@scope`

Cascade layers have been available across all four target engines since 2022 and are safe under the six-month rule ([MDN: Cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer)). `@scope` arrived substantially later; I have not verified its window against the rule, so it is **excluded from the MVP** (unverified). Namespacing plus layers achieves the same isolation. Custom Elements v1 and custom-property inheritance through shadow boundaries are long-established ([MDN: Using custom elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements), [MDN: Using CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)).

### D. Unverified claims

Component counts, team size, and adoption ratios come from the problem statement and are not independently verified. Zag.js/React Aria capability claims rest on their documented architecture (framework-agnostic core state machines; React-first hooks respectively) and are **unverified** for our hand-written-HTML requirement. No bundle-size or performance claim is made. Third-party accessibility conformance is **unverified** and must be audited before adoption.

### E. Cost caveat

Engineer-week estimates assume domain-familiar engineers, exclude design and PM time as well as documentation writing beyond the metadata workstream, and exclude the pre-existing legacy maintenance tax. A ±30% band is appropriate.
