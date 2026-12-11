---
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# INIT-MANDATE-5E867B — Show the database pool size in the health answer

## problem
Operators want to size the sandbox service's database, and the service does not show how many connections its database pool holds. Today they have no number to size from. Source: the brief (MAN-1537, "Verify stop walk f0a3b41c").

## job
Operators can read the database connection pool size from the sandbox service, so they can size the database. The brief's solution ("one more field in the health answer") is one way to do this job; the shapes are in § challenge (C3, Q2).

## users
Operators who size the database. Every other caller of the health answer also receives the number (exposure, Q4). Monitors that poll health are among them.

## actors
- Operator: reads the pool size and sizes the database from it. This is the actor the job serves.
- Every caller of the health answer: receives the pool size without having asked for it beyond the health request. Named because the shape exposes the number to them (C4, Q4).
- The service itself: reads its own connection pool; no other system is called.

## outcome
The health answer of mandate-sandbox-svc carries one more field: the integer count of connections its database pool holds. Nothing else in the answer changes. No new endpoint and no auth change.

## out-of-scope
- A new endpoint, or any change to the existing endpoint's route or method (brief: "no new endpoint").
- Any change to authentication or who may call the health answer (brief: "no auth change").
- Any detail beyond the integer count: no host, user, connection string (DSN), pool name or per-connection detail (Q4, A).
- Pool tuning, pool sizing changes or any write to the database.
- Building a database or adding one to the service. This initiative reads an existing pool only.

## non-goals
- No new endpoint and no auth change (brief, "Limits"; Q2 and Q4).
- No pool detail beyond the integer count (Q4).
- No new database. The "No database" constraint in INIT-MANDATE-009 is amended only if the spike finds a pool, and only to "no new database" (Q3, A).
- No change to INIT-MANDATE-001 (browser suggestions); the live PRD line is not touched.

## success-measure
- Actor: operators in the next sandbox walk-through.
- Counted: operators who read the pool size from the health answer on the first try, without help.
- Threshold: every operator in the walk-through must do it. Failed if fewer than half do. Half or more, but not all, is recorded as partly met, not a pass (Q5, A).
- Window: the next sandbox walk-through.
- Where the count lands: counted by hand by the facilitator in the walk-through notes (`pm-notes`). No new data flow in the service for the count itself.

## why-now
No trigger found. The brief gives no date and no deadline. If nothing ships, the harm is low: operators size the database without the pool number and keep doing so, and the sandbox has one less practice feature. The harm falls on operators only.

## kill-assumption
Fails if mandate-sandbox-svc has no database connection pool. The brief's main claim (the service has a pool to show) is assumed: the catalog marks the service `planned`, and the live PRD INIT-MANDATE-009 says "No database". Nobody has checked the service's code, because its repo is not in this workspace. The check is a spike in `docs/spike/`, run before the prd gate. The shape stands only if the spike finds a pool (Q1, A).

## adjacent
- **INIT-MANDATE-009**, constraints: "In memory only. No database, no new external service, no sign-in beyond what exists." Effect: amended, only if the spike finds a pool (Q3, A). The line is amended to "no new database"; the other three constraints stand. If the spike finds no pool, the line stays and nothing is amended.
- The Q1 answer said this "No database" line appears only in another initiative's PRD copy. The live PRD `docs/prd/INIT-MANDATE-009.md` does carry it, so it is the adjacent line above. The 009 owner should confirm which PRD copy is live before any edit lands.
- **INIT-MANDATE-001**: read; no line touched.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | One job (size the database from the pool number). The brief's field is named as one way to do it, not as the job. |
| C2 | settled | No trigger; no date in the brief. If nothing ships the harm is low, to operators only (§ why-now). |
| C3 | asked (Q2) | Three shapes: health-field (chosen), separate-endpoint, no-build. The PM chose the health field (A). |
| C4 | asked (Q4) | The number goes to every caller of the health answer, including monitors. The PM chose A: every caller, integer count only. |
| C5 | asked (Q3) | INIT-MANDATE-009's "No database" line. The PM chose A: amend to "no new database", only if the spike finds a pool. |
| C6 | asked (Q1) | Kill: no database connection pool in mandate-sandbox-svc. The PM chose A: spike in `docs/spike/` before the prd gate. |
| C7 | asked (Q5) | The brief names no threshold. The PM chose A: every operator in the walk-through, failed below half, counted by hand. |

## questions
Each question below is quoted with its options, recommendation and the PM's answer. Each was asked through Mandate's `ask` tool from MAN-1539 and answered by the owner. Questions and answers are recorded in the manifest's `questions[]`.

