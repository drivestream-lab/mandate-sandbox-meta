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

The brief: sandbox users can list items through `/items` but cannot find a specific item without scrolling the whole list; let them search items by name, inside the existing in-memory `/items` service, with no new storage. Only candidate 1 exists (`docs/prd/INIT-MANDATE-003/1.md`, revised by write-prd visit 2). Its job is "Find a specific item by its name without reading the whole list."

Handover for candidate 1 is **no**. It has 3 material FAILs and 2 Critical findings. Its lint passes, so the failures come from the blind scoring below, not from the validator. Round 1 had 7 material FAILs; 4 are cleared.

## grounding

Catalogue seams only; this is not an as-built map.

- Who might care: sandbox users (the senders of the list request); the platform owner of request logs (open fact OQ-02).
- `mandate-sandbox-svc` owns the `/items` list in the catalogue, with status `planned` (`config/service-catalog-drivestream-lab.yaml`, entry `mandate-sandbox-svc`).

## questions

No new question this round. The log `docs/readiness/INIT-MANDATE-003/questions.md` holds Q1–Q3, all `blocks: true`, all answered `A`, and `questions_lint.py` passes.

Fold check (round 2 requires each earlier answer to be in the PRD):

| Q | Answer | Folded into 1.md? |
|---|---|---|
| Q1 | A: keep the test-based measure; R15 stands; any override is a person's decision | Partly. D-04 and "Counted by: a test run" are there, but manifest `counted_by` still says "actor" (H1) |
| Q2 | A: declare the search-text flow, privacy line open until the platform owner confirms | Partly. `data_flows` and `untrusted_input` are added, but nfr Security still says the change "does not ... store or forward it" (V4), and the basis is asserted only in the manifest (R7b, H1) |
| Q3 | A: name a check and its owner before the gate | Yes. A-02 confirm-by is PM at the prd-gate, with a named check (D-07); A-03 lists its dependent REQs (R8 PASS) |

The findings below follow from those answers. None needs a new owner decision, so no question is written this round.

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
| R5 | PASS | yes | "**Platform operators, through request logs** (see the request): the platform's request logs may record the name text." Omitted actor now listed |
| R6 | FAIL | yes | "sandbox client (any caller of `GET /items`; no catalogued service)". The consumer is "any caller"; the actors section makes the sender the sandbox user: "**Sandbox user** (acts): sends the list request". A person is not a contract |
| R7 | PASS | yes | "**Security:** the name text is matched against stored item names." and "**Operations:** n/a. This PRD adds no new service, job or configuration." All eight areas specified or N/A with why |
| R7a | PASS | yes | "The name text is untrusted input. This change matches it against stored names and does not render, store or forward it (handling: not-rendered, D-05)." |
| R7b | FAIL | yes | "The basis for the flow is provisional" (nfr Privacy names no basis). Manifest `data_flows`: `"basis": "legitimate-interest"`, which appears in no prose. Retention "not yet known" is the owner's Q2 answer and is accepted |
| R8 | PASS | yes | "A-01 … \| CI test run on the PR, at the prd-gate \| open"; "A-02 … PM, at the prd-gate: sandbox user evidence on how the list is used to find an item, or a spike on the current list (D-07)" |
| R9 | PASS | yes | "OQ-02 \| Do the platform's request logs record the name text … \| platform owner \| no \| spec" |
| R10 | PASS | yes | "Adjacent surfaces: the platform's request logs. This PRD changes no platform logging." |
| R11 | PASS | yes | "Every item whose name contains the text is returned, ignoring letter case" |
| R12 | PASS | yes | "**Platform operators, through request logs** (see the request)" — a non-brief actor, with its negative surface in the adjacent line |
| R13 | PASS | no | "`mandate-sandbox-svc`:** owns the `/items` list" — catalogue entry `mandate-sandbox-svc`, `status: planned` |
| R14 | PASS | yes | "\| CAP-01 \| Find an item by part of its name \| J-01 \|" |
| R15 | FAIL | yes | "Counted by: a test run that performs that lookup." and "every seeded item (100%) returned in one request (D-02)". An acceptance test, and the counted thing is the product's output, not an action of the actor. Q1 answer A keeps it; the override is a person's decision at the readiness gate |

