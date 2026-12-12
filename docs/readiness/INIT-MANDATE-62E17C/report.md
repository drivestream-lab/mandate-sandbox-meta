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

# INIT-MANDATE-62E17C — Readiness report, round 2

## impact

The initiative lets an operator of `mandate-sandbox-svc` read the running build's release tag from the health answer. The affected users are operators, and every caller who can reach the health answer, since the candidate exposes the tag to all of them (PDC-02). Candidate 1 is the only candidate, so this round compares nothing; it is scored again as revised in round 2 (write-prd, commit 322b220).

## grounding

Catalogue seams only, from `config/service-catalog-drivestream-lab.yaml`: `mandate-sandbox-svc` is `status: planned`, `stack: python-backend`, teams `mandate-sandbox-devs` and `mandate-pe`. No as-built code was read.

## questions

No new readiness question is raised this round. OPQ-01, OPQ-02 and OPQ-03 are the candidate's own, each `blocking: no` with a default, so no answer is awaited. PDC-01, PDC-02 and PDC-03 were answered by the Senior Product Manager in the outline (MAN-1912, MAN-1913, MAN-1914). No `ask: always` decision is pending.

The red-team skip question (draft the rival, or promote without one) is not yet asked. It follows the Product Lead's judgement of this round (`judge-readiness`) and is put to the Senior Product Manager then. It is not logged in `questions.md` until it is answered.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-62E17C/1.md`

`prd_lint.py`: PASS, no findings.

Round-1 finding V4 (critical): resolved. The nfr Performance line now reads "Whether the service can read its release tag at all is ASM-01's concern, not this section's." The round-1 wording "The tag is one value the service already has" no longer appears in the candidate (grep: absent). The line now defers to ASM-01, which stays open, so the two sections agree.

#### Pass 1 — delivery bar

| ID | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | "If nothing ships, the harm is low and falls on operators, who keep not knowing which build runs." |
| R2 | yes | PASS | "| REQ-01 | CAP-01 |" … "| REQ-02 | CAP-02 |" … "| REQ-03 | CAP-01 |" (every CAP has a REQ, every REQ cites a CAP) |
| R3 | yes | PASS | "The tag field says the tag is unknown and carries no guessed value (wording pending OPQ-03)" |
| R4 | yes | PASS | "the answer is immediate, so it has no waiting state" (N/A with reason, cited per CAP) |
| R5 | yes | PASS | "supplies the release tag the service was built from" (release process); "Any caller who can reach the health answer" |
| R6 | yes | PASS | "No new boundary. One field is added to an answer that already exists" |
| R7 | yes* | PASS | "Performance: N/A. The brief asks for no new work or store per request." and "Observability: N/A. Nothing is written to a log by this change" (all eight areas present; no obvious surface missing, so not material) |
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
| V2 | none | PASS | "Adjacent live PRDs: none reversed." (`INIT-MANDATE-009` states a fact, "has a health check", and sets no constraint on the answer; `INIT-MANDATE-001` has no health line; `supersedes: null`, no in-flight candidate supersedes anything) |
| V3 | none | PASS | "Any caller who can reach the health answer may read the tag (PDC-02)" (weak modal, a permission explained by PDC-02 in the same cell); "the answer is immediate, so it has no waiting state" (bounded in the same cell). The reworded Performance line adds no vague word. |
| V4 | none | PASS | nfr Performance: "Whether the service can read its release tag at all is ASM-01's concern, not this section's." agrees with ASM-01: "none (a checkable fact nobody has checked yet)" (round-1 FAIL resolved) |
| V5 | none | PASS | "| ASM-01 | The running service can read the release tag it was built from" (all cited ids CAP/REQ/JRN/OPQ/ASM/PDC exist) |
| V6 | none | N/A | Candidate 1 is not a rival; no rival is named in it. |

#### Pass 3 — manifest honesty

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | none | PASS | Item by item: `adjacent` is `[]` and the prose says none is reversed; exposure "release tag the service was built from, shown in the health answer" holds: "Any caller who can reach the health answer may read the tag (PDC-02)"; `data_flows` is `[]` and the prose says the tag travels only in the reply; untrusted input "release tag read from the build record" holds: "it is shown in the health answer as plain text, escaped" (PDC-02); `success.counted_by: actor` holds: "each environment's first read of the running release tag from the health answer, without help"; `assumptions[ASM-01].kills_shape: true` holds: "Shape goes back to the Senior Product Manager (PDC-01) before the PRD proceeds"; `assumptions[ASM-01].confirm_by.who: product-manager` is a pin role. |

#### Counts and handover

