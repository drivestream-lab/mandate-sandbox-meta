---
id: INIT-MANDATE-008
supersedes:
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.6
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-sonnet-5-5
---

# INIT-MANDATE-008 — Sandbox items catalogue

## summary

- Job: let a developer or tester keep named records in `mandate-sandbox-svc` and find one by part of its name (brief).
- Shape: add, list and search by name, over one shared in-memory list (D-01, the PM's answer to outline question "Which shape does the job?"). Add-and-search-only, add-and-list-only and no-build were considered and not chosen.
- Every caller sees every item; items are lost on restart; accepted as briefed (D-02, D-03).
- Success: within 30 days of release, at least one tester or developer adds an item and finds it by part of its name; the PM records it in pm-notes (D-07). Kill: the build test fails (a tester cannot add three items and find one by part of its name in one request) or a search over 1,000 items takes 200 ms or more (D-04, D-07).
- Adjacent PRDs: none; `supersedes`: none.
- Open assumption: A-01, that a plain scan of 1,000 in-memory items meets 200 ms. Unchecked; confirmed at spike.
- Promoted: the PM skipped the red team (D-08) and promoted this shape, the only one drafted (D-09).
- Decided in readiness: duplicate names are allowed (D-05), blank search text returns all items (D-06), success is an actor outcome and the build test is the kill (D-07).

## intent

Today `mandate-sandbox-svc` has `/health` and an empty `/internal/v1` router; it keeps nothing and finds nothing (brief). People who practise on it have no realistic feature to work on. After this ships, a tester can add named items, see them all, and find some by part of a name. The reason is the missing practice feature, not the endpoint list the brief proposes.

## job

Keep named records in the sandbox service and find one by part of its name. Shapes considered (outline question "Which shape does the job?"):

- Add + list + search: chosen. It covers the whole job, and a plain list lets a tester check what was stored.
- Add + search only (blank search lists all): not chosen. It hides the full list behind a search.
- Add + list only: not chosen. It cannot find an item by name, so the job is half done.
- No build (practise on another service): not chosen. The brief says there is nothing to build on today.

## why-now

No trigger is recorded in the brief; "no trigger". If nothing ships: the harm is low, borne by developers and testers who keep having no realistic feature to practise on.

## success-measure

Outcome for the actor: within 30 days of release, at least one tester or developer adds an item and finds it by part of its name.

- Counted by: the tester or developer (the actor), who does it; the PM counts the people who did and records it by hand.
- Threshold: at least 1 tester or developer.
- Window: 30 days from release.
- Lands in: pm-notes; no new data flow and no logging in the service (D-07).
- Kill: the build test fails (a tester cannot add three items and find one by part of its name in one request), or a search over 1,000 items takes 200 ms or more (D-07, REQ-09). The build test stays a kill test, not the success measure.

## actors

- Tester / developer: adds items, lists them, searches by name. Can act: the service is reachable with no sign-in beyond today's.
- Every other caller of the service: can also see and search all items, because the store is shared and unauthenticated. The brief did not name them; accepted (D-02).

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | Add an item with a name and an optional description | J-01 |
| CAP-02 | List all items, oldest first | J-01, J-02 |
| CAP-03 | Search items by part of the name | J-01, J-02 |

## requirements

| ID | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | A caller adds an item with a name of 1 to 100 characters and optionally a description of up to 500 characters | The service answers with the new item: an id the service gave, the name, the description (empty if none) and the time it was created; the item then shows in the list | live |
| REQ-02 | CAP-01 | A caller adds an item with no name, a blank name, a name over 100 characters, or a description over 500 characters | The service refuses with a message that says which field is wrong and why; nothing is stored and the list is unchanged | live |
| REQ-03 | CAP-01 | A caller adds a second item with the same name as an existing item | Both items are kept as separate items with different ids (D-05) | unit |
| REQ-04 | CAP-02 | A caller asks for the list when items exist | The service returns every item, oldest first, each with id, name, description and created time | live |
| REQ-05 | CAP-02 | A caller asks for the list when no item has been added, or after the service has restarted | The service returns an empty list, not an error | live |
| REQ-06 | CAP-03 | A caller searches with text that is part of one or more names, in any mix of upper and lower case | The service returns exactly the items whose name contains that text, ignoring case, oldest first, in the same item shape as the list | live |
| REQ-07 | CAP-03 | A caller searches with text that no name contains | The service returns an empty list, not an error | live |
| REQ-08 | CAP-03 | A caller searches with blank text (nothing or only spaces) | The service returns every item, oldest first, the same as the list (D-06) | unit |
| REQ-09 | CAP-03 | A caller searches while 1,000 items are kept | The answer arrives in under 200 ms on a laptop | unit |

Example from the brief: after adding "Blue mug", "Green mug" and "Desk lamp", searching "mug" returns Blue mug then Green mug; "LAMP" returns Desk lamp; "chair" returns an empty list (REQ-06, REQ-07).

## journeys

| ID | Steps | CAPs |
|---|---|---|
| J-01 | 1. A tester adds "Blue mug". 2. Adds "Green mug". 3. Adds "Desk lamp". 4. Searches "mug" and sees Blue mug then Green mug. | CAP-01, CAP-02, CAP-03 |
| J-02 | 1. A tester lists items and sees all of them, oldest first. 2. Searches text no name contains and sees an empty list. 3. After a restart, lists again and sees an empty list. | CAP-02, CAP-03 |

## negative-paths

| REQ | Category | Condition | Required behaviour | Why it matters |
|---|---|---|---|---|
| REQ-02 | error, empty (CAP-01) | Name missing or blank, or a field too long | Refused with a clear message; nothing stored | A bad item would break the list and search shape testers rely on |
| REQ-03 | repeat (CAP-01) | Same name added twice | Two items with different ids | Testers repeat requests; a silent merge or a refusal would surprise them |
| REQ-05 | empty (CAP-02) | No items yet, or just restarted | Empty list, not an error | Restart loses items by design; callers must not see a failure |
| REQ-07 | empty (CAP-03) | No name contains the text | Empty list, not an error | The brief requires this |
| REQ-08 | error (CAP-03) | Blank search text | Returns all items | One predictable result instead of a guess |

Not applicable, each with why:

- Unavailable: n/a, the store lives inside the running service and calls nothing else.
- Waiting: n/a, every call is answered at once from memory; REQ-09 bounds the slowest search.
- Unauthorized: n/a, there is no sign-in (D-02).
- Partial: n/a, an item is added whole or refused whole (REQ-02); a list or search returns whole items.
- Repeat for list and search: n/a, reading changes nothing, so repeating gives the same answer.

## contracts

| ID | Provider | Consumer | Logical operation |
|---|---|---|---|
| CTR-01 | `mandate-sandbox-svc` | tester-developer (callers of the service; no other repo consumes it) | Add an item, list items, search items by name text |

- Item: id (given by the service), name, description (empty if none), created time.
- Invariants: lists and search results are oldest first; search matching ignores case and means "name contains the text".
- Errors: a refused add says which field is wrong; list and search never fail for want of a match.
- Boundary: inside one repo (`mandate-sandbox-svc`, catalogue stack `python-backend`); the new surface is the three operations above.

## nfr

- Security: specified. No sign-in, as today; any caller can add, list and search (D-02). Untrusted input handling is below.
- Reliability: specified. Items live in memory only and are lost on restart (REQ-05, D-03).
- Performance: specified. Search over 1,000 items answers in under 200 ms on a laptop (REQ-09). No bound is set above 1,000 items.
- Observability: n/a, a sandbox service; the service records nothing about use, and the PM notes the success count by hand (D-07).
- Privacy: specified. Items are not personal data, and are shared with every caller (D-03). If someone types personal data into an item it is also shared; this is accepted with D-02.
- Migration/compatibility: n/a, there is no stored data and no earlier version of these operations.
- Rollback: specified. Removing the feature loses nothing, because nothing outlives a restart.
- Operations: specified. No new service, database or setting (brief).

Untrusted input:

- Item name and description (supplied by a caller, stored in memory, returned in lists and searches): validated for length (name 1 to 100, description up to 500) and returned as plain data; there is no user interface (D-05 for the repeat rule).
- Search text (supplied by a caller, used to match names, not stored): not rendered or kept (D-06).

Data flows:

- Item name and description go from the tester to the service's in-memory store. Who can see it: every caller of the service. Kept until the service restarts. Basis: not personal data (D-03).

## constraints

- Keep everything in memory in the running service; items are lost on restart (brief).
- No database, no new external service, no sign-in beyond today's (brief).
- Name required, up to 100 characters; description optional, up to 500 characters (brief).

## non-goals

- Editing or deleting items: the brief leaves them out; a mistaken item stays until restart.
- Paging: the list returns everything; fine for a sandbox.
- Sorting options: always oldest first.
- Keeping items across restarts: the brief accepts the loss.
- Any user interface: callers use the service directly.
- A database, a new external service, or sign-in beyond what exists today.
- Adjacent PRDs: none. There are no live PRDs in `docs/prd/`, so no line is changed.

## assumptions

| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| A-01 | A plain scan of 1,000 in-memory items answers a search in under 200 ms on a laptop | none: checkable, nobody has measured it | REQ-09 | The shape fails its kill test; the PM reopens the shape (a faster lookup would be a spec question) | principal-engineer, at spike | open |

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| D-01 | Shape (shape) | Add+list+search; add+search; add+list; no build | Add+list+search | It covers the whole job at small scope and lets a tester check what was stored | Outline, question "Which shape does the job?" |
| D-02 | Everyone who can reach the service sees every item (exposure) | Accept as briefed; accept and keep item text out of logs; private per caller | Accept as briefed | It is what the brief asks for; private items need sign-in, which the brief rules out | Outline, question "Shared in-memory store, who sees what is kept?" |
| D-03 | Item text is kept in one shared in-memory list, visible to all callers, until restart (data-flow) | Same options as D-02 | Accept as briefed | Matches the brief; items are not personal data and are lost on restart | Outline, question "Shared in-memory store, who sees what is kept?" |
| D-04 | Success and kill thresholds (success) | Brief's test; add a 30-day usage count; other numbers | Brief's test is success and kill, recorded in the service's test results. Replaced by D-07 for the success measure | The PM's own numbers, checkable now, no new data flow | Outline, question "Success and kill thresholds" |
| D-05 | The same name may be added twice (user-visible) | Allow duplicates as separate items; refuse duplicates; merge | Allow, separate ids | Repeated requests never fail and no rule is added beyond the brief; refusing needs case and space rules for little gain, merging hides data | Readiness, question "Can the same name be added twice?" |
| D-06 | Blank search text returns all items (user-visible) | Return all; refuse as an error; return nothing | Return all | It follows from "name contains the text" and needs no extra error rule; refusing adds a rule, and an empty list would look like no match when no text was sent | Readiness, question "What does a search with blank text return?" |
| D-07 | Success is an actor outcome within 30 days, recorded in pm-notes; the build test stays the kill (success) | Actor outcome in 30 days recorded in pm-notes; keep the test as success; add a usage count from the service | Actor outcome in 30 days, recorded in pm-notes; build test is the kill | Success must be an action of the tester or developer, not a pass of the service's own test; a usage count would add a data flow and logging the brief ruled out | Readiness, question "What does the success measure count?" |
| D-08 | Skip the rival shape and red team (red-team-skip) | Skip the rival; draft a rival that keeps items per caller-chosen collection | Skip | The rival only hides items behind a caller-chosen name, which is not real privacy without sign-in, and adds a concept to a minimal sandbox; the shared list matches the brief and nothing personal is held | Readiness, question "Draft the rival, or promote without one?" |
| D-09 | Promote this shape to the live PRD (promote) | Promote; revise again | Promote | The shape is handover yes with no material FAIL, answers Q1 to Q3 are folded in as D-05 to D-07, and the red team was skipped through D-08 | Promote, question "Which candidate do you promote?" |

Challenge:

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | Single job (keep and find named records) for one actor, stated without the endpoint list |
| C2 | settled | No trigger in the brief; harm low if nothing ships |
| C3 | asked | Four shapes named including no build; PM picked add+list+search (D-01) |
| C4 | asked | Shared store means every caller sees all items; PM accepted (D-02) |
| C5 | settled | `docs/prd/` is empty, so no adjacent line |
| C6 | asked | Kill threshold: the build test fails or search takes 200 ms or more (D-04, D-07) |
| C7 | asked | Success is an actor outcome within 30 days, lands in pm-notes (D-07, replacing D-04) |

Confidence: D-01 to D-09 high (answered by the owner in outline, readiness and promote). Low-cost to change: a different D-05 or D-06 changes REQ-03 or REQ-08 only. D-07's numbers (at least 1 person in 30 days) are the PM's own and can be raised once there is a usage baseline.

## seams

- Tester / developer → `mandate-sandbox-svc` → owns the item list, the three operations and the service's tests.
- Product manager → `mandate-sandbox-meta` → owns this PRD.
- No other repo takes part.

## open-questions

None. The two points the brief leaves open, duplicate names and blank search text, are decided in D-05 and D-06, so spec has no user-visible outcome to guess.

## manifest

```json
{
  "id": "INIT-MANDATE-008",
  "candidate": null,
  "supersedes": null,
  "read": ["brief", "docs/outline/INIT-MANDATE-008.md", "docs/prd/INIT-MANDATE-008/1.md", "docs/readiness/INIT-MANDATE-008/questions.md", "docs/readiness/INIT-MANDATE-008/report.md", "config/service-catalog-drivestream-lab.yaml"],
  "outline_questions": ["Q1", "Q2", "Q3"],
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["J-01"]},
      {"id": "CAP-02", "journeys": ["J-01", "J-02"]},
      {"id": "CAP-03", "journeys": ["J-01", "J-02"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["J-01"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "live", "journeys": ["J-01"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "unit", "journeys": ["J-01"]},
      {"id": "REQ-04", "cap": "CAP-02", "evidence": "live", "journeys": ["J-01", "J-02"]},
      {"id": "REQ-05", "cap": "CAP-02", "evidence": "live", "journeys": ["J-02"]},
      {"id": "REQ-06", "cap": "CAP-03", "evidence": "live", "journeys": ["J-01"]},
      {"id": "REQ-07", "cap": "CAP-03", "evidence": "live", "journeys": ["J-02"]},
      {"id": "REQ-08", "cap": "CAP-03", "evidence": "unit", "journeys": ["J-02"]},
      {"id": "REQ-09", "cap": "CAP-03", "evidence": "unit", "journeys": ["J-01"]}
    ],
    "journeys": ["J-01", "J-02"],
    "contracts": [{"id": "CTR-01", "provider": "mandate-sandbox-svc", "consumer": "tester-developer"}],
    "open_questions": []
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-02", "empty": "REQ-02", "unavailable": "n/a: the store is inside the running service and calls nothing else",
      "waiting": "n/a: every call is answered at once from memory", "repeat": "REQ-03",
      "unauthorized": "n/a: no sign-in (D-02)", "partial": "n/a: an item is added whole or refused whole"
    },
    "CAP-02": {
      "error": "n/a: the list takes no input that can be wrong", "empty": "REQ-05", "unavailable": "n/a: the store is inside the running service",
      "waiting": "n/a: every call is answered at once from memory", "repeat": "n/a: reading changes nothing",
      "unauthorized": "n/a: no sign-in (D-02)", "partial": "n/a: a list returns whole items"
    },
    "CAP-03": {
      "error": "REQ-08", "empty": "REQ-07", "unavailable": "n/a: the store is inside the running service",
      "waiting": "n/a: every call is answered at once; REQ-09 bounds the slowest search", "repeat": "n/a: reading changes nothing",
      "unauthorized": "n/a: no sign-in (D-02)", "partial": "n/a: a search returns whole items"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "testers or developers who add an item and find it by part of its name",
    "threshold": "at least 1 person",
    "window": "30 days from release",
    "lands_in": "pm-notes"
  },
  "data_flows": [
    {"data": "item name and description", "from": "tester-developer", "to": "server-store",
     "who_can_see": "every caller of the service", "retention": "until the service restarts", "basis": "not-personal", "decision": "D-03"}
  ],
  "untrusted_input": [
    {"input": "item name and description", "used_where": "stored in the in-memory list and returned in lists and searches", "handling": "validated", "decision": "D-05"},
    {"input": "search text", "used_where": "matched against names; not stored or returned", "handling": "not-rendered", "decision": "D-06"}
  ],
  "nfr": {"areas": {"security": "specified", "reliability": "specified", "performance": "specified",
                    "observability": "n/a", "privacy": "specified", "migration": "n/a",
                    "rollback": "specified", "operations": "specified"}},
  "adjacent": [],
  "exposures": [
    {"what": "every item's name and description", "who": "any other caller of the service who did not enter it", "decision": "D-02"}
  ],
  "assumptions": [
    {"id": "A-01", "evidence": "none", "kills_shape": true,
     "confirm_by": {"who": "principal-engineer", "stage": "spike"}, "status": "open"}
  ],
  "decisions": [
    {"id": "D-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "D-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "D-03", "kind": "data-flow", "source_stage": "outline", "q": "Q2"},
    {"id": "D-04", "kind": "success", "source_stage": "outline", "q": "Q3", "replaced_by": "D-07"},
    {"id": "D-05", "kind": "user-visible", "source_stage": "readiness", "q": "Q1"},
    {"id": "D-06", "kind": "user-visible", "source_stage": "readiness", "q": "Q2"},
    {"id": "D-07", "kind": "success", "source_stage": "readiness", "q": "Q3"},
    {"id": "D-08", "kind": "red-team-skip", "source_stage": "readiness", "q": "Q4"},
    {"id": "D-09", "kind": "promote", "source_stage": "promote", "q": "Q5"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "asked",
                "C5": "settled", "C6": "asked", "C7": "asked"},
  "promote": {"q": "Q5", "chosen_n": 1, "readiness_recommended": 1,
              "why": "Mandate's policy: the skill's own recommendation (A); the delivery-authority policy answers every question with it",
              "answers": []},
  "handoff": {"stage": "write-prd", "outcome": "promoted", "next": "prd-pr-action"}
}
```
