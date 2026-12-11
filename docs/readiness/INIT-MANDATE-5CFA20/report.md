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

# Readiness — INIT-MANDATE-5CFA20 — Show the database pool size in the health answer (round 1)

## impact

One candidate (`docs/prd/INIT-MANDATE-5CFA20/1.md`) adds one count field to the existing health answer: the connections the sandbox service's database pool holds. Operators size the database from it. Candidate 1 is not handover-ready: four material rows fail and one critical row fails. Two answers from the Senior Product Manager are not yet in the candidate: Q1 (what the count shows when unreadable) and Q2 (how INIT-MANDATE-009's "No database" line is recorded). Both must be folded in by `/write-prd` revise.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` (status `planned`, stack `python-backend`) is the service that owns the count, so CAP-01 maps to a catalogue service (R13). `pm-notes` and the walk-through are not catalogue services; they are declared in the success measure. No as-built code was mapped.

## questions

Full log: `docs/readiness/INIT-MANDATE-5CFA20/questions.md`.

- **Q1 of 2 — What the operator sees when the pool count cannot be read** (kind `user-visible`, blocks, applies-to 1). Answered **A** (MAN-1626, Senior Product Manager): an unreadable count is marked unavailable and carries no number, not even zero; an empty pool reads zero; the rest of the health answer is still returned. Not yet in the candidate: PDC-06 still reads "Not decided by the PM" (see R9).
- **Q2 of 2 — How INIT-MANDATE-009's "No database" line is recorded** (kind `adjacent-change`, blocks, applies-to 1). Answered **A** (MAN-1627, Senior Product Manager): revise INIT-MANDATE-009's live PRD to narrow the line, and promote that revision before INIT-MANDATE-5CFA20 is promoted. Narrowed line text and the ASM-04 condition are in the decision comment on MAN-1627. Not yet in the candidate: OPQ-01 still says the amendment is "open" (see V2 and pending_decisions).

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-5CFA20/1.md`

`prd_lint.py`: PASS (no findings; handover is not overruled by lint).

**Pass 1 — delivery bar**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "No trigger. The brief gives no date and no trigger" (why-now names the need, no decision) |
| R2 | PASS | yes | "CAP-01 … REQ-01, REQ-02, REQ-03"; "CAP-02 … REQ-04, REQ-05, REQ-06"; every REQ cites a CAP |
| R3 | PASS | yes | REQ-01: "The health answer carries one count: the number of connections the pool holds when the answer is built" (evidence `live`) |
| R4 | PASS | yes | negative-paths table covers error, empty, unavailable, unauthorized, partial; "waiting is N/A … nothing waits for a person" |
| R5 | PASS | yes | "Every other caller of the health answer: can read the pool's connection count and nothing more (PDC-03)" |
| R6 | FAIL | yes | CTR-01 consumer: "every caller of the health answer, operators included". A person is named as the consumer; no service or external system is named |
| R7 | PASS | no | nfr: "Security … Reliability … Performance: N/A … Observability … Privacy … Migration … Rollback … Operations: N/A" — all eight areas present with a why |
| R7a | PASS | yes | "Untrusted input: none; the health answer takes no input from callers." |
| R7b | FAIL | yes | "Where the count lands: `pm-notes`, counted by hand by the walk-through facilitator. No new data flow." — kept beyond the request, but `data_flows` is `[]` and nfr says "Data flows: none" |
| R8 | PASS | yes | ASM-01…ASM-04 each carry evidence, dependent REQs, default if false, confirm-by, status; kill assumption ASM-02 is confirmed "before the prd gate" |
| R9 | FAIL | yes | PDC-06 "What the count shows when it cannot be read …": "Not decided by the PM. … readiness may put it to the PM". A guess-point recorded as a decision, not an `OPQ-*` with owner, blocking, required-by, default |
| R10 | PASS | yes | "Adjacent line, INIT-MANDATE-009 constraints … Effect: **reversed in part** (PDC-02)" |
| R11 | PASS | yes | "Routes and field names belong to the spec." REQ text names no route, layout or framework |
| R12 | PASS | yes | JRN-02 (caller during unavailable count) and the 009 adjacent line are not in the brief |
| R13 | PASS | no | CAP-01 → `mandate-sandbox-svc` (config/service-catalog-drivestream-lab.yaml) |
| R14 | PASS | yes | CAP-01 and CAP-02 each list JRN-01, JRN-02; both journeys defined |
| R15 | FAIL | yes | "each operator who takes part reads the database pool size from the health answer, unaided, on their first call". The counted thing is an operator's action (passes), but it is a walk-through check that the field is readable, which is an acceptance test ("works in a staff check"), not an outcome for the operator (sizing the database) |

