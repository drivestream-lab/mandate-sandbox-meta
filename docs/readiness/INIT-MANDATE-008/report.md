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

# Readiness — INIT-MANDATE-008, round 2

## impact

One candidate (1). `prd_lint.py` passes. Handover is **yes**: zero material FAILs, zero Critical. Round 1's R15 FAIL and H1 Critical are fixed (success is now an actor outcome landing in pm-notes), and Q1 to Q3 are folded in as D-05, D-06 and D-07. The PM skipped the red team (Q4) and chose to promote candidate 1 (Q5).

## grounding

Catalogue seams only: `mandate-sandbox-svc` (python-backend) holds the new operations; testers and developers are the callers. No other service takes part.

## questions

Five questions, all answered A (Mandate policy, the skill's own recommendation); see `questions.md`.

- Q1 — duplicate names allowed (D-05); blocking, answered, folded in.
- Q2 — blank search returns every item (D-06); non-blocking, answered, folded in.
- Q3 — success is an actor outcome recorded in pm-notes (D-07); non-blocking, answered, folded in.
- Q4 — red team skipped; non-blocking, answered.
- Q5 — promote candidate 1; non-blocking, answered.

Non-blocking points noted, not asked: ties in created time are ordered by add order; no cap on items in memory; "on a laptop" names no machine (REQ-09, spike A-01).

## eval

### Candidate 1

R1 to R15, R7a, R7b: all PASS (R15 now FAIL-free: "Counted by: the tester or developer (the actor), who does it"). V1, V3, V4, V5 PASS; V2 and V6 N/A (no live PRDs; no rival, red team skipped). H1 PASS: manifest `success.counted_by` is actor and `lands_in` is pm-notes, as the prose says. Quotes are in the manifest below.

Material FAILs: 0. Critical: 0. Lint: clean. Handover: **yes**.

Comparison: one candidate, no comparison.

Recommendation: **promote** candidate 1.

1. candidate 1 is handover yes: R1-R15, V1-V6 and H1 PASS or N/A, prd_lint clean.
2. candidate 1 carries Q1, Q2 and Q3 as decisions D-05, D-06 and D-07 with source_stage readiness.
3. candidate 1 is the only candidate and the PM skipped the red team through Q4.

## red-team

Skipped by the PM through Q4 (answer A). No rival is drafted.

## manifest

```json
{
  "id": "INIT-MANDATE-008",
  "round": 2,
  "read": [
    "docs/prd/INIT-MANDATE-008/1.md",
    "docs/readiness/INIT-MANDATE-008/questions.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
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
          "verdict": "PASS",
          "quote": "success-measure: Outcome for the actor: within 30 days of release, at least one tester or developer adds an item and finds it by part of its name. Counted by: the tester or developer (the actor), who does it"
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
          "quote": "Red team skipped by the PM through Q4; no rival exists"
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "manifest success.counted_by = actor, lands_in = pm-notes vs prose success-measure \"Lands in: pm-notes; no new data flow\" and nfr Observability \"the PM notes the success count by hand (D-07)\""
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
  "red_team": {
    "verdict": "SKIP"
  },
  "recommend": {
    "action": "promote",
    "n": 1,
    "reasons": [
      {
        "id": "1",
        "text": "candidate 1 is handover yes: R1-R15, V1-V6 and H1 PASS or N/A, prd_lint clean (R15 now counts an actor action, H1 agrees with success-measure)"
      },
      {
        "id": "2",
        "text": "candidate 1 carries Q1, Q2 and Q3 as decisions D-05, D-06 and D-07 with source_stage readiness"
      },
      {
        "id": "3",
        "text": "candidate 1 is the only candidate and the PM skipped the red team through Q4"
      }
    ]
  },
  "promote_decision": {
    "q": "Q5",
    "chosen_n": 1,
    "why": "Mandate's policy: the skill's own recommendation (A); the delivery-authority policy answers every question with it",
    "answers": []
  },
  "red_team_skip": {
    "q": "Q4",
    "why": "Skip the rival; promote candidate 1. Pros: fastest; shared list matches the brief; nothing personal held. Cons: no comparison; shared-visibility cost unchallenged."
  },
  "handoff": {
    "stage": "run-readiness",
    "outcome": "pass",
    "next": "write-prd"
  }
}
```
