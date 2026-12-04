# Question log: sandbox-users-2435

Latest candidate n=2 (rival, drafted at visit 3). Candidate n=1 is unchanged. Visit 3. Raiser: product-manager. Answers are same-persona answers written by the agent PM (no grilling skill installed, no human PM available in this run). Each record below is one fenced yaml block; Mandate reads only those. Records 1 to 10 are carried forward unchanged from visit 2.

No record was added at visit 3. The cap of 10 records per run is reached. The three visit-3 blockers (V3-1, V3-2, V3-3) are not question records. They are carried in the readiness report, eval section, and in the handoff blockers, and they need a person. See the report.

Index (outside the fences; the records carry no ids). Report numbering is by topic:

| Record | Topic | Report id | Blocks |
|---|---|---|---|
| 1 | Response shape of a name search | Q8 | true |
| 2 | Exact or partial match | Q2 | true |
| 3 | Shared names return all or one | Q9 | true |
| 4 | No-match result | Q5 | true |
| 5 | Blank or whitespace-only name | Q6 | true |
| 6 | Other callers and UI in scope | Q4 | true |
| 7 | Every item has a name field | Q1 | false |
| 8 | Success target beyond S1 to S5 | Q3 | false |
| 9 | Owning repo of /items | Q7 | false |
| 10 | Leading or trailing spaces in a name (visit 2) | Q10 | false |

```yaml
question: "What does a name search response look like to the caller?"
scenario: "A caller reads the response to a name search and must know its shape."
example: "A search for Blue Lamp returns the same list envelope and item fields as a plain list, containing only the matching items."
recommendation: "A, because a caller that already reads the list can read a search with no change."
options:
  - id: A
    text: "The same list envelope and item fields as a plain list, with only the matching items."
    pros: "No new client code. One parser for both calls."
    cons: "A caller cannot tell from the shape alone that it was a search."
  - id: B
    text: "A different envelope, for example a match field holding one item."
    pros: "Makes the search explicit."
    cons: "A new response contract the brief does not ask for; callers must change."
  - id: C
    text: "A single item object, or an error when there is no single match."
    pros: "Fits a find-one-item reading."
    cons: "Breaks the shared-name case (R4), which needs several items."
raiser: product-manager
blocks: true
answer: "A. Reason: R1 says the result contains that item but does not give its shape; the same shape keeps callers unchanged and fits R4 and R9. Source: agent (product-manager, same-persona answer). Confidence: medium. This gap is why handover is no."
round: 1
```

```yaml
question: "Does a name search match exactly, or also match part of a name?"
scenario: "A sandbox user types only part of an item name, for example Lamp for Blue Lamp."
example: "Search for Lamp returns nothing. Search for blue lamp returns Blue Lamp, because letter case is ignored."
recommendation: "A, because find a specific item by its name asks for the full name, and partial matching needs a matching rule the brief does not give. Exact matching is small and testable."
options:
  - id: A
    text: "Exact match, ignoring letter case. Partial names are not returned."
    pros: "Small, testable, one clear result per name. Matches the brief."
    cons: "A user who remembers only part of a name finds nothing."
  - id: B
    text: "Substring match, ignoring letter case."
    pros: "Finds items from a partial name."
    cons: "Needs ordering and noise rules the brief does not give; invites ranking, which NG3 excludes."
  - id: C
    text: "Exact match, case-sensitive."
    pros: "Simplest to implement."
    cons: "Contradicts R2 and D1, so a wrong-case search finds nothing."
raiser: product-manager
blocks: true
answer: "A. Reason: the brief says a specific item by its name, and partial matching needs a rule the brief does not give; exact matching with case ignored (R2) keeps the feature small and testable. Source: agent (product-manager, same-persona answer, following the outline Q2 default). Confidence: medium."
round: 1
```

```yaml
question: "When several items share a name, does the search return all of them or one?"
scenario: "Two items are both called Blue Lamp."
example: "A search for Blue Lamp returns both items, in the list's relative order."
recommendation: "A, because hiding matches would hide items, and the brief gives no duplicate rule."
options:
  - id: A
    text: "All matching items, in the list's relative order (R4, R9)."
    pros: "No item is hidden. Matches J2."
    cons: "The caller must choose between them."
  - id: B
    text: "The first match only."
    pros: "One answer."
    cons: "Hides the other item; which one shows depends on list order."
  - id: C
    text: "An error for an ambiguous name."
    pros: "Forces a unique name."
    cons: "Invents an error contract; J2 says the user can choose."
raiser: product-manager
blocks: true
answer: "A. Reason: J2 and D2 already say the user gets all of them, and the brief gives no rule that hides any. Source: agent (product-manager, same-persona answer, from PRD D2). Confidence: medium. Not previously in the open-question list; added here as Q9."
round: 1
```

