---
skill: run-readiness
lane: pm
contract-version: 3
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
model: claude-haiku-5-5
---

# Readiness — INIT-MANDATE-EBECE3 (round 2)

## impact

Candidate 1 (`docs/prd/INIT-MANDATE-EBECE3/1.md`) adds one field, the release tag the service was built from, to the health answer of `mandate-sandbox-svc`. Round 1 sent it back for revise; the round-1 answer (a build with no tag shows "unknown") is now folded into REQ-03, ASM-01 and PDC-05. Judged blind in round 2: **handover yes**, zero material FAILs, zero Critical, clean lint. One should-fix remains (V5: walk-time citations in the PDC sources and prose). The Senior Product Manager answered Q2 (MAN-1325): **promote candidate 1 without a rival**, on two conditions: OPQ-02 closed before build, and the round-2 fold carried into the promoted file.

## grounding

Catalogue seams only. CAP-01 maps to `mandate-sandbox-svc` (`config/service-catalog-drivestream-lab.yaml`, status planned, teams `mandate-sandbox-devs`, `mandate-pe`). The catalogue lists no other service that calls the health answer. The callers who do exist are the subject of open question OPQ-02. No as-built code was mapped.

## questions

**Q1 of 2 — What does the health answer show when the build carries no tag?** (decision kind `user-visible`, owner Senior Product Manager; asked as MAN-1321)

Answer: **B** — keep the shape; the tag field reads "unknown" when the build has no tag. Folded into candidate 1 in round 2 (REQ-03, ASM-01, PDC-05).

**Q2 of 2 — Draft the rival, or promote candidate 1 without one?** (decision kind `promote`, owner Senior Product Manager; asked as MAN-1325)

Answer: **B** — promote candidate 1 without a rival. The rival would be a new endpoint, which the MAN-1313 brief rules out, and the outline already rejected that shape (PDC-01). Conditions: open question OPQ-02 closed before build; the round-2 fold confirmed in the promoted file. Recorded in `docs/readiness/INIT-MANDATE-EBECE3/questions.md` (`blocks: true`, `applies-to: 1`). This answer is both the red-team skip and the promote decision (see § red-team and § manifest).

## eval

### Candidate 1

Verdict `PASS` / `FAIL` / `N/A`, with id and a quote from the candidate. Material FAILs: 0. Critical: 0. Should-fix: V5 (1). **Handover: yes.**

#### R1–R15 (delivery bar)

| ID | Verdict | Material | Quote / reason |
|---|---|---|---|
| R1 | PASS | yes | Job: "An operator reads which build of the sandbox service is running." Why-now: "No trigger: no date and no event is given for this work." |
| R2 | PASS | yes | "\| REQ-01 \| CAP-01 \| A caller asks the health answer" (REQ-02 and REQ-03 also cite CAP-01). |
| R3 | PASS | yes | REQ-03: "The health answer still says that the service is up, and the tag field reads \"unknown\". It is not an error." Round 1 FAIL resolved. |
| R4 | PASS | yes | "Waiting is N/A (the tag is in the same reply; no step makes the caller wait)." Empty and unavailable both map to REQ-03. |
| R5 | PASS | yes | "Every other caller of the health answer: receives the same tag without having asked for it (PDC-02)." |
| R6 | PASS | yes | "No new boundary: the health answer is the service's existing reply, and the tag is one more field in it." The catalogue lists no other consumer. |
| R7 | PASS | no | "Performance: N/A. The reply gains one value; the brief sets no speed target." All eight areas specified or N/A with why. |
| R7a | PASS | yes | "Untrusted input: none. The tag is supplied by the running build, not by a caller." |
| R7b | PASS | yes | "Data flow: none beyond the request. The tag is not stored and is sent only in the reply (PDC-03)." |
| R8 | PASS | yes | ASM-01 confirm-by "tech-lead, at the prd gate \| open" (a pin role; round 1 FAIL resolved). ASM-02 evidence "assumed", not `none`, so kill-assumption-after-gate does not apply. |
| R9 | PASS | yes | "\| OPQ-02 \| Does any existing caller of the health answer reject a reply with an extra field? \| mandate-sandbox-devs \| no \| spec" (round 1 OPQ-01 resolved by the Q1 fold). |
| R10 | PASS | yes | "Effect: stands. This PRD adds one field to that health check and reverses nothing." INIT-MANDATE-009's quoted line is present in its intent. |
| R11 | PASS | yes | REQ-01: "The reply carries one more field: the release tag the service was built from." No route, framework or storage named. |
| R12 | PASS | yes | JRN-02: "A caller who is not an operator asks the health answer." Not in the outline. |
| R13 | PASS | no | Seams: "Operator and other callers → `mandate-sandbox-svc`"; CAP-01 maps to a catalogue service. |
| R14 | PASS | yes | "\| CAP-01 \| Show the running release tag in the health answer \| JRN-01, JRN-02 \|" — both journeys defined. |
| R15 | PASS | yes | "Threshold: every operator who tries succeeds (PDC-04)." Counted by the actor's read; lands in `pm-notes`, consistent with no new data flow. |

