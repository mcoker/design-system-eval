# Architecture Evaluation Synthesis & Decision Memo (Cross-Check)

**Inputs synthesized:** `problem-statement.md`, four independent proposals (`proposal-claude-opus-5-5.md`, `proposal-deepseek-v4-1-flash.md`, `proposal-glm-5-3.md`, `proposal-gpt-sol-6-1.md`), four corresponding red-team reviews (`redteam-proposal-*.md`), and two option steelmans (`steelman-option-1-glm-5-3.md`, `steelman-option-2-deepseek-v4-1-flash.md`).

---

## 1. Decision Memo

### Recommendation

**Do not authorize a full MVP build (42–124+ engineer-weeks) or commit to a single rendering/behavior variant today.** Instead, **adopt the consensus architectural direction** — a *shared foundation (unified tokens, shared CSS, and genuinely shared behavior primitives) with separate components where models diverge, plus a narrowed HTML/CSS guarantee* — **strictly gated behind a 4-week, ~6–8 engineer-week Phase 0 de-risking spike** and three management/factual confirmations.

### Why

All four independent proposals converged on the same structural family: unify the foundation rather than the component catalog, reject full-catalog Shadow-DOM Web-Component-First (Option 2) for PatternFly's React installed base, and keep HTML/CSS only in narrowed form (visuals + native semantics + supplied vanilla JS; no WCAG guarantee for hand-written JS).

However, **the current evidence cannot break the ties among the four competing implementations of that direction — or fully rule out Option 1 as a fallback**:

- Every proposal received at least one **fatal or near-fatal red-team objection** turning on unmeasured technical facts: cross-root ARIA and React reconciliation conflicts in Shadow DOM (Opus O2, GPT O1) vs. lost `<slot>` composition and inward PatternFly reset bleed in Light DOM (GLM O1–O2, DeepSeek O6); minor-version custom-element registry collisions in tenant apps (Opus O3, GPT O6); and an internal 60% template-cost contradiction (Opus O1).
- Normalized **one-time foundation estimates span 4× (26–104 engineer-weeks)** across proposals for the same architectural family, and none verified an external headless kernel (e.g., Zag.js) despite three proposals listing it as a strong runner-up.
- On raw rubric evidence alone, **Option 1 (tokens + unified metadata/docs, 22–32 ew)** scores **3.65** — slightly above the highest-scoring full proposal (**GPT Sol 6.1, 3.55**) — and is excluded only by treating "shared behavior primitives" as a hard gate.

### Confidence

- **High** in rejecting Option 2 (full Shadow-DOM WC-first), rejecting forced component parity, and narrowing the HTML/CSS guarantee.
- **Low-to-medium** in choosing among Light-DOM Option 3, Shadow-DOM Option 3/4, External-Kernel Option 4, or Option 1 until empirical Phase 0 measurements exist.

### Required Phase 0 Spike & Decision Gates (4 weeks, ~6–8 engineer-weeks)

All four red teams independently converged on the same cheapest experiment:

1. **Cross-model behavior proof (Weeks 1–2):** Implement **Tabs** and **Modal Dialog** (or **Dropdown Menu**) from one controller across HTML/vanilla, Lit (light-DOM and shadow-DOM variants), and React (controlled state + one SSR route). Run a parallel timeboxed **Zag.js** spike on the same two widgets.
2. **Real coexistence & registry test (Week 3):** Drop both variants into a live mixed **PatternFly v5 + v6 + RHDS** shell (testing both CSS load orders and `@layer` tampering) and load **two minor versions** of a custom element.
3. **Real AT & effort audit (Week 4):** Test under **VoiceOver, NVDA, and JAWS** plus forced-colors/dark mode; log hours by task (foundation vs. marginal) and lines of model-specific policy code; verify exact 4-browser release dates against the 6-month rule.

**Exit rules:**

- **Proceed with Light-DOM Option 3** if light-DOM components pass PF v5/v6 coexistence without `!important`, RHDS consumers do not require shadow `<slot>`/encapsulation, and adapter policy duplication is ≤20%.
- **Proceed with Shadow-DOM Shared Foundation (GPT/Opus path)** if shadow encapsulation is mandatory, *only if* cross-root ARIA and React reconciliation pass with ≤20% duplicated policy and minor-version registry coexistence is solved.
- **Adopt an External Headless Kernel (Zag.js)** under the chosen DOM model if it meets the 6-month browser rule, drives HTML/Lit/React cleanly, passes AT audits, and cuts kernel+adapter effort by ≥25% without accessibility exceptions.
- **Stop at Option 1 (tokens + unified metadata/docs)** — preserving Phase 0's token/metadata artifacts — if the spike fails cleanly sharing behavior, no dedicated primitives team can be staffed, or leadership confirms shared behavior is an ROI choice rather than a hard mandate.

