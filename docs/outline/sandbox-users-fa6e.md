# Outline: sandbox-users-fa6e

Source: the brief (issue document `in--brief`, written by a person). No other input was supplied, and no service catalogue was attached.

## Job and problem (job, problem)

Sandbox users who know an item's name cannot find that item quickly. They can list items through the /items API, but to find one specific item they must go through the whole list. The job: when a sandbox user knows (all or part of) an item's name, they can find the matching item directly.

- Source: brief.
- Challenge: the brief says "scrolling the whole list". That only hurts if the list is long. How many items a sandbox holds is unknown (open question Q2).

## Users and actors (users, actors)

- Users: sandbox users who list items through the /items API today. Source: brief.
- Actors: the same sandbox users. Search adds no new actor and no new kind of access. Whether all sandbox users share one permission level is unknown (assumption A2).

## Outcome

A sandbox user who types all or part of an item's name gets the matching items back in one request. They no longer have to read through the full list. The full list keeps working as it does today.

- Source: brief ("let users search items by name ... find what they need quickly").

## Out of scope (out-of-scope, non-goals)

Each exclusion is deliberate. Removing one changes what engineers would build.

- New storage, a database, or a persistent index. Search runs over the existing in-memory /items service. Source: brief ("no new storage"). Confidence: high.
- Persistence of items across restarts. The service is in-memory today and the brief does not ask to change that. Source: brief, by implication. Confidence: medium.
- Changing how items are created, changed, or deleted. Source: decision D6. Confidence: medium.
- Fuzzy matching, typo tolerance, ranking, and search over fields other than name. Source: decision D5. Confidence: medium.
- Changes to who may call /items or what they may see. Source: decision D6. Confidence: medium.
- A user-interface change. The brief names only the /items API. Source: decision D6, see open question Q1. Confidence: low.

## Success measure

Run these checks against the /items service with a known, seeded set of items. Each check is a pass or fail:

1. A search with a full item name returns that item.
2. A search with part of an item name returns every item whose name contains that part, ignoring letter case.
3. A search that matches nothing returns an empty result, not an error.
4. Listing all items with no search returns the same result as before this change.

The outcome is met when all four checks pass.

- Source: outcome above and decisions D1 to D4.
- Business target: the brief gives no number and no baseline (open question Q3). Confidence in the check set: medium.

## Decisions, assumptions and open questions

| ID | Type | Statement | Reason | Source | Confidence |
|---|---|---|---|---|---|
| D1 | Decision | Search matches the item name only. | The brief says "by name". | Brief | High |
| D2 | Decision | Matching is a case-insensitive partial match, and all matches are returned. | Users recall part of a name; an exact-only match would not help them. | Brief (inference) | Medium |
| D3 | Decision | Search is additive. The full list is unchanged. | The brief does not ask to change listing. | Brief | Medium |
| D4 | Decision | A search with no match returns an empty result. | A normal "nothing found" case should not look like a failure. | Inference | Low. Recommend run-readiness grills this. |
| D5 | Decision | No ranking, fuzzy matching, or search over other fields. | Scope limited to name search. | Brief | Medium |
| D6 | Decision | Who may call /items, item create, update and delete, and any UI are unchanged. | The brief asks only for search. | Brief (inference) | Medium |
| D7 | Decision | Profile is `mandate`. | The issue is delivered through Mandate and Mandate routes the walk. | Issue text | Medium |
| A1 | Assumption | An item has a name that users know. | The brief says "find by name". | Brief (inference) | Medium |
| A2 | Assumption | All sandbox users can search as they can list today. | No permission difference is stated. | Brief (inference) | Medium |
| Q1 | Open question | Do sandbox users reach items only through the API, or also through a UI? Recommended: API only. | "Scrolling" suggests a view, but the brief names only the API. | Brief | Low |
| Q2 | Open question | How many items does a typical sandbox hold? Recommended: no result cap in this initiative. | Needed to judge "quickly" and whether a cap or paging is needed. | None supplied | Low |
| Q3 | Open question | Is there a numeric target or baseline for lookup time or success? Recommended: use the four checks above as the measure. | No number or baseline in the brief. | None supplied | Low |

## Stamp

| Field | Value |
|---|---|
| contract-version | 3 |
| skill | write-outline |
| skill-version | 3.0.0-rc.1 |
| profile | mandate |
| kind | initiative |
| repo | mandate-sandbox-meta |
| role | product-manager |
| model | claude-haiku-5-5 |
