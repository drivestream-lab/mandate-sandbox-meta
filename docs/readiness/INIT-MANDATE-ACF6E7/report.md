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

# Readiness — INIT-MANDATE-ACF6E7, round 3

## impact

One candidate (candidate 1: "The health answer names the service"). Handover is **no**: two material FAILs (R9, R11), two Critical (V3 twice), two should-fix (V1, V5). Round 2 findings are folded in for R7b and V4 (the data flow and the nothing-stored wording now agree) and V5's prose citations are closed. Q4 (MAN-1357, the "too few reads" threshold, answer A: fewer than 10 counted operator reads is "not measured") was answered this round and is not yet in the PRD. The next step is `revise` (write-prd), outcome `findings`.

## grounding

Catalogue seams only (who might care). Not as-built.

- `mandate-sandbox-svc` (catalogue status `planned`, `config/service-catalog-drivestream-lab.yaml`) owns the health answer; `mandate-sandbox-devs` is the team that owns the parser check and the running build (ASM-03).
- The route is built on `develop`, not `main` (Q1 answer, MAN-1347, recorded in `questions.md`). This review did not verify the `develop` bodies, and this workspace cannot open `mandate-sandbox-svc`; it scores what the PRD states.

## questions

Full bodies and answers are in `docs/readiness/INIT-MANDATE-ACF6E7/questions.md`.

| Q | Question | Owner | Blocks | Answer |
|---|---|---|---|---|
| Q1 | Does the health route exist today? | scope (Senior PM, MAN-1347) | yes | C, own words: built on `develop`, not on `main`; scope stays as written; REQ-03 must state both current bodies from `develop`. Folded in: PDC-05. |
| Q2 | How is the kill assumption confirmed? | success (Senior PM, MAN-1348) | no | A: spike before the prd gate; falsified if fewer than half of the observed operators read the name first. Folded in: ASM-01, PDC-06. |
| Q3 | What does a result between 50% and 80% decide? | success (Senior PM, MAN-1352) | yes | A: keep the field, record below target; revert only below 50% at 30 days. Folded in: the PDC-03 band in prose. Not yet recorded as a readiness decision in the manifest (see V-findings and recommend reason 3). |
| Q4 | What counts as too few operator reads? | success (Senior PM, MAN-1357) | yes | A: fewer than 10 counted operator reads is "not measured" (neither keep nor revert); the count is taken again at the next walk-through in the window. **Not yet folded in:** the PRD still reads "too few reads". |

Four questions, all answered. None is open.

## eval

### Candidate 1

**Pass 1 — delivery bar (R1–R15)**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | job: "Identify which service answered a health check on the first read of the health answer."; why-now: "Harm if nothing ships: low, to operators, who keep looking the name up elsewhere." |
| R2 | PASS | yes | CAP-01 → REQ-01, REQ-02, REQ-03, REQ-04; each REQ cites CAP-01. |
| R3 | PASS | yes | REQ-01: "The answer body carries a `service` field whose value is `mandate-sandbox-svc`", evidence live. |
| R4 | PASS | yes | error: "this work adds no failure path"; empty: "the name is a fixed value"; waiting: "no step makes a caller wait for the name"; each N/A has a reason. |
| R5 | PASS | yes | actors: "Operator", "Every caller of the health route", "Parsers of the health answer", "Walk-through facilitator". |
| R6 | PASS | yes | CTR-01 consumer: "client systems that call the health route, including strict parsers". The pm-notes tally flow is a person-to-document data flow, not a contract. |
| R7 | PASS | yes | "Reliability: N/A. The field adds no state, no store and no dependency on the service."; all eight areas specified or N/A with why. |
| R7a | PASS | yes | "The name is the service's own catalogue name, not caller input, so no untrusted input is rendered." |
| R7b | PASS | yes | nfr privacy: "The operator tallies are kept in pm-notes as a data flow (below)"; data_flows entry declares who_can_see, retention "deleted no later than 45 days after release" and basis "not-personal". Destination naming is a should-fix (V-findings). |
| R8 | PASS | yes | ASM-01 confirm_by "product-manager, by a spike before the prd gate"; ASM-02 evidence "none", confirm_by "tech-lead, before the prd gate"; ASM-03 confirm_by "mandate-sandbox-devs, before the prd gate" (a team; the policy finding is in recommend reason 4). |
| R9 | **FAIL** | yes | The guess-point "If too few reads are counted, the result is \"not measured\", not a kill." has no OPQ-* with owner, blocking, required-by and default. OPQ-01 covers unhealthy answers only. |
| R10 | PASS | yes | "Adjacent lines: none."; INIT-MANDATE-001 and INIT-MANDATE-009 read; intent: "INIT-MANDATE-009 describes the existing health check as current state, which stays true." |
| R11 | **FAIL** | yes | REQ-03: "(`src/api/health/health_router.py`, `health_check`; model `HealthSimpleResponse` in `src/models/health_models.py`)"; REQ-04 names `health_router.py`, `HealthDetailedResponse`, `ServiceHealthDetailModel` and `HealthStatusType`. Code file and class names are design, not requirement. |
| R12 | PASS | yes | JRN-01; parsers actor: "clients that read the body strictly; a new body field may affect them (ASM-02)". |
| R13 | PASS | no | `config/service-catalog-drivestream-lab.yaml`: "mandate-sandbox-svc ... status: planned". |
| R14 | PASS | yes | CAP-01 → JRN-01; JRN-01 defined. |
| R15 | PASS | yes | counted: "operator reads of the health answer in the window that name the service on the first read"; threshold: "at least 80% of counted operator reads"; window "within 30 days of release"; destination pm-notes, consistent with nfr observability. |

