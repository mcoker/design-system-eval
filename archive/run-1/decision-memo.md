# Decision memo: what to unify, and what to prove first

**Decision.** Adopt the common design brief: one token source, one styling foundation, one implementation of each genuinely shared behavior, and one versioned catalog documenting which models each component supports. Keep hand-authored HTML/CSS, with native controls or a supplied vanilla binding for supported interactions. Authorize a bounded experiment before choosing how web components render, who supplies the behavior core, or how many components Q1/Q2 will deliver.

**Why.** All four proposals identify a benefit worth testing: a keyboard or focus correction should reach HTML, React and web-component consumers through one change. None demonstrates that result on a composite widget. The 2–2 split over light versus shadow DOM matters more than the option numbers: two proposals called “option 3” put the accessibility and styling boundaries in different places. Confidence is **high** in the shared brief, **moderate** that some behavior can be shared economically, and **low** in any catalog estimate.

**First decision point.** Start with the GPT critique’s two-engineer, two-week Tabs test. Use one real PF v5/v6 shell, with RHDS present. Render controlled React tabs, hand-authored HTML and a Lit element; compare slotted shadow panels with a light-DOM version. Record who writes each ARIA attribute, where focus moves after a rerender, and which files change for one keyboard fix. Run the same task with VoiceOver and NVDA; change stylesheet load order. Log foundation, model binding and acceptance hours separately. This buys evidence on both disputed boundaries without funding a whole MVP.

**Proceed or revisit.** Advance to one independently deployable and reversible product region and one marketing example only if the fix propagates without duplicate policy, the supported examples work, and mixed-shell behavior and appearance are acceptable. Passing Tabs does not clear overlays, forms or the catalog: test a portalled dialog next. If light DOM loses required projection or isolation, test shadow delivery; if shadow splits required ARIA relationships, try a same-root recipe or light delivery. If controller work dominates, compare an external kernel on the same widget before building more. Unresolved failures mean a smaller supported surface or a revised brief, not an exception to WCAG or browser policy.

## Agreement and disagreement maps

| Independent proposal | Recommended delivery and unit of unification | Author confidence |
|---|---|---|
| Opus | Shared CSS, machine plus DOM binding, anatomy contract where behavior matches; native React and shadow Lit templates | Medium-high |
| DeepSeek | Canonical light-DOM markup, CSS and vanilla controllers; deduplicate observed behavior, not contracts by component name | High direction; medium schedule |
| GLM | Light-DOM elements by default; shared CSS, behavior and versioned family contracts, distinct contracts for genuine divergence | Medium-high |
| GPT | Native React, shadow Lit and vanilla HTML consume shared policy and effects; unify primitives, publish model-specific recipes | Medium |

**Agreement.** All four retain direct HTML, semantic markup and tokens as a generator target, component/feature CSS entries plus a convenient bundle, and incremental adoption. None needs universal component parity. Separate marketing and application components are compatible with fixing a shared primitive once. Machine-readable examples are a deliverable; successful generation and accessibility remain outcomes to measure.

**Different factual assumptions.** The light-DOM proposals depend on tolerable host CSS and manageable child composition; the shadow proposals depend on workable same-root semantics, stylesheet delivery and affordable renderer wiring. No consumer inventory resolves these. Estimates variously assume five to ten contributors, different React/SSR obligations, and different amounts of repeated behavior. One year of legacy support is a working assumption, neither a sunset date nor a permanent commitment.

**Different values and interpretations.** DeepSeek gives particular weight to generating the *same* inspectable HTML; GPT and Opus accept a canonical recipe with native model mappings and give more weight to React ergonomics and fix propagation. GLM emphasizes one family contract; DeepSeek resists imposing one across divergent components. These positions converge when sameness is demonstrated rather than inferred from a name. Low generator uptake would weaken a business case, not repeal the published output requirement.

## Weighted assessment

Judge scores of the **submitted plans**, not author self-ratings. Higher is better (1–5); 3 denotes a plausible but materially unresolved case. Totals use the stated weights. Gates are separate: none has demonstrated WCAG 2.2 AA in its supported contexts or verified every required feature against four stable releases plus six months.

| Proposal | Migration 20% | Maintenance 20% | AI 15% | Accessibility 15% | Browser 10% | First production 10% | Learning/reversal 10% | /5 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GPT | 4 | 4 | 4 | 3 | 4 | 3 | 3 | 3.65 |
| Opus | 4 | 3 | 4 | 3 | 3 | 3 | 4 | 3.45 |
| GLM | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3.15 |
| DeepSeek | 3 | 3 | 4 | 2 | 3 | 3 | 3 | 3.00 |

