# Questions — INIT-MANDATE-003

## Q1 of 3 — Success measure: test run or user outcome

- question: Keep candidate 1's test-based success measure (the owner's Q2 answer, D-02), or count sandbox users' lookups in use?
- scenario: Candidate 1 says "every seeded item (100%) returned in one request" and "The count is a test run of that lookup." R15 says the counted thing must be an action of the sandbox user and an acceptance test ("100%") fails. Option B needs a usage counter, which D-03 excludes, so the bar cannot be met without reopening the brief's no-new-storage limit.
- example: Success: each PR test run returns every seeded item for a partial, case-insensitive name in one request. This proves the mechanism, not adoption; the owner accepts that gap (D-02).
- recommendation: A — the brief says no new storage, so B breaks the brief. The R15 finding is not waived by this answer; under A its override is a person's decision.
- options:
  - A: Keep the test-based measure from the Q2 answer; the R15 finding stands and goes to a person for override. Pros: checkable before the PRD gate; no new storage or data flow. Cons: fails R15 and H1 (counted_by); proves the mechanism, not adoption.
  - B: Count sandbox users' lookups in use with a usage counter; reopens D-03. Pros: measures the actor's outcome, so it meets R15. Cons: new storage and a new data flow the brief excludes; numbers unproven.
- raiser: product-manager
- blocks: true
- answer: A — keep the test-based measure. Product-manager teammate, relayed by the Delivery Coordinator: "A (agrees with the recommendation). Option A keeps success checkable in the PR test run before the PRD gate and adds no store or data flow, consistent with D-02 and D-03. I do not waive R15: under A the R15 finding stands and its override is a person's decision, to be taken through the readiness gate. Why not B: counting sandbox users' lookups in use needs a usage counter, which is new storage and a new data flow the brief excludes; its numbers are unproven and cannot be checked before the PRD gate."
- round: 1
- applies-to: 1

## Q2 of 3 — Search text in platform request logs

- question: Accept that platform request logs may record the name text and declare it as a data flow (A), or require that the name text stay out of platform logs (B)?
- scenario: Candidate 1 sends the name text in the list request and says platform request logs are not changed (OQ-02, open). It declares no data flow and no untrusted input, yet says the text "is not rendered, stored or forwarded". R7b requires an undeclared log flow to be declared with visibility and retention; R7a requires the text's handling if forwarded.
- example: The name text is sent in the list request and may be recorded by platform request logs, under the platform's retention. The search adds no log of its own and keeps no search term (D-03).
- recommendation: A — it keeps the work inside the brief's scope and the existing service; B changes platform logging the brief does not cover, so it belongs in its own initiative if wanted.
- options:
  - A: Declare the flow: platform logs may record the name text, with visibility and retention as the platform sets them. Pros: stays in the brief's scope, no platform change. Cons: text kept in logs with retention not yet known; privacy requirement open until confirmed.
  - B: Require exclusion: the name text must not appear in platform request logs (new REQ on platform logging). Pros: no search text kept anywhere; R7a and R7b met cleanly. Cons: changes a platform surface outside this service and the brief; cost unknown.
- raiser: product-manager
- blocks: true
- answer: A — declare the flow. Product-manager teammate, relayed by the Delivery Coordinator: "A (agrees with the recommendation). The brief keeps the work to the existing in-memory /items service with no new storage (brief; D-01, D-03), and the search text travels only in the list request the brief already scopes. Whether platform request logs record query text is an open platform fact (OQ-02) that this change does not alter. Option A declares that flow in the PRD instead of changing platform logging, which the brief does not cover. Confidence: medium. Before the PRD goes to readiness again, the revise must declare the flow in data_flows and untrusted_input and mark the privacy line open until the platform owner confirms visibility and retention. Why not B: B adds a new REQ on platform logging, a surface outside this service and outside the brief, at a cost nobody has estimated."
- round: 1
- applies-to: 1

## Q3 of 3 — Kill assumption A-02: confirm before the gate or at release

- question: Confirm kill assumption A-02 before the PRD gate with a named check (A), or keep "sandbox user, at release" as its confirm-by (B)?
- scenario: A-02, the brief's main claim (sandbox users cannot find an item without scrolling), is a kill assumption with evidence "assumed" and confirm-by "sandbox user, at release". R8 requires a kill assumption with evidence none to be confirmed by the prd gate or to name a spike; A-02's evidence is assumed, so this rule is applied to it by analogy. A-02 is the basis every REQ depends on, and a check at release lets the build proceed on an unchecked premise.
- example: A-02 is checked before the PRD gate by [named check, owner]. If sandbox users cannot be shown to need name search, the shape is killed.
- recommendation: A — the brief's whole basis is this claim; checking it after the build risks building for nothing, and R8 asks for a check before the gate.
- options:
  - A: Name a check before the PRD gate (spike or sandbox-user evidence, with an owner). Pros: a false premise stops the build before it ships. Cons: a check must be set up before the gate; cost unknown.
  - B: Keep "sandbox user, at release" as the confirm-by. Pros: no extra work now; matches the current scope. Cons: a false premise surfaces only after the build; R8 as read here fails, and only a person can override that.
- raiser: product-manager
- blocks: true
- answer: A — name a check before the gate. Product-manager teammate, relayed by the Delivery Coordinator: "A (agrees with the recommendation). A-02 is the brief's whole basis and every REQ depends on it. R8 requires a check before the PRD gate, and a named check now stops a false premise before the build. The revise must name the check and its owner (sandbox user evidence or a spike on the current list) and move A-02's confirm-by to the gate. Why not B: keeping confirm-by at release leaves R8 failing as read here, and only a person can override that. Checking before the gate avoids the override, and under B a false premise would surface only after the build."
- round: 1
- applies-to: 1
