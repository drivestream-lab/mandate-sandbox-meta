# Readiness report: sandbox-users-68e7, run 1

## Verdict

- Candidate n=1 (the only candidate): **handover NO as written**. The defects are listed under eval, and the human answers now fix them.
- Q2 and Q3 are **answered** by a person (interaction f7e45752). No blocking question is open.
- Recommendation: `/write-prd` **revise** n=1 to fold in Q2 and Q3. Do not draft n+1 to hold these answers. Do not promote.
- Red team: not run. It applies only after handover yes on one candidate, and a revised n=1 must pass readiness first.

## impact

Catalogue seams only. No service catalogue is attached. From the brief alone:
- Actor: sandbox user (brief).
- Surface: `/items` API (brief).
- Storage: in-memory service, no new storage (brief).

This is not an as-built map. Mapping to code is `/ground-prd` on the service repo.

## grounding

- Attached inputs: `in--brief` and `in--docs--prd--sandbox-users-68e7--1_md`.
- **Gap:** the PRD header says "outline = `in--docs--outline--sandbox-users-68e7_md`", and the tags "(outline)" appear on `job`, NG1, and D7. That outline is **not attached** to this issue, so those claims cannot be traced to a source. Non-blocking for handover, but the PM should attach it or drop the tags.
- Grilling skill: not installed on this tree.

## questions

| ID | Question | Blocks | Status |
|---|---|---|---|
| Q1 | Business success measure (list size, frequency, target) | false | Open, person-owned, non-blocking |
| Q2 | Matching rule and multi-match behaviour | true | **Answered: A** (exact name, case-insensitive, all matches). Person, f7e45752. |
| Q3 | Empty or blank name result | true | **Answered: A** (empty result). Person, f7e45752. |
| Q4 | Order of search results | false | Answered by PM challenger: same order as `/items` list (PRD NG6, medium confidence) |

Full choice tables and answers are in `docs/readiness/sandbox-users-68e7/questions.md`.

## eval

### Per-candidate structure, n=1 (as written)

| Section | Status | Finding (quoted) |
|---|---|---|
| intent | Present | "Why this PRD exists: sandbox users can list items..." |
| job | Present, grounding gap | Tagged "(brief, outline)". The outline is not attached. |
| actors | Present | "Access: the existing list access is the only gate." (A, medium). The refusal shape is not stated. N3 says only "refused where the list is refused today". Non-blocking: a spec can copy today's behaviour. |
| capabilities | Present | C1 and C2 are observable. |
| requirements | Present, needs revise | R2 "(A, low confidence; Q2)" and R3 "(A, low confidence; Q2)". Q2 is now answered as exact matching, so R2 must change. R3 stands. |
| journeys | Present, needs revise | J2 "pending Q2". Q2 is now answered, so J2 must be made final. |
| negative paths | **Gap, now answered** | N2: "The brief does not say what this returns. This is open question Q3. The draft does not assume an answer." Q3 is now answered as an empty result, so N2 must state it. |
| seams | Present | Actor, repo, and storage seams are named. |
| non-goals | Present | Each has a reason. NG4 "They stay out until Q2 is answered" can now be closed. |
| constraints | Present | |
| success-measure | Checks present; business target open | "No number is set." Q1 is non-blocking. |
| open-questions | Present, to close | Q2 and Q3 are answered. Q1 stays open. |
| decision log | Present, to update | D2 and D3 were low-confidence assumptions. The person's answer replaces them, so they must be updated. |

### Handover

**NO as written.** N2 has no stated outcome, so a `/write-spec` author would have to guess a visitor-visible result. R2 and R3 are still assumptions in the file. Both gaps are closed by the answers above. The revise must bring the PRD in line with them, and then readiness must check it again.

### Recommendation

`/write-prd` **revise** n=1 to fold in Q2 (exact, case-insensitive, all matches) and Q3 (empty result). Do not recommend n+1 to fold these answers. Do not promote.

### Red-team

Not applicable. The only candidate is handover no as written. Recorded here so the omission is visible, not overlooked.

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
