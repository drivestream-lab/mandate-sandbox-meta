---
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# INIT-MANDATE-902 — Unknown-route 404 names the request

## summary

- Job: a tester with a valid token who calls a route that does not exist tells, from the 404 alone, which method and path they asked for, so a typo can be told from a missing feature.
- Shape: the unknown-route 404 body names the method and path beside the existing `detail` field, which keeps its value (PDC-01, scope set by PDC-09). Only unknown routes change. Wrong-method responses, known-route 404s, `GET /health` and every authentication response stay as they are, including the 401 for a request without a valid token.
- Success: on two counts, every tester who meets a missing route in the sandbox walk-through names the method and path from the 404 alone and calls the route a typo or a missing feature, matching the facilitator's answer key (PDC-03). Fewer than half on either count: the change is reverted. No tester meets a missing route: not yet a success (PDC-06). The walk-through is named by its date once scheduled (PDC-04, OPQ-02).
- Adjacent changes: `INIT-MANDATE-009` (sandbox notes, same service). Once its routes are built, an unknown route on them returns this 404 body. No line of its PRD is reversed or edited (PDC-05). `supersedes`: none.
- Open assumptions: ASM-01, that the scoped change leaves the 405, the known-route 404, `GET /health` and the 401 unchanged. The Tech Lead confirms it at the spike; if it fails, the shape comes back to the PM. ASM-02, that a tester names and calls the route from the 404 alone (assumed; the walk-through tests it).

## intent

Today `mandate-sandbox-svc` answers any route it does not have with its default 404 body, `{"detail": "Not Found"}`. That body does not say which method and path were asked, so a tester in a walk-through cannot tell a typo from a missing feature without reading the code. After this work the same 404 also names the method and path the tester asked. Authentication is not touched: a request without a valid token still gets the 401 it gets today, so the walk-through testers call with a valid token.

## job

A tester who calls a route that does not exist, with a valid token, can tell from the 404 alone which method and path they asked for, and so tell a typo from a missing feature without reading the code.

Shapes considered:

- **Error body names the request** (chosen, PDC-01; scope set by PDC-09): the 404 body names the method and path asked, beside `detail`, for unknown routes only. The tester reads it in the response to the mistyped call.
- **Response header names the request** (not chosen): easy to miss in a browser or a walk-through, and a path in a header needs encoding care that a body does not.
- **No build: route list in the README** (not chosen): the tester leaves the session, the list goes stale, and it does not say which request failed.

The job has one actor, so it is not a bundle.

## why-now

- **Trigger:** the next sandbox walk-through, where testers meet unknown routes.
- **If nothing ships:** the harm is low and falls on testers, who lose time on typos that the 404 does not explain.

## success-measure

- **Actor:** the tester in the sandbox walk-through, calling with a valid token. The facilitator counts.
- **Counted:** testers who meet a missing route in the walk-through, on two counts, each from the 404 alone:
  1. **Naming:** the tester names the method and the path they sent. This count stays as a diagnostic: a tester who does not name them did not read the 404.
  2. **Outcome:** the tester calls the route a typo or a missing feature. Before the session the facilitator fixes an answer key, typo or missing feature with one line of reason for each route, and judges each call against it. A call counts only when it matches the key.
- **Threshold:** the same bands on each count. Success: every such tester does. Revert: fewer than half do, on either count, and the change is reverted. Not yet a success: at least half but not every tester does, on either count. The change stays, the notes record the count, and the Senior Product Manager decides from the notes whether to re-test or revert. Zero testers who meet a missing route is not yet a success, whatever the bands say (PDC-06): the change stays and the notes record zero.
- **Window:** the sandbox walk-through, named by its date once it is scheduled (PDC-04, OPQ-02). No minimum number of testers: the bands apply to whatever testers meet a missing route in it.
- **Where the count lands:** the walk-through notes (`pm-notes`): both counts, and how many testers met a missing route. The date goes into the release plan and the walk-through notes before the session. The count is made by hand by the facilitator. No data flow in the service.

## actors

