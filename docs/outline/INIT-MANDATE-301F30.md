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

# INIT-MANDATE-301F30 — Show the running version in the health answer

## problem

Operators of `mandate-sandbox-svc` cannot tell which build is running. The health answer says only that the service is up. Source: the brief on MAN-2006.

## job

Read which release the running service was built from. The brief's shape (one more field in the existing health answer) is one way to do this job, not the job itself. Shapes considered: `health-field` (chosen, Q1), `version-endpoint` (not chosen: operators must learn a second address, so a first-try read is less likely), `no-build` (not chosen: operators still cannot read the build from the service).

## users

Operators of the sandbox service, who must read the running release on the first try, in every environment.

## actors

- **Sandbox service operator**: reads the release tag from the health answer.
- **Every other caller who can read the health answer today**: also sees the release tag. Accepted as the exposure in Q2.
- **Release & Ops Lead**: confirms the parked fact that the built service can report its release tag, before the prd gate (see kill-assumption).
- **Owner of INIT-MANDATE-009**: corrects the wording of 009's "nothing existing changes" line at its next change. Not scheduled here (Q3).

## outcome

An operator reads the running release (the release tag the service was built from) from the health answer on the first try, in every environment, within one release.

## why-now

Trigger: the verification walk acd91518, which the brief names as the reason to verify. The brief gives no date. If nothing ships, operators keep asking which build runs. Harm: low, to operators.

## out-of-scope

- No new endpoint (brief).
- No data change: no new storage (brief).
- No auth change (brief).
- No change to the other fields of the health answer: the tag is one added field.
- No version display in any user interface.

## non-goals

- A separate version endpoint (Q1, not chosen).
- Restricting the tag to signed-in callers or to internal environments (Q2, not chosen).
- Rewording INIT-MANDATE-009's line in this initiative (Q3: left to 009's owner).

## success-measure

- **Actor**: the sandbox service operator.
- **Counted**: each environment is checked once after the release; the operator reads the running release from the health answer on the first try.
- **Threshold**: all environments must pass (Q5).
- **Window**: within one release.
- **Lands in**: the release notes, counted by hand. No new data flow.

## kill-assumption

**Fails if** one or more operators ask which build runs in the release window after the field ships, counted by hand (Q4). The release window is the release that carries the field, from its ship date until the next release is cut.

**Evidence status of the brief's main claim** (operators cannot tell which build runs): `assumed`. The brief names walk acd91518 but gives no result from it.

**Checkable fact**: the built service can report the release tag it was built from, at run time, in every environment. Parked to the Release & Ops Lead, due by the prd gate. If the answer is no, the `health-field` shape cannot show the tag, and the Product Manager asks the owner again before the PRD is written.

## adjacent

- **INIT-MANDATE-009**, Migration / compatibility: "The service stores nothing today and nothing existing changes." Effect: `amended` (Q3). Accepted: the line covers 009's own notes work; this initiative adds one additive field to the health answer and changes nothing else. The stale wording stays for 009's owner.
- **INIT-MANDATE-001**: no line touched (a different service, fx-api).

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job, stated without the brief's solution words. The health field is one shape (Q1). |
| C2 Why now | settled | Trigger: walk acd91518, named in the brief. No date. Harm low, to operators. |
| C3 Solution vs job | asked (Q1) | Three shapes: `health-field`, `version-endpoint`, `no-build`. Answer A (MAN-2008). |
| C4 Actors can act | asked (Q2) | The tag is visible to every caller who can read health. Answer A (MAN-2009). Declared as one `data_flows` entry: the tag goes in the reply to the caller, basis `not-personal`, no third party. |
| C5 Non-goals and adjacent PRDs | asked (Q3) | INIT-MANDATE-009's migration line is touched. Answer A (MAN-2010). |
| C6 Kill assumption | asked (Q4) | Kill threshold from the brief's "still ask". Answer A (MAN-2011). The checkable fact is parked to the Release & Ops Lead, due by the prd gate. |
| C7 Success measurable | asked (Q5) | Success threshold: all environments, first try, within one release. Answer A (MAN-2012). |

## questions

### Q1 — Which shape does the job? (checks: C3)

Options: A, add the release tag as one field to the existing health answer; B, a separate read-only version endpoint; C, no build, publish the tag in the release notes. Recommendation: A. Why: it meets the first-try read with the smallest change.

