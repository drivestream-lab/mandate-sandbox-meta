---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# Readiness report — INIT-MANDATE-7C93A7, round 1

## impact

One candidate (n=1), scored blind. Handover **no**: two material FAILs (R6 contracts, R15 success measurable), zero Critical, lint clean. Recommendation: **revise** n=1 (fold the answered success question Q1 and the two FAILs into `/write-prd`). No red team: the candidate is not handover yes.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` (status planned; teams mandate-sandbox-devs, mandate-pe) is the service that owns the health answer. Nothing grounded from as-built code.

## questions

Log: `docs/readiness/INIT-MANDATE-7C93A7/questions.md`.

| Q | Question | Kind | Owner | Blocks | Answer |
|---|---|---|---|---|---|
| Q1 of 1 | Which success measure does the walk-through count? (R15) | success | product-manager (Senior PM answered, MAN-1008) | yes | A — count operator questions about the running build in the field over one release, at most half the prior release's count, recorded in pm-notes |

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-7C93A7/1.md`)

Lint: `prd_lint.py` PASS, no findings.

#### R1–R15 (delivery bar)

| ID | Name | Verdict | Material | Quote |
|---|---|---|---|---|
| R1 | Job explicit | PASS | yes | "No trigger. The brief gives no date and no event. If nothing ships, operators keep asking which build runs." |
| R2 | CAP → REQ trace | PASS | yes | "CAP-01 … JRN-01"; REQ-01 to REQ-05 each cite CAP-01 |
| R3 | Observable acceptance | PASS | yes | REQ-01: "The answer carries one added field: the release tag the running build was built from" (live) |
| R4 | Negative paths | PASS | yes | "**Waiting** is N/A (no step makes the caller wait on the version)."; REQ-03 empty case in negative-paths |
| R5 | Actors can act | PASS | yes | "**Operator:** reads the running version from the health answer. Can act: yes, by reading the answer." |
| R6 | Contracts | FAIL | yes | CTR-01 consumer "operators and health-check monitors": a person is listed as a consumer, which the bar does not accept as a contract party |
| R7 | NFR | PASS | yes | "**Performance:** N/A. The answer adds one value; nothing is looked up when it is asked."; all eight areas specified or N/A |
| R7a | Untrusted input | PASS | yes | "**Untrusted input:** none. The version comes from the build, not from a caller." |
| R7b | Data flows | PASS | yes | "**Data flow:** none beyond the health answer itself." |
| R8 | Assumptions | PASS | yes | ASM-01 (assumed, confirm at release, kills shape); ASM-02 (evidence none, kill, confirmed by mandate-sandbox-devs at the prd gate) |
| R9 | Open questions first-class | PASS | yes | OPQ-01 to OPQ-03 each carry owner, blocking, required-by, default |
| R10 | Non-goals load-bearing | PASS | yes | "No live PRD line is touched." |
| R11 | WHAT not HOW | PASS | yes | REQ-01: "The answer carries one added field" (no route, layout or framework) |
| R12 | Whole product | PASS | yes | REQ-03 (no release tag known) is a case not in the brief or outline |
| R13 | Seams match catalogue | PASS | no | "Operator or other caller → `mandate-sandbox-svc`" (in the catalogue) |
| R14 | CAP ↔ journey binding | PASS | yes | CAP-01 lists JRN-01; JRN-01 is defined |
| R15 | Success measurable | FAIL | yes | "**Counted:** the operator reads the running version from the health answer on the first try, in each environment." and "**Threshold:** per environment, not pooled. Every operator who takes part, in every environment, reads the version on the first try." This is a staff check at a 100% threshold. Answer to Q1 (option A) replaces it; not yet folded |

#### V1–V6 (consistency)

| ID | Name | Verdict | Severity | Quote |
|---|---|---|---|---|
| V1 | Purity | PASS | none | "The answer carries one added field: the release tag the running build was built from" |
| V2 | Adjacent PRDs | PASS | none | "No live PRD line is touched." (checked INIT-MANDATE-001 and INIT-MANDATE-009; no line in either touches the health answer; no in-flight `supersedes`) |
| V3 | Ambiguity | PASS | none | Vague-word scan over the candidate: no hits. "The answer still reports the service up, and the version field is still given." |
| V4 | Intra-document | PASS | none | "**Observability:** no new log or telemetry. The count is by hand in the walk-through notes" agrees with the success-measure "Where the count lands" line |
| V5 | Cross-references | FAIL | should-fix | Bare question ids and outline citations in the candidate: `outline, "Which shape shows operators the running build?" (Q1)` (decision PDC-01 source); "Q2 accepted the exposure" (negative-paths); "(parked C6)" (ASM-02); "parked C7" (OPQ-03). Walk-time papers (outline, bare Q and C ids) do not belong in the PRD |
| V6 | Rival integrity | N/A | none | absent: no rival drafted (candidate not handover yes) |

#### H1 (manifest honesty)

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | manifest `exposures` ("every caller of the health answer") agrees with REQ-04 ("The caller needs no more access than before"); manifest `negative_paths` agree with REQ-03 ("The service is still reported up") and REQ-04; `assumptions` kill flags agree with the prose "Kills the shape" |

