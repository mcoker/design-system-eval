# Prompt: Peer Review (optional)

You are reviewing several independent proposals that respond to the same
problem statement. They are anonymized. Do not try to guess who wrote them and
do not rank the authors.

Inputs:

- `problem-statement.md` — the shared input.
- All `proposal-*.md` files in `proposals/`, anonymized.

If you cannot read files, the user will paste the proposals.

## Deliverable

1. **Shared assumptions** — claims every proposal makes without evidence. These
   are the most dangerous, because independent authors repeating them creates
   false confidence.
2. **Blind spots** — considerations no proposal addresses, or addresses only in
   passing.
3. **Strongest idea from each proposal** — one per proposal, with the reason it
   should survive into the final plan.
4. **Weakest reasoning** — patterns, not people. Name the specific inference
   that does not hold and why.
5. **The question nobody asked** — the one question that would most change the
   outcome.
6. **Suggested synthesis** — what a combined proposal should keep, drop, and
   test.

## Where to write your output

Write the complete review to the output path given when you are invoked (for
example `proposals/peer-review-glm-5-3.md`). Create the file if it does not
exist.

Do not paste the full document into the terminal. Return only the file path and
a 100-word summary. If you genuinely cannot write files, return the full review
as one markdown block and say so explicitly.

Under 1,200 words.
