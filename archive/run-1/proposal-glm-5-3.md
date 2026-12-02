# Proposal: Unified Design System Architecture (glm-5-3)

## 0. Executive summary

**Recommendation: Option 3, CSS-first with a shared styling + behavior foundation and thin adapters — with light-DOM web components, not shadow DOM.** The decisive reason is that only this option makes the *same component contract* consumable by all three consumption models from one implementation, which is the substrate both the AI-friendly mandate (a published Figma-to-HTML+tokens output contract, runnable single-file examples) and long-run maintenance reduction actually require. Option 1 shares only pixels, not behavior or docs coherence; Option 2 makes the HTML/CSS model a permanent second-class citizen and inherits shadow-DOM friction (form participation, event retargeting, style encapsulation) that PatternFly's application surface cannot absorb. I estimate MVP at roughly 55–75 engineer-weeks across five workstreams, shippable by end of Q1 for a first vertical slice, Q2 for the first production-ready component set. The HTML/CSS mandate should be **kept and narrowed** to the CSS surface plus a small vanilla-JS behavior attach layer. Confidence: **medium-high**.

## 1. Review of the problem statement

Three ambiguities most affected the answer:

1. **"One versioning and documentation surface" vs "no reimplementation of the same primitive" tension.** The statement wants unification but explicitly permits divergent components. I resolved this as: *unify the foundation (tokens, CSS, behavior primitives, per-component behavioral contracts), not the component catalog.* The catalog is allowed to fork where models genuinely diverge.
2. **Whether shadow DOM is required for web components.** The statement describes RHDS as "rendering in the shadow DOM" but never mandates it for the new system. I resolved: light-DOM web components (custom elements without shadow roots, using the shared CSS) are in bounds and are the linchpin of my recommendation. This is the single highest-leverage interpretation in the document.
3. **What "AI-friendly" is weighted against.** It is 15% of the rubric but its language ("Figma-to-code target of semantic HTML plus tokens," "runnable examples") reads as a strategic priority. I treated it as *the* differentiator when options were otherwise close, since Options 1 and 3 are nearly tied on maintenance and cost profiles at 3–5 years.

## 2. Per-option evaluation

### Option 1 — Keep both systems; share only tokens

**Steelman.** The token set delivers most of the *visual* unification value at the lowest cost and risk. Both teams keep their release cadence, APIs, and test suites; nothing breaks; adoption is zero-effort. RHDS and PatternFly audiences genuinely differ (marketing vs. dense application UI), so two libraries is arguably the honest reflection of two problem domains. Component-for-component parity is explicitly not required, so why pay for one library?

| Criterion (weight) | Score | Why |
|---|---|---|
| Breaking impact / migration (20%) | 5 | Nothing breaks; tokens are additive. |
| Long-term maintenance (20%) | 2 | Two libraries, two test suites, two docs, duplicated a11y fixes — the stated core complaint persists indefinitely. |
| AI-friendliness (15%) | 2 | Two naming conventions, two markup shapes, two doc surfaces; no single published Figma-to-code contract. |
| Accessibility risk (15%) | 2 | Duplicated fixes means drift — the classic "fixed in one, not the other" failure. |
| Browser-support risk (10%) | 5 | No new platform surface. |
| Time to first production component (10%) | 4 | Fastest — but it is the *old* systems shipping, not the new one. |
| Learning cost / reversibility (10%) | 5 | Fully reversible. |

**Weighted: 3.35.**

### Option 2 — Web-component-first (Lit, shadow DOM)

**Steelman.** One library, one implementation, framework-agnostic by construction; React support via wrappers or (with React 19) native custom-element rendering; custom elements are stable everywhere and are the most durable component primitive on the web. Shadow DOM gives real style encapsulation, which is exactly what "styles cannot leak" asks for.

