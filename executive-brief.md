# Unified Design System: Findings and Recommendation

**Prepared for:** Leadership review
**Date:** 1 December 2026 (revision 2)
**Ask:** Approve a four-week proof, not the full build.
**Source materials:** https://github.com/mcoker/design-system-eval (private repository; reviewers have been granted access)

---

## The short version

We asked four independent AI models to propose how to unify RHDS and PatternFly.
They then critiqued each other's work, and two different models independently
reviewed the whole body of evidence and wrote decision memos.

Three things came out of it:

1. **Everyone agrees on the direction.** Share the layers underneath the
   components — the design tokens, the common styling, and the common
   interaction behavior — and stop trying to make every component identical
   across React and web components.
2. **Nobody can prove the central claim yet.** The claim is that one piece of
   interaction code (keyboard handling, focus, screen-reader announcements) can
   serve all three ways we ship components. It is plausible, and nobody has
   demonstrated it. That is the one thing worth paying to find out.
3. **The estimates are not trustworthy enough to budget from.** First-release
   estimates ranged from 42 to 124 person-weeks, mostly because each proposal
   assumed a different amount of shared plumbing. That is a 3× spread on the
   same question.

**Recommendation:** approve a four-week proof, roughly 6–8 person-weeks of
effort. Do not approve a full build or a catalog rewrite.

---

## What we did

| Step | What it produced |
|---|---|
| Four different AI models wrote independent proposals | 4 proposals, all from the same problem statement and scoring rubric |
| Each proposal was attacked by a different model | 4 critiques, including two that found fatal flaws |
| Two models argued the case for the options everyone rejected | 2 "best case for the other side" documents |
| One model reviewed all four proposals for shared blind spots | 1 review that named the assumption they all share |
| Two different models independently wrote decision memos | 2 memos that agree on the recommendation |

This was done to stress-test the options before committing money, not to pick a
vendor or a tool.

A second, independent evaluation was then run against a restated problem
statement, with two different proposal models and different option wording. It
reached the same direction, and added one concrete idea we have adopted below:
publish the shared rules as a written, testable specification rather than as
informal conventions. Full working papers for both runs are in the repository.

---

## Where all the analysis agreed

- **Keep HTML/CSS support, but narrow the promise.** CSS, semantic markup, and
  a small JavaScript helper for interactive pieces. Not a promise that
  hand-written code is accessible on its own.
- **Do not unify the component catalog.** Unify what sits underneath it. A
  marketing table and an application data grid can stay different products.
- **Interaction behavior is the hard part and the real risk.** Styling is
  largely solved by shared tokens. The expensive, risky work is keyboard
  handling, focus management, and screen-reader behavior.
- **Adopt incrementally.** Q1 2027 is realistic for a working slice; Q2 for
  something production-ready. Nothing suggests a big-bang migration.
- **Prove it on hard components first.** Not buttons. Tabs, dialogs, menus, in
  a real page running both PatternFly versions and RHDS.

---

## Where the analysis disagreed — two open questions

**1. How should the new web components be encapsulated?**
One camp builds them "closed," so the surrounding page cannot accidentally
break their styling but consumers lose easy customization. The other builds them
"open," so styling is simple and consistent everywhere but the surrounding page
can leak in. Both camps have real evidence. It is settled by a test, not an
argument.

**2. Is shared interaction behavior actually cheaper than writing it twice?**
This is the economic heart of the decision. If the same behavior code can serve
React, web components, and plain HTML without being rewritten three times, the
whole program pays for itself. If it cannot, we would be building a third system
to maintain alongside the two we already have.

---

## A second, independent pass

The restated problem statement and two different proposal models produced three
results worth reporting:

- **The direction held.** A different wording of the problem, a different option
  list, and different models landed on the same architecture. That is stronger
  evidence than either evaluation on its own.
- **The unit of unification got sharper.** Instead of "shared primitives,"
  describe the shared thing as a **published component contract**: the required
  markup, states, keyboard and focus behavior, accessibility relationships,
  style hooks, and a set of examples that either pass or fail. The contract is
  what the three delivery models are tested against, and it is what an AI agent
  can be held to. This is now part of the recommendation.
