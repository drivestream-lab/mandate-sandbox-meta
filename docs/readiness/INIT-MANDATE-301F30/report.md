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

# Readiness report — INIT-MANDATE-301F30, round 3

## impact

Candidate 1 (`docs/prd/INIT-MANDATE-301F30/1.md`, revised in write-prd round 3) asks for one additive field, the release tag the running `mandate-sandbox-svc` was built from, in the health answer. It is the only candidate. Round 3 folds in round 2's findings R5, R7a, R7b and V5 (partly). R5 and R7a now PASS, and the check-result flow (data flow 3) is declared. Scored blind this round, two material rows fail: the CAP-02 "unavailable" negative path has no observable result, and the success count the Release & Ops Lead gives the Product Manager is not declared as a data flow. Both are fixes write-prd can make from recorded answers. Handover is **no**.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` is `planned`, stack `python-backend`. CAP-01 and CAP-02 map to it (R13 PASS). Live PRDs read for V2: `docs/prd/INIT-MANDATE-009.md` (the line "nothing existing changes" it declares, line 108, is named as amended in non-goals and PDC-03) and `docs/prd/INIT-MANDATE-001.md` (a different service, fx-api; `supersedes: null`, no line touched). No in-flight candidate supersedes or is superseded by this one. No as-built code was read.

## questions

- **Q1 — How is the operator's first-try read counted for success?** Answered **A, with three conditions** by the Senior Product Manager (recorded in `questions.md`, round 1). Folded in across rounds 1 and 2 (PDC-05, PDC-08, success-measure, threshold).
- **Q2 — Where does the first-try count land: PM notes or release notes?** Answered **A, PM notes (`pm-notes`)**, decided by the Senior Product Manager on MAN-2021 and recorded in `questions.md` (round 3). Q1 condition (3) stays as first recorded. The record gap flagged in round 3's first pass is closed by Q2; the PRD's `pm-notes` destination now rests on a logged answer.
- **No new question this round.** Both material FAILs can be fixed from recorded answers: R4 from PDC-05 condition (2) ("silence … counts as not met, never as a pass") and R7b from PDC-05 condition (3) and PDC-08. No open decision is blocking, so nothing is raised to the Senior Product Manager.

## eval

### Candidate 1

**R1–R15**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | no | "Trigger: the verification walk acd91518, named in the brief. The brief gives no date." |
| R2 | PASS | no | "\| REQ-04 \| CAP-02 \|" (CAP-01 → REQ-01–03; CAP-02 → REQ-04) |
| R3 | PASS | no | "\| REQ-03 \| CAP-01 \| An operator asks the health answer twice in a row \| The same release tag is shown both times. \| unit \|" |
| R4 | FAIL | yes | manifest `negative_paths.CAP-02.unavailable`: "n/a: an unreachable environment is reported by the check, not by a requirement of its own". The prose negative-paths table has no CAP-02 unavailable row; the "Other categories" line does not name it. No observable result is stated for an environment that cannot be read. |
| R5 | PASS | no | "**Product Manager**: records the count in PM notes (success-measure, JRN-02 step 3), and records the per-environment check result it receives from the Release & Ops Lead (data flow 3)." |
| R6 | PASS | no | "\| CTR-01 \| `mandate-sandbox-svc` \| services and external systems that poll the health answer today \|" |
| R7 | PASS | no | "Performance: N/A. The tag is fixed per build; no work per request beyond reading it." (all eight areas in the nfr section) |
| R7a | PASS | no | "Security: … The operator's yes/no report per environment is accepted only as yes or no, one per environment; any other answer is refused; no free text is kept (PDC-08)." |
| R7b | FAIL | yes | success-measure: "The Release & Ops Lead counts the reports and gives the count to the Product Manager, who records it in PM notes (`pm-notes`)". The three `data_flows` entries do not declare this flow: flow 2 is the individual report to the Release & Ops Lead, flow 3 is the per-environment check result. The count (per-environment yes/no tally) is a message to a person, not declared with who sees it, retention, basis or third party. |
| R8 | PASS | no | "\| ASM-01 \| … \| REQ-01, REQ-03, REQ-04 \| … \| release-decider, prd-gate \| open \|" (kill assumption, evidence `none`, confirmed by the prd gate) |
| R9 | PASS | no | "\| OPQ-01 \| Which environments does `mandate-sandbox-svc` run in, and who checks each one after a release? \| release-decider \| no \| spec \|" |
| R10 | PASS | no | "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)." |
| R11 | PASS | no | "The answer shows the release tag the service was built from." |
| R12 | PASS | no | "\| JRN-02 \| 1. After the release, the Release & Ops Lead asks … \|" (a journey and actor absent from the brief) |
| R13 | PASS | no | "config/service-catalog-drivestream-lab.yaml (`mandate-sandbox-svc` is `planned`)" |
| R14 | PASS | no | "\| CAP-02 \| Confirm after a release, in each environment, … \| JRN-02 \|" |
| R15 | PASS | no | "Counted: in each environment in OPQ-01, an operator reports one yes or no …"; destination "PM notes", consistent with data flow 2 and 3 |

