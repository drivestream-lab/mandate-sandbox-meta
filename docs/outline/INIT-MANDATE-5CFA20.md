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
status: complete
---

# INIT-MANDATE-5CFA20 — Show the database pool size in the health answer

## problem

Operators sizing the sandbox service's database have no figure for how many connections the service's database pool holds. They size it blind. The brief (MAN-1615) asks for that figure in the health answer. Who hurts: operators who size the database.

## job

Operators size the database from the number of connections the service's pool holds. One job, so this is not a bundle.

Shapes considered (C3, answered at Q2):

- **Health field**: one more field in the existing health answer, the pool's connection count. Chosen (Q2, A).
- **Log line**: the pool size is logged on each health check and the health answer does not change. Not chosen: operators need log access and must dig for the number, which misses the brief's "first try" measure.
- **No build**: operators read the database's own connection count. Not chosen: that count covers every client of the database, not this service's pool, and it needs database access the brief does not give operators.

## users

Operators: they read the pool size from the health answer. Anyone who can call the health answer can also read it (see actors and Q4).

## actors

- **Operator**: reads the pool size on the first call. This is the actor the brief names.
- **Every other caller of the health answer**: can read the pool's connection count and nothing more. The brief does not name them; they are named here under C4 and accepted at Q4.
- **Platform engineer**: confirms the deployed build starts the pool, and confirms who can reach the health answer, before the prd gate (parked below).
- **Walk-through facilitator**: counts the operators who succeed, by hand, into pm-notes (Q5).

## outcome

Operators read the database pool size from the health answer on their first call, with no new endpoint and no authentication change.

## out-of-scope

- A new endpoint.
- Any change to authentication.
- Any pool detail beyond the single count: no database host, name, user, or per-connection detail (Q4).
- Logging the pool size (the log line shape was not chosen).
- Changing the pool's size or settings.

## non-goals

Load-bearing exclusions:

- No new endpoint and no authentication change (brief, constraints).
- No pool detail beyond the single count in the health answer (Q4).
- INIT-MANDATE-009's notes stay in memory and are never stored in the database (009 REQ-08, D-03). The health field narrows 009's "No database" constraint only (Q3, see adjacent).

## success-measure

- **Actor**: operators, at the next sandbox walk-through.
- **Counted**: each operator who takes part reads the database pool size from the health answer, unaided, on their first call.
- **Threshold** (Q5, A): success if every operator who takes part does. Failed if fewer than half do, and the pool-size field is then removed from the health answer. At least half but not all is not yet met, and the measure is re-run at the following walk-through.
- **Window**: the next sandbox walk-through.
- **Where the count lands**: `pm-notes`, counted by hand by the facilitator. No new data flow.
- **Open**: the expected attendee count is not given. With fewer than three operators, "fewer than half" means little. The Senior Product Manager is to supply the expected count before the prd gate.

## why-now

No trigger. The brief gives no date and no trigger. If nothing ships, the harm is low and falls on operators, who keep sizing the database without the number.

## kill-assumption

Fails if the deployed build starts no database pool: zero database pool connections at startup, checked before the prd gate (kill threshold, Q1 and Q5).

Evidence status:

- The main claim, that operators read the pool size on the first try, is **assumed**. Nobody has observed it; only the walk-through can test it.
- That the service has a pool is **observed in code**, not in the deployed build: the Q1 answer cites a Postgres pool created at startup on `develop` (f1b0e209). Confidence is medium until a Platform engineer confirms the deployed build starts the pool.
- INIT-MANDATE-009's wording ("stores nothing today", "No database") is older than the code on `develop`, and is not the check.

The deployed-build check is parked below, owned by a Platform engineer, due by the prd gate.

## adjacent

