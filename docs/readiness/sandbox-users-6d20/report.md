# Readiness report: sandbox-users-6d20 (visit 2)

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

Skill copy read: runtime skills folder `run-readiness--5cbe1cb09f/SKILL.md`. This run's workspace has no repo checkout, so `prayog-skills` and `.harness/skills/grilling/SKILL.md` could not be checked.

## impact

No service catalogue is attached to this run, so the seams come only from PRD candidate 1. These are who might care, not as-built behaviour.

- Sandbox user, to the /items API.
- Existing /items callers, now listed as an actor (visit 1 F5, resolved).
- The existing in-memory /items service (R5).

## grounding

- Read on this run: `in--brief` (rev f2ca3627-3e90-4f5f-9b20-b76875cfe562); `in--docs--prd--sandbox-users-6d20--1_md` (rev 4164ec6b-2b54-4d35-9b6a-9f7a0e3feba8, candidate n=1 as revised); `in--docs--readiness--sandbox-users-6d20--questions_md` (rev 09d1d66f-5339-4e96-9a67-a671b24e45b5); `in--docs--readiness--sandbox-users-6d20--report_md` (rev 2e256ed5-c929-4387-804a-2f93922f444f).
- Not attached to this issue: `docs/outline/sandbox-users-6d20.md`. Its decisions D1 to D7 and questions Q1 to Q7 remain unchecked (visit 1 F6, carried over).
- No repo checkout, so no as-built code was mapped. As-built mapping is /ground-prd, after the prd gate.
- Grilling was not run. Answers are the agent PM's same-persona answers.

## questions

Full log: `docs/readiness/sandbox-users-6d20/questions.md` (document key `docs--readiness--sandbox-users-6d20--questions_md`). Nine questions, round 1. Q1 to Q8 are unchanged from visit 1. Q9 is new in visit 2.

| Q | Question | Blocks | Answer (option) | Confidence |
|---|---|---|---|---|
| Q1 | Existing name field, or new? | yes | A, existing field | medium |
| Q2 | Exact, case-insensitive exact, or substring? | yes | B, case-insensitive exact | medium |
| Q3 | Several matches: what returned, what order? | yes | A, all matches, existing order | medium |
| Q4 | Empty term: full list, empty set, or error? | yes | A, full list | medium |
| Q5 | Option on list call, or separate route? | no (HOW) | A, PRD default | medium |
| Q6 | Numeric success target? | no | A, none set | high |
| Q7 | Item volume? | no (HOW) | A, sandbox scale | medium |
| Q8 | Whitespace-only or very long term? | yes | A, whitespace is no term; long term gives empty set | medium |
| Q9 | Leading or trailing spaces around a name: trim before matching? | yes | A, trim outer spaces, then exact ignoring case | medium |

## eval

### Visit 1 findings, checked against the revised candidate

| Finding | Status |
|---|---|
| F1 R1 and R2 conflict with the substring default | Resolved. R1, R2 and C-c state exact matching, ignoring case. |
| F2 whitespace or long term unspecified | Resolved for whitespace (R7, N5). Very long term is covered by R2. Leading and trailing spaces are not resolved (F-a). |
| F3 empty term unspecified | Resolved by R3. |
| F4 J4 order not stated | Resolved by reference. R6 says "in the same order the unfiltered /items list returns them". The order itself is not written out (F-c). |
| F5 existing callers missing from actors | Resolved. Existing /items callers are listed under actors. |
| F6 outline not attached | Not resolved. Citations kept and marked "not re-checked". |

### Structure table, candidate n=1 (revised)

| Section | Present | Gap |
|---|---|---|
| capabilities | yes (C1, C2) | none |
| observable requirements | yes (R1 to R7) | none blocking; R6 order is a reference (F-c) |
| journeys | yes (J1 to J4) | none |
| negative paths | yes | leading and trailing spaces listed as not covered, and labelled non-blocking (F-a) |
| seams | yes | none; the request shape is HOW and deferred to the spec (Q5) |
| WHAT, not HOW | yes | none |
| open questions first-class | yes | OQ-1 is visitor-visible but labelled non-blocking (F-a); the Q1 Blocks column does not match its record (F-b) |

### Handover

**No.** The candidate is structurally complete, but one visitor-visible negative path is open and mislabelled as non-blocking (F-a). Handover is judged on the candidate as it stands.

### Findings

- **F-a (blocking).** Quote from the PRD negative paths: "Term with leading or trailing spaces around a non-blank term: not covered by any answer. See open question OQ-1." Quote from OQ-1: "Visitor-visible result (non-blocking)". Standard, from the skill: `blocks: true` when the spec would guess a visitor-visible product outcome, and negative paths must be covered or explicitly N/A. Whether "Blue Widget " finds the item is visitor-visible, and the spec would have to guess it. Answered in Q9 (A). Revise must fold it in.
- **F-b (non-blocking, revise item).** Quote from the PRD open-questions table, row Q1: "Success measure" in the Blocks column. The questions log has Q1 as `blocks: true`, and the whole job depends on an existing name field. Standard: the Blocks column must match the record. Revise should say what Q1 blocks.
- **F-c (non-blocking).** Quote: R6 "in the same order the unfiltered /items list returns them". This is a determinate reference, so the spec does not have to guess. /ground-prd should confirm the unfiltered order. No revise needed.
- **F-d (non-blocking).** Q1's existence of a name field is unverified (its answer says "the service code was not checked"). Nothing visitor-visible depends on it beyond the brief's wording. /ground-prd verifies.
- **F-e (non-blocking, escalation considered).** Q6 is a business-priority question. Escalation applies only to blocking questions, and no requirement depends on a target. A business owner may set one, and this is the answer most likely to change.
- **F6 (carried over, non-blocking).** The outline is not attached, so the D1 to D7 and Q1 to Q7 citations remain unchecked.

### Proposed revise (for /write-prd; not applied here)

1. Add R8: "When a sandbox user searches /items with a non-blank term that has leading or trailing spaces, the search uses the term with those outer spaces removed, then applies R1 and R2." Source: Q9 (A).
2. In the negative-path bullet for leading and trailing spaces, cite R8 and remove "not covered by any answer".
3. In the open-questions table, set OQ-1 to "Answered: trimmed (A, Q9)" with Blocks "Negative paths". Add Q9 to the decisions table.
4. In the open-questions table, set the Q1 Blocks column to say what it blocks (F-b).

### Red team

Not run. It applies only after handover yes on a single candidate.

### Recommendation

- Handover: **no**. Outcome: **findings**.
- Recommend `/write-prd` **revise** of latest n=1, folding in Q9 and the proposed revise items above. Address F-a and F-b. F-c, F-d, F-e and F6 are notes for the revise and for /ground-prd.
- Do **not** recommend n+1. Do **not** promote.
- Escalation: not triggered. No blocking question is unanswered after this visit. This is visit 2 of 3.
