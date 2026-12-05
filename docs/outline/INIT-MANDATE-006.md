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

# INIT-MANDATE-006 — Find an item by name

## Problem

Sandbox users can list items through the /items API, but cannot find one specific item without receiving and scrolling the whole list. Source: brief.

## Job

Find a specific item in the /items list by name, without receiving or scrolling the whole list. Shape chosen by the PM (Q1): name search on the existing /items API. Other shapes considered and rejected: client-side filter (users still receive the whole list) and no build (users keep scrolling).

## Users

Sandbox users who call the /items API.

## Actors

- Sandbox user: searches items by name and reads the matches.
- The existing in-memory /items service: answers the search. Its storage does not change.
- Left out by the brief: any other caller of /items. They can run the same search, but they already see the same items in the list, so the search reveals nothing they could not already list.

## Outcome

A sandbox user finds the item they want by name in one search call, instead of scrolling the whole list.

## out-of-scope

- No new storage or persistence of any kind (brief; PM Q2 condition).
- No search history, ranking, fuzzy or full-text matching; the match rule (exact or partial) is set in the PRD.
- No change to the existing list behaviour beyond adding the name search.
- No production use: this is a sandbox item.

## Non-goals

The same exclusions as § Out of scope: no new storage, no ranking or full-text search, and no change to the list behaviour beyond the name search.

## success-measure

- Outcome for the actor: a sandbox user finds an item by name in one search call.
- Counted: name searches that return at least one matching item, out of all name searches.
- Threshold: 90%.
- Window: 14 days. If the counts cannot span 14 days without storage, the window is shortened to the process lifetime, and the PRD says so.
- Where the count lands: in-process counters in the /items service, aggregate counts only. No new data flow is declared (see § Challenge, C4).

## why-now

No trigger in the brief, and no date given. If nothing ships, sandbox users keep scrolling the whole list. Harm: low, to sandbox users only.

## kill-assumption

Fails if fewer than 50% of name searches return a match in the same window.

Evidence status of the main claim (users cannot find an item without scrolling): **assumed**. Nothing in the brief or the service counts it. The PM chose not to spike it before the PRD (Q2 option C not taken); the PRD must mark the claim as assumed.

## Adjacent

None. `docs/prd/` holds no live PRD, and `config/service-catalog-drivestream-lab.yaml` lists `mandate-sandbox-svc` as planned, with no live requirement or non-goal that this initiative touches.

## Challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job, stated without the brief's solution: find an item without scrolling the whole list. The name search is one shape for it. |
| C2 Why now / if we do nothing | settled | No trigger in the brief ("no trigger"). If nothing ships, sandbox users keep scrolling; harm low, to sandbox users. |
| C3 Solution vs job fork | asked Q1 | Shapes: name search on /items (chosen), client-side filter, no build. PM chose A. |
| C4 Actors can act | settled | Sandbox users can search. Other callers of /items see only what they can already list. No exposures and no data flows declared: counts are in-process aggregates, nothing is sent out of the service. |
| C5 Non-goals and adjacent PRDs | settled | No live PRD in docs/prd/; the catalogue's mandate-sandbox-svc is planned with no live line touched. |
| C6 Kill assumption | asked Q2 | Fails if below 50% in the window. Main claim is assumed; PM chose the proposed numbers over a spike. |
| C7 Success is measurable | asked Q2 | Outcome: sandbox user finds a named item in one call. Counted: searches returning a match. 90% over 14 days, or process lifetime (PM condition). Lands in in-process counters. |

## Questions

### Q1 — Which shape finds an item by name? (checks: C3)

Which shape should the outline take for the job "find a specific item without scrolling the whole list"?

- **A** — Name search on the existing /items API, returning only matching items. Pros: users get only what they need; matches the brief; no new storage. Cons: adds a parameter to the API contract; match rule (exact or partial) set in the PRD.
- **B** — Client-side filter: no service change; each caller fetches the full list and filters it. Pros: nothing changes in the service. Cons: users still receive the whole list; the job moves to the caller.
- **C** — No build: keep the list as is and rely on order or paging. Pros: zero effort, zero risk. Cons: does not solve the job; users keep scrolling.

Recommendation: **A**. Why: it is the only shape that stops users receiving the whole list, and it is the brief's own answer to the job.

PM answer: **A** — Name search on the existing /items API, returning only matching items. The PM agrees with the recommendation.

### Q2 — What counts as success, and what kills this? (checks: C6, C7)

Which thresholds should the outline carry for the success measure and the kill assumption?

