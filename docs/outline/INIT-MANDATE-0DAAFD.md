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

# INIT-MANDATE-0DAAFD — Show the database pool size in the health answer

Source: brief MAN-1502 (verify stop walk ce038d99): "Operators want the sandbox service's health answer to show how many connections its database pool holds, as one more field, so they can size the database. No new endpoint, no auth change. Success: operators read the pool size on the first try. Kill it if the service has no database."

## problem

Operators need to size the sandbox service's database and cannot see how many connections its pool holds from the health answer, which is where they look (brief MAN-1502).

## users

Operators of `mandate-sandbox-svc` who size its database.

## job

Operators size the database by seeing how many connections the service's database pool holds.

Shapes considered for this job (C3, Q1):

- `health-field` (chosen, Q1 = A): one new integer in the existing health answer. Operators read it where they already look; no new endpoint, no auth change.
- `db-server-count` (not chosen): operators read the database server's own connection count. It is not the service's pool, and operators need database access.
- `service-log-line` (not chosen): the service logs its pool size at start-up and on an interval. Operators must dig through logs, and log readers see the number.
- `no-build` (not chosen): nothing is built; operators keep sizing without the number.

## actors

- Operator: reads the pool size from the health answer and sizes the database.
- Anyone who can reach the health answer: sees the pool size, with no sign-in (exposure, Q3). No sign-in exists for the service (INIT-MANDATE-009, actors and nfr).
- Walk-through facilitator: counts, by hand, the operators who succeed, in `pm-notes` (Q4).
- Mandate-sandbox developers (catalogue team for `mandate-sandbox-svc`): confirm whether the service has a database pool before the prd gate (parked, see § challenge).

## outcome

Operators read the pool size of `mandate-sandbox-svc` as one integer in its existing health answer. No new endpoint, no auth change.

## success-measure

