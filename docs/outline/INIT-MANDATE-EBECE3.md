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

# INIT-MANDATE-EBECE3 — Show the running version in the health answer

## problem

Operators of `mandate-sandbox-svc` cannot tell which build is running. The health answer says only that the service is up (brief, MAN-1313).

## job

An operator reads which build of the sandbox service is running. Shapes considered:

- Show the release tag the service was built from as one more field of the existing health answer (chosen, Q1 A, MAN-1316).
- A separate version endpoint (not chosen: a second address to learn, reading the same tag as the health answer).
- No build: operators look the tag up in the release record outside the service (not chosen: operators leave the service, and the first-try read in the brief fails).

## users

The sandbox operator, who reads the running release tag, and every other caller of the health answer, who receives it (see actors).

## actors

- Sandbox operator: reads the running release tag from the health answer.
- Every other caller of the health answer: receives the same tag without having asked for it. The brief does not name them. Q2 answered A (MAN-1317): every caller of the health answer receives the tag, and the field carries only the tag.
- The tag is kept nowhere and leaves the service only in the reply to each health request, so it is not data sent beyond the request. The exposure to other callers is decided by Q2.

## outcome

The health answer carries one more field: the release tag the service was built from. No new endpoint, no data change, no auth change (brief, MAN-1313).

## out-of-scope

- A new endpoint or route for the version.
- Any data change or auth change.
- Any other change to the health answer.
- Hiding the tag from callers who are not operators (Q2 option B, which needs an auth change the brief rules out; not chosen).

## non-goals

- A separate version endpoint (shape not chosen, Q1).
- Restricting the tag to operators (Q2 not chosen).
- Changing the notes feature in INIT-MANDATE-009: nothing in its lines is touched.

## success-measure

- Actor: the sandbox operator.
- Counted: each operator who tries reads the running release tag from the health answer on the first try, in every environment.
- Threshold: every operator who tries succeeds (Q3 A, MAN-1318).
- Window: within one release.
- Where the count lands: counted by hand and written in the walk-through notes (`pm-notes`). No new data flow in the service.

## why-now

No trigger: the brief gives no date and no event. If nothing ships, the harm is low and falls on operators, who keep asking which build runs.

## kill-assumption

Fails if an operator still asks which build runs in the release after this one (Q3 A, MAN-1318: any operator ask in that release kills it).

The brief's main claim, that an operator reads the tag from the health answer on the first try, is **assumed**: nobody has observed it.

Checkable fact before the prd gate: whether the running build carries the release tag it was built from. The brief assumes it does. Mandate-sandbox-devs (the team in `config/service-catalog-drivestream-lab.yaml`) confirms by the prd gate. If the answer is no, the health answer cannot show the tag, and the shape falls back to no-build.

## adjacent

None. Checked INIT-MANDATE-001 and INIT-MANDATE-009 (the live PRDs in `docs/prd/`). Neither has a line this initiative changes. INIT-MANDATE-009's "Today `mandate-sandbox-svc` has a health check" line stands: this adds one field to that health check and reverses nothing.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | One job (read the running build), stated without the brief's solution words; the health-answer field is one way to do it |
| C2 | settled | No trigger in the brief; harm if nothing ships is low, to operators |
| C3 | asked (Q1) | Three shapes: health field (chosen), version endpoint, no-build; Q1 answered A (MAN-1316) |
| C4 | asked (Q2) | Every caller of the health answer receives the tag; Q2 answered A (MAN-1317) |
| C5 | settled | No live PRD line touched (INIT-MANDATE-001, INIT-MANDATE-009 checked) |
| C6 | asked (Q3) | Kill threshold set by Q3 A (MAN-1318); the brief's claim is assumed; the build-carries-tag fact is parked to the prd gate |
| C7 | asked (Q3) | Success count, threshold, window and place of the count set by Q3 A (MAN-1318) |

## questions

### Q1 — Which shape shows the running version? (checks: C3)

Question: which shape should show an operator which build of `mandate-sandbox-svc` is running?

Options:

- **A** — the release tag as one more field of the existing health answer. Pros: operators read it where they already look; no new endpoint, no auth change. Cons: every caller of the health answer also sees the tag.
- **B** — a separate version endpoint. Pros: the health answer stays as it is. Cons: a second address to learn; reads the same tag, so no more correct than A.
- **C** — no build: operators look the tag up in the release record outside the service. Pros: nothing built or exposed by the service. Cons: operators leave the service; the first-try read fails.

Recommendation: A — it gives the tag on the first try where the health answer is already read; B adds an address to learn, and C sends operators out of the service.

Answer: **A** — the running release tag is shown as one more field of the existing health answer (Senior Product Manager, MAN-1316: the brief asks for "one more field", with no new endpoint and no auth change).

### Q2 — Who may receive the release tag? (checks: C4)

Question: should every caller of the health answer receive the release tag?

Options:

- **A** — every caller of the health answer receives the release tag. Pros: matches the brief; every operator reads it on the first try; no auth change. Cons: anyone who can reach the health answer learns the running release.
- **B** — hide the tag from callers who are not operators. Pros: keeps the release from outsiders. Cons: needs an auth change the brief rules out; the outline would need re-scoping.

Recommendation: A — the tag is a release label with no user data, and the sandbox has no sign-in; B needs the auth change the brief rules out.

