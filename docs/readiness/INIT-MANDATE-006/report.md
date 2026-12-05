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

Candidate 1 (`docs/prd/INIT-MANDATE-006/1.md`) is still the only candidate. It adds a name search to the `/items` service of `mandate-sandbox-svc`. The revise in `da861cc` folds Q3 and Q4 and most of Q2, and `prd_lint.py` passes on it. The candidate is **handover no**: two material FAILs (R6, R7b) and two Critical findings (V3, V4), plus one should-fix (V5). Q1 is not folded: REQ-04 and CTR-01 still refer to the live list's shape and order without naming them. The revise also moved CTR-03's consumer to a "system" read that contradicts the operator named everywhere else (V4). No candidate can be red-teamed or promoted until the revise lands.

## grounding

Not re-read this visit. No as-built code was mapped. The candidate names `mandate-sandbox-svc` and treats `/items` as the existing service (D-09, closed by Q1).

## questions

| Q | Title | Answer | Blocks | Folded into candidate 1? |
|---|---|---|---|---|
| Q1 | Is /items live today? | A — live today; the PRD adds only the name search | yes | Partly: D-09 records it, but REQ-04 and CTR-01 still do not name the live list's shape and order (V3) |
| Q2 | Who reads the count, and where is it recorded? | A — counts stay in the running process; the operator reads them; no pm-notes | yes | Partly: D-08 and the operator actor are in; `data_flows` is still empty (R7b); CTR-03 makes the read a system consumer (R6, V4) |
| Q3 | What counts as the user finding the item? | B — a find is the user confirming on the search response that the match is the item wanted | yes | Yes: D-10, REQ-07 and REQ-08 carry the confirm; R15 passes |
| Q4 | Which success and kill thresholds apply? | A — keep the proposed 90% success and below 50% kill; A-02 and A-04 checked at release | yes | Yes: D-11 records it; R9 passes |

All four blocking questions have answers, so the open-question gate is clear. No new question is raised this round: each remaining finding is covered by Q1 or Q2, or is a wording fix. The fold for Q1 needs the live list's shape and order. If `write-prd` cannot source those from the running service in its scope, that becomes a new blocking question in the next round.

## eval

Candidate 1 is scored blind on its current text.

### R1–R15 and R7a, R7b

| ID | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | "No trigger is given and no date is set. If nothing ships, sandbox users keep scrolling the whole list." |
| R2 | yes | PASS | "REQ-01 \| CAP-01"; "REQ-04 \| CAP-02" |
| R3 | yes | PASS | "The response contains only items whose name contains the search text, ignoring letter case; no other item appears" (REQ-01, unit) |
| R4 | yes | PASS | "n/a: the search answers in one call and has no waiting state" (CAP-01, waiting) |
| R5 | yes | PASS | "Operator: a role that reads the aggregate counts from the running /items process." |
| R6 | yes | FAIL | CTR-03 consumer: "monitoring read of the running process (a system consumer; no person's account is the consumer)". The actors list names the same read as "Operator: a role that reads the aggregate counts from the running /items process." A person's read is not a contract (R6); it is a data flow. |
| R7 | yes | PASS | "Performance: n/a: the brief sets no latency or volume target, and the list is held in memory." All eight areas present. |
| R7a | yes | PASS | "They are matched and never rendered, stored or echoed (D-07)." |
| R7b | yes | FAIL | nfr Privacy: "The operator sees them by reading the running process." REQ-10 names the operator as reader, and nfr Privacy states the destination, visibility, retention and basis. But the manifest declares `"data_flows": []`, so the flow to the operator is not declared (R7b requires it in `data_flows` too). Q2 asked for this flow to name the operator as reader. |
| R8 | yes | PASS | "At least 50% of name searches end in a confirmed find (D-10)." (A-02). The kill rule binds only evidence `none`; A-02 is `assumed`. |
| R9 | yes | PASS | D-02 and D-03 now read "the number is the PM's choice" and D-11 records Q4 (A). OQ-01 carries owner, blocking, required-by and default: "OQ-01 \| What item shape and order does the live /items list return today? … \| PM \| no \| spec \| …" |
| R10 | yes | PASS | "Adjacent surface: none touched in docs/prd/." |
| R11 | yes | PASS | "The response contains only items whose name contains the search text, ignoring letter case; no other item appears" (REQ-01 names no control, layout, storage, route or framework). |
| R12 | yes | PASS | "Other callers of /items: can run the same search and confirm" |
| R13 | no | PASS | "Sandbox user → mandate-sandbox-svc (/items) → name search and confirm (CTR-01, CTR-02), with in-process counts." |
| R14 | yes | PASS | "CAP-01 \| Find an item by name on /items \| J-01, J-03"; J-01 to J-04 defined |
| R15 | yes | PASS | "Counted: confirmed finds (a yes on a search response that names a matching item, D-10) out of all name searches (REQ-05, REQ-07)." Destination: "Lands in: CTR-03, the aggregate read of the running process (D-08)." The identity of that reader conflicts with the contract; V4 covers it. |

