# Problem Statement: Unified Design System

## Problem

Red Hat’s teams need cohesive, high-performance, accessible experiences across marketing pages, product consoles, and plugin-based applications. RHDS and PatternFly currently provide separate component models, styling contracts, and accessibility behaviors. That fragmentation creates wrapper work, style patching, version mismatch, layout instability, and inconsistent accessibility behavior.

## What "unified" means here

"Unified" means three things, not one:

1. **One token source.** A single set of design tokens, consumed by every delivery model.
2. **Consolidated components.** Components are combined where consolidation genuinely serves users. Consolidation is opportunistic, not universal: a component that cannot be consolidated may remain specific to a single delivery model, but that is an outcome to justify rather than a default.
3. **One experience.** A consistent experience across Red Hat surfaces — marketing pages, product consoles, plugin surfaces, and tenant apps.

It does **not** mean 1:1 feature or property parity with legacy RHDS or PatternFly component variations, and it does not mean every component exists in every delivery model.

"One experience" is the least defined of the three, and the working group still has to specify it. Proposals should state what they think it requires and where they are assuming.

**An assumption under test, not a settled rule.** Product experiences (served mainly by PatternFly) and website and marketing experiences (served mainly by RHDS) may legitimately differ in which components exist and how they behave — a marketing card may need less than an application card. The opposing position is equally legitimate: one normative component per concept across every model, where a button is a button and a card is a card. Proposals must take a position, say which they are assuming, and say what would change their answer. Model-specific components are not free: if a component stays specific to one model, justify it.

## Background

- **RHDS** is used primarily for marketing and traditional websites. It is written as Lit web components and renders in shadow DOM. It has about 48 components.
- **PatternFly** is used primarily by products and applications. It is written mainly in React, with CSS shipped separately. It has about 90 components and substantially more product usage.
- A single application may run multiple PatternFly major versions side by side, including v5 and v6.
- Consumers include React applications, Drupal and other non-React hosts, tenant apps, plugin surfaces, and plain HTML/CSS users.

## Constraints

- The new system must coexist with RHDS and older PatternFly versions during a gradual transition.
- **Required delivery models.** The MVP provides three: (1) styles — CSS that teams use with their own HTML and JavaScript; (2) web components; (3) React components, native or wrapped. Styles are required by the charter, and a separate JavaScript behavior layer for styles is not required for the MVP. A proposal may recommend dropping or narrowing styles, but must say so explicitly: what is gained, what is lost, and what replaces it.
  - Narrowing includes, for example, serving HTML only through components so that the stylesheet is never consumable as a standalone CSS layer — styles live inside a component's shadow root and are addressed by IDs and class names that never load outside it — or keeping the CSS and dropping the behavior layer. If a path narrows styles this way, say who absorbs the cost.