GPT specifies root ownership, post-render effects, fallbacks and regional rollback. Opus keeps familiar renderers and specifies conformance checks, but its wiring budget undercuts its maintenance case. GLM specifies auditable family contracts without resolving projection or controlled React state. DeepSeek supplies an explicit controller interface, but direct attribute writes plus a ban on adapter ARIA leave server-rendered and controlled semantics unresolved. All publish credible agent targets; none reports an agent completing a task. Differences rank the evidence for a pilot, not production architectures.

### Cost: what is actually comparable?

| Plan | Shared or other non-component work (engineer-weeks) | Marginal work visible in the estimate |
|---|---|---|
| Opus, 7 components, 76 total | 41 outside component line, including coordination and pilot infrastructure | 35, or 5 each; 3 of 5 is Lit/React template **plus wiring**, not measured template time |
| DeepSeek, 3 Q1 pilots plus 3–5 Q2, 124 total | 104 outside pilot lines, including adapters, acceptance and rollout; not all one-time | 20 for pilots, roughly 2.5–3.3 each before shared acceptance; Q1 alone is 63 total |
| GLM, 3 families | 48–68 itemized total (summary says 55–75); behavior and contracts combine foundation with family work | No separable unit cost; dividing the total by three would misprice the next family |
| GPT, 6 families, 42–60 total | 22–32 discovery, styling, behavior and metadata; 4–6 pilot integration | 10–14 combines reusable bindings with family work; 6–8 for acceptance. Marginal cost not isolated |

No like-for-like cross-proposal cost winner. Re-estimate by native control, composite and overlay, including raw-HTML support, accessibility review and available capacity after legacy work. Do not extrapolate a pilot average to 48 + 90 components.

## Objection ledger: requirements for the next decision

| Surviving objection | Evidence required or change to plan |
|---|---|
| **Opus critique:** “cheap templates” is load-bearing. Combined rendering/wiring is 60% of its estimate versus a 50% reconsideration threshold; the pure template share is unknown. | Time rendering, integration and duplicated policy separately. Do not bank the claimed 10–20% template share. Identify an owner for conformance. |
| **GPT critique:** a shared state machine does not establish shared focus, announcements or accessible names across slots, portals and React updates. | Trace DOM writes and focus effects in the Tabs and dialog tests. A different lifecycle binding is acceptable; a second navigation algorithm is not. Audit rendered interactions manually, including SSR/first paint where required. |
| **GLM critique:** light elements lose native slot projection and host isolation. Neither a namespace nor cascade layers stop legacy rules from styling new markup. | Exercise actual consumer composition, host resets and both load orders. Test CSS leakage in both directions with the aggregate bundle. Document which host overrides reach slots versus internals; install shared rules inside actual shadow roots. |
| **DeepSeek critique:** generator demand and ownership of the hardest workstream are unmeasured. HTML samples can look finished with the binding missing. | Sample merged changes in one product and one marketing team; ask an agent to build and operate a widget from docs alone. Verify meaningful no-JS output. Name a funded primitives owner and an accessibility reviewer before promising production. |
| **Opus and GPT critiques:** two tenant minors can register the same element; a major prefix or define guard cannot select the right implementation for both. | Exercise two tenant bundles and rollback. Establish the supported skew or shell coordination explicitly rather than promising independent upgrades. Verify release dates and fallback behavior at the intended ship date. |

## What the dissenters got right

The **tokens-only steelman** supplies the relevant economic baseline: keep working libraries and compare actual duplicate fixes with the cost of supporting a third system. Its 22–32 weeks buys token retrofit and documentation, not a compliant shared foundation. It is a reversible interim step; adopting it as the end state requires changing the brief. The **WC-first steelman** correctly identifies the value of encapsulation, generated React wrappers and no-build examples. Keep a wrapper comparison if consumers accept custom elements: count raw-HTML behavior, SSR and forms on both sides, and do not credit automatic version isolation. Its 51-week, 12-component projection is not measured evidence. External headless behavior remains a credible challenger if it drives owned HTML, Lit and React bindings without forks and passes the same acceptance tests.

## Three facts worth obtaining

1. **What must adopters actually support?** Inventory React/SSR versions, product overrides and tenant skew, RHDS slot dependencies, mandatory raw-HTML use, and whether semantic recipes with model mappings meet generator needs.
2. **What work is genuinely shared?** Pair duplicate defect histories with the measured cross-model fix, adapter hours, AT results and equivalent external-kernel effort. Distinguish successful generation from actual adoption.
3. **Who can own and ship it?** Confirm available engineering and manual accessibility capacity after legacy and public support obligations, and who owns primitives and their public contracts. Until then Q1/Q2 is a prototype target, not a production commitment.
