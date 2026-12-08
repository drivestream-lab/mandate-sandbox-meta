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

## Q4 of 6 — Where does the success count land?

- question: Candidate 2 (`docs/prd/INIT-MANDATE-901/2.md`) counts each deploy's on-call confirmation in the team's existing deploy record, contract CTR-01 (the deploy record), not in a per-deploy note in `pm-notes`. Where the success count lands is product decision PDC-09 (count location), which the Product Manager has not made; candidate 2 marks it "the PM has not decided it, and readiness asks it".
- scenario: The count's threshold and window stay as success measure PDC-04 (every deploy in 30 days) and kill line PDC-03 (any refused reply naming a missing value) set them. Only the location changes. Candidate 2 is the rival that tests whether a PM-kept `pm-notes` note is needed at all, the per-deploy note whose data flow is PDC-07 (the per-deploy note's data flow). Until this is answered, candidate 2's handover is no, and the rival cannot be promoted or revised on this point.
- example: "Each on-call confirmation for a deploy in its first 30 days is entered once in the team's deploy record, as a yes or no with the build name, version, commit and deploy date. The Product Manager counts the window's entries by hand. No per-deploy note is kept in pm-notes."
- recommendation: A — A runs the rival's test that the Senior Product Manager's condition on Q3 (MAN-385) asked for; B accepts the `pm-notes` cost untested and C changes the measure. Who may read the record (PDC-11 (who may read the entries)) and what it holds (PDC-10 (what the entry holds)) are settled by the next two questions.
- options:
  - A: Each confirmation is one entry in the team's deploy record (CTR-01), counted by the Product Manager from those entries. No `pm-notes` note.. Pros: Tests whether the per-deploy note is needed before the gate. Removes the `pm-notes` data flow (PDC-07 (note data flow)) and its exposure (PDC-08 (who may see the note)).. Cons: The deploy record holding a yes or no is unverified (ASM-03 (deploy-record assumption), evidence none). Adds a cross-repo destination whose owner is not yet named..
  - B: Keep the per-deploy `pm-notes` note, as candidate 1 does (PDC-07 (note data flow)).. Pros: Known shape; candidate 1 already scores handover yes with it. Nothing new to verify.. Cons: Candidate 2 then tests nothing new. The `pm-notes` data flow and PM-only exposure stay accepted without a tested alternative..
  - C: One total at the end of the window, no per-deploy record.. Pros: Nothing kept per deploy.. Cons: Cannot show which deploy failed, so kill line PDC-03 (any refused reply naming a missing value) cannot be counted per deploy. It also changes the measure, so it is a success decision of its own..
- raiser: product-manager
- blocks: true
- kind: success
- answer: A — each on-call confirmation is one entry in the team's deploy record (CTR-01), counted by hand by the Product Manager, with no pm-notes note; conditional on ASM-03 (deploy-record assumption: PM-only reads, entries dropped at window close) being confirmed before the PRD gate (Senior Product Manager, MAN-388).
- round: 4
- applies-to: 2
- changes_prd: true

## Q5 of 6 — What does each deploy-record entry hold, and how long is it kept?

- question: Q4 (MAN-388) is answered A: each on-call confirmation is one entry in the team's deploy record, contract CTR-01 (the deploy record), counted by hand by the Product Manager, with no `pm-notes` note. Candidate 2 (`docs/prd/INIT-MANDATE-901/2.md`) still marks product decision PDC-10 (what the entry holds, and how long it is kept) as "the PM has not decided it, and readiness asks it".
- scenario: The entry's fields and retention are a data-flow decision. Q2 (PDC-07 (the per-deploy note's data flow)) settled the same fields for the `pm-notes` note. The entry is a different store, so the PM must confirm the fields and the retention for the deploy record rather than inherit them. Whether a yes or no in the record counts as personal data depends on the record adding no author field (ASM-03 (deploy-record assumption)). Until this is answered, candidate 2's handover is no.
- example: "Each deploy's entry in the team's deploy record holds the build name, version, commit, deploy date and a yes or no. It holds no engineer's name, is visible to the Product Manager only, and is deleted when the 30-day window closes."
- recommendation: A — A keeps the fields the success count reads and nothing personal, for the window only; B adds a name the measure does not need, and C loses the link to the build being confirmed.
- options:
  - A: Each entry holds the build name, version, commit, deploy date and a yes or no. No engineer's name. Deleted when the 30-day window closes.. Pros: Same fields as the note PDC-07 (note data flow) that the PM already chose. Not personal data. Shortest retention.. Cons: A disputed confirmation cannot be traced to the engineer who gave it..
  - B: A yes or no plus the confirming engineer's name, same fields, kept for the life of the initiative.. Pros: A disputed confirmation can be traced to its engineer.. Cons: Names a person, so the basis becomes personal data. Keeps the entry longer than the success count needs..
  - C: The yes or no and deploy date only, with no build name, version or commit. Deleted when the 30-day window closes.. Pros: Smallest entry: no build identity is kept in the record.. Cons: A yes cannot be tied to the build it confirmed, so the per-deploy count cannot be checked against the commit (PDC-03 (kill line))..
- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — each deploy-record entry holds the build name, version, commit, deploy date and a yes or no; no engineer's name; deleted when the 30-day window closes; conditional on ASM-03 (deploy-record assumption: no author field added by the record) being confirmed before the PRD gate (Senior Product Manager, MAN-389).
- round: 4
- applies-to: 2
- changes_prd: true

## Q6 of 6 — Who may read the deploy-record entries?

