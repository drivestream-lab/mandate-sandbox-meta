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

# INIT-MANDATE-891BD6 — Show the running version in the health answer

## problem

Operators of `mandate-sandbox-svc` cannot tell which build is running. The health answer says only that the service is up (brief, MAN-2132). The job is for an operator to learn which release tag the running service was built from, from the answer they already read.

## users

Operators of `mandate-sandbox-svc` are the actor who benefits. Who can act: any caller who can reach the health answer will see the tag once it is there (C4, Q2). The brief does not say who can reach the health answer today, so that audience is an assumption stated in Q2, not a fact.

## outcome

An operator reads the running release tag from the health answer on the first try, in every environment the service deploys to, within one release (brief, "Success"). The answer gains one field. No new endpoint, no data change, no auth change (brief).

## out-of-scope

- A new endpoint (brief).
- Any data change, and any change to who may call the health answer (brief).
- Any field in the health answer other than the release tag. The brief asks for one more field.

## job

The job is **tell which build runs**, for the operator of `mandate-sandbox-svc`. One job, so C1 has no bundle. The brief's solution (the tag as one field of the health answer) is one way to do the job, not the job itself.

Shapes considered for the job (C3):

| Shape | Verdict | Reason, about the job |
|---|---|---|
| Release tag as one field of the health answer | chosen (Q1, A) | The operator already reads the health answer; the tag shows where they look. |
| Separate version endpoint | not chosen | The operator must learn a second place to look. The brief also rules out a new endpoint. |
| Startup-log line | not chosen | Operators read the health answer, not service logs; the tag would not show where they look. |
| No build | not chosen | The job stays undone, and operators keep asking which build runs. |

## actors

- **Operator of `mandate-sandbox-svc`**: reads the tag from the health answer.
- **Every caller who can reach the health answer**: will also see the tag. The brief does not enter them (C4, Q2).
- The Tech Lead and the Release & Ops Lead supply facts the PM cannot answer (see § challenge, parked). They are not actors on the service.

## non-goals

- Anything beyond the one release-tag field in the health answer.
- A new endpoint, a data change, or an auth change (brief).
- Changing INIT-MANDATE-009's notes work. Its "nothing existing changes" line is amended for the health answer only (§ adjacent, Q4).

## why-now

No dated trigger appears in the brief. The brief's own trigger is verify walk 83530053, which found that operators cannot tell which build runs. If nothing ships, operators keep asking which build runs. Harm is low and falls on operators. The brief records no data or third-party effect. C2 is settled.

## kill-assumption