- Actor: each operator who takes part in the next sizing walk-through (given the health answer and the sizing task).
- Counted: operators who read the pool size from the health answer on the first try, with no help and no second request.
- Threshold: failed if fewer than half of those who take part do it (Q4, senior product manager's pinned terms).
- Window: the next sizing walk-through.
- Where the count lands: counted by hand by the facilitator in `pm-notes`. No new data flow in the service.

## non-goals

- No new endpoint and no auth change (brief MAN-1502).
- The field carries one integer only: never connection strings, hosts or database names (Q3, B).
- This initiative adds no database to the service (Q2).
- No change to the text of INIT-MANDATE-009 (Q2).
- No sizing guidance, alerting or history of the pool size.

## out-of-scope

Same as non-goals above: no new endpoint, no auth change, no connection strings, hosts or database names in the field, no database added by this initiative, no edit to INIT-MANDATE-009, no alerting or history.

## why-now

No trigger. The brief gives no date and no deadline. If nothing ships, operators keep sizing the database without the pool size; the harm is low and falls on the operators (C2).

## kill-assumption

Fails if `mandate-sandbox-svc` reports no database pool when checked, before the prd gate (Q4, senior product manager's pinned kill terms).

Evidence status of the brief's main claim (the service has a database pool): **assumed**. The desk points the other way: `config/service-catalog-drivestream-lab.yaml` lists `mandate-sandbox-svc` as `status: planned`, and INIT-MANDATE-009 says the service "stores nothing" and has "No database". The service repository is not on the desk, so the fact cannot be checked from here.

The check is parked to the mandate-sandbox developers, due by the prd gate, with the consequence if the answer is no (see § challenge). A kill fact left to ground-prd would sign the PRD on a guess.

## adjacent

- `docs/prd/INIT-MANDATE-009.md`, constraints: "In memory only. No database, no new external service, no sign-in beyond what exists" — **stands** (Q2). The senior product manager's answer: this initiative neither reverses that line nor adds a database; the health field only reads a database pool that already exists. If the database check finds a pool, INIT-MANDATE-009's intent ("stores nothing") and its nfr migration line become stale. That is an owner correction for INIT-MANDATE-009; this initiative does not edit it.
- `docs/prd/INIT-MANDATE-001.md`: no line touched (it concerns the fx services).

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | The job is stated without the brief's solution words: operators size the database. The health field is one shape (Q1, section job). |
| C2 Why now | settled | No trigger in the brief; harm if nothing ships is low, to operators. |
| C3 Solution vs job fork | asked (Q1) | Four shapes for the same job (section job). The senior product manager chose A, `health-field`. |
| C4 Actors can act | asked (Q3) | Anyone who can reach the health answer sees the number; accepted with the integer-only limit (B). |
| C5 Non-goals and adjacent PRDs | asked (Q2) | INIT-MANDATE-009 constraint "No database" stands; no database is added (senior product manager). |
| C6 Kill assumption | asked (Q4), parked fact | Kill: no database pool when checked before the prd gate. The database fact is parked (see manifest `parked`). |
| C7 Success is measurable | asked (Q4) | Success count, threshold, window and place of count pinned (see section success-measure). |

## questions

### Q1 of 4 — Which shape does the job (checks: C3)

- Question: which shape does the job of letting operators size the database by seeing the service's pool connection count?
- Options: A one new field in the existing health answer; B no build, operators read the database server's own connection count; C the service logs the pool size at start-up and on an interval.
- Recommendation: A, because it is the brief's shape and does the job in one read where operators already look.
- Answer: **A**. The senior product manager (MAN-1505): "Decision on Q1 (shape): A. One new field, the database pool size, in the existing health answer of `mandate-sandbox-svc`. No new endpoint, no auth change."

### Q2 of 4 — Does the INIT-MANDATE-009 "no database" line change (checks: C5)

- Question: how does this initiative treat the INIT-MANDATE-009 constraint "In memory only. No database, no new external service, no sign-in beyond what exists"?
- Options: A reversed in part (the service gets a database pool); B stands (no database, so the kill rule applies); C read as notes-only.
- Recommendation: A, with the reversal named rather than read away.
- Answer: **none of A, B or C as written**. The senior product manager (MAN-1506): "INIT-MANDATE-009's 'no database' line is not reversed, and this initiative adds no database. The health field only reads an existing database pool." Whether a pool exists is a fact to check before the prd gate; the kill rule applies if it does not.

### Q3 of 4 — Who may see the pool size (checks: C4)

- Question: which exposure of the pool size does the health answer accept?
- Options: A accept as is (anyone who can reach the health answer sees the number); B accept, limited to one integer, never connection strings, hosts or database names, stated as a PRD rule; C reject, which needs an auth change the brief rules out.
- Recommendation: B, which keeps the exposure to a count and keeps the database's address and credentials out of the answer.
- Answer: **B**. The senior product manager (MAN-1507): "Accept the pool size in the health answer, limited to a count: one integer only, never connection strings, hosts or database names. The PRD must state this rule."

### Q4 of 4 — What counts as success, and when is it killed (checks: C6, C7)

- Question: what count, threshold and window make success, and what makes the kill?
- Options: A the INIT-MANDATE-009 D-04 standard (every operator who takes part, failed if fewer than half, counted by hand in pm-notes) with kill as the brief's rule; B a number of the owner's own choosing; C one operator reading in the next sizing exercise.
- Recommendation: A, because it reuses the standard already set for INIT-MANDATE-009 so the two PRDs agree.
- Answer: **A, with the terms pinned** (senior product manager, MAN-1508). Success: each operator who takes part in the next sizing walk-through, given the health answer and the sizing task, reads the pool size from the health answer on the first try; failed if fewer than half do; counted by hand by the facilitator in the walk-through's notes (`pm-notes`). Kill: `mandate-sandbox-svc` reports no database pool when checked, before the prd gate.

## manifest

```json
{
  "id": "INIT-MANDATE-0DAAFD",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "size-the-database", "actor": "operator"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["size-the-database"], "verdict": "chosen", "q": "Q1"},
    {"name": "db-server-count", "jobs": ["size-the-database"], "verdict": "not-chosen"},
    {"name": "service-log-line", "jobs": ["size-the-database"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists", "effect": "stands", "q": "Q2"}
  ],
  "exposures": [
    {"what": "the pool size, one integer, in the health answer", "who": "anyone who can reach the health answer; no sign-in exists", "q": "Q3"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "each operator who takes part in the next sizing walk-through reads the pool size on the first try; failed if fewer than half; counted by hand in pm-notes", "q": "Q4"},
    {"for": "kill", "value": "mandate-sandbox-svc reports no database pool when checked, before the prd gate", "q": "Q4"}
  ],
  "parked": [
    {"check": "C6", "fact": "mandate-sandbox-svc has a database connection pool today (it configures or imports a database client)", "who": "mandate-sandbox-devs, catalogue team for mandate-sandbox-svc", "by": "prd gate", "if_no": "the kill rule applies: no field is built and the initiative stops at the prd gate"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "asked", "q": "Q3"},
    "C5": {"verdict": "asked", "q": "Q2"},
    "C6": {"verdict": "asked", "q": "Q4"},
    "C7": {"verdict": "asked", "q": "Q4"}
  },
  "questions": [
    {
      "id": "Q1",
      "checks": ["C3"],
      "question": "Which shape does the job of letting operators size the database by seeing the service's pool connection count?",
      "scenario": "The brief asks for one new field in the existing health answer; two other shapes do the same job and move the cost elsewhere.",
      "options": [
        {"id": "A", "text": "One new field in the existing health answer", "pros": "Operators read it where they already look; no new endpoint; no auth change", "cons": "Health answer is open to anyone who can reach it (Q3); needs a database pool (parked)"},
        {"id": "B", "text": "No build: operators read the database server's own connection count", "pros": "Nothing in the service changes; nothing new is exposed", "cons": "Operators need database access; shows the server's connections, not the service's pool"},
        {"id": "C", "text": "The service logs the pool size at start-up and on an interval", "pros": "Health answer unchanged; no new endpoint", "cons": "Operators must dig through logs; log readers see the number"}
      ],
      "recommendation": "A — it is the brief's shape and does the job in one read where operators already look.",
      "answer": "A. The senior product manager (MAN-1505): \"Decision on Q1 (shape): A. One new field, the database pool size, in the existing health answer of mandate-sandbox-svc. No new endpoint, no auth change.\""
    },
    {
      "id": "Q2",
      "checks": ["C5"],
      "question": "How does this initiative treat the INIT-MANDATE-009 constraint \"In memory only. No database, no new external service, no sign-in beyond what exists\"?",
      "scenario": "INIT-MANDATE-009 is a live PRD for the same service; a database pool for the health answer touches its no-database line.",
      "options": [
        {"id": "A", "text": "Reversed in part: the service gets a database pool; the notes stay in memory", "pros": "Keeps the Q1 shape; names the change on the PRD", "cons": "009's no-database line no longer holds for the service; its owner must revisit it"},
        {"id": "B", "text": "Stands: no database in the service", "pros": "009 untouched; no PRD changes", "cons": "The brief's kill rule applies; the health field is not built"},
        {"id": "C", "text": "Read as: 009's no-database line is about the notes feature only", "pros": "009's text stays as written; the Q1 shape survives", "cons": "A reading of the line, not a change to it; can look like a way round it"}
      ],
      "recommendation": "A — name the reversal rather than read the line away, since the brief's job and shape both need a pool.",
      "answer": "None of A, B or C as written. The senior product manager (MAN-1506): \"INIT-MANDATE-009's 'no database' line is not reversed, and this initiative adds no database. The health field only reads an existing database pool.\" Whether a pool exists is a fact to check before the prd gate; the kill rule applies if it does not."
    },
    {
      "id": "Q3",
      "checks": ["C4"],
      "question": "Which exposure of the pool size in the health answer is accepted?",
      "scenario": "The brief keeps the answer's access as it is (no auth change), so anyone who can reach the health answer would see the number.",
      "options": [
        {"id": "A", "text": "Accept as is: anyone who can reach the health answer sees the pool size as a number", "pros": "Matches the brief exactly", "cons": "Callers not meant to see database sizing see it"},
        {"id": "B", "text": "Accept, limited to a count: one integer, never connection strings, hosts or database names; stated as a PRD rule", "pros": "No auth change; what leaks is a number, not an address or credential", "cons": "The rule must be held in the PRD and checked at spec and review"},
        {"id": "C", "text": "Reject: the pool size is not shown to callers without sign-in", "pros": "Keeps the number off the open health answer", "cons": "Needs an auth change the brief rules out; the shape dies with it"}
      ],
      "recommendation": "B — keeps the exposure to one count and keeps addresses and credentials out of the answer.",
      "answer": "B. The senior product manager (MAN-1507): \"Accept the pool size in the health answer, limited to a count: one integer only, never connection strings, hosts or database names. The PRD must state this rule.\""
    },
    {
      "id": "Q4",
      "checks": ["C6", "C7"],
      "question": "What count, threshold and window make success, and what makes the kill?",
      "scenario": "The brief gives \"operators read the pool size on the first try\" and \"kill it if the service has no database\", with no count, window or place of count.",
      "options": [
        {"id": "A", "text": "Success: every operator who takes part reads the pool size on the first try; failed if fewer than half do; counted by hand in pm-notes. Kill: no database pool when checked before the prd gate", "pros": "Same standard as INIT-MANDATE-009 D-04; kill is the brief's rule", "cons": "A small group gives a noisy count; 'takes part' needs defining"},
        {"id": "B", "text": "A count and threshold the owner states in their own words, with a window and place of count", "pros": "Fits the operator group the owner expects", "cons": "The owner must give the number now"},
        {"id": "C", "text": "At least one operator reads the pool size on the first try in the next sizing exercise, counted in pm-notes", "pros": "Cheap to observe", "cons": "One operator is a weak signal for the group"}
      ],
      "recommendation": "A — reuses the INIT-MANDATE-009 standard so the two PRDs agree; the kill is the brief's own rule.",
      "answer": "A, with the terms pinned (senior product manager, MAN-1508). Success: each operator who takes part in the next sizing walk-through (given the health answer and the sizing task) reads the pool size from the health answer on the first try; failed if fewer than half do; counted by hand by the facilitator in pm-notes. Kill: mandate-sandbox-svc reports no database pool when checked, before the prd gate."
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
