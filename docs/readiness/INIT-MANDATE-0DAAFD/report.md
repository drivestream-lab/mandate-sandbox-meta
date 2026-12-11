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

# Readiness — INIT-MANDATE-0DAAFD, round 3

## impact

One candidate (n=1): show the database pool size as one whole number in the existing health answer of `mandate-sandbox-svc`. Both round-2 findings are resolved. R8 now names a pin role: ASM-01 is confirmed by "tech-lead, at the prd gate". V5 is resolved in the prose: no bare `Q{n}` citation remains in the candidate text. Two residues stay for write-prd, neither blocking: the manifest still carries `q: "Q1"`–`"Q4"` (V5, should-fix), and the success threshold leaves the band between half and all unstated (observation). Candidate 1 is handover **yes**. A red team ran and returned a RIVAL, so the next step is to draft that rival (n=2).

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` is `status: planned`, owned by teams `mandate-sandbox-devs` and `mandate-pe`. Not mapped to as-built code.

## questions

No question is open and none is asked in this round. Earlier answers are folded in: PDC-01 in CAP-01 and the shape (REQ-01 to REQ-05); PDC-02 in the `read-as` adjacent entry and in the non-goals; PDC-03 in REQ-03 and `exposures`; PDC-04 in `success-measure` and in the kill rule of ASM-01. The red-team skip question is not asked: the RIVAL verdict makes the pin's facts `draft-rival` (Mandate policy `readiness-rival-or-promote`: do not ask when the pin already decides). `docs/readiness/INIT-MANDATE-0DAAFD/questions.md` holds the empty log.

## eval

Candidate 1, blind scoring of `docs/prd/INIT-MANDATE-0DAAFD/1.md` (round 3 text). `prd_lint.py`: PASS, no findings.

### Pass 1 — delivery bar (R1–R15), candidate 1

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | `## summary`: "Job: operators size the sandbox service's database by seeing how many connections its pool holds." Why-now and shapes in `## why-now` and `## job`. |
| R2 | PASS | CAP-01 cites REQ-01, REQ-02, REQ-03, REQ-05; CAP-02 cites REQ-04; each REQ cites a CAP. |
| R3 | PASS | REQ-01: "The answer includes the number of connections the pool holds at that moment" (live). REQ-03 (inspection) bounds the field to one count. |
| R4 | PASS | `## negative-paths`: empty REQ-02; unavailable and partial REQ-05; unauthorized REQ-04; waiting "the answer is read at once" (N/A, with why). |
| R5 | PASS | `## actors`: "Anyone who can reach the health answer: sees the pool size with no sign-in (PDC-03)." |
| R6 | PASS | `## contracts`: "No new boundary. The field is added to the service's existing health answer." |
| R7 | PASS | `## nfr`: all eight areas specified or N/A with why (performance: "The brief sets no speed target"; migration: "Nothing is stored"). |
| R7a | PASS | `## nfr`: "Untrusted input: none. The health answer takes no input." |
| R7b | PASS | `## nfr`: "Data flow: none. The count goes only in the reply to the caller that asked." The walk-through count lives in `success-measure` (`pm-notes`), is not a REQ, and is not implied by one. |
| R8 | PASS | ASM-01 (`## assumptions`): "tech-lead, at the prd gate". Evidence none, kill assumption, confirmed by the prd gate. Tech-lead is a pin role. |
| R9 | PASS | OPQ-01: owner PM, blocking no, required by spec, default "Left out". |
| R10 | PASS | `## non-goals`: INIT-MANDATE-009's "In memory only. No database…" line is read as not reversed (PDC-02); "No line of INIT-MANDATE-001 is touched." |
| R11 | PASS | REQ-01 to REQ-05 name no control, layout, storage, route or framework. |
| R12 | PASS | JRN-02 and the negative paths are not in the brief. |
| R13 | PASS | `## seams`: "Operator → mandate-sandbox-svc health answer"; the catalogue lists the service (`status: planned`). |
| R14 | PASS | CAP-01 → JRN-01; CAP-02 → JRN-02; both JRN defined. |
| R15 | PASS | `## success-measure`: counted by actor ("operators who read the pool size from the health answer on the first try"); threshold "every operator who takes part; failed if fewer than half do"; window "the next sizing walk-through"; lands in `pm-notes`. |

