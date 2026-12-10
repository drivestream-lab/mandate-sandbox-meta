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

# INIT-MANDATE-D31591

## job

An operator of `mandate-sandbox-svc` tells which build is running, from the health answer, on the first try.

One way to do this job is the brief's own: one more field in the existing health answer. The Senior Product Manager chose it (Q1, A). Three other shapes for the same job were considered and not chosen (see `challenge`, C3).

## problem

Operators of the sandbox service cannot tell which build is running. The health answer says only that the service is up (brief). The people who hurt are the operators who check the service and have to ask which build runs.

## users

Operators of `mandate-sandbox-svc`, who call the health answer. The service is listed as `planned`, with teams `mandate-sandbox-devs` and `mandate-pe` (`config/service-catalog-drivestream-lab.yaml`).

## actors

- **Operator**: reads the running version from the health answer.
- **Whoever sets the release tag** (not named in the brief): the build and release step decides which tag the service was built from. If the tag is wrong or missing, the field is wrong. The team that owns the service, `mandate-sandbox-devs` and `mandate-pe`, is the one that will know.
- **Every other caller of the health answer** (not named in the brief): uptime probes and monitors that poll it, and anyone who can reach the service. They will read the tag as well (Q2, A).

## outcome

The health answer carries the release tag the service was built from, as one more field. An operator reads the running version from it on the first try, in every environment, within one release (brief).

## out-of-scope

- A new endpoint or a separate version route (brief; not chosen, Q1).
- The version in a response header on every reply (not chosen, Q1).
- Sign-in on the health answer (the brief makes no auth change; Q2 accepts open reads).
- Any data change: the brief adds no stored data.
- Anything beyond the one field in the health answer.

## non-goals

- No new endpoint: the brief rules it out, and the job is met on the call operators already make (Q1, A).
- No auth change: the brief rules it out, and every caller of the health answer keeps the access it has today (Q2, A).
- No data change: the brief adds no stored data.
- No version headers and no separate route (Q1, not chosen).

## why-now

The brief gives no date and no deadline. Its trigger is verification walk 115bc3c4, which found the gap; that walk is the source of the problem, not a deadline. If nothing ships, operators keep asking which build runs. Harm is low, to operators.

## kill-assumption

Fails if two or more operator asks about the running build arrive inside the release window, the one release that ships the field (Q3, B).

Evidence status of the main claim (an operator reads the running version from the health answer on the first try): **assumed**. The brief states the goal and the problem; no observation is attached to either.

Checkable fact before the prd gate: whether the running service can read the release tag the build was made from, in every environment. Nobody has checked it. If it is false for an environment, the shape cannot meet the "every environment" line there. Owner: Platform engineer, by the prd gate (`parked` in the manifest). If the answer is no, the outline reopens Q1 with that shape withdrawn.

Second fact to park: where operator asks about the running build are logged, so the kill count has a source. Owner: Platform engineer, by the prd gate.

## adjacent

None. No live PRD states a line about the health answer:

- `docs/prd/INIT-MANDATE-001.md` covers a name field and a count; no line touches the health answer.
- `docs/prd/INIT-MANDATE-009.md` adds notes to the same service and states "Adjacent changes: none"; its constraints and non-goals do not change the health check.

## success-measure

