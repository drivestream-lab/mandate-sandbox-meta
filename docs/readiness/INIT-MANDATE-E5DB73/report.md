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

# Readiness report — INIT-MANDATE-E5DB73 (round 4)

## impact

Operators of `mandate-sandbox-svc` cannot tell which build runs; its health answer says only that the service is up. Candidate 1 adds the release tag the running service was built from as one field of that answer. The affected parties are the operators of one service and every caller who can reach its health answer with no sign-in.

## grounding

Catalogue seams only, not as-built code. `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` (stack `python-backend`, status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`). Candidate 1's seams name `mandate-sandbox-devs` as owner of the new field and `platform-engineer` for the ASM-01 check.

## questions

No question is asked in this run. Q1 (answered: the tag field reads "unknown" for an unreadable tag and for a build with no tag) stays folded into REQ-02, the empty negative path, PDC-04 and the open-questions section.

PDC-05 (the handling of a value that is not a plain release string) is derived from PDC-04: a value that cannot be shown as a release reads "unknown", which is the owner's answer to "no release tag can be shown". The owner's Q1 reason, that a commit in the release-tag field could be read as a release, points the same way. So no owner decision is open here. The three open findings are rules and wording the spec must state, and they go to write-prd as fixes.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-E5DB73/1.md`

`prd_lint.py`: PASS (no findings).

#### R1–R15 (delivery bar)

| ID | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | `## why-now`: "The trigger is verify walk 2ea8976d, which found that operators cannot tell which build runs." Job and shapes considered present. |
| R2 | yes | PASS | `CAP-01 ... JRN-01`; REQ-01 to REQ-04 each cite CAP-01. |
| R3 | yes | PASS | REQ-01: "The answer carries the release tag the service was built from, as one field beside its existing fields" (evidence `live`). Each REQ has a condition, an observable result and an evidence type. |
| R4 | yes | PASS | `## negative-paths`: empty row "The answer still says the service is up; the tag reads unknown; no other tag is shown"; error, unavailable, repeat, unauthorized and partial covered. Waiting: "N/A: the answer makes no new call while it waits." The N/A rests on ASM-01, which the candidate says it would reopen. |
| R5 | yes | PASS | `## actors`: operator reads the tag (REQ-01); "Every caller who can reach the health answer, with no sign-in" receives it (PDC-02). |
| R6 | yes | PASS | `## contracts`: "No new boundary: the health answer gains one field; no new endpoint, route, consumer or external service is added." The contradiction with `## nfr` is scored under V4. |
| R7 | yes | PASS | `## nfr`: security, reliability, observability, privacy, rollback specified; performance, migration, operations N/A with one shared why. |
| R7a | yes | PASS | `## nfr` Security: "A plain release string is shown as text, never as markup; any other value is not shown and the field reads unknown (PDC-05, applying PDC-04)." `untrusted_input`: handling "validated", decision PDC-05. Handling is stated in both places. The rule's terms are scored under V3 and V4. |
| R7b | yes | PASS | `data_flows: []`; nfr Privacy: "stored nowhere new"; Rollback: "nothing persists". |
| R8 | yes | PASS | `## assumptions`: ASM-01 evidence "none", `kills_shape` true, confirm-by "`platform-engineer`, at the prd gate"; ASM-02 evidence "assumed", confirm-by "product-manager, at release". Both confirmers are pin roles. |
| R9 | yes | PASS | `## open-questions`: "None. The one open question on the tag field is decided (PDC-04, REQ-02)." The waiting guess-point is carried by ASM-01. |
| R10 | yes | PASS | `## non-goals`: "Adjacent lines: none. `INIT-MANDATE-001` has no line this change touches." |
| R11 | yes | PASS | REQ-01 result: "as one field beside its existing fields"; no route, storage, layout or framework in REQ text. |
| R12 | yes | PASS | REQ-02 (tag unreadable or absent: service still up, tag reads unknown) is a negative path not in the brief. |
| R13 | no | PASS | `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` listed; CAP-01 maps to it. |
| R14 | yes | PASS | `CAP-01 | ... | JRN-01`; `JRN-01` defined in `## journeys`. |
| R15 | yes | PASS | `## success-measure`: counted "operator build checks in the release where the operator reads the release tag from the health answer without asking"; threshold "at least 9 of 10"; window "the release window"; counted by hand into pm-notes. The counted thing is the operator's action. |

Material FAIL count: 0.

#### V1–V6 (consistency)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | PASS | REQ texts state observable results; the health answer and "one field" are the shape the owner decided (PDC-01). |
| V2 | critical | PASS | `INIT-MANDATE-009`: "In memory only. No database, no new external service, no sign-in beyond what exists." The candidate stores nothing and keeps those constraints, so it is not contradicted. `INIT-MANDATE-001` concerns a different service. No in-flight `supersedes` names this initiative. Note for write-prd: the non-goals line says 009 "describes the service's existing health check"; 009 mentions the health check only in its intent, and its constraints are the notes feature's. Correct the citation when folding. |
| V3 | critical | FAIL | `## nfr` Security: "A plain release string is shown as text, never as markup; any other value is not shown and the field reads unknown." "Plain release string" is defined nowhere in the candidate; PDC-05 repeats the term without a rule. An engineer would have to guess which tag values show and which read "unknown" (for example `v1.4.0` against `v1.4.0 beta`). That is the operator-visible outcome of the field, so spec would guess a user-visible outcome. |
| V4 | critical | FAIL | `## nfr` Security: "the release tag, which the release build supplies (another system)". `## contracts`: "No new boundary: ... no new endpoint, route, consumer or external service is added." `## assumptions` ASM-01: "The running service can read the release tag it was built from". The sections disagree on whether the tag's source is a separate system (a boundary) or the service's own build (no boundary). |
| V5 | should-fix | FAIL | Manifest `"outline_questions": ["Q1", "Q2", "Q3"]`; `decisions` PDC-01 to PDC-04 carry `"source_stage"` (`outline`, `readiness`) and bare `"q": "Q1"` to `"Q3"`. The prose Source cells quote the question text and are fixed. The manifest is not. Fourth round this row fails (rounds 1, 2, 3, 4). |
| V6 | critical | N/A | No red team: candidate 1 is handover no. |

#### H1 (manifest honesty)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | PASS | `exposures`: PDC-02 holds (REQ-04, `## actors`). `adjacent: []` and `data_flows: []` agree with prose. `untrusted_input`: "validated" agrees with the nfr Security rule (PDC-05). `success.counted_by: actor` matches the success-measure prose. `kills_shape` flags match the ASM prose. `negative_paths` match the table. `nfr.areas` match the nfr section. |

#### Counts and handover

- Material FAIL: 0. Critical FAIL: 2 (V3, V4). Should-fix FAIL: 1 (V5).
- Lint: clean. Handover: **no** (critical V3 and V4).
- Round 3 finding R7a is folded and PASSes. V5 is still open.

### Comparison

Only candidate 1 was scored; no comparison table applies.

## red-team

Not run. Candidate 1 is handover no, so the red team does not apply this round (run-readiness § Red team: only a lone handover-yes candidate).

## recommendation

**Recommend `revise`, n = 1.** Candidate 1 is handover no on two critical findings (V3, V4). V5 has now failed four rounds.

1. Candidate 1 is handover no: V3 critical. The nfr Security rule "A plain release string" is undefined, so the operator-visible outcome for a present tag that is not plain cannot be tested (`## nfr` Security, PDC-05).
2. Candidate 1 is handover no: V4 critical. The nfr calls the release build "another system", while `## contracts` says no new boundary and ASM-01 says the service reads its own build's tag.
3. Candidate 1: R7a now PASSes. The handling is stated in nfr Security and `untrusted_input` (PDC-05), and R7b, R9 and H1 pass.
4. Candidate 1: V5 is still open for the fourth round (manifest `outline_questions`, `source_stage` and bare `q` values in PDC-01 to PDC-04).
5. No owner question is needed. All three fixes are rules and wording that write-prd states, not product choices the owner has not made.

Fixes for write-prd:
- V3: define "plain release string" as an observable rule, with one value that shows and one that reads "unknown" as examples. Keep PDC-05 as the decision.
- V4: say what the release build is in relation to the service. If it is the service's own build, say so and keep "no new boundary". If it is a separate system, declare the source with a `CTR-*` and remove "no new boundary". Make nfr Security and `## contracts` agree.
- V5: drop `outline_questions`, every `source_stage` and every bare `q` from `decisions` and the manifest, as rounds 1 to 3 asked. Keep the question text as the source.
- V2 (note): correct the non-goals citation of INIT-MANDATE-009 as described under V2.

Note for the next round: V5 will have failed four rounds. Round 5 is the cap (`loop.max-rounds` 5). If V5 or any row is still failing there, the escalation rule applies (same row failing three or more rounds: upstream).

## manifest

```json
{
  "id": "INIT-MANDATE-E5DB73",
  "round": 4,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R4", "R5", "R8", "R9", "V4", "V5"]},
    {"round": 2, "action": "revise", "failed": ["R7b", "V4", "V5"]},
    {"round": 3, "action": "revise", "failed": ["R7a", "V5"]}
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
      "R1": {"verdict": "PASS", "material": true, "quote": "why-now: \"The trigger is verify walk 2ea8976d, which found that operators cannot tell which build runs.\""},
      "R2": {"verdict": "PASS", "material": true, "quote": "CAP-01 ... JRN-01; REQ-01 to REQ-04 each cite CAP-01"},
      "R3": {"verdict": "PASS", "material": true, "quote": "REQ-01: \"The answer carries the release tag the service was built from, as one field beside its existing fields\""},
      "R4": {"verdict": "PASS", "material": true, "quote": "negative-paths empty: \"The answer still says the service is up; the tag reads unknown; no other tag is shown\"; waiting: \"N/A: the answer makes no new call while it waits\" (rests on ASM-01)"},
      "R5": {"verdict": "PASS", "material": true, "quote": "actors: \"Every caller who can reach the health answer, with no sign-in\" receives the tag (PDC-02); operator reads it (REQ-01)"},
      "R6": {"verdict": "PASS", "material": true, "quote": "contracts: \"No new boundary: the health answer gains one field; no new endpoint, route, consumer or external service is added.\""},
      "R7": {"verdict": "PASS", "material": true, "quote": "nfr: \"Other areas N/A: performance, migration and operations\""},
      "R7a": {"verdict": "PASS", "material": true, "quote": "nfr Security: \"A plain release string is shown as text, never as markup; any other value is not shown and the field reads unknown (PDC-05, applying PDC-04).\"; untrusted_input handling \"validated\""},
      "R7b": {"verdict": "PASS", "material": true, "quote": "data_flows []; nfr Privacy: \"stored nowhere new\"; Rollback: \"nothing persists\""},
      "R8": {"verdict": "PASS", "material": true, "quote": "assumptions ASM-01 confirm-by \"`platform-engineer`, at the prd gate\"; evidence none; kills_shape"},
      "R9": {"verdict": "PASS", "material": true, "quote": "open-questions: \"None. The one open question on the tag field is decided (PDC-04, REQ-02).\""},
      "R10": {"verdict": "PASS", "material": true, "quote": "non-goals: \"Adjacent lines: none. `INIT-MANDATE-001` has no line this change touches.\""},
      "R11": {"verdict": "PASS", "material": true, "quote": "REQ-01: \"as one field beside its existing fields\""},
      "R12": {"verdict": "PASS", "material": true, "quote": "REQ-02: \"The answer still reports that the service is up, and the tag field reads unknown\""},
      "R13": {"verdict": "PASS", "material": false, "quote": "config/service-catalog-drivestream-lab.yaml: mandate-sandbox-svc"},
      "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 | ... | JRN-01; JRN-01 defined in ## journeys"},
      "R15": {"verdict": "PASS", "material": true, "quote": "success-measure: \"operator build checks ... reads the release tag ... without asking\"; \"at least 9 of 10\"; \"the release window\""},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ texts state observable results; health answer and one field are the decided shape (PDC-01)"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009: \"In memory only. No database, no new external service, no sign-in beyond what exists\"; not contradicted"},
      "V3": {"verdict": "FAIL", "severity": "critical", "quote": "nfr Security: \"A plain release string is shown as text, never as markup; any other value is not shown and the field reads unknown\"; \"plain release string\" defined nowhere"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "nfr Security: \"the release build supplies (another system)\" vs contracts: \"No new boundary\" and ASM-01: \"The running service can read the release tag it was built from\""},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "manifest \"outline_questions\": [\"Q1\", \"Q2\", \"Q3\"]; decisions \"source_stage\" and bare \"q\": \"Q1\"-\"Q3\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "no red team: candidate 1 is handover no"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "exposures PDC-02 holds; adjacent [] and data_flows [] agree with prose; untrusted_input \"validated\" agrees with nfr Security (PDC-05); success.counted_by actor matches prose"}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "release tag of the running build, in the health answer", "holds": true, "prose_id": "PDC-02", "quote": "Every caller who can reach the health answer, with no sign-in: receives the tag (PDC-02)."}
    ],
    "data_checks": [],
    "input_checks": [
      {"input": "release tag of the running build, supplied by the release build", "holds": true, "prose_id": "PDC-05", "quote": "A plain release string is shown as text, never as markup; any other value is not shown and the field reads unknown"}
    ],
    "pending_decisions": []}
  ],
  "red_team": null,
  "red_team_skip": null,
  "promote_decision": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: V3 critical, \"a plain release string\" is defined nowhere, so the operator-visible outcome for a non-plain tag (PDC-05) cannot be tested"},
    {"id": "2", "text": "candidate 1 is handover no: V4 critical, nfr Security calls the release build \"another system\" while contracts say no new boundary and ASM-01 says the service reads its own build's tag"},
    {"id": "3", "text": "candidate 1: R7a now PASSes; the handling is stated in nfr Security and untrusted_input (PDC-05)"},
    {"id": "4", "text": "candidate 1: V5 still open for the fourth round (manifest outline_questions, source_stage and bare q in PDC-01 to PDC-04)"},
    {"id": "5", "text": "candidate 1: all three fixes are rules and wording write-prd states; no owner question is needed"}
  ]},
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
