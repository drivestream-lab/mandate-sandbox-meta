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

## Q4 of 4 — Walk-through with no tester meeting a missing route

- question: If no tester meets a missing route in the sandbox walk-through, what is the call on INIT-MANDATE-902 candidate 1?
- scenario: Candidate 1 (docs/prd/INIT-MANDATE-902/1.md, § success-measure) sets three bands on both counts: success when every tester who meets a missing route does, revert when fewer than half do, and not yet a success when at least half but not every one does. With zero testers who meet a missing route, "every such tester does" holds vacuously, so the spec would call an untested walk-through a success and keep the change on no evidence. The PRD does not say what zero means. The window is the next walk-through, which the testers usually reach with a missing route, but a walk-through may produce none.
- example: If no tester meets a missing route in the walk-through, the count is zero on both counts. The call is not yet a success: the change stays, the notes record zero testers who met a missing route, and the Senior Product Manager decides from the notes whether to re-test at the next walk-through or revert.
- recommendation: A — It keeps the call tied to evidence: a zero walk-through is neither a success nor a revert, the change is small and reversible, and the notes already carry the count for the next decision.
- options:
  - A: Not yet a success: the change stays, the notes record zero testers who met a missing route, and the Senior Product Manager decides from the notes whether to re-test at the next walk-through or revert.. Pros: No success or revert without evidence; the change is not reverted on no data.. Cons: A change could stay untested for several walk-throughs if none produce a missing route..
  - B: Success: nothing failed, so the change stays.. Pros: No extra band; matches the literal reading of "every such tester".. Cons: Keeps the change with no evidence it lets a tester tell a typo from a missing feature..
  - C: Revert: no evidence the change works, so it is reverted.. Pros: Strict; no untested change ships.. Cons: Reverts a change no tester has judged against a bad result; rework before the next walk-through..
- raiser: product-manager
- blocks: true
- kind: success
- answer: A — not yet a success. A walk-through with zero testers who meet a missing route is not yet a success: the change stays, the notes record zero, and the Senior Product Manager decides from the notes whether to re-test or revert. Senior Product Manager, MAN-425.
- round: 2
- applies-to: 1
- changes_prd: true

## Q5 of 6 — Draft the rival, or promote without one?

- question: Should candidate 1 of INIT-MANDATE-902 (docs/prd/INIT-MANDATE-902/1.md) be promoted now without a red-team rival, or should a rival (candidate 2) be drafted first?
- scenario: Round 3 of run-readiness. Candidate 1 is handover yes: prd_lint is clean, delivery rows R1–R15, consistency checks V1–V6 and honesty check H1 are judged with zero material FAILs and zero Critical. Questions Q1–Q4 are answered and folded into the PRD (decisions PDC-03, PDC-05, PDC-04, PDC-06). It is the only candidate, so the red team runs before promotion. Red team, with the five tests: (1) Why: testers meet unknown routes and get `{"detail": "Not Found"}`; the harm is low and falls on testers. (2) Simplicity: the README route list (decision PDC-01, option C) is cheaper but does not say which request failed. (3) Tradeoff: every unknown-route 404 changes for every caller, and the body gains two public JSON fields (nfr Migration). (4) Assumption: "an echoed method and path lets a tester tell a typo from a missing feature"; Evidence: None. (5) Failure: easy to un-build; revert restores `{"detail": "Not Found"}`, though it becomes hard once a client parses the new fields. Rival (n+1): return the method and path in an `X-Unknown-Route` response header and leave the JSON body unchanged. It removes the two new JSON fields. It is the header shape decision PDC-01 already rejected. Two should-fix rows (consistency check V3 on requirement REQ-03 and nfr Reliability, "as they are today"; consistency check V5 on why-now, "the brief says") are wording fixes for write-prd and do not block handover.
- example: Red team (INIT-MANDATE-902): the rival is the response-header shape. It removes the two new JSON fields in the 404 body (nfr Migration). Its assumption, that testers read response headers in the walk-through, has Evidence: None. Revert is easy; it restores `{"detail": "Not Found"}`.
- recommendation: B — The rival re-opens decision PDC-01 for a small cost: nfr Migration says clients that read only `detail` are unaffected. The open assumption ASM-02 is decided by the walk-through, which a second PRD cannot shorten.
- options:
  - A: Draft the rival: write candidate 2 with the header shape and run readiness on both.. Pros: Tests a shape that removes the two new JSON fields every client sees; the walk-through would have two shapes to compare.. Cons: Reopens decision PDC-01, which the Senior Product Manager has already decided. One more write-prd and readiness round on a small, reversible job..
  - B: Promote candidate 1 without a rival (red-team skip).. Pros: Decision PDC-01 already weighed the header shape with reasons; the job is small and easy to revert; the open risk, assumption ASM-02, is tested in the walk-through, not by a second PRD.. Cons: The two new JSON fields reach every client without a comparison against the header shape..
