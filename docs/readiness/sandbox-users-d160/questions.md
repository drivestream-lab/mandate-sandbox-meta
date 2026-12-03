# Question log: sandbox-users-d160 (candidate n=1, round 1; visit 3 check)

Grilling is not installed in this runtime (no `grilling` skill and no meta checkout), so all ten questions are answered in this file, as the issue directs. No question needs a person (no business priority, legal or money decision). Blocking rows are Q1 and Q2; both are answered and folded into the revised candidate.

Round 3 check (visit 3, against `docs/prd/sandbox-users-d160/1.md` revision b08a73f0): every answer below is folded into the candidate. Q1 to R7, decision log item 9, success check 7; Q2 to R3, NP-2, J5; Q3 to R1, R2; Q4 to R4, J3, OQ-4; Q5 to NG-5, C-1, OQ-7; Q6 to C-4, OQ-8; Q7 to actors, OQ-1; Q8 to R4, OQ-3; Q9 to NP-3, OQ-6; Q10 to seams, OQ-9. No new question is raised in visit 3: the log is at the cap of 10. New findings are recorded in the readiness report, not as rows here.

```yaml
question: "Which names count as a match for a lookup?"
scenario: "A sandbox user supplies a name that differs from a stored item name in case, or is only part of it."
example: "Items 'Alpha' and 'Alpha 2' exist. A user supplies 'Alpha'. Exact match returns only 'Alpha'. Partial match returns both."
recommendation: "A, because the job says the user knows the name and needs that item directly. Partial match is a search feature the brief does not ask for."
options:
  - id: A
    text: "Exact, case-sensitive match on the full name."
    pros: "Narrowest rule; keeps R2 exact; matches 'get that item directly'."
    cons: "'alpha' does not find 'Alpha'; users must type the exact case."
  - id: B
    text: "Exact, case-insensitive match on the full name."
    pros: "Forgiving to typing; still one rule per name."
    cons: "Adds a case-folding rule the brief does not ask for."
  - id: C
    text: "Partial (substring) match."
    pros: "Fits the brief's word 'search'."
    cons: "Broadens R2; more results; needs an ordering rule; larger build."
raiser: product-manager
blocks: true
answer: "A: exact, case-sensitive full-name match. Reason: the brief and job describe a user who knows the name and wants that item directly; partial match is an unrequested search feature, and case folding is an extra rule with no source. Source: agent (PM challenger), from the brief and the PRD job section. Confidence: medium for A over C; low-medium for case-sensitive over case-insensitive. Fold into revise: R7 and A-2 become this rule. A person may overturn at revise or promote."
round: 1
```

```yaml
question: "What does a lookup return when the supplied name is missing or empty?"
scenario: "A sandbox user, or a caller with a bug, sends a lookup with no name or an empty name."
example: "A lookup is sent with an empty name. The response is an empty result, or an error that says a name is required."
recommendation: "A, because an empty name matches no stored item, so R3 covers it without a new error contract, and NP-3 stays as written."
options:
  - id: A
    text: "Empty result, same as no match."
    pros: "One rule with R3; no new error contract."
    cons: "A caller bug looks like a successful search."
  - id: B
    text: "Refused with a client error saying a name is required."
    pros: "Caller bugs are visible."
    cons: "Adds an error shape the PRD must define; conflicts with NP-3's no-new-failure stance."
  - id: C
    text: "Returns the full list."
    pros: "None for this job."
    cons: "Is the scan the job removes; breaks R2."
raiser: product-manager
blocks: true
answer: "A: empty result, same as no match. Reason: an empty or missing name matches no item, so R3 already covers it, and no new error contract is needed; NP-3 stays as written. Source: agent, from R3, NP-3 and the job section. Confidence: medium. A person may add an error rule at revise if they want callers told about bad input."
round: 1
```

```yaml
question: "Does a matching item come back in the same shape as a list entry?"
scenario: "A lookup returns one or more items. The fields of each returned item are not stated."
example: "The list returns id, name and other fields for each item. The lookup returns the same fields for the matching item."
recommendation: "A, because R1 says the response contains that item, and the brief asks for no new shape."
options:
  - id: A
    text: "Same item fields a list entry carries."
    pros: "No new contract; one parser for callers."
    cons: "None significant."
  - id: B
    text: "A reduced shape with only id and name."
    pros: "Smaller payload."
    cons: "A new contract; callers may lose fields they use."
raiser: product-manager
blocks: false
answer: "A: same item fields a list entry carries. Reason: R1 says the response contains that item and the brief asks for no new shape. Source: agent, from R1 and the brief. Confidence: medium-high. Non-blocking: a spec can state this without guessing."
round: 1
```

```yaml
question: "In what order do multiple matches come back?"
scenario: "Two or more items share the supplied name (R4)."
example: "Two items named 'N' are stored in order X then Y. Which comes first in the response?"
recommendation: "A, because R4 is set-based ('contains every one of them') and A adds no ordering rule."
options:
  - id: A
    text: "The order the existing /items list returns them."
    pros: "No new rule; list order is already observable."
    cons: "Order depends on the existing service."
  - id: B
    text: "Sorted by item id."
    pros: "Stable and explicit."
    cons: "New rule the brief does not ask for."
raiser: product-manager
blocks: false
answer: "A: the order the existing /items list returns them. Reason: R4 requires every match, not a sequence, so no new ordering rule is needed. Source: agent, from R4 and J3. Confidence: medium. Non-blocking."
round: 1
```

