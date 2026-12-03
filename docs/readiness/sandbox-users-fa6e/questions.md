# Question log: sandbox-users-fa6e, candidate 1, round 1

Grilling is not installed (no `.harness/skills/grilling/SKILL.md` in the workspace). Per the issue, the PM persona answers every question here in one pass. Each answer gives the choice, the reason, the source and a confidence. No person was asked. Only the fenced yaml blocks are records.

Blocking questions: Q1, Q2, Q3, Q4. Non-blocking: Q5, Q6, Q7. All answered. No open blocking question.

```yaml
question: "PRD A3 says a search term is matched as literal text, not as a pattern, but no requirement states it. Should a term containing . * % or _ match only those literal characters?"
scenario: "A sandbox user searches with a term containing a character that has special meaning in pattern or SQL-like syntax, for example a.c or %."
example: "Items abc and a.c exist. Search a.c returns only a.c, not abc."
recommendation: "A. Literal match. The PRD already assumes it (A3), the brief asks to find items by name, and a pattern engine is a new capability with no source."
options:
  - id: A
    text: "Literal match. Special characters match only themselves."
    pros: "Predictable for users typing names; matches A3 and the brief; no pattern engine."
    cons: "Users who want wildcards get none."
  - id: B
    text: "Pattern match, with wildcards or a regular expression."
    pros: "Power users can use wildcards."
    cons: "New behaviour the brief does not ask for; invalid patterns need handling; a new requirement."
raiser: product-manager
blocks: true
answer: "Option A, literal match. Reason: A3 already states it and the brief asks to find by name; a pattern engine has no source. Source: PRD A3; brief \"Let users search items by name\". Confidence: high. Fold it into the PRD as a requirement (R9), not only as an assumption."
round: 1
```

```yaml
question: "What does a search with an empty or blank term return? (PRD Q4. N3 still leaves the blank term open.)"
scenario: "A client sends a search with an empty string or only spaces, for example a blank name parameter or a term of three spaces."
example: "Ten items exist. A search with term of three spaces returns either all ten items or no items."
recommendation: "A. Treat an empty or whitespace-only term as no search term, so the full list comes back as today. R4 already says no term gives the full list, and returning nothing would look like a missing item."
options:
  - id: A
    text: "An empty or whitespace-only term returns the full list, the same as no term."
    pros: "Matches R4 and N3; list behaviour unchanged; no surprising empty result."
    cons: "A blank term returns every item, which is large if the sandbox is large."
  - id: B
    text: "An empty or whitespace-only term returns an empty result."
    pros: "A search always filters."
    cons: "Contradicts R4 for clients that send an empty parameter; looks like nothing found."
  - id: C
    text: "An empty or whitespace-only term is rejected as an error."
    pros: "Explicit feedback to the client."
    cons: "Adds an error mode the brief does not define; conflicts with N4, which adds no new failure mode."
raiser: product-manager
blocks: true
answer: "Option A. An empty or whitespace-only term counts as no term and returns the full list, as R4 and N3 already say. A non-blank term is matched as typed, under the literal rule in Q1. Reason: keeps list behaviour unchanged and adds no error mode. Source: PRD N3, R4, Q4 recommendation. Confidence: medium."
round: 1
```

```yaml
question: "In what order are matched items returned? (PRD Q5.)"
scenario: "A search matches several items and the client receives them in some order."
example: "Items B, A and C all contain x. Search x returns B, A, C in the order the full list gives today, or A, B, C in alphabetical order."
recommendation: "A. The same relative order the full list uses today. Search stays a filter of the list and adds no sort rule nobody asked for."
options:
  - id: A
    text: "The same relative order the full list returns today."
    pros: "No new sort; search matches what the user already sees; R4 untouched."
    cons: "Depends on today's list order being defined; if it is not, results can vary."
  - id: B
    text: "Alphabetical by name."
    pros: "Predictable when scanning results."
    cons: "A new sort rule the brief does not ask for; differs from the list users know."
  - id: C
    text: "Unspecified; the builder chooses."
    pros: "No spec work."
    cons: "Two builders return different orders; a visible outcome left to guess. Rejected."
raiser: product-manager
blocks: true
answer: "Option A. Matched items come back in the same relative order the service returns the full list today. Reason: search is a filter of the list and adds no sort rule. Source: PRD Q5 recommendation; brief silent. Confidence: medium. The revise must name the current list order as the reference, and the service's current order must be checked before build."
round: 1
```

