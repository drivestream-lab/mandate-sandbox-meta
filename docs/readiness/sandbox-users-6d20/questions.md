# Readiness question log: sandbox-users-6d20 (candidate n=1, visit 3)

Grilling is not present in this run's workspace, so no interview ran. Each answer is the agent product-manager's same-persona answer, with its reason, source and confidence written in the `answer` field. A person can overwrite any answer. Rows with `blocks: true` gate /write-prd revise, promote and /sign-gate prd until their answer is filled. All ten are filled.

Q1 to Q9 are carried from visit 2 with answers unchanged. Q10 is new in visit 3: the PRD names only "a sandbox user" as the searcher, while its seams put existing /items callers on the same request.

```yaml
question: "Is an item's name an existing field on items, or a new field?"
scenario: "A sandbox user searches /items by name. If items have no name field today, the search has nothing to match."
example: "A sandbox user searches for 'blue widget' and the item already named 'Blue Widget' is returned, using the name it already has."
recommendation: "A. The brief asks to search by name and to find a specific item by name. Neither asks for a naming field to be added, so B would add an attribute nobody asked for."
options:
  - id: "A"
    text: "The existing name field."
    pros: "No new item attribute. Matches the brief's wording."
    cons: "Assumes the field exists. This run has no repo checkout to confirm it."
  - id: "B"
    text: "A new name field added to items."
    pros: "Works if no name exists today."
    cons: "Adds an item attribute and a way to set it. The brief asks for neither."
raiser: product-manager
blocks: true
answer: "A. The brief says search by name and find a specific item by name, which presumes items already have names. Source: agent PM, from in--brief. Confidence: medium. The service code was not checked on this run, so the field's existence is unverified."
round: 1
```

```yaml
question: "Is matching exact, case-insensitive exact, or case-insensitive substring?"
scenario: "A sandbox user searches with a term. The matching rule decides whether a partial name returns the item."
example: "A sandbox user searches for 'blue' while the only item is named 'Blue Widget'. Under B the result is empty. Under C the item is returned."
recommendation: "B. The brief asks to find a specific item by a name the user knows, so exact-name lookup is the smallest rule that works. Case-insensitive removes a trivial miss without widening results. Substring makes R2 and J4 ambiguous."
options:
  - id: "A"
    text: "Exact, case-sensitive match on the whole name."
    pros: "Simplest rule. Easiest to test."
    cons: "A capitalisation slip returns nothing."
  - id: "B"
    text: "Exact match on the whole name, ignoring case."
    pros: "Still a narrow rule. Removes a trivial miss."
    cons: "Slightly more than A to specify and test."
  - id: "C"
    text: "Case-insensitive substring match."
    pros: "Finds partial names. Closest to 'find what they need quickly'."
    cons: "Widens results beyond what the brief names. Makes R2 and J4 ambiguous."
raiser: product-manager
blocks: true
answer: "B. Reason: the brief asks to find a specific item by a name the user knows, and case-insensitive exact removes a trivial miss without widening results. Substring would return partial-name hits the brief does not ask for. Source: agent PM, from in--brief and PRD N3. Confidence: medium. Visit 2: the revised candidate states this rule in R1, R2 and C-c."
round: 1
```

```yaml
question: "When several items match a term, what is returned and in what order?"
scenario: "Two or more items match the term. Journey J4 is open in the PRD."
example: "A sandbox user searches for 'Blue Widget' and two items share that name. Both are returned, in the list's existing order."
recommendation: "A. The brief sets no limit or ranking. C is excluded by PRD N3. B would hide matches from a user who is looking for a specific item."
options:
  - id: "A"
    text: "All matches, in the list's existing order."
    pros: "Nothing hidden. No new ranking rule."
    cons: "The order is as-built and not stated in the PRD."
  - id: "B"
    text: "The first N matches only."
    pros: "Bounded output."
    cons: "Hides matches. The brief gives no N. Adds a rule nobody asked for."
  - id: "C"
    text: "Ranked by relevance."
    pros: "Best match first."
    cons: "Excluded by PRD N3, which rules out relevance-ranked matching."
raiser: product-manager
blocks: true
answer: "A. Reason: nothing in the brief asks for a limit or ranking, C is ruled out by PRD N3, and B could hide the item the user needs. Under exact matching (Q2 B), several matches arise only when two items share a name. Source: agent PM, from in--brief and PRD N3. Confidence: medium. The PRD must name the list order it means. This run could not check it, so the spec or /ground-prd should confirm it."
round: 1
```

