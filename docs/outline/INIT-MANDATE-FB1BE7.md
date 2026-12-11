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

# INIT-MANDATE-FB1BE7 — Show the running version in the health answer

Source: brief on MAN-1815 (initiative issue, "Brief"). Round 1. All three must-ask questions answered by the Senior Product Manager (MAN-1818, MAN-1819, MAN-1820).

## problem

Operators of `mandate-sandbox-svc` cannot tell which build is running. The health answer says only that the service is up (brief). The job is the same as the golden `job` section below. Harm if nothing ships: low, operator time (C2).

## job

An operator of the sandbox service reads the release tag of the build that is running, without asking anyone. One job, one actor (no bundle).

Shapes considered (C3):

- **health-field**: the release tag as one more field of the existing health answer. Chosen (Q1). It puts the tag where operators already read.
- **version-endpoint**: a separate version endpoint. Not chosen: it adds a second place operators must learn, which works against the brief's first-try measure, and it lifts the brief's no-new-endpoint limit for no gain in the job.
- **no-build**: operators keep asking which build runs. Not chosen: the job stays undone. The brief already names this as the kill fallback.

## users

Operators of the sandbox service, who read the answer. Every other caller who can reach the health answer also receives the tag (see § actors and Q2).

## actors

- **Operator**: reads the release tag from the health answer. Can act today: reads the health answer.
- **Any caller who can reach the health answer**: also receives the tag. The brief does not name these callers. Exposure accepted in Q2.
- **Any automated consumer that parses the health answer**: sees a new field. Whether a consumer parses it strictly is a design item for the Tech Lead before the PRD, not decided here.

## outcome

The existing health answer returns the release tag of the running build as one more field, in every environment. No new endpoint, no data change, no auth change (brief).

## out-of-scope

- A new endpoint, a data change, or an auth change (brief constraints).
- Other build facts (commit, build time, configuration). Not asked by the brief.
- How the running build learns its release tag. That is engineering's choice, not this outline's.

## non-goals

Load-bearing exclusions:

- No new endpoint (brief). Excluded so the change stays one additive field, which is what the first-try measure needs.
- No data change and no auth change (brief). Excluded so the health answer's reach and storage stay as they are.
- No change to the existing fields of the health answer. Implied by "one more field".

Adjacent PRD lines: none (see § adjacent).

## success-measure

- **Actor**: operator.
- **Counted**: operator questions asking which build is running, reaching the team in the window.
- **Success threshold**: no such question during the first release that carries the field, in every environment (Q3).
- **Window**: that first release.
- **Kill threshold**: one or more such questions after that release (brief kill line; Q3).
- **Inside the first release**: an ask means success is missed, not killed (Q3 clarification).
- **Where the count lands**: counted by hand from operator questions and written in the release notes. No new data flow.
- **Open for the PRD**: who does the hand count, and where the release notes record it. The baseline volume of build-version questions per release is unknown; the PRD should record the risk that zero asks is hard to reach if the baseline is high.

## why-now

No trigger. The brief gives no date and no trigger. Harm if nothing ships: low, to operators' time (C2).

## kill-assumption

The brief's main claim: operators cannot tell which build is running; the health answer says only that the service is up.

- **Evidence status**: assumed. The brief states it; no operator question log, count or ticket is cited.
- **Fails if**: one or more operator questions asking which build runs after the first release that carries the field (threshold, Q3).
- **Checkable fact before the prd gate**: the running build can report its release tag from inside the health answer. Nobody has checked it. Parked: owner Tech Lead, due at the prd gate. If the answer is no, the health-field shape fails and the shape is reopened with the Senior Product Manager before the PRD is drafted.

## adjacent

None. I checked the live PRDs `docs/prd/INIT-MANDATE-001.md` and `docs/prd/INIT-MANDATE-009.md`. Neither has a constraint, requirement or non-goal about the health answer. INIT-MANDATE-009 describes the existing health check only as context. No line is touched.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job: an operator reads the running build's release tag without asking anyone. The brief's "one more field" is one shape (health-field), named in § job. |
| C2 Why now / if we do nothing | settled | No trigger in the brief. Harm if nothing ships: low, to operators. |
| C3 Solution vs job fork | asked (Q1) | Shapes: health-field, version-endpoint, no-build. Senior PM chose health-field (A). |
| C4 Actors can act | asked (Q2) | Every caller who can reach the health answer receives the tag. Senior PM accepted (A). Parked: who can reach the health answer today, Platform Engineer, due at the prd gate. |
| C5 Non-goals and adjacent PRDs | settled | Live PRDs 001 and 009 checked; neither touches the health answer. No adjacent line. |
| C6 Kill assumption | asked (Q3) | Kill: one or more asks after the first release. Evidence: assumed. Parked: the build reports its release tag, Tech Lead, due at the prd gate. |
| C7 Success is measurable | asked (Q3) | Success: no asks during the first release, in every environment; counted by hand, written in the release notes. |

