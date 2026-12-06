---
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

# INIT-MANDATE-009 — Sandbox notes: leave a note, find it again by tag

## summary

- Job: a tester jots a short finding in a session and finds it again later by tag, without scrolling the full list.
- Shape: post a note, list notes newest first, find notes by tag (D-01). Chosen because only this shape gives find-by-tag in one try.
- Notes are shared by every tester, held in the service's memory only, never written to logs, lost on restart (D-02, D-03).
- Success: each tester in the next sandbox walk-through posts a tagged note and finds it by its tag in one try. Failed if fewer than half do (D-04).
- Adjacent changes: none. `supersedes`: none.
- Open assumption: A-01, that find-by-tag lets a tester find a note in one try (assumed). It does not kill the shape: if it is false the feature is removed and nothing is left behind (D-06). The PM confirms it at the next walk-through.
- Two non-blocking open questions: the tag spelling rule (OQ-01) and a limit on the number of notes (OQ-02).

## intent

Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing, so a finding a tester makes during a session has nowhere to go (brief, "What exists today"). After this work a tester can leave a short note, optionally tagged, and get it back later by tag. Source: the brief and the outline, "problem".

## job

A tester jots a short finding during a session and finds it again later, without scrolling through everything. Shapes considered:

- Post, list newest first, find by tag (chosen, D-01).
- List only, with tags shown, so the tester scans the list. Not chosen: it leaves the scrolling the job is meant to avoid.
- No build; findings kept in a shared document. Not chosen: it gives the sandbox nothing to build or measure.

## why-now

No trigger found. The brief gives none and no date. If nothing ships the harm is low: testers keep jotting findings elsewhere and the sandbox has one less practice feature. The harm falls on the testers only.

## success-measure

- Actor: each tester in the walk-through.
- Counted: testers who post at least one tagged note and find it again by its tag in one try, without scrolling the full list.
- Threshold: every tester who takes part. Failed if fewer than half do.
- Window: the next sandbox walk-through.
- Where the count lands: counted by hand by the facilitator and written in the walk-through's own notes (`pm-notes`). No new data flow in the service.

## actors

- Tester / developer: posts a note, lists notes, finds notes by tag.
- Every other tester who can reach the service: sees every note, including notes they did not write. The service has no sign-in beyond what exists, so it cannot tell testers apart (D-02).
- Walk-through facilitator: counts the testers who succeed and writes the count in the walk-through notes.

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | Post a note: text and up to three tags; the service gives it an id and records when it was posted | J-01 |
| CAP-02 | List notes, newest first | J-02 |
| CAP-03 | Find the notes carrying a tag, newest first | J-01, J-03 |

## requirements

| ID | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | A tester posts a note with text of 1 to 280 characters and 0 to 3 tags | The note is kept. The reply gives its id, text, tags and the time it was posted. | unit |
| REQ-02 | CAP-01 | A tester posts a note with no text, text over 280 characters, more than three tags, or a tag that is not a lowercase word | The post is refused with a message naming which rule failed. No note is kept. | unit |
| REQ-03 | CAP-01 | A tester posts the same text and tags twice | Two separate notes exist, each with its own id and posted time. | unit |
| REQ-04 | CAP-02 | A tester asks for the list | Every kept note appears, newest first, each with id, text, tags and posted time. | unit |
| REQ-05 | CAP-02 | A tester asks for the list and no note is kept | An empty list is returned, not an error. | unit |
| REQ-06 | CAP-03 | A tester asks for notes carrying a tag that at least one note carries | Only the notes carrying that tag appear, newest first, in the same shape as the list. | unit |
| REQ-07 | CAP-03 | A tester asks for notes carrying a tag no note carries (including a tag that is not a lowercase word) | An empty list is returned, not an error. | unit |
| REQ-08 | CAP-02 | The service restarts | The list afterwards is empty; earlier notes are gone. | live |
| REQ-09 | CAP-01 | A note is posted, listed or found | The note's text and tags appear in no service log. | inspection |

## journeys

