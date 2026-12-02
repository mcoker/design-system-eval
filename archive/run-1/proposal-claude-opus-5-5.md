# Proposal: Shared Contract-First Foundation, Separate Component Layers

## 0. Executive summary

**Recommendation:** I recommend an option the problem statement doesn't list, **Option 4, "Contract-first foundation."** It has four parts:

- **One CSS implementation**, written against a class-and-attribute markup contract and shared by all three consumption models.
- **One set of framework-agnostic behavior primitives**, built native-first (`<dialog>`, `popover`, `inert`) with plain-TypeScript controllers.
- **One machine-readable anatomy contract per component.**
- **Two thin rendering layers:** Lit web components (shadow DOM, adopting the shared CSS) and native React components (light DOM, using the same classes). React does not wrap the web components for application components.

The HTML/CSS model stays, but narrowed. It is guaranteed for every component whose behavior is native HTML or comes from one of our published vanilla primitives.

**Decisive reason:** The costly duplication between RHDS and PatternFly is in CSS, accessibility behavior and documentation, not in the 30–80 lines of template per component. This option unifies those three layers, which also produce the Figma-to-code and agent target. It keeps the one layer that differs by framework (rendering, SSR, forms, refs) native to each framework. Neither team is forced into the other's model, and each layer can be replaced on its own.

**Confidence:** Medium-high. The main uncertainty is whether template duplication between Lit and React stays disciplined (Risk 1).

---

## 1. Review of the problem statement

| Ambiguity | Effect on the answer | How I resolved it |
|---|---|---|
| **A1. Does "no reimplementation of the same primitive" forbid writing a component template twice (Lit and JSX)?** | It decides between Option 3's "thin adapters over one implementation" and separate rendering layers. | The statement defines behavior as DOM/ARIA contract, state machine, keyboard/focus, events and announcements, and explicitly excludes "framework-specific rendering." Templates are rendering, so writing them per framework is allowed. Styles and behavior may not be reimplemented. |
| **A2. "Optionally with vanilla JS for behavior": whose JS?** | It decides whether the HTML/CSS model can be accessible for interactive components. | We publish the vanilla behavior primitives as ESM on a CDN. For interactive components, HTML/CSS consumers are guaranteed WCAG 2.2 AA only when they use those primitives. Hand-written behavior is unsupported. |
| **A3. The browser gate's reference date.** | It decides whether `@scope`, anchor positioning and Reference Target can be used. | I evaluate the gate at MVP ship (end of Q1 2027). The architecture depends only on features that cleared the gate well before then. Newer features are optional enhancements behind a fallback. |

**Also noted:** Coexistence of *two major versions of the new system* in one page isn't addressed. It matters because the custom-element registry is global. See §6.

---

## 2. Per-option evaluation

Scores run from 1 to 5, where higher is better (5 means lowest risk or cost).

**Gate check.** Option 1 fails the definition of "unified": it has no shared behavior foundation and reimplements every primitive twice. Option 5 partly fails it, because behavior is reimplemented in React and Lit. Options 2, 3 and 4 pass.

### Option 1: Keep both systems, share only tokens

**Steelman:** Tokens are where visual coherence comes from, and both libraries already work. This option spends nothing on rewrites and leaves every product team undisturbed. Each system keeps the release cadence its audience needs, and the budget goes into token quality and documentation.

| Criterion (weight) | Score | Justification |
|---|---|---|
| Breaking/migration (20%) | 5 | Nothing breaks. |
| Maintenance (20%) | 1 | Two libraries, two accessibility implementations, permanent drift. |
| AI-friendliness (15%) | 2 | Two vocabularies for the same concept, and no single markup target. |
| Accessibility risk (15%) | 2 | Every accessibility fix happens twice and drifts. |
| Browser risk (10%) | 5 | Nothing changes. |
| Time to first component (10%) | 5 | Immediate. |
| Learning/reversibility (10%) | 5 | Nothing to learn. |
| **Weighted** | **3.30** | **Fails the gate:** it doesn't deliver the new system that has already been decided. |

### Option 2: Web-component-first (Lit, shadow DOM)

**Steelman:** One implementation per component works in every framework, and RHDS has already proven it at about 48 components. React 19 supports custom elements natively (properties and events), which removes most of the wrapper cost.[^react19] Single-file CDN examples are free, which is ideal for agents.

