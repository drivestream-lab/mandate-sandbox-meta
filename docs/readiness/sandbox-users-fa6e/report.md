# Run-readiness report: sandbox-users-fa6e

Scored: candidate 1, the only candidate (round 1).
Handover: **no**. Recommend: **revise n=1** (`/write-prd` revise, folding the answers in `docs--readiness--sandbox-users-fa6e--questions_md`). Do not draft n+1: the gaps are answers to fold, not a rival shape. Red team: not run, because it runs only after a handover yes.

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

## impact

Catalogue seams only. No service catalogue was supplied. Seams in candidate 1:
- Repo `mandate-sandbox-meta`, the meta repo that holds the initiative.
- Sandbox user to the `/items` service. Search is the one new capability on this seam.
- Unchanged: item create, change and delete (R7); who may call `/items` and what they may see (R8); any UI (NG6; the brief names none).

Not as-built. No code was mapped.

## grounding

- Read in full: `in--brief` and `in--docs--prd--sandbox-users-fa6e--1_md`.
- `in--docs--outline--sandbox-users-fa6e_md` is not on the issue. The contract drops the outline at write-prd, so its absence is expected and is not counted as a gap. The PRD still cites it (F6).
- No service catalogue. Sibling clones were not opened. No as-built claim is made.
- Grilling not installed. Per the issue, the PM persona answered all seven questions in one pass. No question card was created and no person was asked.

## questions

Seven questions, round 1, in the question log (cap 10).
- Blocking: Q1 literal match, Q2 blank term, Q3 result order, Q4 partial match. All answered. Open blocking questions: 0.
- Non-blocking: Q5 UI route, Q6 speed target, Q7 item count. All answered.
- No question needs a person: none is a business priority, legal or money call. Q4 is a product-shape call. It is answered and flagged as the highest-risk inference.

## eval

### Structure table, candidate 1

| Section | Status | Gap |
|---|---|---|
| Job | present | none |
| Intent | present, gap | "quickly" is untested (F5) |
| Actors | present | none |
| Capabilities C1, C2 | present | none |
| Requirements R1 to R8 | present, gaps | literal match not required (F1); blank term not stated (F2); order not stated (F3); "ignoring letter case" undefined for non-ASCII names (F7) |
| Journeys J1 to J4 | present | J2 rests on the unsourced partial match (F4) |
| Negative paths N1 to N4 | present, gap | N3 defers the blank term to Q4 (F2) |
| Seams | present | none |
| Constraints | present | none |
| Non-goals NG1 to NG6 | present | none |
| Open questions Q1 to Q5 | answered in the log; not yet in the PRD | fold in revise |
| Decisions and assumptions | present, gaps | A3 is an assumption that should be a requirement (F1); D2 source is inference (F4) |
| Success measure | present, gap | cites the outline (F6) |
| Stamp | present | none |

### Handover

**No.** Someone writing the spec from this PRD would still have to guess three visitor-visible outcomes:
1. Whether a term with special characters is literal. Only assumption A3 says so; no requirement does (F1).
2. What a blank term returns. N3 defers it to Q4 (F2).
3. The order of matched items. Q5 is open (F3).

Handover yes needs all three folded in.

### Recommend

Revise n=1. Fold the seven answers into the candidate (write-prd revise). This run does not edit the PRD.

## findings

Each finding quotes the PRD and names the standard it breaks. Severity: blocking means it stops handover.

**F1, blocking. Literal match is only an assumption.**
- Quote, A3: "A search term is matched as literal text, not as a pattern. Characters with special meaning carry no special meaning."
- Standard: every stated behaviour is an observable requirement. A3 is an assumption, and no R tests it. A reviewer cannot fail a build that uses pattern matching.
- Fold: add R9 from question Q1.

**F2, blocking. Blank term deferred.**
- Quote, N3: "No search term supplied: full list, as today (R4). An empty or blank term is open question Q4."
- Standard: negative paths must be covered or explicitly not applicable. A blank term is a visible outcome and is still open.
- Fold: state the Q2 rule in N3 and R4.

**F3, blocking. Result order open.**
- Quote, Q5: "In what order are matched items returned?" and "Two builders could otherwise return different orders."
- Standard: every requirement is observable. Order is visible.
- Fold: add R10 from question Q3.

**F4, non-blocking for handover; source weakness. Partial, case-insensitive match is inference.**
- Quote, D2: "Case-insensitive partial match; all matches returned (R2)." Source column: "Brief (inference)", confidence "Medium". The brief says "Let users search items by name ... find what they need quickly." It does not say "part".
- Standard: never invent a requirement. R2 must rest on its stated source.
- Fold: keep R2, cite question Q4, and label "part" as a PM decision from the brief's Job. Flag it for the brief author to confirm in the revise.

**F5, non-blocking. "Quickly" is not testable.**
- Quote, Intent: "so that they find what they need quickly." Quote, Intent note: ""Quickly" has no number or baseline in the brief (open question Q3)."
- Standard: observable and testable. No requirement tests speed.
- Fold: reword Intent to R5 (one request), or drop "quickly" (question Q6).

**F6, non-blocking. Outline citations point at a dropped document.**
- Quote, header: "Source: the brief (`in--brief`, written by a person) and the outline (`in--docs--outline--sandbox-users-fa6e_md`)." Quote, success measure: "Source: outline "Success measure", decisions D1 to D4 in the outline."
- Standard: "The PRD candidate carries what the outline decided." The outline is dropped at write-prd, so these citations point at text no reviewer can read.
- Fold: restate the four checks and the D1 to D4 content inside the PRD, and remove the outline references.

**F7, non-blocking. Letter-case rule for non-ASCII names undefined.**
- Quote, R2: "ignoring letter case."
- Standard: observable. This matters only if names can hold non-ASCII text.
- Fold: state the case rule in one line, or state that names are ASCII.

Notes, not findings:
- D4 (low confidence, "Run-readiness should grill this"): grilled here. Keep R3, an empty result and not an error. "Nothing found" is a normal answer, and an error would make a valid search look broken. Source: R3, N1. Confidence: medium.
- A3 ("Run-readiness should check"): checked; see F1.
- Outline absence: expected under the contract; not a gap.

## red-team

Not run. Handover is no. The red team runs only after a handover yes on one candidate.

## Fold list for write-prd revise (proposed; not applied by this run)

1. R9: a search term is matched as literal text; special characters match only themselves (Q1).
2. N3 and R4: an empty or whitespace-only term returns the full list. A non-blank term is matched as typed (Q2).
3. R10: matched items come back in the same relative order the full list returns today (Q3).
4. R2: cite the Q4 answer. Label "part" as a PM decision from the brief's Job.
5. Intent: drop "quickly" as an untested claim, or reword it to R5 (Q6).
6. Remove outline references. Restate the success checks and D1 to D4 in the PRD (F6).
7. Constraints: no result cap and no paging (Q7). Service only (Q5; NG6 already holds).
8. R2: state the case rule for non-ASCII names if they can occur (F7).
