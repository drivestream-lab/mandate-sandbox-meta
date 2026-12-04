---
id: sandbox-users-1888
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

# Outline: sandbox-users-1888 — find an item by name

Source: the brief (issue document `in--brief`): sandbox users can list items through the /items API but cannot find a specific item without scrolling the whole list. Let users search items by name, using the existing in-memory /items service, with no new storage.

Decision status: no PM answer was available in this run. Each must-ask decision below is recorded as an **assumption** with the recommended choice and a confidence level, for the lane's judge to confirm or change before write-prd.

## job

Find one named item in the /items list without scrolling the whole list. Actor: a sandbox user who already knows roughly what the item is called.

## problem

Sandbox users can list items through the /items API, but the list is only browsable by scrolling. A user who needs one item must read through the whole list. (Source: brief.)

## actors

- **Sandbox user** — lists items and would search them by name. Can act: yes, they already list items.
- **Other callers of /items** — the brief does not say who else can call the service. Search returns the same items to the same caller that the list already returns, so this brief adds no new view of items. Assumption, confidence medium (see Q2 note and C4).

## users

Sandbox users, as above. No other user group is named in the brief.

## outcome

A sandbox user types an item's name and gets back the matching item(s) from the /items service, without scrolling. No change to what a user can see beyond what the list already shows.

## out-of-scope

- New storage of any kind. The brief fixes the existing in-memory /items service as the only store.
- Any change to items' data, including renaming or indexing items as stored data.
- Fuzzy or ranked matching, typo tolerance, and relevance ordering. Assumed out of scope; match rules are a PRD detail the lane may tighten. Confidence medium.

## success-measure

Outcome for the actor: a sandbox user finds a named item in one search, without scrolling.

Counted: exact-name lookups in the check run, one per item the /items service holds. Threshold: 100% return the named item (assumption, see Q2). Window: each check run before the PRD gate. Lands: check-run output recorded in the PRD. Counting real use would need a log, which is a new data flow; none is proposed.

## non-goals

- No new storage (brief).
- No new endpoint or service beyond the existing /items service, assumed; confidence high.
- No change to how the full list behaves for callers who do not search. Assumed; confidence high.
- Fuzzy or ranked search is not part of this initiative (see out-of-scope).

## why-now

No trigger in the brief. Harm if nothing ships: low. Sandbox users spend time scrolling to find items; no one is blocked from the work itself.

## kill-assumption

Fails if the in-memory /items service cannot filter by name without new storage, or if an exact-name lookup misses an item the service holds (see thresholds).

Evidence status of the brief's main claim (sandbox users cannot find an item without scrolling): **assumed**. The brief states it; no usage data is attached.

Checkable fact before the PRD gate: whether the existing in-memory /items service can filter by name with no new storage. This is not checked yet. It is parked to a service engineer, due by the PRD gate. If the answer is no, the name-search shape is dropped and the outline is reopened for a shape decision.

## adjacent

None. `docs/prd/` holds no live PRD at this commit. `config/service-catalog-drivestream-lab.yaml` lists `mandate-sandbox-svc` as planned, with no constraint on /items.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | Job stated as "find one named item without scrolling". The brief's solution (search by name) is one shape of it (see C3). |
| C2 Why now / if we do nothing | settled | No trigger in the brief. Harm: low, to sandbox users. |
| C3 Solution vs job fork | asked — Q1 | Shapes: name search (chosen), paged list with no search (does not let a user go to a named item), no build (leaves the job open). Q1 assumption: name search. |
| C4 Actors can act | settled | Sandbox users can list today; search reads the same items. No exposures or data flows declared. |
| C5 Adjacent PRDs and non-goals | settled | No live PRD; no adjacent line touched (see adjacent). |
| C6 Kill assumption | asked — Q2 | Kill: any exact-name miss, or the service needs new storage. Main claim is assumed. Name-filter fact parked to a service engineer by the PRD gate. |
| C7 Success is measurable | asked — Q2 | Success counted in check-run output before the PRD gate; no production count is proposed, so no new data flow is declared. |

## questions

### Q1 — Which shape meets the job? (checks: C3)

Question: Should the item search be a name search on the existing /items service, a paged list with no search, or no build at all?

Scenario: The brief asks for name search. The outline must still show the other shapes, and the shape choice is a product decision. The artifact cannot settle it alone, so the lane's judge confirms it.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Name search on the existing /items service | Lets a user go straight to a named item; matches the brief | Needs a name filter in the existing service |
| **B** | Paged list with no search | Shorter scroll; no new filter | Does not let a user go to a named item |
| **C** | No build | Zero work | Leaves the job open |

