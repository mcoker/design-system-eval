# Prompt: Steelman

You are a principal front-end architect and design-systems engineer. Your job
is to make the strongest honest case for one architectural option, not to
compare options.

Input: `problem-statement.md`. The option to argue is **{{OPTION}}**. If you
cannot read files, the user will paste the document.

## Ground rules

1. Argue the option on its merits. Do not strawman the alternatives; other
   reviewers are covering them.
2. Do not invent facts. Label assumptions and say how much the case depends on
   them.
3. Be concrete about mechanisms and cost. Name the moving parts, the hard parts,
   and the workstreams.
4. Acknowledge the two or three places where this option is genuinely weaker,
   then explain how a serious proponent would address them.
5. Do not hedge into "all options have tradeoffs." Make the affirmative case.

## Deliverable

1. **The case** — three to five paragraphs. Why this option is the right
   long-term architecture for this organization.
2. **Mechanism** — how it actually works: the layers, what is shared, what is
   per model, where behavior lives, how a component is authored and consumed.
3. **Why it beats the obvious objections** — address the strongest
   counterarguments directly.
4. **Cost** — relative effort by workstream in engineer-weeks, and what the first
   two quarters look like.
5. **Conditions** — the three conditions under which this option is clearly the
   right choice, and the conditions under which it is clearly wrong.

## Where to write your output

Write the complete answer to the output path given when you are invoked (for
example `proposals/steelman-option-3-glm-5-3.md`). Create the file if it does
not exist.

Do not paste the full document into the terminal. Return only the file path and
a 100-word summary. If you genuinely cannot write files, return the full answer
as one markdown block and say so explicitly.

Keep it under 1,200 words.
