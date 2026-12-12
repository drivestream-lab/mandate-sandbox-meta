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

# INIT-MANDATE-B6C71F: Show the running version in the health answer

Brief: MAN-2085 ("Verify walk d94715f9"). Service assumed to be `mandate-sandbox-svc`, the only sandbox service in the catalogue; its health answer exists today (INIT-MANDATE-009, intent: "a health check").

## problem

Operators of the sandbox service cannot tell which build is running. The health answer says only that the service is up (brief). The job to be done: an operator learns which build the service runs, from the health answer, without asking anyone.

## users

Operators of `mandate-sandbox-svc`: the people who read the health answer to learn the running build.

## outcome

An operator reads the running release tag (the tag the service was built from) from the health answer on the first try, in every environment, within one release (brief).

## out-of-scope

- A new endpoint, a data change and an auth change (brief: "No new endpoint, no data change, no auth change").
- Build facts other than the release tag (commit id, build time, dependency versions): the brief asks for the release tag only.
- Showing the tag to a subset of callers only: the brief sets no auth change (see Q2).

## success-measure

- Actor: an operator of the sandbox service.
- Counted: each environment in the release notes shows the running release tag in the health answer on the first read.
- Threshold: every listed environment (Q3, answer A).
- Window: within one release.
- Where the count lands: the release notes. The Release & Ops Lead counts it by hand and lists the environments in the release notes before the release. Neither the brief nor the service catalogue names the environments.
- No new data flow: counting is by hand.

## job

The job: an operator learns which build `mandate-sandbox-svc` runs, from the health answer, on the first try.

Shapes considered for the same job (C3):

- **health-field**: the release tag as one more field of the existing health answer (the brief's shape). Chosen (Q1, answer A).
- **version-endpoint**: a separate version endpoint. Not chosen: the brief rules out a new endpoint, and operators learn a second address.
- **startup-log**: the version written to the service's startup log. Not chosen: operators must read logs, which a health answer does not give them, and it adds a log data flow.
- **no-build**: a deploy-to-release-tag list kept in the runbook. Not chosen: operators still ask, which is the brief's own kill condition, and people must keep the list current.

## actors

- **Operator of the sandbox service**: reads the health answer. Acts: reads the tag.
- **Any caller of the health answer who is not an operator** (brief leaves them out): sees the release tag once it is added (Q2, answer A). The brief sets no auth change, so this is whoever can reach the health answer today; the reach is not stated in the brief.
- **Consumers of the health answer that parse it** (brief leaves them out): see one more field in the answer. The brief does not say whether any parser breaks on a new field; the outline does not decide that.
- **Release & Ops Lead**: counts the success measure by hand and lists the environments in the release notes (Q3, answer A). Confirms the parked check below.

## non-goals

- No new endpoint, no data change, no auth change (brief).
- No build facts beyond the release tag (see out-of-scope).
- No live PRD line is changed (see adjacent).

## why-now

No trigger in the brief and no date. If nothing ships, operators keep asking which build runs. The harm is low, and it falls on operators only.

## kill-assumption

**Fails if** operators still ask which build runs after the release: any such question after that release, counted as the kill (Q3, answer A). The brief states the kill in its own words.

Evidence status of the brief's main claim (an operator reads the tag on the first try): **assumed**. Nobody has observed operators reading the health answer for a build tag.

Checkable fact the shape dies on, not yet checked: the running build carries the release tag it was built from, readable at runtime. It is parked below, due by the prd gate, so the PRD is not signed on a guess.

Parked check (C6):

- **Fact**: the running build carries the release tag it was built from, readable at runtime.
- **Who confirms**: Release & Ops Lead.
- **By**: the prd gate.
- **If no**: the health-field shape cannot show the version. Q1 is reopened for the Senior Product Manager.

## adjacent

Read: INIT-MANDATE-001 and INIT-MANDATE-009 (live PRDs), and the service catalogue.

- INIT-MANDATE-009 describes the health check as existing and the internal router as empty. This initiative adds one field to the health answer and changes neither line. No live PRD line is touched, so there is nothing to quote.
- INIT-MANDATE-001 concerns a different service (`fx-api`, `fx-web`). Not touched.

Adjacent is empty: no live PRD line is changed, reversed or amended.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | The job is an operator learning the running build; the brief's health-answer field is one way to do it (shapes above) |
| C2 Why now / if we do nothing | settled | No trigger in the brief and no date. Harm if nothing ships: low, to operators only |
| C3 Solution vs job fork | asked (Q1) | Four shapes considered; the brief's shape is one of them. Senior Product Manager chose the health-answer field (answer A on MAN-2087) |
| C4 Actors can act | asked (Q2) | Any caller of the health answer, not only operators, sees the tag. Senior Product Manager accepted the exposure (answer A on MAN-2088) |
| C5 Non-goals and adjacent PRDs | settled | Live PRDs INIT-MANDATE-001 and INIT-MANDATE-009 read; no line touched (see adjacent) |
| C6 Kill assumption | asked (Q3); parked fact below | Kill is "any operator question after that release" (answer A on MAN-2089). Parked: build carries its release tag, Release & Ops Lead, by the prd gate |
| C7 Success is measurable | asked (Q3) | Each listed environment shows the tag on the first read, within one release; counted by hand in the release notes (answer A on MAN-2089) |

## questions

Three questions were raised together as child issues of this step, to the Senior Product Manager. Each was answered on its issue. The answers are quoted below.

### Q1 of 3: Which shape does the job? (checks: C3)

Question: which shape should the outline write for "an operator reads which build the sandbox service is running"?

Scenario: the brief names one shape (one more field in the health answer). Other shapes for the same job exist and the choice is the owner's.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Add the release tag as one field of the existing health answer (the brief's shape) | Operators already read the health answer; one field; inside every constraint the brief sets | Every caller of the health answer sees the tag (Q2); the build must carry its release tag (parked) |
| **B** | A separate version endpoint | Existing readers of the health answer see no change | A new endpoint, which the brief rules out; operators learn a second address |
| **C** | Write the version to the service's startup log | No new endpoint and no change to the health answer | Operators must be able to read logs; adds a log data flow |
| **D** | No build: publish a deploy-to-release-tag list in the runbook | No code to write | Operators still ask, which is the brief's kill; the list is kept current by people |

