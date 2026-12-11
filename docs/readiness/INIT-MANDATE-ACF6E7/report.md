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

# Readiness — INIT-MANDATE-ACF6E7, round 2

## impact

One candidate (candidate 1: "The health answer names the service"). Handover is **no**: one material FAIL (R7b), two Critical (V3, V4), one should-fix (V5). Round 1 findings were folded in part. Q2 (kill assumption spike) is folded in and ASM-02 now names a pin role. Q1 (route on `develop`) is folded in but REQ-03 still does not state the `?detailed=true` answer in full. Q3 (MAN-1352, 50%–80% band) was answered this round and is not yet in the PRD. The next step is `revise` (write-prd).

## grounding

Catalogue seams only (who might care). Not as-built.

- `mandate-sandbox-svc` (catalogue status `planned`, `config/service-catalog-drivestream-lab.yaml` line 19) owns the health answer; `mandate-sandbox-devs` is the team that owns the parser check.
- The route is built on `develop`, not `main` (Q1 answer, MAN-1347, recorded in `questions.md`). This review did not verify the `develop` bodies; it scores what the PRD states.

## questions

Full bodies and answers are in `docs/readiness/INIT-MANDATE-ACF6E7/questions.md`.

| Q | Question | Owner | Blocks | Answer |
|---|---|---|---|---|
| Q1 | Does the health route exist today? | scope (Senior PM, MAN-1347) | yes | C, own words: built on `develop`, not on `main`; scope stays as written; REQ-03 must state both current bodies from `develop`. Confidence medium. Folded in part (see V3). |
| Q2 | How is the kill assumption confirmed? | success (Senior PM, MAN-1348) | no | A: spike before the prd gate; falsified if fewer than half of the observed operators read the name first. Folded in (ASM-01, PDC-06). |
| Q3 | What does a result between 50% and 80% decide? | success (Senior PM, MAN-1352) | yes | A: between 50% and 80%, keep the field and record below target in the walk-through notes; revert only below 50% at 30 days. Not yet folded in (see V3 fix list). |

Three questions in the round, all answered. No question is open.

## eval

### Candidate 1

**Pass 1 — delivery bar (R1–R15)**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | job: "Identify which service answered a health check on the first read of the health answer."; why-now: "Harm if nothing ships: low, to operators, who keep looking the name up elsewhere." |
| R2 | PASS | yes | CAP-01 → REQ-01, REQ-02, REQ-03; each cites CAP-01. |
| R3 | PASS | yes | REQ-01: "The answer body carries a `service` field whose value is `mandate-sandbox-svc`", evidence live. The REQ-03 referent is scored under V3. |
| R4 | PASS | yes | error: "this work adds no failure path"; empty: "the name is a fixed value"; each N/A has a reason. |
| R5 | PASS | yes | actors: "Operator", "Every caller of the health route", "Parsers of the health answer", "Walk-through facilitator". |
| R6 | PASS | yes | CTR-01 consumer: "client systems that call the health route, including strict parsers" (round 1 FAIL fixed). |
| R7 | PASS | yes | "Reliability: N/A. The field adds no state, no store and no dependency."; all eight areas specified or N/A. |
| R7a | PASS | yes | "The name is the service's own catalogue name, not caller input, so no untrusted input is rendered." |
| R7b | **FAIL** | yes | success: "Where the count lands: the facilitator's hand count, written in the walk-through notes (`pm-notes`)"; `data_flows` is `[]`; nfr privacy: "Nothing is stored". The count is kept in `pm-notes`, a store the manifest does not declare, with no stated viewer or retention. |
| R8 | PASS | yes | ASM-01 confirm-by: "product-manager, by a spike before the prd gate"; ASM-02 confirm-by: "tech-lead, before the prd gate and again before release". Round 1 FAIL fixed. |
| R9 | PASS | yes | OPQ-01 and OPQ-02: owner PM, blocking no, required by spec, with a default. |
| R10 | PASS | yes | "Adjacent lines: none." `docs/prd/INIT-MANDATE-009.md` read: no line constrains the health answer. |
| R11 | PASS | yes | REQ-01 names the body field chosen at PDC-01; no layout, storage, framework. |
| R12 | PASS | yes | JRN-01; parsers actor: "clients that read the body strictly; a new body field may affect them (ASM-02)". |
| R13 | PASS | no | `config/service-catalog-drivestream-lab.yaml`: "mandate-sandbox-svc ... status: planned"; the route state is PDC-05. |
| R14 | PASS | yes | CAP-01 → JRN-01; JRN-01 defined. |
| R15 | PASS | yes | operators; counted "operator reads of the health answer in the window"; threshold "at least 80%"; window "within 30 days of release"; destination "pm-notes", consistent with nfr observability "a facilitator's hand count". The privacy conflict is scored under V4. |