```yaml
question: "What does a name search return when no item matches?"
scenario: "A sandbox user searches for a name that no item has."
example: "Search for Red Sofa, with no such item, returns an empty result, not an error."
recommendation: "A, because no match is a normal answer to a search, and an error contract is not in the brief."
options:
  - id: A
    text: "Empty result, success response (R5)."
    pros: "A normal answer; the caller can read not here (J3)."
    cons: "A caller cannot tell a typo from a missing item by the response alone."
  - id: B
    text: "Not-found error response."
    pros: "Explicit signal to callers."
    cons: "Invents an error contract the brief does not ask for."
  - id: C
    text: "Empty result plus a hint of similar names."
    pros: "Helps a user who made a typo."
    cons: "Adds fuzzy matching, which NG3 excludes."
raiser: product-manager
blocks: true
answer: "A. Reason: the brief asks to find items, not to define error cases; an empty result matches J3 and keeps the contract minimal. Source: agent (product-manager, same-persona answer, following the outline Q5 default). Confidence: medium."
round: 1
```

```yaml
question: "What does a blank or whitespace-only name return?"
scenario: "A caller sends a name that is empty or only spaces."
example: "A search with a name of three spaces returns the full list, the same as a search with no name."
recommendation: "A, because it reuses the no-name path (R6) and avoids an error contract the brief does not give."
options:
  - id: A
    text: "Treat it as no name and return the list as today (D11)."
    pros: "One path; no invented error."
    cons: "A caller who sends a blank name by accident gets everything."
  - id: B
    text: "Return an empty result."
    pros: "A blank search finds nothing, which some readers expect."
    cons: "Two different meanings to explain: no name, and blank name."
  - id: C
    text: "Return an error."
    pros: "Tells the caller the input was wrong."
    cons: "Invents an error contract the brief does not give."
raiser: product-manager
blocks: true
answer: "A. Reason: it keeps one path for no name and blank name, and avoids inventing an error contract. Source: agent (product-manager, same-persona answer). Confidence: low, because the brief is silent. A person may overrule this later; it does not need a person to answer now."
round: 1
```

```yaml
question: "Who else calls /items, and is a user interface for sandbox users in scope?"
scenario: "Another caller depends on the list response, or a sandbox user expects a search box in a UI."
example: "A reporting job lists /items with no name and must still get the same result. A sandbox user looks for a search box and finds none."
recommendation: "A, because the brief names the /items API as the surface and NG5 excludes a UI. R6 protects other callers."
options:
  - id: A
    text: "API only, no UI. Other callers keep today's list behaviour (R6)."
    pros: "Matches the brief. Smallest change."
    cons: "If sandbox users work through a UI, they get no search box."
  - id: B
    text: "API plus a search box in the sandbox UI."
    pros: "Serves users who work through a UI."
    cons: "Adds a UI the brief does not ask for (NG5); a new scope."
  - id: C
    text: "API plus a UI change to the existing list, with no new API input."
    pros: "No API contract change."
    cons: "Still a UI scope, and the list still returns everything."
raiser: product-manager
blocks: true
answer: "A. Reason: the brief says through the /items API and names no UI, so NG5 stands. Source: agent (product-manager, same-persona answer). Confidence: medium. Open point for the red team: the brief says scrolling the whole list, which could describe a UI; if so, option C is the likely rival shape. Recorded in the report; not decided here."
round: 1
```

