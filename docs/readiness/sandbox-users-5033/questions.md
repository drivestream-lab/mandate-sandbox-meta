# Question log: sandbox-users-5033 (round 1, candidate n=1)

Grilling is not installed in this workspace, so no answers are filled here. The PM answers each row in the `answer:` field, then the next run-readiness visit picks up from there. Blocking rows must be answered before `/write-prd` revise, any `n>1` draft, promote, or `/sign-gate prd`.

Sources: `docs/prd/sandbox-users-5033/1.md` (sha256 d11aa9b274bf36f8c2da9fa42fb96a7317bc7bc3d221376db71e379d66e3a080). The file was read from a sibling isolated workspace, not from the `lane/sandbox-users-5033` branch, which is not a git checkout here.

## Q1 of 6: Match rule (exact or partial, case-sensitive or not)

- **raiser:** product-manager
- **blocks:** true
- **round:** 1
- **PRD text:** "Match rule: exact name, or partial text? Is letter case significant?" (Open questions, Q1). R4 says "PENDING Q1. The match rule is not decided."
- **scenario:** A sandbox user searches with a name whose case differs from the stored name, or with only part of a name.
- **example:** Stored item "Blue Widget". Searching "blue" returns it under partial and case-insensitive matching, and returns nothing under exact matching.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Exact name, case-sensitive | Simplest to test; no ambiguity | Users who do not remember exact case or full name get no result |
| **B** | Exact name, case-insensitive | Matches the job ("knows the name"); still easy to test (R1, R2) | Does not help when only part of the name is known |
| **C** | Partial, case-insensitive (outline default) | Most forgiving for users | Broader scope; more cases to test; changes R2 wording (empty result becomes "no partial match") |

- **answer:**

**Recommendation:** B
**Why:** The brief describes search by item name, and J1 is the exact-name journey. B meets that with the smallest testable rule. Partial matching (C) can be added later if the person decides it is needed.

## Q2 of 6: Several items match a search

- **raiser:** product-manager
- **blocks:** true
- **round:** 1
- **PRD text:** R3 "All matching items are returned. PENDING Q2." Q2: "When several items match, return all of them?" Proposed default in the PRD: "Return all matches", Medium confidence, "A person" decides.
- **scenario:** Two or more items share the searched name (possible under case-insensitive or partial matching).
- **example:** Items "Blue Widget" and "blue widget" both exist. Searching "blue widget" returns both, or only the first one.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Return all matches | No item is hidden from a user looking for a name; matches the PRD proposal | Longer result when names collide |
| **B** | Return only the first match | Single, predictable result | Hides items the user may need; ordering becomes a new unstated rule |

- **answer:**

**Recommendation:** A
**Why:** A user who searches a name shared by several items needs to see all of them to reach the one they want. B would require an ordering rule that the PRD does not state.

## Q3 of 6: What counts as "quickly"

- **raiser:** product-manager
- **blocks:** false
- **round:** 1
- **PRD text:** Job and Intent use "quickly". M3: "'Quickly' has no measure. It is not a success test until Q3 is answered."
- **scenario:** None of R1 to R8 depends on a time target. The word appears only in narrative sections.
- **example:** A PM wants a response-time target. Without one, no requirement changes.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | No time target; remove "quickly" from Intent | Honest about what is tested; no invented target | The Intent wording is less specific |
| **B** | Set a numeric target (person supplies it) | Testable | No basis in the brief for any number |

- **answer:**

**Recommendation:** A
**Why:** No requirement depends on speed, and the brief gives no number. The writer should drop the word, or a person should supply a target.

## Q4 of 6: Is the user interface in scope

- **raiser:** product-manager
- **blocks:** true
- **round:** 1
- **PRD text:** Constraints: "The change is limited to the `/items` API. No user interface change. Source: outline assumption (low confidence), see Q4." Q4 in the open-questions table: "Is the user interface in scope, or only the `/items` API?" Proposed default: "API only", Low confidence, "A person" decides.
- **scenario:** The PRD states the API-only limit as a constraint, while Q4 is still open.
- **example:** A sandbox user types a name into a search box on a web page. The PRD says nothing about that page. The spec writer would have to guess whether it exists.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | API only | Matches the brief, which names the `/items` API; smallest change | Users without API access cannot search |
| **B** | API plus a user interface search box | Usable by people who do not call the API | New UI scope with no source in the brief |

- **answer:**

**Recommendation:** A
**Why:** The brief names the `/items` API as the only surface, and the PRD constraint already says so. B adds scope the brief does not mention. The constraint should stay labelled as open until a person confirms it.

## Q5 of 6: How many sandbox users, and are there other actors

- **raiser:** product-manager
- **blocks:** false
- **round:** 1
- **PRD text:** Actors: "The number of sandbox users is not stated (open question Q5)." Q5 proposed default: "Sandbox users are the only actor", Low confidence, "A person" decides.
- **scenario:** The count does not change any requirement. Other actors would change who sees what, so a person should confirm the actor list.
- **example:** An admin role can also list or search items. R1 to R8 say nothing about that role.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Sandbox users are the only actor | Matches the brief | Unverified; if wrong, a new question is needed |
| **B** | Other actors exist (person names them) | Accurate if true | Adds requirements not yet written |

- **answer:**

**Recommendation:** A
**Why:** The brief names only sandbox users. The count is not needed to build the feature. A person should confirm the actor list during the next revision.

## Q6 of 6: Search term is empty or only spaces

- **raiser:** product-manager
- **blocks:** true
- **round:** 1
- **PRD text:** R8: "A search term is empty or only spaces. | PENDING Q6. The result is not decided." Q6: "What happens when the search term is empty or blank?" Proposed default: "None set." Negative paths: "Empty or blank search term: R8 applies. PENDING Q6."
- **scenario:** A user submits a search with no text, or only spaces.
- **example:** A search for "   " returns every item, returns nothing, or returns an error.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Empty result, no error | Same pattern as R2; no new error case | Looks like "no match" to the user |
| **B** | Returns the full item list | Gives the user a way to browse | Duplicates J4 listing; blurs search and listing |
| **C** | Returns an error | Tells the user the input was rejected | Adds an error path the PRD does not specify |

- **answer:**

**Recommendation:** A
**Why:** It follows the R2 pattern (empty result, no failure). B duplicates the listing behaviour in R7. C adds a new failure mode that nothing in the brief asks for.

---

Blocking rows open: Q1, Q2, Q4, Q6. Non-blocking rows open: Q3, Q5. Round 1 answers are not filled.
