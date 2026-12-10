---
skill: run-readiness
lane: pm
contract-version: 3
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
model: claude-haiku-5-5
---

# Readiness — INIT-MANDATE-EBECE3 (round 1)

## impact

Candidate 1 (`docs/prd/INIT-MANDATE-EBECE3/1.md`) adds one field, the release tag the service was built from, to the health answer of `mandate-sandbox-svc`, so an operator can read which build is running. Judged blind for handover: **not ready**. Three material FAILs (R3, R8, R9) and one Critical contradiction (V4). Round 1 asked one blocking question (Q1, no-tag behaviour). It is answered (option B) and must be folded into the candidate.

## grounding

Catalogue seams only. CAP-01 maps to `mandate-sandbox-svc` (`config/service-catalog-drivestream-lab.yaml`, status planned, teams `mandate-sandbox-devs`, `mandate-pe`). Who might care: the sandbox operator, every other caller of the health answer, and the sandbox devs who confirm the build carries its tag. No as-built code was mapped.

## questions

**Q1 of 1 — What does the health answer show when the build carries no tag?** (decision kind `user-visible`, owner Senior Product Manager; asked as MAN-1321)

Answer: **B** — keep the shape; the tag field reads "unknown" when the build has no tag. The owner answered from the quoted question body; their reasons are in the decision comment on MAN-1321. Recorded in `docs/readiness/INIT-MANDATE-EBECE3/questions.md` (`blocks: true`, `applies-to: 1`). Not yet folded into candidate 1, so the next step is `revise`.

## eval

### Candidate 1

Verdict `PASS` / `FAIL` / `N/A`, with id and a quote from the candidate. Material FAILs: R3, R8, R9 (3). Critical: V4 (1). Should-fix: V3, V5 (2). **Handover: no.**

#### R1–R15 (delivery bar)

| ID | Verdict | Material | Quote / reason |
|---|---|---|---|
| R1 | PASS | yes | Job: "An operator reads which build of the sandbox service is running." Why-now names no trigger and no decision. |
| R2 | PASS | yes | "\| REQ-01 \| CAP-01 \| A caller asks the health answer" (REQ-01, REQ-02, REQ-03 all cite CAP-01). |
| R3 | FAIL | yes | REQ-03: "the tag field follows OPQ-01." The observable result for the tag field is left to an open question. |
| R4 | PASS | yes | REQ-03 covers empty and unavailable; "Waiting is N/A (the tag is in the same reply; no step makes the caller wait)." |
| R5 | PASS | yes | "Every other caller of the health answer: receives the same tag without having asked for it (PDC-02)." |
| R6 | PASS | yes | "No new boundary: the health answer is the service's existing reply, and the tag is one more field in it." |
| R7 | PASS | no | All eight areas specified or N/A with why, e.g. "Performance: N/A. The reply gains one value; the brief sets no speed target." |
| R7a | PASS | yes | "Untrusted input: none. The tag is supplied by the running build, not by a caller." |
| R7b | PASS | yes | "Data flow: none beyond the request. The tag is not stored and is sent only in the reply (PDC-03)." |
| R8 | FAIL | yes | ASM-01 confirm-by: "mandate-sandbox-devs, at the prd gate." A team, not a pin role. |
| R9 | FAIL | yes | OPQ-01 "What the tag field holds when the running build carries no tag": blocking "no". The field's presence is a user-visible outcome, so it blocks. |
| R10 | PASS | yes | Adjacent line from INIT-MANDATE-009 ("Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing."): "Effect: stands." |
| R11 | PASS | yes | REQ-01: "The reply carries one more field: the release tag the service was built from." No route, framework or storage named. |
| R12 | PASS | yes | "The outline does not name them; this PRD names them because the reply reaches them." Also JRN-02. |
| R13 | PASS | no | Seams: "Operator and other callers → mandate-sandbox-svc" (CAP-01 maps to a catalogue service). |
| R14 | PASS | yes | CAP-01 lists JRN-01 and JRN-02; both are defined. |
| R15 | PASS | yes | "Threshold: every operator who tries succeeds (PDC-04)." Counted by actor: "each operator who tries reads the running release tag." |

