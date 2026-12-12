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

# Readiness report — INIT-MANDATE-B6C71F, round 1

## impact

One candidate (n=1): `docs/prd/INIT-MANDATE-B6C71F/1.md`. Handover **no**. The PRD passes its own lint, but it fails four material rows (R7b, R8, R9, R15) and one critical row (V4), and two write-prd decisions (PDC-05, PDC-06) are answered but not yet folded into the PRD. Recommended next step: `revise` (`/write-prd`, n=1).

## grounding

Catalogue seam only: `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` (line 16). Who might care: operators of `mandate-sandbox-svc`, the Release & Ops Lead, and any consumer of the health answer (ASM-04). No as-built code was read.

## questions

Both round-1 questions are answered and recorded in `docs/readiness/INIT-MANDATE-B6C71F/questions.md`:

- Q1 of 2 (PDC-05, blocking, `scope`): answer **A**, leave the release tag out of the health answer when the build carries none; every other value unchanged. Answered by the Senior Product Manager on MAN-2097.
- Q2 of 2 (PDC-06, not blocking, `scope`): answer **A**, one health-answer request per listed environment, compared with the deployed build's tag, run by the Release & Ops Lead before release. Answered by the Senior Product Manager on MAN-2098.

Both answers match the candidate's current choice. The PRD still says "not yet raised with the owner" for both, so they stay pending until write-prd folds them in.

No blocking question is open. The red-team skip question is not asked: the candidate is not handover yes, so the pin's next step is `revise`, not `draft-rival`.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-B6C71F/1.md`)

**Pass 1, R1–R15 (blind, with id and quote):**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "Job: an operator learns which build `mandate-sandbox-svc` runs, from the health answer, without asking anyone, on the first try." Why-now and shapes considered are present. |
| R2 | PASS | yes | "CAP-01 … An operator reads the running build's release tag from the health answer"; "CAP-02 … The health answer keeps every value it carries today". All REQ-01…06 cite a CAP. |
| R3 | PASS | yes | "REQ-01 … The answer carries that release tag. \| live". |
| R4 | PASS | yes | "REQ-05 \| unavailable and empty (CAP-01) … The answer gives no release tag value."; "REQ-06 \| repeat (CAP-01)". Waiting and unauthorized carry a reason for N/A. |
| R5 | PASS | yes | "Any caller who can reach the health answer, not only operators (PDC-02)"; "Consumers that parse the health answer". |
| R6 | PASS | yes | "No new boundary. The health answer is the service's own answer, in its own repo (`mandate-sandbox-svc`)." |
| R7 | PASS | yes | "Performance: N/A. The brief sets no speed target"; the other seven areas are specified. |
| R7a | PASS | yes | "Untrusted input: none added. The tag comes from the build, not from a caller." |
| R7b | FAIL | yes | Success-measure: "Where the count lands: counted by hand by the Release & Ops Lead, who records it in the release notes (`pm-notes`). No new data flow: the count is by hand." Yet `data_flows: []` (manifest line 232) and nfr Privacy: "No data is kept beyond the answer". The per-environment count is a kept record with no declared destination, retention or basis. |
| R8 | FAIL | yes | ASM-01 to ASM-04 all name confirmer "Release & Ops Lead" (confirm-by column, lines 129–132). "Release & Ops Lead" is not a pin role (Mandate: readiness-confirmer-is-a-role). A finding for write-prd. |
| R9 | FAIL | yes | PDC-05: "write-prd, scope (no owner question raised; readiness may ask)". PDC-06: "The PM's own call; not yet raised with the owner." Neither has an OPQ-* entry. Both now answered (Q1, Q2) but not yet folded in. |
| R10 | PASS | yes | "Adjacent lines: INIT-MANDATE-009 describes the health check as existing and does not fix the answer's values. This initiative changes neither line." Checked: 009 and 001 do not conflict. |
| R11 | PASS | yes | REQ text states outcomes ("The answer carries that release tag."); no route, layout or storage in REQ text. |
| R12 | PASS | yes | "JRN-02 … Before the release, the Release & Ops Lead asks the health answer once in each listed environment" (not in the brief). |
| R13 | PASS | no | `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` line 16; CAP-01 and CAP-02 map to it. |
| R14 | PASS | yes | "CAP-01 … \| JRN-01, JRN-02"; "CAP-02 … \| JRN-03"; all cited JRN-* are defined. |
| R15 | FAIL | yes | Counted: "operators who … read the release tag … on their first read"; threshold, window and actor are set. Destination "pm-notes" (success-measure) is inconsistent with nfr Privacy "No data is kept beyond the answer" and `data_flows: none`. |

