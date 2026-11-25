# Unified design system: share primitives, not renderers

## 0. Executive summary

Recommend **option 3: an owned CSS and behavior foundation with native React, Lit/shadow-DOM, and HTML/vanilla-JS adapters**. Keep HTML/CSS. Share styling and complete behavior primitives; do not mandate identical components or features.

The decisive reason is **fix propagation**: one correction to focus handling, keyboard navigation, or an ARIA-state calculation should reach every component consuming that primitive without rebuilding its behavior in another renderer. Tokens alone cannot deliver this; forcing product React through web components introduces a different integration burden without eliminating the HTML implementation.

Authorize a bounded, 42–60 engineer-week MVP, not a catalog rewrite. Deliver a production vertical slice first, prove mixed-PatternFly coexistence, then expand only after measuring adapter cost. Confidence: **medium**; the principal uncertainty is how much existing behavior is genuinely reusable across rendering and DOM boundaries.

## 1. Review of the problem statement

| Ambiguity/gap | Resolution |
|---|---|
| Candidate 1 conflicts with the stipulated shared foundation. | Treat the definition of “unified” as a gate; retain option 1 as an explicitly noncompliant comparator. |
| “Semantic HTML” portability versus shadow internals and JSX. | Require a canonical semantic recipe plus model mappings, not byte-identical author markup. Otherwise the stated web-component model contradicts the output target. |
| Quarter, staffing, and consumer environments are unspecified. | Assume next Q1/Q2, 2027; estimate effort separately from elapsed time. Validate React/SSR versions and deployment constraints before implementation. |

## 2. Per-option evaluation

Scores are architectural judgments, not measured outcomes. **5 is best**, including lowest risk/cost. Gates assess structural fit; all passing options still require browser and accessibility acceptance evidence.

### Option 1 — Keep both; share tokens

This preserves each team's established rendering expertise and lets adopters receive token changes without replacing components. It avoids imposing application requirements on marketing components or vice versa. It is the fastest continuity strategy while both legacy systems need support. However, it deliberately retains duplicate behavior ownership and fails the required shared-foundation gate.

### Option 2 — Web-component-first

One primary shadow-DOM renderer can concentrate implementation work and insulate internals from host styles [S2]. React's current documentation supports custom-element properties and events, so wrappers are not inherently impossible [S3]. This is compelling where consumers accept custom elements as the primary integration boundary. To pass the HTML mandate, however, it must also expose shared CSS and extract the same behavior controllers for vanilla HTML; a CSS-only facade is insufficient for interactive widgets [S4].

### Option 3 — Owned CSS/behavior foundation

HTML authors receive semantic recipes and CSS, React keeps native rendering, and Lit retains shadow encapsulation. Shared controllers can own interaction policy while adapters translate rendering and lifecycle. Distinct application and marketing components remain legitimate consumers of smaller common primitives. The cost is creating and enforcing that boundary; “thin adapters” are an outcome to demonstrate, not an assumption.

### Option 4 — External-kernel foundation (added)

Use the same three deliveries as option 3, but adopt an external headless interaction kernel, such as Zag, behind an owned compatibility boundary. Zag documents unstyled, framework-agnostic state machines and keyboard/ARIA/focus handling [S1]. Reusing these could avoid substantial initial interaction work and bring upstream fixes. Its advertised adapters do not establish our vanilla/Lit, six-month-browser, or accessibility guarantees; integration, dependency review, and replacement risk remain ours.