**V1–V6 (consistency)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "Every item whose name contains the text is returned, ignoring letter case" |
| V2 | PASS | none | "`docs/prd/` holds no live PRD" |
| V3 | FAIL | should-fix | "Platform request logs may record it (D-05)." — an unbounded weak modal in the closing paragraph of the untrusted-input note; the cell does not cite the open OQ-02 |
| V4 | FAIL | critical | nfr Security: "This change does not render, store or forward it." versus `data_flows` `"to": "log"` and nfr Privacy: "platform request logs may record it (D-05)". Also constraints: "The `/items` service lives in `mandate-sandbox-svc`" versus A-03 "none: a checkable fact, not yet checked", and nfr Operations "This PRD adds no new service" versus A-03 default "spec must first create the service" |
| V5 | FAIL | should-fix | Walk-time citations: "outline question \"What numbers make the find-by-name shape succeed or fail\", option B" (non-goals); "readiness, question \"Success measure: test run or user outcome\"" (D-04); manifest `"source_stage": "readiness", "q": "Q1"` |
| V6 | N/A | none | absent: no rival in this file |

**H1 (manifest honesty)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | Manifest `success.counted_by` is "actor"; prose says "Counted by: a test run that performs that lookup." Manifest `data_flows` basis `"legitimate-interest"` is not in prose, which says "The basis for the flow is provisional, and the privacy line stays open" |

Item checks (H1, per declared item):

- `exposures` "the name text, visible to platform operators through request logs" (D-06): holds, quote "Platform operators, through request logs" (actors).
- `data_flows` "the name text, sent in the list request" to `log` (D-05): does not hold on basis (see R7b and H1).
- `untrusted_input` "the name text, sent in the list request" (D-05): holds on handling "not-rendered"; the storage contradiction with nfr Security is scored under V4.
- `adjacent`: none declared; the platform request logs are a non-goal surface (R10).

**Counts**

- Material FAILs: 3 (R6, R7b, R15).
- Critical: 2 (V4, H1).
- Should-fix: 2 (V3, V5).
- Lint: PASS.
- Handover: **no**.

**Comparison**

| n | Handover | Material FAILs | Critical | Lint | R15 |
|---|---|---|---|---|---|
| 1 (round 2) | no | 3 (R6, R7b, R15) | 2 (V4, H1) | PASS | FAIL; override is a person's decision (Q1) |

Round 1 for reference: 7 material FAILs (R5, R6, R7a, R7b, R8, R10, R15) and 2 Critical (V4, H1). Cleared this round: R5, R7a, R8, R10.

### Recommendation

`revise` the latest candidate, `n=1`. Reasons, numbered:

1. Candidate 1 is handover **no**: 3 material FAILs (R6, R7b, R15) and 2 Critical (V4, H1). Lint passes, so the judgement is the cause.
2. V4 (Critical): nfr Security says the change "does not render, store or forward" the name text, but `data_flows` sends it to a log (D-05), and constraints state the service "lives in" `mandate-sandbox-svc` while A-03 leaves that unchecked and Operations says "adds no new service". The revise states each fact once and makes the sections agree.
3. H1 (Critical): manifest `counted_by` says "actor" where the prose says "Counted by: a test run"; the revise sets the manifest to the test run.
4. R7b and H1: the manifest basis `"legitimate-interest"` appears in no prose. The revise removes it, or keeps the basis open under OQ-02 as the Q2 answer does. A legal basis is not asserted without a person's decision.
5. R6: CTR-01's consumer is "any caller", which includes the sandbox user (a person). The revise names the consuming client, or records "no new boundary" with its why.
6. R15 stays FAIL under the Q1 answer. Its override is a person's decision at the readiness gate, not this step's.
7. V3 and V5 (should-fix): the "may record it" line gets its OQ-02 bound, and walk-time citations ("outline question", "readiness, question", bare `Q1`) are replaced with the decision's own words.

