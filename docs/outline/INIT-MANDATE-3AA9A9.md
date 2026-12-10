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

# INIT-MANDATE-3AA9A9 — Show the running version in the health answer

## problem

Operators of the sandbox service cannot tell which build is running. The health answer says only that the service is up, so an operator has to ask the team which release is live (brief, MAN-1157; verify walk 128adb20).

## job

An operator of the sandbox service tells which build (the release tag the service was built from) is running, on the first try, in every environment.

Shapes considered (C3, Q1):

- Add the release tag as one more field to the existing health answer. Chosen (Q1, A). The operator already calls that answer, so the job is one read.
- A separate endpoint returns the running version. Not chosen: the operator must learn a second address, which costs the first try. The brief also rules out a new endpoint.
- No build: the version stays with the team, who answer when asked. Not chosen: it leaves the problem standing and does not meet the success measure.

## users

- Operator of the sandbox service: reads the running version.
- Anyone who can reach the health answer today: sees the version too, including people who did not enter it (exposure, Q2). The brief names no sign-in for the health answer and asks for no auth change.
- The service team (`mandate-sandbox-devs`, `config/service-catalog-drivestream-lab.yaml`): sets the release tag the build carries. Not a user of the field, but its build must supply the tag (parked, see manifest).

## actors

Operators read the version. Anyone who can reach the health answer today sees the version without having entered for it (Q2, decided A). The service team supplies the tag at build time. Nothing else in the brief acts on the answer.

## outcome

The health answer carries one more field: the running version, the release tag the service was built from. No new endpoint, no data change, no auth change (brief). An operator reads the version from the health answer on the first try, in every environment, within one release.

## out-of-scope