**V1–V6**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "The answer shows the release tag the service was built from." (no layout, storage, route or field name) |
| V2 | PASS | none | "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)." 009 line "The service stores nothing today and nothing existing changes." is named in non-goals and PDC-03. "INIT-MANDATE-001 (fx-api, a different service): no line touched." |
| V3 | PASS | none | Scanned every REQ, negative-path, nfr and success-measure cell. No unexplained vague-list hit. "The same release tag is shown both times" (REQ-03) refers to the tag defined in REQ-01. |
| V4 | PASS | none | "The Release & Ops Lead counts the reports" matches manifest `counted_by: actor` as condition (3) of Q1 requires; "`pm-notes`" in success-measure matches manifest `lands_in` and the nfr Privacy paragraph. |
| V5 | FAIL | should-fix | Walk-time paper citations remain in the decisions table: PDC-01 to PDC-04, PDC-06 and PDC-07 Source cells read `outline: "…"`; PDC-05 and PDC-08 read "decided in readiness round 1"; the challenge heading reads "Challenge (carried from the outline)". Intent and job are now clean ("Source: the brief."). |
| V6 | N/A | none | absent: no rival, handover is no |

**H1 (manifest honesty, item by item)**

| Item | Holds | Prose id | Quote |
|---|---|---|---|
| adjacent: "The service stores nothing today and nothing existing changes." (amended) | yes | PDC-03 | "Adjacent change: INIT-MANDATE-009's line 'nothing existing changes' is amended by this initiative's one additive field (PDC-03)." |
| exposure: the release tag in the reply of the health answer | yes | PDC-02 | "The tag is visible to every caller who can read the health answer (PDC-02)." |
| data flow 1: the release tag, to message | yes | PDC-06 | "No third party receives it, subject to ASM-02." |
| data flow 2: the operator's yes/no report per environment, to message | yes | PDC-08 | "The report carries no identity and … is not personal (PDC-08)." |
| data flow 3: the per-environment check result, to message | yes | PDC-08 | "names an environment and a build, not a person; no third party receives it." |
| untrusted input: the operator's yes/no report per environment | yes | PDC-08 | "accepted only as yes or no … any other answer is refused" (manifest handling `validated` matches) |
| success: counted_by actor | yes | Q1 condition (3) | "The Release & Ops Lead counts the reports and gives the count to the Product Manager" |
| success: window within one release | yes | success-measure | "Window: within one release (the release that carries the field)." |
| success: lands_in pm-notes | yes | success-measure | "who records it in PM notes (`pm-notes`)" |
| negative_paths: CAP-02 error and empty → REQ-04 | yes | REQ-04 | "An environment with a missing or different tag fails the check …" |
| assumptions: kills_shape and evidence | yes | ASM-01–04 | ASM-01 "none … kills shape"; ASM-02/03 "assumed … Not shape-killing"; ASM-04 "assumed … Kills shape" |

H1 row: **PASS, severity none.** Every declared item holds against its prose. The undeclared count flow is an R7b matter, not an H1 one.

**Counts:** material FAILs **2** (R4, R7b). Critical **0**. Should-fix **1** (V5). Pending owner decisions: none. Lint: `prd_lint.py` PASS.

**Handover: no.**

### Comparison

One candidate. No comparison.

### Recommendation

`revise` for the latest candidate, n=1. Answers and recorded conditions fold into n=1 through write-prd. No rival or promotion is possible while handover is no.

1. Candidate 1 is handover **no**: material FAILs R4 (CAP-02 unavailable has no observable result) and R7b (the count given to the Product Manager is not declared in `data_flows`).
2. Candidate 1 has no Critical rows. H1, V3 and V4 PASS. Round 2's R5 and R7a now PASS, and R7b is narrowed to the count flow (the check-result flow is now declared).
3. Both FAILs are fixable from recorded answers, with no new question: R4 by PDC-05 condition (2) ("silence … counts as not met, never as a pass"), R7b by PDC-05 condition (3) and PDC-08.
4. V5 is should-fix only: the PDC Source column and the challenge heading still cite the outline and the readiness papers. This does not block handover.

### Findings for write-prd

1. **R4 (material):** in the negative-paths table, add a CAP-02 row for "unavailable" (an environment the check cannot read) with its observable result. Recorded answer PDC-05 condition (2) gives it: the environment is not met, never a pass. Move the manifest entry to match the prose. Do the same for CAP-02 "repeat" (manifest only today) so each N/A has its reason in the prose.
2. **R7b (material):** add a `data_flows` entry for the success count (per-environment yes/no tally, from the Release & Ops Lead to the Product Manager, recorded in PM notes): who can see it, retention, basis (not-personal, no operator identity, PDC-05/PDC-08), third party (none). Mirror it in nfr Privacy. Reconcile data flow 2's "who can see" (the Release & Ops Lead only) with the count landing in PM notes.
3. **V5 (should-fix):** in the decisions table, replace the `outline: "…"` and "decided in readiness round 1" source cells with the origin of the answer and no paper name (for example "raised in outline Q1" becomes "the Senior Product Manager's answer to the success question"); remove "(carried from the outline)" from the challenge heading.
4. The Q1 answer's condition (3) still says release notes. Leave it as recorded; Q2 in the log records the `pm-notes` destination the PRD uses (see the questions section).