Material FAILs: 1 (R7b).

**Pass 2 — consistency (V1–V6)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01 names the body field chosen at PDC-01; it is a shape, not a control or layout. |
| V2 | PASS | none | INIT-MANDATE-009: "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing" does not conflict; non-goals names it as current state. |
| V3 | **FAIL** | critical | REQ-03: "Every other part of the health answer is unchanged from its `develop` body: the simple answer is `{"status":"ok"}`, and the `?detailed=true` answer keeps its postgres and redis checks". The `?detailed=true` body is not stated in full, so the spec would guess what to keep. CTR-01 errors: "unchanged from today". Q1 required both bodies stated from `develop`. |
| V4 | **FAIL** | critical | nfr privacy: "Nothing is stored"; nfr rollback: "nothing is stored, so nothing is left behind"; success: "lands_in": "pm-notes". The count is stored in `pm-notes`, so the sections disagree on whether anything is stored. |
| V5 | **FAIL** | should-fix | PDC-05 source: "Owner's answer to readiness question 'Does the health route exist today?'"; PDC-06 source: "Owner's answer to readiness question 'How is the kill assumption confirmed?'"; manifest `decisions[].source_stage` and `q` (outline and readiness Q-numbers). These cite a readiness paper. |
| V6 | N/A | none | This candidate is not a red-team rival. |

Critical count: 2 (V3, V4).

**Pass 3 — manifest honesty (H1)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | `exposures` "the service name mandate-sandbox-svc in every health answer" matches REQ-02 ("The `service` field is present in the answer; the caller has to ask for nothing"); `assumptions[].kills_shape` and `evidence` for ASM-01 and ASM-02 agree with their prose; `success.counted_by` "actor" matches the operator count; `negative_paths.partial` REQ-03 covers the field-added categories. The undeclared `pm-notes` store is scored under R7b. |

**Handover:** **no**. Material FAILs 1 (R7b), Critical 2 (V3, V4), lint clean (`prd_lint.py` PASS). `pending_decisions` lists PDC-03 (Q3 answered, not folded in), so the outcome is `findings`.

### Findings for write-prd (no owner decision needed)

1. **V3 / REQ-03 (critical).** State the full `?detailed=true` answer body from `develop` in REQ-03 and cite where it is defined; then state the simple answer body in full the same way. Remove "unchanged from its `develop` body" and "unchanged from today" (CTR-01 errors) as referents. Keep "no new endpoint".
2. **V4 (critical).** Reword nfr privacy and rollback so the service stores nothing and state that the operator count is kept in `pm-notes`. Declare the count's store in `data_flows` (who sees it, how long it is kept, basis: an aggregate count with no operator identity).
3. **R7b (material).** Same fix as item 2: declare the `pm-notes` store with its viewer, retention and basis, or state why it is not a data flow with a reason.
4. **Q3 fold-in (PDC-03).** Add the 50%–80% band to the success measure and PDC-03: between 50% and 80% at 30 days, keep the field and record below target in the walk-through notes; revert only below 50%. Add it to the kill rule's text so the band has a decision.
5. **V5 citations.** Replace "Owner's answer to readiness question ..." in PDC-05 and PDC-06 with the owner's answer text only. Replace the `source_stage` and bare `q` values in the manifest's `decisions` with the decision's id and owner answer, not a walk-time paper.

### Comparison

Single candidate; no comparison. Candidate 1 is not promotable this round.

### Recommendation

`revise`, candidate 1, outcome `findings`, next `write-prd`.

1. Candidate 1 is handover no: material FAIL R7b; Critical V3 (REQ-03 does not state the `?detailed=true` body) and V4 (nothing stored vs `pm-notes`).
2. Q3 (MAN-1352) is answered and not folded in: the 50%–80% band has no decision in PDC-03.
3. Q1 is folded in only in part: REQ-03 states the simple body and only part of the detailed body.
4. Q2 and ASM-02's confirmer (tech-lead) are folded in: round 1 R8 and the confirmer finding are closed.
5. V5 remains: PDC-05 and PDC-06 cite a readiness paper in prose.

## red-team

Not run. The red team runs only for a lone handover-yes candidate. Candidate 1 is handover no, so `red_team` is null and no rival is named.

## manifest

