# Questions — INIT-MANDATE-5CFA20

## Q1 of 2 — What the operator sees when the pool count cannot be read

- question: Question: when the pool cannot report its count, what does the health answer show, and what does an empty pool show?
- scenario: a caller asks for the health answer while the service's pool cannot report its count (requirement REQ-03, journey JRN-02). The harm this decides: an operator sizes the database from a wrong number. The brief is silent on this and the outline does not set it. Write-prd drafted it as PDC-06 (decision PDC-06: "not decided by the PM"), so the candidate cannot settle it alone.
- example: When the service's database pool cannot report its count, the health answer is still returned with every field it carried before, and the count reads unavailable: it carries no number, not even zero. A pool that holds no connections reads zero.
- recommendation: A — It is the only option where an operator cannot size the database from a false number and the health answer keeps working when the count is broken. B hides a broken pool behind a zero; C breaks a constraint the brief sets.
- options:
  - A: Keep the draft: an unreadable count is marked unavailable and carries no number, not even zero; a pool holding no connections reads zero; the rest of the health answer is still returned.. Pros: An operator never sizes from a false zero; an idle pool reads zero, which is a normal state; the health check keeps working.. Cons: When the pool is broken the operator sees a marker, not a number; the marker's exact form is left to the spec..
  - B: An unreadable count reads zero, the same as an empty pool.. Pros: One simple number; no marker to explain.. Cons: A broken pool looks like an idle one, so an operator can size the database from a false zero..
  - C: When the count cannot be read, the whole health answer fails.. Pros: An operator cannot miss the failure.. Cons: A broken count takes the rest of the health answer down with it, against the brief's no-regression limit and requirement REQ-04 (every existing field keeps its meaning)..
- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — keep the draft: an unreadable count is marked unavailable and carries no number, not even zero; a pool holding no connections reads zero; the rest of the health answer is still returned.
- round: 1
- applies-to: 1

## Q2 of 2 — How INIT-MANDATE-009's "No database" line is recorded

- question: The outline asked for INIT-MANDATE-009's "No database" constraint to be narrowed on its live PRD before 009 is promoted, but docs/prd/INIT-MANDATE-009.md already carries a promoted handoff. Which way should the narrowed line be recorded?
- scenario: candidate 1 reverses the 009 line "No database, no new external service, no sign-in beyond what exists" in part (decision PDC-02). The live 009 PRD still reads "No database" and is promoted, so the outline condition "before 009 is promoted" cannot hold. The prd gate reads 009 as the live constraint, so the two PRDs disagree until one of them is revised. Only the product manager can choose how that gap closes.
- example: INIT-MANDATE-009's constraint "No database, no new external service, no sign-in beyond what exists" is narrowed so that the sandbox service's health answer may use a database connection pool, with "no new external service" and "no sign-in beyond what exists" unchanged, recorded before this PRD is promoted.
- recommendation: A — It is the only option that makes the live PRDs agree at the prd gate without stopping the initiative. B leaves a contradiction the gate would have to accept; C restarts the round for a conflict this PRD already names.
- options:
  - A: Revise INIT-MANDATE-009's live PRD to narrow the line, and promote that revision before this PRD is promoted.. Pros: The live PRDs agree at the prd gate; the reversal is recorded where 009 is read.. Cons: 009 goes through a new round and promote; more work before this PRD can promote..
  - B: Leave 009's live line as written. This PRD names the reversal (decision PDC-02) and the prd gate accepts the conflict.. Pros: No change to 009; this PRD can promote sooner.. Cons: The live PRDs contradict each other: 009 says "No database" while this PRD adds a database pool..
  - C: Send the conflict back upstream to the outline, to settle 009's constraint before any PRD changes.. Pros: One place decides the constraint; the outline already holds the reversal question.. Cons: The round restarts from the outline; this initiative waits longest..
- raiser: product-manager
- blocks: true
- kind: adjacent-change
- answer: A — Revise INIT-MANDATE-009's live PRD to narrow the line, and promote that revision before this PRD is promoted. The narrowed line text and the ASM-04 condition are in the decision comment on MAN-1627.
- round: 1
- applies-to: 1
