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
supersedes: null
---

# INIT-MANDATE-6ED215 — Name the route in 404 answers

## summary

- Job: a tester who sends a request and gets a 404 can tell, from that answer alone, which request missed.
- Shape: the 404 answer names the method and path the caller sent, inside the existing error envelope (PDC-01). Chosen because it answers at the point of the miss and reveals only what the caller sent. Not chosen: a route list in the answer (it exposes the route table) and a docs page (the loss stays at the miss).
- Scope: only the 404 answer changes. A wrong method on a path the service does serve keeps its current answer (PDC-05).
- Adjacent changes: none. No live PRD line changes.
- Success: each tester who takes part in the first walk-through after release reads the method and path from a 404 in one try; any miss fails, with no band between (PDC-06). The automated every-route check at 100% is the floor (REQ-01).
- Kill: one or more tester reports of lost time on a 404 in the 30 days after release (PDC-03).
- Red team: skipped; the PM promoted candidate 1 without a rival (PDC-07, PDC-08).
- Supersedes: none.
- Open assumptions: ASM-01 (naming the method and path stops the lost time; assumed; confirmed at release). ASM-02 (the service has an error envelope today and its 404 does not already name the method or path; unchecked; mandate-sandbox-devs at the prd gate; if not, the shape is re-opened). ASM-03 (no script or client matches the exact 404 text; unchecked; mandate-sandbox-devs at spec).

## intent

Today a 404 from `mandate-sandbox-svc` does not say which method and path were not found, so testers lose time on every 404 (brief, MAN-836). After this change every 404 answer names the method and path the caller sent, inside the existing error envelope. Only the text changes.

## job

A tester who sends a request and gets a 404 can tell, from that answer alone, which request missed.

Shapes considered:

- Method and path in the 404 answer: chosen (PDC-01).
- List the routes that exist in the 404 answer: not chosen. It reveals the whole route table to anyone who gets a 404, and grows with each route.
- No build; publish the route list on a docs page: not chosen. The loss stays at the point of the miss, and the page drifts from the code.

## why-now

No trigger. The brief gives no date and no event (MAN-836), and a decision is not a trigger. If nothing ships, the harm is lost time for testers on every 404. No data or access is at stake.

## success-measure

- Actor: a tester of `mandate-sandbox-svc` who takes part in the walk-through.
- Counted: testers who find one 404 for a path the service does not serve and read the method and path from it in one try. The walk-through facilitator counts them by hand (PDC-02).
- Threshold: every tester who takes part reads the method and path in one try (100%). Any miss fails; there is no band between (PDC-06).
- Window: the first walk-through after release.
- Lands in: `pm-notes` (the walk-through notes).
- Floor, not the success count: an automated check across every route, run for the release, that every 404 answer names the method and path asked for, at 100%. It is REQ-01's evidence and lands in the release check record. It shows the text is there, not that a tester reads it in one try.
- No new data flow: the count is a walk-through note, not data the service keeps or sends.

## actors

- The caller who sent the request. Only this caller receives the 404 answer, which carries back the method and path that caller sent.
- The service team, `mandate-sandbox-devs` (with `mandate-pe`), owns the service and its error answers (`config/service-catalog-drivestream-lab.yaml`, `mandate-sandbox-svc`, status `planned`).
- Any script or client that matches the exact 404 text. The brief names none and none is known; its text changes (ASM-03).
- The walk-through facilitator, who counts the testers who succeed.

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | The 404 answer names the method and path the caller sent, and nothing more | JRN-01, JRN-02 |
| CAP-02 | The method and path are shown back as plain text | JRN-03 |

## requirements

| ID | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | A request for a path that no route of the service serves, with any method | The 404 answer names the method and the path the request asked for. | live (release check across every route, 100%) |
| REQ-02 | CAP-01 | An error answer that is not a 404 (for example, a method the service does not serve on a path it does serve) | It is unchanged by this PRD; no method or path is added to it. | inspection |
| REQ-03 | CAP-01 | A 404 answer is returned | It lists no route of the service. | inspection |
| REQ-04 | CAP-02 | A method or path contains markup or quote characters | The 404 answer shows them as plain text; they are not interpreted or run. | unit |

## journeys

