---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.6
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# Readiness report — INIT-MANDATE-006

## impact

Candidate 1 (`docs/prd/INIT-MANDATE-006/1.md`) is still the only candidate. It adds a name search to the `/items` service of `mandate-sandbox-svc`. The revise from visit 1 landed in `68cdcd8`, and `prd_lint.py` passes on it, but the candidate is **handover no**: three material FAILs (R6, R7b, R9) and three Critical findings (V3, V4, H1), plus one should-fix (V5). Q1–Q4 are answered. Q1 and Q4 are not yet folded in, and Q2 is only partly folded in. No candidate can be red-teamed or promoted until the revise lands.

## grounding

Not re-read this visit. No as-built code was mapped. The candidate names `mandate-sandbox-svc` and treats `/items` as the existing service (OQ-01 is closed by Q1).

## questions

| Q | Title | Answer | Blocks | Folded into candidate 1? |
|---|---|---|---|---|
| Q1 | Is /items live today? | A — live today; the PRD adds only the name search | yes | No: REQ-04 and CTR-01 still refer to the live list's shape and order without naming them (V3) |
| Q2 | Who reads the count, and where is it recorded? | A — counts stay in the running process; the operator reads them; no pm-notes | yes | Partly: operator is now an actor (R5 passes) and pm-notes is gone; "server-store" still contradicts D-08 (V4, H1); CTR-03 makes the operator a contract consumer (R6); nfr Privacy incomplete (R7b) |
| Q3 | What counts as the user finding the item? | B — a find is the user confirming on the search response that the match is the item wanted | yes | Yes: D-10, REQ-07 and REQ-08 carry the confirm; R15 passes |
| Q4 | Which success and kill thresholds apply? | A — keep the proposed 90% success and below 50% kill; A-02 and A-04 checked at release before the kill is trusted | yes | No: D-02 and D-03 still say "a proposed number, not the PM's own" (R9) |

All four blocking questions have answers, so the open-question gate is clear. No new question is raised this round. Q4 was the only ask-always decision still pending, and the owner has now made it. The remaining FAILs are folds of Q1–Q4 or wording fixes.

## eval

Candidate 1 is scored blind on its current text. `prd_lint.py` passes on it, so the lint adds no finding.

### R1–R15 and R7a, R7b

| ID | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | "No trigger is given in the brief and no date is set. If nothing ships, sandbox users keep scrolling the whole list." |
| R2 | yes | PASS | "REQ-01 \| CAP-01"; "REQ-04 \| CAP-02" |
| R3 | yes | PASS | "The response contains only items whose name contains the search text, ignoring letter case; no other item appears" (REQ-01) |
| R4 | yes | PASS | "n/a: the search answers in one call and has no waiting state" (CAP-01, waiting) |
| R5 | yes | PASS | "Operator: a role that reads the aggregate counts from the running /items process." |
| R6 | yes | FAIL | CTR-03 consumer: "operations reader of the running /items process (the operator role)". A person is named as the consumer; CTR-01's consumer "API caller acting for a sandbox user" is an API client and passes. |
| R7 | yes | PASS | "Performance: n/a: the brief sets no latency or volume target, and the list is held in memory." All eight areas present. |
| R7a | yes | PASS | "They are matched and never rendered, stored or echoed (D-07)." |
| R7b | yes | FAIL | nfr Privacy: "the counts carry no user identity and are aggregate; basis not-personal (D-08)". Basis is stated; destination, who can see and retention are in `data_flows` but not in Privacy, as R7b requires. |
| R8 | yes | PASS | "A-02 \| assumed \| At least 50% of name searches end in a confirmed find (D-10)". The kill rule binds only evidence `none`. |
| R9 | yes | FAIL | D-02: "medium: a proposed number, not the PM's own"; open-questions: "None." The threshold values are write-prd proposals, and the owner's Q4 answer is not yet in the PRD. |
| R10 | yes | PASS | "Adjacent surface: none touched in docs/prd/." |
| R11 | yes | PASS | REQ-01 text names no control, layout, storage, route or framework. |
| R12 | yes | PASS | "Other callers of /items: can run the same search and confirm" |
| R13 | no | PASS | "Sandbox user → mandate-sandbox-svc (/items) → name search and confirm (CTR-01, CTR-02), with in-process counts." |
| R14 | yes | PASS | "Find an item by name on /items" (CAP-01), with J-01 and J-03 defined |
| R15 | yes | PASS | "Counted: confirmed finds (a yes on a search response that names a matching item, D-10) out of all name searches (REQ-05, REQ-07)." The counted thing is the sandbox user's confirm; destination CTR-03 matches the operator read in nfr Observability. |

Material FAILs: R6, R7b, R9 (3).

### V1–V6

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | none | PASS | REQ-01: "The response contains only items whose name contains the search text, ignoring letter case; no other item appears" (requirement, not design). |
| V2 | none | PASS | "supersedes:" is empty in the front matter; "Adjacent surface: none touched in docs/prd/." No other live PRD exists. |
| V3 | critical | FAIL | REQ-04: "in the item shape and order the live /items list returns today; this change does not alter it"; CTR-01: "the matching items in the item shape of the live list (REQ-04)". The live list's shape and order are not named here, and the spec would have to guess them. Q1 requires this to be named. |
| V4 | critical | FAIL | data_flows: `"to": "server-store"` against D-08: "no notes or store", and constraints: "No new storage or persistence of any kind (brief)". success-measure says "Lands in: CTR-03" while the data flow goes to a store. |
| V5 | should-fix | FAIL | success-measure: "The window is shortened as the outline's condition allows, and this PRD says so." Also job: "Shapes considered (from the outline, …)" and decision sources citing "readiness". Walk-time papers are cited in prose. |
| V6 | none | N/A | absent: no red-team rival is named in this candidate. Red team is not run for a handover-no candidate. |

