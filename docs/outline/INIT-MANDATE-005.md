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

# INIT-MANDATE-005: find an item by name on /items

## problem

Sandbox users can list items through the `/items` API, but to find one specific item they must scroll the whole list. The brief states this; it is assumed, not observed. The repo holds no usage count.

## job

Locate a specific item when its name is known, without scrolling the full list. One job, so the brief is not a bundle (C1). "Search by name" is one way to do it; the shapes are in `challenge` and `questions` (Q1).

## users

Sandbox users, the callers of `/items`. The service catalogue lists `mandate-sandbox-svc` as planned; the `/items` service the brief names is described as existing and in-memory. Its code is not in this repo.

## actors

- **Sandbox user**: calls `/items` to list items and, with this change, to search by name. Can act: yes, with the list call they already make.
- **Operators with access to the existing `/items` request log**: not in the brief, but they can read what the count writes (Q2). Named under C4.

## outcome

A sandbox user who knows an item's name gets that item from one name-based call to `/items`, without scrolling the full list.

## out-of-scope

- New storage, and any new service. The brief keeps the existing in-memory `/items` service and adds no storage.
- Search by any field other than name. The brief asks for name.
- A UI. The brief describes the `/items` API.
- Typed item names written to any log (Q2 B).
- Deferred to the PRD, not excluded: exact or partial name matching and case handling, result order and paging, and the outcome for the band between 50% and 80% success (Q3).

## non-goals

Load-bearing exclusions, each a consequence of an answer:

- No second search route. Q1 A puts the name parameter on the existing list call.
- No typed name in the request log. Q2 B counts results only.
- No success claim before the 2-week window closes. The kill line (under 50%) is the stop condition.

## success-measure

- **Outcome for the actor:** a sandbox user finds the named item in one name search.
- **Counted:** name searches on `/items` that return one or more items, as a share of all name searches.
- **Threshold:** at least 80% (Q3 A).
- **Window:** 2 weeks from release.
- **Where the count lands:** one result-count line per name search in the existing `/items` request log (Q2 B). This is a data flow to `log` and is declared in the manifest.

## why-now

No trigger date and no deadline in the brief, so no trigger (C2). If nothing ships, sandbox users keep scrolling. Harm is low, and it falls on sandbox users only.

## kill-assumption

Fails if fewer than 50% of name searches return an item over the same 2 weeks (Q3 A).

Evidence status of the main claim (users cannot find an item without scrolling): **assumed**. The repo holds no usage count. Before the prd gate, the parked owner checks whether name lookups need scrolling today (see `manifest.parked`). If they do not, the shape is dropped to no-build.

## adjacent

None. `docs/prd/` holds no live PRD and no in-flight candidate, so no PRD line is quoted or changed.

## challenge

| ID | Verdict | Evidence |
|----|---------|----------|
| C1 | settled | Job stated without solution words: "locate a named item without scrolling". "Search by name" is one way (Q1). One job, so no bundle. |
| C2 | settled | No trigger date in the brief. If nothing ships, harm is low, to sandbox users. |
| C3 | asked (Q1) | Three shapes: a name parameter on the existing list call (chosen, A); a dedicated search route (not chosen: a second contract for the same data); no build (not chosen: the scrolling the brief describes stays). |
| C4 | asked (Q2) | Data flow: one result count per name search to the existing request log, without the typed term. Exposures: none. Search returns only items the list already returns; the brief sets no per-user scoping, so this assumes all sandbox users see the same list. |
| C5 | settled | No live PRD and no in-flight candidate; `adjacent` is empty. |
| C6 | asked (Q3) | Kill line: under 50% of name searches return an item over 2 weeks. Main claim assumed; a parked fact checks it before the gate. |
| C7 | asked (Q3) | Success: outcome for the sandbox user is a one-call find. Threshold 80% over 2 weeks. The count lands in the request log (Q2). |

## questions

### Q1 of 3: Which shape does "find a specific item by name" take?   (checks: C3)

Question: which shape does the job take?

Options:
- **A**: Add a name parameter to the existing `/items` list call; the same response narrows by name. Pros: one route, users already call it, smallest change. Cons: the list route must handle the filter; long-result behaviour is left to the PRD.
- **B**: Add a separate search route (for example `/items/search?name=`) on the same in-memory service. Pros: list route unchanged, search has its own contract. Cons: a second route to document and keep in step with the list.
- **C**: No build; users keep scanning the full list. Pros: nothing to build or maintain. Cons: the scrolling the brief describes stays; the job is not done.

Recommendation: **A**. A does the job with one route the users already call, and fits the brief's no-new-storage limit. B adds a second contract for the same data; C leaves the problem.

**Answer (PM, via the product-manager teammate):** A, the name parameter on the existing `/items` list call. Agrees with the recommendation. The brief does not ask for the added surface of a second route.

### Q2 of 3: How is a name search counted for success?   (checks: C4)

Question: what does each name search record for the success count?

Options:
- **A**: Log each name search with its term and result count to the existing request log. Pros: full picture of searched names and matches; no new storage. Cons: typed item names land in logs; needs log retention and access rules.
- **B**: Log only the result count per name search, without the term. Pros: measures whether a search returns a match without keeping what was searched. Cons: cannot tell which names were searched.
- **C**: No search count; one-off user check at release. Pros: no logging change. Cons: success cannot be measured over a window; fails the success measure.

Recommendation: **B**. B measures the outcome (a search finds the item) without writing typed names into logs, which the no-new-storage limit makes the safer default. A keeps names the brief does not need; C cannot be measured over a window.

**Answer (PM, via the product-manager teammate):** B, log only the result count per name search, without the term. Agrees with the recommendation. The PRD must still declare the count as a data flow to the existing request log.