- question: Q4 (MAN-388) is answered A: each on-call confirmation is one entry in the team's deploy record, contract CTR-01 (the deploy record), counted by hand by the Product Manager. Q5 (MAN-389) is answered A: each entry holds the build name, version, commit, deploy date and a yes or no, with no engineer's name, and is deleted when the 30-day window closes. Candidate 2 (`docs/prd/INIT-MANDATE-901/2.md`) still marks product decision PDC-11 (who may read the entries) as "the PM has not decided it, and readiness asks it".
- scenario: Readers of the entries are an exposure decision. The Senior Product Manager's condition on Q3 (MAN-385) asked candidate 2 to show the record is no wider than the Product Manager only (PDC-08 (who may see the per-deploy note), the `pm-notes` equivalent). That condition is recorded as the rival's assumption, not as the PM's decision. Whether the record can restrict reads to one role is ASM-03 (deploy-record assumption), which is still unverified. Until this is answered, candidate 2's handover is no.
- example: "The deploy record's entries for each deploy in the 30-day window are readable by the Product Manager only. The record restricts reads to that one role and deletes the entries when the window closes."
- recommendation: A — A is the only option that meets the Senior Product Manager's Q3 condition (MAN-385) and matches the note's readers already decided under PDC-08 (who may see the per-deploy note); B and C widen the exposure the condition set.
- options:
  - A: The Product Manager only.. Pros: Matches the note PDC-08 (who may see the per-deploy note) that the PM already chose. Meets the Senior PM's Q3 condition. Least exposure.. Cons: The record must restrict reads to one role, which is unverified (ASM-03). The on-call team cannot check its own confirmations..
  - B: The Product Manager and the on-call team.. Pros: On-call can check its own confirmations. Easier to dispute an entry.. Cons: Wider than PDC-08 allows for the note, and wider than the Q3 condition. The on-call team does not need to read the count..
  - C: Anyone with access to the deploy record.. Pros: No restriction to build or verify.. Cons: Breaks the Q3 condition and PDC-08. The entries become readable to anyone the record admits..
- raiser: product-manager
- blocks: true
- kind: exposure
- answer: A — the Product Manager only may read the deploy-record entries; conditional on ASM-03 (deploy-record assumption: the record restricts reads to one role) being confirmed at the PRD gate; if the record cannot restrict reads to one role the rival fails and returns to the PM, not to B or C (Senior Product Manager, MAN-390).
- round: 4
- applies-to: 2
- changes_prd: true

## Q7 of 7 — Escalate INIT-MANDATE-901 at the PRD loop cap (round 5)

- question: The readiness loop for INIT-MANDATE-901 is at its cap (round 5 of loop.max-rounds 5). The facts would send it round again (revise of candidate 2), so the Product Reviewer does not loop. Your choice decides the next step.
- scenario: Candidate 1 (docs/prd/INIT-MANDATE-901/1.md) is handover yes; its only failing row is V5, should-fix. Candidate 2 (docs/prd/INIT-MANDATE-901/2.md, the rival) is handover no. Write-prd folded Q4 to Q6 into it in the last visit, but its contract CTR-01 cannot pass R6 (below): the deploy record it writes to has no named owner or service in the catalogue, so no revise round can write a real contract for it. Only you can choose how the loop ends.
- example: Upstream: /write-outline names the owner and the system of the team's deploy record in the outline and the catalogue, so CTR-01 can name two real systems; V5 citations are not carried into the next PRD. The round count restarts from this outline.
- recommendation: C — V5 has failed in five rounds, and R6 and R13 both trace to a deploy record that no one owns or lists, which a revise round cannot fix. Options A and B leave that cause in place.
- options:
  - A: accept: promote candidate 1 now; V5 is recorded as an accepted risk (citations of outline and readiness papers in the Source column; no effect on what is built). Pros: The gate sees a handover-yes candidate now. Cons: The rival test you asked for (Q3, MAN-385) is dropped; the per-deploy pm-notes note PDC-07 (its data flow) is accepted untested; candidate 2 is not promoted.
  - B: extend once: one more write-prd round (round 6) to strip V5 from candidate 1 and give CTR-01 a real second system or boundary. Pros: The count is falling (candidate 2: 3 failing rows in round 4, 2 in round 5); the rival test is kept. Cons: The owner and system of the deploy record are unnamed, so the same R6 gap is likely to return; this is the last extension.
  - C: upstream: reshape the outline with /write-outline to name the deploy record's owner and system (or drop the second-repo destination); round count restarts. Pros: Fixes the cause of R6 and R13; V5 is cleared in the same pass. Cons: A full outline cycle before the prd gate; the rival's test is delayed.
  - D: stop: stop as scoped and let the PM split the item (for example, ship candidate 1's read-only reply alone). Pros: No more loop rounds. Cons: No decided scope for the deploy-record part; the deploy-record assumption (ASM-03) stays open.
- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: A — accept. The Senior Product Manager (MAN-393): "Answer: A. Accept candidate 1 and promote it to the PRD gate, with V5 recorded as an accepted risk." Reason: candidate 1 is handover yes; the rival's blocking fact (ASM-03, the deploy-record owner and read restriction) is a domain fact no revise round or outline reshape can supply. This departs from the upstream recommendation: an outline reshape would not clear V5 and would not name the deploy-record owner. The Q3 rival test (MAN-385) is dropped for now; candidate 2 stays unpromoted.
- round: 5
- applies-to: 1
- changes_prd: false