```yaml
question: "Does an empty search term return the full list, an empty set, or an error?"
scenario: "A client sends a search with an empty string, for example a cleared search box. The PRD's R3 covers 'no search term' but not an empty string."
example: "A sandbox user clears the search box and requests /items with an empty term. They get the full list, as with no term at all."
recommendation: "A. R3 defines the browse path as no search term. An empty string from a cleared box should browse, not show nothing. C adds an error path the brief does not ask for."
options:
  - id: "A"
    text: "Empty string is treated as no term. The full unfiltered list is returned."
    pros: "Same as browsing. A cleared box does not look broken."
    cons: "Two inputs share one path, so the spec must say so."
  - id: "B"
    text: "Empty string matches no name. The result is an empty set."
    pros: "Literal reading of the term."
    cons: "A cleared box shows nothing. Looks broken."
  - id: "C"
    text: "Empty string is rejected with an error."
    pros: "Explicit."
    cons: "Adds an error path the brief does not ask for."
raiser: product-manager
blocks: true
answer: "A. Reason: R3 defines the browse path as no term, and a cleared box should browse. Source: agent PM, from PRD R3 and in--brief, which is silent on this. Confidence: medium."
round: 1
```

```yaml
question: "Is search an option on the existing list call, or a separate route under /items?"
scenario: "The seam is the request shape. The PRD says its exact shape is not set. This affects how existing callers are protected by N4."
example: "A caller that does not send a search term gets the same response it gets today, whichever shape the spec picks."
recommendation: "A. This is the PRD default. It keeps one list surface, and N4 is easier to hold. This is a HOW question for the spec to decide, so it does not block."
options:
  - id: "A"
    text: "An option on the existing list call."
    pros: "One surface. Unfiltered behaviour is easy to keep."
    cons: "The unfiltered call's code path is shared with search."
  - id: "B"
    text: "A separate route under /items."
    pros: "The unfiltered list is untouched by construction."
    cons: "Two surfaces to document and keep in step."
raiser: product-manager
blocks: false
answer: "A (PRD default). Non-blocking: the interface shape is HOW, so the spec decides. R1 to R5 hold under either option. Source: agent PM, from PRD P8 and N4. Confidence: medium."
round: 1
```

```yaml
question: "What numeric target defines success?"
scenario: "The brief says 'quick' and gives no measure. The success measure has no target."
example: "The success measure reads: seed items, search an exact name, expect that item. No time or share target is included."
recommendation: "A. No requirement depends on a target, and R1 to R3 can be tested without one. A target is a business priority, so it can be set later by a business owner."
options:
  - id: "A"
    text: "No numeric target. R1 to R3 are the success test."
    pros: "Nothing invented. Testable now."
    cons: "'Quick' stays unmeasured."
  - id: "B"
    text: "A numeric target set by the business owner."
    pros: "Makes 'quick' measurable."
    cons: "Needs a person to set it. Does not change what is built."
raiser: product-manager
blocks: false
answer: "A. Reason: a target does not change what is built or verified, since R1 to R3 are testable without one. Source: agent PM, from in--brief and the PRD success-measure section. Confidence: high that it is non-blocking. A business owner still owns the target and may set one later."
round: 1
```

```yaml
question: "What item volume must in-memory search handle?"
scenario: "The PRD assumes sandbox scale with no number. The brief says sandbox."
example: "A sandbox seeded with a few dozen items returns a search result in the same way as one with five."
recommendation: "A. The brief says sandbox. Volume shapes how the search is built, which is HOW for the spec, so it does not block."
options:
  - id: "A"
    text: "Sandbox scale. No number is set."
    pros: "Matches the brief's scope."
    cons: "No ceiling for the spec to design against."
  - id: "B"
    text: "A stated item ceiling."
    pros: "Gives the spec a number to design against."
    cons: "Needs a number from a person. A volume figure is not in the brief."
raiser: product-manager
blocks: false
answer: "A. Non-blocking: volume shapes how the search is built, which is HOW for the spec. Source: agent PM, from in--brief, which says sandbox. Confidence: medium."
round: 1
```

