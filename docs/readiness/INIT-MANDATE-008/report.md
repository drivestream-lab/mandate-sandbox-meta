---
id: INIT-MANDATE-008
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.6
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-sonnet-5-5
---

# Readiness — INIT-MANDATE-008, round 1

## impact

One candidate (1). `prd_lint.py` passes. Handover is **no**: one material FAIL (R15) and one Critical (H1). Both are fixed by Q3 answered A, and a revise folds in Q1 to Q3.

## grounding

Catalogue seams only: `mandate-sandbox-svc` (python-backend) is the one service that holds the new operations; testers and developers are the callers. No other service takes part.

## questions

Three questions, all answered A (Mandate policy, the skill's own recommendation); see `questions.md`.

- Q1 — duplicate names allowed (D-05 stands); blocks, answered.
- Q2 — blank search returns every item (D-06 stands); non-blocking, answered.
- Q3 — success is an actor outcome within 30 days recorded in pm-notes; the build test stays the kill; non-blocking, answered.

Non-blocking points noted, not asked: ties in created time are ordered by add order; no cap on the number of items in memory; "on a laptop" names no machine (REQ-09, spike A-01).

## eval

### Candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | Shapes considered (outline question "Which shape does the job?"): Add + list + search: chosen. |
| R2 | PASS | CAP-01 | Add an item with a name and an optional description | J-01; REQ-01 | CAP-01 |
| R3 | PASS | REQ-06: The service returns exactly the items whose name contains that text, ignoring case, oldest first | live |
| R4 | PASS | Not applicable, each with why: Waiting: n/a, every call is answered at once from memory; REQ-09 bounds the slowest search. |
| R5 | PASS | Every other caller of the service: can also see and search all items, because the store is shared and unauthenticated. |
| R6 | PASS | CTR-01 | `mandate-sandbox-svc` | tester-developer (callers of the service; no other repo consumes it) |
| R7 | PASS | nfr: Security: specified. Privacy: specified. Reliability: specified. Observability: n/a, a sandbox service |
| R7a | PASS | Item name and description (supplied by a caller, stored in memory, returned in lists and searches): validated for length |
| R7b | PASS | Item name and description go from the tester to the service's in-memory store. Who can see it: every caller of the service. Kept until the service restarts. |
| R8 | PASS | A-01 | A plain scan of 1,000 in-memory items answers a search in under 200 ms | none | REQ-09 | principal-engineer, at spike | open |
| R9 | PASS | open-questions: None. The two points the brief leaves open, duplicate names and blank search text, are decided in D-05 and D-06 |
| R10 | PASS | non-goals: Editing or deleting items: the brief leaves them out; a mistaken item stays until restart. |
| R11 | PASS | REQ-01: The service answers with the new item: an id the service gave, the name, the description |
| R12 | PASS | J-02: 3. After a restart, lists again and sees an empty list. |
| R13 | PASS | seams: Tester / developer -> `mandate-sandbox-svc` -> owns the item list, the three operations and the service's tests. |
| R14 | PASS | CAP-02 | List all items, oldest first | J-01, J-02 |
| R15 | FAIL | success-measure: Counted by: the tester (the actor); pass or fail of that test. Threshold: the test passes; kill if it fails or search over 1,000 items takes 200 ms or more. |
| V1 | PASS | REQ-02: The service refuses with a message that says which field is wrong and why |
| V2 | N/A | Adjacent PRDs: none. There are no live PRDs in `docs/prd/`, so no line is changed. |
| V3 | PASS | REQ-09: The answer arrives in under 200 ms on a laptop (bounded; no unexplained vague word) |
| V4 | PASS | nfr Operations: No new service, database or setting (brief); contracts: Boundary: inside one repo |
| V5 | PASS | D-05 and D-06 cited in REQ-03 and REQ-08 and both defined in decisions |
| V6 | N/A | No rival exists yet; red-team not run for a handover-no candidate |
| H1 | FAIL | manifest success.lands_in = "pm-notes" vs prose success-measure "Lands in: the service's own test results" and nfr Observability "the test results are the only record (D-04)" |

Material FAILs: 1 (R15). Critical: 1 (H1). Lint: clean. Handover: **no**.

Comparison: one candidate, no comparison.

Recommendation: **revise** candidate 1 with `/write-prd` revise.

1. candidate 1 is handover no: R15 FAILs (material), the counted thing is a pass or fail of the service's own test, not an action of the actor.
2. candidate 1 H1 is a critical FAIL: manifest `success.lands_in` is `pm-notes`, the prose lands in the service's test results (D-04).
3. Q1, Q2 and Q3 are answered A and are not yet decisions in candidate 1 with `source_stage: readiness`: add them to `decisions` (D-05, D-06 re-sourced, success measure from Q3).

A red team is not run: it applies only to a handover-yes candidate.

## manifest

```json
{
  "id": "INIT-MANDATE-008",
  "round": 1,
  "read": [
    "docs/prd/INIT-MANDATE-008/1.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "Shapes considered (outline question \"Which shape does the job?\"): Add + list + search: chosen."
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01 | Add an item with a name and an optional description | J-01; REQ-01 | CAP-01"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-06: The service returns exactly the items whose name contains that text, ignoring case, oldest first | live"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "Not applicable, each with why: Waiting: n/a, every call is answered at once from memory; REQ-09 bounds the slowest search."
        },
        "R5": {
          "verdict": "PASS",
          "quote": "Every other caller of the service: can also see and search all items, because the store is shared and unauthenticated."
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 | `mandate-sandbox-svc` | tester-developer (callers of the service; no other repo consumes it)"
        },
        "R7": {
          "verdict": "PASS",
          "material": true,
          "quote": "nfr: Security: specified. Privacy: specified. Reliability: specified. Observability: n/a, a sandbox service"
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "Item name and description (supplied by a caller, stored in memory, returned in lists and searches): validated for length"
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "Item name and description go from the tester to the service's in-memory store. Who can see it: every caller of the service. Kept until the service restarts."
        },
        "R8": {
          "verdict": "PASS",
          "quote": "A-01 | A plain scan of 1,000 in-memory items answers a search in under 200 ms | none | REQ-09 | principal-engineer, at spike | open"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "open-questions: None. The two points the brief leaves open, duplicate names and blank search text, are decided in D-05 and D-06"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: Editing or deleting items: the brief leaves them out; a mistaken item stays until restart."
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01: The service answers with the new item: an id the service gave, the name, the description"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "J-02: 3. After a restart, lists again and sees an empty list."
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: Tester / developer -> `mandate-sandbox-svc` -> owns the item list, the three operations and the service's tests."
        },
        "R14": {
          "verdict": "PASS",
          "quote": "CAP-02 | List all items, oldest first | J-01, J-02"
        },
        "R15": {
          "verdict": "FAIL",
          "quote": "success-measure: Counted by: the tester (the actor); pass or fail of that test. Threshold: the test passes; kill if it fails or search over 1,000 items takes 200 ms or more."
        },
        "V1": {
          "verdict": "PASS",
          "quote": "REQ-02: The service refuses with a message that says which field is wrong and why",
          "severity": "none"
        },
        "V2": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "Adjacent PRDs: none. There are no live PRDs in `docs/prd/`, so no line is changed."
        },
        "V3": {
          "verdict": "PASS",
          "quote": "REQ-09: The answer arrives in under 200 ms on a laptop (bounded; no unexplained vague word)",
          "severity": "none"
        },
        "V4": {
          "verdict": "PASS",
          "quote": "nfr Operations: No new service, database or setting (brief); contracts: Boundary: inside one repo",
          "severity": "none"
        },
        "V5": {
          "verdict": "PASS",
          "quote": "D-05 and D-06 cited in REQ-03 and REQ-08 and both defined in decisions",
          "severity": "none"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "No rival exists yet; red-team not run for a handover-no candidate"
        },
        "H1": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "manifest success.lands_in = \"pm-notes\" vs prose success-measure \"Lands in: the service's own test results\" and nfr Observability \"the test results are the only record (D-04)\""
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "every item's name and description",
          "holds": true,
          "prose_id": "D-02",
          "quote": "Every other caller of the service: can also see and search all items ... accepted (D-02)"
        }
      ],
      "data_checks": [
        {
          "data": "item name and description",
          "to": "server-store",
          "holds": true,
          "prose_id": "D-03",
          "quote": "Item name and description go from the tester to the service's in-memory store. Who can see it: every caller of the service. Kept until the service restarts."
        }
      ],
      "input_checks": [
        {
          "input": "item name and description",
          "holds": true,
          "prose_id": "REQ-02",
          "quote": "a name over 100 characters, or a description over 500 characters ... nothing is stored"
        },
        {
          "input": "search text",
          "holds": true,
          "prose_id": "REQ-08",
          "quote": "blank text (nothing or only spaces) ... returns every item"
        }
      ],
      "pending_decisions": []
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {
        "id": "1",
        "text": "candidate 1 is handover no: R15 FAILs (material), the counted thing is a pass or fail of the service's own test, not an action of the actor (success-measure)"
      },
      {
        "id": "2",
        "text": "candidate 1 H1 is a critical FAIL: manifest success.lands_in is pm-notes but the prose lands in the service's test results (D-04)"
      },
      {
        "id": "3",
        "text": "Q1, Q2 and Q3 are answered A (D-05 and D-06 stand; Q3 success measure) and are not yet decisions in candidate 1 with source_stage readiness"
      }
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {
    "stage": "run-readiness",
    "outcome": "findings",
    "next": "write-prd"
  }
}
```
