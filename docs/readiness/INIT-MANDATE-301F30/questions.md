# Questions — INIT-MANDATE-301F30

## Q1 of 1 — How is the operator's first-try read counted for success?

- question: Candidate 1 (`docs/prd/INIT-MANDATE-301F30/1.md`, section success-measure) names the operator's first-try read as the outcome, as product decision PDC-05 (the success decision) chose. The only count it describes is the Release & Ops Lead's per-environment check, requirement REQ-04 (the field check), written by hand in the release notes. The manifest says `counted_by: actor`, while the prose says the release team counts. A first-try read is not observable from a release note, so the spec cannot tell what to count.
- scenario: after the release that carries the field, the release notes must show whether operators read the release on the first try. Today they would hold only the REQ-04 check result, which the PRD itself says "is not the outcome". The PRD cannot settle this alone, because the choice changes what success means.
- example: Success is counted by operators in the release window. Each operator who reads the release from the health answer reports whether it showed the running release on the first try. The Release & Ops Lead writes the count in the release notes beside the REQ-04 check. The measure is met when every environment in OPQ-01 (the environment list) has a first-try read reported and none is reported as a miss.
- recommendation: A — It is the only option that counts the operator's outcome as PDC-05 decided. B reverses a rejected option and treats silence as success, and C ships a measure the PRD says is not the outcome.
- options:
  - A: In the release window, operators report whether the health answer showed the release on the first try. The Release & Ops Lead writes the count in the release notes.. Pros: Measures the outcome from the operator's side, as PDC-05 chose.. Cons: Relies on operators reporting. Silence counts as no report..
  - B: Success is zero operator asks about the running build in the release window (the count that assumption ASM-03, the Release & Ops Lead's count, already names).. Pros: Uses a counter the PRD already has. No new reporting.. Cons: Silence reads as success. This is the outline's rejected option B for PDC-05..
  - C: Keep the per-environment check as the measure. Record the operator outcome as not counted, an accepted gap.. Pros: Observable now through REQ-04.. Cons: Measures the product's output, not the operator's outcome. Fails R15 (success-is-output) unless you accept the gap..
- raiser: product-manager
- blocks: true
- kind: success
- answer: A, with three conditions. (1) Operators report per environment in OPQ-01 whether the health answer showed the running release on the first try, one yes/no with no operator identity. (2) Silence is no report and counts as not met, never as a pass. (3) The PRD is updated to match: counted_by stays actor; the prose says operators report and the Release & Ops Lead counts in the release notes; the report is added to data_flows (basis not-personal, third party none, decision PDC-05); REQ-04 stays the field check, not the measure. If reports must carry an identity, the flow becomes personal and goes back to the Senior Product Manager first.
- round: 1
- applies-to: 1
- changes_prd: true

## Q2 of 2 — Where does the first-try count land: PM notes or release notes?

- question: Where does the Release & Ops Lead's count of operators' first-try reads land after the release that carries the field, for the success decision PDC-05 (first-try read success measure)?
- scenario: After the release that carries the field, once the Release & Ops Lead gives the count to the Product Manager (success-measure and journey JRN-02, step 3). The PRD's destination must match the owner's recorded decision.
- example: The Release & Ops Lead counts the reports and gives the count to the Product Manager, who records it in PM notes (`pm-notes`).
- recommendation: A — The Senior Product Manager decided option A on MAN-2021 (comment of 2026-12-12 07:28:47), and the PRD already follows it throughout. Q1 condition (3) stays as first recorded; this entry makes the log agree with the PRD.
- options:
  - A: The count is recorded in PM notes (`pm-notes`).. Pros: Keeps the count with the Product Manager's record; matches data flows 2 and 3 in the PRD.. Cons: Not in the release notes, which Q1 condition (3) first named..
  - B: The count is written in the release notes.. Pros: Matches Q1 condition (3) as first recorded.. Cons: Splits the count from the per-environment check result the Product Manager records..
- raiser: product-manager
- blocks: false
- kind: success
- answer: A — PM notes (`pm-notes`), decided by the Senior Product Manager on MAN-2021 (option A). Q1 condition (3) stays as first recorded.
- round: 3
- applies-to: 1
- changes_prd: true
