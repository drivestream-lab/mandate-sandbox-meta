---
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
supersedes: null
---

# INIT-MANDATE-5E867B — Show the database pool size in the health answer

## summary
- Job: operators size the sandbox database from the number of database connections the service's pool holds open. Today the service does not show that number.
- Shape chosen (PDC-09): one more integer field in the existing health answer, counting connections open at the read, idle and in use together.
- Exposure (PDC-04, PDC-10): every caller of the health answer, monitors included, receives the count and nothing more. The service keeps no copy. Recipients keep the count under their own retention; that retention is an accepted gap (PDC-10).
- Adjacent (PDC-07): INIT-MANDATE-009's live line "In memory only. No database, no new external service, no sign-in beyond what exists" is reversed in part. "In memory only" and "No database" are reversed by a database connection pool; "no new external service" is open, since a database server behind the pool may count as new; "no sign-in beyond what exists" stands, as this shape adds no sign-in. This PRD does not edit the line. The shape is held: it is not built until INIT-MANDATE-009's owner amends that line in their own PRD. If the spike finds a pool, the hold applies.
- Kill (PDC-01, ASM-01): the initiative stops if mandate-sandbox-svc has no database connection pool. Open until the spike.
- Red team (PDC-11): a rival was named (an operator-run count outside the health answer) and not drafted; the owner chose to promote candidate 1 as written (PDC-12).
- Success (PDC-08): within the first sprint after release, at least one operator changes a database size from the pool count. Zero is "not yet a success". Counted by hand in `pm-notes`.
- Supersedes: none. Open: ASM-01 (kill, spike), ASM-02 (operators look at health), OPQ-01.

## intent
Today operators have no number to size the database from, because the service does not show how many connections its pool holds open. After this, the health answer of mandate-sandbox-svc carries that count.

## job
Size the sandbox service's database from the number of connections its pool holds open.

Shapes considered:
- **Health field** (chosen, PDC-09): one more field in the existing health answer.
- **Separate endpoint** (not chosen): a read-only endpoint for pool statistics. It breaks the brief's no-new-endpoint limit.
- **No build** (not chosen): operators read connection counts from the database server. The service does not show the number, and operators may lack database access.

## why-now
No trigger. The brief gives no date and no deadline. If nothing ships, operators keep sizing the database without the pool number. The harm falls on operators only.

## success-measure
- **Actor:** operators.
- **Counted:** operators who change a database size from the pool count in the health answer.
- **Threshold:** at least one operator. Zero is "not yet a success" (PDC-08).
- **Window:** the first sprint after release.
- **Where the count lands:** `pm-notes`, counted by hand. The service needs no new data flow for the count.

## actors
- **Operator:** reads the pool count and sizes the database from it. The actor the job serves.
- **Caller of the health answer**, including monitors that poll it: receives the count with the health answer, without asking for it.
- **mandate-sandbox-svc:** reads its own connection pool. Calls no other system.

## capabilities
| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | Read the database pool connection count from the health answer | JRN-01 |
| CAP-02 | Carry the count in the health answer, with the other fields unchanged | JRN-01 |

## requirements
| ID | CAP | Condition | Result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | An operator or other caller requests the health answer | The answer carries one more field: the integer count of database connections the service's pool holds open at that read, idle and in use together | live |
| REQ-02 | CAP-02 | The health answer is produced | The count is the only new field. Every other field the health answer carries today keeps its name, value and meaning. The current fields are defined in the health answer of mandate-sandbox-svc, not in this PRD | inspection |
| REQ-03 | CAP-02 | The count field is produced | It carries the integer only: no host, user, connection string, pool name or per-connection detail | inspection |
| REQ-04 | CAP-01 | The pool count cannot be read | The field carries no number, and the rest of the health answer is still returned | live |
| REQ-05 | CAP-01 | The pool holds no connections open | The field reads 0 | live |