Answer: **A** — every caller of the health answer receives the release tag, and the field carries only the tag (Senior Product Manager, MAN-1317; the answer's reasons are in that decision comment).

### Q3 — What counts as success and as kill? (checks: C6, C7)

Question: what threshold should decide success and kill for showing the running version?

Options:

- **A** — success: every operator who tries reads the tag on the first try, in every environment, within one release; kill: any operator still asks which build runs in that release; counted by hand in `pm-notes`. Pros: keeps the brief's words; no new data flow; cheap to count. Cons: one miss fails the success test.
- **B** — success: at least half of the operators who try succeed; kill: two or more such asks in that release; counted by hand in `pm-notes`. Pros: tolerates one miss. Cons: two numbers the brief does not give.
- **C** — the PM's own numbers: count, threshold, window, kill threshold and where the count lands. Pros: measures what the PM wants. Cons: needs numbers before the outline can be written.

Recommendation: A — it keeps the brief's own words and needs no new data flow; B adds numbers the brief does not give; C asks for numbers before any evidence exists.

Answer: **A** — success is every operator who tries reading the running release tag from the health answer on the first try, in every environment, within one release, counted by hand in `pm-notes`; kill is any operator still asking which build runs in that release (Senior Product Manager, MAN-1318).

## manifest

```json
{
  "id": "INIT-MANDATE-EBECE3",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/write-outline/SKILL.md",
    "prayog-skills/skills/write-outline/references/challenge.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/manifest-core.md"
  ],
  "jobs": [
    {"name": "read-running-build", "actor": "sandbox operator"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["read-running-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "version-endpoint", "jobs": ["read-running-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "the release tag the service was built from", "who": "every caller of the health answer, who did not enter the tag", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "every operator who tries reads the tag on the first try, in every environment, within one release; counted by hand, lands in pm-notes", "q": "Q3"},
    {"for": "kill", "value": "any operator still asks which build runs in the release after this one", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the running build carries the release tag it was built from", "who": "mandate-sandbox-devs", "by": "prd gate", "if_no": "the health answer cannot show the tag; the shape falls back to no-build"}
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
      "question": "Which shape should show an operator which build of mandate-sandbox-svc is running?",
      "scenario": "The health answer says only that the service is up; operators cannot tell which build runs (brief, MAN-1313).",
      "options": [
        {"id": "A", "text": "The release tag as one more field of the existing health answer", "pros": "operators read it where they already look; no new endpoint, no auth change", "cons": "every caller of the health answer also sees the tag"},
        {"id": "B", "text": "A separate version endpoint", "pros": "the health answer stays as it is", "cons": "a second address to learn; reads the same tag, so no more correct than A"},
        {"id": "C", "text": "No build: operators look the tag up in the release record outside the service", "pros": "nothing built or exposed by the service", "cons": "operators leave the service; the first-try read fails"}
      ],
      "recommendation": "A — it gives the tag on the first try where the health answer is already read; B adds an address to learn, C sends operators out of the service",
      "answer": "A — the running release tag as one more field of the existing health answer (Senior Product Manager, MAN-1316)"
    },
    {
      "id": "Q2",
      "checks": ["C4"],
      "question": "Should every caller of the health answer receive the release tag?",
      "scenario": "Shape A puts the tag in the health answer; the brief rules out an auth change; the reach of the health answer is not stated in the catalogue (mandate-sandbox-svc is planned).",
      "options": [
        {"id": "A", "text": "Every caller of the health answer receives the release tag", "pros": "matches the brief; every operator reads it on the first try; no auth change", "cons": "anyone who can reach the health answer learns the running release"},
        {"id": "B", "text": "Hide the tag from callers who are not operators", "pros": "keeps the release from outsiders", "cons": "needs an auth change the brief rules out; the outline would need re-scoping"}
      ],
      "recommendation": "A — the tag is a release label with no user data and the sandbox has no sign-in; B needs the auth change the brief rules out",
      "answer": "A — every caller of the health answer receives the release tag, and the field carries only the tag (Senior Product Manager, MAN-1317)"
    },
    {
      "id": "Q3",
      "checks": ["C6", "C7"],
      "question": "What counts as success and as kill?",
      "scenario": "The brief gives the success test and the kill test but no count, threshold or place for the count to land.",
      "options": [
        {"id": "A", "text": "Success: every operator who tries reads the tag on the first try, in every environment, within one release; kill: any operator still asks which build runs in that release; counted by hand in pm-notes", "pros": "keeps the brief's words; no new data flow; cheap to count", "cons": "one miss fails the success test"},
        {"id": "B", "text": "Success: at least half of the operators who try succeed; kill: two or more such asks in that release; counted by hand in pm-notes", "pros": "tolerates one miss", "cons": "two numbers the brief does not give"},
        {"id": "C", "text": "The PM's own numbers: count, threshold, window, kill threshold and where the count lands", "pros": "measures what the PM wants", "cons": "needs numbers before the outline can be written"}
      ],
      "recommendation": "A — it keeps the brief's own words and needs no new data flow; B adds numbers the brief does not give; C asks for numbers before any evidence exists",
      "answer": "A — success is every operator who tries reading the running release tag on the first try, in every environment, within one release, counted by hand in pm-notes; kill is any operator still asking which build runs in that release (Senior Product Manager, MAN-1318)"
    }
  ],
  "decisions": [
    {"id": "D-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "D-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "D-03", "kind": "data-flow", "source_stage": "outline", "q": "Q2"},
    {"id": "D-04", "kind": "success", "source_stage": "outline", "q": "Q3"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