## red-team

Not run. The red team runs only for a lone handover-yes candidate. Candidate 1 is handover no.

## manifest

```json
{
  "id": "INIT-MANDATE-301F30",
  "round": 3,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R5", "R6", "R11", "R15", "V1", "V3", "V4", "V5", "H1"]},
    {"round": 2, "action": "revise", "failed": ["R5", "R7a", "R7b", "V5"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-301F30/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "docs/readiness/INIT-MANDATE-301F30/report.md",
    "docs/readiness/INIT-MANDATE-301F30/questions.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "Trigger: the verification walk acd91518, named in the brief. The brief gives no date."},
      "R2": {"verdict": "PASS", "quote": "| REQ-04 | CAP-02 |"},
      "R3": {"verdict": "PASS", "quote": "The same release tag is shown both times."},
      "R4": {"verdict": "FAIL", "material": true, "quote": "\"unavailable\": \"n/a: an unreachable environment is reported by the check, not by a requirement of its own\""},
      "R5": {"verdict": "PASS", "quote": "**Product Manager**: records the count in PM notes (success-measure, JRN-02 step 3)"},
      "R6": {"verdict": "PASS", "quote": "services and external systems that poll the health answer today"},
      "R7": {"verdict": "PASS", "quote": "Performance: N/A. The tag is fixed per build; no work per request beyond reading it."},
      "R7a": {"verdict": "PASS", "quote": "The operator's yes/no report per environment is accepted only as yes or no, one per environment; any other answer is refused"},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "gives the count to the Product Manager, who records it in PM notes (`pm-notes`)"},
      "R8": {"verdict": "PASS", "quote": "release-decider, prd-gate"},
      "R9": {"verdict": "PASS", "quote": "| OPQ-01 | Which environments does `mandate-sandbox-svc` run in, and who checks each one after a release? | release-decider | no | spec |"},
      "R10": {"verdict": "PASS", "quote": "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)."},
      "R11": {"verdict": "PASS", "quote": "The answer shows the release tag the service was built from."},
      "R12": {"verdict": "PASS", "quote": "| JRN-02 | 1. After the release, the Release & Ops Lead asks the health answer in each environment."},
      "R13": {"verdict": "PASS", "quote": "config/service-catalog-drivestream-lab.yaml (`mandate-sandbox-svc` is `planned`)"},
      "R14": {"verdict": "PASS", "quote": "| CAP-02 | Confirm after a release, in each environment, that the health answer shows the tag the build was made from | JRN-02 |"},
      "R15": {"verdict": "PASS", "quote": "Counted: in each environment in OPQ-01, an operator reports one yes or no"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer shows the release tag the service was built from."},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "The same release tag is shown both times."},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "The Release & Ops Lead counts the reports and gives the count to the Product Manager"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-01 source: outline: \"Which shape does the job?\"; challenge heading: \"Challenge (carried from the outline)\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "Adjacent change: INIT-MANDATE-009's line 'nothing existing changes' is amended by this initiative's one additive field (PDC-03)."}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "The service stores nothing today and nothing existing changes.", "declared_effect": "amended", "holds": true, "prose_id": "PDC-03", "quote": "Adjacent change: INIT-MANDATE-009's line 'nothing existing changes' is amended by this initiative's one additive field (PDC-03)."}
    ],
    "exposure_checks": [
      {"what": "the release tag in the reply of the health answer", "holds": true, "prose_id": "PDC-02", "quote": "The tag is visible to every caller who can read the health answer (PDC-02)."}
    ],
    "data_checks": [
      {"data": "the release tag, in the reply of the health answer", "to": "message", "holds": true, "prose_id": "PDC-06", "quote": "No third party receives it, subject to ASM-02."},
      {"data": "the operator's yes/no report per environment", "to": "message", "holds": true, "prose_id": "PDC-08", "quote": "The report carries no identity and … is not personal (PDC-08)."},
      {"data": "the per-environment check result: environment name and whether the release tag matches or differs", "to": "message", "holds": true, "prose_id": "PDC-08", "quote": "names an environment and a build, not a person; no third party receives it."}
    ],
    "input_checks": [
      {"input": "the operator's yes/no report per environment", "holds": true, "prose_id": "PDC-08", "quote": "accepted only as yes or no, one per environment; any other answer is refused; no free text is kept (PDC-08)."}
    ],
    "pending_decisions": []
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no: material FAILs R4 (CAP-02 unavailable has no observable result) and R7b (the count given to the Product Manager is not declared in data_flows)"},
      {"id": "2", "text": "candidate 1 has no Critical rows: H1, V3 and V4 PASS; round 2's R5 and R7a now PASS and R7b is narrowed to the count flow"},
      {"id": "3", "text": "both FAILs are fixable from recorded answers with no new question: R4 by PDC-05 condition (2), R7b by PDC-05 condition (3) and PDC-08"},
      {"id": "4", "text": "candidate 1 has V5 should-fix only (outline and readiness citations in the PDC source cells and the challenge heading), which does not block handover"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
