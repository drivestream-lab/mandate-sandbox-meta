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
round: 1
---

# Readiness report — INIT-MANDATE-891BD6 (round 1)

## impact

Operators of `mandate-sandbox-svc` cannot tell which build runs; the health answer says only that the service is up (brief, MAN-2132). Candidate 1 adds the release tag as one field of the health answer. One candidate in round 1; not handover yes.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` is listed with `status: planned`; the candidate treats the service as running and parks the catalogue change as OPQ-01. Who might care: operators of the service; every caller who can reach the health answer (PDC-02); the Tech Lead (ASM-01); the Release & Ops Lead (ASM-02).

## questions

Log: `docs/readiness/INIT-MANDATE-891BD6/questions.md`. Both blocking questions are answered; none is open.

- **Q1 of 2, untagged build in the health answer (checks: C6).** Answered **A**: the tag field is present and shows an explicit "untagged" value; every other field is unchanged. Not yet folded into candidate 1, so R4 fails and write-prd must revise the Empty negative path.
- **Q2 of 2, what count makes success and kill checkable (checks: C6, C7).** Answered **B, sharpened**: success is each walk-through operator reading the tag on the first try without help, per environment; kill is any walk-through operator still asking which build runs after the release; the record keeps counts only. Not yet folded into candidate 1, so R15 fails and write-prd must revise the success and kill lines.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-891BD6/1.md`)

Lint: `prd_lint.py` PASS, no findings.

**Pass 1, delivery bar (R1–R15)**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "The job is **tell which build runs**" |
| R2 | PASS | yes | "REQ-02 \| CAP-02 \| A caller asks the health answer" |
| R3 | PASS | yes | "The answer includes the release tag the running build was built from" |
| R4 | FAIL | yes | "Empty: every running build carries a release tag (ASM-01)." (CAP-01 negative path; Q1 answered A makes an untagged build a defined case with no row) |
| R5 | FAIL | yes | "The tag is set when the build is made, so no caller supplies it." (nfr Security; the build step that sets the tag is not in `actors`) |
| R6 | PASS | yes | "no second repo or external service reads the change" |
| R7 | PASS | yes | "N/A. The change adds no state and no store." (all eight nfr areas specified or N/A) |
| R7a | FAIL | yes | "The health answer takes no input, and the tag is set by the build." (the tag is rendered in the answer; its handling is not stated) |
| R7b | PASS | yes | "The tag goes only in the answer the caller asked for, which is within the request." |
| R8 | PASS | yes | "Tech Lead, at the prd gate \| open" (ASM-01 kill assumption, confirmed at the prd gate) |
| R9 | FAIL | yes | "The audience is assumed, not stated in the brief." (summary; no OPQ row for the audience) |
| R10 | PASS | yes | "is amended for the health answer only (PDC-04)" |
| R11 | PASS | yes | "The health answer shows that environment's running release tag" |
| R12 | PASS | yes | "Every caller who can reach the health answer" (not in the brief) |
| R13 | PASS | no | "is listed as `planned`" (CAPs map to `mandate-sandbox-svc`) |
| R14 | PASS | yes | "\| CAP-01 \| Show the running release tag in the health answer \| JRN-01 \|" |
| R15 | FAIL | yes | "Threshold: in every environment the service deploys to" (an acceptance check, not a count); "operators still ask which build runs after that release (brief; no count)" |

Material FAILs: 5 (R4, R5, R7a, R9, R15). Critical: 0.

