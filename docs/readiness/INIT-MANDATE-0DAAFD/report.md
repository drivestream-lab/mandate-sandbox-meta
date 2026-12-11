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

# Readiness — INIT-MANDATE-0DAAFD, round 2

## impact

One candidate (n=1): show the database pool size as one whole number in the existing health answer of `mandate-sandbox-svc`. Round 1's critical finding (H1, adjacent effect) is resolved: the INIT-MANDATE-009 line is now declared `read-as` under PDC-02. Two findings remain for write-prd: ASM-01 names a team as its confirmer (R8, a Mandate finding), and the bare outline citations `Q1`–`Q4` that round 1 asked to remove are still there (V5). The candidate is not ready for the prd gate.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` is `status: planned`, owned by teams `mandate-sandbox-devs` and `mandate-pe`. Not mapped to as-built code.

## questions

No question is open and none is asked in this round. No FAIL in this round needs the Senior Product Manager's decision: both fixes are for write-prd. Earlier answers are folded in: PDC-01 in CAP-01 and the shape (REQ-01 to REQ-05); PDC-02 in the `read-as` adjacent entry and the non-goals; PDC-03 in REQ-03 and `exposures`; PDC-04 in `success-measure` and the kill rule of ASM-01. `docs/readiness/INIT-MANDATE-0DAAFD/questions.md` holds the empty log.

## eval

Candidate 1, blind scoring of `docs/prd/INIT-MANDATE-0DAAFD/1.md`. `prd_lint.py`: PASS, no findings.

### Pass 1 — delivery bar (R1–R15), candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | "Job: operators size the sandbox service's database by seeing how many connections its pool holds." Why-now, if-we-do-nothing and shapes are in `## why-now` and `## job`. |
| R2 | PASS | CAP-01, CAP-02 each cite a REQ; REQ-01 to REQ-05 each cite a CAP. |
| R3 | PASS | REQ-01: "The answer includes the number of connections the pool holds at that moment" (live). |
| R4 | PASS | `## negative-paths`: empty REQ-02; unavailable and partial REQ-05; unauthorized REQ-04; waiting and repeat N/A with why. |
| R5 | PASS | `## actors`: "Anyone who can reach the health answer: sees the pool size with no sign-in (PDC-03)." |
| R6 | PASS | `## contracts`: "No new boundary. The field is added to the service's existing health answer." |
| R7 | PASS | `## nfr`: all eight areas specified or N/A with why (performance, migration). |
| R7a | PASS | `## nfr`: "Untrusted input: none. The health answer takes no input." |
| R7b | PASS | `## nfr`: "Data flow: none. The count goes only in the reply to the caller that asked." The walk-through count lands in `pm-notes`, outside the service and not implied by a REQ. |
| R8 | FAIL | ASM-01, `## assumptions`: "Confirm by: mandate-sandbox-devs, at the prd gate". A team is not a pin role (see the Mandate override below). Material. |
| R9 | PASS | OPQ-01: owner PM, blocking no, required by spec, default "Left out". |
| R10 | PASS | `## non-goals`: INIT-MANDATE-009's "In memory only. No database…" line is read as not reversed (PDC-02). |
| R11 | PASS | REQ-01 to REQ-05 name no control, layout, storage, route or framework. |
| R12 | PASS | JRN-02 and the negative paths are not in the brief. |
| R13 | PASS | `## seams`: "Operator → mandate-sandbox-svc health answer"; the service is in the catalogue. |
| R14 | PASS | CAP-01 → JRN-01; CAP-02 → JRN-02; both JRN defined. |
| R15 | PASS | `## success-measure`: counted by actor; threshold "every operator who takes part; failed if fewer than half do"; window; lands in `pm-notes`. |

### Pass 2 — consistency (V1–V6), candidate 1

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01 to REQ-05 state results, not design. |
| V2 | PASS | none | The adjacent line (INIT-MANDATE-009 "In memory only. No database…") is declared `read-as` with PDC-02, a decision the Senior Product Manager made. The reading narrows a build constraint and is judged fair here. |
| V3 | PASS | none | "Every field the answer had before is still there" (REQ-04) and "as before" (`## negative-paths`) refer to the existing health answer and to "no sign-in exists" (`## actors`), both defined in this candidate. |
| V4 | PASS | none | `## success-measure` "No new data flow in the service" agrees with `## nfr` "Data flow: none". |
| V5 | FAIL | should-fix | Round 1 asked for the outline citations to go. They remain: `## decisions` Source column "…(Q1)" to "…(Q4)" (PDC-01 to PDC-04); `## challenge` "asked (Q1)" to "asked (Q4)"; `## assumptions` ASM-01 default "(Q4, PDC-04)". A bare `Q{n}` cites the walk-time outline paper. Propose: cite only decision ids and the brief (MAN-1502). |
| V6 | N/A | none | Candidate 1 is not a rival. |