Material FAILs: R6, R7b (2).

### V1–V6

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | none | PASS | "The response contains only items whose name contains the search text, ignoring letter case; no other item appears" (REQ-01: a requirement, not a design). |
| V2 | none | PASS | "supersedes:" is empty in the front matter; "Adjacent surface: none touched in docs/prd/." No other live PRD exists in `docs/prd/`. |
| V3 | critical | FAIL | REQ-04: "in the same item shape and order the live /items list returns today; this change does not alter either (shape and order: OQ-01)". CTR-01: "result is the matching items in the item shape of the live list (REQ-04)". J-02: "The service returns the full list, as before." The shape and order are not named in this PRD, and the spec would have to read them. Q1 requires this to be named. |
| V4 | critical | FAIL | CTR-03 consumer: "monitoring read of the running process (a system consumer; no person's account is the consumer)". nfr Observability: "read by the operator from the running process (D-08)". Actors: "Operator: a role that reads the aggregate counts from the running /items process." The contract names a system reader; the other two sections name the operator. |
| V5 | should-fix | FAIL | Decision sources and Challenge evidence cite walk-time papers: "outline, \"Which shape finds an item by name?\" (PM answered A)" (D-01); "readiness, \"Who reads the count, and where is the reading recorded?\" (PM answered A)" (D-08); "Outline, \"Which shape finds an item by name?\"" (C3). |
| V6 | none | N/A | absent: no red-team rival is named in this candidate. Red team is not run for a handover-no candidate. |

Critical: V3, V4 (2).

### H1 (manifest honesty)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | none | PASS | `untrusted_input` "search text and the item name a confirm names, supplied by the caller" holds against nfr Security: "They are matched and never rendered, stored or echoed (D-07)." `adjacent` and `exposures` are empty and hold. `success.counted_by` "actor" holds: the counted find is the sandbox user's confirm (REQ-07, D-10). `data_flows` is empty and no entry is judged here; the undeclared operator flow is R7b. |

### Other findings (not counted)

- R8: A-02 and A-04 name a decision (D-03, D-10) under "Dependent" rather than a REQ. The same shape passed R8 in earlier rounds, so it is not counted. Name REQ-05 and REQ-07 when folding Q3.
- A-03: the window length is process uptime, evidence `none`, with `kills_shape: false`. R8 does not bind. It is for the release check, not this round.

### Counts and handover

- Material FAILs: 2 (R6, R7b).
- Critical: 2 (V3, V4).
- Should-fix: 1 (V5).
- Lint: clean (`prd_lint.py` PASS).
- **Handover: no.**

### Comparison

One candidate: not applicable.

### Recommendation

`revise` — `/write-prd` revise of candidate 1 (n=1). Numbered reasons:

