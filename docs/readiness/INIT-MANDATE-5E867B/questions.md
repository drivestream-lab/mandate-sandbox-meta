# Questions — INIT-MANDATE-5E867B

## Q1 of 3 — Does INIT-MANDATE-009's "In memory only" and "no new external service" still hold once the service has a database pool?

- question: Does INIT-MANDATE-009's "In memory only" and "no new external service" still hold once the service has a database pool? The candidate decides only the "No database" part of that line (adjacent-change decision PDC-03). It states that "In memory only" and the other constraints "stand as they are", yet its open question OPQ-02 asks whether "In memory only" still holds once a pool exists. A database connection pool is a database, so the constraint line cannot both stand and allow this shape.
- scenario: the spike for assumption ASM-01 finds a pool, and the build then breaks 009's constraints. Only the owner of INIT-MANDATE-009 can change them. The candidate cannot decide that alone.
- example: "INIT-MANDATE-009's constraint 'In memory only. No database, no new external service' conflicts with the health pool count. The shape is held until the 009 owner amends that line in INIT-MANDATE-009. Until then, no requirement here relies on the database."
- recommendation: B — B is the only option that does not change another initiative's constraint without its owner. The spike result can then arrive without a contradiction left in the PRD.
- options:
  - A: Amend the whole 009 line in this initiative: drop "No database" and "In memory only", and keep "no new external service" only if the database counts as existing and not new.. Pros: The candidate ships on its own timetable.. Cons: Changes a constraint another initiative owns, before its owner agrees (OPQ-02 says the owner should confirm first)..
  - B: Hold this shape until the INIT-MANDATE-009 owner amends its line in their own PRD, and this candidate names that dependency.. Pros: Respects the owner of 009's constraints. Nothing in 009 changes without its owner.. Cons: Delays the shape; the candidate must wait on another initiative..
  - C: Stop the initiative if the spike finds a pool, since the pool breaks 009's constraints.. Pros: Ends the question with no contradiction left in the record.. Cons: Gives up the job, which the brief asks for..
- raiser: product-manager
- blocks: true
- kind: adjacent-change
- answer: B — Senior Product Manager (MAN-1547): hold the shape until the INIT-MANDATE-009 owner amends its line in their own PRD; the spike runs now, and if it finds a pool the shape waits for that amendment. This supersedes the outline's earlier Q3 answer (A), which narrowed 009's line before its owner agreed. Option C conflicts with the brief's kill condition; option A changes 009 without its owner.
- round: 1
- applies-to: 1

## Q2 of 3 — Is "every operator reads the pool size on the first try in the next walk-through" a success measure, or an acceptance test?

- question: Is "every operator reads the pool size on the first try in the next walk-through" a success measure, or an acceptance test? The success decision PDC-06 counts operators who read the pool size on the first try in the next sandbox walk-through, and sets the threshold at every operator. Readiness row R15 fails this: a staff walk-through with a near-100% threshold is an acceptance test that checks the build, not an outcome for the operator. The measure needs an outcome that the operator produces in use.
- scenario: the candidate would otherwise go to the prd gate with a success measure that tests the release, not the job (sizing the database from the count). The fix needs your decision, because it changes what the sandbox counts as success.
- example: "Success: within the first sprint after release, at least one operator changes a database size from the health answer's pool count. Counted by hand in pm-notes by the facilitator. Not a walk-through test."
- recommendation: B — B measures what operators do with the count, which is the job. A walk-through only tests whether the screen is readable, and the rubric treats it as an acceptance test.
- options:
  - A: Keep the walk-through as the measure (PDC-06 stands); readiness records R15 as an accepted risk.. Pros: No change to the decided measure.. Cons: The measure tests the release, not the job; the gate would sign a measure readiness has rated an acceptance test..
  - B: Replace it with an outcome in use: the number of operators who change a database size from the pool count within the first sprint after release, counted by hand in `pm-notes`.. Pros: Measures the job, with a window and a destination; the count is an action of the operator.. Cons: Needs a live operator sizing event in the sprint, which the sandbox may not produce..
  - C: Leave the outcome measure open: the walk-through stays as an acceptance check in the spec, and the success measure is an open question with an owner and a date.. Pros: Makes no claim about the outcome until the owner decides.. Cons: The PRD has no success measure, so the gate has nothing to judge the job by..
- raiser: product-manager
- blocks: true
- kind: success
- answer: B — Senior Product Manager (MAN-1548): replace the walk-through with an outcome in use, operators who change a database size from the pool count in the first sprint after release, counted by hand in pm-notes. Zero operators in the first sprint is "not yet a success", decided from pm-notes.
- round: 1
- applies-to: 1

## Q3 of 3 — What does the count field measure: open connections, connections in use, or the pool's configured maximum?

- question: What does the count field measure: open connections, connections in use, or the pool's configured maximum? The count requirement REQ-01 defines the field as "the integer count of connections the service's database pool holds at that read". The word "holds" has three readings that give three different numbers: connections open right now (idle plus in use), connections checked out and in use, or the pool's configured maximum. The spec writer would have to guess which one an operator means when sizing the database. That is a user-visible outcome, so the question blocks the spec.
- scenario: the spec is written from REQ-01 and the operator reads the number to size the database. Each reading gives a different number, and only the owner of the shape can choose which one the field carries.
- example: "The health answer's pool field is the number of database connections open at the read, idle and in use together. A zero means no connection is open."
- recommendation: A — A is the load the database server sees, which is what an operator sizing the database needs. C would make REQ-05 (an empty pool reads 0) impossible to satisfy, and B hides the footprint.
- options:
  - A: Open connections: idle plus in use, at the read.. Pros: This is the load the database server actually sees, which is what sizing needs.. Cons: Idle connections can make the number look busy when the database is not..
  - B: Connections in use: checked out at the read.. Pros: Shows current demand on the pool, not idle capacity.. Cons: Reads zero when the service is quiet, so it does not show the database's footprint..
  - C: The pool's configured maximum.. Pros: Shows the ceiling the database must handle, which is the capacity a sizing decision needs.. Cons: Is a setting, not a count: it reads the same whether the pool is used or not, so REQ-05 (reads 0 for an empty pool) would never apply..
