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

# INIT-MANDATE-62E17C — Show the running version in the health answer

## problem

Operators of `mandate-sandbox-svc` cannot tell which build is running. The health answer says only that the service is up. The verify walk 6383cd05 found this (brief, MAN-1910).

## job

Tell which build of the sandbox service is running, from the service itself, without asking anyone. Shapes considered (decided in Q1):

- The release tag the service was built from, as one more field in the existing health answer. **Chosen** (Q1 A).
- A separate version answer at its own address. Not chosen: a second place to look, against the first-try read.
- The release tag written to the startup log only. Not chosen: the operator must reach the logs, and the brief names the health answer.
- No change in the service; the build read from the release record. Not chosen: the operator must already know where the release record is, which is the gap the brief describes.

## users

Operators of `mandate-sandbox-svc`, who read the health answer to learn which build runs.

## actors

- **Operator:** reads the running release tag from the health answer, on the first try.
- **Release process:** supplies the release tag the service was built from. The spike (see § kill-assumption) checks that the running service can read it in every environment.
- **Any caller who can reach the health answer:** reads the same field, since the brief adds no auth (Q2 A).

## outcome

An operator reads the running release tag from the health answer on the first try, in every environment, within one release (brief, MAN-1910). One field is added to the existing health answer; nothing else changes.

## out-of-scope

- A new endpoint (brief: "No new endpoint").
- Any change to stored data (brief: "no data change").
- Any change to authentication (brief: "no auth change").
- Build facts beyond the release tag, such as commit or build time. The brief asks for the release tag only.
- A history of past builds.

## non-goals

Load-bearing exclusions, from the brief:

- **No new endpoint.** The field goes in the health answer operators already read.
- **No data change.** The tag is read from the build; nothing new is stored.
- **No auth change.** Anyone who reaches the health answer today can read the field (Q2 A).

## success-measure

- **Actor:** an operator of `mandate-sandbox-svc`.
- **Counted:** each environment's first read of the running release tag from the health answer, without help.
- **Threshold:** every environment passes on the first try (Q3 A).
- **Window:** within one release after this ships.
- **Where the count lands:** the verify walk for 6383cd05. Counted by hand; no new data flow for counting.

## why-now

A trigger exists: the verify walk 6383cd05 found that operators cannot tell which build runs. The brief gives no date. If nothing ships, the harm is low and falls on operators, who keep not knowing which build runs.

## kill-assumption

Fails if the running service cannot show the release tag it was built from in every environment, or if any operator still asks which build runs after one release (Q3 A).

Evidence status of the main claim: **assumed**. Nobody has checked that the service can read its own release tag in each environment. The brief names no list of environments; the spike lists them.

Checkable fact: whether the running service can read the release tag it was built from, in every environment. It is checked by a spike in `docs/spike/INIT-MANDATE-62E17C.md` before the prd gate. If the spike shows the service cannot read it in some environment, the shape goes back to the Senior Product Manager before a PRD is written.

## adjacent

None. The live PRDs touch no line this change touches. `docs/prd/INIT-MANDATE-009.md` says the service "has a health check", a fact, and sets no constraint on its answer. `docs/prd/INIT-MANDATE-001.md` is a different product.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job, stated without the brief's solution words: tell which build runs |
| C2 Why now | settled | Trigger: verify walk 6383cd05 found the gap. Harm if nothing ships: low, to operators |
| C3 Solution vs job fork | asked (Q1) | Four shapes; the Senior Product Manager chose the health-answer field (A) |
| C4 Actors can act | asked (Q2) | The tag reaches any caller of the health answer; the Senior Product Manager accepted it (A) |
| C5 Adjacent PRDs and non-goals | settled | No live PRD line is touched (see § adjacent) |
| C6 Kill assumption | asked (Q3) | Kill threshold is the brief's words; main claim assumed; spike before the prd gate |
| C7 Success measurable | asked (Q3) | Count, threshold, window and place of the count all given (see § success-measure) |

## questions

Each question was raised on its own child issue, assigned to the Senior Product Manager. Answers are quoted below as given.

### Q1 of 3 — Which shape shows the running build? (checks: C3) — MAN-1912

Options:

- **A.** Show the release tag as one more field in the existing health answer. Pros: operators already read that answer; one read; no new endpoint, no auth change. Cons: every caller of the health answer sees the tag (see Q2).
- **B.** A separate version answer at its own address. Pros: build facts kept apart from up/down. Cons: a second place to look.
- **C.** The release tag written into the startup log only. Pros: health answer unchanged. Cons: operators must reach the logs.
- **D.** No change in the service; the build read from the release record. Pros: nothing to change in the service. Cons: the operator must know where the release record is.

Recommendation: **A**. It is the one place an operator already reads, with one read and no new endpoint.

Answer (Senior Product Manager, MAN-1912): **A**. "Show the release tag as one more field in the existing health answer." Reason given: operators already read the answer; no new endpoint and no auth change; reversible.

### Q2 of 3 — Who may see the release tag? (checks: C4) — MAN-1913

Options:

- **A.** Accept: every caller of the health answer sees the release tag, as they see the up/down answer. Pros: matches the brief; operators need nothing extra. Cons: a caller outside operators learns which release runs.
- **B.** Reject: the tag stays out of what an outside caller sees. Pros: nothing new visible outside. Cons: needs an auth change the brief rules out, so Q1 must change too.

