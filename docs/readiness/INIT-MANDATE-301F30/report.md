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

# Readiness report — INIT-MANDATE-301F30, round 2

## impact

Candidate 1 (`docs/prd/INIT-MANDATE-301F30/1.md`, committed at 19c1381) asks for one additive field, the release tag the running `mandate-sandbox-svc` was built from, in the health answer. It is the only candidate. The job is an operator reading the running release on the first try (brief, MAN-2006). Round 2 folds in the Q1 answer and most round 1 findings: the success measure now counts the operator's read, and the consistency, ambiguity and honesty rows pass. Three material rows still fail: the actor list omits the Product Manager who records the count, the operator report is a user input that is stored and forwarded without stated handling, and the per-environment check result sent to the Product Manager is an undeclared data flow. Handover is **no**.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` is `planned`, stack `python-backend`. CAP-01 and CAP-02 map to it (R13 PASS). Live PRDs read for V2: `docs/prd/INIT-MANDATE-009.md` (the line it declares amended) and `docs/prd/INIT-MANDATE-001.md` (a different service, fx-api; no line touched). No as-built code was read.

## questions

- **Q1 of 1 — How is the operator's first-try read counted for success?** Answered **A, with three conditions** by the Senior Product Manager (recorded in `questions.md`, round 1). Folded in this round (see eval, success and PDC-05 rows).
- **Condition (3) superseded on one point.** Condition (3) names the release notes as the place the count is written. The Senior Product Manager decided on MAN-2021 that the count lands in PM notes (`success.lands_in: pm-notes`, option A). The PRD follows that decision. The Q1 answer text in `questions.md` is not edited here; the recorded answer stays as the PM gave it.
- **No new question this round.** The three material FAILs are declaration fixes that write-prd can make from answers already recorded. No open decision is blocking, so nothing is raised to the Senior Product Manager.

## eval

### Candidate 1

**R1–R15**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | no | "Trigger: the verification walk acd91518, named in the brief. The brief gives no date." |
| R2 | PASS | no | "\| REQ-04 \| CAP-02 \|" (CAP-01 → REQ-01–03; CAP-02 → REQ-04) |
| R3 | PASS | no | "REQ-03 … The same release tag the service … shown twice" — "An operator asks the health answer twice in a row \| The same release tag is shown both times. \| unit" |
| R4 | PASS | no | "\| REQ-04 \| error and empty (CAP-02) \| An environment with a missing or different tag fails the check" |
| R5 | FAIL | yes | actors table has no Product Manager, yet success-measure says "gives the count to the Product Manager, who records it in PM notes (`pm-notes`)" and JRN-02 step 3 "recorded in PM notes" |
| R6 | PASS | no | CTR-01 consumer: "services and external systems that poll the health answer today" |
| R7 | PASS | no | "Performance: N/A. The tag is fixed per build; no work per request beyond reading it." (all eight areas listed in manifest `nfr`) |
| R7a | FAIL | yes | "Untrusted input: none. The tag is set at build time and no caller supplies it." — but data flow 2: "each operator's yes/no report per environment, sent to the Release & Ops Lead … the count is recorded in PM notes". That input is user-supplied, forwarded and stored, and its handling is not stated in nfr Security or `untrusted_input` |
| R7b | FAIL | yes | JRN-02 step 3 "The result is given to the Product Manager and recorded in PM notes"; REQ-04 negative path "is reported to the Product Manager and recorded in PM notes". Only two `data_flows` entries exist; this per-environment check result to a person is not declared in `data_flows` or nfr Privacy |
| R7a/R7b detail | — | — | see write-prd findings 3 and 4 |
| R8 | PASS | no | ASM-01 "evidence: none", kill assumption, confirm-by "release-decider, prd-gate" (a pin role, confirmed by the prd gate) |
| R9 | PASS | no | "\| OPQ-01 \| Which environments … \| release-decider \| no \| spec \|" |
| R10 | PASS | no | "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)" |
| R11 | PASS | no | REQ-01 "The answer shows the release tag the service was built from." (layout phrase removed) |
| R12 | PASS | no | "Owner of INIT-MANDATE-009: corrects the wording of 009's 'nothing existing changes' line at its next change." |
| R13 | PASS | no | "config/service-catalog-drivestream-lab.yaml (`mandate-sandbox-svc` is `planned`)" |
| R14 | PASS | no | "\| CAP-02 \| Confirm after a release … \| JRN-02 \|" |
| R15 | PASS | no | "Counted: in each environment in OPQ-01, an operator reports one yes or no …"; destination "pm-notes", consistent with nfr Privacy and data flow 2 |