### Q1 — Does the service have a database to size? (checks: C6)
Asked on MAN-1540, owner: success (kill threshold). Options: A — spike in `docs/spike/` before the prd gate; shape stands only if the spike finds a pool. B — park to mandate-sandbox-devs, due by the prd gate; kill if they say no. C — kill now on the PRD's "No database" line.
Recommendation: A — a spike settles the fact on evidence before a PRD is signed.
**Answer (PM, MAN-1540):** A — spike in `docs/spike/` before the prd gate; the shape stands only if the spike finds a database connection pool in mandate-sandbox-svc.

### Q2 — Which shape does the job? (checks: C3)
Asked on MAN-1541, owner: shape. Options: A — one more field in the existing health answer. B — a separate read-only endpoint for pool stats. C — no build: operators read connection counts from the database server.
Recommendation: A — it does the job where operators already look and keeps to the no-new-endpoint limit.
**Answer (PM, MAN-1541):** A — one more field in the existing health answer.

### Q3 — Does this change the "No database" line in INIT-MANDATE-009? (checks: C5)
Asked on MAN-1542, owner: adjacent-change. Options: A — amend the line to "no new database"; this initiative reads an existing pool only. B — leave the line; hold this initiative until 009 is amended. C — reverse the line outright.
Recommendation: A — once the spike finds a pool, "No database" is false; narrowing it keeps 009's intent.
**Answer (PM, MAN-1542):** A — amend the INIT-MANDATE-009 line to "no new database", applied only if the spike finds an existing connection pool. If no pool is found, the line stays.

### Q4 — Who may see the pool size in the health answer? (checks: C4)
Asked on MAN-1543, owner: exposure. Options: A — every caller of the health answer. B — only in operator mode (a configuration flag). C — no field until an access decision exists.
Recommendation: A — a count of connections is not a secret or an identity, and the brief rules out an auth change.
**Answer (PM, MAN-1543):** A — the field appears for every caller and carries only the integer connection count, with no host, user, DSN, pool name or per-connection detail.

### Q5 — What counts as success, and when do we call it failed? (checks: C7)
Asked on MAN-1544, owner: success. Options: A — every operator in the next walk-through reads it on the first try; failed if fewer than half do; counted by hand. B — at least one operator; failed if none do. C — leave the number open; set it at the prd gate.
Recommendation: A — the sandbox's own success rule, with a failure line and no new data flow.
**Answer (PM, MAN-1544):** A — every operator in the next sandbox walk-through reads the pool size on the first try; failed if fewer than half do; counted by hand by the facilitator in `pm-notes`; half or more but not all is partly met, not a pass.

## manifest

