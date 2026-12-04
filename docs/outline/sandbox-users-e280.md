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

# Outline: sandbox-users-e280 — search items by name

Source: brief (issue document `in--brief`, written by a person). Item branch: `lane/sandbox-users-e280`.

## Problem (job)

Sandbox users can list items through the /items API, but cannot find one specific item without scrolling the whole list. The job to be done: when a user knows an item's name, they locate that item quickly. (Brief.)

## Users (actors)

- **Sandbox users** call the /items API in the sandbox. They are the only actors the brief names. (Brief.)
- Assumption A1: no other actor, such as admins or other integrations, is in scope. Confidence: medium.

## Outcome

A sandbox user who knows an item's name finds that item without scrolling the full /items list. (Brief, restated as an observable change.)

## Success measure

The brief gives no numeric target and no baseline. Success is measured by these checks, which someone can run:

1. Given a set of items, a search for the exact name of one item returns that item.
2. A search for a name that matches no item returns an empty result, not an error.
3. A search with no name term returns the same list as today's /items list.
4. A search for part of a name returns the items whose names contain it (decision D4).

Open question Q1 (for run-readiness to grill): which adoption or time-to-find target does the owner want? The checks above stand as the measure until Q1 is answered.

## Out of scope (non-goals)

Load-bearing exclusions:

- **No new storage.** Search runs on the existing in-memory /items service. (Brief. Confidence: high.)
- **No search by fields other than name**, such as description, tags or owner. (Brief says "by name". Confidence: high.)
- **No ranking, fuzzy or typo-tolerant matching, and no pagination of results.** Assumption A2: excluded to keep this step to name lookup. (My call. Confidence: medium.)
- **No change to the unfiltered /items list.** Assumption A3: it stays as it is. (My call. Confidence: medium.)
- **No writing, editing or deleting of items.** Assumption A4: the brief asks only for finding items. (Brief. Confidence: high.)

## Challenges to the brief

- "Quickly" has no number. See Success measure and Q1.
- "By name" does not say whether matching is exact or partial, or whether it is case-sensitive. See D4 and Q3.
- The brief names the /items API as the existing surface but does not say whether search is an API option or a user-facing screen. See Q2.
- The service is in-memory, so the items and any search depend on that service's lifetime. The brief accepts this; it is recorded here and not changed.
- Two items may share a name. The brief is silent. See D5.

## Decisions and assumptions

| ID | Question | Decision | Reason | Source | Confidence |
|---|---|---|---|---|---|
| D1 | Enforcement profile | mandate | The item is run by Mandate and its brief is attached by Mandate | Issue description (Inputs); skill Enforcement profiles | medium |
| D2 | Kind | initiative | No kind is recorded for this item; skill default | Skill Stamp table | medium |
| D3 | Search surface | Existing /items API only; no new user screen | The brief names only the /items service | Brief | medium (see Q2) |
| D4 | Match rule | Case-insensitive partial match on name | The user may not remember the full name, so partial matching meets "find quickly"; exact-only is the narrower reading | Brief (my reading) | low (see Q3) |
| D5 | Several items share a name | Return all matches | Dropping matches would hide items the user is looking for | My call | medium |
| D6 | Search with no name term | Same result as today's list | Keeps current behaviour; matches success check 3 | My call | medium |
| D7 | Search with no match | Empty result, not an error | "No such name" is a normal answer | My call | medium |
| D8 | Success target | The four checks above, until the owner gives a number | The brief sets no target | Brief (silent) | low (see Q1) |

## Open questions for run-readiness

- **Q1, success target.** What number or test does the owner use to call this successful? Recommended default: the four checks in Success measure.
- **Q2, search surface.** Is search an API option only, or also a user-facing screen? Recommended default: API only, as the brief names only /items.
- **Q3, match rule.** Exact or partial match, and case-sensitive or not? Recommended default: case-insensitive partial match (D4). Confidence: low.