## journeys
| ID | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. Operator requests the health answer. 2. Operator reads the pool connection count. 3. Operator sizes the database from the count. | CAP-01, CAP-02 |

## negative-paths
| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-04 | Error or unavailable: the count cannot be read | No number in the field; the rest of the answer is returned | A wrong or stale number would size the database wrongly |
| REQ-05 | Empty: the pool holds no connections open | The field reads 0 | Zero is a count, not a missing value |
| n/a | Waiting | n/a: the count is held in the service; reading it has no waiting state of its own | No waiting state is invented |
| n/a | Repeat | n/a: each request reads the count again; nothing is kept between requests | The count is not state |
| n/a | Unauthorized | n/a: no access check is added or changed; the field reaches every caller (PDC-04) | Exposure is a decision, not a gate |
| n/a | Partial | n/a: the count is one value; a missing count is REQ-04 | Partial answers are REQ-04 |

## contracts
| ID | Provider | Consumer | Operation | Field meaning | Invariants | Errors |
|---|---|---|---|---|---|---|
| CTR-01 | mandate-sandbox-svc | Clients of the health answer: monitors that poll it, and any client an operator uses to read it | Read the health answer | Integer count of database connections the pool holds open at the read, idle and in use together | Non-negative integer; no other pool detail (REQ-03) | An unreadable count leaves the field absent (REQ-04) |

No other boundary is added.

## nfr
| Area | Requirement |
|---|---|
| Security | Specified. No new authentication. The count is a number, not a secret or an identity, and it reaches every caller of the health answer (PDC-04). |
| Reliability | Specified. An unreadable count never shows a number; the rest of the health answer still returns (REQ-04). |
| Performance | N/A: the count is a value the service already holds; no new wait is added. |
| Observability | N/A: this initiative adds no log, metric or alert. |
| Privacy | Specified. The count is not personal. The service stores no copy. Recipients keep it under their own retention, which this initiative does not set: an accepted gap, basis not-personal (PDC-10). |
| Migration | N/A: no stored data or schema change; the initiative reads an existing pool only. |
| Rollback | Specified. Removing the field returns the health answer to the fields it carries today. Nothing is stored, so nothing needs undoing. |
| Operations | N/A: no new job, dependency or runbook step beyond the service's own release. |

**Untrusted input:** none. The health request supplies no data that the answer renders, stores or forwards; the count is a value the service holds.

**Data flow:** the count is returned in each health answer to every caller (PDC-10). The service keeps no copy. Each recipient keeps the count under its own retention. No retention figure is set for recipients: an accepted gap, basis not-personal (PDC-10).

## constraints
- No new endpoint. The existing health answer keeps its route and method.
- No change to authentication, or to who may call the health answer.
- The field is an integer count only (REQ-03).
- No pool tuning, no change to pool size, and no write to the database.
- The initiative reads an existing pool only. Its build waits until INIT-MANDATE-009's owner amends its live line (PDC-07).

## non-goals
- **Separate read-only endpoint for pool statistics:** not built. It breaks the no-new-endpoint limit (PDC-09).
- **Count shown only in operator mode:** not built. Every caller receives the count (PDC-04).
- **Pool detail beyond the count** (host, user, DSN, pool name, per-connection detail): not shown (PDC-04).
- **Operator-run command that reads the pool count outside the health answer** (the rival named in the red-team): not drafted (PDC-11). It would need operator access to the service host, and it keeps the same blocker (ASM-01 and the PDC-07 amendment).
- **INIT-MANDATE-009, live line** "In memory only. No database, no new external service, no sign-in beyond what exists (brief, "Limits")." Effect: **reversed in part**, phrase by phrase:
  - "In memory only": reversed by a database connection pool, since the service would then hold connections to a database.
  - "No database": reversed by the same pool.
  - "no new external service": open. The shape adds no service of its own, but a database server behind the pool may count as new. This PRD does not decide it.
  - "no sign-in beyond what exists": stands. The shape adds no sign-in (constraints).

  This PRD does not edit the line. The shape is held until INIT-MANDATE-009's owner amends the line in their own PRD (PDC-07). If that owner keeps the line, this initiative cannot be built as written.