### Pass 3 — manifest honesty (H1), candidate 1

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | `adjacent[0]` declares INIT-MANDATE-009 "In memory only. No database, no new external service, no sign-in beyond what exists" as `read-as`, decision PDC-02. Round 1's FAIL (declared `stands`) is resolved by the declared effect. Item checks: `exposures` ("the pool size, one whole number") holds, PDC-03 `## actors`; `success.counted_by` = actor holds, `## success-measure`; `assumptions[0].kills_shape` true holds, ASM-01 "Kill: no field is built"; `negative_paths` CAP-01 empty → REQ-02 and unauthorized → REQ-04 hold. `data_flows` and `untrusted_input` are empty; no REQ implies one. |

### Observation (not a row)

The success threshold reads "every operator who takes part; failed if fewer than half do" and leaves the band between half and all unstated. This is the INIT-MANDATE-009 D-04 standard that the Senior Product Manager chose for PDC-04 ("A, with the terms pinned"). Not raised again here.

The non-goals say that if the pool check finds a pool, INIT-MANDATE-009's intent "stores nothing" and its nfr migration line become stale. Those lines are not constraints, requirements or non-goals, so V2 does not cover them. The PM may want to settle the 009 correction when the candidate is revised.

### Counts and handover

Material FAILs: 1 (R8). Critical: 0. Lint: clean. Handover: **no**.

### Comparison

Only one candidate: n=1, handover no. No comparison.

### Recommendation

Revise n=1 (`/write-prd` revise). Round 2: the round-1 H1 is resolved; R8 and V5 are open.

## manifest

```json
{
  "id": "INIT-MANDATE-0DAAFD",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["H1", "V5"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-0DAAFD/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-0DAAFD/report.md",
    "docs/readiness/INIT-MANDATE-0DAAFD/questions.md",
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
      "R8": {"verdict": "FAIL", "material": true, "quote": "ASM-01 confirm by: mandate-sandbox-devs, at the prd gate (a team, not a pin role)"},
      "R9": {"verdict": "PASS", "quote": "OPQ-01 owner PM, blocking no, required by spec, default Left out"},
      "R10": {"verdict": "PASS", "quote": "INIT-MANDATE-009's In memory only. No database line is read as not reversed (PDC-02)."},
      "R11": {"verdict": "PASS", "quote": "REQ-01 to REQ-05 name no control, layout, storage, route or framework"},
      "R12": {"verdict": "PASS", "quote": "JRN-02 and the negative paths are not in the brief"},
      "R13": {"verdict": "PASS", "quote": "Seams: Operator -> mandate-sandbox-svc health answer"},
      "R14": {"verdict": "PASS", "quote": "CAP-01 -> JRN-01; CAP-02 -> JRN-02"},
      "R15": {"verdict": "PASS", "quote": "counted_by actor; threshold every operator who takes part; failed if fewer than half do; window next walk-through; lands in pm-notes"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 to REQ-05 state results, not design"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "adjacent INIT-MANDATE-009 line declared read-as, decision PDC-02"},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-04: Every field the answer had before is still there; no sign-in exists (actors)"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "success-measure No new data flow in the service agrees with nfr Data flow: none"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "decisions Source column cites (Q1) to (Q4); challenge asked (Q1) to (Q4); ASM-01 default (Q4, PDC-04)"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "candidate 1 is not a rival"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "adjacent[0] 009 line declared read-as, decision PDC-02; exposure, counted_by, kill and negative paths hold"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists", "declared_effect": "read-as", "holds": true, "prose_id": "PDC-02", "quote": "the field only reads a database pool that already exists, so the line is not reversed (ASM-01 checks the pool)"}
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
    {"id": "1", "text": "candidate 1 is handover no: R8 material FAIL, ASM-01 confirm-by names mandate-sandbox-devs, a team, which is not a pin role"},
    {"id": "2", "text": "candidate 1 V5 should-fix not folded in: bare Q1 to Q4 outline citations remain in the decisions Source column, the challenge table and the ASM-01 default"},
    {"id": "3", "text": "candidate 1 round-1 H1 is resolved: the INIT-MANDATE-009 line is declared read-as with PDC-02, which the Senior Product Manager decided"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
