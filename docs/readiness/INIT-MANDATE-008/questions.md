# Questions — INIT-MANDATE-008

## Q1 of 5 — Can the same name be added twice?

- question: When a tester adds an item whose name already exists, what happens?
- scenario: A tester repeats an add request, or two testers add "Blue mug". D-05 allows it, but its only reason is the brief's silence; what the tester sees in the list and in search changes with the answer.
- example: A tester adds 'Blue mug' twice. The service keeps two separate items with different ids; the list and a search for 'mug' show both, oldest first.
- recommendation: A — smallest behaviour, adds no rule beyond the brief, keeps retries harmless; B needs case and space rules for little gain in a sandbox; C hides data.
- options:
  - A: Allow duplicates, each its own item with its own id. Pros: repeated requests never fail; no new rule. Cons: list and search can show identical rows, told apart only by id and time.
  - B: Refuse a second item with the same name, with a message naming the name field. Pros: unique names, unambiguous search. Cons: a rule the brief did not ask for; retried adds fail; case and space rules needed.
  - C: Merge into the existing item. Pros: no duplicate rows. Cons: silently hides the second add; description handling unclear.
- raiser: product-manager
- blocks: true
- answer: A — Allow duplicates, each its own item with its own id.
- round: 1
- applies-to: 1

## Q2 of 5 — What does a search with blank text return?

- question: When a tester searches with blank text (nothing or only spaces), what is returned?
- scenario: A tester submits a search with no text. D-06 returns every item, but the brief only says "no match returns an empty list", so the blank case was a guess made for the PM.
- example: A tester searches with only spaces. The service returns all items, oldest first, exactly as the list does.
- recommendation: A — it follows from "name contains the text" and needs no extra error rule; B adds a refusal; C looks like no match when no text was sent.
- options:
  - A: Return every item, oldest first, same as the list. Pros: one predictable answer; no new rule. Cons: search and list overlap.
  - B: Refuse with a message that the search text is blank. Pros: catches a forgotten text; realistic error case. Cons: adds an error rule the brief did not ask for.
  - C: Return an empty list. Pros: no error path. Cons: looks like no match when no text was sent.
- raiser: product-manager
- blocks: false
- answer: A — Return every item, oldest first, same as the list.
- round: 1
- applies-to: 1

## Q3 of 5 — What does the success measure count?

- question: What should the success measure count, given it is now a pass or fail of the service's own test?
- scenario: The success measure reads "Counted by: the tester (the actor); pass or fail of that test". That is an acceptance test of the service, not an action of the tester (R15), and the manifest says `lands_in: pm-notes` while the prose says the service's test results (H1).
- example: Success: within 30 days of release, at least one tester or developer adds an item and finds it by part of its name; the PM records it in pm-notes. Kill: the build test fails, or search over 1,000 items takes 200 ms or more.
- recommendation: A — keeps the brief's test as the kill and gives an actor-counted success with no new data flow; B leaves a material FAIL; C adds a flow the brief excludes.
- options:
  - A: Success is an actor outcome within 30 days, recorded in pm-notes; the build test stays the kill. Pros: meets R15; no new data flow. Cons: recorded by hand; the numbers are the PM's.
  - B: Keep as is, as an accepted exception. Pros: no change. Cons: R15 stays FAIL; handover stays no.
  - C: Add a usage count from the service. Pros: objective count. Cons: new data flow and logging the brief ruled out.
- raiser: product-manager
- blocks: false
- answer: A — Success is an actor outcome within 30 days, recorded in pm-notes; the build test stays the kill.
- round: 1
- applies-to: 1

## Q4 of 5 — Draft the rival, or promote without one?

- question: Candidate 1 is the only candidate and is handover yes. Draft a rival (candidate 2), or promote without one?
- scenario: A lone ready candidate gets a red team before promotion. The rival would keep items per caller-chosen collection, removing the exposure that every item is visible to any other caller (D-02). Only the PM can skip it.
- example: Red team skipped by the PM: the sandbox store holds no personal data and its shared visibility is accepted (D-02, D-03). Candidate 1 goes forward to promotion.
- recommendation: A — the rival only hides items behind a caller-chosen name, which is not real privacy without sign-in, and adds a concept to a minimal sandbox; B adds scope for little gain.
- options:
  - A: Skip the rival; promote candidate 1. Pros: fastest; shared list matches the brief; nothing personal held. Cons: no comparison; shared-visibility cost unchallenged.
  - B: Draft candidate 2 (per-collection items). Pros: removes the shared-visibility exposure. Cons: adds a collection concept the brief did not ask for; not real access control without sign-in; larger for a sandbox.
- raiser: product-manager
- blocks: false
- answer: A — Skip the rival; promote candidate 1. Pros: fastest; shared list matches the brief; nothing personal held. Cons: no comparison; shared-visibility cost unchallenged.
- round: 2
- applies-to: 1

## Q5 of 5 — Which candidate do you promote?

- question: Candidate 1 is the only candidate, handover yes, red team skipped (Q4). Promote it, or revise?
- scenario: The facts require the promote question; promote is the PM's decision and `/write-prd` carries it out. Candidate 1 has zero material FAILs, zero Critical and a clean lint.
- example: Candidate 1 is promoted. It is the only shape scored, and the red team was skipped by the PM (Q4).
- recommendation: A — (1) candidate 1 is handover yes; (2) Q1, Q2 and Q3 are decisions D-05, D-06 and D-07 in it; (3) the red team was skipped through Q4. B leaves nothing to fix.
- options:
  - A: Promote candidate 1. Pros: all rows pass, answers folded in, no open question. Cons: only one shape scored; shared-visibility exposure accepted without a rival.
  - B: Neither, revise. Pros: allows more changes. Cons: nothing left to fix; delays handover.
- raiser: product-manager
- blocks: false
- answer: A — Promote candidate 1. Pros: all rows pass, answers folded in, no open question. Cons: only one shape scored; shared-visibility exposure accepted without a rival.
- round: 2
- applies-to: 1
