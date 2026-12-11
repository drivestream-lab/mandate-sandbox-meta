# Questions — INIT-MANDATE-ACF6E7

## Q1 of 3 — Does the health route exist today?

- question: Candidate 1 adds a `service` field to the health answer that operators already read, and its requirement REQ-03 (the one that keeps the rest of the health answer unchanged) assumes the answer exists today. But `config/service-catalog-drivestream-lab.yaml` lists `mandate-sandbox-svc` as `status: planned`, while `docs/prd/INIT-MANDATE-009.md` says the service "has a health check" today. The files disagree, and the answer decides whether this work only adds a field or also builds the route (which breaks the "no new endpoint" constraint).
- scenario: the readiness judge cannot settle this from the files. If the route is not built, the candidate's constraints, REQ-03 and the success measure all describe a route that does not exist yet, so the spec would guess the current body.
- example: "The health route of mandate-sandbox-svc is live today; its answer body is `<current body>`, defined in `<path>`. Candidate 1 adds one `service` field and leaves the rest unchanged."
- recommendation: A — candidate 1 is written as an addition to an existing answer; if the route is not live, that premise fails and the scope must be re-cut before any other row can be settled.
- options:
  - A: The route is live today. Candidate 1 states the current health answer body in REQ-03 and cites where it is defined.. Pros: Keeps the scope as written: one field added to an existing answer.. Cons: Requires the current body to be written into the PRD..
  - B: The route is not built yet. The work includes the route, so the "no new endpoint" constraint is withdrawn and the scope is re-cut.. Pros: Matches the catalogue status.. Cons: Breaks the candidate's constraints and needs a new outline..
  - C: Mixed or other (your own words).. Pros: Covers a case the files do not show.. Cons: Needs a further round to settle..
- raiser: product-manager
- blocks: true
- kind: scope
- answer: C — the route is built on develop of mandate-sandbox-svc but not on main. Keep the scope as written: one service field added to the existing health answer, on both the simple and ?detailed=true answers. No new endpoint. REQ-03 must state both current bodies from develop. Confidence medium: deployment state of develop is unverified; mandate-sandbox-devs can confirm it. (Senior Product Manager, MAN-1347)
- round: 1
- applies-to: 1

## Q2 of 3 — How is the kill assumption confirmed?

- question: The kill assumption ASM-01 (operators read the service name on the first read of the health answer) is the kill: if it is false, the field is reverted and the shape dies (the success-and-kill decision PDC-03). Its evidence is "assumed", nobody has observed it, and its confirm-by is "product-manager, at release". The release is after the prd gate, so the kill assumption is not checked before anything is built on it.
- scenario: the readiness rule requires a kill assumption with no evidence to be confirmed at the prd gate or by a named spike, not at or after release. The candidate has neither, so the handover is no until one is chosen.
- example: "The kill assumption is confirmed before the prd gate by a spike at the next walk-through: the facilitator shows the health answer to each operator and records whether the service name is the first thing read; the result is written in the walk-through notes."
- recommendation: A — it is the only option that gives evidence before the build, and the walk-through the success measure already uses can carry it at low cost.
- options:
  - A: Name a spike before the prd gate: the walk-through facilitator shows the health answer to operators and records whether the name is read first (the requirement REQ-01, the answer body carries the field, and the requirement REQ-02, every caller sees it).. Pros: Gives evidence before the build; uses the walk-through that already exists.. Cons: Small sample; delays the gate until the walk-through..
  - B: Confirm the kill assumption at the prd gate by the product manager's judgement, with no spike; the PDC-03 kill test after release remains the only evidence.. Pros: No delay; matches the outline's default.. Cons: The core assumption is built on with no evidence; the kill only tests it after release..
  - C: Something else, in your own words.. Pros: Covers a case the options do not.. Cons: Needs a further round..
- raiser: product-manager
- blocks: false
- kind: success
- answer: A — name a spike before the prd gate at the next walk-through: the facilitator observes operators and records whether the service name is read first; falsified if fewer than half of the observed operators read the name first. (Senior Product Manager, MAN-1348)
- round: 1
- applies-to: 1

## Q3 of 3 — What does a result between 50% and 80% decide?

- question: Candidate 1 (`docs/prd/INIT-MANDATE-ACF6E7/1.md`) sets success under PDC-03 (success and kill) at 80% or more of counted operator reads naming the service on the first read within 30 days, and a kill below 50% at 30 days with revert. A result between 50% and 80% has no decision: the field could stay or be reverted, and the spec cannot tell which.
- scenario: At 30 days the walk-through count falls between 50% and 80%. Neither the success rule nor the kill rule applies, so release, keep or revert is undecided for that result.
- example: "At 30 days, if 50% to under 80% of counted operator reads name the service on the first read, the field stays and the result is recorded as below target in the walk-through notes. Only a result below 50% reverts the field (PDC-03)."
- recommendation: A — The 50% line is the failure line the owner set. Reverting a field that is harmless and that half-works would discard it without evidence that it harms anything, and the clear-failure kill stays in force.
- options:
  - A: Between 50% and 80%: keep the field and record the result as below target in the walk-through notes; revert only below 50%.. Pros: Keeps a working, harmless field; reverts only on clear failure.. Cons: The target is missed with no action; a middling result is never acted on..
  - B: Between 50% and 80%: revert the field; the kill rule covers every result below 80%.. Pros: Forces a decision; the shape must clear the target to stay.. Cons: Reverts on a middling result the owner may judge useful..
  - C: Between 50% and 80%: run a second 30-day window, then decide.. Pros: Gives the shape time to move; no quick revert.. Cons: The field stays live a further 30 days with the shape unproven; the decision is delayed..
- raiser: product-manager
- blocks: true
- kind: success
- answer: A — between 50% and 80%, keep the field and record the result as below target in the walk-through notes; revert only below 50% at 30 days (Senior Product Manager, MAN-1352).
- round: 2
- applies-to: 1

## Q4 of 4 — What counts as too few operator reads?

- question: Candidate 1 (docs/prd/INIT-MANDATE-ACF6E7/1.md, success measure and the product decision PDC-03 (success and kill)) says "If too few reads are counted, the result is 'not measured', not a kill", but gives no number for "too few". That number decides whether a low count reverts the field.
- scenario: at 30 days the facilitator's hand count of operator first-reads is low. Without a stated size, the 50% revert line could be applied to a sample too small to mean anything, or skipped when it should apply.
- example: "A result is measured only with at least 10 counted operator reads in the window. Fewer than 10 is 'not measured': the field is neither kept nor reverted on it, and the count is taken again at the next walk-through in the window."
- recommendation: A — a sandbox walk-through is small, so 20 may never be reached and would leave the below-50% kill idle; 10 is the smaller bar that still lets the kill act on a real sample.
- options:
  - A: Fewer than 10 counted operator reads in the window is "not measured": neither keep nor revert; the count is taken again at the next walk-through in the window.. Pros: A fixed bar the spec can test; a small sample cannot revert the field.. Cons: 10 is a judgement; a sandbox walk-through may still fall short..
  - B: Fewer than 20 counted operator reads is "not measured", same rule.. Pros: A larger sample before any decision.. Cons: Walk-throughs may never reach 20, so every result stays "not measured" and the 50% kill never runs..
  - C: Your own number or rule, in your own words.. Pros: You set the bar.. Cons: Needs a further round..
- raiser: product-manager
- blocks: true
- kind: success
- answer: A — fewer than 10 counted operator reads is "not measured": neither keep nor revert; the count is retaken at the next walk-through in the window (Senior Product Manager, MAN-1357)
- round: 3
- applies-to: 1