- **INIT-MANDATE-001** (browser suggestions): read only. No line is touched.

## assumptions
| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm-by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | mandate-sandbox-svc has a database connection pool the health answer can read | none: a checkable fact nobody has checked. The catalogue marks the service `planned`; the live INIT-MANDATE-009 says "No database"; the service's code is not in this workspace | REQ-01, REQ-04, REQ-05 | Kill: the initiative stops (PDC-01) | tech-lead, spike (before the prd gate); the spike is run by mandate-sandbox-devs | open |
| ASM-02 | Operators already read the health answer, so a field there is where they look | assumed: a belief about people, which only the first sprint after release can test | REQ-01 and the success measure | The first-sprint count stays at zero; the count needs another place to show | product-manager, release | open |
| ASM-03 | Operators can run a command on the host where the service runs, the access the rival path would need | none: a checkable fact nobody has checked | none: the rival is not drafted and no requirement depends on it | The rival path is unavailable; this PRD does not depend on it | product-manager, promote | overridden: the owner chose to promote candidate 1 without the rival (Q5, answer B, PDC-12), so nothing in this PRD relies on operator access to the host |

## decisions
This PRD records every answer to the outline and readiness questions. Each replaced row names the later decision that overrides it.

| ID | Kind | Decision | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | success | Kill check: does mandate-sandbox-svc have a database connection pool? | A: spike in `docs/spike/` before the prd gate; the shape stands only if the spike finds a pool. Not chosen: park to mandate-sandbox-devs; kill now. | A spike settles the fact on evidence before a PRD is signed | outline — "Does the service have a database to size?" (answer A) |
| PDC-02 | shape | Which shape does the job? | Replaced by PDC-09, which restates the chosen shape with the count's meaning. | Superseded by the later decision | outline — "Which shape does the job?" (answer A, replaced by PDC-09) |
| PDC-03 | adjacent-change | Does the "No database" line in INIT-MANDATE-009 change? | Replaced by PDC-07. The outline answer (A, amend the line to "no new database") is not taken: the line is 009's owner's to amend. | Superseded by PDC-07, which holds the shape until 009's owner amends | outline — "Does this change the No database line in INIT-MANDATE-009?" (answer A, replaced by PDC-07) |
| PDC-04 | exposure | Who may see the pool size in the health answer? | A: every caller of the health answer, integer count only. Not chosen: operator mode behind a flag; no field until an access decision exists. | The count is not a secret or an identity, and the brief rules out an auth change | outline — "Who may see the pool size in the health answer?" (answer A) |
| PDC-05 | data-flow | Where does the count go beyond the request? | Replaced by PDC-10. | Superseded by PDC-10, which states the recipients' retention gap | outline — "Who may see the pool size in the health answer?" (answer A, the data flow it implies; replaced by PDC-10) |
| PDC-06 | success | What counts as success, and when do we call it failed? | Replaced by PDC-08. The outline answer (every operator in the walk-through reads the field on the first try) is not taken: it tests the release, not the job. | Superseded by PDC-08, which measures an outcome in use | outline — "What counts as success, and when do we call it failed?" (answer A, replaced by PDC-08) |
| PDC-07 | adjacent-change | Do INIT-MANDATE-009's "In memory only" and "no new external service" still hold once the service has a database pool? | B: hold this shape until the INIT-MANDATE-009 owner amends its line in their own PRD. The spike runs now; if it finds a pool, the shape waits for that amendment. Not chosen: amend the whole 009 line here; stop the initiative if the spike finds a pool. | Respects 009's owner; nothing in 009 changes without them. Stopping on a pool would give up a job the brief asks for | readiness — "Do INIT-MANDATE-009's "In memory only" and "no new external service" still hold once the service has a database pool?" (answer B; replaces PDC-03) |
| PDC-08 | success | Is "every operator reads the pool size on the first try in the next walk-through" a success measure, or an acceptance test? | B: an outcome in use. Operators who change a database size from the pool count in the first sprint after release, counted by hand in `pm-notes`. Zero is "not yet a success". Not chosen: keep the walk-through; leave the measure open. | Measures the job, with a window and a destination. A walk-through only tests whether the screen is readable, so it checks the release, not the job | readiness — "Is "every operator reads the pool size on the first try in the next walk-through" a success measure, or an acceptance test?" (answer B; replaces PDC-06) |
| PDC-09 | shape | Which shape does the job, and what does the count field measure: open connections, connections in use, or the pool's configured maximum? | A: one more field in the existing health answer, counting open connections at the read, idle plus in use. Not chosen: a separate endpoint; no build; connections in use only; the configured maximum. | Operators already read health, and it keeps to the no-new-endpoint limit. The open-connection count is the load the database server sees, which is what an operator sizing the database needs | readiness — "What does the count field measure: open connections, connections in use, or the pool's configured maximum?" (answer A; replaces PDC-02) |
| PDC-10 | data-flow | Where does the count go beyond the request, and how long do its recipients keep it? | A: returned in each health answer to every caller; the service keeps no copy. Recipients keep the count under their own retention, which this initiative does not set: recorded as an accepted gap, basis not-personal. Not chosen: a retention bound in the health answer's contract, which the service cannot enforce; restricting the count to operators. | The count is not personal, and the service cannot enforce retention on monitors. A stated gap is more honest than a promise the PRD cannot check | readiness — "How long do the callers of the health answer keep the pool count?" (answer A; replaces PDC-05) |
| PDC-11 | red-team-skip | Draft the rival, or promote candidate 1 without one? | Red team: the rival was named and not drafted. The rival is an operator-run command that reads the pool count outside the health answer. Owner's answer B: promote candidate 1 without a rival. Not chosen: draft the rival as a second candidate. | The rival needs operator access to the service host, so it does not do the same job more cheaply. It keeps the same blocker (ASM-01 spike and the PDC-07 amendment). It reintroduces an operator-only path already rejected (PDC-04, PDC-10 option C) | promote — "Draft the rival, or promote candidate 1 without one?" (answer B) |
| PDC-12 | promote | Promote candidate 1 as the live PRD? | B: promote candidate 1 as written, accepting that every health caller receives the count. The every-caller exposure is weighed and accepted (PDC-04); recipients' retention is the accepted gap (PDC-10). | See `promote` below: the owner's reason and condition, copied unchanged. The owner's confidence is medium: reachability of the health answer is not checked. If it is unauthenticated or internet-facing, PDC-04 reopens toward a restriction | promote — "Draft the rival, or promote candidate 1 without one?" (answer B) |

