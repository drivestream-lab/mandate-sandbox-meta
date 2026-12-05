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
