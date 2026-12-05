---
id: INIT-MANDATE-008
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.6
profile: mandate
kind: initiative
repo: mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-sonnet-5-5
---

# INIT-MANDATE-008 — Sandbox items catalogue

## problem

Developers and testers who practise on `mandate-sandbox-svc` have no realistic feature to work on. The service is a scaffold with `/health` and an empty `/internal/v1` router; it keeps nothing and finds nothing (brief). The job is to let someone keep a few named records in the service and find one by part of its name.

## job

Keep named records in the sandbox service and find one by part of its name. The brief's solution (add, list, search endpoints over an in-memory store) is one way to do this. Other shapes considered (Q1): add + search only (search with empty text lists all); add + list only; no-build (practise on another service).

- Add+list+search: chosen. It covers the whole job, and a plain list lets a tester check what was stored.
- Add+search: not chosen. It hides the full list behind a search, so seeing everything stored is awkward.
- Add+list: not chosen. It cannot find an item by name, so the job is half done.
- No-build: not chosen. The brief says there is nothing to build on today, so the job stays unmet.

## users

Developers and testers who use mandate-sandbox-svc as a practice service (brief).

## actors

- Tester / developer: adds items, lists them, searches by name. Can act: the service is reachable with no sign-in beyond today's.
- Left out by the brief (C4): every other caller of the service can also see and search all items, because the store is shared and unauthenticated (Q2, accepted as briefed).

## outcome

A tester can add items and find one by part of its name in a single request, and a search over 1,000 items answers fast enough to feel instant on a laptop.

## why-now

No trigger is recorded in the brief; "no trigger". If nothing ships: harm is low, borne by developers and testers who keep having no realistic feature to practise on.

## non-goals

- Editing or deleting items.
- Paging.
- Sorting options.
- Keeping items across restarts.
- Any user interface.
- A database, a new external service, or sign-in beyond what exists today.

## out-of-scope

Same as non-goals above (brief, "Not in this work" and "Limits").

## adjacent

None. There are no live PRDs in `docs/prd/`, so no line is touched.

## kill-assumption

Fails if a tester cannot add three items and find one by part of its name in a single request, or a search over 1,000 items takes 200 ms or more on a laptop. Evidence status of the brief's main claim (an in-memory list scan is fast enough at 1,000 items): assumed, checked by the success test in the service's own tests (Q3).

## success-measure

Outcome for the tester: add 3 items and find one by part of its name in a single request, and a search over 1,000 items answers in under 200 ms on a laptop. Counted: pass/fail of that test. Window: each build of the service. Lands in: the service's own test results; no new data flow (Q3).

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | Single job (keep and find named records) for one actor; stated without the endpoint list |
| C2 | settled | No trigger in the brief; harm low if nothing ships |
| C3 | asked (Q1) | Four shapes named including no-build; PM picked add+list+search |
| C4 | asked (Q2) | Shared store means every caller sees all items; PM accepted |
| C5 | settled | `docs/prd/` is empty, no adjacent line |
| C6 | asked (Q3) | Kill threshold: test fails or search is 200 ms or more |
| C7 | asked (Q3) | Success threshold from the brief, lands in the service's test results |

## questions

### Q1 of 3 — Which shape does the job? (checks: C1, C3)
Options: A add, list and search by name; B add and search only; C add and list only; D no-build.
Recommendation: A, it covers the whole job at small scope.
Answer: "A — Add, list and search by name."

### Q2 of 3 — Shared in-memory store, who sees what is kept? (checks: C4)
Options: A accept as briefed (shared, in memory, lost on restart); B accept and keep item text out of logs; C reject, private per caller.
Recommendation: A, it is what the brief asks for and C needs sign-in.
Answer: "A — Accept as briefed, one shared in-memory list, lost on restart."

### Q3 of 3 — Success and kill thresholds (checks: C6, C7)
Options: A the brief's test is success and failing it is the kill; B add a 30-day usage count; C other numbers from the PM.
Recommendation: A, the PM's own numbers, checkable now, no new data flow.
Answer: "A — Brief's test is success; kill is that test failing; recorded in the service's test results."