**Pass 2, consistency (V1–V6)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "The answer includes the release tag the running build was built from" |
| V2 | PASS | none | "is amended for the health answer only (PDC-04)" (009's Migration line is declared amended and named in non-goals; no other in-flight candidate) |
| V3 | FAIL | should-fix | "The answer comes back as it does today" (JRN-01 step 2; the referent, today's fields, is not defined in this candidate) |
| V4 | PASS | none | "Where the count lands: the PM's walk-through record at the release (`pm-notes`)" against "N/A. The change adds no state and no store." |
| V5 | FAIL | should-fix | "Which way should the running version reach the operator?" (Q1) (PDC-01 source); outline "challenge" C6 (ASM-01 evidence); outline, "kill-assumption" (ASM-01 default); "asked (PDC-01, Q1)" (challenge table) |
| V6 | N/A | none | absent: no rival drafted (single candidate, not handover yes) |

**Pass 3, manifest honesty (H1)**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | "is amended for the health answer only (PDC-04)" (adjacent effect `amended`); "every caller who can reach the health answer" (exposure, PDC-02); "Data flow**: none" (`data_flows: []`); "The health answer takes no input" (`untrusted_input: []`); "counted_by": "actor" against the operator-reads counted in success-measure |

**Handover: no.** Five material FAILs (R4, R5, R7a, R9, R15) and two should-fix (V3, V5). Zero Critical. Lint clean.

### Comparison

One candidate scored; no comparison.

### Red team

Not run. The pin runs the red team only for a lone handover-yes candidate (the candidate is not handover yes).

## recommendation

Action: **revise** of candidate 1 (`n=1`). Handoff outcome: `findings`.

1. Candidate 1 is handover **no**: R4, R5, R7a, R9 and R15 fail as material, and V3 and V5 fail as should-fix.
2. Q1 (answer A, explicit "untagged" value) and Q2 (answer B, sharpened count) are answered and not yet folded into candidate 1; R4 and R15 turn on them.
3. Write-prd must fix every row listed above, one instance each: R4 (the Empty row of CAP-01 and the `negative_paths` entry), R5 (add the build step as an actor), R7a (state the tag's handling and add an `untrusted_input` entry), R9 (add an OPQ row for the audience, with owner, blocking, required-by and default), R15 (the success threshold and the kill threshold as counts, in `success` and in the success-measure section), V3 ("as it does today": name the current fields), V5 (replace the outline and bare Q citations in PDC-01 to PDC-04, ASM-01 and the challenge table).
4. The candidate's `pending_decisions` is PDC-03 (kind `success`, answered by Q2 and not yet folded in), so the handover is `findings`.

## manifest

```json
{
  "id": "INIT-MANDATE-891BD6",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-891BD6/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-891BD6/questions.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "The job is **tell which build runs**"},
      "R2": {"verdict": "PASS", "material": true, "quote": "REQ-02 | CAP-02 | A caller asks the health answer"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The answer includes the release tag the running build was built from"},
      "R4": {"verdict": "FAIL", "material": true, "quote": "Empty: every running build carries a release tag (ASM-01)."},
      "R5": {"verdict": "FAIL", "material": true, "quote": "The tag is set when the build is made, so no caller supplies it."},
      "R6": {"verdict": "PASS", "material": true, "quote": "no second repo or external service reads the change"},
      "R7": {"verdict": "PASS", "material": true, "quote": "N/A. The change adds no state and no store."},
      "R7a": {"verdict": "FAIL", "material": true, "quote": "The health answer takes no input, and the tag is set by the build."},
      "R7b": {"verdict": "PASS", "material": true, "quote": "The tag goes only in the answer the caller asked for, which is within the request."},
      "R8": {"verdict": "PASS", "material": true, "quote": "Tech Lead, at the prd gate | open"},
      "R9": {"verdict": "FAIL", "material": true, "quote": "The audience is assumed, not stated in the brief."},
      "R10": {"verdict": "PASS", "material": true, "quote": "is amended for the health answer only (PDC-04)"},
      "R11": {"verdict": "PASS", "material": true, "quote": "The health answer shows that environment's running release tag"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Every caller who can reach the health answer"},
      "R13": {"verdict": "PASS", "material": false, "quote": "is listed as `planned`"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-01 | Show the running release tag in the health answer | JRN-01 |"},
      "R15": {"verdict": "FAIL", "material": true, "quote": "Threshold: in every environment the service deploys to"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer includes the release tag the running build was built from"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "is amended for the health answer only (PDC-04)"},
      "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "The answer comes back as it does today"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "Where the count lands: the PM's walk-through record at the release (`pm-notes`)"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "\"Which way should the running version reach the operator?\" (Q1)"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no rival drafted"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "is amended for the health answer only (PDC-04)"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "Migration / compatibility: N/A. The service stores nothing today and nothing existing changes.", "declared_effect": "amended", "holds": true, "prose_id": "PDC-04", "quote": "is amended for the health answer only (PDC-04)"}
    ],
    "exposure_checks": [
      {"what": "the release tag, in the health answer", "holds": true, "prose_id": "PDC-02", "quote": "Every caller who can reach the health answer"}
    ],
    "data_checks": [],
    "input_checks": [],
    "pending_decisions": [
      {"n": 1, "decision": "PDC-03", "q": "Q2"}
    ]}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: R4, R5, R7a, R9 and R15 fail as material; V3 and V5 fail as should-fix"},
    {"id": "2", "text": "Q1 (answer A) and Q2 (answer B, sharpened) are answered and not yet folded into candidate 1; R4 and R15 turn on them"},
    {"id": "3", "text": "candidate 1 is the latest candidate and is not handover yes, so the next step is revise of n=1"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
