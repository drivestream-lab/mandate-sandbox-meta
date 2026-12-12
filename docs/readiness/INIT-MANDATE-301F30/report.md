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

# Readiness report — INIT-MANDATE-301F30, round 1

## impact

Candidate 1 (`docs/prd/INIT-MANDATE-301F30/1.md`) asks for one additive field, the release tag the running `mandate-sandbox-svc` was built from, in the health answer. It is the only candidate. The job is an operator reading the running release on the first try (brief, MAN-2006). The candidate is not ready for promotion: its success measure counts the release team's check, not the operator's read, and several rows fail. Handover is **no**.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` is `planned`, stack `python-backend`. CAP-01 and CAP-02 map to it (R13 PASS). No as-built code was read.

## questions

- **Q1 of 1 — How is the operator's first-try read counted for success?** Blocking, raiser product-manager, kind `success`. Answered **A, with three conditions** by the Senior Product Manager (MAN-2019, recorded in `questions.md`). Operators report per environment in OPQ-01 whether the health answer showed the running release on the first try, as one yes/no with no operator identity. Silence counts as not met. The PRD must say so: `counted_by` stays `actor`, the prose says operators report and the Release & Ops Lead counts, and the report is added to `data_flows` (basis `not-personal`, third party `none`, decision PDC-05). REQ-04 stays the field check, not the measure.

## eval

### Candidate 1

**R1–R15**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | no | "Trigger: the verification walk acd91518, named in the brief (MAN-2006)." |
| R2 | PASS | no | "| REQ-04 | CAP-02 |" |
| R3 | PASS | no | "REQ-03 … The same release tag is shown both times. \| unit" |
| R4 | PASS | no | "| REQ-04 | error and empty (CAP-02) |" |
| R5 | FAIL | yes | "The release tag is set when the service is built" (nfr Operations); no build or release actor in `actors` |
| R6 | FAIL | yes | CTR-01 consumer: "every caller of the health answer (operators and other callers who can read it today)" |
| R7 | PASS | no | "Performance: N/A. The tag is fixed per build; no work per request beyond reading it." |
| R7a | PASS | no | "Untrusted input: none. The tag is set at build time and no caller supplies it." |
| R7b | PASS | no | "Data flow: the release tag in the health answer reply." |
| R8 | PASS | no | ASM-01 confirm-by "Release & Ops Lead, prd-gate" (confirmer role is a finding, below) |
| R9 | PASS | no | "OPQ-01 … \| Release & Ops Lead \| no \| spec" |
| R10 | PASS | no | "Rewording INIT-MANDATE-009's line in this initiative" |
| R11 | FAIL | yes | REQ-01 "shows the release tag … next to the existing up/down answer" |
| R12 | PASS | no | "Owner of INIT-MANDATE-009: corrects the wording" |
| R13 | PASS | no | "config/service-catalog-drivestream-lab.yaml (`mandate-sandbox-svc` is `planned`)" |
| R14 | PASS | no | "\| CAP-01 … \| JRN-01 \|" |
| R15 | FAIL | yes | "The per-environment check in REQ-04 is evidence that the field is present and correct; it is not the outcome." |

**V1–V6**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | FAIL | should-fix | REQ-01 "next to the existing up/down answer" (layout in REQ text) |
| V2 | PASS | none | "Rewording INIT-MANDATE-009's line in this initiative (outline Q3; left to 009's owner, PDC-03)" |
| V3 | FAIL | critical | REQ-02 "is the same as before this change": the current field set is not defined here, and the service is `planned` (catalogue; ASM-01 evidence) |
| V4 | FAIL | critical | manifest `"counted_by": "actor"` against prose "counted by hand in the release notes" (Release & Ops Lead). Also `"lands_in": "pm-notes"` against "release notes" |
| V5 | FAIL | should-fix | walk-time citations in the body: "(Q1, MAN-2008)", "MAN-2013 item 5", "MAN-2016", "MAN-2017", "C6" |
| V6 | N/A | none | absent: no rival, as handover is no |

Also V4 (should-fix): intent says "Today the health answer … says only that the service is up", but ASM-01 says the service is `planned` and the desk has no health code for it.

**H1 (manifest honesty, item by item)**

| Item | Holds | Prose id | Quote |
|---|---|---|---|
| adjacent: 009 line (amended) | yes | REQ-01 | "The answer shows the release tag …" |
| exposure: PDC-02 | yes | PDC-02 | "The tag is visible to every caller who can read the health answer (PDC-02)." |
| data flow: tag to message | yes | PDC-06 | "No third party receives it, subject to ASM-02." |
| untrusted_input: none | yes | REQ-02 | "Untrusted input: none." |
| H1 row | **FAIL, critical** | REQ-04, ASM-03 | `"counted_by": "actor"` does not match the prose: the count is the Release & Ops Lead's check (REQ-04, ASM-03). |

**Counts:** material FAILs 4 (R5, R6, R11, R15). Critical 3 (V3, V4, H1). Should-fix 2 (V1, V5), plus the V4 intent note. Pending decision: PDC-05 (Q1 answered, not yet folded in). Confirmer finding: ASM-01, ASM-02 and ASM-03 name `Release & Ops Lead`, not a pin role.

**Handover: no.**

### Comparison

One candidate. No comparison.

### Recommendation

`revise` for the latest candidate, n=1. Answers fold into n=1 through write-prd. No rival or promotion is possible while handover is no.

1. Candidate 1 is handover **no**: material FAILs R5, R6, R11 and R15.
2. Candidate 1 has Critical rows V3, V4 and H1 (REQ-02 referent; `counted_by` mismatch).
3. Q1 is answered (A, with conditions). PDC-05 is pending until write-prd folds the answer in.
4. ASM-01, ASM-02 and ASM-03 name `Release & Ops Lead` as confirmer, which is not a pin role.

### Findings for write-prd

- Fold Q1 into `success-measure`, the manifest `success` and `data_flows`, and PDC-05, as the three conditions say.
- REQ-01: remove "next to the existing up/down answer" (layout).
- REQ-02: define the current field set of the health answer, or state the referent without "same as before".
- CTR-01: name the consumers as services or external systems; operators are persons and belong in the data flow.
- Add the build or release actor who sets the tag to `actors`.
- Make `lands_in` match the prose (release notes).
- Remove walk-time citations (outline Q1–Q5, MAN-2008, MAN-2013, MAN-2016, MAN-2017, C6) from the body.
- Intent: state the health answer as a planned service, not as a present fact, unless evidence shows it exists.
- ASM-01 default: state the consequence exactly. It says the PRD "proceeds" only after the owner is asked again, which the candidate does not allow for.
- ASM-01, ASM-02 and ASM-03: name a pin-role confirmer (`release-decider` or `product-manager`), or record why none fits.

## red-team

Not run. The red team runs only for a lone handover-yes candidate. Candidate 1 is handover no.

## manifest

```json
{
  "id": "INIT-MANDATE-301F30",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-301F30/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "docs/readiness/INIT-MANDATE-301F30/questions.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "Trigger: the verification walk acd91518, named in the brief (MAN-2006)."},
        "R2": {"verdict": "PASS", "quote": "| REQ-04 | CAP-02 |"},
        "R3": {"verdict": "PASS", "quote": "REQ-03 … The same release tag is shown both times."},
        "R4": {"verdict": "PASS", "quote": "| REQ-04 | error and empty (CAP-02) |"},
        "R5": {"verdict": "FAIL", "material": true, "quote": "The release tag is set when the service is built"},
        "R6": {"verdict": "FAIL", "material": true, "quote": "every caller of the health answer (operators and other callers who can read it today)"},
        "R7": {"verdict": "PASS", "quote": "Performance: N/A. The tag is fixed per build; no work per request beyond reading it."},
        "R7a": {"verdict": "PASS", "quote": "Untrusted input: none. The tag is set at build time and no caller supplies it."},
        "R7b": {"verdict": "PASS", "quote": "Data flow: the release tag in the health answer reply."},
        "R8": {"verdict": "PASS", "quote": "Release & Ops Lead, prd-gate"},
        "R9": {"verdict": "PASS", "quote": "OPQ-01 | Which environments … | Release & Ops Lead | no | spec"},
        "R10": {"verdict": "PASS", "quote": "Rewording INIT-MANDATE-009's line in this initiative"},
        "R11": {"verdict": "FAIL", "material": true, "quote": "shows the release tag … next to the existing up/down answer"},
        "R12": {"verdict": "PASS", "quote": "Owner of INIT-MANDATE-009: corrects the wording"},
        "R13": {"verdict": "PASS", "quote": "config/service-catalog-drivestream-lab.yaml (mandate-sandbox-svc is planned)"},
        "R14": {"verdict": "PASS", "quote": "| CAP-01 | Read the release the running service was built from, from the health answer | JRN-01 |"},
        "R15": {"verdict": "FAIL", "material": true, "quote": "The per-environment check in REQ-04 is evidence that the field is present and correct; it is not the outcome."},
        "V1": {"verdict": "FAIL", "severity": "should-fix", "quote": "next to the existing up/down answer"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "Rewording INIT-MANDATE-009's line in this initiative (outline Q3; left to 009's owner, PDC-03)"},
        "V3": {"verdict": "FAIL", "severity": "critical", "quote": "is the same as before this change"},
        "V4": {"verdict": "FAIL", "severity": "critical", "quote": "\"counted_by\": \"actor\" against prose counted by hand in the release notes (Release & Ops Lead)"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "(Q1, MAN-2008)"},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "absent"},
        "H1": {"verdict": "FAIL", "severity": "critical", "quote": "\"counted_by\": \"actor\" does not match the prose count (REQ-04, ASM-03)"}
      },
      "adjacent_checks": [
        {"prd": "INIT-MANDATE-009", "line": "The service stores nothing today and nothing existing changes.", "declared_effect": "amended", "holds": true, "prose_id": "REQ-01", "quote": "The answer shows the release tag the service was built from, next to the existing up/down answer."}
      ],
      "exposure_checks": [
        {"what": "the release tag in the reply of the health answer", "holds": true, "prose_id": "PDC-02", "quote": "The tag is visible to every caller who can read the health answer (PDC-02)."}
      ],
      "data_checks": [
        {"data": "the release tag, in the reply of the health answer", "to": "message", "holds": true, "prose_id": "PDC-06", "quote": "No third party receives it, subject to ASM-02."}
      ],
      "input_checks": [],
      "pending_decisions": [
        {"n": 1, "decision": "PDC-05", "q": "Q1"}
      ]
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no: material FAILs R5, R6, R11 and R15"},
      {"id": "2", "text": "candidate 1 has Critical rows V3, V4 and H1 (REQ-02 referent; counted_by mismatch)"},
      {"id": "3", "text": "candidate 1 has Q1 answered A with conditions; PDC-05 is pending until write-prd folds it in"},
      {"id": "4", "text": "candidate 1 names Release & Ops Lead as confirmer for ASM-01, ASM-02 and ASM-03, which is not a pin role"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