**Pass 2, V1–V6:**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ text is a requirement: "The answer carries that release tag." |
| V2 | PASS | none | Live PRDs `INIT-MANDATE-001` (fx-api, fx-web) and `INIT-MANDATE-009` (notes; health check exists, values not fixed) read; no line reversed. No in-flight `supersedes`. |
| V3 | FAIL | should-fix | CAP-02: "keeps every value it carries today"; nfr Rollback: "returns the answer to the values it carries today". The PRD never lists those values or names their source. |
| V4 | FAIL | critical | Intra-document: success-measure "lands_in": "pm-notes" with the count kept by hand, against nfr Privacy "No data is kept beyond the answer" and `data_flows: []` / "No new data flow". The sections disagree on whether the count is kept anywhere. |
| V5 | PASS | none | All cited ids exist in the candidate; lint passes. |
| V6 | N/A | — | No rival drafted yet. |

**Pass 3, H1 (manifest honesty, item by item):**

- Exposure "release tag of the running build, in the health answer" (PDC-02): holds. "Exposure: any caller who can reach the health answer sees the tag (PDC-02)."
- Assumptions: `kills_shape` and `evidence` for ASM-01…04 match the prose ("Kills the shape", "Not shape-killing", "assumed" for ASM-02).
- `success.counted_by: actor` matches the prose: "operators who … read the release tag."
- `negative_paths` match the table (CAP-02 `partial` → REQ-04).
- `data_flows: []` and `untrusted_input: []` agree with "data_flows: none" and "Untrusted input: none added". The undeclared count destination is R7b, not H1.
- H1: **PASS**, severity none. Quote: "Adjacent changes: none. … This initiative changes neither line."

**Counts:** material FAILs: R7b, R8, R9, R15 (four). Critical: V4 (one). Lint: PASS. **Handover: no.**

### Comparison

Single candidate, no rival. Not applicable.

### Pending decisions

- PDC-05 (`scope`, Q1): answered A; not yet folded in.
- PDC-06 (`scope`, Q2): answered A; not yet folded in.

### Recommendation

`revise`, n=1. Reasons:

1. Candidate 1 is handover no. Material FAILs R7b, R8, R9, R15 and critical V4 are listed above with quotes, and each must be fixed in the PRD.
2. R8: all four assumptions (ASM-01 to ASM-04) name "Release & Ops Lead" as confirmer; that is not a pin role. write-prd names a pin role for each.
3. R7b, R15, V4: the per-environment success count recorded in release notes (`pm-notes`) is an undeclared data destination, and it contradicts nfr Privacy "No data is kept beyond the answer" and `data_flows: none`. write-prd declares the count as a `data_flows` entry (who sees it, retention, basis) or removes the destination, and makes nfr Privacy agree.
4. R9: PDC-05 (Q1, answer A) and PDC-06 (Q2, answer A) are answered. write-prd folds them into the PRD as readiness-sourced decisions and removes "not yet raised with the owner". The shape does not change, because both answers match the candidate's choice.
5. V3 (should-fix): CAP-02 and the nfr Rollback row say "the values it carries today" without listing them or naming the source. write-prd lists them or names where they are defined.

## red-team

Not run. The candidate is not handover yes; the red team runs only on a lone handover-yes candidate.

## manifest

