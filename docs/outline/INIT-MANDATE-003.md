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

# INIT-MANDATE-003 — Find an item by name on /items

## problem

Sandbox users can list items through the `/items` API, but they cannot find a
specific item without scrolling the whole list. Source: brief.

## job

Find a specific item by its name without reading the whole list. The brief names
one way to do it, "search items by name". That is one shape among the three
considered in `challenge` and `questions` (Q1): a partial, case-insensitive name
search on the existing list endpoint (chosen by the product owner).

## users

Sandbox users, who call the `/items` API. The brief names no other actor.

## actors

- **Sandbox user** (acts): calls the list and the new name search.
- **Who else can see the result (C4):** no one new. The search returns only items
  that the same users already receive from the list, and the brief adds no storage.
  Assumption: the service keeps no search terms. The brief says "no new storage";
  it does not say whether the platform's request logs record query text. That
  platform behaviour is not changed by this outline.

## outcome

A sandbox user gets the named item from one `/items` request, using part of its
name, with case ignored. The request is `GET /items?name=<text>` on the existing
in-memory service (Q1 answer: A).

## out-of-scope

- No new storage. The existing in-memory `/items` store is the only data source (brief).
- No new route. The exact-name route (shape B) is not built.
- No usage counter and no logging of search terms. Both would be a new data flow
  the brief excludes (Q2 option B is rejected).
- The list without the `name` parameter behaves as it does today.
- The ordering of matched items is not set by this outline.

## non-goals

- Exact-name lookup as a separate endpoint (shape B).
- Keeping the list alone with no build (shape C), because it leaves the job unsolved.
- Any counting of searches as a success measure (Q2 option B).

## why-now

No trigger is given in the brief, so the answer is "no trigger". If nothing ships,
sandbox users keep scrolling the full list to find an item. Harm: low, to sandbox
users only.

## success-measure

- **Outcome for the actor:** a sandbox user finds a named item in one request.
- **Counted:** each seeded item, requested by a partial, case-insensitive part of its name.
- **Threshold:** every seeded item (100%) is returned by its own partial name (Q2 option A).
- **Window:** each PR test run.
- **Where the count lands:** the CI test result on the PR. No new data flow is needed (C7).

## kill-assumption

The brief's main claim is that sandbox users cannot find a specific item without
scrolling. Evidence status: **assumed** (the brief states it and cites no
measurement).

Fails if any seeded item is not returned by a partial name taken from it, or if
any lookup needs a second request (Q2 option A). This is a checkable fact. It is
checked by the PR test run before the PRD gate, so it is not parked to ground-prd.

## why-now and adjacent

See `adjacent` below.

## adjacent

None. `docs/prd/` holds no live PRD yet (only `.gitkeep`), so no PRD line is touched.
`config/service-catalog-drivestream-lab.yaml` lists `mandate-sandbox-svc` as a planned
toy service and does not describe the `/items` resource, so no catalogue line changes
(effect: stands).

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | Job stated as "find a specific item by name without reading the whole list". The brief's "search by name" is named as one shape (Q1 A). |
| C2 Why now | settled | No trigger in the brief; harm if nothing ships is low, to sandbox users. |
| C3 Solution vs job fork | asked (Q1) | Three shapes: A partial-name search on the list endpoint (chosen), B exact-name route, C no build. Product owner chose A. |
| C4 Actors can act | settled | The search returns only items the list already returns to the same users; no new storage, so no data flow. Assumption on request logging is stated under `actors`. |
| C5 Non-goals and adjacent PRDs | settled | No live PRD in `docs/prd/`; no adjacent line touched. |
| C6 Kill assumption | asked (Q2) | Main claim is `assumed`. Kill fact is checkable by the PR test run before the PRD gate. Threshold chosen by the product owner (Q2 A). |
| C7 Success is measurable | asked (Q2) | Outcome for the actor, counted by the PR test run, 100% threshold, lands in CI. Product owner chose Q2 A. |

## questions

### Q1 of 2 — Which shape answers "find an item by name"   (checks: C3)

Which shape should the in-memory `/items` service take so a sandbox user can find an item by its name?

- **When:** the brief asks for name search. Today a sandbox user lists every item and scrolls.
- **Options:**
  - A: `GET /items?name=<text>`, case-insensitive partial match on the existing list endpoint. Pros: one endpoint, reuses the list, finds an item from part of its name. Cons: a short search text returns many matches.
  - B: `GET /items/by-name/<exact name>`, returns the one item with that exact name. Pros: single result, simplest response. Cons: exact name needed, no partial match, adds a new route.
  - C: no build, keep the list only and document that users scroll. Pros: no change, no risk. Cons: the stated job stays unsolved.
- **Recommendation:** A. Why: it solves the job for a partial name, reuses the existing endpoint and store, and adds no storage. B requires the exact name, which the job does not assume. C leaves the job undone.
- **Answer (product owner):** A — `GET /items?name=<text>`, case-insensitive partial match on the existing list endpoint. The owner agrees with the recommendation: the search works in one request on the same store, and many matches for a short text is acceptable. Rule to carry into the PRD: partial and case-insensitive.

