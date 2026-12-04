---
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.6
profile: mandate
kind: initiative
repo: mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# INIT-MANDATE-001: Search items by name on /items

## problem

Sandbox users can list every item through the /items API, but they cannot find one specific item without scrolling the whole list. (Source: brief.)

## job

Find a specific item on the /items service without scrolling the full list. Actor: sandbox user.

Shapes considered for this job:

- Exact name match: the query must equal the item name. Not chosen. It fails users who do not know the full name.
- Case-insensitive substring match on the item name, on the existing /items service. Chosen (Q1, answer B). It finds an item from part of its name and adds no storage.
- No build: keep the full list. Not chosen. It leaves the job undone.

The brief's solution (search by name) and the job agree, so no fork needed a stop.

## actors

- Sandbox users: they list and search items through the /items API. They can act (C4).
- Left out by the brief, and checked: other API clients that call /items see the same items, so a search returns nothing they cannot already list. The sandbox-svc team (mandate-sandbox-devs, per the service catalogue) maintains the service and is affected by any change to it. The brief does not say whether the list is scoped per user. Assumed: all sandbox users see the same items.

## users

Sandbox users, as above.

## outcome

A sandbox user can search items by part of their name through the existing /items API and receive the matching items, with no new storage.

## out-of-scope

- No new storage or database. The in-memory /items service only.
- No change to list behaviour for requests that do not search.
- No UI. The search is part of the API only.
- No exact-only lookup, ranking, or fuzzy or typo matching. None was asked for.
- No new data flow. Search text is not kept beyond the request, and the count is taken from search responses (Q2).

## non-goals

Same as out-of-scope. Load-bearing exclusions: no new storage (brief) and no new data flow (Q2).

## success-measure

- Outcome for the actor: sandbox users find an item by part of its name.
- Counted: name searches on /items that return at least one item.
- Threshold: at least 80% of name searches.
- Window: 14 days from release.
- Where the count lands: it is taken from search responses, so it needs no new store or destination. Who reads the count and how is a seam for the PRD.
- Answer: Q2, option B.

## why-now

No trigger. The brief gives no date or event. If nothing ships, sandbox users keep scrolling the full list. Harm: low, to sandbox users.

## kill-assumption

Fails if fewer than 50% of name searches on /items return at least one item over 14 days.

Evidence status of the brief's main claim (users cannot find an item without scrolling): assumed. The brief states it without observation.

Checkable fact before the PRD gate: items in the existing /items service carry a name field the search can match. Nobody has checked it. It is parked to mandate-sandbox-devs, due by the PRD gate. If the answer is no, the shape falls back to no build and returns to the PM.

Answer: Q2, option B.

## adjacent

None. No live PRD exists in `docs/prd/` (the folder holds only a placeholder), and the service catalogue (`config/service-catalog-drivestream-lab.yaml`) lists no constraint this initiative touches.

## challenge

| Check | Verdict | Q | Evidence |
|---|---|---|---|
| C1 Job, not solution | settled | - | One job (find an item) stated without the solution words; search by name is named as one way. |
| C2 Why now | settled | - | No trigger in the brief; harm low, to sandbox users. |
| C3 Solution vs job fork | asked | Q1 | Three shapes: exact, substring, no build. Answer B. |
| C4 Actors can act | settled | - | Sandbox users act; no exposure, since search returns only what list already returns; no data kept beyond the request. |
| C5 Non-goals and adjacent PRDs | settled | - | No live PRD; catalogue has no touched constraint. |
| C6 Kill assumption | asked | Q2 | Kill: under 50% in 14 days. Main claim assumed; name-field fact parked. |
| C7 Success measurable | asked | Q2 | Success: 80% of searches return an item in 14 days, counted from responses. |

## questions

### Q1 of 2 — Shape of the name search on /items   (checks: C3)

Which shape should "find an item by name" take on the existing /items service?

**When:** Sandbox users can list every item through the /items API but cannot find one item without scrolling the whole list. The brief asks for search by name but does not say how strict the match is. That is a product choice (shape, a must-ask under C3), so the brief cannot settle it.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Exact name match: the query must equal the item name | Simple, predictable, cheap to build | The user must know the full name; a partial memory finds nothing |
| **B** | Case-insensitive substring match on the item name, on the existing /items service | Finds an item from part of its name; one endpoint, no new storage | A short query can match several items, so the user may still scroll a shorter list |
| **C** | No build: keep the full list and leave the job undone | Zero cost, zero risk | Sandbox users keep scrolling; the job stays unsolved |

**Example to paste:** "Sandbox users can search items by name through the existing /items API. The search matches part of the name, ignoring case, and returns the matching items. No new storage is added."

**Recommendation:** B
**Why:** B solves the job with one endpoint and no new storage, and a user who remembers part of a name can still find it. A is cheaper but fails users who do not know the full name; C leaves the job undone.

