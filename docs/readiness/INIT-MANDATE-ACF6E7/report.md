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

# Readiness — INIT-MANDATE-ACF6E7, round 1

## impact

One candidate (candidate 1: "The health answer names the service"). Its job: an operator who calls the health route identifies the answering service on the first read of the health answer. Handover is **no**. Two material FAILs (R6, R8), one Critical (V3), and one should-fix (V5). Two owner questions were asked and answered (Q1 scope, Q2 success). Both answers must be folded into the PRD before a rerun.

## grounding

Catalogue seams only (who might care). Not as-built.

- `mandate-sandbox-svc` (catalogue status `planned`) owns the health answer; `mandate-sandbox-devs` is the team that owns the parser check.
- The route state is taken from the answer to Q1 (MAN-1347): the route is built on `develop`, not on `main`. This review did not verify it; the answer is recorded in `questions.md`.

## questions

Full bodies and answers are in `docs/readiness/INIT-MANDATE-ACF6E7/questions.md`.

| Q | Question | Owner | Blocks | Answer |
|---|---|---|---|---|
| Q1 | Does the health route exist today? | scope (Senior PM, MAN-1347) | yes | C, own words: built on `develop`, not on `main`; scope stays as written (one `service` field added to the existing answer); REQ-03 must state both current bodies from `develop`. Confidence medium. |
| Q2 | How is the kill assumption confirmed? | success (Senior PM, MAN-1348) | no | A: a spike before the prd gate at the next walk-through; falsified if fewer than half of the observed operators read the name first. |

Only two questions were asked. The round's total stays at 3 as set on Q1; no third owner decision is open. The logged bodies of Q1 and Q2 were reworded to pass `ask.py` (named ids, bold lines, meta block). The answers are unchanged.

## eval

### Candidate 1

**Pass 1 — delivery bar (R1–R15)**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | job: "Identify which service answered a health check on the first read of the health answer."; why-now: "Harm if nothing ships: low, to operators, who keep looking the name up elsewhere." |
| R2 | PASS | yes | CAP-01 → REQ-01, REQ-02, REQ-03; each cites CAP-01. |
| R3 | PASS | yes | REQ-01: "The answer body carries a `service` field whose value is `mandate-sandbox-svc`", evidence live. |
| R4 | PASS | yes | error: "this work adds no failure path"; empty: "the name is a fixed value"; each N/A has a reason. |
| R5 | PASS | yes | actors: Operator, Every caller of the health route, Parsers of the health answer, Walk-through facilitator. |
| R6 | **FAIL** | yes | CTR-01 consumer: "every caller of the health route, including strict parsers". Operators are persons, and a person is not a contract party. |
| R7 | PASS | yes | all eight areas specified or N/A with why, e.g. "Reliability: N/A. The field adds no state, no store and no dependency." |
| R7a | PASS | yes | "The name is the service's own catalogue name, not caller input, so no untrusted input is rendered." |
| R7b | PASS | yes | "nothing is sent beyond the health answer (no data flow)"; `data_flows` is empty. |
| R8 | **FAIL** | yes | ASM-01 is a kill assumption; evidence "assumed"; confirm by "product-manager, at release". Confirmation after the prd gate. Q2 is answered (spike) but not yet in the PRD. |
| R9 | PASS | yes | OPQ-01: owner PM, blocking no, required by spec, with a default. |
| R10 | PASS | yes | "Adjacent lines: none. ... neither has a line that constrains the health answer." |
| R11 | PASS | yes | REQ-01 names the body field decided at PDC-01; no layout, storage, route or framework. |
| R12 | PASS | yes | JRN-01; parsers actor: "clients that read the body strictly; a new body field may affect them (ASM-02)". |
| R13 | PASS | no | `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` (status `planned`); see Q1. |
| R14 | PASS | yes | CAP-01 → JRN-01; JRN-01 defined. |
| R15 | PASS | yes | operators; counted "operator reads of the health answer in the window"; threshold "at least 80%"; window "within 30 days of release"; lands in pm-notes. |

