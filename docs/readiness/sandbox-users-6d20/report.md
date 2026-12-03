# Readiness report: sandbox-users-6d20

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
| model | claude-haiku-5-5 |

Skill copy read: runtime skills folder `run-readiness--5cbe1cb09f/SKILL.md`. The meta checkout does not hold `prayog-skills`.

## impact

No service catalogue is attached to this run, so the seams come only from PRD candidate 1.

- Sandbox user to the /items API (PRD seams).
- The existing in-memory /items service (PRD seams, R5).
- Existing /items callers. PRD N4 and Q5 refer to them, but the PRD's actors section says "No other actor is in scope." See finding F5.

This section names who might care. It does not claim as-built behaviour.

## grounding

- Read on this run: issue document `in--brief` (rev 6e85a202) and `in--docs--prd--sandbox-users-6d20--1_md` (rev 488bcb69, PRD candidate n=1).
- Not attached to this issue: `in--docs--outline--sandbox-users-6d20_md`. The PRD cites its decisions D1 to D7 and questions Q1 to Q7. Those citations could not be checked. See finding F6.
- No repo checkout is present, so no as-built code was mapped. As-built mapping is /ground-prd, after the prd gate.
- Community `grilling` is not installed, so no interview ran. Answers are the agent PM's same-persona answers, per the issue direction.

## questions

Full question log: `docs--readiness--sandbox-users-6d20--questions_md`. Eight questions, round 1.

| Q | Question | Blocks | Answer (option) | Confidence |
|---|---|---|---|---|
| Q1 | Existing name field, or new? | yes | A, existing field | medium |
| Q2 | Exact, case-insensitive exact, or substring? | yes | B, case-insensitive exact | medium |
| Q3 | Several matches: what returned, what order? | yes | A, all matches, existing order | medium |
| Q4 | Empty term: full list, empty set, or error? | yes | A, full list | medium |
| Q5 | Option on list call, or separate route? | no (HOW) | A, PRD default | medium |
| Q6 | Numeric success target? | no | A, none set | high |
| Q7 | Item volume? | no (HOW) | A, sandbox scale | medium |
| Q8 | Whitespace-only or very long term? | yes | A, treat as no term; long term gives empty set | medium |

All five blocking questions are answered. Non-blocking questions are answered too.

## eval

### Structure table, candidate n=1

| Section | Present | Gap |
|---|---|---|
| capabilities | yes (C1, C2) | none |
| observable requirements | yes (R1 to R5) | R1 and R2 conflict with the Q2 default (F1) |
| journeys | yes (J1 to J4) | J4 is open and its order is not stated (F4) |
| negative paths | yes | empty term (F3) and whitespace or long term (F2) unspecified |
| seams | yes | existing callers missing from actors (F5) |
| WHAT, not HOW | yes | none (Q5 and Q7 are HOW and non-blocking) |
| open questions first-class | yes (Q1 to Q8) | Q1 to Q4 and Q8 blocking; now answered in the log |

### Handover

**No.** A spec writer would have to guess a visitor-visible outcome in several places. The findings below name each gap.

### Findings

- **F1 (blocking).** R1 says "searches /items with the exact name of an existing item", but Q2's default says "Case-insensitive substring." Standard: an observable requirement must be testable without guessing. Answered in Q2 (B). Revise must align R1 and R2 with that answer.
- **F2 (blocking).** "Whitespace-only or very long term: not covered by the brief or outline. See Q8." Standard: negative paths are covered or explicitly N/A. Answered in Q8 (A).
- **F3 (blocking).** R3 says "When a sandbox user requests /items with no search term", and Q4 asks "Does an empty search term return the full list?" with confidence medium. Standard: observable requirement. Answered in Q4 (A).
- **F4 (blocking).** J4 says "Default until answered: all matches, in the order the list already uses." Standard: journeys are observable, and the PRD must state the outcome. "The order the list already uses" is an as-built reference the PRD does not state. Answered in Q3 (A). Revise must name the order, and the spec or /ground-prd should confirm it.
- **F5 (non-blocking, revise item).** The actors section says "No other actor is in scope." N4 says "existing callers could see different results from /items with no search term," and Q5 says "Seam and callers." Standard: the actor list covers everyone the seams touch. R3 and N4 already protect the unfiltered list, so this does not change what is built. Revise must reconcile the two.
- **F6 (non-blocking, input gap).** The PRD's sources line says "the outline (issue document `in--docs--outline--sandbox-users-6d20_md`, decisions D1 to D7, open questions Q1 to Q7)". That document is not attached to this issue. Standard: cited sources must be readable. The defaults traced to D1 to D7 were not verified, which affects the confidence of Q1 and Q2. Q6 is also a business-priority question. I answered it with the PRD default (no target) and marked it non-blocking, because no requirement depends on a target. A business owner may want to set one; this is the answer most likely to change.

### Recommendation

- Handover is **no**, and the outcome is **findings**.
- Recommend `/write-prd` **revise** of latest n=1, folding in the answers in `questions.md`. Address F1 to F6.
- Do **not** recommend n+1. Do **not** promote. The red-team step is not run, because it applies only after handover yes on a single candidate.
