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

# Readiness — INIT-MANDATE-901 (round 2)

## impact

One candidate, `docs/prd/INIT-MANDATE-901/1.md`: an on-call engineer confirms which build of `mandate-sandbox-svc` is running, in one read-only request without host access. The revision (commit 62aa955) folds both round-1 answers in: PDC-06 restates the kill line for a refused reply (Q1, answer A), and PDC-07 and PDC-08 hold the `pm-notes` note's contents, visibility and retention (Q2, answer A). Round 1's failing rows R5, R7b, R9, R11, V1, V3, V4 and H1 now pass. Two rows still fail: R4 is a new material FAIL (round 1 passed it without seeing the gap), and V5 still cites walk-time papers. The candidate is handover **no**, so it is not ready to promote.

## grounding

Catalogue seams only. `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` (status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`). Adjacent live PRD read: `docs/prd/INIT-MANDATE-009.md` (same service). Nothing as-built is mapped.

## questions

| Q | Topic | Blocks | Answer | Folded into |
|---|---|---|---|---|
| Q1 | Does a refused reply for a missing commit or version count as a failed deploy? | true | A: a refused reply naming a missing commit or version counts as a failed deploy under PDC-03; REQ-02 and PDC-05 stay as written. | PDC-06 (restates PDC-03 and PDC-05) |
| Q2 | What does the per-deploy success note in `pm-notes` hold, who sees it, how long is it kept? | false | A: build name, version, commit, deploy date and a yes or no; Product Manager only; deleted when the 30-day window closes; no engineer's name. | PDC-07 (data flow, nfr Data flow, data_flows), PDC-08 (exposure, actors, nfr Privacy) |

Both answers are folded in and each is recorded as a decision with its `q`. Nothing is pending for `revise`.

No new question is raised this round. R4 and V5 are `/write-prd` fixes that need no product decision: the uncovered negative-path categories are N/A with a stated reason (PDC-02 already sets the access rule), and the walk-time citations are removed.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-901/1.md`

`prd_lint.py`: PASS (no findings). Scored blind, each row with id and quote.

#### R rows (delivery bar)

| Row | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | job: "Confirm, in one request and without host access, which build of `mandate-sandbox-svc` is running."; why-now: "If nothing ships, the harm is low and falls on on-call engineers" |
| R2 | yes | PASS | CAP-01 → REQ-01, REQ-02, REQ-03; CAP-02 → REQ-04, REQ-05; "\| REQ-05 \| CAP-02 \|" |
| R3 | yes | PASS | REQ-01: "One reply gives the service name, version and git commit of that build" (evidence `live`) |
| R4 | yes | FAIL | prose "Other categories": "unavailable is N/A for CAP-01 …; waiting is N/A for both …; error, empty and partial are N/A for CAP-02". CAP-01 `unauthorized` and CAP-02 `unavailable` are not covered in the prose. The manifest gives `n/a` for both, with reasons the prose does not state |
| R5 | yes | PASS | actors: "Product Manager (not in the brief): keeps the per-deploy note in `pm-notes` and is its only reader (PDC-07)" |
| R6 | yes | PASS | contracts: "No new boundary. One repo (`mandate-sandbox-svc`), no new external service, and no second repo reads or writes the reply" |
| R7 | yes | PASS | all eight nfr areas specified or N/A with why; performance: "N/A. The reply reads values fixed at build time; the brief sets no speed target." |
| R7a | yes | PASS | nfr Untrusted input: "none. The reply reads no request input, and the values come from the team's own build, not from a user (ASM-01)" |
| R7b | yes | PASS | nfr Data flow: "one flow beyond the reply itself … The Product Manager is its only reader. It is deleted when the 30-day window closes. It holds no engineer's name, so its basis is not personal data (PDC-07)"; manifest `data_flows` declares it |
| R8 | yes | PASS | ASM-01 kill-shaped, evidence "none", confirm by "`mandate-sandbox-devs`, at the prd gate" |
| R9 | yes | PASS | "None that would make the spec guess a user-visible outcome." No guess point remains: the note's contents, visibility and retention are PDC-07 and PDC-08 |
| R10 | yes | PASS | non-goals: "INIT-MANDATE-009 shares the service. Its line \"no sign-in beyond what exists\" stands" |
| R11 | yes | PASS | REQ-04: "A caller asks the existing health check"; no route or framework in REQ text |
| R12 | yes | PASS | actor "Anyone who can reach `mandate-sandbox-svc` (not in the brief)" |
| R13 | no | PASS | `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` |
| R14 | yes | PASS | "\| CAP-01 \| Confirm the running build's name, version and commit in one request \| JRN-01 \|"; JRN-01 and JRN-02 defined |
| R15 | yes | PASS | "Counted: each deploy's confirmation, made by the on-call engineer in one request without host access." window "the first 30 days after release" |

#### V rows (adjacent, consistency)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | PASS | REQ text is requirement only: "The reply is a refusal that names which value is missing. It shows no empty value." |
| V2 | critical | PASS | adjacent INIT-MANDATE-009 line "no sign-in beyond what exists" stands; INIT-MANDATE-009 says "The service has no sign-in beyond what exists" (line 52) and this candidate adds no sign-in (REQ-05). No live PRD line is reversed. `supersedes`: none |
| V3 | should-fix | PASS | REQ-04 "The reply is `ok`, the same reply the health check gives today": "today" is bounded by "`ok`" in the same cell. Partial: "some values set, some missing" is bounded by "Refuse as a whole" |
| V4 | critical | PASS | PDC-03 "a refused reply naming a missing commit or version" matches REQ-02 "a refusal that names which value is missing"; nfr Privacy "The service stores none of them (REQ-03)" matches the pm-notes note sitting outside the service |
| V5 | should-fix | FAIL | prose and decisions cite walk-time papers: intent "Source: the outline, \"outcome\""; decisions "Source" column "outline, \"Which shape does the job?\""; PDC-06 "readiness, \"When a build has no commit or version …\" (answered by the Senior Product Manager, MAN-379)". Walk-time papers and issue ids are not allowed in the PRD. Round 1 failed V5 on the same row |
| V6 | should-fix | N/A | no red-team rival in the candidate |

#### H1 (manifest honesty)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | PASS | every manifest item holds against the prose: adjacent INIT-MANDATE-009 `stands` (REQ-05); exposures PDC-02 (nfr Security) and PDC-08 (actors); data_flows PDC-07 (nfr Data flow); `success.counted_by` actor (success-measure "Actor: the platform engineer on call"); ASM-01 `kills_shape` and `evidence: none`; negative_paths CAP-01 `partial` REQ-02 and `repeat` REQ-03, CAP-02 `repeat` REQ-04 and `unauthorized` REQ-05. The `n/a` entries (CAP-01 `unauthorized`, CAP-02 `unavailable`) have no prose reason; that gap is R4 |

#### Counts

- Material FAILs: 1 (R4).
- Critical: 0.
- Should-fix: 1 (V5).
- Lint: clean.
- **Handover: no** (one material FAIL).

#### Comparison

One candidate only; no comparison.

### Recommendation

`revise` of candidate 1 (latest n=1).

1. Candidate 1 is handover **no**: material FAIL R4. The prose's "Other categories" line leaves CAP-01 `unauthorized` and CAP-02 `unavailable` without a stated N/A reason. PDC-02 already settles the access rule, so the fix is a sentence, not a product decision.
2. Q1 (PDC-06) and Q2 (PDC-07, PDC-08) are folded in and recorded; no answer is pending for `revise`.
3. V5 still fails: intent, the decisions Source column and PDC-06 cite the outline, the readiness paper and issue ids. Remove those citations; V5 has now failed in two rounds.
4. R4 is re-scored from round 1, which passed it without seeing these two gaps. It is a correction, not a new change to the candidate.

## red-team

Not run: the candidate is handover **no**. The red team runs only for a lone handover-yes candidate.

## manifest

```json
{
  "id": "INIT-MANDATE-901", "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R5", "R7b", "R9", "R11", "V1", "V3", "V4", "V5", "H1"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-901/1.md",
    "docs/readiness/INIT-MANDATE-901/questions.md",
    "docs/readiness/INIT-MANDATE-901/report.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1":  {"verdict": "PASS", "material": true, "quote": "job: \"Confirm, in one request and without host access, which build of `mandate-sandbox-svc` is running.\""},
      "R2":  {"verdict": "PASS", "material": true, "quote": "| REQ-05 | CAP-02 |"},
      "R3":  {"verdict": "PASS", "material": true, "quote": "One reply gives the service name, version and git commit of that build"},
      "R4":  {"verdict": "FAIL", "material": true, "quote": "Other categories: unavailable is N/A for CAP-01 (…); waiting is N/A for both (…); error, empty and partial are N/A for CAP-02 (…). CAP-01 unauthorized and CAP-02 unavailable are absent"},
      "R5":  {"verdict": "PASS", "material": true, "quote": "Product Manager (not in the brief): keeps the per-deploy note in `pm-notes` and is its only reader (PDC-07)"},
      "R6":  {"verdict": "PASS", "material": true, "quote": "No new boundary. One repo (`mandate-sandbox-svc`), no new external service, and no second repo reads or writes the reply"},
      "R7":  {"verdict": "PASS", "material": true, "quote": "Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The reply reads no request input, and the values come from the team's own build, not from a user (ASM-01)"},
      "R7b": {"verdict": "PASS", "material": true, "quote": "Data flow: one flow beyond the reply itself … It is deleted when the 30-day window closes. It holds no engineer's name, so its basis is not personal data (PDC-07)"},
      "R8":  {"verdict": "PASS", "material": true, "quote": "ASM-01 | … | none (a checkable fact; the build team checks it) | … | `mandate-sandbox-devs`, at the prd gate | open"},
      "R9":  {"verdict": "PASS", "material": true, "quote": "None that would make the spec guess a user-visible outcome."},
      "R10": {"verdict": "PASS", "material": true, "quote": "INIT-MANDATE-009 shares the service. Its line \"no sign-in beyond what exists\" stands"},
      "R11": {"verdict": "PASS", "material": true, "quote": "| REQ-04 | CAP-01 |"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Anyone who can reach `mandate-sandbox-svc` (not in the brief)"},
      "R13": {"verdict": "PASS", "material": false, "quote": "mandate-sandbox-svc: status planned (config/service-catalog-drivestream-lab.yaml)"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-01 | Confirm the running build's name, version and commit in one request | JRN-01 |"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: each deploy's confirmation, made by the on-call engineer in one request without host access."},
      "V1":  {"verdict": "PASS", "severity": "none", "quote": "The reply is a refusal that names which value is missing. It shows no empty value."},
      "V2":  {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009 line \"no sign-in beyond what exists\" stands (REQ-05)"},
      "V3":  {"verdict": "PASS", "severity": "none", "quote": "The reply is `ok`, the same reply the health check gives today"},
      "V4":  {"verdict": "PASS", "severity": "none", "quote": "The service stores none of them (REQ-03). The per-deploy note in `pm-notes` holds them for the 30-day window"},
      "V5":  {"verdict": "FAIL", "severity": "should-fix", "quote": "Source: the outline, \"outcome\"; decisions Source \"readiness, … (answered by the Senior Product Manager, MAN-379)\""},
      "V6":  {"verdict": "N/A", "severity": "none", "quote": "no red-team rival in the candidate"},
      "H1":  {"verdict": "PASS", "severity": "none", "quote": "adjacent INIT-MANDATE-009 stands (REQ-05); exposures PDC-02 and PDC-08; data_flows PDC-07; counted_by actor; ASM-01 kills_shape and evidence none"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "no sign-in beyond what exists", "declared_effect": "stands", "holds": true, "prose_id": "REQ-05", "quote": "The caller reaches the reply with no sign-in and no new access rule (PDC-02)"}
    ],
    "exposure_checks": [
      {"what": "service name, version and git commit of the running build", "holds": true, "prose_id": "PDC-02", "quote": "the reply exposes the name, version and commit to anyone who can reach the service (PDC-02)"},
      {"what": "build name, version, commit, deploy date and a yes or no, per deploy, in the pm-notes note", "holds": true, "prose_id": "PDC-08", "quote": "| PDC-08 | Who can see the per-deploy note in `pm-notes` | A the Product Manager only"}
    ],
    "data_checks": [
      {"data": "build name, version, commit, deploy date and a yes or no, one note per deploy", "to": "server-store", "holds": true, "prose_id": "PDC-07", "quote": "The Product Manager is its only reader. It is deleted when the 30-day window closes."}
    ],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: material FAIL R4 (CAP-01 unauthorized and CAP-02 unavailable have no stated N/A in the prose)"},
    {"id": "2", "text": "Q1 (PDC-06) and Q2 (PDC-07, PDC-08) are folded in and recorded, so no answer is pending for revise"},
    {"id": "3", "text": "V5 still fails on candidate 1: the outline, readiness and MAN-379 / MAN-380 citations remain in prose and decisions; V5 has failed in two rounds"},
    {"id": "4", "text": "R4 is re-scored from round 1, which passed it without the two uncovered categories"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
