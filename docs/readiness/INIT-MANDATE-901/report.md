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

# Readiness — INIT-MANDATE-901 (round 5)

## impact

Two candidates for one job: an on-call platform engineer confirms, in one request without host access, which build of `mandate-sandbox-svc` is running. Candidate 1 (`docs/prd/INIT-MANDATE-901/1.md`) keeps the per-deploy note in `pm-notes`. Candidate 2 (`docs/prd/INIT-MANDATE-901/2.md`, the rival) keeps the same reply and records each confirmation in the team's deploy record instead. The Senior Product Manager answered the round-5 escalation (Q7, MAN-393) with **A**: accept candidate 1 and promote it to the PRD gate, with its only failing row V5 recorded as an accepted should-fix risk. Candidate 2 is not promoted: its contract CTR-01 cannot name a real owner or second system until ASM-03 is supplied by a person.

## grounding

Catalogue seams only. `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` (status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`). The deploy record is not in the catalogue. Adjacent live PRD read: `docs/prd/INIT-MANDATE-009.md` line 52, "The service has no sign-in beyond what exists", which both candidates keep (their `adjacent` line, effect `stands`). Line 47 of the same PRD keeps the walk-through's count in `pm-notes`, which is why the note is not a new boundary. Nothing as-built is mapped.

## questions

| Q | Topic | Blocks | Answer | Folded into |
|---|---|---|---|---|
| Q1 | Does a refused reply for a missing commit or version count as a failed deploy? | true | A: counts as failed under PDC-03; REQ-02 and PDC-05 stay as written. | candidate 1 PDC-06 |
| Q2 | What does the per-deploy `pm-notes` note hold, who sees it, how long is it kept? | false | A: build name, version, commit, deploy date and a yes or no; Product Manager only; deleted when the window closes; no engineer's name. | candidate 1 PDC-07, PDC-08 |
| Q3 | Draft the rival, or promote without one? (red-team skip) | true | A: draft the rival as candidate 2, with the Senior PM's condition (MAN-385): state who can read the deploy record and show it is no wider than the Product Manager only. | candidate 2; no `red_team_skip` |
| Q4 | Where does the success count land? | true | A: one entry per confirmation in the deploy record (CTR-01), counted by hand by the Product Manager, no `pm-notes` note; conditional on ASM-03 (MAN-388). | candidate 2 PDC-09 |
| Q5 | What does each deploy-record entry hold, and how long is it kept? | true | A: build name, version, commit, deploy date and a yes or no; no engineer's name; deleted when the window closes; conditional on ASM-03 (MAN-389). | candidate 2 PDC-10 |
| Q6 | Who may read the deploy-record entries? | true | A: Product Manager only; conditional on ASM-03 at the PRD gate; if the record cannot restrict reads to one role, the rival fails and returns to the PM, not to B or C (MAN-390). | candidate 2 PDC-11 |
| Q7 | Escalate INIT-MANDATE-901 at the PRD loop cap (round 5) (`prd-escalation`) | true | A: accept. Promote candidate 1 now; V5 recorded as an accepted risk. The Q3 rival test is dropped for now; candidate 2 stays unpromoted (MAN-393). | `escalation` in the manifest; candidate 1 promoted |

Pending decisions: none. Q4 to Q6 are folded into candidate 2 (PDC-09 to PDC-11 now cite the answers, and R9 passes). Q7 is answered and recorded in `questions.md` and in the manifest `escalation` field.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-901/1.md`

`prd_lint.py`: PASS (no findings). Not edited since the round-4 judgement (last changed in `cc25fcd`), so its rows are unchanged. Scored blind from the file, with id and quote.

#### R rows (delivery bar)

| Row | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | job: "Confirm, in one request and without host access, which build of `mandate-sandbox-svc` is running."; why-now: "No trigger: the brief names no date or event that forces this now." |
| R2 | yes | PASS | "\| REQ-05 \| CAP-02 \|"; CAP-01 → REQ-01, REQ-02, REQ-03 |
| R3 | yes | PASS | REQ-01: "One reply gives the service name, version and git commit of that build" (evidence `live`) |
| R4 | yes | PASS | "unavailable is N/A for CAP-01 (when the service is down, no route answers, as the existing health check does)"; every category covered or N/A with a reason |
| R5 | yes | PASS | "Product Manager (not in the brief): keeps the per-deploy note in `pm-notes` and is its only reader (PDC-07)" |
| R6 | yes | PASS | "No new boundary. One repo (`mandate-sandbox-svc`), no new external service, and no second repo reads or writes the reply" |
| R7 | yes | PASS | "Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target." |
| R7a | yes | PASS | "Untrusted input: none. The reply reads no request input, and the values come from the team's own build, not from a user (ASM-01)." |
| R7b | yes | PASS | "It holds no engineer's name, so its basis is not personal data (PDC-07)"; `data_flows` declares it |
| R8 | yes | PASS | ASM-01 kill-shaped, evidence "none", confirm by `mandate-sandbox-devs`, at the prd gate; ASM-02 has all six fields |
| R9 | yes | PASS | "None that would make the spec guess a user-visible outcome." |
| R10 | yes | PASS | "INIT-MANDATE-009 shares the service. Its line \"no sign-in beyond what exists\" stands" |
| R11 | yes | PASS | REQ-01: "One reply gives the service name, version and git commit of that build"; no route or framework in REQ text |
| R12 | yes | PASS | "Anyone who can reach `mandate-sandbox-svc` (not in the brief)" |
| R13 | no | PASS | "mandate-sandbox-svc: status planned, teams mandate-sandbox-devs, mandate-pe" (config/service-catalog-drivestream-lab.yaml) |
| R14 | yes | PASS | "\| CAP-01 \| Confirm the running build's name, version and commit in one request \| JRN-01 \|"; JRN-01 and JRN-02 defined |
| R15 | yes | PASS | "Counted: each deploy's confirmation, made by the on-call engineer in one request without host access."; window "the first 30 days after release" |

#### V rows (adjacent, consistency)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | PASS | "The reply is a refusal that names which value is missing. It shows no empty value." |
| V2 | critical | PASS | non-goals: "Its line \"no sign-in beyond what exists\" stands"; this candidate adds no sign-in (REQ-05). `supersedes`: none |
| V3 | should-fix | PASS | "partial (CAP-01): some values set, some missing" is bounded in its own row by "Refuse as a whole" |
| V4 | critical | PASS | "The service stores none of them (REQ-03)" agrees with "The per-deploy note in `pm-notes` holds them for the 30-day window" (nfr Privacy, PDC-07) |
| V5 | should-fix | FAIL | decisions Source column: PDC-01 "outline, \"Which shape does the job?\""; PDC-06 "readiness, \"When a build has no commit or version …\""; PDC-03 "restated by readiness, see PDC-06" |
| V6 | should-fix | N/A | not a rival; no red-team rival in this candidate |

#### H1 (manifest honesty)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | PASS | every manifest item holds against the prose: `adjacent` INIT-MANDATE-009 `stands` (non-goals); `exposures` PDC-02 (nfr Security) and PDC-08 (actors); `data_flows` PDC-07 (nfr Data flow); `success.counted_by` actor (success-measure "Actor: the platform engineer on call"); ASM-01 `kills_shape` and `evidence: none`; `negative_paths` match the prose (CAP-01 `unauthorized` and `unavailable` are N/A with reasons) |

#### Counts

- Material FAILs: 0.
- Critical: 0.
- Should-fix: 1 (V5), accepted at the escalation (Q7).
- Lint: clean.
- **Handover: yes.**

### Candidate 2 — `docs/prd/INIT-MANDATE-901/2.md` (the rival)

`prd_lint.py`: PASS (no findings). Scored blind from the file, with id and quote. Round-5 changes: Q4 to Q6 folded into PDC-09 to PDC-11 and the open-questions section; the CTR-01 and seams rows are unchanged.

#### R rows (delivery bar)

| Row | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | job, shapes considered in § job; why-now: "No trigger: the brief names no date or event that forces this now." |
| R2 | yes | PASS | "\| CAP-03 \| Enter each on-call confirmation once in the deploy record \| JRN-01 \|"; every REQ cites a CAP |
| R3 | yes | PASS | REQ-07: "The engineer is told the entry was not recorded. No partial or blank entry is written." (evidence `unit`) |
| R4 | yes | PASS | "waiting is N/A for CAP-01, CAP-02 and CAP-03 (each reply and each entry is immediate, with no waiting state)"; CAP-03 error, empty, unavailable, partial and unauthorized covered by REQ-07 |
| R5 | yes | PASS | "Product Manager (not in the brief): reads the deploy record's entries for the window and is their only reader (PDC-11)." |
| R6 | yes | FAIL | CTR-01 provider "team deploy record (owner to be confirmed, ASM-03)"; consumer "The deploy record's entry intake, the system the on-call confirmation is written through". The consumer is the provider's own intake, a service with itself, which R6 does not accept as a contract; the entry is written by a person; and the destination is cross-repo (PDC-10, `to: other-repo`), so it needs a real contract |
| R7 | yes | PASS | "Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target." |
| R7a | yes | PASS | "Untrusted input: the on-call engineer's yes or no … so it is validated: only yes or no is accepted, and any other value is refused (REQ-07)" |
| R7b | yes | PASS | "Data flow: one flow beyond the reply itself. Per deploy, one entry in the deploy record holds the build name, version, commit, deploy date and a yes or no. The Product Manager is its only reader." |
| R8 | yes | PASS | ASM-01 kill-shaped, evidence "none", confirm by `mandate-sandbox-devs`, at the prd gate; ASM-03 kill-shaped, evidence "none", confirm by the deploy-record owner, at the prd gate; ASM-02 not kill-shaped |
| R9 | yes | PASS | open-questions: "None that would make the spec guess a user-visible outcome. The route and field names belong to the spec, as for INIT-MANDATE-009." |
| R10 | yes | PASS | "Adjacent lines: `docs/prd/INIT-MANDATE-009.md` shares the service. Its line \"no sign-in beyond what exists\" stands" |
| R11 | yes | PASS | REQ-01: "One reply gives the service name, version and git commit of that build"; route and field names left to the spec |
| R12 | yes | PASS | "Anyone who can reach `mandate-sandbox-svc` (not in the brief)" |
| R13 | no | FAIL | seams table: "Deploy-record owner (not named in the service catalogue) \| to be confirmed (ASM-03)"; CAP-03 "Enter each on-call confirmation once in the deploy record" has no catalogue service. Not material: the owner is a person's fact (ASM-03), not a missing service that changes the reply |
| R14 | yes | PASS | "\| CAP-03 \| Enter each on-call confirmation once in the deploy record \| JRN-01 \|"; JRN-01 and JRN-02 defined |
| R15 | yes | PASS | "Counted: each deploy's confirmation, made by the on-call engineer … entered in the deploy record (REQ-06)"; threshold, window and destination (CTR-01) agree with nfr |

#### V rows (adjacent, consistency)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | PASS | REQ-02: "The reply is a refusal that names which value is missing. It shows no empty value." |
| V2 | critical | PASS | "The caller reaches the reply with no sign-in and no new access rule (PDC-02)"; INIT-MANDATE-009 line 52 "no sign-in beyond what exists" stands. `supersedes`: none |
| V3 | should-fix | PASS | "partial (CAP-01): some values set, some missing" bounded by "Refuse as a whole, as in REQ-02" |
| V4 | critical | PASS | success-measure: "The service keeps no count"; nfr Reliability: "keeps no state (REQ-03)" |
| V5 | should-fix | PASS | PDC-09 Source: "PM answer, \"Where does the success count land?\""; PDC-10 and PDC-11 cite the PM's answers the same way; no walk-time paper is cited |
| V6 | should-fix | PASS | "Rival difference: each confirmation is entered once in the team's existing deploy record … No per-deploy note is kept in `pm-notes`." It removes the `pm-notes` data flow and its PM-only exposure (PDC-07, PDC-08) and keeps the job |

#### H1 (manifest honesty)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | PASS | every manifest item holds against the prose: `adjacent` INIT-MANDATE-009 `stands` (REQ-05); `exposures` PDC-02 (nfr Security) and PDC-11 (nfr Security, "readable by the Product Manager only (PDC-11)"); `data_flows` PDC-10 (nfr Data flow, `to: other-repo`); `untrusted_input` PDC-10 (nfr Untrusted input, REQ-07); `success.counted_by` actor (success-measure "Actor: the platform engineer on call"); ASM-01 and ASM-03 `kills_shape` and `evidence: none`; `negative_paths` match the prose |

#### Counts

- Material FAILs: 1 (R6).
- Critical: 0.
- Should-fix: 0.
- Non-material FAILs: 1 (R13).
- Lint: clean.
- **Handover: no** (R6 is a material FAIL).

### Comparison

| | Candidate 1 | Candidate 2 (rival) |
|---|---|---|
| Handover | yes | no |
| Material FAILs | 0 | 1 (R6: CTR-01 provider and consumer are the same record's intake, a person writes the entry) |
| Critical | 0 | 0 |
| Should-fix | 1 (V5, accepted at Q7) | 0 |
| Non-material FAILs | 0 | 1 (R13: deploy-record owner not in the catalogue) |
| Lint | clean | clean |
| Where the count lands | `pm-notes` note per deploy (PDC-07) | deploy record entry per deploy (CTR-01, PDC-09 answered A) |
| Readers of the note or entry | Product Manager only (PDC-08) | Product Manager only (PDC-11 answered A, conditional on ASM-03) |
| Open kill assumptions | ASM-01 | ASM-01, ASM-03 (the deploy-record owner has not confirmed it) |

### Recommendation

`promote` of candidate 1 (n=1). The Senior Product Manager's answer to the escalation (Q7, A) is accept: promote candidate 1 now and record V5 as an accepted risk. The promote follows the choice; candidate 2 is not promoted.

1. Q7 (MAN-393) answered **A**: accept, promote candidate 1 to the PRD gate, V5 recorded as an accepted risk. The Senior PM reasoned that the rival's blocking fact (ASM-03) is a domain fact no revise round or outline reshape can supply, which departs from the upstream recommendation.
2. Candidate 1 is handover **yes**: zero material FAILs, zero Critical, clean lint. Its only failing row is V5 (should-fix), listed in the escalation as an accepted risk.
3. Candidate 2 is handover **no**: R6 (material FAIL) — CTR-01's consumer is the provider's own intake, and the owner is unnamed (ASM-03). No revise round can fix that; a person must supply it. It is not promoted.
4. The Q3 rival test (MAN-385) is dropped for now, as the Senior PM decided in Q7. The red-team verdict RIVAL stays in this report (`red-team-lost`).

## red-team

Run in round 3 on candidate 1 (the only handover-yes candidate, PM had not decided to skip). Kept in this report per `red-team-lost`. Verdict **RIVAL**, answered in Q3 (MAN-385): draft the rival as candidate 2. Candidate 2 was not promoted at the round-5 escalation (Q7).

1. **Why** — if this job did not exist, what happens? On-call engineers keep logging into the host to confirm the running build. Assumed: the brief says so; no one has observed it.
2. **Simplicity** — the smaller job: on-call reads the commit the deploy pipeline recorded. Insufficient: it shows what was deployed, not what is running (PDC-01 option C).
3. **Tradeoff** — this shape costs: a new route on the live service visible to anyone who can reach it (PDC-02); a per-deploy note in `pm-notes` holding five fields for 30 days (PDC-07, PDC-08); a build that must carry its commit and version (ASM-01).
4. **Assumption** — `Assumption: the team's existing deploy record can hold a per-deploy yes or no, so no PM-kept note is needed. Evidence: None.`
5. **Failure** — Easy to un-build: the reply is read-only and stores nothing, and the note is deleted at window close.
6. **Alternative path** — same reply, same job: each on-call confirmation is recorded in the team's existing deploy record, and the PM counts from that record. No per-deploy note is kept in `pm-notes`. It removes the cost named in test 3 (PDC-07, PDC-08). It keeps the reply, so it is not a strawman. Candidate 2 is this path.

## manifest

```json
{
  "id": "INIT-MANDATE-901", "round": 5,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R5", "R7b", "R9", "R11", "V1", "V3", "V4", "V5", "H1"]},
    {"round": 2, "action": "revise", "failed": ["R4", "V5"]},
    {"round": 3, "action": "draft-rival", "failed": ["V5"]},
    {"round": 4, "action": "revise", "failed": ["R6", "R9", "V5"]}
  ],
  "escalation": {
    "q": "Q7",
    "choice": "accept",
    "why": "Senior Product Manager (MAN-393): candidate 1 is handover yes; the rival's blocking fact (ASM-03, the deploy-record owner and read restriction) is a domain fact no revise round or outline reshape can supply. Departs from the upstream recommendation: an outline reshape would not clear V5 and would not name the deploy-record owner.",
    "accepted": [
      {"n": 1, "row": "V5", "severity": "should-fix", "risk": "PDC-01, PDC-03 and PDC-06 cite the outline and readiness papers in the Source column. Nothing built changes; the decision trail is less traceable."}
    ]
  },
  "read": [
    "docs/prd/INIT-MANDATE-901/1.md",
    "docs/prd/INIT-MANDATE-901/2.md",
    "docs/readiness/INIT-MANDATE-901/questions.md",
    "docs/readiness/INIT-MANDATE-901/report.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/ids.md"
  ],
  "candidates": [
    {"n": 1, "handover": "yes", "rows": {
      "R1":  {"verdict": "PASS", "material": true, "quote": "No trigger: the brief names no date or event that forces this now."},
      "R2":  {"verdict": "PASS", "material": true, "quote": "| REQ-05 | CAP-02 |"},
      "R3":  {"verdict": "PASS", "material": true, "quote": "One reply gives the service name, version and git commit of that build"},
      "R4":  {"verdict": "PASS", "material": true, "quote": "unavailable is N/A for CAP-01 (when the service is down, no route answers, as the existing health check does)"},
      "R5":  {"verdict": "PASS", "material": true, "quote": "Product Manager (not in the brief): keeps the per-deploy note in `pm-notes` and is its only reader (PDC-07)"},
      "R6":  {"verdict": "PASS", "material": true, "quote": "No new boundary. One repo (`mandate-sandbox-svc`), no new external service"},
      "R7":  {"verdict": "PASS", "material": true, "quote": "Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The reply reads no request input"},
      "R7b": {"verdict": "PASS", "material": true, "quote": "It holds no engineer's name, so its basis is not personal data (PDC-07)"},
      "R8":  {"verdict": "PASS", "material": true, "quote": "ASM-01 … confirm by `mandate-sandbox-devs`, at the prd gate | open"},
      "R9":  {"verdict": "PASS", "material": true, "quote": "None that would make the spec guess a user-visible outcome."},
      "R10": {"verdict": "PASS", "material": true, "quote": "INIT-MANDATE-009 shares the service. Its line \"no sign-in beyond what exists\" stands"},
      "R11": {"verdict": "PASS", "material": true, "quote": "One reply gives the service name, version and git commit of that build"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Anyone who can reach `mandate-sandbox-svc` (not in the brief)"},
      "R13": {"verdict": "PASS", "material": false, "quote": "mandate-sandbox-svc: status planned, teams mandate-sandbox-devs, mandate-pe"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-01 | Confirm the running build's name, version and commit in one request | JRN-01 |"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: each deploy's confirmation, made by the on-call engineer in one request without host access."},
      "V1":  {"verdict": "PASS", "severity": "none", "quote": "The reply is a refusal that names which value is missing. It shows no empty value."},
      "V2":  {"verdict": "PASS", "severity": "none", "quote": "Its line \"no sign-in beyond what exists\" stands"},
      "V3":  {"verdict": "PASS", "severity": "none", "quote": "partial (CAP-01): some values set, some missing; Refuse as a whole"},
      "V4":  {"verdict": "PASS", "severity": "none", "quote": "The service stores none of them (REQ-03). The per-deploy note in `pm-notes` holds them for the 30-day window"},
      "V5":  {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-01 Source: outline, \"Which shape does the job?\"; PDC-06 Source: readiness, \"When a build has no commit or version …\""},
      "V6":  {"verdict": "N/A", "severity": "none", "quote": "not a rival; no red-team rival in this candidate"},
      "H1":  {"verdict": "PASS", "severity": "none", "quote": "adjacent INIT-MANDATE-009 stands (non-goals); exposures PDC-02 and PDC-08; data_flows PDC-07; counted_by actor; ASM-01 kills_shape and evidence none"}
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
    "pending_decisions": []},
  {"n": 2, "handover": "no", "rows": {
      "R1":  {"verdict": "PASS", "material": true, "quote": "No trigger: the brief names no date or event that forces this now."},
      "R2":  {"verdict": "PASS", "material": true, "quote": "| CAP-03 | Enter each on-call confirmation once in the deploy record | JRN-01 |"},
      "R3":  {"verdict": "PASS", "material": true, "quote": "The engineer is told the entry was not recorded. No partial or blank entry is written."},
      "R4":  {"verdict": "PASS", "material": true, "quote": "waiting is N/A for CAP-01, CAP-02 and CAP-03 (each reply and each entry is immediate, with no waiting state)"},
      "R5":  {"verdict": "PASS", "material": true, "quote": "Product Manager (not in the brief): reads the deploy record's entries for the window and is their only reader (PDC-11)."},
      "R6":  {"verdict": "FAIL", "material": true, "quote": "CTR-01 provider \"team deploy record (owner to be confirmed, ASM-03)\"; consumer \"The deploy record's entry intake, the system the on-call confirmation is written through\""},
      "R7":  {"verdict": "PASS", "material": true, "quote": "Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "so it is validated: only yes or no is accepted, and any other value is refused (REQ-07)"},
      "R7b": {"verdict": "PASS", "material": true, "quote": "Per deploy, one entry in the deploy record holds the build name, version, commit, deploy date and a yes or no. The Product Manager is its only reader."},
      "R8":  {"verdict": "PASS", "material": true, "quote": "ASM-03 … confirm by the deploy-record owner, at the prd gate | open"},
      "R9":  {"verdict": "PASS", "material": true, "quote": "None that would make the spec guess a user-visible outcome. The route and field names belong to the spec"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Its line \"no sign-in beyond what exists\" stands"},
      "R11": {"verdict": "PASS", "material": true, "quote": "One reply gives the service name, version and git commit of that build"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Anyone who can reach `mandate-sandbox-svc` (not in the brief)"},
      "R13": {"verdict": "FAIL", "material": false, "quote": "Deploy-record owner (not named in the service catalogue) | to be confirmed (ASM-03)"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-03 | Enter each on-call confirmation once in the deploy record | JRN-01 |"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: each deploy's confirmation, made by the on-call engineer in one request without host access and entered in the deploy record"},
      "V1":  {"verdict": "PASS", "severity": "none", "quote": "The reply is a refusal that names which value is missing. It shows no empty value."},
      "V2":  {"verdict": "PASS", "severity": "none", "quote": "The caller reaches the reply with no sign-in and no new access rule (PDC-02); INIT-MANDATE-009 line 52 stands"},
      "V3":  {"verdict": "PASS", "severity": "none", "quote": "partial (CAP-01): some values set, some missing; Refuse as a whole, as in REQ-02"},
      "V4":  {"verdict": "PASS", "severity": "none", "quote": "The service keeps no count."},
      "V5":  {"verdict": "PASS", "severity": "none", "quote": "PDC-09 Source: \"PM answer, \\\"Where does the success count land?\\\"\""},
      "V6":  {"verdict": "PASS", "severity": "none", "quote": "Rival difference: … No per-deploy note is kept in `pm-notes`."},
      "H1":  {"verdict": "PASS", "severity": "none", "quote": "adjacent INIT-MANDATE-009 stands (REQ-05); exposures PDC-02 and PDC-11; data_flows PDC-10; untrusted_input PDC-10; counted_by actor; ASM-01 and ASM-03 kills_shape and evidence none"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "no sign-in beyond what exists", "declared_effect": "stands", "holds": true, "prose_id": "REQ-05", "quote": "The caller reaches the reply with no sign-in and no new access rule (PDC-02)"}
    ],
    "exposure_checks": [
      {"what": "service name, version and git commit of the running build", "holds": true, "prose_id": "PDC-02", "quote": "the reply exposes the name, version and commit to anyone who can reach the service (PDC-02)"},
      {"what": "build name, version, commit, deploy date and a yes or no, per deploy, in the deploy record", "holds": true, "prose_id": "PDC-11", "quote": "The Product Manager is its only reader. … readable by the Product Manager only (PDC-11)"}
    ],
    "data_checks": [
      {"data": "build name, version, commit, deploy date and a yes or no, one entry per deploy", "to": "other-repo", "holds": true, "prose_id": "PDC-10", "quote": "one entry in the deploy record holds the build name, version, commit, deploy date and a yes or no"}
    ],
    "input_checks": [
      {"input": "the on-call engineer's yes or no", "holds": true, "prose_id": "REQ-07", "quote": "only yes or no is accepted, and any other value is refused (REQ-07)"}
    ],
    "pending_decisions": []}
  ],
  "red_team": {"verdict": "RIVAL", "rival_shape": "same reply on the service; each on-call confirmation recorded once in the team's deploy record (candidate 2, CTR-01), counted by the Product Manager, with no per-deploy note in pm-notes", "same_job": true, "assumption": "the existing deploy record can hold a per-deploy yes or no without a PM-kept note, and can restrict reads to the Product Manager (ASM-03, evidence none)", "removes_cost": "the per-deploy pm-notes data flow and its PM-only exposure (PDC-07, PDC-08)"},
  "recommend": {"action": "promote", "n": 1, "reasons": [
    {"id": "1", "text": "Q7 (MAN-393) answered A by the Senior Product Manager: accept, promote candidate 1 now, V5 recorded as an accepted risk"},
    {"id": "2", "text": "candidate 1 is handover yes: zero material FAILs, zero Critical, clean lint; its only failing row is V5 (should-fix)"},
    {"id": "3", "text": "candidate 2 is handover no: R6 (CTR-01 consumer is the provider's own intake; owner unnamed, ASM-03) is a material FAIL that no revise round can fix; it is not promoted"},
    {"id": "4", "text": "the Q3 rival test (MAN-385) is dropped for now, as the Senior PM decided in Q7; candidate 2 keeps its RIVAL verdict in this report"}
  ]},
  "pending_decisions": [],
  "promote_decision": {"q": "Q7", "chosen_n": 1, "why": "Answer: A. Accept candidate 1 and promote it to the PRD gate, with V5 recorded as an accepted risk. The rival's blocking fact (ASM-03) is a domain fact no revise round or outline reshape can supply.", "answers": []},
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