```yaml
question: "Should search match part of an item name, or only the full name? (PRD D2 marks partial, case-insensitive matching as brief inference. The brief says only \"search items by name\".)"
scenario: "A sandbox user remembers only part of an item's name, or types it in a different letter case."
example: "Item Blue Widget 2 exists. Searching widget returns it under partial, case-insensitive matching. Under exact full-name matching, the same search returns nothing."
recommendation: "A. Partial, case-insensitive match, every match returned (R2). The Job is finding items when the user knows part of the name; an exact-only match would leave the scroll the brief names as the problem."
options:
  - id: A
    text: "Partial, case-insensitive match; every match returned."
    pros: "Removes the stated pain of scrolling; matches J2 and R2."
    cons: "More matches for short terms; rests on an inference from the brief."
  - id: B
    text: "Exact full-name match, case-insensitive."
    pros: "Narrow and simple to specify."
    cons: "A user who knows only part of a name still scrolls; contradicts the Job."
raiser: product-manager
blocks: true
answer: "Option A, partial and case-insensitive, every match returned (R2). Reason: the brief's problem is finding an item without scrolling, which exact-only would not remove. Source: brief (\"cannot find a specific item without scrolling the whole list\", \"search items by name\"); PRD D2. Confidence: medium. The word part is a PM inference, not in the brief. This is the highest-risk call in the candidate. It is recorded here so the revise cites it rather than presenting it as sourced."
round: 1
```

```yaml
question: "Do sandbox users reach items only through the /items service, or also through a user interface? (PRD Q1.)"
scenario: "A user interface that lists items exists. Search would need adding there too."
example: "A web page lists sandbox items. Without a UI change, that page has no search."
recommendation: "A. Service only. The brief names only the /items API as the route, and NG6 excludes UI change."
options:
  - id: A
    text: "Service only; no UI change."
    pros: "Matches the brief; smallest build."
    cons: "If a UI lists items, it lacks search."
  - id: B
    text: "Service plus any UI that lists items."
    pros: "Covers every access route."
    cons: "Adds scope the brief does not name; the UI would need naming as a seam."
raiser: product-manager
blocks: false
answer: "Option A, service only. Reason: the brief says sandbox users list items through the /items API and to keep it to the /items service; no UI is named. Source: brief. Confidence: medium. Non-blocking: the brief settles the route, so no UI outcome has to be guessed. If a person knows a UI lists items, add it as a seam in the revise."
round: 1
```

```yaml
question: "Is there a speed target for find what they need quickly? (PRD Q3.)"
scenario: "The Intent says users find items quickly. No requirement states a time or a number."
example: "A search takes two seconds. Is that a failure?"
recommendation: "A. No latency target. The success measure is four pass or fail checks, and a number nobody supplied would be invented."
options:
  - id: A
    text: "No latency target. Success is the four checks. Reword Intent so quickly is served by R5 (one request, no full-list read)."
    pros: "Testable; no invented number."
    cons: "No performance bar for a reviewer."
  - id: B
    text: "Set a latency target, for example a number of milliseconds."
    pros: "Measurable speed."
    cons: "No source; an invented number; needs a person's priority."
raiser: product-manager
blocks: false
answer: "Option A, no latency target. Success stays the four pass or fail checks; quickly is served by R5. Source: PRD Q3 and success measure. Confidence: medium. Non-blocking: no builder needs a number to build a filter. The revise should reword Intent so quickly does not read as an untested requirement."
round: 1
```

```yaml
question: "How many items does a typical sandbox hold, and is there a result cap or paging? (PRD Q2.)"
scenario: "A sandbox holds many items and a broad search matches most of them."
example: "A sandbox holds 5,000 items. A search for a matches 3,000 of them."
recommendation: "A. No cap and no paging. R2 requires every match, and R5 requires them in one request, so a cap would contradict both."
options:
  - id: A
    text: "No cap and no paging; every match in one response."
    pros: "Matches R2 and R5; no new API shape."
    cons: "Large responses for broad terms."
  - id: B
    text: "A cap or paging on search results."
    pros: "Bounded responses."
    cons: "Contradicts R2 and R5 as written; introduces missing matches or pages the brief does not ask for."
raiser: product-manager
blocks: false
answer: "Option A, no cap and no paging. Reason: R2 and R5 already require every match in one request. Source: PRD R2, R5, Q2. Confidence: high on the rule; medium on sandbox size, which is unknown and does not change what is built. Non-blocking."
round: 1
```
