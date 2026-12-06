---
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

# INIT-MANDATE-009 — Sandbox notes: leave a note, find it again by tag

## problem

Testers and developers who use `mandate-sandbox-svc` as a practice service find things during a test session (a misaligned button, a slow search). Today the service stores nothing, so a finding has nowhere to go. Source: the brief, "What exists today".

## job

A tester jots a short finding during a session and finds it again later, without scrolling through everything. The brief names one way of doing this (post, list, find by tag in the service). Two other ways exist for the same job:

- list only, with tags shown, so the tester scans the list (shape `post-and-list`);
- no build, with findings kept in a shared document (shape `no-build`).

Shape chosen: post, list, find by tag (Q1: A). `post-and-list` leaves the scrolling the job is meant to avoid. `no-build` gives the sandbox nothing to build or measure.

## users

The developers and testers who use `mandate-sandbox-svc` as a practice service (brief, "Who it is for"). They want a simple place to jot findings and find them later.

## actors

- Tester / developer: posts a note, lists notes, finds notes by tag. Benefits from the job.
- Every other tester who can reach the service: sees every note, including notes they did not write. The service has no sign-in beyond what exists, so it cannot tell testers apart (Q2: A, accepted).
- Walk-through facilitator: counts the testers who succeed and writes the count in the walk-through notes (Q4).

## outcome

A tester posts a note with up to three tags, then finds it again by one of its tags in one try, without scrolling the full list.

Behaviour (from the brief):

- Post: text required, up to 280 characters; up to three optional lowercase-word tags. The service gives the note an id and records when it was posted.
- List: newest first; each note shows id, text, tags and posted time.
- Find by tag: notes carrying that tag, newest first, same shape as the list. An unknown tag returns an empty list, not an error.

## why-now

No trigger found. The brief gives none, and no date. If nothing ships, the harm is low: testers keep jotting findings elsewhere, and the sandbox has one less practice feature. The harm falls on the testers only.

## out-of-scope

Editing or deleting notes, search by text, paging, notes across restarts, any user interface (brief, "Not in this work").

## non-goals

Same as `out-of-scope`, plus the limits the PM accepted:

- No database and no new external service, and no sign-in beyond what exists (brief, "Limits").
- Notes are not private per tester (Q2: A).
- Notes are not written to logs and are lost on restart (Q3: A).

## kill-assumption

Fails if fewer than half of the testers in the next sandbox walk-through post a tagged note and find it again by its tag in one try, without scrolling the full list (Q4: A).

Evidence status of the brief's main claim (that a find-by-tag operation lets testers find a note in one try): **assumed**. Nobody has observed it. No checkable fact decides this, so no spike is needed before the PRD gate.

## adjacent

None. `docs/prd/` holds no live PRD, so no line is touched. `config/service-catalog-drivestream-lab.yaml` lists `mandate-sandbox-svc` as `python-backend`, status `planned`, which is consistent with the brief.

## success-measure

Outcome for the actor: each tester finds their own tagged note again by its tag in one try.

- Counted: testers who post at least one tagged note and find it by its tag in one try, without scrolling the full list.
- Threshold: every tester who takes part. Failed if fewer than half do.
- Window: the next sandbox walk-through.
- Where the count lands: counted by hand by the facilitator and written in the walk-through's own notes. No new data flow in the service.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | One job (jot a finding and find it again). Stated without the brief's solution words. |
| C2 | settled | No trigger; harm if nothing ships is low, to testers only. |
| C3 | asked (Q1) | Three shapes, PM picked post, list, find by tag. |
| C4 | asked (Q2, Q3) | Shared visibility of notes (Q2); server-side in-memory store (Q3). |
| C5 | settled | No live PRD in `docs/prd/`; nothing adjacent. |
| C6 | asked (Q4) | Fails if fewer than half succeed; claim is assumed; no checkable fact. |
| C7 | asked (Q4) | Count, threshold, window and place of the count given. |

## questions

### Q1 of 4 — Which shape does the job? (checks: C3)

- Question: Which way of doing the job do we build?
- When: A tester jots a finding in a session and must find it again without scrolling.
- Options:
  - A: three operations (post, list newest first, find by tag). Pros: meets "find in one try". Cons: three behaviours to build and test.
  - B: post and list only; the tester scans tags in the list. Pros: smallest build. Cons: finding means scrolling the full list.
  - C: no build; a shared document. Pros: zero effort. Cons: no tags, nothing to practise or measure.
