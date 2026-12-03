# Outline: sandbox-users-5033

Initiative id: sandbox-users-5033
Source of truth for this outline: the brief in the issue description. The item branch `lane/sandbox-users-5033` of `mandate-sandbox-meta` was named in the task but is not present in this workspace, so nothing in this outline was read from that branch.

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

## Problem (job)

Sandbox users can list items through the `/items` API, but they cannot find one specific item without scrolling the whole list. The job: when a sandbox user knows an item's name, they need to reach that item directly instead of scanning every entry.
Source: brief.

## Users (actors)

- Sandbox users. This is the only actor the brief names. They list items through the `/items` API today.
  Source: brief.
- Number of sandbox users is not stated. No other actor is named.
  Source: none; see Q5.

## Outcome

A sandbox user can find an item by its name through the existing `/items` service, without scrolling the full list.
Source: brief ("Let users search items by name ... find what they need quickly").

Constraint: the change stays inside the existing in-memory `/items` service. It adds no new storage.
Source: brief.

## Success measure (success-measure)

The brief sets no number or time target. Proposed checks, pending confirmation:

1. Given a set of seeded items, a search by an item's exact name returns that item. A test can check every seeded name.
2. A search for a name that matches no item returns no items and does not fail.
3. Time-to-find target ("quickly") is not set. See Q3.

Source: checks 1 and 2 are proposed by this outline (medium confidence). Check 3 is an open question.

## Out of scope (out-of-scope; non-goals)

- New storage or persistence of any kind. The `/items` service stays in-memory.
  Source: brief.
- Search by any field other than the item name.
  Source: brief names only "by name".
- Changes to how items are listed today.
  Source: assumption; the brief does not ask for list changes (medium confidence).
- User interface changes. The brief names only the `/items` API.
  Source: assumption (low confidence); see Q4.

## Decisions and open questions

| # | Question | Decision / proposed default | Reason | Source | Confidence |
|---|---|---|---|---|---|
| D1 | Enforcement profile (`mandate` or `github`) | `mandate` | The skill says both profiles produce the same artifacts. The brief names no profile. The handoff is read by Mandate. | Skill Inputs; issue handoff template | Low. Ask a person. |
| Q1 | Match rule: exact name, or partial text? Is case significant? | Not decided. Proposed default: partial match, case-insensitive. | "Find a specific item by name" does not say whether a partial name counts. | Brief (silent on this) | Low. Ask a person. |
| Q2 | When several items match, return all of them? | Proposed default: return all matches. | Nothing in the brief limits results to one item. | Assumption | Medium. Confirm with a person. |
| Q3 | What counts as "quickly"? | Not set. | The brief gives no time or step target, so no success threshold can be written. | Brief | Low. Ask a person. |
| Q4 | Is the UI in scope, or only the `/items` API? | Proposed default: API only. | The brief names only the `/items` API. | Brief (silent on UI) | Low. Ask a person. |
| Q5 | How many sandbox users are there, and are there any other actors? | Proposed default: sandbox users are the only actor. | The brief names only sandbox users. | Brief (silent on count) | Low. Ask a person. |

Q1, Q3 and Q4 change scope or the success test. They are carried forward as open questions and must be settled before the PRD is finalised. The outline does not decide them on anyone's behalf.
