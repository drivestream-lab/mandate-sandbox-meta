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

# Readiness — INIT-MANDATE-901 (round 3)

## impact

One candidate, `docs/prd/INIT-MANDATE-901/1.md`: an on-call engineer confirms which build of `mandate-sandbox-svc` is running, in one read-only request without host access. Revision cc25fcd folds in the round-2 answers and clears the two round-2 failures: R4 now names every uncovered negative-path category with a reason, and most walk-time citations are removed from the prose. One should-fix row still fails: V5, because the decisions table's Source column still cites "outline" and "readiness" (PDC-01 to PDC-08). No material FAIL and no Critical remain, so the candidate is handover **yes**. It is the only candidate, so the next step is the red team and the red-team skip question.

## grounding

Catalogue seams only. `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` (status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`). Adjacent live PRD read: `docs/prd/INIT-MANDATE-009.md` (same service). `docs/prd/INIT-MANDATE-001.md` touches `fx-api` and `fx-web` only (CTR-01), not this service. `pm-notes` is the walk-through notes store INIT-MANDATE-009 already uses (line 47), so the per-deploy note is not a new boundary. Nothing as-built is mapped.

## questions

| Q | Topic | Blocks | Answer | Folded into |
|---|---|---|---|---|
| Q1 | Does a refused reply for a missing commit or version count as a failed deploy? | true | A: a refused reply naming a missing commit or version counts as a failed deploy under PDC-03; REQ-02 and PDC-05 stay as written. | PDC-06 |
| Q2 | What does the per-deploy success note in `pm-notes` hold, who sees it, how long is it kept? | false | A: build name, version, commit, deploy date and a yes or no; Product Manager only; deleted when the 30-day window closes; no engineer's name. | PDC-07, PDC-08 |
| Q3 | Draft the rival, or promote without one? (red-team skip) | true | A: draft the rival as candidate 2. Condition (Senior PM, MAN-385): candidate 2 states who can read the deploy record and shows it is no wider than the Product Manager only (PDC-08). | candidate 2 (`draft-rival`); no `red_team_skip` |

Q1 and Q2 are folded in and recorded in the candidate. Q3, the red-team skip question, was answered A (draft the rival) with the condition in the table; the recommendation stays `draft-rival`. The round-3 prose fixes (R4 N/A reasons, citations removed) need no product decision, so no further question is raised for them.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-901/1.md`

`prd_lint.py`: PASS (no findings). Scored blind from the file, with id and quote.

#### R rows (delivery bar)

| Row | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | job: "Confirm, in one request and without host access, which build of `mandate-sandbox-svc` is running."; why-now: "No trigger: the brief names no date or event that forces this now."; shapes considered in § job |
| R2 | yes | PASS | CAP-01 → REQ-01, REQ-02, REQ-03; CAP-02 → REQ-04, REQ-05; "\| REQ-05 \| CAP-02 \|" |
| R3 | yes | PASS | REQ-01: "One reply gives the service name, version and git commit of that build" (evidence `live`) |
| R4 | yes | PASS | "unavailable is N/A for CAP-01 (…) and for CAP-02 (…); unauthorized is N/A for CAP-01 (no sign-in exists; …); waiting is N/A for both (each reply is immediate); error, empty and partial are N/A for CAP-02 (…)". Every CAP-01 and CAP-02 category is now covered by a REQ or an N/A with its reason |
| R5 | yes | PASS | "Product Manager (not in the brief): keeps the per-deploy note in `pm-notes` and is its only reader (PDC-07)" |
| R6 | yes | PASS | "No new boundary. One repo (`mandate-sandbox-svc`), no new external service, and no second repo reads or writes the reply". `pm-notes` is an existing store (INIT-MANDATE-009 line 47) and the note is a declared flow (R7b) |
| R7 | yes | PASS | all eight nfr areas specified or N/A with why; "Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target." |
| R7a | yes | PASS | "Untrusted input: none. The reply reads no request input" |
| R7b | yes | PASS | "Data flow: one flow beyond the reply itself … It is deleted when the 30-day window closes. It holds no engineer's name"; `data_flows` declares it (PDC-07) |
| R8 | yes | PASS | ASM-01 kill-shaped, evidence "none", confirm by "`mandate-sandbox-devs`, at the prd gate"; ASM-02 has all six fields |
| R9 | yes | PASS | § open-questions: "None that would make the spec guess a user-visible outcome." |
| R10 | yes | PASS | "INIT-MANDATE-009 shares the service. Its line \"no sign-in beyond what exists\" stands" (§ non-goals) |
| R11 | yes | PASS | REQ-04: "The reply is `ok`, the same reply the health check gives today"; no route or framework in REQ text |
| R12 | yes | PASS | "Anyone who can reach `mandate-sandbox-svc` (not in the brief)" |
| R13 | no | PASS | "mandate-sandbox-svc: status planned, teams mandate-sandbox-devs, mandate-pe" (config/service-catalog-drivestream-lab.yaml) |
| R14 | yes | PASS | "\| CAP-01 \| Confirm the running build's name, version and commit in one request \| JRN-01 \|"; JRN-01 and JRN-02 defined |
| R15 | yes | PASS | "Counted: each deploy's confirmation, made by the on-call engineer in one request without host access."; window "the first 30 days after release"; the counted action is the named actor's |

#### V rows (adjacent, consistency)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | PASS | "The reply is a refusal that names which value is missing. It shows no empty value." |
| V2 | critical | PASS | INIT-MANDATE-009 line 52: "The service has no sign-in beyond what exists"; this candidate adds no sign-in (REQ-05). INIT-MANDATE-001 is not touched. `supersedes`: none |
| V3 | should-fix | PASS | "partial (CAP-01): some values set, some missing" is bounded in its own row by "Refuse as a whole"; "immediate" appears only inside an N/A reason |
| V4 | critical | PASS | "The service stores none of them (REQ-03)" agrees with "The per-deploy note in `pm-notes` holds them for the 30-day window" (nfr Privacy, PDC-07) |
| V5 | should-fix | FAIL | decisions Source column: PDC-01 "outline, \"Which shape does the job?\""; PDC-06 "readiness, \"When a build has no commit or version …\"". Walk-time papers remain in PDC-01 to PDC-08 and PDC-03 ("restated by readiness, see PDC-06"). Round 1 and round 2 failed V5 on the same kind of citation |
| V6 | should-fix | N/A | no red-team rival in the candidate |

#### H1 (manifest honesty)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | PASS | every manifest item holds against the prose: adjacent INIT-MANDATE-009 `stands` (REQ-05); exposures PDC-02 (nfr Security) and PDC-08 (actors); data_flows PDC-07 (nfr Data flow, `to: server-store` as INIT-MANDATE-009 declares its own note flow); success `counted_by` actor (success-measure "Actor: the platform engineer on call"); ASM-01 `kills_shape` and `evidence: none`; negative_paths CAP-01 `unauthorized` and `unavailable` now N/A with reasons matching the prose (R4 round 2 gap closed) |

#### Counts

- Material FAILs: 0.
- Critical: 0.
- Should-fix: 1 (V5).
- Lint: clean.
- **Handover: yes** (zero material FAIL, zero Critical, clean lint).

#### Comparison

One candidate only; no comparison.

### Recommendation

`draft-rival` of candidate 1 (latest n=1), with the red-team skip question pending.

1. Candidate 1 is handover **yes** alone: R4 passes now, every other R row and H1 pass, and V5 is should-fix only.
2. It is the only handover-yes candidate with n<4, so the facts give `draft-rival`: the red team ran, and the red-team skip question (Q3) was answered A, draft the rival.
3. write-prd drafts candidate 2 with the Q3 condition: state who can read the deploy record, PM-only (PDC-08).
4. V5 remains open and write-prd strips the walk-time citations from the decisions Source column.

## red-team

Run on candidate 1 (lone handover-yes candidate, PM has not yet decided to skip).

1. **Why** — if this job did not exist, what happens? On-call engineers keep logging into the host to confirm the running build. Assumed: the brief says so; no one in this run has observed it.
2. **Simplicity** — the smaller job: on-call reads the commit the deploy pipeline recorded. Insufficient: it shows what was deployed, not what is running (PDC-01 option C, as the candidate states).
3. **Tradeoff** — this shape costs: a new route on the live service visible to anyone who can reach it (PDC-02); a per-deploy note in `pm-notes` holding five fields for 30 days (PDC-07, PDC-08); a build that must carry its commit and version (ASM-01).
4. **Assumption** — `Assumption: the team's existing deploy record can hold a per-deploy yes or no, so no PM-kept note is needed. Evidence: None.`
5. **Failure** — Easy to un-build: the reply is read-only and stores nothing, and the note is deleted at window close.
6. **Alternative path** — same reply, same job: each on-call confirmation is recorded in the team's existing deploy record, and the PM counts from that record. No per-deploy note is kept in `pm-notes`. It removes the cost named in test 3: the per-deploy `pm-notes` data flow and its PM-only exposure (PDC-07, PDC-08). It keeps the reply, so it is not a strawman.

Verdict: **RIVAL**.

## questions — decided

Q3 (red-team skip) was asked to the Senior Product Manager on MAN-385 and answered A: draft the rival as candidate 2, with the condition that candidate 2 states who can read the deploy record and shows it is no wider than the Product Manager only (PDC-08). Recorded in `questions.md` with `ask.py`. No question is pending.

## manifest

```json
{
  "id": "INIT-MANDATE-901", "round": 3,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R5", "R7b", "R9", "R11", "V1", "V3", "V4", "V5", "H1"]},
    {"round": 2, "action": "revise", "failed": ["R4", "V5"]}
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
    "prayog-skills/references/escalation.md"
  ],
  "candidates": [
    {"n": 1, "handover": "yes", "rows": {
      "R1":  {"verdict": "PASS", "material": true, "quote": "No trigger: the brief names no date or event that forces this now."},
      "R2":  {"verdict": "PASS", "material": true, "quote": "| REQ-05 | CAP-02 |"},
      "R3":  {"verdict": "PASS", "material": true, "quote": "One reply gives the service name, version and git commit of that build"},
      "R4":  {"verdict": "PASS", "material": true, "quote": "unauthorized is N/A for CAP-01 (no sign-in exists; access stays as PDC-02 sets it)"},
      "R5":  {"verdict": "PASS", "material": true, "quote": "Product Manager (not in the brief): keeps the per-deploy note in `pm-notes` and is its only reader (PDC-07)"},
      "R6":  {"verdict": "PASS", "material": true, "quote": "No new boundary. One repo (`mandate-sandbox-svc`), no new external service"},
      "R7":  {"verdict": "PASS", "material": true, "quote": "Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The reply reads no request input"},
      "R7b": {"verdict": "PASS", "material": true, "quote": "It holds no engineer's name, so its basis is not personal data (PDC-07)"},
      "R8":  {"verdict": "PASS", "material": true, "quote": "ASM-01 … confirm by `mandate-sandbox-devs`, at the prd gate | open"},
      "R9":  {"verdict": "PASS", "material": true, "quote": "None that would make the spec guess a user-visible outcome."},
      "R10": {"verdict": "PASS", "material": true, "quote": "INIT-MANDATE-009 shares the service. Its line \"no sign-in beyond what exists\" stands"},
      "R11": {"verdict": "PASS", "material": true, "quote": "The reply is `ok`, the same reply the health check gives today"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Anyone who can reach `mandate-sandbox-svc` (not in the brief)"},
      "R13": {"verdict": "PASS", "material": false, "quote": "mandate-sandbox-svc: status planned, teams mandate-sandbox-devs, mandate-pe"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-01 | Confirm the running build's name, version and commit in one request | JRN-01 |"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: each deploy's confirmation, made by the on-call engineer in one request without host access."},
      "V1":  {"verdict": "PASS", "severity": "none", "quote": "The reply is a refusal that names which value is missing. It shows no empty value."},
      "V2":  {"verdict": "PASS", "severity": "none", "quote": "The service has no sign-in beyond what exists, so it cannot tell testers apart (INIT-MANDATE-009 line 52); this PRD adds no sign-in"},
      "V3":  {"verdict": "PASS", "severity": "none", "quote": "partial (CAP-01): some values set, some missing; Refuse as a whole"},
      "V4":  {"verdict": "PASS", "severity": "none", "quote": "The service stores none of them (REQ-03). The per-deploy note in `pm-notes` holds them for the 30-day window"},
      "V5":  {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-01 Source: outline, \"Which shape does the job?\"; PDC-06 Source: readiness, \"When a build has no commit or version …\""},
      "V6":  {"verdict": "N/A", "severity": "none", "quote": "no red-team rival in the candidate"},
      "H1":  {"verdict": "PASS", "severity": "none", "quote": "adjacent INIT-MANDATE-009 stands (REQ-05); exposures PDC-02 and PDC-08; data_flows PDC-07; counted_by actor; ASM-01 kills_shape and evidence none"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "no sign-in beyond what exists", "declared_effect": "stands", "holds": true, "prose_id": "REQ-05", "quote": "The caller reaches the reply with no sign-in and no new access rule (PDC-02)"}
    ],
    "exposure_checks": [
      {"what": "service name, version and git commit of the running build", "holds": true, "prose_id": "PDC-02", "quote": "the reply exposes the name, version and commit to anyone who can reach the service (PDC-02)"},
      {"what": "build name, version, commit, deploy date and a yes or no, per deploy, in the pm-notes note", "holds": true, "prose_id": "PDC-08", "quote": "| PDC-08 | Who can see the per-deploy note in `pm-notes` | A the Product Manager only |"}
    ],
    "data_checks": [
      {"data": "build name, version, commit, deploy date and a yes or no, one note per deploy", "to": "server-store", "holds": true, "prose_id": "PDC-07", "quote": "The Product Manager is its only reader. It is deleted when the 30-day window closes."}
    ],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": {"verdict": "RIVAL", "rival_shape": "same reply on the service; each on-call confirmation recorded in the team's existing deploy record, with no per-deploy note in pm-notes", "same_job": true, "assumption": "the existing deploy record can hold a per-deploy yes or no without a PM-kept note (Evidence: None)", "removes_cost": "the per-deploy pm-notes data flow and its PM-only exposure (PDC-07, PDC-08)"},
  "recommend": {"action": "draft-rival", "n": 2, "reasons": [
    {"id": "1", "text": "candidate 1 is handover yes alone: R4 now PASS, every other R row and H1 PASS, V5 should-fix only"},
    {"id": "2", "text": "candidate 1 is the only handover-yes candidate and n=1<4: draft-rival (n=2), after the red team (named above) and the red-team skip question"},
    {"id": "3", "text": "the red team names a rival that removes the per-deploy pm-notes flow (PDC-07, PDC-08), a cost candidate 1 carries"},
    {"id": "4", "text": "V5 still fails: the decisions Source column cites outline and readiness (PDC-01 to PDC-08); write-prd strips them when drafting candidate 2"},
    {"id": "5", "text": "Q3 answered A (MAN-385): draft the rival as candidate 2; candidate 2 must state who can read the deploy record, PM-only (PDC-08)"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
