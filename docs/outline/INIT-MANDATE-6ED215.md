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

# INIT-MANDATE-6ED215 — Name the route in 404 answers

## problem

Testers of `mandate-sandbox-svc` lose time on 404 answers. The answer does not say which method and path were not found (brief, MAN-836, "Verify walk 6267db3e"). The harm is lost time for testers, on every 404 they get.

## job

A tester who sends a request and gets a 404 can tell, from that answer alone, which request missed.

The brief's solution (name the method and the path asked for in every 404 answer) is one way to do this job. It was put to the PM as a shape choice (Q1) and chosen. Two other shapes were considered: list the routes that exist in the 404 answer (not chosen: it reveals the whole route table to anyone who gets a 404), and no build, publishing the route list in a docs page (not chosen: the loss stays at the point of the miss).

## users

Testers of `mandate-sandbox-svc`: the people and scripts that call the service and get a 404.

## actors

- The caller who sent the request is the only one who receives the 404 answer. The answer carries back the method and path that caller sent.
- The brief leaves out no one who can see or change the answer. The service is listed as `planned` in `config/service-catalog-drivestream-lab.yaml`, and no other service in the catalogue reads its 404 answers. Any script that matches the exact 404 text would see the text change; none is known.

## outcome

A tester reads the method and the path in every 404 answer within one release (brief).

## out-of-scope

- Any new endpoint, any data change, any auth change (brief, "A change to error text only").
- Any error answer other than a 404.
- Anything in the 404 answer beyond the method and the path: no route list, no status code change, no new fields.
- The query string is not part of the path in this outline (assumed; the PRD may change it at the gate).

## non-goals

Load-bearing exclusions:

- No route list is published in the 404 answer. This is the exposure that Q1 option B would add; the PM did not choose it.
- No change to INIT-MANDATE-001 or INIT-MANDATE-009. Neither live PRD has a 404 line to change (see `adjacent`).

## success-measure

- Actor: a tester of `mandate-sandbox-svc`.
- Counted, two ways (Q2, answered B):
  1. An automated check across every route, run for the release: every 404 answer names the method and path asked for. Threshold 100%. Window: the one release. Lands in the release check record.
  2. A tester walk-through, the first one after release: each tester who takes part finds one 404 and reads the method and path from it in one try. Counted by hand by the walk-through facilitator. Threshold: every tester who takes part; failed if fewer than half do. Window: the first walk-through after release. Lands in the walk-through notes.
- The automated check is the floor; the walk-through is the outcome the brief states.
- No new data flow: the count is a check run and a note, not data the service keeps or sends.

## why-now

No trigger. The brief gives no date and no event, and a decision is not a trigger. If nothing ships, the harm is low and falls on testers: each 404 costs them time, and no data or access is at stake.

## kill-assumption

Fails if one or more tester reports of lost time on a 404 come in during the 30 days after the release (Q3, answered A).

Evidence status of the brief's main claim, that naming the method and path stops the lost time: **assumed**. No tester data exists yet.

Checkable fact, parked before the prd gate (see `challenge` C6): the brief's change sits "inside the existing error envelope", so it assumes the service has an error envelope today and that its 404 answer does not already name the method and path. Nobody has checked this. The service is listed as `planned`. It is parked to the service team (`mandate-sandbox-devs`) to confirm by the prd gate.

## adjacent

None. No line of a live PRD is changed.

- INIT-MANDATE-001 (returning-visitor name capture on the web, CTR-01) is about the web field and the count of picked names. Its lines do not touch the API's 404 answer.
- INIT-MANDATE-009 (sandbox notes on `mandate-sandbox-svc`) adds routes to the same service. Once built, a 404 on those routes follows this rule. INIT-MANDATE-009 does not state a 404 answer and no line of it is changed here.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | The job is stated as which request missed. The brief's wording is named as one way to do it (see `job`). |
| C2 Why now / if we do nothing | settled | No trigger in the brief. Harm if nothing ships: low, to testers (see `why-now`). |
| C3 Solution vs job fork | asked, Q1 | Three shapes: method and path in the 404 (chosen, A); list the routes (not chosen: exposes the route table); no build, docs page (not chosen: the loss stays at the miss). |
| C4 Actors can act | settled | No exposure and no data flow: the 404 answer goes only to the caller who sent the request (see `actors`). |
| C5 Non-goals and adjacent PRDs | settled | No live PRD line is changed (see `adjacent`). |
| C6 Kill assumption | asked, Q3; parked | Kill: one or more tester reports of lost time on a 404 in the 30 days after release (Q3). Evidence: assumed. Parked fact: the service's current error envelope and 404 text, owner `mandate-sandbox-devs`, by the prd gate. |
| C7 Success is measurable | asked, Q2 | Outcome for the tester, two counts: the automated check on every route and the first walk-through after release (see `success-measure`). |