Material FAILs: 2 (R6, R8).

**Pass 2 — consistency (V1–V6)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01 names the body field chosen at PDC-01; it is a shape, not a control or layout. |
| V2 | PASS | none | INIT-MANDATE-009: "Today `mandate-sandbox-svc` has a health check ... and stores nothing" does not conflict with this work. INIT-MANDATE-001 concerns fx-api and fx-web. |
| V3 | **FAIL** | critical | REQ-03: "Every other part of the health answer is as it was before this work". The PRD never states the current answer, so the spec would guess what to keep. Q1 (MAN-1347) adds that the simple and `?detailed=true` answers both need the field; the PRD mentions neither. |
| V4 | PASS | none | `data_flows` empty and nfr privacy agree; `counted_by` actor and `lands_in` pm-notes agree with nfr observability. |
| V5 | **FAIL** | should-fix | decisions cite "outline, ... (Q1)" and "(Q2)"; the challenge table cites "from the outline"; constraints cite "(brief MAN-1334)"; the decision sources cite Senior PM issues MAN-1339, MAN-1340, MAN-1342. These are walk-time papers and outside-repo references. |
| V6 | N/A | none | This candidate is not a red-team rival. |

Critical count: 1 (V3).

**Pass 3 — manifest honesty (H1)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | PDC-02 / REQ-02: the exposure "every caller ... including callers who did not enter it" holds; ASM-01 and ASM-02 `kills_shape`/`evidence` agree with their prose; `counted_by` agrees with the success measure. |

**Handover:** **no**. Material FAILs 2, Critical 1, lint clean. The `readiness-confirmer-is-a-role` check also fails on ASM-02 (see findings below), so the outcome is `findings`.

**Lint.** `prd_lint.py` on `docs/prd/INIT-MANDATE-ACF6E7/1.md`: PASS, no findings.

### Findings for write-prd (no owner decision needed)

1. **R8 (ASM-01).** Add the spike answered in Q2 (MAN-1348) to the assumption: the walk-through facilitator observes operators and records whether the service name is read first; falsified below half. Change `confirm_by` to the spike and the prd gate. Remove "at release" as the confirmation point. The kill test (PDC-03, after release) stays as the post-release check.
2. **V3 (REQ-03) and Q1 fold-in.** State the current health answer in REQ-03 and cite where it is defined: the simple answer, and the `?detailed=true` answer, both from `develop` (MAN-1347 reports them as `{"status":"ok"}` and the detailed postgres/redis answer; the PRD must cite them itself). Add the field to both variants in REQ-01 and CTR-01. Keep "no new endpoint".
3. **R6 (CTR-01).** Change the consumer to the client systems that call the route, including strict parsers. Operators read the body as an actor in JRN-01, not as a contract party.
4. **ASM-02 confirmer (Mandate policy `readiness-confirmer-is-a-role`).** `confirm_by.who` names the team `mandate-sandbox-devs`, which is not a pin role. Name a pin role (proposed: `tech-lead`), keeping stage "prd-gate and before release". The handover stays `findings` until fixed.
5. **V5 citations.** Remove "outline", bare Q1–Q4, Senior PM issue IDs and "brief MAN-1334" from decision sources and constraints. Cite each decision by its id and the owner's answer text only.

### Comparison

Single candidate; no comparison. Candidate 1 is not promotable this round.

### Recommendation

`revise`, candidate 1, outcome `findings`, next `write-prd`.

1. candidate 1 is handover no: material FAILs R6 and R8, Critical V3 on REQ-03.
2. R8: ASM-01 is a kill assumption with evidence "assumed", confirmed only at release; Q2 is answered (spike before the prd gate) and not yet folded in.
3. V3: REQ-03 refers to the health answer "as it was before this work" with no stated referent; Q1 (MAN-1347) says the route is built on `develop`, so both current bodies must be stated and the field applies to both.
4. R6: CTR-01's consumer includes operators, who are persons.
5. ASM-02's confirmer is the team `mandate-sandbox-devs`, which the Mandate policy does not allow; the outcome is `findings`.
6. V5: the decisions and constraints cite the outline, bare Q1–Q4, the Senior PM issues and the brief; these are walk-time citations.

