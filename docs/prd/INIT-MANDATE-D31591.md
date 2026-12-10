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

# INIT-MANDATE-D31591 — Show the running version in the health answer

## summary

- Job: an operator of `mandate-sandbox-svc` tells which build is running, from the health answer, on the first try.
- Shape: one more field in the existing health answer carries the release tag the service was built from (PDC-01). Chosen over a separate version route, a response header on every reply, and no build.
- Exposure: every caller of the health answer reads the tag, with no sign-in (PDC-02). The tag names a build and holds no user data. The fingerprint cost is named and accepted: an unauthenticated caller learns the exact release tag and can match it to a known-faulty build (PDC-07).
- Success: at least 9 in 10 counted operator reads succeed on the first try in each environment, within the release window (PDC-05).
- Red team: skipped; promoted without a rival (PDC-06, PDC-08).
- Adjacent changes: none. `supersedes`: none.
- Open assumptions: ASM-01, operators read the tag on the first try (assumed; kill at two operator asks in the release window). ASM-02, the running service can read the tag in every environment (no evidence; Platform engineer, before the prd gate; if no, the shape is withdrawn). ASM-03, operator asks are logged so the kill count has a source (no evidence; Platform engineer, before the prd gate).
- Open questions: none. The tag field's value when no tag is known is set by PDC-04 (REQ-02).

## intent

Today the health answer says only that the service is up, so an operator who needs the running build has to ask. After this change the health answer also carries the release tag the service was built from, so an operator reads the running version from the answer itself. Source: the brief (MAN-983), its problem and outcome.

## job

An operator of `mandate-sandbox-svc` tells which build is running, from the health answer, on the first try.

Shapes considered (PDC-01; challenge C3):

- A field in the existing health answer. Chosen (PDC-01).
- A separate version route. Not chosen: a second address to learn, and the brief rules out a new endpoint.
- The release tag in a response header on every reply. Not chosen: operators do not read headers on a health check, so the first try misses it.
- No build: operators keep asking the team or read the deploy log. Not chosen: the job stays undone.

## why-now

The trigger is verification walk 115bc3c4, which found that the health answer does not show the running build. The brief gives no date and no deadline, and a process decision is not a trigger, so no date is claimed. Harm if nothing ships: operators keep asking which build runs. The harm is low and falls on operators.

## success-measure

- Actor: an operator of `mandate-sandbox-svc`.
- Counted: operators who read the running version from the health answer on the first try.
- Threshold: at least 9 in 10 counted operator reads succeed on the first try in each environment (PDC-05). An environment is judged only once it has at least 10 counted reads; fewer than 10 is not read as success and comes back to the Senior Product Manager.
- Window: one release, the one that ships the field.
- Where the count lands: `pm-notes`, counted by the walk facilitator (PDC-03).
- Kill line: two or more operator asks about the running build inside that release window withdraw the feature (ASM-01, PDC-03).

## actors

- **Operator**: reads the running version from the health answer.
- **Whoever sets the release tag**: the build and release step decides which tag the service was built from. If the tag is wrong or missing, the field is wrong. The owning teams are `mandate-sandbox-devs` and `mandate-pe` (service catalogue). They are the people who will know.
- **Every other caller of the health answer**: uptime probes, monitors and anyone who can reach the service. They read the tag as well (PDC-02).

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | Show the running release tag in the health answer | JRN-01, JRN-02 |
| CAP-02 | Give the tag to every caller of the health answer | JRN-01 |

## requirements

| ID | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | A caller asks for the health answer in any environment where the service runs | The answer carries the release tag the service was built from, next to the status that says the service is up | live |
| REQ-02 | CAP-01 | No release tag is known to the running service, or the tag cannot be read | The answer still reports the service as up. The tag field is present and reads `unknown`; it never carries a guessed or earlier tag (PDC-04) | unit |
| REQ-03 | CAP-01 | A caller asks again and again | The same tag comes back on every ask until the running service is replaced by a new build | unit |
| REQ-04 | CAP-02 | Any caller reaches the health answer, with no sign-in | The caller receives the same tag as any other caller | live |

## journeys

