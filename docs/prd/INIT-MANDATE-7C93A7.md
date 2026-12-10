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

# INIT-MANDATE-7C93A7 — Show the running version in the health answer

## summary

- Job: an operator of the sandbox service can tell which build is running.
- Shape: one more field in the existing health answer, carrying the release tag the running build was built from (PDC-01). Chosen because operators already read the health answer, so one more field gives the answer on the first try, with no new endpoint.
- Exposure: every caller of the health answer sees the version, not only operators. No access change (PDC-02).
- Success: after one release, zero operator questions about the running build in the field, recorded in pm-notes (PDC-05).
- Kill: any operator question about the running build after the release removes the field (PDC-04). Success and kill are the same test.
- Adjacent changes: none. `supersedes`: none.
- Open assumptions: ASM-01 (operators look in the health answer for the build; assumed, not observed). ASM-02 (the health answer carries the version and is reachable in every environment; a checkable fact nobody has checked yet, due at the prd gate).
- Open questions: OPQ-01 to OPQ-03, none blocking.

## intent

Today the health answer says only that the service is up, so an operator cannot tell which build runs (brief, MAN-999). After this change the same health answer also carries the release tag the running build was built from, and an operator reads it there.

## job

An operator of the sandbox service can tell which build is running. Shapes considered:

- **Health field (chosen, PDC-01):** one more field in the existing health answer. Operators already read it, so one more field gives the answer on the first try. No new endpoint.
- **Version endpoint (not chosen):** a separate place to ask. A second place to learn makes the first-try read harder, and the brief rules out a new endpoint.
- **No build (not chosen):** operators read the build from release notes or a deploy log outside the service. The service stays silent on the question.

## why-now

No trigger. The brief gives no date and no event. If nothing ships, operators keep asking which build runs. Harm: low, to operators; the brief names no other harm.

## success-measure

- **Actor:** an operator of the sandbox service.
- **Counted:** operator questions about the running build, in the field, over one release.
- **Threshold:** zero operator questions (PDC-05). Any question fails the threshold, the same test as the kill (PDC-04). No telemetry is added; someone records the questions by hand.
- **Window:** one release.
- **Where the count lands:** pm-notes.
- **Open:** which environments the count covers is OPQ-03.

## actors

- **Operator:** reads the running version from the health answer. Can act: yes, by reading the answer.
- **Any caller of the health answer:** sees the running version too, not only operators (PDC-02).
- **Health-check monitors and other pollers** that read the health answer receive one more field. Whether each handles it is for the spec (OPQ-02); it is not a product choice here.

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | Show the release tag of the running build in the health answer | JRN-01 |

## requirements

| ID | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | An operator asks the health answer | The answer carries one added field: the release tag the running build was built from | live |
| REQ-02 | CAP-01 | A caller asks the health answer | Every field the answer gave before is still given, with the same meaning; the version field is the only addition | inspection |
| REQ-03 | CAP-01 | The running build has no release tag known | The answer still reports the service up, and the version field is still given. What it says for an unknown build is OPQ-01 | unit |
| REQ-04 | CAP-01 | Any caller asks the health answer | The caller needs no more access than before; no access check is added to the answer | inspection |
| REQ-05 | CAP-01 | An operator asks the health answer of a service running in an environment | The answer carries the version in that environment | live |

## journeys

| ID | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. The operator asks the health answer. 2. The operator reads the version field. 3. The operator knows which build runs. | CAP-01 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-03 | Empty: no release tag known for the running build | The service is still reported up; the version field is still given (wording OPQ-01) | An unknown build must not make the health answer fail or silently drop the field |
| REQ-04 | Unauthorized: a caller without any sign-in | Sees the answer as every other caller does; no added access rule | The exposure was accepted (PDC-02); no auth change is in scope |

