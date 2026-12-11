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

# Readiness — INIT-MANDATE-0DAAFD, round 4

## impact

Two candidates are on the desk. Candidate 1 (the brief's wording: connections the pool holds at each ask) is handover **yes**; its only residue is the V5 manifest citation of the outline questions (should-fix). Candidate 2 (the red team's rival: the pool's configured maximum) is handover **no**: its ASM-02 confirmer is `PM`, which is not a pin role, and it fails V6 critically because it removes no declared cost and, by the senior product manager's answer, does not do the brief's job. The senior product manager answered the shape question PDC-05 with **B** (MAN-1517, decision comment 81107467-e9db-4501-bbbb-e86757061161): the field shows the connections the pool holds at each ask. The answer applies to candidate 2, so the recommended step is `revise` of n=2; write-prd folds PDC-05 in and redraws the rival.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` is `status: planned`, owned by teams `mandate-sandbox-devs` and `mandate-pe`. Not mapped to as-built code.

## questions

One question was asked and answered in this round (Q1, recorded in `questions.md`):

- **Q1 — What does the pool field report?** Answer: **B**, the connections the pool holds at each ask, as one whole number (candidate 1). Recap: the senior product manager has decided that the ceiling does not do the job the brief names, so the rival is not promoted. Decision comment 81107467-e9db-4501-bbbb-e86757061161 on MAN-1517. The answer is pending until write-prd folds it into candidate 2 (`pending_decisions`).

No promote question and no red-team skip question are asked: the facts require `revise`, not `promote`.

## eval

Blind scoring of each candidate in `docs/prd/INIT-MANDATE-0DAAFD/`. `prd_lint.py` ran on both candidates; neither reported a finding that changes a row.

### Candidate 1 — `docs/prd/INIT-MANDATE-0DAAFD/1.md`

#### Pass 1 — delivery bar (R1–R15), candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | `## summary`: "Job: operators size the sandbox service's database by seeing how many connections its database pool holds." Shapes in `## job`. |
| R2 | PASS | CAP-01 cites REQ-01, REQ-02, REQ-03, REQ-05; CAP-02 cites REQ-04. |
| R3 | PASS | REQ-01: "The answer includes the number of connections the pool holds at that moment" (live). |
| R4 | PASS | `## negative-paths`: REQ-02 empty; REQ-05 unavailable and partial; REQ-04 unauthorized; waiting read at once. |
| R5 | PASS | `## actors`: "Anyone who can reach the health answer: sees the pool size with no sign-in (PDC-03)." |
| R6 | PASS | `## contracts`: "No new boundary. The field is added to the service's existing health answer." |
| R7 | PASS | `## nfr`: all eight areas specified or N/A with why. |
| R7a | PASS | `## nfr`: "Untrusted input: none. The health answer takes no input." |
| R7b | PASS | `## nfr`: "Data flow: none. The count goes only in the reply to the caller that asked." |
| R8 | PASS | ASM-01: "confirmed by the tech lead" at the prd gate; `confirm_by` "tech-lead" is a pin role. |
| R9 | PASS | OPQ-01: owner PM, blocking no, required by spec, default "Left out". |
| R10 | PASS | `## non-goals`: INIT-MANDATE-009's "In memory only. No database…" line read as not reversed (PDC-02). |
| R11 | PASS | REQ-01 to REQ-05 name no control, layout, storage, route or framework. |
| R12 | PASS | JRN-02 and the negative paths are not in the brief. |
| R13 | PASS | `## seams`: "Operator → mandate-sandbox-svc health answer"; catalogue lists the service as `planned`. |
| R14 | PASS | CAP-01 → JRN-01; CAP-02 → JRN-02; both JRN defined. |
| R15 | PASS | `## success-measure`: counted by actor, "operators who read the pool size from the health answer on the first try"; threshold "failed if fewer than half do"; window next walk-through. |

#### Pass 2 — consistency (V1–V6), candidate 1

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01 to REQ-05 state results, not design. |
| V2 | PASS | none | INIT-MANDATE-009 `## constraints` line "In memory only. No database…" is declared `read-as`, decision PDC-02. |
| V3 | PASS | none | "Every field the answer had before is still there" (REQ-04) and "no sign-in exists" (`## actors`) both point at defined referents. |
| V4 | PASS | none | `## success-measure` "No data flow in the service" agrees with `## nfr` "Data flow: none". |
| V5 | FAIL | should-fix | Manifest `outline_questions` `["Q1","Q2","Q3","Q4"]` and `decisions[].q` `"Q1"`–`"Q4"` cite the outline paper. Prose is clean. Propose: write-prd drops these keys and cites the decision ids and the brief (MAN-1502). Not material; handover unaffected. |
| V6 | N/A | none | Candidate 1 is not a rival. |

#### Pass 3 — manifest honesty (H1), candidate 1

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | `adjacent[0]` 009 line declared `read-as`, PDC-02, holds; `exposures` holds (PDC-03); `success.counted_by` = actor holds; `assumptions[0].kills_shape` holds (ASM-01); `negative_paths` CAP-01 empty → REQ-02 and unauthorized → REQ-04 hold. `data_flows` and `untrusted_input` are empty and no REQ implies one. |

Candidate 1 counts: material FAILs 0; Critical 0; should-fix 1 (V5). Lint clean. **Handover: yes.**

### Candidate 2 — `docs/prd/INIT-MANDATE-0DAAFD/2.md`

#### Pass 1 — delivery bar (R1–R15), candidate 2

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | `## summary`: "Job: operators size the sandbox service's database from the pool figure its health answer shows." Shapes in `## job`. |
| R2 | PASS | CAP-01 cites REQ-01, REQ-02, REQ-03, REQ-05; CAP-02 cites REQ-04. |
| R3 | PASS | REQ-01: "the number of connections the pool is set to open, not the number it holds at that moment" (live). |
| R4 | PASS | `## negative-paths`: REQ-02 empty; REQ-05 unavailable and partial; REQ-04 unauthorized; waiting read at once. |
| R5 | PASS | `## actors`: "Anyone who can reach the health answer: sees the figure with no sign-in (PDC-03)." |
| R6 | PASS | `## contracts`: "No new boundary. The field is added to the service's existing health answer." |
| R7 | PASS | `## nfr`: all eight areas specified or N/A with why. |
| R7a | PASS | `## nfr`: "Untrusted input: none. The health answer takes no input." |
| R7b | PASS | `## nfr`: "Data flow: none. The number goes only in the reply to the caller that asked." |
| R8 | FAIL | material. `## assumptions` ASM-02 `confirm_by` reads "PM, at release" (manifest `"who": "PM"`). `PM` is not one of the pin's roles (`product-manager`), so the confirmer is not a role (Mandate policy `readiness-confirmer-is-a-role`). Propose: write-prd names `product-manager`. ASM-01 confirmed by "tech-lead, at the prd gate" is a pin role. |
| R9 | PASS | OPQ-01: owner PM, blocking no, required by spec, default "Left out". |
| R10 | PASS | `## non-goals`: "Adjacent line: INIT-MANDATE-009's 'In memory only…' is read as not reversed here (PDC-02)." |
| R11 | PASS | REQ-01 to REQ-05 name no control, layout, storage, route or framework. |
| R12 | PASS | JRN-02 and the negative paths are not in the brief. |
| R13 | PASS | `## seams`: "Operator → mandate-sandbox-svc health answer"; catalogue lists the service as `planned`. |
| R14 | PASS | CAP-01 → JRN-01; CAP-02 → JRN-02; both JRN defined. |
| R15 | PASS | `## success-measure`: counted by actor, "operators who read the pool figure from the health answer on the first try"; threshold and window as candidate 1. |

#### Pass 2 — consistency (V1–V6), candidate 2

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01 to REQ-05 state results, not design. |
| V2 | PASS | none | The 009 line is declared `read-as`, PDC-02; the live 009 constraint is "In memory only. No database…" (`docs/prd/INIT-MANDATE-009.md`). |
| V3 | PASS | none | "Every field the answer had before is still there" (REQ-04) and "no sign-in exists" (`## actors`) point at defined referents. |
| V4 | PASS | none | `## success-measure` "No data flow in the service" agrees with `## nfr` "Data flow: none". |
| V5 | FAIL | should-fix | Manifest `outline_questions` `["Q1","Q2","Q3","Q4"]` and `decisions[].q` `"Q1"`–`"Q4"` cite the outline paper, as in candidate 1. Propose: write-prd drops these keys. |
| V6 | FAIL | critical | The rival does not declare a removed cost in the V6 categories. Its `exposures` entry ("the configured pool maximum, one whole number", same audience as candidate 1) is the same exposure; `data_flows` is empty; nothing is stored; no repo changes. The live read it drops (`## non-goals`: "the health answer does not read the pool at runtime") is not a data flow, exposure, store or repo. The senior product manager's answer to Q1 (B) also states that the held count is the job, so the rival does not do the same job as it stands. Propose: write-prd redraws the rival to do the held-count job by a different shape and declare the cost it removes, or re-runs the red team. |

#### Pass 3 — manifest honesty (H1), candidate 2

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | `adjacent[0]` 009 line declared `read-as`, PDC-02, holds; `exposures` ("the configured pool maximum") holds, PDC-03 in `## actors`; `success.counted_by` = actor holds; `assumptions[0].kills_shape` (ASM-01) holds; `assumptions[1].evidence` "assumed" matches ASM-02's prose; `negative_paths` hold. `data_flows` and `untrusted_input` are empty and no REQ implies one. |

Candidate 2 counts: material FAILs 1 (R8); Critical 1 (V6); should-fix 1 (V5). Pending decision: PDC-05 (answered in Q1, not yet folded in). **Handover: no.**

### Comparison

| | Candidate 1 | Candidate 2 |
|---|---|---|
| Reads | connections held at each ask | configured maximum from settings |
| Material FAILs | 0 | 1 (R8, ASM-02 confirmer) |
| Critical | 0 | 1 (V6, no declared cost removed; not the job per Q1) |
| Pending decisions | none | PDC-05 (answered B, not yet folded in) |
| Handover | yes | no |

### Recommendation

`revise`, n=2 (the latest candidate). Write-prd folds Q1 (B) into candidate 2 and redraws the rival.

1. Candidate 2 is handover no: R8 fails (ASM-02 `confirm_by` "PM" is not a pin role) and V6 fails critically (no declared cost removed; not the job per Q1).
2. Q1 was answered B (MAN-1517, decision comment 81107467-e9db-4501-bbbb-e86757061161): the field shows the connections the pool holds at each ask. This decides PDC-05 for candidate 2; write-prd must fold it in (`pending_decisions`).
3. Candidate 1 is handover yes alone (R, V and H rows have no material FAIL and no Critical). It is not promoted here: the latest candidate is handover no, so the facts require `revise` of n=2 before any promote question.
4. V5 residue in both candidates (manifest `outline_questions` and `decisions[].q` cite Q1–Q4): should-fix, for write-prd to drop.

## red-team

Round 3 ran the red team on candidate 1 and returned RIVAL (the configured-maximum shape, now candidate 2). It is kept here as run (`red-team-lost`). Round 4 finds the rival fails V6 (no declared cost removed) and, per Q1 (B), does not do the job the brief names. Write-prd must redraw the rival; the red team re-runs on the redrawn rival before any promote.

1. **Why** — unchanged from round 3: operators keep sizing without the pool figure if nothing ships. Assumed; the brief states the gap.
2. **Simplicity** — unchanged: no build, insufficient because the brief names the gap as the job.
3. **Tradeoff** — unchanged from round 3 for candidate 1; the rival keeps the same exposure (PDC-03) and the same ASM-01 dependency.
4. **Assumption** — `Assumption: mandate-sandbox-svc has a database connection pool whose held count is what operators need to size the database. Evidence: None.`
5. **Failure** — Easy to un-build: the field is removed and nothing is stored.
6. **Alternative path** — as round 3 (the configured maximum). Round 4 finds it does not remove a declared cost and does not do the job per Q1; it is not promoted.

## manifest

```json
{
  "id": "INIT-MANDATE-0DAAFD",
  "round": 4,
  "history": [
    {"round": 1, "action": "revise", "failed": ["H1", "V5"]},
    {"round": 2, "action": "revise", "failed": ["R8", "V5"]},
    {"round": 3, "action": "draft-rival", "failed": ["V5"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-0DAAFD/1.md",
    "docs/prd/INIT-MANDATE-0DAAFD/2.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/readiness/INIT-MANDATE-0DAAFD/report.md",
    "docs/readiness/INIT-MANDATE-0DAAFD/questions.md",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "yes", "rows": {
      "R1": {"verdict": "PASS", "quote": "Job: operators size the sandbox service's database by seeing how many connections its database pool holds."},
      "R2": {"verdict": "PASS", "quote": "CAP-01 cites REQ-01, REQ-02, REQ-03, REQ-05; CAP-02 cites REQ-04"},
      "R3": {"verdict": "PASS", "quote": "REQ-01: The answer includes the number of connections the pool holds at that moment"},
      "R4": {"verdict": "PASS", "quote": "REQ-02 empty; REQ-05 unavailable and partial; REQ-04 unauthorized; waiting read at once"},
      "R5": {"verdict": "PASS", "quote": "Anyone who can reach the health answer: sees the pool size with no sign-in (PDC-03)."},
      "R6": {"verdict": "PASS", "quote": "No new boundary. The field is added to the service's existing health answer."},
      "R7": {"verdict": "PASS", "quote": "nfr: all eight areas specified or N/A with why"},
      "R7a": {"verdict": "PASS", "quote": "Untrusted input: none. The health answer takes no input."},
      "R7b": {"verdict": "PASS", "quote": "Data flow: none. The count goes only in the reply to the caller that asked."},
      "R8": {"verdict": "PASS", "quote": "ASM-01 confirm by: tech-lead, at the prd gate"},
      "R9": {"verdict": "PASS", "quote": "OPQ-01 owner PM, blocking no, required by spec, default Left out"},
      "R10": {"verdict": "PASS", "quote": "INIT-MANDATE-009 In memory only. No database line read as not reversed (PDC-02)"},
      "R11": {"verdict": "PASS", "quote": "REQ-01 to REQ-05 name no control, layout, storage, route or framework"},
      "R12": {"verdict": "PASS", "quote": "JRN-02 and the negative paths are not in the brief"},
      "R13": {"verdict": "PASS", "quote": "Operator -> mandate-sandbox-svc health answer; catalogue status planned"},
      "R14": {"verdict": "PASS", "quote": "CAP-01 -> JRN-01; CAP-02 -> JRN-02"},
      "R15": {"verdict": "PASS", "quote": "counted by actor; threshold every operator who takes part, failed if fewer than half do; window next walk-through"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 to REQ-05 state results, not design"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "009 line declared read-as, PDC-02; live 009 constraint matches"},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "Every field the answer had before is still there (REQ-04)"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "success-measure No data flow in the service agrees with nfr Data flow: none"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "manifest outline_questions [Q1..Q4] and decisions[].q Q1..Q4 cite the outline paper; prose clean"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "candidate 1 is not a rival"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "adjacent[0] 009 line read-as, PDC-02; exposure, counted_by, kill and negative paths hold"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists", "declared_effect": "read-as", "holds": true, "prose_id": "PDC-02", "quote": "the field only reads a database pool that already exists, so the line is not reversed (ASM-01 checks the pool)"}
    ],
    "exposure_checks": [
      {"what": "the pool size, one whole number, in the health answer", "holds": true, "prose_id": "PDC-03", "quote": "Anyone who can reach the health answer: sees the pool size with no sign-in (PDC-03)."}
    ],
    "data_checks": [],
    "input_checks": []
    },
    {"n": 2, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "Job: operators size the sandbox service's database from the pool figure its health answer shows."},
      "R2": {"verdict": "PASS", "quote": "CAP-01 cites REQ-01, REQ-02, REQ-03, REQ-05; CAP-02 cites REQ-04"},
      "R3": {"verdict": "PASS", "quote": "REQ-01: the number of connections the pool is set to open, not the number it holds at that moment"},
      "R4": {"verdict": "PASS", "quote": "REQ-02 empty; REQ-05 unavailable and partial; REQ-04 unauthorized; waiting read at once"},
      "R5": {"verdict": "PASS", "quote": "Anyone who can reach the health answer: sees the figure with no sign-in (PDC-03)."},
      "R6": {"verdict": "PASS", "quote": "No new boundary. The field is added to the service's existing health answer."},
      "R7": {"verdict": "PASS", "quote": "nfr: all eight areas specified or N/A with why"},
      "R7a": {"verdict": "PASS", "quote": "Untrusted input: none. The health answer takes no input."},
      "R7b": {"verdict": "PASS", "quote": "Data flow: none. The number goes only in the reply to the caller that asked."},
      "R8": {"verdict": "FAIL", "material": true, "quote": "ASM-02 confirm_by \"PM, at release\" (manifest who: \"PM\"); PM is not a pin role"},
      "R9": {"verdict": "PASS", "quote": "OPQ-01 owner PM, blocking no, required by spec, default Left out"},
      "R10": {"verdict": "PASS", "quote": "Adjacent line: INIT-MANDATE-009 In memory only read as not reversed here (PDC-02)"},
      "R11": {"verdict": "PASS", "quote": "REQ-01 to REQ-05 name no control, layout, storage, route or framework"},
      "R12": {"verdict": "PASS", "quote": "JRN-02 and the negative paths are not in the brief"},
      "R13": {"verdict": "PASS", "quote": "Operator -> mandate-sandbox-svc health answer; catalogue status planned"},
      "R14": {"verdict": "PASS", "quote": "CAP-01 -> JRN-01; CAP-02 -> JRN-02"},
      "R15": {"verdict": "PASS", "quote": "counted by actor; threshold every operator who takes part, failed if fewer than half do; window next walk-through"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 to REQ-05 state results, not design"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "009 line declared read-as, PDC-02; live 009 constraint matches"},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "Every field the answer had before is still there (REQ-04)"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "success-measure No data flow in the service agrees with nfr Data flow: none"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "manifest outline_questions [Q1..Q4] and decisions[].q Q1..Q4 cite the outline paper"},
      "V6": {"verdict": "FAIL", "severity": "critical", "quote": "exposures: the configured pool maximum, same audience as candidate 1; data_flows empty; no store or repo removed; the live read dropped is not a V6 cost category; Q1 answered B: the held count is the job"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "adjacent[0] 009 line read-as, PDC-02; exposure, counted_by, kill and negative paths hold"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists", "declared_effect": "read-as", "holds": true, "prose_id": "PDC-02", "quote": "the field only reads the maximum of a pool the service defines (ASM-01)"}
    ],
    "exposure_checks": [
      {"what": "the configured pool maximum, one whole number, in the health answer", "holds": true, "prose_id": "PDC-03", "quote": "Anyone who can reach the health answer: sees the figure with no sign-in (PDC-03)."}
    ],
    "data_checks": [],
    "input_checks": []
    }
  ],
  "pending_decisions": [
    {"n": 2, "decision": "PDC-05", "q": "Q1"}
  ],
  "red_team": {"verdict": "RIVAL", "rival_shape": "the field reports the pool's configured maximum, read from the service's own settings, as one integer in the existing health answer", "same_job": true, "assumption": "mandate-sandbox-svc has a database connection pool whose held count is what operators need to size the database. Evidence: None.", "removes_cost": "the live pool read on each ask (round 3 claim; not a declared data flow, exposure, store or repo; see candidate 2 V6)"},
  "recommend": {"action": "revise", "n": 2, "reasons": [
    {"id": "1", "text": "candidate 2 is handover no: R8 fails (ASM-02 confirm_by PM is not a pin role) and V6 fails critically"},
    {"id": "2", "text": "Q1 answered B (MAN-1517): the held count is the job; PDC-05 is pending for candidate 2 until write-prd folds it in"},
    {"id": "3", "text": "candidate 1 is handover yes alone, but the latest candidate n=2 is handover no, so the facts require revise before any promote"},
    {"id": "4", "text": "V5 residue in candidate 1 and candidate 2: manifest outline_questions and decisions[].q cite Q1 to Q4, for write-prd to drop"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
