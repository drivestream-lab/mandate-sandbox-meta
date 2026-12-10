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

# INIT-MANDATE-3AA9A9 — Show the running version in the health answer

form: compact — one repo, no new boundary, nothing stored or sent anywhere new, and the only adjacent line stands.

## summary

- Job: an operator of the sandbox service tells which build (the release tag it was built from) is running, on the first try, in every environment.
- Shape: the release tag is one more field in the existing health answer (PDC-01). No new endpoint, no data change, no auth change.
- Exposure: anyone who can reach the health answer today sees the tag (PDC-02).
- Success: every operator who needs the version reads it from the health answer on the first try, within one release, counted by hand at the release review (PDC-03). Kill: any operator still asks which build runs after that release.
- Adjacent changes: none. The live line in INIT-MANDATE-009 stands.
- Open assumptions: ASM-01 (the build carries its tag into the running service) kills the shape if false, due at the prd gate, confirmed by tech-lead. ASM-02 (who can reach the health answer today) reopens PDC-02 if false, due at the prd gate. ASM-03 (operators read it on the first try) is confirmed at release.
- Promoted: candidate 1, the only candidate. The Senior Product Manager chose to promote without a rival and skipped the red team (PDC-06, PDC-07).
- `supersedes`: none.

## intent

Today the health answer says only that the service is up, so an operator who needs the running build has to ask the team which release is live (brief MAN-1157, verify walk 128adb20). After this work the health answer also carries the release tag the service was built from, so the operator reads it from the answer they already call. Source: the brief (MAN-1157).

## job

An operator of the sandbox service tells which build (the release tag the service was built from) is running, on the first try, in every environment.

Shapes considered:

- The release tag as one more field of the existing health answer. Chosen (PDC-01).
- A separate endpoint returns the running version. Not chosen: the operator must learn a second address, which costs the first try; the brief rules out a new endpoint.
- No build: the team answers when asked. Not chosen: the problem stands and the success measure fails.

## why-now

Trigger: the verify walk 128adb20 found that operators cannot tell which build runs (brief MAN-1157). If nothing ships, operators keep asking the team which release is live. The harm is low and falls on operators only; the brief names no incident. The trigger is an observed finding, not a process decision.

## success-measure

