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

# INIT-MANDATE-7E565D — Show the running version in the health answer

## problem

Operators of the sandbox service cannot tell which build is running. The health
answer says only that the service is up. Brief: MAN-1846, "Show the running
version in the health answer (800b4e12)".

## job

An operator of `mandate-sandbox-svc` can tell which build is running, from the
service itself, in one read. The brief's solution (a version field in the
existing health answer) is one way to do this job, not the job itself. Shapes
considered (Q1):

- **health-field** (chosen, Q1 A): one field in the existing health answer.
- **startup-log** (not chosen): the version is written to the service's startup
  log. It does the job only for an operator with log access; an operator who
  only queries health still cannot see the build.
- **no-build** (not chosen): a release-tag-to-deploy list in the release notes.
  Nothing is built or exposed, but the operator looks the build up outside the
  service, which fails the brief's "read it from the health answer on the first
  try".

## users

Operators of the sandbox service, who read the running build. The field is
also readable by every caller who can reach the health answer, with no sign-in
(see § actors and Q2).

## actors

- **Operator of `mandate-sandbox-svc`**: reads the running release tag from the
  health answer.
- **Any caller who can reach the health answer**: receives the tag too, with no
  sign-in. The brief forbids an auth change, so this audience cannot be
  narrowed without one. Accepted under Q2 A (exposure).
- **Release and deploy people**: set the tag at build time; no change to what
  they do or see.

## outcome

An operator reads the running release tag from the health answer on the first
try, in every environment, within one release (brief, "Success").

## out-of-scope

- No new endpoint (brief).
- No data change: nothing is stored, logged, messaged or sent to a third party
  for this field (brief; Q2 condition).
- No auth change (brief).
- The health answer carries only the release tag as new content. No other build
  metadata, hostnames, commit secrets or config (Q2 condition). A wider change
  returns as a new exposure question.
- Startup-log and release-notes shapes are not built (Q1 B, C).

## success-measure

- **Actor:** an operator of `mandate-sandbox-svc`.
- **Counted:** each environment's health answer is checked by hand at the
  release, and the release tag is read from it on the first try.
- **Threshold:** every environment, on the first try (brief; Q3 A).
- **Window:** within one release (brief).
- **Where the count lands:** the release notes for that release (Q3 A).
- No new data flow: the count is made by hand.

## non-goals

- A version endpoint or any new route (brief).
- A change to the health answer beyond the release tag (Q2 condition).
- Any auth or data change (brief).
- The startup log and the release-notes list as the shape (Q1 B, C not chosen).

## why-now

No trigger: the brief gives no date and no event. If nothing ships the harm is
low, and it falls on operators, who keep being unable to tell which build runs.

## kill-assumption

**Fails if** two or more operator asks about which build runs happen in the
release window after this one ships, counted by hand from support (Q3 A).

**Evidence status of the brief's main claim** ("operators cannot tell which build
is running"): **assumed**. The brief states it; no asks or observation are in the
files read.

**Checkable fact the shape dies on:** the running service can learn the release
tag it was built from, at run time. Nobody has checked this yet. It is parked to
the Tech Lead, due by the prd gate. If the answer is no, shape health-field cannot
be built as briefed, and the outline is reopened for the shape decision (Q1). It is
not left for ground-prd.

## adjacent

None touched. Read: `docs/prd/INIT-MANDATE-001.md` (visitor past-name lookup,
fx-web) and `docs/prd/INIT-MANDATE-009.md` (sandbox notes feature on
`mandate-sandbox-svc`). Neither states a constraint, requirement or non-goal about
the health answer or the build version, and neither line changes. The live
PRD `INIT-MANDATE-009` describes today's service as having "a health check"; that
is a statement of current state, not a line this initiative changes.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 job, not solution | settled | The job is "an operator can tell which build is running", without the brief's field wording; the field is named as one shape (health-field). |
| C2 why now | settled | No trigger in the brief. Harm if nothing ships: low, to operators. |
| C3 solution vs job fork | asked (Q1) | Three shapes for the job: health-field, startup-log, no-build. The PM chose health-field (Q1 A). |
| C4 actors can act | asked (Q2) | Every caller who can reach health receives the tag without sign-in. The PM accepted it (Q2 A, with condition). |
| C5 non-goals and adjacent PRDs | settled | Both live PRDs read; no line touched; adjacent is empty. |
| C6 kill assumption | asked (Q3) | Kill threshold: two or more operator asks in the release window. Brief claim is assumed. Checkable fact parked to the Tech Lead by the prd gate. |
| C7 success measurable | asked (Q3) | Actor: operator. Counted by hand; every environment; within one release; lands in release notes. |