Recommendation: **A**. The brief asks for the tag in the existing answer with no auth change, and a release tag names a release, not a person.

Answer (Senior Product Manager, MAN-1913): **A**. "Every caller of the health answer of `mandate-sandbox-svc` may see the release tag it was built from." Condition given: the tag is non-personal and goes to no third party. The tag travels only in the reply to the caller's own request, so it is not a data flow beyond the request; `data_flows` is empty and the visibility is declared as the exposure. The condition holds: the tag is non-personal (it names a release, not a person) and goes to no third party. If the PRD adds any flow beyond the reply, the answer goes to the Product Lead as an escalation.

### Q3 of 3 — What counts as success and kill? (checks: C6, C7) — MAN-1914

Options:

- **A.** Use the brief's words as the thresholds. Success: a first-try read passes in every environment within one release, counted in the verify walk for 6383cd05. Kill: any operator still asks which build runs after that release. Pros: follows the brief; no invented number. Cons: strict; one such ask after the release kills the shape.
- **B.** Counted: success is every environment's first-try read passing in the verify walk; kill is asks counted over one release, with a count the PM gives. Pros: a number the walk can check. Cons: needs the PM's number before the outline can be written.

Recommendation: **A**. The brief states both lines in words, and B needs a number nobody has given.

Answer (Senior Product Manager, MAN-1914): **A**. "Use the brief's words as the thresholds, with the count landing in the verify walk for 6383cd05." No number set.

## manifest

```json
{
  "id": "INIT-MANDATE-62E17C",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "tell-running-build", "actor": "operator of mandate-sandbox-svc"}
  ],
  "shapes": [
    {"name": "health-field", "jobs": ["tell-running-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "version-answer", "jobs": ["tell-running-build"], "verdict": "not-chosen"},
    {"name": "startup-log-line", "jobs": ["tell-running-build"], "verdict": "not-chosen"},
    {"name": "release-record-only", "jobs": ["tell-running-build"], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "release tag the service was built from, shown on the health answer", "who": "any caller who can reach the health answer, not only operators", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "success", "value": "every environment: operator reads the running release tag from the health answer on the first try, within one release; counted in the verify walk for 6383cd05", "q": "Q3"},
    {"for": "kill", "value": "any operator still asks which build runs after one release; counted in the verify walk for 6383cd05", "q": "Q3"}
  ],
  "parked": [],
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
      "question": "Which shape shows the running build?",
      "scenario": "Operators cannot tell which build runs; the health answer says only that the service is up.",
      "options": [
        {"id": "A", "text": "Show the release tag as one more field in the existing health answer", "pros": "operators already read it; one read; no new endpoint, no auth change", "cons": "every caller of the health answer sees the tag (Q2)"},
        {"id": "B", "text": "A separate version answer at its own address", "pros": "build facts kept apart from up/down", "cons": "a second place to look"},
        {"id": "C", "text": "The release tag written into the startup log only", "pros": "health answer unchanged", "cons": "operators must reach the logs"},
        {"id": "D", "text": "No change in the service; the build read from the release record", "pros": "nothing to change in the service", "cons": "operator must know where the release record is"}
      ],
      "recommendation": "A — the one place an operator already reads, with one read and no new endpoint",
      "answer": "A — Show the release tag as one more field in the existing health answer (Senior Product Manager, MAN-1912)"
    },
    {
      "id": "Q2",
      "checks": ["C4"],
      "question": "Who may see the release tag?",
      "scenario": "The health answer is readable by anyone who can reach it; the brief adds no auth.",
      "options": [
        {"id": "A", "text": "Accept: every caller of the health answer sees the release tag", "pros": "matches the brief; operators need nothing extra", "cons": "a caller outside operators learns which release runs"},
        {"id": "B", "text": "Reject: the tag stays out of what an outside caller sees", "pros": "nothing new visible outside", "cons": "needs an auth change the brief rules out; Q1 must change too"}
      ],
      "recommendation": "A — the brief asks for the tag in the existing answer with no auth change; a release tag names a release, not a person",
      "answer": "A — Every caller of the health answer of mandate-sandbox-svc may see the release tag it was built from (Senior Product Manager, MAN-1913). Condition: non-personal, no third party."
    },
    {
      "id": "Q3",
      "checks": ["C6", "C7"],
      "question": "What counts as success and kill?",
      "scenario": "The brief states success and kill in words; no number is given.",
      "options": [
        {"id": "A", "text": "Use the brief's words as the thresholds: success is a first-try read passing in every environment within one release, counted in the verify walk for 6383cd05; kill is any operator still asking which build runs after that release", "pros": "follows the brief; no invented number", "cons": "strict; one such ask after the release kills the shape"},
        {"id": "B", "text": "Counted thresholds: success is every environment's first-try read passing in the verify walk; kill is asks counted over one release, with a count the PM gives", "pros": "a number the walk can check", "cons": "needs the PM's number before the outline can be written"}
      ],
      "recommendation": "A — the brief states both lines in words, and B needs a number nobody has given",
      "answer": "A — Use the brief's words as the thresholds, with the count landing in the verify walk for 6383cd05 (Senior Product Manager, MAN-1914)"
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
