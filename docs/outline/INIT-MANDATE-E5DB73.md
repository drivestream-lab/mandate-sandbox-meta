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

# INIT-MANDATE-E5DB73 — Show the running version in the health answer

## problem

Operators of `mandate-sandbox-svc` cannot tell which build is running. The health answer says only that the service is up. Source: the brief, verify walk 2ea8976d.

## job

An operator reads the release tag the running service was built from, without asking anyone. Shapes considered are in the challenge table below.

## users

- Operator of `mandate-sandbox-svc`: reads the running build.
- Anyone who can reach the health answer: sees the same tag. They did not enter this decision (exposure, Q2).

## actors

- Operator: the one who benefits and who reads the health answer. Source: brief.
- Every caller of the health answer, with no sign-in: receives the tag (Q2, answer A).

## outcome

An operator reads the release tag the service was built from, in the health answer, on the first try, in every environment, within one release. Chosen shape: the tag is one more field of the existing health answer (Q1, answer A).

## out-of-scope

- A new endpoint or route for the version.
- Any data change to the service.
- Any change to who may read the health answer.
- Any change to the health answer's existing fields.

## non-goals

Load-bearing exclusions:

- No new endpoint. The brief rules it out, and Q1 chose the health-answer field over a version route.
- No auth change. The brief rules it out, and Q2 kept the health answer visible to every caller.
- No data change. The brief rules it out.
- The build is not read from the deploy record (Q1, shape C not chosen): a record can name a build while a different one runs.

## success-measure

- Actor: an operator.
- Counted: operator build checks in the release where the operator reads the release tag from the health answer without asking.
- Threshold: at least 9 of 10 such checks, spread across environments (Q3, answer B).
- Window: the release window (one release).
- Where the count lands: release notes, counted by hand. No new data flow.

## why-now

The brief gives no date or deadline. The trigger is verify walk 2ea8976d, which found that operators cannot tell which build runs. If nothing ships, operators keep asking which build runs. Harm: low, to operators' time. The brief names no other harm.

## kill-assumption

Fails if operators still ask which build runs after the release: 3 or more questions to the operations channel about the running build in the release window (Q3, answer B).

Evidence status of the main claim: assumed. The brief assumes that a version field in the health answer answers the question. Nobody has observed that.

Checkable fact nobody has checked yet: whether the running service can read its own release tag in every environment. The shape dies in an environment where it cannot. This is parked: `mandate-sandbox-devs` confirms it by the prd gate. If the answer is no, the shape cannot give the tag in that environment, and the owner decides again on the shape (Q1).

## adjacent

None. Read `docs/prd/INIT-MANDATE-001.md` (FX web name history) and `docs/prd/INIT-MANDATE-009.md` (sandbox notes). Neither has a line this shape touches. The 009 intent mentions the service's existing health check; its constraints (in memory only, no sign-in, no new external service) stand.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | The job is stated as an operator reading the build, without the brief's solution words. The health-answer field is named as one way (Q1). |
| C2 Why now | settled | Trigger: verify walk 2ea8976d. No date. Harm low, to operators. |
| C3 Solution vs job fork | asked (Q1) | Three shapes: health-answer field (chosen, A), separate version route (not chosen: brief rules out a new endpoint, and a second address to keep in step), no build via deploy record (not chosen: a record can disagree with what runs). |
| C4 Actors can act | asked (Q2) | Operator reads the tag. Any caller who can reach the health answer also receives it (no sign-in). Q2 answer A. |
| C5 Non-goals and adjacent PRDs | settled | Read INIT-MANDATE-001 and INIT-MANDATE-009. No line touched. |
| C6 Kill assumption | asked (Q3); fact parked | Kill threshold: 3 or more operations-channel questions in the release window (Q3). Main claim assumed. Runtime-tag fact parked for `mandate-sandbox-devs` by the prd gate. |
| C7 Success is measurable | asked (Q3) | Operator reads the tag without asking; at least 9 of 10 checks; release window; counted by hand into release notes (Q3). |

## questions

### Q1 — Which shape gives operators the running build? (checks: C3)

Options:

- **A** — Add the release tag the service was built from as one field of the existing health answer. Pros: operators already read that answer; no new endpoint, no data change, no auth change. Cons: anyone who reads the health answer also reads the tag (Q2).
- **B** — A separate version route beside the health answer. Pros: the health answer stays exactly as it is. Cons: a second address to learn and keep in step; the brief rules out a new endpoint.
- **C** — No build: operators read the tag from the deploy record. Pros: nothing to build. Cons: the deploy record can name a build while a different one still runs.

Recommendation: A. Operators already read the health answer, so one field answers their question where they look. C reads a record that can disagree with the running build.

**Answer:** A — add the release tag as one field of the existing health answer, with no new endpoint, no data change and no auth change. Senior Product Manager, MAN-1092.

### Q2 — Who may see the release tag in the health answer? (checks: C4)

Options:

