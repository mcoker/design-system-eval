# Proposal: One Foundation, Three Ways to Consume It

**Prepared for:** Leadership review
**Date:** 1 December 2026
**Ask:** Approve a four-week proof, not a build.

## The recommendation

Build one shared foundation, and let each delivery model be a thin layer on top of it. The foundation is three things: one set of design tokens, one stylesheet per component, and one piece of interaction code per component. The plain HTML version, the web component, and the React component all use that same foundation instead of reimplementing it.

Do not try to make every component identical on every surface. Combine components where combining them genuinely helps, and say so plainly where it does not.

## Why this shape

Two things are expensive today. The first is styling: the stylesheets are global, so any page can override, patch, or collide with them, and we spend time on that forever. The second is interaction behavior — keyboard handling, focus, and screen-reader announcements — which is currently written more than once for the same component.

Tokens solve the first problem for visuals only. They do nothing for behavior. Sharing the interaction code once is what would actually remove the duplication, and nobody has demonstrated that it works across all three ways we ship. That is the specific thing worth four weeks.

## What "unified" means here

1. **One token source.** A single set of tokens, used by every surface.
2. **Consolidated components.** Components combined where it serves users. Where a component cannot sensibly be combined, it stays specific to one surface — as a decision we record and defend, not a default.
3. **One experience.** The same behavior and the same look for the same component. Not necessarily the same list of components on every surface, and not one-to-one parity with the old systems.

## What we keep

HTML and CSS stay, and stay first-class. A stylesheet that a team can use with its own markup is genuinely valuable, and we should not give it up.

What changes is the promise. CSS covers static content and controls the browser already knows how to behave — buttons, inputs, details, dialogs. Interactive widgets that need custom keyboard behavior, such as tabs, menus, and comboboxes, are delivered as components rather than as CSS you wire up yourself. That is a narrower promise, and we should state it out loud rather than let people discover it.

## The four weeks

1. Build two components — a card and tabs — three ways each: plain HTML and CSS, web component, and React. Use the same stylesheet and the same interaction code every time.
2. Put them on one page that loads PatternFly v5, PatternFly v6, RHDS, and a Drupal-style reset at the same time. Look for visual breakage and for anything that only works in isolation.
3. Test with a real screen reader, not only automated tools.
4. Count honestly how much code was genuinely shared, and how much had to be written once per surface.
5. Write the component contract — the markup, the states, the behavior, and one passing and one failing example — and see whether an AI agent can produce a conforming example from the contract alone.

**Effort:** four weeks, two to three people.

## How we will know it worked

- One keyboard fix reaches all three versions without being rewritten.
- Less than 20% of the interaction code is specific to one surface.
- Both PatternFly versions coexist on the page with no visual regressions.
- The screen-reader checks pass.
- An AI-generated example passes the contract check without being rewritten.

If it passes, we build one product area and one marketing page before expanding. If it fails, we have spent a month and learned that the cheaper path is the right one — with evidence, and without committing three years.

## What we are not doing

- Not rebuilding either existing system.
- Not changing the visual design.
- Not dropping HTML and CSS support.
- Not committing to a delivery date, a headcount, or the full component catalog.
- Not migrating products as part of this work.

## The one decision that is yours

**Does the keyboard, focus, and screen-reader code have to be written once and used by all three versions — or is writing it more than once acceptable?**

A practical way to answer it: when the same keyboard bug shows up in three places, is fixing it three times acceptable?

If the answer is yes, then two libraries sharing only tokens is a legitimate and much cheaper answer, and should be compared honestly rather than dismissed. If the answer is no, the plan above follows, because that is the only way to prove the single copy is achievable.

That is a business call, not a technical one, and it changes the answer more than any architecture detail.

## What the proof will not settle

Two facts are still unknown, and neither can be resolved by architecture discussion. The first is how many teams actually write their own markup against our CSS today, and how much that would cost them to change. The second is how much the two component sets genuinely overlap. Both are measured in the first week, before any building starts.
