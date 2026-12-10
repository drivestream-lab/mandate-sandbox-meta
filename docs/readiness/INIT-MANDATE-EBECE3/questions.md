# Questions — INIT-MANDATE-EBECE3

## Q1 of 1 — What does the health answer show when the build carries no tag?

- question: When the running build carries no release tag, should the health answer leave the tag field out, show an explicit "unknown" value, or drop this shape and fall back to no-build?
- scenario: Candidate 1 (docs/prd/INIT-MANDATE-EBECE3/1.md) says two different things. Requirement REQ-03 (the build with no tag) keeps the shape and leaves the tag field to open question OPQ-01, whose proposed default is "field left out" and is marked non-blocking. Assumption ASM-01 (the running build carries its release tag) says that if it is false, "the shape falls back to no-build. Kills the shape." An operator reading a build with no tag gets a different answer under each reading, so the spec cannot guess this.
- example: When the running build carries no release tag, the health answer still answers with its prior fields, and the tag field reads "unknown". An operator can see that no tag is known.
- recommendation: B — B keeps the shape the outline chose and makes the no-tag case visible to the operator, so the kill test can count it. A hides the failure from the operator; C drops the shape on a build fact that mandate-sandbox-devs confirms separately (ASM-01).
- options:
  - A: Keep the shape; the tag field is left out when the build has no tag. Pros: One shape; the health answer keeps its fields. Cons: An operator cannot tell a build with no tag from an older build.
  - B: Keep the shape; the tag field reads "unknown" when the build has no tag. Pros: The operator sees that no tag is known; the first-try read fails visibly. Cons: A new value the spec must define; a caller receives a non-tag in the field.
  - C: Drop the shape: a build with no tag falls back to no-build (operators look the tag up in the release record). Pros: Matches ASM-01 as written; no half-working field. Cons: The job is not done for that build; operators leave the service (the outline's rejected shape C).
- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: B — keep the shape; the tag field reads "unknown" when the build has no tag. Recorded from the Senior Product Manager's answer on MAN-1321 (option B; their reasons are in that decision comment).
- round: 1
- applies-to: 1

## Q2 of 2 — Draft the rival, or promote candidate 1 without one?

- question: Candidate 1 is handover yes and it is the only candidate. Should we draft a rival shape to test before promotion, or promote candidate 1 without one?
- scenario: Candidate 1 (docs/prd/INIT-MANDATE-EBECE3/1.md) is handover yes, so the pin requires a red team before promotion. The red team names a rival: a separate read-only version answer carries the release tag and the health answer's reply stays unchanged. That removes the one open cost of candidate 1, a changed reply for existing callers, which the open question OPQ-02 (whether an existing caller rejects an extra field) leaves unresolved.
- example: Shape B (rival): a separate read-only version answer carries the release tag the service was built from; the health answer's reply is unchanged, so no existing caller sees a new field.
- recommendation: A — The only open risk to candidate 1 is whether existing callers reject the extra field (OPQ-02), and the rival removes that risk while keeping the job. The second-address cost is the outline's known trade-off.
- options:
  - A: Draft the rival: a separate read-only version answer; the health reply stays unchanged.. Pros: No existing caller's reply changes, so OPQ-02 goes away; the rival does the same job.. Cons: A second address for operators to learn, which the outline already rejected; a new route and a new interface to define..
  - B: Promote candidate 1 without a rival.. Pros: Handover yes with every material row PASS; operators keep the health answer they read; nothing built twice.. Cons: OPQ-02 stays untested against the rival; the reply change for existing callers is accepted without comparison..
- raiser: product-manager
- blocks: true
- kind: promote
- answer: B — promote candidate 1 without a rival. The rival is a new endpoint, which the MAN-1313 brief rules out ("no new endpoint"), and the outline already rejected that shape (PDC-01). Conditions: open question OPQ-02 (whether an existing caller rejects an extra field) closed before build, and the round-2 fold confirmed in the promoted file. (Senior Product Manager, MAN-1325)
- round: 2
- applies-to: 1
- changes_prd: false
