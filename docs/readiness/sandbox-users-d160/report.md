# Readiness report: sandbox-users-d160

## Stamp

| Field | Value |
|---|---|
| contract-version | 3 |
| skill | run-readiness |
| skill-version | 3.0.0-rc.5 |
| profile | mandate |
| kind | initiative |
| repo | mandate-sandbox-meta |
| role | product-manager |
| model | claude-haiku-5-5 (recorded at run time) |

## impact (catalogue seams)

No service catalogue is present in this run. Seams come from the PRD only: the actor is sandbox users calling the `/items` service; the owning repo is not named (PRD OQ-9, answered as unknown in questions.md Q10). Not as-built. No code was mapped.

## grounding

Inputs read in full: brief (issue document `in--brief`) and candidate n=1 (issue document `in--docs--prd--sandbox-users-d160--1_md`). The grilling skill is not installed in this run, so the interview was not held in chat; the questions are answered in `questions.md` as the issue directs. No question card or request_human_input was used.

**F1. Cited outline is not among the inputs.** Quote from the PRD: "Source: brief; outline `job`." and Decision 11: "The walk-time `docs/outline/sandbox-users-d160.md` is an attached read-only copy in this issue". The issue's documents are only the brief and the candidate. The outline cannot be checked, and about a dozen requirement sources depend on it. Standard: each requirement must trace to a source a reviewer can read. Not blocking for the visible outcome; it leaves traceability unverified. Propose: attach the outline or remove the outline citations at revise.

## questions

Ten questions are logged in `questions.md`, round 1. Two are blocking (Q1 matching rule, Q2 empty name). Both are answered by the PM persona with reasons and confidence. Eight are non-blocking. None needs a person, so the outcome is not needs-input.

## eval

Per-n structure table (only n=1 exists):

| Section | Present | Gap |
|---|---|---|
| job, actors, intent, non-goals | yes | actor left open (OQ-1, non-blocking) |
| requirements | yes | R7 defers to an unanswered question |
| journeys | yes | J3 order undecided (answered in Q4) |
| negative paths | partial | NP-2 undecided (answered in Q2) |
| constraints, seams, success measure, open questions, decision log | yes | none |

**Handover: no.** Two visitor-visible outcomes are not stated in the candidate, so `/write-spec` would have to guess them:

- R7: "Which names count as a match is governed by open question OQ-2. Until a person answers it, the assumption in A-2 applies." (Standard: observable requirement, matching rule. Answered in Q1.)
- NP-2: "The brief does not say what happens. This is an open question (OQ-5). It is not decided here." (Standard: negative path covered or explicitly not applicable. Answered in Q2.)

**Recommend:** `/write-prd` revise of the latest n=1, folding the answers in. Do not recommend n+1. Red team is not run, because handover is not yes. Do not promote.

Proposed fixes for the revise (the PRD is not edited here):
- R7 and A-2: replace with the Q1 answer (exact, case-sensitive full-name match). Remove the "until answered" wording.
- NP-2 and OQ-5: state that an empty or missing name returns an empty result, as R3.
- R1 and R2: state that a match carries the same item fields a list entry carries (Q3).
- J3 and OQ-4: state that multiple matches come back in the existing list order (Q4).
- C-1 and OQ-7: state sandbox scope (Q5).
- Open questions OQ-1, OQ-3, OQ-4, OQ-6, OQ-7, OQ-8, OQ-9: mark as answered per Q4 to Q10.
- F1: attach the outline or remove its citations.

## red-team

Not required: red team runs only after handover yes on a single candidate. Not run.

## findings

- F1 (grounding): cited outline is not among the inputs, see grounding.
