# Readiness report: sandbox-users-5033 (visit 2)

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

Catalogue seams only, not as-built code. No service catalogue is present in this workspace, so the seams come from the PRD itself:

- **Sandbox user** (actor). Reaches items only through the `/items` API today (PRD, Actors).
- **`/items` API** (seam). The actor-to-service boundary the change crosses (PRD, Seams).
- **`mandate-sandbox-meta`** (repository). The change is confined here (PRD, Seams).

## Grounding

- Inputs: `docs/prd/sandbox-users-5033/1.md` only. Candidate `n=1`. No `n=2..4` exists. No legacy `docs/prd/sandbox-users-5033.md` exists.
- Provenance (caveat): the branch `lane/sandbox-users-5033` was **not read**. No repository is authorized to this workspace (the project repository catalog is empty). The PRD was read from a sibling isolated workspace (`abdc8311-9632-4933-989c-2758b1b64070`). Its sha256 is `d11aa9b274bf36f8c2da9fa42fb96a7317bc7bc3d221376db71e379d66e3a080`, the same digest as visit 1. That confirms the copy is unchanged since visit 1, not that it equals the branch commit.
- Service catalogue: not present. No seam beyond the PRD's own was added.
- Grilling skill: not installed. Questions are logged in `questions.md`.
- As-built code was not mapped. That is `/ground-prd`.

## Questions

Six questions are logged in `questions.md` (round 1, candidate n=1).

| # | Question | blocks | Answer (source) |
|---|---|---|---|
| Q1 | Match rule: exact or partial; case significant? | true | B, exact name, case-insensitive (human, card `12773f0a`) |
| Q2 | Several matches: return all? | true | A, return all matches (human, card `12773f0a`) |
| Q3 | What counts as "quickly"? | false | open |
| Q4 | User interface in scope? | true | A, API only (human, card `12773f0a`) |
| Q5 | Number of sandbox users; other actors? | false | open |
| Q6 | Empty or blank search term? | true | A, empty result, no error (human, card `12773f0a`) |

All four blocking questions were answered by a human on 2026-12-03T13:10:06Z (user `JD2X8dEwXDB6Vdm0I3ymUYZ9YKFviH45`). Each selected the recommended option. Q3 and Q5 are non-blocking and remain open.

## Eval

### Structure table (n=1, PRD on disk unchanged)

| Heading | Present | Gap |
|---|---|---|
| Job | yes | none |
| Actors | yes | count open (Q5, non-blocking) |
| Intent | yes | "quickly" has no measure (Q3, non-blocking) |
| Capabilities | yes | none |
| Requirements | yes | R3, R4, R8 still read PENDING in the PRD. Answers are decided but not yet written in |
| Journeys | yes | J3 still reads as depending on Q2 |
| Negative paths | yes | blank term still reads PENDING Q6 in the PRD; service failure marked N/A explicitly |
| Seams | yes | none |
| Constraints | yes | "No user interface change" is now backed by Q4 answer A, but the PRD still labels it as open |
| Non-goals | yes | none |
| Success measures | partial | M3 has no test until Q3 is answered (non-blocking) |
| Open questions | yes | Q1, Q2, Q4, Q6 are answered and need to be closed in the PRD |

### Handover: no (the PRD is not yet revised)

The answers are decided, but the candidate still says PENDING. A spec writer would still find these gaps:

1. R4, quoted: "PENDING Q1. The match rule is not decided." Answer: exact name, case-insensitive. Not yet written into R4.
2. R3, quoted: "All matching items are returned. PENDING Q2." Answer: return all matches. Not yet written into R3.
3. R8, quoted: "A search term is empty or only spaces. | PENDING Q6. The result is not decided." Answer: empty result, no error. Not yet written into R8 or the negative paths.
4. Constraints, quoted: "The change is limited to the `/items` API. No user interface change. Source: outline assumption (low confidence), see Q4." Answer: API only. The constraint is now correct, but its source still says open.

Non-blocking gaps, not handover blockers: "quickly" (Intent, Q3) and the actor count (Q5).

### Recommendation

- Outcome `findings`. Next step: `/write-prd` **revise** on candidate `n=1`, folding in the four answers above. The revise should also close the open-question rows Q1, Q2, Q4 and Q6 in the PRD.
- Then run run-readiness again. The next visit re-scores `n=1` against the revised PRD.
- Not `n+1`. Not promote. No red team: it applies only when handover is yes on one candidate.
- Q3 and Q5 can be answered in the same revise pass. They do not block.
- The PRD's decision-log entry D1 (profile `mandate`, Low confidence) is still open. A person should confirm it.

## Stop conditions

- No blocking question is open.
- Round 1 of the 3-round limit. The next visit is the revise re-score.
- The branch read is still not possible from this workspace. A true branch read needs `mandate-sandbox-meta` authorized to this workspace, or the platform to supply the branch commit, before a final handover.
