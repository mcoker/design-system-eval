# Prompt: CSS-first spike — two components, three delivery surfaces

Paste everything below the line into a model. It is self-contained; the model
needs no other files.

---

You are building a small, working spike of a **CSS-first design-system
architecture**. The point is not to ship a design system. The point is to
produce measurable evidence about how much code is genuinely shared across
delivery surfaces, and how much is written once per surface.

Build it, run it, and report the measurements. Be honest about what did not
share.

## The architectural claim under test

One component has **one contract**: one stylesheet, one documented markup shape,
and — where the component has behavior — **one framework-free controller**.
Web component and React are thin adapters that produce the same markup and call
the same controller. No behavior logic may be duplicated in an adapter.

All three surfaces use **light DOM and global CSS classes**. Do not use shadow
DOM. That is deliberate: this spike tests the light-DOM branch.

## Build exactly two components

1. **Card** — static, no JavaScript.
   - Variants: default, with a header, with a footer, with a media region. No
     more than that.
   - Must be usable with hand-written HTML and nothing else.

2. **Tabs** — behavioral.
   - Roving tabindex, `aria-selected`, `role="tab"` / `role="tablist"` /
     `role="tabpanel"`, `aria-controls` and `aria-labelledby` wired correctly.
   - Keys: Left/Right (and Up/Down when vertical), Home, End. Selection follows
     focus.
   - Must render a usable static fallback with **JavaScript disabled**: all
     panels visible, the tab list visible as plain links or headings, nothing
     hidden.
   - The controller attaches to existing markup. It must not be responsible for
     creating the markup.

## Contract first

Before writing CSS or any adapter, write `CONTRACT.md` containing:

- The exact HTML for each component, as the consumer would write it.
- Every class name, attribute, and `data-*` hook, with one sentence on what it
  means. Use a `ds-` prefix.
- The state hooks the controller writes (for example `data-selected="true"`),
  and which CSS selectors depend on them.
- The public API of each controller: constructor/function signature, methods,
  and any events it dispatches.
- The token names it consumes.

Then implement the contract exactly. If you must deviate, change `CONTRACT.md`
first and say why in the report.

## Fixed constraints

- **CSS**: plain CSS, no preprocessor, no CSS-in-JS. One stylesheet per
  component plus one shared token stylesheet. Component rules live in
  `@layer ds.components`. Style by class and attribute selectors only; no tag
  selectors that would hit unrelated page elements; no `!important`.
- **Tokens**: a single `tokens.css` with custom properties
  (`--ds-color-*`, `--ds-space-*`, `--ds-font-*`, `--ds-radius-*`,
  `--ds-focus-*`). No token build pipeline. Roughly 15–25 tokens, no more.
- **Controller**: plain TypeScript (or plain JavaScript with JSDoc types if you
  prefer to skip a build step). No Lit, no React, no DOM framework, no
  dependencies. It must be importable by both adapters unchanged.
- **Web component**: a custom element (`<ds-tabs>`) that renders the contract
  markup into its own light DOM and calls the shared controller. No shadow root.
- **React**: a component that renders the same markup and calls the same
  controller from an effect. No behavior logic of its own.
- **Accessibility**: follow the APG Tabs pattern. Visible focus. Never rely on
  color alone. Respect `prefers-reduced-motion`.
- **No new dependencies** beyond React and React DOM.

## Required file layout

```
spike/
  CONTRACT.md
  tokens.css
  card/
    card.css
    index.html          # card only, no JS, opens directly from disk
  tabs/
    tabs.css
    tabs-controller.ts   # or .js — shared, imported by both adapters
    index.html           # web component example, opens directly from disk
  react-app/
    (minimal Vite or similar project)
    src/App.tsx
  MEASUREMENTS.md
```

The two `index.html` files must work opened straight from the filesystem with no
server and no bundler. That is part of what is being measured.

## MEASUREMENTS.md — the actual deliverable

This is why the spike exists. Be precise and be honest.

1. **Line counts.** Per file: total non-blank, non-comment lines. Then a table
   with three columns — *shared* (contract, CSS, controller), *web-component
   specific*, *React specific* — and the percentage of the total that is
   model-specific.
2. **Behavior duplication.** State the number of lines of behavior logic in each
   adapter. It should be zero. If it is not, quote them and explain why.
3. **What did not share.** Every piece of code you had to write twice, and what
   forced it.
4. **What the contract could not express.** Cases where the same CSS genuinely
   could not serve both surfaces identically, and why.
5. **Static fallback.** Describe what the tabs render with JavaScript disabled,
   and confirm you checked it.
6. **Time.** Roughly how long each part took, and which part dominated.
7. **Assumptions and open questions** — anything you had to guess.

## Definition of done

- `CONTRACT.md` matches the implementation.
- Both `index.html` files work with no server.
- Tabs work fully by keyboard in both the web-component and React examples,
  with identical behavior.
- Tabs are usable with JavaScript disabled.
- `MEASUREMENTS.md` contains real counts, not estimates.

## Out of scope

Do not build: a token pipeline, a docs site, a test framework, a build system
beyond what React needs, theming, dark mode, RTL, a component library, more
variants than listed, or a publishing setup. Do not write unit tests; state how
you would test it instead.

## Output

Write the files. Then return, in at most 300 words: the file tree, the headline
percentage of model-specific code, and the two or three things you could not
share and why.

---

## Optional third component

If you also want to test the inward-ARIA and native-form branch (the part the
CSS-first design routes to light DOM), add this to the component list:

> 3. **Text field** — label, help text, error text, a native `<input>`, and
>    `aria-describedby` wiring. Must work as plain HTML with no JavaScript at
>    all, and must be usable inside the React app without a separate
>    implementation.

That adds a case where the contract has to carry accessibility relationships
that a shadow boundary would break, which is the strongest single argument for
the light-DOM branch.