Recommendation: A. Why: the only option that answers the operator where they already look, inside every constraint the brief sets.

Answer: **A**. Senior Product Manager on MAN-2087: "Answer: A. Add the running release tag as one field of the existing health answer."

### Q2 of 3: Who may see the release tag in the health answer? (checks: C4)

Question: if shape A is chosen, the release tag is returned to every caller of the health answer, not only operators. Accept that exposure, or narrow it?

Scenario: the brief sets no auth change, so the health answer keeps the reach it has today. The brief does not say who can reach it today. The tag reveals which build runs; it is not user data.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Accept: any caller who can reach the health answer sees the release tag | Matches "no auth change"; the health answer already tells a caller the service is up | People who are not operators see the build version; a small disclosure |
| **B** | Narrow: show the tag only to authenticated operators | No new reach for anyone else | Needs auth work the brief rules out; reshapes the solution (back to Q1) |
| **C** | Accept A only once the Release & Ops Lead confirms who can reach the health answer today; otherwise B | Decides on a checked fact | The outcome waits on that check before the prd gate |

Recommendation: A. Why: the brief fixes no auth change, so reach stays as it is today; the tag discloses which build runs, and B would need the auth work the brief rules out.

Answer: **A**. Senior Product Manager on MAN-2088: "Answer: A. Any caller who can reach the health answer sees the release tag. No auth change." The reach is assumed to be the widest (any caller). Option C's check was not required, because the decision holds for any reach. A data-flow entry with a personal basis or a third-party recipient would reopen it.

### Q3 of 3: What are the success and kill thresholds? (checks: C6, C7)

Question: set the success and kill counts and the place where success is counted, or say "use your number".

Scenario: the brief states success ("first try, in every environment, within one release") and kill ("still ask which build runs after that release"). Neither the brief nor the service catalogue names the environments.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Success: in every environment, the health answer shows the release tag on the first read, within one release; counted by hand by the Release & Ops Lead, written in the release notes. Kill: any operator question about which build runs after that release | The brief's own words; no new data flow; a single question after the release counts | One stray question kills it; environments still need listing |
| **B** | Same success; kill at a count the owner sets | Tolerates a stray question | The number is the owner's to set, and must be stated |
| **C** | "Use your number": the outline states the thresholds and where they are counted, with reasons | Fastest; the outline is complete | The thresholds are chosen by the outline's writer, not the owner |

Recommendation: A. Why: the brief's success and kill are already stated, and counting by hand adds no data flow to the service.

Answer: **A**, in the Senior Product Manager's own words on MAN-2089: success is every environment deployed at that release, first read, within one release, counted by hand by the Release & Ops Lead in the release notes; kill is any operator question about which build runs after that release. The Release & Ops Lead lists the environments in the release notes before the release.

