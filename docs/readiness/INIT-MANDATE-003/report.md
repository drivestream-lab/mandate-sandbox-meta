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

# Readiness report — INIT-MANDATE-003

## impact

The brief: sandbox users can list items through `/items` but cannot find a specific item without scrolling the whole list; let them search items by name, inside the existing in-memory `/items` service, with no new storage. Only candidate 1 exists (`docs/prd/INIT-MANDATE-003/1.md`). Its job is "Find a specific item by its name without reading the whole list."

Handover for candidate 1 is **no**. It has 7 material FAILs and 2 Critical findings. Its lint passes, so the failures come from the blind scoring below, not from the validator.

## grounding

Catalogue seams only; this is not an as-built map.

- Who might care: sandbox users (the consumers of the list request); the platform owner of request logs (open fact OQ-02).
- `mandate-sandbox-svc` owns the `/items` list in the catalogue, with status `planned` (`config/service-catalog-drivestream-lab.yaml`). The candidate's A-03 raises the same point.

## questions

All three questions were answered `A` by the owner (product-manager teammate, relayed by the Delivery Coordinator). None of the answers is folded into candidate 1 yet, so the next step is `revise`.

| Q | Question | Answer | Folded into 1.md? |
|---|---|---|---|
| Q1 | Success measure: test run or user outcome (R15, H1) | A: keep the test-based measure; the R15 finding stands and its override is a person's decision | No. R15 and H1 stay FAIL |
| Q2 | Search text in platform request logs (R7a, R7b) | A: declare the flow in `data_flows` and `untrusted_input`; privacy line open until the platform owner confirms | No |
| Q3 | Kill assumption A-02: confirm before the gate or at release (R8) | A: name a check and its owner before the PRD gate; move A-02's confirm-by to the gate | No |

Log: `docs/readiness/INIT-MANDATE-003/questions.md`. All three rows are `blocks: true` and answered. `questions_lint.py` passes.

