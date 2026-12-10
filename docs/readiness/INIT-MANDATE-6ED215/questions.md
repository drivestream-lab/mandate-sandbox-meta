# Questions — INIT-MANDATE-6ED215

## Q1 of 2 — Do wrong-method answers on existing paths name the method and path?

- question: Should a request with a method the service does not serve, on a path it does serve, get the new 404 answer that names the method and path, or keep its current error form?
- scenario: A tester sends, say, a PUT to a path the service serves only for GET. requirement REQ-01 (the 404 answer) says "a route that does not exist (any method, any path)", journey JRN-01 (the tester's path to a miss) step 2 says the service answers 404, but requirement REQ-02 (the other error answers) keeps every non-404 error unchanged. The spec cannot tell whether that tester gets a 404 with the method and path or today's error answer.
- example: Only the 404 answer changes. A request whose path exists but whose method does not keeps its current error answer; the PRD narrows journey JRN-01 step 2 to a route that does not exist.
- recommendation: A — The brief, the outline's out-of-scope list and REQ-02 all limit the change to 404 answers; B would change a second error answer the PM has not asked for.
- options:
  - A: Only the 404 answer changes; a wrong method on an existing path keeps its current error form. journey JRN-01 step 2 is narrowed to a route that does not exist.. Pros: Matches the brief, the outline's out-of-scope list and requirement REQ-02; no new behaviour on existing paths.. Cons: A tester who hits a wrong method still gets an answer that does not name the method..
  - B: A wrong method on an existing path also gets the new answer naming the method and path.. Pros: Testers get the method name in every mismatch case.. Cons: Changes an error answer the brief does not ask to change; widens scope beyond "404 only"..
- raiser: product-manager
- blocks: true
- kind: shape
- answer: A — Only the 404 answer changes; a wrong method on an existing path keeps its current error form. The brief (MAN-836), the outline's out-of-scope list and PRD requirement REQ-02 all limit the change to 404 answers. journey JRN-01 step 2 should be narrowed to a route that does not exist, so the PRD does not promise a 404 for a wrong method. (Senior Product Manager, MAN-844)
- round: 1
- applies-to: 1

## Q2 of 2 — What verdict does the walk-through give between half and every tester?

- question: The walk-through success threshold reads "every tester who takes part" for success and "failed if fewer than half do" for failure. Between those, at 50% to 99% of testers, the walk-through gives no verdict. Which rule should the PRD carry?
- scenario: The first walk-through after release has, say, 8 testers and 6 read the method and path in one try (75%). The PRD gives success only at every tester and failure only below half, so the facilitator cannot record a verdict. The spec cannot be checked against a result the PRD leaves open.
- example: A walk-through result of 6 of 8 testers reading the method and path in one try is recorded as the count; the verdict follows the rule the PRD states, with no reading left open between half and every tester.
- recommendation: B — A PRD success measure should give a verdict for every result the walk-through can produce; the cut-off itself is yours to name, and I have not chosen a number for you.
- options:
  - A: Keep the threshold as written. The 50–99% band gets no verdict: the facilitator records the count and the Senior Product Manager decides the verdict at read-out.. Pros: Records the real count without inventing a cut-off; no new number.. Cons: The walk-through alone never gives a verdict in that band; the decision moves to read-out..
  - B: Name one cut-off: success at or above a share you name, failed below it, and no band in between.. Pros: Every outcome reaches a verdict; the walk-through can pass or fail on its own.. Cons: The share is a number the brief does not give; a small group makes one tester's result large..
  - C: Your own rule, in your words.. Pros: Fits a view of the risk the brief does not state.. Cons: Nothing set yet..
- raiser: product-manager
- blocks: false
- kind: success
- answer: B — success is every tester who takes part reading the method and path in one try; any miss is failed; no band between (cut-off 100%). Replaces the "failed if fewer than half" line. (Senior Product Manager, MAN-845, decision comment 406a0458)
- round: 1
- applies-to: 1

## Q3 of 3 — Draft a rival, or promote candidate 1 without one?

- question: Candidate 1 ("Name the route in 404 answers") is handover yes: lint PASS, zero material FAILs, zero Critical, and no red team has run. Draft a rival (n=2) before promoting, or promote candidate 1 without one?
- scenario: The only cost the red team can name for candidate 1 is the exact-text break, ASM-03 (exact-text consumers). A rival must do the same job and remove a cost. The one rival that removes ASM-03 is the method and path in a response header with the body unchanged, which also drops the body-escaping rule REQ-04 (plain-text handling). It is outside the brief's error-text-only limit and may miss the walk-through threshold PDC-06 (walk-through verdict).
- example: Red team: rival = the method and path in a response header on the 404, body unchanged; removes ASM-03 and the body-escaping cost; open test: whether a tester sees the header in the walk-through.
- recommendation: A — the rival is the one shape that removes the exact-text cost while still answering the job; a skip leaves ASM-03 unexamined before release.
- options:
  - A: Draft the rival (n=2) before promoting. Pros: Tests whether the body change is needed; removes the exact-text cost if the rival holds. Cons: A second PRD round; the header rival is outside the brief and may fail PDC-06.
  - B: Promote candidate 1 without a rival; red team recorded as SKIP. Pros: No extra round; text-only and cheap to revert; ASM-03 handled by a check at spec. Cons: The exact-text cost is not weighed against a different shape.
- raiser: product-manager
- blocks: true
- kind: promote
- answer: B — Promote candidate 1 without a rival; red team recorded as SKIP. The rival is outside the brief's error-text-only limit and predicted to miss PDC-06 (walk-through verdict); ASM-03 (exact-text consumers) is handled by a devs check before release; rollback is cheap and PDC-03 (kill threshold) kills on one tester report. Conditions: devs confirm no exact-text match before release (any match returns to the PM); ASM-02 (current 404 envelope) stays a prd-gate check. (Senior Product Manager, MAN-850, decision comment d79a3387)
- round: 3
- applies-to: 1
- changes_prd: false
