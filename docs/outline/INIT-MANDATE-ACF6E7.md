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

# INIT-MANDATE-ACF6E7

## problem

Operators who call the sandbox service's health check cannot tell which service answered from the health answer itself. The brief (MAN-1334) states that the health answer does not carry the service's name today. The name is `mandate-sandbox-svc`, as recorded in `config/service-catalog-drivestream-lab.yaml`.

## users

- **Operator**: the person who calls the health route and must name the service that answered. The brief does not define "operator". Assumption: an operator is a person who calls the health route to check the service. No sign-in exists, so nothing tells operators apart from other callers (see Q4).

## job

Identify which service answered a health check on the first read of the health answer.

C1: the brief's solution words ("one more field", "carry the name") are not used in the job. The field is one way to do the job; the shapes are in the challenge table below (C3).

## actors

- **Operator**: reads the health answer and must name the service on the first read.
- **Every caller of the health route**: under the chosen shape, every caller sees the name, including callers who did not enter it (Q2).
- **Parsers of the health answer**: clients that read its body strictly may be affected by a new body field (Q1 condition; parked under C6).
- **Walk-through facilitator**: takes the success count by hand and writes it in the walk-through notes (Q4).

## outcome

When this ships, an operator who calls the health route reads the service name in the health answer on the first read. Nothing else changes: no new endpoint, no data change, no auth change (brief MAN-1334).

## out-of-scope

- A new endpoint or route.
- Any data change: the name is already recorded in the service catalogue; this outline adds no storage.
- Any auth or sign-in change.
- The header-only shape (Q1, option B), not chosen.
- The request-flag variant that sends the name only on request (Q2, option B), not chosen.
- A survey tool or a service counter to take the success count (Q4, options B and C), not chosen.

## non-goals

The load-bearing exclusions, each settled by an answer above:

- No new endpoint, no data change, no auth change (brief).
- The name is not hidden from any caller: every caller of the health route sees it (Q2, option A).
- The success count adds no data flow: a facilitator hand count, recorded in the walk-through notes (Q4, option A).

No live PRD line is excluded or changed (see `adjacent`).

## why-now

No trigger. The brief gives no date and no event that forces the work. Harm if nothing ships: low, to operators, who keep looking the name up elsewhere (C2).

## success-measure

- **Actor**: operators.
- **Outcome for the actor**: an operator identifies the answering service on the first read of the health answer.
- **Counted**: operator reads of the health answer in the window, and how many of them name the service on the first read.
- **Threshold**: at least 80% of counted operator reads name the service on the first read (Q3, option A, as answered).
- **Window**: within 30 days of release.
- **Where the count lands**: the facilitator's hand count, written in the walk-through notes (`pm-notes`), taken at a walk-through inside the window (Q4, option A). No new data flow.
- If too few reads are counted, the result is "not measured", not a kill (Q3 condition).

## kill-assumption

**Fails if** below 50% of counted operator reads name the service on the first read, at 30 days after release. The field is reverted (Q3, option A, as answered). A kill counts operator reads only. Too few reads means "not measured", not a kill.

- **Evidence status of the brief's main claim** (operators read the name first): `assumed`. No one has observed operators reading the health answer for the name.
- **Checkable fact before the prd gate**: whether strict parsers of the health answer accept an added `service` field. If they do not, the shape dies. This is not left to ground-prd: it is parked under C6 with an owner and a due stage (see `parked` in the manifest).

## adjacent

None. I read `docs/prd/INIT-MANDATE-001.md` and `docs/prd/INIT-MANDATE-009.md`. Neither has a line that constrains the health answer's body, route or auth. INIT-MANDATE-009 describes the existing health check ("Today `mandate-sandbox-svc` has a health check") as current state; this initiative leaves that line true. No live PRD line is touched.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | Job stated without the brief's solution words; the field is one shape (C3). |
| C2 | settled | No trigger. Harm if nothing ships: low, to operators. |
| C3 | asked (Q1) | Three shapes: service field in the health body (A, chosen); header only (B); no build (C). B fails the job because operators reading the body do not see the name first. C leaves the job undone. |
| C4 | asked (Q2) | Every caller of the health route sees the name (exposure). Operators, the walk-through facilitator and body parsers are the actors this brief leaves out; parsers are parked under C6. |
| C5 | settled | No live PRD line is touched (`adjacent`). |
| C6 | asked (Q3) + parked | Kill: below 50% of counted operator reads at 30 days, revert the field (Q3). Kill fact checked before the gate: parser acceptance of the new field (parked). |
| C7 | asked (Q3, Q4) | Threshold and window: 80% within 30 days (Q3). Count: facilitator hand count in `pm-notes`, no new data flow (Q4). |