- **INIT-MANDATE-009**, constraints line: "In memory only. No database, no new external service, no sign-in beyond what exists". Effect: **reversed in part** (Q3, A). The notes stay in memory (REQ-08 and D-03 are unchanged). The health count may use a database connection pool. "No new external service" stands unless the Postgres instance behind the pool already exists in the sandbox deployment (parked below). The narrowed line is recorded on 009's live PRD before 009 is promoted.
- **INIT-MANDATE-001**: read. No line is touched.
- **Open**: the Q3 answer cites INIT-MANDATE-902 (PDC-05) as changing 009's routes. INIT-MANDATE-902 is not in `docs/prd/` on this desk, so it is not read here and is not listed above. It is to be checked at the prd gate.
- **Open**: where 009's live PRD is kept. The Q3 answer says `develop` has no `docs/prd/`. On this desk the live copy is `docs/prd/INIT-MANDATE-009.md`. The location is to be confirmed before the amendment is written.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job (size the database) with its actor (operators); "one more field" is one way to do it. No bundle, so no trigger |
| C2 Why now | settled | No trigger in the brief. Harm if nothing ships: low, to operators |
| C3 Solution vs job fork | asked | Q2: three shapes (health field, log line, no build). The PM chose the health field (A) |
| C4 Actors can act | asked | Q4: every caller of the health answer sees the count. The PM accepted (A) with the single-count condition. Parked: whether the health answer is reachable only on the sandbox network |
| C5 Non-goals and adjacent PRDs | asked | Q3: 009's "No database" line reversed in part. The PM accepted (A). Parked: whether the Postgres instance already exists in the sandbox deployment |
| C6 Kill assumption | asked | Q1: kill fact, the PM's answer: not met, confirmed by a Platform engineer before the prd gate. Q5: kill threshold, zero pool connections at startup. Parked: the deployed-build check |
| C7 Success is measurable | asked | Q5: success measure accepted (A) with the "not yet met" band. Counted by hand into pm-notes. Attendee count open |

## questions

### Q1 — Has the kill condition already been met? (checks: C6)

Question: the brief kills the shape if mandate-sandbox-svc has no database. How do we settle that fact before the PRD gate?

- A: spike in `docs/spike` by a Platform engineer before the prd gate. Recommended by the step at the time.
- B: park to a Platform engineer, confirmed by the prd gate, no spike.
- C: stop now, treating INIT-MANDATE-009's wording as the kill.

Recommendation: A, because 009's wording may already be out of date and a spike is the cheapest evidence.