- raiser: product-manager
- blocks: true
- kind: shape
- answer: A — Senior Product Manager (MAN-1549): open connections at the read, idle plus in use. The field counts what the pool holds open, because that is the load the database server sees when an operator sizes it.
- round: 1
- applies-to: 1

## Q4 of 4 — How long do the callers of the health answer keep the pool count?

- question: Candidate 1 says the count goes to every caller of the health answer, and the service keeps no copy. It says each recipient keeps the count "under its own retention", but it never states how long any recipient keeps it. The data-flow entry PDC-05 (data-flow: where the count goes beyond the request) has no retention figure for the recipients, so readiness row R7b fails. Nobody has decided that figure yet.
- scenario: Monitors that poll the health answer, and operators' clients, receive the count on every poll. This service cannot enforce retention on their systems, so the PRD has to either accept that gap or write a bound that someone else must honour. The spec cannot state a retention figure on its own.
- example: "Recipients of the health answer keep the pool count under their own retention policy. This initiative does not set that retention and records it as an accepted gap. The count is not personal, and the service keeps no copy."
- recommendation: A — The count is not personal and the service cannot enforce retention on monitors. A states that gap plainly rather than writing a promise the service cannot keep. B adds an obligation nobody can verify, and C reopens the exposure you already decided.
- options:
  - A: Accept the gap. The PRD says the service keeps none, and that recipients' retention is outside this service and recorded as accepted (basis: not personal).. Pros: No new obligation on monitors or operators. Matches the not-personal basis already in the PRD.. Cons: The privacy row still shows an unknown retention for every recipient..
  - B: Set a bound in CTR-01 (contract: the health answer): recipients keep the count no longer than their own poll-log retention, stated in the contract.. Pros: Gives a stated retention without a new store in this service.. Cons: The service cannot enforce it on monitors. It is a promise by others that the PRD can only record..
  - C: Restrict the count to operators, so monitors never receive it. This reverses the all-callers exposure PDC-04 (exposure: who may see the count).. Pros: Removes the monitors' copy and their retention question.. Cons: Reopens an exposure decision you already made. It needs an access gate, which the brief rules out..
- raiser: product-manager
- blocks: false
- kind: data-flow
- answer: A — Senior Product Manager (MAN-1552): recipients of the health answer keep the pool count under their own retention. That retention sits outside this service and is recorded as an accepted gap, basis not-personal. The service keeps no copy. No retention figure is set for recipients. The PRD's PDC-05 entry and nfr Privacy row must name this accepted gap.
- round: 2
- applies-to: 1
- changes_prd: true

## Q5 of 5 — Draft the rival, or promote candidate 1 without one?

- question: Candidate 1 is the only candidate and is handover yes: lint passes, zero material FAILs, zero Critical. The red team names a rival that does the same job by a different shape. Draft the rival, or promote candidate 1 without one?
- scenario: Candidate 1 puts the pool count in every health answer, so monitors receive it too. A rival keeps the count out of the health answer. The decision on whether that cost is worth a second draft is the PM's.
- example: "Red team, skipped by the owner: the rival (operator-run count) was named and weighed; the owner chose to promote candidate 1 as written, accepting that every health caller receives the count."
- recommendation: A — The rival removes a cost the candidate carries (the all-caller exposure, decision PDC-04, and the unset recipient retention, decision PDC-10) while doing the same job. Promoting without weighing it would leave that cost unexamined in the record.
- options:
  - A: Draft the rival as candidate 2: an operator-run command reads the pool count outside the health answer.. Pros: Removes the all-caller exposure (exposure decision PDC-04) and the unset recipient retention (retention decision PDC-10).. Cons: A new command surface and operator access to the service host. Still needs the pool and the INIT-MANDATE-009 amendment..
  - B: Promote candidate 1 without a rival.. Pros: Keeps the decided shape; no second draft.. Cons: The health-answer exposure to monitors and the retention gap stay in the PRD..
- raiser: product-manager
- blocks: true
- kind: promote
- answer: B — Senior Product Manager (MAN-1557, decision comment 50f11e26): promote candidate 1 without a rival. The rival needs operator access to the service host, so it does not do the same job more cheaply. It keeps the same blocker (the ASM-01 spike and the INIT-MANDATE-009 amendment under decision PDC-07). It reintroduces an operator-only path already rejected under the exposure decision PDC-04 and the retention decision PDC-10 (option C). The every-caller exposure is weighed and accepted (REQ-03 and PDC-04); recipients' retention is the accepted gap (MAN-1552, PDC-10). Condition: V5 stands as should-fix (the decisions table Source column cites the outline and readiness papers) and must be cleared before write-prd passes. Confidence medium: reachability of the health answer is not checked; if it is unauthenticated or internet-facing, reopen toward a restriction.
- round: 4
- applies-to: 1
- changes_prd: false
