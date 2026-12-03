# Question log: sandbox-users-68e7, candidate n=1, round 1

Grilling: not installed on this tree (no `.harness/skills/grilling/SKILL.md`).

Status: **Q2 and Q3 answered** by a person (interaction f7e45752, resolved 2026-12-03 13:50 UTC). Q1 is open and non-blocking. Q4 was answered by the PM challenger.

Next step: `/write-prd` **revise** candidate n=1 so it folds in Q2 and Q3. `/sign-gate prd` and promote stay held until the revised candidate is run through readiness again.

---

## Q1: Business success measure

| Field | Value |
|---|---|
| question | What is a typical sandbox list size, how often do users look up one item, and what counts as success? |
| scenario | The PRD's success-measure section has no number: "Baseline and target are open (Q1). No number is set." |
| example | "Success: a sandbox user finds a named item in one `/items` request, measured against a baseline of [N] items and [M] lookups per week." The brackets are for the PM to fill with real figures. |
| raiser | product-manager |
| blocks | false. Changes no built behaviour. The PRD's own "blocks" label means it blocks the numeric target, not the build. |
| answer | (empty: business numbers need a person) |
| round | 1 |

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Set a numeric target now, from figures the PM supplies | Testable business measure | Needs real list-size and frequency data nobody has provided |
| **B** | Keep the measure qualitative until real figures exist | Invents no fact (PRD D5) | No numeric bar to judge success against yet |
| **C** | Drop the business measure; keep only the checks T1 to T4 | Smallest PRD | Loses the "find quickly" intent as a measurable outcome |

**Example to paste:** "Business measure: time or request count for a sandbox user to find a named item, compared with today's scroll lookup. Target: to be set once list size and lookup frequency are known."

**Recommendation:** B
**Why:** The PRD refuses to invent a baseline (D5). A qualitative measure keeps that rule and does not hold up the build.

---

## Q2: Which names match, and what happens when several items match?

| Field | Value |
|---|---|
| question | When a sandbox user searches `/items` by name, which items count as a match, and do all matches come back? |
| scenario | A user searches `/items` with a name. R2 (case-insensitive substring) and R3 (all matches returned) were both marked "(A, low confidence; Q2)". |
| example | Items: "Blue Mug", "Mug", "Blue Mug XL". Search "Blue Mug" returns "Blue Mug" only. Search "mug" returns "Mug" only. |
| raiser | product-manager |
| blocks | true (now answered). It changed which items come back. |
| answer | **A**: exact name match, case-insensitive, all matches returned. A search returns every item whose whole name equals the search term, ignoring case. A partial name returns no items. Source: person, interaction f7e45752 (resolved by user JD2X8dEwXDB6Vdm0I3ymUYZ9YKFviH45). This supersedes draft R2 and R3, which used substring matching. |
| round | 1 |

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Exact name, case-insensitive, all matches returned | Predictable. No surprise hits. Fits J1 ("knows an item's name"). | A partial name finds nothing. |
| **B** | Case-insensitive substring, all matches returned (the draft's D2 and D3) | Forgiving. Finds an item from part of its name. | Broad. Short names match many items. |
| **C** | Case-insensitive substring, first match only | One result, simple to show | Hides other matches |

**Example to paste:** "Name matching is an exact, case-insensitive comparison of the whole item name. A search returns every item whose name equals the search term, ignoring case. A partial name returns no items."

**Recommendation:** A
**Why:** J1 starts from a user who already knows the item's name, and A is the smallest matching rule that serves that journey. The person chose A.

---

## Q3: What does a name search return when the name is empty or only spaces?

| Field | Value |
|---|---|
| question | When the name is empty or only whitespace, should `/items` return the full list, an empty result, or an error? |
| scenario | A user submits a blank name to the search. PRD N2: "The brief does not say what this returns." |
| example | `/items` with an empty name, and `/items` with a name of two spaces. Under option B both return the full list. |
| raiser | product-manager |
| blocks | true (now answered). It set a visitor-visible result that the spec would otherwise have had to guess. |
| answer | **A**: an empty result, the same as a search that matches nothing. A blank or whitespace-only name returns an empty set of items, not an error and not the full list. Source: person, interaction f7e45752 (resolved by user JD2X8dEwXDB6Vdm0I3ymUYZ9YKFviH45). |
| round | 1 |

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Empty result, the same as a search with no match | One rule for "no match". A blank search never dumps the full list. | A blank name looks like "nothing found" to a user who made a typo. |
| **B** | Full list, as a plain list does today | Blank means "no filter". No new rule. | A blank search returns the scroll-list the feature exists to avoid. |
| **C** | Refuse the request with an error | Tells the caller the input is wrong | Adds an error path the brief does not name. |

**Example to paste:** "A search whose name is empty or only whitespace returns an empty set of items, the same as any search that matches nothing."

**Recommendation:** A
**Why:** It keeps one rule for "no match" (N1). The person chose A.

---

## Q4: In what order do search results come back?

| Field | Value |
|---|---|
| question | When several items match, what order do the results come back in? |
| scenario | R3 says all matches are returned. The PRD does not state their order. |
| example | List order today: "Zeta mug", "Mug", "Blue mug". Search "mug" under option A returns "Zeta mug", "Mug", "Blue mug". |
| raiser | product-manager |
| blocks | false. The order follows from NG4 and NG6, so a spec writer would not need to guess it. |
| answer | **A**. Same order as the unfiltered `/items` list. Source: PRD NG6 ("no change to list sorting or paging") and NG4 ("no ranking"). Confidence: medium. Inferred from the PRD, not stated in the brief. Answered by PM challenger (agent). |
| round | 1 |

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Same order as the unfiltered list | No new rule. Matches NG6. | An exact match can sit below partial matches. |
| **B** | Alphabetical | Predictable for people | Changes the order the list already uses, which NG6 rules out |
| **C** | Best match first | The most likely item shows first | Is ranking, which NG4 excludes |

**Example to paste:** "Search results keep the same order as the unfiltered `/items` list."

**Recommendation:** A
**Why:** NG6 keeps list ordering unchanged and NG4 rules out ranking, so A is the only option the PRD already allows.
