# Questions — INIT-MANDATE-901

## Q1 of 2 — When a build has no commit or version, does a refused reply count as a failed deploy?

- question: Candidate 1 of INIT-MANDATE-901 (docs/prd/INIT-MANDATE-901/1.md) has two statements that cannot both hold. REQ-02 (the refusal requirement) says a build with no commit or version gets a refusal that names the missing value, and "It shows no empty value." The failure line in the summary and in PDC-03 (the 30-day kill line) says a deploy fails if it "answers with an empty commit or version." Under REQ-02 that empty answer never happens, so the failure line as written can never fire.
- scenario: A deploy goes out with no commit or version set. The on-call engineer asks the service which build is running and gets a refusal naming the missing value (REQ-02, PDC-05 (the missing-value rule)). The kill line (PDC-03) does not say whether that refusal is a failed deploy. Only the Senior Product Manager can say, because it changes what the success count records after release.
- example: "Failed after release: any deploy in its first 30 days whose reply to the build request is a refusal naming a missing commit or version. Counted by hand, as in PDC-04."
- recommendation: A — The refusal is the observable form of the gap PDC-03 meant. Option A makes that explicit without changing what the requirement shows.
- options:
  - A: A refused reply counts as a failed deploy. PDC-03 is restated as "any deploy in 30 days whose reply is a refusal for a missing commit or version.". Pros: The kill line fires on the gap the endpoint exists to show. Keeps REQ-02 and PDC-05 as written.. Cons: A deploy whose value was never set counts as failed, the same as a broken build..
  - B: A blank field counts as failed. PDC-03 stands word for word, and PDC-05 is reversed so the reply shows an empty commit or version.. Pros: Keeps the outline answer exactly as given.. Cons: The reply shows an empty value that REQ-02 forbids. A blank reads as a confirmed build, which REQ-02's negative paths guard against..
  - C: A refused reply is not counted as failed; the deploy is simply not confirmed. No runtime kill line.. Pros: Failure is clean. A refusal never triggers a stop by itself.. Cons: The kill line never fires on a missing value. The gap shows only as a missing confirmation in PDC-04 (the success count)..
- raiser: product-manager
- blocks: true
- kind: success
- answer: A — a refused reply naming a missing commit or version counts as a failed deploy under PDC-03; REQ-02 and PDC-05 stay as written.
- round: 1
- applies-to: 1
- changes_prd: true

## Q2 of 2 — What does the per-deploy success note in pm-notes hold, who sees it, and how long is it kept?

- question: Candidate 1 of INIT-MANDATE-901 (docs/prd/INIT-MANDATE-901/1.md) counts each deploy's confirmation "by hand, in a note per deploy (pm-notes)" (success-measure). Its nfr Data flow line says "none beyond the reply itself" and then "The success count is kept by hand (pm-notes)." The note is kept beyond the request, but the candidate does not say what it holds, who can see it, how long it is kept, or its basis. Its manifest declares no data flow.
- scenario: Each deploy in the 30-day window produces a note. Without a decision the note could hold the build's commit and version (which nfr Privacy says are "stored nowhere"), or the confirming engineer's name, and it could be kept indefinitely. Only the Product Manager decides this (the data-flow decision), because it sets what the team keeps about its own deploys.
- example: "The per-deploy confirmation note in pm-notes holds the build name, version, commit, deploy date and a yes or no. It is visible to the Product Manager only and is deleted when the 30-day window closes. It holds no engineer's name."
- recommendation: A — Option A keeps only what the success count reads, for only as long as the window runs.
- options:
  - A: The note holds the build's name, version, commit, deploy date and a yes or no. Visible to the Product Manager only. Deleted when the 30-day window closes.. Pros: Nothing personal is kept. Least exposure and shortest retention.. Cons: A disputed confirmation cannot be traced to the engineer who gave it..
  - B: The same fields plus the confirming engineer's name. Visible to the Product Manager and the on-call team. Kept for the life of the initiative.. Pros: A disputed confirmation can be traced.. Cons: Names a person, so the basis becomes personal data. Retention is longer than the measure needs..
  - C: No per-deploy note. The success count is kept as one total at the end of the window.. Pros: Nothing is kept per deploy.. Cons: PDC-04 (the success count) names a count per deploy, so a total cannot show which deploy failed. This also changes the measure, so it is a success decision too..
- raiser: product-manager
- blocks: false
- kind: data-flow
- answer: A — the note holds the build name, version, commit, deploy date and a yes or no; visible to the Product Manager only; deleted when the 30-day window closes; no engineer's name.
- round: 1
- applies-to: 1
- changes_prd: true

## Q3 of 3 — Draft the rival, or promote without one?

- question: Candidate 1 of INIT-MANDATE-901 (docs/prd/INIT-MANDATE-901/1.md) is the only candidate and is handover yes: no material FAIL, no Critical; V5 is should-fix only. Should a rival be drafted before the candidate goes to promote?
- scenario: Round 3. The red team named a rival that keeps the read-only reply and drops the per-deploy note in `pm-notes`, so the success count comes from the team's existing deploy record (its removes_cost: PDC-07 (the note's data flow) and PDC-08 (who may see it)). Only the PM can decide whether testing that shape is worth one more round before the prd gate.
- example: Draft candidate 2 as the rival: keep the read-only reply; each on-call confirmation is recorded in the team's existing deploy record; no per-deploy note is kept in `pm-notes`; the PM counts from that record.
- recommendation: A — The candidate's one extra data flow is a PM-kept note of five fields for 30 days, and the rival is the only check on whether the success count needs it. Drafting costs one round; B and C accept that cost untested.
- options:
  - A: Draft the rival as candidate 2: same reply, no `pm-notes` note, count from the deploy record.. Pros: Tests whether the per-deploy note is needed at all before the gate; compares two shapes.. Cons: One more loop. The deploy record holding a yes or no is unverified (Evidence: None)..
  - B: Skip the rival; promote candidate 1 now with V5 open as should-fix.. Pros: No extra loop; the candidate goes straight to the prd gate.. Cons: The per-deploy `pm-notes` note (PDC-07) is accepted without a tested alternative; V5 citations reach the gate..
  - C: Skip the rival; write-prd first strips V5's walk-time citations from the decisions table, then promote.. Pros: The gate sees a clean candidate; no shape question is reopened.. Cons: One write-prd pass before promote; the note (PDC-07) is still accepted untested..
- raiser: product-manager
- blocks: true
- kind: red-team-skip
- answer: A — draft the rival as candidate 2. Condition (Senior PM, MAN-385): candidate 2 must state who can read the deploy record and show it is no wider than the Product Manager only (PDC-08, who may see the per-deploy note).
- round: 3
- applies-to: 2
- changes_prd: false
