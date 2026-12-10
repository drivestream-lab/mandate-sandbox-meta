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

# Readiness report — INIT-MANDATE-7C93A7, round 2

## impact

One candidate (n=1), scored blind on its current text (revised after round 1). Handover **yes**: zero material FAILs, zero Critical, `prd_lint.py` clean. One should-fix open (V5). The Senior Product Manager skipped the red team (Q2, option B), so the recommendation is **promote** candidate 1.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc` (status planned) owns the health answer. Nothing grounded from as-built code.

## questions

Log: `docs/readiness/INIT-MANDATE-7C93A7/questions.md`.

| Q | Question | Kind | Owner | Blocks | Answer |
|---|---|---|---|---|---|
| Q1 of 2 | Which success measure does the walk-through count? (R15) | success | Senior Product Manager (MAN-1008, then MAN-1010) | yes | A, as ruled in MAN-1010: zero operator questions about the running build in the field after one release; the kill is the same test (MAN-1005). The "at most half" threshold from MAN-1008 is withdrawn. Q1's recorded answer was amended in this round to match. |
| Q2 of 2 | Draft the rival, or promote without one? | promote | Senior Product Manager (MAN-1012) | yes | B: promote candidate 1 without a rival shape. |

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-7C93A7/1.md`)

Lint: `prd_lint.py` PASS, no findings.

#### R1–R15 (delivery bar)

| ID | Name | Verdict | Material | Quote |
|---|---|---|---|---|
| R1 | Job explicit | PASS | yes | "No trigger. The brief gives no date and no event. If nothing ships, operators keep asking which build runs." |
| R2 | CAP → REQ trace | PASS | yes | "REQ-01 \| CAP-01"; every REQ-01 to REQ-05 cites CAP-01 |
| R3 | Observable acceptance | PASS | yes | REQ-01: "The answer carries one added field: the release tag the running build was built from" (live) |
| R4 | Negative paths | PASS | yes | "**Waiting** is N/A (no step makes the caller wait on the version)."; REQ-03 empty, REQ-04 unauthorized |
| R5 | Actors can act | PASS | yes | "**Operator:** reads the running version from the health answer. Can act: yes, by reading the answer." |
| R6 | Contracts | PASS | yes | "CTR-01 \| mandate-sandbox-svc \| health-check monitors and other pollers" (both services or external systems; no person). Round 1 FAIL fixed |
| R7 | NFR | PASS | yes | "**Performance:** N/A. The answer adds one value; nothing is looked up when it is asked."; all eight areas specified or N/A |
| R7a | Untrusted input | PASS | yes | "**Untrusted input:** none. The version comes from the build, not from a caller." |
| R7b | Data flows | PASS | yes | "**Data flow:** none beyond the health answer itself." |
| R8 | Assumptions | PASS | yes | ASM-02 (evidence none): "mandate-sandbox-devs, at the prd gate", kills shape; ASM-01 (evidence assumed): "product-manager, at release", kills shape |
| R9 | Open questions first-class | PASS | yes | OPQ-01 "\| PM \| no \| spec"; OPQ-02 and OPQ-03 each carry owner, blocking, required-by, default |
| R10 | Non-goals load-bearing | PASS | yes | "No live PRD line is touched." (INIT-MANDATE-001 and INIT-MANDATE-009 checked) |
| R11 | WHAT not HOW | PASS | yes | REQ-01: "The answer carries one added field" (no route, layout, storage or framework) |
| R12 | Whole product | PASS | yes | REQ-03 "The running build has no release tag known" is a case not in the brief or outline |
| R13 | Seams match catalogue | PASS | no | "Operator or other caller → `mandate-sandbox-svc`" (in the catalogue) |
| R14 | CAP ↔ journey binding | PASS | yes | "CAP-01 \| JRN-01"; JRN-01 defined |
| R15 | Success measurable | PASS | yes | "**Counted:** operator questions about the running build, in the field, over one release."; "**Threshold:** zero operator questions (PDC-05)."; destination pm-notes, consistent with NFR Observability. Round 1 FAIL fixed |

#### V1–V6 (consistency)

| ID | Name | Verdict | Severity | Quote |
|---|---|---|---|---|
| V1 | Purity | PASS | none | "The answer carries one added field: the release tag the running build was built from" |
| V2 | Adjacent PRDs | PASS | none | "No live PRD line is touched." INIT-MANDATE-009 describes the existing health check, unchanged here; INIT-MANDATE-001 concerns a different service's browser suggestions |
| V3 | Ambiguity | PASS | none | Vague-word scan over the candidate: no unexplained hits. "The answer still reports the service up, and the version field is still given." |
| V4 | Intra-document | PASS | none | NFR Observability "The count is by hand, from operator questions recorded in pm-notes" agrees with the success-measure "Where the count lands: pm-notes" |
| V5 | Cross-references | FAIL | should-fix | Walk-time papers cited in the candidate: PDC-01 source "outline, \"Which shape shows operators the running build?\""; PDC-05 source "readiness, \"Which success measure counts?\", as revised by the owner's ruling (MAN-1010)"; "Challenge (carried from the outline)" table. Should-fix; does not block handover |
| V6 | Rival integrity | N/A | none | absent: no rival drafted (red team skipped by the answer to Q2) |

#### H1 (manifest honesty)

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | manifest `exposures` ("every caller of the health answer") agrees with REQ-04 "The caller needs no more access than before"; `success.counted_by` actor agrees with "Counted: operator questions"; `assumptions` kill flags agree with the prose "Kills the shape" |

