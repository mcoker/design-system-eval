# Proposal: One Foundation, Three Deliverables

This document proposes one shared foundation for the three delivery models the MVP requires: styles (HTML and CSS), web components, and React. It describes what the foundation is, what each layer owns, and what each delivery model guarantees. Its scope is the architecture, not a comparison of alternatives.

## The recommendation

Build one shared foundation, and let each delivery model be a thin layer on top of it. The foundation is four things: one set of design tokens, one stylesheet per component, one behavior file per component for keyboard, focus, and screen-reader behavior, and one rules file per component for its own state and logic. The behavior and rules files are plain JavaScript or TypeScript, with no framework dependency. The plain HTML version, the web component, and the React component all use that same foundation instead of reimplementing it.

Not every component needs to exist on every surface. Combine components where combining them genuinely helps, and say so plainly where it does not.

## What "unified" means here

1. **One token source.** A single set of tokens, used by every surface.
2. **Consolidated components.** Components combined where it serves users. Where a component cannot sensibly be combined, it stays specific to one surface, as a decision we record and defend rather than a default.
3. **One experience.** The same behavior and the same look for the same component. Not necessarily the same list of components on every surface, and not one-to-one parity with the old systems.

## React is a deliverable

OSC is a large product, and it will not be the only React application that stays on React. Those teams need what every other team gets — the same tokens, styles, and behavior — in native React, with no wrapper, no second technology, and no migration. React is one of the three deliverables, with the same standing as the other two.

Unified means the largest consumers can adopt it without changing how they build.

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

It goes in the core layer: a framework-neutral module per component, with no React and no DOM, holding the component's own state and rules. The web component and the React component both bind to it and add only rendering and lifecycle. The core layer is what keeps a wizard's step rules from being written once per adapter — the components where duplication would hurt most.

The line that keeps this sane: **the component owns the mechanism, and the application owns the meaning.** The wizard knows a step must pass before the user advances; the application decides what passing means. The table knows how to sort and select; the application owns the data, the permissions, and the row actions.

Not every component needs all four layers. A button needs styling and behavior, not a state machine. A wizard and a table do.

## The DOM model

Web components use shadow DOM. That is what stops a page's styles from breaking a component, and stops one component from breaking another.

Form controls and labels that cross the shadow boundary are the known hard case, and shadow DOM does not have to be given up for them. The established pattern is form-associated custom elements with `ElementInternals`: `setFormValue` for form submission, `internals.labels` and `ariaLabelledByElements` for a label that lives outside the component, and `delegatesFocus` for focus. Reflected ARIA properties resolve outward, which is the direction a shadow control needs to point at an external label, and they have been available in all four supported browsers since April 2025. Accessibility testing uses `axe-core` with the Web Components Community Group protocol, so cross-root semantics do not register as false positives.

There are no light-DOM components. Where a consumer needs to own the markup, the CSS layer is the answer, not a web component.

The plain HTML version and the web component use the **same stylesheet**. One file, attached to the page for plain HTML and to the component's own root for the web component, using a browser feature that has shipped in all four supported browsers for several years. The sheet is written so each context ignores what does not apply to it: `:host` rules are inert on the page, and rules for consumer-supplied content are paired with `::slotted` rules that are inert inside a shadow root. That is one file with a small number of rules written twice, not two implementations. The duplication concentrates in two places — the host shell, and the content edge of components that wrap arbitrary markup, such as a card. Components that own their content, such as a button or a tab, need almost none. Because each component adopts only its own sheet, one component's rules cannot reach another's internals.

The trade-off is real: shadow DOM hides a component's internals, so customization from outside has to go through CSS custom properties and a published list of named parts. That surface should be small, documented, and versioned.

## The CSS deliverable

HTML and CSS are a first-class deliverable. A stylesheet a team can use with its own markup is genuinely valuable, and the system keeps it.

The stylesheet serves content and the controls the browser already implements: buttons, inputs, details, dialogs. It does not provide the keyboard and focus logic for tabs, menus, and comboboxes. For those, the stylesheet provides the styling and a component provides the behavior.

Every component still ships all three ways: plain HTML and CSS, web component, and React. The narrower promise applies only to the stylesheet used alone, with a team's own markup and JavaScript.

## Assumptions

This design assumes that writing the keyboard, focus, and screen-reader logic more than once per component is a cost worth removing. Whether it is worth removing is a business question rather than an architectural one, and it changes the recommendation more than any technical detail.

## Background

The problem statement and the comparison of candidate architectures are in the design-system-eval repository, on the run/narrow-amended branch: https://github.com/mcoker/design-system-eval/tree/run/narrow-amended
