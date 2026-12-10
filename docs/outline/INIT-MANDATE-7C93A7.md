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

# INIT-MANDATE-7C93A7 — Show the running version in the health answer

## problem

Operators of the sandbox service cannot tell which build is running. The health answer says only that the service is up (brief, MAN-999).

## job

An operator of the sandbox service can tell which build is running.

Shapes considered for this job:

- **Health field (chosen, Q1 A):** one more field in the existing health answer, carrying the release tag the service was built from. Operators already read the health answer, so one more field gives them the answer on the first try. No new endpoint.
- **Version endpoint (not chosen):** a separate place to ask for the version. It adds a second place to learn, so the first-try read gets harder. The brief rules out a new endpoint, so choosing it would change the brief.
- **No build (not chosen):** operators read the running build from release notes or a deploy log outside the service. The service stays silent on the question, so the job is left to a manual step.

## users

Operators of the sandbox service, who need to know which build runs.

## actors

- **Operator:** reads the running version from the health answer. Can act: yes, by reading the health answer.
- **Any caller of the health answer:** sees the running version too, not only operators. The owner accepted this exposure (Q2, A); see § questions.
- **Health-check monitors and other pollers** that read the health answer: receive one more field. Whether a poller handles that field is for the spec to check; it is not a product choice here.

## non-goals

- No new endpoint (brief, MAN-999).
- No data change (brief, MAN-999).
- No auth change (brief, MAN-999). Who can reach the health answer does not change (Q2, A).
- Nothing in the health answer changes except the one added version field (brief, MAN-999).

## out-of-scope

The three exclusions above: no new endpoint, no data change, no auth change (brief, MAN-999). Nothing else in the health answer changes.

## outcome

An operator reads the running version from the health answer on the first try, in every environment, within one release (brief, MAN-999).

## success-measure

- **Actor:** an operator of the sandbox service.
- **Counted:** after one release, each operator who takes part in the walk-through reads the running version from the health answer on the first try, in each environment (Q3, A).
- **Threshold:** per environment, not pooled. Every operator who takes part, in every environment, reads the version on the first try. A pooled share does not pass.
- **Window:** one release.
- **Where the count lands:** the walk-through notes, with the operators who took part and the count per environment. No new data flow.
- **Open:** the list of environments and of walk-through operators that "every" refers to is parked (see § manifest, parked C7).

## why-now

No trigger. The brief gives no date and no event. The verify walk 90b649b1 produced the brief; it does not fix a ship date. If nothing ships, operators keep asking which build runs. Harm: low, to operators. The brief names no other harm.

## kill-assumption

**Fails if:** after one release, the walk-through notes record any operator asking which build runs. Then the health-answer field is removed (Q4, A).

**Evidence status of the brief's main claim:** assumed. The brief says operators cannot tell which build runs and that the health answer is where they would look. Nobody has observed operators reading the health answer for the build.

**Checkable fact before the PRD gate:** whether the health answer carries the running version and is reachable in every environment. Parked to the service team by the PRD gate (see § manifest, parked C6).

## adjacent

None. Live PRDs read for this check:

- `docs/prd/INIT-MANDATE-001.md`: a name re-check on the web form. No line touches the health answer.
- `docs/prd/INIT-MANDATE-009.md`: notes on `mandate-sandbox-svc`. Its context describes the existing health check; none of its requirements, constraints or non-goals changes here.

No live PRD line is touched.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job: an operator can tell which build is running. Stated without the brief's solution words. Shapes weighed in the job's terms (see § job). |
| C2 Why now / if we do nothing | settled | No trigger in the brief; no date. Harm if nothing ships: low, to operators (see § why-now). |
| C3 Solution vs job fork | asked (Q1) | Three shapes: health field (A, chosen), version endpoint, no build. Owner chose the health field. |
| C4 Actors can act | asked (Q2) | Operators read; every caller of health sees the version; pollers receive one more field. Owner accepted that every caller sees it (A). |
| C5 Non-goals and adjacent PRDs | settled | Two live PRDs read; no line touched (see § adjacent). |
| C6 Kill assumption | asked (Q4) | Kill on any operator question about the running build after one release (A). Main claim assumed. Checkable reachability fact parked (C6). |
| C7 Success is measurable | asked (Q3) | Per environment, first try, walk-through count, one release (A). Environment and operator list parked (C7). |