Example to paste: Sandbox users cannot find a named item without scrolling. The outline chooses name search on the existing /items service (shape A), with no new storage.

Recommendation: A. It is the only option that lets a user go straight to a named item, and it is the brief's own ask. Confidence: high.

Answer: UNANSWERED — assumption: A (name search). No PM answer was given in this run; the lane's judge confirms or changes it.

### Q2 — What are the kill and success numbers? (checks: C6, C7)

Question: For the name search, what counts as success and what counts as a kill?

Scenario: The thresholds are numbers only the PM can set. The artifact records a recommended pair so the outline is complete, and the lane's judge confirms or replaces it.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Success: 100% of exact-name lookups in the check run return the named item. Kill: any miss, or the service needs new storage. | Deterministic on an in-memory list; any miss is a defect | Strict; one edge case fails the shape |
| **B** | Success: 95% of exact-name lookups return the named item. Kill: below 80%. | Tolerates edge cases | Hides real misses; the list is in memory, so misses should not happen |

Example to paste: For name search on an in-memory list, an exact-name lookup should always find its item. The outline uses that as the success test and kills the shape on any miss.

Recommendation: A. Exact-name lookup on an in-memory list is deterministic, so any miss points to a defect. Confidence: medium.

Answer: UNANSWERED — assumption: A. No PM answer was given in this run; the lane's judge confirms or changes it.

## manifest

```json
{
  "id": "sandbox-users-1888",
  "status": "complete",
  "read": ["brief", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "find-item-by-name", "actor": "sandbox user"}
  ],
  "shapes": [
    {"name": "name-search", "jobs": ["find-item-by-name"], "verdict": "chosen", "q": "Q1"},
    {"name": "paged-list", "jobs": [], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "100% of exact-name lookups in the check run return the named item; window: each run before the PRD gate; lands: check-run output recorded in the PRD", "q": "Q2"},
    {"for": "kill", "value": "any exact-name lookup miss, or the service needs new storage; window: check run before the PRD gate", "q": "Q2"}
  ],
  "parked": [
    {"check": "C6", "fact": "the in-memory /items service can filter by name with no new storage", "who": "mandate-sandbox-svc engineer (python-backend lane)", "by": "prd gate", "if_no": "name-search shape is dropped and the outline is reopened for a shape decision"}
  ],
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
    {"id": "Q1", "checks": ["C3"], "question": "Should the item search be a name search on the existing /items service, a paged list with no search, or no build at all?",
     "scenario": "The brief asks for name search. The shape choice is a product decision the artifact cannot settle alone; the lane's judge confirms it.",
     "options": [
       {"id": "A", "text": "Name search on the existing /items service", "pros": "Lets a user go straight to a named item; matches the brief", "cons": "Needs a name filter in the existing service"},
       {"id": "B", "text": "Paged list with no search", "pros": "Shorter scroll; no new filter", "cons": "Does not let a user go to a named item"},
       {"id": "C", "text": "No build", "pros": "Zero work", "cons": "Leaves the job open"}
     ],
     "example": "Sandbox users cannot find a named item without scrolling. The outline chooses name search on the existing /items service, with no new storage.",
     "recommendation": "A — the only option that lets a user go straight to a named item, and the brief's own ask. Confidence: high.",
     "answer": "UNANSWERED — assumption: A (name search). No PM answer was given in this run; the lane's judge confirms or changes it."},
    {"id": "Q2", "checks": ["C6", "C7"], "question": "For the name search, what counts as success and what counts as a kill?",
     "scenario": "The thresholds are numbers only the PM can set. A recommended pair is recorded so the outline is complete; the lane's judge confirms or replaces it.",
     "options": [
       {"id": "A", "text": "Success: 100% of exact-name lookups in the check run return the named item. Kill: any miss, or the service needs new storage.", "pros": "Deterministic on an in-memory list; any miss is a defect", "cons": "Strict; one edge case fails the shape"},
       {"id": "B", "text": "Success: 95% of exact-name lookups return the named item. Kill: below 80%.", "pros": "Tolerates edge cases", "cons": "Hides real misses on a list that is in memory"}
     ],
     "example": "For name search on an in-memory list, an exact-name lookup should always find its item. The outline uses that as the success test and kills the shape on any miss.",
     "recommendation": "A — exact-name lookup on an in-memory list is deterministic, so any miss points to a defect. Confidence: medium.",
     "answer": "UNANSWERED — assumption: A. No PM answer was given in this run; the lane's judge confirms or changes it."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
