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

# Readiness report — INIT-MANDATE-E5DB73 (round 3)

## impact

Operators of `mandate-sandbox-svc` cannot tell which build runs; its health answer says only that the service is up. Candidate 1 adds the release tag the running service was built from as one field of that answer. The affected parties are the operators of one service and every caller who can reach its health answer with no sign-in.

## grounding

Catalogue seams only, not as-built code. `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` (stack `python-backend`, status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`). Candidate 1's seams name `mandate-sandbox-devs` as owner of the new field and `platform-engineer` for the ASM-01 check.

## questions

| Q | Question | Kind | Owner | Answer | Log |
|---|---|---|---|---|---|
| Q1 of 1 | What does the tag field show when no release tag can be shown? | user-visible | product-manager (Senior Product Manager, MAN-1097) | A: the tag field reads "unknown" for both an unreadable tag and a build with no tag; the up/down answer is unchanged | `questions.md` |

Q1 is folded into candidate 1: REQ-02, the "empty" negative path, PDC-04 and the open-questions section all say "unknown". No question is asked in this run. The one remaining finding that touches a choice (how the tag is handled as text, R7a) is a spec HOW that the PRD's own handling rule decides, so it goes back to write-prd as a fix, not to the owner.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-E5DB73/1.md`

`prd_lint.py`: PASS (no findings).

#### R1–R15 (delivery bar)

| ID | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | `## why-now`: "The trigger is verify walk 2ea8976d, which found that operators cannot tell which build runs." Job, shapes considered and why-now present. |
| R2 | yes | PASS | `CAP-01 ... JRN-01`; REQ-01 to REQ-04 each cite CAP-01. |
| R3 | yes | PASS | REQ-01: "The answer carries the release tag the service was built from, as one field beside its existing fields" (evidence `live`). Each REQ has a condition, an observable result and an evidence type. |
| R4 | yes | PASS | `## negative-paths`: empty row "The answer still says the service is up; the tag reads unknown; no other tag is shown"; error, unavailable, repeat, unauthorized, partial each covered. Waiting: "N/A: the answer makes no new call while it waits." This N/A rests on ASM-01 (a read at answer time would need a waiting state); the candidate says so itself. |
| R5 | yes | PASS | `## actors`: operator reads the tag (REQ-01); "Every caller who can reach the health answer, with no sign-in" receives it (PDC-02). |
| R6 | yes | PASS | `## contracts`: "No new boundary: the health answer gains one field; no new endpoint, route, consumer or external service is added." |
| R7 | yes | PASS | `## nfr`: security, reliability, observability, privacy, rollback specified; performance, migration, operations N/A with one shared why. |
| R7a | yes | FAIL | `## nfr` Security: "Untrusted input: none, since the health answer reads no caller input." That reason covers caller input only. R7a also covers input a file or another system supplies that is rendered. REQ-01 renders the release tag in the answer, and ASM-01 says the service reads it from the build ("the release tag it was built from"), so the release build (another system or file) supplies it. Its handling (escaped, validated, rejected or not rendered) is not stated in nfr Security or `untrusted_input: []`. Round 2 passed this row on the caller-only reason; re-scored on the rule's file or other-system clause. |
| R7b | yes | PASS | `data_flows: []`; nfr Privacy: "stored nowhere new"; Rollback: "nothing persists". No flow beyond the health answer is implied by REQ-01 to REQ-04. The answer's audience is declared (exposure, PDC-02). Round 2's FAIL (the release pipeline record) is gone from `## actors`. |
| R8 | yes | PASS | `## assumptions`: ASM-01 evidence "none", `kills_shape` true, default stated, confirm-by "`platform-engineer`, at the prd gate", status open. ASM-02 evidence "assumed", confirm-by "product-manager, at release"; the rule for kill assumptions with evidence `none` does not apply. Both confirmers are pin roles. |
| R9 | yes | PASS | `## open-questions`: "None. The one open question on the tag field is decided (PDC-04, REQ-02)." The waiting guess-point is carried by ASM-01. |
| R10 | yes | PASS | `## non-goals`: "Adjacent lines: none. `INIT-MANDATE-001` has no line this change touches. `INIT-MANDATE-009` ... those constraints stand and this change keeps them." |
| R11 | yes | PASS | REQ-01 result: "as one field beside its existing fields"; no route, storage, layout or framework in REQ text. |
| R12 | yes | PASS | REQ-02 (tag unreadable or absent: service still up, tag reads unknown) is a negative path not in the brief or outline. Carried from round 2; outline is outside this step's read scope. |
| R13 | no | PASS | `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` listed; CAP-01 maps to it. |
| R14 | yes | PASS | `CAP-01 | ... | JRN-01`; `JRN-01` defined in `## journeys`. |
| R15 | yes | PASS | `## success-measure`: counted "operator build checks in the release where the operator reads the release tag from the health answer without asking"; threshold "at least 9 of 10"; window "the release window"; counted by hand into release notes. The counted thing is the operator's action. |

Material FAIL count: 1 (R7a).

#### V1–V6 (consistency)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | PASS | REQ texts state observable results; the health answer and "one field" are the shape the owner decided (PDC-01). |
| V2 | critical | PASS | `INIT-MANDATE-009`: "In memory only. No database, no new external service, no sign-in beyond what exists." The candidate reads the tag and stores nothing, so it is not contradicted. `INIT-MANDATE-001` concerns a different service. No in-flight `supersedes` names this initiative. |
| V3 | critical | PASS | Vague-list scan: one hit, "as it is today" (`## nfr` Rollback). Its referent is defined in `## intent` ("Today the health answer ... says only that the service is up"). No either/or in any observable-result cell. |
| V4 | critical | PASS | `form: compact` "nothing stored or sent anywhere new"; nfr Privacy "stored nowhere new"; Rollback "nothing persists"; `## actors` no longer names a release pipeline; `data_flows: []`. The sections agree. |
| V5 | should-fix | FAIL | Prose is clean: decision Source cells now quote the question text. The manifest is not: `"outline_questions": ["Q1","Q2","Q3"]`, and `decisions` carry `"source_stage": "outline"` / `"readiness"` with bare `"q": "Q1"`–`"Q3"`. Round 2 asked for these to be dropped from the decisions and manifest; this is the third round it stands (rounds 1, 2, 3). Should-fix, so it does not block handover on its own. |
| V6 | critical | N/A | No red team: candidate 1 is handover no. |

#### H1 (manifest honesty)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | PASS | `exposures` PDC-02 holds (REQ-04, summary). `adjacent: []` and `data_flows: []` agree with prose. `untrusted_input: []` agrees with its prose ("none"); the gap is R7a's finding, not a manifest/prose contradiction. `success.counted_by: actor` matches the success-measure prose. `kills_shape` flags match the ASM prose. `negative_paths` match the table. `nfr.areas` match the nfr section. |

#### Counts and handover

- Material FAIL: 1 (R7a). Critical FAIL: 0. Should-fix FAIL: 1 (V5).
- Lint: clean. Handover: **no** (material FAIL R7a).
- Round 2 findings: R7b and V4 are folded and PASS. V5's prose part is folded; its manifest part is still open.

### Comparison

Only candidate 1 was scored; no comparison table applies.

## red-team

Not run. Candidate 1 is handover no, so the red team does not apply this round (run-readiness § Red team: only a lone handover-yes candidate).

## recommendation

**Recommend `revise`, n = 1.** Candidate 1 is handover no on R7a, a material FAIL. V5 is still open from rounds 1 and 2.

1. Candidate 1 is handover no: R7a is a material FAIL. REQ-01 renders the release tag in the health answer, the tag comes from the build (ASM-01), and nfr Security with `untrusted_input: []` states no handling for it, reasoning only about caller input (rows cited above).
2. The round 2 findings R7b and V4 are folded and pass. The pipeline actor is gone from `## actors`, and `data_flows`, Privacy, Rollback and `form` agree. Q1 is folded into REQ-02, the empty path and PDC-04.
3. V5 is still open: the manifest keeps `outline_questions`, decision `source_stage` values and bare `q` values (PDC-01 to PDC-04). The prose Source cells are fixed.

Fixes for write-prd:
- R7a: name the release tag as a value the release build supplies and the service renders in the health answer. State its handling in nfr Security and in `untrusted_input` (for example: shown as text, never markup; a value that is not a plain release string reads "unknown", as PDC-04 already decides). Keep `untrusted_input` consistent with the prose.
- V5: drop `outline_questions`, every `source_stage`, and every bare `q` from `decisions` and the manifest, as round 2 asked. Keep the question text as the source, as the prose already does.

Note for the next round: V5 will have failed three rounds. If it is still open at the cap, the escalation rule applies (same row, three or more rounds: upstream).

## manifest

```json
{
  "id": "INIT-MANDATE-E5DB73",
  "round": 3,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R4", "R5", "R8", "R9", "V4", "V5"]},
    {"round": 2, "action": "revise", "failed": ["R7b", "V4", "V5"]}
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
      "R6": {"verdict": "PASS", "material": true, "quote": "contracts: \"No new boundary: the health answer gains one field\""},
      "R7": {"verdict": "PASS", "material": true, "quote": "nfr: \"Other areas N/A: performance, migration and operations\""},
      "R7a": {"verdict": "FAIL", "material": true, "quote": "nfr Security: \"Untrusted input: none, since the health answer reads no caller input.\" vs REQ-01 renders the release tag and ASM-01: \"The running service can read the release tag it was built from\"; untrusted_input []"},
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
      "V3": {"verdict": "PASS", "severity": "none", "quote": "one hit, \"as it is today\" (nfr Rollback), referent defined in intent"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "form: \"nothing stored or sent anywhere new\"; nfr Privacy: \"stored nowhere new\"; Rollback: \"nothing persists\"; data_flows []"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "manifest \"outline_questions\": [\"Q1\",\"Q2\",\"Q3\"]; decisions \"source_stage\": \"outline\" and bare \"q\": \"Q1\"-\"Q3\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "no red team: candidate 1 is handover no"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "exposures PDC-02 holds; adjacent [] and data_flows [] agree with prose; untrusted_input [] agrees with its prose; success.counted_by actor matches prose"}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "release tag of the running build, in the health answer", "holds": true, "prose_id": "PDC-02", "quote": "Every caller who can reach the health answer, with no sign-in: receives the tag (PDC-02)."}
    ],
    "data_checks": [],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": null,
  "red_team_skip": null,
  "promote_decision": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: R7a material FAIL (release tag rendered in REQ-01 and supplied by the build; nfr Security and untrusted_input state no handling)"},
    {"id": "2", "text": "candidate 1: round 2 findings R7b and V4 are folded and PASS; Q1 folded into REQ-02, the empty path and PDC-04"},
    {"id": "3", "text": "candidate 1: V5 still open from rounds 1 and 2: manifest keeps outline_questions, source_stage and bare q values (PDC-01 to PDC-04)"}
  ]},
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
