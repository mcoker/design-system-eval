# Review: `codex/workflow-fairness` and `problem-framing`

**To:** Andrew
**From:** Michael
**Date:** 1 December 2026
**Branches reviewed:** `andrew-ronaldson/design-system-eval@codex/workflow-fairness` (`80ab1ae`), `@problem-framing` (`2a0f52e`), both against `main` (`01cf4b6`)

Thanks for this — it is a lot of work and several pieces of it are better than
what we had. I read the diffs, `scripts/prepare_fair_run.py`,
`scripts/calculate_weighted_scores.py`, both manifests, all four new proposals,
the red teams, the anonymized peer review, both memos, the fidelity audit, the
scorecard, and the rewritten brief.

Short version: **I want the mechanism, and I want to keep the original framing.**
The workflow changes are good and should land. The problem-statement rewrite
silently changes the question being asked, and after that change the run is no
longer answering the question we agreed to answer. The two branches are also
interdependent — neither is reviewable or mergeable on its own.

---

## What I'd take as-is

1. **Randomized option order with a private manifest.** Direct fix for a real
   weakness: our statement listed the recommended family third while calling the
   list "illustrative." The seed + hash manifest is the right shape.
2. **Deterministic weighted scoring.** `scorecard.json` +
   `calculate_weighted_scores.py` should replace hand arithmetic permanently.
3. **Blind matrix before recommendations.** The strongest addition in the
   branch. It makes "the judge rewarded the best-written proposal" a testable
   failure instead of an unexamined one.
4. **Fidelity audit as a separate round with no verdict.** It found genuine
   defects and correctly refused to re-decide. Keep the role, keep the
   restriction.
5. **Moving model tics out of the agent input path.** Our README was readable by
   every agent in the repo. `docs/model-notes.md` with an explicit "not an
   input" rule is better.
6. **Tightened agent permissions** — the extra denies on `README.md`, `docs/`,
   `archive/`, `executive-brief.md`, `andrews-report.md`, and
   `.fair-run-private/`, plus `edit` scoped to one output path per role.

## Blockers

### 1. The rewrite drops the clauses that defined the assignment

`main:problem-statement.md` says five things the new statement and proposal
prompt no longer say:

| Removed | Was at | Why it matters |
| --- | --- | --- |
| "Feature and behavior parity are optional … a unified architecture has to earn its keep on other grounds" | `main:16`, prompt rule 4 | This is the assignment. Without it, "unify so everything matches" becomes the default answer, which is the framing the statement existed to prevent. |
| **"Unified" means** one token source, one shared styling/behavior foundation, one versioning surface, **no reimplementation of the same primitive** | `main:40` | Deleting it makes the central term undefined. Your own peer review opens with exactly that: *"'Unified' means a shared contract … this is an interpretation of an ambiguous requirement, not a fact supplied by the problem statement."* That ambiguity is new; it was written out of existence by the deletion. |
| HTML/CSS is "a management mandate currently under review: required by default, but a well-argued case for dropping or narrowing it is welcome" | `main:38` | Reduced to "three consumption models must be considered." A proposal can now drop HTML/CSS without flagging it, and the judge has nothing to check it against. |
| "Both full teams … involved"; "something buildable by the end of Q1, possibly Q2" | `main:46`, `main:83` | Removes the staffing and time assumption the effort estimates are relative to. The estimates are now relative to nothing. |
| The concrete AI-friendliness criteria (single-file runnable HTML/WC examples, Figma-to-code targeting semantic HTML + tokens, graceful degradation, stable naming) | `main:21–37` | The 15% criterion becomes an adjective. Proposals cannot be scored against a definition that no longer exists. |

Restoring all five is not cosmetic; without them the run answers a different,
easier question. If you think a clause should go, make it an explicit proposal
with a rationale, not a deletion inside a framing rewrite.

### 2. Option letters are not stable, and the audit proved it

Because each proposal inherits its variant's lettering — GLM's CSS-first is `E`
(variant-a), DeepSeek's CSS-first is `D` (variant-b) — the judges normalized
differently. The audit's **F-01** and **F-02** (both High) are exactly this:
the cross-check reverses CSS-first and tokens and wrongly claims DeepSeek and
Muse used canonical labels. `decision-memo.md` happens to line up with
variant-a only.

So `E = CSS-first` in one memo and `E` in the other are different paths. Fix:
**forbid letters in deliverables** and require path names in every score table
and citation; let the judge build its own internal label map once, in one
section, but not carry letters into the memo. This is a two-line prompt change
and it removes the failure mode the audit then spent a round finding.

### 3. Proposal diversity went down while rigor went up

