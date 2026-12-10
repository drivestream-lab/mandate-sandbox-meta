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

# Readiness report — INIT-MANDATE-E5DB73 (round 2)

## impact

Operators of `mandate-sandbox-svc` cannot tell which build runs; its health answer says only that the service is up. Candidate 1 adds the release tag the service was built from as one field of that answer. The affected parties are the operators of one service and every caller who can reach its health answer with no sign-in.

## grounding

Catalogue seams only, not as-built code. `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` (stack `python-backend`, status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`). Candidate 1's seams name `mandate-sandbox-devs` as the owner of the new field.

## questions

| Q | Question | Kind | Owner | Answer | Log |
|---|---|---|---|---|---|
| Q1 of 1 | What does the tag field show when no release tag can be shown? | user-visible | product-manager (Senior Product Manager, MAN-1097) | A: the tag field reads "unknown" for both an unreadable tag and a build with no tag; the up/down answer is unchanged | `questions.md` |

Q1 is folded into candidate 1: REQ-02, the "empty" negative path, PDC-04 and the open-questions section now all say "unknown". No question is open this round and none is asked in this run.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-E5DB73/1.md`

`prd_lint.py`: PASS (no findings).

#### R1–R15 (delivery bar)

| ID | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | `## why-now`: "The trigger is verify walk 2ea8976d, which found that operators cannot tell which build runs." Job, shapes considered and why-now are all present. |
| R2 | yes | PASS | `CAP-01 ... JRN-01`; REQ-01 to REQ-04 each cite CAP-01. |
| R3 | yes | PASS | REQ-01: "The answer carries the release tag the service was built from, as one field beside its existing fields" (evidence `live`). Each REQ has a condition, an observable result and an evidence type. |
| R4 | yes | PASS | `## negative-paths`, `empty` row: "The answer still says the service is up; the tag reads unknown; no other tag is shown". `waiting`: "N/A: the answer makes no new call while it waits." Error, unavailable, repeat, unauthorized and partial are each covered. |
| R5 | yes | PASS | `## actors`: "Release pipeline of `mandate-sandbox-svc`: records the release tag each build is made from"; operator reads the tag (REQ-01); every caller who reaches the answer receives it (PDC-02). |
| R6 | yes | PASS | `## contracts`: "No new boundary: the health answer gains one field; no new endpoint, route, consumer or external service is added." |
| R7 | yes | PASS | `## nfr`: security, reliability, observability, privacy, rollback specified; performance, migration, operations N/A with one shared why. |
| R7a | yes | PASS | `## nfr` Security: "Untrusted input: none, since the health answer reads no caller input." No REQ shows back, stores or forwards caller input. |
| R7b | yes | FAIL | `## actors`: the release pipeline "records the release tag each build is made from, so the running service can read its own tag". The tag therefore moves from the pipeline to the running service (REQ-01, ASM-01). The manifest declares `data_flows: []`, and `## nfr` Privacy says the tag "is stored nowhere new". This flow is implied by the REQs and is not declared. Material: yes (a data flow). |
| R8 | yes | PASS | `## assumptions`: ASM-01 evidence "none", `kills_shape` true, default stated, confirm-by "`platform-engineer`, at the prd gate", status open. ASM-02 confirm-by "product-manager, at release". Both confirmers are pin roles. |
| R9 | yes | PASS | `## open-questions`: "None. The one open question on the tag field is decided (PDC-04, REQ-02)." The waiting-state guess-point is carried by ASM-01. |
| R10 | yes | PASS | `## non-goals`: "Adjacent lines: none. `INIT-MANDATE-001` has no line this change touches. `INIT-MANDATE-009` ... those constraints stand and this change keeps them." |
| R11 | yes | PASS | REQ text states observable results only; no route, storage or framework in REQ text. |
| R12 | yes | PASS | REQ-02 (tag unreadable or absent: service still up, tag reads unknown) is not in the brief or the outline. |
| R13 | no | PASS | Catalogue: `mandate-sandbox-svc` is listed; CAP-01 maps to it. |
| R14 | yes | PASS | `CAP-01 | ... | JRN-01`; `JRN-01` is defined in `## journeys`. |
| R15 | yes | PASS | `## success-measure`: counted "operator build checks in the release where the operator reads the release tag from the health answer without asking"; threshold "at least 9 of 10"; window "the release window"; lands in release notes. The counted thing is the operator's action. |

Material FAIL count: 1 (R7b).

#### V1–V6 (consistency)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | PASS | REQ texts are requirements, not a design. |
| V2 | critical | PASS | Live PRDs read: `INIT-MANDATE-009` constraints ("In memory only. No database, no new external service, no sign-in beyond what exists") are not contradicted by any line of the candidate. `INIT-MANDATE-001` concerns a different service. No in-flight `supersedes` names this initiative. |
| V3 | critical | PASS | Vague-list scan: one hit, "as it is today" (`## nfr` Rollback). Its referent is defined in `## intent` ("Today the health answer ... says only that the service is up"). No other hits. |
| V4 | critical | FAIL | `form: compact` says "nothing stored or sent anywhere new"; `## nfr` Privacy says the tag "is stored nowhere new"; Rollback says "nothing persists". `## actors` says the release pipeline "records the release tag each build is made from", and `data_flows` is empty. The sections disagree on whether the tag is stored. |
| V5 | should-fix | FAIL | `## decisions` Source cells: PDC-01 to PDC-03 "outline stage, ..." and PDC-04 "readiness stage, ...". Outline and readiness are walk-time papers. The manifest also cites bare question ids (`"outline_questions": ["Q1","Q2","Q3"]`, `"q": "Q1"`). This was round 1's V5 finding and is still open. |
| V6 | critical | N/A | No red team: candidate 1 is handover no, so the red team does not run this round. |

#### H1 (manifest honesty)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | PASS | `exposures`: "release tag of the running build, in the health answer" for "every caller who reaches the health answer, with no sign-in" matches PDC-02 and REQ-04. `data_flows: []` and `untrusted_input: []` agree with the prose as written; the contradiction about storage is recorded under R7b and V4, where the prose itself disagrees. `success.counted_by: actor` matches the success-measure prose. ASM-01 and ASM-02 flags match their prose. `negative_paths` match the table. |

#### Counts and handover

- Material FAIL: 1 (R7b). Critical FAIL: 1 (V4). Should-fix FAIL: 1 (V5).
- Lint: clean. Handover: **no**.
- Round 1 findings: R4, R5, R8, R9 and V4 (REQ-02 against OPQ-01) are folded and now PASS. V5 is still open.

### Comparison

Only candidate 1 was scored; no comparison table applies.

## red-team

Not run. Candidate 1 is handover no, so the red team does not apply this round (run-readiness § Red team: only a lone handover-yes candidate).

## recommendation

**Recommend `revise`, n = 1.** Candidate 1 is handover no on R7b and V4, and V5 from round 1 is still open.

1. Candidate 1 is handover no: R7b is a material FAIL and V4 a critical FAIL. The release pipeline records the tag (`## actors`), while `form: compact`, the Privacy row, the Rollback row and `data_flows: []` say nothing is stored or persists (rows cited above).
2. The round 1 findings R4, R5, R8, R9 and V4 (REQ-02 against OPQ-01) are folded and pass. Q1 is folded into REQ-02, the empty path and PDC-04.
3. V5 is still open from round 1: the PDC-01 to PDC-04 Source cells cite "outline stage" and "readiness stage", which are walk-time papers.

Fixes for write-prd: state whether the pipeline's record of the release tag already exists. If it does, say so in `form`, Privacy and Rollback, and declare the pipeline-to-service tag flow in `data_flows` (where it goes, who sees it, how long it is kept, its basis). If it is new, declare it as new storage and correct `form: compact` and Rollback to match. Replace the Source cells with each decision's own reason, and drop the outline and readiness stage names and bare Q-numbers from the decisions and manifest.

## manifest

```json
{
  "id": "INIT-MANDATE-E5DB73",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R4", "R5", "R8", "R9", "V4", "V5"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-E5DB73/1.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-E5DB73/questions.md",
    "docs/readiness/INIT-MANDATE-E5DB73/report.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "why-now: \"The trigger is verify walk 2ea8976d, which found that operators cannot tell which build runs.\""},
      "R2": {"verdict": "PASS", "quote": "CAP-01 ... JRN-01; REQ-01 to REQ-04 cite CAP-01"},
      "R3": {"verdict": "PASS", "quote": "REQ-01: \"The answer carries the release tag the service was built from, as one field beside its existing fields\""},
      "R4": {"verdict": "PASS", "material": true, "quote": "negative-paths empty: \"The answer still says the service is up; the tag reads unknown; no other tag is shown\"; waiting: \"N/A: the answer makes no new call while it waits\""},
      "R5": {"verdict": "PASS", "material": true, "quote": "actors: \"Release pipeline of `mandate-sandbox-svc`: records the release tag each build is made from\""},
      "R6": {"verdict": "PASS", "material": true, "quote": "contracts: \"No new boundary: the health answer gains one field\""},
      "R7": {"verdict": "PASS", "material": true, "quote": "nfr: \"Other areas N/A: performance, migration and operations\""},
      "R7a": {"verdict": "PASS", "material": true, "quote": "nfr Security: \"Untrusted input: none, since the health answer reads no caller input.\""},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "actors: \"records the release tag each build is made from\" vs data_flows: [] and nfr Privacy: \"stored nowhere new\""},
      "R8": {"verdict": "PASS", "material": true, "quote": "assumptions ASM-01 confirm-by \"`platform-engineer`, at the prd gate\"; evidence none; kills_shape"},
      "R9": {"verdict": "PASS", "material": true, "quote": "open-questions: \"None. The one open question on the tag field is decided (PDC-04, REQ-02).\""},
      "R10": {"verdict": "PASS", "material": true, "quote": "non-goals: \"Adjacent lines: none. `INIT-MANDATE-001` has no line this change touches.\""},
      "R11": {"verdict": "PASS", "material": true, "quote": "REQ-01: \"as one field beside its existing fields\""},
      "R12": {"verdict": "PASS", "material": true, "quote": "REQ-02: \"The answer still reports that the service is up, and the tag field reads unknown\""},
      "R13": {"verdict": "PASS", "material": false, "quote": "config/service-catalog-drivestream-lab.yaml: mandate-sandbox-svc"},
      "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 | ... | JRN-01; JRN-01 defined in ## journeys"},
      "R15": {"verdict": "PASS", "material": true, "quote": "success-measure: \"operator build checks ... reads the release tag ... without asking\"; \"at least 9 of 10\"; \"the release window\""},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ texts are requirements, not design"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009 constraints: \"In memory only. No database, no new external service, no sign-in beyond what exists\"; not contradicted"},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "one hit, \"as it is today\" (nfr Rollback), referent defined in intent"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "form: \"nothing stored or sent anywhere new\"; nfr Privacy: \"stored nowhere new\"; actors: \"records the release tag each build is made from\""},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "decisions PDC-01 Source \"outline stage, ...\"; PDC-04 Source \"readiness stage, ...\"; manifest \"outline_questions\": [\"Q1\",\"Q2\",\"Q3\"]"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "no red team: candidate 1 is handover no"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "exposures PDC-02 holds; data_flows [] and untrusted_input [] agree with prose; success.counted_by actor matches prose"}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "release tag of the running build, in the health answer", "holds": true, "prose_id": "PDC-02", "quote": "Every caller who reaches the health answer sees the tag, with no sign-in (PDC-02)."}
    ],
    "data_checks": [],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": null,
  "red_team_skip": null,
  "promote_decision": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: R7b material FAIL; V4 critical FAIL (release pipeline records the tag; form, Privacy, Rollback and data_flows say nothing is stored)"},
    {"id": "2", "text": "candidate 1: round 1 findings R4, R5, R8, R9 and V4 are folded and PASS; Q1 folded into REQ-02, the empty path and PDC-04"},
    {"id": "3", "text": "candidate 1: V5 still open from round 1: PDC-01 to PDC-04 Source cells cite outline and readiness stages"}
  ]},
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