- raiser: product-manager
- blocks: true
- kind: red-team-skip
- answer: B — Promote candidate 1 without a red-team rival. Condition before prd-pr-action: the PRD states the two new JSON fields as additive, keeps ASM-02 open with its walk-through owner named, and passes check.py write-prd. Senior Product Manager, MAN-428.
- round: 3
- applies-to: 1

## Q6 of 6 — Which candidate do you promote?

- question: Which candidate of INIT-MANDATE-902 do you promote to the prd gate, and why, in your own words: candidate 1, or neither (revise)?
- scenario: Round 3 of run-readiness. Candidate 1 is handover yes: prd_lint is clean, delivery rows R1–R15, consistency checks V1–V6 and honesty check H1 have zero material FAILs and zero Critical. The red-team skip is answered B (Q5), so no rival is drafted. Two should-fix wording rows stay open for write-prd: consistency check V3 (requirement REQ-03 and nfr Reliability, "as they are today") and consistency check V5 (why-now, "the brief says"). Assumption ASM-02 stays open until the walk-through.
- example: Promote candidate 1 (docs/prd/INIT-MANDATE-902/1.md): an unknown-route 404 names the method and path the caller sent, beside `detail`; the success bands and the zero-tester case are set by decisions PDC-03, PDC-04 and PDC-06.
- recommendation: A — Promotion without a rival matches your Q5 answer, and a revise now would re-run readiness for wording alone. Assumption ASM-02 is tested by the walk-through and cannot be settled by another revision.
- options:
  - A: Promote candidate 1 to the prd gate as it stands.. Pros: Blocking questions Q1–Q5 are all folded into the PRD and no row is a material FAIL; the job is small and easy to revert.. Cons: The two should-fix wording rows are fixed at write-prd, after promotion. The Q5 conditions (two new JSON fields stated as additive, ASM-02 owner named, check.py write-prd passes) must hold before prd-pr-action..
  - B: Neither: revise candidate 1 first to fix the should-fix rows and state the Q5 conditions, then run readiness again.. Pros: The PRD meets the Q5 conditions before the gate; no wording is carried forward.. Cons: Another write-prd and readiness round for wording that does not block handover..
- raiser: product-manager
- blocks: true
- kind: promote
- answer: A — promote candidate 1 (docs/prd/INIT-MANDATE-902/1.md) to the prd gate as it stands. Why: the job is small and cheap to undo (revert restores {"detail": "Not Found"}); the round-3 record hands over (Q5, MAN-428); the round-2 FAILs are folded into the PRD (zero-tester case in success-measure Threshold per PDC-06, answer-key condition in Counted); the two open should-fix rows change no requirement and are write-prd wording fixes; ASM-02 is the real risk and only the walk-through can settle it. The conditions attach to later calls, not to this decision: ASM-01 must be confirmed by the Platform engineer on the thread before prd-pr-action, and the Q5 conditions (two new JSON fields stated as additive, ASM-02 owner named, check.py write-prd passes) must hold before prd-pr-action. Senior Product Manager, MAN-429 (comment 06dd2dd6).
- round: 3
- applies-to: 1
- changes_prd: false

## Q7 of 8 — Unknown-route 404: keep the body shape, or change its scope and auth

- question: ASM-01 (the unknown-route assumption) came back **not confirmed** on MAN-432 (Tech Lead, mandate-sandbox-svc). Which way does INIT-MANDATE-902 go: A, B or C?
- scenario: MAN-432 read `drivestream-lab/mandate-sandbox-svc` `develop` at HEAD `f1b0e209a5471b95b9fda47f75a3007badf488ef`, read only, not run. (1) No code in the repo produces the unknown-route 404: `src/app.py` registers one handler, for `BaseAppException`; the 404 is the framework default `{"detail":"Not Found"}`. (2) A handler on `StarletteHTTPException` would also rewrite the other HTTP errors, including the wrong-method 405 that REQ-03 (other responses unchanged) keeps, unless the change is scoped. (3) `AuthMiddleware` (`src/common/auth/middleware.py`, `dispatch`) runs before routing and answers **401** for any path other than `/health` and `/internal` without a valid Bearer token. So an unauthenticated tester never sees the 404 that REQ-01 (the 404 names method and path) changes. The PRD cannot carry REQ-01 and REQ-03 as written. Confidence: medium.
- example: "An unknown route returns 404 with `detail` plus the method and path asked, for callers with a valid token. The change is scoped to unknown routes only; wrong-method and known-route 404s are unchanged. A request without a valid token to a route the service does not have still returns 401 (ASM-01, MAN-432). The walk-through testers use a valid token."
- recommendation: A — It keeps the shape you chose in PDC-01 and leaves authentication as the non-goals say. Its scope is the one MAN-432 checked, and the 401 case becomes a stated negative path, not a hidden gap.
- options:
  - A: Keep the error body. Change only unknown routes, scoped away from the 405 and from the known-route `NotFoundError`. Walk-through testers call with a valid token. The PRD states that an unauthenticated request to a missing route still returns 401.. Pros: Keeps the shape chosen in PDC-01 (the error body shape). Leaves authentication untouched, as the non-goals say. The scope is the one MAN-432 could check.. Cons: Testers without a token see 401, so the walk-through needs a token step. The scoped handler is new code the PRD must name..
  - B: Keep the error body, and move the echo ahead of authentication, so an unauthenticated missing route also names method and path.. Pros: Every tester sees the body, with or without a token.. Cons: Changes the auth ordering, which the non-goals exclude. It also makes existing and missing routes distinguishable to an unauthenticated caller (404 for missing, 401 for existing), where today every path gives 401..
  - C: Withdraw INIT-MANDATE-902. The default 404 stays and the walk-through runs without the change.. Pros: No code change and no auth question.. Cons: The job (a typo told from a missing feature, from the 404 alone) is not delivered, and ASM-02 (testers name and call the route from the 404 alone) is never tested..