```json
{
  "id": "INIT-MANDATE-5E867B",
  "status": "complete",
  "candidate": null,
  "supersedes": null,
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "size-database", "actor": "operator"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["size-database"], "verdict": "chosen", "q": "Q2"},
    {"name": "separate-endpoint", "jobs": ["size-database"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists.", "effect": "amended", "q": "Q3"}
  ],
  "exposures": [
    {"what": "integer count of database pool connections in the health answer", "who": "every caller of the health answer, including monitors that poll it", "q": "Q4"}
  ],
  "data_flows": [
    {"data": "integer count of database pool connections", "to": "message", "who_can_see": "every caller of the health answer", "q": "Q4"}
  ],
  "thresholds": [
    {"for": "success", "value": "every operator in the next sandbox walk-through reads the pool size on the first try; failed if fewer than half do; half or more but not all is partly met; counted by hand in pm-notes", "q": "Q5"},
    {"for": "kill", "value": "no database connection pool in mandate-sandbox-svc, checked by a spike in docs/spike/ before the prd gate", "q": "Q1"}
  ],
  "parked": [],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q2"},
    "C4": {"verdict": "asked", "q": "Q4"},
    "C5": {"verdict": "asked", "q": "Q3"},
    "C6": {"verdict": "asked", "q": "Q1"},
    "C7": {"verdict": "asked", "q": "Q5"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C6"],
     "question": "Does mandate-sandbox-svc have a database connection pool, and how do we check that before the prd gate?",
     "scenario": "The brief asks for the pool size and says kill it if the service has no database. INIT-MANDATE-009 says No database. Every shape depends on the answer.",
     "options": [
       {"id": "A", "text": "Spike in docs/spike/ before the prd gate; the shape stands only if the spike finds a pool", "pros": "Settles the fact on evidence before a PRD is signed", "cons": "Costs a spike before the PRD can move on"},
       {"id": "B", "text": "Park the fact to mandate-sandbox-devs, due by the prd gate; kill if they say no", "pros": "No spike; uses the owners' knowledge", "cons": "The PRD may be signed on an unverified claim until the gate"},
       {"id": "C", "text": "Kill now on the PRD's No database line; the initiative becomes no-build", "pros": "Fastest; no work on a shape the live PRD rules out", "cons": "If the brief is right, the initiative stops on a possibly stale PRD line"}
     ],
     "recommendation": "A — a spike settles the fact on evidence before a PRD is signed.",
     "answer": "A — Run a spike in docs/spike/ before the prd gate; the shape stands only if the spike finds a database connection pool in mandate-sandbox-svc (MAN-1540, owner: success, kill threshold)."},
    {"id": "Q2", "checks": ["C3"],
     "question": "Which shape does the job: a field in the health answer, a separate read-only endpoint, or no build?",
     "scenario": "The brief asks for one more field in the health answer, with no new endpoint. The job can be done other ways.",
     "options": [
       {"id": "A", "text": "One more field in the existing health answer", "pros": "Operators already read health; no new endpoint; smallest change", "cons": "Pool size is visible on every health read, which monitors may poll"},
       {"id": "B", "text": "A separate read-only endpoint for pool stats", "pros": "Health answer unchanged; easier to restrict later", "cons": "Breaks the brief's no-new-endpoint limit; more surface"},
       {"id": "C", "text": "No build: operators read connection counts from the database server", "pros": "Nothing changes in the service", "cons": "Does not show the number in the service; needs database access operators may lack"}
     ],
     "recommendation": "A — it does the job where operators already look and keeps to the no-new-endpoint limit.",
     "answer": "A — One more field in the existing health answer (MAN-1541, owner: shape)."},
    {"id": "Q3", "checks": ["C5"],
     "question": "Does this change the No database line in INIT-MANDATE-009?",
     "scenario": "The live PRD says No database. If the spike finds a pool, that line is wrong, and the pool-size field reads it.",
     "options": [
       {"id": "A", "text": "Amend the line to no new database; this initiative reads an existing pool only", "pros": "Matches the facts if the spike finds a pool; changes only the wrong part", "cons": "Edits a live line that belongs to INIT-MANDATE-009"},
       {"id": "B", "text": "Leave the line; hold this initiative until INIT-MANDATE-009 is amended", "pros": "No edit to another PRD now", "cons": "A live PRD states a false constraint; the shape cannot ship until 009 changes"},
       {"id": "C", "text": "Reverse the line outright in this initiative", "pros": "Plain and explicit", "cons": "Goes wider than the pool read needs"}
     ],
     "recommendation": "A — once the spike finds a pool, No database is false; narrowing it to no new database keeps 009's intent.",
     "answer": "A — Amend the INIT-MANDATE-009 line to no new database, applied only if the spike finds an existing connection pool; if none is found, the line stays (MAN-1542, owner: adjacent-change)."},
    {"id": "Q4", "checks": ["C4"],
     "question": "Who may see the pool size in the health answer?",
     "scenario": "The health answer is readable by anyone who can reach the service. The brief says no auth change, so the service cannot tell operators from other callers.",
     "options": [
       {"id": "A", "text": "Every caller of the health answer", "pros": "Matches the brief; no auth change; a connection count is not a secret or an identity", "cons": "Monitors and other callers see the count"},
       {"id": "B", "text": "Only in operator mode (a configuration flag)", "pros": "Default callers see nothing new; no auth change", "cons": "Adds a flag; the first-try reading can fail if it is not set"},
       {"id": "C", "text": "No field until an access decision exists", "pros": "No exposure at all", "cons": "The job is not done; the initiative becomes no-build for this shape"}
     ],
     "recommendation": "A — the field is a count, not a secret or identity, and the brief rules out an auth change.",
     "answer": "A — The field appears for every caller and carries only the integer connection count, with no host, user, DSN, pool name or per-connection detail (MAN-1543, owner: exposure)."},
    {"id": "Q5", "checks": ["C7"],
     "question": "What counts as success, and when do we call it failed?",
     "scenario": "The brief's success is operators read the pool size on the first try, with no number, window or failure line.",
     "options": [
       {"id": "A", "text": "Every operator in the next walk-through reads it on the first try; failed if fewer than half do; counted by hand", "pros": "Matches the sandbox's own success rule; gives a failure line; no new data flow", "cons": "Small sample; depends on the facilitator"},
       {"id": "B", "text": "At least one operator reads it on the first try; failed if none do", "pros": "Easy to meet; low cost", "cons": "A weak signal"},
       {"id": "C", "text": "Leave the number open; set it at the prd gate with a named owner", "pros": "No threshold chosen now", "cons": "The outline's success line stays open"}
     ],
     "recommendation": "A — it is the sandbox's own success rule, it fixes a failure line the brief lacks, and it needs no new data flow.",
     "answer": "A — Every operator in the next sandbox walk-through reads the pool size on the first try; failed if fewer than half do; counted by hand by the facilitator in pm-notes; half or more but not all is partly met, not a pass (MAN-1544, owner: success)."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
