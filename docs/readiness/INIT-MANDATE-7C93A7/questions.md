# Questions — INIT-MANDATE-7C93A7

## Q1 of 1 — Which success measure does the walk-through count?

- question: Candidate 1 of INIT-MANDATE-7C93A7 (docs/prd/INIT-MANDATE-7C93A7/1.md) counts operators who take part in a walk-through and read the version on the first try, every operator in every environment (success-measure, decision PDC-03, how success is counted). That is a staff check with a 100% threshold, which row R15 ("works in a staff check", "100%") fails as material. Choose the measure of success.
- scenario: after one release, the walk-through is the only count. It proves the field is readable when a staff member looks; it does not show that operators stop asking which build runs in the field. The kill line (decision PDC-04, what counts as "still asks") already counts field questions, so success and kill would measure different things.
- example: Success: in the release that carries the version field, operator questions about which build runs, recorded in the pm-notes, are fewer than in the release before it. Threshold: [number you set]. Kill: any operator question about the running build after one release (decision PDC-04).
- recommendation: A — The job is an operator who can tell which build runs without asking. A walk-through only shows the field reads on the day, so it cannot show the outcome the brief names. A pairs with the kill line instead of replacing it.
- options:
  - A: Count operator questions about the running build in the field over one release, against the release before; the PM names the number that passes. Pros: Measures the job outcome in the field, not a staff check; pairs with the kill line. Cons: Needs a baseline and someone to record operator questions; no telemetry.
  - B: Keep the walk-through first-try count as written and accept the staff-check risk on the record. Pros: Matches the outline answer (Q3) with no rewrite. Cons: R15 stays FAIL; the gate signs knowing the measure is a staff check.
  - C: Your own measure, in your own words. Pros: Fits a measure neither A nor B describes. Cons: You write it.
- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Count operator questions about the running build in the field over one release, against the release before; at most half the count of the prior release, recorded in pm-notes (Senior Product Manager, MAN-1008, decision comment).
- round: 1
- applies-to: 1
- changes_prd: true