### Q3 of 3: What counts as success, and what kills the shape?   (checks: C6, C7)

Question: what success and kill thresholds, over what window?

Options:
- **A**: Success at 80% of name searches returning an item over 2 weeks; kill under 50% over 2 weeks. Pros: short window, clear line. Cons: 80% may be high for a first version.
- **B**: Success at 60% over 4 weeks; kill under 30% over 4 weeks. Pros: lower bar, less risk of a false kill. Cons: a 4-week wait; a weak shape can run a month.
- **C**: Use your number; the builder proposes figures, marked as an assumption. Pros: keeps moving. Cons: the threshold is not the PM's; the PRD must confirm it.

Recommendation: **A**. A short window fits a sandbox toy, and the threshold is strict enough to show the shape works. B waits too long; C leaves the bar with the builder while the main claim is still assumed.

**Answer (PM, via the product-manager teammate):** A, success at 80% of name searches returning an item over 2 weeks; kill under 50% over the same 2 weeks. The PRD must state what happens between 50% and 80%: keep and re-measure, or drop. If the measured rate shows 80% is infeasible for exact-name matching, raise it with that evidence in a later round; do not lower it now.

## manifest

```json
{
  "id": "INIT-MANDATE-005",
  "status": "complete",
  "read": ["brief", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "find-item-by-name", "actor": "sandbox user"}
  ],
  "shapes": [
    {"name": "name-param-on-list", "jobs": ["find-item-by-name"], "verdict": "chosen", "q": "Q1"},
    {"name": "dedicated-search-route", "jobs": ["find-item-by-name"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [],
  "data_flows": [
    {"data": "one result count per name search, without the typed term", "to": "log", "who_can_see": "operators with access to the existing /items request log", "q": "Q2"}
  ],
  "thresholds": [
    {"for": "success", "value": "at least 80% of name searches return one or more items; 2-week window", "q": "Q3"},
    {"for": "kill", "value": "under 50% of name searches return an item; 2-week window", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "sandbox users' name lookups on /items need scrolling today (no usage count exists)", "who": "mandate-sandbox-devs (owner of /items)", "by": "prd gate", "if_no": "the problem is not real: drop the shape and keep no-build"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"}, "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"}, "C4": {"verdict": "asked", "q": "Q2"},
    "C5": {"verdict": "settled"}, "C6": {"verdict": "asked", "q": "Q3"},
    "C7": {"verdict": "asked", "q": "Q3"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"],
     "question": "Which shape does the job 'find a specific item by name' take?",
     "scenario": "Sandbox users list items through /items and cannot find one by name without scrolling; the shape changes the API contract they rely on.",
     "options": [
       {"id": "A", "text": "Add a name parameter to the existing /items list call; the same response narrows by name", "pros": "one route, users already call it, smallest change", "cons": "the list route must handle the filter; long-result behaviour left to the PRD"},
       {"id": "B", "text": "Add a separate search route (e.g. /items/search?name=) on the same in-memory service", "pros": "list route unchanged, search has its own contract", "cons": "a second route to document and keep in step with the list"},
       {"id": "C", "text": "No build; users keep scanning the full list", "pros": "nothing to build or maintain", "cons": "the scrolling the brief describes stays; the job is not done"}
     ],
     "recommendation": "A — one route users already call; fits the no-new-storage limit. B adds a second contract for the same data; C leaves the problem.",
     "answer": "A — add a name parameter to the existing /items list call (option A's full text). The brief does not ask for a second route."},
    {"id": "Q2", "checks": ["C4"],
     "question": "How is a name search counted for success?",
     "scenario": "Success is counted from search requests to the existing /items service; the count needs a record per search, and the brief rules out new storage.",
     "options": [
       {"id": "A", "text": "Log each name search with its term and result count to the existing request log", "pros": "full picture of searched names and matches; no new storage", "cons": "typed item names land in logs; needs log retention and access rules"},
       {"id": "B", "text": "Log only the result count per name search, without the term", "pros": "measures whether a search returns a match without keeping what was searched", "cons": "cannot tell which names were searched"},
       {"id": "C", "text": "No search count; one-off user check at release", "pros": "no logging change", "cons": "success cannot be measured over a window; fails the success measure"}
     ],
     "recommendation": "B — measures the outcome without writing typed names into logs; A keeps names the brief does not need; C cannot be measured over a window.",
     "answer": "B — log only the result count per name search, without the term. The PRD must declare the count as a data flow to the existing request log."},
    {"id": "Q3", "checks": ["C6", "C7"],
     "question": "What counts as success, and what kills the shape?",
     "scenario": "Q1 chose the shape and Q2 set the count; success and kill thresholds need a number and a window, or the PRD is signed on a guess. The main claim is assumed.",
     "options": [
       {"id": "A", "text": "Success at 80% of name searches returning an item over 2 weeks; kill under 50% over 2 weeks", "pros": "short window, clear line", "cons": "80% may be high for a first version"},
       {"id": "B", "text": "Success at 60% over 4 weeks; kill under 30% over 4 weeks", "pros": "lower bar, less risk of a false kill", "cons": "4-week wait; a weak shape can run a month"},
       {"id": "C", "text": "Use your number; builder proposes figures marked as an assumption", "pros": "keeps moving", "cons": "threshold is not the PM's; PRD must confirm it"}
     ],
     "recommendation": "A — short window fits a sandbox toy; threshold strict enough to show the shape works. B waits too long; C leaves the bar with the builder.",
     "answer": "A — success at 80% of name searches returning an item over 2 weeks; kill under 50% over the same 2 weeks. The PRD must state the outcome between 50% and 80%."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
