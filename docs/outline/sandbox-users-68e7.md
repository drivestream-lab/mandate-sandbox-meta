---
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.1
profile: mandate
kind: initiative
repo: mandate-sandbox-meta
role: product-manager
model: claude-haiku-5-5
---

# Outline: sandbox-users-68e7 — find an item by name

Source for every claim: the brief (issue document `in--brief`) unless marked as an assumption (A) or an open question (Q).

## job

When a sandbox user needs one specific item from `/items`, they want to get that item by its name, so they do not have to scroll the whole list to find it.

## problem

- Sandbox users can list items through the `/items` API but cannot find a specific item without scrolling the whole list. (brief)
- Scale is not known. A list long enough to make scrolling costly is implied by the brief, not measured. (Q1)

## users

- Sandbox users who list items through the `/items` API today and need to retrieve a single item. (brief)
- Frequency of lookups and list size are unknown. (Q1)

## actors

- Sandbox user: the only actor named in the brief. Can act by listing items today and, with this change, by searching items by name. (brief)
- A (medium confidence): the existing list access is the only access gate. No new role or permission is introduced. The brief names none.
- No administrator, item author, or other actor is named in the brief; none is assumed.

## outcome

When this ships, a sandbox user who knows an item's name can retrieve that item through `/items` without scrolling the full list. (brief)

Observable change: a name query on `/items` returns the matching item or items. The list behaviour without a query is not changed. (A, medium confidence)

## out-of-scope

- New storage of any kind. (brief: "no new storage")
- Any change outside the existing in-memory `/items` service. (brief: "keep it to the existing in-memory /items service")
- Searching by any field other than name. (brief asks for name only)
- Ranking, fuzzy matching, or typo tolerance. (A, low confidence; see Q2)
- Changes to how items are created, updated, or deleted. (A, medium confidence; not raised by the brief)
- Changes to list sorting or paging. (A, medium confidence)

## non-goals

Load-bearing exclusions, with the reason each one matters:

- No new storage. Keeps the item to a small, reversible change. A new store would bring its own data-ownership decisions, which the brief does not ask for.
- No change to the write paths. Keeps this item from quietly expanding into item management.
- No ranking or fuzzy matching. Those choices change what "found" means and need their own success measure. Excluding them stops a matching rule from being decided by default. (see Q2)

## success-measure

No baseline exists in the brief, so no numeric target is set here. Measurable checks that someone can run:

- T1: For an item whose name is N, a search for N returns that item. (derived from outcome)
- T2: A search for a name that matches no item returns an empty result, not an error. (A, medium confidence)
- T3: A list request with no query returns the same items as before the change. (A, medium confidence)

Business measure, pending a person: the time or number of requests a user needs to find a named item, compared with today's scroll-based lookup. Target and baseline are open (Q1).

## Decisions and assumptions

| # | Decision | Reason | Source | Confidence |
|---|---|---|---|---|
| D1 | Name search is the only new query behaviour. | Brief asks for search by name only. | brief | high |
| D2 | Matching rule assumed case-insensitive substring match on name. | Brief does not specify matching; this is the least surprising default for "find quickly". | assumption | low, ask a person (Q2) |
| D3 | When several items match, all matches are returned. | Brief says find "a specific item"; returning all matches avoids hiding items. | assumption | low, ask a person (Q2) |
| D4 | Search is reached through the same `/items` surface that users already use to list. | Brief says users list through the `/items` API. | brief | medium |
| D5 | No numeric success target is set. | No baseline or list size in the brief. Inventing one would be a fabricated fact. | brief | high |

## Open questions for a person

- Q1: What is a typical sandbox list size, how often do users look up a single item, and what time or effort target counts as success? These decide whether the success measure has a number.
- Q2: Confirm the matching rule (D2) and multi-match behaviour (D3). Ranking and fuzzy matching stay out of scope until this is decided.
