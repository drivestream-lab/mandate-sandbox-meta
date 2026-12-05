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

# INIT-MANDATE-007 — Find an item by name

## job

Job: a sandbox user who needs one specific item finds it by name in one request, without scrolling the whole list.

Name search is one way to do this job (brief's shape). Two other shapes are weighed in the challenge (C3, Q1).

## problem

Today sandbox users can list items through the /items API, but cannot find a specific item without scrolling the whole list (brief). Evidence status of this claim: assumed. The brief states it and cites no observation.

## actors

- Sandbox user: lists items through /items, and under this outline can also search them by name.
- Actors the brief leaves out (C4): none. The search returns only items the existing /items list already returns, so nobody who cannot list items sees anything new.

## users

Sandbox users, as above. The brief names no other users.

## outcome

A sandbox user searches /items by an item's name and gets that item back in one request. The existing in-memory /items service is the only service changed. No new storage.

## non-goals / out-of-scope

- No new storage: no new database, file or persistence. The existing in-memory /items service only (brief).
- No change to the list beyond name search: sorting and paging are not part of this outline (shape B not chosen).
- No documentation-only change (shape C not chosen).
- The match rule (exact or partial, and case handling) is not decided here. The PRD must state it as a testable requirement (PM's answer to Q1).

## success-measure

- Outcome for the actor: a sandbox user finds a specific item by name in one /items request.
- Counted: seeded-item name searches that return that item in one request.
- Threshold: 100% (PM's answer to Q2).
- Window: each CI run.
- Lands in: the CI acceptance test result. No new data flow.

## why-now

No trigger in the brief. If nothing ships, sandbox users keep scrolling the whole list to find items. Harm: low, to sandbox users.

## kill-assumption

Fails if any seeded test item cannot be found by its name in one /items request, per CI run (PM's answer to Q2).

Evidence status of the brief's main claim: assumed.

Checkable fact: the existing in-memory /items store can be searched by name without new storage. It is checked by a spike in `docs/spike/` before the PRD gate. The PRD must not be signed on this guess.

## adjacent

None. `docs/prd/` holds no live PRDs, so no live line is touched.

## challenge

| Check | Verdict | Q | Evidence |
|---|---|---|---|
| C1 Job, not solution | settled | — | One job; name search is named as one way to do it (brief) |
| C2 Why now | settled | — | No trigger in the brief; harm low, to sandbox users |
| C3 Solution vs job fork | asked | Q1 | Shapes: name-search (chosen), sorted-paged-list, no-build |
| C4 Actors can act | settled | — | Sandbox users only; search reveals nothing the list does not |
| C5 Non-goals and adjacent PRDs | settled | — | `docs/prd/` is empty; adjacent: none |
| C6 Kill assumption | asked | Q2 | Kill threshold set by PM; main claim assumed |
| C7 Success measurable | asked | Q2 | Success threshold set by PM; counted in CI, no new data flow |

## questions

### Q1 — Which shape takes the job? (checks: C3)

Which shape should we build for the job "a sandbox user finds one item without scrolling the whole /items list"?

Options:
- A: Name search on /items (the brief's shape). Pros: finds an item in one request; no new storage. Cons: only finds names the user knows; match rule decided in the PRD.
- B: Sorted, paged list by name. Pros: smaller responses; no query logic. Cons: users still scan pages; a long list stays slow.
- C: No build; document how to scroll. Pros: no change, no risk. Cons: the job stays undone.

Recommendation: A. A does the job in one request and keeps the brief's no-new-storage limit. B still makes users scan, and C leaves the job undone.

Answer (PM, question card 0bb3206f-257b-4068-8411-c1d971517c27): A, agreeing with the recommendation. "The brief asks for users to find one item by name without scrolling the whole /items list. Name search on the existing in-memory /items service does that in one request, keeps the brief's no-new-storage limit, and stays inside the brief's stated scope. The PRD must still state the match rule (exact or partial, and case handling) as a testable requirement; choosing A does not settle that." Why not B: a sorted, paged list still makes users scan pages, which is the complaint in the brief. Why not C: documenting how to scroll leaves the job undone.

### Q2 — Kill and success thresholds (checks: C6, C7)

What numbers decide that name search fails, and that it succeeds?

Options:
- A: Strict. Kill: any seeded test item not found by name in one request. Success: 100% of seeded-item name searches return the item in one request, counted by the CI acceptance test each run. Pros: deterministic; one miss stops the PRD. Cons: one edge-case miss blocks the PRD.
- B: Loose. Kill: fewer than 9 of 10 seeded-item searches return the item in one request. Success: at least 9 of 10, counted by CI each run. Pros: tolerates one odd case in ten. Cons: lets a real miss ship; 9 of 10 is arbitrary for a lookup.
- C: Use your number. The outline proposes the thresholds; the PM accepts them at the PRD gate. Pros: fastest. Cons: the bar is set by the agent, not the PM.

Recommendation: A. The job is a single lookup over a small in-memory set, so a deterministic test can check 100%. Any miss means the search is broken.

Answer (PM, question card 12456dc1-5a16-4172-997b-d3d93f29a76b): A, agreeing with the recommendation. "A 100% bar with a kill at any single miss is the right bar for this shape." Why not B: a 9-of-10 bar lets a real defect ship, and the brief gives no source for the number 9. Why not C: the thresholds define the bar the PRD is judged against, so the PM sets them.

## manifest

```json
{
  "id": "INIT-MANDATE-007",
  "status": "complete",
  "read": ["brief", "docs/prd/ (empty: no live PRDs)", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "find-item-by-name", "actor": "sandbox user"}
  ],
  "shapes": [
    {"name": "name-search", "jobs": ["find-item-by-name"], "verdict": "chosen", "q": "Q1"},
    {"name": "sorted-paged-list", "jobs": ["find-item-by-name"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "100% of seeded-item name searches return the item in one request; counted by CI acceptance test; window: each CI run", "q": "Q2"},
    {"for": "kill", "value": "any seeded-item name search misses in one request; window: each CI run", "q": "Q2"}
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
    {"id": "Q1", "checks": ["C3"],
     "question": "Which shape should we build for the job: a sandbox user finds one item without scrolling the whole /items list?",
     "scenario": "The brief asks for name search on the existing in-memory /items service; two other shapes do the same job. The PM owner picks the shape because the choice sets what the PRD commits to.",
     "options": [
       {"id": "A", "text": "Name search on /items (the brief's shape)", "pros": "Finds an item in one request; no new storage", "cons": "Only finds names the user knows; match rule decided in the PRD"},
       {"id": "B", "text": "Sorted, paged list by name", "pros": "Smaller responses; no query logic", "cons": "Users still scan pages; long list stays slow"},
       {"id": "C", "text": "No build; document how to scroll", "pros": "No change, no risk", "cons": "The job stays undone"}
     ],
     "recommendation": "A: does the job in one request and keeps the no-new-storage limit; B still makes users scan; C leaves the job undone",
     "answer": "A — PM's words (question card 0bb3206f-257b-4068-8411-c1d971517c27): agrees with the recommendation. The PRD must still state the match rule (exact or partial, and case handling) as a testable requirement."},
    {"id": "Q2", "checks": ["C6", "C7"],
     "question": "What numbers decide that name search fails, and that it succeeds?",
     "scenario": "The brief's main claim has no cited observation, so it is assumed. The outline cannot pick the thresholds for the PM; they set the bar the PRD is judged against.",
     "options": [
       {"id": "A", "text": "Strict: kill on any seeded-item miss in one request; success at 100% in one request, counted by CI each run", "pros": "Deterministic; one miss stops the PRD", "cons": "One edge-case miss blocks the PRD"},
       {"id": "B", "text": "Loose: kill below 9 of 10; success at least 9 of 10, counted by CI each run", "pros": "Tolerates one odd case in ten", "cons": "Lets a real miss ship; 9 of 10 is arbitrary for a lookup"},
       {"id": "C", "text": "Use your number: the outline proposes the thresholds; PM accepts at the PRD gate", "pros": "Fastest", "cons": "The bar is set by the agent, not the PM"}
     ],
     "recommendation": "A: the job is a single lookup over a small in-memory set, so a deterministic test can check 100%; any miss means the search is broken",
     "answer": "A — PM's words (question card 12456dc1-5a16-4172-997b-d3d93f29a76b): agrees with the recommendation. A 100% bar with a kill at any single miss is the right bar for this shape."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
