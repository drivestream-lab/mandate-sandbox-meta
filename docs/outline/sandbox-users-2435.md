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

# Outline: sandbox-users-2435

Source of the ask: brief (issue document `in--brief`, written by a person).

## Problem (job)

Sandbox users can list items through the /items API, but they cannot find one specific item without scrolling the whole list. The job is: a sandbox user knows the name of an item and needs to get to that item quickly. Today the only path is to list everything and look. [Source: brief]

## Users (actors)

- **Sandbox users.** People working in the sandbox who call the /items API. [Source: brief]
- No other actor is named in the brief. Whether other callers of /items exist is an open question (Q4).

## Outcome

When this ships, a sandbox user who knows an item's name can find that item through the /items service without listing the whole collection. [Source: brief, "Let users search items by name, so they can find what they need quickly."]

## Out-of-scope (non-goals)

Load-bearing exclusions. Each one stops scope from growing.

- **New storage or persistence of any kind.** The change stays in the existing in-memory /items service. [Source: brief, "no new storage"]
- **Search by any field other than name.** [Source: brief names name only]
- **Fuzzy matching, ranking, relevance ordering, or typo correction.** Not asked for. Excluding them keeps "find by name" a small, testable behaviour. [Assumption, medium confidence; see D1 and Q2]
- **Search across other resources.** The brief covers items only. [Assumption, medium confidence]
- **A new user interface.** The brief describes an API problem. [Assumption, medium confidence; see Q4]

## Success measure

Measured by tests that someone can run. No numeric target is in the brief, so none is set here (see Q3).

1. Given a set of items with known names in the in-memory /items service, a search by one item's name returns that item. The caller does not page through the full list. [Source: outcome above]
2. A search with a name that matches no item returns an empty result, not an error. [Assumption, medium; see D4]
3. A list request with no name criterion returns the same result as today. The existing list behaviour is unchanged. [Assumption, medium; see D3]

## Decisions and assumptions

For each open point, the decision taken, why, its source, and confidence.

| ID | Decision | Reason | Source | Confidence |
|---|---|---|---|---|
| D1 | Name matching is case-insensitive. Whether it is an exact match or a substring match is left open (Q2). | "Find a specific item" suggests a near-exact match. Case should not block a user. | Brief (intent); assumption | Medium |
| D2 | If several items share a name, the search returns all of them. | The brief gives no rule for duplicates. Hiding matches would hide items. | Assumption | Medium |
| D3 | A list request with no name criterion keeps today's behaviour. | The brief adds search. It does not change listing. | Brief (additive scope); assumption | Medium |
| D4 | A name with no matches returns an empty result, not an error. | Same reason as D3: no match is a normal answer to a search. | Assumption | Medium |
| D5 | The search is a feature of the existing in-memory /items service. No storage change. | Stated in the brief. | Brief | High |
| D6 | Scope is limited to name search. | Stated in the brief. | Brief | High |
| D7 | Profile is `mandate`. | This run is under Mandate. The skill allows `mandate` or `github`. | Run input | Medium |
| D8 | Kind is `initiative`. | Default kind for this skill. | Skill stamp | Medium |

## Open questions

These are for run-readiness to challenge. Each one is a point where a wrong guess would change what gets built.

- **Q1. Does each item in /items have a name field today?** The brief assumes yes. No repository is attached to this run, so it cannot be checked here.
- **Q2. Exact match or substring match?** Affects whether a partial name finds an item (D1).
- **Q3. Is there a success target beyond the tests above?** For example, a response-time limit, or a share of sandbox users who find their item. The brief gives none, and none is invented here.
- **Q4. Who else calls /items, and is there a user interface for sandbox users?** Affects the actors section and the new-UI non-goal.
- **Q5. What should a name search with no match return?** D4 assumes an empty result. A not-found response would be a different contract.