#### V1–V6 (consistency)

| ID | Verdict | Severity | Quote / reason |
|---|---|---|---|
| V1 | PASS | none | REQ-01 is a requirement on the reply, not a design. |
| V2 | PASS | none | INIT-MANDATE-009's health-check line "stands"; "INIT-MANDATE-001: checked; no line changes." No in-flight candidate supersedes anything. |
| V3 | FAIL | should-fix | REQ-02: "Every field the reply carried before is still there, with the same meaning." "Before" has no referent in this PRD: the current fields are never listed. |
| V4 | FAIL | critical | ASM-01: "the shape falls back to no-build. Kills the shape." REQ-03: "the tag field follows OPQ-01", with OPQ-01's default "field left out" (shape kept). The two disagree on whether a build with no tag keeps the shape. |
| V5 | FAIL | should-fix | The prose cites walk-time papers: "outline, Which shape shows the running version? (Q1)" in PDC-01's source; "(outline, job)"; "brief, MAN-1313". |
| V6 | N/A | none | No red-team rival: the red team runs only for a lone handover-yes candidate. |

#### H1 (manifest honesty, item by item)

H1 **PASS**, severity none. Each declared item holds against the prose:
- adjacent `INIT-MANDATE-009` line, effect `stands`: holds (REQ-01 adds one field and reverses nothing).
- exposure "every caller of the health answer": holds (REQ-01: "Every caller gets it").
- data flows: none declared; the prose says none beyond the request.
- untrusted input: none declared; the prose says none.
- `success.counted_by` = actor: holds (success-measure: "Actor: the sandbox operator").
- ASM-01 `kills_shape` true, evidence none: holds ("Kills the shape.").
- ASM-02 `kills_shape` true, evidence assumed: holds ("assumed (nobody has observed it ...)").

### Comparison

| Candidate | Handover | Material FAILs | Critical | Should-fix |
|---|---|---|---|---|
| 1 | no | 3 (R3, R8, R9) | 1 (V4) | 2 (V3, V5) |

Note for the decider: ASM-02 (an operator reads the tag on the first try) is a kill assumption confirmed at release. The R8 rule covers kill assumptions with evidence `none`; ASM-02's evidence is `assumed`, so it is not scored FAIL here. The decider may still want a test before the prd gate.

## red-team

Not run. The red team runs only for a lone handover-yes candidate, and candidate 1 is handover no. `red_team: null`.

## recommendation

Recommend **revise** of candidate 1 (`n = 1`). Reasons:

1. Candidate 1 is handover no: R3, R8 and R9 fail material, and V4 is Critical.
2. V4: ASM-01 says a build with no tag falls back to no-build, while REQ-03 keeps the shape. The owner answered Q1 with B, so write-prd folds B into REQ-03 and OPQ-01 and drops the no-build fallback from ASM-01.
3. R8: ASM-01's confirm-by names the team `mandate-sandbox-devs`. A confirmer must be a pin role, so write-prd names one.
4. V3: REQ-02 relies on "the fields it carried before", which candidate 1 never defines; write-prd lists the current health-answer fields.
5. V5: candidate 1 cites outline papers and bare Q numbers in its prose; write-prd removes them.
6. Q1 is answered (applies-to 1) and not yet folded in, so the next step is `revise`, not `promote` or `draft-rival`.

## manifest

