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

# INIT-MANDATE-62E17C — Readiness report, round 1

## impact

The initiative lets an operator of `mandate-sandbox-svc` read the running build's release tag from the health answer. The affected users are operators, and every caller who can reach the health answer, since the candidate exposes the tag to all of them (PDC-02). Candidate 1 is the only candidate, so this round compares nothing.

## grounding

Catalogue seams only, from `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` is `status: planned`, `stack: python-backend`, teams `mandate-sandbox-devs` and `mandate-pe`. No as-built code was read.

## questions

No readiness question is raised this round. The three open questions in the candidate (OPQ-01, OPQ-02, OPQ-03) are the writer's own, each `blocking: no` with a default, so no answer is awaited. Nothing needs the Senior Product Manager's decision: PDC-01, PDC-02 and PDC-03 were answered by the Senior Product Manager in the outline (MAN-1912, MAN-1913, MAN-1914), so no `ask: always` decision is pending.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-62E17C/1.md`

`prd_lint.py`: PASS, no findings.

#### Pass 1 — delivery bar

| ID | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | "If nothing ships, the harm is low and falls on operators, who keep not knowing which build runs." |
| R2 | yes | PASS | "| REQ-01 | CAP-01 |" … "| REQ-02 | CAP-02 |" … "| REQ-03 | CAP-01 |" (every CAP has a REQ, every REQ cites a CAP) |
| R3 | yes | PASS | "The tag field says the tag is unknown and carries no guessed value (wording pending OPQ-03)" |
| R4 | yes | PASS | "the answer is immediate, so it has no waiting state" (N/A with reason, cited per CAP) |
| R5 | yes | PASS | "supplies the release tag the service was built from" (release process); "Any caller who can reach the health answer" |
| R6 | yes | PASS | "No new boundary. One field is added to an answer that already exists" |
| R7 | yes* | PASS | "Observability: N/A. Nothing is written to a log by this change" (all eight areas present; no obvious surface missing, so not material) |
| R7a | yes | PASS | "it is shown in the health answer as plain text, escaped, and never interpreted (PDC-02)" |
| R7b | yes | PASS | "The tag travels only in the reply to the caller's own request (PDC-02)" |
| R8 | yes | PASS | "product-manager, at the prd gate"; "The spike that checks ASM-01 has no file yet" (kill assumption, evidence none, names a spike, confirmed at the prd gate) |
| R9 | yes | PASS | "OPQ-01 | When does the spike run, and who owns it?" (each OPQ has owner, blocking, required-by, default) |
| R10 | yes | PASS | "Adjacent live PRDs: none reversed." |
| R11 | yes | PASS | "The answer includes the release tag the service was built from, as one field, alongside the up/down answer" |
| R12 | yes | PASS | "The release tag cannot be read" (REQ-03 negative path, absent from the outline) |
| R13 | no | PASS | "An operator of `mandate-sandbox-svc` tells which build of the service is running" (catalogue: `mandate-sandbox-svc`) |
| R14 | yes | PASS | "| JRN-01 |" (CAP-01 and CAP-02 both list JRN-01, which is defined) |
| R15 | yes | PASS | "Counted: each environment's first read of the running release tag from the health answer, without help." (the counted thing is the operator's action) |

#### Pass 2 — consistency

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | none | PASS | "The answer includes the release tag the service was built from, as one field" (a requirement, not a design) |
| V2 | none | PASS | "Adjacent live PRDs: none reversed." (`INIT-MANDATE-009` states a fact, "has a health check", and sets no constraint on the answer; `INIT-MANDATE-001` is a different product; `supersedes: null`, no in-flight candidate supersedes anything) |
| V3 | none | PASS | "Any caller who can reach the health answer may read the tag (PDC-02)" (weak modal, a permission explained by PDC-02 in the same cell); "the answer is immediate, so it has no waiting state" (bounded in the same cell). No other vague word in REQ, negative-path, nfr or success cells. |
| V4 | **critical** | **FAIL** | nfr Performance: "The tag is one value the service already has" contradicts ASM-01: "none (a checkable fact nobody has checked yet)" and "Nobody has checked that the service can read its own release tag in each environment" (outline, § kill-assumption). The performance section states as settled the fact the assumption register leaves open. |
| V5 | none | PASS | "| ASM-01 | The running service can read the release tag it was built from" (all cited ids CAP/REQ/JRN/OPQ/ASM/PDC exist; `outline` citations are the schema's Source column) |
| V6 | none | N/A | Candidate 1 is not a rival; no rival is named in it. |

#### Pass 3 — manifest honesty

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | none | PASS | Item by item: `adjacent` is `[]` and the prose says none is reversed; exposure "release tag the service was built from, shown in the health answer" holds: "Any caller who can reach the health answer may read the tag (PDC-02)"; `data_flows` is `[]` and the prose says the tag travels only in the reply; untrusted input "release tag read from the build record" holds: "it is shown in the health answer as plain text, escaped" (PDC-02); `success.counted_by: actor` holds: "each environment's first read of the running release tag from the health answer, without help"; `assumptions[ASM-01].kills_shape: true` holds: "Shape goes back to the Senior Product Manager (PDC-01) before the PRD proceeds". |

#### Counts and handover

- Material FAILs: 0.
- Critical: 1 (V4).
- Lint: clean.
- Handover: **no** (zero Critical is required; V4 is Critical).

#### Comparison

| n | Handover | Material FAIL | Critical | Open blocking questions |
|---|---|---|---|---|
| 1 | no | 0 | 1 (V4) | 0 |

#### Recommendation

`revise` of candidate 1. The fix is a wording change in the write-prd revise, with no owner decision needed. The red team does not run, because the pin runs it only for a lone handover-yes candidate.

Reasons:

1. Candidate 1 is handover no: V4 (critical) fails because the nfr Performance section states "The tag is one value the service already has", while ASM-01 leaves the same fact unchecked.
2. Candidate 1 has zero material FAILs and no other Critical; the V4 fix needs no owner decision, so it is a finding for write-prd, not a question.
3. No `blocks: true` question is open. OPQ-01, OPQ-02 and OPQ-03 are non-blocking with defaults, so nothing waits on the Product Manager.
4. The red team is not run this round; after the revise, a lone handover-yes candidate gets the red team in the next round.

## manifest

```json
{
  "id": "INIT-MANDATE-62E17C",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-62E17C/1.md",
    "docs/outline/INIT-MANDATE-62E17C.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "If nothing ships, the harm is low and falls on operators, who keep not knowing which build runs."},
      "R2": {"verdict": "PASS", "material": true, "quote": "| REQ-01 | CAP-01 |"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The tag field says the tag is unknown and carries no guessed value (wording pending OPQ-03)"},
      "R4": {"verdict": "PASS", "material": true, "quote": "the answer is immediate, so it has no waiting state"},
      "R5": {"verdict": "PASS", "material": true, "quote": "supplies the release tag the service was built from"},
      "R6": {"verdict": "PASS", "material": true, "quote": "No new boundary. One field is added to an answer that already exists"},
      "R7": {"verdict": "PASS", "material": false, "quote": "Observability: N/A. Nothing is written to a log by this change"},
      "R7a": {"verdict": "PASS", "material": true, "quote": "it is shown in the health answer as plain text, escaped, and never interpreted (PDC-02)"},
      "R7b": {"verdict": "PASS", "material": true, "quote": "The tag travels only in the reply to the caller's own request (PDC-02)"},
      "R8": {"verdict": "PASS", "material": true, "quote": "product-manager, at the prd gate"},
      "R9": {"verdict": "PASS", "material": true, "quote": "OPQ-01 | When does the spike run, and who owns it?"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent live PRDs: none reversed."},
      "R11": {"verdict": "PASS", "material": true, "quote": "The answer includes the release tag the service was built from, as one field, alongside the up/down answer"},
      "R12": {"verdict": "PASS", "material": true, "quote": "The release tag cannot be read"},
      "R13": {"verdict": "PASS", "material": false, "quote": "An operator of `mandate-sandbox-svc` tells which build of the service is running"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| JRN-01 |"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: each environment's first read of the running release tag from the health answer, without help."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer includes the release tag the service was built from, as one field"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent live PRDs: none reversed."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "Any caller who can reach the health answer may read the tag (PDC-02)"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "The tag is one value the service already has"},
      "V5": {"verdict": "PASS", "severity": "none", "quote": "| ASM-01 | The running service can read the release tag it was built from"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "Candidate 1 is not a rival; no rival is named in it."},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "exposures PDC-02: Any caller who can reach the health answer may read the tag (PDC-02)"}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "release tag the service was built from, shown in the health answer", "holds": true, "prose_id": "PDC-02", "quote": "Any caller who can reach the health answer may read the tag (PDC-02)"}
    ],
    "data_checks": [],
    "input_checks": [
      {"input": "release tag read from the build record", "holds": true, "prose_id": "PDC-02", "quote": "it is shown in the health answer as plain text, escaped, and never interpreted (PDC-02)"}
    ],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: V4 (critical) fails because the nfr Performance section states the tag is one value the service already has, while ASM-01 leaves it unchecked"},
    {"id": "2", "text": "candidate 1 has zero material FAILs and no other Critical; the V4 fix needs no owner decision, so it is a finding for write-prd"},
    {"id": "3", "text": "no blocks true question is open; OPQ-01, OPQ-02 and OPQ-03 are non-blocking with defaults"},
    {"id": "4", "text": "candidate 1 is not handover yes, so the red team does not run this round"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
