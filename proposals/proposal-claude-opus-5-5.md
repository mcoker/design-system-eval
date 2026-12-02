# Proposal: One CSS Contract, One Behavior Core, Thin Adapters

*Author: claude-opus-5-5. Date: 2026-12-01. Independent review.*

## 0. Executive summary

**Recommendation:** Path 5 (CSS-first shared foundation), built to a specific design. The unit of unification is a **per-component markup-and-class contract**: one stylesheet per component, plus a small set of **framework-free behavior controllers** (plain TypeScript). Web components and React components are thin adapters that render the same contract. Web components use shadow DOM by default and adopt the *same* stylesheet. Form controls, and anything that needs ARIA references *into* the component, use light DOM instead. The styles deliverable is **narrowed, not dropped**. It fully supports static and natively interactive components (`<dialog>`, `<details>`, `popover`). JS-dependent widgets get no CSS-only support. HTML consumers use the web component for those.

**Decisive reason:** this is the only path where the accessibility-critical logic exists once and the agent-facing target exists once. That target is semantic HTML + design-system classes + tokens. It also leaves Drupal and plain-HTML consumers with something they can use without a rewrite. Shadow-DOM-first fails the second condition. Cross-root ARIA (`referenceTarget`) currently ships only in Chrome 152. React-first fails the third.

**Confidence:** medium. The architecture call is high-confidence. The cost estimate is medium because it depends on team size and on how much the components overlap.

---

## 1. Review of the problem statement

| Gap | Why it matters | Resolution |
|---|---|---|
| **"One experience" is undefined** | It decides whether marketing and product versions of a component may differ | I define it as: same tokens, same keyboard/focus/announcement model per concept, and same visual output for the same configuration. It does **not** require the same component inventory on every surface. |
| **Marketing vs. product divergence is "under test"** | It decides the consolidation rate | **Position: one normative contract per concept.** A marketing card is the card contract with fewer optional regions. It is not a separate component. A component stays specific to one model only if the concept has no consumer on the other surface (for example, a hero vs. a bulk-action toolbar). That rule goes into a per-component decision record. |
| **What "styles" must guarantee** | The charter requires styles, but a JS behavior layer is optional | Styles guarantee **static rendering and native-HTML behavior only**. CSS for JS-dependent states is gated on an attribute that only the controllers write. Without JS, a component degrades to a static, accessible fallback, never to a fake widget. |

---

## 2. Per-option evaluation

Weights: Migration 20, Maintenance 20, AI 15, A11y risk 15, Browser 10, Time-to-first 10, Learning/reversibility 10. A higher score is always better (5 = lowest risk or cost). All paths pass the gate. Path 4 passes only by relying on light-DOM hoisting escape hatches.

**P1 Tokens + targeted bridges.** *Steelman:* Two mature systems already serve their audiences. The real friction is visual drift and wrapper seams, and tokens plus a few bridges fix most of that at a fraction of the cost. Nothing breaks, and the money goes to product work instead of a third system.

**P2 React-first behavior core.** *Steelman:* Most product usage is PatternFly React. Authoring in React puts the best a11y tooling (React Aria-style hooks) where most users are. Agents generate React well. Adapters can be added later for the long tail.

**P3 Light-DOM WC-first.** *Steelman:* Custom elements work in every host, including Drupal, React 19, and plain HTML. Light DOM keeps a standalone stylesheet and avoids all cross-root ARIA problems. Markup stays inspectable and patchable.

**P4 Shadow-DOM WC-first.** *Steelman:* Encapsulation ends style patching in hostile hosts. RHDS already has about 48 Lit components and the team expertise. A restricted customization surface (slots, `::part`, custom properties) keeps APIs small, stable, and agent-predictable.

**P5 CSS-first shared foundation (as designed here).** *Steelman:* CSS and behavior are the only two things that genuinely need to be identical across models. Make those the source of truth and keep adapters thin. Each consumer gets the most native form for its host, and the contract outlives any framework choice.