The rerun replaced Opus 5.5 ($4/$20) and GPT-6.1 Sol ($2/$10) with GPT-5.6 Luna
($0.20/$1.20, a budget tier) and Muse Spark Open (~$1.25/$4.25). No Anthropic
model wrote a proposal this time, and three of the four ran through the same
EnMaaS gateway. Meanwhile the winning **Path G was invented by the two new
proposers and then adopted by both judges**.

That is not necessarily wrong, but it is a fairness cost, not a fairness gain,
and it should be stated in the report rather than implied by a table that no
longer shows models. I'd add back one frontier proposer and at least one
Anthropic proposal before calling this variant "clean."

### 4. The brief got weaker for a non-technical reader

`executive-brief.md` on the branch is 944 words and better organized, but it:

- **drops the repo link** entirely ("Source: Clean multi-agent evaluation run
  completed today"), so the reader has nowhere to go for evidence;
- **leads with "3.75/5, narrowly ahead of 3.70/5"** — a number the same brief
  then says not to trust, and which is inside the noise band in both runs;
- **drops the cost table** in person-weeks, which was the one thing that made
  the effort spread legible to a non-engineer;
- **drops "the decision that is genuinely yours"** — the only paragraph that
  asks leadership for a decision rather than a budget;
- **drops the 3× estimate spread** finding.

Also: "deterministic scorecard" makes the *arithmetic* reproducible. It does not
make the *judgment* reproducible. Please don't let that phrase into a leadership
document without that distinction.

### 5. Canonical filenames now hold a different experiment

`proposals/decision-memo.md`, `decision-memo-cross-check.md`, and
`executive-brief.md` are overwritten in place. Archiving the old memos is right,
but the new files shouldn't inherit the canonical names of a run that answered a
different problem statement. Suggest `proposals/run-2026-11-27/…` with a
one-paragraph `RUN.md` stating statement hash, variants, seed, and models.

---

## `problem-framing`

This branch doesn't contain the change it's named for. It touches no
`problem-statement.md`; it commits `fair-run/variant-a|b/problem-statement.md`
and `fair-run/peer-review/`, which are **outputs of the fairness branch's own
tooling**, reproducible from its statement and prompt (I verified: the manifests'
`problem_statement_sha256` and `proposal_prompt_sha256` match the files on
`codex/workflow-fairness` byte for byte).

Three requests before this can be approved:

1. **Put the actual statement change on this branch** (or fold this branch into
   the other one). As split, checking out `problem-framing` alone gives you
   neither the statement under review nor the proposals that answered it.
2. **Show the transcript evidence.** "Checked against the transcripts from all
   four stakeholder calls" is not verifiable from either branch — there is no
   transcript, excerpt, or mapping note. A short table of "what the calls said →
   what the statement now says → what we dropped and why" would make this
   reviewable in minutes.
3. **Un-commit `.fair-run-private/`.** It is the unblinding map (letter → path,
   filename → model). The other branch `.gitignore`s it; committing it here both
   defeats the blinding and creates a merge conflict on `.gitignore`.

The structural direction is good: stating user pain rather than inventorying two
systems is better writing, and a **Non-goals** section is a real improvement our
statement lacked. I'd keep both and restore the five clauses above.

---

## What I propose

Land the mechanism, keep the framing, and keep both runs as separate evidence:

1. Cherry-pick `scripts/`, `docs/model-notes.md`, the judge/peer-review prompt
   changes, the permission tightening, and the audit round onto `main`.
2. Restore the five clauses from `problem-statement.md` (and prompt rule 4),
   keeping your Problem/Non-goals structure around them.
3. Add "names only, no letters" to the proposal, red-team, and judge prompts.
4. Instrument the eleven-week question honestly: keep the frontier proposers,
   and note price tier in the run table so the reader can see what was spent.
5. Re-cut the brief from `main`'s version, then add the one finding your run
   contributes that ours didn't: an explicit **versioned contract + conformance
   oracle** as the unit of unification. That is a genuinely sharper
   articulation of "shared foundation," and I want it in the memo.
6. Move run outputs into dated directories so two runs can coexist.

I'm happy to do 1–3 and 6 as a branch off `main` if you'd rather not redo the
merge, and to co-own the brief rewrite in 5.

## What your run actually added

Two things, both worth saying plainly:

- **Independent convergence.** Different statement, different models, different
  option set, same direction: shared styling + shared behavior + thin adapters,
  native HTML and light DOM as the default, shadow DOM as an exception, prove it
  on one hard component first. Two framings agreeing is much stronger evidence
  than either run alone, and it belongs in the leadership summary.
- **A better unit of unification.** "Contract + conformance oracle" is more
  actionable than "shared primitives," because it is testable and it gives
  agents a target. This is the one place your run moved the recommendation
  forward rather than restating it.

The 0.05 gap between 3.75 and 3.70 is not a finding. Neither is ours. The
convergence is.
