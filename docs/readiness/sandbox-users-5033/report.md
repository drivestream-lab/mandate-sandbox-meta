# Readiness report: sandbox-users-5033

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

## Impact

Catalogue seams only, not as-built code. No service catalogue is present in this workspace, so the seams below come from the PRD itself:

- **Sandbox user** (actor). Reaches items only through the `/items` API today (PRD, Actors).
- **`/items` API** (seam). Actor-to-service boundary the change crosses (PRD, Seams).
- **`mandate-sandbox-meta`** (repository). The change is confined here (PRD, Seams).

## Grounding

- Inputs: `docs/prd/sandbox-users-5033/1.md` only. Candidate `n=1`. No `n=2..4` exists, and no legacy `docs/prd/sandbox-users-5033.md` exists.
- Provenance: the file was read from a sibling isolated workspace (`abdc8311-9632-4933-989c-2758b1b64070`). This workspace is not a git checkout, so the branch commit `lane/sandbox-users-5033` could not be confirmed. Digest sha256 `d11aa9b274bf36f8c2da9fa42fb96a7317bc7bc3d221376db71e379d66e3a080`.
- Service catalogue: not present. No seam beyond the PRD's own was added.
- Grilling skill: not installed (`.harness/skills/grilling/SKILL.md` not found). Per the skill, questions are written to `questions.md` with empty answers, and the PM answers there.
- As-built code was not mapped. That is `/ground-prd`.

## Questions

Six questions are logged in `questions.md`. Round 1.

| # | Question | blocks | Recommendation |
|---|---|---|---|
| Q1 | Match rule: exact or partial; case significant? | true | B, exact and case-insensitive |
| Q2 | Several matches: return all? | true | A, return all |
| Q3 | What counts as "quickly"? | false | A, drop the word or set a target |
| Q4 | User interface in scope? | true | A, API only |
| Q5 | Number of sandbox users; other actors? | false | A, sandbox users only, confirm |
| Q6 | Empty or blank search term? | true | A, empty result, no error |

All answers are empty. Nothing was decided on anyone's behalf.

## Eval

### Structure table (n=1)

| Heading | Present | Gap |
|---|---|---|
| Job | yes | none |
| Actors | yes | count open (Q5, non-blocking) |
| Intent | yes | "quickly" has no measure (Q3, non-blocking) |
| Capabilities | yes | none |
| Requirements | yes | R3, R4, R8 are PENDING (Q2, Q1, Q6, blocking) |
| Journeys | yes | J3 depends on Q2 |
| Negative paths | yes | blank term PENDING Q6; service failure marked N/A explicitly |
| Seams | yes | none |
| Constraints | yes | "No user interface change" stated as settled while Q4 is open (blocking) |
| Non-goals | yes | none |
| Success measures | partial | M3 has no test until Q3 is answered (non-blocking) |
| Open questions | yes | none |

### Handover: no

The spec writer would have to guess visitor-visible outcomes in these places:

1. R4, quoted: "PENDING Q1. The match rule is not decided." The standard requires each requirement to be observable. Case and partial matching decide what a search returns (Q1).
2. R3, quoted: "All matching items are returned. PENDING Q2." The result for multiple matches is not settled.
3. R8, quoted: "A search term is empty or only spaces. | PENDING Q6. The result is not decided." A negative path with no outcome. The standard says negative paths must be covered or marked N/A. R8 is neither.
4. Constraints, quoted: "The change is limited to the `/items` API. No user interface change. Source: outline assumption (low confidence), see Q4." The constraint is written as settled while Q4 is open. A spec writer would take it as fact.

Not a handover blocker: "quickly" (Intent, Q3) and the actor count (Q5). Recorded for the revise.

### Recommendation

- Not `n+1`. Not promote. Not `/write-prd` revise yet: the blocking answers are still empty.
- Next step, for the PM: fill `answer` on Q1, Q2, Q4, Q6 in `questions.md`. Then run `/write-prd` **revise** on `n=1` with those answers folded in. Then run run-readiness again.
- Q3 and Q5 can be answered in the same pass but do not block.
- The PRD's own "Decision log" (D1, profile `mandate`, Low confidence) is also open; a person should confirm it.

### Red team

Not run. Red team applies only when handover is yes on one candidate, and it is no here.

## Stop conditions

- Blocking questions are open: Q1, Q2, Q4, Q6. Escalation is needed to a person, because each is a product decision the PRD itself assigns to "A person". This is round 1, so the three-round limit has not been reached.