| Criterion | Weight | 1: Tokens only | 2: WC-first* | 3: Owned foundation | 4: External kernel |
|---|---:|---|---|---|---|
| Constraint gate | — | **Fail:** no shared primitives | Pass only with HTML controllers/CSS | Pass | Pass with owned adapters |
| Breaking/migration | 20% | **5:** existing consumption | **3:** product integration changes | **4:** additive native adoption | **4:** additive native adoption |
| Maintenance | 20% | **1:** duplicate behavior persists | **3:** primary renderer plus HTML surface | **4:** one primitive, multiple renderers | **3:** shared kernel plus upstream boundary |
| AI-friendliness | 15% | **2:** competing contracts remain | **4:** runnable tags; HTML mapping extra | **5:** canonical recipes and native mappings | **5:** same owned output contract |
| Accessibility risk | 15% | **3:** existing knowledge, divergent fixes | **3:** shadow/integration review required | **3:** new controllers need validation | **3:** vendor claims need validation |
| Browser risk | 10% | **5:** least new platform surface | **4:** shadow/React compatibility work | **4:** conservative owned feature set | **3:** transitive feature dependencies |
| First production component | 10% | **5:** token delivery first | **3:** wrappers plus HTML work | **3:** initial foundation work | **4:** reusable machines accelerate start |
| Learning/reversibility | 10% | **5:** familiar, minimal commitment | **3:** React users cross model boundary | **3:** new controller model; native exits | **3:** new kernel; replacement boundary |
| Weighted total / 5 | 100% | **3.45; ineligible** | **3.25** | **3.80** | **3.60** |

*Option 2 scores include its required HTML repair, not the unmodified candidate.*

## 3. Ranked recommendation

1. **Owned foundation (3).** Best control over complete cross-model behavior and gradual product adoption.
2. **External kernel (4).** Strong challenger; currently unverified integration savings.
3. **WC-first (2), repaired.** Viable, but its HTML requirement weakens the single-renderer saving.
4. **Tokens only (1).** Ineligible despite low immediate disruption.

Decisive tradeoff: pay for separate renderers to avoid imposing a new rendering boundary on the larger product audience. The strongest objection is that controller engineering could cost more than the duplicate fixes it eliminates. Measure that before scaling.

## 4. Unit of unification

**Shared foundation with separate components:** unify tokens, styling primitives, and genuinely identical behavior primitives—not all per-component contracts. One owner maintains each primitive. A divergent component composes existing primitives and adds distinct behavior; renaming a duplicate does not qualify as divergence.

Behavior includes state transitions, DOM/ARIA calculations, keyboard interpretation, event semantics, focus effects, and announcements. Framework-neutral logic consumes explicit element/root references and returns rendering bindings plus effects. React owns its rendered attributes and commits effects after rendering; Lit and vanilla bindings consume the same outputs. Adapters must not independently implement navigation policy or state transitions. Keep related ARIA references within one root unless cross-root support is explicitly verified.

Ship **per-component/per-feature CSS**, with an optional convenience aggregate. Generate light- and shadow-root packaging from the same rule source. HTML/React load document CSS; Lit installs the applicable rules inside each root. Constructed sheets can be reused within their owning document [S5]; retain equivalent per-root style delivery rather than requiring that optimization. Document selectors do not enter shadow internals [S2]; `::part` is not the foundational delivery mechanism.

Scope every rule to owned component/part identities. Capability-dependent rules additionally require that capability on the styled node—not merely an ancestor that could contain another component. Avoid global resets, generic state selectors, and cross-component descendant rules. Local normalization makes the intended baseline appearance equal; shadow encapsulation changes susceptibility to host overrides, not the intended design. This is isolation from our rules, not immunity from arbitrary hostile host CSS.

## 5. Top three risks

| Risk | Likelihood / impact | Mitigation | Early warning |
|---|---|---|---|
| Adapters become three behavior implementations | High / high | Centralize policy and effects; review every adapter branch against primitive ownership. | Same keyboard fix requires separate adapter algorithms. |
| Shared accessibility bug multiplies across models | Medium / high | Validate complete rendered interactions, including focus restoration and announcements; native semantics first [S4]. | Same task yields different focus/announcement results across roots. |
| Coexistence fails in real product shells | High / high | Pilot with actual v5/v6 resets, portals, nested owners, and tenant boundaries. | Consumers need global overrides, document-wide listeners, or coordinated upgrades. |

## 6. Migration sketch

