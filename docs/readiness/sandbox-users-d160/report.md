# Readiness report: sandbox-users-d160 (visit 3)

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

No service catalogue is present in this run. Seams come from the candidate only:

- Actor seam: any caller of the sandbox `/items` service (PRD actors section; question log Q7; OQ-1).
- Repo seam: the owning repo of `/items` is not named; recorded as unknown (PRD seams section; Q10; OQ-9). The meta repo is `mandate-sandbox-meta`.

Not as-built. No code was mapped.

## grounding

Inputs read in full, all as issue documents on this task:

- Brief: `in--brief` (revision 20f71ffc, current).
- Candidate n=1, revised: `in--docs--prd--sandbox-users-d160--1_md` (revision b08a73f0, current). Visit 2 read revision 9107e438; b08a73f0 is the revise that folds the visit-2 wording findings, so this visit scores b08a73f0.
- Round-1 question log: `in--docs--readiness--sandbox-users-d160--questions_md` (revision 3a3c0515).
- Visit-2 report: `in--docs--readiness--sandbox-users-d160--report_md` (revision 86f0eb3c).

The outline `docs/outline/sandbox-users-d160.md` is not attached to this issue, so the outline citations in the candidate remain unverified (F1). The workspace holds no files and no meta checkout is present. Grilling is not installed in this runtime (only `run-readiness` is in the runtime skills folder; no `prayog-skills` checkout), so the round-1 questions are answered in `questions.md` as the issue directs.

## questions

Ten questions, round 1, in `docs--readiness--sandbox-users-d160--questions_md`. The log is at the cap of 10, so visit 3 adds no rows.

- Blocking: Q1 (matching rule) and Q2 (missing or empty name). Both answered: exact, case-sensitive full-name match; empty result, same as no match.
- Non-blocking: Q3 to Q10. All answered.
- Needs a person: none now. Q1 is the largest product call. It carries a promote-time confirmation (OQ-2), not a block.

Round-3 fold check. Every round-1 answer is folded into b08a73f0:

| Answer | Folded into |
|---|---|
| Q1 exact, case-sensitive | R7; success check 7; decision log item 9 |
| Q2 empty result | R3; NP-2; J5 |
| Q3 same item fields | R1; R2 |
| Q4 existing list order | R4; J3; OQ-4 |
| Q5 sandbox only | NG-5; C-1; OQ-7 |
| Q6 no numeric target | C-4; OQ-8 |
| Q7 any caller | actors; OQ-1 |
| Q8 R4 as written | R4; OQ-3 |
| Q9 no new failure behaviour | NP-3; OQ-6 |
| Q10 repo unknown | seams; OQ-9 |

No blocking question is open.

Visit-2 findings, status now:

- F1 (outline citations unverified): still open. Not blocking for handover; must be cleared before any promote.
- F2 (open-questions wording conflict): fixed. The opening of Open questions now says no blocking question is open and that OQ-2 needs a person's confirmation.
- F3 (reference to removed A-2 in decision log item 9): fixed.
- F4 (revision-narration section): fixed; the section is removed.
- F5 (R7 wording "are not returns"): fixed; R7 reads "are not returned."
- F6 (single-match vs multi-match response shape unstated): fixed; R2 states one match and several matches use the same response shape.
- F7 (matching rule is the largest product call): still for a person to confirm at promote (OQ-2).

## eval

Per-n structure table (only n=1 exists):

| Section | Present | Gap |
|---|---|---|
| job | yes | none; outline citation unverified (F1) |
| actors | yes | none |
| intent | yes | none |
| non-goals | yes | NG-3, NG-4 cite the outline (F1) |
| requirements | yes | R1 to R7 observable and testable; none blocking |
| journeys | yes | J1 to J5 cover R1 to R7 and NP-1 to NP-3 |
| negative paths | yes | NP-1 to NP-3 explicit |
| constraints | yes | C-1 to C-4; none |
| seams | yes | owning repo unknown (non-blocking) |
| success measure | yes | seven functional checks |
| open questions | yes | OQ-1 to OQ-9 first-class; F1 open |
| decision log | yes | no dangling references |

New non-blocking finding this visit:

- F8 (revision narration in the stamp block). Quote: "Revision: revise of candidate 1, folding the answers in `docs/readiness/sandbox-users-d160/questions.md` ... Not a new candidate; no `n+1`." Standard: WHAT only, no revision narration (same class as visit-2 F4). Fix: delete the line; decision log items 13 and 14 already record the revision. Non-blocking; it can be folded in whichever candidate is kept.

Handover: **yes.** `/write-spec` would not have to guess a visitor-visible outcome of this job. Capabilities, observable requirements (R1 to R7), journeys (J1 to J5), negative paths (NP-1 to NP-3), seams, and open questions are all present and stated. Remaining items (F1 provenance, F8 wording) do not change a visitor outcome.

Recommend: one candidate, handover yes, so red-team it (below) and recommend `/write-prd` **n+1** with the list-filter rival shape. Do not recommend promote: a lone handover-yes candidate is not promoted, and the red-team has not been skipped. Do not revise n=1 for these findings before the rival is drafted; F8 can be folded at promote or revise.

Promote-time preconditions (for whichever candidate is later promoted): F1 cleared (attach the outline or confirm its citations) and OQ-2 confirmed by a person.

## red-team

Run against the revised candidate (revision b08a73f0).

1. **Why.** If this job did not exist, a sandbox user reads the whole `/items` list to find one item. Observed pain or assumed? Assumed. The brief states it ("cannot find a specific item without scrolling the whole list"); the inputs hold no usage data.
2. **Simplicity.** The smaller job is client-side filtering of the list the caller already fetches, with no server change. It is insufficient: the brief scopes the work to the `/items` service, and an API caller still receives the full list over the wire, so the scan the brief complains about remains.
3. **Tradeoff.** This shape costs discovery. Exact, case-sensitive matching returns an empty result for a partial name or the wrong case, which a user may read as "no such item." The gain is one matching rule, no ordering rule, and a small build.
4. **Assumption.** Assumption: sandbox users know the exact full item name, including its letter case. Evidence: None. The job says "knows the name," and no usage data supports it. R7 rests on this.
5. **Failure.** Easy to un-build. The lookup stores nothing (R5, NG-1) and changes no data, so removing it returns the service to today. Caveat: once callers depend on exact, case-sensitive returns, changing the rule becomes harder.
6. **Alternative path (for n+1).** Make name lookup an optional filter on the existing `/items` list, not a separate lookup. Omitting the filter returns today's full list unchanged (R6 holds by design); supplying a name returns its matches in list order. This reopens Q2, because an empty name would mean "no filter" rather than an empty result, so n+1 must decide that explicitly. It also leaves the matching rule (Q1) for n+1 to decide explicitly.

**Verdict: RIVAL.** Recommend `/write-prd` n+1 with the list-filter shape above. It is a different shape, not n=1 with more REQs.

## findings

No blocking findings.

- F1 (grounding, carried): outline citations cannot be verified; the outline is not attached. Clear before any promote.
- F8 (revision narration, new): see eval above. Non-blocking.
- F7 (product call, carried): the exact matching rule is confirmed by a person at promote (OQ-2).