```json
{
  "id": "INIT-MANDATE-EBECE3",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-EBECE3/1.md",
    "docs/outline/INIT-MANDATE-EBECE3.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/skills/run-readiness/references/escalation.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/delivery-contract.yaml",
    "prayog-skills/workflow.yaml",
    "docs/readiness/INIT-MANDATE-EBECE3/questions.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "job: 'An operator reads which build of the sandbox service is running.'"},
      "R2": {"verdict": "PASS", "material": true, "quote": "| REQ-01 | CAP-01 | A caller asks the health answer"},
      "R3": {"verdict": "FAIL", "material": true, "quote": "REQ-03: 'the tag field follows OPQ-01.'"},
      "R4": {"verdict": "PASS", "material": true, "quote": "Waiting is N/A (the tag is in the same reply; no step makes the caller wait)."},
      "R5": {"verdict": "PASS", "material": true, "quote": "Every other caller of the health answer: receives the same tag without having asked for it (PDC-02)."},
      "R6": {"verdict": "PASS", "material": true, "quote": "No new boundary: the health answer is the service's existing reply, and the tag is one more field in it."},
      "R7": {"verdict": "PASS", "material": false, "quote": "Performance: N/A. The reply gains one value; the brief sets no speed target."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The tag is supplied by the running build, not by a caller."},
      "R7b": {"verdict": "PASS", "material": true, "quote": "Data flow: none beyond the request. The tag is not stored and is sent only in the reply (PDC-03)."},
      "R8": {"verdict": "FAIL", "material": true, "quote": "ASM-01 confirm-by: mandate-sandbox-devs, at the prd gate (a team, not a pin role)"},
      "R9": {"verdict": "FAIL", "material": true, "quote": "OPQ-01 'What the tag field holds when the running build carries no tag' blocking: no"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent live-PRD line: INIT-MANDATE-009 ... Effect: stands."},
      "R11": {"verdict": "PASS", "material": true, "quote": "REQ-01: 'The reply carries one more field: the release tag the service was built from.'"},
      "R12": {"verdict": "PASS", "material": true, "quote": "The outline does not name them; this PRD names them because the reply reaches them."},
      "R13": {"verdict": "PASS", "material": false, "quote": "Operator and other callers → mandate-sandbox-svc"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-01 | Show the running release tag in the health answer | JRN-01, JRN-02 |"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Threshold: every operator who tries succeeds (PDC-04)."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01: 'The reply carries one more field: the release tag the service was built from.'"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009's health-check line stands; INIT-MANDATE-001: checked; no line changes."},
      "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "REQ-02: 'Every field the reply carried before is still there, with the same meaning.'"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "ASM-01: 'the shape falls back to no-build. Kills the shape.' versus REQ-03: 'the tag field follows OPQ-01'"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-01 source: 'outline, Which shape shows the running version? (Q1)'; job section: '(outline, job)'"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "No red-team rival: the red team runs only for a lone handover-yes candidate."},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "adjacent 'stands' (REQ-01); exposure 'Every caller gets it' (REQ-01); success counted_by actor (success-measure); ASM-01 kills_shape 'Kills the shape.'; ASM-02 evidence 'assumed'"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing.", "declared_effect": "stands", "holds": true, "prose_id": "REQ-01", "quote": "The reply carries one more field: the release tag the service was built from."}
    ],
    "exposure_checks": [
      {"what": "the release tag the service was built from", "holds": true, "prose_id": "REQ-01", "quote": "Every caller gets it; no sign-in and no extra request is needed."}
    ],
    "data_checks": [],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: R3, R8 and R9 fail material, and V4 is critical"},
    {"id": "2", "text": "V4: candidate 1 ASM-01 says a build with no tag falls back to no-build while REQ-03 keeps the shape; Q1 answered B, so fold B into REQ-03 and OPQ-01 and drop the fallback from ASM-01"},
    {"id": "3", "text": "R8: candidate 1 ASM-01 confirm-by names the team mandate-sandbox-devs; a pin role must confirm"},
    {"id": "4", "text": "V3: candidate 1 REQ-02 relies on 'the fields it carried before' with no defined referent"},
    {"id": "5", "text": "V5: candidate 1 cites outline papers and bare Q numbers in its prose"},
    {"id": "6", "text": "Q1 is answered (applies-to 1) and not yet folded into candidate 1, so the next step is revise"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```

## Stamp

| Field | Value |
|---|---|
| contract-version | 3 |
| skill | run-readiness |
| skill-version | 3.0.0-rc.7 |
| profile | mandate |
| kind | initiative |
| repo | drivestream-lab/mandate-sandbox-meta |
| role | product-manager |
| lane | pm |
| model | claude-haiku-5-5 |