```yaml
question: "Does the lookup apply only in the sandbox?"
scenario: "The same /items service may run in another environment."
example: "A production environment also serves /items. Does it get the lookup?"
recommendation: "A, because the brief scopes the users and the service to the sandbox."
options:
  - id: A
    text: "Sandbox only, as the brief scopes it."
    pros: "Matches the brief; no extra scope."
    cons: "Other environments need a later decision."
  - id: B
    text: "Every environment serving /items."
    pros: "Broader reach."
    cons: "Beyond the brief; a new decision by a person."
raiser: product-manager
blocks: false
answer: "A: sandbox only. Reason: the brief scopes the users and the service to the sandbox. Any other environment needs a separate PRD. Source: agent, from the brief and C-1. Confidence: medium-high. Non-blocking."
round: 1
```

```yaml
question: "Is there a numeric response-time or request target?"
scenario: "A success claim could be read as a speed requirement."
example: "A test asks whether a lookup answers within a set time."
recommendation: "A, because the brief sets no number, and inventing one is not allowed."
options:
  - id: A
    text: "No numeric target in this PRD; the success measure stays functional."
    pros: "Matches the brief, which sets none."
    cons: "No speed bar."
  - id: B
    text: "Set a response-time target now."
    pros: "A measurable bar."
    cons: "Invents a number the brief does not give."
  - id: C
    text: "A person sets a target before any performance claim."
    pros: "Keeps the decision with a person."
    cons: "Delays a performance claim."
raiser: product-manager
blocks: false
answer: "A: no numeric target. Reason: the brief gives none; any target is a person's decision, recorded later. Source: agent, from the brief and C-4. Confidence: high that the brief sets none. Non-blocking."
round: 1
```

```yaml
question: "Who counts as a sandbox user?"
scenario: "The brief names sandbox users but not whether they are end users, developers or integrations."
example: "A developer script calls /items in the sandbox. Is it a sandbox user?"
recommendation: "A, because the requirements are the same whoever calls, and the brief names no narrower group."
options:
  - id: A
    text: "Any caller of the sandbox /items service."
    pros: "Requirements are the same for every caller."
    cons: "Does not tell the builder who the main audience is."
  - id: B
    text: "End users only."
    pros: "Narrow."
    cons: "Excludes developers the brief may include."
  - id: C
    text: "Developers only."
    pros: "Narrow."
    cons: "Excludes end users the brief describes."
raiser: product-manager
blocks: false
answer: "A: any caller of the sandbox /items service. Reason: the requirements are the same whoever calls, and the brief names no narrower group. Source: agent, from the brief and the PRD actors section. Confidence: medium. Non-blocking."
round: 1
```

```yaml
question: "Are item names unique in the sandbox?"
scenario: "R4 handles shared names. Whether they can occur depends on the stored data."
example: "Two items named 'N' are seeded. A lookup for 'N' is made."
recommendation: "A, because R4 is correct whether or not names are unique."
options:
  - id: A
    text: "Keep R4 as written: return every match."
    pros: "Correct whether names are unique or not."
    cons: "None for this PRD."
  - id: B
    text: "Make names unique and return one."
    pros: "Simpler response."
    cons: "A new write-side rule outside this job."
raiser: product-manager
blocks: false
answer: "A: keep R4 as written. Reason: R4 is correct whether or not names are unique, so the answer does not change the build. Whether the sandbox allows duplicates is a fact for the service owner. Source: agent, from R4 and OQ-3. Confidence: high. Non-blocking."
round: 1
```

```yaml
question: "Does a lookup add any failure behaviour when /items itself fails?"
scenario: "The existing service may return an error while a lookup runs."
example: "The service is down. Does the lookup return a new message?"
recommendation: "A, because NP-3 says this PRD defines no new failure behaviour and the brief asks for none."
options:
  - id: A
    text: "No new rule; existing error behaviour stays."
    pros: "Matches NP-3."
    cons: "Lookup error text follows the service."
  - id: B
    text: "A new lookup-specific error."
    pros: "Specific message."
    cons: "New contract the PRD does not define."
raiser: product-manager
blocks: false
answer: "A: no new failure behaviour; the existing error behaviour stays. Reason: NP-3 already says this PRD defines none, and the brief asks for none. Source: agent, from NP-3 and the brief. Confidence: medium-high. Non-blocking."
round: 1
```

```yaml
question: "Which repository owns the /items service?"
scenario: "The brief does not name the service repo. This is a seam fact, not a product outcome."
example: "The lookup is built in the service repo, not in the meta repo."
recommendation: "A, because this is a seam question that does not change what a visitor sees, and the brief names no repo."
options:
  - id: A
    text: "Record as unknown; the PRD does not need it."
    pros: "No change to what visitors see."
    cons: "The builder must find the repo later."
  - id: B
    text: "Name the repo now."
    pros: "Removes a seam gap."
    cons: "The brief gives no name; a guess would be invented."
raiser: product-manager
blocks: false
answer: "A: record as unknown; the PRD does not need it. Reason: this is a how or seam question that does not change what a visitor sees, and the brief names no repo. Source: agent, from the brief and the PRD seams section. Confidence: high. Non-blocking."
round: 1
```