### Challenge (C1–C7)
| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | One job: size the database from the pool number. The brief's field is one way to do it (§ job). |
| C2 | settled | No trigger; harm is low and falls on operators only (§ why-now). |
| C3 | asked (PDC-09; replaces PDC-02) | Three shapes: health field (chosen), separate endpoint, no build. |
| C4 | asked (PDC-04) | The count goes to every caller of the health answer, integer only. |
| C5 | asked (PDC-07; replaces PDC-03) | INIT-MANDATE-009's live line conflicts with the shape: "In memory only" and "No database" are reversed by a pool, "no new external service" is open, and "no sign-in beyond what exists" stands. The shape is held until its owner amends the line. |
| C6 | asked (PDC-01) | Kill: no database connection pool in mandate-sandbox-svc; spike before the prd gate. |
| C7 | asked (PDC-08; replaces PDC-06) | Operators changing a database size in the first sprint after release; zero is not yet a success. |

## seams
| Actor | Repo | Owns |
|---|---|---|
| mandate-sandbox-devs | drivestream-lab/mandate-sandbox-svc | The health answer and the pool read. Runs the spike and reports into `docs/spike/` in the meta repo (ASM-01). |
| INIT-MANDATE-009 owner | drivestream-lab/mandate-sandbox-meta | The live line in INIT-MANDATE-009 ("In memory only. No database, no new external service, no sign-in beyond what exists"). Amends it in their own PRD before this shape is built (PDC-07). |
| product-manager | drivestream-lab/mandate-sandbox-meta | This PRD, and the operator-facing success measure (PDC-08). |
| Operators | none | Reading the count. They own no code. |