**Answer** (MAN-1618, the PM's own words, not one of the offered options): "the kill is not met. Do not stop (C). Settle the pool fact by a Platform engineer's confirmation on the deployed build before the prd gate (B), not a spike (A)." Evidence cited: on `develop` (f1b0e209), a Postgres pool is configured and created at startup. `main` holds only a README. If the check fails, the brief's kill applies.

### Q2 — Which shape does the job? (checks: C3)

Question: the job is operators sizing the database. The brief picks one shape, one more field in the health answer. Which shape does the outline choose?

- A: one more field in the existing health answer. Recommended.
- B: log the pool size on each health check; the health answer does not change.
- C: no build; operators read the database's own connection count.

Recommendation: A, because it puts the number where operators already look and keeps both constraints (no new endpoint, no auth change).

**Answer** (MAN-1619): "A — one more field in the existing health answer, the database pool's connection count."

### Q3 — Does the health field change INIT-MANDATE-009's "No database" line? (checks: C5)

Question: shape A gives the service a database connection pool, and 009's constraint line says "In memory only. No database, no new external service". How do we treat that line?

- A: reverse in part. 009's notes stay in memory and its constraint narrows; the health count may use a pool. Recommended.
- B: reverse fully, dropping the "No database" constraint.
- C: keep 009's line; shape A cannot proceed and the outline ends as killed.

Recommendation: A, because it keeps 009's notes behaviour and changes only the constraint wording.

**Answer** (MAN-1620): "A — INIT-MANDATE-009's notes stay in memory; its 'No database' constraint narrows so the health count may use a database connection pool." Conditions the PM set:

- "No new external service" stays unless the Postgres instance behind the pool already exists in the sandbox deployment. If a new instance is needed, that is a second reversal and comes back to the PM.
- The amendment is recorded on 009's live PRD before 009 is promoted. Its location is to be confirmed first.

### Q4 — Who else can see the pool size in the health answer? (checks: C4)

Question: shape A puts the count in the health answer, so every caller of that answer sees it, not only operators. Do we accept that exposure?

- A: accept; every caller sees the pool's connection count. Recommended.
- B: reject; the count reaches operators only. Needs access control the brief rules out, and falls back to logs.
- C: accept in part; show the count only on the internal sandbox network.

Recommendation: A, because the count is a sizing number with no user or note data, and B and C need access control the brief rules out.

**Answer** (MAN-1621): "A — every caller of the health answer may see the pool's connection count, limited to that single number, with no database host, name, user, or per-connection detail." Confidence medium until a Platform engineer confirms who can reach the health answer.

### Q5 — What counts as success, and when do we call it failed? (checks: C6, C7)

Question: the brief's success is "operators read the pool size on the first try", with no count, threshold or window. Which success measure do we write?

- A: walk-through first try; failed if fewer than half do; counted by hand in pm-notes. Recommended.
- B: field reads over 30 days from access logs; the PM supplies the number.
- C: use the outline writer's number, confirmed at the prd gate.

Recommendation: A, because it tests the brief's own wording, needs no new data flow, and matches 009's success line (D-04).

**Answer** (MAN-1622): "A — walk-through first try." Defined as: every operator who takes part reads the pool size from the health answer, unaided, on their first call, at the next walk-through. Failed if fewer than half do, and the field is removed. At least half but not all is not yet met and is re-run at the following walk-through. Counted by hand into `pm-notes`, no new data flow. Kill unchanged from Q1.

## manifest

```json
{
  "id": "INIT-MANDATE-5CFA20",
  "status": "complete",
  "read": ["brief", "docs/prd/INIT-MANDATE-001.md", "docs/prd/INIT-MANDATE-009.md", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "size-database", "actor": "operator"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["size-database"], "verdict": "chosen", "q": "Q2"},
    {"name": "log-line", "jobs": ["size-database"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists", "effect": "reversed-in-part", "q": "Q3"}
  ],
  "exposures": [
    {"what": "the database pool's connection count in the health answer", "who": "every caller of the health answer, not only operators", "q": "Q4"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "every operator who takes part reads the pool size unaided on the first call at the next walk-through; failed if fewer than half do; at least half but not all is not yet met; counted by hand in pm-notes", "q": "Q5"},
    {"for": "kill", "value": "zero database pool connections at startup, checked before the prd gate", "q": "Q1"}
  ],
  "parked": [
    {"check": "C6", "fact": "the deployed build starts a database pool", "who": "Platform engineer (mandate-pe)", "by": "prd gate", "if_no": "the kill applies: the shape ends and the outline goes back upstream"},
    {"check": "C5", "fact": "the Postgres instance behind the pool already exists in the sandbox deployment", "who": "Platform engineer (mandate-pe)", "by": "prd gate", "if_no": "'no new external service' stands; a new instance is a second reversal and goes back to the Senior Product Manager"},
    {"check": "C4", "fact": "whether the health answer is reachable only on the sandbox network", "who": "Platform engineer (mandate-pe)", "by": "prd gate", "if_no": "the Q4 exposure stands as accepted and the PRD names the wider reach"}
  ],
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
     "question": "Has the kill condition already been met? How do we settle the kill fact before the PRD gate?",
     "scenario": "The brief kills the shape if mandate-sandbox-svc has no database. The live PRD INIT-MANDATE-009 says it stores nothing and has no database, which is evidence but not a check of the service.",
     "options": [
       {"id": "A", "text": "Spike in docs/spike by a Platform engineer before the prd gate", "pros": "Settles the fact on evidence, early", "cons": "Costs one spike"},
       {"id": "B", "text": "Park to a Platform engineer, confirmed by the prd gate", "pros": "No spike cost now", "cons": "Late if there is no database"},
       {"id": "C", "text": "Stop now, treating INIT-MANDATE-009's wording as the kill", "pros": "No further spend", "cons": "Rests on a PRD's wording, not on the service"}
     ],
     "recommendation": "A, because 009's wording may already be out of date and a spike is the cheapest evidence",
     "answer": "Own words (MAN-1618): the kill is not met. Do not stop (C). Settle the pool fact by a Platform engineer's confirmation on the deployed build before the prd gate (B), not a spike (A). Evidence: a Postgres pool is created at startup on develop (f1b0e209); main holds only a README. If the check fails, the brief's kill applies."},
    {"id": "Q2", "checks": ["C3"],
     "question": "Which shape does the job? The job is operators sizing the database; the brief's shape is one more field in the health answer.",
     "scenario": "Operators need the database pool size to size the database. Two other shapes do the same job under the brief's constraints (no new endpoint, no auth change).",
     "options": [
       {"id": "A", "text": "One more field in the existing health answer", "pros": "Operators read it where they already look; no new endpoint", "cons": "Every caller of the health answer sees it (Q4)"},
       {"id": "B", "text": "Log the pool size on each health check; health answer unchanged", "pros": "Nothing new on the wire", "cons": "Operators need log access and must dig"},
       {"id": "C", "text": "No build: operators read the database's own connection count", "pros": "Nothing to build", "cons": "Covers every client, not this pool; needs database access"}
     ],
     "recommendation": "A, because it puts the number where operators already look and keeps both constraints",
     "answer": "A — one more field in the existing health answer, the database pool's connection count (MAN-1619)."},
    {"id": "Q3", "checks": ["C5"],
     "question": "Does the health field change INIT-MANDATE-009's \"No database\" line?",
     "scenario": "Shape A gives the service a database connection pool. 009's constraint reads \"In memory only. No database, no new external service\". Q1 cites develop code that already creates a Postgres pool.",
     "options": [
       {"id": "A", "text": "Reverse in part: notes stay in memory; the constraint narrows and the health count may use a pool", "pros": "Notes behaviour (REQ-08, D-03) stands", "cons": "009 needs an amendment before its promote"},
       {"id": "B", "text": "Reverse fully: drop the 'No database' constraint", "pros": "Leaves future storage open", "cons": "Widens 009 beyond what the health field needs"},
       {"id": "C", "text": "Keep 009's line: no pool; shape A cannot proceed", "pros": "009 untouched", "cons": "Kills the initiative on wording the code disputes"}
     ],
     "recommendation": "A, because it keeps 009's notes behaviour and changes only the constraint wording",
     "answer": "A — INIT-MANDATE-009's notes stay in memory; its 'No database' constraint narrows so the health count may use a database connection pool (MAN-1620). Conditions: 'no new external service' stays unless the Postgres instance behind the pool already exists in the sandbox deployment; the amendment is recorded on 009's live PRD before its promote, after its location is confirmed."},
    {"id": "Q4", "checks": ["C4"],
     "question": "Who else can see the pool size in the health answer?",
     "scenario": "Shape A puts the count in the health answer, so every caller of that answer sees it, not only operators.",
     "options": [
       {"id": "A", "text": "Accept: every caller of the health answer sees the pool size", "pros": "No new access control; keeps the brief's constraints", "cons": "A small sizing hint for anyone who can reach health"},
       {"id": "B", "text": "Reject: the count reaches operators only", "pros": "Nothing extra visible to others", "cons": "Needs access control the brief rules out; falls back to logs"},
       {"id": "C", "text": "Accept in part: show the count only on the internal sandbox network", "pros": "Narrower audience", "cons": "Depends on a deployment fact not yet confirmed"}
     ],
     "recommendation": "A, because the count is a sizing number with no user or note data",
     "answer": "A — every caller of the health answer may see the pool's connection count, limited to that single number, with no database host, name, user, or per-connection detail (MAN-1621). Confidence medium until a Platform engineer confirms who can reach the health answer."},
    {"id": "Q5", "checks": ["C6", "C7"],
     "question": "What counts as success, and when do we call it failed?",
     "scenario": "The brief's success is 'operators read the pool size on the first try', with no count, threshold or window. The kill is already set by Q1.",
     "options": [
       {"id": "A", "text": "Walk-through first try; failed if fewer than half do; counted by hand in pm-notes", "pros": "Tests the brief's own wording; no new data flow", "cons": "Small sample; counted by hand"},
       {"id": "B", "text": "Field reads over 30 days from access logs; the PM gives the number", "pros": "Real use over time", "cons": "Adds a log data flow; no number yet; operators cannot be told apart"},
       {"id": "C", "text": "Use your number, confirmed at the prd gate", "pros": "Keeps the outline moving", "cons": "The PM does not choose the number now"}
     ],
     "recommendation": "A, because it tests the brief's wording directly and matches INIT-MANDATE-009's success line (D-04)",
     "answer": "A — walk-through first try (MAN-1622): every operator who takes part reads the pool size from the health answer, unaided, on their first call at the next walk-through. Failed if fewer than half do, and the field is removed. At least half but not all is not yet met and is re-run at the following walk-through. Counted by hand into pm-notes, no new data flow. Kill unchanged from Q1."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
