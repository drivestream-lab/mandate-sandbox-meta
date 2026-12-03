# Readiness report: sandbox-users-d160 (visit 2)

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

- Actor seam: any caller of the sandbox `/items` service (PRD actors section; question log Q7).
- Repo seam: the owning repo of `/items` is not named; recorded as unknown (PRD seams section; Q10). The meta repo is `mandate-sandbox-meta`.

Not as-built. No code was mapped.

## grounding

Inputs read in full, all as issue documents on this task:

- Brief: `in--brief` (revision af13f65e).
- Candidate n=1, revised: `in--docs--prd--sandbox-users-d160--1_md` (revision 9107e438).
- Round-1 question log: `in--docs--readiness--sandbox-users-d160--questions_md` (revision 31b50b49).
- Visit-1 report: `in--docs--readiness--sandbox-users-d160--report_md` (revision 3baa1bf5).

The workspace holds no files (it is not a git checkout), so no meta checkout was read. Grilling is not installed in this runtime: the runtime skills folder holds only `run-readiness`. The meta checkout's `.harness/skills/grilling` could not be checked from here, but the issue directs answers in the file, so that matches the round-1 procedure.

**F1 (carried from visit 1, still open).** The outline `docs/outline/sandbox-users-d160.md` is not among the inputs. The candidate cites it about a dozen times, for example: "Source: brief; outline `job`, not attached to this issue, see F1." Standard: each requirement traces to a source a reviewer can read. The requirement text is stated and the brief and answered questions support it, so this is not blocking for handover. It must be cleared before any promote.

## questions

Ten questions are in `docs--readiness--sandbox-users-d160--questions_md`, round 1. The log is at the cap of 10, so visit 2 adds no rows.

- Blocking: Q1 (matching rule) and Q2 (missing or empty name). Both answered: exact, case-sensitive full-name match; empty result, same as no match.
- Non-blocking: Q3 to Q10. All answered.
- Needs a person: none. Q1 is the largest product call. It is recorded for a person's confirmation at promote (candidate OQ-2), not as a blocker.

Round-2 check: every round-1 answer is folded into the candidate (mapping in the question log). No blocking question is open.

## eval

Per-n structure table (only n=1 exists):

| Section | Present | Gap |
|---|---|---|
| job | yes | none; outline citation unverified (F1) |
| actors | yes | none (Q7 folded) |
| intent | yes | none |
| non-goals | yes | NG-3, NG-4 cite the outline (F1) |
| requirements | yes | R7 decided; wording slip (F5); response envelope not stated (F6) |
| journeys | yes | none; J3 order folded (Q4) |
| negative paths | yes | NP-1 to NP-3 explicit; no gap that changes a visitor outcome |
| constraints | yes | none (C-4 folded, Q6) |
| seams | yes | owning repo unknown (non-blocking) |
| success measure | yes | functional; seven checks |
| open questions | yes | wording conflict (F2); OQ-2 flagged for promote confirmation (F7) |
| decision log | yes | item 9 refers to A-2, which no longer exists (F3) |

**Handover: yes.** `/write-spec` would not guess a visitor-visible outcome of this job:

- Matching is stated: R7 (exact, case-sensitive, full name). Visit 1's gap is closed.
- The missing-name case is stated: R3, NP-2, J5 (empty result, not an error). Visit 1's gap is closed.
- Shape, order, scope, and the shared-name case are stated: R1 to R4, NG-5.
- Negative paths are covered or explicitly not applicable: NP-1 to NP-3.
- Seams are recorded. Open questions are first-class (OQ-1 to OQ-9, F1).

The remaining items are provenance (F1), protocol (F6), and wording (F2 to F5). None changes a visitor outcome, so none is blocking.

**Recommend:** red-team the single candidate (below), then `/write-prd` **n+1** with the rival shape. Do not revise n=1 to fold findings before the rival is drafted. Do not recommend promote: the candidate is a lone handover-yes and the red-team has not been skipped.

## red-team

1. **Why.** If this job did not exist, a sandbox user reads the whole `/items` list to find one item. Observed pain or assumed? Assumed. The brief states it ("cannot find a specific item without scrolling the whole list"); the inputs hold no usage data.
2. **Simplicity.** The smaller job is client-side filtering of the list the caller already fetches, with no server change. It is insufficient: the brief scopes the work to the `/items` service, and an API caller still receives the full list over the wire, so the scan the brief complains about remains.
3. **Tradeoff.** This shape costs discovery. Exact, case-sensitive matching means a partial name or the wrong case returns an empty result, which a user may read as "no such item." The gain is one rule, no ordering rule, and a small build.
4. **Assumption.** Assumption: sandbox users know the exact full item name, including its letter case. Evidence: None. The job says "knows the name," and no usage data supports it. R7 rests on it.
5. **Failure.** Easy to un-build. The lookup stores nothing (R5, NG-1) and changes no data, so removing it returns the service to today. Caveat: once callers depend on exact, case-sensitive returns, changing the rule is harder.
6. **Alternative path (for n+1).** Make name lookup an optional filter on the existing `/items` list, not a separate lookup. Omitting the filter returns today's full list unchanged (R6 holds by design); supplying a name returns its matches in list order. This reopens Q2, because an empty name would mean "no filter" rather than an empty result, so n+1 must decide that explicitly. It also leaves the matching rule (Q1) open for n+1 to decide.

**Verdict: RIVAL.** Recommend `/write-prd` n+1 with the list-filter shape above. This is a different shape, not n=1 with more requirements.

## findings

No blocking findings. Non-blocking, for the PM to resolve in n+1 or in any n=1 that is kept:

- **F1 (grounding, carried).** Outline citations cannot be verified; the outline is not attached. Standard: each requirement traces to a source a reviewer can read. Clear before any promote.
- **F2 (open questions wording).** Quote: "No question that affects what a visitor sees is open for this candidate." Quote from OQ-2: "A person should confirm this at promote; this is the most consequential overturnable decision." These conflict. Standard: open questions are first-class and stated accurately. Fix: reword to "No blocking question is open; OQ-2 needs a person's confirmation at promote."
- **F3 (decision log).** Quote from item 9: "This replaces the previous assumption A-2." A-2 is not in the candidate. Standard: no references to removed items. Fix: delete the reference.
- **F4 (leftover section).** Quote: "## requirements check (R7 wording)" narrates the revision ("The 'until answered' wording ... is removed."). It is not a requirement. Standard: WHAT only, no revision narration. Fix: delete it; the decision log already records the change.
- **F5 (wording).** Quote from R7: "Partial matches and case-folded matches are not returns." Standard: observable, precise wording. Fix: "are not returned."
- **F6 (unstated response shape).** R1 says "the response contains that item"; R4 says "contains every one of them." The candidate does not state whether a single match uses the same response envelope as a multi-match result. Standard: assumed but never stated. This is protocol, so non-blocking under the skill. Fix: state that one match uses the same envelope as several, or leave it to the spec.
- **F7 (largest product call).** The brief says "search items by name" and "find what they need quickly"; R7 takes the narrower, exact reading. Handover does not depend on the choice, because R7 is stated. A person should confirm it at promote, as OQ-2 already says.