## questions

### Q1 of 3 — Which shape answers the 404 job (checks: C3)

Question: which shape should make a 404 answer tell the tester which request missed?

Options:
- **A** — Name the method and path asked for in every 404 answer, inside the existing error envelope. Pros: answers at the point of the miss; shows only what the caller sent; the smallest change the brief allows. Cons: does not say which route was meant.
- **B** — List the routes that exist in the 404 answer. Pros: tells the tester what to call. Cons: reveals the whole route table to anyone who gets a 404; the list grows with each route.
- **C** — No build: publish the route list in a docs page. Pros: no service change. Cons: the loss stays at the point of the miss; the page drifts from the code.

Recommendation: A, because it answers the job where the miss happens and reveals nothing the caller did not send.

PM's answer (MAN-839, decision comment): **A — Name the method and path asked for in every 404 answer, inside the existing error envelope.** The PM's reason: the brief asks for exactly this, and A stays within its "error text only" limit. B would expose the route table, which the brief does not ask for. C leaves the loss in place.

### Q2 of 3 — How the success measure is counted (checks: C7)

Question: should success be counted by an automated check on every route, or also by a tester walk-through that shows testers can read the method and path in one try?

Options:
- **A** — Automated check on every route: every 404 answer in the release names the method and path asked for; threshold 100%; the one release; lands in the release check record. Pros: deterministic; no new data flow; no dependence on testers. Cons: measures the text, not the tester's reading.
- **B** — A, plus a tester walk-through: each tester who takes part reads the method and path from a 404 in one try; failed if fewer than half; the first walk-through after release; lands in the walk-through notes. Pros: measures the outcome for the tester, as the brief states it; no new data flow in the service. Cons: small group; depends on a walk-through being held.

Recommendation: B, because the brief's success is what the tester reads, so a text check alone could pass while testers still lose time; A stays as the floor inside it.

PM's answer (MAN-840, decision comment): **B — A, plus a tester walk-through: every tester who takes part reads the method and path from a 404 in one try; failed if fewer than half; the first walk-through after release; lands in the walk-through notes.** The PM's reason: the brief's success is a tester reading the method and path, which only a reading can show. The walk-through group is the testers who take part in the first walk-through after release; the facilitator counts them by hand.

### Q3 of 3 — The kill threshold for lost time on 404s (checks: C6)

Question: after the release, how many tester reports of lost time on a 404 should kill the change, and over what window?

Options:
- **A** — One or more tester reports of lost time on a 404 in the 30 days after release kills the change. Pros: matches the brief's "still report"; checkable from the reports. Cons: a one-off report can kill the change.
- **B** — Two or more tester reports of lost time on a 404 in the 30 days after release kills the change. Pros: fewer kills on a one-off. Cons: a real loss can persist under the bar; two reports is a small sample.
- **C** — Your own number and window. Pros: fits a view of the risk the brief does not state. Cons: nothing set yet.

Recommendation: A, because the brief kills on reports that continue after the fix, and one such report shows the loss is still there.

PM's answer (MAN-841, decision comment): **A — One or more tester reports of lost time on a 404 in the 30 days after release kills the change.** The PM's reason is in the decision comment on MAN-841; the PM rates confidence medium and notes that a pre-release count of lost-time 404 reports would raise it.

## manifest

