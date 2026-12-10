# Questions — INIT-MANDATE-3AA9A9

Round 1 asked no questions; every finding in its report was a write-prd edit needing no owner decision. Round 2 asked one (Q1, the red-team skip).

## Q1 of 1 — Draft the rival, or promote without one?

- question: Candidate 1 is the only candidate and is handover yes. The red team names a rival: the release tag goes into each environment's deploy record, and the health answer gets no field. Draft that rival as candidate 2, or promote candidate 1 without one?
- scenario: The rival does the same job and removes two costs of candidate 1: the exposure of the tag to anyone who can reach the health answer (product decision PDC-02 (who can see the version), and requirement REQ-04 (the read with no sign-in)) and the build-tag dependency (assumption ASM-01 (the build carries its tag into the running service)). It costs the operator a second place to look, and a deploy record shows what was deployed rather than what runs.
- example: Red team, alternative shape: the release tag is written to each environment's deploy record; the health answer gets no new field. Removes: the exposure to anyone who can reach the health answer (PDC-02) and the build-tag dependency (ASM-01).
- recommendation: A — Candidate 1's two weakest points are the ones the rival tests directly.
- options:
  - A: Draft the rival as candidate 2, then re-run readiness. Pros: Tests the exposure and the build-tag dependency against a shape that avoids both; two candidates to compare. Cons: One more write-prd and readiness round; reopens the shape decided in product decision PDC-01 (which shape carries the version).
  - B: Promote candidate 1 without a rival and record the red-team skip. Pros: Keeps the decided shape and exposure (PDC-01 A, PDC-02 A); no extra round. Cons: The exposure and build-tag dependency go untested against an alternative.
- raiser: product-manager
- blocks: true
- kind: promote
- answer: B — promote candidate 1 without a rival and record the red-team skip. The brief fixes the running version as one field in the health answer, which the rival drops, so it cannot meet the success measure. Recorded from MAN-1167 (Senior Product Manager, medium confidence).
- round: 2
- applies-to: 1
- changes_prd: false