### Conditions Under Which to Revisit

- Leadership confirms or relaxes the "shared behavior primitives" gate, or caps foundation capacity below ~40 ew net of legacy support.
- Cross-root ARIA (Reference Target) and Scoped Custom Element Registries clear the 6-month, 4-browser gate and product telemetry shows React 19 native custom elements without SSR are acceptable (re-opens Option 2).
- Measured marginal effort per component shows template/wiring exceeds 50% of per-component cost (favors thin adapters or external kernel over dual native renderers).

---

## 2. Agreement Map

Independent convergence across reviewers provides the highest-confidence signals in this evaluation:

| Area of Convergence | Agreement Level | What Reviewers Independently Concluded |
|---|---|---|
| **Shared foundation, separate components** | 4/4 proposals | Unify tokens, styling primitives, and genuinely identical behavior primitives; do *not* unify component catalogs or force parity across marketing and application use cases. |
| **Reject Option 2 (Shadow-DOM WC-first)** | 4/4 proposals | Ranked lowest among eligible options (2.75–3.25 self-scores) due to disruption to PatternFly's larger React/light-DOM installed base, cross-root ARIA/shadow hazards, React SSR/forms friction, and duplicate HTML/CSS surface. |
| **Keep HTML/CSS, but narrowed** | 4/4 proposals | Maintain CSS + semantic markup as the portable/Figma-to-code foundation, but drop any promise of pure-CSS interactivity; complex widgets require supplied vanilla JS, and author-written custom JS carries no WCAG 2.2 AA guarantee. |
| **Behavior layer is the primary risk** | 4/4 proposals, 4/4 red teams | Framework-agnostic behavior primitives (focus, keyboard, ARIA, announcements) are the hardest workstream and the exact place where under-investment causes a silent fork back into separate libraries. |
| **Per-component CSS + aggregate CDN bundle** | 4/4 proposals | Ship modular per-component/per-feature CSS for production payloads plus a combined bundle for CDN/agent single-file examples; gate behavior-specific styles on emitted state/capability rather than presentational classes. |
| **Additive, namespaced coexistence** | 4/4 proposals | Use distinct prefixes/namespaces and never mutate legacy PatternFly v5/v6 or RHDS assets so mixed-version apps can adopt region by region. |
| **Vertical-slice MVP, Q2 realistic** | 4/4 proposals | Target a small vertical slice (3–7 families), not catalog breadth; Q1 yields foundation/pilot slices at best, with production-ready MVP landing in Q2. |
| **4-week de-risking spike before commit** | 4/4 red teams | Test hard composite widgets (Tabs, Menu, Dialog) across all three models inside a real mixed PF v5/v6 + RHDS shell with manual AT checks before approving MVP budget. |

---

## 3. Disagreement Map

Substantive splits fall into **factual disagreements** (resolvable by measurement or policy confirmation) and **value disagreements** (differences in rubric weighting or risk tolerance):