**Answer (Senior Product Manager, MAN-2008):** A — Add the release tag as one field to the existing health answer. B adds a second address operators must learn; C leaves the job undone.

### Q2 — May every caller who can read the health answer see the release tag? (checks: C4)

Options: A, accept that every caller who can read the health answer sees the tag; B, show it only to signed-in callers; C, show it only in environments where health is internal. Recommendation: A. Why: the brief rules out an auth change, and the tag is a non-personal build identifier with no third-party recipient.

**Answer (Senior Product Manager, MAN-2009):** A — Accept: every caller who can read the health answer sees the release tag. Condition: the tag is typed as not-personal with no third-party recipient. This outline declares the tag as a data flow to the caller, typed `not-personal` with no third party, so the condition is met.

### Q3 — Does one added health field amend INIT-MANDATE-009's line? (checks: C5)

Options: A, accept as an amendment (009's line covers its own notes work); B, amend 009's line in its own PRD before this one ships; C, take another shape that leaves the health answer alone. Recommendation: A. Why: the change is one field and 009's notes work is not touched.

**Answer (Senior Product Manager, MAN-2010):** A — Accept as an amendment: 009's line stays true for its own work; this initiative adds one field to health. Condition: the field is additive. It is.

### Q4 — What is the kill threshold? (checks: C6)

Options: A, one or more such asks in the release window after it ships; B, three or more such asks in the release window; C, your own number and window. Recommendation: A. Why: it is the brief's own condition, and a single ask is cheap to count.

**Answer (Senior Product Manager, MAN-2011):** A — Kill if one or more operators ask which build runs during the release window after the field ships, counted by hand. The window is the release that carries the field, from its ship date until the next release is cut. The Product Lead may correct the window.

### Q5 — What counts as success, and where is it counted? (checks: C7)

Options: A, each environment checked once after the release, all must pass, counted by hand in the release notes; B, zero operator asks about the running build in the release window; C, your own count, threshold and window. Recommendation: A. Why: it measures the outcome the brief names, from the operator's side, with no new data flow.

**Answer (Senior Product Manager, MAN-2012):** A — Each environment's operator reads the running release from the health answer on the first try within one release; all environments must pass; counted by hand in the release notes.

## manifest

```json
{
  "id": "INIT-MANDATE-301F30",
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
    {"name": "read-build", "actor": "sandbox service operator"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["read-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "version-endpoint", "jobs": ["read-build"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "The service stores nothing today and nothing existing changes.", "effect": "amended", "q": "Q3"}
  ],
  "exposures": [
    {"what": "the release tag, in the reply of the health answer", "who": "every caller who can read the health answer today", "q": "Q2"}
  ],
  "data_flows": [
    {"data": "the release tag, in the reply of the health answer", "to": "message", "who_can_see": "every caller who can read the health answer today", "basis": "not-personal", "third_party": "none", "q": "Q2"}
  ],
  "thresholds": [
    {"for": "kill", "value": "one or more operator asks which build runs in the release window after the field ships, counted by hand", "q": "Q4"},
    {"for": "success", "value": "each environment's operator reads the running release from the health answer on the first try, within one release; all environments; counted by hand in the release notes", "q": "Q5"}
  ],
  "parked": [
    {"check": "C6", "fact": "the built service can report the release tag it was built from, at run time, in every environment", "who": "Release & Ops Lead", "by": "prd gate", "if_no": "the health-field shape cannot show the tag; the Product Manager asks the owner again before the PRD is written"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "asked", "q": "Q2"},
    "C5": {"verdict": "asked", "q": "Q3"},
    "C6": {"verdict": "asked", "q": "Q4"},
    "C7": {"verdict": "asked", "q": "Q5"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"], "question": "Which shape does the job of reading the running build?",
     "scenario": "The brief asks for one field in the existing health answer; two other shapes do the same job.",
     "options": [
       {"id": "A", "text": "Add the release tag as one field to the existing health answer", "pros": "operators already read health; no new endpoint, no data change", "cons": "the tag is shown to every caller who can read health (Q2)"},
       {"id": "B", "text": "A separate read-only version endpoint", "pros": "the health answer stays unchanged", "cons": "operators must learn a second address; a first-try read is less likely"},
       {"id": "C", "text": "No build: publish the release tag in the release notes", "pros": "no code change", "cons": "operators still cannot read it from the service"}
     ],
     "recommendation": "A — it meets the first-try read with the smallest change",
     "answer": "A — Add the release tag as one field to the existing health answer (Senior Product Manager, MAN-2008)"},
    {"id": "Q2", "checks": ["C4"], "question": "May every caller who can read the health answer see the release tag?",
     "scenario": "Under shape A the health answer gains the tag, so anyone who can read health today also sees it; who can read it is not in the brief.",
     "options": [
       {"id": "A", "text": "Accept: every caller who can read the health answer sees the release tag", "pros": "no auth change, as the brief asks", "cons": "a caller learns which release runs"},
       {"id": "B", "text": "Reject: show the tag only to signed-in callers", "pros": "no outside caller sees the release", "cons": "needs an auth change the brief rules out"},
       {"id": "C", "text": "Accept in part: show the tag only in environments where health is internal", "pros": "limits who sees it", "cons": "breaks the every-environment success line"}
     ],
     "recommendation": "A — the brief rules out an auth change, and the tag is a non-personal build identifier with no third-party recipient",
     "answer": "A — Accept: every caller who can read the health answer sees the release tag (Senior Product Manager, MAN-2009). Condition: the tag is not-personal with no third-party recipient; declared as a data flow typed not-personal, so it holds"},
    {"id": "Q3", "checks": ["C5"], "question": "Does one added health field amend INIT-MANDATE-009's \"nothing existing changes\" line?",
     "scenario": "Read literally for the whole service, 009's migration line is no longer true once the health answer gains a field.",
     "options": [
       {"id": "A", "text": "Accept as an amendment: 009's line stays true for its own notes work; this initiative adds one field to health", "pros": "009 is left untouched; one additive field, no data", "cons": "read literally, 009 says nothing existing changes"},
       {"id": "B", "text": "Amend 009's line in its own PRD before this one ships", "pros": "009 stays true for the whole service", "cons": "a change to a live PRD outside this brief; more work before release"},
       {"id": "C", "text": "Take another shape that leaves the health answer alone", "pros": "009's line stays as written", "cons": "the brief's shape is lost; operators cannot read the tag from health"}
     ],
     "recommendation": "A — the change is one field and 009's notes work is not touched",
     "answer": "A — Accept as an amendment (Senior Product Manager, MAN-2010). Condition: the field is additive; it is"},
    {"id": "Q4", "checks": ["C6"], "question": "What is the kill threshold?",
     "scenario": "The brief says kill it if operators still ask which build runs after that release, with no count and no window.",
     "options": [
       {"id": "A", "text": "One or more such asks in the release window after it ships", "pros": "literal to the brief; easy to count by hand", "cons": "one stray question kills a working feature"},
       {"id": "B", "text": "Three or more such asks in the release window", "pros": "tolerates a stray question", "cons": "the number three is not in the brief"},
       {"id": "C", "text": "Your own number and window", "pros": "you set the line", "cons": "no recommendation from the Product Manager"}
     ],
     "recommendation": "A — it is the brief's own condition, and a single ask is cheap to count",
     "answer": "A — Kill if one or more operators ask which build runs in the release window, counted by hand (Senior Product Manager, MAN-2011). Window: the release that carries the field, from its ship date until the next release is cut; the Product Lead may correct it"},
    {"id": "Q5", "checks": ["C7"], "question": "What counts as success, and where is it counted?",
     "scenario": "The brief says success is an operator reading the running version on the first try, in every environment, within one release; it does not say who counts.",
     "options": [
       {"id": "A", "text": "Each environment checked once after the release; all must pass; counted by hand in the release notes", "pros": "no new data flow; matches the brief's words", "cons": "a manual check per environment; the number of environments is not in the brief"},
       {"id": "B", "text": "Zero operator asks about the running build in the release window, counted by hand", "pros": "needs no check", "cons": "absence of asks does not show the first-try read worked"},
       {"id": "C", "text": "Your own count, threshold and window", "pros": "you set it", "cons": "no recommendation from the Product Manager"}
     ],
     "recommendation": "A — it measures the outcome the brief names, from the operator's side, with no new data flow",
     "answer": "A — Each environment's operator reads the running release from the health answer on the first try within one release; all environments must pass; counted by hand in the release notes (Senior Product Manager, MAN-2012)"}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "PDC-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "PDC-03", "kind": "adjacent-change", "source_stage": "outline", "q": "Q3"},
    {"id": "PDC-04", "kind": "success", "source_stage": "outline", "q": "Q4"},
    {"id": "PDC-05", "kind": "success", "source_stage": "outline", "q": "Q5"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
