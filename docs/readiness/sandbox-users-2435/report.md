# Readiness report: sandbox-users-2435

Visit 3. Latest candidate is n=2, the rival drafted at visit 3. n=1 is unchanged and was handover yes at visit 2. Visit-2 answers Q1 to Q10 are checked below. Visit-3 surfaced two blocking facts about n=2 that this run cannot settle, plus one scope conflict with the brief. Handover is no for n=2, so there is no promote or compare step this visit.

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

Catalogue seams only. No service catalogue is attached to this run. Seams in n=2:

- Sandbox user to the sandbox list view. The typed name is the only new input.
- Sandbox list view to the /items service. The view reads the items /items returns. /items is not changed in n=2.
- Tests run in the sandbox against a known set of items.

Other callers of /items: unchanged in n=2 (D16). No as-built claim is made here.

## grounding

No repository is attached to this run. Nothing was mapped from code.

Two facts that n=2 rests on are not established by the brief:

- The brief names the /items API as the list surface and no sandbox view: "Sandbox users can list items through the /items API but they cannot find a specific item without scrolling the whole list." n=2 assumes a sandbox list view exists (D19, OQ-1, low confidence).
- n=2 assumes one /items response carries every item (D18, OQ-2, low confidence). Nothing in the brief or the attached documents settles paging.

Checking either fact needs the sandbox or service owner, or /ground-prd on the service repo. Both are outside readiness, so this run cannot verify them.

## questions

Run mode: no grilling skill is installed (no `.harness/skills/grilling`). Questions are answered in one pass by the agent PM. A human PM may overrule any answer. The log is `docs--readiness--sandbox-users-2435--questions_md` (revision 1). It carries records 1 to 10 unchanged. No record was added at visit 3 because the cap of 10 is reached. The visit-3 blockers below are therefore escalated here and in the handoff, not as records.

Blocking questions open after this visit: three. V3-1 and V3-2 are facts (see eval). V3-3 is a scope decision for a person.

## eval

### Fold-in check: visit-2 answers against latest candidate n=2

| Visit-2 item | Status in n=2 | Evidence |
|---|---|---|
| F-A. R1 said "exactly that name" while R2 and R3 ignore case | Folded | R1: "under the matching rule in R2 and R3" |
| F-B. Padded name not stated | Folded | R3: "compared with its spaces kept"; N5; S10 |
| F-C. R1 named the search input (HOW) | Not applicable | n=2 names the typed input in the view, not an API parameter |
| Q1. Every item has a name field | Folded | R7; D12 |
| Q2. Exact or partial match | Folded | R2; R3; D9 |
| Q3. No numeric target | Folded | C3; D14 |
| Q4. API only, no UI | Not folded, by design | n=2 is the rival and adds a UI surface. D20 records the departure. The PM must decide which of Q4 or the rival holds. See V3-3. |
| Q5. No-match result | Folded | R5; D4 |
| Q6. Blank or whitespace-only name | Folded | R6; N2; S9; D11 |
| Q7. Owning repo of /items | Open, non-blocking | OQ-3 |
| Q8. Response shape of a name search | Not applicable | n=2 does not change the /items response; D15 is not carried (D16) |
| Q9. Shared names return all or one | Folded | R4; R9; S2; S8 |
| Q10. Padded name (visit 2) | Folded | R3; N5; S10 |

No visit-2 answer is missing from n=2 except Q4, which n=2 departs from on purpose and records.

### Structure, candidate n=2 (latest)

| Section | Present | Gap |
|---|---|---|
| Job | yes | Premise "scrolling the whole list" assumes a view the brief does not name (V3-1). |
| Actors | yes | "A person ... who lists items" assumes a view (V3-1). |
| Non-goals | yes | NG5 lifted on purpose (rival). None else. |
| Constraints | yes | C5 conflicts with the brief line "Keep it to the existing in-memory /items service" (V3-3). C4 depends on OQ-2 (V3-2). |
| Capabilities | yes | None. |
| Requirements | yes | R1's result depends on OQ-1 and OQ-2 (V3-1, V3-2). |
| Journeys | yes | J1 to J4 depend on OQ-1. |
| Negative paths | yes, one unchecked | N7 is open with "no check is set yet" (V3-2). |
| Seams | yes | The test seam assumes the view exists (V3-1). |
| Success measure | yes | R1 to R9 each have a check (S1 to S10). N7 has no check (V3-2). |
| Open questions | yes | OQ-1 and OQ-2 are blocking (the candidate says so). OQ-3 and OQ-4 and Q1 are non-blocking. |
| Decisions | yes | None. D13 and D15 are not carried, and the table says so. |

### Structure, candidate n=1 (unchanged from visit 2)

Structure is unchanged from visit 2 (all sections present, no gap that blocks). n=1 does not depend on the view premise or on paging: the filter runs server-side over the in-memory /items service, so OQ-1 and OQ-2 do not reach it.

### Findings, visit 3