| ID | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. An operator calls the health answer. 2. The answer shows the release tag beside the up status. 3. The operator reads the running version from it. | CAP-01, CAP-02 |
| JRN-02 | 1. A caller asks the health answer in an environment where no tag is known. 2. The answer reports the service as up. 3. The tag field reads `unknown`, never a false tag. | CAP-01 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-02 | No tag known, or the tag cannot be read (empty, unavailable) | The status is still answered; no false tag is shown; the tag field reads `unknown` (PDC-04) | A wrong version is worse than no version, because operators act on it; `unknown` tells an operator the build is not known, not that it is old |
| REQ-03 | Repeat asks (repeat) | The same tag until a new build replaces the service | Operators compare answers across calls |

Other categories, for CAP-01 and CAP-02. Error: N/A, nothing new can fail and the answer's existing behaviour is unchanged. Waiting: N/A, the answer is read in one step. Unauthorized: N/A, no access check exists and every caller reads the tag (PDC-02). Partial: N/A, the tag is one field of a whole answer, returned whole.

## contracts

No new boundary. The field is one addition to the service's own health answer, with no new provider, consumer or repository.

## nfr

- Security: every caller reads the tag; no sign-in or auth change (PDC-02). Fingerprint cost, named and accepted (PDC-07): an unauthenticated caller learns the exact release tag and can match it to a known-faulty build. The tag is a build name, not user data. The tag is untrusted input supplied by the build and release step; it is returned as plain data, never as markup (PDC-02).
- Reliability: the status is still answered when the tag is missing or unreadable (REQ-02, ASM-02).
- Performance: N/A. The brief sets no speed target, and the change adds one field to an existing answer.
- Observability: monitors that poll the health answer read the tag (PDC-02). Whether operator asks are logged is open (ASM-03).
- Privacy: the tag holds no user data (PDC-02). No data flow beyond the answer is decided here; `data_flows` is empty.
- Migration / compatibility: N/A. Nothing is stored, and no route or existing field changes.
- Rollback: specified. Removing the field returns the answer to its current shape; nothing persists.
- Operations: specified. The tag changes only when a new build is released (REQ-03).

## constraints

- One field in the existing health answer. No new endpoint, no auth change, no stored data (brief, out of scope; PDC-01, PDC-02).

## non-goals

- A new endpoint or a separate version route. Not chosen (PDC-01).
- The version in a response header on every reply. Not chosen (PDC-01).
- Sign-in, or any change to who can read the health answer (PDC-02).
- Any stored data: the brief adds none.
- Anything beyond the one field in the health answer.
- Adjacent lines: none. `docs/prd/INIT-MANDATE-001.md` covers a name field and a count; `docs/prd/INIT-MANDATE-009.md` states "Adjacent changes: none" and does not touch the health check.

## assumptions

| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | Operators read the running version from the health answer on the first try. Kill line: two or more operator asks about the running build inside the release window. | assumed (nobody has observed it; only the release window can test it) | REQ-01, REQ-04 | The feature is withdrawn and the shape is reopened (PDC-03). Kills the shape. | walk facilitator, release | open |
| ASM-02 | The running service can read the release tag the build was made from, in every environment. | none (a checkable fact nobody has checked) | REQ-01, REQ-02 | Where the tag is missing the every-environment requirement fails; PDC-01 is reopened with this shape withdrawn. Kills the shape. | Platform engineer, prd gate | open |
| ASM-03 | Operator asks about the running build are logged somewhere a count can be taken from. | none | success-measure (the kill count) | The kill count comes only from the walk facilitator's notes in `pm-notes`, which the Senior Product Manager confirms before the prd gate. | Platform engineer, prd gate | open |