| Split | Positions | Primary Cause | What Resolves It |
|---|---|---|---|
| **Web component DOM model: Light DOM vs. Shadow DOM** | **Light DOM:** DeepSeek, GLM<br>**Shadow DOM:** Opus, GPT, Steelman Opt 2 | **Facts** (do RHDS consumers need `<slot>` and shadow isolation? do PF v5/v6 resets break light DOM?) + **Values** (RHDS encapsulation fidelity vs. single light-DOM HTML artifact) | Coexistence test in a real PF v5/v6/RHDS page + RHDS consumer inventory on `<slot>`/isolation needs. |
| **Separate native renderers vs. thin adapters over one controller** | **Separate Lit + React renderers:** Opus<br>**Thin adapters:** DeepSeek, GLM, GPT | **Facts** (is template/wiring 10–20% or 60% of effort? does `bind` fight React reconciliation?) + **Values** (native framework ergonomics vs. single-implementation purity) | Timed 2-widget spike counting adapter/template hours and duplicated policy lines. |
| **In-house behavior core vs. external headless kernel (e.g., Zag.js)** | **In-house:** all 4 proposals<br>**External kernel runner-up:** DeepSeek (3.43), GLM (~3.5), GPT (3.60) | **Facts** (does Zag bind hand-written HTML/Lit, pass 6-month browser rule and WCAG 2.2 AA, and save ≥25%?) + **Values** (owning the kernel vs. borrowing battle-tested a11y) | Timeboxed Zag.js benchmark on Tabs + Dialog in Phase 0. |
| **Unit of unification: primitives only vs. per-component contracts** | **Primitives only:** DeepSeek, GPT<br>**+ Component anatomy/behavioral contracts:** Opus, GLM | **Values** (mechanical anti-drift governance vs. avoiding contract-tooling overhead and scope creep) | Decide ownership and cost of contract schema/conformance tooling. |
| **CSS isolation: `@layer` + `:where()` vs. unlayered prefixed CSS** | **`@layer`:** DeepSeek, GLM<br>**Unlayered prefixed components:** Opus, GPT | **Facts** (unlayered PF v5/v6 resets beat `@layer`; load-order sensitivity when PF v6 also layers or mixes with v5) | Live CSS collision test across both load orders in a mixed PF v5/v6 shell. |
| **Option 1 eligibility & priority of AI/Figma-to-code** | **Gate-failed:** Opus, GPT<br>**Scored comparator:** DeepSeek (3.50), GLM (3.35), Steelman Opt 1 | **Values** (whether "shared behavior primitives" and single-target Figma-to-code are hard mandates or ROI choices) + **Facts** (actual shared-behavior overlap, defect duplication, and AI-generated UI share) | Management gate confirmation + component overlap / defect / generation-share inventory. |
| **MVP cost & staffing** | **42–60 ew** (GPT), **48–68 / 55–75 ew** (GLM), **76 ew** (Opus), **124 ew** (DeepSeek); **5–10 assumed engineers** | **Facts** (unmeasured foundation vs. marginal cost; unconfirmed FTE capacity net of ≥1 year legacy support) | Confirmed staffing allocation + Phase 0 time logs extrapolated by complexity tier. |

---

## 4. Score Table & Cost Normalization

### Evidence-Based Rubric Scores

Proposals are scored 1–5 (5 = best / lowest risk or cost) strictly on evidence provided by each author and surviving red-team scrutiny. Confident tone is not rewarded. All four proposals receive a **Conditional** gate status because none verified the 6-month 4-browser rule per feature or resolved fatal/serious red-team mechanics.

| Proposal / Reference | Gate | Breaking / Migration (20%) | Maintenance (20%) | AI-Friendliness (15%) | Accessibility Risk (15%) | Browser Risk (10%) | Time to First Prod (10%) | Learning / Reversibility (10%) | **Weighted Total** |
|---|---|---|---|---|---|---|---|---|---|
| **GPT Sol 6.1** *(Opt 3: Owned foundation, Shadow Lit + React)* | Conditional *(O1 topology, O5 SSR/no-JS, O6 registry)* | 4 | 3 | 4 | 3 | 4 | 3 | 4 | **3.55** |
| **Claude Opus 5.5** *(Opt 4: Contract-first, Shadow Lit + React)* | Conditional / Partial Fail *(O2 triple behavior, O3 registry)* | 3 | 3 | 4 | 2 | 4 | 3 | 4 | **3.20** |
| **DeepSeek V4.1 Flash** *(Opt 3: CSS-first, Light DOM)* | Conditional *(light-DOM slots/isolation, raw-HTML a11y)* | 3 | 3 | 4 | 3 | 4 | 2 | 3 | **3.15** |
| **GLM 5.3** *(Opt 3: CSS-first, Light-DOM WC + contracts)* | Conditional *(inverted `@layer`, axe-only a11y)* | 2 | 3 | 3 | 2 | 3 | 2 | 3 | **2.55** |
| *Steelman Ref: Option 1* *(Tokens + unified metadata/docs)* | **Fail** *(no shared behavior primitives)* | 5 | 2 | 2 | 3 | 5 | 5 | 5 | **3.65** *(ineligible)* |
| *Steelman Ref: Option 2* *(Shadow-DOM WC-first, Lit)* | Conditional / High Risk *(cross-root ARIA, unverified DSD/EI)* | 2 | 4 | 3 | 2 | 3 | 4 | 2 | **2.85** |

