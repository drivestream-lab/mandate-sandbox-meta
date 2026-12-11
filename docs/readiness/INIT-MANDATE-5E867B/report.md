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

# Readiness — INIT-MANDATE-5E867B (round 3)

## impact
Operators size the sandbox database from the number of connections the service's pool holds open. The one candidate (`docs/prd/INIT-MANDATE-5E867B/1.md`) adds one integer field to the existing health answer of mandate-sandbox-svc. Round 3 folds in the Q4 answer (recipients' retention is an accepted gap) and points REQ-02 at where the current fields are defined, so both round 2 findings on those points are resolved. Two findings remain: H1 is critical, because the INIT-MANDATE-009 adjacency names only the "No database" phrase of that line; V5 is should-fix, because the decisions table still cites the outline and readiness papers. Candidate 1 is not handover yes. The next step is a revision, not a promotion.

## grounding
Catalogue seams only, from `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` is `status: planned`, owned by `mandate-sandbox-devs` and `mandate-pe`. No as-built code was mapped. Whether the service has a database pool is still assumption ASM-01 (kill, spike before the prd gate).

## questions
Four questions, all answered, in `docs/readiness/INIT-MANDATE-5E867B/questions.md`. No new question this round: the two open findings are declaration and wording fixes that the owner's answers already decide, not new owner decisions. No owner decision is pending.

