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

# Outline: sandbox-users-b82b, find items by name

Sources: the brief (issue document `in--brief`); `config/service-catalog-drivestream-lab.yaml`. Live PRDs: none (`docs/prd/` holds only `.gitkeep`). PM answers: Q1 to Q5 below.

## problem

Sandbox users can list items through the /items API but cannot find one specific item without scrolling the whole list.

## job

A sandbox user finds the item they need by name, without scrolling the full list.

Shapes considered for this job (C3, Q1):

- Search by name on the existing /items service. Chosen. It is the only shape that finds a named item directly.
- Paginate /items. Not chosen. It shortens scrolling, but users still page until they spot the item, so the job is not done.
- No build. Not chosen. The job stays unsolved.

"Search by name" is the brief's solution. It is kept as one way to do the job (C1).

## users

Sandbox users, who benefit: they list items and search them by name.

## actors

- Sandbox user: lists items and searches them by name.
- Left out by the brief, but able to see the result (C4):
  - Every sandbox user sees the weekly search totals (Q4 A). They did not enter those totals.
  - Anyone who can call /items sees the same totals. That is the same audience as the list.

## Outcome

A sandbox user who knows an item's name finds that item with one search and opens it, without scrolling the full list.

## out-of-scope

- Pagination of /items (Q1 not chosen).
- Doing nothing (Q1 not chosen).
- New storage: no database, file or log holds search data (brief; Q3 B). The counters are in-process memory of the existing service.
- No query text and no user id are kept or logged (Q3 B).
- No log of every search request (Q3 A not chosen).
- No session key and no session-share measure (Q5 A not chosen).
- No restricted reader route for the totals (Q4 C not chosen).
- The match rule (exact or partial) is not decided. See Open items.

## non-goals

The exclusions the PRD must hold. A shape that breaks one of these changes the brief's meaning:

- No storage beyond the in-memory counters of the existing /items service.
- No query text or user id stored or logged.
- No session key.
- The totals stay in the /items response (Q4 A); no separate reader route.

## why-now

No trigger: the brief gives no date and no deadline (C2). If nothing ships, sandbox users keep scrolling the full list to find items. Harm: low, to sandbox users.

## success-measure

- Outcome for the actor: a sandbox user who runs a name search opens an item from the results.
- Counted: name searches run, and name searches followed by opening an item, per week, as in-memory counters of the /items service (Q3 B, Q5 B).
- Threshold: at least 70% of name searches are followed by opening an item (numbers from Q2 A; unit from Q5 B).
- Window: 2 weeks.
- Where the count lands: the weekly totals appear in the /items response, readable by anyone who can call /items (Q4 A).
- New data flow: the counters are data kept in service memory beyond the request. This is the seam for the PRD (C7; see `data_flows` in the manifest).
- Restarts: the counters reset when the service restarts. A restart inside the 2-week window undercounts, so the reading must name any restart.

## kill-assumption

- Main claim of the brief: name search lets sandbox users find what they need quickly. Evidence status: assumed. The brief gives no measure of today's scrolling or of search use.
- Fails if: fewer than 30% of name searches are followed by opening an item after 2 weeks (Q2 A, Q5 B).
- Checkable facts, to be confirmed before the PRD gate (parked; see `parked` in the manifest):
  1. Items carry a name field. Search by name depends on it. Owner: mandate-sandbox-devs (owners of mandate-sandbox-svc in the service catalogue), by the PRD gate. If no: search by name is dropped and the outline is reopened at Q1 before write-prd.
  2. The /items service is live. The service catalogue lists mandate-sandbox-svc as `planned`, but the brief describes an existing /items service. Owner: mandate-sandbox-devs, by the PRD gate. If no: the brief's premise fails and the PM reopens the outline before write-prd.

## Adjacent

None. `docs/prd/` holds no live PRD, so no line is touched (C5).

The in-memory counters are new state in the service, and the brief says "no new storage". The PM accepted reading them as inside that limit (Q3 B). The PRD must keep that reading.

## Challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | Job stated as finding a named item. "Search by name" named as one way (Problem). |
| C2 Why now | settled | No trigger in the brief. Harm low, to sandbox users (Why now). |
| C3 Solution vs job | asked Q1 | Three shapes. The PM chose search by name. |
| C4 Actors can act | asked Q3, Q4 | Counters are a data flow (Q3 B). Totals are visible to every sandbox user (Q4 A). |
| C5 Non-goals and adjacent PRDs | settled | `docs/prd/` is empty. No live PRD line is touched. |
| C6 Kill assumption | asked Q2; parked | Kill below 30% after 2 weeks (Q2 A). Two checkable facts parked: name field, service live. |
| C7 Success measurable | asked Q5; Q2 | Outcome, count, threshold, window and landing set. Q5 B chose the unit. |

## Questions

Each question was posted on this issue as a comment and an ask_user_questions card. Each answer is quoted as relayed (see Open items).

### Q1 of 5: Which shape makes a named item findable? (checks: C3)

Which shape should sandbox users get so they can find a specific item in /items without scrolling the full list?

**When:** The brief says users can list items through the in-memory /items service but cannot find one without scrolling. Three shapes do the same job, and the brief names only one.

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Search by name on the existing /items service | Finds a named item directly; keeps to no-new-storage | Items must carry a name (to confirm, see Kill assumption); exact or partial match open |
| B | Paginate /items in fixed-size pages | Shorter scrolling | Does not find a named item |
| C | No build: keep the list as it is | Zero effort | Job stays unsolved |

Recommendation: A. It is the only option that finds a named item directly, and it fits the no-new-storage limit.

**Answer:** A, search by name on the existing in-memory /items service.

### Q2 of 5: What counts as success, and what kills the search shape? (checks: C6, C7)

Which measure should decide whether name search works, and at what numbers?

**When:** The brief gives a goal (users find what they need quickly) but no number. The PM sets the thresholds.

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Usage outcome: share of sandbox sessions where a user runs a name search and opens an item. Proposed: success at least 70% over 2 weeks; kill below 30% after 2 weeks. Count from the /items request log. | Measures the actor's outcome | Needs a request log (new data flow, asked in Q3); small user count may be noisy |
| B | Scripted check: every seeded item name returns its item in one search request. Proposed: 100% each release; kill on any miss. | No new data flow; cheap | Proves the service works, not that users find things faster |
| C | Your own numbers, outcome, count, threshold, window, and where counted | Fits any measure you have | You must supply the numbers |

Recommendation: A. It measures what the brief asks for. B only shows that search returns results.

**Answer:** A. The count source was later moved to the in-memory counters by Q3 B. The unit was settled by Q5 B.

### Q3 of 5: Where may the search count be kept? (checks: C4)

What may the success count record, and where may it live?

**When:** The count needs data the brief does not mention: query text, the user who searched, and whether an item was opened. Keeping any of this is a data flow beyond the request, and the brief allows no new storage.

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Log every search request to the existing /items request log (query text, user, time, result count); opened items as a second event | Reuses the existing log | Query text and user ids kept in logs; the open event is a second data flow |
| B | In-memory counters only: searches run and searches followed by an open, per week. No query text or user id. | No personal data or query text stored; inside no-new-storage | Counters reset on restart; the open event must reach the service |
| C | Drop the usage count and use the scripted check (Q2 B) | No new data flow | The success measure no longer counts what users do |

Recommendation: B. It keeps query text and user ids out of logs and still yields the counts the success measure needs.

**Answer:** B, in-memory counters only. A restart inside the window undercounts, and the outcome notes any restart.

### Q4 of 5: Who may read the weekly search counters? (checks: C4, C7)

Who should be able to read the weekly search counters that the success measure uses?

**When:** The success measure needs a place where the counts land. Whoever reads them learns how often sandbox users search, even without query text or user ids. The brief names no reader.

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Anyone who can call /items reads the weekly totals in the /items response | Same audience as the list; no separate route | Every sandbox user sees how often others search |
| B | Weekly totals written as one summary line to the service's existing log | No new route | Log has a wider audience; a log data flow to accept |
| C | Only the PM reads the totals, through a restricted route | Narrowest audience | A new restricted route the brief does not ask for |

Recommendation: A. It adds no audience beyond sandbox users and no new route, and the totals hold no personal data.

**Answer:** A, anyone who can call /items reads the weekly totals in the /items response.