**P6 External headless foundation (for example Zag.js).** *Steelman:* Well-tested, framework-agnostic state machines for complex widgets already exist ([Zag](https://zagjs.com)). Wrapping one behind an internal contract avoids re-solving combobox and menu keyboard models. The internal contract keeps it swappable.

**P7 (added) PatternFly-next as the spine.** *Steelman:* PatternFly already ships class-based standalone CSS (`pf-v6-c-*`) and has the larger catalogue and user base. Make the next PatternFly major the unified system, generate web components over its CSS, and retire RHDS components onto it. This is the shortest path to scale.

**P8 (added) Single-source compiler (for example [Mitosis](https://github.com/BuilderIO/mitosis)).** *Steelman:* Author each component once in a neutral format and compile to React, Lit, and HTML. Parity in maintenance comes from tooling instead of discipline.

| Path | Migr. | Maint. | AI | A11y | Browser | Time | Learn | **Weighted** |
|---|---|---|---|---|---|---|---|---|
| P1 | 5 – nothing changes | 2 – ~138 components in two codebases forever | 2 – two vocabularies for agents | 2 – inconsistent behavior persists | 5 – no new features | 5 – tokens only | 5 – no new skills | **3.50** |
| P2 | 3 – Drupal/RHDS consumers bear it | 3 – React core + weaker adapters | 3 – React great, HTML target weak | 3 – strong in React, adapters lag | 5 – none | 4 – PF team ready | 3 – RHDS team retrains; React lock-in | **3.30** |
| P3 | 4 – CSS remains | 3 – manual light-DOM child management, no slots | 4 – inspectable markup | 4 – no cross-root issues | 4 – mature APIs | 3 – new base | 3 – new idioms; fairly reversible | **3.60** |
| P4 | 2 – non-React hosts rewrite templates | 3 – one stack, many escape hatches | 3 – runnable, but opaque internals and no HTML+class target | 2 – inward ARIA references not cross-browser | 3 – leans on style queries and anchor positioning | 4 – RHDS base exists | 3 – lock-in to shadow model | **2.75** |
| **P5** | 4 – CSS kept for static and native components | 4 – one CSS, one behavior core, thin adapters | 5 – semantic HTML + classes + tokens *is* the target | 3 – CSS consumers can hand-author bad markup | 4 – sticks to Baseline+6 months | 3 – foundation first | 4 – CSS/TS outlive frameworks | **3.90** |
| P6 | 4 | 3 – external roadmap and upgrade churn | 3 | 4 – proven machines | 4 | 3 | 3 – dependency lock-in | **3.45** |
| P7 | 3 – RHDS consumers move | 3 – inherits PF surface | 4 – class CSS exists | 3 | 5 | 4 | 4 | **3.55** |
| P8 | 3 | 2 – compiler becomes a product | 3 | 3 – per-target a11y bugs | 4 | 2 | 2 | **2.70** |

---

## 3. Ranked recommendation

1. **P5 (3.90)** 2. P3 (3.60) 3. P7 (3.55) 4. P1 (3.50) 5. P6 (3.45) 6. P2 (3.30) 7. P4 (2.75) 8. P8 (2.70)

P1 scores close because the rubric does not price "unified." It delivers only part 1 of the charter, so it is the fallback, not the answer. P7 is penalized beyond its score because it is the "blend legacy artifacts" failure mode leadership named.

**Decisive tradeoff:** P5 accepts more up-front foundation work (≈20 engineer-weeks before the first component) and three adapter surfaces. In return, behavior, styling, and agent targets exist once.

**Strongest argument against P5:** CSS-only consumers can write inaccessible markup, so the a11y guarantee is weaker in that mode than with encapsulated components. Mitigation: the styles guarantee covers only static and native-interactive components. Published contracts include required ARIA, and a contract linter (§7) checks it. JS widgets get no CSS-only support.

---

## 4. Unit of unification

**Answer: shared foundation (tokens + per-component CSS contract + behavior controllers), with thin per-model adapters.** Per-component *contracts* are unified for every consolidated concept. Adapter *code* is not shared.

What this buys beyond shared tokens:
- **Maintenance:** about 1 CSS file and 0–1 controller per concept, instead of 2–3 independent implementations.
- **A11y consistency:** keyboard, focus, and ARIA state logic lives in one controller with one test suite. Adapters call it, so a fix to the tabs controller fixes React and web components together.
- **AI coherence:** one published markup contract per concept, plus machine-readable metadata: Custom Elements Manifest, React prop JSON, and DTCG tokens ([DTCG](https://www.designtokens.org/)). That gives Figma-to-code generators one target.

**How CSS crosses light and shadow DOM:**
- Each component's CSS is written against **classes on internal elements**, never `:host` or tag selectors. It ships as one file per component, wrapped in `@layer ds`.
- *HTML/light DOM:* load the file and author the markup.
- *Shadow-DOM web components:* render the identical internal markup and `adoptedStyleSheets` the identical file, using one constructable `CSSStyleSheet` per page.
- *Tokens:* custom properties inherit through shadow boundaries, so one token file at `:root` serves every model.
- *React:* renders the same markup and imports the same file.

**Light DOM vs. shadow DOM for web components (rule, not taste):**
- **Shadow DOM** when every ARIA relationship resolves inside the shadow root or *outward* into light DOM. Outward reflected references (`ariaLabelledByElements`) are Baseline since April 2025.
- **Light DOM** (the custom element enhances consumer-authored native markup) when an *inward* reference is needed, such as an external `<label for>` or `aria-describedby` pointing at the component, or when native form participation matters. `referenceTarget` ships only in Chrome 152 and is behind flags in Firefox and Safari, so it fails the six-month rule.
- Estimate: about 25–30% of concepts need light DOM (form fields, tooltip trigger relationships, some composite widgets).

**Customization surface:**
- **Guaranteed:** documented component-level custom properties and named slots.
- **Allowlisted:** `::part` only on documented parts, at most 3 per component.
- **Refused:** styling internal classes from outside a shadow root, and `!important` overrides of light-DOM contracts.
- **New hooks:** consumers request them through a public issue template with a use case. Requests are triaged on a fixed cadence and land as a new token or part, never as an ad-hoc selector.

**Bundling and leak scoping:**
- CSS ships **per component**, plus a generated all-in-one convenience bundle.
- Two mechanisms keep model-specific styles from leaking:
  1. **Behavior gating.** Selectors for JS-dependent states require an attribute the controller writes, for example `[data-ds-ctl~="tabs"]` in light DOM, or custom states via `:state()` in web components. A component without the controller never matches.
  2. **Donut scoping** with `@scope (.ds-card) to (.ds-card__content)`. It keeps component rules out of nested consumer content and nested components. `@scope` has been Baseline since Firefox 146 (2025-12-09).
- Web-component-only styles (for example host display) live in a separate `*.wc.css` that only the web component adopts.

---

## 5. Top three risks

| Risk | Likelihood | Impact | Mitigation | Early-warning signal |
|---|---|---|---|---|
| **Adapter drift:** React and web components diverge from the contract | Medium | High | Shared visual-regression and axe/keyboard test fixtures run against all three renderings of each example. Release is blocked on diffs. | A rising count of per-adapter CSS overrides or adapter-only bug fixes |
| **Custom-element collisions in plugin surfaces** (two system versions on one page) | High | Medium | Define-if-absent guard; the host shell provides the runtime; scoped custom element registries once they meet the six-month rule (unverified status) | `NotSupportedError: already defined` in plugin telemetry |
| **Under-resourced foundation:** pressure to ship components before controllers and contracts are stable | Medium | High | Gate component work on 3 controllers + linter shipping; time-box the foundation at 6 weeks | Components merged with inline keyboard handling instead of controllers |

---

## 6. Migration sketch

| Phase | Window (assumed) | Ships | Coexistence | Done when |
|---|---|---|---|---|
| 0 Foundation | Dec–Jan | Token source + outputs; CSS layer/scope conventions; 3 controllers; contract linter; metadata pipeline | New prefix, distinct from `pf-v5-`, `pf-v6-`, `rh-`. All CSS in `@layer ds`. Opt-in bridge files map PF v5/v6 and RHDS variables to the new token values. | Token output renders correctly in one PF v5 + v6 test app and one Drupal page |
| 1 MVP | Feb–Mar | 8 components × 3 models | Proven in a single test page that loads PF v5, PF v6, RHDS, and the new system together | Two pilot teams (one console, one Drupal) ship to production |
| 2 Expand | Q2–Q3 | Overlays (tooltip, menu, select), once anchor positioning is proven or a Floating UI fallback is in place; about 25 consolidated concepts total | Same | 50% of new priority experiences use the new system |
| 3 Converge | Q4+ | Per-concept decision records; RHDS/PF component deprecations announced component by component | Legacy versions frozen, not removed | No new adoption of deprecated legacy components |

Coexistence specifics:
- Collisions are prevented by prefix, not by cascade luck. Unlayered PF CSS can still win only for *inherited* properties.
- Each component root therefore resets `font`, `box-sizing`, and `line-height` from tokens.

---

## 7. MVP and cost

**MVP (end of Q1 2027):** button, card, alert, label/badge, text field (light DOM), disclosure/accordion (native `<details>`), dialog (native `<dialog>`), and tabs (controller). These span static, native-interactive, and JS-behavior components. Each ships in CSS, web component, and React form, with runnable single-file CDN examples.

| Workstream | Engineer-weeks |
|---|---|
| Token source, build, PF v5/v6/RHDS bridge outputs | 6 |
| CSS architecture (layers, scope, gating, reset, build) | 5 |
| Behavior core: roving focus, dismiss/escape, tabs, dialog glue | 8 |
| Contract linter (required ARIA/structure in authored HTML) | 4 |
| Components: 6 simple × 4 + 2 complex (tabs, text field) × 6 | 36 |
| AI surface: CEM, prop JSON, DTCG, agent docs, runnable examples, Figma mapping | 6 |
| A11y audit with assistive technology (NVDA/JAWS/VoiceOver) | 4 |
| Coexistence harness (PF v5 + v6 + RHDS page) | 3 |
| Pilot support | 4 |
| Tech lead / design liaison | 6 |
| **Total** | **≈ 82 (≈6–7 engineers for one quarter)** |

**Non-goals for the MVP:**
- Overlays that need positioning
- A JS behavior layer for CSS-only consumers
- SSR / Declarative Shadow DOM
- Migrating existing products
- Legacy prop parity
- Data-heavy components (table, tree)
- Theming beyond Felt

---

## 8. HTML/CSS mandate

**Narrow.**
- **Kept:** a standalone, per-component stylesheet for static and native-interactive components, plus published markup contracts. This is exactly the Figma-to-code target.
- **Narrowed:** JS-dependent widgets (tabs, menus, combobox, select) have no supported CSS-only form. HTML consumers use the web component.
- **Gained:** no unsupported, half-accessible "bring your own JS" widgets, and a WCAG guarantee that holds in every supported mode.
- **Lost:** Drupal teams cannot hand-roll those widgets with design-system styling.
- **Who absorbs the cost:** the system team, which provides web components usable from any template. Consumers do not absorb it. This is far cheaper for consumers than Path 4's full narrowing (Appendix B).

---

## 9. Assumptions and open questions

**Facts (from the statement):**
- RHDS has about 48 Lit/shadow-DOM components; PatternFly has about 90 React components with separate CSS.
- PF v5 and v6 coexist in some apps.
- WCAG 2.2 AA and the six-month browser rule apply.

**Facts (external, cited in the appendix):**
- `@scope` Baseline 2025-12
- Container style queries, custom properties only: Firefox 151 (2026-05-19)
- Anchor positioning: Firefox 147 (2026-01), but the composite feature is still "limited" in web-features
- `referenceTarget`: Chrome 152 only

**Assumptions (sensitivity in parentheses):**
- 6–7 engineers are available (high: halving it moves the MVP to Q2).
- About 40–50% of RHDS concepts overlap with PatternFly (medium).
- Product consoles are mostly client-rendered (low).
- Plugin hosts can provide a shared runtime (medium).

**Open questions:**
- How many non-React properties consume PF CSS directly, and how many template patterns each?
- Do plugin hosts load components per plugin or per shell?
- What is the SSR requirement for marketing pages?
- Will the working group accept "same behavior, not same inventory" as the definition of "one experience"?

---

## 10. What would change my mind

- **`referenceTarget` reaches Firefox and Safari stable, then six months pass:** shadow-DOM-by-default becomes safe everywhere, and P4's a11y score rises. I would still keep the stylesheet contract.
- **An inventory shows fewer than about 10 non-React properties consume PF CSS directly:** the CSS deliverable matters less, and P3 or P4 move up.
- **Overlap turns out below about 25%:** consolidation buys little, and P1 becomes the right answer.
- **A 2-week spike shows Zag's machines integrate cleanly with Lit and React:** I would fold P6 into the behavior core instead of writing controllers.

---

## 11. Appendix

### A. Sources
- `@scope` in Firefox 146, 2025-12-09: https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/146 ; Baseline: https://web.dev/blog/web-platform-12-2025
- Anchor positioning:
  - Firefox 147, 2026-01-13: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/anchor-name
  - web-features still lists the composite feature as "limited": https://web-platform-dx.github.io/web-features-explorer/features/anchor-positioning/ . The sources conflict, so I treat anchor positioning as **not yet a foundation**.
- Container style queries, Firefox 151: https://bugzilla.mozilla.org/show_bug.cgi?id=2030645 ; https://caniuse.com/css-container-queries-style
- `referenceTarget` (Chrome 152 only; Firefox and Safari flagged): https://web-platform-dx.github.io/web-features-explorer/features/referencetarget ; Red Hat's own `rh-select` use case is cited on that page.
- Reflected ARIA element properties, Baseline 2025-04-04: https://developer.chrome.com/docs/modern-web-guidance/guides/html/accessible-web-components
- Popover API Baseline 2024, `:state()` / CustomStateSet Baseline 2024: per MDN, *not re-verified for this memo*.
- Scoped custom element registries: shipping status *unverified*.
- Zag.js: https://zagjs.com ; Mitosis: https://github.com/BuilderIO/mitosis

### B. Path 4 consumer migration cost (required estimate)
Formula: properties × template patterns that use PF/RHDS CSS × 0.25–1 engineer-weeks per pattern (rewrite to components, plus QA). With an *assumed* 30 non-React properties × 15 patterns, that is **≈110–450 engineer-weeks borne by consumers**. Agent-written helpers might cut this by an unverified 30–50%.

Under Path 4, about 3–6 concepts would need RHDS-style light-DOM hoisting even with Popover and Dialog available: tooltip, toggletip, select/combobox option references, and form-field help. Each hoisted component breaks the "styles never load outside the shadow root" guarantee, because the hoisted element needs light-DOM CSS.

### C. Contract example (illustrative, not an API)
```html
<link rel="stylesheet" href="https://cdn.example/ds/tokens.css">
<link rel="stylesheet" href="https://cdn.example/ds/card.css">
<article class="ds-card"><h3 class="ds-card__title">Title</h3>
  <div class="ds-card__content">Body</div></article>
```
`<ds-card>` renders the same markup in its shadow root and adopts `card.css`. The React `<Card>` renders it directly.