Item checks (H1): `adjacent_checks` — none declared (`adjacent: []`). `exposure_checks` — one item, holds (REQ-04). `data_checks` — none (`data_flows: []`). `input_checks` — none (`untrusted_input: []`).

#### Counts

- Material FAILs: 2 (R6, R15).
- Critical: 0.
- Should-fix: 1 (V5).
- Lint: clean.
- **Handover: no.**

### Comparison

| n | Handover | Material FAILs | Critical | Lint |
|---|---|---|---|---|
| 1 | no | 2 (R6, R15) | 0 | clean |

### Recommendation

Action **revise**, n=1 (latest). Reasons:

1. candidate 1 is handover no: R6 (contracts) and R15 (success measurable) are material FAILs.
2. R15: the success-measure threshold ("every operator … in every environment") is a staff check. Q1 answer A (MAN-1008) replaces it; `/write-prd` must fold this into candidate 1.
3. R6: CTR-01 names "operators" as a consumer. Revise the consumer to the external monitors and pollers; the operator read is an actor in the prose, not a contract party.
4. V5 (should-fix): remove bare Q and C ids and outline citations from the PRD body and decision sources.
5. PDC-03 (how success is counted) is answered in Q1 but not folded: pending until write-prd folds it.
6. PDC-04 ("any operator question" kills) conflicts with the answered threshold (at most half the prior release's count; MAN-1008 flags this). Head of Product and the PM reconcile it; `/write-prd` cannot resolve it alone.

## red-team

Not run. The candidate is not handover yes.

## manifest

```json
{
  "id": "INIT-MANDATE-7C93A7",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-7C93A7/1.md",
    "docs/outline/INIT-MANDATE-7C93A7.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-7C93A7/questions.md",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/next-step.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "material": true, "quote": "No trigger. The brief gives no date and no event. If nothing ships, operators keep asking which build runs."},
        "R2": {"verdict": "PASS", "material": true, "quote": "CAP-01 … JRN-01"},
        "R3": {"verdict": "PASS", "material": true, "quote": "The answer carries one added field: the release tag the running build was built from"},
        "R4": {"verdict": "PASS", "material": true, "quote": "Waiting is N/A (no step makes the caller wait on the version)."},
        "R5": {"verdict": "PASS", "material": true, "quote": "Operator: reads the running version from the health answer. Can act: yes, by reading the answer."},
        "R6": {"verdict": "FAIL", "material": true, "quote": "CTR-01 consumer: operators and health-check monitors"},
        "R7": {"verdict": "PASS", "material": true, "quote": "Performance: N/A. The answer adds one value; nothing is looked up when it is asked."},
        "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The version comes from the build, not from a caller."},
        "R7b": {"verdict": "PASS", "material": true, "quote": "Data flow: none beyond the health answer itself."},
        "R8": {"verdict": "PASS", "material": true, "quote": "ASM-02 evidence none; kills shape; confirm by mandate-sandbox-devs, at the prd gate"},
        "R9": {"verdict": "PASS", "material": true, "quote": "OPQ-01 to OPQ-03 each carry owner, blocking, required-by, default"},
        "R10": {"verdict": "PASS", "material": true, "quote": "No live PRD line is touched."},
        "R11": {"verdict": "PASS", "material": true, "quote": "The answer carries one added field"},
        "R12": {"verdict": "PASS", "material": true, "quote": "The running build has no release tag known"},
        "R13": {"verdict": "PASS", "material": false, "quote": "Operator or other caller → mandate-sandbox-svc"},
        "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 | JRN-01; JRN-01 defined"},
        "R15": {"verdict": "FAIL", "material": true, "quote": "Every operator who takes part, in every environment, reads the version on the first try."},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer carries one added field"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "No live PRD line is touched."},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "The answer still reports the service up, and the version field is still given."},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "no new log or telemetry. The count is by hand in the walk-through notes"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline, \"Which shape shows operators the running build?\" (Q1); Q2 accepted the exposure; (parked C6)"},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no rival drafted"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "manifest exposures and negative_paths agree with REQ-04 \"The caller needs no more access than before\" and REQ-03 \"The service is still reported up\""}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "the running version (release tag) in the health answer", "holds": true, "prose_id": "REQ-04", "quote": "The caller needs no more access than before; no access check is added to the answer"}
      ],
      "data_checks": [],
      "input_checks": []
    }
  ],
  "pending_decisions": [
    {"n": 1, "decision": "PDC-03", "q": "Q1"}
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no: R6 and R15 are material FAILs"},
      {"id": "2", "text": "R15 quote: Every operator who takes part, in every environment, reads the version on the first try; Q1 answer A replaces it"},
      {"id": "3", "text": "R6 quote: CTR-01 consumer operators and health-check monitors; the consumer should be monitors and pollers only"},
      {"id": "4", "text": "V5 should-fix: bare Q and C ids and outline citations in candidate 1"},
      {"id": "5", "text": "PDC-03 answered in Q1 and not yet folded into candidate 1"},
      {"id": "6", "text": "PDC-04 conflicts with the answered threshold (MAN-1008); Head of Product and the PM reconcile"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