### Q5 of 5: What unit does the success threshold count? (checks: C6, C7)

Should the 70% success and 30% kill count sessions or name searches?

**When:** Q2 set the threshold as a share of sessions. Q3 chose in-memory counters with no session id, so a share of sessions would need a session key, which no answer provided for.

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Share of sessions: at least 70% of sessions with a name search also open an item, over 2 weeks; kill below 30% after 2 weeks | Matches the Q2 wording | Needs a session key (new data flow); small user counts may be noisy |
| B | Share of searches: at least 70% of name searches are followed by opening an item, over 2 weeks; kill below 30% after 2 weeks; counted in the Q3 counters | Uses the Q3 counters as they are; no session key | Heavy searchers weigh more; differs from the Q2 wording |
| C | Your own words: unit, threshold, window, where counted | Fits any unit | You must supply the unit |

Recommendation: B. It uses the counters already chosen and needs no session key.

**Answer:** B, share of name searches followed by opening an item, over 2 weeks, counted in the in-memory /items counters.

## Open items

- Match rule (exact or partial). No answer decided it, and it is not a must-ask trigger in this run, so it was not asked. Two engineers could build different matches from this outline. Owner: PM. Needed before write-prd. Confidence in any default: low; ask a person.
- Answer source. Q1 to Q5 were answered through the product-manager challenger teammate, relayed by the Delivery Coordinator, not by a named person. The 70% and 30% numbers were first proposed in Q2's options. A human PM confirms the numbers and the answers before the PRD gate. Confidence: low.

## Manifest