1. candidate 1 is handover no: material FAILs R6, R7b and Critical V3, V4.
2. Q1 is answered but not folded: REQ-04 and CTR-01 still refer to the live list's item shape and order without naming them, and OQ-01 defers them to spec (V3). Name them from the running service's current response; if that is outside `write-prd`'s scope, it becomes a blocking question in the next round.
3. Q2 is not fully folded: the operator read is in nfr Privacy and the actors, but `data_flows` is empty (R7b). CTR-03 makes the same read a system consumer, which contradicts the operator named in the actors and nfr Observability (R6, V4). Declare the operator flow in `data_flows` and drop CTR-03 as a contract, since a person's read is not one.
4. V5 should-fix: decision sources and the Challenge evidence cite the outline and readiness papers. Keep the source in the manifest `decisions` only.
5. No blocking question is open and each of Q1 to Q4 has a decision row (D-08 to D-11), so the next PM turn is `/write-prd` revise, not `answer-questions`.
6. Red team does not apply to candidate 1 (n=1): candidate 1 is handover no.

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
      "R1": {"verdict": "PASS", "material": true, "quote": "No trigger is given and no date is set. If nothing ships, sandbox users keep scrolling the whole list."},
      "R2": {"verdict": "PASS", "material": true, "quote": "REQ-01 | CAP-01"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The response contains only items whose name contains the search text, ignoring letter case; no other item appears"},
      "R4": {"verdict": "PASS", "material": true, "quote": "n/a: the search answers in one call and has no waiting state"},
      "R5": {"verdict": "PASS", "material": true, "quote": "Operator: a role that reads the aggregate counts from the running /items process."},
      "R6": {"verdict": "FAIL", "material": true, "quote": "monitoring read of the running process (a system consumer; no person's account is the consumer)"},
      "R7": {"verdict": "PASS", "material": true, "quote": "Performance: n/a: the brief sets no latency or volume target, and the list is held in memory."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "They are matched and never rendered, stored or echoed (D-07)."},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "\"data_flows\": [] while nfr Privacy: The operator sees them by reading the running process."},
      "R8": {"verdict": "PASS", "material": true, "quote": "At least 50% of name searches end in a confirmed find (D-10)."},
      "R9": {"verdict": "PASS", "material": true, "quote": "OQ-01 | What item shape and order does the live /items list return today?"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent surface: none touched in docs/prd/."},
      "R11": {"verdict": "PASS", "material": true, "quote": "The response contains only items whose name contains the search text, ignoring letter case; no other item appears"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Other callers of /items: can run the same search and confirm"},
      "R13": {"verdict": "PASS", "material": false, "quote": "Sandbox user → mandate-sandbox-svc (/items) → name search and confirm (CTR-01, CTR-02), with in-process counts."},
      "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 | Find an item by name on /items | J-01, J-03"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: confirmed finds (a yes on a search response that names a matching item, D-10) out of all name searches (REQ-05, REQ-07)."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The response contains only items whose name contains the search text, ignoring letter case; no other item appears"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent surface: none touched in docs/prd/."},
      "V3": {"verdict": "FAIL", "severity": "critical", "quote": "in the same item shape and order the live /items list returns today; this change does not alter either (shape and order: OQ-01)"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "monitoring read of the running process (a system consumer; no person's account is the consumer)"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline, \"Which shape finds an item by name?\" (PM answered A)"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no red-team rival is named in this candidate."},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "They are matched and never rendered, stored or echoed (D-07)."}
    },
    "adjacent_checks": [],
    "exposure_checks": [],
    "data_checks": [],
    "input_checks": [
      {"input": "search text and the item name a confirm names, supplied by the caller", "holds": true, "prose_id": "D-07", "quote": "They are matched and never rendered, stored or echoed (D-07)."}
    ],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: material FAILs R6, R7b and critical V3, V4"},
    {"id": "2", "text": "candidate 1 does not fold Q1: REQ-04 and CTR-01 still leave the live list's shape and order unnamed (V3)"},
    {"id": "3", "text": "candidate 1 only partly folds Q2: data_flows is empty (R7b) and CTR-03 makes the same operator read a system consumer, which contradicts the actors and nfr Observability (R6, V4)"},
    {"id": "4", "text": "candidate 1 cites walk-time papers in decision sources and the Challenge evidence (V5, should-fix)"},
    {"id": "5", "text": "no blocking question is open for candidate 1 and each of Q1 to Q4 has a decision row (D-08 to D-11), so the next PM turn is /write-prd revise"},
    {"id": "6", "text": "red team does not apply to candidate 1 (n=1): candidate 1 is handover no"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