| Criterion | Score | Justification |
|---|---|---|
| Breaking/migration | 2 | PatternFly's React consumers lose light-DOM styling, `className` overrides and familiar composition. |
| Maintenance | 4 | One library. HTML/CSS still needs a separate CSS surface. |
| AI-friendliness | 3 | CDN examples are excellent, but there is no semantic-HTML target for HTML/CSS. The Figma-to-code target becomes custom-element markup. |
| Accessibility risk | 2 | Cross-root ARIA ID references (`aria-labelledby` across shadow boundaries) aren't solved cross-browser.[^xroot] This hurts complex application widgets most. |
| Browser risk | 4 | The required features are all well past the gate.[^ads][^ei] |
| Time to first component | 4 | The RHDS toolchain exists. |
| Learning/reversibility | 2 | The PatternFly team is retrained, and the decision is hard to undo once React products depend on it. |
| **Weighted** | **2.95** | |

### Option 3: CSS-first, thin adapters over one in-house JS layer

**Steelman:** It makes HTML/CSS a first-class output and implements accessibility once. Adapters are cheap, so new frameworks cost little. It is the purest form of "implement once."

| Criterion | Score | Justification |
|---|---|---|
| Breaking/migration | 3 | Additive, but "thin adapter" React components feel foreign to PatternFly users. |
| Maintenance | 4 | Lowest duplication in theory. |
| AI-friendliness | 4 | Strong HTML target and runnable examples. |
| Accessibility risk | 3 | A single imperative JS layer that drives the DOM conflicts with React reconciliation and SSR hydration, so accessibility bugs move into adapter edge cases. |
| Browser risk | 4 | Same platform features as Option 4. |
| Time to first component | 2 | The whole behavior layer has to exist before any adapter ships. |
| Learning/reversibility | 2 | The adapter abstraction is load-bearing and hard to remove. |
| **Weighted** | **3.25** | |

### Option 4 (added, recommended): Contract-first foundation, separate rendering layers

**Steelman:** It unifies exactly the layers where duplication is expensive and accessibility-critical:

- the CSS;
- the behavior primitives (each split into a pure state machine plus an optional DOM binding);
- the per-component anatomy contract.

Each framework renders natively: Lit with shadow DOM for marketing, and React with light DOM for applications. Behavior is consumed through Lit `ReactiveController`s[^lit] and React hooks. The anatomy contract is the Figma-to-code target and the documentation source of truth.

| Criterion | Score | Justification |
|---|---|---|
| Breaking/migration | 4 | Additive and prefixed. Each team keeps its own framework idiom. |
| Maintenance | 4 | CSS and behavior are implemented once. Templates are written twice, but only where a component exists in both models. |
| AI-friendliness | 5 | Semantic HTML plus classes is the single target for all models, with metadata generated from the contract. |
| Accessibility risk | 4 | Native-first primitives are audited once. React renders ARIA declaratively, so there is no reconciliation conflict. |
| Browser risk | 4 | The core features are gated well before 2027 (Appendix A). |
| Time to first component | 3 | Static components ship in weeks. Interactive ones wait for their primitive, not for the whole layer. |
| Learning/reversibility | 4 | Lit and React stay as they are. Any layer can be replaced without touching the others. |
| **Weighted** | **4.05** | |

### Option 5 (added): PatternFly-evolved (React + CSS, with RHDS web components adopting PatternFly CSS)

**Steelman:** It builds on the larger installed base. PatternFly's CSS already supports HTML/CSS use, and RHDS web components could adopt it inside their shadow roots. Most consumers see the least change.

| Criterion | Score | Justification |
|---|---|---|
| Breaking/migration | 3 | Easy for PatternFly users, but the RHDS markup and visuals are rewritten. |
| Maintenance | 2 | Behavior lives in React components and is reimplemented in Lit. |
| AI-friendliness | 3 | The HTML target is good, but behavior has no vanilla path. |
| Accessibility risk | 3 | Two behavior implementations. |
| Browser risk | 5 | Conservative. |
| Time to first component | 4 | Starts from existing code. |
| Learning/reversibility | 4 | Familiar to most engineers. |
| **Weighted** | **3.20** | **Partly fails the gate.** |

---

## 3. Ranked recommendation

| Rank | Option | Weighted score |
|---|---|---|
| 1 | **4. Contract-first foundation** | 4.05 |
| 2 | 3. CSS-first, thin adapters | 3.25 |
| 3 | 5. PatternFly-evolved | 3.20 (partial gate failure) |
| 4 | 2. Web-component-first | 2.95 |
| — | 1. Tokens only | 3.30, but fails the gate |