- raiser: product-manager
- blocks: true
- kind: shape
- answer: A — keep the error body. Change only unknown routes, scoped away from the 405 and the known-route 404. Authentication stays as it is: a request without a valid token to a missing route still returns 401. Walk-through testers call with a valid token. Senior Product Manager, MAN-434.
- round: 4
- applies-to: 2
- changes_prd: true

## Q8 of 8 — Which candidate do you promote?

- question: Which candidate of INIT-MANDATE-902 do you promote to the prd gate: candidate 2 (`docs/prd/INIT-MANDATE-902/2.md`), or neither (revise)?
- scenario: Round 4 of run-readiness. Both candidates are now scored blind. Candidate 1 (`docs/prd/INIT-MANDATE-902/1.md`) is not handover yes. Its REQ-01 (the 404 names the method and path) gives the 404 body to any caller on any path, but its negative path for an unauthenticated caller is N/A ("authentication not touched"). The spec writer would have to guess whether such a caller gets the 404 or a 401: a material FAIL on R4 (unauthorized). The round-3 pass that let candidate 1 through did not catch this. The promote decision you gave on candidate 1 (Q6, MAN-429) rested on that pass. Candidate 2 states the case in REQ-04 (the 401 for a request without a valid token) and folds your Q7 answer, decision PDC-09 (the scope and authentication decision). It is handover yes: zero material FAILs, zero Critical. Its two should-fix rows change no requirement.
- example: Promote candidate 2 (docs/prd/INIT-MANDATE-902/2.md) to the prd gate. An unknown route returns a 404 that names the method and path for callers with a valid token, and for unknown routes on the paths that need no token. A caller without a valid token keeps the 401 (REQ-04, PDC-09). ASM-01 is confirmed by the Tech Lead at the spike; ASM-02 (testers name and call the route from the 404 alone) is confirmed at release.
- recommendation: A — A is the only option that carries the Q7 answer (PDC-09) and is handover yes, while B spends round 5, the last before the cap, to fix wording that write-prd fixes anyway. Candidate 1 is out because REQ-01 covers unauthenticated callers while its negative path is N/A, which is the R4 material FAIL.
- options:
  - A: Promote candidate 2 to the prd gate. Pros: Folds Q7 (PDC-09): scope to unknown routes, the 401 case stated (REQ-04); every blocking question answered; handover yes. Cons: ASM-01 (the scoped handler leaves the other responses unchanged) stays a kill assumption with no evidence until the Tech Lead's spike; the should-fix rows are fixed at write-prd, after promotion.
  - B: Neither: revise candidate 2 first, then run readiness again. Pros: The should-fix rows are fixed before the gate; no wording is carried forward. Cons: Another write-prd and readiness round, reaching round 5, the last before the loop's cap, for wording that does not block handover.
- raiser: product-manager
- blocks: true
- kind: promote
- answer: A — promote candidate 2 (docs/prd/INIT-MANDATE-902/2.md) to the prd gate. Why: candidate 2 is the only handover-yes candidate that carries the Q7 answer (PDC-09), candidate 1 fails R4 for unauthenticated callers, and candidate 2's two should-fix rows change no requirement. ASM-01 stays a kill assumption owned by the Tech Lead at the spike. Senior Product Manager, MAN-436 (comment 28fa594b), confirmed by the person (comment 1ec7d4e5, "go ahead with candidate 2"). Conditions on prd-pr-action: check.py write-prd passes with V3 and V5 fixed; ASM-02 stays open with owner Senior Product Manager, release; ASM-01 confirmed by the Tech Lead at the spike before any build.
- round: 4
- applies-to: 2
- changes_prd: false