ASM-02 and ASM-03 are the two facts parked at challenge C6. No red-team assumption is added: the red team was skipped (PDC-06).

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Which shape shows the running version | A field in the health answer; a separate version route; a response header on every reply; no build | A field in the health answer | The operator's first try is the call they already make, and it is the smallest change that puts the version there | outline stage, "Which shape shows the running version to an operator?" (answer A; Senior Product Manager, MAN-986) |
| PDC-02 | Who may read the release tag | Every caller; signed-in callers only; only where the service is not reachable from outside | Every caller | The tag names a build and holds no user data; the brief keeps the health answer open; sign-in is an auth change the brief rules out; limiting it breaks the every-environment requirement. The fingerprint cost this exposes is named and accepted in PDC-07 | outline stage, "Who may read the release tag from the health answer?" (answer A; Senior Product Manager, MAN-987) |
| PDC-03 | What counts as the kill line, and where the success count lands | One operator ask; two operator asks; the PM's own numbers | Two operator asks inside the release window; count in `pm-notes`, counted by the walk facilitator | One stray question from a new operator does not end the feature; a real miss shows as a second ask | outline stage, "What counts as the kill line, and where does the success count land?" (answer B; Senior Product Manager, MAN-988) |
| PDC-04 | What the tag field shows when no release tag is known | The tag field is present and reads `unknown`; the tag field is absent; the field shows the build's commit id instead | The tag field is present and reads `unknown`, and never shows a guessed or earlier tag | An operator must tell "unknown" from "old build"; an absent field looks like an old build, and a commit id changes what the field holds | readiness stage, "What the tag field shows when no tag is known" (answer A; Senior Product Manager, MAN-991) |
| PDC-05 | What threshold counts as success for operators reading the version | A share of counted reads succeeds on the first try in each environment; no separate threshold, only the kill count; the PM's own numbers | At least 9 in 10 counted operator reads succeed on the first try in each environment, within the release window; an environment is judged only once it has at least 10 counted reads | A count with a threshold can be tallied, and the every-environment scope is kept; the share tolerates one miss; fewer than 10 reads is too few to judge | readiness stage, "What threshold counts as success for operators reading the version?" (answer A with rider; Senior Product Manager, MAN-992) |
| PDC-06 | Whether to draft a rival to candidate 1 (red team) | Draft the rival (the tag only for callers on the operator network); promote candidate 1 without a rival | Promote without a rival; the red team is recorded as SKIP | The rival re-tests a shape already rejected and the operator network is undefined on the desk; the change is one field, cheap to roll back | readiness stage, "Draft the rival, or promote without one?" (answer B; Senior Product Manager, MAN-996) |
| PDC-07 | Accept the fingerprint cost of PDC-02 | Accept the cost as named; do not accept it (PDC-02 would be reopened) | Accepted: an unauthenticated caller learns the exact release tag and can match it to a known-faulty build | The owner's condition on MAN-996: name the cost and record it as accepted before the prd gate; the cost is one field's exposure, and the tag holds no user data | readiness stage, "Draft the rival, or promote without one?" (answer B, condition; Senior Product Manager, MAN-996) |
| PDC-08 | Which candidate to promote | Candidate 1; a rival candidate (none drafted) | Candidate 1 | The Senior Product Manager's promote decision on MAN-996, recorded in the readiness report: "Promote candidate 1 without a rival. The rival re-tests a trade already ruled out in outline Q2 option C; the operator network is undefined in any document; the exposure is one field, cheap to undo." | promote stage (readiness report `promote_decision`; Senior Product Manager, MAN-996) |

Challenge (carried from the outline stage):

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | The job is stated without the solution words; the health-answer field is named as one way to do it (PDC-01) |
| C2 | settled | No date; the trigger is verification walk 115bc3c4; harm if nothing ships is low, to operators |
| C3 | asked (PDC-01) | Four shapes for one job; the Senior Product Manager chose the health-answer field (PDC-01) |
| C4 | asked (PDC-02) | Every caller reads the tag, including callers without a sign-in; accepted (PDC-02), fingerprint cost accepted (PDC-07) |
| C5 | settled | No live PRD states a line about the health answer (`adjacent` is empty) |
| C6 | asked (PDC-03) | The kill line is a threshold (PDC-03). The two facts are parked: ASM-02 and ASM-03, both for the Platform engineer before the prd gate. The main claim is assumed (ASM-01) |
| C7 | asked (PDC-03, PDC-05) | An operator reads the tag on the first try, in each environment, within one release; counted by the walk facilitator in `pm-notes` (PDC-03); the threshold is PDC-05 |

## seams

- Operator → `mandate-sandbox-svc` → owns the health answer and what it shows.
- Build and release step (`mandate-sandbox-devs`, `mandate-pe`) → `mandate-sandbox-svc` → owns the release tag the service was built from.
- Walk facilitator → `pm-notes` → owns the count of operators who succeed.

## open-questions

None. The tag field's value when no tag is known is set by PDC-04 (REQ-02).

## manifest