**Key scoring rationale (evidence-only):**

- **GPT Sol 6.1 (3.55):** Most disciplined methodology (explicitly refuses to treat Baseline as the 6-month rule, defines quantitative kill thresholds, respects out-of-scope boundaries, tests in a real mixed PF v5/v6 shell). Held back by undesigned 3-topology controller mechanics (O1), uncredible ~1 ew/model marginal estimate (O2), capability-gated CSS SSR/no-JS gap (O5), and unresolved custom-element minor-version coexistence (O6).
- **Claude Opus 5.5 (3.20):** Strongest anatomy-contract design, native-first primitives (`<dialog>`, `popover`, `inert`), and clear ambiguity resolution. Penalized because its own cost table puts templates/wiring at 60% of per-component effort (refuting its 10–20% assumption and triggering its own flip rule, O1), its `machine`/`bind`/React split fails for roving tabindex/menus (O2), minor-version registry skew breaks tenant coexistence (O3), and HTML/CSS AA lacks enforcement (O4).
- **DeepSeek V4.1 Flash (3.15):** Best structural leak-prevention model and unusual candor on assumptions/mind-change triggers. Penalized for highest upfront foundation load (104 ew, Q2 React package), speculative Figma-to-code decisive rationale (O1), unnamed behavior-layer owner (O2), ~4× under-scoped Q1 React binding (O4), and raw-HTML agent accessibility gap (O5).
- **GLM 5.3 (2.55):** Strong conceptual framing of behavioral contracts and light-DOM challenge, but weakened by backwards `@layer` precedence against unlayered PatternFly CSS (O2), lost `<slot>`/isolation without mitigation (O1), axe-only accessibility plan (O7), inconsistent cost/timeline numbers (48–68 vs. 55–75 ew; Q1 vs. Q2), and inconsistent ranking of its own external-headless option (O5).

### Cost Normalization (Foundation vs. Marginal Work)

Totals over different MVP scopes are not directly comparable. Separating one-time foundation from marginal component work exposes a **4× spread in foundation estimates**:

| Source | MVP Scope | One-Time Foundation | Marginal Component Work | Implied Marginal / Component | Reported MVP Total | Assumed Staffing | Catalog / v1 Extrapolation |
|---|---|---|---|---|---|---|---|
| **GPT Sol 6.1** | 6 families (Button, Input, Card, Disclosure, Tabs, Dialog) × 3 models | **26–38 ew** | **16–22 ew** | ~2.7–3.7 ew *(~1 ew/model; red-teamed as implausible)* | **42–60 ew** | 6 contributors, 12–16 wks | Explicitly refused |
| **GLM 5.3** | 3 families (Button, Table, Menu) × 3 models | **Not separated** *(~32–44 ew non-behavior)* | **Conflated** *(16–24 ew behavior + 3 families)* | Cannot derive | **48–68 ew** *(exec summary: 55–75)* | 5–7 eng, Q1–Q2 | None |
| **Claude Opus 5.5** | 7 comps (Button, Badge, Card ×2, Accordion, Tabs, Modal, Dropdown) + 6 primitives | **41 ew** | **35 ew** *(CSS 1.5 + Lit 1.5 + React 1.5 + a11y 0.5)* | **5.0 ew** *(projects 3–4 ew post-MVP)* | **76 ew** | 5–6 eng, 14–16 wks *(zero slack)* | 350–450 ew (~110 comps; omits grid/tree/combobox) |
| **DeepSeek V4.1** | 6–8 comps (3 Q1 + 3–5 Q2) + 6 controllers + React pkg | **104 ew** | **20 ew** | ~2.5–3.3 ew *(red-teamed as too low)* | **124 ew** *(63 Q1 + 61 Q2)* | 10 eng × 2 quarters *(near-zero slack)* | None |
| *Steelman Opt 1* | Token pipeline + RHDS/PF retrofit + AI metadata + unified docs | **22–32 ew** | **0 ew** *(existing comps)* | 0 ew | **22–32 ew** | Both teams, Q1–Q2 | Permanent duplicate-fix tax in ~30–40 overlap comps |
| *Steelman Opt 2* | 12 Lit comps + CSS target + `@lit/react` wrappers | **~33 ew** | **18 ew** | 1.5 ew *(optimistic on SSR/CSS)* | **~51 ew** | ~4 eng, Q1–Q2 | None |

