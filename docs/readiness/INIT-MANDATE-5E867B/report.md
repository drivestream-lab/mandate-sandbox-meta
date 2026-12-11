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

# Readiness — INIT-MANDATE-5E867B (round 4)

## impact
Operators size the sandbox database from the number of connections the service's pool holds open. The one candidate (`docs/prd/INIT-MANDATE-5E867B/1.md`) adds one integer field to the existing health answer of mandate-sandbox-svc. Round 4 finds the candidate handover yes: the INIT-MANDATE-009 adjacency is now stated phrase by phrase in the non-goals and summary, so the round 3 critical H1 passes, and lint passes. One should-fix remains: V5, the decisions table still cites the outline and readiness papers. The senior product manager chose to promote candidate 1 without a rival (MAN-1557, Q5), so the red team is skipped and the next step is promotion. Condition from the owner: V5 must be cleared before `check.py write-prd` passes.

## grounding
Catalogue seams only, from `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` is `status: planned`, owned by `mandate-sandbox-devs` and `mandate-pe`. No as-built code was mapped. Whether the service has a database pool is still assumption ASM-01 (kill, spike before the prd gate). The live INIT-MANDATE-009 line "In memory only. No database, no new external service, no sign-in beyond what exists" is the adjacency; INIT-MANDATE-001 was read and is not touched.

## questions
Five questions in `docs/readiness/INIT-MANDATE-5E867B/questions.md`, all answered. Q1–Q4 were answered in earlier rounds and are folded in: Q1 hold the shape until the INIT-MANDATE-009 owner amends its line (PDC-07); Q2 success is an outcome in use (PDC-08); Q3 the count is open connections, idle plus in use (PDC-09, REQ-01); Q4 recipients' retention is an accepted gap (PDC-10, R7b).

- **Q5** (promote, round 4, MAN-1557): answer B. Promote candidate 1 without a rival. Condition: V5 stands as should-fix and must be cleared before write-prd passes. Recorded as `red_team_skip` and `promote_decision` below.

