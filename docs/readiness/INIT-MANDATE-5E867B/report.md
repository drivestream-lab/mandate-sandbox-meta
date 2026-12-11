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

# Readiness — INIT-MANDATE-5E867B (round 2)

## impact
Operators size the sandbox database from the number of connections the service's database pool holds open. The one candidate (`docs/prd/INIT-MANDATE-5E867B/1.md`) adds one integer field to the existing health answer of mandate-sandbox-svc. Round 1 answered three blocking questions and the candidate was revised; the answers are now folded in. Candidate 1 is still not handover yes: one material FAIL and one Critical remain. The next step is a revision, not a promotion.

## grounding
Catalogue seams only, from `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` is `planned`, owned by `mandate-sandbox-devs` and `mandate-pe`. No as-built code was mapped. Whether the service has a database pool is still assumption ASM-01 (kill, spike before the prd gate). `docs/spike/` is empty.

## questions
Four questions, all answered, in `docs/readiness/INIT-MANDATE-5E867B/questions.md`:

- **Q1** (adjacent-change, MAN-1547) — Hold the shape until the INIT-MANDATE-009 owner amends its line. Answer B. Folded into PDC-07 of the candidate.
- **Q2** (success, MAN-1548) — Replace the walk-through with an outcome in use: operators who change a database size from the pool count in the first sprint after release, counted by hand in `pm-notes`. Answer B. Folded into PDC-08.
- **Q3** (shape, MAN-1549) — The count is open connections at the read, idle and in use together. Answer A. Folded into PDC-09 and REQ-01.
- **Q4** (data-flow, MAN-1552) — Recipients of the health answer keep the count under their own retention, recorded as an accepted gap (basis: not personal); the service keeps no copy. Answer A. **Not yet folded in**: PDC-05 and the nfr Privacy row still say "each recipient keeps it under its own retention" with no stated retention.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-5E867B/1.md`)

Lint: `prd_lint.py` PASS.

**Pass 1 — delivery bar**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "Size the sandbox service's database from the number of connections its pool holds open." Why-now: "No trigger … If nothing ships, operators keep sizing the database without the pool number." |
| R2 | PASS | yes | CAP-01 → REQ-01, REQ-04, REQ-05; CAP-02 → REQ-02, REQ-03. |
| R3 | PASS | yes | REQ-01: "the integer count of database connections the service's pool holds open at that read, idle and in use together". Round 1 failure resolved by Q3. |
| R4 | PASS | yes | REQ-04 (error, unavailable), REQ-05 (empty); waiting, repeat, unauthorized, partial each N/A with a reason. |
| R5 | PASS | yes | "Caller of the health answer, including monitors that poll it". |
| R6 | PASS | yes | CTR-01 consumer: "Clients of the health answer: monitors that poll it, and any client an operator uses to read it". Consumers are systems, not persons. Round 1 failure resolved. |
| R7 | PASS | no | Eight areas: Security, Reliability, Privacy, Rollback specified; Performance, Observability, Migration, Operations N/A with why. |
| R7a | PASS | yes | "Untrusted input: none. The health request supplies no data that the answer renders, stores or forwards." |
| R7b | FAIL | yes | Data flow and nfr Privacy: "each recipient keeps it under its own retention". No retention is stated for the recipients, so "how long it is kept" is not declared. The owner's answer to Q4 (accepted gap) is not yet written into the PRD. |
| R8 | PASS | yes | ASM-01: evidence "none", kill, confirm-by "tech-lead, spike (before the prd gate)". ASM-02: evidence "assumed", default, confirm-by "product-manager, release". |
| R9 | PASS | yes | OPQ-01: "How does an operator learn that the count could not be read (REQ-04) …"; owner PM, blocking no, required-by spec, default "Absent field; no marker". |
| R10 | PASS | yes | Non-goals name INIT-MANDATE-009 (line and effect) and INIT-MANDATE-001 (read only). |
| R11 | PASS | yes | REQ-03: "It carries the integer only: no host, user, connection string, pool name or per-connection detail". |
| R12 | PASS | yes | REQ-04, REQ-05 and the INIT-MANDATE-009 adjacent line are not in the brief or outline. |
| R13 | PASS | no | `mandate-sandbox-svc`, `status: planned`, in the catalogue; CAP-01 and CAP-02 map to it. |
| R14 | PASS | yes | CAP-01 and CAP-02 list JRN-01; JRN-01 is defined. |
| R15 | PASS | yes | "Counted: operators who change a database size from the pool count …"; threshold "at least one operator"; window "the first sprint after release"; lands in `pm-notes`. Counted thing is an operator's action. Round 1 failure resolved by Q2. |

Material FAIL count: **1** (R7b).

**Pass 2 — consistency**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-03: "It carries the integer only". |
| V2 | PASS | none | Non-goals: "INIT-MANDATE-009, live line … Effect: stands … The shape is held until 009's owner amends the 'No database' part". The contradiction with 009 is named in both non-goals and decisions (PDC-07, answered Q1). The exception in V2 applies. |
| V3 | FAIL | should-fix | REQ-02: "Every field the answer carried before this change keeps its name, value and meaning". "before this change" is a dangling referent: the current fields are not listed in this PRD or a named PRD. Same construction as round 1 ("as before"). Not Critical: the spec does not have to guess the new user-visible outcome. |
| V4 | PASS | none | Summary, data flow, nfr Privacy and the service's "keeps no copy" agree. Adjacent wording is handled under H1. |
| V5 | FAIL | should-fix | Decisions source column: "outline, Q1 — Does the service have a database to size?" and "readiness, Q1 — …"; § challenge: "(outline challenge C3)". Walk-time papers, not live references. |
| V6 | N/A | none | No red-team rival run: the candidate is not handover yes. |

Intra-document V3 vague-word scan: no hit on should / may / could / fast / immediately / intuitive and the other words in the list, other than the dangling "before this change" (V3).

**Pass 3 — manifest honesty**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | Manifest `adjacent` for INIT-MANDATE-009 declares `"effect": "stands"`. Non-goals say: "If that owner keeps the line, this initiative cannot be built as written." REQ-01 requires a database pool the line forbids. A line the shape cannot coexist with does not "stand". The honest effect is the one the held shape requires (the line is amended by its owner before build). |

Other H1 items, checked one by one: exposure (every caller, PDC-04) agrees with the prose; data flow (service keeps none) agrees; `untrusted_input` empty agrees with the prose; `success.counted_by: actor` agrees with the prose; ASM-01 `kills_shape: true` agrees with PDC-01; ASM-02 `kills_shape: false` agrees; negative-path entries agree with the REQs.

Counts: material FAIL **1** (R7b); Critical **1** (H1); should-fix **2** (V3, V5). Lint PASS.

**Handover: no** — a material FAIL and a Critical are present.

**Comparison:** one candidate, so no comparison table.

**Recommendation: `revise`** (candidate 1; round 2 of 5, cap not reached).

Reasons:
1. candidate 1 is handover no: material FAIL R7b and Critical H1.
2. R7b: PDC-05 (data-flow: where the count goes beyond the request) and the nfr Privacy row must state the accepted gap from Q4 (A): "not set by this initiative; recipients' retention outside this service; accepted gap, basis not-personal".
3. H1: the INIT-MANDATE-009 adjacent entry declares effect "stands" while REQ-01 needs a database pool and the non-goals say the initiative cannot be built while the line stands. Declare the effect the held shape requires (PDC-07, Q1 answer B).
4. V3: REQ-02 "before this change" needs a referent: name the fields the health answer carries today, or point to where they are defined.
5. V5: the decisions table and § challenge cite `outline` and `readiness` papers. Replace each with the PRD's own ids and decision text.
6. Resolved since round 1, kept for the ledger: R3 and R9 (Q3, PDC-09), R6 (consumers are systems), R15 (Q2, PDC-08), V2 (named in non-goals and PDC-07), V4 (one-field contradiction gone).

**Pending owner decisions:** PDC-05 (answered Q4, not yet folded in; see `pending_decisions`).

## red-team
Not run: the candidate is not handover yes.

## manifest

```json
{
  "id": "INIT-MANDATE-5E867B",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R3", "R6", "R7b", "R9", "R15", "V2", "V3", "V4", "V5", "H1"], "choice": null, "extra_rounds": null}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-5E867B/1.md",
    "docs/outline/INIT-MANDATE-5E867B.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-5E867B/questions.md",
    "docs/readiness/INIT-MANDATE-5E867B/report.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "Size the sandbox service's database from the number of connections its pool holds open."},
      "R2": {"verdict": "PASS", "quote": "CAP-01 → REQ-01, REQ-04, REQ-05; CAP-02 → REQ-02, REQ-03"},
      "R3": {"verdict": "PASS", "material": true, "quote": "the integer count of database connections the service's pool holds open at that read, idle and in use together"},
      "R4": {"verdict": "PASS", "quote": "| REQ-04 | Error or unavailable: the count cannot be read |"},
      "R5": {"verdict": "PASS", "quote": "Caller of the health answer, including monitors that poll it"},
      "R6": {"verdict": "PASS", "quote": "Clients of the health answer: monitors that poll it, and any client an operator uses to read it"},
      "R7": {"verdict": "PASS", "quote": "| Security | Specified. No new authentication."},
      "R7a": {"verdict": "PASS", "quote": "Untrusted input: none. The health request supplies no data that the answer renders, stores or forwards"},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "each recipient keeps it under its own retention"},
      "R8": {"verdict": "PASS", "quote": "ASM-01 … Kill: the initiative stops (PDC-01) … tech-lead, spike (before the prd gate)"},
      "R9": {"verdict": "PASS", "quote": "OPQ-01 | How does an operator learn that the count could not be read (REQ-04) … | PM | no | spec | Absent field; no marker"},
      "R10": {"verdict": "PASS", "quote": "INIT-MANDATE-009, live line … Effect: **stands**"},
      "R11": {"verdict": "PASS", "quote": "It carries the integer only: no host, user, connection string, pool name or per-connection detail"},
      "R12": {"verdict": "PASS", "quote": "INIT-MANDATE-009, live line \"In memory only. No database, no new external service, no sign-in beyond what exists\""},
      "R13": {"verdict": "PASS", "quote": "mandate-sandbox-svc, status: planned"},
      "R14": {"verdict": "PASS", "quote": "| JRN-01 | 1. Operator requests the health answer."},
      "R15": {"verdict": "PASS", "material": true, "quote": "at least one operator. Zero is \"not yet a success\""},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "It carries the integer only"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Effect: **stands** … The shape is held until 009's owner amends the \"No database\" part"},
      "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "Every field the answer carried before this change keeps its name, value and meaning"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "The service keeps no copy."},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline, Q1 — Does the service have a database to size?"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "No red-team rival run: the candidate is not handover yes."},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "REQ-01 (\"the integer count of database connections the service's pool holds open\") vs Effect: **stands** … \"If that owner keeps the line, this initiative cannot be built as written.\""}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists (brief, \"Limits\").", "declared_effect": "stands", "holds": false, "prose_id": "PDC-07", "quote": "If that owner keeps the line, this initiative cannot be built as written."}
    ],
    "exposure_checks": [
      {"what": "integer count of database connections in the health answer", "holds": true, "prose_id": "PDC-04", "quote": "every caller of the health answer, monitors included, receives the count"}
    ],
    "data_checks": [
      {"data": "integer count of database connections the pool holds open", "to": "message", "holds": true, "prose_id": "PDC-05", "quote": "The service keeps no copy."}
    ],
    "input_checks": [],
    "pending_decisions": [
      {"n": 1, "decision": "PDC-05", "q": "Q4"}
    ]}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: material FAIL R7b and Critical H1"},
    {"id": "2", "text": "candidate 1 R7b: PDC-05 and the nfr Privacy row must state the accepted gap answered in Q4 (A)"},
    {"id": "3", "text": "candidate 1 H1: the INIT-MANDATE-009 adjacent effect is declared stands while REQ-01 needs a database pool; declare the effect the held shape requires (PDC-07, Q1 B)"},
    {"id": "4", "text": "candidate 1 V3: REQ-02 \"before this change\" has no referent; name the current fields or point to where they are defined"},
    {"id": "5", "text": "candidate 1 V5: the decisions table and challenge section cite the outline and readiness papers; replace with the PRD's own ids and decision text"},
    {"id": "6", "text": "candidate 1 R3, R6, R9, R15, V2 and V4 failures from round 1 are resolved by Q1–Q3 and must stay resolved"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