```json
{
  "id": "sandbox-users-b82b",
  "status": "complete",
  "read": ["brief", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "find-named-item", "actor": "sandbox user"}
  ],
  "shapes": [
    {"name": "search-by-name", "jobs": ["find-named-item"], "verdict": "chosen", "q": "Q1"},
    {"name": "paginate-items", "jobs": [], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "weekly search totals (searches run, searches followed by an open) in the /items response", "who": "every sandbox user, including those who ran no searches", "q": "Q4"}
  ],
  "data_flows": [
    {"data": "weekly counts of name searches run and name searches followed by an open; no query text, no user id", "to": "server-store", "who_can_see": "anyone who can call /items", "q": "Q3"}
  ],
  "thresholds": [
    {"for": "success", "value": "at least 70% of name searches followed by opening an item; 2 weeks; in-memory /items counters", "q": "Q5"},
    {"for": "kill", "value": "below 30% after 2 weeks", "q": "Q5"}
  ],
  "parked": [
    {"check": "C6", "fact": "items carry a name field (search by name depends on it)", "who": "mandate-sandbox-devs (owners of mandate-sandbox-svc)", "by": "prd gate", "if_no": "search-by-name is dropped; outline reopened at Q1 before write-prd"},
    {"check": "C6", "fact": "the /items service is live (catalogue lists mandate-sandbox-svc as planned)", "who": "mandate-sandbox-devs (owners of mandate-sandbox-svc)", "by": "prd gate", "if_no": "brief premise fails; PM reopens the outline before write-prd"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "asked", "q": "Q3"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q2"},
    "C7": {"verdict": "asked", "q": "Q5"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"],
     "question": "Which shape makes a named item findable?",
     "scenario": "The brief says users can list items through the in-memory /items service but cannot find one without scrolling. Three shapes do the same job; the brief names only one.",
     "options": [
       {"id": "A", "text": "Search by name on the existing /items service", "pros": "Finds a named item directly; keeps to no-new-storage", "cons": "Items must carry a name (to confirm); exact or partial match open"},
       {"id": "B", "text": "Paginate /items in fixed-size pages", "pros": "Shorter scrolling", "cons": "Does not find a named item"},
       {"id": "C", "text": "No build: keep the list as it is", "pros": "Zero effort", "cons": "Job stays unsolved"}
     ],
     "recommendation": "A: the only option that finds a named item directly, and it fits no-new-storage",
     "answer": "A: search by name on the existing in-memory /items service (relayed by the product-manager challenger teammate, via the Delivery Coordinator)"},
    {"id": "Q2", "checks": ["C6", "C7"],
     "question": "What counts as success, and what kills the search shape?",
     "scenario": "The brief gives a goal but no number. The PM sets the thresholds.",
     "options": [
       {"id": "A", "text": "Share of sandbox sessions where a user runs a name search and opens an item; success at least 70% over 2 weeks; kill below 30% after 2 weeks; counted from the /items request log", "pros": "Measures the actor's outcome", "cons": "Needs a request log (new data flow); small user count may be noisy"},
       {"id": "B", "text": "Scripted check: every seeded item name returns its item in one search; 100% each release; kill on any miss", "pros": "No new data flow; cheap", "cons": "Proves the service works, not that users find things faster"},
       {"id": "C", "text": "Own numbers: outcome, count, threshold, window, where counted", "pros": "Fits any measure", "cons": "PM must supply the numbers"}
     ],
     "recommendation": "A: measures what the brief asks for; B only shows search returns results",
     "answer": "A (relayed as above). Count source later moved to the in-memory counters by Q3 B; unit settled by Q5 B."},
    {"id": "Q3", "checks": ["C4"],
     "question": "Where may the search count be kept?",
     "scenario": "The count needs query text, the searching user, and whether an item was opened. That is a data flow beyond the request; the brief allows no new storage.",
     "options": [
       {"id": "A", "text": "Log every search request to the existing /items request log (query text, user, time, result count); opened items as a second event", "pros": "Reuses the existing log", "cons": "Query text and user ids kept in logs; second data flow"},
       {"id": "B", "text": "In-memory counters only: searches run and searches followed by an open, per week; no query text or user id", "pros": "No personal data or query text stored; inside no-new-storage", "cons": "Counters reset on restart; open event must reach the service"},
       {"id": "C", "text": "Drop the usage count; use the scripted check (Q2 B)", "pros": "No new data flow", "cons": "Success measure no longer counts what users do"}
     ],
     "recommendation": "B: keeps query text and user ids out of logs and still yields the counts needed",
     "answer": "B: in-memory counters only (relayed as above). A restart inside the window undercounts; the outcome notes any restart."},
    {"id": "Q4", "checks": ["C4", "C7"],
     "question": "Who may read the weekly search counters?",
     "scenario": "The success measure needs a place where the counts land. Whoever reads them learns how often sandbox users search. The brief names no reader.",
     "options": [
       {"id": "A", "text": "Anyone who can call /items reads the weekly totals in the /items response", "pros": "Same audience as the list; no separate route", "cons": "Every sandbox user sees how often others search"},
       {"id": "B", "text": "Weekly totals written as one summary line to the service's existing log", "pros": "No new route", "cons": "Log has a wider audience; log data flow to accept"},
       {"id": "C", "text": "Only the PM reads the totals, through a restricted route", "pros": "Narrowest audience", "cons": "New restricted route the brief does not ask for"}
     ],
     "recommendation": "A: no audience beyond sandbox users and no new route; totals hold no personal data",
     "answer": "A: anyone who can call /items reads the weekly totals in the /items response (relayed as above)"},
    {"id": "Q5", "checks": ["C6", "C7"],
     "question": "What unit does the success threshold count?",
     "scenario": "Q2 set a share of sessions; Q3 chose in-memory counters with no session id, so a session share needs a session key, which no answer provided for.",
     "options": [
       {"id": "A", "text": "Share of sessions: at least 70% of sessions with a name search also open an item, over 2 weeks; kill below 30% after 2 weeks", "pros": "Matches the Q2 wording", "cons": "Needs a session key (new data flow); small user counts may be noisy"},
       {"id": "B", "text": "Share of searches: at least 70% of name searches are followed by opening an item, over 2 weeks; kill below 30% after 2 weeks; counted in the Q3 counters", "pros": "Uses the Q3 counters as they are; no session key", "cons": "Heavy searchers weigh more; differs from the Q2 wording"},
       {"id": "C", "text": "Own words: unit, threshold, window, where counted", "pros": "Fits any unit", "cons": "PM must supply the unit"}
     ],
     "recommendation": "B: uses the counters already chosen and needs no session key",
     "answer": "B: share of name searches followed by opening an item, over 2 weeks, counted in the in-memory /items counters (relayed as above)"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
