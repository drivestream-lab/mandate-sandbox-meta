---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# Readiness — INIT-MANDATE-0DAAFD, round 1

## impact

One candidate (n=1): show the database pool size as one whole number in the existing health answer of `mandate-sandbox-svc`. The candidate is not ready for the prd gate: its declared adjacent effect on INIT-MANDATE-009 does not hold, and one outline citation needs removing.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` is `status: planned`; `mandate-sandbox-meta` is `live`. Not mapped to as-built code.

## questions

No question is open. No FAIL in this round needs the Senior Product Manager's decision: the adjacent-line fix follows from PDC-02, which the Senior Product Manager already decided in the outline (`outline`, Q2). `docs/readiness/INIT-MANDATE-0DAAFD/questions.md` holds the empty log.

## eval

Candidate 1, blind scoring. `prd_lint.py` on `docs/prd/INIT-MANDATE-0DAAFD/1.md`: PASS, no findings.

### Pass 1 — delivery bar (R1–R15), candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | "Job: operators size the sandbox service's database by seeing how many connections its pool holds." Why-now, if-we-do-nothing and shapes are in `## why-now` and `## job`. |
| R2 | PASS | CAP-01, CAP-02 each cite a REQ; REQ-01 to REQ-05 each cite a CAP. |
| R3 | PASS | REQ-01: "The answer includes the number of connections the pool holds at that moment" (live). |
| R4 | PASS | `## negative-paths`: empty REQ-02, unavailable and partial REQ-05, unauthorized REQ-04; waiting and repeat N/A with why. |
| R5 | PASS | `## actors`: "Anyone who can reach the health answer: sees the pool size with no sign-in (PDC-03)." |
| R6 | PASS | `## contracts`: "No new boundary. The field is added to the service's existing health answer." |
| R7 | PASS | `## nfr`: all eight areas specified or N/A with why (performance, migration). |
| R7a | PASS | `## nfr` "Untrusted input: none. The health answer takes no input." |
| R7b | PASS | `## nfr` "Data flow: none. The count goes only in the reply to the caller that asked." |
| R8 | PASS | ASM-01: "Kill: no field is built…"; evidence none; confirm-by mandate-sandbox-devs at the prd gate; status open. |
| R9 | PASS | OPQ-01: owner PM, blocking no, required by spec, default "Left out". |
| R10 | PASS | `## non-goals`: "INIT-MANDATE-009's 'In memory only. No database…' line stands (PDC-02)." |
| R11 | PASS | REQ text names no control, layout, storage, route or framework. |
| R12 | PASS | JRN-02, the negative paths and the INIT-MANDATE-009 adjacent line are not in the brief. |
| R13 | PASS | Seams name `mandate-sandbox-svc`, which is in the catalogue. |
| R14 | PASS | CAP-01 → JRN-01; CAP-02 → JRN-02; both JRN defined. |
| R15 | PASS | `## success-measure`: counted by actor, threshold, window, destination `pm-notes`; consistent with "No data flow in the service". |

### Pass 2 — consistency (V1–V6), candidate 1

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01 to REQ-05 state results, not design. |
| V2 | PASS | none | The "read as" reading of 009's "No database" line rests on PDC-02, the PM's decision in the outline (Q2). Adjacency is judged in H1. |
| V3 | PASS | none | "Every field the answer had before is still there" (REQ-04) and "No sign-in is asked for, as before" refer to the existing health answer and "no sign-in exists" (`## actors`), both defined. |
| V4 | PASS | none | `## success-measure` "No data flow in the service" agrees with `## nfr` "Data flow: none". |
| V5 | FAIL | should-fix | `## intent`: "(outline, problem; brief MAN-1502)"; `## decisions` Source column cites "outline, … (Q1)" to "(Q4)". These cite the walk-time outline paper. Propose: cite the decision ids and the brief only. |
| V6 | N/A | none | Candidate 1 is not a rival. |

### Pass 3 — manifest honesty (H1), candidate 1

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | `adjacent[0].effect` "stands" vs REQ-01: "The answer includes the number of connections the pool holds at that moment". REQ-01 presumes a database pool in the service; INIT-MANDATE-009 says "No database". The shape reads that line narrowly, so the declared effect must be "read-as" (PDC-02), not "stands". |

