---
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# INIT-MANDATE-902 — Unknown-route 404 names the request

## problem

Testers who use `mandate-sandbox-svc` in sandbox walk-throughs often call a route that does not exist: a typo, or an old path. The 404 they get today is FastAPI's default body, `{"detail": "Not Found"}`. It does not say which method and path were asked, so a tester cannot tell a typo from a missing feature without reading the code. Source: the brief.

## job

A tester who calls an unknown route can tell from the response alone which method and path they asked for, and so tell a typo from a missing feature without reading the code. The brief's solution (the 404 names the method and the path) is one way to do this job, and it is the shape chosen (Q1).

Shapes considered:

- **Error body names the request** (chosen, Q1): the 404 body names the method and the path asked, beside the existing `detail` field. The tester reads it in the response to the mistyped call.
- **Response header names the request** (not chosen): the body stays as it is. A header is easy to miss in a browser or a walk-through, and a path in a header needs encoding care that a body does not.
- **No build: route list in the README** (not chosen): the tester leaves the session to check the list. The list goes stale, and it does not say which request failed.

The job has one actor, so it is not a bundle.

## actors

- **Tester in a sandbox walk-through** (the job's actor): calls routes, reads the 404.
- **Every other caller of the service** (developers, other testers): already receives a 404 for an unknown route. They get the same status and a body that echoes their own method and path. Nothing new is shown to anyone who did not send the request. None is left out for exposure or data flow (C4).

## users

Testers in sandbox walk-throughs, and developers who call the service.

## outcome

A tester who calls a route that does not exist gets a 404 whose body names the method and the path they asked for, in the same response. The existing `detail` field stays. Nothing else about the service's responses changes.

## out-of-scope

- Other error statuses (for example a wrong method on a route that exists) keep their current responses.
- `GET /health` is unchanged.
- No change to authentication.
- No new storage; the change is read-only.
- No logging and no metrics.

## non-goals

These exclusions are load-bearing: each one stops the change from quietly altering a response a tester or client relies on.

- Other error statuses stay as they are, so a wrong-method response cannot change by accident.
- `GET /health` stays as it is, so the health check that operators read is not disturbed.
- Authentication and logging are not touched, so the change cannot add or remove a sign-in or a record.

Adjacent live PRDs do not change any of these (see `## adjacent`).

## success-measure

- **Actor:** the tester in the next sandbox walk-through.
- **Counted:** testers who meet a missing route and name the method and the path they asked for, from the 404 alone.
- **Threshold (Q2):** success if every tester who meets a missing route does so. Failed if fewer than half do, and the change is then reverted. At least half but not every tester is neither a success nor a failure: the change stays, and the walk-through notes record the count as not yet a success. The Senior Product Manager decides from those notes whether to re-test or revert.
- **Window:** the next sandbox walk-through.
- **Where the count lands:** the walk-through notes, counted by hand by the facilitator. No new data flow in the service.

## why-now

- **Trigger:** the next sandbox walk-through, where testers meet unknown routes (the brief says "often").
- **If nothing ships:** the harm is low and falls on testers, who lose time on typos that the 404 does not explain.

## kill-assumption

**Fails if** fewer than half of the testers who meet a missing route in the next walk-through name the method and the path they asked, from the 404 alone (Q2). Threshold: fewer than half of those testers; then the change is reverted.

- **Evidence status of the main claim** (the 404 body with the method and path is enough to tell a typo from a missing feature): **assumed**. Nobody has observed it.
- **Checkable fact:** the unknown-route 404 can change without changing other error statuses or `GET /health`. This is an engineering fact nobody has checked yet. It is parked to the Platform engineer, due by the prd gate (see manifest `parked`). If the answer is no, the shape goes back to the PM as a new question before any PRD is written.

## adjacent

None. Two live PRDs were read: `docs/prd/INIT-MANDATE-001.md` (fx-web and fx-api, not this service) and `docs/prd/INIT-MANDATE-009.md` (sandbox notes, the same service). Neither's constraints, requirements or non-goals are touched. Once INIT-MANDATE-009's routes are built, they would also receive this 404 body, which is intended.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | The job is stated as "tell a typo from a missing feature from the response alone", without the brief's solution words; the brief's solution is one shape. |
| C2 | settled | Trigger: the next sandbox walk-through. Harm if nothing ships: low, to testers. |
| C3 | asked (Q1) | Three shapes: error body (chosen), response header, no-build README route list. The Senior Product Manager chose A. |
| C4 | settled | Every caller already gets a 404; the body echoes only that caller's own request. No exposure, no data flow. |
| C5 | settled | Two live PRDs read (001, 009); no line changed. |
| C6 | asked (Q2) and parked | Q2 sets the kill line. The checkable fact (other statuses and `GET /health` unchanged) is parked to the Platform engineer, due by the prd gate. |
| C7 | asked (Q2) | Q2 sets the success threshold, the window and where the count lands. |

## questions

### Q1 — Which shape tells the tester the method and path asked? (C3)

Question: which shape should an unknown route use to tell the tester the method and the path they asked for?

Scenario: a tester calls a route that does not exist (a typo or an old path). Today the 404 body does not say which method and path were asked.

Options:

| | Choice | Pros | Cons |
|---|---|---|---|
| A | The 404 body names the method and the path asked, in the same JSON response | The tester sees it in the response to the mistyped call; one change in one place | Changes the body of every unknown-route 404 |
| B | A response header names the method and the path asked; the body stays | The body is unchanged | Easy to miss in a browser or a walk-through; a path in a header needs encoding care |
| C | No build: the route list is written in the README | No code change | The tester leaves the session; the list goes stale; does not say which request failed |

Recommendation: A, because the tester reads the body in the same response, with no step outside the service.

Answer (Senior Product Manager, MAN-412, quoted): "A — the 404 body for an unknown route names the method and the path the tester asked for, in the same JSON response. The existing `detail` field is kept, and the method and path sit beside it, not in place of it."

### Q2 — What counts as success, and when do we call it failed? (C6, C7)

Question: what result in the next walk-through makes the 404 change a success, and what result makes it a failure?

Scenario: in the next sandbox walk-through, the facilitator counts by hand which testers name the method and the path they asked, from the 404 alone, and writes the count in the walk-through notes. The brief sets no number.

Options:

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Success if every tester who meets a missing route names the method and path asked, from the 404 alone. Failed if fewer than half do; the change is reverted. | One bar, taken from the brief's own goal; no figure invented | One miss fails the success bar; a few testers make a small sample |
| B | Success if at least three in four do. Failed if fewer than half do; the change is reverted. | Tolerates one miss in a typical walk-through | The three-in-four figure is untested; the gap between half and three-quarters stays unclear |

Recommendation: A, because it uses the brief's own bar and adds no figure that no walk-through has tested.

Answer (Senior Product Manager, MAN-413, quoted): "A, with the middle band stated. Success: every tester who meets a missing route names the method and the path they asked, from the 404 alone, in the next sandbox walk-through. Failed: fewer than half do, and the change is reverted. The facilitator counts by hand and writes the count in the walk-through notes. Addition to A: at least half but not every tester is neither a success nor a failure. The change stays, the walk-through notes record the count as not yet a success, and I decide from those notes whether to re-test or revert."

## manifest

```json
{
  "id": "INIT-MANDATE-902",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "tell-typo-from-missing-feature", "actor": "tester in a sandbox walk-through"}
  ],
  "shapes": [
    {"name": "error-body-names-request", "jobs": ["tell-typo-from-missing-feature"], "verdict": "chosen", "q": "Q1"},
    {"name": "response-header-names-request", "jobs": ["tell-typo-from-missing-feature"], "verdict": "not-chosen"},
    {"name": "no-build-route-list", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "every tester who meets a missing route names the method and the path asked, from the 404 alone; next sandbox walk-through; counted by hand, written in the walk-through notes", "q": "Q2"},
    {"for": "kill", "value": "fewer than half of those testers; then the change is reverted; at least half but not every tester is neither success nor failure", "q": "Q2"}
  ],
  "parked": [
    {"check": "C6", "fact": "the unknown-route 404 can change without changing other error statuses or GET /health", "who": "Platform engineer, mandate-sandbox-svc", "by": "prd gate", "if_no": "the shape goes back to the PM as a new question before any PRD is written"}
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
    {
      "id": "Q1",
      "checks": ["C3"],
      "question": "Which shape tells the tester the method and path asked?",
      "scenario": "A tester calls a route that does not exist (a typo or an old path). Today the 404 body does not say which method and path were asked.",
      "options": [
        {"id": "A", "text": "The 404 body names the method and the path asked, in the same JSON response", "pros": "The tester sees it in the response to the mistyped call; one change in one place", "cons": "Changes the body of every unknown-route 404"},
        {"id": "B", "text": "A response header names the method and the path asked; the body stays", "pros": "The body is unchanged", "cons": "Easy to miss in a browser or a walk-through; a path in a header needs encoding care"},
        {"id": "C", "text": "No build: the route list is written in the README", "pros": "No code change", "cons": "The tester leaves the session; the list goes stale; does not say which request failed"}
      ],
      "recommendation": "A — the tester reads the body in the same response, with no step outside the service",
      "answer": "A — the 404 body for an unknown route names the method and the path the tester asked for, in the same JSON response. The existing `detail` field is kept, and the method and path sit beside it, not in place of it. (Senior Product Manager, MAN-412)"
    },
    {
      "id": "Q2",
      "checks": ["C6", "C7"],
      "question": "What counts as success, and when do we call it failed?",
      "scenario": "In the next sandbox walk-through the facilitator counts by hand which testers name the method and the path they asked, from the 404 alone, and writes the count in the walk-through notes. The brief sets no number.",
      "options": [
        {"id": "A", "text": "Success if every tester who meets a missing route names the method and path asked, from the 404 alone. Failed if fewer than half do; the change is reverted.", "pros": "One bar, taken from the brief's own goal; no figure invented", "cons": "One miss fails the success bar; a few testers make a small sample"},
        {"id": "B", "text": "Success if at least three in four do. Failed if fewer than half do; the change is reverted.", "pros": "Tolerates one miss in a typical walk-through", "cons": "The three-in-four figure is untested; the gap between half and three-quarters stays unclear"}
      ],
      "recommendation": "A — it uses the brief's own bar and adds no figure that no walk-through has tested",
      "answer": "A, with the middle band stated. Success: every tester who meets a missing route names the method and the path they asked, from the 404 alone, in the next sandbox walk-through. Failed: fewer than half do, and the change is reverted. The facilitator counts by hand and writes the count in the walk-through notes. Addition to A: at least half but not every tester is neither a success nor a failure. The change stays, the walk-through notes record the count as not yet a success, and I decide from those notes whether to re-test or revert. (Senior Product Manager, MAN-413)"
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
