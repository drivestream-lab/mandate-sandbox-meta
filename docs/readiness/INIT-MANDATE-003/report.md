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

The brief: sandbox users can list items through `/items` but cannot find a specific item without scrolling the whole list; let them search items by name, inside the existing in-memory `/items` service, with no new storage. Only candidate 1 exists (`docs/prd/INIT-MANDATE-003/1.md`, revised by write-prd visit 3). Its job is "Find a specific item by its name without reading the whole list."

Handover for candidate 1 is **no**. It has 2 material FAILs and 1 Critical finding. Its lint passes, so the failures come from the blind scoring below, not from the validator. Round 1 had 7 material FAILs and 2 Critical; round 2 had 3 material FAILs and 2 Critical. Cleared since round 2: R7b, V3 and V4. Still open from round 2: R6, R15 and H1 (H1 is now the single Critical).

## grounding

Catalogue seams only; this is not an as-built map.

- Who might care: sandbox users (the senders of the list request); the platform owner of request logs (open fact OQ-02).
- `mandate-sandbox-svc` owns the `/items` list in the catalogue, with status `planned` (`config/service-catalog-drivestream-lab.yaml`, entry `mandate-sandbox-svc`).

## questions

No new question this round. The log `docs/readiness/INIT-MANDATE-003/questions.md` holds Q1–Q3, all `blocks: true`, all answered `A`, and `questions_lint.py` passes. Each open finding below is a defect in the text that write-prd can clear, except R15, whose override is a person's decision at the readiness gate (Q1).

Fold check (round 3 requires each earlier answer to be in the PRD):