Other categories: **error** is N/A (the health answer takes no input; the service-down answer is unchanged by this PRD). **Unavailable** is N/A (the tag is fixed in the build; nothing is fetched when the answer is asked). **Waiting** is N/A (no step makes the caller wait on the version). **Repeat** is N/A (asking twice gives the same answer). **Partial** is N/A (the answer adds one field; there is no partial state).

## contracts

| ID | Provider | Consumer | Logical operation | Field meaning | Invariants | Errors |
|---|---|---|---|---|---|---|
| CTR-01 | mandate-sandbox-svc | health-check monitors and other pollers | Read the health answer | The version field is the release tag the running build was built from | Every earlier field keeps its meaning (REQ-02) | None new; the service-down answer is unchanged |

## nfr

- **Security:** no new access rule and no untrusted input is taken. The version identifies a build, not a person (REQ-04, PDC-02).
- **Reliability:** the version field does not change whether the service reports up or down (REQ-03).
- **Performance:** N/A. The answer adds one value; nothing is looked up when it is asked.
- **Observability:** no new log or telemetry. The count is by hand, from operator questions recorded in pm-notes (success-measure).
- **Privacy:** the release tag identifies a build, not a person; no personal data is involved (PDC-02).
- **Migration / compatibility:** pollers that read the health answer receive one more field. Earlier fields are unchanged (REQ-02). Whether each poller handles the field is OPQ-02.
- **Rollback:** removing the field returns the answer to its current shape (kill, PDC-04). Nothing is stored, so nothing is left behind.
- **Operations:** the version is the release tag the running build came from. No new operating step.
- **Data flow:** none beyond the health answer itself.
- **Untrusted input:** none. The version comes from the build, not from a caller.

## constraints

- No new endpoint, no data change, no auth change (brief, MAN-999).
- Nothing in the health answer changes except the one added version field (brief, MAN-999).

## non-goals

- No new endpoint (brief, MAN-999).
- No data change (brief, MAN-999).
- No auth change. Who can reach the health answer does not change (brief, MAN-999; PDC-02).
- Nothing else in the health answer changes (brief, MAN-999).
- Adjacent live PRDs read for this check: `docs/prd/INIT-MANDATE-001.md` (a name re-check on the web form; no line touches the health answer) and `docs/prd/INIT-MANDATE-009.md` (notes on `mandate-sandbox-svc`; its description of the existing health check and its requirements, constraints and non-goals are unchanged here). No live PRD line is touched.

## assumptions

| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | Operators look in the health answer for the running build, and reading it gives them the answer on the first try | assumed: the brief says operators cannot tell which build runs and would look there; nobody has observed operators reading the health answer for the build | REQ-01, JRN-01 | Operators keep asking which build runs after the release, and the kill removes the field (PDC-04). Kills the shape. | product-manager, at release | open |
| ASM-02 | The health answer can carry the running version and is reachable in every environment | none: a checkable fact nobody has checked yet | REQ-05, success-measure | The shape cannot meet the success line in the environments where it is not reachable; the shape goes back to the owner before the PRD is written. Kills the shape. | mandate-sandbox-devs, at the prd gate | open |

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Which shape shows operators the running build | Health field; version endpoint; no build | Health field | Operators already read the health answer, so one more field gives the answer on the first try. A version endpoint adds a second place to learn, and the brief rules out a new endpoint | outline, "Which shape shows operators the running build?" |
| PDC-02 | Who sees the running version | Accept: every caller of the health answer; reject: operators only; accept in part: only where health is not reachable from outside | Accept: every caller sees it; no auth change | The brief rules out an auth change, and the release tag identifies no person. The outsider exposure is recorded here, not hidden | outline, "Accept that anyone who can reach health sees the running version?" |
| PDC-03 | How success is counted and what threshold counts as success | By hand in the walk-through; by telemetry; the owner's own measure | By hand, per environment, not pooled (replaced by PDC-05) | Superseded: the owner's readiness answer replaces the walk-through count with operator questions in the field | outline, "How is success counted, and what threshold counts as success?"; replaced_by PDC-05 |
| PDC-04 | What counts as "still asks" for the kill | Any operator question about the running build after the release; two or more different operators; the owner's own number | Any operator question about the running build after the release removes the field | The brief states the kill in those words; a count would invent one. Same test as PDC-05 | outline, "What counts as 'still asks' for the kill?" |
| PDC-05 | Which success measure counts | Walk-through first-try count; operator questions in the field against the release before; the owner's own measure | Zero operator questions about the running build in the field over one release, recorded in pm-notes | A walk-through shows the field reads on the day, not the outcome the brief names. The owner's ruling sets zero, so success and kill are one test; the earlier at-most-half threshold is withdrawn. No telemetry | readiness, "Which success measure does the walk-through count?" |
| PDC-06 | Whether to draft a rival shape before promotion | Draft the rival as a second candidate and choose; promote candidate 1 without a rival | Promote candidate 1 without a rival shape; red team skipped | The rival is outside the brief, which requires the version in the health answer; the shape was settled at outline C3 and Q1; the costs it removes were already accepted (PDC-02) or are non-blocking (OPQ-02). The red team is skipped on the owner's answer | readiness, "Draft the rival, or promote without one?" |
| PDC-07 | Which candidate to promote | Candidate 1; a rival candidate (none drafted) | Candidate 1 | Candidate 1 is the only candidate and is handover yes: no material FAIL, no Critical, lint clean. Chosen by the owner's promote answer | promote, "Draft the rival, or promote without one?" (PDC-06) |

Challenge:

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job: an operator can tell which build is running (see § job) |
| C2 Why now / if we do nothing | settled | No trigger; harm if nothing ships is low, to operators (see § why-now) |
| C3 Solution vs job fork | asked | Three shapes; the owner chose the health field (PDC-01) |
| C4 Actors can act | asked | Every caller of health sees the version; the owner accepted it (PDC-02) |
| C5 Non-goals and adjacent PRDs | settled | Two live PRDs read; no line touched (see § non-goals) |
| C6 Kill assumption | asked | Kill on any operator question after one release (PDC-04), the same test as success. Main claim assumed (ASM-01); checkable reachability fact (ASM-02) |
| C7 Success is measurable | asked | Zero operator questions in the field, one release (PDC-05). Environments open (OPQ-03) |

## seams

- Operator or other caller → `mandate-sandbox-svc` → owns the health answer and the version field.
- `mandate-sandbox-devs` → confirms ASM-02 and checks the pollers (OPQ-02).
- PM → pm-notes → owns the count of operator questions (PDC-05).

## open-questions

| ID | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|
| OPQ-01 | What does the version field say when no release tag is known for the running build? | PM | no | spec | The field stays and says the build is unknown |
| OPQ-02 | Does each health-check monitor and poller that reads the health answer handle the added field? | mandate-sandbox-devs | no | spec | Spec lists each poller and confirms it ignores the new field; no poller change is assumed |
| OPQ-03 | Which environments does the field count cover? | mandate-sandbox-devs and mandate-pe | no | prd-gate | The count covers each environment the pm-notes record |

## manifest