No owner decision is pending.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-5E867B/1.md`)

Lint: `prd_lint.py` PASS.

**Pass 1 — delivery bar**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "Job: operators size the sandbox database from the number of database connections its pool holds open." Why-now: "No trigger." The need is an operator need, not a decision. |
| R2 | PASS | yes | CAP-01 "Read the database pool connection count from the health answer" traces to REQ-01, REQ-04, REQ-05; CAP-02 "Carry the count in the health answer, with the other fields unchanged" traces to REQ-02, REQ-03. |
| R3 | PASS | yes | REQ-01: "the integer count of database connections the service's pool holds open at that read, idle and in use together" (evidence: live). |
| R4 | PASS | yes | REQ-04 (error, unavailable): "The field carries no number, and the rest of the health answer is still returned"; REQ-05 (empty): "The field reads 0". Waiting: "n/a: the count is held in the service; reading it has no waiting state of its own". Repeat, unauthorized, partial each N/A with a reason. |
| R5 | PASS | yes | "Caller of the health answer, including monitors that poll it". |
| R6 | PASS | yes | CTR-01 consumer: "Clients of the health answer: monitors that poll it, and any client an operator uses to read it". Provider and consumer are a service and clients, not a person. |
| R7 | PASS | no | Eight areas: Security "Specified. No new authentication."; Performance "N/A: the count is a value the service already holds"; each other area specified or N/A with why. |
| R7a | PASS | yes | "Untrusted input: none. The health request supplies no data that the answer renders, stores or forwards". |
| R7b | PASS | yes | Data flow: "The service keeps no copy. Each recipient keeps the count under its own retention. No retention figure is set for recipients: an accepted gap, basis not-personal (PDC-10)." Q4 answer (MAN-1552) is folded in. |
| R8 | PASS | yes | ASM-01: evidence "none", kill, confirm-by "tech-lead, spike (before the prd gate)"; ASM-02: evidence "assumed", confirm-by "product-manager, release". |
| R9 | PASS | yes | OPQ-01: "How does an operator learn that the count could not be read (REQ-04): an absent field, or a marked field?" owner PM, blocking no, default "Absent field; no marker". |
| R10 | PASS | yes | Non-goals name the INIT-MANDATE-009 live line with its phrase-by-phrase effect, and "INIT-MANDATE-001 (browser suggestions): read only. No line is touched." |
| R11 | PASS | yes | REQ-03: "It carries the integer only: no host, user, connection string, pool name or per-connection detail". |
| R12 | PASS | yes | REQ-04 negative path "The field carries no number, and the rest of the health answer is still returned"; the INIT-MANDATE-009 adjacent line; neither is in the brief. |
| R13 | PASS | no | Seams: "drivestream-lab/mandate-sandbox-svc | The health answer and the pool read." Catalogue `mandate-sandbox-svc`, `status: planned`. |
| R14 | PASS | yes | CAP-01 lists JRN-01; JRN-01 is defined: "Operator requests the health answer." |
| R15 | PASS | yes | "Counted: operators who change a database size from the pool count in the health answer"; "Threshold: at least one operator; zero is not yet a success". The counted thing is an action of the actor. |

Material FAIL count: **0**.

**Pass 2 — consistency**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-03: "It carries the integer only". |
| V2 | PASS | none | Non-goals name the INIT-MANDATE-009 line with its effect, and "The shape is held until 009's owner amends that part in their own PRD (PDC-07)." Named in non-goals and decisions. |
| V3 | PASS | none | No unexplained vague word in the REQ, negative-path, nfr or success cells. "today" in REQ-02 and nfr Rollback points at the current fields of the health answer of mandate-sandbox-svc, which the PRD names as the referent; the definition lives in that service, outside this workspace (round 3 accepted the same referent). |
| V4 | PASS | none | "The service keeps no copy." agrees across summary, success, data flow and nfr Privacy. |
| V5 | FAIL | should-fix | Decisions table Source column cites walk-time papers: "outline stage: \"Does the service have a database to size?\"" (PDC-01) and "readiness stage: \"How long do the callers of the health answer keep the pool count?\"" (PDC-10); the same citations run through PDC-03 to PDC-09; the manifest `decisions[].source_stage` and `q` fields cite "outline" and "readiness" and bare Q1–Q5. The PRD must cite its own ids and decision text. |
| V6 | N/A | none | No rival drafted: the owner skipped the red team (Q5, MAN-1557). |

**Pass 3 — manifest honesty**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | Adjacent item, INIT-MANDATE-009 live line: declared effect "reversed-in-part" (adjacent entry and non-goals) now states each phrase: "In memory only" and "No database" reversed by a pool; "no new external service" open; "no sign-in beyond what exists" stands. This agrees with PDC-07 and the summary. Other items checked one by one: exposure "every caller of the health answer, monitors included" (PDC-04) agrees; data flow "The service keeps no copy" (PDC-10) agrees; `success.counted_by: actor` matches "operators who change a database size"; ASM-01 `kills_shape: true` matches PDC-01 ("the initiative stops"); ASM-02 `kills_shape: false` matches; negative paths match REQ-04 and REQ-05; `untrusted_input` empty matches R7a. |

Counts: material FAIL **0**; Critical **0**; should-fix **1** (V5). Lint PASS.

**Handover: yes** — zero material FAILs, zero Critical, clean lint.

**Comparison:** one candidate, so no comparison table.

**Recommendation: `promote`** (candidate 1). The red team is skipped by the owner's answer, so the facts give promote.

Reasons:
1. candidate 1 is handover yes: zero material FAILs, zero Critical, lint PASS (R1–R15, R7a, R7b, V1–V6, H1 as scored above).
2. H1 passes: the INIT-MANDATE-009 line is now stated phrase by phrase in the non-goals and summary, matching PDC-07; the round 3 critical is resolved.
3. The owner skipped the red team (Q5, MAN-1557: promote candidate 1 without a rival), so the facts become promote.
4. V5 stands as should-fix: the decisions table Source column cites the outline and readiness papers. The owner's condition is that write-prd clears it before `check.py write-prd` passes.
5. Round 4 of the 5-round cap. H1 failed in rounds 1–3 and passes in round 4, so the loop does not reach the escalation.

**Pending owner decisions:** none.

## red-team
Run for candidate 1, then skipped by the owner (Q5, MAN-1557). Recorded for the decision.

- **Rival named:** an operator-run command that reads the pool count on demand, outside the health answer. It does the same job (the operator gets the count to size the database) and removes the cost that every health caller receives the count (PDC-04) and the recipients' retention gap (PDC-10).
- **Why it was not drafted:** the rival needs operator access to the service host, which the owner judged a new surface and access path that does not do the job more cheaply; it keeps the same blocker (ASM-01 spike and the PDC-07 amendment); and it reintroduces an operator-only path already rejected (PDC-04, PDC-10 option C).
- **Owner's answer:** B, promote candidate 1 as written, accepting that every health caller receives the count.

## manifest

```json
{
  "id": "INIT-MANDATE-5E867B",
  "round": 4,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R3", "R6", "R7b", "R9", "R15", "V2", "V3", "V4", "V5", "H1"], "choice": null, "extra_rounds": null},
    {"round": 2, "action": "revise", "failed": ["R7b", "V3", "V5", "H1"], "choice": null, "extra_rounds": null},
    {"round": 3, "action": "revise", "failed": ["H1", "V5"], "choice": null, "extra_rounds": null}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-5E867B/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-5E867B/questions.md",
    "docs/readiness/INIT-MANDATE-5E867B/report.md",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/workflow.yaml",
    "prayog-skills/delivery-contract.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "yes", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "Job: operators size the sandbox database from the number of database connections its pool holds open"},
      "R2": {"verdict": "PASS", "material": true, "quote": "CAP-01 \"Read the database pool connection count from the health answer\" traces to REQ-01, REQ-04, REQ-05"},
      "R3": {"verdict": "PASS", "material": true, "quote": "the integer count of database connections the service's pool holds open at that read, idle and in use together"},
      "R4": {"verdict": "PASS", "material": true, "quote": "Waiting: n/a: the count is held in the service; reading it has no waiting state of its own"},
      "R5": {"verdict": "PASS", "material": true, "quote": "Caller of the health answer, including monitors that poll it"},
      "R6": {"verdict": "PASS", "material": true, "quote": "Clients of the health answer: monitors that poll it, and any client an operator uses to read it"},
      "R7": {"verdict": "PASS", "material": false, "quote": "Security: Specified. No new authentication."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The health request supplies no data that the answer renders, stores or forwards"},
      "R7b": {"verdict": "PASS", "material": true, "quote": "The service keeps no copy. Each recipient keeps the count under its own retention. No retention figure is set for recipients: an accepted gap, basis not-personal (PDC-10)."},
      "R8": {"verdict": "PASS", "material": true, "quote": "tech-lead, spike (before the prd gate)"},
      "R9": {"verdict": "PASS", "material": true, "quote": "How does an operator learn that the count could not be read (REQ-04): an absent field, or a marked field?"},
      "R10": {"verdict": "PASS", "material": true, "quote": "INIT-MANDATE-001 (browser suggestions): read only. No line is touched."},
      "R11": {"verdict": "PASS", "material": true, "quote": "It carries the integer only: no host, user, connection string, pool name or per-connection detail"},
      "R12": {"verdict": "PASS", "material": true, "quote": "The field carries no number, and the rest of the health answer is still returned"},
      "R13": {"verdict": "PASS", "material": false, "quote": "The health answer and the pool read. Catalogue mandate-sandbox-svc, status: planned"},
      "R14": {"verdict": "PASS", "material": true, "quote": "Read the database pool connection count from the health answer (CAP-01) lists JRN-01; JRN-01: Operator requests the health answer."},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: operators who change a database size from the pool count in the health answer; Threshold: at least one operator; zero is not yet a success"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "It carries the integer only"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "The shape is held until 009's owner amends that part in their own PRD (PDC-07)."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "The current fields are defined in the health answer of mandate-sandbox-svc, not in this PRD"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "The service keeps no copy."},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "readiness stage: \"How long do the callers of the health answer keep the pool count?\" (replaces PDC-05); outline stage: \"Does the service have a database to size?\" (PDC-01)"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "No rival drafted: the owner skipped the red team (Q5, MAN-1557)."},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "non-goals: \"In memory only\": reversed by a database connection pool; \"no new external service\": open; PDC-07: hold this shape until the INIT-MANDATE-009 owner amends its line"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists (brief, \"Limits\").", "declared_effect": "reversed-in-part", "holds": true, "prose_id": "PDC-07", "quote": "non-goals: \"In memory only\": reversed by a database connection pool; \"No database\": reversed by the same pool; \"no new external service\": open; \"no sign-in beyond what exists\": stands"}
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
  "red_team": {"verdict": "SKIP", "rival_shape": "an operator-run command that reads the pool count on demand, outside the health answer", "same_job": true, "assumption": "operators can run a command where the service runs; evidence none", "removes_cost": "every health caller receives the count (PDC-04) and the recipients' retention gap (PDC-10)"},
  "recommend": {"action": "promote", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover yes: zero material FAILs, zero Critical, lint PASS"},
    {"id": "2", "text": "candidate 1 H1 passes: the INIT-MANDATE-009 line is stated phrase by phrase in the non-goals and summary, matching PDC-07"},
    {"id": "3", "text": "the owner skipped the red team (Q5, MAN-1557: promote candidate 1 without a rival), so the facts become promote"},
    {"id": "4", "text": "candidate 1 V5 stands as should-fix: the decisions table Source column cites the outline and readiness papers; the owner's condition is that write-prd clears it before check.py write-prd passes"},
    {"id": "5", "text": "round 4 of the 5-round cap; H1 failed in rounds 1 to 3 and passes in round 4, so the loop does not reach the escalation"}
  ]},
  "promote_decision": {"q": "Q5", "chosen_n": 1, "why": "B — promote candidate 1 without a rival. The rival needs operator access to the service host, does not do the same job more cheaply, keeps the same blocker (ASM-01 spike and the PDC-07 amendment), and reintroduces an operator-only path already rejected (PDC-04, PDC-10 option C). Condition: V5 must be cleared before write-prd passes.", "answers": []},
  "red_team_skip": {"q": "Q5", "why": "B — promote candidate 1 without a rival (MAN-1557): the rival was named and weighed; the owner chose to promote candidate 1 as written, accepting that every health caller receives the count."},
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