Material FAILs: 2 (R9, R11).

**Pass 2 — consistency (V1–V6)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | **FAIL** | should-fix | REQ-03 and REQ-04 carry the source file, function and model names (see R11 quote): design detail inside REQ text. |
| V2 | PASS | none | INIT-MANDATE-009: "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing" is current state; no live PRD line constrains the health answer. |
| V3 | **FAIL** | critical | (a) REQ-04 states the detailed body only "with both dependencies up"; the body when a check is down is not stated, though "a check that raises counts as \"down\"". The spec would guess the body the new field sits beside. (b) success measure: "If too few reads are counted, the result is \"not measured\", not a kill." — "too few" has no number; Q4 answered (A) but not folded in. |
| V4 | PASS | none | nfr privacy: "The service stores nothing and sends nothing beyond the health answer."; the tallies in pm-notes and their retention "deleted no later than 45 days after release" agree between nfr, data_flows and PDC-04. |
| V5 | **FAIL** | should-fix | REQ-03 and REQ-04 cite `src/...` files and commit `f1b0e209` in `mandate-sandbox-svc`, a repo outside this candidate's repo (`drivestream-lab/mandate-sandbox-meta`). |
| V6 | N/A | none | This candidate is not a red-team rival. |
| H1 | PASS | none | See the manifest honesty items below. |

Critical count: 2 (V3 twice). Should-fix: 2 (V1, V5).

**Pass 3 — manifest honesty (H1), item by item**

| Item | Holds | Prose id | Quote |
|---|---|---|---|
| exposure "the service name mandate-sandbox-svc in every health answer" | yes | REQ-02 | "The `service` field is present in the answer; the caller has to ask for nothing" |
| data_flows: tallies, to "other-repo", retention, basis | yes | PDC-04 | "The tallies are a flow beyond the request in pm-notes, kept until the 30-day decision is recorded and deleted no later than 45 days after release" |
| untrusted_input | empty; holds | nfr Security | "no untrusted input is rendered" |
| adjacent | empty; holds | non-goals | "Adjacent lines: none." |
| assumptions kills_shape and evidence | yes | ASM-01, ASM-02, ASM-03 | ASM-01 "assumed until the spike runs"; ASM-02 "none: a checkable fact nobody has checked yet"; ASM-03 "assumed" |
| success.counted_by "actor" | yes | success-measure | "operator reads of the health answer in the window" |
| negative_paths.partial "REQ-03" | yes | negative-paths | REQ-03 covers the field-added category; the prose also has a REQ-04 partial row the manifest does not list (not a falsehood). |
| nfr areas | yes | nfr | all eight areas specified or N/A with a reason |

H1 holds for every manifest item. The two Critical findings are prose gaps (V3), not manifest dishonesty.

**Handover:** **no**. Material FAILs 2 (R9, R11), Critical 2 (V3), lint clean (`prd_lint.py` PASS on `1.md`). `pending_decisions` lists PDC-03 for Q4 (answered, not folded in) and PDC-03 for Q3 (answered, not recorded as a readiness decision in the manifest), so the outcome is `findings`.

### Findings for write-prd (no owner decision needed except as stated)