## manifest

```json
{
  "id": "INIT-MANDATE-008",
  "status": "complete",
  "read": ["brief", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "keep-and-find-named-items", "actor": "tester-developer"}
  ],
  "shapes": [
    {"name": "add-list-search", "jobs": ["keep-and-find-named-items"], "verdict": "chosen", "q": "Q1"},
    {"name": "add-search-only", "jobs": ["keep-and-find-named-items"], "verdict": "not-chosen"},
    {"name": "add-list-only", "jobs": ["keep-and-find-named-items"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "every item's name and description", "who": "any other caller of the service who did not enter it", "q": "Q2"}
  ],
  "data_flows": [
    {"data": "item name and description", "to": "server-store", "who_can_see": "every caller of the service", "q": "Q2"}
  ],
  "thresholds": [
    {"for": "success", "value": "3 items added and one found by part of its name in one request; search over 1,000 items under 200 ms on a laptop; each build; service test results", "q": "Q3"},
    {"for": "kill", "value": "that test fails, or search over 1,000 items takes 200 ms or more on a laptop", "q": "Q3"}
  ],
  "parked": [],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "asked", "q": "Q2"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q3"},
    "C7": {"verdict": "asked", "q": "Q3"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C1", "C3"], "question": "Which shape does the job?",
     "scenario": "The brief names add+list+search, but other shapes do the same job and the PM picks.",
     "options": [
       {"id": "A", "text": "Add, list and search by name", "pros": "Covers the whole job at small scope", "cons": "List and search overlap"},
       {"id": "B", "text": "Add and search only (empty search returns all)", "pros": "One read path", "cons": "No plain list, departs from the brief"},
       {"id": "C", "text": "Add and list only", "pros": "Simplest", "cons": "Cannot find by name, fails the success test"},
       {"id": "D", "text": "No build", "pros": "Free", "cons": "Job stays unmet"}
     ],
     "recommendation": "A — the only shape that covers add, see everything and find by name at small scope",
     "answer": "A — Add, list and search by name."},
    {"id": "Q2", "checks": ["C4"], "question": "Do we accept a shared in-memory store visible to every caller?",
     "scenario": "Item names and descriptions are kept in memory until restart and any caller can read them; the brief has no sign-in.",
     "options": [
       {"id": "A", "text": "Accept as briefed, one shared in-memory list, lost on restart", "pros": "Matches the brief, simplest", "cons": "Typed-in text is visible to all callers"},
       {"id": "B", "text": "Accept, and item text never goes to logs", "pros": "Data stays only in memory", "cons": "Extra rule to build, not in the brief"},
       {"id": "C", "text": "Reject, items private to the caller", "pros": "Strongest privacy", "cons": "Needs sign-in, which the brief rules out"}
     ],
     "recommendation": "A — it is what the brief asks for; B can be added later; C contradicts no sign-in",
     "answer": "A — Accept as briefed, one shared in-memory list, lost on restart."},
    {"id": "Q3", "checks": ["C6", "C7"], "question": "Which success and kill thresholds do we record?",
     "scenario": "The brief gives a success test but no kill threshold or place where the result lands.",
     "options": [
       {"id": "A", "text": "Brief's test is success; failing it is the kill; recorded in the service's test results", "pros": "PM's own numbers, checkable now, no new data flow", "cons": "No usage window"},
       {"id": "B", "text": "A plus a 30-day count of users who add and search", "pros": "Shows real use", "cons": "New count, a new data flow and PRD seam"},
       {"id": "C", "text": "PM gives other numbers", "pros": "Exact intent", "cons": "One more answer"}
     ],
     "recommendation": "A — the PM's own numbers; B adds a measuring flow a sandbox does not need",
     "answer": "A — Brief's test is success (3 items added and one found in one request; 1,000-item search under 200 ms on a laptop); kill is that test failing; recorded in the service's test results."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