## questions

### Q1 — Which shape shows the running version?   (checks: C3)

Question: which shape does the job "an operator can tell which build of
`mandate-sandbox-svc` is running"?

Options:

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Version field in the existing health answer (the brief's shape) | One field; no new endpoint, data or auth change; operators already read health | Any caller who can reach health sees the tag (Q2); the service must know its release tag at run time (parked, C6) |
| **B** | Version written to the startup log only | Health answer unchanged; nothing new shown to callers | Operators who only query health still cannot see the build; needs log access |
| **C** | No build: a release-tag-to-deploy list in the release notes | Nothing built, nothing exposed | Operators look the build up outside the service; fails the brief's first-try test |

Recommendation: **A**. Why: only shape where an operator reads the release tag
from the health answer on the first try, the brief's success test.

Answer: **A — Version field in the existing health answer.** Senior Product
Manager's reason (MAN-1848): "the only shape where an operator reads the release
tag from the health answer on the first try, which is the brief's success test",
and B and C fail that test. A is the smallest change and the easiest to undo.

### Q2 — Who may see the release tag?   (checks: C4)

Question: if the release tag is in the health answer (Q1 A), who may see it?

Options:

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Accept: any caller who can reach health sees the tag | Meets the brief as written; no auth change; an operator reads it in one step | Outsiders learn which release runs and can match it to known faults |
| **B** | Accept in part: show the tag only where health is not reachable from outside | Outside callers learn nothing | Public environments show no tag; fails "in every environment" |
| **C** | Show a build number instead of the release tag | Less readable to outsiders | Operators cannot read the release tag; changes what the brief asks for |

Recommendation: **A**. Why: the brief rules out an auth change and asks for every
environment; the tag is a release name, not a credential or user data.

Answer: **A — Any caller who can reach health may read the running release tag,
with no sign-in and no auth change.** Condition (MAN-1849): the new field carries
only the release tag; no other build metadata, hostnames, commit secrets or
config may be added to the health answer under this decision. Any wider change
returns as a new exposure question.

### Q3 — What counts as the kill and success tests?   (checks: C6, C7)

Question: what counts as the kill test and the success test for the running
version? The brief gives "every environment" and "within one release" but no
count, and no place where the count is recorded.

Options:

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Kill on two or more operator asks about which build runs in the release window. Success: each environment's health answer checked by hand; an operator reads the tag on the first try; counted in the release notes | One stray question does not kill it; no new data flow | Two is a number the PM chooses; asks are counted by hand from support |
| **B** | Kill on any one operator ask in the release window. Success: as in A | Strictest; any ask is a signal | One question from one operator can kill a working feature |

Recommendation: **A**. Why: the brief's kill is "still ask", a pattern rather
than one question; counting by hand adds no data flow.

Answer: **A — Kill on two or more operator asks about which build runs in the
release window; success as written in A, with the count recorded in the release
notes.** Senior Product Manager's reason (MAN-1850): the brief's kill wording
describes a pattern; the count is by hand, so no data flow. The number two is the
PM's own choice, since the brief gives none.

## manifest

```json
{
  "id": "INIT-MANDATE-7E565D",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/write-outline/references/challenge.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/manifest-core.md"
  ],
  "jobs": [
    {"name": "tell-running-build", "actor": "operator of mandate-sandbox-svc"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["tell-running-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "startup-log", "jobs": ["tell-running-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "the running release tag in the health answer", "who": "any caller who can reach the health answer, with no sign-in", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "each environment's health answer shows the release tag to an operator on the first try, checked by hand at the release, within one release; count in release notes", "q": "Q3"},
    {"for": "kill", "value": "two or more operator asks about which build runs in the release window, counted by hand", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the running service can learn the release tag it was built from, at run time", "who": "Tech Lead", "by": "prd gate", "if_no": "shape health-field cannot be built as briefed; outline reopened for the shape decision (Q1)"}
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
      "question": "Which shape does the job \"an operator can tell which build of mandate-sandbox-svc is running\"?",
      "scenario": "The brief names one shape: a version field in the existing health answer. The shape is a product decision, decided before the outline is written.",
      "options": [
        {"id": "A", "text": "Version field in the existing health answer (the brief's shape)", "pros": "One field; no new endpoint, data or auth change; operators already read health", "cons": "Any caller who can reach health sees the tag (Q2); the service must know its release tag at run time (parked, C6)"},
        {"id": "B", "text": "Version written to the startup log only", "pros": "Health answer unchanged; nothing new shown to callers", "cons": "Operators who only query health still cannot see the build; needs log access"},
        {"id": "C", "text": "No build: a release-tag-to-deploy list in the release notes", "pros": "Nothing built, nothing exposed", "cons": "Operators look the build up outside the service; fails the first-try test"}
      ],
      "recommendation": "A — the only shape where an operator reads the release tag from the health answer on the first try, the brief's success test",
      "answer": "A — Version field in the existing health answer (Senior Product Manager, MAN-1848: the only shape where an operator reads the release tag from the health answer on the first try; B and C fail that test)"
    },
    {
      "id": "Q2",
      "checks": ["C4"],
      "question": "If the release tag is in the health answer (Q1 A), who may see it?",
      "scenario": "The health answer is reachable without sign-in and the brief forbids an auth change, so any caller who can reach health reads the tag, not only operators.",
      "options": [
        {"id": "A", "text": "Accept: any caller who can reach health sees the tag", "pros": "Meets the brief as written; no auth change; an operator reads it in one step", "cons": "Outsiders learn which release runs and can match it to known faults"},
        {"id": "B", "text": "Accept in part: show the tag only where health is not reachable from outside", "pros": "Outside callers learn nothing", "cons": "Public environments show no tag; fails \"in every environment\""},
        {"id": "C", "text": "Show a build number instead of the release tag", "pros": "Less readable to outsiders", "cons": "Operators cannot read the release tag; changes what the brief asks for"}
      ],
      "recommendation": "A — the brief rules out an auth change and asks for every environment; the tag is a release name, not a credential or user data",
      "answer": "A — Any caller who can reach health may read the running release tag, with no sign-in and no auth change (Senior Product Manager, MAN-1849). Condition: the field carries only the release tag; no other build metadata, hostnames, commit secrets or config; any wider change returns as a new exposure question"
    },
    {
      "id": "Q3",
      "checks": ["C6", "C7"],
      "question": "What counts as the kill test and the success test for the running version?",
      "scenario": "The brief gives \"every environment\" and \"within one release\" but no count, and no place where the count is recorded.",
      "options": [
        {"id": "A", "text": "Kill on two or more operator asks about which build runs in the release window. Success: each environment's health answer checked by hand, an operator reads the tag on the first try; counted in the release notes", "pros": "One stray question does not kill it; no new data flow", "cons": "Two is a number the PM chooses; asks are counted by hand from support"},
        {"id": "B", "text": "Kill on any one operator ask in the release window. Success: as in A", "pros": "Strictest; any ask is a signal", "cons": "One question from one operator can kill a working feature"}
      ],
      "recommendation": "A — the brief's kill is \"still ask\", a pattern rather than one question; counting by hand adds no data flow",
      "answer": "A — Kill on two or more operator asks about which build runs in the release window; success as written in A, count recorded in the release notes (Senior Product Manager, MAN-1850). The number two is the PM's own choice"
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