### Q2 of 2 — What numbers make the find-by-name shape succeed or fail   (checks: C6, C7)

What threshold shows the search works, and what result would kill it?

- **When:** success and kill both need a count. The brief's main claim has no measurement (evidence: assumed). Option B needs a usage counter, which is a data flow the brief excludes.
- **Options:**
  - A: test-based. Success: every seeded item is returned in one request by a partial, case-insensitive name, on every PR test run. Kill: a seeded item is not returned, or a lookup needs a second request. Pros: checkable before the PRD gate; no new storage or data flow. Cons: proves the mechanism, not adoption.
  - B: usage-based. Success: at least 50% of item lookups by sandbox users in the first 2 weeks use name search. Kill: under 10% after 2 weeks. Pros: measures real behaviour. Cons: needs a usage counter and a new data flow to a log; numbers unproven; not checkable before the PRD gate.
  - C: the product owner gives their own thresholds. Pros: they set the numbers. Cons: no recommendation possible until they choose them.
- **Recommendation:** A. Why: it checks the kill assumption before the PRD gate and needs no counter, which fits the no-new-storage limit. B needs a data flow the brief excludes and numbers nobody has grounded.
- **Answer (product owner):** A — test-based: success is every seeded item returned in one request by a partial, case-insensitive name on every PR test run; kill is a seeded item not returned, or a lookup needing a second request. The owner accepts the gap that this proves the mechanism, not adoption.

## manifest

```json
{
  "id": "INIT-MANDATE-003",
  "status": "complete",
  "read": [
    "brief",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "find-item-by-name", "actor": "sandbox user"}
  ],
  "shapes": [
    {"name": "partial-name-search", "jobs": ["find-item-by-name"], "verdict": "chosen", "q": "Q1"},
    {"name": "exact-name-lookup", "jobs": ["find-item-by-name"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "every seeded item returned in one request by a partial, case-insensitive name; 100%; each PR test run; lands in CI test result", "q": "Q2"},
    {"for": "kill", "value": "any seeded item not returned by a partial name taken from it, or any lookup needing a second request; each PR test run", "q": "Q2"}
  ],
  "parked": [],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "settled"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q2"},
    "C7": {"verdict": "asked", "q": "Q2"}
  },
  "questions": [
    {
      "id": "Q1",
      "checks": ["C3"],
      "question": "Which shape should the in-memory /items service take so a sandbox user can find an item by name?",
      "scenario": "The brief asks for name search. Today a sandbox user lists every item and scrolls.",
      "options": [
        {"id": "A", "text": "GET /items?name=<text>, case-insensitive partial match on the existing list endpoint", "pros": "one endpoint, reuses the list, finds an item from part of its name", "cons": "a short search text returns many matches"},
        {"id": "B", "text": "GET /items/by-name/<exact name>, returns the one item with that exact name", "pros": "single result, simplest response", "cons": "exact name needed, no partial match, adds a new route"},
        {"id": "C", "text": "no build; keep the list only and document that users scroll", "pros": "no change, no risk", "cons": "the stated job stays unsolved"}
      ],
      "recommendation": "A — it solves the job for a partial name, reuses the existing endpoint and store, and adds no storage; B requires the exact name; C leaves the job undone",
      "answer": "A — GET /items?name=<text>, case-insensitive partial match on the existing list endpoint. Product owner agrees with the recommendation; rule for the PRD: partial and case-insensitive."
    },
    {
      "id": "Q2",
      "checks": ["C6", "C7"],
      "question": "What threshold shows the find-by-name search works, and what result would kill it?",
      "scenario": "Success and kill both need a count. The brief's main claim has no measurement (evidence: assumed). Option B needs a usage counter, a data flow the brief excludes.",
      "options": [
        {"id": "A", "text": "test-based: every seeded item returned in one request by a partial, case-insensitive name on every PR test run; kill if a seeded item is not returned or a lookup needs a second request", "pros": "checkable before the PRD gate; no new storage or data flow", "cons": "proves the mechanism, not adoption"},
        {"id": "B", "text": "usage-based: success at least 50% of item lookups in the first 2 weeks use name search; kill under 10% after 2 weeks", "pros": "measures real behaviour", "cons": "needs a usage counter and a new data flow to a log; numbers unproven; not checkable before the PRD gate"},
        {"id": "C", "text": "the product owner gives their own thresholds", "pros": "they set the numbers", "cons": "no recommendation possible until they choose them"}
      ],
      "recommendation": "A — it checks the kill assumption before the PRD gate and needs no counter, which fits the no-new-storage limit; B needs an excluded data flow and unproven numbers",
      "answer": "A — test-based: success is every seeded item returned in one request by a partial, case-insensitive name on every PR test run; kill is a seeded item not returned, or a lookup needing a second request. Product owner accepts that this proves the mechanism, not adoption."
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