| Criterion | Score | Why |
|---|---|---|
| Breaking impact / migration (20%) | 2 | PatternFly's React + light-DOM base (~90 components) is the larger install base; disruption lands on the majority. |
| Long-term maintenance (20%) | 4 | One library — genuinely strong here. |
| AI-friendliness (15%) | 3 | Single-file runnable examples are excellent; but shadow DOM complicates the semantic-HTML output contract (::part vs. classes), and form/ARIA edge cases are harder for generators. |
| Accessibility risk (15%) | 3 | Shadow DOM adds real a11y hazards (form participation, focus, label association, event retargeting) that must be engineered around per component. |
| Browser-support risk (10%) | 4 | Custom elements, shadow DOM, and `::part` are all stable >6 months; ElementInternals form participation is Baseline 2023-ish (see appendix, unverified for the 6-month rule in all four engines). |
| Time to first component (10%) | 3 | Wrappers, SSR, and forms plumbing delay React production use. |
| Learning cost / reversibility (10%) | 2 | Hard for React team to reverse; React-integration pitfalls are a new permanent tax. |

**Weighted: 3.05.**

### Option 3 — CSS-first, built in-house (recommended)

**Steelman.** The layers map one-to-one onto the stated definition of "unified": tokens (shared), CSS primitives (shared), a JS behavior layer implementing DOM/ARIA contracts once, and thin adapters per model. HTML/CSS becomes first-class by construction; React gets native components with real props and events; web components are custom elements. Migration is per-component, and each model gets exactly the guarantees it needs. This is how several durable systems are built (e.g., Bootstrap's CSS + optional JS; Spectrum's headless-adjacent layering is comparable in spirit).

| Criterion | Score | Why |
|---|---|---|
| Breaking impact / migration (20%) | 3 | Additive and incremental, but a genuinely new authoring model for both teams. |
| Long-term maintenance (20%) | 5 | One behavior implementation, one CSS surface, one docs target per component family. |
| AI-friendliness (15%) | 5 | Semantic HTML + classes + tokens is *the* output contract; single-file runnable examples for HTML and WC models; React snippets need only a standard app. |
| Accessibility risk (15%) | 4 | Behavior/keyboard/announcements written once and reused; residual risk in adapter drift, mitigated by contract tests. |
| Browser-support risk (10%) | 4 | Uses custom elements, constructable/adopted stylesheets (Baseline since 2022), `@layer`. Light DOM avoids the riskiest shadow-DOM surfaces. |
| Time to first component (10%) | 3 | Foundation must exist first; first production component lands Q2, not Q1. |
| Learning cost / reversibility (10%) | 3 | Steep initial learning (headless layer is hard), but each adapter is thin and replaceable. |

**Weighted: 4.05.**

### Added option — "CSS-first with an external headless core" (e.g., Base UI / Radix-style primitives as the behavior layer)

**Steelman.** Why write the hardest layer yourself? Reuse a maintained, tested headless library for behavior; keep our CSS and adapters. This cuts the riskiest workstream roughly in half and inherits battle-tested a11y behavior.

It fails on control and fit: external headless libraries are React-centric (weak for the HTML/CSS and WC models), impose someone else's API evolution on our component contracts, and conflict with the statement's explicit "not based on an external headless library" framing for Option 3. License and contribution friction are real but secondary. **Weighted ≈ 3.5** — a legitimate runner-up if timeline pressure becomes acute, and the natural fallback if the in-house behavior layer slips. Scores: migration 3, maintenance 4, AI 4, a11y 4, browser 4, time-to-first 4, learning 4.

## 3. Ranked recommendation

1. **Option 3 — CSS-first, in-house foundation, light-DOM web components. (4.05)**
2. Option 1 — tokens only. (3.35)
3. Added option — external headless core. (~3.5 on paper; ranked below 3 only because of the control/model-coverage problem; ranked above 2.)
4. Option 2 — shadow-DOM web-component-first. (3.05)

**Decisive tradeoff:** Option 3 pays the highest up-front engineering cost (the behavior layer) in exchange for being the only option where the three consumption models consume *one* implementation of styling and behavior. **Strongest argument against:** the behavior layer is the hardest thing to get right, and if it is under-built, the system silently forks into three adapters with divergent behavior — recreating today's problem with a new name. Mitigation in §5.