- **Tester in a sandbox walk-through** (the job's actor): calls routes with a valid token, reads the 404, and calls the route a typo or a missing feature from it.
- **Walk-through facilitator:** before the session fixes the answer key, typo or missing feature with one line of reason for each route. During the session judges each typo call against it, and writes both counts and the number of testers who met a missing route in the walk-through notes.
- **Every other caller with a valid token** (developers, other testers): gets the same new body for an unknown route, echoing its own method and path. Nothing new is shown to anyone who did not send the request.
- **A caller without a valid token:** gets the 401 it gets today on any path that requires a token. Paths that need no token (`/health`, `/internal`) are answered as they are today, and an unknown route beneath them gets the new body, which shows only that caller's own method and path.

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | An unknown-route 404 names the method and path the caller sent, beside `detail`, for a request that authentication does not refuse | JRN-01 |

## requirements

| ID | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | A caller sends a request to a route the service does not have, with any method and any path, and authentication does not refuse it (the caller holds a valid token, or the path needs none) | The 404 response body names the HTTP method and the path the caller sent, as the fields `method` and `path`, in the same JSON response, beside the `detail` field, and `detail` keeps its current value | live |
| REQ-02 | CAP-01 | The method or path the caller sent contains characters that have meaning in JSON or markup | The body remains valid JSON, and the method and path appear as the text the caller sent, not altered or interpreted | unit |
| REQ-03 | CAP-01 | A caller sends a request to a route the service has with a method it does not accept, asks a route the service has for an item it does not hold, asks for `GET /health`, or makes any successful request | Status and body are the same as the service sends today for that request: a 405 for a wrong method, a known route's 404 for an item it does not hold, the `GET /health` response, and every successful response | live |
| REQ-04 | CAP-01 | A caller without a valid token sends a request to a route the service does not have, on a path that requires a token | The response is the 401 the service returns today, with no `method` or `path` field | live |

## journeys

| ID | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. A tester with a valid token calls a mistyped or old route. 2. The 404 body names the method and path asked, beside `detail`. 3. The tester fixes the typo, or records a missing feature. | CAP-01 |

## negative-paths

| REQ | Category | Condition | Required behaviour | Why it matters |
|---|---|---|---|---|
| REQ-02 | error | Method or path with JSON or markup characters | Body stays valid and shows the text as sent | A malformed body would hide the very detail the tester needs |
| REQ-03 | error | A wrong method on an existing route, or a known route asked for an item it does not hold | Unchanged response | Keeps the change from altering a response clients rely on |
| REQ-01 | repeat | The same unknown route is called again | Same 404 body each time | A tester who retries must see the same answer |
| REQ-04 | unauthorized | A request without a valid token to a route the service does not have, on a path that requires a token | The 401 the service returns today, unchanged | A caller without a token is told no more than the service tells them today |
| — | empty | No request method or path | n/a: every request has a method and a path | — |
| — | unavailable | The service cannot answer | n/a: the body is built from the request already received, with no dependency | — |
| — | waiting | Any | n/a: the response is returned in the same request; there is no waiting state | — |
| — | partial | Body partly written | n/a: the body is returned whole or not at all | — |

## contracts

No new boundary: the 404 body is the service's own response to its own caller. No other repo or service reads it.

## nfr

- **Security:** the caller's method and path are untrusted input rendered into the 404 body. They are handled as literal text that keeps the body valid JSON (REQ-02). The body shows only the caller's own request back to that caller. Basis: decision PDC-01.
- **Reliability:** an unknown route returns its 404 in the same response, as the service does today. The change adds no failure path (REQ-02). Authentication runs as it does today, so the change adds no failure path there either (REQ-04). The bound is that single response, not a new figure.
- **Performance:** the body is built from the request already received: no lookup, no I/O, and no extra round trip.
- **Observability:** no logging and no metrics. The counts live in the walk-through notes (`pm-notes`).
- **Privacy:** no data flow beyond the request. The body returns the caller's own method and path to that caller and nowhere else.
- **Migration / compatibility:** `detail` keeps its value. The body gains two fields, `method` and `path`, added beside `detail`. The change is additive: no existing field is removed, renamed or changed in value. Clients that read only `detail` are unaffected.
- **Rollback:** revert the change; the 404 body returns to `{"detail": "Not Found"}`. This is also the revert path when the success bands fail (PDC-03).
- Other areas N/A: operations, because nothing new is run, deployed or watched.

## constraints

- The 404 body keeps the `detail` field and its value.
- Only unknown-route 404 responses change. A 404 that a known route returns for an item it does not hold keeps its current body. A wrong method on an existing route keeps its response.
- Authentication keeps its order and what it refuses (REQ-04).
- Read-only: no new storage, no logging, no metrics.
- An unknown route beneath `/health` or `/internal` is an unknown route and gets the new body; `GET /health` itself is unchanged.

## non-goals

- Other error statuses, such as a wrong method on an existing route, keep their current responses.
- A known route's 404 for an item it does not hold keeps its current body. The new body is not applied to every 404 (PDC-05).
- `GET /health` is unchanged.
- No change to authentication: its position before routing and its 401 for a request without a valid token stay as they are. Moving the echo ahead of authentication is out of scope (PDC-09).
- No response header carries the request (the header shape was not chosen, PDC-01).
- No change to logging, metrics or storage.
- Adjacent live PRDs: `INIT-MANDATE-009` (sandbox notes, same service) is amended by one declared line: once its routes are built, an unknown route on them returns this 404 body. No line of its PRD is reversed or edited (PDC-05). Its PRD still says "Adjacent lines: none"; this declaration is the record of the change. `INIT-MANDATE-001` (fx-web and fx-api, not this service) is not touched. It stands.

## assumptions

| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | A scoped unknown-route handler can change the 404 and leave the other statuses and bodies, `GET /health` included, as the service returns them now, and leave the 401 for a request without a valid token unchanged | none: a checkable fact nobody has checked yet. The Tech Lead's read of `mandate-sandbox-svc` `develop` (MAN-432, medium confidence, not run) is a belief, not a check | REQ-03, REQ-04 | The shape goes back to the PM as a new question before any build | Tech Lead (mandate-sandbox-svc), at the spike: a scoped unknown-route handler with tests showing the 405, the known-route 404 and `GET /health` unchanged | open |
| ASM-02 | A tester who meets a missing route names the method and path from the 404 alone, and calls it a typo or a missing feature from the 404 alone | assumed (nobody has observed it) | REQ-01 | The change is reverted (PDC-03: fewer than half on either count) | Senior Product Manager, release | open |

ASM-01 is a checkable fact, so its evidence is none, not an assumption about people. A kill assumption with no evidence must be confirmed at promote, prd-gate or spike; it is set to spike, the first stage where a build can test it. It stays a kill assumption owned by the Tech Lead, so a failure sends the shape back to the PM (PDC-09).

## decisions

| ID | Kind | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|---|
| PDC-01 | shape | Which shape tells the tester the method and path asked | A: error body names them; B: response header; C: README route list | A, scope narrowed by PDC-09 | The tester reads the body in the same response, with no step outside the service. B is easy to miss and needs encoding care. C leaves the session and does not say which request failed. | Stage outline, question "Which shape tells the tester the method and path asked?" (Senior Product Manager, MAN-412) |
| PDC-02 | success | What counts as success, and when the change is called failed (first answer) | A: every tester names them (success); fewer than half, revert. B: at least three in four, success | A, with the middle band stated | Replaced by PDC-03: the walk-through now counts two things, and the bands on each are set there. | Stage outline, question "What counts as success, and when do we call it failed?" (Senior Product Manager, MAN-413) |
| PDC-03 | success | What the walk-through counts, and the bands on each count | A: naming count only; B: typo-or-missing-feature count only; C: both, the same bands on each | C | Naming alone tests whether the 404 echoes the request, not whether a tester can tell a typo from a missing feature. The typo call alone drops the naming check the echo rests on. The naming count stays as a diagnostic. The facilitator fixes an answer key per route before the session. | Stage readiness, question "What the walk-through counts" (Senior Product Manager, MAN-420) |
| PDC-04 | success | Which walk-through is the success window, and whether a minimum number of testers applies | A: name it by date once scheduled, no minimum; B: a minimum number of testers, set later; C: keep "the next walk-through" open | A | The bands already hold every tester who meets a missing route to the same bar. A new minimum is a figure no walk-through has tested. The date goes into the release plan and the walk-through notes before the session. | Stage readiness, question "Which walk-through is the success window?" (Senior Product Manager, MAN-422) |
| PDC-05 | adjacent-change | Whether the new 404 body reaches the routes of INIT-MANDATE-009 | A: accept, declared as an adjacent change; B: limit to routes that exist now; C: hold until the owner of INIT-MANDATE-009 has read it | A | One 404 rule means one thing for a tester to learn; B gives two behaviours on one service. No line of INIT-MANDATE-009 changes. A known route's 404 for an item it does not hold keeps its current body. | Stage readiness, question "Does the 404 change reach INIT-MANDATE-009?" (Senior Product Manager, MAN-421) |
| PDC-06 | success | What a walk-through with no tester meeting a missing route counts as | A: not yet a success, the change stays and the Senior Product Manager decides re-test or revert from the notes; B: success, nothing failed; C: revert, no evidence | A | With zero testers, "every such tester does" holds vacuously, so the bands would call an untested walk-through a success. A zero walk-through is neither a success nor a revert: the change is small and reversible, and the notes carry the count for the next decision. | Stage readiness, question "Walk-through with no tester meeting a missing route" (Senior Product Manager, MAN-425) |
| PDC-07 | red-team-skip | Whether a red-team rival is drafted before promotion | A: draft a rival (response-header shape) and run readiness on both; B: promote without a rival | B | The rival re-opens PDC-01, which already weighed and rejected the header shape. The job is small and easy to revert, and the open risk (ASM-02) is tested in the walk-through, which a second PRD cannot shorten. | Stage readiness, question "Draft the rival, or promote without one?" (Senior Product Manager, MAN-428) |
| PDC-09 | shape | Whether the 404 keeps its body shape, and what changes in scope and authentication when ASM-01 is not confirmed | A: keep the error body; change only unknown routes, scoped away from the 405 and the known-route 404; authentication unchanged, a request without a valid token still gets 401; walk-through testers call with a valid token. B: keep the body and move the echo ahead of authentication, so an unauthenticated missing route also names method and path. C: withdraw the change | A | It keeps the shape of PDC-01 and leaves authentication as the non-goals say. Its scope is the one the Tech Lead checked on MAN-432, and the 401 case is a stated negative path (REQ-04). B changes the order of authentication and lets an unauthenticated caller tell missing routes from existing ones. C leaves the job undelivered. | Stage readiness, question "Unknown-route 404: keep the body shape, or change its scope and auth" (Senior Product Manager, MAN-434) |
| PDC-10 | promote | Which candidate goes to the prd gate | A: candidate 2, which carries PDC-09 and is handover yes; B: candidate 1, which fails the handover check because its unauthorized negative path is N/A while REQ-01 covers any caller | A | Candidate 2 carries the scope and authentication answer (PDC-09) and states the 401 case for a caller without a valid token (REQ-04). Candidate 1 is not promoted: REQ-01 covers any caller, but its negative path for an unauthorized caller is N/A. Conditions carried: ASM-01 is confirmed by the Tech Lead at the spike before any build; ASM-02 stays open, owned by the Senior Product Manager at release. | Stage promote, question "Which candidate do you promote?" (Senior Product Manager, MAN-436, confirmed by the person) |

Challenge (C1 to C7):

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | The job is stated as telling a typo from a missing feature from the response alone, without the brief's solution words. |
| C2 | settled | Trigger: the next sandbox walk-through. Harm if nothing ships: low, to testers. |
| C3 | asked | Three shapes: error body (chosen, PDC-01, scope PDC-09), response header, README route list. |
| C4 | settled | Every caller already gets a 404 or a 401. The body echoes only that caller's own request. |
| C5 | settled | Two live PRDs read (001, 009). 009 gains one declared line (PDC-05); no line of it changes. |
| C6 | asked | PDC-03 sets the kill line (fewer than half on either count). The checkable fact is carried as ASM-01, confirmed at the spike. |
| C7 | asked | PDC-03, PDC-04 and PDC-06 set the counts, the bands, the window, and the zero case. |

Red team: skipped (PDC-07). Its assumption is ASM-02. Its rival, the response header, was weighed and rejected in PDC-01.

## seams

- Tester (sandbox walk-through, with a valid token) → none → reads the 404 and calls the route a typo or a missing feature.
- Facilitator (sandbox walk-through) → walk-through notes (`pm-notes`) → fixes the answer key, judges the calls, writes both counts.
- Tech Lead → mandate-sandbox-svc → builds the scoped unknown-route handler and checks ASM-01 at the spike.
- Engineering (tech-lead) → mandate-sandbox-svc → how the body is produced. Known-route 404s and wrong-method responses stay as they are. Outside this PRD.

## open-questions

| ID | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|
| OPQ-02 | On what date is the sandbox walk-through, the success window? | PM | no | release | The walk-through held on the date in the release plan |

## manifest

```json
{
  "id": "INIT-MANDATE-902",
  "candidate": null,
  "supersedes": null,
  "read": [
    "docs/prd/INIT-MANDATE-902/2.md",
    "docs/outline/INIT-MANDATE-902.md",
    "docs/readiness/INIT-MANDATE-902/report.md",
    "docs/readiness/INIT-MANDATE-902/questions.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "outline_questions": ["Q1", "Q2"],
  "ids": {
    "caps": [{"id": "CAP-01", "journeys": ["JRN-01"]}],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "unit", "journeys": ["JRN-01"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-04", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]}
    ],
    "journeys": ["JRN-01"],
    "contracts": [],
    "open_questions": [
      {"id": "OPQ-02", "owner": "PM", "blocking": false, "required_by": "release", "default": "the walk-through held on the date in the release plan"}
    ]
  },
  "negative_paths": {"CAP-01": {
    "error": "REQ-02",
    "empty": "n/a: every request has a method and a path",
    "unavailable": "n/a: the body is built from the request, no dependency",
    "waiting": "n/a: the response is returned in the same request",
    "repeat": "REQ-01",
    "unauthorized": "REQ-04",
    "partial": "n/a: the body is returned whole or not at all"}},
  "success": {
    "counted_by": "actor",
    "counted": "testers who meet a missing route name the method and path asked, and call the route a typo or a missing feature, both from the 404 alone; a call counts only when it matches the answer key the facilitator fixed before the session",
    "threshold": "success: every such tester, on both counts; revert: fewer than half, on either count; at least half but not every tester, on either count, is not yet a success; zero testers who meet a missing route is not yet a success (PDC-06)",
    "window": "the sandbox walk-through, named by its date once scheduled (OPQ-02)",
    "lands_in": "pm-notes"
  },
  "data_flows": [],
  "untrusted_input": [
    {"input": "HTTP method and request path supplied by the caller", "used_where": "rendered in the 404 response body", "handling": "escaped", "decision": "PDC-01"}
  ],
  "nfr": {"areas": {
    "security": "specified",
    "reliability": "specified",
    "performance": "specified",
    "observability": "specified",
    "privacy": "specified",
    "migration": "specified",
    "rollback": "specified",
    "operations": "n/a"}},
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "routes built under INIT-MANDATE-009 (post, list, find by tag) answer an unknown route with this PRD's 404 body; no line of its PRD changes", "effect": "amended", "decision": "PDC-05"}
  ],
  "exposures": [],
  "assumptions": [
    {"id": "ASM-01", "evidence": "none", "kills_shape": true, "confirm_by": {"who": "Tech Lead, mandate-sandbox-svc", "stage": "spike"}, "status": "open"},
    {"id": "ASM-02", "evidence": "assumed", "kills_shape": true, "confirm_by": {"who": "Senior Product Manager", "stage": "release"}, "status": "open"}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "shape", "source_stage": "outline", "q": "Q1", "replaced_by": "PDC-09"},
    {"id": "PDC-02", "kind": "success", "source_stage": "outline", "q": "Q2", "replaced_by": "PDC-03"},
    {"id": "PDC-03", "kind": "success", "source_stage": "readiness", "q": "Q1"},
    {"id": "PDC-04", "kind": "success", "source_stage": "readiness", "q": "Q3"},
    {"id": "PDC-05", "kind": "adjacent-change", "source_stage": "readiness", "q": "Q2"},
    {"id": "PDC-06", "kind": "success", "source_stage": "readiness", "q": "Q4"},
    {"id": "PDC-07", "kind": "red-team-skip", "source_stage": "readiness", "q": "Q5"},
    {"id": "PDC-09", "kind": "shape", "source_stage": "readiness", "q": "Q7"},
    {"id": "PDC-10", "kind": "promote", "source_stage": "promote", "q": "Q8"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "settled", "C5": "settled", "C6": "asked", "C7": "asked"},
  "promote": {"q": "Q8", "chosen_n": 2, "readiness_recommended": 2, "why": "A — promote candidate 2 (docs/prd/INIT-MANDATE-902/2.md) to the prd gate (Senior Product Manager, MAN-436, comment 28fa594b; confirmed by the person, comment 1ec7d4e5)", "answers": []},
  "handoff": {"stage": "write-prd", "outcome": "promoted", "next": "prd-pr-action",
              "forge": {"title": "prd: INIT-MANDATE-902", "body-from": "docs/prd/INIT-MANDATE-902.md",
                        "includable": ["docs/prd/INIT-MANDATE-902.md", "docs/readiness/INIT-MANDATE-902/report.md", "docs/readiness/INIT-MANDATE-902/questions.md"]}}
}
```
