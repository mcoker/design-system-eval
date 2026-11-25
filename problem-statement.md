# Problem Statement: A Unified Design System

## Background

We have two design systems:

- **RHDS** (ux.redhat.com) — used primarily for marketing and traditional websites. Written as web components using Lit, rendering in the shadow DOM. ~48 components.
- **PatternFly** (patternfly.org) — used primarily for products and applications. Written mainly in React, with CSS shipping as a separate package; PatternFly also supports users importing the CSS and writing their own HTML and JS. ~90 components.

Many more products use PatternFly than RHDS. Product usage is often complicated: a single application may run multiple PatternFly major versions side by side (for example v5 and v6), and products may include tenant apps and large, globally distributed teams contributing to different parts of the application.

We are building a single unified token set and a new design system on top of it, under a new name. The new system is additive: teams run it alongside RHDS and PatternFly and adopt it incrementally, without migrating everything at once. We expect to keep supporting older PatternFly and RHDS versions for at least a year (a working assumption, not a committed policy).

The systems overlap but are not identical, and marketing and product use cases differ. **Full component parity across consumption models is not required.** Some components may be React-only and application-specific; others may be web-component-only and marketing-specific; feature sets may differ (an application card may need more than a marketing card). Parity where it serves users is a goal, not a mandate.

Because feature and behavior parity are optional, a unified component architecture has to earn its keep on other grounds — reduced maintenance duplication, consistent accessibility, and coherent documentation for humans and agents. Proposals should make that case explicitly rather than treating parity as the justification for unification.

## Constraints and Context

- **Breaking, but adoptable.** The new system is intentionally a new design system, not a restyle. It must run alongside the existing systems so adoption can be gradual. Older PatternFly and RHDS versions remain supported during the transition.
- **AI-friendly is a priority.** "AI-friendly" means primarily agentic development — designers and developers building prototypes and making production changes through prompting and from Figma prototypes. Evaluate it concretely:
  - Machine-readable component and token metadata.
  - Agent-readable documentation.
  - **Runnable examples are a plus.** HTML/CSS and web component examples can run from a single file with no bundler (CDN or published assets). React examples are copy-pasteable into a standard app without custom build configuration, with a hosted playground where possible. Agents should be able to generate, run, and visually verify an example without setting up a toolchain.
  - Stable and predictable naming for attributes/props and tokens.
  - Graceful degradation with unknown attributes/props.
  - Copy-pasteable snippets.
  - **A Figma-to-code target of semantic HTML plus tokens.** Figma-to-code
    output — whether from an agent or a design tool — should land on meaningful
    HTML elements, design-system classes and attributes, and token references,
    not arbitrary `div`s, inline styles, or hard-coded values. That gives
    generated code a stable shape that can be reviewed, diffed, and adopted
    instead of rewritten; keeps accessibility semantics in the generated result;
    and keeps the output portable across all three consumption models. This is a
    property of the system's output contract, not a specific tool: the system
    should publish how a design maps to markup and tokens, so generators have a
    target to hit.
- **Three consumption models.** (1) HTML/CSS, where users write their own HTML and consume our CSS, optionally with vanilla JS for behavior; (2) web components; (3) React components, native or wrapped. The HTML/CSS model is a management mandate currently under review: treat it as required by default, but a well-argued case for dropping or narrowing it is welcome.

  **"Unified" means** one token source; one shared foundation of styling and behavior primitives that components compose; one versioning and documentation surface; and no reimplementation of the same primitive. "Behavior" here means the DOM/ARIA contract, state machine, keyboard and focus management, event semantics, and accessibility announcements — not visual styling or framework-specific rendering.

  It does **not** mean every component exists in every model, that models expose identical features, or that components sharing a name share one behavior contract. A marketing table and an application table may be different components that share tokens and primitives but have different behavior. When components genuinely share behavior, implement it once; when they diverge, treat them as distinct components. Components that only make sense in one model are allowed and should be labeled model-specific.

