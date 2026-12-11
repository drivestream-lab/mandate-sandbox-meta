# Questions — INIT-MANDATE-0DAAFD

No questions in round 1.

No questions in round 2.

No questions in round 3.

## Q1 of 1 — What does the pool field report?

- question: Should the health answer's pool field show the connections the pool holds at each ask (candidate 1, the brief's wording), or the pool's configured maximum read from the service's settings (candidate 2, the red team's rival)?
- scenario: Round 4 of run-readiness. Candidate 2 (the rival) does not do the brief's job by its own admission: it reports a ceiling, not the connections held. It removes the live read on each ask, but no data flow, exposure, store or repo, so its declared cost reduction is not yet established. Only the PM can decide whether a ceiling does the job the brief names. Until then candidate 2 cannot be handed over.
- example: The health answer shows the number of connections the service's database pool holds at the moment of the ask, as one whole number. No connection string, host or database name is shown.
- recommendation: B — The brief names the held count as the job, and the ceiling answers a different question (how large the pool may grow) that operators have not been shown to size by. B keeps the job as written; the live read's cost depends on ASM-01, which the tech lead confirms before the prd gate either way.
- options:
  - A: The configured maximum each instance's pool is set to open, read from settings (candidate 2). Pros: No live read on each ask; the figure does not change with load. Cons: Not the connections held now, the brief's own wording; operators may size by a number the untested assumption ASM-02 (operators size by the ceiling) does not support.
  - B: The connections the pool holds at each ask (candidate 1). Pros: Matches the brief's wording literally; the figure is what operators asked for. Cons: Needs a live read of the pool on each ask; depends on the assumption ASM-01 (the service has a database pool), which may not hold.
  - C: Both figures as two whole numbers in the health answer. Pros: Covers both sizing views; the rival's ceiling stays visible beside the held count. Cons: Breaks PDC-03 (one integer only) and needs a new exposure decision.
- raiser: product-manager
- blocks: true
- kind: shape
- answer: B — the connections the pool holds at each ask, as one whole number (candidate 1). The ceiling does not do the job the brief names, so the rival is not promoted. Decision comment 81107467-e9db-4501-bbbb-e86757061161 on MAN-1517.
- round: 4
- applies-to: 2