## questions

### Q1 — Which shape shows operators the running build? (C3)

- **Options:** A, one more field in the existing health answer (the brief's shape). B, a separate version endpoint. C, no build; operators read the build from release notes or deploy log.
- **Recommendation:** A. Operators already read the health answer, so one more field gives the answer on the first try. B adds a second place to look; C leaves the service silent.
- **Answer:** A, one more field in the existing health answer (decision comment on MAN-1002).

### Q2 — Accept that anyone who can reach health sees the running version? (C4)

- **Options:** A, accept: the version shows to every caller of health. B, reject: operators only (needs an auth change the brief rules out). C, accept in part: show the field only where health is not reachable from outside (no environment list exists; breaks "in every environment" where hidden).
- **Recommendation:** A. The brief rules out an auth change, and the version is a release tag that identifies no person. The outsider exposure is recorded here, not hidden.
- **Answer:** Decision (exposure): A. Accept that the running version shows to every caller of health. No auth change (decision comment on MAN-1003).

### Q3 — How is success counted, and what threshold counts as success? (C7)

- **Options:** A, count by hand in the walk-through, every operator and environment, first try, one release. B, count by telemetry (share of health answers carrying the version; new data flow). C, owner's own measure.
- **Recommendation:** A. It counts the outcome the brief names, first try by a person, and adds no data flow. B is a proxy and needs a new log of health calls.
- **Answer:** Decision (success): A. Count by hand in the walk-through, with the threshold set per environment, not pooled: in each environment every operator who takes part reads the running version on the first try (decision comment on MAN-1004).

### Q4 — What counts as "still asks" for the kill? (C6)

- **Options:** A, kill on any operator question about the running build after the release. B, kill when two or more different operators ask in the release. C, owner's own number and window.
- **Recommendation:** A. The brief states the kill in those words and gives no number; choosing a count would invent one.
- **Answer:** Decision (success): A. Kill on any operator question about the running build after the release (decision comment on MAN-1005).

## manifest

```json
{
  "id": "INIT-MANDATE-7C93A7",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "operator-reads-running-build", "actor": "sandbox service operator"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["operator-reads-running-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "version-endpoint", "jobs": ["operator-reads-running-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "the running version (release tag) in the health answer", "who": "every caller of the health answer, including people who did not enter the operator role", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "after one release, in each environment, every operator who takes part reads the running version from the health answer on the first try; counted by hand in the walk-through notes; per environment, not pooled", "q": "Q3"},
    {"for": "kill", "value": "after one release, any operator question about which build runs, recorded in the walk-through notes", "q": "Q4"}
  ],
  "parked": [
    {"check": "C6", "fact": "the health answer carries the running version and is reachable in every environment", "who": "mandate-sandbox-devs (service team, per the service catalogue)", "by": "prd gate", "if_no": "shape health-field cannot meet the success line in the environments where it is not reachable; the shape goes back to the owner before the PRD is written"},
    {"check": "C7", "fact": "the list of environments and of walk-through operators that \"every\" refers to", "who": "mandate-sandbox-devs and mandate-pe (service teams, per the service catalogue)", "by": "prd gate", "if_no": "the success line counts only the environments named in the walk-through notes, and the PRD says so"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "asked", "q": "Q2"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q4"},
    "C7": {"verdict": "asked", "q": "Q3"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"], "question": "Which shape shows operators the running build?",
     "scenario": "Operators cannot tell which build runs; the shape decides the exposure and kill questions.",
     "options": [
       {"id": "A", "text": "One more field in the existing health answer (the brief's shape)", "pros": "Operators already read it; first-try read; no new endpoint", "cons": "Every caller of health sees the version (Q2)"},
       {"id": "B", "text": "A separate version endpoint", "pros": "Health answer unchanged; own access rule possible", "cons": "Second place to learn; the brief rules out a new endpoint"},
       {"id": "C", "text": "No build; operators read the build from release notes or deploy log", "pros": "No change in the service; no new exposure", "cons": "The service gives no answer; operators keep asking"}
     ],
     "recommendation": "A — operators already read the health answer, so one more field gives the answer on the first try; B adds a second place; C leaves the service silent.",
     "answer": "A — One more field in the existing health answer (the brief's shape). Decision comment on MAN-1002."},
    {"id": "Q2", "checks": ["C4"], "question": "Accept that anyone who can reach health sees the running version?",
     "scenario": "Shape A shows the version to every caller of health, not only operators; the brief rules out an auth change.",
     "options": [
       {"id": "A", "text": "Accept: the version shows to every caller of health", "pros": "Matches the brief (no auth change); the value is a release tag, not personal data", "cons": "Outsiders learn which release runs"},
       {"id": "B", "text": "Reject: show the version to operators only", "pros": "Nothing new reaches outsiders", "cons": "Needs an access rule or auth change the brief rules out"},
       {"id": "C", "text": "Accept in part: show the field only where health is not reachable from outside", "pros": "Limits exposure where it matters most", "cons": "Breaks success in every environment where hidden; no environment list exists"}
     ],
     "recommendation": "A — the brief rules out an auth change, and the version identifies no person; the exposure is recorded, not hidden.",
     "answer": "A — Accept that the running version shows to every caller of health. No auth change. Decision comment on MAN-1003."},
    {"id": "Q3", "checks": ["C7"], "question": "How is success counted, and what threshold counts as success?",
     "scenario": "The brief names the outcome (first try, every environment, one release) but not the count or where it lands.",
     "options": [
       {"id": "A", "text": "Count by hand in the walk-through: every operator, every environment, first try, one release", "pros": "Counts the outcome the brief names; no new data flow", "cons": "Small sample; relies on a walk-through"},
       {"id": "B", "text": "Count by telemetry: share of health answers carrying the version over one release", "pros": "Continuous; covers every environment", "cons": "New data flow; a proxy, not first try"},
       {"id": "C", "text": "Owner's own count, threshold and place, in own words", "pros": "Fits a measure neither A nor B describes", "cons": "Owner writes it"}
     ],
     "recommendation": "A — it counts the outcome the brief names, adds no data flow; B is a proxy that needs a new log of health calls.",
     "answer": "A — Count by hand in the walk-through, with the threshold set per environment, not pooled: in each environment every operator who takes part reads the running version on the first try. Decision comment on MAN-1004."},
    {"id": "Q4", "checks": ["C6"], "question": "What counts as \"still asks\" for the kill?",
     "scenario": "The brief says kill if operators still ask which build runs after one release; it gives no count.",
     "options": [
       {"id": "A", "text": "Kill on any operator question about the running build after the release", "pros": "Matches the brief's words; simple to check in the notes", "cons": "One stray question withdraws a feature that works for most operators"},
       {"id": "B", "text": "Kill when two or more different operators ask in the release", "pros": "Tolerates one stray question", "cons": "A count the brief does not give; lets one operator's miss pass"},
       {"id": "C", "text": "Owner's own number and window, in own words", "pros": "Fits a test neither A nor B describes", "cons": "Owner writes it"}
     ],
     "recommendation": "A — the brief states the kill in those words; choosing a count would invent one.",
     "answer": "A — Kill on any operator question about the running build after the release. Decision comment on MAN-1005."}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