| ID | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. A tester sends a request to a path the service does not serve, with any method. 2. The service answers 404. 3. The answer names the method and path the tester sent. 4. The tester reads which request missed, in one try. | CAP-01 |
| JRN-02 | 1. A tester sends a request that gets an error other than 404, for example a method the service does not serve on a path it does serve. 2. The answer is unchanged by this PRD. | CAP-01 |
| JRN-03 | 1. A tester sends a request whose path contains markup. 2. The 404 answer shows the path as plain text. | CAP-02 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-02 | error (CAP-01): an error other than 404, including a wrong method on a served path | Unchanged by this PRD; no method or path added | Only the 404 answer is in scope (PDC-05) |
| REQ-01 | repeat (CAP-01): the same missed request sent again | The same answer each time, naming the same method and path | A repeated miss must not read differently |
| REQ-04 | error (CAP-02): markup or quotes in the method or path | Shown as plain text, not interpreted | The caller's text must not become markup for the next reader |

Other categories: empty is N/A (a request always has a method and a path). Unavailable is N/A (the change adds no failure; when the service does not answer, no answer is sent, which this PRD does not change). Waiting is N/A (nothing makes the tester wait). Unauthorized is N/A (no sign-in exists and the brief makes no auth change). Partial is N/A (the answer is one whole error answer).

## contracts

No new boundary. The 404 answer is the service's existing answer to its caller; its text changes, but there is no new endpoint, field or consumer, and no second repo reads it. Consumers that match the exact text are watched through ASM-03.

## nfr

- Security: the answer shows only what the caller sent (REQ-01, REQ-03). The caller's text is shown as plain text (REQ-04, PDC-04). No auth change (brief).
- Reliability: the change adds no failure. A 404 is still a 404, and other errors are unchanged (REQ-02).
- Performance: N/A. The answer grows by the method and the path only; the brief sets no speed target.
- Observability: N/A. The brief asks for no logging change, and this PRD adds none.
- Privacy: the method and path go back to the caller who sent them and to no one else. No data is kept or sent beyond the request (data flows: none); the walk-through count is a note, not data the service keeps or sends.
- Migration / compatibility: a consumer that matches the exact 404 text sees the text change; none is known (ASM-03).
- Rollback: revert the text. No data changes, so nothing to undo.
- Operations: N/A. No new endpoint, configuration or job. The release check in REQ-01 is the one operational step.
- Untrusted input: the method and path a caller sends are shown back in the 404 answer, to that caller only. Handling: plain text, not interpreted (REQ-04, PDC-04). Length: OPQ-02.

## constraints

- Text change only: no new endpoint, no data change, no auth change (brief).
- Only the 404 answer changes; every other error answer is unchanged by this PRD (REQ-02, PDC-05).
- Inside the existing error envelope (PDC-01).
- Nothing in the 404 answer beyond the method and path: no route list, no status code change, no new field.

## non-goals

- Any new endpoint, data change or auth change (brief).
- Any error answer other than a 404 (REQ-02, PDC-05). A wrong method on a path the service serves keeps its current answer.
- A route list in the 404 answer. Not chosen (PDC-01); it would reveal the whole route table.
- A status code change or a new field in the 404 answer.
- A route list published on a docs page. Not chosen (PDC-01).
- The query string. It is assumed not to be part of the path; the spec settles it (OPQ-01).
- Adjacent lines: none changed. INIT-MANDATE-001 is about the web field and fx-api, and touches no 404 answer. INIT-MANDATE-009 adds routes to `mandate-sandbox-svc`; once built, its 404s follow this rule. No line of 009 changes, and 009 states no 404 answer.

## assumptions

| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | Naming the method and path stops the lost time for testers (the brief's main claim). | assumed (only testers can show it; no tester data exists yet) | REQ-01 | Kill: one or more tester reports of lost time on a 404 in the 30 days after release (PDC-03). The code reverts; no data is left behind. | product-manager, at release | open |
| ASM-02 | The service has an error envelope today, and its current 404 answer does not already name the method or the path (the brief's "inside the existing error envelope" assumes both). | none (checkable; nobody has checked; the service is `planned`) | REQ-01, REQ-02 | The brief's "inside the existing error envelope" does not hold; the shape is re-opened and the PM is asked again on the shape question. | mandate-sandbox-devs, at the prd gate | open |
| ASM-03 | No script or client matches the exact 404 text. | none (checkable; none known) | REQ-01 | Consumers that match the old text break on release. Not shape-killing; the PM decides how to handle them. Any match returns to the PM. | mandate-sandbox-devs, at spec | open |

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Which shape answers the 404 job | A method and path in the 404; B route list in the 404; C no build, docs page | A | The brief asks for exactly this and stays within its error-text-only limit. B would expose the route table, which the brief does not ask for. C leaves the loss in place. | PM answer, "Which shape answers the 404 job" (MAN-839) |
| PDC-02 | How success is counted | A automated check on every route; B A plus a tester walk-through | B | The brief's success is a tester reading the method and path, which only a reading can show. A stays as the floor. | PM answer, "How the success measure is counted" (MAN-840) |
| PDC-03 | Kill threshold for lost time on 404s | A one or more tester reports in the 30 days after release; B two or more; C own number and window | A | The brief kills on reports that continue after the fix; one such report shows the loss is still there. Confidence medium; a pre-release count of lost-time reports would raise it. | PM answer, "The kill threshold for lost time on 404s" (MAN-841) |
| PDC-04 | How the caller's method and path are shown in the answer | A plain text, not interpreted; B shown as sent with no escaping | A | The caller's own text is echoed back to the caller. Plain text keeps it data. The brief asks for nothing more. No owner choice: this follows the brief's error-text-only limit. | write-prd (no outline question) |
| PDC-05 | Whether a wrong method on a served path also gets the new answer | A only the 404 answer changes; a wrong method on a served path keeps its current answer; B a wrong method on a served path also gets the new answer | A | Restates PDC-01's shape A with its scope: the change is to 404 answers only. The brief and REQ-02 limit it there; B would change an error answer the PM has not asked to change. | PM answer, "Do wrong-method answers on existing paths name the method and path?" (MAN-844) |
| PDC-06 | What verdict the walk-through gives between half and every tester | A keep "failed if fewer than half do", so 50–99% gets no verdict; B one cut-off, every tester who takes part succeeds and any miss fails, no band between | B, cut-off 100% | A success measure must give a verdict for every result the walk-through can produce. The PM set the cut-off at every tester who takes part. | PM answer, "What verdict does the walk-through give between half and every tester?" (MAN-845) |
| PDC-07 | Whether a rival is drafted before promote (red team) | A draft a rival (n=2) and run a red team before promote; B skip the red team and promote candidate 1 | B, SKIP | The one rival that removes ASM-03 sits outside the brief's error-text-only limit and is predicted to miss PDC-06. ASM-03 is checked by mandate-sandbox-devs before release, and rollback is cheap: PDC-03 kills on one tester report. ASM-02 stays a prd-gate check. | readiness, "Draft a rival, or promote candidate 1 without one?" (MAN-850) |
| PDC-08 | Which candidate is promoted | A candidate 1 (n=1), promoted without a rival; B a rival (n=2) drafted first | A, n=1 | Candidate 1 is handover yes at readiness round 3: lint PASS, zero material FAILs, zero Critical. The PM's promote conditions travel with it (PDC-07, ASM-02, ASM-03). | promote, "Draft a rival, or promote candidate 1 without one?" (MAN-850) |

Challenge:

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | The job is which request missed; the brief's wording is one shape (see `job`). |
| C2 Why now / if we do nothing | settled | No trigger; harm if nothing ships is lost time for testers (see `why-now`). |
| C3 Solution vs job fork | asked | Three shapes; method and path chosen (PDC-01). Scope of the answer asked (PDC-05). |
| C4 Actors can act | settled | Only the caller receives the 404 answer; exact-text consumers are a watched fact (ASM-03). |
| C5 Non-goals and adjacent PRDs | settled | No live PRD line changes (see `non-goals`). |
| C6 Kill assumption | asked; parked | Kill: PDC-03. Evidence: assumed (ASM-01). Parked fact: ASM-02, mandate-sandbox-devs by the prd gate. |
| C7 Success is measurable | asked | Tester walk-through, with the every-route check as its floor (PDC-02); cut-off set at every tester who takes part (PDC-06). |

## seams

- Caller → `mandate-sandbox-svc` → owns the 404 answer text and the every-route check.
- `mandate-sandbox-devs` → confirms ASM-02 and ASM-03 → the service's error envelope and its consumers.
- Walk-through facilitator → walk-through notes (`pm-notes`) → owns the count of testers who succeed.

## open-questions

| ID | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|
| OPQ-01 | Does the path named in the 404 answer include the query string? | PM | no | spec | No: the path without the query string. |
| OPQ-02 | Is there a length limit on the method and path shown back? | PM | no | spec | None: the method and path are shown in full, as sent. |

## manifest

```json
{
  "id": "INIT-MANDATE-6ED215",
  "candidate": null,
  "supersedes": null,
  "read": [
    "brief",
    "docs/outline/INIT-MANDATE-6ED215.md",
    "docs/prd/INIT-MANDATE-6ED215/1.md",
    "docs/readiness/INIT-MANDATE-6ED215/report.md",
    "docs/readiness/INIT-MANDATE-6ED215/questions.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "outline_questions": ["Q1", "Q2", "Q3"],
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["JRN-01", "JRN-02"]},
      {"id": "CAP-02", "journeys": ["JRN-03"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "inspection", "journeys": ["JRN-02"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "inspection", "journeys": ["JRN-01"]},
      {"id": "REQ-04", "cap": "CAP-02", "evidence": "unit", "journeys": ["JRN-03"]}
    ],
    "journeys": ["JRN-01", "JRN-02", "JRN-03"],
    "contracts": [],
    "open_questions": [
      {"id": "OPQ-01", "owner": "PM", "blocking": false, "required_by": "spec", "default": "path without the query string"},
      {"id": "OPQ-02", "owner": "PM", "blocking": false, "required_by": "spec", "default": "method and path shown in full, as sent"}
    ]
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-02",
      "empty": "n/a: a request always has a method and a path",
      "unavailable": "n/a: the change adds no failure; no answer is sent when the service does not answer, which this PRD does not change",
      "waiting": "n/a: nothing makes the tester wait",
      "repeat": "REQ-01",
      "unauthorized": "n/a: no sign-in exists and no auth change",
      "partial": "n/a: the answer is one whole error answer"
    },
    "CAP-02": {
      "error": "REQ-04",
      "empty": "n/a: a request always has a method and a path",
      "unavailable": "n/a: no answer is sent when the service does not answer, which this PRD does not change",
      "waiting": "n/a: nothing makes the tester wait",
      "repeat": "n/a: the same input gets the same plain-text answer",
      "unauthorized": "n/a: no sign-in exists and no auth change",
      "partial": "n/a: the answer is one whole error answer"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "testers who find one 404 for a path the service does not serve and read the method and path from it in one try",
    "threshold": "every tester who takes part reads the method and path in one try (100%); any miss fails; no band between",
    "window": "the first walk-through after release",
    "lands_in": "pm-notes"
  },
  "data_flows": [],
  "untrusted_input": [
    {"input": "the HTTP method and path a caller sends", "used_where": "shown back in the body of the 404 answer, to that caller only", "handling": "escaped", "decision": "PDC-04"}
  ],
  "nfr": {
    "areas": {
      "security": "specified",
      "reliability": "specified",
      "performance": "n/a",
      "observability": "n/a",
      "privacy": "specified",
      "migration": "specified",
      "rollback": "specified",
      "operations": "n/a"
    }
  },
  "adjacent": [],
  "exposures": [],
  "assumptions": [
    {"id": "ASM-01", "evidence": "assumed", "kills_shape": true, "confirm_by": {"who": "product-manager", "stage": "release"}, "status": "open"},
    {"id": "ASM-02", "evidence": "none", "kills_shape": true, "confirm_by": {"who": "mandate-sandbox-devs", "stage": "prd-gate"}, "status": "open"},
    {"id": "ASM-03", "evidence": "none", "kills_shape": false, "confirm_by": {"who": "mandate-sandbox-devs", "stage": "spec"}, "status": "open"}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "PDC-02", "kind": "success", "source_stage": "outline", "q": "Q2"},
    {"id": "PDC-03", "kind": "success", "source_stage": "outline", "q": "Q3"},
    {"id": "PDC-04", "kind": "scope", "source_stage": "write-prd"},
    {"id": "PDC-05", "kind": "scope", "source_stage": "readiness", "q": "Q1"},
    {"id": "PDC-06", "kind": "success", "source_stage": "readiness", "q": "Q2"},
    {"id": "PDC-07", "kind": "red-team-skip", "source_stage": "readiness", "q": "Q3"},
    {"id": "PDC-08", "kind": "promote", "source_stage": "promote"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "settled", "C5": "settled", "C6": "asked", "C7": "asked"},
  "promote": {
    "q": "Q3",
    "chosen_n": 1,
    "readiness_recommended": 1,
    "why": "B: promote candidate 1 without a rival; red team recorded as SKIP. The PM's reasons are in MAN-850 decision comment d79a3387 and logged in questions.md.",
    "answers": []
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "promoted",
    "next": "prd-pr-action",
    "forge": {
      "title": "prd: INIT-MANDATE-6ED215",
      "body-from": "docs/prd/INIT-MANDATE-6ED215.md",
      "includable": ["docs/prd/INIT-MANDATE-6ED215.md", "docs/readiness/INIT-MANDATE-6ED215/report.md", "docs/readiness/INIT-MANDATE-6ED215/questions.md"]
    }
  }
}
```