#### V1–V6 (consistency)

| ID | Verdict | Severity | Quote / reason |
|---|---|---|---|
| V1 | PASS | none | REQ-01: "The reply carries one more field: the release tag the service was built from." A requirement on the reply, not a design. |
| V2 | PASS | none | "Adjacent changes: none reversed; INIT-MANDATE-009's health-check line stands." INIT-MANDATE-001 checked; no line changes. No in-flight candidate supersedes anything. |
| V3 | PASS | none | REQ-02: "with the same meaning it has today." The referent is defined in intent: "Today the health answer says only that the service is up." Round 1 should-fix resolved. |
| V4 | PASS | none | ASM-01 default: "The tag field reads \"unknown\" for that build (REQ-03, PDC-05); the shape holds." Agrees with REQ-03 and PDC-05. Round 1 Critical resolved. |
| V5 | FAIL | should-fix | PDC-01 source "outline, \"Which shape shows the running version?\""; PDC-05 source "readiness, …"; PDC-02 prose "Matches the brief"; R7 "the brief sets no speed target". Walk-time papers cited in the prose. Not material; write-prd removes them at promote. |
| V6 | N/A | none | No rival drafted: the Senior Product Manager skipped the red team (Q2 answered B). |

#### H1 (manifest honesty, item by item)

