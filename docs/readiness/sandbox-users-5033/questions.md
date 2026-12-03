# Question log: sandbox-users-5033 (candidate n=1, readiness visit 2)

Status: the four blocking questions are answered by a person. Answers come from the question card on MAN-42 (interaction `12773f0a-1f99-4410-96f0-4f5af770d4d9`, resolved 2026-12-03T13:10:06Z by user `JD2X8dEwXDB6Vdm0I3ymUYZ9YKFviH45`). Each answer selected the recommended option. Q3 and Q5 are non-blocking and remain unanswered.

Next step: `/write-prd` revise on candidate n=1 with these answers folded in. The PRD on disk still says PENDING, so handover is not yet yes.

Sources: `docs/prd/sandbox-users-5033/1.md`, sha256 `d11aa9b274bf36f8c2da9fa42fb96a7317bc7bc3d221376db71e379d66e3a080` (unchanged since visit 1). The file was read from a sibling isolated workspace (`abdc8311-9632-4933-989c-2758b1b64070`). It was not read from the `lane/sandbox-users-5033` branch, because no repository is authorized to this workspace.

Grilling is not installed in this workspace, so no grilling interview runs here.

## Q1 of 6: Match rule (exact or partial; case significant?)

- **raiser:** product-manager
- **blocks:** true
- **round:** 1 (candidate n=1)
- **PRD text:** "Match rule: exact name, or partial text? Is letter case significant?" (Open questions, Q1). R4: "PENDING Q1. The match rule is not decided."
- **scenario:** A sandbox user searches with a name whose case differs from the stored name, or with only part of a name.
- **example:** Stored item "Blue Widget". Searching "blue" returns nothing under exact matching. Searching "blue widget" returns it under exact, case-insensitive matching.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Exact name, case-sensitive | Simplest to test; no ambiguity | Users who do not remember exact case or full name get no result |
| **B** | Exact name, case-insensitive | Matches the job ("knows the name"); still easy to test (R1, R2) | Does not help when only part of the name is known |
| **C** | Partial, case-insensitive (outline default) | Most forgiving for users | Broader scope; more cases to test; R2 wording changes |

- **answer:** B, exact name, case-insensitive. Human answer from card `12773f0a`.

**Recommendation:** B
**Why:** The brief describes search by item name, and J1 is the exact-name journey. B meets that with the smallest testable rule.

## Q2 of 6: Several items match a search

- **raiser:** product-manager
- **blocks:** true
- **round:** 1 (candidate n=1)
- **PRD text:** R3 "All matching items are returned. PENDING Q2." Q2 proposed default "Return all matches", Medium confidence, "A person" decides.
- **scenario:** Two or more items share the searched name.
- **example:** Items "Blue Widget" and "blue widget" both exist. Searching "blue widget" returns both.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Return all matches | No item is hidden from a user looking for a name | Longer result when names collide |
| **B** | Return only the first match | Single, predictable result | Hides items; needs an ordering rule the PRD does not state |

- **answer:** A, return all matches. Human answer from card `12773f0a`.

**Recommendation:** A
**Why:** A user who searches a shared name needs to see all matches. B would need an ordering rule the PRD does not state.

## Q3 of 6: What counts as "quickly"

- **raiser:** product-manager
- **blocks:** false
- **round:** 1 (candidate n=1)
- **PRD text:** Job and Intent use "quickly". M3: "'Quickly' has no measure. It is not a success test until Q3 is answered."
- **scenario:** None of R1 to R8 depends on a time target.
- **example:** A PM wants a response-time target. Without one, no requirement changes.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | No time target; remove "quickly" from Intent | Honest about what is tested; no invented target | Intent wording is less specific |
| **B** | Set a numeric target (a person supplies it) | Testable | No basis in the brief for any number |

- **answer:**

**Recommendation:** A
**Why:** No requirement depends on speed, and the brief gives no number.

## Q4 of 6: Is the user interface in scope

- **raiser:** product-manager
- **blocks:** true
- **round:** 1 (candidate n=1)
- **PRD text:** Constraints: "The change is limited to the `/items` API. No user interface change. Source: outline assumption (low confidence), see Q4." Q4 proposed default "API only", Low confidence, "A person" decides.
- **scenario:** The PRD states the API-only limit as a constraint while Q4 is open.
- **example:** A sandbox user types a name into a search box on a web page. The PRD says nothing about that page.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | API only | Matches the brief; smallest change | Users without API access cannot search |
| **B** | API plus a UI search box | Usable without the API | New UI scope with no source in the brief |

- **answer:** A, API only. Human answer from card `12773f0a`.

**Recommendation:** A
**Why:** The brief names the `/items` API as the only surface.

## Q5 of 6: How many sandbox users, and are there other actors

- **raiser:** product-manager
- **blocks:** false
- **round:** 1 (candidate n=1)
- **PRD text:** Actors: "The number of sandbox users is not stated (open question Q5)." Q5 proposed default "Sandbox users are the only actor", Low confidence, "A person" decides.
- **scenario:** The count does not change any requirement. Other actors would change who sees what.
- **example:** An admin role can also list or search items. R1 to R8 say nothing about that role.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Sandbox users are the only actor | Matches the brief | Unverified; if wrong, a new question is needed |
| **B** | Other actors exist (a person names them) | Accurate if true | Adds requirements not yet written |

- **answer:**

**Recommendation:** A
**Why:** The brief names only sandbox users. A person should confirm during the next revision.

## Q6 of 6: Search term is empty or only spaces

- **raiser:** product-manager
- **blocks:** true
- **round:** 1 (candidate n=1)
- **PRD text:** R8: "A search term is empty or only spaces. | PENDING Q6. The result is not decided." Negative paths: "Empty or blank search term: R8 applies. PENDING Q6."
- **scenario:** A user submits a search with no text, or with only spaces.
- **example:** A search for "   " returns an empty result.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Empty result, no error | Same pattern as R2; no new error case | Looks like "no match" to the user |
| **B** | Returns the full item list | Gives the user a way to browse | Duplicates J4 listing |
| **C** | Returns an error | Tells the user the input was rejected | Adds an error path the PRD does not specify |

- **answer:** A, empty result, no error. Human answer from card `12773f0a`.

**Recommendation:** A
**Why:** It follows the R2 pattern. B duplicates R7. C adds a failure mode the brief does not ask for.

---

Blocking rows open: none. Non-blocking rows open: Q3, Q5.