### Pass 2 — consistency (V1–V6), candidate 1

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01 to REQ-05 state results, not design. |
| V2 | PASS | none | The adjacent line is live in `docs/prd/INIT-MANDATE-009.md` (`## constraints`: "In memory only. No database, no new external service, no sign-in beyond what exists"). It is declared `read-as`, decision PDC-02. The reading is fair while ASM-01 holds: if the pool is absent, the shape is killed; if present, 009's constraint is already stale for the service, which the non-goals hand to 009's owner. |
| V3 | PASS | none | "Every field the answer had before is still there" (REQ-04) and "No sign-in is asked for, as before" (`## negative-paths`) point at the existing health answer and at "no sign-in exists" (`## actors`), both defined in this candidate. "How many connections" is a count question, not a size word. |
| V4 | PASS | none | `## success-measure` "No data flow in the service" agrees with `## nfr` "Data flow: none". |
| V5 | FAIL | should-fix | Prose is clean (round 2 resolved). The manifest still cites the outline paper: `outline_questions` `["Q1", "Q2", "Q3", "Q4"]` and `decisions[].q` `"Q1"`–`"Q4"` (candidate manifest, lines 181 and 249–252). Propose: write-prd drops these keys and cites only decision ids and the brief (MAN-1502). Not material, so handover is unaffected. |
| V6 | N/A | none | Candidate 1 is not a rival. |

### Pass 3 — manifest honesty (H1), candidate 1

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | `adjacent[0]` declares INIT-MANDATE-009 "In memory only. No database, no new external service, no sign-in beyond what exists" as `read-as`, decision PDC-02, which holds. Item checks: `exposures` ("the pool size, one whole number") holds, PDC-03 in `## actors`; `success.counted_by` = actor holds, `## success-measure`; `assumptions[0].kills_shape` true holds, ASM-01 "Kill: no field is built"; `negative_paths` CAP-01 empty → REQ-02 and unauthorized → REQ-04 hold. `data_flows` and `untrusted_input` are empty; no REQ implies one. |

### Observations (not rows)

- The success threshold is "every operator who takes part; failed if fewer than half do", which leaves the band between half and all unstated. This is the INIT-MANDATE-009 D-04 standard that the Senior Product Manager chose for PDC-04 ("A, with the terms pinned"). It is not raised again here; write-prd may state the band when it folds the rival.
- OPQ-01 is non-blocking with the default "Left out" (REQ-05). Spec can take the default; it does not change what gets built.

### Counts and handover

Material FAILs: 0. Critical: 0. Lint: clean. Handover: **yes** (V5 should-fix only).

### Comparison

Only one candidate: n=1, handover yes. No comparison.

### Recommendation

Draft the rival (`draft-rival`, n=2). Round 3: R8 and the prose of V5 are resolved; handover is yes; the red team returned RIVAL.

1. Candidate 1 is handover yes alone: R, V and H rows have no material FAIL and no Critical, and lint is clean.
2. R8 now passes: ASM-01's confirmer is "tech-lead, at the prd gate", a pin role.
3. The red team's rival removes candidate 1's live pool read on each ask (red_team.removes_cost), so a rival is worth drafting before any promote.
4. The V5 residue (manifest `q: "Q1"`–`"Q4"`) is should-fix; write-prd folds it into the rival or the candidate it promotes.

## red-team

Candidate 1 is the lone handover-yes candidate, and the PM has not decided to skip the red team.

