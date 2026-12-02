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

## Where business logic goes

A component is more than styling and keyboard handling. A multi-step wizard has step order, branching, and a rule about when the user may advance. A data table has sorting, filtering, selection, and column state. That is logic, and it should not be written twice.

It goes in the core layer: a framework-neutral module per component, with no React and no DOM, holding the component's own state and rules. The web component and the React component both bind to it and add only rendering and lifecycle. If a wizard's step rules were reimplemented in each adapter, the components where duplication hurts most would be the ones the foundation did not cover.

The line that keeps this sane: **the component owns the mechanism, and the application owns the meaning.** The wizard knows a step must pass before the user advances; the application decides what passing means. The table knows how to sort and select; the application owns the data, the permissions, and the row actions.

Not every component needs all four layers. A button needs styling and behavior, not a state machine. A wizard and a table do. Components should be sorted by which layers they need before any are built. Crossing that line is how a design system turns into an application framework, which is the compromise the charter warns against.

## Which DOM the web component uses

This needs to be explicit, because it changes what we can promise.

**Web components use shadow DOM.** That is what stops a page's styles from breaking a component, and stops one component from breaking another.

Form controls and labels that cross the shadow boundary are the known hard case, and shadow DOM does not have to be given up for them. The established pattern, and the one the web-component proposal takes, is form-associated custom elements with `ElementInternals`: `setFormValue` for form submission, `internals.labels` and `ariaLabelledByElements` for a label that lives outside the component, and `delegatesFocus` for focus. Reflected ARIA properties resolve outward, which is the direction a shadow control needs to point at an external label, and they have been available in all four supported browsers since April 2025. Accessibility testing uses `axe-core` with the Web Components Community Group protocol, so cross-root semantics do not register as false positives.

Light DOM is not used for components. Where a consumer needs to own the markup, the CSS layer is the answer, not a web component.

The plain HTML version and the web component use the **same stylesheet**. One file, attached to the page for plain HTML and to the component's own root for the web component, using a browser feature that has shipped in all four supported browsers for several years. The sheet is written so each context ignores what does not apply to it: `:host` rules are inert on the page, and rules for consumer-supplied content are paired with `::slotted` rules that are inert inside a shadow root. That is one file with a small number of rules written twice, not two implementations. The duplication concentrates in two places — the host shell, and the content edge of components that wrap arbitrary markup, such as a card. Components that own their content, such as a button or a tab, need almost none. Because each component adopts only its own sheet, one component's rules cannot reach another's internals.

The trade-off is honest: shadow DOM hides a component's internals, so customization from outside has to go through CSS custom properties and a published list of named parts. That surface should be small, documented, and versioned.

## What we keep

HTML and CSS stay, and stay first-class. A stylesheet that a team can use with its own markup is genuinely valuable, and we should not give it up.

What changes is what the CSS layer promises on its own. A stylesheet can fully serve content and the controls the browser already implements: buttons, inputs, details, dialogs. It cannot give a team tabs, menus, or comboboxes, because those depend on keyboard and focus logic the browser does not provide. The stylesheet can style that markup, but the behavior has to come from a component.

This is not a classification of what ships. Every component ships all three ways: plain HTML and CSS, web component, and React. The narrower promise is only about the stylesheet used alone, with a team's own markup and its own JavaScript. We should say that out loud rather than let people discover it.

## Why not web components only

The alternative on the table draws a line between today's products and new work. Existing products stay on PatternFly React and receive a Felt theme, which is a new paint job on the old system. New work gets shadow-DOM web components. Nobody migrates, and that part is genuinely right.

The problem is what the split leaves out.

**It has no React output.** OSC is the largest product, but it is not the only React application that will want to stay on React. Under a web-components-only system, every one of those teams either never joins Felt or copies it and maintains a fork. A design system that its largest consumers cannot adopt is not a unified system.

**It gives up HTML and CSS.** Shadow DOM protects a component's internals, but it also puts the styling inside the component, where a team that writes its own markup cannot reach it. That costs three things. Teams already use HTML and CSS today and could keep using it with no rewrite. RHDS consumers want it, and it serves them: a stylesheet renders on the server, adds no component runtime, and does not shift the page while JavaScript loads. And PatternFly has a long, proven history of shipping HTML and CSS, which makes it the least speculative thing in this discussion.

**It is a second RHDS.** A web-components-only system that follows RHDS's architecture, with adjustments, is hard to tell apart from RHDS with a new name. If that is the intent, it should be said plainly. If it is not, the two systems need a shared foundation, and that foundation is what this proposal builds.

## The one decision that is yours

**Does the keyboard, focus, and screen-reader code have to be written once and used by all three versions, or is writing it more than once acceptable?**

A practical way to answer it: when the same keyboard bug shows up in three places, is fixing it three times acceptable?

If the answer is yes, then two libraries sharing only tokens is a legitimate and much cheaper answer, and should be compared honestly rather than dismissed. If the answer is no, the plan above follows, because that is the only way to prove the single copy is achievable.

That is a business call, not a technical one, and it changes the answer more than any architecture detail.

## What we are not doing

- Not rebuilding either existing system.
- Not changing the visual design.
- Not dropping HTML and CSS support.
- Not committing to a delivery date, a headcount, or the full component catalog.
- Not migrating products.

## Where we would start

Not with the full catalog. Two components, a card and tabs, built three ways each and placed on one page that also loads PatternFly v5, PatternFly v6, RHDS, and a Drupal-style reset. That is enough to show whether one keyboard fix really reaches all three versions, and whether the page holds together when both PatternFly versions are present.

It is a small, bounded first step. If it works, the rest follows the same shape. If it does not, we find out before the catalog is committed, which is the point.

## What this will not settle

Two facts are still unknown, and neither can be resolved by architecture discussion. The first is how many teams actually write their own markup against our CSS today, and how much that would cost them to change. The second is how much the two component sets genuinely overlap. Both are answered by looking at real code and real consumers, not by choosing an architecture.