Item checks: `exposures` ("the pool size, one whole number…") holds, PDC-03 `## actors`. `success.counted_by` = actor, holds (`## success-measure`). `assumptions[0].kills_shape` true, holds (ASM-01 "Kill: no field is built"). `negative_paths` CAP-01 empty → REQ-02, unauthorized → REQ-04 hold. `data_flows` and `untrusted_input` are empty, so no items to judge.

### Counts and handover

Material FAILs: 0. Critical: 1 (H1). Lint: clean. Handover: **no**.

### Comparison

Only one candidate: n=1, handover no. No comparison.

### Recommendation

Revise n=1 (`/write-prd` revise). Reasons are in the manifest.

## manifest

```json
{
  "id": "INIT-MANDATE-0DAAFD",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-0DAAFD/1.md",
    "docs/outline/INIT-MANDATE-0DAAFD.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/manifest-core.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "Job: operators size the sandbox service's database by seeing how many connections its pool holds."},
      "R2": {"verdict": "PASS", "quote": "CAP-01, CAP-02 each cite a REQ; REQ-01 to REQ-05 each cite a CAP"},
      "R3": {"verdict": "PASS", "quote": "REQ-01: The answer includes the number of connections the pool holds at that moment"},
      "R4": {"verdict": "PASS", "quote": "REQ-02 empty; REQ-05 unavailable and partial; REQ-04 unauthorized"},
      "R5": {"verdict": "PASS", "quote": "Anyone who can reach the health answer: sees the pool size with no sign-in (PDC-03)."},
      "R6": {"verdict": "PASS", "quote": "No new boundary. The field is added to the service's existing health answer."},
      "R7": {"verdict": "PASS", "quote": "nfr: all eight areas specified or N/A with why"},
      "R7a": {"verdict": "PASS", "quote": "Untrusted input: none. The health answer takes no input."},
      "R7b": {"verdict": "PASS", "quote": "Data flow: none. The count goes only in the reply to the caller that asked."},
      "R8": {"verdict": "PASS", "quote": "ASM-01 Kill: no field is built; evidence none; confirm-by mandate-sandbox-devs at the prd gate"},
      "R9": {"verdict": "PASS", "quote": "OPQ-01 owner PM, blocking no, required by spec, default Left out"},
      "R10": {"verdict": "PASS", "quote": "INIT-MANDATE-009's In memory only. No database line stands (PDC-02)."},
      "R11": {"verdict": "PASS", "quote": "REQ-01 to REQ-05 name no control, layout, storage, route or framework"},
      "R12": {"verdict": "PASS", "quote": "JRN-02 and the negative paths are not in the brief"},
      "R13": {"verdict": "PASS", "quote": "Seams: Operator -> mandate-sandbox-svc health answer"},
      "R14": {"verdict": "PASS", "quote": "CAP-01 -> JRN-01; CAP-02 -> JRN-02"},
      "R15": {"verdict": "PASS", "quote": "counted_by actor; threshold every operator; window next walk-through; lands in pm-notes; No data flow in the service"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 to REQ-05 state results, not design"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "read-as reading of INIT-MANDATE-009 No database rests on PDC-02 (outline Q2)"},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-04: Every field the answer had before is still there; no sign-in exists (actors)"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "success-measure No data flow in the service agrees with nfr Data flow: none"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "intent: (outline, problem; brief MAN-1502); decisions Source column cites outline (Q1) to (Q4)"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "candidate 1 is not a rival"},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "adjacent[0].effect stands vs REQ-01: The answer includes the number of connections the pool holds at that moment; 009 says No database"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists", "declared_effect": "stands", "holds": false, "prose_id": "REQ-01", "quote": "REQ-01 presumes a database pool in the service, which the line says is absent; the effect is a narrow reading and must be declared read-as (PDC-02)"}
    ],
    "exposure_checks": [
      {"what": "the pool size, one whole number, in the health answer", "holds": true, "prose_id": "PDC-03", "quote": "Anyone who can reach the health answer: sees the pool size with no sign-in (PDC-03)."}
    ],
    "data_checks": [],
    "input_checks": [],
    "pending_decisions": []
  }],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: H1 critical, adjacent line 009 declared stands but REQ-01 reads a database pool"},
    {"id": "2", "text": "candidate 1 V5 should-fix: outline cited in intent and decisions Source column"},
    {"id": "3", "text": "candidate 1 has no open blocking question; the fixes follow from PDC-02 and the outline's own citation rule"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