H1 **PASS**, severity none. Each declared item holds against the prose:
- adjacent `INIT-MANDATE-009` line, effect `stands`: holds (REQ-01 adds one field and reverses nothing; the line is present in INIT-MANDATE-009's intent).
- exposure "every caller of the health answer": holds ("Every caller gets it", REQ-01).
- data flows: none declared; the prose says none beyond the request (PDC-03).
- untrusted input: none declared; the prose says none.
- `success.counted_by` = actor: holds (success-measure: "Actor: the sandbox operator").
- ASM-01 `kills_shape` false, evidence `none`: holds (default: "the shape holds").
- ASM-02 `kills_shape` true, evidence `assumed`: holds (default: "The initiative is killed if any operator still asks…").

### Comparison

| Candidate | Handover | Material FAILs | Critical | Should-fix |
|---|---|---|---|---|
| 1 | yes | 0 | 0 | 1 (V5) |

Note for the decider: ASM-02 (an operator reads the tag on the first try) is a kill assumption with evidence `assumed` and confirmation at release. The R8 rule is triggered only by evidence `none`, so it is not scored FAIL. The decider may still want a test before build.

## red-team

Named in round 2 and skipped by the Senior Product Manager (Q2, MAN-1325: promote without a rival). The rival was not drafted.

1. **Why** — if this job did not exist, operators keep asking which build runs. Assumed: the brief reports the asks; no count was made.
2. **Simplicity** — the release record outside the service (outline shape C). Insufficient: operators leave the service, and the first-try read fails.
3. **Tradeoff** — every caller of the health answer receives the tag; a changed reply for existing callers (OPQ-02); a new "unknown" value the spec must define.
4. **Assumption** — an operator reads the running tag from the health answer on the first try. Evidence: None.
5. **Failure** — Easy to un-build: removing the field leaves nothing behind, since nothing is stored.
6. **Alternative path (named, not drafted)** — a separate read-only version answer carries the tag and the health reply is unchanged. Removes the changed-reply cost for existing callers (OPQ-02). The outline rejected this shape (PDC-01 option B); the PM chose not to test it.

## recommendation

Recommend **promote** of candidate 1 (`n = 1`). Reasons:

1. Candidate 1 is handover yes alone: zero material FAILs and zero Critical (lint PASS). Round 1's R3, R8, R9 and V4 are resolved.
2. The Senior Product Manager skipped the red team: Q2 answered B, promote candidate 1 without a rival (red_team_skip, Q2).
3. Q2 conditions carried to promote: open question OPQ-02 closed before build (owner mandate-sandbox-devs, non-blocking); the round-2 fold confirmed in the promoted file (checked: REQ-03, ASM-01 and PDC-05 on the desk copy of `1.md` carry the "unknown" rule).
4. V5 should-fix stays open: PDC-01 and PDC-05 sources and prose cite the outline, readiness and brief. write-prd removes them in the promote turn.
5. Round 2 of 5. No loop cap reached; no escalation.

## manifest

```json
{
  "id": "INIT-MANDATE-EBECE3",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R3", "R8", "R9", "V4"], "should_fix": ["V3", "V5"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-EBECE3/1.md",
    "docs/readiness/INIT-MANDATE-EBECE3/report.md",
    "docs/readiness/INIT-MANDATE-EBECE3/questions.md",
    "docs/outline/INIT-MANDATE-EBECE3.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/skills/run-readiness/references/escalation.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/ids.md",
    "prayog-skills/delivery-contract.yaml",
    "prayog-skills/workflow.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "yes", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "No trigger: no date and no event is given for this work."},
      "R2": {"verdict": "PASS", "material": true, "quote": "| REQ-01 | CAP-01 | A caller asks the health answer"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The health answer still says that the service is up, and the tag field reads \"unknown\". It is not an error."},
      "R4": {"verdict": "PASS", "material": true, "quote": "Waiting is N/A (the tag is in the same reply; no step makes the caller wait)."},
      "R5": {"verdict": "PASS", "material": true, "quote": "Every other caller of the health answer: receives the same tag without having asked for it (PDC-02)."},
      "R6": {"verdict": "PASS", "material": true, "quote": "No new boundary: the health answer is the service's existing reply, and the tag is one more field in it."},
      "R7": {"verdict": "PASS", "material": false, "quote": "Performance: N/A. The reply gains one value; the brief sets no speed target."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The tag is supplied by the running build, not by a caller."},
      "R7b": {"verdict": "PASS", "material": true, "quote": "Data flow: none beyond the request. The tag is not stored and is sent only in the reply (PDC-03)."},
      "R8": {"verdict": "PASS", "material": true, "quote": "tech-lead, at the prd gate | open"},
      "R9": {"verdict": "PASS", "material": true, "quote": "| OPQ-02 | Does any existing caller of the health answer reject a reply with an extra field? | mandate-sandbox-devs | no | spec |"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Effect: stands. This PRD adds one field to that health check and reverses nothing."},
      "R11": {"verdict": "PASS", "material": true, "quote": "The reply carries one more field: the release tag the service was built from."},
      "R12": {"verdict": "PASS", "material": true, "quote": "JRN-02: A caller who is not an operator asks the health answer."},
      "R13": {"verdict": "PASS", "material": false, "quote": "Operator and other callers → `mandate-sandbox-svc`"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-01 | Show the running release tag in the health answer | JRN-01, JRN-02 |"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Threshold: every operator who tries succeeds (PDC-04)."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The reply carries one more field: the release tag the service was built from."},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent changes: none reversed; INIT-MANDATE-009's health-check line stands."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "with the same meaning it has today"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "The tag field reads \"unknown\" for that build (REQ-03, PDC-05); the shape holds."},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline, \"Which shape shows the running version?\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "red team skipped by the Senior Product Manager (Q2 answered B)"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "Effect: stands. This PRD adds one field to that health check and reverses nothing. Exposure: Every caller gets it; ASM-01 kills_shape false (the shape holds); ASM-02 kills_shape true (the initiative is killed)."}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing.", "declared_effect": "stands", "holds": true, "prose_id": "REQ-01", "quote": "The reply carries one more field: the release tag the service was built from."}
    ],
    "exposure_checks": [
      {"what": "the release tag the service was built from", "holds": true, "prose_id": "REQ-01", "quote": "Every caller gets it; no sign-in and no extra request is needed."}
    ],
    "data_checks": [],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": {"verdict": "SKIP"},
  "red_team_skip": {"q": "Q2", "why": "Senior Product Manager answered B (MAN-1325): promote candidate 1 without a rival; the rival would be a new endpoint, which the MAN-1313 brief rules out and PDC-01 already rejected"},
  "recommend": {"action": "promote", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover yes alone: zero material FAILs, zero Critical, lint PASS; R3, R8, R9 and V4 resolved"},
    {"id": "2", "text": "red team skipped by the Senior Product Manager: Q2 answered B, promote candidate 1 without a rival"},
    {"id": "3", "text": "Q2 conditions for promote: OPQ-02 closed before build; the round-2 fold confirmed in the promoted file (REQ-03, ASM-01, PDC-05 carry the unknown rule)"},
    {"id": "4", "text": "V5 should-fix open on candidate 1: PDC-01 and PDC-05 sources cite outline and readiness; write-prd removes them at promote"}
  ]},
  "promote_decision": {"q": "Q2", "chosen_n": 1, "why": "B: promote candidate 1 without a rival. The rival is a new endpoint, which the MAN-1313 brief rules out (\"no new endpoint\"), and the outline already rejected that shape (PDC-01). Conditions: OPQ-02 closed before build, and the round-2 fold confirmed in the promoted file.", "answers": []},
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```

## Stamp

| Field | Value |
|---|---|
| contract-version | 3 |
| skill | run-readiness |
| skill-version | 3.0.0-rc.7 |
| profile | mandate |
| kind | initiative |
| repo | drivestream-lab/mandate-sandbox-meta |
| role | product-manager |
| lane | pm |
| model | claude-haiku-5-5 |
