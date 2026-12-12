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

# Readiness report — INIT-MANDATE-301F30, round 4

## impact

Candidate 1 (`docs/prd/INIT-MANDATE-301F30/1.md`, revised in write-prd round 4, committed as 2fa21c35fee0) is still the only candidate and is handover **no**. Round 4 folds in round 3's findings: R4 (the CAP-02 unavailable row and its prose N/A reason), R7b (the success count as data flow 4, mirrored in nfr Privacy) and V5 (the decision Source cells and the challenge heading) now pass. Scored blind this round, two material rows fail and one critical H1 row fails: the CAP-01 `error` N/A is declared only in the manifest; the CAP-01 `unavailable` row states a result only for the case where the service answers; and data flows 3 and 4 name where the data is kept but no retention period. All three are fixable from the candidate's own facts and recorded answers, so no new question is raised.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` is `planned`, stack `python-backend`. CAP-01 and CAP-02 map to it (R13 PASS). Live PRDs read for V2: `docs/prd/INIT-MANDATE-009.md` (line 108, "The service stores nothing today and nothing existing changes.", named as amended in non-goals and PDC-03) and `docs/prd/INIT-MANDATE-001.md` (fx-api, a different service; no health or service line touched; `supersedes: null`). A `supersedes:` search over `docs/prd/*.md` found no in-flight candidate that supersedes or is superseded by this one. No as-built code was read.

## questions

- **Q1 — How is the operator's first-try read counted for success?** Answered **A, with three conditions** by the Senior Product Manager (round 1, recorded in `questions.md`). Folded into PDC-05 and PDC-08.
- **Q2 — Where does the first-try count land: PM notes or release notes?** Answered **A, PM notes (`pm-notes`)**, decided by the Senior Product Manager on MAN-2021 (round 3, recorded in `questions.md`). Folded into success-measure, data flows 2 to 4 and nfr Privacy.
- **No new question this round.** The three fixes use recorded answers and the candidate's own facts: the CAP-01 `error` N/A is the candidate's own manifest declaration, and the unavailable result and the retention period are write-prd's to state. The retention period goes into a non-blocking open question with a default, as R9 requires. No blocking question is open. Pending owner decisions: none.

## eval

### Candidate 1

**R1–R15**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | no | "Trigger: the verification walk acd91518, named in the brief. The brief gives no date." |
| R2 | PASS | no | "| REQ-04 | CAP-02 |" (CAP-01 → REQ-01 to REQ-03; CAP-02 → REQ-04) |
| R3 | PASS | no | "The same release tag is shown both times." (REQ-03, evidence unit) |
| R4 | FAIL | yes | CAP-01 `error`: the manifest reads "n/a: the health answer takes no input", but the prose negative-paths table has no CAP-01 error row and "Other categories" does not name it. CAP-01 `unavailable` (REQ-02): "| REQ-02 | unavailable (CAP-01) | When the service answers, the up/down answer and every other field are unchanged |" states a result only when the service answers, not for the case it is named for. CAP-02 rows (error and empty, unavailable, repeat and the rest) PASS. |
| R5 | PASS | no | "**Product Manager**: records the count in PM notes (success-measure, JRN-02 step 3)" |
| R6 | PASS | no | "| CTR-01 | `mandate-sandbox-svc` | services and external systems that poll the health answer today |" |
| R7 | PASS | no | "Performance: N/A. The tag is fixed per build; no work per request beyond reading it." (all eight areas specified or N/A) |
| R7a | PASS | no | "The operator's yes/no report is accepted only as yes or no, one per environment; any other answer is refused; no free text is kept (PDC-08)." |
| R7b | FAIL | yes | Data flow 4: "Retention: kept in PM notes; no separate copy is made." Data flow 3: "Retention: kept in PM notes with the count and not kept elsewhere; no separate copy is made." Neither states how long the data is kept. Data flows 1 and 2 state theirs ("not kept", OPQ-02). Who sees, basis and third party are declared for all four flows. |
| R8 | PASS | no | ASM-01: evidence "none"; confirm by "release-decider, prd-gate" (kill assumption confirmed by the prd gate) |
| R9 | PASS | no | "| OPQ-01 | Which environments does `mandate-sandbox-svc` run in, and who checks each one after a release? | release-decider | no | spec |" |
| R10 | PASS | no | "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)." |
| R11 | PASS | no | "The answer shows the release tag the service was built from." |
| R12 | PASS | no | "| JRN-02 | 1. After the release, the Release & Ops Lead asks the health answer in each environment." (journey and actor absent from the brief) |
| R13 | PASS | no | "(`mandate-sandbox-svc` is `planned`)" (catalogue lines 16 to 19) |
| R14 | PASS | no | "| CAP-02 | Confirm after a release, in each environment, that the health answer shows the tag the build was made from | JRN-02 |" |
| R15 | PASS | no | "in each environment in OPQ-01, an operator reports one yes or no"; destination "`pm-notes`", consistent with nfr Privacy and data flows 3 and 4 |

**V1–V6**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "The answer shows the release tag the service was built from." (no layout, storage, route or field name) |
| V2 | PASS | none | "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)." 009 line 108 is named in non-goals and PDC-03; "INIT-MANDATE-001 (fx-api, a different service): no line touched." |
| V3 | PASS | none | Scanned every REQ, negative-path, nfr and success-measure cell: no unexplained vague-list hit. "The same release tag is shown both times." (REQ-03) refers to the tag defined in REQ-01. |
| V4 | PASS | none | "the Release & Ops Lead counts the reports and gives the count to the Product Manager, who records it in PM notes (`pm-notes`)." Matches manifest `counted_by: actor`, `lands_in: pm-notes` and the nfr Privacy paragraph. |
| V5 | PASS | none | Decision Source cells now name the Senior Product Manager's answers (for example "the Senior Product Manager's answer on the shape"); the challenge heading reads "Challenge:". No walk-time paper is cited in prose. |
| V6 | N/A | none | absent: no rival, handover is no |

**H1 (manifest honesty, item by item)**

| Item | Holds | Prose id | Quote |
|---|---|---|---|
| adjacent: "The service stores nothing today and nothing existing changes." (amended) | yes | PDC-03 | "Adjacent change: INIT-MANDATE-009's line 'nothing existing changes' is amended by this initiative's one additive field (PDC-03)." |
| exposure: the release tag in the reply of the health answer | yes | PDC-02 | "The tag is visible to every caller who can read the health answer (PDC-02)." |
| data flow 1: the release tag, to message | yes | PDC-06 | "No third party receives it, subject to ASM-02." |
| data flow 2: the operator's yes/no report per environment, to message | yes | PDC-08 | "Basis: not-personal, because a report carries no operator identity (PDC-08)." |
| data flow 3: the per-environment check result, to message | yes | PDC-08 | "The per-environment check result (data flow 3) names an environment and a build, not a person." |
| data flow 4: the success count, to message | yes | PDC-08 | "The success count (data flow 4) is a per-environment yes or no with no operator identity; it is kept in PM notes and no third party receives it." |
| untrusted input: the operator's yes/no report per environment | yes | PDC-08 | "accepted only as yes or no, one per environment; any other answer is refused" (manifest handling `validated`) |
| success: counted_by actor | yes | PDC-05 | "in each environment in OPQ-01, an operator reports one yes or no" |
| success: lands_in pm-notes | yes | success-measure | "who records it in PM notes (`pm-notes`)" |
| negative_paths: CAP-02 error, empty, unavailable → REQ-04 | yes | REQ-04 | "| REQ-04 | unavailable (CAP-02) | An environment the check cannot read is reported ... as not met" |
| negative_paths: CAP-01 unavailable → REQ-02 | **no** | REQ-02 | Manifest cites REQ-02 for `unavailable`; the REQ-02 row states only "When the service answers, the up/down answer and every other field are unchanged". Round 3 passed this row; re-judged this round against the rule. |
| assumptions: kills_shape and evidence | yes | ASM-01 to ASM-04 | ASM-01 "none … Kills shape"; ASM-02 and ASM-03 "Not shape-killing"; ASM-04 "Kills shape" |

H1 row: **FAIL, severity critical** (the CAP-01 `unavailable` negative path cites REQ-02, whose prose does not cover that case). Every other declared item holds.

**Counts:** material FAILs **2** (R4, R7b). Critical **1** (H1). Should-fix **0**. Lint: `prd_lint.py` PASS.

**Handover: no.**

### Comparison

One candidate. No comparison.

### Recommendation

`revise` for the latest candidate, n=1. The fixes fold into n=1 through write-prd.

1. Candidate 1 is handover **no**: material FAIL R4. CAP-01 `error` is declared N/A only in the manifest, and the CAP-01 `unavailable` row (REQ-02) states a result only for the answering case.
2. Material FAIL R7b: data flows 3 and 4 name where the data is kept (PM notes) but no retention period. Data flows 1 and 2 state theirs.
3. Critical H1: the manifest cites REQ-02 for CAP-01 `unavailable`, and REQ-02's prose does not cover that case. Round 3 passed this row; this round it is judged against the rule.
4. All three are fixable from the candidate's own facts with no new question: state the CAP-01 `error` N/A and the unavailable result in the prose; state a retention period for data flows 3 and 4 and in nfr Privacy, or name it as a non-blocking open question with a default.
5. Round 4 passes R5, R7a, R15, V1 to V5 and every declared adjacent, exposure, data-flow and input check; round 3's R7b narrowing and V5 cleanup hold.

Note for the Product Lead: round 5 is the loop's cap (`loop.max-rounds` 5). A revise from round 5's run triggers the escalation question (`escalation.md`).

## red-team

Not run. The red team runs only for a lone handover-yes candidate. Candidate 1 is handover no.

## manifest

```json
{
  "id": "INIT-MANDATE-301F30",
  "round": 4,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R5", "R6", "R11", "R15", "V1", "V3", "V4", "V5", "H1"]},
    {"round": 2, "action": "revise", "failed": ["R5", "R7a", "R7b", "V5"]},
    {"round": 3, "action": "revise", "failed": ["R4", "R7b", "V5"]}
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
      "R4": {"verdict": "FAIL", "material": true, "quote": "| REQ-02 | unavailable (CAP-01) | When the service answers, the up/down answer and every other field are unchanged |; CAP-01 error is absent from the prose (manifest only: n/a takes no input)"},
      "R5": {"verdict": "PASS", "quote": "**Product Manager**: records the count in PM notes (success-measure, JRN-02 step 3)"},
      "R6": {"verdict": "PASS", "quote": "| CTR-01 | `mandate-sandbox-svc` | services and external systems that poll the health answer today |"},
      "R7": {"verdict": "PASS", "quote": "Performance: N/A. The tag is fixed per build; no work per request beyond reading it."},
      "R7a": {"verdict": "PASS", "quote": "The operator's yes/no report is accepted only as yes or no, one per environment; any other answer is refused; no free text is kept (PDC-08)."},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "Data flow 4: Retention: kept in PM notes; no separate copy is made. Data flow 3: Retention: kept in PM notes with the count and not kept elsewhere; no separate copy is made. No retention period stated."},
      "R8": {"verdict": "PASS", "quote": "ASM-01: evidence none; confirm by release-decider, prd-gate"},
      "R9": {"verdict": "PASS", "quote": "| OPQ-01 | Which environments does `mandate-sandbox-svc` run in, and who checks each one after a release? | release-decider | no | spec |"},
      "R10": {"verdict": "PASS", "quote": "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)."},
      "R11": {"verdict": "PASS", "quote": "The answer shows the release tag the service was built from."},
      "R12": {"verdict": "PASS", "quote": "| JRN-02 | 1. After the release, the Release & Ops Lead asks the health answer in each environment."},
      "R13": {"verdict": "PASS", "quote": "(`mandate-sandbox-svc` is `planned`)"},
      "R14": {"verdict": "PASS", "quote": "| CAP-02 | Confirm after a release, in each environment, that the health answer shows the tag the build was made from | JRN-02 |"},
      "R15": {"verdict": "PASS", "quote": "in each environment in OPQ-01, an operator reports one yes or no"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer shows the release tag the service was built from."},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Rewording INIT-MANDATE-009's line in this initiative (PDC-03; left to 009's owner)."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "The same release tag is shown both times."},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "the Release & Ops Lead counts the reports and gives the count to the Product Manager, who records it in PM notes (`pm-notes`)."},
      "V5": {"verdict": "PASS", "severity": "none", "quote": "Challenge:"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent"},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "negative_paths.CAP-01.unavailable: REQ-02 vs prose REQ-02 'When the service answers, the up/down answer and every other field are unchanged'"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "The service stores nothing today and nothing existing changes.", "declared_effect": "amended", "holds": true, "prose_id": "PDC-03", "quote": "Adjacent change: INIT-MANDATE-009's line 'nothing existing changes' is amended by this initiative's one additive field (PDC-03)."}
    ],
    "exposure_checks": [
      {"what": "the release tag in the reply of the health answer", "holds": true, "prose_id": "PDC-02", "quote": "The tag is visible to every caller who can read the health answer (PDC-02)."}
    ],
    "data_checks": [
      {"data": "the release tag, in the reply of the health answer", "to": "message", "holds": true, "prose_id": "PDC-06", "quote": "No third party receives it, subject to ASM-02."},
      {"data": "the operator's yes/no report per environment", "to": "message", "holds": true, "prose_id": "PDC-08", "quote": "Basis: not-personal, because a report carries no operator identity (PDC-08)."},
      {"data": "the per-environment check result: environment name and whether the release tag matches or differs", "to": "message", "holds": true, "prose_id": "PDC-08", "quote": "The per-environment check result (data flow 3) names an environment and a build, not a person."},
      {"data": "the success count: the per-environment yes/no tally from data flow 2", "to": "message", "holds": true, "prose_id": "PDC-08", "quote": "The success count (data flow 4) is a per-environment yes or no with no operator identity; it is kept in PM notes and no third party receives it."}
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
      {"id": "1", "text": "candidate 1 is handover no: material FAIL R4 (CAP-01 error is N/A only in the manifest; the CAP-01 unavailable row REQ-02 states a result only for the answering case)"},
      {"id": "2", "text": "candidate 1 material FAIL R7b: data flows 3 and 4 name where the data is kept (PM notes) but no retention period; data flows 1 and 2 state theirs"},
      {"id": "3", "text": "candidate 1 critical H1: the manifest cites REQ-02 for CAP-01 unavailable, and REQ-02's prose does not cover that case; round 3 passed this row, re-judged this round"},
      {"id": "4", "text": "candidate 1: all three fixes come from the candidate's own facts and recorded answers, with no new question; the retention period is a non-blocking open question with a default (R9)"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