## open-questions
| ID | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|
| OPQ-01 | How does an operator learn that the count could not be read (REQ-04): an absent field, or a marked field? | PM | no | spec | Absent field; no marker |

## promote
Copied from the readiness report's `promote_decision` and `recommend.n`, unchanged.

- **q:** Q5
- **chosen_n:** 1
- **readiness_recommended:** 1
- **why (the PM's words):** B — promote candidate 1 without a rival. The rival needs operator access to the service host, does not do the same job more cheaply, keeps the same blocker (ASM-01 spike and the PDC-07 amendment), and reintroduces an operator-only path already rejected (PDC-04, PDC-10 option C). Condition: V5 must be cleared before write-prd passes.
- **answers:** none recorded.

## manifest

```json
{
  "id": "INIT-MANDATE-5E867B",
  "candidate": null,
  "supersedes": null,
  "read": [
    "brief",
    "docs/outline/INIT-MANDATE-5E867B.md",
    "docs/prd/INIT-MANDATE-5E867B/1.md",
    "docs/readiness/INIT-MANDATE-5E867B/report.md",
    "docs/readiness/INIT-MANDATE-5E867B/questions.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/write-prd/SKILL.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "outline_questions": ["Q1", "Q2", "Q3", "Q4", "Q5"],
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["JRN-01"]},
      {"id": "CAP-02", "journeys": ["JRN-01"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-02", "cap": "CAP-02", "evidence": "inspection", "journeys": ["JRN-01"]},
      {"id": "REQ-03", "cap": "CAP-02", "evidence": "inspection", "journeys": ["JRN-01"]},
      {"id": "REQ-04", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-05", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]}
    ],
    "journeys": ["JRN-01"],
    "contracts": [
      {"id": "CTR-01", "provider": "mandate-sandbox-svc", "consumer": "clients of the health answer (monitors, and operators' clients)"}
    ],
    "open_questions": [
      {"id": "OPQ-01", "owner": "PM", "blocking": false, "required_by": "spec", "default": "absent field; no marker"}
    ]
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-04",
      "empty": "REQ-05",
      "unavailable": "REQ-04",
      "waiting": "n/a: the count is held in the service; reading it has no waiting state of its own",
      "repeat": "n/a: each request reads the count again; nothing is kept between requests",
      "unauthorized": "n/a: no access check is added or changed; the field reaches every caller (PDC-04)",
      "partial": "n/a: the count is one value; a missing count is REQ-04"
    },
    "CAP-02": {
      "error": "n/a: an unreadable count is REQ-04 under CAP-01",
      "empty": "n/a: an empty pool is REQ-05 under CAP-01",
      "unavailable": "n/a: an unavailable count is REQ-04 under CAP-01",
      "waiting": "n/a: no waiting state is added to the other fields",
      "repeat": "n/a: no state is added to the other fields",
      "unauthorized": "n/a: no access check is added or changed",
      "partial": "n/a: the other fields are unchanged (REQ-02)"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "operators who change a database size from the pool count in the health answer",
    "threshold": "at least one operator; zero is not yet a success",
    "window": "the first sprint after release",
    "lands_in": "pm-notes"
  },
  "data_flows": [
    {"data": "integer count of database connections the pool holds open", "from": "mandate-sandbox-svc", "to": "message", "who_can_see": "every caller of the health answer, monitors and operators' clients", "retention": "the service keeps none; recipients keep it under their own retention, not set by this initiative (accepted gap)", "basis": "not-personal", "decision": "PDC-10"}
  ],
  "untrusted_input": [],
  "nfr": {"areas": {
    "security": "specified",
    "reliability": "specified",
    "performance": "n/a",
    "observability": "n/a",
    "privacy": "specified",
    "migration": "n/a",
    "rollback": "specified",
    "operations": "n/a"
  }},
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "In memory only. No database, no new external service, no sign-in beyond what exists (brief, \"Limits\").", "effect": "reversed-in-part", "decision": "PDC-07"}
  ],
  "exposures": [
    {"what": "integer count of database connections in the health answer", "who": "every caller of the health answer, including monitors", "decision": "PDC-04"}
  ],
  "assumptions": [
    {"id": "ASM-01", "evidence": "none", "kills_shape": true, "confirm_by": {"who": "tech-lead", "stage": "spike"}, "status": "open"},
    {"id": "ASM-02", "evidence": "assumed", "kills_shape": false, "confirm_by": {"who": "product-manager", "stage": "release"}, "status": "open"},
    {"id": "ASM-03", "evidence": "none", "kills_shape": false, "confirm_by": {"who": "product-manager", "stage": "promote"}, "status": "overridden", "status_note": "The owner chose to promote candidate 1 without the rival (Q5, answer B, PDC-12); nothing in this PRD relies on operator access to the host."}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "success", "source_stage": "outline", "q": "Q1"},
    {"id": "PDC-02", "kind": "shape", "source_stage": "outline", "q": "Q2", "replaced_by": "PDC-09"},
    {"id": "PDC-03", "kind": "adjacent-change", "source_stage": "outline", "q": "Q3", "replaced_by": "PDC-07"},
    {"id": "PDC-04", "kind": "exposure", "source_stage": "outline", "q": "Q4"},
    {"id": "PDC-05", "kind": "data-flow", "source_stage": "outline", "q": "Q4", "replaced_by": "PDC-10"},
    {"id": "PDC-06", "kind": "success", "source_stage": "outline", "q": "Q5", "replaced_by": "PDC-08"},
    {"id": "PDC-07", "kind": "adjacent-change", "source_stage": "readiness", "q": "Q1"},
    {"id": "PDC-08", "kind": "success", "source_stage": "readiness", "q": "Q2"},
    {"id": "PDC-09", "kind": "shape", "source_stage": "readiness", "q": "Q3"},
    {"id": "PDC-10", "kind": "data-flow", "source_stage": "readiness", "q": "Q4"},
    {"id": "PDC-11", "kind": "red-team-skip", "source_stage": "promote", "q": "Q5"},
    {"id": "PDC-12", "kind": "promote", "source_stage": "promote", "q": "Q5"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "asked", "C5": "asked", "C6": "asked", "C7": "asked"},
  "promote": {
    "q": "Q5",
    "chosen_n": 1,
    "readiness_recommended": 1,
    "why": "B — promote candidate 1 without a rival. The rival needs operator access to the service host, does not do the same job more cheaply, keeps the same blocker (ASM-01 spike and the PDC-07 amendment), and reintroduces an operator-only path already rejected (PDC-04, PDC-10 option C). Condition: V5 must be cleared before write-prd passes.",
    "answers": []
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "promoted",
    "next": "prd-pr-action",
    "forge": {
      "title": "prd: INIT-MANDATE-5E867B",
      "body-from": "docs/prd/INIT-MANDATE-5E867B.md",
      "includable": ["docs/prd/INIT-MANDATE-5E867B.md", "docs/readiness/INIT-MANDATE-5E867B/report.md", "docs/readiness/INIT-MANDATE-5E867B/questions.md"]
    }
  }
}
```
