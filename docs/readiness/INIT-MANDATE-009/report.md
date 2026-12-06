---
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

# Readiness — INIT-MANDATE-009 (round 1)

## impact

One candidate (1: post, list, find by tag). Lint clean. One material FAIL (R8), no Critical.

## grounding

Catalogue seam only: `mandate-sandbox-svc` owns the notes; no other service is affected.

## questions

Q1 (non-blocking, answered A): A-01 is not shape-killing; confirm at the walk-through. Not yet folded into candidate 1. See `questions.md`.

## eval

### Candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "A tester jots a short finding during a session and finds it again later, without scrolling through everything." |
| R2 | PASS | CAP-01..03 each trace to REQ-01..09, each REQ cites a CAP |
| R3 | PASS | REQ-02: "The post is refused with a message naming which rule failed. No note is kept." Evidence: unit |
| R4 | PASS | negative-paths: "waiting is N/A (the store is the service's own memory; no step makes a tester wait)"; REQ-02, REQ-03, REQ-05, REQ-07, REQ-08 |
| R5 | PASS | actors: "Every other tester who can reach the service: sees every note"; facilitator counted |
| R6 | PASS | contracts: "No new boundary. One repo (`mandate-sandbox-svc`)" |
| R7 | PASS | nfr: all eight areas specified or "N/A" with why (Performance: "A practice service with a handful of testers") |
| R7a | PASS | nfr Untrusted input: "handling is validated (length, count and form) (REQ-02, D-05)" |
| R7b | PASS | nfr Data flow: "Visible to every tester who can reach the service. Kept until restart. Basis: not-personal" |
| R8 | FAIL | A-01 "Confirm by: PM, release", evidence "assumed", manifest "kills_shape": true, "stage": "release" — kill assumption with no evidence confirmed after the gate (kill-assumption-after-gate). Fix is Q1 (answered A) |
| R9 | PASS | OQ-01, OQ-02 each with owner, blocking, required-by, default |
| R10 | PASS | non-goals: "Adjacent lines: none. `docs/prd/` holds no live PRD" |
| R11 | PASS | REQ-01: "The note is kept. The reply gives its id, text, tags and the time it was posted." no route or storage named |
| R12 | PASS | actors: "Walk-through facilitator"; REQ-09 no logs; REQ-03 repeat post — none in the brief |
| R13 | PASS | seams: "Tester → `mandate-sandbox-svc` → owns the notes in memory" |
| R14 | PASS | CAP-03 Journeys "J-01, J-03"; J-01..J-03 defined |
| R15 | PASS | success-measure: "Counted: testers who post at least one tagged note and find it again by its tag in one try"; Window "the next sandbox walk-through"; lands in pm-notes |

| ID | Verdict | Quote |
|---|---|---|
| V1 | PASS | REQ-06: "Only the notes carrying that tag appear, newest first" is a requirement, not a design |
| V2 | PASS | non-goals: "`docs/prd/` holds no live PRD"; manifest "adjacent": [] |
| V3 | PASS | no weak modal or vague word unbounded in REQ-01..09; "at least one" in REQ-06 is bounded by the cell |
| V4 | PASS | success-measure "No new data flow in the service" agrees with nfr Data flow and manifest data_flows |
| V5 | PASS | every cited CAP/REQ/J/D/OQ/A id exists; decisions Source column cites the outline stage as provenance only |
| V6 | N/A | no red team run: candidate 1 is handover no, so no rival is named this round |
| H1 | PASS | success.counted_by actor = REQ-01/REQ-06 count what the tester posts and finds; exposure, data flow, input all hold |

Material FAILs: 1 (R8). Critical: 0. Lint: clean. Handover: **no**.

Handover is no only because of R8, which the answered Q1 settles once folded in. The rest of the candidate is ready: every REQ is observable, negative paths are covered, and the success measure counts tester actions.

### Recommendation

`revise` — `/write-prd` revise candidate 1:
1. Candidate 1 fails R8: A-01 is a kill assumption with evidence assumed and confirm-by release.
2. Q1 is answered A and is not yet a decision in candidate 1 (A-01 still kills_shape true): set kills_shape false, confirm by the PM at the next walk-through, and record the decision with source_stage readiness, q Q1.

No red team this round: it runs only for a handover-yes candidate.

## manifest