- Material FAILs: 0.
- Critical: 0.
- Lint: clean.
- Handover: **yes**.

#### Comparison

| n | Handover | Material FAIL | Critical | Open blocking questions |
|---|---|---|---|---|
| 1 | yes | 0 | 0 | 0 |

#### Red team

Candidate 1 is the only candidate and handover yes, so the red team runs. The rival is named, not drafted.

1. **Why.** If the job did not exist, operators keep not knowing which build runs, and the harm falls on them. Observed: the brief (MAN-1910) and verify walk 6383cd05 found the gap. Its size is not measured.
2. **Simplicity.** The no-build job: the operator reads the build from the release record, and the service does not change. This is insufficient: the operator must already know where the release record is, so the job "from the service itself, without asking anyone" is not met (outline § job, not chosen).
3. **Tradeoff.** Costs of this shape: (a) every caller who can reach the health answer sees the tag (PDC-02); (b) the service must read its own release tag in every environment, which is open (ASM-01, kill assumption, no spike file yet); (c) every existing reader of the health answer receives one more field.
4. **Assumption.** `Assumption: a release tag is non-personal and harmless to every caller of the health answer. Evidence: Weak` (PDC-02 rests on the tag naming a release; no check of what the build record holds has been made).
5. **Failure.** Easy to un-build: remove the field. Nothing is stored, so nothing is left behind (nfr Rollback).
6. **Alternative path.** Keep the tag in the health answer, but show it only to callers presenting the operator credential; the up/down answer stays open, so probes keep working. `removes_cost`: every caller who can reach the health answer sees the tag (cost a, PDC-02). It adds a new cost: a credential path for operators, a new auth surface, which the brief's "no auth change" gives up. It does the same job: an operator reads the running build's tag from the health answer, without asking anyone. It keeps the capability, so it is not a strawman, and it removes a named cost, so it is not weak.

Verdict: **RIVAL**. The rival does the same job and removes cost (a).

#### Recommendation

`draft-rival` with candidate 2 as the rival. Pin facts: one handover-yes candidate, n below 4, red team run. The red-team skip question (draft the rival, or promote without one) is put to the Senior Product Manager after the Product Lead's judgement of this round.

Reasons:

1. Candidate 1 is handover yes alone: R1–R15, V1–V6 and H1 all PASS with zero material FAILs and zero Critical; the round-1 V4 finding is resolved (Performance line, ASM-01 deferral).
2. The red team is RIVAL: the operator-credentialed tag does the same job and removes the every-caller exposure (PDC-02), the one cost of candidate 1 the rival can drop.
3. No `blocks: true` question is open; OPQ-01, OPQ-02 and OPQ-03 are non-blocking with defaults, and PDC-01 to PDC-03 are answered.
4. Candidate 1 is the only candidate, n=1 is below the n-max of 4, and no escalation is answered, so the pin's facts give `draft-rival` after the red team; the skip question is the owner's choice (readiness-rival-or-promote, red team run).

## manifest

```json
{
  "id": "INIT-MANDATE-62E17C",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["V4"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-62E17C/1.md",
    "docs/readiness/INIT-MANDATE-62E17C/report.md",
    "docs/readiness/INIT-MANDATE-62E17C/questions.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "yes", "rows": {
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
      "V4": {"verdict": "PASS", "severity": "none", "quote": "Whether the service can read its release tag at all is ASM-01's concern, not this section's."},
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
  "red_team": {
    "verdict": "RIVAL",
    "rival_shape": "The tag stays in the health answer, shown only to callers presenting the operator credential; the up/down answer stays open for probes",
    "same_job": true,
    "assumption": "Assumption: a release tag is non-personal and harmless to every caller of the health answer. Evidence: Weak",
    "removes_cost": "every caller who can reach the health answer sees the tag (PDC-02 exposure)"
  },
  "recommend": {"action": "draft-rival", "n": 2, "reasons": [
    {"id": "1", "text": "candidate 1 is handover yes alone: R1-R15, V1-V6 and H1 all PASS, zero material FAILs, zero Critical; the round-1 V4 finding is resolved in the Performance line"},
    {"id": "2", "text": "the red team is RIVAL: the operator-credentialed tag does the same job and removes the every-caller exposure of candidate 1 (PDC-02)"},
    {"id": "3", "text": "no blocks true question is open; OPQ-01, OPQ-02 and OPQ-03 are non-blocking with defaults, and PDC-01 to PDC-03 are answered"},
    {"id": "4", "text": "candidate 1 is the only candidate, n=1 is below the n-max of 4, and no escalation is answered, so the facts give draft-rival after the red team; the red-team skip question is the owner's choice"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
