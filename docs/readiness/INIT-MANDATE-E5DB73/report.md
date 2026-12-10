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

# Readiness report — INIT-MANDATE-E5DB73 (round 1)

## impact

Operators of `mandate-sandbox-svc` cannot tell which build runs; its health answer says only that the service is up. Candidate 1 adds the release tag the service was built from as one field of that answer. The affected parties are the operators of one service and every caller who can reach its health answer with no sign-in.

## grounding

Catalogue seams only, not as-built code. `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` (stack `python-backend`, status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`). Candidate 1's seams name `mandate-sandbox-devs` as the owner of the new field.

## questions

| Q | Question | Kind | Owner | Answer | Log |
|---|---|---|---|---|---|
| Q1 of 1 | What does the tag field show when no release tag can be shown? | user-visible | product-manager (Senior Product Manager, MAN-1097) | A: the tag field reads "unknown" for both an unreadable tag and a build with no tag; the up/down answer is unchanged | `questions.md` |

Q1 is answered and not yet folded into candidate 1: REQ-02 and OPQ-01 in the candidate still disagree on this point, and the "empty" negative path still says the tag is never empty.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-E5DB73/1.md`

`prd_lint.py`: PASS (no findings).

#### R1–R15 (delivery bar)

| ID | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | `## why-now`: "The trigger is verify walk 2ea8976d ... If nothing ships, operators keep asking which build runs." Job, shapes considered and why-now are all present. |
| R2 | yes | PASS | `CAP-01 ... JRN-01`; REQ-01 to REQ-04 each cite CAP-01. |
| R3 | yes | PASS | REQ-01: "The answer carries the release tag the service was built from, as one field beside its existing fields" (evidence `live`). Each REQ has a condition, an observable result and an evidence type. |
| R4 | yes | FAIL | `## negative-paths` / `empty` row: "Other categories: empty is N/A: the tag is never empty, and an unreadable tag is REQ-02." The premise is not supported: a build with no release tag is a case the PRD does not state. Q1 (answered A) decides what it shows; the path must be written as a REQ-02 case. |
| R5 | yes | FAIL | `## actors`: "Operator of `mandate-sandbox-svc` ..." and "Every caller who can reach the health answer, with no sign-in ...". The release pipeline that sets the tag, named only as a seam owner (`## seams`: "`mandate-sandbox-devs` ... → the new field"), is not an actor. Fix for write-prd: name it as an actor and its action. |
| R6 | yes | PASS | `## contracts`: "No new boundary: the health answer gains one field; no new endpoint, route, consumer or external service is added." |
| R7 | yes | PASS | `## nfr`: Security, Reliability, Observability, Privacy, Rollback specified; "Other areas N/A: performance, migration and operations" with one shared why. |
| R7a | yes | PASS | `## nfr` Security: "Untrusted input: none, since the health answer reads no caller input." |
| R7b | yes | PASS | `## nfr` Privacy: "every caller who reaches the health answer sees the tag (PDC-02). ... is stored nowhere new." Sending the tag to callers is declared as an exposure. |
| R8 | yes | FAIL | `## assumptions` ASM-01, confirm-by `mandate-sandbox-devs`, "at the prd gate". The confirmer is a team, not a pin role (Mandate policy `readiness-confirmer-is-a-role`): a finding for write-prd, and the handoff is `findings`. The other R8 parts hold (evidence, dependent REQs, default, status). |
| R9 | yes | FAIL | `## open-questions` OPQ-01 is still open, although REQ-02 settles the same behaviour as "unknown". The untagged-build guess-point is not carried as an OPQ-* at all (see R4). Q1 answered A closes it; write-prd must record that. |
| R10 | yes | PASS | `## non-goals`: "Adjacent lines: none. `INIT-MANDATE-001` has no line this change touches. `INIT-MANDATE-009` ... those constraints stand and this change keeps them." |
| R11 | yes | PASS | REQ text states observable results; "field" is the brief's own word ("as one more field"). |
| R12 | yes | PASS | REQ-02 (tag unreadable: service still up, tag reads unknown) is not in the brief or the outline. |
| R13 | no | PASS | Catalogue: `mandate-sandbox-svc` is listed; CAP-01 maps to it. |
| R14 | yes | PASS | `CAP-01 | ... | JRN-01`; `JRN-01` is defined in `## journeys`. |
| R15 | yes | PASS | `## success-measure`: counted "operator build checks ... reads the release tag ... without asking"; threshold "at least 9 of 10"; window "the release window"; lands in "release notes" (manifest `pm-notes`, the release-notes count in seams). The counted thing is the operator's action. |

Material FAIL count: 4 (R4, R5, R8, R9).

#### V1–V6 (consistency)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | PASS | REQ texts are requirements, not a design; no route, storage or framework named in REQ text. |
| V2 | critical | PASS | `## non-goals`: "`INIT-MANDATE-009` describes the service's existing health check and its constraints ... those constraints stand and this change keeps them." No in-flight candidate has `supersedes` naming this initiative. |
| V3 | critical | PASS | Vague-list scan: one hit, "as it is today" (`## nfr` Rollback). Its referent is defined in `## intent` ("Today the health answer ... says only that the service is up"), so it is not unexplained. |
| V4 | critical | FAIL | REQ-02: "the tag field reads unknown" against OPQ-01: "What does the tag field show when the tag cannot be read: 'unknown', or is the field left out?". The sections disagree on whether the unreadable-tag output is decided. Fold Q1 (answer A) into REQ-02 and close OPQ-01. |
| V5 | should-fix | FAIL | `## decisions`, PDC-01 source cell: "outline, Q1 'Which shape gives operators the running build?'", and the same for PDC-02 and PDC-03; `## intent`: "Source: the brief (MAN-1089) and the outline, 'problem'". `outline` and bare `Q{n}` are walk-time papers. |
| V6 | critical | N/A | No red team: candidate 1 is handover no, so the red team does not run. |

#### H1 (manifest honesty)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | PASS | `exposures`: "release tag of the running build, in the health answer" for "every caller who reaches the health answer, with no sign-in" matches PDC-02 and REQ-04. `data_flows: []` matches "stored nowhere new" (Privacy). `untrusted_input: []` matches "reads no caller input" (Security). `success.counted_by: actor` matches the success-measure prose. `assumptions` ASM-01 (`evidence: none`, `kills_shape: true`) and ASM-02 (`evidence: assumed`, "Kills the initiative") match the prose. `negative_paths` match the table. |

#### Counts and handover

- Material FAIL: 4 (R4, R5, R8, R9). Critical FAIL: 1 (V4). Should-fix FAIL: 1 (V5).
- Lint: clean. Handover: **no**.

### Comparison

Only candidate 1 was scored; no comparison table applies.

## red-team

Not run. Candidate 1 is handover no, so the red team does not apply this round (run-readiness §Red team: only a lone handover-yes candidate).

## recommendation

**Recommend `revise`, n = 1.** Candidate 1 is handover no, and the owner's answer to Q1 is not yet in it.

1. Candidate 1 is handover no: R4, R5, R8 and R9 are material FAILs, and V4 is a Critical FAIL (rows cited above).
2. Q1 (applies to candidate 1) is answered A and is not yet folded into the candidate: REQ-02 and OPQ-01 still disagree on the unreadable and untagged tag cases.
3. ASM-01 names a team (`mandate-sandbox-devs`) as its confirmer (R8). Mandate's policy makes that a write-prd finding, so the handoff is `findings`.

Fixes for write-prd: name the release pipeline as an actor (R5); state the untagged-build case under REQ-02 and close OPQ-01 with answer A (R4, R9, V4); name a pin role as ASM-01's confirmer (R8); replace the outline and Q-number citations with the decision's own reason (V5).

## manifest

```json
{
  "id": "INIT-MANDATE-E5DB73",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-E5DB73/1.md",
    "docs/outline/INIT-MANDATE-E5DB73.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-E5DB73/questions.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "why-now: \"The trigger is verify walk 2ea8976d ... If nothing ships, operators keep asking which build runs.\""},
      "R2": {"verdict": "PASS", "quote": "CAP-01 ... JRN-01; REQ-01 to REQ-04 cite CAP-01"},
      "R3": {"verdict": "PASS", "quote": "REQ-01: \"The answer carries the release tag the service was built from, as one field beside its existing fields\""},
      "R4": {"verdict": "FAIL", "material": true, "quote": "negative-paths: \"empty is N/A: the tag is never empty\""},
      "R5": {"verdict": "FAIL", "material": true, "quote": "actors: \"Operator of `mandate-sandbox-svc` ... Every caller who can reach the health answer\"; release pipeline absent (seams: mandate-sandbox-devs -> the new field)"},
      "R6": {"verdict": "PASS", "quote": "contracts: \"No new boundary: the health answer gains one field\""},
      "R7": {"verdict": "PASS", "material": true, "quote": "nfr: \"Other areas N/A: performance, migration and operations\""},
      "R7a": {"verdict": "PASS", "material": true, "quote": "nfr Security: \"Untrusted input: none, since the health answer reads no caller input.\""},
      "R7b": {"verdict": "PASS", "material": true, "quote": "nfr Privacy: \"every caller who reaches the health answer sees the tag (PDC-02). ... stored nowhere new\""},
      "R8": {"verdict": "FAIL", "material": true, "quote": "assumptions ASM-01 confirm-by \"mandate-sandbox-devs, at the prd gate\" (a team, not a pin role)"},
      "R9": {"verdict": "FAIL", "material": true, "quote": "open-questions OPQ-01 open while REQ-02 says \"reads unknown\"; untagged-build guess-point not an OPQ"},
      "R10": {"verdict": "PASS", "material": true, "quote": "non-goals: \"Adjacent lines: none. INIT-MANDATE-001 has no line this change touches.\""},
      "R11": {"verdict": "PASS", "material": true, "quote": "REQ-01: \"as one field beside its existing fields\""},
      "R12": {"verdict": "PASS", "material": true, "quote": "REQ-02: \"The answer still reports that the service is up, and the tag field reads unknown\""},
      "R13": {"verdict": "PASS", "material": false, "quote": "config/service-catalog-drivestream-lab.yaml: mandate-sandbox-svc"},
      "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 | ... | JRN-01; JRN-01 defined in ## journeys"},
      "R15": {"verdict": "PASS", "material": true, "quote": "success-measure: \"operator build checks ... reads the release tag ... without asking\"; \"at least 9 of 10\"; \"the release window\""},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ texts are requirements, not design"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "non-goals: \"those constraints stand and this change keeps them\""},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "one hit, \"as it is today\" (nfr Rollback), referent defined in intent"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "REQ-02 \"the tag field reads unknown\" vs OPQ-01 \"'unknown', or is the field left out?\""},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "decisions PDC-01 source \"outline, Q1 ...\"; intent \"Source: the brief (MAN-1089) and the outline\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "no red team: candidate 1 is handover no"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "exposures PDC-02 holds; data_flows [] and untrusted_input [] match prose; success.counted_by actor matches prose"}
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
    {"id": "1", "text": "candidate 1 is handover no: R4, R5, R8, R9 material FAIL; V4 critical FAIL"},
    {"id": "2", "text": "candidate 1: Q1 (applies-to 1) answered A and not yet folded into REQ-02, OPQ-01 and the empty path"},
    {"id": "3", "text": "candidate 1: ASM-01 confirm-by names a team, not a pin role (R8), so the handoff is findings"}
  ]},
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
