# Red Team: proposal-glm-5-3

## 1. Verdict

**Sound with changes, leaning fragile.** The architecture (shared tokens, CSS and behavior primitives, per-component contracts) is the right shape. The proposal rests on one unexamined bet: light-DOM custom elements, plus a hand-built behavior layer, can serve all three models cheaply. The cost model is optimistic, the 48–68 eng-week figure is a hope, and the light-DOM choice quietly discards the encapsulation that RHDS relies on and that mixed-version PatternFly apps need. The numbers don't add up. The arithmetic is also internally inconsistent: the exec summary says 55–75 weeks, the table says 48–68.

## 2. Objections, ranked

### 1. Light-DOM web components are not a drop-in for RHDS's "web components" model. *Fatal if unresolved*
- **Claim:** "Same global stylesheet serves models (1) and (2) verbatim."
- **Reasoning:** Light DOM has no slots, no `<slot>` composition, and no encapsulation. Lit light-DOM components (`createRenderRoot() { return this }`) lose slot projection, so every composite component needs a bespoke child-handling approach. RHDS's ~48 components and its consumers depend on shadow semantics: style isolation from host-page CSS, slotting, and `::part`. Host-page CSS (including PatternFly v5/v6 global resets and element selectors) will hit light-DOM components directly.
- **Impact:** The "coexists with v5/v6" claim is only true for the new system's own classes. It is untrue in the other direction: PF's global `*`, `button`, and `table` rules and RHDS resets bleed in. `@layer` does not help here. Unlayered styles beat layered ones, and PF CSS is unlayered, so PF wins every collision.
- **Resolve:** Prove the new components render identically inside a page loading PF v5, PF v6 and RHDS CSS. Name the slot strategy.

### 2. `@layer` coexistence claim is backwards. *Serious*
Layered CSS has the lowest priority against unlayered legacy CSS. The proposal's isolation story therefore depends on the legacy systems not touching shared elements. That is unverified. Fix: a prefixed-everything policy and an audit of PF global selectors. The `@layer <system>.<component>` nesting also makes per-family files order-dependent. The layer order must be declared first, or per-family loading breaks.

### 3. Estimate is a hope. *Serious*
- No one-time vs marginal split. The 3 families (button, table, menu) are the cheap case. Table and menu are the hardest a11y components (grid, roving tabindex, menu typeahead, focus return), yet the behavior layer gets 16–24 weeks for 3 families.
- The rate (~6–8 weeks per family at foundation cost) is never extrapolated to 90 + 48 components. The foundation share is hidden, so the number can't be compared with the other proposals.
- "Thin" adapters at 4–6 weeks for WC and 6–8 for React ignore SSR, forms, controlled/uncontrolled state, and event semantics. Those are the exact costs the proposal attributes to Option 2 and then assumes away for itself.
- Non-engineering costs are missing: design review, a11y audits with real AT, docs, support, and the cost of two teams learning a new model. "5–7 engineers" is assumed, not given.
- **Resolve:** Give a foundation vs per-component split, and ranges with a confidence level.

### 4. The behavior layer's framework-agnostic form is hand-waved. *Serious*
How does a vanilla JS state machine drive React state? Controlled components, concurrent rendering and portals/focus management conflict with imperative DOM mutation. The "attach script" for HTML/CSS and the React adapter will fight over the DOM. Realistically, React adapters reimplement behavior, which is the fork the proposal itself names as the key risk. Contract tests catch regressions but do not prevent forking. The fork may in fact be the cheaper path.

### 5. The "external headless core" option is dismissed by fiat. *Serious*
Ruled out because the statement framed Option 3 as "not based on external headless library", while the proposal's own sensitivity analysis falls back to it. The scores (~3.5) are asserted, not derived. Ranking it third despite a higher score than Option 1 (3.35) is inconsistent with its own table. Option 1 also gets 4 for time-to-first, and Option 3 gets 3, yet Option 3 wins mostly on its own AI-friendliness 5 (unsubstantiated: single-file runnable React isn't free either).

### 6. Timeline contradiction. *Serious*
The Option 3 table admits the first production component lands in Q2, but section 0 claims "shippable by end of Q1." Phase 0 puts three families through three models, plus a test harness and docs, in one quarter. The honest Q1 deliverable is a prototype.

### 7. Accessibility regressions are under-treated. *Serious*
- No light-DOM answer for ID-referencing ARIA (`aria-labelledby`, `aria-describedby`) across components. That is easier in light DOM, but it also makes ID collisions possible between mixed-version apps.
- The a11y plan is Playwright + axe. Axe catches roughly a third of WCAG issues. There is no manual AT matrix (VoiceOver, NVDA, JAWS) and no cross-mode contrast or density testing, though the statement requires AA in all modes.
- Menu and table keyboard behavior have to be reimplemented in React for controlled state. That is the per-adapter divergence the proposal says it avoids.

### 8. HTML/CSS "narrowed" mandate is under-argued. *Minor/serious*
It says CSS is "nearly free." But a stable HTML contract for stateful components (menu, combobox) means shipping and versioning an attach script, which is a fourth adapter that is never costed. It also creates a public API: every class name, data attribute and markup shape becomes breaking-change surface.

### 9. Quiet requirement smuggling. *Minor*
Assumes headcount (5–7), assumes that light-DOM counts as "web components" (acknowledged), and assumes a "new namespace" with no backward-compat issues. It also declares output contract publication "cheap" without the Figma/Code Connect tooling, which is out of scope. Browser-support citations are marked "unverified." The statement requires cited sources, and the 6-month rule is never checked (for example, `@layer` and adoptedStyleSheets in all four engines).

### 10. AI tooling assumptions. *Minor*
Single-file CDN examples require the concatenated bundle and the attach script to be published and versioned. Class-heavy light DOM with `@layer` is fine for agents. But "machine-readable behavioral contracts" are a new artifact format that needs an owner and a schema, and that is not costed.

## 3. The killer objection

**Objection 1.** If light-DOM custom elements cannot be made to coexist with PF v5/v6 global CSS and cannot support slot-style composition without a bespoke solution, then the single-implementation premise collapses. The system falls back to shadow DOM (Option 2 with extra layers) or to class-only components with no web-component model.

**Cheapest test:** Build the button, a disclosure and a menu as light-DOM Lit elements. Drop them into a page that loads PF v5 + PF v6 + RHDS CSS, in both orders, and visually and AT-diff against isolation. Two engineers, one week.

## 4. What the proposal gets right

- Correctly separates "unify foundation" from "unify catalog," and defends it explicitly.
- Defines what unification buys other than parity (one a11y fix location, one contract, one output contract).
- Names its own strongest risk (adapters silently fork) honestly, with a measurable early-warning signal.
- Honest about the HTML/CSS mandate: stateful behavior can't be pure CSS.
- Picks a vertical slice MVP rather than breadth, and has a fallback (external headless core) and explicit change-my-mind conditions.
- Challenges the shadow-DOM assumption, which is a real and under-discussed issue.

## 5. Cheapest de-risking experiment (4 weeks)

1. **Week 1:** The coexistence test above (killer objection).
2. **Weeks 2–3:** Implement one hard component (menu) once in the behavior layer, then drive it from the HTML attach script, a Lit light-DOM element and a React adapter with controlled state. Count lines of adapter logic that are not pure delegation. If it is above ~30%, the "thin adapter" claim is false.
3. **Week 3–4:** Run it through manual VoiceOver and NVDA tests, plus a forced-colors and dark-mode check. Time the work and use that to derive a per-component marginal cost.
4. **Week 4:** Re-estimate with a foundation vs per-component split, and with a range.
