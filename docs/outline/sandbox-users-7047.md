# Outline: sandbox-users-7047 — search items by name

## problem (job)

Sandbox users can list items through the `/items` API, but to find one specific item they have to read through the whole list. The job: find a known item quickly by its name.

Source: brief.

## users (actors)

Sandbox users who call the `/items` API to read items.

Assumption: the users are API callers. The brief names only the API, so no user interface is in scope. Confidence: medium.

## outcome

A sandbox user can search items by name through the existing `/items` service and receive the matching item or items, without scrolling the full list.

Observable change: a name search returns the item with that name in one request, where today the user has to page through the whole list.

Source: brief.

## out-of-scope (non-goals)

- New persistent storage. The brief allows no new storage; the feature stays within the existing in-memory `/items` service.
- Any change to the existing list behaviour of `/items`. Assumption: listing keeps working as it does today; the brief asks only for a new way to find an item. Confidence: medium; challenger to confirm.
- Search by any field other than name (for example, by description or by date). Excluded because the brief names only name. Confidence: medium.
- Any user-interface change. Assumption, as in Users. Confidence: medium.

## success-measure

Test-based, because the brief gives no baseline and no target number.

- For a seeded set of items, a search by each item's exact name returns that item in one request. Target: every seeded item is found by its name.
- A search with a name that matches no item returns an empty result rather than an error. Target: no error for a non-matching name.

Open: the brief has no baseline time or volume figure. A person should decide whether a time-to-find target is needed. Confidence in the test-based measure: medium.

## Open questions and assumptions

1. Match rule: exact match, or partial and case-insensitive match? The brief says "by name" and does not say. Left open; a person should decide. Confidence: low.
2. Multiple items with the same or overlapping names: return all matches? Assumed yes. Confidence: medium.
3. Size of the item list today. The brief does not say, so the value of search at scale is unknown.
4. Empty or whitespace-only name search: reject or return empty? Not decided.

## Decision log

| # | Decision | Reason | Source | Confidence |
|---|---|---|---|---|
| 1 | Outline id is `sandbox-users-7047`. | The issue names it; no id is invented. | Issue description | High |
| 2 | Enforcement profile is `mandate`. | The profile was not given. The item branch is in `mandate-sandbox-meta`, and the issue uses Mandate paths. The outline file is the same under either profile. | Issue description, branch name | Medium. Recommend a person confirm. |
| 3 | Kind is `initiative`. | The stamp default when no other kind is recorded. | Skill stamp table | Medium |
| 4 | Match rule left open. | The brief does not say exact or partial; choosing one changes the outcome. | Brief | Low. Ask a person. |
| 5 | Multiple matches all returned. | Follows from "find a specific item" without a stated ranking. | Brief, PM inference | Medium |
| 6 | Success measure is test-based. | No baseline or target in the brief. | Brief | Medium |
| 7 | "No new storage; existing in-memory `/items` service" kept as a stated constraint. | It is a boundary from the brief. How it is met is left to engineering. | Brief | High |

## Stamp

- contract-version: 3
- skill: write-outline
- skill-version: 3.0.0-rc.1
- profile: mandate
- kind: initiative
- repo: mandate-sandbox-meta
- role: product-manager
- model: claude-haiku-5-5 (recorded at run time)