**V1–V6**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01 "The answer shows the release tag the service was built from." (no layout, storage or route) |
| V2 | PASS | none | "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)." 009 line "The service stores nothing today and nothing existing changes." is named in non-goals and decisions (PDC-03). 001 (fx-api): "INIT-MANDATE-001 (fx-api, a different service): no line touched." |
| V3 | PASS | none | No vague-list hit in any REQ, negative-path, nfr or success-measure cell. REQ-02 "Every field of the health answer other than the release tag keeps its value and meaning" replaces round 1's "same as before" referent |
| V4 | PASS | none | manifest `"counted_by": "actor"` matches prose "The Release & Ops Lead counts the reports"; `"lands_in": "pm-notes"` matches success-measure "who records it in PM notes (`pm-notes`)" and nfr Privacy |
| V5 | FAIL | should-fix | Walk-time paper citations remain: intent "Source: the brief and the outline, \"problem\""; job "Shapes considered (outline)"; PDC-05 source "readiness: \"How is the operator's first-try read counted …\"". Round 1's MAN-IDs and bare Q-numbers are gone from the body |
| V6 | N/A | none | absent: no rival, handover is no |

**H1 (manifest honesty, item by item)**

| Item | Holds | Prose id | Quote |
|---|---|---|---|
| adjacent: "The service stores nothing today and nothing existing changes." (amended) | yes | REQ-01 | "The answer shows the release tag the service was built from." |
| exposure: the release tag in the health answer reply | yes | PDC-02 | "The tag is visible to every caller who can read the health answer (PDC-02)." |
| data flow 1: the release tag, to message | yes | PDC-06 | "No third party receives it, subject to ASM-02." |
| data flow 2: the operator's yes/no report per environment, to message | yes | PDC-08 | "Basis: not-personal, because a report carries no operator identity (PDC-08). Third party: none." |
| success: counted_by actor | yes | success-measure | "Counted: in each environment in OPQ-01, an operator reports one yes or no …" |
| success: window within one release | yes | success-measure | "Window: within one release (the release that carries the field)." |
| negative_paths: CAP-02 error and empty → REQ-04 | yes | REQ-04 | "An environment where the tag is missing or different fails the check." |
| assumptions: kills_shape and evidence | yes | ASM-01–04 | ASM-01 "none … kills shape"; ASM-02/03 "assumed … Not shape-killing"; ASM-04 "assumed … Kills shape" |
| untrusted_input: none | yes | nfr Security | "Untrusted input: none." (see R7a finding; the manifest entry is empty, so there is nothing to judge here) |

H1 row: **PASS, severity none**. Every declared item holds against its prose.

**Counts:** material FAILs **3** (R5, R7a, R7b). Critical **0**. Should-fix **1** (V5). Pending owner decisions: none. Lint: `prd_lint.py` PASS.

**Handover: no.**

### Comparison

One candidate. No comparison.

### Recommendation

`revise` for the latest candidate, n=1. Answers fold into n=1 through write-prd. No rival or promotion is possible while handover is no.

1. Candidate 1 is handover **no**: material FAILs R5 (Product Manager who records the count is not an actor), R7a (operator report is an input stored and forwarded with no stated handling) and R7b (the per-environment check result sent to the Product Manager is an undeclared data flow).
2. Candidate 1 has no Critical rows. Round 1's Critical rows V3, V4 and H1 now PASS, and round 1 material rows R6, R11 and R15 now PASS.
3. Q1 conditions (1) and (2) and the data-flow part of (3) are folded in (PDC-05, PDC-08, success-measure, threshold). Condition (3)'s release-notes destination is superseded by the Senior Product Manager's `pm-notes` decision (MAN-2021), and the PRD follows it.
4. V5 is should-fix only: intent, job and PDC-05 still cite the outline and readiness papers. This does not block handover.

### Findings for write-prd

1. **R5 (material):** add the Product Manager to `actors` with its action: records the count in PM notes (success-measure, JRN-02 step 3). Name the Senior Product Manager too if it reads the per-environment result, or state why it does not.
2. **R7a (material):** declare the operator's yes/no report as an `untrusted_input` entry, and state its handling in nfr Security: accepted only as yes or no, one per environment; any other answer is refused; no free text is kept. Keep `untrusted_input` in the manifest in step.
3. **R7b (material):** add a `data_flows` entry for the per-environment check result (tag match or mismatch, environment name) from the Release & Ops Lead to the Product Manager, recorded in PM notes. State who sees it, retention, basis (not-personal: the tag names a build, and the result carries no person) and third party (none). Mirror it in nfr Privacy.
4. **V5 (should-fix):** replace "Source: the brief and the outline" and "(outline)" with the source document's own name without the walk paper ("the brief"), and drop the "readiness:" source labels in PDC-05 and PDC-08 (say "decided in readiness round 1" only if the Q-number is kept out).
5. Q1 condition (3) in `questions.md` still says release notes. Leave it as recorded; the Senior Product Manager's MAN-2021 decision is the reason for the `pm-notes` destination in the PRD.

