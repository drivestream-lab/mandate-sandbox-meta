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
- answer: A — Count operator questions about the running build in the field over one release. The owner's ruling in MAN-1010 (decision A) sets the threshold at zero: zero operator questions about the running build after one release, the same test as the kill (MAN-1005). The "at most half the prior release's count" threshold from MAN-1008 is withdrawn. Recorded in pm-notes (Senior Product Manager, MAN-1010, decision comment).
- round: 1
- applies-to: 1
- changes_prd: true

## Q2 of 2 — Draft the rival, or promote without one?

- question: Candidate 1 of INIT-MANDATE-7C93A7 is the only candidate and is handover yes (no material FAIL, no Critical, lint clean). Should a rival shape be drafted before promotion?
- scenario: The red team names one rival for the same job. The operator reads the running build from the service's start-up log, and no field is added to the health answer. That removes two costs of candidate 1: every caller sees the version (the outside-caller exposure, product decision PDC-02), and the poller contract changes (contract CTR-01, with open question OPQ-02 on whether pollers handle the new field). The rival's assumption is untested (evidence none): operators can read the start-up log in each environment. Its weak point is that a log is a harder first-try read than the health answer. The outside-caller exposure was accepted in outline Q2 and has not been tested against a cheaper shape.
- example: "Red team: a rival that logs the release tag at start-up and adds no field to the health answer removes the every-caller exposure (product decision PDC-02) and the poller contract change (contract CTR-01). Its assumption, that operators can read the start-up log in each environment, is untested."
- recommendation: A — The candidate's main cost is that every caller sees the running version, and the outline accepted that without testing a shape that removes it. A rival costs one round; promoting without it leaves that choice unexamined.
- options:
  - A: Draft the rival as n=2, then choose between n=1 and n=2. Pros: Tests the accepted exposure against a shape that removes it; gives a real alternative. Cons: One more write-prd and readiness round; promotion waits.
  - B: Promote candidate 1 without a rival. Pros: No delay; success and kill are settled (MAN-1010); candidate is handover yes now. Cons: The exposure and poller cost are never tested against a cheaper shape.
- raiser: product-manager
- blocks: true
- kind: promote
- answer: B — Promote candidate 1 without a rival shape. The rival is outside the brief, which requires the version in the health answer; the shape was settled at outline C3 and Q1; the costs it removes were already accepted (product decision PDC-02) or are non-blocking (open question OPQ-02). Decision comment on MAN-1012 by the Senior Product Manager.
- round: 2
- applies-to: 1
- changes_prd: false