Critical: V3, V4 (2 here, plus H1 below).

### H1 (manifest honesty)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | FAIL | `data_flows` entry (`to` server-store) does not hold against D-08: "no notes or store", and against constraints: "No new storage or persistence of any kind (brief)". The counts are in-process counters, not a store. |

`input_checks` hold: `untrusted_input` is consistent with D-07. `adjacent` and `exposures` are empty and hold. `success.counted_by` "actor" holds against D-10.

### Other findings (not counted)

- None.

### Counts and handover

- Material FAILs: 3 (R6, R7b, R9).
- Critical: 3 (V3, V4, H1).
- Should-fix: 1 (V5).
- Lint: clean (`prd_lint.py` PASS).
- **Handover: no.**

### Comparison

One candidate: not applicable.

### Recommendation

`revise` — `/write-prd` revise of candidate 1 (n=1). Numbered reasons:

1. candidate 1 is handover no: material FAILs R6, R7b, R9 and Critical V3, V4, H1.
2. Q1 is answered but not folded: REQ-04 and CTR-01 still refer to the live list's item shape and order without naming them (V3).
3. Q2 is only partly folded: the operator is now an actor (R5 passes), but the flow to "server-store" contradicts D-08 and the no-storage constraint (V4, H1); CTR-03 makes the operator a contract consumer (R6); nfr Privacy does not state destination, visibility and retention (R7b).
4. Q4 is answered (A) but not folded: D-02 and D-03 still say "a proposed number, not the PM's own", and open-questions says none (R9).
5. No blocking question is open, so the next PM turn is `/write-prd` revise, not `answer-questions`.
6. Red team does not apply to candidate 1 (n=1): it runs only for a lone handover-yes candidate, and candidate 1 is handover no.

## manifest

```json
{
  "id": "INIT-MANDATE-006", "round": 1,
  "read": [
    "docs/prd/INIT-MANDATE-006/1.md",
    "docs/readiness/INIT-MANDATE-006/questions.md",
    "docs/readiness/INIT-MANDATE-006/report.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "No trigger is given in the brief and no date is set. If nothing ships, sandbox users keep scrolling the whole list."},
      "R2": {"verdict": "PASS", "material": true, "quote": "REQ-01 | CAP-01"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The response contains only items whose name contains the search text, ignoring letter case; no other item appears"},
      "R4": {"verdict": "PASS", "material": true, "quote": "n/a: the search answers in one call and has no waiting state"},
      "R5": {"verdict": "PASS", "material": true, "quote": "Operator: a role that reads the aggregate counts from the running /items process."},
      "R6": {"verdict": "FAIL", "material": true, "quote": "operations reader of the running /items process (the operator role)"},
      "R7": {"verdict": "PASS", "material": true, "quote": "Performance: n/a: the brief sets no latency or volume target, and the list is held in memory."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "They are matched and never rendered, stored or echoed (D-07)."},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "the counts carry no user identity and are aggregate; basis not-personal (D-08)"},
      "R8": {"verdict": "PASS", "material": true, "quote": "A-02 | assumed | At least 50% of name searches end in a confirmed find (D-10)"},
      "R9": {"verdict": "FAIL", "material": true, "quote": "medium: a proposed number, not the PM's own"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent surface: none touched in docs/prd/."},
      "R11": {"verdict": "PASS", "material": true, "quote": "The response contains only items whose name contains the search text, ignoring letter case; no other item appears"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Other callers of /items: can run the same search and confirm"},
      "R13": {"verdict": "PASS", "material": false, "quote": "Sandbox user → mandate-sandbox-svc (/items) → name search and confirm (CTR-01, CTR-02), with in-process counts."},
      "R14": {"verdict": "PASS", "material": true, "quote": "Find an item by name on /items"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: confirmed finds (a yes on a search response that names a matching item, D-10) out of all name searches (REQ-05, REQ-07)."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The response contains only items whose name contains the search text, ignoring letter case; no other item appears"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent surface: none touched in docs/prd/."},
      "V3": {"verdict": "FAIL", "severity": "critical", "quote": "in the item shape and order the live /items list returns today; this change does not alter it"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "no notes or store"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "The window is shortened as the outline's condition allows, and this PRD says so."},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no red-team rival is named in this candidate."},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "D-08: no notes or store"}
    },
    "adjacent_checks": [],
    "exposure_checks": [],
    "data_checks": [
      {"data": "aggregate counts: searches, searches with a match, confirmed finds; no user identity", "to": "server-store", "holds": false, "prose_id": "D-08", "quote": "no notes or store"}
    ],
    "input_checks": [
      {"input": "search text and the item name a confirm names, supplied by the caller", "holds": true, "prose_id": "D-07", "quote": "The search text and the item named in a confirm are untrusted input: matched only, never rendered, stored or echoed"}
    ],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: material FAILs R6, R7b, R9 and critical V3, V4, H1"},
    {"id": "2", "text": "candidate 1 does not fold Q1: REQ-04 and CTR-01 still leave the live list's shape and order undefined (V3)"},
    {"id": "3", "text": "candidate 1 only partly folds Q2: the flow to server-store contradicts D-08 (V4, H1), CTR-03 makes the operator a consumer (R6), and nfr Privacy is incomplete (R7b)"},
    {"id": "4", "text": "candidate 1 does not fold Q4: D-02 and D-03 still say a proposed number, not the PM's own (R9)"},
    {"id": "5", "text": "no blocking question is open for candidate 1, so the next PM turn is /write-prd revise"},
    {"id": "6", "text": "red team does not apply to candidate 1 (n=1): candidate 1 is handover no"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