```json
{
 "id": "INIT-MANDATE-009",
 "round": 1,
 "read": [
  "docs/prd/INIT-MANDATE-009/1.md",
  "config/service-catalog-drivestream-lab.yaml"
 ],
 "candidates": [
  {
   "n": 1,
   "handover": "no",
   "rows": {
    "R1": {
     "verdict": "PASS",
     "quote": "job: \"A tester jots a short finding during a session and finds it again later, without scrolling through everything.\""
    },
    "R2": {
     "verdict": "PASS",
     "quote": "CAP-01..03 each trace to REQ-01..09, each REQ cites a CAP",
     "material": true
    },
    "R3": {
     "verdict": "PASS",
     "quote": "REQ-02: \"The post is refused with a message naming which rule failed. No note is kept.\" Evidence: unit",
     "material": true
    },
    "R4": {
     "verdict": "PASS",
     "quote": "negative-paths: \"waiting is N/A (the store is the service's own memory; no step makes a tester wait)\"; REQ-02, REQ-03, REQ-05, REQ-07, REQ-08",
     "material": true
    },
    "R5": {
     "verdict": "PASS",
     "quote": "actors: \"Every other tester who can reach the service: sees every note\"; facilitator counted",
     "material": true
    },
    "R6": {
     "verdict": "PASS",
     "quote": "contracts: \"No new boundary. One repo (`mandate-sandbox-svc`)\"",
     "material": true
    },
    "R7": {
     "verdict": "PASS",
     "quote": "nfr: all eight areas specified or \"N/A\" with why (Performance: \"A practice service with a handful of testers\")",
     "material": true
    },
    "R7a": {
     "verdict": "PASS",
     "quote": "nfr Untrusted input: \"handling is validated (length, count and form) (REQ-02, D-05)\"",
     "material": true
    },
    "R7b": {
     "verdict": "PASS",
     "quote": "nfr Data flow: \"Visible to every tester who can reach the service. Kept until restart. Basis: not-personal\"",
     "material": true
    },
    "R8": {
     "verdict": "FAIL",
     "quote": "A-01 \"Confirm by: PM, release\", evidence \"assumed\", manifest \"kills_shape\": true, \"stage\": \"release\" \u2014 kill assumption with no evidence confirmed after the gate (kill-assumption-after-gate). Fix is Q1 (answered A)",
     "material": true
    },
    "R9": {
     "verdict": "PASS",
     "quote": "OQ-01, OQ-02 each with owner, blocking, required-by, default",
     "material": true
    },
    "R10": {
     "verdict": "PASS",
     "quote": "non-goals: \"Adjacent lines: none. `docs/prd/` holds no live PRD\"",
     "material": true
    },
    "R11": {
     "verdict": "PASS",
     "quote": "REQ-01: \"The note is kept. The reply gives its id, text, tags and the time it was posted.\" no route or storage named",
     "material": true
    },
    "R12": {
     "verdict": "PASS",
     "quote": "actors: \"Walk-through facilitator\"; REQ-09 no logs; REQ-03 repeat post \u2014 none in the brief",
     "material": true
    },
    "R13": {
     "verdict": "PASS",
     "quote": "seams: \"Tester \u2192 `mandate-sandbox-svc` \u2192 owns the notes in memory\""
    },
    "R14": {
     "verdict": "PASS",
     "quote": "CAP-03 Journeys \"J-01, J-03\"; J-01..J-03 defined",
     "material": true
    },
    "R15": {
     "verdict": "PASS",
     "quote": "success-measure: \"Counted: testers who post at least one tagged note and find it again by its tag in one try\"; Window \"the next sandbox walk-through\"; lands in pm-notes",
     "material": true
    },
    "V1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "REQ-06: \"Only the notes carrying that tag appear, newest first\" is a requirement, not a design"
    },
    "V2": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "non-goals: \"`docs/prd/` holds no live PRD\"; manifest \"adjacent\": []"
    },
    "V3": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "no weak modal or vague word unbounded in REQ-01..09; \"at least one\" in REQ-06 is bounded by the cell"
    },
    "V4": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "success-measure \"No new data flow in the service\" agrees with nfr Data flow and manifest data_flows"
    },
    "V5": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "every cited CAP/REQ/J/D/OQ/A id exists; decisions Source column cites the outline stage as provenance only"
    },
    "V6": {
     "verdict": "N/A",
     "severity": "none",
     "quote": "no red team run: candidate 1 is handover no, so no rival is named this round"
    },
    "H1": {
     "verdict": "PASS",
     "severity": "none",
     "quote": "success.counted_by actor = REQ-01/REQ-06 count what the tester posts and finds; exposure, data flow, input all hold"
    }
   },
   "adjacent_checks": [],
   "exposure_checks": [
    {
     "what": "every note posted",
     "holds": true,
     "prose_id": "D-02",
     "quote": "Every other tester who can reach the service: sees every note, including notes they did not write"
    }
   ],
   "data_checks": [
    {
     "data": "note text, tags and posted time",
     "to": "server-store",
     "holds": true,
     "prose_id": "D-03",
     "quote": "Kept until restart. Basis: not-personal"
    }
   ],
   "input_checks": [
    {
     "input": "note text and tags supplied by a tester",
     "holds": true,
     "prose_id": "REQ-02",
     "quote": "The post is refused with a message naming which rule failed. No note is kept."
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
    "text": "candidate 1 fails R8: A-01 is a kill assumption with evidence assumed and confirm-by release"
   },
   {
    "id": "2",
    "text": "Q1 is answered A and is not yet a decision in candidate 1 (A-01 still kills_shape true)"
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
