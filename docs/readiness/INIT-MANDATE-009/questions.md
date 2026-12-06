# Questions — INIT-MANDATE-009

## Q1 of 3 — How is the kill assumption A-01 confirmed?

- question: How is A-01 (find-by-tag lets a tester find a note in one try) confirmed, given it is marked shape-killing, evidence assumed, confirm-by "PM, release"?
- scenario: The PRD is signed at the prd gate before anything is built; "release" is after the build, so the shape is bet on before it is tested.
- example: "A-01: a tester can find a note by its tag in one try. Evidence: assumed. kills_shape: false. If false, the notes feature is removed; nothing is left behind because nothing persists. Confirm by: PM, at the next walk-through."
- recommendation: A — the harm of being wrong is low and undoing it leaves nothing behind, so a spike (B) or a judgment call (C) costs more than the risk it removes.
- options:
  - A: A-01 is not shape-killing: if fewer than half succeed, the feature is simply removed (nothing persists, D-04); confirm-by stays at the walk-through. Pros: matches the low-stakes sandbox; no extra work. Cons: drops the "kills shape" claim.
  - B: Keep it as a kill assumption and name a spike: testers try find-by-tag on a paper list of notes before the build. Pros: evidence before building. Cons: extra effort for a practice service.
  - C: Keep it as a kill assumption and the PM confirms at the prd gate by judgment. Pros: meets the rule. Cons: confirms with no evidence.
- raiser: product-manager
- blocks: false
- answer: A — A-01 is not shape-killing: if fewer than half succeed, the feature is simply removed (nothing persists, D-04); confirm-by stays at the walk-through.
- round: 1
- applies-to: 1

## Q2 of 3 — Draft the rival, or promote without one?

- question: Candidate 1 is handover yes. Draft candidate 2 (notes private to the poster), or promote candidate 1 without a rival?
- scenario: One candidate is handover yes, so the skill asks before promotion whether to test it against a rival.
- example: "Red team skipped: the shared shape matches the brief, the harm of being wrong is low, and removing the feature leaves nothing behind."
- recommendation: A — D-02 already weighed private notes and rejected them for needing identity the brief rules out; the rival mostly re-opens that, and the harm of being wrong is low.
- options:
  - A: Skip the rival and promote candidate 1. Pros: fastest; low-stakes, nothing persists. Cons: shared visibility is never compared with a private shape.
  - B: Draft candidate 2 (private to the poster). Pros: tests the one exposure candidate 1 accepts. Cons: extra round; a private key goes beyond the brief's no-sign-in limit.
- raiser: product-manager
- blocks: false
- answer: A — Skip the rival and promote candidate 1.
- round: 2
- applies-to: 1

## Q3 of 3 — Which candidate do you promote?

- question: Which candidate do you promote?
- scenario: Candidate 1 is the only candidate, handover yes, and the rival was skipped (Q2). Promotion is the PM's decision.
- example: "Promote candidate 1: it does the job in the brief, every REQ is observable, and being wrong is cheap because nothing persists."
- recommendation: A — candidate 1 passes every row with a clean lint, A-01 is folded as D-06 with no blocking question open, and removing the feature leaves nothing behind.
- options:
  - A: Promote candidate 1. Pros: every row passes; Q1 folded (D-06); matches the brief. Cons: shared visibility never compared with a private shape.
  - B: Neither, revise. Pros: room to change shape. Cons: nothing blocks handover; costs a round.
- raiser: product-manager
- blocks: false
- answer: A — Promote candidate 1.
- round: 2
- applies-to: 1
