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