```json
{
  "id": "INIT-MANDATE-ACF6E7",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R6", "R8", "V3", "V5"], "choice": null, "extra_rounds": null}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-ACF6E7/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/readiness/INIT-MANDATE-ACF6E7/questions.md",
    "docs/readiness/INIT-MANDATE-ACF6E7/report.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "job: \"Identify which service answered a health check on the first read of the health answer.\""},
        "R2": {"verdict": "PASS", "quote": "CAP-01 → REQ-01, REQ-02, REQ-03; each cites CAP-01"},
        "R3": {"verdict": "PASS", "quote": "REQ-01: \"The answer body carries a `service` field whose value is `mandate-sandbox-svc`\""},
        "R4": {"verdict": "PASS", "quote": "error is N/A: \"this work adds no failure path\"; empty is N/A: \"the name is a fixed value\""},
        "R5": {"verdict": "PASS", "quote": "actors: \"Operator\", \"Every caller of the health route\", \"Parsers of the health answer\", \"Walk-through facilitator\""},
        "R6": {"verdict": "PASS", "quote": "CTR-01 consumer: \"client systems that call the health route, including strict parsers\""},
        "R7": {"verdict": "PASS", "material": true, "quote": "\"Reliability: N/A. The field adds no state, no store and no dependency.\""},
        "R7a": {"verdict": "PASS", "material": true, "quote": "\"The name is the service's own catalogue name, not caller input, so no untrusted input is rendered.\""},
        "R7b": {"verdict": "FAIL", "material": true, "quote": "\"Where the count lands: the facilitator's hand count, written in the walk-through notes (`pm-notes`)\"; data_flows []; nfr privacy \"Nothing is stored\""},
        "R8": {"verdict": "PASS", "material": true, "quote": "ASM-01 confirm_by \"product-manager, by a spike before the prd gate\"; ASM-02 confirm_by \"tech-lead, before the prd gate and again before release\""},
        "R9": {"verdict": "PASS", "material": true, "quote": "OPQ-01 PM, blocking no, required by spec, with a default; OPQ-02 PM, blocking no, required by spec"},
        "R10": {"verdict": "PASS", "material": true, "quote": "\"Adjacent lines: none.\""},
        "R11": {"verdict": "PASS", "material": true, "quote": "REQ-01: \"The answer body carries a `service` field\""},
        "R12": {"verdict": "PASS", "material": true, "quote": "\"clients that read the body strictly; a new body field may affect them (ASM-02)\""},
        "R13": {"verdict": "PASS", "material": false, "quote": "config/service-catalog-drivestream-lab.yaml: mandate-sandbox-svc status: planned"},
        "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 → JRN-01; JRN-01 defined"},
        "R15": {"verdict": "PASS", "material": true, "quote": "\"operator reads of the health answer in the window\"; threshold \"at least 80%\"; window \"within 30 days of release\"; lands_in pm-notes; observability \"the count is a facilitator's hand count\""},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01: body field chosen at PDC-01"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009: \"Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing\"; no conflict"},
        "V3": {"verdict": "FAIL", "severity": "critical", "quote": "REQ-03: \"Every other part of the health answer is unchanged from its `develop` body ... the `?detailed=true` answer keeps its postgres and redis checks\"; CTR-01 errors \"unchanged from today\""},
        "V4": {"verdict": "FAIL", "severity": "critical", "quote": "nfr privacy \"Nothing is stored\"; nfr rollback \"nothing is stored\"; success lands_in \"pm-notes\""},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-05 source \"Owner's answer to readiness question 'Does the health route exist today?'\"; PDC-06 source \"Owner's answer to readiness question\""},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "candidate is not a red-team rival"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "exposures REQ-02 \"The `service` field is present in the answer; the caller has to ask for nothing\"; kills_shape and evidence agree with ASM-01 and ASM-02 prose; counted_by actor matches the operator count"}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "the service name mandate-sandbox-svc in every health answer", "holds": true, "prose_id": "REQ-02", "quote": "\"The `service` field is present in the answer; the caller has to ask for nothing\""}
      ],
      "data_checks": [],
      "input_checks": [],
      "pending_decisions": [
        {"n": 1, "decision": "PDC-03", "q": "Q3"}
      ]
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no: material FAIL R7b; Critical V3 (REQ-03 does not state the ?detailed=true body) and V4 (nothing stored vs pm-notes)"},
      {"id": "2", "text": "candidate 1 PDC-03 has no decision for the 50%-80% band; Q3 is answered and not yet folded in"},
      {"id": "3", "text": "candidate 1 REQ-03 folds Q1 only in part: the simple answer body is stated, the ?detailed=true body is not"},
      {"id": "4", "text": "candidate 1 Q2 is folded in (ASM-01 spike) and ASM-02 names tech-lead, so round 1 R8 and the confirmer finding are closed"},
      {"id": "5", "text": "candidate 1 V5: PDC-05 and PDC-06 cite a readiness question in prose"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