**Answer (PM, Q1):** B: Case-insensitive substring match on the item name, on the existing /items service. Finds an item from part of its name; one endpoint, no new storage. Cons accepted: a short query can match several items.

### Q2 of 2 — Success and kill thresholds for name search   (checks: C6, C7)

What count and threshold show that name search works, and at what level should it be judged a failure?

**When:** Q1 is settled: B, a case-insensitive substring match on the existing /items service, with no new storage. The brief says users should "find what they need quickly" but gives no count, threshold or window. Only the PM can set the number that defines success (C7) and the failure line (C6). The count may also need a log of searches, which would be a new data flow and a separate question.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Success: at least 90% of name searches return the item the user wanted, over 14 days. Kill: under 60% over 14 days | Strict signal of real success | The server cannot see which item the user wanted, so this needs a new record of what users pick |
| **B** | Success: at least 80% of name searches return at least one item, over 14 days. Kill: under 50% over 14 days | Counted from responses alone; no new data flow | A result is not proof the user found what they wanted |
| **C** | The PM supplies its own count, threshold and window | Numbers owned by the PM | The question stays open until the PM replies |

**Example to paste:** "Success: at least 80% of name searches on /items return at least one item within 14 days of release. Kill: under 50% over the same 14 days. Counted from search responses; no new data stored."

**Recommendation:** B
**Why:** B can be counted from responses with no new storage or data flow, so it fits the brief's constraint; A needs a record that does not exist and would add a data flow to decide separately.

**Answer (PM, Q2):** B: Success: at least 80% of name searches return at least one item, over 14 days. Kill: under 50% over 14 days. Counted from search responses; no new data stored. Cons accepted: a result is not proof the user found what they wanted.

## manifest

```json
{
  "id": "INIT-MANDATE-001",
  "status": "complete",
  "read": ["brief", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "find-item", "actor": "sandbox user"}
  ],
  "shapes": [
    {"name": "exact-name-match", "jobs": ["find-item"], "verdict": "not-chosen"},
    {"name": "substring-name-match", "jobs": ["find-item"], "verdict": "chosen", "q": "Q1"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "at least 80% of name searches return at least one item, 14 days", "q": "Q2"},
    {"for": "kill", "value": "under 50% of name searches return at least one item, 14 days", "q": "Q2"}
  ],
  "parked": [
    {"check": "C6", "fact": "items in the existing /items service carry a name field the search can match", "who": "mandate-sandbox-devs", "by": "prd gate", "if_no": "shape falls back to no-build and returns to the PM"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"}, "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"}, "C4": {"verdict": "settled"},
    "C5": {"verdict": "settled"}, "C6": {"verdict": "asked", "q": "Q2"},
    "C7": {"verdict": "asked", "q": "Q2"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"],
     "question": "Which shape should find-an-item-by-name take on the existing /items service?",
     "scenario": "Sandbox users can list every item but cannot find one without scrolling. The brief asks for search by name but not how strict the match is; a product choice only the PM can make.",
     "options": [
       {"id": "A", "text": "Exact name match: the query must equal the item name", "pros": "Simple, predictable, cheap to build", "cons": "User must know the full name"},
       {"id": "B", "text": "Case-insensitive substring match on the item name, on the existing /items service", "pros": "Finds items from part of a name; one endpoint, no new storage", "cons": "Short queries can match several items"},
       {"id": "C", "text": "No build: keep the full list and leave the job undone", "pros": "Zero cost, zero risk", "cons": "Sandbox users keep scrolling; job unsolved"}
     ],
     "recommendation": "B — one endpoint, no new storage, and partial names still find the item",
     "answer": "B — Case-insensitive substring match on the item name, on the existing /items service"},
    {"id": "Q2", "checks": ["C6", "C7"],
     "question": "What count and threshold show that name search works, and at what level is it a failure?",
     "scenario": "Q1 is settled as B. The brief gives no count, threshold or window; only the PM can set the success and kill numbers. The count must not need a new data flow.",
     "options": [
       {"id": "A", "text": "Success: 90% of searches return the wanted item; kill under 60%; 14 days", "pros": "Strict signal", "cons": "Server cannot see the wanted item; needs a new record"},
       {"id": "B", "text": "Success: 80% of searches return at least one item; kill under 50%; 14 days", "pros": "Counted from responses, no new data flow", "cons": "A result is not proof the user found the item"},
       {"id": "C", "text": "PM supplies its own count, threshold and window", "pros": "Numbers owned by the PM", "cons": "Question stays open until the PM replies"}
     ],
     "recommendation": "B — countable from responses with no new storage or data flow",
     "answer": "B — Success: at least 80% of name searches return at least one item, over 14 days. Kill: under 50% over 14 days. Counted from search responses; no new data stored."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
