# Questions — INIT-MANDATE-D31591

## Q1 of 2 — What the tag field shows when no tag is known

- question: What does an operator see in the health answer when no release tag is known? Requirement REQ-02 of candidate 1 does not state this: its observable result says "What it shows instead is OPQ-01 (open question: the tag field's value when no tag is known)", and that open question is marked non-blocking. A unit test for REQ-02 cannot assert a value until one is chosen.
- scenario: The running service cannot read a release tag (none known, empty, or unreadable). The health answer still reports the service as up (REQ-02). An operator reading an answer with no tag must be able to tell "unknown" from "old build", and the choice decides what they see.
- example: When the running service cannot read a release tag, the health answer still reports the service as up, and the tag field reads `unknown`. The field never shows a guessed or earlier tag. REQ-02 states this observable result.
- recommendation: A — A tells the operator the version is missing instead of letting an absent field pass for an old build, and it is the default OPQ-01 already records. B hides the gap; C changes what the field means.
- options:
  - A: The tag field is present and reads "unknown". It never shows a guessed or earlier tag.. Pros: The operator sees the field and learns the version is unknown; matches the default OPQ-01 already records. Cons: "unknown" appears in the answer every time the tag is missing.
  - B: The tag field is absent from the answer when no tag is known. Pros: The answer keeps its current shape when nothing is known. Cons: An absent field looks like an older build; operators cannot tell "no tag" from "old build".
  - C: The field shows the build's commit id instead of the release tag when no tag is known. Pros: The operator still gets an identifier for the build. Cons: The field holds a different kind of value in that case; operators must learn both.
- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — The tag field is present and reads "unknown" when no release tag is known, and never shows a guessed or earlier tag (Senior Product Manager, MAN-991).
- round: 1
- applies-to: 1

## Q2 of 2 — What threshold counts as success for operators reading the version?

- question: The success threshold of candidate 1 is "in every environment". It reads as an acceptance test: every environment must pass, with no count and no share. Readiness row R15 (success is measurable) fails acceptance tests, so the threshold needs a number.
- scenario: The walk facilitator counts operators who read the running version from the health answer on the first try, within the release window. Without a threshold the count cannot say whether the feature succeeded: one miss in one environment is the same as a total failure. The kill line of decision PDC-03 (two operator asks) is the only test today.
- example: Success: at least 9 in 10 counted operator reads of the running version succeed on the first try in each environment, within the release window. The walk facilitator counts them in pm-notes.
- recommendation: A — A gives a count and a threshold the walk facilitator can tally and keeps the every-environment scope; B measures only the absence of asks and does not show a first-try read.
- options:
  - A: A share: at least 9 in 10 counted operator reads succeed on the first try in each environment, within the release window. Pros: Measurable; tolerates one miss; keeps the every-environment scope. Cons: The 9-in-10 figure is a proposal; the owner must set the number.
  - B: No separate success threshold: success is no more than one operator ask about the running build in the release window, counted in pm-notes. Pros: Uses the kill count already agreed in decision PDC-03; no new number. Cons: Measures the absence of asks, not a successful first-try read.
  - C: Your own threshold: the share, the environments and the window. Pros: The numbers are yours. Cons: The candidate waits until you give them.
- raiser: product-manager
- blocks: true
- kind: success
- answer: A — at least 9 in 10 counted operator reads succeed on the first try in each environment, within the release window. Rider: an environment is judged only once it has at least 10 counted reads; fewer than 10 is not read as success and comes back to the owner (Senior Product Manager, MAN-992).
- round: 1
- applies-to: 1

## Q3 of 3 — Draft the rival, or promote without one?

- question: Candidate 1 is handover yes: R3 and R15 now pass after PDC-04 (the tag field when no tag is known) and PDC-05 (the success threshold) were folded in, and the lint is clean. V5 is a should-fix. The red team names one rival, so draft it as candidate 2 or promote candidate 1 without one?
- scenario: Candidate 1 is the only candidate and it is handover yes. Its every-caller exposure, PDC-02 (who may read the release tag), was decided without the fingerprint cost named: anyone who reaches the health answer, with no sign-in, learns the exact release tag.
- example: Promote candidate 1 without a rival; before the prd gate, PDC-02 and the nfr Security line name the fingerprint cost and record it as accepted.
- recommendation: A — The red team found a rival that removes a cost candidate 1 declares and never tests; promoting without it accepts that cost blind. The rival costs one drafting round.
- options:
  - A: Draft the rival (candidate 2): the tag appears only for callers on the operator network; every other caller gets the answer as today, status only. Pros: Tests the every-caller exposure (PDC-02) against a real alternative; removes the unauthenticated fingerprint risk. Cons: One more write-prd and readiness round; the operator network must be named, and no document names it.
  - B: Promote candidate 1 without a rival; the red team is recorded as skipped. Pros: Fastest path to the prd gate; every blocking row passes. Cons: PDC-02 stays untested against the fingerprint cost; V5 still needs fixing.
- raiser: product-manager
- blocks: true
- kind: red-team-skip
- answer: B — Promote candidate 1 without a rival; the red team is recorded as SKIP. Condition: before the prd gate, PDC-02 and the nfr Security line name the fingerprint cost (an unauthenticated caller learns the exact release tag) and record it as accepted. Reasons: the rival re-tests a shape rejected in outline Q2 option C; the operator network is undefined on the desk; the change is one field, cheap to roll back (Senior Product Manager, MAN-996).
- round: 2
- applies-to: 1
