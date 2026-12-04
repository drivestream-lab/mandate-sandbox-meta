# Readiness report: sandbox-users-2435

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

## impact

Catalogue seams only. No service catalogue is attached to this run. Seams from the candidate:

- Sandbox user to the /items API. Name search is the only new input.
- In-memory /items service. The owning repo is open (Q7).
- Tests against the in-memory service. This is the observable check.

Other callers of /items are open (Q4). Answer: API only, no UI; other callers keep today's list behaviour (R6). No as-built claim is made here.

## grounding

No repository is attached to this run. Nothing was mapped from code.

Unverified: whether every item has a name field (Q1). R7 gives the right result either way. The owning repo of the /items service (Q7) is unresolved; /ground-prd on the service repo resolves it after the prd gate.

## questions

Run mode: no grilling skill is installed (no `.harness/skills/grilling`). The issue directs same-persona answers, so all nine questions were answered in one pass by the agent PM, not one per turn and without waiting. A human PM may overrule any answer. Lowest-confidence answers: Q6 (blank name) and Q7 (owning repo).

| Q | Topic | Blocks | Answer | Status |
|---|---|---|---|---|
| Q1 | Every item has a name field? | false | A: keep R7 as written | Answered; data fact unverified |
| Q2 | Exact or partial match | true | A: exact match, ignoring letter case | Answered, medium |
| Q3 | Success target beyond S1 to S5 | false | A: no numeric target | Answered, medium |
| Q4 | Other callers and UI in scope | true | A: API only, no UI | Answered, medium |
| Q5 | No-match result | true | A: empty result, success | Answered, medium |
| Q6 | Blank or whitespace-only name | true | A: treated as no name | Answered, low |
| Q7 | Owning repo of /items | false | A: repo-neutral; /ground-prd later | Answered, low |
| Q8 | Response shape of a name search (new) | true | A: same envelope and item fields as the list | Answered, medium |
| Q9 | Shared names return all or one (new) | true | A: all matches, list order | Answered, medium |

Blocking questions: Q2, Q4, Q5, Q6, Q8, Q9. All six are answered. No blocking answer is empty. The answers are not yet folded into the candidate, so revise is needed.

## eval

### Structure, candidate n=1

| Section | Present | Gap |
|---|---|---|
| Job | yes | none |
| Actors | yes | none |
| Non-goals | yes | none |
| Constraints | yes | none |
| Capabilities | yes | none |
| Requirements | yes | R1 does not state the result shape (F1); R3 points at an open question (F2) |
| Journeys | yes | none |
| Negative paths | yes | N2 is a default, not a rule (F3) |
| Seams | yes | none |
| Success measure | yes | R3, R7, R9 have no check (F4) |
| Open questions | yes | Q8 and Q9 are missing (F5) |
| Decisions | yes | D2 and D9 rest on open points |

### Findings

- **F1 (blocks handover).** R1: "the result contains that item." The search response shape is not stated, so /write-spec would guess what a caller receives. Answered by Q8. Revise R1 to say the response has the same envelope and item fields as the list response and contains only the matches.
- **F2.** R3: "the item is not returned under the recommended default. The matching rule is open (Q2)." A requirement should not point at an open question. Answered by Q2. Revise R3 to state: exact match ignoring letter case; partial names are not returned. Drop "under the recommended default" and "(Q2)".
- **F3.** N2: "Recommended default: the request is treated as having no name." This is a default, not an outcome. Answered by Q6. Revise N2 to state that a blank or whitespace-only name returns the list as today. Keep the low-confidence note in the decisions table only.
- **F4.** C3: "Success is shown by tests a reviewer can run." S1 to S5 cover R1, R2, R4, R5, R6 and R8 only. R3, R7 and R9 have no check. Add S6 (a partial name returns no item), S7 (a nameless item never matches and the search does not fail), S8 (results keep the list's relative order).
- **F5.** R4: "the result contains all of them." This appears only as D2, "Assumption, medium", and is not in Open questions. Answered by Q9. Add Q9 to Open questions with its answer.

### Handover

**No.** F1 is the blocking gap. F2, F3 and F5 are answered but not in the candidate, and F4 leaves three requirements without a check.

### Recommendation

**Revise n=1** (`/write-prd` revise). Do not recommend n+1: handover is no, and answers are folded by revise, not by a rival draft. Fold in:

1. R1: response shape (Q8).
2. R3: exact match ignoring letter case; drop the open-question pointer (Q2).
3. N2 and the decisions table: blank-name rule (Q6).
4. R4 and Open questions: Q9 answered.
5. Open questions: move Q2, Q5 and Q6 to answered decisions. Keep Q1 and Q7 as non-blocking open items.
6. S6 to S8 for R3, R7 and R9 (F4).
7. Record Q3 (no numeric target) and Q4 (API only) in the decisions table.

No red-team section: red team runs only after handover yes.

### Challenge notes (not scored)

The strongest different shape is a rival with no service change: the client filters the existing list response. The brief says a user cannot find an item "without scrolling the whole list", which could describe a UI, not an API. If so, this rival is real. It would fail R1's "The caller does not page through the full list" only if the list is fetched whole. Carry this into the red-team step on a later visit, once handover is yes.

The biggest unverified assumption is that every item has a name field (Q1). Evidence: none. No repository is attached. R7 covers both cases.
