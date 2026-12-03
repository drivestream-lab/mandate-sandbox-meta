# Outline: sandbox-users-ce5e — Find items by name

## Stamp

```yaml
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.1
profile: mandate
kind: initiative
repo: mandate-sandbox-meta
role: product-manager
model: claude-haiku-5-5
```

## Job / problem

- Sandbox users can list items through the `/items` API, but they cannot find a specific item without scrolling the whole list. (Source: brief.)
- The job: when a sandbox user knows the name of an item, they want to locate that item directly, quickly.
- Who hurts: sandbox users, every time they need one item out of a long list. (Source: brief.)

## Actors / users

- Sandbox users: the people who use the `/items` API today to list items. (Source: brief. Confidence high.)
- The brief does not say how many sandbox users there are, how technical they are, or how many items the service holds. These are open questions (see below).

## Outcome

- A sandbox user can ask for items by name and get back the matching item without reading the whole list.
- Observable change: finding a named item no longer requires scrolling the full list. (Source: brief.)

## Non-goals / out-of-scope

- No new storage. The feature stays inside the existing in-memory `/items` service. (Source: brief, explicit constraint.)
- Searching by anything other than name (description, tags, owner, dates) is out of scope. (Source: brief says "by name". Confidence high.)
- Changing how the full item list is returned today is out of scope. The brief asks for a way to find items, not a change to listing. (Decision, see log. Confidence medium.)
- No new user interface. The brief describes the `/items` API as the access path. (Decision, see log. Confidence medium.)
- Fuzzy matching, typo tolerance and relevance ranking are out of scope for this initiative. (Decision, see log. Confidence low. Ask a person before write-prd.)

## Success measure

- Acceptance test someone can run: for every item in a test set held by the `/items` service, a search using that item's exact name returns that item. Pass means every item is found. (Measure derived from outcome. Confidence medium.)
- Partial-name behaviour is part of the test set: a search with part of a name returns every item whose name contains that part, under the matching rule chosen below.
- Business target (for example, a share of sandbox users who find items without scrolling) is not set by the brief. It needs a person. See open questions.

## Decision log

| # | Decision | Reason | Source | Confidence |
|---|---|---|---|---|
| D1 | Enforcement profile is `mandate`. | The run is driven from Mandate and Mandate reads the handoff. The outline is the same in both profiles, so this choice changes no artifact. | Issue text (handoff section); skill "Enforcement profiles". | Medium |
| D2 | Kind is `initiative`. | Skill default; the brief does not record a kind. | Skill "Stamp" table. | Medium |
| D3 | Repo is `mandate-sandbox-meta`. | This is the item's branch repo. | Issue text (item branch). | High |
| D4 | Search is on item name only. | The brief says "by name". | Brief. | High |
| D5 | The feature adds no storage and sits in the existing in-memory `/items` service. | Explicit brief constraint. | Brief. | High |
| D6 | Name matching is case-insensitive and partial (substring). | "Find what they need quickly" suggests users may remember only part of a name. The brief does not say whether matching is exact. | Brief (inferred). | Low. Ask a person. |
| D7 | Listing all items stays as it is today. | The brief asks for an added way to find items. | Brief (inferred). | Medium |
| D8 | No new user interface. | The brief names the API as the access path. | Brief (inferred). | Medium |

## Open questions for a person

These are not asked of a person by this skill. They are recorded here so that a person can answer them before `write-prd`.

1. Should name matching be exact or partial, and should it be case-sensitive? Recommended default: case-insensitive partial match (D6). Confidence low.
2. If several items share a name, should a search return all of them? Assumed yes. Not stated in the brief.
3. How many sandbox users are there, and roughly how many items does the service hold? The brief does not say, so no volume target is set.
4. What business target should the success measure carry? The brief gives none.
5. Is fuzzy matching or ranking wanted later? Excluded here (see non-goals). Confidence low.

## Handoff

Next stage: `outline`, then `write-prd`.
