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

# Readiness — INIT-MANDATE-5E867B (round 1)

## impact
Operators size the sandbox database from the connections its pool holds. The candidate adds one integer field to the existing health answer of mandate-sandbox-svc. One candidate exists (`docs/prd/INIT-MANDATE-5E867B/1.md`). It is not handover yes, so the next step is a revision, not a promotion.

## grounding
Catalogue seams only, from `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` is `planned`, owned by `mandate-sandbox-devs` and `mandate-pe`. `mandate-sandbox-meta` is `live`. No as-built code was mapped. Whether the service has a database pool is unknown: assumption ASM-01 is open and `docs/spike/` is empty.

## questions
Three blocking questions were asked and answered, in `docs/readiness/INIT-MANDATE-5E867B/questions.md`:

- **Q1** (adjacent-change, MAN-1547) — Does INIT-MANDATE-009's "In memory only" and "no new external service" still hold once the service has a database pool? **Answer B:** hold the shape until the INIT-MANDATE-009 owner amends its own line. This supersedes the outline's earlier Q3 answer (A) and is not yet folded into the PRD.
- **Q2** (success, MAN-1548) — Is the walk-through measure an outcome or an acceptance test? **Answer B:** operators who change a database size from the pool count in the first sprint after release, counted by hand in `pm-notes`; zero means "not yet a success". Not yet folded into the PRD.
- **Q3** (shape, MAN-1549) — What does "connections the pool holds" count? **Answer A:** open connections at the read, idle plus in use. Not yet folded into the PRD.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-5E867B/1.md`)

Lint: `prd_lint.py` PASS.

**Pass 1 — delivery bar**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "No trigger. ... If nothing ships, operators keep sizing the database without the pool number." Three shapes considered in § job. |
| R2 | PASS | yes | CAP-01 → REQ-01, REQ-04, REQ-05; CAP-02 → REQ-02, REQ-03. Every REQ cites a CAP. |
| R3 | FAIL | yes | REQ-01: "the integer count of connections the service's database pool holds at that read". "holds" has no defined meaning, so the result is not observable (see R9, Q3). |
| R4 | PASS | yes | CAP-01 error REQ-04, empty REQ-05; waiting, repeat, unauthorized, partial each N/A with a reason. |
| R5 | PASS | yes | "Caller of the health answer, including monitors that poll it"; "Facilitator … Acts in no product path." |
| R6 | FAIL | yes | CTR-01 consumer: "Callers of the health answer (operators, monitors)". Operators are persons; a person is not a contract consumer. |
| R7 | PASS | yes | All eight NFR areas specified or N/A with a reason (nfr table). |
| R7a | PASS | yes | "Untrusted input: none. The health request supplies no data that the answer renders, stores or forwards". |
| R7b | FAIL | yes | data_flows: "retention": "not kept: returned in each health answer and stored nowhere by the service". The retention of recipients (monitors, operators) who keep the count is not stated. |
| R8 | PASS | yes | ASM-01: evidence "none", kill, names "spike (before the prd gate)". ASM-02: evidence "assumed", owner, status. |
| R9 | FAIL | yes | REQ-01: "the integer count of connections the service's database pool holds at that read". The guess-point "holds" is in no OPQ. Answered by Q3 (A), not yet folded in. |
| R10 | PASS | yes | non-goals name INIT-MANDATE-009 (effect amended) and INIT-MANDATE-001 (read only). |
| R11 | PASS | yes | REQ-03: "It carries the integer only: no host, user, connection string, pool name or per-connection detail". |
| R12 | PASS | yes | REQ-04, REQ-05 and the INIT-MANDATE-009 adjacent line are not in the brief or outline. |
| R13 | PASS | no | `mandate-sandbox-svc` is in the catalogue (`status: planned`); CAP-01 and CAP-02 map to it. |
| R14 | PASS | yes | CAP-01 and CAP-02 list JRN-01; JRN-01 is defined. |
| R15 | FAIL | yes | success threshold: "every operator in the walk-through does it. Fewer than half is failed." A staff walk-through with a near-100% threshold is an acceptance test. Answered by Q2 (B), not yet folded in. |

Material FAIL count: **5** (R3, R6, R7b, R9, R15).

**Pass 2 — consistency**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-03: "It carries the integer only". |
| V2 | FAIL | critical | "The other three constraints stand as they are. OPQ-02 asks whether \"In memory only\" still holds once a pool exists." A database pool contradicts "In memory only" and "no new external service", and only "No database" is decided (PDC-03). Answered by Q1 (B), not yet folded in. |
| V3 | FAIL | should-fix | REQ-02: "Every field other than the count has the same name, value and meaning as before". "as before" points at behaviour the PRD never defines. |
| V4 | FAIL | critical | REQ-01: "The answer has one field: the integer count". REQ-02 and the summary say the count is "one more field in the existing health answer", with every other field unchanged. The two contradict each other. |
| V5 | FAIL | should-fix | decisions source column: "outline, Q1 — Does the service have a database to size?" (and Q2–Q5). The outline and bare `Q{n}` are walk-time papers, not live references. |
| V6 | N/A | none | No red-team rival run: the candidate is not handover yes. |

Intra-document, V3 vague-word scan: no hit on should/fast/immediately/intuitive and the other words in the list, other than "as before" (V3).

**Pass 3 — manifest honesty**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | adjacent `INIT-MANDATE-009` declared effect "amended", but the prose keeps "In memory only" standing: "The other three constraints stand as they are." The shape the prose builds on contradicts that line. The other items (exposures, data_flows, untrusted_input, success.counted_by, ASM-01 kill) agree with the prose; see the manifest checks. |

Counts: material FAIL **5**; Critical **3** (V2, V4, H1); should-fix **2** (V3, V5). Lint PASS.

**Handover: no** — material FAILs present and Critical present.

**Comparison:** one candidate, so no comparison table.

**Recommendation: `revise`** (candidate 1; round 1, the cap is not reached).

Reasons:
1. candidate 1 is handover no: material FAILs R3, R6, R7b, R9, R15, and Critical V2, V4, H1.
2. V4: REQ-01 "The answer has one field" contradicts REQ-02 and the outline's one-more-field shape. Fix in revise.
3. V2 and H1: the 009 line "In memory only" is declared to stand; Q1 answer B (hold the shape until the INIT-MANDATE-009 owner amends its line) must be folded in.
4. R15: the success measure is a walk-through acceptance test; Q2 answer B (outcome in use, zero-case rule) must be folded in.
5. R3 and R9: REQ-01 "holds" has no defined meaning; Q3 answer A (open connections, idle plus in use) must be folded in.
6. R6 and R7b: CTR-01 names operators (persons) as consumers, and the recipients' retention is not stated; write-prd fixes both.
7. V3 and V5: REQ-02 "as before" needs a referent; the decisions table cites `outline` and `Q{n}`; both are write-prd edits.
8. Confirmer: ASM-01 names "mandate-sandbox-devs" as confirmer; the Mandate policy requires a pin role, so this is a finding for write-prd (handoff outcome `findings`).

**Pending owner decisions** (answered, not yet folded into the PRD): PDC-03 (Q1), PDC-06 (Q2), REQ-01 field meaning (Q3). See the manifest.

## red-team
Not run: the candidate is not handover yes.

## manifest

```json
{
  "id": "INIT-MANDATE-5E867B",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-5E867B/1.md",
    "docs/outline/INIT-MANDATE-5E867B.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-5E867B/questions.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "No trigger. ... If nothing ships, operators keep sizing the database without the pool number."},
      "R2": {"verdict": "PASS", "quote": "CAP-01 → REQ-01, REQ-04, REQ-05; CAP-02 → REQ-02, REQ-03"},
      "R3": {"verdict": "FAIL", "material": true, "quote": "the integer count of connections the service's database pool holds at that read"},
      "R4": {"verdict": "PASS", "quote": "| REQ-04 | Error or unavailable: the count cannot be read |"},
      "R5": {"verdict": "PASS", "quote": "Caller of the health answer, including monitors that poll it"},
      "R6": {"verdict": "FAIL", "material": true, "quote": "Callers of the health answer (operators, monitors)"},
      "R7": {"verdict": "PASS", "quote": "| Security | Specified. No new authentication."},
      "R7a": {"verdict": "PASS", "quote": "Untrusted input: none. The health request supplies no data that the answer renders, stores or forwards"},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "not kept: returned in each health answer and stored nowhere by the service"},
      "R8": {"verdict": "PASS", "quote": "ASM-01 … Kill: the initiative stops (PDC-01) … mandate-sandbox-devs, spike (before the prd gate)"},
      "R9": {"verdict": "FAIL", "material": true, "quote": "the integer count of connections the service's database pool holds at that read"},
      "R10": {"verdict": "PASS", "quote": "INIT-MANDATE-009, live line … Effect: amended (PDC-03)"},
      "R11": {"verdict": "PASS", "quote": "It carries the integer only: no host, user, connection string, pool name or per-connection detail"},
      "R12": {"verdict": "PASS", "quote": "INIT-MANDATE-009, live line \"In memory only. No database\""},
      "R13": {"verdict": "PASS", "quote": "mandate-sandbox-svc, status: planned"},
      "R14": {"verdict": "PASS", "quote": "| JRN-01 | 1. Operator requests the health answer."},
      "R15": {"verdict": "FAIL", "material": true, "quote": "every operator in the walk-through does it. Fewer than half is failed."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "It carries the integer only"},
      "V2": {"verdict": "FAIL", "severity": "critical", "quote": "The other three constraints stand as they are. OPQ-02 asks whether \"In memory only\" still holds once a pool exists."},
      "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "Every field other than the count has the same name, value and meaning as before"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "The answer has one field: the integer count"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline, Q1 — Does the service have a database to size?"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "No red-team rival run: the candidate is not handover yes."},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "Effect: amended (PDC-03) … The other three constraints stand as they are."}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists (brief, \"Limits\").", "declared_effect": "amended", "holds": false, "prose_id": "PDC-03", "quote": "The other three constraints stand as they are. OPQ-02 asks whether \"In memory only\" still holds once a pool exists."}
    ],
    "exposure_checks": [
      {"what": "integer count of database pool connections in the health answer", "holds": true, "prose_id": "PDC-04", "quote": "A: every caller of the health answer, integer count only."}
    ],
    "data_checks": [
      {"data": "integer count of database pool connections", "to": "message", "holds": true, "prose_id": "PDC-05", "quote": "The service keeps no copy."}
    ],
    "input_checks": [],
    "pending_decisions": [
      {"n": 1, "decision": "PDC-03", "q": "Q1"},
      {"n": 1, "decision": "PDC-06", "q": "Q2"},
      {"n": 1, "decision": "REQ-01", "q": "Q3"}
    ]}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: material FAILs R3, R6, R7b, R9, R15 and Critical V2, V4, H1"},
    {"id": "2", "text": "candidate 1 V4: REQ-01 \"The answer has one field\" contradicts REQ-02 and the one-more-field shape"},
    {"id": "3", "text": "candidate 1 V2 and H1: the 009 line \"In memory only\" is declared to stand; Q1 answer B must be folded in"},
    {"id": "4", "text": "candidate 1 R15: the success measure is a walk-through acceptance test; Q2 answer B must be folded in"},
    {"id": "5", "text": "candidate 1 R3 and R9: REQ-01 \"holds\" has no defined meaning; Q3 answer A must be folded in"},
    {"id": "6", "text": "candidate 1 R6 and R7b: CTR-01 names persons as consumers and the recipients' retention is not stated"},
    {"id": "7", "text": "candidate 1 V3 and V5: REQ-02 \"as before\" has no referent; the decisions table cites outline and Q{n}"},
    {"id": "8", "text": "candidate 1 ASM-01 names mandate-sandbox-devs as confirmer, which is not a pin role; a finding for write-prd"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