## red-team

Not run. The red team runs only for a lone handover-yes candidate. Candidate 1 is handover no, so `red_team` is null and no rival is named.

## manifest

```json
{
  "id": "INIT-MANDATE-ACF6E7",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-ACF6E7/1.md",
    "docs/outline/INIT-MANDATE-ACF6E7.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-ACF6E7/questions.md",
    "prayog-skills/delivery-contract.yaml"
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
        "R6": {"verdict": "FAIL", "material": true, "quote": "CTR-01 consumer: \"every caller of the health route, including strict parsers\""},
        "R7": {"verdict": "PASS", "material": true, "quote": "\"Reliability: N/A. The field adds no state, no store and no dependency.\""},
        "R7a": {"verdict": "PASS", "material": true, "quote": "\"The name is the service's own catalogue name, not caller input, so no untrusted input is rendered.\""},
        "R7b": {"verdict": "PASS", "material": true, "quote": "\"nothing is sent beyond the health answer (no data flow)\""},
        "R8": {"verdict": "FAIL", "material": true, "quote": "ASM-01: evidence \"assumed\"; confirm by \"product-manager, at release\"; kills_shape true"},
        "R9": {"verdict": "PASS", "material": true, "quote": "OPQ-01 | PM | no | spec | default"},
        "R10": {"verdict": "PASS", "material": true, "quote": "\"Adjacent lines: none.\""},
        "R11": {"verdict": "PASS", "material": true, "quote": "REQ-01: \"The answer body carries a `service` field\""},
        "R12": {"verdict": "PASS", "material": true, "quote": "\"clients that read the body strictly; a new body field may affect them (ASM-02)\""},
        "R13": {"verdict": "PASS", "material": false, "quote": "catalogue: mandate-sandbox-svc, status: planned"},
        "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 → JRN-01; JRN-01 defined"},
        "R15": {"verdict": "PASS", "material": true, "quote": "\"operator reads of the health answer in the window\"; threshold \"at least 80%\"; window \"within 30 days of release\"; lands_in pm-notes"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01: body field chosen at PDC-01"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009: \"Today `mandate-sandbox-svc` has a health check\"; no conflict"},
        "V3": {"verdict": "FAIL", "severity": "critical", "quote": "REQ-03: \"Every other part of the health answer is as it was before this work\""},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "\"data_flows\": []; nfr privacy \"nothing is sent beyond the health answer\"; lands_in pm-notes"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "decisions: \"outline, ... (Q1)\"; constraints: \"(brief MAN-1334)\""},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "candidate is not a red-team rival"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "PDC-02 / REQ-02: exposure \"every caller ... including callers who did not enter it\" holds; ASM-01, ASM-02 kills_shape and evidence agree with prose"}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "the service name mandate-sandbox-svc in every health answer", "holds": true, "prose_id": "REQ-02", "quote": "\"The `service` field is present in the answer; the caller has to ask for nothing\""}
      ],
      "data_checks": [],
      "input_checks": [],
      "pending_decisions": [
        {"n": 1, "decision": "ASM-01", "q": "Q2"}
      ]
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no: material FAILs R6 and R8, Critical V3 on REQ-03"},
      {"id": "2", "text": "R8: ASM-01 is a kill assumption with evidence assumed, confirmed at release; Q2 is answered (spike before the prd gate) and not yet folded in"},
      {"id": "3", "text": "V3: REQ-03 refers to the health answer as it was before this work with no stated referent; Q1 says the route is built on develop, so both current bodies must be stated"},
      {"id": "4", "text": "R6: CTR-01 consumer includes operators, who are persons"},
      {"id": "5", "text": "candidate 1 ASM-02 names the team mandate-sandbox-devs as confirmer, which is not a pin role, so the outcome is findings"},
      {"id": "6", "text": "V5: decisions and constraints cite the outline, bare Q1–Q4, Senior PM issues and the brief"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
