# Decision: test the CSS contract before funding the eight-component MVP

**Start with an inventory of real templates and priority components.** CSS-first (P5) is the only submitted recommendation. Drupal does not currently rely on standalone CSS. P5 would give Drupal the option to style native HTML with shared classes and tokens; for tabs and other JavaScript widgets, P5's supported Drupal integration would use a web component. React and web components could share keyboard and focus logic. There is no independent review or pilot result establishing that this trade is worthwhile. **Confidence: sufficient to test P5; low for a production commitment.** The author reports medium confidence overall, high for architecture, medium for cost ([proposal](proposal-claude-opus-5-5.md), §§0–1, 4, 8).

**Cheapest next step and revisit rule.** Ask Drupal and console teams how they implement priority components today, which need the same behavior, and what template changes P5 would require. Separately, identify any other non-React properties that use PatternFly CSS directly. The author's thresholds are useful decision triggers, not measured facts: below roughly 25% RHDS concept overlap, reconsider tokens and targeted bridges; below roughly ten non-React properties using PF CSS directly, reconsider the value of a standalone stylesheet (§10). If neither finding settles the choice, exercise one externally labelled field and one tabs widget in representative hosts before building the full foundation. Record consumer edits, keyboard and screen-reader results, and adapter-specific fixes. Revisit P5 if a required host cannot adopt the widget or a gate remains unmet.

### Agreement and disagreement

There is **no independent agreement or dissent**: one proposal, no red-team submissions, and no separate steelmans. One token source, coexistence and WCAG 2.2 AA are [charter requirements](../problem-statement.md#constraints), not votes for P5. The author's proposed unit is one semantic markup-and-class contract per consolidated concept, with shared CSS and framework-free controllers where needed. “One experience” means matching visual and interaction outcomes for the same configuration; inventory may differ by surface (§§1, 4).

**Facts in dispute or missing:** actual concept overlap, consumer rewrite effort and plugin shells' ability to own a compatible runtime. **Value choice:** whether preserving direct HTML authoring for complex widgets is worth more than limiting support to implementations whose behavior the system team controls. The charter permits consumer-authored JavaScript; P5 withdraws the styling contract for those widgets. The working group must accept that narrower promise explicitly.

### Evidence-weighted score

Judge's ratings, 1–5 (higher is better); weights from the charter. Delivery breadth affects migration, not the gate.

| Proposal | Gate | Migration 20% | Maintenance 20% | AI 15% | Accessibility 15% | Browser 10% | First production 10% | Learning/reversibility 10% | Total /5 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Claude Opus 5.5: P5 | Unverified | 3 | 4 | 4 | 3 | 4 | 3 | 4 | **3.55** |

The author's P5 score is 3.90 (§2). Shared CSS/controllers and portable CSS/TypeScript justify strong maintenance and reversibility ratings; foundation work delays first production. The lower migration rating reflects uncosted widget rewrites. The semantic generation target, metadata and runnable-example plan are specific, but unknown-prop handling and an agent-generated example have not been demonstrated. Browser fallbacks and light-DOM form controls reduce risk; planned testing is not proof of browser eligibility, coexistence or accessibility.

**Comparable effort (§7):** in engineer-weeks, tokens, CSS architecture, core and linter total **23** in foundation work. Eight components add **36** (six simple at four each, two complex at six each). Metadata/docs/examples, audit, harness, pilots and liaison add **23** across the MVP, for **82** overall. The author does not split those last 23 into reusable and recurring work. Staffing of six to seven is assumed. The shadow-first rewrite scenario in Appendix B estimates *consumer* effort across an estate; it is not a comparable system-team MVP total.

### Objection ledger and lessons from alternatives

No red-team objection was submitted. The following concerns come from the author's own counterarguments and unresolved claims:

| Concern | What the pilot must establish |
|---|---|
| Authored HTML can be inaccessible; “eight × three models” overstates tabs coverage (§§3, 6–8). | Publish a per-model support matrix. Test authored field labels and focus; test tabs in React and web components, including Drupal integration. A markup linter cannot substitute for assistive-technology checks. |
| Shared code can still drift at adapter boundaries (§5). | Run the same keyboard, announcement and visual fixtures in both adapters; record fixes that cannot be made once in the controller. |
| A registration guard avoids a duplicate definition but does not prove the first version suits both plugins. Prefixes do not establish cascade isolation (§§5–6). | Load PF v5/v6, RHDS and independently loaded plugins together; vary load order and check behavior and computed styles. Verify the six-month browser rule or a reliable fallback for each required feature. |

**What the alternatives got right (§§2, 10):** keep targeted bridges as the low-overlap fallback. Use the light-DOM option as a comparison if labels or consumer-authored markup fail in the pilot. If controller effort dominates, the author's proposed two-week external-headless integration test is cheaper than assuming all behavior must be written in-house.

**Three questions before commitment:** (1) How many priority concepts actually share one interaction contract? (2) Which direct-CSS consumers would have to change templates or server-rendering behavior, and at what measured cost? (3) In real mixed-version hosts, can both adapters meet the accessibility and browser gates with compatible registration and no host-specific fixes?