- Recommendation: A, because only A gives find-by-tag in one try.
- Answer: "A: post, list newest first, find by tag." (Mandate's policy answered with the recommendation.)

### Q2 of 4 — Who can see a note? (checks: C4)

- Question: Do we accept that every tester sees every note, including notes they did not write?
- When: No sign-in, so the service cannot tell testers apart.
- Options:
  - A: accept shared notes for everyone. Pros: matches the brief, nothing extra. Cons: a sensitive note is visible to all.
  - B: accept, and state that notes are findings only, no secrets. Pros: sets an expectation. Cons: unenforced rule.
  - C: reject; notes private per tester. Pros: privacy. Cons: needs sign-in the brief rules out.
- Recommendation: A, it matches the brief; C needs identity the brief rules out and B adds an unenforced rule.
- Answer: "A: accept shared notes for everyone." (Mandate's policy answered with the recommendation.)

### Q3 of 4 — Where do notes live? (checks: C4)

- Question: Do we accept that the service keeps note text and tags in its own memory and loses them on restart?
- When: Today the service stores nothing; this work makes it keep what testers type beyond the request.
- Options:
  - A: in memory only, not in logs, lost on restart. Pros: matches the brief, no new store. Cons: a restart loses the session's notes.
  - B: in memory, plus note text allowed in logs. Pros: easier debugging. Cons: a second copy of every note.
  - C: reject; notes must survive restart. Pros: notes last. Cons: needs a database or file the brief excludes.
- Recommendation: A, it is exactly the brief's limit and adds no second copy.
- Answer: "A: in memory only, not in logs, lost on restart." (Mandate's policy answered with the recommendation.)

### Q4 of 4 — What counts as success, and when do we call it failed? (checks: C6, C7)

- Question: What number is success, what number is failure, and where is the count kept?
- When: The brief gives the target but no failure line and no place for the count.
- Options:
  - A: success = every tester finds their tagged note in one try; failed if fewer than half; counted by hand in the walk-through notes. Pros: the brief's target plus a failure line. Cons: a grey zone between half and all.
  - B: same success; failed if any tester does not. Pros: no grey zone. Cons: one miss kills it.
  - C: use your number, set after the first walk-through. Pros: numbers from real data. Cons: nothing to check beforehand.
- Recommendation: A, it keeps the brief's target and adds the missing failure line.
- Answer: "A: success = every tester finds their tagged note in one try; failed if fewer than half; counted by hand in walk-through notes." (Mandate's policy answered with the recommendation.)

## manifest

```json
{
  "id": "INIT-MANDATE-009",
  "status": "complete",
  "read": ["brief", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "jot-and-find-again", "actor": "tester"}
  ],
  "shapes": [
    {"name": "post-and-list", "jobs": ["jot-and-find-again"], "verdict": "not-chosen"},
    {"name": "post-list-find-by-tag", "jobs": ["jot-and-find-again"], "verdict": "chosen", "q": "Q1"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "every note posted", "who": "every other tester who can reach the service", "q": "Q2"}
  ],
  "data_flows": [
    {"data": "note text, tags and posted time", "to": "server-store", "who_can_see": "every tester who can reach the service", "q": "Q3"}
  ],
  "thresholds": [
    {"for": "success", "value": "every tester in the next sandbox walk-through posts a tagged note and finds it by its tag in one try", "q": "Q4"},
    {"for": "kill", "value": "fewer than half of the testers do so in the next sandbox walk-through", "q": "Q4"}
  ],
  "parked": [],
  "challenge": {
    "C1": {"verdict": "settled"}, "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"}, "C4": {"verdict": "asked", "q": "Q2"},
    "C5": {"verdict": "settled"}, "C6": {"verdict": "asked", "q": "Q4"},
    "C7": {"verdict": "asked", "q": "Q4"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"], "question": "Which way of doing the job do we build?",
     "scenario": "A tester jots a finding in a session and must find it again without scrolling.",
     "options": [
       {"id": "A", "text": "Post, list newest first, find by tag", "pros": "meets 'find in one try'", "cons": "three behaviours to build and test"},
       {"id": "B", "text": "Post and list only; the tester scans tags in the list", "pros": "smallest build", "cons": "finding means scrolling the full list"},
       {"id": "C", "text": "No build; a shared document", "pros": "zero effort", "cons": "no tags, nothing to practise or measure"}
     ],
     "recommendation": "A — only A gives find-by-tag in one try; B leaves scrolling and C builds nothing",
     "answer": "A — post, list newest first, find by tag"},
    {"id": "Q2", "checks": ["C4"], "question": "Do we accept that every tester sees every note, including notes they did not write?",
     "scenario": "No sign-in, so the service cannot tell testers apart.",
     "options": [
       {"id": "A", "text": "Accept shared notes for everyone", "pros": "matches the brief, nothing extra", "cons": "a sensitive note is visible to all"},
       {"id": "B", "text": "Accept, and state that notes are findings only, no secrets", "pros": "sets an expectation", "cons": "unenforced rule"},
       {"id": "C", "text": "Reject; notes private per tester", "pros": "privacy", "cons": "needs sign-in the brief rules out"}
     ],
     "recommendation": "A — it matches the brief; C needs identity the brief rules out and B adds an unenforced rule",
     "answer": "A — accept shared notes for everyone"},
    {"id": "Q3", "checks": ["C4"], "question": "Do we accept that the service keeps note text and tags in its own memory and loses them on restart?",
     "scenario": "Today the service stores nothing; this work makes it keep what testers type beyond the request.",
     "options": [
       {"id": "A", "text": "In memory only, not in logs, lost on restart", "pros": "matches the brief, no new store", "cons": "a restart loses the session's notes"},
       {"id": "B", "text": "In memory, plus note text allowed in logs", "pros": "easier debugging", "cons": "a second copy of every note"},
       {"id": "C", "text": "Reject; notes must survive restart", "pros": "notes last", "cons": "needs a database or file the brief excludes"}
     ],
     "recommendation": "A — exactly the brief's limit and adds no second copy",
     "answer": "A — in memory only, not in logs, lost on restart"},
    {"id": "Q4", "checks": ["C6", "C7"], "question": "What number is success, what number is failure, and where is the count kept?",
     "scenario": "The brief gives the target but no failure line and no place for the count.",
     "options": [
       {"id": "A", "text": "Success: every tester finds their tagged note in one try; failed if fewer than half; counted by hand in the walk-through notes", "pros": "the brief's target plus a failure line", "cons": "a grey zone between half and all"},
       {"id": "B", "text": "Same success; failed if any tester does not", "pros": "no grey zone", "cons": "one miss kills it"},
       {"id": "C", "text": "Use your number, set after the first walk-through", "pros": "numbers from real data", "cons": "nothing to check beforehand"}
     ],
     "recommendation": "A — it keeps the brief's target and adds the missing failure line",
     "answer": "A — success: every tester finds their tagged note in one try; failed if fewer than half; counted by hand in the walk-through notes"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
