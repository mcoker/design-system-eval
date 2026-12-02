# Steelman: Shadow-DOM Web-Component-First

## The case

The fragmentation Red Hat is paying for is not a component-count problem. It is a *styling-contract* problem. RHDS and PatternFly ship two visual contracts that are both advisory: CSS is global, so every consumer can override, patch, or accidentally collide with it. Wrapper work, style patching, layout instability, and inconsistent accessibility all follow from the same root cause — nothing in the platform makes a component's visual and behavioral contract enforceable. Shadow DOM is the only mechanism in the web platform that converts that contract from a convention into an invariant.

This is why the shadow-DOM path is the right *long-term* architecture rather than merely a defensible one. The problem statement already concedes the hardest fact: a single application runs multiple PatternFly majors side by side, including v5 and v6. In a global-CSS world that is a permanent collision-avoidance exercise, and it is a large share of the "version mismatch" pain. When each component encapsulates its own styles inside a shadow root, two majors can coexist in one DOM the way two npm packages coexist in one bundle: isolated, and no one else's problem. Encapsulation dissolves that class of bug at the root instead of managing it forever.

It is also the most honest answer to the delivery-model constraint. The charter requires styles, web components, and React. The shadow-DOM path narrows the styles deliverable — styles live inside the shadow root and are never loadable as a standalone layer — and that narrowing is a feature, not a concession to be apologized for. What HTML and Drupal consumers lose (the ability to author arbitrary markup against a published stylesheet) they gain in a component that is guaranteed to render, behave, and meet WCAG the same way everywhere. The alternative — "keep the CSS, hope people don't fight it" — is precisely the world that produced the problem. We replace a per-consumer styling contract with a single component contract plus tokens.

Finally, this path is the strongest fit for the AI-first mandate, because a custom element is the ideal unit for an agent. It is self-describing (`custom-elements.json`), stable-named, gracefully degradable on unknown attributes, and — critically — runnable as a *single HTML file* that imports from a CDN with no bundler. That is exactly the "runnable example" bar the charter sets, and no other path hits it as cleanly. A design tool or agent targeting semantic HTML plus tokens lands inside the shadow root, where the part and token contract is published and checkable.

## Mechanism

Four layers, one shared core:

1. **Tokens (one source).** DTCG-format tokens compiled to CSS custom properties. Every layer reads the same names. This is the only thing shared byte-for-byte across all three delivery models.
2. **Base element.** A Lit base class carrying the cross-cutting contract: accessibility mixins (focus management, `ElementInternals` ARIA wiring, form association via `attachInternals`), token consumption, a versioned **part-name registry**, custom-property allowlists, and graceful degradation for unknown attributes.
3. **Components.** Each component is a custom element with a shadow root, semantic internal markup, named slots for composition, and a *published, restricted* `::part` surface. Behavior lives exactly once, here. Customization is limited to slots, `::part`, and custom properties; light-DOM access and global CSS overrides are refused by design. Theming uses custom properties plus container style queries (`@container style(--is-high-contrast-theme: true)`), gated on the six-month stability rule with a host-level custom-property fallback.
4. **Delivery.** Components ship as per-component ESM plus a bundle. React components are *generated* from `custom-elements.json`, not hand-written, so props, events, and types track the source of truth. The "styles" deliverable becomes token CSS plus a small, documented set of layout utilities — not component CSS.

**Authoring:** a Lit class with `static styles` built from token-aware helpers, declared `parts` and `slots` in JSDoc, emitted to `custom-elements.json`. **Consuming:** `<rh-card variant="primary">…slotted…</rh-card>`. **Requesting new customization:** file a part-name or custom-property request against the registry; the registry is versioned and additive.

**Non-encapsulable components.** Popover and dialog use platform primitives (Popover API, top layer). Tooltip uses the RHDS-style controlled escape hatch — slotted content moved into a manually positioned light-DOM element. Estimate: 5–8 of ~60 consolidated components. Each is recorded as an explicit exception, so the styles guarantee is "encapsulated unless listed in the exception registry."

## Why it beats the obvious objections

- **"Shadow DOM breaks forms and a11y."** Form-associated custom elements and `ElementInternals` solve form participation; cross-boundary labeling uses element references. These are base-class concerns written once, not per-component risks.
- **"You abandoned the required styles model."** The charter permits narrowing if stated. We state it, keep tokens plus utilities, and name the replacement (components). The styles model was already the failure surface.
- **"Non-React hosts pay for this."** They do, and we say so. But it is a one-time adoption cost, not perpetual patching, and agent-written helpers and skills offset it.
- **"React developers dislike custom elements."** Generated wrappers fix props and events; Declarative Shadow DOM plus Lit SSR fix rendering.
- **"Drupal loses markup control."** True for bespoke theming; `::part` covers most of it, and the rest becomes a justified exception or a component change request.

## Cost (engineer-weeks, relative)

| Workstream | ew |
|---|---|
| Token pipeline integration | 8 |
| Base element, a11y mixins, part registry | 12 |
| Component consolidation + core authoring | 45 |
| React wrapper generation | 7 |
| Styles/tokens + utilities + docs | 7 |
| DSD/SSR + polyfill strategy | 5 |
| Migration bridges (PF v5/v6 coexistence) | 10 |
| Agent tooling (metadata, single-file examples, evaluators) | 9 |

**Q1:** tokens, base element, part registry v0, 8–10 priority components, wrapper-generator alpha, single-file example harness, DSD prototype.
**Q2:** 20–25 components, wrapper generator GA, Lit SSR, PF v6 coexistence bridge, styles-narrowing guidance, first agent evaluator.

## Conditions

**Clearly right when:** (1) non-React and multi-framework hosts — Drupal, plugin surfaces, tenant apps — are a durable share of surfaces; (2) the org accepts narrowing styles to components plus tokens; (3) the org will fund a base class, part-registry governance, and generated wrappers.

**Clearly wrong when:** (1) consumers overwhelmingly must author bespoke markup against a stylesheet (heavy custom Drupal theming) and cannot absorb component adoption; (2) performance or SEO budgets cannot tolerate shadow boundaries at the required element scale; (3) the team cannot sustain Lit expertise and generated-wrapper infrastructure.

**Assumptions and dependence:** the case leans hardest on (a) multi-major coexistence being a major pain source — high dependence; (b) container style queries reaching the six-month bar — medium, fallback exists; (c) agent tooling being able to offset host migration cost — medium. If coexistence were minor and hosts were overwhelmingly plain-HTML stylesheet consumers, the case weakens substantially.