## questions

### Q1 of 4 — Which shape gets the service name to operators? (checks: C3)

Which shape does the job of identifying the answering service on the first read?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Add a `service` field with the name `mandate-sandbox-svc` to the existing health answer body | One field on the route operators already call; the name is on the first read of the body | Changes the body; any strict parser of the health answer must accept the new field |
| **B** | Put the name in a response header only, body unchanged | Parsers see no change to the body | Operators reading the body do not see the name on the first read; they must look at headers |
| **C** | No build: operators keep identifying the service from the hostname or the service catalogue | Nothing changes; no risk to parsers | The job stays undone: operators still look the name up |

- **Scenario**: an operator calls the health check and must identify which service answered on the first read. The brief names one way; two other ways exist for the same job.
- **Recommendation**: A. The job is read on the first look at the body; B puts the name where operators do not look first, and C leaves the job undone. The field risk is covered by the parked consumer check.
- **Answer**: A, as answered by the Senior Product Manager (MAN-1339, decision comment dc9b51a3): add a `service` field with the name `mandate-sandbox-svc` to the existing health answer body. Condition: the outline carries a consumer check so that strict parsers are confirmed to accept the field before release.

### Q2 of 4 — Who may see the service name in the health answer? (checks: C4)

Accept that every caller of the health route sees the name, or send the name only on request?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Every caller of the health route sees the name, as the brief asks | Operators read it on the first try, from any caller; no new input or route | Anyone who can reach the health route learns which service runs behind it |
| **B** | The name is sent only when the caller asks for it (a request flag on the health route) | Callers who do not ask see no change; no new exposure by default | Adds an input to the route; operators must know to ask, which weakens the first-try read the brief wants |

- **Scenario**: the brief adds no sign-in and no auth change, so anyone who can reach the health route reads the name on the first call. The name is already in the service catalogue; no data is stored or sent beyond the health answer.
- **Recommendation**: A. The brief fixes "no auth change" and asks for the name on the first read; the name is a public catalogue name, not data. B keeps the first-try read only for operators who already know the flag.
- **Answer**: A, as answered by the Senior Product Manager (MAN-1340): every caller of the health route sees the name.

### Q3 of 4 — What counts as success, and what kills this shape? (checks: C6, C7)

Which numbers does the outline carry for success and for the kill?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Success: at least 80% of operator reads name the service on the first read, within 30 days of release. Kill: below 50% at 30 days, revert the field. | Short window; a kill is checkable before the field is relied on | 30 days may be too short for the field to be used at all; the 80% and 50% lines are a proposal |
| **B** | Success: at least 80% within 90 days of release. Kill: below 50% at 90 days, revert the field. | More operators have used the field before the count is read; fewer false kills | Slow signal; a field that fails sits for a quarter |
| **C** | Your own numbers, in your words (count, threshold, window). | The number is yours, not a proposal | Takes the decision away from the default; the PM must write it now |

- **Scenario**: the brief's success is "operators read it on the first try", with no number. A kill threshold left to ground-prd would sign the PRD on a guess. Counting first reads needs a way to take the count (see Q4).
- **Recommendation**: A. The brief wants the name on the first try, so a 30-day window is long enough to see whether operators read it and short enough to revert the field before it becomes load-bearing.
- **Answer**: A, as answered by the Senior Product Manager (MAN-1342, decision comment ae37f8a5): success is at least 80% of operator reads naming the service on the first read within 30 days of release; kill is below 50% at 30 days, revert the field. Condition: a kill counts operator reads only, and too few reads means "not measured", not a kill.

