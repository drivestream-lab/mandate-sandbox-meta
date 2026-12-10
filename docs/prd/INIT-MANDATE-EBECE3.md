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

# INIT-MANDATE-EBECE3 — Show the running version in the health answer

## summary

- Job: an operator reads which build of `mandate-sandbox-svc` is running.
- Shape: the release tag the service was built from, as one more field of the existing health answer (PDC-01). When the build carries no tag, the tag field reads "unknown" and the health answer still says the service is up (PDC-05).
- Exposure: every caller of the health answer receives the tag, and the field carries only the tag (PDC-02, PDC-03).
- Success: every operator who tries reads the tag on the first try, in every environment, within one release, counted by hand (PDC-04).
- Kill: any operator still asks which build runs in the release after this one (ASM-02).
- Adjacent changes: none reversed; INIT-MANDATE-009's health-check line stands. `supersedes`: none.
- Promoted without a rival: the red team was skipped by the Senior Product Manager (PDC-06, PDC-07).
- Open assumptions: ASM-01 (the running build carries its release tag; due at the prd gate) and ASM-02 (operators read the tag on the first try; due at release).
- Open questions: OPQ-02 (whether an existing caller rejects a reply with an extra field; closed before build).

## intent

Today the health answer says only that the service is up, so an operator cannot tell which build of `mandate-sandbox-svc` is running. After this work the health answer also carries the release tag the service was built from. No new endpoint, no data change, no auth change.

## job

An operator reads which build of the sandbox service is running. Shapes considered:

- The release tag as one more field of the existing health answer (chosen, PDC-01).
- A separate version endpoint (not chosen: a second address to learn, reading the same tag as the health answer).
- No build: operators look the tag up in the release record outside the service (not chosen: operators leave the service and the first-try read fails).

## why-now

No trigger: no date and no event is given for this work. If nothing ships, the harm is low and falls on operators, who keep asking which build runs. A decision to do this work is not a trigger.

## success-measure

- Actor: the sandbox operator.
- Counted: each operator who tries reads the running release tag from the health answer on the first try, in every environment.
- Threshold: every operator who tries succeeds (PDC-04).
- Window: within one release.
- Where the count lands: counted by hand and written in the walk-through notes (`pm-notes`). No new data flow in the service.

## actors

- Sandbox operator: reads the running release tag from the health answer.
- Every other caller of the health answer: receives the same tag without having asked for it (PDC-02). This PRD names them because the reply reaches them.

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | Show the running release tag in the health answer | JRN-01, JRN-02 |

## requirements

| ID | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | A caller asks the health answer | The reply carries one more field: the release tag the service was built from. Every caller gets it; no sign-in and no extra request is needed. | live |
| REQ-02 | CAP-01 | A caller asks the health answer | The reply still says that the service is up, with the same meaning it has today. The tag is the only addition. | unit |
| REQ-03 | CAP-01 | The running build carries no release tag (ASM-01 false) | The health answer still says that the service is up, and the tag field reads "unknown". It is not an error. | unit |

## journeys

| ID | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. An operator asks the health answer. 2. The reply carries the release tag as one more field. 3. The operator reads the tag. | CAP-01 |
| JRN-02 | 1. A caller who is not an operator asks the health answer. 2. The reply carries the tag and still says the service is up. | CAP-01 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-03 | empty / unavailable (CAP-01): the build carries no tag | The health answer still says the service is up; the tag field reads "unknown" (PDC-05) | A build without a tag must not turn the health answer into an error |

Other categories: error is N/A (the health answer takes no input). Waiting is N/A (the tag is in the same reply; no step makes the caller wait). Repeat is N/A (asking twice gives the same reply). Unauthorized is N/A (no sign-in exists; every caller receives the tag, PDC-02). Partial is N/A (one field is added; the reply is whole).

## contracts

No new boundary: the health answer is the service's existing reply, and the tag is one more field in it. No new route, and no second repo reads or writes the tag.

## nfr

- Security: no sign-in change. The tag is a release label and holds no user data. It reaches every caller who can reach the health answer (PDC-02).
- Reliability: a build with no tag still gets the health answer, which says the service is up, and the tag field reads "unknown" (REQ-03).
- Performance: N/A. The reply gains one value; no speed target is set.
- Observability: N/A. No new log or metric is added.
- Privacy: the tag holds no personal data (basis: not-personal). It is not kept anywhere; it leaves the service only in the reply to each health request (PDC-03).
- Migration / compatibility: the reply gains one field and no existing field changes (REQ-02). Whether an existing caller rejects an extra field is not known; see OPQ-02.
- Rollback: specified. Removing the field returns the reply to its prior fields; nothing is stored, so nothing is left behind.
- Operations: specified. The tag is the build's; it changes only when the build changes, and a restart does not change it.
- Untrusted input: none. The tag is supplied by the running build, not by a caller.
- Data flow: none beyond the request. The tag is not stored and is sent only in the reply (PDC-03).

## constraints