| ID | Steps | CAPs |
|---|---|---|
| J-01 | 1. A tester posts a note tagged `ui`. 2. The tester asks for notes tagged `ui`. 3. The note appears, newest first among the notes carrying `ui`. | CAP-01, CAP-03 |
| J-02 | 1. Testers post "login button misaligned" (ui), "slow search" (perf), "error text unclear" (ui), in that order. 2. A tester asks for the list. 3. All three appear, "error text unclear" first. | CAP-01, CAP-02 |
| J-03 | 1. A tester asks for notes tagged `docs`, which no note carries. 2. An empty list is returned. | CAP-03 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-02 | error (CAP-01) | Refuse, name the failed rule, keep nothing | A bad post must not leave a half-note that later shows up in lists |
| REQ-03 | repeat (CAP-01) | Two notes, two ids | A tester who posts twice must not lose or merge a finding |
| REQ-05 | empty (CAP-02) | Empty list, not an error | A fresh or restarted service is a normal state |
| REQ-07 | empty (CAP-03) | Empty list, not an error | The brief says an unknown tag is not an error |
| REQ-08 | unavailable (CAP-02) | Notes lost on restart, list is empty | The brief accepts loss on restart; the tester should not be surprised by a wrong result |

Other categories: waiting is N/A (the store is the service's own memory; no step makes a tester wait). Unauthorized is N/A (no sign-in exists). Partial is N/A (a post is kept whole or refused whole, REQ-02).

## contracts

No new boundary. One repo (`mandate-sandbox-svc`), no new external service, no second repo reads or writes notes. The post, list and find operations are the service's own surface; their routes and field names belong to the spec, not this PRD.

## nfr

- Security: no sign-in beyond what exists (brief, "Limits"); every tester sees every note (D-02). Untrusted input (note text and tags) is validated (REQ-02, D-05).
- Reliability: notes live in memory and are lost on restart (REQ-08, D-03). Accepted for a sandbox.
- Performance: N/A. A practice service with a handful of testers; the brief sets no speed target.
- Observability: note text and tags are never written to logs (REQ-09, D-03).
- Privacy: notes may hold whatever a tester types. Kept only in memory, visible to all testers, not personal data by intent; testers are told notes are findings (D-02).
- Migration / compatibility: N/A. The service stores nothing today and nothing existing changes.
- Rollback: specified. Removing the feature leaves no data behind because nothing persists.
- Operations: specified. A restart clears all notes (REQ-08).
- Data flow: note text, tags and posted time are kept in the service's memory. Visible to every tester who can reach the service. Kept until restart. Basis: not-personal (a finding about the software, no account or identity involved). Decision D-03.
- Untrusted input: note text and tags supplied by a tester are stored and returned to other testers; handling is validated (length, count and form) (REQ-02, D-05).

## constraints

- In memory only. No database, no new external service, no sign-in beyond what exists (brief, "Limits").
- Text up to 280 characters, required; up to three tags, optional (brief).

## non-goals

- Editing or deleting notes, search by text, paging, notes across restarts, any user interface (brief, "Not in this work").
- Notes private per tester (needs sign-in the brief rules out, D-02).
- Notes written to logs (D-03).
- Adjacent lines: none. `docs/prd/` holds no live PRD, so no line is touched.

## assumptions

| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| A-01 | A find-by-tag operation lets a tester find a note again in one try, without scrolling the full list (brief, "How we will know it works"). | assumed (nobody has observed it; only the walk-through can test it) | REQ-06, REQ-07 | The initiative is called failed if fewer than half succeed (D-04) and the notes feature is removed; nothing is left behind because nothing persists (D-03, D-06). Not shape-killing. | PM, at the next walk-through (release) | open |

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| D-01 | Which shape does the job | A post, list, find by tag; B post and list only; C no build | A | Only A gives find-by-tag in one try; B leaves scrolling, C builds nothing | outline, "Which shape does the job?" (Q1) |
| D-02 | Who can see a note | A shared for everyone; B shared with a findings-only rule; C private per tester | A | Matches the brief; C needs identity the brief rules out; B adds an unenforced rule | outline, "Who can see a note?" (Q2) |
| D-03 | Where notes live | A memory only, not in logs, lost on restart; B memory plus logs; C survive restart | A | The brief's own limit, and no second copy of each note | outline, "Where do notes live?" (Q3) |
| D-04 | What counts as success and failure | A every tester succeeds, failed if fewer than half, counted by hand; B failed if any miss; C number set later | A | Keeps the brief's target and adds the missing failure line | outline, "What counts as success, and when do we call it failed?" (Q4) |
| D-05 | How note text and tags are checked | Validate length, count and form and refuse bad posts; accept anything | Validate and refuse | The brief sets the limits (280 characters, three tags, lowercase words); refusing keeps lists clean | write-prd (follows the brief's limits; no new owner choice) |
| D-06 | How assumption A-01 is confirmed | A not shape-killing: if fewer than half succeed the feature is removed, confirmed at the walk-through; B kill assumption with a paper-list spike before the build; C kill assumption confirmed at the prd gate by judgment | A | The harm of being wrong is low and undoing it leaves nothing behind (nothing persists, D-03); a spike or an evidence-free judgment call costs more than the risk it removes | readiness, "How is the kill assumption A-01 confirmed?" (Q1) |
| D-07 | Whether to test a rival shape before promotion | A skip the rival and promote; B draft a private-to-poster rival | A | D-02 already weighed private notes and rejected them for needing identity the brief rules out; the harm of being wrong is low and nothing persists | readiness, "Draft the rival, or promote without one?" (Q2) |
| D-08 | Which candidate is promoted | A promote the post, list, find-by-tag shape; B revise instead | A | It does the job in the brief, every REQ is observable, lint is clean, and being wrong is cheap because nothing persists (D-03) | promote, "Which candidate do you promote?" (Q3) |

Challenge (carried from the outline):

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | One job; stated without the brief's solution words |
| C2 | settled | No trigger; harm if nothing ships is low, to testers only |
| C3 | asked | Q1: three shapes, the PM chose post, list, find by tag |
| C4 | asked | Q2 shared visibility; Q3 server-side memory store |
| C5 | settled | No live PRD; nothing adjacent |
| C6 | asked | Q4: fails if fewer than half succeed; the claim is assumed |
| C7 | asked | Q4: count, threshold, window and place of the count given |

## seams

- Tester → `mandate-sandbox-svc` → owns the notes in memory and the post, list and find behaviour.
- Facilitator → walk-through notes → owns the count of testers who succeed.

## open-questions

| ID | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|
| OQ-01 | What spelling counts as "a lowercase word" for a tag (letters only, or digits and hyphens too)? | PM | no | spec | Letters a to z only, 1 to 30 characters; repeated tags on one note kept once |
| OQ-02 | Is there a limit on how many notes the service keeps? | PM | no | spec | No limit; a restart clears the notes |

## manifest

```json
{
  "id": "INIT-MANDATE-009",
  "candidate": null,
  "supersedes": null,
  "read": ["docs/outline/INIT-MANDATE-009.md", "docs/prd/INIT-MANDATE-009/1.md", "docs/readiness/INIT-MANDATE-009/report.md", "docs/readiness/INIT-MANDATE-009/questions.md", "config/service-catalog-drivestream-lab.yaml"],
  "outline_questions": ["Q1", "Q2", "Q3", "Q4"],
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["J-01", "J-02"]},
      {"id": "CAP-02", "journeys": ["J-02"]},
      {"id": "CAP-03", "journeys": ["J-01", "J-03"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "unit", "journeys": ["J-01", "J-02"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "unit", "journeys": ["J-01"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "unit", "journeys": ["J-01"]},
      {"id": "REQ-04", "cap": "CAP-02", "evidence": "unit", "journeys": ["J-02"]},
      {"id": "REQ-05", "cap": "CAP-02", "evidence": "unit", "journeys": ["J-02"]},
      {"id": "REQ-06", "cap": "CAP-03", "evidence": "unit", "journeys": ["J-01"]},
      {"id": "REQ-07", "cap": "CAP-03", "evidence": "unit", "journeys": ["J-03"]},
      {"id": "REQ-08", "cap": "CAP-02", "evidence": "live", "journeys": ["J-02"]},
      {"id": "REQ-09", "cap": "CAP-01", "evidence": "inspection", "journeys": ["J-01"]}
    ],
    "journeys": ["J-01", "J-02", "J-03"],
    "contracts": [],
    "open_questions": [
      {"id": "OQ-01", "owner": "PM", "blocking": false, "required_by": "spec", "default": "Letters a to z only, 1 to 30 characters; repeated tags on one note kept once"},
      {"id": "OQ-02", "owner": "PM", "blocking": false, "required_by": "spec", "default": "No limit; a restart clears the notes"}
    ]
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-02", "empty": "n/a: a post always carries text", "unavailable": "n/a: the store is the service's own memory",
      "waiting": "n/a: nothing makes the tester wait", "repeat": "REQ-03",
      "unauthorized": "n/a: no sign-in exists", "partial": "n/a: a post is kept whole or refused whole"},
    "CAP-02": {
      "error": "n/a: the list takes no input", "empty": "REQ-05", "unavailable": "REQ-08",
      "waiting": "n/a: nothing makes the tester wait", "repeat": "n/a: asking twice changes nothing",
      "unauthorized": "n/a: no sign-in exists", "partial": "n/a: the list shows every kept note"},
    "CAP-03": {
      "error": "REQ-07", "empty": "REQ-07", "unavailable": "n/a: the store is the service's own memory",
      "waiting": "n/a: nothing makes the tester wait", "repeat": "n/a: asking twice changes nothing",
      "unauthorized": "n/a: no sign-in exists", "partial": "n/a: the result shows every matching note"}
  },
  "success": {
    "counted_by": "actor",
    "counted": "testers who post at least one tagged note and find it again by its tag in one try, without scrolling the full list",
    "threshold": "every tester who takes part; failed if fewer than half do",
    "window": "the next sandbox walk-through",
    "lands_in": "pm-notes"
  },
  "data_flows": [
    {"data": "note text, tags and posted time", "from": "tester", "to": "server-store",
     "who_can_see": "every tester who can reach the service", "retention": "until the service restarts",
     "basis": "not-personal", "decision": "D-03"}
  ],
  "untrusted_input": [
    {"input": "note text and tags supplied by a tester", "used_where": "stored in service memory and returned to every tester who lists or finds notes",
     "handling": "validated", "decision": "D-05"}
  ],
  "nfr": {"areas": {"security": "specified", "reliability": "specified", "performance": "n/a", "observability": "specified",
                    "privacy": "specified", "migration": "n/a", "rollback": "specified", "operations": "specified"}},
  "adjacent": [],
  "exposures": [{"what": "every note posted", "who": "every other tester who can reach the service", "decision": "D-02"}],
  "assumptions": [{"id": "A-01", "evidence": "assumed", "kills_shape": false,
                   "confirm_by": {"who": "product-manager", "stage": "release"}, "status": "open"}],
  "decisions": [
    {"id": "D-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "D-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "D-03", "kind": "data-flow", "source_stage": "outline", "q": "Q3"},
    {"id": "D-04", "kind": "success", "source_stage": "outline", "q": "Q4"},
    {"id": "D-05", "kind": "scope", "source_stage": "write-prd"},
    {"id": "D-06", "kind": "success", "source_stage": "readiness", "q": "Q1"},
    {"id": "D-07", "kind": "red-team-skip", "source_stage": "readiness", "q": "Q2"},
    {"id": "D-08", "kind": "promote", "source_stage": "promote", "q": "Q3"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "asked", "C5": "settled", "C6": "asked", "C7": "asked"},
  "promote": {"q": "Q3", "chosen_n": 1, "readiness_recommended": 1, "why": "Promote candidate 1.", "answers": []},
  "handoff": {"stage": "write-prd", "outcome": "promoted", "next": "prd-pr-action"}
}
```