1. **R11 / V1 (material, should-fix).** Remove the source file, function and model names from REQ-03 and REQ-04. Keep the exact bodies in the REQ; drop `src/api/health/health_router.py`, `health_check`, `HealthSimpleResponse`, `HealthDetailedResponse`, `ServiceHealthDetailModel`, `HealthStatusType`.
2. **V3 (critical, down body).** State the `?detailed=true` body when a check is down (the body the route returns today with one or both checks down), from `develop`, in REQ-04. If it cannot be read from `develop`, the PRD must say the down body is unverified and state its open question as an OPQ-*.
3. **V3 / R9 (critical, too few reads).** Fold Q4 in: state "fewer than 10 counted operator reads in the window is 'not measured': neither keep nor revert; the count is taken again at the next walk-through in the window" in the success measure and in the manifest threshold. Replace "too few" everywhere. Add the threshold to PDC-03 as a new Q4 band or condition.
4. **V5 (should-fix).** Replace the `src/...` paths and commit `f1b0e209` with a reference to `mandate-sandbox-svc` by name (the repo, not files), or move the as-built pointer to a note outside the REQ.
5. **Manifest fold-in record.** Add a readiness-stage decision entry for Q3 (`source_stage: readiness`, `q: Q3`, the 50–80% band in PDC-03) and one for Q4 (`source_stage: readiness`, `q: Q4`). Keep PDC-03's outline entry.
6. **ASM-03 confirmer (policy).** `mandate-sandbox-devs` is a team. Name a pin role for the running-build confirmation (`software-engineer` or `tech-lead`).
7. **data_flows destination (should-fix).** `"to": "other-repo"` does not name the pm-notes destination in the prose. Name the store and its repo.

### Comparison

Single candidate; no comparison. Candidate 1 is not promotable this round.

### Recommendation

`revise`, candidate 1, outcome `findings`, next `write-prd`.

1. Candidate 1 is handover no: material FAILs R9 (the "too few reads" guess-point has no OPQ) and R11 (source file and class names in REQ-03 and REQ-04); Critical V3 (REQ-04 does not state the body with a check down; the threshold is not folded in).
2. Q4 (MAN-1357, answer A) is answered and not in the PRD or the manifest: pending until write-prd folds it in (candidate 1 success measure, PDC-03, manifest threshold).
3. Q3 (MAN-1352, answer A, the 50–80% band) is folded in prose but has no readiness-stage decision record in the manifest, so it is pending too.
4. ASM-03 names `mandate-sandbox-devs`, a team, as confirmer; the pin role list does not include it, so write-prd must name a pin role.
5. V5: REQ-03 and REQ-04 cite source files and commit `f1b0e209` in `mandate-sandbox-svc`, outside this candidate's repo.

## red-team

Not run. The red team runs only for a lone handover-yes candidate. Candidate 1 is handover no, so `red_team` is null and no rival is named.

## manifest