| Phase | Ships and coexistence | Done when |
|---|---|---|
| 0: Boundary proof | One native control and one composite behavior across three models, inside a real mixed-version shell. | No duplicate behavior policy; critical browser/assistive-technology blockers resolved. |
| 1: First production slice | Namespaced CSS/assets/tags, metadata, runnable recipes; adopt one page region without rewriting its shell. | Production consumer can independently deploy and roll back. |
| 2: MVP rollout | Six component families across product and marketing pilots; leave unsupported legacy features intact. | Accessibility acceptance and generated-example tasks pass; effort measurements support expansion. |
| 3: Demand-led expansion | Replace regions, not entire applications; keep old dependencies for remaining regions. | Each migrated region has no dependency on replaced legacy behavior; no forced global migration. |

Leave PatternFly v5/v6 and RHDS assets untouched. New styles never select legacy classes; new tokens are not aliases that overwrite legacy variables. Keep popup roots within their owning style boundary, or explicitly carry owner identity and assets into portals. Components own local listeners; avoid a global behavior singleton. Tenant apps choose adoption independently; identical custom-element definitions need shell-level deduplication, not competing registration. Multiple future new-system majors are not promised here.

## 7. MVP and cost

Target six families: button, text input, card, disclosure, tabs, and a bounded dialog. These are coverage choices, not API designs. First production shipment is the native-control/disclosure slice; dialogs exercise the difficult focus boundary before expansion.

**Planning estimates**, excluding ongoing legacy support, token creation, and out-of-scope infrastructure:

| Workstream | Engineer-weeks |
|---|---:|
| Consumer inventory and boundary proof | 4–6 |
| Shared styling and light/shadow packaging | 6–8 |
| Behavior and DOM-effect primitives | 8–12 |
| Three model bindings and six families | 10–14 |
| Metadata, semantic recipes, runnable examples | 4–6 |
| Browser/accessibility acceptance and remediation | 6–8 |
| Pilot integration and migration guidance | 4–6 |
| **Total** | **42–60** |

Assume six effective contributors: approximately 12–16 elapsed weeks allowing dependencies, with first production around weeks 6–8. Starting in December makes Q1 plausible; unresolved dialog/accessibility work moves the full slice to Q2 rather than weakening acceptance. Staffing is an assumption, not reported team capacity. Exclude full catalogs, grids, virtualization, advanced selectors, universal SSR support, parity, and legacy replacement. Preserve semantic server-rendered HTML where applicable; commit specific SSR environments only after inventory.

## 8. HTML/CSS mandate

**Keep it.** Authors write documented semantic markup, consume CSS, and initialize the supplied behavior controller when required. Author-written replacement behavior receives styling support, not an accessibility guarantee. CSS alone is not sold as a working composite widget [S4]. No-JS examples must retain meaningful content or native operation, not fake interactivity.

Gain: direct generator output, no-bundler examples, and framework-independent adoption. Cost: public structural recipes and vanilla lifecycle bindings. Publish machine-readable semantics, tokens, capabilities, supported models, input mappings, and copyable recipes through one catalog/documentation surface. Unknown extension inputs must not crash components or overwrite required semantics; filter unsupported React props. Agents should generate, run, visually inspect, and exercise keyboard behavior without inventing markup. No documentation platform or design-tool integration is proposed.

## 9. Assumptions and open questions

**Facts supplied:** approximately 48/90 components; product usage dominates; mixed PatternFly majors exist; parity is optional; WCAG 2.2 AA and six-month browser stability are required.

**Assumptions:** enough repeated behavior exists to repay a shared core; six effective contributors are available; canonical semantic mappings satisfy portability. These drive maintenance value, schedule, and gate interpretation respectively. Continued legacy support for at least a year remains an assumption, not policy.

Before committing: identify actual React/SSR/browser versions, repeated defect histories, mandatory raw-HTML consumers, host CSS constraints, and available accessibility review capacity. Browser eligibility remains **unverified per feature**: record stable releases in all four browsers and require the latest date plus six months; fallback equivalence needs evidence too. Do not substitute “Baseline” for that rule.