- **A** — PM gives its own numbers, in its own words. Pros: exact and owned by the PM. Cons: needs PM time now.
- **B** — "Use your number": success is 90% of name searches returning a match within 14 days; kill is below 50% in the same window; both counted from the service's own search and match counts. Pros: testable now; no extra step. Cons: the numbers are a proposal, not the PM's; a new data flow for the count becomes a PRD seam.
- **C** — Check the claim first with a spike (docs/spike/) measuring how users find items today; set the numbers after it, before the PRD gate. Pros: checks the assumed claim before anything is built. Cons: adds a spike before the PRD; slower.

Recommendation: **B**. Why: it gives a falsifiable kill and success now, which the PRD needs, without a spike for a sandbox item.

PM answer: **B** — Use your number: success is 90% of name searches returning a match within 14 days; kill is below 50% in the same window; both counted from the service's own search and match counts. Condition: the in-memory service keeps no storage, so the window counts from in-process counters. If that cannot span 14 days, the PRD shortens the window to the process lifetime and says so; no persistence is added. The main claim stays marked assumed.

## Manifest

```json
{
  "id": "INIT-MANDATE-006",
  "status": "complete",
  "read": ["brief", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "find-item-by-name", "actor": "sandbox user calling the /items API"}
  ],
  "shapes": [
    {"name": "name-search-on-items", "jobs": ["find-item-by-name"], "verdict": "chosen", "q": "Q1"},
    {"name": "client-side-filter", "jobs": ["find-item-by-name"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "90% of name searches return at least one match; 14-day window, or the process lifetime if counting cannot span 14 days without storage", "q": "Q2"},
    {"for": "kill", "value": "fewer than 50% of name searches return a match in the same window", "q": "Q2"}
  ],
  "parked": [],
  "challenge": {
    "C1": {"verdict": "settled"}, "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"}, "C4": {"verdict": "settled"},
    "C5": {"verdict": "settled"}, "C6": {"verdict": "asked", "q": "Q2"},
    "C7": {"verdict": "asked", "q": "Q2"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"], "question": "Which shape finds an item by name?",
     "scenario": "Sandbox users call the /items API and must receive and scroll the whole list to find one item; the shape decides where filtering lives and what the API contract becomes.",
     "options": [
       {"id": "A", "text": "Name search on the existing /items API, returning only matching items", "pros": "Users get only what they need; matches the brief; no new storage", "cons": "Adds a parameter to the API contract; match rule (exact or partial) set in the PRD"},
       {"id": "B", "text": "Client-side filter: no service change; each caller fetches the full list and filters it", "pros": "Nothing changes in the service", "cons": "Users still receive the whole list; the job moves to the caller"},
       {"id": "C", "text": "No build: keep the list as is and rely on order or paging", "pros": "Zero effort, zero risk", "cons": "Does not solve the job; users keep scrolling"}
     ],
     "recommendation": "A - the only shape that stops users receiving the whole list, and the brief's own answer to the job",
     "answer": "A - Name search on the existing /items API, returning only matching items (PM agrees with the recommendation)"},
    {"id": "Q2", "checks": ["C6", "C7"], "question": "Which thresholds should the outline carry for the success measure and the kill assumption?",
     "scenario": "The brief's main claim, that sandbox users cannot find an item without scrolling, is assumed, not counted; the PRD needs success and kill numbers.",
     "options": [
       {"id": "A", "text": "PM gives its own numbers, in its own words", "pros": "Exact and owned by the PM", "cons": "Needs PM time now"},
       {"id": "B", "text": "Use your number: success is 90% of name searches returning a match within 14 days; kill is below 50% in the same window; both counted from the service's own search and match counts", "pros": "Testable now; no extra step", "cons": "The numbers are a proposal, not the PM's; a new data flow for the count becomes a PRD seam"},
       {"id": "C", "text": "Check the claim first with a spike (docs/spike/) measuring how users find items today; set numbers after it, before the PRD gate", "pros": "Checks the assumed claim before anything is built", "cons": "Adds a spike before the PRD; slower"}
     ],
     "recommendation": "B - gives a falsifiable kill and success now, which the PRD needs, without a spike for a sandbox item",
     "answer": "B - Use your number: success is 90% of name searches returning a match within 14 days; kill is below 50% in the same window; both counted from the service's own search and match counts. Condition: the in-memory service keeps no storage, so the window counts from in-process counters; if that cannot span 14 days, the PRD shortens the window to the process lifetime and says so; no persistence is added. The main claim stays marked assumed."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