---

## 5. Objection Ledger

Every surviving fatal or serious red-team objection against the recommended shared-foundation direction is carried forward here and bound to a mandatory plan action:

| # | Surviving Objection (Sources) | Severity | Why It Matters | How the Plan Must Address It |
|---|---|---|---|---|
| **1** | **One controller across three DOM topologies & React reconciliation** *(GPT O1, Opus O2, GLM O4, DeepSeek O4)* | **Fatal if unresolved** | Shadow/slotted Lit trees cannot share cross-root ARIA IDs, while React reconciles over controller-mutated `tabindex`/`aria-*` and controlled inputs. Unsolved, "shared behavior" degrades into three separate implementations. | Prove Tabs + Dialog/Menu in Phase 0 across all 3 models with controlled React state + SSR; reject/pivot if model-specific policy exceeds 20% of controller logic or attributes conflict. |
| **2** | **Light-DOM `<slot>` loss & inward PF reset bleed (`@layer` inversion)** *(GLM O1–O2, Opus O7, DeepSeek O6)* | **Fatal for Light DOM** | Light-DOM custom elements lose `<slot>` projection and shadow isolation; unlayered legacy PF v5/v6 global resets beat `@layer` CSS, and global `@layer` order is fragile across mixed apps. | Test both unlayered prefixed CSS and `@layer` strategies inside a live PF v5 + v6 + RHDS page in both load orders (with layer-order tampering); confirm RHDS slot/isolation requirements. |
| **3** | **Global custom-element registry minor-version collisions** *(Opus O3, GPT O6)* | **Fatal for tenant WC coexistence** | Major-only tag prefixes + first-wins define-guards silently load the wrong minor version when independent tenant apps coexist; scoped registries fail the 6-month browser gate. | Require an explicit custom-element versioning/registration policy (e.g., documented shell-level pinning, minor-scoped registration, or bounded WC tenant guarantee) before approving WC distribution in multi-tenant shells. |
| **4** | **Ungrounded estimates & 60% template/wiring paradox** *(Opus O1/O8, DeepSeek O3, GLM O3, GPT O2)* | **Serious** | Foundation estimates span 4×; marginal costs are either implausibly low (~1–3 ew) or refute dual-renderer economics (60% template/wiring); hardest widgets (combobox, grid, tree) are omitted from v1 math. | Measure actual task hours in Phase 0; re-estimate MVP and program cost separating foundation from marginal effort across simple, composite, and overlay tiers with uncertainty bands. |
| **5** | **Unowned behavior core & uncounted legacy/org tax** *(DeepSeek O2, GPT O7, Opus O5/O9)* | **Serious** | No named team owns the shared behavior core; proposals assume 5–10 dedicated engineers despite ≥1 year of legacy PF v5/v6 + RHDS maintenance; central adapter review bottlenecks and PF community obligations are omitted. | Name a dedicated owning team and confirmed FTE allocation (net of legacy support) as a hard prerequisite to exit Phase 0. |
| **6** | **Unenforceable HTML/CSS WCAG AA, SSR/no-JS gaps & axe-only testing** *(Opus O4, DeepSeek O5, GLM O7, GPT O5/O8)* | **Serious** | Agents and HTML authors omit JS `attach()` calls; capability-gated CSS breaks first paint/SSR/no-JS; automated axe catches ~1/3 of WCAG issues. | Document auto-initializing custom elements (or SSR-safe defaults) as the default interactive agent target; never hide baseline visibility/semantics behind post-hydration JS attributes; mandate manual VoiceOver/NVDA/JAWS + forced-colors audits. |
| **7** | **Untested external headless kernel & unverified browser gate** *(DeepSeek O7, GLM O5/O9, GPT O3)* | **Serious** | Zag.js was dismissed without a spike; 3 of 4 proposals used recalled/Baseline approximations instead of verified 4-browser + 6-month dates. | Run a timeboxed Zag.js benchmark on Tabs + Dialog in Phase 0; publish a verified Edge/Firefox/Safari/Chrome release-date matrix for every required platform feature. |
| **8** | **Speculative ROI over Option 1** *(DeepSeek O1, Steelman Opt 1)* | **Serious** | With parity optional, complex components diverge anyway; if actual behavior overlap or generated-UI share is small, a 100+ ew build risks stalling and leaving *three* systems to maintain. | Validate real component overlap, duplicate-defect history, and whether "shared behavior primitives" is a hard leadership gate before exiting Phase 0. |

