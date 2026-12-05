# Questions — INIT-MANDATE-006

## Q1 of 4 — Is /items live today?

- question: Is the /items list live in the service today (as the brief says), or still planned (as the catalogue says)?
- scenario: The brief calls it the existing in-memory /items service, but config/service-catalog-drivestream-lab.yaml lists mandate-sandbox-svc as planned. REQ-04 ("as before this change") and CTR-01 ("the list's item shape") depend on the answer.
- example: The /items list is live today in mandate-sandbox-svc. This change adds a name search to it and does not change the list (REQ-04).
- recommendation: A — the brief describes the service as existing and the change is written as an addition to it, so the catalogue's planned status is the likelier stale line.
- options:
  - A: /items is live today; the catalogue status is stale. The PRD adds only the name search and leaves the list as it is. Pros: smallest scope, matches the brief. Cons: catalogue needs correcting; REQ-04 still has to name the live list's behaviour.
  - B: /items is planned; the list is built in this initiative and the PRD must define its response (items, shape, order). Pros: PRD covers everything built. Cons: scope grows beyond the brief's existing-service wording; the PM must define the list.
- raiser: product-manager
- blocks: true
- answer: A — the product-manager teammate chose A, agreeing with the recommendation. The scaffold config (repos.mandate-sandbox-svc, enabled: true) names "one in-memory /items resource" for this repo, and nothing in the brief asks for a new list, so B would make the PRD define a response shape the brief never asks for. Confidence medium; the catalogue status should be corrected.
- round: 1
- applies-to: 1

## Q2 of 4 — Who reads the count, and where is the reading recorded?

- question: Where does the reading of the aggregate search counts go, and who may read it?
- scenario: The success measure says the reading is recorded in pm-notes and the seams name the product manager as reader, but the declared data flow goes only to server-store with nobody reading through the API, and the actors list names no reader. A new data flow is a PM decision (data-flow, ask: always).
- example: Aggregate name-search counts are read from the running /items process by the operator and are recorded nowhere else. No data leaves the service.
- recommendation: A — under the brief's no-new-storage rule no extra flow is needed, and losing the reading at restart is already accepted in D-04. B only pays off if the PM needs the readings to outlive a restart.
- options:
  - A: The counts stay in the running service; the operator reads them from the process. Nothing is recorded in pm-notes. Pros: one declared flow, no person's notes, fits no-new-storage. Cons: reading is lost at restart unless copied; operator must be named as an actor.
  - B: The PM records the reading in pm-notes; the PRD declares the PM as an actor and pm-notes as a flow to a person, with retention and basis. Pros: reading survives restarts. Cons: a second data flow; the PRD must say who may see it and how long it is kept.
- raiser: product-manager
- blocks: true
- answer: A — the product-manager teammate chose A, agreeing with the recommendation. The brief rules out new storage and the outline's Q2 condition rules out added persistence, so B would add a second store and a person's notes flow for a sandbox item. The PRD must drop pm-notes from the success measure and seams, and name the operator as reader and actor in the data flow. The reading's loss at restart is already accepted in D-04; reopen only if A-03 shows restarts inside the window.
- round: 1
- applies-to: 1

## Q3 of 4 — What counts as the user finding the item?

- question: Which action counts as a sandbox user finding the item they want?
- scenario: The success measure counts name searches that return at least one matching item. That counts what the product returned, not whether the user found the item they wanted: a match is not proof of a find. The outcome the measure names is "finds an item by name in one search call", so the counted thing has to be an action the user takes (R15, success-is-output).
- example: A name search counts as a find when the same caller then reads one of the matched items. Success is finds out of all name searches, over the process lifetime.
- recommendation: A — it counts an action the user takes after the match without asking for a judgement, and it measures the find the success line names. B adds a step users may skip, which would lower the rate for reasons unrelated to the search.
- options:
  - A: A find is a name search that returns a match, followed by the same caller reading one of the matched items. Pros: counts a user action after the match, so the item read is evidence the match was wanted. Cons: a new read-one-item path is in scope; linking the two calls needs per-caller tracking, which must stay identity-free (D-08).
  - B: A find is the user confirming on the search response that the match is the item they wanted (yes or no). Pros: counts the user's own judgement directly. Cons: a new confirm step in the API; users can skip it, so the rate falls for reasons unrelated to the search; the kill threshold changes meaning.
- raiser: product-manager
- blocks: true
- answer: B — a find is the user confirming on the search response that the match is the item they wanted (yes or no). The product-manager teammate chose B, disagreeing with the recommendation. A needs a second call and per-caller linking across the two calls, which breaks the no-new-storage rule and D-08, and the search response already carries the matched items, so A would undercount users who never call the read path. B's cost is that users may skip the confirm and pull the rate down for reasons unrelated to the search. The PRD must state that bias, restate D-02, D-03 and A-02 on the confirm rate, and check A-02 at release before the kill is trusted. The confirm counts only as a yes on a search that returned a match, and the spec must make that check without keeping per-search state.
- round: 1
- applies-to: 1

## Q4 of 4 — Which success and kill thresholds apply?

- question: Which success and kill thresholds does INIT-MANDATE-006 use: the proposed 90% success and below 50% kill, the owner's own numbers, or no kill line?
- scenario: The candidate's 90% success line and 50% kill line (D-02, D-03) are write-prd proposals, not the owner's decision. Success is an owner decision (ask: always). At release the kill line decides whether the shape is kept or stopped, and the confirm rate may read low for reasons unrelated to the search (A-04).
- example: Success: 90% of name searches on /items end in a confirmed find over the process lifetime. The shape is killed if the rate is below 50% in the same window, once A-02 and A-04 are checked at release.
- recommendation: A — it is the only option that keeps the kill falsifiable, and the confirm-rate bias is already named and checked at release. C leaves the kill question unanswered; B changes only the numbers, not the structure.
- options:
  - A: Keep the proposed line: 90% of name searches end in a confirmed find; kill below 50% in the same window; A-02 and A-04 checked at release before the kill is trusted. Pros: falsifiable kill now; matches the outline's kill question; bias named and checked. Cons: both numbers are a proposal, not the owner's; a 50% kill on a confirm rate that under-counts (A-04) could stop a working shape.
  - B: The owner sets its own success and kill numbers, in its own words. Pros: the numbers are the owner's. Cons: the PRD is revised again; no numbers until the owner answers.
  - C: No kill line for this initiative; measure only, no kill decision at release. Pros: avoids a kill number built on a biased measure. Cons: the outline's kill question stays unanswered; A-01 and D-03 do nothing; the initiative cannot end on its measure.
- raiser: product-manager
- blocks: true
- answer: A — the product-manager teammate chose A, agreeing with the recommendation. A keeps the kill falsifiable now, which the outline asked for. The 90% and 50% lines are the numbers the outline already proposed, so the PRD keeps its structure. The confirm-rate bias (A-04) is named in the PRD, and the kill is not trusted until A-02 and A-04 are checked at release. Why not B: the numbers would have no source in the brief, outline or readiness record, so the PRD would be revised with no new information behind them. Why not C: without a kill line the initiative cannot end on its own measure; A-01 and D-03 would do nothing.
- round: 1
- applies-to: 1
