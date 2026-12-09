# Questions — INIT-MANDATE-902

## Q1 of 3 — What the walk-through counts

- question: Should the walk-through also count whether a tester calls a missing route a typo or a missing feature from the 404 alone, in addition to whether they name the method and path they sent (requirement REQ-01: the 404 body names the method and path the caller sent)?
- scenario: The walk-through counts testers who name the method and path they sent, from the 404 alone (product decision PDC-02, success measure, answered in the outline). A tester always knows what they typed, so that count tests whether the 404 echoes the request. It does not test the outcome the job names: telling a typo from a missing feature. The count can pass while a tester still cannot tell the two apart.
- example: The walk-through counts two things for every tester who meets a missing route. First, whether the tester names the method and the path they sent, from the 404 alone. Second, whether the tester calls the route a typo or a missing feature, from the 404 alone. The facilitator sets the true answer for each route before the walk-through. Success is every such tester on both counts. Fewer than half on either count, the change is reverted. At least half but not every tester on either count is not yet a success. The facilitator writes both counts in the walk-through notes.
- recommendation: C — It keeps the count you answered in MAN-413, which checks REQ-01, and adds the call the job names, so the walk-through tests the outcome as well as the echo. Neither count alone tests both.
- options:
  - A: Keep the count as answered in MAN-413: testers name the method and path they sent, from the 404 alone. Pros: Matches the outline answer; no new decision. Cons: Tests the echo (REQ-01), not whether a tester can tell a typo from a missing feature.
  - B: Count the typo-or-missing-feature call only: each tester says, from the 404 alone, whether the route is a typo or a missing feature. Pros: Measures the outcome the job names. Cons: Drops the naming check that REQ-01 rests on; the facilitator judges each call against a set answer per route.
  - C: Count both, with the same success, revert and not-yet-success bands on each. Pros: Tests the echo and the outcome. Cons: Two counts to run and write up; the facilitator's work doubles.
- raiser: product-manager
- blocks: true
- kind: success
- answer: C — count both the naming check and the typo-or-missing-feature call, with the same success, revert and not-yet-success bands on each. The naming count stays as a diagnostic: a tester who does not name the method and path did not read the 404. Condition: before the walk-through the facilitator fixes an answer key, typo or missing feature with one line of reason, for each route, and judges typo calls against it. Senior Product Manager, MAN-420.
- round: 1
- applies-to: 1

## Q2 of 3 — Does the 404 change reach INIT-MANDATE-009?

- question: Should the new 404 body also reach the routes of initiative INIT-MANDATE-009 (sandbox notes, same service) once they are built, and if so, is that declared as an adjacent change to it?
- scenario: The PRD's non-goals say INIT-MANDATE-009 will receive this 404 body once its routes are built, and its form line says the only adjacent line touching this service stands. Its manifest declares no adjacent line at all. The prose and the manifest disagree, and INIT-MANDATE-009 is the only other PRD on this service, so its owner has to decide whether its routes change.
- example: Once the routes of initiative INIT-MANDATE-009 (sandbox notes, same service) are built, an unknown route returns the same 404 body as this change: the method and path the caller sent, beside `detail`. That initiative's other lines are unchanged. This amends INIT-MANDATE-009 and is declared in the adjacent lines of this PRD.
- recommendation: A — One rule means one thing for a tester to learn. B gives two behaviours on one service, and the implementer must decide what counts as "now".
- options:
  - A: Accept the change to INIT-MANDATE-009: its routes return the named 404 once built, and the PRD declares it as an adjacent change. Pros: One 404 rule across the service; a tester gets the same answer on every route. Cons: Changes what a not-yet-built PRD will return; that PRD must be read for it.
  - B: Limit the change to routes the service has now; INIT-MANDATE-009 keeps the default 404 body until its own PRD decides. Pros: INIT-MANDATE-009 stands as written; no adjacent change to declare. Cons: Two 404 rules on one service; a tester still cannot tell a typo on a new route; the implementer must decide which routes count as "now".
  - C: Hold the candidate until the owner of INIT-MANDATE-009 has read this change. Pros: No decision taken without that PRD's read. Cons: The walk-through waits; INIT-MANDATE-009 may not be built for a long time.
- raiser: product-manager
- blocks: true
- kind: adjacent-change
- answer: A — accept the change to INIT-MANDATE-009: its routes, once built, return the same unknown-route 404 body, declared as an adjacent change in this PRD; no INIT-MANDATE-009 line changes. Conditions for the PRD author: declare the adjacent line in the manifest and the prose, and reconcile the form line that says the only adjacent line stands; a known route's 404 for an item it does not hold keeps its current body, and the implementation must not apply the new body to every 404. Senior Product Manager, MAN-421.
- round: 2
- applies-to: 1
- changes_prd: true

## Q3 of 3 — Which walk-through is the success window?

- question: Which walk-through does the success count cover, and must a minimum number of testers meet a missing route before the call is made?
- scenario: The success measure counts testers in "the next sandbox walk-through" (product decision PDC-02, success measure). That walk-through is not yet named by a date, and the PRD sets no minimum number of testers. With few testers, the bands carry one call: a single tester who names the method and path is a success, and one who does not is a revert.
- example: The success count covers the sandbox walk-through held on the date named in the release plan. A tester counts if they meet a missing route in that walk-through. The facilitator writes both counts in the walk-through notes, and the call follows the bands in this PRD.
- recommendation: A — The bands already hold every tester who meets a missing route to the same bar, and a new minimum would be a figure no walk-through has tested. The walk-through still needs a date, which can be set when it is scheduled.
- options:
  - A: Name the walk-through by its date once it is scheduled; no minimum: the bands apply to whatever testers meet a missing route in it. Pros: Adds no figure; the walk-through sets the count. Cons: With one or two testers, the call rests on one or two results.
  - B: Name the walk-through by its date; the call waits until a minimum number of testers, which you set, have met a missing route; below it, the count is recorded as not yet a success. Pros: The call rests on more than one tester. Cons: A new threshold no walk-through has tested yet; the number is yours to set now.
  - C: Keep "the next walk-through" as the window, with no minimum; the date is set when the release is planned. Pros: Nothing to set now. Cons: The window stays undefined at promotion; the facilitator must guess which session counts.
- raiser: product-manager
- blocks: true
- kind: success
- answer: A — name the sandbox walk-through by its date once it is scheduled, with no minimum number of testers; the bands apply to whatever testers meet a missing route in it. Conditions: the date goes into the release plan and the walk-through notes before the session, and the notes record how many testers met a missing route. Senior Product Manager, MAN-422.
- round: 1
- applies-to: 1
