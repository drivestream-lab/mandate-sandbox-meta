# Questions — INIT-MANDATE-B6C71F

## Q1 of 2 — When the running build has no release tag, what does the health answer give?

- question: Candidate 1, `docs/prd/INIT-MANDATE-B6C71F/1.md`, decision PDC-05 (what the answer gives with no release tag), was made by write-prd without an owner's answer. Readiness must put it to you.
- scenario: an operator, or any caller who can reach the health answer, asks it of a build made without a release tag. The parked check ASM-01 (the running build carries its release tag) says the build should carry its tag, but the PRD must still say what the answer shows if it does not. This is a user-visible outcome, so the spec cannot guess it. Consumers that parse the answer depend on it too, per ASM-04 (no existing consumer breaks on one more value).
- example: When the running build carries no release tag, the health answer gives no release tag value. Every other value of the answer stays as REQ-04 (every existing value keeps its name and meaning) states, so the caller still learns that the service is up.
- recommendation: A — It never shows a wrong tag and keeps the up status without a new value shape. C is the fallback if you want consumers to see the field every time.
- options:
  - A: Leave the release tag out of the answer; every other value unchanged (the candidate's PDC-05). Pros: The operator is never shown a wrong tag; the up status is still shown. Cons: A caller cannot tell "no tag" from an older build that never had the field.
  - B: Refuse the whole answer. Pros: A clear failure; no wrong tag. Cons: Hides the up status the answer gives today; a health check that fails on a missing tag marks a running service as down.
  - C: Keep the tag field in every answer, with an explicit "no tag" value; every other value unchanged. Pros: Operators and consumers see the field every time; "no tag" is explicit. Cons: A new value to define and document for consumers (ASM-04).
- raiser: product-manager
- blocks: true
- kind: scope
- answer: A — Leave the release tag out of the answer; every other value unchanged (the candidate's PDC-05). Senior Product Manager, on MAN-2097: a wrong tag misleads the operator, B hides the up status, and C adds a value consumers must learn.
- round: 1
- applies-to: 1
- changes_prd: false

## Q2 of 2 — How is success checked in each environment before the release?

- question: Candidate 1, `docs/prd/INIT-MANDATE-B6C71F/1.md`, decision PDC-06 (how success is checked in each environment before release), was made by write-prd without an owner's answer. Readiness must put it to you.
- scenario: the success count PDC-03 (what counts as success and where it is counted) and the release check REQ-03 (the release tag in each environment is the tag the build was made from), JRN-02 (the Release & Ops Lead's release check), all depend on this. Without a named check, the Release & Ops Lead cannot confirm that each environment shows the tag of the build deployed there. The choice is a release process decision, not a visible product outcome, so it does not block the readiness round.
- example: Before the release, the Release & Ops Lead asks the health answer once in each listed environment and compares the release tag returned with the tag of the build deployed there. The result is recorded in the release notes.
- recommendation: A — It checks each listed environment's tag before release without a new pipeline job, and the Release & Ops Lead can run it by hand.
- options:
  - A: One health-answer request per listed environment, compared with the tag of the build deployed there, run by the Release & Ops Lead before release (the candidate's PDC-06). Pros: Every listed environment is checked; the check is a real request to the service. Cons: One manual step per environment per release.
  - B: A check written in the release notes only, with no per-environment request. Pros: No extra step. Cons: No environment's tag is checked; the first-read claim stays unverified.
  - C: An automated check per environment in the release pipeline. Pros: Repeatable; no manual step. Cons: A new pipeline job with an owner; not in the brief; needs engineering work.
- raiser: product-manager
- blocks: false
- kind: scope
- answer: A — One health-answer request per listed environment, compared with the tag of the build deployed there, run by the Release & Ops Lead before release (the candidate's PDC-06). Senior Product Manager, on MAN-2098: it checks every listed environment directly with no pipeline job; B leaves tags unverified and C needs engineering work outside the brief.
- round: 1
- applies-to: 1
- changes_prd: false