```json
{
  "id": "INIT-MANDATE-D31591",
  "candidate": null,
  "supersedes": null,
  "read": [
    "docs/outline/INIT-MANDATE-D31591.md",
    "docs/prd/INIT-MANDATE-D31591/1.md",
    "docs/readiness/INIT-MANDATE-D31591/report.md",
    "docs/readiness/INIT-MANDATE-D31591/questions.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/write-prd/SKILL.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "outline_questions": ["Q1", "Q2", "Q3"],
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["JRN-01", "JRN-02"]},
      {"id": "CAP-02", "journeys": ["JRN-01"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "unit", "journeys": ["JRN-02"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "unit", "journeys": ["JRN-01"]},
      {"id": "REQ-04", "cap": "CAP-02", "evidence": "live", "journeys": ["JRN-01"]}
    ],
    "journeys": ["JRN-01", "JRN-02"],
    "contracts": [],
    "open_questions": []
  },
  "negative_paths": {
    "CAP-01": {
      "error": "n/a: nothing new can fail; the answer's existing behaviour is unchanged",
      "empty": "REQ-02",
      "unavailable": "REQ-02",
      "waiting": "n/a: the answer is read in one step",
      "repeat": "REQ-03",
      "unauthorized": "n/a: no access check exists; every caller reads the tag (CAP-02)",
      "partial": "n/a: the tag is one field of a whole answer, returned whole"
    },
    "CAP-02": {
      "error": "n/a: no refusal is added; callers reach the answer as today",
      "empty": "n/a: every caller gets the answer; a missing tag is handled under CAP-01 (REQ-02)",
      "unavailable": "n/a: availability of the tag is handled under CAP-01 (REQ-02)",
      "waiting": "n/a: the answer is read in one step",
      "repeat": "n/a: asking twice returns the same tag (REQ-03)",
      "unauthorized": "n/a: PDC-02 accepts every caller; there is no unauthorized caller",
      "partial": "n/a: the tag is one field of a whole answer, returned whole"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "operators who read the running version from the health answer on the first try",
    "threshold": "at least 9 in 10 counted reads succeed on the first try in each environment; an environment is judged only with at least 10 counted reads",
    "window": "one release",
    "lands_in": "pm-notes"
  },
  "data_flows": [],
  "untrusted_input": [
    {"input": "the release tag, set by the build and release step", "used_where": "returned in the health answer to every caller", "handling": "escaped", "decision": "PDC-02"}
  ],
  "nfr": {
    "areas": {
      "security": "specified",
      "reliability": "specified",
      "performance": "n/a",
      "observability": "specified",
      "privacy": "specified",
      "migration": "n/a",
      "rollback": "specified",
      "operations": "specified"
    }
  },
  "adjacent": [],
  "exposures": [
    {"what": "the release tag in the health answer", "who": "every caller of the health answer, including callers without a sign-in", "decision": "PDC-02"}
  ],
  "assumptions": [
    {"id": "ASM-01", "evidence": "assumed", "kills_shape": true, "confirm_by": {"who": "walk facilitator", "stage": "release"}, "status": "open"},
    {"id": "ASM-02", "evidence": "none", "kills_shape": true, "confirm_by": {"who": "Platform engineer", "stage": "prd-gate"}, "status": "open"},
    {"id": "ASM-03", "evidence": "none", "kills_shape": false, "confirm_by": {"who": "Platform engineer", "stage": "prd-gate"}, "status": "open"}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "PDC-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "PDC-03", "kind": "success", "source_stage": "outline", "q": "Q3"},
    {"id": "PDC-04", "kind": "user-visible", "source_stage": "readiness", "q": "Q1"},
    {"id": "PDC-05", "kind": "success", "source_stage": "readiness", "q": "Q2"},
    {"id": "PDC-06", "kind": "red-team-skip", "source_stage": "readiness", "q": "Q3"},
    {"id": "PDC-07", "kind": "exposure", "source_stage": "readiness", "q": "Q3"},
    {"id": "PDC-08", "kind": "promote", "source_stage": "promote"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "asked", "C5": "settled", "C6": "asked", "C7": "asked"},
  "promote": {
    "q": "Q3",
    "chosen_n": 1,
    "readiness_recommended": 1,
    "why": "Promote candidate 1 without a rival. The rival re-tests a trade already ruled out in outline Q2 option C; the operator network is undefined in any document; the exposure is one field, cheap to undo. Condition: PDC-02 and nfr Security name the fingerprint cost and record it as accepted before the prd gate.",
    "answers": []
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "promoted",
    "next": "prd-pr-action",
    "forge": {
      "title": "prd: INIT-MANDATE-D31591",
      "body-from": "docs/prd/INIT-MANDATE-D31591.md",
      "includable": ["docs/prd/INIT-MANDATE-D31591.md", "docs/readiness/INIT-MANDATE-D31591/report.md", "docs/readiness/INIT-MANDATE-D31591/questions.md"]
    }
  }
}
```
