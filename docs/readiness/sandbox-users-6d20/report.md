# Readiness report: sandbox-users-6d20 (visit 3)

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

Skill copy read: runtime skills folder `run-readiness--5cbe1cb09f/SKILL.md`. This run's workspace has no repo checkout, so `prayog-skills` and `.harness/skills/grilling/SKILL.md` could not be checked. Grilling therefore did not run; answers are the agent product-manager's same-persona answers.

## impact

No service catalogue is attached to this run, so the seams come only from PRD candidate 1. These are who might care, not as-built behaviour.

- Sandbox user, to the /items API (brief; PRD actors).
- Existing /items callers, on the same request as the sandbox user (PRD seams). Their unfiltered-list behaviour is protected by R3 and N4.
- The existing in-memory /items service (R5, C-a).

## grounding

- Read on this run, current revisions: `in--brief` (f8734c18-e831-4c81-b7ab-35436420cf0f); `in--docs--prd--sandbox-users-6d20--1_md` (6651495c-e4d7-4268-8214-5a2c1f9d6a3d, candidate n=1 as revised); `in--docs--readiness--sandbox-users-6d20--questions_md` (cace9816-6a31-4bca-9876-ef40a41d612d); `in--docs--readiness--sandbox-users-6d20--report_md` (8f0cc2a2-0ee8-4545-bb5c-1bc088c21db5). The PRD content matches the visit 2 revise (R8, Q9, P13 and P14 are present).
- Not attached to this issue: `docs/outline/sandbox-users-6d20.md`. Its decisions D1 to D7 and questions Q1 to Q7 remain unchecked (carried as F6).
- No repo checkout, so no as-built code was mapped. As-built mapping is /ground-prd, after the prd gate.
- Output documents written this visit: `docs--readiness--sandbox-users-6d20--questions_md` (ten questions, all answered) and this report.

## questions

Full log: `docs/readiness/sandbox-users-6d20/questions.md` (document key `docs--readiness--sandbox-users-6d20--questions_md`). Ten questions, round 1. Q1 to Q9 are unchanged from visit 2. Q10 is new in visit 3.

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
| Q10 | Can any caller of /items send a term, or only sandbox users? | yes | A, any caller; R1 to R3 subject changes | medium |

## eval

### Visit 2 findings, checked against the current candidate

| Finding | Status |
|---|---|
| F-a leading and trailing spaces not covered | Resolved. R8 is present. The negative-path bullet cites R8 and Q9. OQ-1 is closed as answered by Q9. P13 records the decision. |
| F-b Q1 Blocks column does not match its record | Resolved. The open-questions row now reads "The search itself: C1, R1 and R4". |
| F-c R6 order is a reference, not written out | Open, non-blocking. /ground-prd confirms the unfiltered order (OQ-3). |
| F-d Q1 name field unverified | Open, non-blocking. /ground-prd verifies. |
| F-e Q6 business target | Open, non-blocking. A business owner may set one. |
| F6 outline not attached; D1 to D7, Q1 to Q7 unchecked | Open, non-blocking. Citations are marked "not re-checked". |
| Visit 2 revise items 1 to 4 | All four are in the current PRD (R8; negative-path citation; OQ-1 closed; Q1 Blocks column). |

### Structure table, candidate n=1 (revised, visit 3)

| Section | Present | Gap |
|---|---|---|
| capabilities | yes (C1, C2) | none |
| observable requirements | yes (R1 to R8) | R1 to R3 name only "a sandbox user" as the searcher (V3-1) |
| journeys | yes (J1 to J4) | none beyond V3-1 |
| negative paths | yes | no bullet for a search request that the service cannot answer (V3-2, non-blocking) |
| seams | yes | seams put existing callers on the search request; R1 to R3 do not (V3-1) |
| WHAT, not HOW | yes | none |
| open questions first-class | yes | OQ-2 is non-blocking, with reason (V3-3) |

### Handover

**No.** The spec would have to guess whether an /items caller other than a sandbox user receives search results. Quote, R1: "When a sandbox user searches /items with a non-blank term that equals the name of an existing item, ignoring case, the result includes that item." Quote, seams: "Actor to service: sandbox user, and existing /items callers, to the /items API. The search is requested through this seam." Q10 answers this (A, any caller). The candidate does not yet say it, so handover stays no until the revise lands.

### Findings

- **V3-1 (blocking, answered by Q10).** Requirements name one actor and seams name two on the same request. Standard: seam conflict, the first priority in the skill. Fix: revise R1 to R3 to read "a caller of /items", keep "sandbox user" as the brief's user in intent and journeys, and add Q10 to the open-questions table and decisions table.
- **V3-2 (non-blocking, revise item).** Quote, negative paths: no bullet covers a search that the in-memory service cannot answer. Standard: each negative path is covered or explicitly not applicable. Why non-blocking: the search runs on the existing service (R5, C-a) and adds no response of its own (N5), so the spec inherits the existing failure response and builds nothing new. The revise should still say so in one line, so the spec does not have to guess.
- **V3-3 (non-blocking, kept from visit 2, reason restated).** Quote, OQ-2: "Visitor-visible for those names only. Non-blocking." Read with R1 and R8, an item whose stored name has outer spaces is found by no trimmed term. The PRD's own rules settle that result, so the spec does not guess it. Whether any such name exists is unverified. Whether the product wants a different rule is a product choice, not a build choice the spec must make now. /ground-prd checks stored names before promote. If none exist, the outcome never arises.
- **F-c, F-d, F-e, F6.** Carried from visit 2, as above.

### Red team

Not run. It applies only after handover yes on a single candidate.

### Proposed revise (for /write-prd; not applied here)

1. R1, R2, R3: change the subject from "a sandbox user" to "a caller of /items". Source: Q10 (A). Add one line to the actors section: any caller of /items may send a search term.
2. Negative paths: add a bullet. "A search the /items service cannot answer returns the same failure response as an unfiltered /items request today. The search adds no response of its own." Source: V3-2; N5; R5.
3. Open-questions table: add row Q10, "Answered: any caller (A, Q10)", Blocks "R1 to R3 subject", Who should answer "Product owner (may overwrite)".
4. Decisions table: add P16 for Q10, with reason, source (question log Q10, PRD seams and actors) and confidence (medium).

### Recommendation

- Handover: **no**. Outcome: **findings**.
- Recommend `/write-prd` **revise** of latest n=1, folding in revise items 1 to 4 above. Address V3-1 (blocking) first. V3-2 and V3-3 are notes for the revise. F-c, F-d, F-e and F6 are notes for the revise and for /ground-prd.
- Do **not** recommend n+1. Do **not** promote.
- Escalation: not triggered. No blocking question is unanswered after this visit, and V3-1 is answered by Q10. Visit 3 is the last visit in the three-visit limit. After the revise, the handover check needs one more pass. If that pass finds a blocking gap, escalate to a person rather than run another visit.