## questions

### Q1 of 3 — Which shape does the job   (checks: C1, C3)

**Question:** Which shape should carry the job of letting an operator read the running build's release tag?

**Options:**

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | One more field in the existing health answer carries the release tag | Operators already read the health answer; no new endpoint, no auth change, no data change (brief) | The tag reaches whoever can call the health answer (Q2); a consumer that parses the health answer strictly sees a new field |
| **B** | A separate version endpoint | The health answer stays as it is for any consumer that parses it | A second place to look that operators must learn; lifts the brief's no-new-endpoint limit |
| **C** | No build: operators keep asking which build runs | Nothing changes and nothing is exposed | The job stays undone; the harm is operator time, low |

**Recommendation:** A. A is the only shape that meets the brief's measure without a new endpoint or an auth change; B adds a place to look and C leaves the job undone.

**Senior Product Manager's answer (MAN-1818, comment of 2026-12-11):** "Decision: A. The release tag goes as one more field of the existing health answer." Reasons: the job is read on the first try, in every environment, within one release; operators already read the health answer; A meets the brief's limits with no new endpoint, no data change and no auth change; B lifts the limit only to create a second place to look; C leaves the job undone and is the kill fallback. Conditions noted for design, not a change of shape: the tag is non-personal (Q2 decides who reads it), and strict parsers are a Tech Lead design item.

### Q2 of 3 — Who may see the running release tag   (checks: C4)

**Question:** Do you accept that the running release tag is visible to anyone who can call the health answer, including people who did not enter it?

**Options:**

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Accept: the tag is visible to every caller who can reach the health answer today | Operators get the field with no auth change; a release tag holds no personal data | A visitor learns which release is live, which can help someone look for a known flaw in that release |
| **B** | Reject: keep the tag from anyone who did not enter it, and drop the health-field shape | No exposure of the tag | The job is unmet; a separate endpoint would expose the tag too, so only an authenticated endpoint avoids it, and the brief rules out auth changes |

**Recommendation:** A. The tag is not personal, and the brief's measure needs it in the health answer with no auth change; the security cost is real, and a security finding would go to the Security Lead.

**Senior Product Manager's answer (MAN-1819, comment of 2026-12-11):** "Answer: A. Accept." The running release tag may be visible to every caller who can reach the health answer today. Reasons: the tag describes the build, not a person, so it is a non-personal exposure on the PM line and stays below the line whatever the audience; option B fails the brief's success measure, since a separate endpoint exposes the tag the same way and only an authenticated endpoint would avoid it, which the brief rules out; reach does not change the answer, because the field adds no reach beyond what the health answer already has. The cost is real but bounded and accepted by the brief; the kill rule still stands. Who can reach the health answer is a parked fact (Platform Engineer, due at the prd gate). If the PRD types the tag's flow as sent to a third party, the item moves above the line and goes to the Product Lead.

### Q3 of 3 — What counts as success, and when do we call it failed   (checks: C6, C7)

**Question:** What count, threshold and window make the initiative a success, and what makes it a kill?

**Options:**

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Success: no operator asks which build runs in the first release that carries the field, in every environment. Kill: one or more such asks after that release. Counted by hand from operator questions, written in the release notes | Matches the brief's wording; needs no new data flow | One stray question kills it; a small volume makes "zero" hard to read |
| **B** | Success as in A. Kill: three or more such asks after that release | Tolerates one stray question | Loosens the brief's kill line; three asks may already have cost operators time |

**Recommendation:** A. The brief's own kill line is "still ask", so one ask is the signal, and counting by hand needs no new data flow.

**Senior Product Manager's answer (MAN-1820, comment of 2026-12-11):** "Decision: A", with one clarification. Success: no operator asks which build is running during the first release that carries the field, in every environment. An ask inside that release means success is missed, but not a kill, because the brief's kill line applies only after that release. Failed: any ask after that release. Counted by hand from operator questions and written in the release notes; no new data flow is needed. Confidence medium: the baseline volume of build-version questions is not known, and the PRD must name who does the hand count.

## manifest