- No new endpoint, no data change, no auth change.
- One field only; no other change to the health answer.
- Build side (ASM-01): the tag reads as a value only when the build carries the release tag it was built from. If it does not, the change that sets the tag is a build change, owned by tech-lead (the only owner the record names for the build). That change is not part of this field change; ASM-01 stays open until it lands or tech-lead confirms the build carries its tag.

## non-goals

- A separate version endpoint (shape not chosen, PDC-01).
- A separate read-only version answer that leaves the health reply unchanged: named by the red team, not drafted, not chosen (PDC-06, PDC-07). The cost it would avoid, a changed reply for existing callers, stays open under OPQ-02.
- Restricting the tag to operators (not chosen, PDC-02; it needs an auth change, which this work does not make).
- Any other change to the health answer.
- Changing the notes feature in INIT-MANDATE-009: nothing in its lines is touched.
- Adjacent live-PRD line: INIT-MANDATE-009, "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing." Effect: stands. This PRD adds one field to that health check and reverses nothing.
- INIT-MANDATE-001: checked; no line changes.

## assumptions

| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | The running build carries the release tag it was built from; a checkable fact nobody has checked yet | observed: drivestream-lab/mandate-sandbox-svc has no git tags (list_tags returns an empty list), one commit (d8aa6d2f), and only README.md at the root; config/service-catalog-drivestream-lab.yaml lists mandate-sandbox-svc as `planned`, so no built, running release exists yet. Sources: GitHub drivestream-lab/mandate-sandbox-svc; config/service-catalog-drivestream-lab.yaml. | REQ-01, REQ-03 | The tag field reads "unknown" for that build (REQ-03, PDC-05); the shape holds. If no build carries a tag, every read shows "unknown" and the success count (PDC-04) records the misses. | tech-lead, at the prd gate | open |
| ASM-02 | An operator reads the running release tag from the health answer on the first try | assumed (nobody has observed it; only the release can test it) | REQ-01 | The initiative is killed if any operator still asks which build runs in the release after this one (PDC-04). Kills the initiative. | product-manager, at release | open |

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Which shape shows the running version | A the tag as one more field of the health answer; B separate version endpoint; C no build | A | Operators read it where they already look; no new endpoint, no auth change. B adds an address to learn and reads the same tag; C sends operators out of the service | Senior Product Manager, MAN-1316 (outline question "Which shape shows the running version?") |
| PDC-02 | Who receives the release tag | A every caller of the health answer; B only operators | A | The tag is a release label with no user data and the sandbox has no sign-in. B needs an auth change this work does not make | Senior Product Manager, MAN-1317 (outline question "Should every caller of the health answer receive the release tag?") |
| PDC-03 | Where the tag may go | the tag leaves the service only in the reply to each health request; no other destination | leaves only in the reply | The field carries only the tag, and the tag is kept nowhere, so no data flow beyond the request is created | Senior Product Manager, MAN-1317 (outline question "Should every caller of the health answer receive the release tag?") |
| PDC-04 | What counts as success and as kill | A every operator who tries reads the tag on the first try, in every environment, within one release; kill: any operator still asks. B at least half succeed; kill: two or more asks. C the PM's own numbers | A | Measures the first-try read in every environment within one release; needs no new data flow; cheap to count by hand | Senior Product Manager, MAN-1318 (outline question "What counts as success and as kill?") |
| PDC-05 | What the tag field shows when the build carries no tag | A the field is left out; B the field reads "unknown"; C drop the shape and fall back to no-build | B | Keeps the shape chosen in PDC-01 and makes the no-tag case visible, so the success count (PDC-04) can record it. A hides the failure from the operator; C drops the shape on a build fact nobody has checked yet (ASM-01) | Senior Product Manager, MAN-1321 (readiness question "What does the health answer show when the build carries no tag?") |
| PDC-06 | Whether the red team's rival is drafted before promotion | A draft the rival: a separate read-only version answer, the health reply unchanged; B promote candidate 1 without a rival | B (red team skipped) | A rival would be a new endpoint, which this initiative rules out (PDC-01); the cost it would avoid, a changed reply for existing callers, is carried as OPQ-02 | promote, "Draft the rival, or promote candidate 1 without one?" |
| PDC-07 | The promote choice | A candidate 1 with a rival drafted first; B promote candidate 1 without a rival | B | Conditions of the choice: OPQ-02 closed before build, and the health-answer fold (REQ-03, ASM-01, PDC-05) carried into this file | promote, "Draft the rival, or promote candidate 1 without one?" |

Challenge:

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | One job (read the running build), stated without the solution words; the health-answer field is one way to do it |
| C2 | settled | No trigger given; harm if nothing ships is low, to operators |
| C3 | asked | Which shape shows the running version?: three shapes; health field chosen (PDC-01) |
| C4 | asked | Should every caller of the health answer receive the release tag?: every caller receives it (PDC-02, PDC-03) |
| C5 | settled | No live PRD line is reversed (INIT-MANDATE-001 and INIT-MANDATE-009 checked) |
| C6 | asked | What counts as success and as kill?: kill threshold set (PDC-04); the first-try claim is assumed (ASM-02); the build-carries-tag fact is due at the prd gate (ASM-01) |
| C7 | asked | What counts as success and as kill?: count, threshold, window and place of the count set (PDC-04) |