```json
{
  "id": "INIT-MANDATE-B6C71F",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-B6C71F/1.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "Job: an operator learns which build `mandate-sandbox-svc` runs, from the health answer, without asking anyone, on the first try."},
      "R2": {"verdict": "PASS", "material": true, "quote": "CAP-01 | An operator reads the running build's release tag from the health answer | JRN-01, JRN-02"},
      "R3": {"verdict": "PASS", "material": true, "quote": "REQ-01 | CAP-01 | A caller asks the health answer of a running build that carries a release tag | The answer carries that release tag."},
      "R4": {"verdict": "PASS", "material": true, "quote": "REQ-05 | unavailable and empty (CAP-01) | The running build carries no release tag | The answer gives no release tag value."},
      "R5": {"verdict": "PASS", "material": true, "quote": "Any caller who can reach the health answer, not only operators (PDC-02): reads the tag too."},
      "R6": {"verdict": "PASS", "material": true, "quote": "No new boundary. The health answer is the service's own answer, in its own repo (`mandate-sandbox-svc`)."},
      "R7": {"verdict": "PASS", "material": true, "quote": "Performance: N/A. The brief sets no speed target, and the answer adds one value it already has when it is asked."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none added. The tag comes from the build, not from a caller."},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "Where the count lands: counted by hand by the Release & Ops Lead, who records it in the release notes (`pm-notes`). No new data flow: the count is by hand."},
      "R8": {"verdict": "FAIL", "material": true, "quote": "ASM-01 … Confirm by: Release & Ops Lead, prd gate; ASM-02 to ASM-04 … Release & Ops Lead (release)"},
      "R9": {"verdict": "FAIL", "material": true, "quote": "PDC-05 … write-prd, scope (no owner question raised; readiness may ask); PDC-06 … The PM's own call; not yet raised with the owner."},
      "R10": {"verdict": "PASS", "material": true, "quote": "INIT-MANDATE-009 describes the health check as existing and does not fix the answer's values. This initiative changes neither line."},
      "R11": {"verdict": "PASS", "material": true, "quote": "REQ-01 … The answer carries that release tag."},
      "R12": {"verdict": "PASS", "material": true, "quote": "JRN-02 | 1. Before the release, the Release & Ops Lead asks the health answer once in each listed environment."},
      "R13": {"verdict": "PASS", "material": false, "quote": "config/service-catalog-drivestream-lab.yaml line 16: mandate-sandbox-svc"},
      "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 | … | JRN-01, JRN-02; JRN-01, JRN-02, JRN-03 defined in journeys"},
      "R15": {"verdict": "FAIL", "material": true, "quote": "Where the count lands: … pm-notes; nfr Privacy: No data is kept beyond the answer (data_flows: none)."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer carries that release tag."},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Live PRDs INIT-MANDATE-001 and INIT-MANDATE-009 were read; no line is reversed."},
      "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "CAP-02: keeps every value it carries today; nfr Rollback: returns the answer to the values it carries today."},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "success-measure: lands in pm-notes; nfr Privacy: No data is kept beyond the answer; data_flows: []."},
      "V5": {"verdict": "PASS", "severity": "none", "quote": "All cited ids are defined in the candidate; prd_lint PASS."},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "No rival drafted yet."},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "Exposure PDC-02: any caller who can reach the health answer sees the tag; success.counted_by actor matches operators' first reads."}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "release tag of the running build, in the health answer", "holds": true, "prose_id": "PDC-02", "quote": "Exposure: any caller who can reach the health answer sees the tag (PDC-02)."}
    ],
    "data_checks": [],
    "input_checks": []}
  ],
  "pending_decisions": [
    {"n": 1, "decision": "PDC-05", "q": "Q1"},
    {"n": 1, "decision": "PDC-06", "q": "Q2"}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: R8, R7b, R9, R15 (material) and V4 (critical) fail, each quoted in the eval"},
    {"id": "2", "text": "R8: all four assumptions name Release & Ops Lead as confirmer, which is not a pin role; write-prd names a pin role"},
    {"id": "3", "text": "R7b, R15, V4: the per-environment success count in pm-notes is an undeclared destination that contradicts nfr Privacy and data_flows none; write-prd declares it or removes it"},
    {"id": "4", "text": "R9: PDC-05 (Q1 answer A) and PDC-06 (Q2 answer A) are answered and must be folded into candidate 1 as readiness decisions"},
    {"id": "5", "text": "V3 should-fix: 'the values it carries today' in CAP-02 and nfr Rollback is not listed or sourced; write-prd lists or names it"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
