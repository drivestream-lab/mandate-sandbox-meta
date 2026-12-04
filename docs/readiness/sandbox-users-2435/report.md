# Readiness report: sandbox-users-2435

Visit 2. The latest candidate is n=1. Visit 1 found six blocking gaps; all are folded into n=1 and checked below.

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

Other callers of /items: API only, no UI. Other callers keep today's list behaviour (Q4, R6). No as-built claim is made here.

## grounding

No repository is attached to this run. Nothing was mapped from code.

Unverified: whether every item has a name field (Q1). R7 gives the right result either way. The owning repo of the /items service (Q7) is unresolved; /ground-prd on the service repo resolves it after the prd gate.

## questions

Run mode: no grilling skill is installed (no `.harness/skills/grilling`). Questions are answered in one pass by the agent PM, as the issue directs. A human PM may overrule any answer. The log is `docs--readiness--sandbox-users-2435--questions_md`.

| Q | Topic | Blocks | Answer | Folded into n=1 at |
|---|---|---|---|---|
| Q1 | Every item has a name field? | false | Keep R7 as written | R7, D12 (data fact unverified) |
| Q2 | Exact or partial match | true | Exact, ignoring letter case | R2, R3, D9 |
| Q3 | Success target beyond S1 to S5 | false | No numeric target | C3, D14 |
| Q4 | Other callers and UI in scope | true | API only, no UI | NG5, R6, D13 |
| Q5 | No-match result | true | Empty result, success | R5, D4 |
| Q6 | Blank or whitespace-only name | true | Treated as no name | N2, S9, D11 (low confidence) |
| Q7 | Owning repo of /items | false | Repo-neutral; /ground-prd later | Open questions (non-blocking) |
| Q8 | Response shape of a name search | true | Same envelope and item fields as the list | R1, D15 |
| Q9 | Shared names return all or one | true | All matches, in list order | R4, R9, D2, D10, S2, S8 |
| Q10 | Leading or trailing spaces in a name (new at visit 2) | false | Literal exact match, no trimming | R3 already gives the outcome; explicit check suggested (F-B) |

Blocking questions open after this visit: none. Every blocking answer (Q2, Q4, Q5, Q6, Q8, Q9) is in the candidate.

## eval

### Visit 1 fold-in check (candidate n=1)

| Visit-1 finding | Status | Evidence in n=1 |
|---|---|---|
| F1. R1 does not state the result shape | Folded | R1: "the result contains that item, in the same envelope and with the same item fields as the list response, and contains only the matching items" |
| F2. R3 points at an open question | Folded | R3: "Matching is exact, ignoring letter case." No "(Q2)" pointer remains. |
| F3. N2 is a default, not a rule | Folded | N2: "Returns the list as today, the same as a request with no name (D11)." |
| F4. R3, R7, R9 have no check | Folded | S6 (R3, N4), S7 (R7, N3), S8 (R9) |
| F5. Q9 missing from open questions | Folded | R4 cites D2; Open questions records "Q9 to D2 and D10" |

Visit-1 recommendations also folded: Q3 and Q4 are in the decisions table (D14, D13); Q2, Q5 and Q6 are answered decisions; Q1 and Q7 stay open as non-blocking.

### Structure, candidate n=1

| Section | Present | Gap |
|---|---|---|
| Job | yes | none |
| Actors | yes | none |
| Non-goals | yes | none |
| Constraints | yes | none |
| Capabilities | yes | none |
| Requirements | yes | Non-blocking: R1 says "exactly that name" while R2 and R3 ignore letter case (F-A). R1 does not name the search input (HOW, F-C). |
| Journeys | yes | none |
| Negative paths | yes | Non-blocking: a padded name is not stated (F-B). |
| Seams | yes | none |
| Success measure | yes | Every R1 to R9 has a check (S1 to S9). N1 to N5 have checks (S3, S9, S7, S6, S4). |
| Open questions | yes | none blocking; Q1 and Q7 non-blocking |
| Decisions | yes | none |

### Findings (non-blocking)

- **F-A. Requirements must be unambiguous.** R1: "and an item has exactly that name." R2: "differs from an item's name only by letter case, the item is still found." R3: "Matching is exact, ignoring letter case." R2 and R3 settle the outcome, so this does not block. Fix in the next candidate: "that name, under the matching rule in R2 and R3."
- **F-B. Negative paths should be explicit.** R3: "Matching is exact, ignoring letter case." The phrase "exact" already gives the literal reading (a space is part of the name), which Q10 records. A reviewer could still test " Blue Lamp " either way. Suggest one explicit line and one check.
- **F-C. Search input is HOW.** R1 does not name the search parameter or how the name is sent. Field names are spec HOW under this skill, so this does not block.

### Handover

**Yes.**

1. No blocking question is open. Every `blocks: true` row is answered and folded.
2. Every visit-1 answer is folded into n=1 (table above).
3. Every requirement has an observable result and a check. R1 to R9 map to S1 to S9.
4. Negative paths N1 to N5 are present, each with a check or a stated rule.
5. Seams, journeys and open questions are present. Q1 and Q7 are non-blocking.

### Recommend

- Handover is yes on one candidate, n=1 is below the cap of 4, and the PM has not skipped red team. Red-team n=1 and name one rival shape for n+1 (below).
- Do not recommend promote. A lone candidate is not promoted before its rival exists.
- Do not recommend revise of n=1 this visit. Nothing still open changes what gets built; F-A and F-B can go into n+1, or into a revise of n=1 if the PM skips the rival.

### red-team

Run on n=1, after handover yes.

1. **Why.** If this job did not exist, sandbox users keep scrolling the whole /items list to find one item. Observed or assumed: assumed from the brief, which states the pain without a count, usage data, or complaint. Evidence: Weak.
2. **Simplicity.** The smaller job is a client-side filter: the sandbox list view filters the items it already receives, and /items does not change. It is not enough as the brief is written. The brief names the /items API as the surface (NG5), so a caller of the API gets no name search. It also works only if the list comes back whole.
3. **Tradeoff of n=1.** A new input on a shared endpoint. The exact-match rule and the R1 response shape become a contract other callers can use. Tests run against the in-memory service. Visitor load: none beyond the new input.
4. **Assumption.** Assumption: sandbox users reach items through the /items API, not through a UI. Evidence: Weak. The brief names the API and no UI, and gives no usage data.
5. **Failure.** Easy to un-build while no caller uses the name input: it is additive and stores nothing (R8). Hard once a caller depends on the R1 response shape, because changing it breaks that caller.
6. **Alternative path (for n+1).** Frame the job as a sandbox UI job, not an API job. The sandbox list view filters the items it already receives by name (exact, ignoring letter case). /items and its list response do not change. This needs NG5 and C1 lifted. It fails R1's "does not page through the full list" if /items pages its list.

**Verdict: RIVAL.** Recommend n+1 as the alternative path above. The PM chooses; this run does not pick the winner.

### Challenge notes

- The biggest unverified data assumption is that every item has a name field (Q1). R7 covers both cases, so the spec does not depend on it.
- Writing n+1 is `/write-prd`'s job. It should carry F-A and F-B into whichever candidate is kept.