Note the ranking of 1 vs 3: Option 1 scores well on every *near-term* criterion and poorly on every *structural* one. The 20/20 weights on migration and maintenance roughly cancel; AI-friendliness and accessibility risk — where the differences are structural, not temporal — break the tie.

## 4. Unit of unification

**Unify at tokens, styling primitives, behavior primitives, and per-component *behavioral contracts* — not component implementations.** This is "shared foundation with separate components," defended explicitly:

- A **behavioral contract** is a versioned, machine-readable document per component family (states, keyboard map, ARIA attributes, events, announcements). Where two models implement the same contract, they share one JS implementation in the behavior layer. Where a marketing table and an application table diverge, they are distinct contracts and distinct components that still compose the same CSS primitives.
- What unification buys beyond shared tokens: **one place to fix an a11y bug** (contract tests run against every adapter); **one docs page per contract** consumed by humans and agents in any model; **no duplicate state machines** to drift; and a single published markup shape that makes generated (Figma-to-code) output reviewable and portable. Parity is not the justification — *non-duplication of behavior and a single output contract* is.

**CSS across light and shadow DOM.** Recommendation: ship light-DOM web components by default, so the same global stylesheet serves models (1) and (2) verbatim, and React (3) renders the same markup. Where a component genuinely needs shadow DOM (rare, e.g., design-tool embeds), it uses `adoptedStyleSheets` with the *same* CSS module plus `::part`-based external hooks; visual parity is preserved because the stylesheet is identical, only the delivery mechanism differs. The cost of light DOM — no automatic style encapsulation — is paid back with `@layer` namespacing (below) and is what keeps devtools, SEO, and agent-generated markup simple.

## 5. CSS delivery, bundle shape, and scoping

- **Delivery:** one core CSS file (tokens, reset, shared primitives) plus one file per component family. Apps import core + the families they use. A build-time concatenation produces the single-file bundle used by CDN/no-bundler examples — required for the runnable-examples mandate.
- **Scoping:** every component's styles are wrapped in `@layer <system>.<component>` and scoped under its class (e.g., `.ds-table`) or custom-element name. `::part` is only for shadow-DOM opt-ins. Because each family's layer exists only in its own file, styles for a behavior a component does not implement are simply **never loaded** — leak prevention by construction, not by specificity discipline. Model-specific modifiers (e.g., `data-variant="app"`) are additional files layered after the base family file, so a marketing consumer never pulls application-card CSS.

## 6. Top three risks

| Risk | Likelihood | Impact | Mitigation | Early-warning signal |
|---|---|---|---|---|
| Behavior layer under-built; adapters fork | Medium | High | Contract tests (Playwright + axe) generated *from* the behavioral contract and run against all adapters in CI; contract is the source of truth, adapters are generated/thin where possible | First PR where an adapter implements behavior locally "just this once" |
| HTML/CSS mandate drags scope; CSS-only variants of stateful components (menus, comboboxes) need JS anyway | High | Medium | Narrow mandate: CSS guarantees visuals + static semantics; stateful behavior ships as a small vanilla attach script; React/WC are the blessed paths for interactive components | Repeated requests to make CSS-only parity-complete for interactive components |
| Timeline slip past Q2 erodes organizational support | Medium | High | MVP is a vertical slice (see §7), not breadth; publish the Figma-to-code output contract early (it is cheap and high-visibility) | Foundation workstreams not green by week 6 |

## 7. Migration sketch

- **Phase 0 (Q1):** Token set, CSS architecture (`@layer`, per-family files, single-file bundle), 2–3 pilot component *families* (button, table, menu) through all three adapters; contract-test harness; published markup+tokens output contract. Coexists with everything: new class/element namespace, no shared runtime with v5/v6.
- **Phase 1 (Q2):** First production-ready families; React package on npm with standard build; hosted playground; CDN single-file HTML examples. Adoption begins in new surfaces only.
- **Phase 2 (quarters 3–4):** Breadth (prioritized by consumer demand, not parity); component codemods where a v5/v6 component maps cleanly; RHDS/PatternFly enter maintenance-with-sunset mode per the ≥1-year support assumption.
- **Coexistence with mixed v5/v6 apps:** the new system's CSS is entirely inside its own `@layer` stack and class/element namespace, so it can be loaded into an app running two PatternFly majors without collision — the same property that lets it run alongside RHDS shadow DOM. "Done" per phase = families shipped, contract-tested in all target models, documented once, playground-runnable.