Material FAILs: 4 (R6, R7b, R9, R15).

**Pass 2 — consistency**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01…REQ-06 state observable results, not design |
| V2 | PASS | none | "Adjacent line, INIT-MANDATE-009 constraints … reversed in part (PDC-02)" — named in non-goals and decisions, so it passes the rule. Live 009 line still reads "In memory only. No database, no new external service, no sign-in beyond what exists (brief, \"Limits\")" (docs/prd/INIT-MANDATE-009.md:116); the amendment the answer requires is the revise recorded under pending_decisions |
| V3 | FAIL | critical | REQ-06: "The conditions for reaching it are the same as before this work". The referent (who can reach the answer today) is not defined in this PRD, and ASM-03 says it is unknown. A spec would guess who can see a user-visible endpoint |
| V4 | PASS | none | success "Failed if fewer than half do, and the field is then removed (PDC-04)" agrees with the success threshold; nfr Rollback agrees with "nothing is stored" |
| V5 | FAIL | should-fix | decisions source: `outline, "Which shape does the job?" (Q2)`; intent: "Source: the brief (MAN-1615) and the outline". Walk-time papers and an issue id are cited as the source of decisions |
| V6 | N/A | none | no red team run: candidate is not handover yes |

Critical count: 1 (V3).

**Pass 3 — manifest honesty**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | Each declared item judged against prose: adjacent "reversed-in-part" holds (PDC-02); exposure "every caller … not only operators" holds (PDC-03); `success.counted_by: actor` holds (success-measure "Actor: operators"); `kills_shape` on ASM-02 holds (ASM-02 "Kill: …"); negative-path cites hold (REQ-02, REQ-03, REQ-04, REQ-06); nfr areas match the prose |

**Handover: no** — material FAILs 4 (R6, R7b, R9, R15); critical FAILs 1 (V3); pending owner decision PDC-02 / Q2 (see manifest).

### Comparison

| n | Handover | Material FAIL | Critical | Pending decisions |
|---|---|---|---|---|
| 1 | no | 4 (R6, R7b, R9, R15) | 1 (V3) | PDC-02 (Q2, answered A, not yet folded in) |

## red-team

Not run. The red team runs only for a lone handover-yes candidate (SKILL § Red team). Candidate 1 is handover no.

## recommendation

Recommend **revise** of candidate 1. Reasons:

1. candidate 1 is handover no: R6, R7b, R9 and R15 FAIL material, and V3 FAILs critical (see eval).
2. Q1 (MAN-1626, answer A) is not yet a decision in candidate 1: PDC-06 must become a decided row with the answer folded in, and its R9 guess-point must be resolved (R9, PDC-06).
3. Q2 (MAN-1627, answer A) is not yet in candidate 1: OPQ-01 still calls the 009 amendment "open". The revise must record that 009 is revised and promoted before candidate 1 is promoted (V2, PDC-02).

## Note on the fold-in