```yaml
question: "How should a whitespace-only term, or a very long term, behave?"
scenario: "A caller sends a term of spaces only, or a term many times longer than any item name. The PRD's negative paths leave both unspecified."
example: "A sandbox user submits a term of three spaces. Under A the full list is returned. A very long term returns an empty set, not an error."
recommendation: "A. It is consistent with Q4 and R2, and it adds no new error path that nobody asked for."
options:
  - id: "A"
    text: "Whitespace-only is treated as no term. A very long term returns an empty set, not an error."
    pros: "Consistent with Q4 and R2. No new error path."
    cons: "Two inputs share the browse path."
  - id: "B"
    text: "Whitespace is matched literally. A very long term returns an empty set."
    pros: "Literal."
    cons: "A stray space returns an empty set, which looks broken."
  - id: "C"
    text: "Whitespace-only or very long terms are rejected with an error."
    pros: "Explicit."
    cons: "Adds an error path the brief does not ask for."
raiser: product-manager
blocks: true
answer: "A. Reason: consistent with Q4 and R2, and it avoids a new error path. Source: agent PM, from PRD R2, Q4 and the negative-paths section. Confidence: medium. The PRD flagged this as new (Q8), and the outline was silent."
round: 1
```

```yaml
question: "When a search term has leading or trailing spaces around a non-blank name, is the term trimmed before matching?"
scenario: "A sandbox user types 'Blue Widget ' with a trailing space, or ' Blue Widget' with a leading space. Under exact matching the term does not equal the name, so the result depends on this rule. The PRD's negative paths list this case as open (OQ-1)."
example: "A sandbox user types 'Blue Widget ' with a trailing space, and the item named 'Blue Widget' is returned, because the outer spaces are trimmed before matching."
recommendation: "A. Q8 already treats a blank term as no term, so trimming outer spaces applies the same rule to a near-miss. It keeps exact matching on the name (N3) and adds no error path (N5). B would make a stray space look like a missing item."
options:
  - id: "A"
    text: "Trim leading and trailing spaces from the term, then match the whole name exactly, ignoring case."
    pros: "Consistent with Q8. A stray space does not hide a real item. No new error path."
    cons: "One more rule for the spec to state and test."
  - id: "B"
    text: "Match the term as typed. Leading or trailing spaces make it a different term."
    pros: "Literal. Simplest to state."
    cons: "'Blue Widget ' returns an empty set and looks broken."
  - id: "C"
    text: "Reject a term with outer spaces with an error."
    pros: "Explicit."
    cons: "Adds the error path that N5 rules out."
raiser: product-manager
blocks: true
answer: "A. Reason: Q8 already treats a blank term as no term, and trimming outer spaces is the same rule applied to a near-miss. It keeps exact matching on the name (N3) and adds no error path (N5). Source: agent PM, from the PRD negative paths, OQ-1, Q8, N3 and N5. Confidence: medium. Not decided here, for /ground-prd or the spec: an item whose stored name itself has outer spaces cannot match a trimmed term. Whether such names exist is unverified. This is non-blocking."
round: 1
```

```yaml
question: "Can any caller of /items send a search term, or only sandbox users?"
scenario: "The PRD's R1 to R3 say 'a sandbox user searches'. Its seams put sandbox users and existing /items callers on the same request. If a caller who is not a sandbox user sends a term, the spec must decide whether that term searches."
example: "An existing /items caller that sends the term 'Blue Widget' gets the item named 'Blue Widget', as a sandbox user would. An existing caller that sends no term gets the full list, as today."
recommendation: "A. The brief names sandbox users as the people who need search, not as the only callers allowed to use it. The PRD's own seams put existing callers on the same request, so the API has to answer a term from them. B needs a caller-identity rule that neither the brief nor the PRD describes. C adds an error path that N5 rules out."
options:
  - id: "A"
    text: "Any caller of /items may send a search term. One rule for every caller."
    pros: "One rule. No caller check. Matches the brief's wording."
    cons: "An existing caller that starts sending a term gets search results. A caller that sends no term is unaffected (N4)."
  - id: "B"
    text: "Only sandbox users may search. Other callers get the full list whatever term they send."
    pros: "Narrow scope."
    cons: "Needs a way to tell callers apart, which the PRD does not describe. Adds an access rule nobody asked for."
  - id: "C"
    text: "Other callers who send a term are refused with an error."
    pros: "Explicit."
    cons: "Adds the error path that N5 rules out."
raiser: product-manager
blocks: true
answer: "A. Reason: the brief gives no access rule, and the PRD's seams already put existing callers on the search request, so one rule for all callers is the smallest that fits. R1 to R3 change their subject from 'a sandbox user' to 'a caller of /items' in the revise. Source: agent PM, from in--brief, PRD actors, seams, N4 and N5. Confidence: medium. A person may overwrite this answer."
round: 1
```