```json
{
  "id": "INIT-MANDATE-6ED215",
  "status": "complete",
  "read": ["brief", "docs/prd/INIT-MANDATE-001.md", "docs/prd/INIT-MANDATE-009.md", "config/service-catalog-drivestream-lab.yaml"],
  "jobs": [
    {"name": "find-the-missed-request", "actor": "tester of mandate-sandbox-svc"}
  ],
  "shapes": [
    {"name": "method-and-path-in-404", "jobs": ["find-the-missed-request"], "verdict": "chosen", "q": "Q1"},
    {"name": "list-routes-in-404", "jobs": ["find-the-missed-request"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "every 404 names method and path (automated check, 100%, the release); first walk-through after release: every tester who takes part reads it in one try, failed if fewer than half; counted by the facilitator in the walk-through notes", "q": "Q2"},
    {"for": "kill", "value": "one or more tester reports of lost time on a 404, in the 30 days after release", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the service has an error envelope today, and its current 404 answer does not already name the method or the path", "who": "mandate-sandbox-devs (service team)", "by": "prd gate", "if_no": "the brief's 'inside the existing error envelope' does not hold; the shape is re-opened and the PM is asked again (Q1)"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "settled"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q3"},
    "C7": {"verdict": "asked", "q": "Q2"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"],
     "question": "Which shape should make a 404 answer tell the tester which request missed?",
     "scenario": "A tester sends a request to mandate-sandbox-svc and gets a 404 that does not say which method and path were not found. The brief names one shape; the PM picks.",
     "options": [
       {"id": "A", "text": "Name the method and path asked for in every 404 answer, inside the existing error envelope", "pros": "answers at the point of the miss; shows only what the caller sent; smallest change the brief allows", "cons": "does not say which route was meant"},
       {"id": "B", "text": "List the routes that exist in the 404 answer", "pros": "tells the tester what to call", "cons": "reveals the whole route table to anyone who gets a 404; grows with each route"},
       {"id": "C", "text": "No build: publish the route list in a docs page", "pros": "no service change", "cons": "loss stays at the point of the miss; page drifts from the code"}
     ],
     "recommendation": "A — it answers the job where the miss happens and reveals nothing the caller did not send",
     "answer": "A — Name the method and path asked for in every 404 answer, inside the existing error envelope. PM's reason (MAN-839): the brief asks for exactly this and stays within its error-text-only limit; B would expose the route table; C leaves the loss in place."},
    {"id": "Q2", "checks": ["C7"],
     "question": "Should success be counted by an automated check on every route, or also by a tester walk-through that shows testers can read the method and path in one try?",
     "scenario": "The brief's success is a tester reading the method and path in every 404 within one release. A text check proves the text is there, not that testers read it in one try.",
     "options": [
       {"id": "A", "text": "Automated check on every route: every 404 answer in the release names the method and path; threshold 100%; the one release; lands in the release check record", "pros": "deterministic; no new data flow; no dependence on testers", "cons": "measures the text, not the tester's reading"},
       {"id": "B", "text": "A, plus a tester walk-through: each tester who takes part reads the method and path from a 404 in one try; failed if fewer than half; the first walk-through after release; lands in the walk-through notes", "pros": "measures the outcome for the tester as the brief states it; no new data flow in the service", "cons": "small group; depends on a walk-through being held"}
     ],
     "recommendation": "B — a text check alone could pass while testers still lose time; A stays as the floor inside B",
     "answer": "B — A, plus a tester walk-through: every tester who takes part reads the method and path from a 404 in one try; failed if fewer than half; the first walk-through after release; lands in the walk-through notes. PM's reason (MAN-840): the brief's success is a tester reading the method and path, which only a reading can show."},
    {"id": "Q3", "checks": ["C6"],
     "question": "After the release, how many tester reports of lost time on a 404 should kill the change, and over what window?",
     "scenario": "The brief says kill it if testers still report lost time on 404s after that release. It gives no number and no window. The kill assumption (naming the method and path stops the lost time) is assumed; no tester data exists yet.",
     "options": [
       {"id": "A", "text": "One or more tester reports of lost time on a 404 in the 30 days after release kills the change", "pros": "matches the brief's 'still report'; checkable from the reports", "cons": "a one-off report can kill the change"},
       {"id": "B", "text": "Two or more tester reports of lost time on a 404 in the 30 days after release kills the change", "pros": "fewer kills on a one-off report", "cons": "a real loss can persist under the bar; two reports is a small sample"},
       {"id": "C", "text": "Your own number and window in your words", "pros": "fits a view of the risk the brief does not state", "cons": "nothing set yet"}
     ],
     "recommendation": "A — the brief kills on reports that continue after the fix; one such report shows the loss is still there",
     "answer": "A — One or more tester reports of lost time on a 404 in the 30 days after release kills the change. PM's answer (MAN-841): confidence medium; a pre-release count of lost-time 404 reports would raise it."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