`/write-prd` revise, round 2, must:
- fix R6 (name the consumer as a service or external system, or name the health answer's callers as a service), R7b (declare the walk-through `pm-notes` tally in `data_flows`, or remove it), R9 (turn PDC-06 into a decided row, or an OPQ), R15 (make the measure an outcome for the operator, not a walk-through check), V3 (define who can reach the health answer today in REQ-06), V5 (drop walk-time citations from the decisions source column).
- fold in Q1 (PDC-06 becomes unavailable, not zero, and empty reads zero) and Q2 (OPQ-01 becomes a revise of 009 before promotion).

## manifest

```json
{
  "id": "INIT-MANDATE-5CFA20",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-5CFA20/1.md",
    "docs/readiness/INIT-MANDATE-5CFA20/questions.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/ids.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "No trigger. The brief gives no date and no trigger"},
      "R2": {"verdict": "PASS", "quote": "CAP-01 … REQ-01, REQ-02, REQ-03"},
      "R3": {"verdict": "PASS", "quote": "The health answer carries one count: the number of connections the pool holds when the answer is built"},
      "R4": {"verdict": "PASS", "quote": "waiting is N/A … nothing waits for a person"},
      "R5": {"verdict": "PASS", "quote": "Every other caller of the health answer: can read the pool's connection count and nothing more (PDC-03)"},
      "R6": {"verdict": "FAIL", "material": true, "quote": "every caller of the health answer, operators included"},
      "R7": {"verdict": "PASS", "material": false, "quote": "Performance: N/A … Operations: N/A"},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none; the health answer takes no input from callers."},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "Where the count lands: pm-notes, counted by hand by the walk-through facilitator. No new data flow."},
      "R8": {"verdict": "PASS", "material": true, "quote": "ASM-02 … Platform engineer, before the prd gate"},
      "R9": {"verdict": "FAIL", "material": true, "quote": "Not decided by the PM. … readiness may put it to the PM"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Effect: reversed in part (PDC-02)"},
      "R11": {"verdict": "PASS", "material": true, "quote": "Routes and field names belong to the spec."},
      "R12": {"verdict": "PASS", "material": true, "quote": "JRN-02: A caller calls the health answer while the pool cannot report its count"},
      "R13": {"verdict": "PASS", "material": false, "quote": "CAP-01 → mandate-sandbox-svc (config/service-catalog-drivestream-lab.yaml)"},
      "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 … JRN-01, JRN-02"},
      "R15": {"verdict": "FAIL", "material": true, "quote": "each operator who takes part reads the database pool size from the health answer, unaided, on their first call"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 … The health answer carries one count"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent line, INIT-MANDATE-009 constraints … reversed in part (PDC-02)"},
      "V3": {"verdict": "FAIL", "severity": "critical", "quote": "The conditions for reaching it are the same as before this work"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "Failed if fewer than half do, and the field is then removed (PDC-04)"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline, \"Which shape does the job?\" (Q2)"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "no red team run: candidate is not handover yes"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "Effect: reversed in part (PDC-02); exposure every caller … not only operators (PDC-03)"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists", "declared_effect": "reversed-in-part", "holds": true, "prose_id": "PDC-02", "quote": "Effect: **reversed in part** (PDC-02)"}
    ],
    "exposure_checks": [
      {"what": "the database pool's connection count in the health answer", "holds": true, "prose_id": "PDC-03", "quote": "every caller of the health answer sees the count and nothing more"}
    ],
    "data_checks": [],
    "input_checks": []}
  ],
  "pending_decisions": [
    {"n": 1, "decision": "PDC-02", "q": "Q2"}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: R6, R7b, R9 and R15 FAIL material; V3 FAILs critical"},
    {"id": "2", "text": "Q1 answered A (MAN-1626) is not yet a decision in candidate 1: PDC-06 (R9) must become a decided row with the answer folded in"},
    {"id": "3", "text": "Q2 answered A (MAN-1627) is not yet in candidate 1: OPQ-01 and PDC-02 must record that 009 is revised and promoted before candidate 1 is promoted"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