1. **Why** — If this job did not exist, operators keep sizing the database without the pool size. Assumed: the brief (MAN-1502) states the gap; no observed sizing failure is on the desk.
2. **Simplicity** — No build: operators keep sizing without the number. Insufficient, because the brief names that gap as the job. The candidate's shape is already the smallest form: one integer in an answer operators read.
3. **Tradeoff** — Costs of this shape: (a) anyone who can reach the health answer sees the live pool count, with no sign-in (PDC-03); (b) every ask reads the live pool, so the field depends on a pool that INIT-MANDATE-009 says the service does not have (ASM-01); (c) the field is added to an answer other readers rely on.
4. **Assumption** — `Assumption: mandate-sandbox-svc has a database connection pool whose live count is what operators need to size the database. Evidence: None.`
5. **Failure** — Easy to un-build: the field is removed and nothing is stored, so nothing is left behind.
6. **Alternative path** — The field reports the pool's configured maximum size, a value from the service's own settings, shown as one integer in the same health answer. Same job: operators size the database by the connection ceiling each instance can open, which is the sizing input. It removes cost (b): no live pool read on each ask. It does not remove the dependency on a pool being planned; it moves that dependency from runtime to configuration, and the brief does not say the service defines a pool size. It keeps the PDC-01 shape, no new endpoint and no sign-in change, and keeps the integer-only rule (PDC-03).

## manifest

```json
{
  "id": "INIT-MANDATE-0DAAFD",
  "round": 3,
  "history": [
    {"round": 1, "action": "revise", "failed": ["H1", "V5"]},
    {"round": 2, "action": "revise", "failed": ["R8", "V5"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-0DAAFD/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-0DAAFD/report.md",
    "docs/readiness/INIT-MANDATE-0DAAFD/questions.md",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md"
  ],
  "candidates": [
    {"n": 1, "handover": "yes", "rows": {
      "R1": {"verdict": "PASS", "quote": "Job: operators size the sandbox service's database by seeing how many connections its pool holds."},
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
      "R10": {"verdict": "PASS", "quote": "INIT-MANDATE-009 In memory only. No database line read as not reversed (PDC-02); No line of INIT-MANDATE-001 is touched."},
      "R11": {"verdict": "PASS", "quote": "REQ-01 to REQ-05 name no control, layout, storage, route or framework"},
      "R12": {"verdict": "PASS", "quote": "JRN-02 and the negative paths are not in the brief"},
      "R13": {"verdict": "PASS", "quote": "Operator -> mandate-sandbox-svc health answer; catalogue status planned"},
      "R14": {"verdict": "PASS", "quote": "CAP-01 -> JRN-01; CAP-02 -> JRN-02"},
      "R15": {"verdict": "PASS", "quote": "counted by actor; threshold every operator who takes part; failed if fewer than half do; window next sizing walk-through; lands in pm-notes"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 to REQ-05 state results, not design"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "adjacent INIT-MANDATE-009 line declared read-as, decision PDC-02; live 009 constraints line matches"},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-04: Every field the answer had before is still there; no sign-in exists (actors)"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "success-measure No data flow in the service agrees with nfr Data flow: none"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "manifest outline_questions [Q1..Q4] and decisions[].q Q1..Q4 cite the outline paper; prose clean"},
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
  "red_team": {"verdict": "RIVAL", "rival_shape": "the field reports the pool's configured maximum size, read from the service's own settings, as one integer in the existing health answer", "same_job": true, "assumption": "mandate-sandbox-svc has a database connection pool whose live count is what operators need to size the database. Evidence: None.", "removes_cost": "the live pool read on each ask (candidate cost b, dependency on ASM-01 runtime state)"},
  "recommend": {"action": "draft-rival", "n": 2, "reasons": [
    {"id": "1", "text": "candidate 1 is handover yes alone: R, V and H rows have no material FAIL and no Critical, and lint is clean"},
    {"id": "2", "text": "candidate 1 R8 passes: ASM-01 confirm by tech-lead, at the prd gate, a pin role"},
    {"id": "3", "text": "candidate 1 red team RIVAL removes the live pool read on each ask (red_team.removes_cost), so a rival is worth drafting before promote"},
    {"id": "4", "text": "candidate 1 V5 should-fix residue: manifest outline_questions and decisions[].q still cite Q1 to Q4 for write-prd to drop"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