**V3-1 (blocking). The sandbox list view is not in the brief.**
- Quote, n=2 D19: "The sandbox list view exists today and shows items." Assumption, low (OQ-1).
- Quote, brief: "Sandbox users can list items through the /items API but they cannot find a specific item without scrolling the whole list."
- Quote, readiness Q4 answer (record 6): "the brief says through the /items API and names no UI, so NG5 stands."
- Standard broken: handover yes requires that /write-spec not guess a visitor-visible outcome. n=2's whole surface, and every R and S it defines, depends on a view the brief does not name.
- Status: cannot be answered by readiness (no repo). Needs the sandbox owner or /ground-prd.

**V3-2 (blocking). R1 holds only if /items returns every item in one response.**
- Quote, n=2 N7: "If /items pages its list, a matching item outside the received items is not shown, and R1 fails for it. Open until OQ-2 is answered; no check is set yet."
- Quote, n=2 D18: "Assumes one list response carries all items." Low.
- Standard broken: R1 ("the view shows that item and no other item from the list") states an outcome that the candidate itself says can fail. Negative paths must be covered or explicitly N/A; N7 is neither. The check for N7 is missing.
- Contrast: n=1 is not exposed to this, because its filter runs over the full in-memory store.
- Status: needs the service owner or /ground-prd.

**V3-3 (scope decision for a person). The rival conflicts with a brief line.**
- Quote, brief: "Keep it to the existing in-memory /items service; no new storage."
- Quote, n=2 C5: "This candidate does not meet that line."
- Quote, n=2 D20: "Readiness answer Q4 (API only, no UI) is not carried into candidate 2."
- This is a product scope call. The brief forbids the shape n=2 proposes, and Q4 says no UI. Only the PM can decide whether a UI-side rival is in scope at all. Readiness does not resolve it.

**V3-4 (non-blocking, HOW). When the view applies the filter is not stated.**
- R1 says "types a name into the sandbox list view ... the view shows that item", but not whether the view filters as the name is typed or on submit. Either reading passes S1, so this does not change what is tested. Candidate n=2 may state it in the next revise.

### Handover

**n=1: yes.** Unchanged from visit 2. No blocking question is open for n=1.

**n=2: no.** Blocking findings V3-1 and V3-2 are open. Each changes a visitor-visible result of R1, and neither can be settled inside this run. V3-3 is a PM decision on top of that.

### Recommend

- Do not promote and do not compare. Handover is yes on n=1 only, so the "handover yes on 2+ candidates" compare step does not yet apply.
- Recommend revise n=2 once the owner confirms V3-1 and V3-2 and the PM decides V3-3. If the owner confirms both, n=2 can be folded and re-scored at visit 4.
- Alternative for the PM: decline the rival and record `red-team: skip` with a reason. n=1 then becomes the candidate to promote. This run does not pick that route.
- If V3-1 or V3-2 is still open at visit 4, escalate to a person under the 3-round rule. Do not add a visit-4 question record unless the cap is raised.

### red-team

Carried from visit 2. n=1 was red-teamed and the verdict stands. n=2 is the rival it named. Red-team was not re-run for n=2 because n=2 is not handover yes.

1. **Why.** If this job did not exist, sandbox users keep scrolling the whole /items list to find one item. Observed or assumed: assumed from the brief, which states the pain without a count, usage data, or complaint. Evidence: Weak.
2. **Simplicity.** The smaller job is a client-side filter: the sandbox list view filters the items it already receives, and /items does not change. It is not enough as the brief is written. The brief names the /items API as the surface (NG5), so a caller of the API gets no name search. It also works only if the list comes back whole.
3. **Tradeoff of n=1.** A new input on a shared endpoint. The exact-match rule and the R1 response shape become a contract other callers can use. Tests run against the in-memory service. Visitor load: none beyond the new input.
4. **Assumption.** Assumption: sandbox users reach items through the /items API, not through a UI. Evidence: Weak. The brief names the API and no UI, and gives no usage data.
5. **Failure.** Easy to un-build while no caller uses the name input: it is additive and stores nothing (R8). Hard once a caller depends on the R1 response shape, because changing it breaks that caller.
6. **Alternative path (n=2).** Frame the job as a sandbox UI job, not an API job. The sandbox list view filters the items it already receives by name (exact, ignoring letter case). /items and its list response do not change. This needs NG5 and C1 lifted. It fails R1's "does not page through the full list" if /items pages its list. n=2 is drafted to this shape. Its two facts (V3-1, V3-2) are what the red team is testing.

**Verdict: RIVAL (carried).** n=2 is drafted. Whether it survives is the PM's decision, once V3-1 to V3-3 are settled.

### Challenge notes

- The rival is the right test of n=1, but it rests on two facts the brief does not state (V3-1, V3-2). A rival that rests on unverified facts is not a fair comparison until those are settled.
- Visit-2 Q4 and the brief's "no new UI" line are the strongest constraint on n=2. Changing that is the PM's call, not readiness's.

## Escalation for a person (blockers)

1. **Sandbox list view exists?** Owner: sandbox product owner or /ground-prd on the sandbox repo. Needed to settle V3-1.
2. **Does /items return every item in one response?** Owner: /items service owner. Needed to settle V3-2.
3. **Keep the UI-side rival despite the brief's "Keep it to the existing in-memory /items service" line and Q4?** Owner: PM. Needed to settle V3-3.