- **Q1** (adjacent-change, MAN-1547): answer B. Folded into PDC-07. The adjacent entry and the non-goals still narrow its effect to the "No database" phrase; see H1.
- **Q2** (success, MAN-1548): answer B. Folded into PDC-08.
- **Q3** (shape, MAN-1549): answer A. Folded into PDC-09 and REQ-01.
- **Q4** (data-flow, MAN-1552): answer A. Folded into PDC-10, the data-flow entry and the nfr Privacy row. Resolved since round 2.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-5E867B/1.md`)

Lint: `prd_lint.py` PASS.

**Pass 1 — delivery bar**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "Size the sandbox service's database from the number of connections its pool holds open." Why-now: "No trigger." An operator need, not a decision. |
| R2 | PASS | yes | CAP-02 "Carry the count in the health answer, with the other fields unchanged" traces to REQ-02 and REQ-03; CAP-01 traces to REQ-01, REQ-04, REQ-05. |
| R3 | PASS | yes | REQ-01: "the integer count of database connections the service's pool holds open at that read, idle and in use together" (evidence: live). |
| R4 | PASS | yes | REQ-04 (error, unavailable): "The field carries no number, and the rest of the health answer is still returned"; REQ-05 (empty): "The field reads 0". Waiting: "n/a: the count is held in the service; reading it has no waiting state of its own". Repeat, unauthorized, partial each N/A with a reason. |
| R5 | PASS | yes | "Caller of the health answer, including monitors that poll it". |
| R6 | PASS | yes | CTR-01 consumer: "Clients of the health answer: monitors that poll it, and any client an operator uses to read it". Consumers are systems, not persons. |
| R7 | PASS | no | Eight areas: Security "Specified. No new authentication."; Performance "N/A: the count is a value the service already holds"; the rest specified or N/A with why. |
| R7a | PASS | yes | "Untrusted input: none. The health request supplies no data that the answer renders, stores or forwards". |
| R7b | PASS | yes | Data flow: "The service keeps no copy. Each recipient keeps the count under its own retention. No retention figure is set for recipients: an accepted gap, basis not-personal (PDC-10)." Q4 answer A (MAN-1552) is folded in; round 2's failure is resolved. |
| R8 | PASS | yes | ASM-01: evidence "none", kill, confirm-by "tech-lead, spike (before the prd gate)"; ASM-02: evidence "assumed", confirm-by "product-manager, release". |
| R9 | PASS | yes | OPQ-01: "How does an operator learn that the count could not be read (REQ-04): an absent field, or a marked field?" owner PM, blocking no, default "Absent field; no marker". |
| R10 | PASS | yes | Non-goals name the INIT-MANDATE-009 live line with its effect, and "INIT-MANDATE-001 (browser suggestions): read only. No line is touched." |
| R11 | PASS | yes | REQ-03: "It carries the integer only: no host, user, connection string, pool name or per-connection detail". |
| R12 | PASS | yes | REQ-04 negative path "The field carries no number, and the rest of the health answer is still returned"; the INIT-MANDATE-009 adjacent line; neither is in the brief or outline. |
| R13 | PASS | no | Seams: "drivestream-lab/mandate-sandbox-svc | The health answer and the pool read." Catalogue `mandate-sandbox-svc`, `status: planned`. |
| R14 | PASS | yes | CAP-01 "Read the database pool connection count from the health answer" lists JRN-01; JRN-01 is defined: "Operator requests the health answer." |
| R15 | PASS | yes | "Counted: operators who change a database size from the pool count in the health answer"; "Threshold: at least one operator; zero is not yet a success". The counted thing is an action of the actor. |

Material FAIL count: **0**.

**Pass 2 — consistency**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-03: "It carries the integer only". |
| V2 | PASS | none | Non-goals: "The shape is held until 009's owner amends that part in their own PRD (PDC-07)." The line is named in non-goals and decisions. The narrowing of its effect is judged under H1. |
| V3 | PASS | none | REQ-02: "The current fields are defined in the health answer of mandate-sandbox-svc, not in this PRD". The referent now points to its definition (round 2 finding resolved). The vague-word scan of the REQ, negative-path, nfr and success cells finds no unexplained hit; "today" in REQ-02 and Rollback refers to that definition. |
| V4 | PASS | none | "The service keeps no copy." agrees across summary, success, data flow and nfr Privacy. |
| V5 | FAIL | should-fix | Decisions table Source column: "outline stage: \"Does the service have a database to size?\"" (PDC-01) and "readiness stage: \"How long do the callers of the health answer keep the pool count?\"" (PDC-10); the same walk-time citation is in PDC-03 to PDC-09, and the manifest `source_stage` and `q` fields. Round 2's finding stands: the PRD must cite its own ids and decision text, not the outline or readiness papers. |
| V6 | N/A | none | No red-team rival run: candidate 1 is not handover yes. |

**Pass 3 — manifest honesty**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | Adjacent item, INIT-MANDATE-009 live line ("In memory only. No database, no new external service, no sign-in beyond what exists"): declared effect "reversed in part, the \"No database\" part" (non-goals and `adjacent`). PDC-07 answers Q1 with "hold this shape until the INIT-MANDATE-009 owner amends its line in their own PRD". Q1 asked whether "In memory only" and "no new external service" still hold once a pool exists, and its When states that "the constraint line cannot both stand and allow this shape". The declared effect names one phrase of the line and gives no reason for leaving the other two out, so the manifest reads the line narrower than the decision it records. |

Other H1 items, checked one by one, agree with the prose: exposure "every caller of the health answer, monitors included" (PDC-04); data flow "The service keeps no copy" (PDC-10); `success.counted_by: actor` matches "operators who change a database size"; ASM-01 `kills_shape: true` matches PDC-01 ("the initiative stops"); ASM-02 `kills_shape: false` matches; negative paths match REQ-04 and REQ-05; `untrusted_input` empty matches R7a.

Counts: material FAIL **0**; Critical **1** (H1); should-fix **1** (V5). Lint PASS.

**Handover: no** — one Critical (H1).

**Comparison:** one candidate, so no comparison table.

**Recommendation: `revise`** (candidate 1; round 3 of 5, cap not reached).

Reasons:
1. candidate 1 is handover no: Critical H1, the INIT-MANDATE-009 adjacent effect is narrower than the answered decision PDC-07.
2. H1: state the effect against each phrase of the INIT-MANDATE-009 line ("In memory only", "No database", "no new external service") with the reason for each; the adjacent entry, the non-goals and the summary must agree with PDC-07. The owner's answer B covers the whole line, so this is a declaration fix, not a new decision.
3. V5: replace the walk-time citations in the decisions table Source column (PDC-01, PDC-03 to PDC-10) and the manifest `source_stage` and `q` fields with the PRD's own decision text and ids.
4. Resolved in round 3, keep resolved: R7b (Q4 accepted gap in PDC-10, the data-flow entry and nfr Privacy) and V3 (REQ-02 and Rollback point at the definition of the current fields). R3, R6, R9, R15, V2 and V4 stay PASS.
5. H1 has failed in rounds 1, 2 and 3 on the same INIT-MANDATE-009 line. Round 3 is below the cap, so this is a revise; if H1 fails in round 4, the escalation question comes with `upstream` as the recommendation, because the cause sits in the adjacent line's owner decision.

**Pending owner decisions:** none.

## red-team
Not run: candidate 1 is not handover yes.

## manifest

```json
{
  "id": "INIT-MANDATE-5E867B",
  "round": 3,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R3", "R6", "R7b", "R9", "R15", "V2", "V3", "V4", "V5", "H1"], "choice": null, "extra_rounds": null},
    {"round": 2, "action": "revise", "failed": ["R7b", "V3", "V5", "H1"], "choice": null, "extra_rounds": null}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-5E867B/1.md",
    "docs/outline/INIT-MANDATE-5E867B.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-5E867B/questions.md",
    "docs/readiness/INIT-MANDATE-5E867B/report.md",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "Size the sandbox service's database from the number of connections its pool holds open."},
      "R2": {"verdict": "PASS", "material": true, "quote": "CAP-02 \"Carry the count in the health answer, with the other fields unchanged\" traces to REQ-02 and REQ-03"},
      "R3": {"verdict": "PASS", "material": true, "quote": "the integer count of database connections the service's pool holds open at that read, idle and in use together"},
      "R4": {"verdict": "PASS", "material": true, "quote": "Waiting: n/a: the count is held in the service; reading it has no waiting state of its own"},
      "R5": {"verdict": "PASS", "material": true, "quote": "Caller of the health answer, including monitors that poll it"},
      "R6": {"verdict": "PASS", "material": true, "quote": "Clients of the health answer: monitors that poll it, and any client an operator uses to read it"},
      "R7": {"verdict": "PASS", "quote": "Security: Specified. No new authentication."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The health request supplies no data that the answer renders, stores or forwards"},
      "R7b": {"verdict": "PASS", "material": true, "quote": "Each recipient keeps the count under its own retention. No retention figure is set for recipients: an accepted gap, basis not-personal (PDC-10)."},
      "R8": {"verdict": "PASS", "material": true, "quote": "tech-lead, spike (before the prd gate)"},
      "R9": {"verdict": "PASS", "material": true, "quote": "How does an operator learn that the count could not be read (REQ-04): an absent field, or a marked field?"},
      "R10": {"verdict": "PASS", "material": true, "quote": "INIT-MANDATE-001 (browser suggestions): read only. No line is touched."},
      "R11": {"verdict": "PASS", "material": true, "quote": "It carries the integer only: no host, user, connection string, pool name or per-connection detail"},
      "R12": {"verdict": "PASS", "material": true, "quote": "The field carries no number, and the rest of the health answer is still returned"},
      "R13": {"verdict": "PASS", "quote": "The health answer and the pool read. Catalogue mandate-sandbox-svc, status: planned"},
      "R14": {"verdict": "PASS", "material": true, "quote": "Read the database pool connection count from the health answer (CAP-01) lists JRN-01; JRN-01: Operator requests the health answer."},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: operators who change a database size from the pool count in the health answer; Threshold: at least one operator; zero is not yet a success"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "It carries the integer only"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "The shape is held until 009's owner amends that part in their own PRD (PDC-07)."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "The current fields are defined in the health answer of mandate-sandbox-svc, not in this PRD"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "The service keeps no copy."},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "readiness stage: \"How long do the callers of the health answer keep the pool count?\" (replaces PDC-05)"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "No red-team rival run: candidate 1 is not handover yes."},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "PDC-07: hold this shape until the INIT-MANDATE-009 owner amends its line in their own PRD, vs non-goals: Effect: reversed in part, the \"No database\" part"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists (brief, \"Limits\").", "declared_effect": "reversed-in-part", "holds": false, "prose_id": "PDC-07", "quote": "hold this shape until the INIT-MANDATE-009 owner amends its line in their own PRD"}
    ],
    "exposure_checks": [
      {"what": "integer count of database connections in the health answer", "holds": true, "prose_id": "PDC-04", "quote": "every caller of the health answer, monitors included, receives the count"}
    ],
    "data_checks": [
      {"data": "integer count of database connections the pool holds open", "to": "message", "holds": true, "prose_id": "PDC-10", "quote": "The service keeps no copy."}
    ],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: Critical H1, the INIT-MANDATE-009 adjacent effect is narrower than the answered decision PDC-07"},
    {"id": "2", "text": "candidate 1 H1: state the effect against each phrase of the INIT-MANDATE-009 line (In memory only, No database, no new external service) with its reason; the adjacent entry, non-goals and summary must agree with PDC-07"},
    {"id": "3", "text": "candidate 1 V5: replace the outline and readiness citations in the decisions Source column (PDC-01, PDC-03 to PDC-10) and the manifest source_stage and q fields with the PRD's own decision text and ids"},
    {"id": "4", "text": "candidate 1 R7b and V3 failures from round 2 are resolved by Q4 (PDC-10) and REQ-02; they must stay resolved"},
    {"id": "5", "text": "candidate 1 H1 has failed in rounds 1, 2 and 3 on the INIT-MANDATE-009 line; below the cap, so revise; if it fails in round 4 the escalation recommends upstream"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
