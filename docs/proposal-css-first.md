# Proposal: One Foundation, Three Ways to Consume It

Prepared for leadership review on 1 December 2026.

## The recommendation

Build one shared foundation, and let each delivery model be a thin layer on top of it. The foundation is four things: one set of design tokens, one stylesheet per component, one piece of interaction code per component for keyboard, focus, and screen-reader behavior, and one framework-neutral module per component for its own state and rules. The plain HTML version, the web component, and the React component all use that same foundation instead of reimplementing it.

Do not try to make every component identical on every surface. Combine components where combining them genuinely helps, and say so plainly where it does not.

## What "unified" means here

1. **One token source.** A single set of tokens, used by every surface.
2. **Consolidated components.** Components combined where it serves users. Where a component cannot sensibly be combined, it stays specific to one surface, as a decision we record and defend rather than a default.
3. **One experience.** The same behavior and the same look for the same component. Not necessarily the same list of components on every surface, and not one-to-one parity with the old systems.

## How the pieces fit together

- **Tokens.** One source, published as CSS custom properties. Every layer reads the same names.
- **Stylesheet.** One per component, written against classes and attributes rather than page structure.
- **Interaction code.** One file per component, holding the keyboard, focus, and screen-reader behavior.
- **Core logic.** One framework-neutral module per component, holding its own state and rules — step order and branching in a wizard, sorting and selection in a table — with no React and no DOM.
- **Wrappers.** The plain HTML version is the stylesheet plus both shared modules. The web component and the React component load them and add almost nothing of their own.

Every layer targets WCAG 2.2 AA in every supported mode. Because the keyboard, focus, and screen-reader behavior is written once and shared, accessibility is a property of the foundation rather than something each adapter re-earns.

Because the markup, classes, tokens, and attributes are explicit and published, a design tool or an agent has a stable target to generate against, instead of free-form HTML.

## Where business logic goes

A component is more than styling and keyboard handling. A multi-step wizard has step order, branching, and a rule about when the user may advance. A data table has sorting, filtering, selection, and column state. That is logic, and it should not be written twice.

It goes in the core layer: a framework-neutral module per component, with no React and no DOM, holding the component's own state and rules. The web component and the React component both bind to it and add only rendering and lifecycle. If a wizard's step rules were reimplemented in each adapter, the components where duplication hurts most would be the ones the foundation did not cover.

The line that keeps this sane: **the component owns the mechanism, and the application owns the meaning.** The wizard knows a step must pass before the user advances; the application decides what passing means. The table knows how to sort and select; the application owns the data, the permissions, and the row actions.

Not every component needs all four layers. A button needs styling and behavior, not a state machine. A wizard and a table do.

## Which DOM the web component uses

This needs to be explicit, because it changes what we can promise.

**Web components use shadow DOM.** That is what stops a page's styles from breaking a component, and stops one component from breaking another.

Form controls and labels that cross the shadow boundary are the known hard case, and shadow DOM does not have to be given up for them. The established pattern, and the one the web-component proposal takes, is form-associated custom elements with `ElementInternals`: `setFormValue` for form submission, `internals.labels` and `ariaLabelledByElements` for a label that lives outside the component, and `delegatesFocus` for focus. Reflected ARIA properties resolve outward, which is the direction a shadow control needs to point at an external label, and they have been available in all four supported browsers since April 2025. Accessibility testing uses `axe-core` with the Web Components Community Group protocol, so cross-root semantics do not register as false positives.

There are no light-DOM components. Where a consumer needs to own the markup, the CSS layer is the answer, not a web component.

The plain HTML version and the web component use the **same stylesheet**. One file, attached to the page for plain HTML and to the component's own root for the web component, using a browser feature that has shipped in all four supported browsers for several years. The sheet is written so each context ignores what does not apply to it: `:host` rules are inert on the page, and rules for consumer-supplied content are paired with `::slotted` rules that are inert inside a shadow root. That is one file with a small number of rules written twice, not two implementations. The duplication concentrates in two places — the host shell, and the content edge of components that wrap arbitrary markup, such as a card. Components that own their content, such as a button or a tab, need almost none. Because each component adopts only its own sheet, one component's rules cannot reach another's internals.

The trade-off is honest: shadow DOM hides a component's internals, so customization from outside has to go through CSS custom properties and a published list of named parts. That surface should be small, documented, and versioned.

## What we keep

HTML and CSS stay, and stay first-class. A stylesheet that a team can use with its own markup is genuinely valuable, and we should not give it up.

What changes is what the CSS layer promises on its own. A stylesheet can fully serve content and the controls the browser already implements: buttons, inputs, details, dialogs. It cannot give a team tabs, menus, or comboboxes, because those depend on keyboard and focus logic the browser does not provide. The stylesheet can style that markup, but the behavior has to come from a component.

This is not a classification of what ships. Every component ships all three ways: plain HTML and CSS, web component, and React. The narrower promise is only about the stylesheet used alone, with a team's own markup and its own JavaScript. We should say that out loud rather than let people discover it.

## Why not web components only

The alternative on the table draws a line between today's products and new work. The problem is what the split leaves out.

**It has no React output.** OSC is a huge product, but it is not the only React application that will want to stay on React. Under a web-components-only system, not only are we telling them to use a legacy system with a theme instead of the new one; we also risk those teams either never joining Felt or forking the design system and maintaining it themselves. A design system that its largest consumers cannot adopt is **not a unified system**.

**The new system gives up HTML and CSS.** Shadow DOM protects a component's internals, but it also puts the styling inside the component, where a team that writes its own markup cannot reach it. That costs a number of things. Teams already use HTML and CSS today and could keep using it with no rewrite. At least some RHDS consumers want it, and it serves them: a stylesheet performantly renders on the server, adds no component runtime, and does not shift the page while JavaScript loads. And PatternFly has a long, proven history of shipping HTML and CSS, which makes it one of the least speculative things in this discussion. This solution makes it a priority in the new system instead of pushing it off to be supported in legacy PatternFly.

**The difference is the foundation.** Rather than a new system aimed at a different set of surfaces, this proposal puts one foundation underneath all of them: a foundation shared by HTML, web components, and React, with the same tokens, styles, behavior, and component rules. That is what makes it one system rather than two — legacy PatternFly with a theme, and new work on a separate component system.

## Considerations

This design assumes that writing the keyboard, focus, and screen-reader logic more than once per component is a cost worth removing. If that duplication is acceptable, two libraries sharing only tokens is a legitimate and cheaper option, and should be compared on its own terms rather than dismissed.

Whether the duplication is worth removing is a business question rather than an architectural one, and it changes the recommendation more than any technical detail does.

## Supporting material

The analysis behind this proposal is in the design-system-eval repository, on the run/narrow-amended branch: https://github.com/mcoker/design-system-eval/tree/run/narrow-amended. It contains a thorough problem statement, a comparison of eight candidate architectures, two judging memos, and an audit of the evaluation itself.

The strongest case against this recommendation is the steelman for a shadow-DOM web-component-first system. It argues that shadow DOM turns the styling contract from an advisory convention into an enforceable invariant, and that the guarantee is worth losing a standalone stylesheet for. It scored 2.75 against 3.90 and 3.70 for the CSS-first foundation, with the gap driven by migration cost and the loss of HTML and CSS support rather than any technical weakness. The audit confirms the weighted arithmetic and the shared ranking, but found that the primary memo reused the proposal author's own scores and misattributed some objections, so the result is a consistent signal rather than independent confirmation.