### Q4 of 4 — How is the operator first-read count taken? (checks: C7)

Which method takes the count that Q3 needs?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Facilitator hand count: in the 30-day window, operators are asked at a walk-through whether they read the service name first; the facilitator writes the count in the walk-through notes (`pm-notes`). | No new data flow; the service keeps no data; matches the walk-through notes already in use | Counts only operators at the walk-through, so it is a sample, not every read; relies on the operator's recall |
| **B** | Operator survey: a short form sent to operators after they use the health route; answers kept by a third-party survey tool. | Covers every operator who answers, not only walk-through attendees | New data flow to a third party; answers are personal data; few operators may answer |
| **C** | Service counter: the service logs every health-route call for 30 days. | Full count with no operator input | Counts every caller, not operators, so it cannot test the first-read rule; new data flow to the log |

- **Scenario**: the success count needs a method outside the service or a new data flow. Without a sign-in, the service cannot tell an operator from any other caller. Choosing the method decides what data is kept or sent beyond the request, which is the owner's call (data-flow).
- **Recommendation**: A. It is the only option that isolates operators without a sign-in and adds no data flow. C cannot test the rule, and B adds personal data for a small sample. The cost is that the count is a sample; if no walk-through falls in the window, the result is "not measured", as Q3 says.
- **Answer**: A, as answered by the Senior Product Manager (MAN-1343, data-flow decision): facilitator hand count at a walk-through within 30 days of release, written in the walk-through notes (`pm-notes`). The service keeps no data for it.

## parked