- WCAG 2.2 AA is required in all supported modes and contexts. [APG patterns](http://w3.org/WAI/ARIA/apg/) are preferred but not required.
- Browser features must have been stable in Chrome, Edge, Firefox, and Safari for at least six months from the stable major release, unless a reliable polyfill is available. This applies to both CSS and JS. Progressive enhancement is an available escape hatch, but we aim for consistent experiences, so use it sparingly.
- **Prune, do not port.** Scope must be driven by intentional requirements, not by inheriting legacy feature surface. Leadership has named "simply blending legacy artifacts from RHDS and PatternFly" as the failure mode to avoid. This is a constraint on *scope*; it does not by itself decide how much architecture is shared.
- **AI-assisted development is a priority, not an adjective.** The charter targets agentic-first experiences and automated evaluators for component prioritization and quality. Evaluate AI-friendliness concretely:
  - Machine-readable component and token metadata.
  - Agent-readable documentation.
  - **Runnable examples.** HTML/CSS and web component examples run from a single file with no bundler, using CDN or published assets. React examples are copy-pasteable into a standard app without custom build configuration. An agent should be able to generate, run, and visually verify an example without assembling a toolchain.
  - Stable and predictable naming for attributes, props, and tokens.
  - Graceful degradation when an unknown attribute or prop is passed.
  - Copy-pasteable snippets.
  - **A Figma-to-code target of semantic HTML plus tokens.** Generated output — from an agent or a design tool — should land on meaningful HTML elements, design-system classes and attributes, and token references, not arbitrary `div`s, inline styles, or hard-coded values. Publish how a design maps to markup and tokens so generators have a target to hit.
- No fixed budget or timeline has been committed. Proposals must estimate relative effort and state assumptions.
- **Scale.** About 48 RHDS components and about 90 PatternFly components, with substantial but incomplete overlap.

## Non-goals

Out of scope: visual redesign, token naming, documentation platform choice, versioning policy, test infrastructure, design tooling, i18n/RTL, theming, icons, and data visualization. Detailed APIs for individual components are also out of scope.

Not goals to achieve:

- **Legacy parity.** No attempt at 1:1 feature or property parity with legacy RHDS or PatternFly component variations. Migration risk must still be captured.
- **Universal immediate adoption.** Migrating all existing products is not required. The MVP targets opt-in feature development and new priority experiences.
- **Unbounded redesign.** No exploratory redesign beyond the agreed Felt theme.

## Candidate paths

These paths are candidates, not preferences. The order below is not meaningful. Evaluate every path on the same criteria, and add at least one path not listed.

1. **Tokens and targeted bridges.** Keep RHDS and PatternFly largely as they are. Share a token set and invest only in narrow bridges for the highest-friction seams.
2. **React-first shared behavior core.** Use React as the primary authoring model, with a shared behavior layer and adapters for HTML and web components where needed.
3. **Light-DOM web-component-first.** Standardize on light-DOM web components, with React and HTML adapters where needed. Styles remain consumable as a standalone CSS layer, so this path keeps the HTML/CSS model closest to its current form.
4. **Shadow-DOM web-component-first.** Standardize on Lit or similar shadow-DOM web components, with React and HTML adapters where needed. Styles live inside each component's shadow root and are never loadable outside it, so HTML consumers use the components rather than authoring their own markup against a published stylesheet. This path narrows the styles deliverable. As its proponents describe it, the path commits to:

   - **Customization through the standard shadow-DOM interfaces only** — slots, `::part`, and CSS custom properties — in a deliberately restricted form. Access to light DOM is not offered as a customization route.
   - **Theming through custom properties**, plus container style queries where browser support allows (for example `--is-high-contrast-theme: true` for component-specific overrides).
   - **Migration cost for non-React hosts falls largely on consumers.** Drupal, plain-HTML, and other hosts that currently import PatternFly CSS to style their own markup would move to consuming components, at their own cost, with agent-written helpers and skills expected to offset it. Proposals must estimate that cost rather than assume it away.
   - **Components that cannot be encapsulated** would use platform primitives such as the Popover and Dialog APIs, or controlled escape hatches like RHDS's tooltip, which moves slotted content into a manually positioned light-DOM element. Proposals should say how many components need that, and what it does to the styles guarantee.
5. **CSS-first shared foundation.** Build a shared CSS and behavior foundation, with HTML, web-component, and React adapters.
6. **External headless foundation.** Use an external headless behavior library behind an internal contract, with adapters for HTML, web components, and React.

For each path, state the unit of unification, how behavior is shared or separated, how styling crosses light and shadow DOM, and what each consumption model guarantees.

## Evaluation criteria

Score each path 1–5 against these weighted criteria:

| Criterion | Weight |
| --- | --- |
| Fits non-negotiable constraints: coexistence, WCAG 2.2 AA, browser stability | Gate |
| Breaking impact and migration cost | 20% |
| Long-term maintenance burden | 20% |
| AI-friendliness (against the criteria above) | 15% |
| Accessibility risk | 15% |
| Browser-support risk | 10% |
| Time to first production component | 10% |
| Team learning cost and reversibility | 10% |

The required delivery models are **not** part of the gate. They are the default; a proposal that argues against one should be scored on its argument, not excluded from ranking.

## Questions to answer

1. Evaluate every listed path and at least one additional path.
2. Rank the paths and recommend one.
3. State the unit of unification and what it buys beyond shared tokens. Say how your recommendation satisfies each of the three parts of "unified," including what you assume "one experience" requires.
4. Explain how CSS and behavior are delivered across HTML, light DOM, and shadow DOM. State which customization surface is guaranteed (slots, `::part`, custom properties), which is refused, and how a consumer requests a new one.
5. State whether CSS ships as one bundle or per component/feature, and how model-specific styles are scoped so they cannot leak into components that do not implement the corresponding behavior.
6. Identify the top three risks and mitigations.
7. Sketch a migration path that supports mixed PatternFly major versions.
8. Define the smallest useful MVP, estimate relative effort, and state what you would deliberately leave out.
9. Separate facts from assumptions and cite sources for external claims.
10. State what evidence would change your recommendation.

## Response format

(a) per-path evaluation with scores, (b) ranked recommendation, (c) top risks and mitigations, (d) migration sketch, (e) MVP and relative effort, (f) assumptions and open questions. Lead with a one-paragraph executive summary. Keep the main body under ~2,000 words; put supporting detail in an appendix.