Fails if operators still ask which build runs after that release (brief's wording; no count, Q3 answered A).

- Evidence status of the brief's main claim (operators cannot tell which build runs): **assumed**. The brief states it and cites no observation.
- Checkable fact the shape dies on: the running service must know its own release tag at run time. Parked to the Tech Lead, due by the prd gate. If the answer is no, the health-answer shape cannot be built; the outline returns to write-outline and the shape is re-asked.

## success-measure

Outcome for the actor: an operator reads the running release tag from the health answer on the first try.

- **Counted:** operators who read the tag from the health answer on the first try, after the release.
- **Threshold:** in every environment the service deploys to (brief's wording; no number, Q3 answered A).
- **Window:** within one release.
- **Where the count lands:** the PM's walk-through record at the release. No new data flow is needed (`data_flows` is empty).
- The environment list is not named anywhere in the brief or the catalogue. Parked to the Release & Ops Lead, due by the prd gate; the owner's default is every environment the service deploys to.

## adjacent

- **INIT-MANDATE-009, Migration / compatibility**: "N/A. The service stores nothing today and nothing existing changes." Effect: **amended** for the health answer only (Q4, answered A). The health answer changes, so the line is read as amended for it. 009's PRD is not edited.
- **INIT-MANDATE-009, Adjacent lines** (line 124): "none. `docs/prd/` holds no live PRD, so no line is touched." This is wrong as written: `docs/prd/` holds INIT-MANDATE-001 and INIT-MANDATE-009. This outline treats 009 as live, because it sits in `docs/prd/` and is promoted. Its merge state is not confirmed (no git on the desk). This outline does not correct 009's line; its owner, the Senior Product Manager, should.
- **INIT-MANDATE-001**: names no health answer; no line touched.
- **Service catalogue**: `mandate-sandbox-svc` is listed as `planned`, while the brief and 009 describe a running service with a health check. This outline treats it as running. The catalogue is not edited here.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job, stated without the brief's solution words; the tag field is one way to do it (§ job). |
| C2 Why now / if we do nothing | settled | Trigger: verify walk 83530053. If nothing ships, operators keep asking; low harm, to operators (§ why-now). |
| C3 Solution vs job fork | asked — Q1 | Four shapes for the job, including no-build (§ job). Q1 answered A. |
| C4 Actors can act | asked — Q2 | Exposure: every caller who can reach the health answer sees the tag. Q2 answered A. |
| C5 Load-bearing non-goals and adjacent PRDs | asked — Q4 | 009's Migration line is touched by the health-answer change. Q4 answered A. |
| C6 Kill assumption | asked — Q3; parked fact to Tech Lead | Kill threshold from the brief. Brief claim is assumed. The running service must know its own release tag (parked, due by the prd gate). Q3 answered A. |
| C7 Success is measurable | asked — Q3; parked fact to Release & Ops Lead | Success is counted in every environment, within one release. The environment list is parked. Q3 answered A. |

## questions

Each question was asked as a child issue of MAN-2133 (MAN-2134 to MAN-2137). The answers below are quoted from those threads, recorded by the asker.

### Q1 of 4 — Shape for showing the running version (checks: C3)

Which way should the running version reach the operator?

**When:** the Senior Product Manager decides the shape. The brief names one, the tag as a health-answer field, but C3 requires that at least two other shapes be put to the owner. No other input settles it.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Release tag as one field of the existing health answer | The operator reads it where they already look; no new endpoint | The health answer grows one field, visible to every caller who can reach it (Q2) |
| **B** | Separate version endpoint | Health answer unchanged | A new endpoint, which the brief rules out; operators must learn a second place |
| **C** | Startup-log line | No response changes | Operators do not read service logs; the tag does not show where they look |
| **D** | No build | Nothing changes | The job stays undone; operators keep asking |

**Recommendation:** A — the job is done where operators already look, with one field and no data change.

**Answer (Senior Product Manager, MAN-2134):** A — the release tag as one field of the existing health answer.

### Q2 of 4 — Who sees the release tag (checks: C4)

Who may see the release tag once it is in the health answer?

**When:** the change exposes the tag to every caller who can reach the health answer. The brief does not say who can reach that answer today, so the audience is assumed, not known. The decision belongs to the PM.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Every caller who can reach the health answer sees the tag | No auth change; matches the answer's existing audience | The tag is visible to whoever can reach the answer, which the brief does not name |
| **B** | Only signed-in operators see the tag | Narrow audience | Needs an auth change, which the brief rules out |
| **C** | No one outside the service sees it; the tag goes to logs instead | No exposure | Operators cannot read it from the health answer, so the outcome fails |

**Recommendation:** A — the only option that meets the outcome without the auth change the brief rules out. The audience is an assumption, and it is stated.

**Answer (Senior Product Manager, MAN-2135):** A — every caller who can reach the health answer sees the release tag.

### Q3 of 4 — Success and kill thresholds (checks: C6, C7)

What number makes success and kill checkable?

**When:** the brief gives success and kill in words, with no count and no window beyond "within one release" and "after that release". The outline must not invent a number. The PM gives it or accepts the brief's wording.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | The brief's own success and kill wording, no number | No invented figure; faithful to the brief | No count or window beyond the brief's words |
| **B** | A count and window the PM supplies | Checkable | A number the brief does not state; the PM must supply it |
| **C** | A fixed environment list, named now | Success is exact | The environment list is not in the catalogue; its owner is not yet confirmed |

**Recommendation:** A — the brief's own wording, since the brief has no number. The environment list becomes a parked fact.

**Answer (Senior Product Manager, MAN-2136):** A — the brief's own success and kill wording. Environments are not named; the owner's default is every environment the service deploys to, to be confirmed by the Release & Ops Lead.

### Q4 of 4 — INIT-MANDATE-009's "nothing existing changes" line (checks: C5)

Does the health-answer change amend INIT-MANDATE-009's Migration line?

**When:** Q1 answered A changes the existing health answer, and 009's Migration / compatibility line says "nothing existing changes". Read literally, the service no longer satisfies 009's line. The line is written for 009's own notes work. The decision is an adjacent change, so the PM must accept it.

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Accept as an amendment: the outline records 009's line as amended for the health answer; 009's PRD is not edited | 009 stays untouched; the change is one field and no data | Read literally, 009 says nothing existing changes, which the service no longer meets; the outline must carry the amendment |
| **B** | Amend 009's line in its own PRD before this initiative ships | 009 stays true for the whole service | A change to a live PRD outside this brief; more work before the release |
| **C** | Leave the health answer unchanged, which re-asks Q1 | 009's line stays true as written | Reopens the shape already answered A; makes the operator's first-try read harder |

**Recommendation:** A — the smallest honest change: one field, no data, and the amendment is written where the change is made. B and C each widen the work or reopen an answered question.

**Answer (Senior Product Manager, MAN-2137):** A — accept as an amendment: the outline records 009's line as amended for the health answer only; 009's PRD is not edited.

## manifest

```json
{
  "id": "INIT-MANDATE-891BD6",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/write-outline/references/challenge.md",
    "prayog-skills/references/question-message.md"
  ],
  "jobs": [
    {"name": "tell-running-build", "actor": "operator of mandate-sandbox-svc"}
  ],
  "shapes": [
    {"name": "health-answer-field", "jobs": ["tell-running-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "version-endpoint", "jobs": ["tell-running-build"], "verdict": "not-chosen"},
    {"name": "startup-log-line", "jobs": ["tell-running-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "Migration / compatibility: N/A. The service stores nothing today and nothing existing changes.", "effect": "amended", "q": "Q4"}
  ],
  "exposures": [
    {"what": "the release tag, in the health answer", "who": "every caller who can reach the health answer; the brief does not say who that is today (assumed audience)", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "each operator reads the running release tag from the health answer on the first try, in every environment, within one release (brief's wording; no number)", "q": "Q3"},
    {"for": "kill", "value": "operators still ask which build runs after that release (brief's wording; no count)", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the running service knows its own release tag at run time", "who": "Tech Lead", "by": "prd gate", "if_no": "the health-answer shape cannot be built; the outline returns to write-outline and the shape is re-asked"},
    {"check": "C7", "fact": "the environments the service deploys to", "who": "Release & Ops Lead", "by": "prd gate", "if_no": "success is counted over every environment the service deploys to (the owner's default, Q3)"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "asked", "q": "Q2"},
    "C5": {"verdict": "asked", "q": "Q4"},
    "C6": {"verdict": "asked", "q": "Q3"},
    "C7": {"verdict": "asked", "q": "Q3"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"],
     "question": "Which way should the running version reach the operator?",
     "scenario": "The brief names one shape; C3 requires the PM to choose among the shapes for the job.",
     "options": [
       {"id": "A", "text": "Release tag as one field of the existing health answer", "pros": "Operator reads it where they already look; no new endpoint", "cons": "Health answer grows one field, visible to every caller who can reach it"},
       {"id": "B", "text": "Separate version endpoint", "pros": "Health answer unchanged", "cons": "New endpoint, which the brief rules out; a second place to look"},
       {"id": "C", "text": "Startup-log line", "pros": "No response changes", "cons": "Operators do not read service logs"},
       {"id": "D", "text": "No build", "pros": "Nothing changes", "cons": "Job stays undone"}
     ],
     "recommendation": "A — the job is done where operators already look, with one field and no data change.",
     "answer": "A — the release tag as one field of the existing health answer (Senior Product Manager, MAN-2134)."},
    {"id": "Q2", "checks": ["C4"],
     "question": "Who may see the release tag once it is in the health answer?",
     "scenario": "The change exposes the tag to every caller who can reach the health answer; the brief does not say who that is today.",
     "options": [
       {"id": "A", "text": "Every caller who can reach the health answer sees the tag", "pros": "No auth change; existing audience", "cons": "Audience not named in the brief"},
       {"id": "B", "text": "Only signed-in operators see the tag", "pros": "Narrow audience", "cons": "Needs an auth change the brief rules out"},
       {"id": "C", "text": "No one outside the service sees it; the tag goes to logs", "pros": "No exposure", "cons": "Operators cannot read it from the health answer; outcome fails"}
     ],
     "recommendation": "A — the only option that meets the outcome without the auth change the brief rules out; the audience is an assumption.",
     "answer": "A — every caller who can reach the health answer sees the release tag (Senior Product Manager, MAN-2135)."},
    {"id": "Q3", "checks": ["C6", "C7"],
     "question": "What number makes success and kill checkable?",
     "scenario": "The brief gives success and kill in words only; the outline must not invent a number.",
     "options": [
       {"id": "A", "text": "The brief's own success and kill wording, no number", "pros": "No invented figure", "cons": "No count or window beyond the brief's words"},
       {"id": "B", "text": "A count and window the PM supplies", "pros": "Checkable", "cons": "A number the brief does not state"},
       {"id": "C", "text": "A fixed environment list, named now", "pros": "Success is exact", "cons": "Environment list not in the catalogue; owner not confirmed"}
     ],
     "recommendation": "A — the brief's own wording, since the brief has no number; the environment list becomes a parked fact.",
     "answer": "A — the brief's own success and kill wording. Environments are not named; the owner's default is every environment the service deploys to, to be confirmed by the Release & Ops Lead (Senior Product Manager, MAN-2136)."},
    {"id": "Q4", "checks": ["C5"],
     "question": "Does the health-answer change amend INIT-MANDATE-009's Migration line?",
     "scenario": "Q1 answered A changes the existing health answer; 009's line says nothing existing changes.",
     "options": [
       {"id": "A", "text": "Accept as an amendment: the outline records 009's line as amended for the health answer; 009's PRD is not edited", "pros": "009 untouched; one field, no data", "cons": "Read literally, 009's line is no longer true for the service"},
       {"id": "B", "text": "Amend 009's line in its own PRD before this initiative ships", "pros": "009 true for the whole service", "cons": "Change to a live PRD outside this brief; more work before release"},
       {"id": "C", "text": "Leave the health answer unchanged, which re-asks Q1", "pros": "009 true as written", "cons": "Reopens the answered shape; harder first-try read"}
     ],
     "recommendation": "A — smallest honest change; the amendment is written where the change is made.",
     "answer": "A — accept as an amendment: the outline records 009's line as amended for the health answer only; 009's PRD is not edited (Senior Product Manager, MAN-2137)."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