## seams

- Operator and other callers → `mandate-sandbox-svc` → owns the health answer and the tag in it.
- Tech lead → `mandate-sandbox-svc` build → confirms the build carries its release tag (ASM-01).
- Product manager → walk-through notes (`pm-notes`) → counts the operators who succeed (PDC-04).

## open-questions

| ID | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|
| OPQ-02 | Does any existing caller of the health answer reject a reply with an extra field? | mandate-sandbox-devs | no | build | None assumed; spec lists the known callers before the build |

## manifest

```json
{
  "id": "INIT-MANDATE-EBECE3",
  "candidate": null,
  "supersedes": null,
  "read": [
    "docs/outline/INIT-MANDATE-EBECE3.md",
    "docs/prd/INIT-MANDATE-EBECE3/1.md",
    "docs/readiness/INIT-MANDATE-EBECE3/report.md",
    "docs/readiness/INIT-MANDATE-EBECE3/questions.md",
    "prayog-skills/skills/write-prd/SKILL.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md",
    "prayog-skills/references/next-step.md"
  ],
  "outline_questions": ["Q1", "Q2", "Q3"],
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["JRN-01", "JRN-02"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01", "JRN-02"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "unit", "journeys": ["JRN-02"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "unit", "journeys": ["JRN-02"]}
    ],
    "journeys": ["JRN-01", "JRN-02"],
    "contracts": [],
    "open_questions": [
      {"id": "OPQ-02", "owner": "mandate-sandbox-devs", "blocking": false, "required_by": "build", "default": "none assumed; spec lists the known callers before the build"}
    ]
  },
  "negative_paths": {
    "CAP-01": {
      "error": "n/a: the health answer takes no input",
      "empty": "REQ-03",
      "unavailable": "REQ-03",
      "waiting": "n/a: the tag is in the same reply; no step makes the caller wait",
      "repeat": "n/a: asking twice gives the same reply",
      "unauthorized": "n/a: no sign-in exists; every caller receives the tag (PDC-02)",
      "partial": "n/a: one field is added; the reply is whole"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "each operator who tries reads the running release tag from the health answer on the first try, in every environment",
    "threshold": "every operator who tries succeeds",
    "window": "within one release",
    "lands_in": "pm-notes"
  },
  "nfr": {
    "areas": {
      "security": "specified",
      "reliability": "specified",
      "performance": "n/a",
      "observability": "n/a",
      "privacy": "specified",
      "migration": "specified",
      "rollback": "specified",
      "operations": "specified"
    }
  },
  "data_flows": [],
  "untrusted_input": [],
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing.", "effect": "stands"}
  ],
  "exposures": [
    {"what": "the release tag the service was built from", "who": "every caller of the health answer, who did not enter the tag", "decision": "PDC-02"}
  ],
  "assumptions": [
    {"id": "ASM-01", "evidence": "observed", "kills_shape": false, "confirm_by": {"who": "tech-lead", "stage": "prd-gate"}, "status": "open"},
    {"id": "ASM-02", "evidence": "assumed", "kills_shape": true, "confirm_by": {"who": "product-manager", "stage": "release"}, "status": "open"}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "PDC-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "PDC-03", "kind": "data-flow", "source_stage": "outline", "q": "Q2"},
    {"id": "PDC-04", "kind": "success", "source_stage": "outline", "q": "Q3"},
    {"id": "PDC-05", "kind": "user-visible", "source_stage": "readiness", "q": "Q1"},
    {"id": "PDC-06", "kind": "red-team-skip", "source_stage": "promote", "q": "Q2"},
    {"id": "PDC-07", "kind": "promote", "source_stage": "promote", "q": "Q2"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "asked", "C5": "settled", "C6": "asked", "C7": "asked"},
  "promote": {
    "q": "Q2",
    "chosen_n": 1,
    "readiness_recommended": 1,
    "why": "B: promote candidate 1 without a rival. The rival is a new endpoint, which the MAN-1313 brief rules out (\"no new endpoint\"), and the outline already rejected that shape (PDC-01). Conditions: OPQ-02 closed before build, and the round-2 fold confirmed in the promoted file.",
    "answers": []
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "promoted",
    "next": "prd-pr-action",
    "forge": {
      "title": "prd: INIT-MANDATE-EBECE3",
      "body-from": "docs/prd/INIT-MANDATE-EBECE3.md",
      "includable": ["docs/prd/INIT-MANDATE-EBECE3.md", "docs/readiness/INIT-MANDATE-EBECE3/report.md", "docs/readiness/INIT-MANDATE-EBECE3/questions.md"]
    }
  }
}
```