- Actor: an operator of the sandbox service.
- Counted: operators who need the running version and read it from the health answer on the first try, in every environment.
- Threshold: every such operator (PDC-03; the brief's own words, no number invented).
- Window: within one release.
- Where the count lands: counted by hand at the release review and recorded in its notes (`pm-notes`). No new data flow.
- Kill: any operator still asks which build runs after that release (PDC-03).

## actors

- Operator of the sandbox service: reads the running version from the health answer.
- Anyone who can reach the health answer today: sees the version too, without having asked for it (PDC-02). Listed because it can see the field, not because it acts on it.
- Service team (`mandate-sandbox-devs`): its build supplies the release tag. ASM-01 and ASM-02 rest with it.

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | Report the running version: the health answer carries the release tag the service was built from | JRN-01, JRN-02 |
| CAP-02 | Keep the health answer otherwise as it is: same meaning, same audience, no sign-in added | JRN-01 |

## requirements

| ID | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | An operator asks the health answer while the service is up | The reply carries one more field whose value is the release tag the service was built from | live |
| REQ-02 | CAP-02 | An operator asks the health answer | Every field the reply carried before is still there with its meaning unchanged; the reply still says only that the service is up, plus the version field | unit |
| REQ-03 | CAP-01 | The service is deployed to an environment | The version field in that environment's health answer shows the tag its build carried there | live |
| REQ-04 | CAP-02 | Anyone who can reach the health answer today asks it, with no sign-in | They receive the version field; no sign-in is added or required | live |
| REQ-05 | CAP-01 | The build carries no release tag | The reply still says the service is up, and the version field says the version is unknown (default; OPQ-01) | unit |

## journeys

| ID | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. An operator asks the health answer. 2. The reply says the service is up and carries the running version. 3. The operator reads the release tag and knows the build. | CAP-01, CAP-02 |
| JRN-02 | 1. An operator asks the health answer of a build that carries no release tag. 2. The reply says the service is up and that the version is unknown. | CAP-01 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-05 | error (CAP-01): no tag in the build | The reply is still returned; the version field says unknown | An operator must not read a blank or a wrong build as the running one |
| REQ-05 | empty (CAP-01): the tag is empty | Same as above | The same operator question must get the same honest answer |
| REQ-04 | unauthorized (CAP-02) | No sign-in is added; the audience stays what it is today | The brief asks for no auth change (PDC-02) |
| REQ-02 | partial (CAP-02) | The existing fields come back whole with the version field | An operator's existing reads must not break |

Other categories: unavailable is N/A (the tag is fixed in the build; a down service behaves as it does today, outside this PRD); waiting is N/A (nothing makes the operator wait); repeat is N/A (asking twice gives the same tag); unauthorized for CAP-01 is N/A (no sign-in exists or is added; who can see the field is REQ-04); partial for CAP-01 is N/A (the reply is returned whole or not at all); error and empty for CAP-02 are N/A (the health answer takes no input and carries no list).

## contracts

No new boundary — the health answer already exists; one field is added to its reply, and its route and the rest of its meaning are unchanged. Who can reach the reply today, with or without sign-in, is ASM-02.

## nfr

- Security: no auth change. The release tag is a version label, not a credential. The field has the health answer's current audience (PDC-02, REQ-04). The tag comes from the build, another system, so the reply shows it as plain text, never as markup (PDC-05).
- Privacy: the tag identifies a build, not a person. No personal data. Data flows: none beyond the reply to the caller who asked.
- Rollback: removing the field returns the reply to today's shape. Nothing is stored, so nothing is left behind.
- Operations: the build must carry its release tag into the running service (ASM-01). If it does not, REQ-05 applies and the shape is reconsidered.

Other areas N/A: performance, reliability, observability and migration. The change is one constant value in an existing reply: no store, no new call, no data change (brief).

## constraints

- No new endpoint, no data change, no auth change (brief MAN-1157).
- No change to what the health answer says beyond the one added field (brief).
- The version shown is the release tag the service was built from (brief).

## non-goals

- A new endpoint (brief).
- A data change (brief).
- An auth change, and no sign-in for the health answer (brief; PDC-02).
- Any change to the health answer beyond the one added field.
- Adjacent lines: `docs/prd/INIT-MANDATE-009.md` says "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing". It stands: this PRD adds one field to the health check and changes no data. `docs/prd/INIT-MANDATE-001.md` concerns the `fx-web` and `fx-api` services; no line is touched.
- The rival shape the red team named, which the PM chose not to draft (PDC-06): the release tag written to each environment's deploy record, with no field in the health answer. It would remove the exposure (PDC-02) and the build-tag dependency (ASM-01), at the cost of a second place to look and a record of what was deployed rather than what runs.

## assumptions

| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | The build carries its release tag into the running service. | none (a checkable fact nobody has checked yet) | REQ-01, REQ-03, REQ-05 | The health answer cannot show the tag. The shape is dropped and the PM chooses again between a version endpoint and no build. Kills the shape. | tech-lead, prd-gate | confirmed |
| ASM-02 | Who can reach the health answer today, with or without sign-in. | none (a checkable fact nobody has checked yet) | REQ-04 | PDC-02 is reopened and the PM is asked again. Not shape-killing. | tech-lead, prd-gate | confirmed |
| ASM-03 | An operator reads the running version on the first try, in every environment, within one release. | assumed (nobody has observed it) | REQ-01, REQ-03 | The success measure fails and the kill line applies at the release review. Nothing is left behind (no data). Not shape-killing. | product-manager, release | open |

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Which shape carries the running version | A the release tag as a field of the health answer; B a separate version endpoint; C no build | A | The job is one read on the first try; B costs the first try and the brief rules out a new endpoint; C fails the success measure | outline, "Which shape does the job?" |
| PDC-02 | Who can see the running version | A anyone who can reach the health answer today; B only signed-in operators | A | The brief forbids an auth change and B needs one; the tag is a label, not a credential. Medium confidence: the audience is unverified (ASM-02) | outline, "Who can see the running version?" |
| PDC-03 | What counts as success, and what kills the shape | A the brief's own words: every operator on the first try, any repeat question kills it; B PM-set numbers | A | Keeps the brief's words, so no threshold is invented; the hand count needs no new data flow. Medium confidence: rests on the brief's wording | outline, "What counts as success, and what kills the shape?" |
| PDC-04 | What is out of scope | A new endpoint, data change, auth change, or any other change to the health answer | Out of scope | The brief names each of these; this PRD stays inside them | write-prd (the brief's limits; no owner choice of its own) |
| PDC-05 | How the release tag is shown | A shown as plain text, never as markup; B no handling stated | A | The tag is a value from the build, another system; plain text is the only handling the reply needs | write-prd (the tag's handling; the owner is asked if the readiness judge finds it wrong) |
| PDC-06 | Draft the rival, or promote without one | A draft the deploy-record shape as candidate 2 and re-run readiness; B promote candidate 1 without a rival and record the red-team skip | B | The brief fixes the running version as one field in the health answer, which the rival drops, so it cannot meet the success measure. The red team's rival (the release tag in each environment's deploy record, no field in the health answer) is recorded in non-goals; it is not drafted | readiness, "Draft the rival, or promote without one?" |
| PDC-07 | Which candidate is promoted | A candidate 1, the only candidate; B none | A | The promote choice is the PM's (readiness, promote decision): candidate 1 is handover yes, and the PM chose it as the live PRD | promote, "Draft the rival, or promote without one?" |

Challenge:

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | The job is stated without the brief's solution words; the health answer appears only as one shape ("Which shape does the job?") |
| C2 | settled | Trigger: verify walk 128adb20 found operators cannot tell the build; harm is low and falls on operators only |
| C3 | asked | "Which shape does the job?": three shapes; the release-tag field chosen (A) |
| C4 | asked | "Who can see the running version?": the audience is the Senior Product Manager's statement, not verified; parked to ASM-02 |
| C5 | settled | The INIT-MANDATE-009 line stands; INIT-MANDATE-001 is a different service |
| C6 | asked | "What counts as success, and what kills the shape?": kill is any repeat question after the release; the build-tag fact is ASM-01 |
| C7 | asked | "What counts as success, and what kills the shape?": success counted by hand at the release review; window one release |

## seams

- Operator → `mandate-sandbox-svc` health answer → owns the reply and the version field.
- `mandate-sandbox-devs` → the build → owns the release tag the build carries (ASM-01).
- Product manager → release review notes → counts the operators who succeed (`pm-notes`).

## open-questions

| ID | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|
| OPQ-01 | What does the health answer show when the build carries no release tag: the field present and saying the version is unknown, or the field absent? | PM | no | spec | The field is present and says the version is unknown (REQ-05) |

## manifest

```json
{
  "id": "INIT-MANDATE-3AA9A9",
  "candidate": null,
  "supersedes": null,
  "read": [
    "brief",
    "docs/outline/INIT-MANDATE-3AA9A9.md",
    "docs/prd/INIT-MANDATE-3AA9A9/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/readiness/INIT-MANDATE-3AA9A9/report.md",
    "docs/readiness/INIT-MANDATE-3AA9A9/questions.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/write-prd/SKILL.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/ids.md"
  ],
  "outline_questions": ["Q1", "Q2", "Q3"],
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["JRN-01", "JRN-02"]},
      {"id": "CAP-02", "journeys": ["JRN-01"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-02", "cap": "CAP-02", "evidence": "unit", "journeys": ["JRN-01"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-04", "cap": "CAP-02", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-05", "cap": "CAP-01", "evidence": "unit", "journeys": ["JRN-02"]}
    ],
    "journeys": ["JRN-01", "JRN-02"],
    "contracts": [],
    "open_questions": [
      {"id": "OPQ-01", "owner": "PM", "blocking": false, "required_by": "spec", "default": "the field is present and says the version is unknown"}
    ]
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-05", "empty": "REQ-05",
      "unavailable": "n/a: the tag is fixed in the build; a down service behaves as today, outside this PRD",
      "waiting": "n/a: nothing makes the operator wait",
      "repeat": "n/a: asking twice gives the same tag",
      "unauthorized": "n/a: no sign-in exists or is added (REQ-04 covers the audience)",
      "partial": "n/a: the reply is returned whole or not at all"
    },
    "CAP-02": {
      "error": "n/a: the health answer takes no input",
      "empty": "n/a: the health answer carries no list",
      "unavailable": "n/a: a down service behaves as today, outside this PRD",
      "waiting": "n/a: nothing makes the operator wait",
      "repeat": "n/a: asking twice changes nothing",
      "unauthorized": "REQ-04",
      "partial": "REQ-02"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "operators who need the running version and read it from the health answer on the first try, in every environment",
    "threshold": "every such operator; the brief's own words",
    "window": "within one release",
    "lands_in": "pm-notes"
  },
  "data_flows": [],
  "untrusted_input": [{"input": "the release tag the build carries", "used_where": "rendered in the health answer reply", "handling": "escaped", "decision": "PDC-05"}],
  "nfr": {
    "areas": {
      "security": "specified", "reliability": "n/a", "performance": "n/a", "observability": "n/a",
      "privacy": "specified", "migration": "n/a", "rollback": "specified", "operations": "specified"
    }
  },
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing", "effect": "stands"}
  ],
  "exposures": [
    {"what": "the release tag the service was built from, shown in the health answer", "who": "anyone who can reach the health answer today", "decision": "PDC-02"}
  ],
  "assumptions": [
    {"id": "ASM-01", "evidence": "none", "kills_shape": true, "confirm_by": {"who": "tech-lead", "stage": "prd-gate"}, "status": "confirmed", "status_note": "Verify walk 128adb20: confirmed by the verifier as a board user. (answered by mandate-provisioner@probe.test on behalf of tech-lead, tier confirmer, MAN-1172)"},
    {"id": "ASM-02", "evidence": "none", "kills_shape": false, "confirm_by": {"who": "tech-lead", "stage": "prd-gate"}, "status": "confirmed", "status_note": "Verify walk 128adb20: confirmed by the verifier as a board user. (answered by mandate-provisioner@probe.test on behalf of tech-lead, tier confirmer, MAN-1173)"},
    {"id": "ASM-03", "evidence": "assumed", "kills_shape": false, "confirm_by": {"who": "product-manager", "stage": "release"}, "status": "open"}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "PDC-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "PDC-03", "kind": "success", "source_stage": "outline", "q": "Q3"},
    {"id": "PDC-04", "kind": "scope", "source_stage": "write-prd"},
    {"id": "PDC-05", "kind": "scope", "source_stage": "write-prd"},
    {"id": "PDC-06", "kind": "red-team-skip", "source_stage": "readiness", "q": "Q1"},
    {"id": "PDC-07", "kind": "promote", "source_stage": "promote", "q": "Q1"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "asked", "C5": "settled", "C6": "asked", "C7": "asked"},
  "promote": {
    "q": "Q1",
    "chosen_n": 1,
    "readiness_recommended": 1,
    "why": "The brief fixes the running version as one field in the health answer, which the rival drops, so it cannot meet the success measure (MAN-1167, Senior Product Manager).",
    "answers": []
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "promoted",
    "next": "prd-pr-action",
    "forge": {
      "title": "prd: INIT-MANDATE-3AA9A9",
      "body-from": "docs/prd/INIT-MANDATE-3AA9A9.md",
      "includable": ["docs/prd/INIT-MANDATE-3AA9A9.md", "docs/readiness/INIT-MANDATE-3AA9A9/report.md", "docs/readiness/INIT-MANDATE-3AA9A9/questions.md"]
    }
  }
}
```
