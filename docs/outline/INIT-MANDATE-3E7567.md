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

# INIT-MANDATE-3E7567 — Show the running version in the health answer

Source brief: MAN-1954 (d017bb58). Live PRDs read for the adjacency check: `docs/prd/INIT-MANDATE-001.md`, `docs/prd/INIT-MANDATE-009.md`. Catalogue read: `config/service-catalog-drivestream-lab.yaml`.

## problem

Operators of `mandate-sandbox-svc` cannot tell which build is running. The health answer says only that the service is up, so an operator who checks it still has to find the build somewhere else (brief, "Verify walk d017bb58").

## users

Operators of `mandate-sandbox-svc` who check whether the service is up and need to know which release it runs.

The service catalogue lists `mandate-sandbox-svc` with status `planned`, while the brief describes an operator walk against it as running. This is recorded here as a fact to keep in view, not decided.

## job

Job: an operator of `mandate-sandbox-svc` can tell which build is running, on the first check.

Shapes considered for this job:

| Shape | Verdict | Reason, judged on the job |
|---|---|---|
| The release tag as one more field in the existing health answer | chosen (Q1) | The operator's first check already returns it, so the build is read on the first try. One field; no new place to look. |
| A separate build-version answer on a new route | not chosen | A second place to look makes the first try less likely; it also adds a route to build and secure. |
| The release tag in a header on every response | not chosen | Any call shows the build, but every response changes and the exposure is wider than the job needs. |
| No build: no change in the service; the operator reads the build from the deploy record outside it | not chosen | The operator leaves the service to find the build, so the first-try outcome is not met. |

One job, so this is not a bundle. The brief's solution is the first shape, which is one way to do the job. The brief's limits (no new endpoint, no data change, no auth change) are kept as limits on every shape.

## actors

- **Operator of `mandate-sandbox-svc`**: reads the running release tag from the health answer.
- **Every caller of the health answer, signed in or not**: monitors, testers and outside tools that poll the health answer. The brief does not enter them, and under the chosen shape they see the tag (Q2, accepted). Listed as an exposure in the manifest.
- **Release build**: sets the release tag the service was built from. No change to who can set it is proposed.

## outcome

An operator reads the running release tag from the health answer on the first check, in every environment the service is deployed to, within one release (brief, "Success").

## out-of-scope

- No new endpoint, no data change, no auth change (brief, "Solution").
- The tag is not hidden from callers who are not signed in: the owner accepted that every caller sees it (Q2).
- No build history: the tag names the build the service runs now.

## non-goals