Q3 note: R8's explicit trigger covers a kill assumption with evidence `none`. A-02's evidence is `assumed`, so Q3 applies the same rule by analogy. The owner decided on that basis; the revise follows the answer. R8 still FAILS on its own terms because A-03 names no dependent REQ (row R8).

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-003/1.md`

Lint: `prd_lint.py` PASS.

**R1–R15 (delivery bar)**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | Why-now: "Harm if nothing ships: sandbox users keep scrolling the full list to find an item." Shapes considered are listed under job. |
| R2 | PASS | yes | Every REQ cites a CAP: "REQ-05 \| CAP-02" and "REQ-01 \| CAP-01". |
| R3 | PASS | yes | REQ-03: "The matches come back in the response to that one request; no second request is needed" (evidence: unit). |
| R4 | PASS | yes | "CAP-02 failures are unchanged from today (REQ-05 covers the list path)."; waiting: "n/a: one synchronous request; no waiting state". |
| R5 | FAIL | yes | "Who else can see the result: no one new." The platform request logs can see the name text, and OQ-02 leaves whether they record it open: "Do the platform's request logs record query text?". The omitted actor is the same fact as R7b. |
| R6 | FAIL | yes | CTR-01: "mandate-sandbox-svc \| sandbox user". The consumer is a person; R6 says a person is not a contract. |
| R7 | PASS | yes | All eight areas specified or n/a with why: "Operations: n/a. No new service, job or configuration." (the conflict with A-03 is recorded under V4). |
| R7a | FAIL | yes | "The name text is untrusted input. It is not rendered, stored or forwarded, so no handling is declared for it." Yet OQ-02 leaves log recording open, and `untrusted_input` is `[]`. |
| R7b | FAIL | yes | CTR-01 carries the name text in the request: "list items, with an optional name text". Undeclared: `"data_flows": []`; nfr Privacy: "Platform request logs are not changed by this PRD (OQ-02)." |
| R8 | FAIL | yes | The assumptions table has no dependent-REQ column. A-03 names no REQ: "The in-memory `/items` service exists in `mandate-sandbox-svc`". A-02 names none either: "all REQs depend on it". |
| R9 | PASS | yes | OQ-01 carries owner, blocking, required-by and default: "the same as a list request without a name text (all items)". |
| R10 | FAIL | yes | "Adjacent surfaces: none." The platform request logs are an adjacent surface the non-goals omit, while OQ-02 names them. |
| R11 | PASS | yes | REQ-01: "Every item whose name contains the text is returned, ignoring letter case". No control, layout, storage or route in REQ text. |
| R12 | PASS | yes | REQ-04: "The result is an empty list, not an error". Not in the brief. |
| R13 | PASS | no | "The `/items` service lives in `mandate-sandbox-svc`"; catalogue entry `mandate-sandbox-svc`, status planned. |
| R14 | PASS | yes | "CAP-01 \| Find an item by part of its name \| J-01"; J-01 and J-02 are defined in the journeys table. |
| R15 | FAIL | yes | "every seeded item (100%) returned in one request" is an acceptance-test threshold. "The count is a test run of that lookup." The counted thing is not an action of the sandbox user. Q1 answer A keeps this; the override is a person's. |

**V1–V6 (consistency)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01: "Every item whose name contains the text is returned, ignoring letter case". |
| V2 | PASS | none | "`docs/prd/` holds no live PRD"; `supersedes` is empty; no other in-flight candidate. |
| V3 | PASS | none | "same as" appears twice, both with the referent defined in the same cell: "the same as a list request without a name text (all items)". |
| V4 | FAIL | critical | Success-measure: "Counted by actor: each seeded item, looked up by a partial, case-insensitive part of its name." versus nfr Observability: "the search is counted only by the CI test run (D-02)". Also nfr Security "It is never rendered, stored or forwarded." versus OQ-02 open, and nfr Operations "No new service" versus constraints "the catalogue lists as planned (A-03)". |
| V5 | FAIL | should-fix | Bare or walk-time citations: "as the owner answered Q2" (success-measure); "outline, Q1" (D-01); "outline, Q2 (option B rejected)" (D-03); "Q2 option B" (non-goals). |
| V6 | N/A | none | absent: no rival in this file. Red team did not run (see § red-team). |

**H1 (manifest honesty)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | Manifest `success.counted_by` is "actor"; prose (D-02 and success-measure) says "The count is a test run of that lookup." Manifest `untrusted_input` is `[]`; prose CTR-01 carries the name text in the list request ("list items, with an optional name text"), and the nfr note says "The name text is untrusted input." Manifest `data_flows` is `[]` while the prose leaves platform log recording open (nfr Privacy, OQ-02). `adjacent`, `exposures` and `data_flows` declare no entries to judge; the omissions are scored under R7b and R10. |

**Counts**

- Material FAILs: 7 (R5, R6, R7a, R7b, R8, R10, R15).
- Critical: 2 (V4, H1).
- Should-fix: 1 (V5).
- Lint: PASS.
- Handover: **no**.

**Comparison**

| n | Handover | Material FAILs | Critical | Lint | R15 |
|---|---|---|---|---|---|
| 1 | no | 7 | 2 | PASS | FAIL; override is a person's decision (Q1) |

### Recommendation

`revise` the latest candidate, `n=1`. Reasons, numbered:

1. Candidate 1 is handover **no**: 7 material FAILs (R5, R6, R7a, R7b, R8, R10, R15) and 2 Critical (V4, H1). Lint passes, so the judgement is the cause.
2. Q1, Q2 and Q3 are each answered `A` by the owner and not yet in candidate 1. The revise must fold them: the search-text flow declared in `data_flows` and `untrusted_input`, with the privacy line open (Q2, R7a, R7b); a named A-02 check, its owner and the gate in the assumptions table (Q3, R8); the test-based measure kept, with R15 and H1 left open for a person (Q1).
3. R6 fails because the consumer in CTR-01 is "sandbox user", a person. The revise names the consuming service, or records "no new boundary" with its why. No question is needed.
4. A-03 names no dependent REQ (R8), and V4 conflicts on whether the service exists ("No new service" against "planned"). The revise states the service's status once and names the REQs A-03 supports.
5. No answer waives R15. Under Q1 answer A its override is a person's decision, to be taken at the readiness gate, not by this skill.

## red-team

Not run. The latest candidate is handover **no**, so no rival is named. The red team runs only for a lone handover-yes candidate.

## manifest

```json
{
  "id": "INIT-MANDATE-003",
  "round": 1,
  "read": [
    "docs/prd/INIT-MANDATE-003/1.md",
    "docs/readiness/INIT-MANDATE-003/questions.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "Harm if nothing ships: sandbox users keep scrolling the full list to find an item."},
      "R2": {"verdict": "PASS", "material": true, "quote": "REQ-05 | CAP-02"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The matches come back in the response to that one request; no second request is needed"},
      "R4": {"verdict": "PASS", "material": true, "quote": "CAP-02 failures are unchanged from today (REQ-05 covers the list path)."},
      "R5": {"verdict": "FAIL", "material": true, "quote": "Who else can see the result: no one new."},
      "R6": {"verdict": "FAIL", "material": true, "quote": "mandate-sandbox-svc | sandbox user"},
      "R7": {"verdict": "PASS", "material": true, "quote": "Operations: n/a. No new service, job or configuration."},
      "R7a": {"verdict": "FAIL", "material": true, "quote": "The name text is untrusted input. It is not rendered, stored or forwarded, so no handling is declared for it."},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "list items, with an optional name text"},
      "R8": {"verdict": "FAIL", "material": true, "quote": "The in-memory /items service exists in mandate-sandbox-svc"},
      "R9": {"verdict": "PASS", "material": true, "quote": "the same as a list request without a name text (all items)"},
      "R10": {"verdict": "FAIL", "material": true, "quote": "Adjacent surfaces: none."},
      "R11": {"verdict": "PASS", "material": true, "quote": "Every item whose name contains the text is returned, ignoring letter case"},
      "R12": {"verdict": "PASS", "material": true, "quote": "The result is an empty list, not an error"},
      "R13": {"verdict": "PASS", "material": false, "quote": "The /items service lives in mandate-sandbox-svc"},
      "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 | Find an item by part of its name | J-01"},
      "R15": {"verdict": "FAIL", "material": true, "quote": "The count is a test run of that lookup."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "Every item whose name contains the text is returned, ignoring letter case"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "docs/prd/ holds no live PRD"},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "the same as a list request without a name text (all items)"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "Counted by actor: each seeded item, looked up by a partial, case-insensitive part of its name. / the search is counted only by the CI test run (D-02)"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline, Q2 (option B rejected)"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent"},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "success.counted_by actor vs D-02 and success-measure: The count is a test run of that lookup. untrusted_input [] vs CTR-01 (the name text rides in the list request, 'list items, with an optional name text') and the nfr note: 'The name text is untrusted input.'"}
    },
    "adjacent_checks": [],
    "exposure_checks": [],
    "data_checks": [],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: 7 material FAILs (R5, R6, R7a, R7b, R8, R10, R15) and 2 Critical (V4, H1)"},
    {"id": "2", "text": "candidate 1: answers Q1, Q2 and Q3 are all A and not yet folded in; the revise declares the search-text flow (R7a, R7b), names the A-02 check before the gate (R8), and keeps the test-based measure with R15 open"},
    {"id": "3", "text": "R6: CTR-01 consumer is the sandbox user, a person; the revise names the consuming service or records no new boundary with why"},
    {"id": "4", "text": "R8 and V4: A-03 names no dependent REQ, and the service status conflicts between nfr Operations and A-03"},
    {"id": "5", "text": "R15 is not waived by any answer; under Q1 answer A its override is a person's decision at the readiness gate"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