- **Actor:** an operator of `mandate-sandbox-svc`.
- **Counted:** operators who read the running version from the health answer on the first try.
- **Threshold:** in every environment (the brief's line).
- **Window:** one release (brief).
- **Where the count lands:** `pm-notes`, counted by the walk facilitator (Q3, B). No new data flow in the service.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | The job is stated without the brief's solution words. The health-answer field is named as one way to do it (Q1). |
| C2 | settled | No date. The trigger is verification walk 115bc3c4. If nothing ships, operators keep asking which build runs: harm low, to operators. |
| C3 | asked (Q1) | Four shapes for the one job: a field in the health answer, a separate version route, a response header on every reply, no build. The Senior Product Manager chose the health-answer field. |
| C4 | asked (Q2) | The tag is visible to every caller of the health answer, including people who did not enter a sign-in. The Senior Product Manager accepted it. |
| C5 | settled | No live PRD states a line about the health answer (`adjacent` is empty). |
| C6 | asked (Q3) and parked | Kill line is a threshold (Q3). Parked: the tag is readable in every environment; where operator asks are logged (Platform engineer, by the prd gate). The main claim is assumed. |
| C7 | asked (Q3) | Success: an operator reads the tag on the first try, in every environment, within one release; counted by the walk facilitator in `pm-notes`. |

## questions

### Q1 — Which shape shows the running version to an operator? (checks: C3)

**When:** An operator of `mandate-sandbox-svc` asks which build runs. Today the health answer says only that the service is up.

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Add the release tag as one more field in the existing health answer | Operators already call that answer; no new route; no auth change | Anyone who reaches the health answer can read it (Q2) |
| B | A separate version route | The health answer is unchanged | A second address to learn; the brief rules out a new endpoint |
| C | The release tag in a response header on every reply | Every reply carries it | Operators do not read headers on a health check, so the first try misses it |
| D | No build: operators keep asking the team or read the deploy log | No change; no exposure | The job stays undone |

**Recommendation:** A. The operator's first try is the health answer they already call, and it is the smallest change that puts the version there.

**Answer:** A — Add the release tag as one more field in the existing health answer (Senior Product Manager, MAN-986).

### Q2 — Who may read the release tag from the health answer? (checks: C4)

**When:** Q1 chose A, so the health answer carries the release tag. The brief makes no auth change, so anyone who reaches the health answer reads the tag.

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Accept: every caller of the health answer reads the tag | Nothing about who can reach the service changes; every operator gets the version; the tag is a build name, not user data | Build names are visible to anyone who reaches the service |
| B | Reject: the tag is shown only to signed-in callers | No build name reaches a stranger | Adds sign-in to the health answer, an auth change the brief rules out |
| C | Accept in part: show the tag only where the service is not reachable from outside | Keeps the field where the exposure is low | Operators in outward-facing environments see no version, so the every-environment line fails there |

**Recommendation:** A. The tag names a build and holds no user data, and the brief keeps the health answer open; B needs the auth change the brief rules out, and C breaks the every-environment line.

**Answer:** A — Accept: every caller of the health answer reads the tag (Senior Product Manager, MAN-987).

### Q3 — What counts as the kill line, and where does the success count land? (checks: C6, C7)

**When:** The brief's kill line ("operators still ask which build runs after that release") has no number or window, and its success count has no place. Both are needed before the outline can declare thresholds.

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Kill at one operator ask after the release; success counted by the walk facilitator and written in `pm-notes` | One clear line, nothing to tune | One stray question from a new operator ends the feature |
| B | Kill at two operator asks after the release; success counted by the walk facilitator and written in `pm-notes` | One stray question does not end the feature | A real miss is confirmed only after a second ask |
| C | Your own numbers: the kill count, the window, and where the success count lands | The numbers are yours; nothing is set by default here | The outline waits until you give them |

**Recommendation:** B. One ask may come from a new operator who missed the field; two asks in the release window is the first sign the field did not reach operators.

**Answer:** B — Kill at two operator asks after the release; success counted by the walk facilitator and written in `pm-notes`. The release window is the one release that ships the field (Senior Product Manager, MAN-988).

## manifest

```json
{
  "id": "INIT-MANDATE-D31591",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "operator-reads-build", "actor": "operator of mandate-sandbox-svc"}
  ],
  "shapes": [
    {"name": "health-answer-field", "jobs": ["operator-reads-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "separate-version-route", "jobs": ["operator-reads-build"], "verdict": "not-chosen"},
    {"name": "response-header", "jobs": ["operator-reads-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "the release tag in the health answer", "who": "every caller of the health answer, including people who did not enter a sign-in", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "kill", "value": "two or more operator asks about the running build inside the release window, the one release that ships the field", "q": "Q3"},
    {"for": "success", "value": "every environment: an operator reads the running version from the health answer on the first try, counted by the walk facilitator and written in pm-notes, within one release", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the running service can read the release tag the build was made from, in every environment", "who": "Platform engineer", "by": "prd gate", "if_no": "the health-answer-field shape cannot meet the every-environment line where the tag is missing; the outline reopens Q1 with that shape withdrawn"},
    {"check": "C6", "fact": "where operator asks about the running build are logged, so the kill count has a source", "who": "Platform engineer", "by": "prd gate", "if_no": "the kill count is taken only from the walk facilitator's notes in pm-notes, and the Senior Product Manager confirms that before the prd gate"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "asked", "q": "Q2"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q3"},
    "C7": {"verdict": "asked", "q": "Q3"}
  },
  "questions": [
    {
      "id": "Q1",
      "checks": ["C3"],
      "question": "Which shape shows the running version to an operator?",
      "scenario": "An operator of mandate-sandbox-svc asks which build runs; today the health answer says only that the service is up.",
      "options": [
        {"id": "A", "text": "Add the release tag as one more field in the existing health answer", "pros": "operators already call that answer; no new route; no auth change", "cons": "anyone who reaches the health answer can read it (Q2)"},
        {"id": "B", "text": "A separate version route", "pros": "the health answer is unchanged", "cons": "a second address to learn; the brief rules out a new endpoint"},
        {"id": "C", "text": "The release tag in a response header on every reply", "pros": "every reply carries it", "cons": "operators do not read headers on a health check, so the first try misses it"},
        {"id": "D", "text": "No build: operators keep asking the team or read the deploy log", "pros": "no change; no exposure", "cons": "the job stays undone"}
      ],
      "recommendation": "A — the operator's first try is the health answer they already call, and it is the smallest change that puts the version there",
      "answer": "A — Add the release tag as one more field in the existing health answer (Senior Product Manager, MAN-986)"
    },
    {
      "id": "Q2",
      "checks": ["C4"],
      "question": "Who may read the release tag from the health answer?",
      "scenario": "Q1 chose A, so the health answer carries the release tag; the brief makes no auth change, so anyone who reaches the health answer reads the tag.",
      "options": [
        {"id": "A", "text": "Accept: every caller of the health answer reads the tag", "pros": "nothing about who can reach the service changes; every operator gets the version; the tag is a build name, not user data", "cons": "build names are visible to anyone who reaches the service"},
        {"id": "B", "text": "Reject: the tag is shown only to signed-in callers", "pros": "no build name reaches a stranger", "cons": "adds sign-in to the health answer, an auth change the brief rules out"},
        {"id": "C", "text": "Accept in part: show the tag only where the service is not reachable from outside", "pros": "keeps the field where the exposure is low", "cons": "operators in outward-facing environments see no version, so the every-environment line fails there"}
      ],
      "recommendation": "A — the tag names a build and holds no user data, and the brief keeps the health answer open; B needs the auth change the brief rules out, and C breaks the every-environment line",
      "answer": "A — Accept: every caller of the health answer reads the tag (Senior Product Manager, MAN-987)"
    },
    {
      "id": "Q3",
      "checks": ["C6", "C7"],
      "question": "What counts as the kill line, and where does the success count land?",
      "scenario": "The brief's kill line (operators still ask which build runs after that release) has no number or window, and its success count has no place.",
      "options": [
        {"id": "A", "text": "Kill at one operator ask after the release; success counted by the walk facilitator and written in pm-notes", "pros": "one clear line, nothing to tune", "cons": "one stray question from a new operator ends the feature"},
        {"id": "B", "text": "Kill at two operator asks after the release; success counted by the walk facilitator and written in pm-notes", "pros": "one stray question does not end the feature", "cons": "a real miss is confirmed only after a second ask"},
        {"id": "C", "text": "Your own numbers: the kill count, the window, and where the success count lands", "pros": "the numbers are yours; nothing is set by default here", "cons": "the outline waits until you give them"}
      ],
      "recommendation": "B — one ask may come from a new operator who missed the field; two asks in the release window is the first sign the field did not reach operators",
      "answer": "B — Kill at two operator asks after the release; success counted by the walk facilitator and written in pm-notes. The release window is the one release that ships the field (Senior Product Manager, MAN-988)"
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