**Decisive tradeoff:** We accept writing templates twice in exchange for each framework rendering natively. That buys React SSR, forms, refs and hydration without workarounds, and keeps the "thin adapter" abstraction (Option 3's main failure mode) out of the critical path.

**What unification buys beyond tokens**, given that parity isn't the goal:

1. **Maintenance:** a visual or state fix lands once, in CSS that all three models consume.
2. **Accessibility consistency:** keyboard, focus and announcement logic is audited once per primitive, not once per component per library.
3. **Coherence for humans and agents:** one anatomy contract per component produces the HTML example, the custom-element manifest, React prop types and agent-readable docs.

**Strongest argument against:** Lit and JSX templates of the same component *will* drift unless conformance is enforced mechanically. If the organization won't fund that enforcement, Option 4 turns back into two libraries with a shared stylesheet.

---

## 4. Unit of unification

**Answer: a shared foundation with separate components.** Three things are unified: tokens, styling primitives (the CSS) and behavior primitives. Per-component contracts are unified **only when the behavior is genuinely the same**. A marketing card and an application card are two contracts that share CSS primitives. A disclosure is one contract used everywhere.

Why not unify whole component implementations? Because the statement makes parity optional. A single implementation per component would force the larger feature set (the application variant) onto both audiences, or force framework-agnostic rendering onto React applications. Neither earns its cost.

**Behavior primitives** are written in plain TypeScript, in two parts:

- `machine` is pure and has no DOM. It holds state, transitions and the ARIA attributes to emit.
- `bind(el)` is optional. It attaches focus handling, roving tabindex, dismissal and keyboard handling.

Lit consumes them through a controller. React consumes the `machine` through a hook, renders the ARIA itself, and uses `bind` only for focus and events. HTML/CSS consumers call `bind` directly from a CDN module. Native elements come first: `<dialog>`, `popover` and `inert` remove whole categories of custom JavaScript.[^popover][^inert]

**How the CSS crosses light and shadow DOM**

- **Authoring.** CSS is written once per component and targets contract classes and attributes (for example `.x-card`, `.x-card__body`, `[aria-expanded="true"]`). Tokens are custom properties, which inherit through shadow boundaries.
- **Light DOM (HTML/CSS and React).** Components ship as plain `.css` files.
- **Shadow DOM (web components).** The build emits each file a second time as a JS module that exports a single constructed `CSSStyleSheet`, which every instance adopts through `adoptedStyleSheets`. One parsed sheet is shared by all shadow roots.[^ads] The shadow template renders the same contract classes. I'm not using CSS module script imports because Firefox doesn't support them (unverified).
- **What changes visually between models: nothing by default**, since it is the same CSS and the same tokens. What differs is *customization*:
  - Light-DOM consumers can override any class.
  - Shadow-DOM consumers can override only through tokens, custom properties and `::part`.
  - Page-level resets don't reach shadow internals, while slotted content keeps page styles.

  This is a documented guarantee, not a defect.

**Bundling and leak prevention.** CSS ships **per component**, plus a convenience aggregate bundle for CDN and agent use. Three mechanisms keep scope tight:

1. **Every selector is rooted in a component class.** Bare element selectors exist only in an opt-in base sheet.
2. **Behavior-dependent styles key on state the behavior sets** (`aria-expanded`, `aria-selected`, `:popover-open`, or `:state()` for web components[^state]), never on presentational classes. A component that doesn't implement a behavior never emits that state, so the styles can't apply.
3. **Model-specific and feature-specific styles live in separate files.** For example, `card.app.css` (selection, actions) loads only where the application card exists, and the Lit marketing card never adopts it.

`@scope` would tighten this further. I'm not depending on it until it clearly passes the gate.

---

## 5. Top three risks

| Risk | Likelihood | Impact | Mitigation | Early warning |
|---|---|---|---|---|
| **R1. Lit and React templates drift**, so the system forks silently | High | High | Machine-readable anatomy contract per component. A conformance check renders both implementations and compares the class set and accessibility tree. One owner for both implementations of a component. | A fix merged in one implementation without the other, or a conformance diff left unresolved for more than one sprint. |
| **R2. Behavior primitives conflict with frameworks** (reconciliation, hydration, Lit lifecycle) | Medium | High | Machine/binding split; React never lets `bind` mutate attributes React owns. Prove it on the three hardest primitives (dialog, menu, tabs) before scaling. | A React hook larger than about 150 lines, hydration warnings, or `bind` needing per-framework branches. |
| **R3. CSS collisions in mixed PatternFly v5/v6/RHDS pages** | Medium | Medium | A unique, major-versioned class and tag prefix (the same pattern as PatternFly's `pf-v5-`/`pf-v6-`).[^pf] Component CSS is **unlayered**, with single-class specificity. The optional base/reset sheet sits inside `@layer` so it always loses to PatternFly. Unlayered styles beat layered ones, so a layered component sheet would lose to PatternFly's unlayered resets.[^layer] | Visual regressions in the coexistence harness, or consumers adding `!important`. |

---

## 6. Migration sketch

| Phase | Ships | Coexistence mechanism | Done when |
|---|---|---|---|
| **0. Foundation (wk 0–6)** | Token pipeline output, CSS architecture, contract schema, two primitives (disclosure, dismissable layer) | Prefixed classes and tags; coexistence harness page with PatternFly v5, PatternFly v6 and RHDS loaded together | Harness renders with zero cross-system style changes. Contract generates HTML example, metadata and docs. |
| **1. MVP (wk 6–16)** | 7 components (§7) across the models where they make sense | Additive: drop in next to PatternFly or RHDS in a single region of the page | One product and one marketing page run an MVP component in production, with an accessibility audit passed. |
| **2. Expansion (Q2–Q4)** | Components in overlap order: shared-behavior components first, then model-specific ones | Component-by-component replacement inside existing applications. Tenant apps adopt independently because of the prefixes. | Most new feature work in pilot products uses the new system. |
| **3. Sunset alignment (≥12 months)** | Migration guides and codemods for the most-used PatternFly components | PatternFly v5/v6 and RHDS remain supported per the working assumption | Both legacy systems are in maintenance-only mode. |

**Two versions of the new system in one page.** The custom-element registry is global. Tags carry the major version, and a define-guard prevents double registration. Scoped registries are not a dependency because they haven't passed the gate (unverified).

---

## 7. MVP and cost

**MVP (end of Q1, slipping no later than mid-Q2):**

- **Components:** Button, Label/Badge, Card (marketing and application as two contracts), Accordion, Tabs, Modal, Dropdown menu.
- **Behavior primitives:** disclosure, roving focus, dismissable layer, menu keyboard, live announcer, positioning (Floating UI fallback until anchor positioning passes the gate).
- **Delivery:** CDN-runnable single-file examples, a React playground, and generated metadata plus agent docs.

| Workstream | Engineer-weeks |
|---|---|
| CSS architecture and build (dual `.css`/`CSSStyleSheet` output, prefixing, layers) | 6 |
| Behavior primitives (6) and accessibility audit | 14 |
| Anatomy contract schema and generators (manifest, prop types, agent docs) | 6 |
| Components: 7 × about 5 (CSS 1.5, Lit 1.5, React 1.5, accessibility 0.5) | 35 |
| Coexistence harness (PatternFly v5/v6/RHDS) | 4 |
| CDN publishing, runnable examples, playground | 5 |
| Architecture and program coordination | 6 |
| **Total** | **≈ 76** (about 5–6 engineers over 14–16 weeks) |

**Rough cost to v1 (assumption: about 110 unique components after overlap):** about 3–4 engineer-weeks per component once the primitives exist, roughly 350–450 engineer-weeks.

**Relative cost by option:**

| Option | MVP cost |
|---|---|
| 1 | about 0 |
| 5 | about 0.7× |
| 2 | about 0.8× |
| 4 | 1× |
| 3 | about 1.1× (the whole behavior layer must come first) |

**Non-goals for the MVP:** data tables, tree views, combobox and typeahead, form validation framework, SSR for web components, `@scope` and anchor positioning, codemods, and migrating any existing component.

---

## 8. HTML/CSS mandate: keep, but narrowed

- **Keep:** every component's CSS is HTML/CSS-consumable by construction, so there is no extra cost. Its markup contract *is* the Figma-to-code target.
- **Narrow:** the support guarantee covers static components and components whose behavior is native HTML or comes from our published vanilla primitives. Application-heavy interactive components (data tables, tree views) are labeled **React-only** or **web-component-only**.
- **Gained:** agents and non-React tenant apps get a stable target, and the HTML/CSS model never carries unsupported accessibility promises.
- **Lost:** "write your own JavaScript" support for complex widgets.

---

## 9. Assumptions and open questions

**Facts (from the statement):**

- RHDS is Lit with shadow DOM and about 48 components. PatternFly is React plus separate CSS with about 90 components.
- Mixed PatternFly major versions exist in one application.
- Legacy support is assumed for at least a year.

**Assumptions:**

| Assumption | How sensitive the recommendation is to it |
|---|---|
| About 110 unique components after overlap. | Low: it changes v1 cost, not the choice. |
| Most application consumers use React 18 or 19 and need SSR or hydration. | **High**: if they don't, Option 2 rises. |
| Both teams can staff about 6 engineers for the MVP. | Medium: it affects timing only. |
| Lit and React templates are 10–20% of per-component effort. | **High**: if they are 50% or more, Option 3 wins. |

**Open questions:**

1. How many PatternFly consumers render server-side?
2. Is the HTML/CSS mandate driven by specific non-React frameworks?
3. Who owns conformance enforcement?
4. Must the new system itself support two majors in one page?

---

## 10. What would change my mind

- **A spike shows one imperative behavior layer driving React cleanly** (no hydration issues, adapters under 50 lines): switch to **Option 3**.
- **Telemetry shows most application consumers would accept React 19 native custom elements without SSR**, and Reference Target ships in all four browsers: switch to **Option 2**.
- **The organization won't fund conformance tooling for R1:** prefer **Option 3**, accepting the adapter risk over silent forking.

---

## 11. Appendix

### A. Browser-support basis

These are stable-release versions as I recall them. Verify against MDN/caniuse before committing.

| Feature | Chrome | Firefox | Safari | Gate status, Q1 2027 |
|---|---|---|---|---|
| Constructable stylesheets / `adoptedStyleSheets`[^ads] | 73 | 101 | 16.4 | Pass |
| Cascade layers `@layer`[^layer] | 99 | 97 | 15.4 | Pass |
| `ElementInternals` / form-associated[^ei] | 77 | 98 | 16.4 | Pass |
| Declarative shadow DOM | 111 | 123 | 16.4 | Pass |
| CustomStateSet `:state()`[^state] | 125 | 126 | 17.4 | Pass |
| Popover API[^popover] | 114 | 125 | 17 | Pass |
| `inert`[^inert] | 102 | 112 | 15.5 | Pass |
| `:has()` | 105 | 121 | 15.4 | Pass |
| `@scope` | 118 | ~146 (unverified) | 17.4 | Likely pass; not depended on |
| CSS anchor positioning | 125 | unverified | 26 (unverified) | Not depended on |
| Cross-root ARIA / Reference Target[^xroot] | Not cross-browser | — | — | Fail |
| Scoped custom element registries | Partial (unverified) | — | — | Fail |

### B. Per-component cost assumption

| Task | Engineer-weeks |
|---|---|
| CSS against the contract | 1.5 |
| Lit template and controller wiring | 1.5 |
| React component and hook wiring | 1.5 |
| Accessibility review | 0.5 |

Model-specific components drop one rendering line. Later components reuse primitives, so the average falls to about 3–4 engineer-weeks.

### C. Sources

[^react19]: React 19 release notes, custom element support: https://react.dev/blog/2024/12/05/react-19
[^xroot]: WICG Reference Target / cross-root ARIA explainer (status: not shipped cross-browser, unverified as of writing): https://github.com/WICG/webcomponents/blob/gh-pages/proposals/reference-target-explainer.md
[^ads]: MDN, `Document.adoptedStyleSheets` / `ShadowRoot.adoptedStyleSheets`: https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot/adoptedStyleSheets ; https://caniuse.com/mdn-api_document_adoptedstylesheets
[^ei]: MDN, `ElementInternals`: https://developer.mozilla.org/en-US/docs/Web/API/ElementInternals
[^lit]: Lit Reactive Controllers: https://lit.dev/docs/composition/controllers/
[^popover]: web.dev, Popover API is Baseline (April 2024): https://web.dev/blog/popover-api ; MDN: https://developer.mozilla.org/en-US/docs/Web/API/Popover_API
[^inert]: MDN, `inert`: https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/inert
[^state]: MDN, `CustomStateSet`: https://developer.mozilla.org/en-US/docs/Web/API/CustomStateSet
[^layer]: CSS Cascading and Inheritance Level 5, §6.4 (unlayered styles take precedence over layered ones for normal declarations): https://www.w3.org/TR/css-cascade-5/#cascade-layering ; https://caniuse.com/css-cascade-layers
[^pf]: PatternFly versioned class prefixes (`pf-v5-`, `pf-v6-`): https://www.patternfly.org/get-started/upgrades