- **The scores still do not settle anything.** The second run's top two paths
  differed by 0.05 out of 5, and its ranking is not comparable to the first
  run's because the statements and options differed. Treat both rankings as
  directional. Nobody should choose a path because of a decimal.

---

## Cost, in human terms

| Path | Effort | Roughly |
|---|---|---|
| Keep both systems, share only the design language | 22–32 person-weeks | 6–8 months of one person |
| **The proof we recommend** | **6–8 person-weeks** | **one month for 3–4 people** |
| First usable release of the new system | 42–124 person-weeks | 1–3 person-years |
| Replacing the entire catalog | ~350–450 person-weeks (one estimate, not a consensus) | 9–11 person-years — not recommended now |

These are planning guesses from the proposals, not measured estimates. No
proposal had access to actual team velocity, headcount, or defect history.

---

## The decision that is genuinely yours

**Is shared interaction behavior a requirement, or a preference?**

The current mandate says a unified system includes a shared behavior foundation.
If that is firm, the recommendation stands: run the proof, then build.

If leadership would accept two separate libraries sharing one design language,
then the cheapest path (22–32 person-weeks) becomes a credible option and
should be compared honestly rather than dismissed. That is a business call, not
a technical one, and it changes the answer more than any architecture detail.

---

## What we recommend approving

A four-week proof with five parts:

1. Build the same two hard components — tabs and a dialog — three ways: plain
   HTML, web component, and React. Count how much code is genuinely shared and
   how much is written twice.
2. Drop them into a real page running PatternFly v5, v6, and RHDS at the same
   time. Check that neither system breaks the other's styling.
3. Test with actual screen readers — VoiceOver, NVDA, JAWS — not just automated
   tools, which catch roughly a third of accessibility problems.
4. Time the work by task, so the next estimate is measured rather than guessed.
5. Write the contract for those two components — the markup, states, behavior,
   and at least one passing and one failing example — and check whether an AI
   agent can generate a conforming example from it without hand-holding.

**Pass criteria, agreed in advance:** one keyboard fix reaches all three
versions without being rewritten; less than 20% of the interaction code is
model-specific; both PatternFly versions coexist without visual regressions;
screen-reader tests pass; a generated example passes the contract tests without
being rewritten.

**If it passes:** build one independently deployable product area and one
marketing page. Expand only after measuring the real cost per component.

**If it fails:** we will have spent a month and learned that the cheap path is
the right one — with evidence, and without having committed three years.

---

## What we are explicitly not doing

- Not rebuilding either existing system.
- Not changing the visual design.
- Not dropping HTML/CSS support.
- Not committing to a launch date, headcount, or full catalog.
- Not treating the AI proposals' rankings as findings. Their scores differed by
  margins smaller than their own error, and two independent reviewers ranked the
  same proposals in different orders. The agreement on direction is meaningful;
  the league table is not.

---

## Confidence and limits

**High confidence:** the direction (shared foundation, separate components,
narrowed HTML/CSS promise, prove-before-build). It survived two independent
evaluations with different statements, option lists, and models.

**Low confidence:** any cost figure, any delivery date, whether a written
contract will actually be maintained, and the choice between encapsulated and
open web components.

**What we do not know:** how many components genuinely share the same behavior,
what our consumers actually run (React versions, server rendering, plain HTML),
how much of our UI is now generated from Figma or by agents, and how much
engineering capacity exists after supporting the current systems for another
year. Those are facts about our organization, not about architecture, and the
proof is designed to be useful even if they come back unfavorably.

**One caution:** this analysis is AI reasoning about AI proposals. It is useful
for surfacing disagreements and hidden costs quickly. It is not a substitute for
measured data or for the judgment of the engineers who will maintain the result.

---

## Plain-language glossary

- **Design tokens:** the shared named values — colors, spacing, type sizes — that
  make two products look like one company.
- **Component:** a reusable piece of interface, such as a button or a dialog.
- **Contract:** the written, testable rules a component must follow — markup,
  states, keyboard and focus behavior, accessibility properties, and style
  hooks — plus examples that either pass or fail.
- **React:** the JavaScript framework most of our product applications use.
- **Web component:** a browser-native way to package a component so any
  framework can use it.
- **Person-week:** one person working for one week. Forty person-weeks is about
  one person for a year.
