# Steelman: Option 1 — Keep both systems; share only tokens

## The case

The problem statement quietly dismantles the main justification for unifying component architectures: "Full component parity across consumption models is not required," and components sharing a name need not share a behavior contract. Once parity is off the table, a shared component foundation must earn its keep purely through deduplication of internal work — and at this organization's scale (~48 + ~90 components, with substantial but incomplete overlap), that deduplication is smaller than it looks and takes years to realize. Option 1 is the only option whose benefits arrive in the first quarter rather than the third year.

RHDS and PatternFly serve genuinely different audiences with genuinely different requirements. Marketing sites need SEO-friendly light DOM, small payloads, CDN-deliverable pages with no build step, and long-lived stable markup. Product applications need React ergonomics, complex stateful components (data tables, wizards, multi-version coexistence including v5/v6 side by side), and tight framework integration. The problem statement already concedes these diverge: "a marketing table and an application table may be different components." If the components are going to be different anyway, a shared behavior layer mostly unifies the *simple* things (buttons, inputs) — exactly the components that are cheapest to duplicate and most stable when duplicated. The expensive, high-risk components — the ones where shared behavior would actually pay — are precisely the ones the statement permits to diverge.

The token layer is where unification delivers real, immediate value: one visual language, one source of truth for color/spacing/typography, one theming story, one Figma-to-code token vocabulary. That is what users see; that is what "unified design system" means to a designer or an executive. RHDS's Lit architecture is not a liability for marketing; PatternFly's React-plus-separate-CSS architecture is not a liability for products. Both are *good at their jobs*. Option 1 keeps two proven, documented, accessibility-tested libraries and changes only the design language underneath them — the smallest change that produces the largest visible unification.

Finally, option 1 is the only option that is fully reversible. If a shared foundation later proves necessary, you can build it incrementally under a token-unified world. If you commit to a new unified architecture now and it stalls — and new design systems in large organizations stall more often than they land — you end up supporting *three* systems indefinitely. Option 1 caps the worst case at two.

## Mechanism

- **Token pipeline:** A single token source (design tokens in a platform-neutral format) compiles to: (a) RHDS's existing custom-property consumption, (b) PatternFly's CSS custom properties, and (c) raw CSS custom properties for the HTML/CSS model, which continues to be served by PatternFly's separate CSS package with the new token names aliased in. Per-model compatibility shims map legacy token names to the new set during transition.
- **What's shared:** tokens, token documentation, accessibility conventions (where the two libraries already align), and the Figma-to-token vocabulary. Nothing else is shared by decree.
- **What's per model:** everything above tokens — components, behavior, APIs, release cadence, docs. RHDS remains Lit/shadow DOM; PatternFly remains React with its CSS package.
- **Authoring/consuming:** unchanged for both audiences. An RHDS author writes Lit components as today; a PatternFly consumer installs React packages as today. The only new artifact either touches is the token package.
- **AI-friendliness:** invest in what agents need *per system*: machine-readable metadata for both libraries' components, stable naming, copy-pasteable snippets (already strong for RHDS's no-build web components and PatternFly's copy-pasteable React), and a published Figma-to-markup-and-tokens contract per system. Runnable single-file examples exist today in both ecosystems; option 1 preserves rather than rebuilds them.

## Why it beats the obvious objections

**"Two of everything forever; duplicated fixes and drift."** Much of the duplication is already sunk and amortized — these libraries exist, are tested, and are documented. The marginal cost of fixing a bug twice in stable, mature components is far lower than the cost of building and maintaining a new behavior layer plus three delivery surfaces plus migration for both audiences. Drift is real but is a *design language* problem, and the token layer is what suppresses it: visual drift is capped by shared tokens; behavior drift between a marketing card and an application card is not drift — the statement explicitly blesses it as divergence.

**"The token layer unifies visuals but not behavior or APIs."** Correct, and acceptable: accessibility is the real risk of divergence, and it is addressed by shared accessibility conventions, shared APG-pattern references, and shared audit tooling at the token-and-contract level rather than by sharing implementation. WCAG 2.2 AA is a per-component property; both existing libraries already carry it. A new unified behavior layer would *introduce* accessibility risk during the years it takes to reach parity with two mature, audited libraries.

**"This isn't really a new design system."** It is if the new name, new token set, and refreshed docs/marketing ship under it — and the statement scopes out visual design changes, which is where a "new system" is experienced. Option 1 delivers the rebrand and the unified language without betting the roadmap on a re-architecture.

## Cost

- **Token pipeline + builds for three outputs:** 4–6 engineer-weeks.
- **Retrofitting token consumption in RHDS and PatternFly (aliasing, deprecations, audits):** 8–12 engineer-weeks across both teams.
- **AI-friendliness workstream (metadata, snippet/contract publication per library):** 6–8 engineer-weeks, parallelizable.
- **Docs unification (one surface, two component catalogs):** 4–6 engineer-weeks.

Total ≈ 22–32 engineer-weeks — a quarter of the cost of options 2 or 3, whose behavior layers alone are multi-quarter efforts. **Q1:** token pipeline live, both libraries consuming the unified set behind flags, metadata format published. **Q2:** default-on tokens in both libraries' next minors, agent-facing docs contract, Figma token vocabulary shipped. First production usage is trivially available because components already exist.

## Conditions

This option is clearly right if: (1) the organization's actual goal is a unified *design language and brand*, not a unified codebase; (2) both teams remain funded to maintain their libraries (no headcount consolidation is the driver); (3) AI-friendliness can be met by metadata and docs contracts rather than by single-implementation components.

It is clearly wrong if: maintenance headcount is being cut such that two libraries cannot be sustained; or leadership requires one component implementation per behavior contract as a hard requirement, not a preference.

## Acknowledged weaknesses

1. **Duplicated bug fixes remain forever** in the overlap zone (~30–40 components by assumption). Mitigation: shared accessibility test suites and conventions; accept visual-simple-component duplication as cheap.
2. **No single behavior contract for agents to target** — an agent must learn two catalogs. Mitigation: a unified metadata/docs layer presenting both under one namespace and one token vocabulary, so the agent surface is unified even where code is not.
3. **Optics:** "new design system" that is two old libraries plus tokens may underwhelm. Mitigation: be honest that this is the strength — proven components, new language, minimal risk — and let the renamed token set and unified docs carry the brand.

*Assumption dependency:* the case leans heavily on parity not being required and on both teams staying funded; if either assumption breaks, the case weakens materially.