## manifest

```json
{
  "id": "INIT-MANDATE-B6C71F",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/references/question-message.md"
  ],
  "jobs": [
    {"name": "operator-reads-build", "actor": "operator of the sandbox service"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["operator-reads-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "version-endpoint", "jobs": ["operator-reads-build"], "verdict": "not-chosen"},
    {"name": "startup-log", "jobs": ["operator-reads-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "release tag of the running build, in the health answer", "who": "any caller of the health answer, not only operators", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "every environment in the release notes shows the release tag on the first read, within one release; counted by hand by the Release & Ops Lead", "q": "Q3"},
    {"for": "kill", "value": "any operator question about which build runs after that release", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the running build carries the release tag it was built from, readable at runtime", "who": "Release & Ops Lead", "by": "prd gate", "if_no": "the health-field shape cannot show the version; Q1 is reopened for the Senior Product Manager"}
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
      "question": "Which shape does the job?",
      "scenario": "The brief names one shape (one more field in the existing health answer); the choice of shape is the owner's.",
      "options": [
        {"id": "A", "text": "Add the release tag as one field of the existing health answer", "pros": "Operators already read the health answer; inside every constraint the brief sets", "cons": "Every caller of the health answer sees the tag; the build must carry its release tag (parked)"},
        {"id": "B", "text": "A separate version endpoint", "pros": "Existing readers see no change", "cons": "A new endpoint, which the brief rules out"},
        {"id": "C", "text": "Write the version to the service's startup log", "pros": "No new endpoint, no change to the health answer", "cons": "Operators must read logs; adds a log data flow"},
        {"id": "D", "text": "No build: publish a deploy-to-release-tag list in the runbook", "pros": "No code", "cons": "Operators still ask, the brief's kill; people keep the list current"}
      ],
      "recommendation": "A: the only option that answers the operator where they already look, inside every constraint the brief sets",
      "answer": "A. Senior Product Manager on MAN-2087: \"Answer: A. Add the running release tag as one field of the existing health answer.\""
    },
    {
      "id": "Q2",
      "checks": ["C4"],
      "question": "Who may see the release tag in the health answer?",
      "scenario": "If A is chosen, the tag is returned to every caller of the health answer. The brief sets no auth change; the reach of the health answer today is not stated.",
      "options": [
        {"id": "A", "text": "Accept: any caller who can reach the health answer sees the release tag", "pros": "Matches no auth change; the health answer already says the service is up", "cons": "Non-operators see the build version; a small disclosure"},
        {"id": "B", "text": "Narrow: show the tag only to authenticated operators", "pros": "No new reach for anyone else", "cons": "Needs auth work the brief rules out; reshapes the solution"},
        {"id": "C", "text": "Accept A only once the Release & Ops Lead confirms who can reach the health answer today; otherwise B", "pros": "Decides on a checked fact", "cons": "Waits on that check before the prd gate"}
      ],
      "recommendation": "A: the brief fixes no auth change, so reach stays as it is today; B needs the auth work the brief rules out",
      "answer": "A. Senior Product Manager on MAN-2088: \"Answer: A. Any caller who can reach the health answer sees the release tag. No auth change.\""
    },
    {
      "id": "Q3",
      "checks": ["C6", "C7"],
      "question": "What are the success and kill thresholds, and where is success counted?",
      "scenario": "The brief states success (first try, every environment, within one release) and kill (still asked after that release); it gives no count, no environment list and no place.",
      "options": [
        {"id": "A", "text": "Success: every environment shows the release tag on the first read within one release, counted by hand by the Release & Ops Lead in the release notes. Kill: any operator question about which build runs after that release", "pros": "The brief's own words; no new data flow", "cons": "One stray question kills it; environments need listing"},
        {"id": "B", "text": "Same success; kill at a count the owner sets", "pros": "Tolerates a stray question", "cons": "The number is the owner's to set"},
        {"id": "C", "text": "Use your number: the outline states the thresholds and where they are counted, with reasons", "pros": "Fastest; complete", "cons": "Thresholds chosen by the outline's writer"}
      ],
      "recommendation": "A: the brief's success and kill are already stated, and counting by hand adds no data flow",
      "answer": "A, in the Senior Product Manager's own words on MAN-2089: success is every environment deployed at that release, first read, within one release, counted by hand by the Release & Ops Lead in the release notes; kill is any operator question about which build runs after that release."
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