```json
{
  "id": "INIT-MANDATE-7C93A7",
  "candidate": null,
  "supersedes": null,
  "read": [
    "docs/outline/INIT-MANDATE-7C93A7.md",
    "docs/prd/INIT-MANDATE-7C93A7/1.md",
    "docs/readiness/INIT-MANDATE-7C93A7/report.md",
    "docs/readiness/INIT-MANDATE-7C93A7/questions.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "outline_questions": ["Q1", "Q2", "Q3", "Q4"],
  "ids": {
    "caps": [{"id": "CAP-01", "journeys": ["JRN-01"]}],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "inspection", "journeys": ["JRN-01"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "unit", "journeys": ["JRN-01"]},
      {"id": "REQ-04", "cap": "CAP-01", "evidence": "inspection", "journeys": ["JRN-01"]},
      {"id": "REQ-05", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]}
    ],
    "journeys": ["JRN-01"],
    "contracts": [{"id": "CTR-01", "provider": "mandate-sandbox-svc", "consumer": "health-check monitors and other pollers"}],
    "open_questions": [
      {"id": "OPQ-01", "owner": "PM", "blocking": false, "required_by": "spec", "default": "The field stays and says the build is unknown"},
      {"id": "OPQ-02", "owner": "mandate-sandbox-devs", "blocking": false, "required_by": "spec", "default": "Spec lists each poller and confirms it ignores the new field; no poller change is assumed"},
      {"id": "OPQ-03", "owner": "mandate-sandbox-devs", "blocking": false, "required_by": "prd-gate", "default": "The count covers each environment the pm-notes record"}
    ]
  },
  "negative_paths": {
    "CAP-01": {
      "error": "n/a: the health answer takes no input; the service-down answer is unchanged by this PRD",
      "empty": "REQ-03",
      "unavailable": "n/a: the tag is fixed in the build; nothing is fetched when the answer is asked",
      "waiting": "n/a: no step makes the caller wait on the version",
      "repeat": "n/a: asking twice gives the same answer",
      "unauthorized": "REQ-04",
      "partial": "n/a: the answer adds one field; there is no partial state"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "operator questions about the running build, in the field, over one release",
    "threshold": "zero operator questions",
    "window": "one release",
    "lands_in": "pm-notes"
  },
  "data_flows": [],
  "untrusted_input": [],
  "nfr": {
    "areas": {
      "security": "specified",
      "reliability": "specified",
      "performance": "n/a",
      "observability": "specified",
      "privacy": "specified",
      "migration": "specified",
      "rollback": "specified",
      "operations": "specified"
    }
  },
  "adjacent": [],
  "exposures": [
    {"what": "the running version (release tag) in the health answer", "who": "every caller of the health answer, including people who did not enter the operator role", "decision": "PDC-02"}
  ],
  "assumptions": [
    {"id": "ASM-01", "evidence": "assumed", "kills_shape": true, "confirm_by": {"who": "product-manager", "stage": "release"}, "status": "open"},
    {"id": "ASM-02", "evidence": "none", "kills_shape": true, "confirm_by": {"who": "mandate-sandbox-devs", "stage": "prd-gate"}, "status": "open"}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "PDC-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "PDC-03", "kind": "success", "source_stage": "outline", "q": "Q3", "replaced_by": "PDC-05"},
    {"id": "PDC-04", "kind": "success", "source_stage": "outline", "q": "Q4"},
    {"id": "PDC-05", "kind": "success", "source_stage": "readiness", "q": "Q1"},
    {"id": "PDC-06", "kind": "red-team-skip", "source_stage": "readiness", "q": "Q2"},
    {"id": "PDC-07", "kind": "promote", "source_stage": "promote", "q": "Q2"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "asked", "C5": "settled", "C6": "asked", "C7": "asked"},
  "promote": {
    "q": "Q2",
    "chosen_n": 1,
    "readiness_recommended": 1,
    "why": "Promote candidate 1 without a rival shape. The rival is outside the brief, which requires the version in the health answer; the shape was settled at outline C3 and Q1; the costs it removes were already accepted (PDC-02) or are non-blocking (OPQ-02).",
    "answers": []
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "promoted",
    "next": "prd-pr-action",
    "forge": {
      "title": "prd: INIT-MANDATE-7C93A7",
      "body-from": "docs/prd/INIT-MANDATE-7C93A7.md",
      "includable": [
        "docs/prd/INIT-MANDATE-7C93A7.md",
        "docs/readiness/INIT-MANDATE-7C93A7/report.md",
        "docs/readiness/INIT-MANDATE-7C93A7/questions.md"
      ]
    }
  }
}
```