## 10. What would change your mind

Choose option 4 instead if a bounded comparison demonstrates at least 25% lower total kernel-plus-adapter effort, without forks, duplicated behavior, or accessibility/browser exceptions. Reject the shared-controller direction if two representative complex interactions require duplicated policy or adapters consume over half their implementation effort. Revisit WC-first if real product pilots demonstrate wrappers, SSR, forms, and HTML delivery cost less than native adapters. These are decision thresholds, not findings.

## 11. Appendix

### Sources

Retrieved November 25, 2026. Vendor statements establish documented capabilities, not independent conformance or adoption. No external adoption claims are used.

- **[S1] Zag, Introduction:** https://zagjs.com/overview/introduction — documents unstyled state machines, framework-agnostic interactions, keyboard/focus/ARIA handling, and independently packaged machines. Does not establish this proposal's Lit/vanilla integration, complete WCAG compliance, or browser-policy compliance.
- **[S2] MDN, Using shadow DOM:** https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM — explains document/shadow selector separation and root-local stylesheet delivery. Encapsulation does not remove inherited values, host styling, or integration responsibilities.
- **[S3] React, Custom HTML elements:** https://react.dev/reference/react-dom/components#custom-html-elements — documents property detection and case-sensitive custom events. This is current documentation, not evidence that every consuming React version behaves identically, or that SSR/forms integration is free.
- **[S4] WAI APG, Developing a Keyboard Interface:** https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/ — distinguishes native controls from author-implemented ARIA keyboard behavior; describes focus management and active-descendant relationship constraints. APG alignment is not WCAG certification.
- **[S5] MDN, ShadowRoot.adoptedStyleSheets:** https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot/adoptedStyleSheets — constructed sheets may be adopted by multiple roots in the same parent document. No browser-release eligibility assertion is inferred from the page's availability badge.

### Cost comparison and sensitivity

These estimates compare the same six-family delivery footprint where structurally possible. They are expert planning ranges, not measured productivity. One engineer-week is five working days; coordination and calendar dependencies explain why elapsed time exceeds simple division.

| Workstream, engineer-weeks | 1: Tokens only | 2: WC-first, repaired | 3: Owned foundation | 4: External kernel |
|---|---:|---:|---:|---:|
| Discovery and core boundary | 2–4 | 6–10 | 4–6 | 6–10 |
| Styling/package delivery | 2–4 | 6–10 | 6–8 | 6–8 |
| Shared behavior implementation/integration | 0 | 8–12 | 8–12 | 4–8 |
| Components/adapters | 2–4 | 10–16 | 10–14 | 8–12 |
| Metadata/examples | 2–4 | 4–6 | 4–6 | 4–6 |
| Acceptance/remediation | 2–4 | 8–12 | 6–8 | 8–12 |
| Pilot integration | 2–4 | 6–10 | 4–6 | 4–6 |
| **Total** | **12–24** | **48–76** | **42–60** | **40–62** |

Option 1 delivers token-aligned existing libraries, not the mandated new shared architecture; its lower cost is not like-for-like compliance. Option 4's range overlaps option 3 because acquiring machines can save implementation while costing integration and audit work. Its slightly faster first-component score does not imply a cheaper complete MVP.

Do not multiply the MVP average by 138. Overlap, complexity distribution, and actual shared primitives are unknown. After the pilots, estimate expansion by simple, composite, and application-specific families. Compare the observed cost of a shared defect correction plus three binding checks against the observed cost of independent fixes. If there is little repeated behavior or low duplicate-defect cost, the economic case weakens even though foundation sharing remains a stated architectural constraint.

The proposal deliberately does not set token names, individual component APIs, visual changes, documentation technology, versioning policy, test infrastructure, design tooling, i18n/RTL, theming, icons, or data visualization. Acceptance activities above use available infrastructure; they do not prescribe its design.