---

## 6. What the Dissenters Got Right

Concrete design improvements to carry into the Phase 0 spike and subsequent plan from the steelmans and minority proposal positions:

1. **Make Phase 0 artifacts salvageable under Option 1 (`steelman-option-1`):** Build the token pipeline, machine-readable metadata schema, and example runner so they remain immediately valuable even if leadership chooses Option 1 — capping worst-case failure at two systems rather than three.
2. **Audit real overlap before scaling (`steelman-option-1`, `GPT Sol 6.1`):** Do not extrapolate MVP costs across ~138 components; inventory which components genuinely share identical behavior vs. legitimately diverge, and keep complex app-only widgets explicitly React-only.
3. **Use custom elements as the default runnable interactive target for agents (`steelman-option-2`, `redteam-deepseek`):** Single-file CDN custom elements eliminate the failure mode where AI agents generate raw HTML without initializing a vanilla JS controller.
4. **Automate contract-to-wrapper/metadata generation (`steelman-option-2`, `Opus 5.5`, `GLM 5.3`):** Generate manifests, prop/attribute metadata, and cross-model conformance checks from one machine-readable contract in CI rather than relying on manual review discipline.
5. **Default to native HTML primitives first (`Opus 5.5`, `GPT Sol 6.1`):** Prefer `<dialog>`, `popover`, and `inert` (once verified against the 6-month browser rule) to shrink the custom JS behavior surface that must be audited and maintained.
6. **Enforce strict browser-policy and coexistence hygiene (`GPT Sol 6.1`, `DeepSeek V4.1`):** Never substitute "Baseline" for verified 4-browser + 6-month release dates; never alias over or mutate legacy PatternFly CSS variables; carry owner styles into portals; and enforce state/capability-gated styling without breaking SSR/no-JS first paint.

---

## 7. Open Questions

### Three Decisive Factual Questions (Resolving the Biggest Disagreements)

1. **Can one behavior controller cleanly drive HTML/vanilla, Lit, and controlled/SSR React with ≤20% model-specific policy — and does an external headless kernel (e.g., Zag.js) beat building in-house?**
   *Resolves:* In-house Option 3 vs. Opus's separate-renderer Option 4 vs. External-Kernel Option 4, and whether "implement behavior once" is technically real.
2. **Do RHDS/marketing or mixed-PF consumers require Shadow DOM encapsulation and `<slot>` projection, or can light-DOM CSS coexist safely with live PatternFly v5/v6 global resets?**
   *Resolves:* Light-DOM vs. Shadow-DOM web components, CSS layering vs. unlayered prefixing, and the severity of custom-element registry minor-version collisions.
3. **What are the confirmed organizational realities — dedicated FTE capacity (net of ≥1 year legacy PF/RHDS support), actual shared-behavior overlap and defect duplication, React/SSR version floor (17/18/19), and whether "shared behavior primitives" is a hard leadership gate or an ROI trade-off against Option 1?**
   *Resolves:* Whether a 60–124+ ew shared foundation is staffable and economically superior to Option 1 (22–32 ew), and whether Q1/Q2 delivery is feasible.

### What Cannot Be Known From the Inputs

No evidence in the provided documents establishes — and this synthesis deliberately does not invent — any of the following:

- Actual engineering headcount available net of maintaining PatternFly v5/v6 and RHDS for ≥1 year, or whether a dedicated primitives team exists.
- Consumer telemetry: React version distribution (17/18/19), SSR usage, non-React framework share, pure HTML/CSS usage, and current/projected share of UI generated from Figma or agents.
- Empirical count of genuinely identical behavior primitives across the ~48 RHDS and ~90 PatternFly components, and historical cost of duplicated accessibility/behavior bug fixes.
- Verified 4-browser (Edge, Firefox, Safari, Chrome) stable release dates for `@layer`, `adoptedStyleSheets`, `ElementInternals`, Popover API, `inert`, `:state()`, Declarative Shadow DOM, and `@scope` against the 6-month stability gate.
- PatternFly's open-source/community governance constraints and whether leadership treats "shared behavior primitives" and HTML/CSS support as non-negotiable mandates or revisable on Phase 0 evidence.