```yaml
question: "Does every item in /items have a name field today?"
scenario: "An item is stored in /items without a name, and a sandbox user runs a name search."
example: "Item 7 has no name. A search for Blue Lamp returns the Blue Lamp item and does not return item 7, and the search does not fail."
recommendation: "A, because R7 already gives the right result whether or not the data has names, so a data check does not change what gets built."
options:
  - id: A
    text: "Keep R7 as written: a nameless item never matches and does not cause an error."
    pros: "Correct either way. No data check needed to write the spec."
    cons: "A nameless item cannot be found by search."
  - id: B
    text: "Reject items without a name when they are stored."
    pros: "No nameless items exist."
    cons: "Changes existing store and list behaviour, outside the additive scope in C2."
  - id: C
    text: "Match a nameless item to a blank search."
    pros: "Nameless items stay reachable."
    cons: "Conflicts with D11 and N2 and makes blank searches return odd results."
raiser: product-manager
blocks: false
answer: "A. Reason: R7 covers both cases, so the answer does not change what gets built. Source: agent (product-manager, same-persona answer). Confidence: high for the spec; low for the data fact, which is unverified because no repository is attached to this run."
round: 1
```

```yaml
question: "Is there a success target beyond checks S1 to S5, such as a response-time limit or a share of users who find their item?"
scenario: "A reviewer asks how success is judged once the tests pass."
example: "Every S check passes, but nobody can say whether the feature is fast enough or used."
recommendation: "A, because the brief sets no target, and a target would not change any visible result the PRD specifies."
options:
  - id: A
    text: "No numeric target. Success is the S1 to S5 tests."
    pros: "Matches the brief. Nothing invented."
    cons: "No measure of speed or uptake."
  - id: B
    text: "Add a response-time limit."
    pros: "Gives a measurable bar."
    cons: "A limit the brief does not give; choosing a number is a business priority."
  - id: C
    text: "Add a share of sandbox users who find their item."
    pros: "Measures actual use."
    cons: "Needs usage data this feature does not collect (R8, NG1)."
raiser: product-manager
blocks: false
answer: "A. Reason: the brief gives no target, and a target would not change a visible result the PRD specifies, so it does not block. If a person wants a numeric target, that is their call and can be added later. Source: agent (product-manager, same-persona answer). Confidence: medium."
round: 1
```

```yaml
question: "Which repository owns the in-memory /items service?"
scenario: "Someone must know where the search and its tests live."
example: "The change and its tests are put in the wrong repo, and the reviewer cannot run them."
recommendation: "A, because the owning repo does not change any visitor-visible result, and as-built facts belong to /ground-prd, not to readiness."
options:
  - id: A
    text: "Leave the spec repo-neutral; resolve the owner with /ground-prd after the prd gate."
    pros: "Keeps readiness free of as-built claims."
    cons: "The owner stays unknown until later."
  - id: B
    text: "Name the meta repo as the owner now."
    pros: "Gives a clear location today."
    cons: "An unverified claim; the brief does not name the owner."
  - id: C
    text: "Ask a person to name the owner."
    pros: "A verified answer."
    cons: "Not needed to decide what gets built; slows the run."
raiser: product-manager
blocks: false
answer: "A. Reason: the owner does not change a visitor-visible outcome, and as-built facts are out of scope for readiness. Source: agent (product-manager, same-persona answer). Confidence: low that the owner is the meta repo, which the PRD front matter suggests but does not prove."
round: 1
```

```yaml
question: "Does a name with a leading or trailing space match an item with that name?"
scenario: "A sandbox user types a name with a space before or after it, for example ' Blue Lamp ', and the item is called Blue Lamp."
example: "A search for ' Blue Lamp ' with a space at each end returns nothing, because the space is part of the searched name. A search for Blue Lamp returns the item."
recommendation: "A, because R3 already says matching is exact, and trimming is a rule the brief does not give."
options:
  - id: A
    text: "Literal exact match: spaces count, so a padded name matches nothing."
    pros: "Follows R3 as written. Small and testable."
    cons: "A user who types a stray space finds nothing."
  - id: B
    text: "Trim leading and trailing spaces, then match exactly."
    pros: "Forgiving of stray spaces."
    cons: "A rule the brief does not give; it changes what counts as a match."
  - id: C
    text: "Treat a padded name as a blank name and return the list (D11)."
    pros: "Reuses the blank-name path."
    cons: "A stray space returns everything, which is a surprising result."
raiser: product-manager
blocks: false
answer: "A. Reason: R3 says matching is exact, so a space is part of the name, and no rule in the brief adds trimming. Non-blocking: R3 already fixes the outcome; the next candidate may state the rule as an explicit check. Source: agent (product-manager, same-persona answer, raised at visit 2). Confidence: medium."
round: 1
```