```json
{
  "id": "INIT-MANDATE-ACF6E7",
  "round": 3,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R6", "R8", "V3", "V5"], "choice": null, "extra_rounds": null},
    {"round": 2, "action": "revise", "failed": ["R7b", "V3", "V4", "V5"], "choice": null, "extra_rounds": null}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-ACF6E7/1.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/readiness/INIT-MANDATE-ACF6E7/questions.md",
    "docs/readiness/INIT-MANDATE-ACF6E7/report.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/ids.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "material": true, "quote": "job: \"Identify which service answered a health check on the first read of the health answer.\""},
        "R2": {"verdict": "PASS", "material": true, "quote": "CAP-01 → REQ-01, REQ-02, REQ-03, REQ-04; each cites CAP-01"},
        "R3": {"verdict": "PASS", "material": true, "quote": "REQ-01: \"The answer body carries a `service` field whose value is `mandate-sandbox-svc`\""},
        "R4": {"verdict": "PASS", "material": true, "quote": "error: \"this work adds no failure path\"; waiting: \"no step makes a caller wait for the name\""},
        "R5": {"verdict": "PASS", "material": true, "quote": "actors: \"Operator\", \"Every caller of the health route\", \"Parsers of the health answer\", \"Walk-through facilitator\""},
        "R6": {"verdict": "PASS", "material": true, "quote": "CTR-01 consumer: \"client systems that call the health route, including strict parsers\""},
        "R7": {"verdict": "PASS", "material": true, "quote": "\"Reliability: N/A. The field adds no state, no store and no dependency on the service.\""},
        "R7a": {"verdict": "PASS", "material": true, "quote": "\"The name is the service's own catalogue name, not caller input, so no untrusted input is rendered.\""},
        "R7b": {"verdict": "PASS", "material": true, "quote": "\"The operator tallies are kept in pm-notes as a data flow (below)\"; data_flows entry with who_can_see, retention, basis"},
        "R8": {"verdict": "PASS", "material": true, "quote": "ASM-01 confirm_by \"product-manager, by a spike before the prd gate\"; ASM-02 confirm_by \"tech-lead, before the prd gate\"; ASM-03 confirm_by \"mandate-sandbox-devs, before the prd gate\""},
        "R9": {"verdict": "FAIL", "material": true, "quote": "\"If too few reads are counted, the result is 'not measured', not a kill.\" has no OPQ-* with owner, blocking, required-by and default"},
        "R10": {"verdict": "PASS", "material": true, "quote": "\"Adjacent lines: none.\"; INIT-MANDATE-009: \"describes the existing health check as current state, which stays true\""},
        "R11": {"verdict": "FAIL", "material": true, "quote": "REQ-03: \"(`src/api/health/health_router.py`, `health_check`; model `HealthSimpleResponse` in `src/models/health_models.py`)\""},
        "R12": {"verdict": "PASS", "material": true, "quote": "\"clients that read the body strictly; a new body field may affect them (ASM-02)\""},
        "R13": {"verdict": "PASS", "material": false, "quote": "config/service-catalog-drivestream-lab.yaml: mandate-sandbox-svc status: planned"},
        "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 → JRN-01; JRN-01 defined"},
        "R15": {"verdict": "PASS", "material": true, "quote": "\"operator reads of the health answer in the window that name the service on the first read\"; threshold \"at least 80% of counted operator reads\"; window \"within 30 days of release\""},
        "V1": {"verdict": "FAIL", "severity": "should-fix", "quote": "REQ-03 and REQ-04 carry source file, function and model names"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009: \"Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing\" is current state; no live PRD line constrains the health answer"},
        "V3": {"verdict": "FAIL", "severity": "critical", "quote": "REQ-04: \"with both dependencies up\"; \"a check that raises counts as \\\"down\\\"\" (down body not stated); success: \"If too few reads are counted, the result is \\\"not measured\\\", not a kill.\""},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "nfr privacy \"The service stores nothing and sends nothing beyond the health answer.\"; retention \"deleted no later than 45 days after release\" agrees across nfr, data_flows and PDC-04"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "REQ-03 and REQ-04 cite `src/...` files and commit `f1b0e209` in mandate-sandbox-svc, outside this candidate's repo"},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "candidate is not a red-team rival"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "exposures REQ-02 \"The `service` field is present in the answer; the caller has to ask for nothing\"; counted_by actor matches operator reads; kills_shape and evidence agree with ASM-01, ASM-02, ASM-03 prose"}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "the service name mandate-sandbox-svc in every health answer", "holds": true, "prose_id": "REQ-02", "quote": "\"The `service` field is present in the answer; the caller has to ask for nothing\""}
      ],
      "data_checks": [
        {"data": "aggregate tallies of counted operator reads and reads that name the service first; no operator identity", "to": "other-repo", "holds": true, "prose_id": "PDC-04", "quote": "\"The tallies are a flow beyond the request in pm-notes, kept until the 30-day decision is recorded and deleted no later than 45 days after release\""}
      ],
      "input_checks": [],
      "pending_decisions": [
        {"n": 1, "decision": "PDC-03", "q": "Q4"},
        {"n": 1, "decision": "PDC-03", "q": "Q3"}
      ]
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no: material FAILs R9 (too few reads has no OPQ) and R11 (source file and class names in REQ-03 and REQ-04); Critical V3 (REQ-04 does not state the body with a check down; Q4 not folded in)"},
      {"id": "2", "text": "candidate 1 Q4 (MAN-1357, answer A) is answered and not in the PRD or manifest: pending until write-prd folds it in"},
      {"id": "3", "text": "candidate 1 Q3 (MAN-1352, the 50-80% band) is folded in prose but has no readiness decision record in the manifest"},
      {"id": "4", "text": "candidate 1 ASM-03 names mandate-sandbox-devs, a team, as confirmer; not a pin role, so write-prd names one"},
      {"id": "5", "text": "candidate 1 V5: REQ-03 and REQ-04 cite source files and commit f1b0e209 in mandate-sandbox-svc, outside this candidate's repo"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