- **C6, consumer check (Q1 condition)**: whether strict parsers of the health answer accept an added `service` field. The product manager cannot answer this; it needs a check against the consumers. Confirmed by `mandate-sandbox-devs` (the service's team in the catalogue) before the prd gate, and before release as the Q1 answer requires. If the answer is no, the `service` field is not released and the product manager reopens Q1 (shape).

## manifest

```json
{
  "id": "INIT-MANDATE-ACF6E7",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "identify-answering-service-on-first-read", "actor": "operator"}
  ],
  "shapes": [
    {"name": "service-field-in-health-body", "jobs": ["identify-answering-service-on-first-read"], "verdict": "chosen", "q": "Q1"},
    {"name": "service-header-only", "jobs": ["identify-answering-service-on-first-read"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "the service name mandate-sandbox-svc in every health answer", "who": "every caller of the health route, including callers who did not enter it", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "at least 80% of counted operator reads name the service on the first read, within 30 days of release; counted by facilitator hand count in pm-notes", "q": "Q3"},
    {"for": "kill", "value": "below 50% of counted operator reads at 30 days after release; revert the field; too few reads is not measured", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "whether strict parsers of the health answer accept an added service field", "who": "mandate-sandbox-devs (consumer check)", "by": "prd gate, and before release", "if_no": "the service field is not released; the product manager reopens Q1"}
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
      "question": "Which shape gets the service name to operators?",
      "scenario": "An operator calls the health check and must identify which service answered on the first read; the brief names one way, and two other ways exist for the same job.",
      "options": [
        {"id": "A", "text": "Add a service field with the name mandate-sandbox-svc to the existing health answer body", "pros": "One field on the route operators already call; the name is on the first read of the body", "cons": "Changes the body; any strict parser of the health answer must accept the new field"},
        {"id": "B", "text": "Put the name in a response header only, body unchanged", "pros": "Parsers see no change to the body", "cons": "Operators reading the body do not see the name on the first read; they must look at headers"},
        {"id": "C", "text": "No build: operators keep identifying the service from the hostname or the service catalogue", "pros": "Nothing changes; no risk to parsers", "cons": "The job stays undone: operators still look the name up"}
      ],
      "recommendation": "A: the job is read on the first look at the body; B puts the name where operators do not look first, and C leaves the job undone.",
      "answer": "A: add a service field with the name mandate-sandbox-svc to the existing health answer body, with the condition that the outline carries a consumer check so strict parsers are confirmed to accept the field before release (MAN-1339, decision comment dc9b51a3, Senior Product Manager)."
    },
    {
      "id": "Q2",
      "checks": ["C4"],
      "question": "Who may see the service name in the health answer?",
      "scenario": "The brief adds no sign-in and no auth change, so anyone who can reach the health route reads the name on the first call; the name is already in the service catalogue and no data is stored or sent beyond the health answer.",
      "options": [
        {"id": "A", "text": "Every caller of the health route sees the name, as the brief asks", "pros": "Operators read it on the first try, from any caller; no new input or route", "cons": "Anyone who can reach the health route learns which service runs behind it"},
        {"id": "B", "text": "The name is sent only when the caller asks for it, by a request flag on the health route", "pros": "Callers who do not ask see no change; no new exposure by default", "cons": "Adds an input to the route; operators must know to ask, which weakens the first-try read the brief wants"}
      ],
      "recommendation": "A: the brief fixes no auth change and asks for the name on the first read; the name is a public catalogue name, not data.",
      "answer": "A: every caller of the health route sees the name (MAN-1340, decision on exposure, Senior Product Manager)."
    },
    {
      "id": "Q3",
      "checks": ["C6", "C7"],
      "question": "What counts as success, and what kills this shape?",
      "scenario": "The brief's success is operators reading the name on the first try, with no number; a kill threshold left to ground-prd would sign the PRD on a guess.",
      "options": [
        {"id": "A", "text": "Success: at least 80% of operator reads name the service on the first read, within 30 days of release. Kill: below 50% at 30 days, revert the field.", "pros": "Short window; a kill is checkable before the field is relied on", "cons": "30 days may be too short for the field to be used at all; the 80% and 50% lines are a proposal"},
        {"id": "B", "text": "Success: at least 80% within 90 days of release. Kill: below 50% at 90 days, revert the field.", "pros": "More operators have used the field before the count is read; fewer false kills", "cons": "Slow signal; a field that fails sits for a quarter"},
        {"id": "C", "text": "The product owner's own numbers, in their words (count, threshold, window)", "pros": "The number is the owner's, not a proposal", "cons": "Takes the decision away from the default; the owner must write it now"}
      ],
      "recommendation": "A: the brief wants the name on the first try, so a 30-day window sees whether operators read it and is short enough to revert the field before it becomes load-bearing.",
      "answer": "A: success is at least 80% of operator reads naming the service on the first read within 30 days of release; kill is below 50% at 30 days, revert the field. Condition: a kill counts operator reads only, and too few reads means not measured, not a kill (MAN-1342, decision comment ae37f8a5, Senior Product Manager)."
    },
    {
      "id": "Q4",
      "checks": ["C7"],
      "question": "How is the operator first-read count taken?",
      "scenario": "The success count needs a method outside the service or a new data flow, since without a sign-in the service cannot tell an operator from any other caller; the choice decides what data is kept or sent beyond the request.",
      "options": [
        {"id": "A", "text": "Facilitator hand count: in the 30-day window, operators are asked at a walk-through whether they read the service name first; the facilitator writes the count in the walk-through notes (pm-notes)", "pros": "No new data flow; the service keeps no data; matches the walk-through notes already in use", "cons": "Counts only operators at the walk-through, so it is a sample, not every read; relies on the operator's recall"},
        {"id": "B", "text": "Operator survey: a short form sent to operators after they use the health route, answers kept by a third-party survey tool", "pros": "Covers every operator who answers, not only walk-through attendees", "cons": "New data flow to a third party; answers are personal data; few operators may answer"},
        {"id": "C", "text": "Service counter: the service logs every health-route call for 30 days", "pros": "Full count with no operator input", "cons": "Counts every caller, not operators, so it cannot test the first-read rule; new data flow to the log"}
      ],
      "recommendation": "A: the only option that isolates operators without a sign-in and adds no data flow; if no walk-through falls in the window, the result is not measured, as Q3 says.",
      "answer": "A: facilitator hand count at a walk-through within 30 days of release, written in the walk-through notes (pm-notes); the service keeps no data for it (MAN-1343, data-flow decision, Senior Product Manager)."
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