```json
{
  "id": "INIT-MANDATE-FB1BE7",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "read-build-tag", "actor": "operator"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["read-build-tag"], "verdict": "chosen", "q": "Q1"},
    {"name": "version-endpoint", "jobs": ["read-build-tag"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "the running release tag, in the health answer", "who": "every caller who can reach the health answer today", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "no operator asks which build runs during the first release that carries the field, in every environment; counted by hand from operator questions, written in the release notes", "q": "Q3"},
    {"for": "kill", "value": "one or more such asks after that release", "q": "Q3"}
  ],
  "parked": [
    {"check": "C6", "fact": "the running build can report its release tag from inside the health answer", "who": "Tech Lead", "by": "prd gate", "if_no": "the health-field shape fails and is reopened with the Senior Product Manager before the PRD is drafted"},
    {"check": "C4", "fact": "who can reach the health answer today", "who": "Platform Engineer", "by": "prd gate", "if_no": "Q2 stands: the tag goes to the same callers the health answer already reaches; no change to the shape"}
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
    {"id": "Q1", "checks": ["C1", "C3"],
     "question": "Which shape should carry the job of letting an operator read the running build's release tag?",
     "scenario": "The Senior Product Manager owns the shape. The brief names one shape and excludes a new endpoint; the other shapes must be named and judged by the job.",
     "options": [
       {"id": "A", "text": "One more field in the existing health answer carries the release tag", "pros": "Operators already read the health answer; no new endpoint, no auth change, no data change", "cons": "The tag reaches whoever can call the health answer (Q2); a strict parser sees a new field"},
       {"id": "B", "text": "A separate version endpoint", "pros": "The health answer stays as it is for any consumer that parses it", "cons": "A second place to look; lifts the brief's no-new-endpoint limit"},
       {"id": "C", "text": "No build: operators keep asking which build runs", "pros": "Nothing changes and nothing is exposed", "cons": "The job stays undone; harm is operator time, low"}
     ],
     "recommendation": "A — the only shape that meets the brief's measure without a new endpoint or auth change; B adds a place to look and C leaves the job undone",
     "answer": "A — Decision: A. The release tag goes as one more field of the existing health answer. The job is read on the first try, in every environment, within one release; operators already read the health answer; A meets the brief's limits with no new endpoint, data change or auth change; B lifts the limit only to create a second place to look; C leaves the job undone and is the kill fallback. (Senior Product Manager, MAN-1818.)"},
    {"id": "Q2", "checks": ["C4"],
     "question": "Do you accept that the running release tag is visible to anyone who can call the health answer, including people who did not enter it?",
     "scenario": "The Senior Product Manager owns the exposure. The tag describes the build, not a person; who can reach the health answer today is not checked.",
     "options": [
       {"id": "A", "text": "Accept: the tag is visible to every caller who can reach the health answer today", "pros": "Operators get the field with no auth change; a release tag holds no personal data", "cons": "A visitor learns which release is live, which can help someone look for a known flaw in that release"},
       {"id": "B", "text": "Reject: keep the tag from anyone who did not enter it, and drop the health-field shape", "pros": "No exposure of the tag", "cons": "The job is unmet; a separate endpoint exposes the tag too; only an authenticated endpoint avoids it, which the brief rules out"}
     ],
     "recommendation": "A — the tag is not personal and the brief's measure needs it in the health answer with no auth change; the security cost is real and a security finding would go to the Security Lead",
     "answer": "A — Answer: A. Accept. The running release tag may be visible to every caller who can reach the health answer today. The tag describes the build, not a person, so it is a non-personal exposure on the PM line; B fails the brief's success measure, since a separate endpoint exposes the tag the same way; reach does not change the answer, since the field adds no reach beyond what the health answer has. The kill rule still stands. If the PRD types the tag's flow as sent to a third party, the item moves above the line to the Product Lead. (Senior Product Manager, MAN-1819.)"},
    {"id": "Q3", "checks": ["C6", "C7"],
     "question": "What count, threshold and window make the initiative a success, and what makes it a kill?",
     "scenario": "The Senior Product Manager owns the success threshold. The brief's success line ('on the first try, in every environment, within one release') and kill line ('still ask after that release') cannot be counted as written; the count comes from operator questions reaching the team.",
     "options": [
       {"id": "A", "text": "Success: no operator asks which build runs in the first release that carries the field, in every environment. Kill: one or more such asks after that release. Counted by hand from operator questions, written in the release notes", "pros": "Matches the brief's wording; needs no new data flow", "cons": "One stray question kills it; a small volume makes zero hard to read"},
       {"id": "B", "text": "Success as in A. Kill: three or more such asks after that release", "pros": "Tolerates one stray question", "cons": "Loosens the brief's kill line; three asks may already have cost operators time"}
     ],
     "recommendation": "A — the brief's kill line is 'still ask', so one ask is the signal, and counting by hand needs no new data flow",
     "answer": "A — Decision: A, with a clarification. Success: no operator asks which build is running during the first release that carries the field, in every environment. An ask inside that release means success is missed, not a kill, since the brief's kill applies only after that release. Failed: any ask after that release. Counted by hand from operator questions and written in the release notes; no new data flow. Confidence medium; the PRD must name who does the hand count. (Senior Product Manager, MAN-1820.)"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
