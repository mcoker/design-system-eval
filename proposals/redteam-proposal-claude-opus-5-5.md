# Red Team: `proposal-claude-opus-5-5.md`

## 1. Verdict

The architecture is the best-shaped of the five, and it is not viable as written. It is decided by its own numbers pointing the other way: the cost model says templates are 60% of per-component effort, and the sensitivity table says anything at or above 50% flips the recommendation to Option 3. Its central accessibility claim — behavior implemented once — does not survive the machine/`bind`/React-hook split, and its coexistence story fails exactly the tenant and multi-version case the statement names. This is fixable, but only by re-deciding the recommendation, not by editing prose.

## 2. Objections ranked by severity

**O1 — *Fatal.* The cost model refutes the decisive reason.** §7 prices a component at CSS 1.5 + Lit 1.5 + React 1.5 + a11y 0.5. Template and wiring are 3.0 of 5.0, i.e. 60%. §9 asserts templates are "10–20% of per-component effort" and marks sensitivity *High*, with Option 3 winning at "50% or more." §0's decisive reason rests on templates being "30–80 lines." The proposal contains both claims and never reconciles them. Impact: on its own arithmetic, Option 3 outranks Option 4. Resolve: measure one component's real effort split before scoring.

**O2 — *Fatal.* Behavior is implemented three times, not once.** ARIA emission, roving `tabindex`, `aria-activedescendant`, and focus restoration must exist in the Lit controller, the React hook, and the vanilla `bind`. The proposal says React "renders the ARIA itself" and that `bind` may only touch focus and events, because "React never lets `bind` mutate attributes React owns." Roving focus and menu keyboard *are* attribute writes on nodes React owns. The invariant is unsatisfiable for the two primitives it names. Impact: the 15% accessibility criterion and the unification rationale both rest on single-implementation behavior; conformance surface triples. Resolve: enumerate every DOM write per primitive per model. If `bind` writes any React-rendered attribute, Option 4 is Option 3 with worse ergonomics.

**O3 — *Fatal.* Minor-version skew breaks coexistence.** The custom-element registry is global and the define-guard is first-wins. Tags carry the major version, so two *minors* of one major in one page silently resolve to whichever loaded first. The statement explicitly cites tenant apps and distributed teams adopting independently; prefixes solve majors only, and scoped registries fail the gate. Impact: "tenant apps adopt independently because of the prefixes" is false, and the failure mode is an inaccessible component in a production page. Resolve: publish per-minor tag or skippable-registration policy, or withdraw the coexistence claim for the web-component model.

**O4 — *Serious.* The HTML/CSS AA guarantee is unenforceable.** Conformance depends on the consumer copying markup and calling `bind` correctly; no AT testing is budgeted for that path; it is the least-tested of three code paths. Scoring accessibility risk 4 scores a promise, not a mechanism.

**O5 — *Serious.* The schedule has no critical path.** 76 engineer-weeks with zero slack, no dependency graph. Components need primitives (14 weeks); seven components at 5 weeks cannot land by week 16, and the only hard ones are Accordion, Tabs, Modal, Dropdown. Button and Badge pad the count. "MVP by end of Q1" is a hope.

**O6 — *Serious.* The React version floor is unstated.** PatternFly v5/v6 consumers run React 17/18. If the new React components require 19 semantics, those teams cannot adopt — a cliff on the largest installed base. The in-scope "guarantees each model gets" question is answered for HTML/CSS only.

**O7 — *Serious.* Unlayered single-class CSS loses to PatternFly's unlayered resets.** R3 tests only leakage outward. Inward, the new light-DOM components inherit PF's global resets and cannot override them without matching specificity or `!important` — which the proposal lists as a warning but provides no defence against.

**O8 — *Serious.* The v1 estimate omits the hardest primitives.** 350–450 engineer-weeks assumes only the six MVP primitives. Combobox, grid, tree, and date picker are deferred, yet their primitives dominate real cost. A point estimate is presented with no uncertainty range.

**O9 — *Minor.* Requirement smuggling.** Anatomy contract, generators, conformance harness, and coexistence harness are test infrastructure and a documentation platform — declared out of scope. Six engineer-weeks of "coordination" for a three-system public program is implausible.

**O10 — *Minor.* Scoring bias.** The winner's two 5s are self-assigned, the gate is applied to rivals but not to Option 4's own delivery risk, and there is no inter-rater check.

**O11 — *Minor.* "Nothing changes visually by default"** is false once page fonts and resets differ — the mixed-PF page, which is the case under review.

## 3. The killer objection

O1. If a shared component's template and wiring exceed half its effort, the proposal's own rule selects Option 3, and the "decisive reason" evaporates.

Cheapest test, two days: build Tabs once in CSS + vanilla, once in Lit, once in React; three engineers log hours by task and count duplicated ARIA and keyboard lines.

## 4. What the proposal gets right

The ambiguity table (A1–A3) is honest, and the A1 reading is defensible. It correctly locates duplication in CSS, behavior, and docs rather than templates. It refuses parity, as the statement requires. Leak-prevention mechanism 2 — styling on emitted state, never on presentational classes — is genuinely sound. The cascade-layer reasoning is correct. It correctly rules out Reference Target and scoped registries. It publishes its own strongest counter-argument and a "what would change my mind" section, which is rare and useful.

## 5. Cheapest de-risking experiment

Four weeks, two engineers: one component (Dropdown menu, not Button) built identically in all three models with instrumentation; loaded on one page with PatternFly v5, v6, RHDS, and two minors of the new tag; one keyboard-only and one screen-reader script. Pass criteria: under 20% duplicated behavior lines, no React attribute-mutation conflict, effort split within 2× of the assumption, zero tag collision, no cross-system visual diff. Fail either of the first two and the recommendation is Option 3.