- A new endpoint (brief).
- A data change (brief).
- An auth change (brief; Q2 decided A, the field stays at the health answer's current audience).
- Any change to what the health answer says beyond the one added field.

## non-goals

- No new endpoint, no data change, no auth change (brief, "No new endpoint, no data change, no auth change").
- No change to the health answer's existing meaning: it still says only that the service is up, plus the added version field.
- Adjacent PRD lines: none changed (see `## adjacent`).

## why-now

Trigger: the verify walk 128adb20 found that operators cannot tell which build runs (brief). If nothing ships, operators keep asking the team which release is live. Harm: low, to operators only; the brief names no incident. This is an observed finding, not a decision.

## kill-assumption

Fails if any operator still asks which build runs after that release (C6, Q3; counted by hand at the release review).

Evidence status of the brief's main claims: "operators cannot tell which build runs" is taken from the brief (assumed: no evidence cited). "An operator reads the version on the first try" is assumed; nobody has observed it.

Checkable fact the shape dies on: the build carries its release tag into the running service. Parked to `mandate-sandbox-devs`, due by the prd gate. If the answer is no, the health field cannot show the tag, the shape is dropped, and the PM chooses again between a version endpoint and no build.

## success-measure

- Actor: an operator of the sandbox service.
- Counted: operators who need the running version and read it from the health answer on the first try, in every environment.
- Threshold: every such operator (Q3, A: the brief's own words, no number invented).
- Window: within one release.
- Where the count lands: counted by hand at the release review and recorded in its notes. No new data flow.

## adjacent

Live PRDs checked (C5):

- `docs/prd/INIT-MANDATE-009.md`, the only live PRD on `mandate-sandbox-svc`. Its line: "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing." This initiative adds one field to the health check and changes no data. Effect: `stands`.
- `docs/prd/INIT-MANDATE-001.md` concerns the `fx-web` and `fx-api` services. No line is touched.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | The job is stated without the brief's solution words; the health answer appears only as one shape (Q1). |
| C2 | settled | Trigger: verify walk 128adb20 found operators cannot tell the build. If nothing ships, operators keep asking; harm low, to operators only. |
| C3 | asked (Q1) | Three shapes: health-answer field (chosen, A), version endpoint and no build (not chosen). |
| C4 | asked (Q2) | The version is shown to anyone who can reach the health answer today (A). The audience is not verified; parked to the service team (see manifest). |
| C5 | settled | `INIT-MANDATE-009` line quoted above stands. `INIT-MANDATE-001` is a different service. |
| C6 | asked (Q3) | Kill: any operator still asks which build runs after that release. Checkable build-tag fact parked to the service team, due by the prd gate. |
| C7 | asked (Q3) | Success counted by hand at the release review; window one release. |

## questions

### Q1 — Which shape does the job (C3)

- Question: which shape carries the running version: the field in the existing health answer, a separate version endpoint, or no build?
- Options:
  - A — The release tag is one more field in the existing health answer. Pros: operators already call that answer, so the first try is one read; no new endpoint, data or auth change. Cons: the version becomes visible to whoever can reach the health answer (Q2).
  - B — A separate endpoint returns the running version. Pros: leaves the health answer unchanged. Cons: a second address to learn, which costs the first try; the brief rules out a new endpoint.
  - C — No build: the team answers when asked. Pros: costs nothing; nothing new shown. Cons: does not meet the success measure.
- Recommendation: A. The job is a single read on the first try, and the health answer is where operators already look.
- Answer: **A — The release tag is one more field in the existing health answer.** The Senior Product Manager's reasons (MAN-1160): the brief names this shape and forbids a new endpoint, data change and auth change; A is the only option inside that scope and keeps the first try to one call.

### Q2 — Who can see the running version (C4)

- Question: once the release tag is a field in the health answer, who may see it: anyone who can reach the health answer today, or only signed-in operators?
- Options:
  - A — Anyone who can reach the health answer today sees the version. Pros: matches the brief's no-auth-change rule; same audience the health answer already has. Cons: someone who did not enter the version learns which build runs.
  - B — Only signed-in operators see the version. Pros: keeps the build identity with operators. Cons: needs an auth change the brief rules out, and adds a sign-in step to the first-try read.
- Recommendation: A. The brief fixes no auth change, and the release tag is a version label, not a credential.
- Answer: **A — Anyone who can reach the health answer today sees the version.** The Senior Product Manager's reasons (MAN-1161): the brief forbids any auth change, and B would need one; the decision is taken at medium confidence because the health answer's audience is unverified, which is parked to the service team.

### Q3 — What counts as success, and what kills the shape (C6, C7)

- Question: keep the brief's own words as the success and kill thresholds, or give your own numbers?
- Options:
  - A — Keep the brief's words: every operator on the first try; any repeat question kills it. Pros: uses the brief's words, so no threshold is invented; no new data flow. Cons: "every" and "any" are strict.
  - B — The PM gives numbers: a share for success, a repeat count for the kill, counted the same way. Pros: tolerates one slip. Cons: needs numbers now.
- Recommendation: A. It keeps the brief's own words, and the hand count needs no new data flow.
- Answer: **A — Keep the brief's words: every operator on the first try; any repeat question kills it.** The Senior Product Manager's reasons (MAN-1162): counted by hand at the release review; medium confidence, because the parent issue had no documents and the answer rests on the brief's wording.

## manifest

```json
{
  "id": "INIT-MANDATE-3AA9A9",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/write-outline/SKILL.md",
    "prayog-skills/skills/write-outline/references/challenge.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/manifest-core.md"
  ],
  "jobs": [
    {"name": "tell-running-build", "actor": "operator of the sandbox service"}
  ],
  "shapes": [
    {"name": "health-answer-field", "jobs": ["tell-running-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "version-endpoint", "jobs": ["tell-running-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing.", "effect": "stands"}
  ],
  "exposures": [
    {"what": "the release tag the service was built from, shown in the health answer", "who": "anyone who can reach the health answer today", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "every operator who needs the version reads it from the health answer on the first try, in every environment, within one release; counted by hand at the release review", "q": "Q3"},
    {"for": "kill", "value": "any operator still asks which build runs after that release; counted by hand at the release review", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the build carries its release tag into the running service", "who": "mandate-sandbox-devs", "by": "prd gate", "if_no": "the health field cannot show the tag; the shape is dropped and the PM chooses between a version endpoint and no build"},
    {"check": "C4", "fact": "who can reach the health answer today, with or without sign-in", "who": "mandate-sandbox-devs", "by": "prd gate", "if_no": "the Q2 exposure answer is reopened and the PM is asked again"}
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
      "question": "Which shape carries the running version: the field in the existing health answer, a separate version endpoint, or no build?",
      "scenario": "An operator wants to know which release the sandbox service runs; the health answer says only that the service is up.",
      "options": [
        {"id": "A", "text": "The release tag is one more field in the existing health answer", "pros": "operators already call that answer; one read; no new endpoint, data or auth change", "cons": "the version is visible to whoever can reach the health answer (Q2)"},
        {"id": "B", "text": "A separate endpoint returns the running version", "pros": "leaves the health answer unchanged", "cons": "a second address costs the first try; the brief rules out a new endpoint"},
        {"id": "C", "text": "No build: the team answers when asked", "pros": "costs nothing", "cons": "does not meet the success measure"}
      ],
      "recommendation": "A — the job is one read on the first try, and the health answer is where operators already look",
      "answer": "A — The release tag is one more field in the existing health answer. (Senior Product Manager, MAN-1160)"
    },
    {
      "id": "Q2",
      "checks": ["C4"],
      "question": "Once the release tag is a field in the health answer, who may see it: anyone who can reach the health answer today, or only signed-in operators?",
      "scenario": "The brief asks for no auth change and names no sign-in for the health answer; the release tag tells an outsider which build runs.",
      "options": [
        {"id": "A", "text": "Anyone who can reach the health answer today sees the version", "pros": "matches the no-auth-change rule; the same audience the health answer already has", "cons": "someone who did not enter the version learns which build runs"},
        {"id": "B", "text": "Only signed-in operators see the version", "pros": "keeps the build identity with operators", "cons": "needs an auth change the brief rules out; adds a sign-in step to the first-try read"}
      ],
      "recommendation": "A — the brief fixes no auth change, and the release tag is a version label, not a credential",
      "answer": "A — Anyone who can reach the health answer today sees the version. (Senior Product Manager, MAN-1161; medium confidence, audience unverified, parked above.)"
    },
    {
      "id": "Q3",
      "checks": ["C6", "C7"],
      "question": "Keep the brief's own words as the success and kill thresholds, or give your own numbers?",
      "scenario": "The brief gives a success test and a kill line with no count, no counter and no place where the count lands.",
      "options": [
        {"id": "A", "text": "Keep the brief's words: every operator on the first try; any repeat question kills it", "pros": "uses the brief's words, so no threshold is invented; no new data flow", "cons": "every and any are strict"},
        {"id": "B", "text": "The PM gives numbers: a share for success, a repeat count for the kill, counted the same way", "pros": "tolerates one slip", "cons": "needs numbers now"}
      ],
      "recommendation": "A — it keeps the brief's own words, and the hand count needs no new data flow",
      "answer": "A — Keep the brief's words: every operator on the first try; any repeat question kills it. (Senior Product Manager, MAN-1162; medium confidence, rests on the brief's wording.)"
    }
  ],
  "decisions": [
    {"id": "D-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "D-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "D-03", "kind": "success", "source_stage": "outline", "q": "Q3"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