## 8. MVP and cost (by end of Q1, possibly Q2)

**MVP:** tokens + CSS architecture + 3 component families (button, table, menu) in all three models + contract-test harness + output-contract documentation + CDN single-file example page + minimal React package. **Non-goals:** catalog breadth, codemods, theming/i18n/icons (per out-of-scope list), docs platform, versioning policy, dataviz.

| Workstream | Effort (eng-weeks) |
|---|---|
| Token set + CSS architecture | 8–12 |
| Behavior layer + contracts (3 families) | 16–24 |
| React adapter + package | 6–8 |
| Web-component adapter | 4–6 |
| Contract tests + a11y harness | 8–10 |
| Docs-as-code + playground + examples | 6–8 |
| **Total (≈5–7 engineers, one quarter + spillover)** | **48–68** |

## 9. HTML/CSS mandate

**Keep, narrowed.** Keep: the CSS surface is guaranteed complete for visuals and static semantics in every component, and is the substrate the other two models render anyway — it is nearly free given Option 3. Narrow: interactive behavior in the HTML/CSS model ships as an optional, framework-free attach script (a few KB), not as parity-complete pure-CSS interactivity. **Gained:** the mandate stops being a tax on component design (no contorting behavior to be CSS-expressible). **Lost:** the purist "CSS only, no JS" story; replaced by "no build step, no framework" — which is what the runnable-examples and no-bundler requirements actually demand.

## 10. Assumptions and open questions

**Facts:** custom elements, shadow DOM, `::part`, constructable/adopted stylesheets, and `@layer` are Baseline (widely available) features; sources in appendix. React 19 renders custom elements with attribute/property handling natively (React <19 needs wrappers for events/props).

**Assumptions:** (a) both teams are staffed ~5–7 engineers combined for this work; (b) ≥1-year support for old versions holds; (c) light-DOM web components satisfy the "web components" consumption model (interpretation, not fact); (d) the new name implies a new namespace with no backward-compat constraint on class names. Sensitivity: if (a) is half true, use the external-headless fallback for the behavior layer and keep everything else.

**Open questions:** Is shadow DOM *required* for any consumer? What is the real distribution of HTML/CSS-only consumers vs. React? Does any major consumer require SSR of web components (affects adapter design)?

## 11. What would change my mind

1. Evidence that a large share of PatternFly consumers need shadow-DOM-grade style isolation (third-party content inside their apps) — flips toward Option 2.
2. A staffing or timeline cap below ~40 engineer-weeks for the foundation — flips toward Option 1 (tokens only) for now, revisited later.
3. A credible audit showing external headless libraries now cover HTML and WC models as first-class targets — flips toward the added option.

## Appendix — sources and notes

- Web Platform status (caniuse.com / web.dev/baseline): Custom Elements and Shadow DOM — Baseline since 2018–2020; `::part()` — Baseline since 2020; Constructable Stylesheets / `adoptedStyleSheets` — Baseline (Chrome 73, Firefox 101, Safari 16.4); `@layer` — Baseline since late 2022. All exceed the 6-month-stable rule. *(Unverified against today's exact Baseline dates; check before committing.)*
- ElementInternals form participation: Firefox support landed in 2023 (unverified for the 6-month rule) — one reason light DOM is recommended.
- React 19 custom-element support: React team blog, "React 19" (2024) — native prop/attribute handling for custom elements (unverified current status).
- RHDS/PatternFly descriptions, component counts (~48 / ~90), and the parity-optional framing are taken from the problem statement, treated as authoritative facts.
- Effort estimates are relative engineer-week judgments grounded in the stated team composition; no external benchmark.