- **Browser support.** A feature must have been stable in Edge, Firefox, Safari, and Chrome for at least 6 months from its stable major release. This applies to both CSS and JS. Polyfills count if they are reliable and work across all supported platforms. Progressive enhancement is an available escape hatch, but we aim for consistent experiences, so use it sparingly.
- **Accessibility.** WCAG 2.2 AA in all modes/contexts. [APG patterns](http://w3.org/WAI/ARIA/apg/) are preferred but not required.
- **Teams and time.** Both full teams that build and support RHDS and PatternFly are involved, with web component and React experience. There is no fixed budget. MVP and v1 are still being defined and there is no committed timeline; we want to be able to build something — not necessarily complete — by the end of Q1, possibly Q2. Proposals should evaluate relative time and cost explicitly rather than assuming a budget.
- **Scale.** ~48 RHDS components and ~90 PatternFly components, with substantial but incomplete overlap.

**Out of scope:** visual design changes, token naming, documentation platform, versioning policy, test infrastructure, design tooling/Code Connect, i18n/RTL, theming, icons, and data visualization. Also out of scope: detailed API design for individual components. In scope: the general consumption model — how each model is delivered, what an author writes, and what guarantees each model gets. This is a request for a high-level architecture and delivery recommendation, not a component-by-component design.

## Candidate Options

These are illustrative, not exhaustive, and the framings are not fixed. Steelman each before critiquing, and include at least one option not listed here.

1. **Keep both systems; share only tokens.** Continue RHDS and PatternFly as they are, with the unified token set as the shared design language. HTML/CSS is served by PatternFly's separate CSS package. Pros: least breaking; each system can keep features and release cadence suited to its audience; lowest near-term cost. Cons: two component libraries, two test suites, two docs sets, duplicated fixes, and long-term drift; the token layer unifies visuals but not behavior or APIs.
2. **Web-component-first.** Standardize on Lit web components (shadow DOM), with React wrappers where needed, or native web components in React where the environment supports it. Pros: one library to maintain; framework-agnostic by construction. Cons: disruptive for PatternFly users used to light DOM; some complex PatternFly components may not convert well; React integration (events, refs, SSR, forms) remains a real cost; HTML/CSS support would still require a separate CSS surface.
3. **CSS-first, built entirely by our team.** A CSS layer, a JS behavior layer, and thin adapters for web components, React, and other consumers. Not based on an external headless library. Pros: framework-agnostic by design; makes HTML/CSS a first-class output; behavior and accessibility implemented once in the JS layer; incremental migration by component. Cons: a new model for both teams; the behavior layer is the hardest part to get right; adapter quality must stay consistent or the system silently forks again.

## Evaluation Criteria

Score each option 1–5 against these weighted criteria, then rank.

| **Criterion** | **Weight** |
| --- | --- |
| Fits the non-negotiable constraints (gate, not scored) | — |
| Breaking impact and migration cost | 20% |
| Long-term maintenance burden | 20% |
| AI-friendliness (against the criteria above) | 15% |
| Accessibility risk | 15% |
| Browser-support risk | 10% |
| Time to first production component | 10% |
| Team learning cost and reversibility | 10% |

## What We're Asking

1. Evaluate each option against the constraints and weighted criteria. Steelman each option before critiquing it, and add at least one option we did not list.
2. Rank the options and recommend one. If your recommendation depends on dropping or narrowing the HTML/CSS model, say so explicitly and make the case: what is gained, what is lost, and what replaces it. Also justify what unification buys beyond shared tokens, given that feature and behavior parity are not required.
3. State what the unit of unification should be — tokens, styling primitives, behavior primitives, or per-component contracts — and why. If your recommendation amounts to "a shared foundation with separate components," say so and defend it rather than forcing a single component implementation.
4. Explain how the CSS layer is delivered across light and shadow DOM — shared stylesheet adoption, per-root styles, `::part`, or light-DOM web components — and what changes visually between models as a result.
5. State whether CSS ships as one bundle or per component/feature. How are model-specific or feature-specific styles scoped so they cannot leak into components that do not implement the corresponding behavior?
6. What are the top 3 risks of your recommendation, and how would you mitigate them?
7. Sketch a migration path that keeps adoption risk acceptable, including coexistence with multiple PatternFly major versions and mixed-version applications. A phased approach is fine.
8. Define the MVP you would target for "something buildable by end of Q1, possibly Q2," and estimate relative effort and cost. State what you would deliberately leave out of the MVP.
9. State your assumptions. Label facts versus assumptions, cite sources for factual claims (especially browser support and adoption claims), and say what evidence would change your mind.
10. Flag any ambiguity in this problem statement that affected your answer.

## Response Format

Structure your answer as: (a) per-option evaluation with scores, (b) ranked recommendation, (c) top risks and mitigations, (d) migration sketch, (e) MVP and relative effort/cost, (f) assumptions and open questions. Lead with a one-paragraph executive summary. Keep the main body under ~2,000 words; put supporting detail in an appendix.
