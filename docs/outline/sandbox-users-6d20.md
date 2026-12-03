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

# Outline: sandbox-users-6d20 - Find items by name

Sources: the brief (issue document `in--brief`) unless a row says otherwise. Decision IDs (D) and open question IDs (Q) are defined below.

## job (problem)

Sandbox users can list items through the /items API, but they cannot find a specific item without scrolling the whole list. The job to be done is to locate one known item quickly. (Brief)

## actors (users)

Sandbox users, the people who use /items in the sandbox. The brief names no other actor. (Brief; D7)

## outcome

A sandbox user who knows an item's name can retrieve that item through /items directly, without scrolling the full list. (Brief)

## out-of-scope

- New storage of any kind. Search runs on the existing in-memory /items service only. (Brief; D5)
- Matching on any field other than the item name. (Brief: "by name"; D4)
- Fuzzy, typo-tolerant or relevance-ranked matching. Not requested. (D4)
- Any change to how the unfiltered item list behaves today. (D6)

## non-goals

These exclusions are load-bearing. Without them, the PRD could justify a result the brief rules out:

- Without the no-new-storage exclusion, the PRD could add a persistence or index layer that the brief forbids.
- Without the name-only exclusion, two engineers could build different search features (fields, fuzzy matching), and the success test below would not match what was built.
- Without the unchanged-list exclusion, existing callers could see different results from /items with no search term.

## success-measure

The brief contains no numeric target. This outline proposes a test that anyone can run against the in-memory /items service:

1. Seed the service with items that have known names. Search with the exact name of one item. Expected: that item is returned.
2. Search with a term that matches no item. Expected: an empty result, not an error.
3. Call the unfiltered list. Expected: the same result as before the change. (D6)

A business target, such as the share of users who find an item or the time to find one, is not in the brief and is not assumed here. See Q6.

## Decisions

| ID | Decision | Reason | Source | Confidence |
|---|---|---|---|---|
| D1 | Profile is `mandate` | Item branch is in `mandate-sandbox-meta`; no profile was given as input | Item branch named in the issue | Medium |
| D2 | Kind is `initiative` | No recorded kind was given; skill default | write-outline Stamp table | Medium |
| D3 | Model recorded as `claude-haiku-5-5` | This run's model | Runtime environment | High |
| D4 | Search matches on the item name only; fuzzy and ranked matching excluded | The brief names only the name | Brief | High |
| D5 | No new storage; search stays in the existing in-memory /items service | Stated constraint | Brief | High |
| D6 | The unfiltered item list keeps its current behaviour | The brief asks to add search, not to change listing. This is an inference | Brief (inferred) | Medium |
| D7 | The only actors are sandbox users | The brief names no other actor | Brief | Medium |

## Open questions

Each row gives the default the PRD should assume until someone answers. Q1, Q2 and Q6 block the PRD's success measure. A person should answer them before `write-prd` is finalised. The outline itself is complete without them.

| ID | Question | Default until answered | Confidence | Who should answer |
|---|---|---|---|---|
| Q1 | What is an item's "name": a field that exists today, or a new one? | Use the existing name field if one exists | Low | Person (product owner) |
| Q2 | Is matching exact, case-insensitive, or substring? | Case-insensitive substring match | Low | Person (product owner) |
| Q3 | When several items match, what is returned and in what order? | All matches, in the order the list already uses | Low | PRD challenger |
| Q4 | Does an empty search term return the full list? | Yes, the same as today | Medium | PRD challenger |
| Q5 | Is search an option on the existing list call, or a separate route under /items? | An option on the existing list call; the list is unchanged when no term is given | Low | PRD challenger |
| Q6 | What numeric target defines success? | None assumed; the PRD must not invent one | Low | Person (business owner) |
| Q7 | What item volume must in-memory search handle? | Sandbox scale; no number assumed | Low | Person (product owner) |
