# Red Team: proposal-gpt-sol-6-1 ("share primitives, not renderers")

## 1. Verdict

**Sound with changes. Do not approve the estimate.** The direction is defensible: a shared foundation with separate components, HTML/CSS kept, and a mixed-version proof required up front. But the core technical claim is asserted, not designed. That claim is that one framework-neutral controller can drive React's virtual DOM, Lit's split light/shadow trees and hand-written HTML through "rendering bindings plus effects". That is a headless interaction framework built from scratch. Projects such as Zag took years to build one. The 42–60 engineer-week figure only works if that framework turns out to be easy. The scoring also leans toward the answer: option 2 is "repaired" until it costs more than option 3, and accessibility, the main reason for unifying, scores 3 for every option.

## 2. Objections by severity

**O1 — One behavior contract, three DOM topologies (fatal if true).**
- *Claim:* controllers take element/root references and return bindings that all three adapters use.
- *Problem:* in React and HTML the label, trigger, panel and listbox share one tree. In Lit they are split across host, shadow internals and slotted light DOM. ARIA ID references cannot cross shadow roots, and the proposal itself says to "keep related ARIA references within one root."
- *Consequence:* tabs (tablist inside shadow, panels slotted) and dialog (labelled-by across the slot boundary) need different binding shapes per model. In practice that means separate implementations hidden behind one name.
- React adds its own conflict: when a controller moves focus or changes `tabindex`/`aria-*` on nodes React owns, React overwrites the change on the next render. Avoiding that means a controlled-state bridge for every adapter.
- *Impact:* risk #1 (adapters become three implementations) is the expected outcome, not a contingency.
- *Resolve:* specify the binding interface for tabs and dialog in all three topologies before scoring anything.

**O2 — The estimate is a hope (serious).** Normalized:
- Foundation (inventory, styling pipeline, behavior core, metadata): roughly 22–32 engineer-weeks.
- Marginal work: 16–22 engineer-weeks of bindings plus acceptance spread over 6 families × 3 models. That is about one engineer-week per component per model, including a dialog with focus trap, focus restore, top layer and portals across shadow roots. Not credible.
- The proposal refuses to extrapolate to ~138 components ("do not multiply"), which hides the program cost leadership actually needs.
- There is no line item for building the light/shadow CSS generator or the controller-lifecycle tooling.
- *Resolve:* give a per-family marginal cost split into simple, composite and overlay families, with uncertainty, after Phase 0.

**O3 — Rigged comparison (serious).**
- "Repaired" option 2 must build the HTML controllers, which is essentially option 3's foundation, *plus* Lit. Of course it costs more (48–76 vs 42–60).
- Option 4 gets the same AI score but loses on maintenance because of an "upstream boundary". Yet option 3's 8–12 weeks of behavior work assumes it can match a mature kernel.
- Zag's own docs should be checked for vanilla support before the proposal claims it lacks a vanilla/Lit path.
- The 25% threshold for switching to option 4 is arbitrary.
- Accessibility scores 3 for every option, so the criterion the problem statement uses to justify unification decides nothing.
- *Resolve:* run the option-3-vs-option-4 comparison on the same two widgets as part of Phase 0.

**O4 — "Same rule source" for light and shadow DOM is hand-waved (serious).**
- Light-DOM selectors (`.x-tabs__tab[aria-selected]`) and shadow selectors (`:host`, internal parts) are different selectors, so some transform is needed. It is not specified.
- `::slotted()` matches only compound selectors on top-level slotted nodes. Slotted content in Lit is therefore styled by the *document*, including PatternFly v5/v6 resets. The proposal says "intended baseline appearance equal" but never lists the visual differences that will follow. The problem statement explicitly asks for that list.
- Per-root injection without `adoptedStyleSheets` costs memory per instance on large marketing pages.

**O5 — Capability-gated CSS breaks no-JS and first paint (serious).** Rules that depend on a capability attribute set on the node by the controller leave HTML/CSS authors with unstyled or wrongly styled widgets before JS runs or when JS fails. With SSR, attributes computed by controllers after hydration mean the server markup is missing state, giving a hydration mismatch or an accessibility gap.

**O6 — Mixed-version cliff for the new system itself (serious).**
- "Shell-level deduplication" of custom elements pushes a hard problem onto tenant apps. Two tenants that ship different minor versions of `x-dialog` collide in the global registry.
- Scoped custom element registries do not meet the six-month, four-browser rule. The proposal should cite this.
- "Multiple future new-system majors are not promised." But the problem statement exists precisely because products run several majors at once. This repeats PatternFly's v5/v6 problem in the new system.

**O7 — Organizational load is uncounted (serious).**
- "Review every adapter branch against primitive ownership" means a central review bottleneck shared by two teams with different review cultures.
- Ownership of the behavior core is not named.
- Both teams also keep supporting the legacy systems for at least a year, so six effective contributors is optimistic.
- The open-source/community obligations of PatternFly are not mentioned.

**O8 — AI-friendliness scored 5 without cost (minor).** Three mappings per component triple the documentation and metadata surface. HTML recipes require an explicit controller-init step, which agents tend to forget. Prop vs attribute vs event naming (`onChange` vs a `change` CustomEvent) will drift unless metadata is generated and checked against it.

**O9 — Scope wording (minor).** "Semantic recipe plus model mappings" quietly redefines the portability requirement. It is reasonable, but it needs explicit sign-off.

## 3. The killer objection

**O1.** If the tabs and dialog controllers need structurally different binding code in Lit (cross-root ARIA, slotted panels) and in React (reconciler-owned attributes), there is no "implement once". Option 3 then becomes three behavior implementations plus a framework to maintain. **Cheapest test:** two engineers, two weeks. Build tabs with slotted panels in Lit, controlled tabs in React and vanilla HTML from one controller. Count the model-specific lines of policy and confirm the result works under VoiceOver and NVDA.

## 4. What the proposal gets right

- It says plainly that the recommendation is a "shared foundation with separate components" and defends unification by **fix propagation**, not parity.
- It keeps HTML/CSS honestly: CSS alone is not presented as a working widget, and author-written behavior is not covered by the accessibility guarantee.
- It names delivery: per-root rules in shadow DOM, document CSS elsewhere, `::part` explicitly not the foundation, and CSS shipped per component.
- It enforces coexistence: never select legacy classes, never alias over legacy variables, no global singleton, popups carry their owner's styles.
- Phase 0 runs inside a real mixed-version shell, and kill thresholds are stated in advance.
- It refuses to treat Baseline as a stand-in for the six-month browser rule.
- Its weighted totals are correct.

## 5. Cheapest de-risking experiment (four weeks)

**Weeks 1–2:**
- Run the O1 test on tabs and on a modal dialog (focus trap, restore, top layer, React portal, Lit shadow root).
- Run the same pair on Zag behind the same binding interface.

**Week 3:**
- Drop the results into a real PatternFly v5+v6 shell with a tenant iframe or micro-frontend.
- Register two versions of the new elements.
- Check SSR output for one React route.

**Week 4:**
- Run AT passes (NVDA/Firefox, VoiceOver/Safari, JAWS/Chrome).

Measure:
- Model-specific policy lines (fail if more than ~20% of controller size).
- Hours spent per adapter.
- Registry collisions.
- Visual diffs between light-DOM and shadow-DOM versions.

Then decide between options 3, 4 and a narrowed-HTML approach based on the measured numbers.