| Q | Answer | Folded into 1.md? |
|---|---|---|
| Q1 | A: keep the test-based measure; R15 stands; any override is a person's decision | Partly. D-04 and the prose "Counted by" are there, but manifest `success.counted_by` still says "actor" (H1) |
| Q2 | A: declare the search-text flow, privacy line open until the platform owner confirms | Yes. `data_flows` and `untrusted_input` declare the flow; nfr Privacy marks visibility and retention open (OQ-02); V4 now holds |
| Q3 | A: name a check and its owner before the gate | Yes. A-02 confirm-by is PM at the prd-gate with a named check (D-07) |

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-003/1.md`

Lint: `prd_lint.py` PASS.

**R1–R15 (delivery bar)**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "Harm if nothing ships: sandbox users keep scrolling the full list to find an item." |
| R2 | PASS | yes | "\| REQ-05 \| CAP-02 \|" |
| R3 | PASS | yes | "The matches come back in the response to that one request; no second request is needed" |
| R4 | PASS | yes | "CAP-02 failures are unchanged from today (REQ-05 covers the list path)." |
| R5 | PASS | yes | "**Sandbox user** (acts): sends the list request, with or without a name text." and "Who else can see the result: no one new." |
| R6 | FAIL | yes | "HTTP clients of `GET /items` (no catalogued consumer service)". The consumer is a set of callers that includes the sandbox user, a person, and names no service. The "no new boundary" alternative is not stated |
| R7 | PASS | yes | "Operations: n/a. This PRD adds no new service, job or configuration." All eight areas specified or N/A with why |
| R7a | PASS | yes | "The name text is untrusted input. This change matches it against stored names and does not render or store it (handling: not-rendered, D-05)." |
| R7b | PASS | yes | "The flow's basis is `legitimate-interest`, provisional: a legal basis is a person's decision and is not confirmed here (D-05)." The flow is declared in `data_flows` with where it goes; visibility and retention are open per OQ-02, as the owner accepted in Q2 |
| R8 | PASS | yes | "PM, at the prd-gate: sandbox user evidence on how the list is used to find an item, or a spike on the current list (D-07)" |
| R9 | PASS | yes | "Do the platform's request logs record the name text, and with what visibility and retention?" (OQ-02, owner, blocking, required by, default all set) |
| R10 | PASS | yes | "Adjacent surfaces: the platform's request logs. This PRD changes no platform logging." |
| R11 | PASS | yes | "Every item whose name contains the text is returned, ignoring letter case" |
| R12 | PASS | yes | "Platform operators, through request logs" — a non-brief actor, with its negative surface in the exposure |
| R13 | PASS | no | "owns the `/items` list, the name-text match and the in-memory store (CTR-01)"; catalogue entry `mandate-sandbox-svc`, `status: planned` |
| R14 | PASS | yes | "\| CAP-01 \| Find an item by part of its name \| J-01 \|" |
| R15 | FAIL | yes | "Counted by: the sandbox user's lookup, run as a PR test run that stands in for the user." and "every seeded item (100%) returned in one request (D-02)". An acceptance test, and the counted thing is a test run, not an action of the actor. Q1 answer A keeps it; the override is a person's decision at the readiness gate |

**V1–V6 (consistency)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "Every item whose name contains the text is returned, ignoring letter case" |
| V2 | PASS | none | "`docs/prd/` holds no live PRD" |
| V3 | PASS | none | "the platform's request logs may record the name text. Visibility and retention are open (OQ-02, D-06)." The weak modal is bounded by OQ-02 in the same cell. "As today" in REQ-05 refers to the existing list endpoint, which the brief names |
| V4 | PASS | none | nfr Security: "This change does not render or store it" is about this change; the platform's logs are declared in `data_flows` and nfr Privacy leaves them open (OQ-02). Operations and constraints both leave whether `mandate-sandbox-svc` hosts `/items` open (A-03) |
| V5 | FAIL | should-fix | walk-time citations remain in the decisions table Source cells: "readiness, success measure: test run or user outcome (owner kept the test run)" (D-04); "readiness, search text in platform request logs" (D-05, D-06); "readiness, kill assumption A-02: confirm before the gate or at release" (D-07); "outline, question \"Which shape answers 'find an item by name'\"" (D-01); and in the challenge table "asked (outline ...)" and "asked (readiness ...)" |
| V6 | N/A | none | absent: no rival in this file |

**H1 (manifest honesty)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | Manifest `success.counted_by` is "actor"; prose says "Counted by: the sandbox user's lookup, run as a PR test run that stands in for the user." The manifest's own `counted` says "the lookup is performed by a test run", so the manifest names the actor as the counter where the test run is the counter |

Item checks (H1, per declared item):

- `exposures` "the name text, visible to platform operators through request logs" (D-06): holds, quote "Platform operators, through request logs (see the request)" (actors).
- `data_flows` "the name text, sent in the list request" to `log` (D-05): holds, quote "The flow's basis is `legitimate-interest`, provisional" (nfr Privacy); visibility "open (OQ-02)" matches the prose.
- `untrusted_input` "the name text, sent in the list request" (D-05): holds, quote "does not render or store it (handling: not-rendered, D-05)".
- `adjacent`: none declared; the platform request logs are a non-goal surface (R10).
- Other declared fields: `success.counted_by` does not hold (above). `assumptions` A-01 and A-02 match the prose (A-02 "assumed: the brief states it"). `negative_paths` cite REQs that cover each category.

**Counts**

- Material FAILs: 2 (R6, R15).
- Critical: 1 (H1).
- Should-fix: 1 (V5).
- Lint: PASS.
- Handover: **no**.

**Comparison**

| n | Handover | Material FAILs | Critical | Lint | R15 |
|---|---|---|---|---|---|
| 1 (round 3) | no | 2 (R6, R15) | 1 (H1) | PASS | FAIL; override is a person's decision (Q1) |

Round 2 for reference: 3 material FAILs (R6, R7b, R15) and 2 Critical (V4, H1). Round 1: 7 material FAILs and 2 Critical.

### Recommendation

`revise` the latest candidate, `n=1`. Reasons, numbered:

1. Candidate 1 is handover **no**: 2 material FAILs (R6, R15) and 1 Critical (H1). Lint passes, so the judgement is the cause.
2. H1 (Critical): manifest `success.counted_by` is "actor" where the prose says the count is a PR test run that stands in for the user. The revise sets the manifest to the test run that stands in for the sandbox user. H1 has been open since round 1.
3. R6: CTR-01's consumer is "HTTP clients of `GET /items`", a set that includes the sandbox user (a person) and names no service. The revise either names a consuming service, or records "no new boundary" with its why: this change adds an optional parameter to an existing endpoint and its callers are unchanged. R6 has been open since round 1.
4. R15 stays FAIL under the Q1 answer. Its override is a person's decision at the readiness gate, not a revise fix. The revise keeps the measure; do not change it.
5. V5 (should-fix): replace each walk-time citation (outline, readiness, bare `Q`) in the decisions Source cells and the challenge table with the decision's own words.

Stop-and-escalate check: blocking findings R6, H1 and R15 are still open after three rounds. This round routes to `revise` because R6 and H1 are text defects the candidate can clear. If round 4 still has R6, H1 or R15 open, escalate to a person: R15's override needs a person's card, and the R6 and H1 defects need the write-prd owner to explain why they did not clear.

## red-team

Not run. Candidate 1 is handover **no**, so no rival is named. The red team runs only for a lone handover-yes candidate.

## manifest

```json
{
  "id": "INIT-MANDATE-003", "round": 3,
  "read": [
    "docs/prd/INIT-MANDATE-003/1.md",
    "docs/readiness/INIT-MANDATE-003/questions.md",
    "docs/readiness/INIT-MANDATE-003/report.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "Harm if nothing ships: sandbox users keep scrolling the full list to find an item."},
      "R2": {"verdict": "PASS", "material": true, "quote": "| REQ-05 | CAP-02 |"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The matches come back in the response to that one request; no second request is needed"},
      "R4": {"verdict": "PASS", "material": true, "quote": "CAP-02 failures are unchanged from today (REQ-05 covers the list path)."},
      "R5": {"verdict": "PASS", "material": true, "quote": "Sandbox user (acts): sends the list request, with or without a name text."},
      "R6": {"verdict": "FAIL", "material": true, "quote": "HTTP clients of `GET /items` (no catalogued consumer service)"},
      "R7": {"verdict": "PASS", "material": true, "quote": "Operations: n/a. This PRD adds no new service, job or configuration."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "does not render or store it (handling: not-rendered, D-05)"},
      "R7b": {"verdict": "PASS", "material": true, "quote": "The flow's basis is legitimate-interest, provisional: a legal basis is a person's decision and is not confirmed here (D-05)."},
      "R8": {"verdict": "PASS", "material": true, "quote": "PM, at the prd-gate: sandbox user evidence on how the list is used to find an item, or a spike on the current list (D-07)"},
      "R9": {"verdict": "PASS", "material": true, "quote": "Do the platform's request logs record the name text, and with what visibility and retention?"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent surfaces: the platform's request logs. This PRD changes no platform logging."},
      "R11": {"verdict": "PASS", "material": true, "quote": "Every item whose name contains the text is returned, ignoring letter case"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Platform operators, through request logs"},
      "R13": {"verdict": "PASS", "material": false, "quote": "owns the /items list, the name-text match and the in-memory store (CTR-01)"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-01 | Find an item by part of its name | J-01 |"},
      "R15": {"verdict": "FAIL", "material": true, "quote": "Counted by: the sandbox user's lookup, run as a PR test run that stands in for the user."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "Every item whose name contains the text is returned, ignoring letter case"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "docs/prd/ holds no live PRD"},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "may record the name text. Visibility and retention are open (OQ-02, D-06)."},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "This change does not render or store it (Security); platform request logs left open by OQ-02 (Privacy); A-03 leaves hosting of /items open (Constraints, Operations)"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "readiness, success measure: test run or user outcome (owner kept the test run) (D-04); readiness, search text in platform request logs (D-05, D-06); outline, question Which shape answers find an item by name (D-01)"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no rival in this file"},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "success.counted_by actor vs D-04 prose: Counted by: the sandbox user's lookup, run as a PR test run that stands in for the user."}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "the name text, visible to platform operators through request logs", "holds": true, "prose_id": "D-06", "quote": "Platform operators, through request logs (see the request)"}
    ],
    "data_checks": [
      {"data": "the name text, sent in the list request", "to": "log", "holds": true, "prose_id": "D-05", "quote": "The flow's basis is legitimate-interest, provisional (nfr Privacy)"}
    ],
    "input_checks": [
      {"input": "the name text, sent in the list request", "holds": true, "prose_id": "D-05", "quote": "does not render or store it (handling: not-rendered, D-05)"}
    ],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: 2 material FAILs (R6, R15) and 1 Critical (H1)"},
    {"id": "2", "text": "H1: manifest success.counted_by actor contradicts the prose Counted by: the sandbox user's lookup, run as a PR test run that stands in for the user"},
    {"id": "3", "text": "R6: CTR-01 consumer is HTTP clients of GET /items, which includes a person and names no service; name the consuming service or record no new boundary with why"},
    {"id": "4", "text": "R15 stays FAIL under the Q1 answer; its override is a person's decision at the readiness gate"},
    {"id": "5", "text": "V5 (should-fix): replace walk-time citations in the decisions Source cells and the challenge table with the decision's own words"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