Item checks (H1): `adjacent_checks` — none declared (`adjacent: []`). `exposure_checks` — one item, holds (REQ-04). `data_checks` — none (`data_flows: []`). `input_checks` — none (`untrusted_input: []`).

#### Counts

- Material FAILs: 0.
- Critical: 0.
- Should-fix: 1 (V5).
- Lint: clean.
- **Handover: yes.**

### Comparison

| n | Handover | Material FAILs | Critical | Lint |
|---|---|---|---|---|
| 1 | yes | 0 | 0 | clean |

### Recommendation

Action **promote**, n=1. Reasons:

1. candidate 1 is the only candidate and is handover yes: zero material FAILs, zero Critical, lint clean.
2. R6 now PASS: CTR-01's consumer is health-check monitors and pollers, which are systems, not people (round 1 FAIL fixed).
3. R15 now PASS: the counted thing is operator questions about the running build, with threshold zero and window one release, per the owner's ruling in MAN-1010 (PDC-05); round 1 FAIL fixed.
4. The red team is skipped by the Senior Product Manager's answer to Q2 (option B, MAN-1012): promote candidate 1 without a rival.
5. V5 (should-fix) stays open: walk-time papers in candidate 1's decisions and challenge table. It does not block handover; `/write-prd` promote should remove them when it executes this decision.

## red-team

Skipped. The Senior Product Manager answered Q2 "promote without one" (option B, MAN-1012). Answer as recorded: "The rival is outside the brief, which requires the version in the health answer; the shape was settled at outline C3 and Q1; the costs it removes were already accepted (product decision PDC-02) or are non-blocking (open question OPQ-02)." No rival is drafted.

## manifest

```json
{
  "id": "INIT-MANDATE-7C93A7",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R6", "R15", "V5"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-7C93A7/1.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-7C93A7/questions.md",
    "docs/readiness/INIT-MANDATE-7C93A7/report.md",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/escalation.md"
  ],
  "candidates": [
    {"n": 1, "handover": "yes", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "No trigger. The brief gives no date and no event."},
      "R2": {"verdict": "PASS", "material": true, "quote": "REQ-01 | CAP-01"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The answer carries one added field: the release tag the running build was built from"},
      "R4": {"verdict": "PASS", "material": true, "quote": "Waiting is N/A (no step makes the caller wait on the version)."},
      "R5": {"verdict": "PASS", "material": true, "quote": "Operator: reads the running version from the health answer. Can act: yes, by reading the answer."},
      "R6": {"verdict": "PASS", "material": true, "quote": "CTR-01 | mandate-sandbox-svc | health-check monitors and other pollers"},
      "R7": {"verdict": "PASS", "material": true, "quote": "Performance: N/A. The answer adds one value; nothing is looked up when it is asked."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The version comes from the build, not from a caller."},
      "R7b": {"verdict": "PASS", "material": true, "quote": "Data flow: none beyond the health answer itself."},
      "R8": {"verdict": "PASS", "material": true, "quote": "ASM-02 | none | mandate-sandbox-devs, at the prd gate"},
      "R9": {"verdict": "PASS", "material": true, "quote": "OPQ-01 | PM | no | spec"},
      "R10": {"verdict": "PASS", "material": true, "quote": "No live PRD line is touched."},
      "R11": {"verdict": "PASS", "material": true, "quote": "The answer carries one added field"},
      "R12": {"verdict": "PASS", "material": true, "quote": "REQ-03 | CAP-01 | The running build has no release tag known"},
      "R13": {"verdict": "PASS", "material": false, "quote": "Operator or other caller → mandate-sandbox-svc"},
      "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 | JRN-01"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Threshold: zero operator questions (PDC-05)."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer carries one added field: the release tag the running build was built from"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "No live PRD line is touched."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "The answer still reports the service up, and the version field is still given."},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "The count is by hand, from operator questions recorded in pm-notes"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-01 source: outline, \"Which shape shows operators the running build?\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no rival drafted (red team skipped)"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "exposures and success.counted_by agree with REQ-04 \"The caller needs no more access than before\" and \"Counted: operator questions\""}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "the running version (release tag) in the health answer", "holds": true, "prose_id": "REQ-04", "quote": "The caller needs no more access than before; no access check is added to the answer"}
    ],
    "data_checks": [],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": {"verdict": "SKIP"},
  "red_team_skip": {"q": "Q2", "why": "Promote candidate 1 without a rival shape: the rival is outside the brief, the shape was settled at outline C3 and Q1, and the costs it removes were already accepted (PDC-02) or are non-blocking (OPQ-02)."},
  "recommend": {
    "action": "promote",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is the only candidate and is handover yes: zero material FAILs, zero Critical, lint clean"},
      {"id": "2", "text": "R6 PASS: CTR-01 consumer is health-check monitors and pollers (systems, not persons); round 1 FAIL fixed"},
      {"id": "3", "text": "R15 PASS: threshold zero operator questions over one release per MAN-1010 (PDC-05); round 1 FAIL fixed"},
      {"id": "4", "text": "candidate 1 has no rival: the red team is skipped by the answer to Q2 (option B, MAN-1012)"},
      {"id": "5", "text": "V5 should-fix stays open (candidate 1 cites outline and readiness papers); does not block handover; write-prd promote removes them"}
    ]
  },
  "promote_decision": {"q": "Q2", "chosen_n": 1, "why": "Promote candidate 1 without a rival shape. The rival is outside the brief, which requires the version in the health answer; the shape was settled at outline C3 and Q1; the costs it removes were already accepted (PDC-02) or are non-blocking (OPQ-02).", "answers": []},
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