- No new route for the build version (shape rejected, Q1).
- No tag on every response (shape rejected, Q1).
- No sign-in gate on the tag (option B of Q2 rejected by the owner, which the brief's no-auth-change limit also rules out).
- No change to any other part of the service.

## why-now

No trigger. The brief gives no date and no event, so none is claimed. If nothing ships, operators keep asking which build runs. The harm is low and falls on operators' time.

## success-measure

- **Actor:** an operator of `mandate-sandbox-svc`.
- **Counted:** every operator who checks the build in the first release that carries the change reads the running release tag from the health answer on the first try, in each environment the service is deployed to in that release, as listed in that release's notes.
- **Threshold:** every operator who checks. Any miss fails it (Q4, answer A).
- **Window:** the first release that carries the change.
- **Where the count lands:** counted by hand from the release notes. No new data flow in the service.
- **Open fact:** the environment list is not known to the product side. It is parked for the Tech Lead before the prd gate (see the manifest `parked` entries).

## kill-assumption

**Fails if:** two or more operator questions about which build runs arrive in the first release after ship (Q3, answer B).

**Evidence of the brief's main claim:** assumed. The brief states that operators cannot tell which build runs and gives no count of such questions.

**Checkable fact the shape dies on:** the running service can read the release tag of the build it runs, and can return it in the health answer without a data change. Nobody has checked this. It is parked: the Tech Lead confirms it before the prd gate. If the answer is no, shape A cannot be built as the brief describes, and Q1 goes back to the Senior Product Manager.

## adjacent

None. `INIT-MANDATE-001` (returning visitors re-check a past name; its constraints and non-goals cover the name field) and `INIT-MANDATE-009` (sandbox notes; its non-goals and constraints cover notes, sign-in and logs) carry no line this initiative changes. Neither PRD sets a constraint on the health answer.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | The job is stated without the brief's solution words: "an operator can tell which build is running, on the first check." The brief's field is one shape among four. |
| C2 Why now | settled | No trigger in the brief. If nothing ships, the harm is low and falls on operators' time. |
| C3 Solution vs job fork | asked (Q1) | Four shapes for the job, including no build. The Senior Product Manager chose A (MAN-1956). |
| C4 Actors can act | asked (Q2) | Every caller of the health answer, signed in or not, sees the tag. The Senior Product Manager accepted it (MAN-1957). |
| C5 Adjacent PRDs and non-goals | settled | Both live PRDs read; neither has a line this initiative changes. |
| C6 Kill assumption | asked (Q3), with a parked fact | Kill threshold: two or more operator questions in the first release after ship (Q3, answer B, MAN-1958). Parked fact: the running service can read its build's release tag (see manifest). |
| C7 Success is measurable | asked (Q4), with a parked fact | Success: every operator who checks reads the tag on the first try in each environment in that release (Q4, answer A, MAN-1959). Parked fact: the environment list (see manifest). |

## questions

Each question below was put to the Senior Product Manager as a task under MAN-1954 (MAN-1956 to MAN-1959), with the options, recommendation and why. The owner's answer is quoted from the recorded decision on that task.

### Q1 — Which shape gives the operator the running build? (checks: C3)

**Options**

| | Choice | Pros | Cons |
|---|---|---|---|
| A | The release tag as one more field in the existing health answer | The first check already returns it; one field, no new route | The tag then reaches every health caller (see Q2) |
| B | A separate build-version answer on a new route | The health answer stays the same for monitors | A second place to look; a new route to build and secure |
| C | The release tag in a header on every response | Any call shows the build; no route | Every response changes; widest exposure |
| D | No change in the service; operators read the build from the deploy record | No code change; no exposure | The operator leaves the service; the success line is not met |

**Recommendation:** A. It meets the first-try success with one field and no new place to look.

**Answer (Senior Product Manager, MAN-1956):** "Decision: A. The release tag is one more field in the existing health answer." Reasons recorded there: it is the operator's first check; it is one field with no new route; B adds a second place to look and C widens exposure; D sends the operator out of the service.

### Q2 — Who may see the release tag? (checks: C4)

**Options**

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Accept: every caller of the health answer sees the release tag | Matches the brief; no auth work | Anyone who reaches the health answer learns the build |
| B | Show the tag only to signed-in operators | No public disclosure | Adds sign-in to the health answer, which the brief rules out |
| C | Reject: no build in the health answer | No version disclosure | The job moves to another shape; the first-try outcome is lost |

**Recommendation:** A. The brief rules out auth work, and the tag names only the build an operator needs.

**Answer (Senior Product Manager, MAN-1957):** "Decision: A. Every caller of the health answer sees the release tag, signed in or not. No auth change." The tag is a build identifier, not personal data; the owner notes it would move above the line if it ever carried personal data.

### Q3 — What count of operator questions kills the shape? (checks: C6)

**Options**

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Any one operator question about the running build in the first release after ship fails it | Strict; easy to count by hand | One stray question kills a shape that works |
| B | Two or more such questions in that window fail it | One stray question does not | Two is a proposed number, not evidence |
| C | No fixed count; judged at the release review | Flexible | Not measurable |

**Recommendation:** B. The brief's line "still ask" describes a pattern, and two questions show one.

**Answer (Senior Product Manager, MAN-1958):** "Decision: B. The shape fails if two or more operator questions about which build runs arrive in the first release after ship."

### Q4 — What counts as success for the operator? (checks: C7)

**Options**

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Every operator who checks the build in the first release reads it on the first try, in each environment named; counted by hand in the release notes; any miss fails it | Keeps the brief's wording; cheap to count | One miss fails it; the environments must be listed |
| B | At least three in four of the operators who check read it on the first try, in each named environment | Tolerates one slip | The three-in-four number is a proposal, not evidence |
| C | No fixed threshold; judged at the release review | Flexible | Not measurable |

**Recommendation:** A. It keeps the brief's own wording and counts cheaply by hand.

**Answer (Senior Product Manager, MAN-1959):** "Decision: A, with the environments defined as the release's own deployment list." Success as recorded: every operator who checks the build in the first release that carries the change reads the running version from the health answer on the first try, in every environment the service is deployed to in that release, as listed in the release notes; counted by hand; any miss fails it.

## manifest

```json
{
  "id": "INIT-MANDATE-3E7567",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/write-outline/SKILL.md",
    "prayog-skills/skills/write-outline/references/challenge.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "jobs": [
    {"name": "operator-sees-running-build", "actor": "operator of mandate-sandbox-svc"}
  ],
  "shapes": [
    {"name": "health-answer-field", "jobs": ["operator-sees-running-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "separate-build-route", "jobs": ["operator-sees-running-build"], "verdict": "not-chosen"},
    {"name": "tag-header-every-response", "jobs": ["operator-sees-running-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "the release tag in the health answer", "who": "every caller of the health answer, signed in or not, including monitors and outside tools that poll it", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "every operator who checks the build in the first release that carries the change reads the running tag on the first try, in each environment of that release's deployment list; counted by hand from the release notes; any miss fails", "q": "Q4"},
    {"for": "kill", "value": "two or more operator questions about which build runs, in the first release after ship", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the running service can read the release tag of the build it runs and return it in the health answer without a data change", "who": "Tech Lead", "by": "prd gate", "if_no": "shape health-answer-field cannot be built as the brief describes; Q1 goes back to the Senior Product Manager"},
    {"check": "C7", "fact": "the list of environments the service is deployed to in the first release that carries the change", "who": "Tech Lead", "by": "prd gate", "if_no": "success cannot be counted; the PRD is not signed until the list is named"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "asked", "q": "Q2"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q3"},
    "C7": {"verdict": "asked", "q": "Q4"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"], "question": "Which shape gives the operator the running build?",
     "scenario": "An operator checks whether the service is up and cannot tell which release it runs.",
     "options": [
       {"id": "A", "text": "The release tag as one more field in the existing health answer", "pros": "The first check already returns it; one field, no new route", "cons": "The tag reaches every health caller (see Q2)"},
       {"id": "B", "text": "A separate build-version answer on a new route", "pros": "The health answer stays the same for monitors", "cons": "A second place to look; a new route to build and secure"},
       {"id": "C", "text": "The release tag in a header on every response", "pros": "Any call shows the build", "cons": "Every response changes; widest exposure"},
       {"id": "D", "text": "No change in the service; operators read the build from the deploy record", "pros": "No code change; no exposure", "cons": "The operator leaves the service; success line not met"}
     ],
     "recommendation": "A — it meets the first-try success with one field and no new place to look",
     "answer": "A — the release tag is one more field in the existing health answer (Senior Product Manager, MAN-1956)"},
    {"id": "Q2", "checks": ["C4"], "question": "Who may see the release tag?",
     "scenario": "The brief rules out an auth change, so the tag reaches every caller who can reach the health answer, signed in or not.",
     "options": [
       {"id": "A", "text": "Accept: every caller of the health answer sees the release tag", "pros": "Matches the brief; no auth work", "cons": "Anyone who reaches the answer learns the build"},
       {"id": "B", "text": "Show the tag only to signed-in operators", "pros": "No public disclosure", "cons": "Adds sign-in to the health answer, which the brief rules out"},
       {"id": "C", "text": "Reject: no build in the health answer", "pros": "No version disclosure", "cons": "The job moves to another shape; first-try outcome lost"}
     ],
     "recommendation": "A — the brief rules out auth work, and the tag names only the build an operator needs",
     "answer": "A — every caller of the health answer sees the release tag, signed in or not; no auth change (Senior Product Manager, MAN-1957)"},
    {"id": "Q3", "checks": ["C6"], "question": "What count of operator questions kills the shape?",
     "scenario": "The brief's kill line is 'operators still ask which build runs after that release'. No count is given.",
     "options": [
       {"id": "A", "text": "Any one such question in the first release after ship fails it", "pros": "Strict; easy to count by hand", "cons": "One stray question kills a shape that works"},
       {"id": "B", "text": "Two or more such questions in that window fail it", "pros": "One stray question does not", "cons": "Two is a proposed number, not evidence"},
       {"id": "C", "text": "No fixed count; judged at the release review", "pros": "Flexible", "cons": "Not measurable"}
     ],
     "recommendation": "B — the brief's line 'still ask' describes a pattern, and two questions show one",
     "answer": "B — the shape fails if two or more operator questions about which build runs arrive in the first release after ship (Senior Product Manager, MAN-1958)"},
    {"id": "Q4", "checks": ["C7"], "question": "What counts as success for the operator?",
     "scenario": "The success line names no count, threshold or environment.",
     "options": [
       {"id": "A", "text": "Every operator who checks the build in the first release reads it on the first try, in each environment named; counted by hand; any miss fails it", "pros": "Keeps the brief's wording; cheap to count", "cons": "One miss fails it; environments must be listed"},
       {"id": "B", "text": "At least three in four operators who check read it on the first try, in each named environment", "pros": "Tolerates one slip", "cons": "The three-in-four number is a proposal, not evidence"},
       {"id": "C", "text": "No fixed threshold; judged at the release review", "pros": "Flexible", "cons": "Not measurable"}
     ],
     "recommendation": "A — it keeps the brief's own wording and counts cheaply by hand",
     "answer": "A, with environments defined as the release's own deployment list (Senior Product Manager, MAN-1959)"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