- **A** — Every caller who reaches the health answer sees the tag, as the answer is visible today. Pros: meets the brief; no auth change; operators read it on the first try. Cons: a caller learns which release runs, which may help someone target a known flaw.
- **B** — Only signed-in callers see the tag. Pros: hides the build from anonymous callers. Cons: an auth change the brief rules out; operators need credentials, which works against the first-try job.

Recommendation: A. The tag names a release, not a secret, and this is a sandbox service. B adds the auth change the brief rules out.

**Answer:** A — every caller who reaches the health answer sees the tag; no sign-in is added. Senior Product Manager, MAN-1093.

### Q3 — What counts as success, and when is it killed? (checks: C6, C7)

Options:

- **A** — Keep the brief's wording, with no counts. Pros: the brief's own words; no number invented. Cons: not countable as written, so the walk-through cannot score it and the kill line may never fire.
- **B** — Name counts now. Pros: countable by hand; the kill line can fire. Cons: the numbers are a proposal, not the brief's; the owner must confirm or change them.

Recommendation: B. A threshold that cannot be counted can never fail, so the kill line would never fire.

**Answer:** B — success is at least 9 of 10 operator build checks in the release reading the tag from the health answer without asking, spread across environments, in the release window; kill is 3 or more operations-channel questions about the running build in the same window. Counted by hand; the count lands in the release notes. Senior Product Manager, MAN-1094.

## manifest

```json
{
  "id": "INIT-MANDATE-E5DB73",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "operator-reads-build", "actor": "operator"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["operator-reads-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "version-route", "jobs": ["operator-reads-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "release tag of the running build, in the health answer", "who": "every caller who reaches the health answer, with no sign-in", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "at least 9 of 10 operator build checks in the release read the tag from the health answer without asking, spread across environments; window: the release window; lands in: release notes", "q": "Q3"},
    {"for": "kill", "value": "3 or more operations-channel questions about the running build in the release window", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the running service can read its own release tag at run time in every environment", "who": "mandate-sandbox-devs (team owning mandate-sandbox-svc)", "by": "prd gate", "if_no": "the shape cannot give the tag in that environment; the owner decides the shape again (Q1)"}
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
      "question": "Which shape gives operators the running build?",
      "scenario": "Operators cannot tell which build runs; the brief names one way; the shape decides what the PRD commits to.",
      "options": [
        {"id": "A", "text": "Add the release tag as one field of the existing health answer", "pros": "operators already read it; no new endpoint, data change or auth change", "cons": "anyone reading the health answer also reads the tag (Q2)"},
        {"id": "B", "text": "A separate version route beside the health answer", "pros": "health answer unchanged", "cons": "a second address; the brief rules out a new endpoint"},
        {"id": "C", "text": "No build: read the tag from the deploy record", "pros": "nothing to build", "cons": "the record can name a build while a different one runs"}
      ],
      "recommendation": "A — operators already read the health answer, so one field answers their question where they look; C reads a record that can disagree with the running build",
      "answer": "A — add the release tag as one field of the existing health answer, with no new endpoint, no data change and no auth change (Senior Product Manager, MAN-1092)"
    },
    {
      "id": "Q2",
      "checks": ["C4"],
      "question": "Who may see the release tag in the health answer?",
      "scenario": "The health answer has no sign-in today and the brief rules out an auth change; anyone who can reach the service would see which release runs.",
      "options": [
        {"id": "A", "text": "Every caller who reaches the health answer sees the tag", "pros": "meets the brief; no auth change; first-try read works", "cons": "a caller learns which release runs"},
        {"id": "B", "text": "Only signed-in callers see the tag", "pros": "hides the build from anonymous callers", "cons": "an auth change the brief rules out; needs credentials"}
      ],
      "recommendation": "A — the tag names a release, not a secret, and this is a sandbox service; B adds the auth change the brief rules out",
      "answer": "A — every caller who reaches the health answer sees the tag; no sign-in is added (Senior Product Manager, MAN-1093)"
    },
    {
      "id": "Q3",
      "checks": ["C6", "C7"],
      "question": "What counts as success, and when is it killed?",
      "scenario": "The brief's wording (first try, every environment, operators still asking) cannot be counted as written.",
      "options": [
        {"id": "A", "text": "Keep the brief's wording, no counts", "pros": "the brief's own words", "cons": "not countable; the kill line may never fire"},
        {"id": "B", "text": "Name counts: success is at least 9 of 10 operator build checks reading the tag without asking; kill is 3 or more operations-channel questions about the running build in the release window", "pros": "countable by hand; the kill line can fire", "cons": "a proposal, not the brief's; the owner must confirm"}
      ],
      "recommendation": "B — a threshold that cannot be counted can never fail",
      "answer": "B — success: at least 9 of 10 operator build checks in the release read the tag from the health answer without asking, spread across environments, in the release window; kill: 3 or more operations-channel questions about the running build in the same window; counted by hand into the release notes (Senior Product Manager, MAN-1094)"
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