## red-team

Not run. The red team runs only for a lone handover-yes candidate. Candidate 1 is handover no.

## manifest

```json
{
  "id": "INIT-MANDATE-301F30",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R5", "R6", "R11", "R15", "V1", "V3", "V4", "V5", "H1"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-301F30/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "docs/readiness/INIT-MANDATE-301F30/report.md",
    "docs/readiness/INIT-MANDATE-301F30/questions.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "Trigger: the verification walk acd91518, named in the brief. The brief gives no date."},
      "R2": {"verdict": "PASS", "quote": "| REQ-04 | CAP-02 |"},
      "R3": {"verdict": "PASS", "quote": "The same release tag is shown both times."},
      "R4": {"verdict": "PASS", "quote": "An environment with a missing or different tag fails the check"},
      "R5": {"verdict": "FAIL", "material": true, "quote": "gives the count to the Product Manager, who records it in PM notes (`pm-notes`)"},
      "R6": {"verdict": "PASS", "quote": "services and external systems that poll the health answer today"},
      "R7": {"verdict": "PASS", "quote": "Performance: N/A. The tag is fixed per build; no work per request beyond reading it."},
      "R7a": {"verdict": "FAIL", "material": true, "quote": "Untrusted input: none. The tag is set at build time and no caller supplies it."},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "The result is given to the Product Manager and recorded in PM notes"},
      "R8": {"verdict": "PASS", "quote": "release-decider, prd-gate"},
      "R9": {"verdict": "PASS", "quote": "| OPQ-01 | Which environments does `mandate-sandbox-svc` run in | release-decider | no | spec |"},
      "R10": {"verdict": "PASS", "quote": "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)."},
      "R11": {"verdict": "PASS", "quote": "The answer shows the release tag the service was built from."},
      "R12": {"verdict": "PASS", "quote": "Owner of INIT-MANDATE-009: corrects the wording of 009's line at its next change."},
      "R13": {"verdict": "PASS", "quote": "config/service-catalog-drivestream-lab.yaml (`mandate-sandbox-svc` is `planned`)"},
      "R14": {"verdict": "PASS", "quote": "| CAP-02 | Confirm after a release | JRN-02 |"},
      "R15": {"verdict": "PASS", "quote": "Counted: in each environment in OPQ-01, an operator reports one yes or no"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer shows the release tag the service was built from."},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "Every field of the health answer other than the release tag keeps its value and meaning"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "\"counted_by\": \"actor\" matches prose \"The Release & Ops Lead counts the reports\""},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "Source: the brief and the outline, \"problem\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "PDC-03 and PDC-08: every declared adjacent, exposure, data_flows and success field holds against REQ-01, PDC-02, PDC-06, PDC-08 and the success-measure"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "The service stores nothing today and nothing existing changes.", "declared_effect": "amended", "holds": true, "prose_id": "REQ-01", "quote": "The answer shows the release tag the service was built from."}
    ],
    "exposure_checks": [
      {"what": "the release tag in the reply of the health answer", "holds": true, "prose_id": "PDC-02", "quote": "The tag is visible to every caller who can read the health answer (PDC-02)."}
    ],
    "data_checks": [
      {"data": "the release tag, in the reply of the health answer", "to": "message", "holds": true, "prose_id": "PDC-06", "quote": "No third party receives it, subject to ASM-02."},
      {"data": "the operator's yes/no report per environment", "to": "message", "holds": true, "prose_id": "PDC-08", "quote": "Basis: not-personal, because a report carries no operator identity (PDC-08)."}
    ],
    "input_checks": [],
    "pending_decisions": []
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no: material FAILs R5 (Product Manager who records the count is not an actor), R7a (operator report stored and forwarded with no stated handling) and R7b (per-environment check result to the Product Manager is undeclared)"},
      {"id": "2", "text": "candidate 1 has no Critical rows: round 1 V3, V4, H1, R6, R11 and R15 now PASS"},
      {"id": "3", "text": "candidate 1 folds in Q1 (PDC-05, PDC-08, success-measure); the release-notes destination of Q1 condition (3) is superseded by the Senior Product Manager's pm-notes decision on MAN-2021, which the PRD follows"},
      {"id": "4", "text": "candidate 1 has V5 should-fix only (outline and readiness citations in intent, job and PDC-05), which does not block handover"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