## red-team

Not run. Candidate 1 is handover **no**, so no rival is named. The red team runs only for a lone handover-yes candidate.

## manifest

```json
{
  "id": "INIT-MANDATE-003", "round": 2,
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
      "R5": {"verdict": "PASS", "material": true, "quote": "Platform operators, through request logs (see the request)"},
      "R6": {"verdict": "FAIL", "material": true, "quote": "sandbox client (any caller of GET /items; no catalogued service)"},
      "R7": {"verdict": "PASS", "material": true, "quote": "Operations: n/a. This PRD adds no new service, job or configuration."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "does not render, store or forward it (handling: not-rendered, D-05)"},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "The basis for the flow is provisional; manifest data_flows basis legitimate-interest"},
      "R8": {"verdict": "PASS", "material": true, "quote": "A-02 confirm by PM, at the prd-gate: sandbox user evidence ... or a spike on the current list (D-07)"},
      "R9": {"verdict": "PASS", "material": true, "quote": "OQ-02 | ... | platform owner | no | spec"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent surfaces: the platform's request logs. This PRD changes no platform logging."},
      "R11": {"verdict": "PASS", "material": true, "quote": "Every item whose name contains the text is returned, ignoring letter case"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Platform operators, through request logs (see the request)"},
      "R13": {"verdict": "PASS", "material": false, "quote": "mandate-sandbox-svc: owns the /items list; catalogue status: planned"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-01 | Find an item by part of its name | J-01 |"},
      "R15": {"verdict": "FAIL", "material": true, "quote": "Counted by: a test run that performs that lookup."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "Every item whose name contains the text is returned, ignoring letter case"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "docs/prd/ holds no live PRD"},
      "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "Platform request logs may record it (D-05)."},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "This change does not render, store or forward it. versus data_flows to: log and platform request logs may record it (D-05); The /items service lives in mandate-sandbox-svc vs A-03 none: a checkable fact, not yet checked; This PRD adds no new service vs A-03 default spec must first create the service"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline question \"What numbers make the find-by-name shape succeed or fail\", option B; readiness, question \"Success measure: test run or user outcome\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent"},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "success.counted_by actor vs D-04 prose: Counted by: a test run that performs that lookup.; data_flows basis legitimate-interest vs D-05 and OQ-02 prose: The basis for the flow is provisional"}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "the name text, visible to platform operators through request logs", "holds": true, "prose_id": "D-06", "quote": "Platform operators, through request logs (see the request)"}
    ],
    "data_checks": [
      {"data": "the name text, sent in the list request", "to": "log", "holds": false, "prose_id": "D-05", "quote": "basis legitimate-interest is not in prose; nfr Privacy: The basis for the flow is provisional"}
    ],
    "input_checks": [
      {"input": "the name text, sent in the list request", "holds": true, "prose_id": "D-05", "quote": "does not render, store or forward it (handling: not-rendered, D-05)"}
    ],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: 3 material FAILs (R6, R7b, R15) and 2 Critical (V4, H1)"},
    {"id": "2", "text": "V4: nfr Security does not store or forward the name text, but data_flows sends it to log (D-05); constraints state the service lives in mandate-sandbox-svc while A-03 leaves it unchecked"},
    {"id": "3", "text": "H1: manifest success.counted_by actor contradicts the prose Counted by: a test run"},
    {"id": "4", "text": "R7b and H1: manifest basis legitimate-interest appears in no prose; remove it or keep the basis open under OQ-02"},
    {"id": "5", "text": "R6: CTR-01 consumer is any caller, including the sandbox user; name the consuming client or record no new boundary with why"},
    {"id": "6", "text": "R15 stays FAIL under the Q1 answer; its override is a person's decision at the readiness gate"},
    {"id": "7", "text": "V3 and V5 (should-fix): bound the may record line with OQ-02 and replace walk-time citations with the decision's own words"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
