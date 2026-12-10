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

# Readiness — INIT-MANDATE-D31591 (round 1)

## impact

Operators of `mandate-sandbox-svc` ask the team which build is running, because the health answer shows only that the service is up. Candidate 1 adds the release tag to the health answer for every caller. The harm if nothing ships falls on operators, and it is low (outline, `problem` and `outcome`).

## grounding

Catalogue seams only. `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` with status `planned`, owned by `mandate-sandbox-devs` and `mandate-pe`. Candidate 1 maps both CAPs to that service. Not as-built; no code was mapped.

## questions

Log: `docs/readiness/INIT-MANDATE-D31591/questions.md`. Both blocking questions are answered and recorded.

| Q | Title | Checks | Answer |
|---|---|---|---|
| Q1 of 2 | What the tag field shows when no tag is known | R3 | **A**: the tag field is present and reads "unknown" when no release tag is known, and never shows a guessed or earlier tag (Senior Product Manager, MAN-991) |
| Q2 of 2 | What threshold counts as success for operators reading the version? | R15 | **A**, with rider: at least 9 in 10 counted operator reads succeed on the first try in each environment, within the release window; an environment is judged only once it has at least 10 counted reads, and fewer than 10 comes back to the owner (Senior Product Manager, MAN-992) |

Neither answer is folded into a PRD yet. `write-prd` revise folds them into candidate 1 (REQ-02, OPQ-01, success-measure).

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-D31591/1.md`

Lint (`prd_lint.py`): clean; no findings.

**Pass 1 — delivery bar**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "The trigger is verification walk 115bc3c4, which found that the health answer does not show the running build." |
| R2 | PASS | yes | "REQ-04 \| CAP-02 \| Any caller reaches the health answer, with no sign-in" |
| R3 | FAIL | yes | "What it shows instead is OPQ-01" (REQ-02). The no-tag result is not observable until Q1 is folded in. |
| R4 | PASS | yes | "Waiting: N/A, the answer is read in one step." |
| R5 | PASS | yes | "**Every other caller of the health answer**: uptime probes, monitors and anyone who can reach the service." |
| R6 | PASS | yes | "No new boundary. The field is one addition to the service's own health answer, with no new provider, consumer or repository." |
| R7 | PASS | yes* | "Migration / compatibility: N/A. Nothing is stored, and no route or existing field changes." (all eight areas specified or N/A with why) |
| R7a | PASS | yes | "it is returned as plain data, never as markup (PDC-02)" |
| R7b | PASS | yes | "The tag holds no user data (PDC-02). No data flow beyond the answer is decided here; `data_flows` is empty." |
| R8 | PASS | yes | ASM-01 "assumed (nobody has observed it; only the release window can test it)"; ASM-02 "none", confirm-by "Platform engineer, prd gate" |
| R9 | PASS | yes | "OPQ-01 \| What does the tag field show when no tag is known? \| PM \| no \| spec" |
| R10 | PASS | yes | "A new endpoint or a separate version route. Not chosen (PDC-01)." |
| R11 | PASS | yes | "The answer carries the release tag the service was built from, next to the status that says the service is up" |
| R12 | PASS | yes | "**Whoever sets the release tag**: the build and release step decides which tag the service was built from." |
| R13 | PASS | no | "Operator → `mandate-sandbox-svc` → owns the health answer and what it shows." |
| R14 | PASS | yes | "CAP-01 \| Show the running release tag in the health answer \| JRN-01, JRN-02" |
| R15 | FAIL | yes | "Threshold: in every environment." An acceptance test with no number. Q2 is answered (A, with rider) and not yet folded in. |

**Pass 2 — consistency**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "The answer carries the release tag the service was built from" (REQ-01 is stated as a result, not a design) |
| V2 | PASS | none | "Adjacent lines: none." and "`docs/prd/INIT-MANDATE-009.md` states \"Adjacent changes: none\"" |
| V3 | PASS | none | No hit from the vague list in REQ, negative-path, nfr or success-measure cells. "The same tag comes back on every ask until the running service is replaced by a new build" (REQ-03) is bounded. |
| V4 | PASS | none | "Where the count lands: `pm-notes`, counted by the walk facilitator" agrees with `data_flows` empty and with nfr Privacy. |
| V5 | FAIL | should-fix | "Source: outline, `problem` and `outcome`." and "Unauthorized: N/A, no access check exists and every caller reads the tag (Q2)." The candidate cites the outline and bare Q-numbers, which are walk-time papers. |
| V6 | N/A | none | absent: no rival candidate (red team not run) |

**Pass 3 — manifest honesty**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | `exposures[0].who` "every caller of the health answer, including callers without a sign-in" agrees with PDC-02 "Every caller"; `untrusted_input` "escaped" agrees with nfr Security (PDC-02); `assumptions` ASM-01 "assumed" and ASM-02 "none" agree with the assumption table; `success.counted_by` "actor" agrees with success-measure "Actor: an operator" |

**Counts:** material FAILs = 2 (R3, R15). Critical = 0. Should-fix = 1 (V5).

**Handover: no.** Material FAILs are present, so the lint and the row verdicts give the same answer.

### Comparison

Only one candidate exists, so there is no comparison table. Candidate 1 is handover no.

## red-team

Not run. Red team runs only for a lone handover-yes candidate, and candidate 1 is handover no.

## recommendation

Revise candidate 1 (`n=1`) with both answered questions folded in, then run readiness again. Do not draft a rival yet.

1. Candidate 1 is handover no: R3 and R15 are material FAILs (checks R3, R15).
2. R3: REQ-02 says "What it shows instead is OPQ-01". Q1 answer A fixes this: the tag field is present and reads "unknown", and never shows a guessed or earlier tag. `write-prd` revise puts that in REQ-02 and resolves OPQ-01.
3. R15: "Threshold: in every environment" is an acceptance test. Q2 answer A, with its rider (at least 10 counted reads per environment), gives the measurable threshold. `write-prd` revise puts it in success-measure.
4. V5 (should-fix): the candidate cites "outline" and bare Q1/Q2/Q3. Fold this into the same revise and cite the decisions by id.
5. No critical FAIL and the lint is clean, so the revise is row-level. No structural change to the shape is needed.

## manifest

```json
{
  "id": "INIT-MANDATE-D31591",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-D31591/1.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/outline/INIT-MANDATE-D31591.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "The trigger is verification walk 115bc3c4, which found that the health answer does not show the running build."},
      "R2": {"verdict": "PASS", "quote": "REQ-04 | CAP-02 | Any caller reaches the health answer, with no sign-in"},
      "R3": {"verdict": "FAIL", "material": true, "quote": "What it shows instead is OPQ-01"},
      "R4": {"verdict": "PASS", "quote": "Waiting: N/A, the answer is read in one step."},
      "R5": {"verdict": "PASS", "quote": "Every other caller of the health answer: uptime probes, monitors and anyone who can reach the service."},
      "R6": {"verdict": "PASS", "quote": "No new boundary. The field is one addition to the service's own health answer, with no new provider, consumer or repository."},
      "R7": {"verdict": "PASS", "material": false, "quote": "Migration / compatibility: N/A. Nothing is stored, and no route or existing field changes."},
      "R7a": {"verdict": "PASS", "quote": "it is returned as plain data, never as markup (PDC-02)"},
      "R7b": {"verdict": "PASS", "quote": "The tag holds no user data (PDC-02). No data flow beyond the answer is decided here; data_flows is empty."},
      "R8": {"verdict": "PASS", "quote": "assumed (nobody has observed it; only the release window can test it)"},
      "R9": {"verdict": "PASS", "quote": "OPQ-01 | What does the tag field show when no tag is known? | PM | no | spec"},
      "R10": {"verdict": "PASS", "quote": "A new endpoint or a separate version route. Not chosen (PDC-01)."},
      "R11": {"verdict": "PASS", "quote": "The answer carries the release tag the service was built from, next to the status that says the service is up"},
      "R12": {"verdict": "PASS", "quote": "Whoever sets the release tag: the build and release step decides which tag the service was built from."},
      "R13": {"verdict": "PASS", "quote": "Operator → mandate-sandbox-svc → owns the health answer and what it shows."},
      "R14": {"verdict": "PASS", "quote": "CAP-01 | Show the running release tag in the health answer | JRN-01, JRN-02"},
      "R15": {"verdict": "FAIL", "material": true, "quote": "Threshold: in every environment."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer carries the release tag the service was built from"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent lines: none."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "The same tag comes back on every ask until the running service is replaced by a new build"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "Where the count lands: pm-notes, counted by the walk facilitator"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "Source: outline, `problem` and `outcome`."},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "exposures[0].who \"every caller of the health answer, including callers without a sign-in\" agrees with PDC-02 \"Every caller\""}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "the release tag in the health answer", "holds": true, "prose_id": "PDC-02", "quote": "Every caller"}
    ],
    "data_checks": [],
    "input_checks": [
      {"input": "the release tag, set by the build and release step", "holds": true, "prose_id": "PDC-02", "quote": "it is returned as plain data, never as markup (PDC-02)"}
    ],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: R3 and R15 are material FAILs"},
    {"id": "2", "text": "R3: REQ-02 observable result 'What it shows instead is OPQ-01'; Q1 answer A (tag field reads unknown, never a guessed or earlier tag) folds into REQ-02 and OPQ-01"},
    {"id": "3", "text": "R15: success-measure 'Threshold: in every environment' is an acceptance test; Q2 answer A with the 10-read rider folds into success-measure"},
    {"id": "4", "text": "V5 should-fix: candidate 1 cites 'outline' and bare Q-numbers; fix in the same revise"},
    {"id": "5", "text": "candidate 1 has no critical FAIL and a clean lint, so the revise is row-level (R3, R15, V5), with no structural change to the shape"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
