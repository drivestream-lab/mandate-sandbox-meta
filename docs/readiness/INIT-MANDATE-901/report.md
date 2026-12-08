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

# Readiness — INIT-MANDATE-901 (round 4)

## impact

Two candidates for one job: an on-call platform engineer confirms, in one request without host access, which build of `mandate-sandbox-svc` is running. Candidate 1 (`docs/prd/INIT-MANDATE-901/1.md`) keeps the per-deploy note in `pm-notes`. Candidate 2 (`docs/prd/INIT-MANDATE-901/2.md`, the rival drafted from the round-3 red team) keeps the same reply and records each confirmation in the team's deploy record instead. The Senior Product Manager and the Product Manager answered every open product question this round (Q4 to Q6, folded in as PDC-09, PDC-10 and PDC-11), and the answers are conditional on ASM-03 being confirmed before the PRD gate.

Candidate 1 is handover **yes**: no material FAIL and no Critical; V5 is should-fix only. Candidate 2 is handover **no**: R6 fails because its contract CTR-01 lists people as consumers, and R9 fails because its open-questions say "None" while its own decisions still read "the PM has not decided it". Candidate 2 has not yet folded Q4 to Q6 into its text, so the next step is a revise of the latest candidate, not a promote.

## grounding

Catalogue seams only. `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` (status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`). Adjacent live PRD read: `docs/prd/INIT-MANDATE-009.md` line 52, "The service has no sign-in beyond what exists", which both candidates keep (their `adjacent` line, effect `stands`). Line 47 of the same PRD keeps the walk-through's count in `pm-notes`, which is why the note is not a new boundary. Nothing as-built is mapped.

## questions

| Q | Topic | Blocks | Answer | Folded into |
|---|---|---|---|---|
| Q1 | Does a refused reply for a missing commit or version count as a failed deploy? | true | A: counts as failed under PDC-03; REQ-02 and PDC-05 stay as written. | candidate 1 PDC-06 |
| Q2 | What does the per-deploy `pm-notes` note hold, who sees it, how long is it kept? | false | A: build name, version, commit, deploy date and a yes or no; Product Manager only; deleted when the window closes; no engineer's name. | candidate 1 PDC-07, PDC-08 |
| Q3 | Draft the rival, or promote without one? (red-team skip) | true | A: draft the rival as candidate 2, with the Senior PM's condition (MAN-385): state who can read the deploy record and show it is no wider than the Product Manager only. | candidate 2; no `red_team_skip` |
| Q4 | Where does the success count land? | true | A: one entry per confirmation in the deploy record (CTR-01), counted by hand by the Product Manager, no `pm-notes` note; conditional on ASM-03 (MAN-388). | candidate 2 PDC-09, not yet folded in |
| Q5 | What does each deploy-record entry hold, and how long is it kept? | true | A: build name, version, commit, deploy date and a yes or no; no engineer's name; deleted when the window closes; conditional on ASM-03 (MAN-389). | candidate 2 PDC-10, not yet folded in |
| Q6 | Who may read the deploy-record entries? | true | A: Product Manager only; conditional on ASM-03 at the PRD gate; if the record cannot restrict reads to one role, the rival fails and returns to the PM, not to B or C (MAN-390). | candidate 2 PDC-11, not yet folded in |

Pending decisions: none. Q4 to Q6 are answered; candidate 2 still reads "the PM has not decided it" for PDC-09, PDC-10 and PDC-11, and `write-prd` revise must fold them in.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-901/1.md`

`prd_lint.py`: PASS (no findings). Scored blind from the file, with id and quote.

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
- Should-fix: 1 (V5).
- Lint: clean.
- **Handover: yes.**

### Candidate 2 — `docs/prd/INIT-MANDATE-901/2.md` (the rival)

`prd_lint.py`: PASS (no findings). Scored blind from the file, with id and quote.

#### R rows (delivery bar)

| Row | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | job, shapes considered in § job; why-now: "No trigger: the brief names no date or event that forces this now." |
| R2 | yes | PASS | "\| CAP-03 \| Enter each on-call confirmation once in the deploy record \| JRN-01 \|"; every REQ cites a CAP |
| R3 | yes | PASS | REQ-07: "The engineer is told the entry was not recorded. No partial or blank entry is written." (evidence `unit`) |
| R4 | yes | PASS | "waiting is N/A for CAP-01, CAP-02 and CAP-03 (each reply and each entry is immediate, with no waiting state)"; CAP-03 error, empty, unavailable, partial and unauthorized covered by REQ-07 |
| R5 | yes | PASS | "Product Manager (not in the brief): reads the deploy record's entries for the window and is their only reader (PDC-11)." |
| R6 | yes | FAIL | CTR-01 consumer column: "Platform engineer on call (writes one entry per deploy); Product Manager (reads the entries for the window)". The contract's consumers are people, which R6 does not allow: "a person … is not a contract (that is a data flow or internal)" |
| R7 | yes | PASS | "Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target." |
| R7a | yes | PASS | "Untrusted input: the on-call engineer's yes or no … so it is validated: only yes or no is accepted, and any other value is refused (REQ-07)" |
| R7b | yes | PASS | "Data flow: one flow beyond the reply itself. Per deploy, one entry in the deploy record holds the build name, version, commit, deploy date and a yes or no. The Product Manager is its only reader." |
| R8 | yes | PASS | ASM-01 kill-shaped, evidence "none", confirm by `mandate-sandbox-devs`, at the prd gate; ASM-03 kill-shaped, evidence "none", confirm by the deploy-record owner, at the prd gate; ASM-02 not kill-shaped |
| R9 | yes | FAIL | open-questions: "None that would make the spec guess a user-visible outcome." while PDC-09, PDC-10 and PDC-11 read "the PM has not decided it, and readiness asks it" (a guess-point with no OPQ-* id) |
| R10 | yes | PASS | "Adjacent lines: `docs/prd/INIT-MANDATE-009.md` shares the service. Its line \"no sign-in beyond what exists\" stands" |
| R11 | yes | PASS | REQ-01: "One reply gives the service name, version and git commit of that build"; route and field names left to the spec |
| R12 | yes | PASS | "Anyone who can reach `mandate-sandbox-svc` (not in the brief)" |
| R13 | no | PASS | "mandate-sandbox-svc" catalogue seam (config/service-catalog-drivestream-lab.yaml) |
| R14 | yes | PASS | "\| CAP-03 \| Enter each on-call confirmation once in the deploy record \| JRN-01 \|"; JRN-01 and JRN-02 defined |
| R15 | yes | PASS | "Counted: each deploy's confirmation, made by the on-call engineer … entered in the deploy record (REQ-06)"; threshold, window and destination (CTR-01) agree with nfr |

#### V rows (adjacent, consistency)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | PASS | REQ-02: "The reply is a refusal that names which value is missing. It shows no empty value." |
| V2 | critical | PASS | "The caller reaches the reply with no sign-in and no new access rule (PDC-02)"; INIT-MANDATE-009 line 52 "no sign-in beyond what exists" stands. `supersedes`: none |
| V3 | should-fix | PASS | "partial (CAP-01): some values set, some missing" bounded by "Refuse as a whole, as in REQ-02" |
| V4 | critical | PASS | success-measure: "The service keeps no count"; nfr Reliability: "keeps no state (REQ-03)" |
| V5 | should-fix | FAIL | decisions Source column: PDC-09 "red-team: … readiness asks it"; PDC-10 "red-team: … readiness asks it"; PDC-11 "red-team: … readiness asks it" (walk-time paper `readiness` cited in prose) |
| V6 | should-fix | PASS | "Rival difference: each confirmation is entered once in the team's existing deploy record … No per-deploy note is kept in `pm-notes`." It removes the `pm-notes` data flow and its PM-only exposure (PDC-07, PDC-08) and keeps the job |

#### H1 (manifest honesty)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | PASS | every manifest item holds against the prose: `adjacent` INIT-MANDATE-009 `stands` (REQ-05); `exposures` PDC-02 (nfr Security) and PDC-11 (nfr Security, "readable by the Product Manager only (PDC-11)"); `data_flows` PDC-10 (nfr Data flow, `to: other-repo`); `untrusted_input` PDC-10 (nfr Untrusted input, REQ-07); `success.counted_by` actor (success-measure "Actor: the platform engineer on call"); ASM-01 and ASM-03 `kills_shape` and `evidence: none`; `negative_paths` match the prose |

#### Counts

- Material FAILs: 2 (R6, R9).
- Critical: 0.
- Should-fix: 1 (V5).
- Lint: clean.
- **Handover: no** (zero material FAIL is not met).

### Comparison

| | Candidate 1 | Candidate 2 (rival) |
|---|---|---|
| Handover | yes | no |
| Material FAILs | 0 | 2 (R6 contract consumers are people; R9 open-questions) |
| Critical | 0 | 0 |
| Should-fix | 1 (V5) | 1 (V5) |
| Lint | clean | clean |
| Where the count lands | `pm-notes` note per deploy (PDC-07) | deploy record entry per deploy (CTR-01, PDC-09 answered A) |
| Readers of the note or entry | Product Manager only (PDC-08) | Product Manager only (PDC-11 answered A, conditional on ASM-03) |
| Open kill assumptions | ASM-01 | ASM-01, ASM-03 (conditional on Q4 to Q6) |

### Recommendation

`revise` of candidate 2 (latest n=2), with the Q4 to Q6 answers folded in and the R6 and R9 rows fixed. Candidate 1 is not promoted this round.

1. Candidate 2 is handover **no**: R6 (CTR-01's consumers are people) and R9 (open-questions say "None" while PDC-09 to PDC-11 are written as undecided) are material FAILs.
2. Q4, Q5 and Q6 are answered (PDC-09 A, PDC-10 A, PDC-11 A), but candidate 2 does not fold them in yet. The facts give `revise` before `promote`, so no promote question is asked this round.
3. Candidate 1 is handover **yes** alone; its only failing row is V5 (should-fix). It remains available for promote once candidate 2 is revised and judged.
4. V5 fails on both candidates (the Source column cites `readiness` or `outline`); `write-prd` strips those citations when it revises.
5. ASM-03 is the condition on Q4, Q5 and Q6 (the deploy record restricts reads to the PM, drops entries at window close, adds no engineer's name). If it fails at the PRD gate, candidate 2 falls back to the PM rather than to B or C.

## red-team

Run in round 3 on candidate 1 (the only handover-yes candidate, PM had not decided to skip). Kept in this report per `red-team-lost`. Verdict **RIVAL**, answered in Q3 (MAN-385): draft the rival as candidate 2.

1. **Why** — if this job did not exist, what happens? On-call engineers keep logging into the host to confirm the running build. Assumed: the brief says so; no one has observed it.
2. **Simplicity** — the smaller job: on-call reads the commit the deploy pipeline recorded. Insufficient: it shows what was deployed, not what is running (PDC-01 option C).
3. **Tradeoff** — this shape costs: a new route on the live service visible to anyone who can reach it (PDC-02); a per-deploy note in `pm-notes` holding five fields for 30 days (PDC-07, PDC-08); a build that must carry its commit and version (ASM-01).
4. **Assumption** — `Assumption: the team's existing deploy record can hold a per-deploy yes or no, so no PM-kept note is needed. Evidence: None.`
5. **Failure** — Easy to un-build: the reply is read-only and stores nothing, and the note is deleted at window close.
6. **Alternative path** — same reply, same job: each on-call confirmation is recorded in the team's existing deploy record, and the PM counts from that record. No per-deploy note is kept in `pm-notes`. It removes the cost named in test 3 (PDC-07, PDC-08). It keeps the reply, so it is not a strawman. Candidate 2 is this path.

## manifest

```json
{
  "id": "INIT-MANDATE-901", "round": 4,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R5", "R7b", "R9", "R11", "V1", "V3", "V4", "V5", "H1"]},
    {"round": 2, "action": "revise", "failed": ["R4", "V5"]},
    {"round": 3, "action": "draft-rival", "failed": ["V5"]}
  ],
  "escalation": null,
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
      "R6":  {"verdict": "FAIL", "material": true, "quote": "CTR-01 consumer: Platform engineer on call (writes one entry per deploy); Product Manager (reads the entries for the window)"},
      "R7":  {"verdict": "PASS", "material": true, "quote": "Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "so it is validated: only yes or no is accepted, and any other value is refused (REQ-07)"},
      "R7b": {"verdict": "PASS", "material": true, "quote": "Per deploy, one entry in the deploy record holds the build name, version, commit, deploy date and a yes or no. The Product Manager is its only reader."},
      "R8":  {"verdict": "PASS", "material": true, "quote": "ASM-03 … confirm by the deploy-record owner, at the prd gate | open"},
      "R9":  {"verdict": "FAIL", "material": true, "quote": "None that would make the spec guess a user-visible outcome. (while PDC-09, PDC-10, PDC-11 read \"the PM has not decided it, and readiness asks it\")"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Its line \"no sign-in beyond what exists\" stands"},
      "R11": {"verdict": "PASS", "material": true, "quote": "One reply gives the service name, version and git commit of that build"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Anyone who can reach `mandate-sandbox-svc` (not in the brief)"},
      "R13": {"verdict": "PASS", "material": false, "quote": "mandate-sandbox-svc catalogue seam (config/service-catalog-drivestream-lab.yaml)"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-03 | Enter each on-call confirmation once in the deploy record | JRN-01 |"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: each deploy's confirmation, made by the on-call engineer in one request without host access and entered in the deploy record"},
      "V1":  {"verdict": "PASS", "severity": "none", "quote": "The reply is a refusal that names which value is missing. It shows no empty value."},
      "V2":  {"verdict": "PASS", "severity": "none", "quote": "The caller reaches the reply with no sign-in and no new access rule (PDC-02); INIT-MANDATE-009 line 52 stands"},
      "V3":  {"verdict": "PASS", "severity": "none", "quote": "partial (CAP-01): some values set, some missing; Refuse as a whole, as in REQ-02"},
      "V4":  {"verdict": "PASS", "severity": "none", "quote": "The service keeps no count."},
      "V5":  {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-09, PDC-10, PDC-11 Source: red-team …; the PM has not decided it, and readiness asks it"},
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
    "pending_decisions": [
      {"n": 2, "decision": "PDC-09", "q": "Q4"},
      {"n": 2, "decision": "PDC-10", "q": "Q5"},
      {"n": 2, "decision": "PDC-11", "q": "Q6"}
    ]}
  ],
  "red_team": {"verdict": "RIVAL", "rival_shape": "same reply on the service; each on-call confirmation recorded once in the team's deploy record (candidate 2, CTR-01), counted by the Product Manager, with no per-deploy note in pm-notes", "same_job": true, "assumption": "the existing deploy record can hold a per-deploy yes or no without a PM-kept note, and can restrict reads to the Product Manager (ASM-03, evidence none; conditional answers on Q4 to Q6)", "removes_cost": "the per-deploy pm-notes data flow and its PM-only exposure (PDC-07, PDC-08)"},
  "recommend": {"action": "revise", "n": 2, "reasons": [
    {"id": "1", "text": "candidate 2 is handover no: R6 (CTR-01 consumers are people) and R9 (open-questions say None while PDC-09 to PDC-11 are written as undecided) are material FAILs"},
    {"id": "2", "text": "Q4, Q5 and Q6 are answered (PDC-09 A, PDC-10 A, PDC-11 A) but candidate 2 does not yet fold them in, so the facts give revise before promote"},
    {"id": "3", "text": "candidate 1 is handover yes alone; its only failing row is V5 (should-fix), so it remains available for promote once candidate 2 is revised and judged"},
    {"id": "4", "text": "V5 fails on both candidates: the Source columns cite readiness or outline; write-prd strips those citations when it revises"},
    {"id": "5", "text": "ASM-03 is the condition on Q4, Q5 and Q6; if it fails at the PRD gate, candidate 2 falls back to the PM and is not moved to B or C"}
  ]},
  "pending_decisions": [
    {"n": 2, "decision": "PDC-09", "q": "Q4"},
    {"n": 2, "decision": "PDC-10", "q": "Q5"},
    {"n": 2, "decision": "PDC-11", "q": "Q6"}
  ],
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
