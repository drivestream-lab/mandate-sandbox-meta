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

# INIT-MANDATE-902 — readiness report (round 3)

## impact

- Job: a tester who calls a route that does not exist tells, from the 404 alone, which method and path they asked for, so a typo can be told from a missing feature.
- Who is affected: testers in the sandbox walk-through. Other callers of the service already get a 404 and would receive the same body with an echo of their own request.
- Decision at stake: whether candidate 1 goes to the prd gate. It is handover yes. The Senior Product Manager chose to promote it as it stands (Q6, MAN-429), with the red-team skip (Q5, MAN-428).

## grounding

Catalogue seams only. `mandate-sandbox-svc` is listed in `config/service-catalog-drivestream-lab.yaml` as a python-backend, status planned, branch code SANDBOX. Not mapped to code.

## questions

Six questions were asked on this step, all answered by the Senior Product Manager. Each is recorded in `docs/readiness/INIT-MANDATE-902/questions.md`.

- Q1 of 3 (MAN-420): C. Count both the naming check and the typo-or-missing-feature call, with the same bands on each. Folded (PDC-03).
- Q2 of 3 (MAN-421): A. Accept the change to INIT-MANDATE-009 as a declared adjacent change. Folded (PDC-05).
- Q3 of 3 (MAN-422): A. Name the walk-through by its date once scheduled, no minimum number of testers. Folded (PDC-04, OPQ-02).
- Q4 of 4 (MAN-425): A. Zero testers who meet a missing route is not yet a success. Folded in round 3 (PDC-06, success-measure Threshold).
- Q5 of 6 (MAN-428): B. Promote candidate 1 without a red-team rival. Conditions for prd-pr-action carried below.
- Q6 of 6 (MAN-429): A. Promote candidate 1 to the prd gate as it stands. Comment 06dd2dd6 on MAN-429.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-902/1.md`)

Lint: `prd_lint.py` PASS (run this round). Rows follow `references/checks.md`. Round 2's labels for R5, R9 and R15 did not match that rubric; they are re-scored here by the rubric's own text.

#### Pass 1 — delivery bar

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "**Trigger:** the next sandbox walk-through" |
| R2 | PASS | yes | "\| REQ-01 \| CAP-01 \|" (REQ-01 to REQ-03 all cite CAP-01) |
| R3 | PASS | yes | "names the HTTP method and the path the caller sent, in the same JSON response" (REQ-01, live) |
| R4 | PASS | yes | "n/a: the body is built from the request already received, with no dependency" |
| R5 | PASS | yes | "**Walk-through facilitator:** before the session fixes the answer key" (actors) |
| R6 | PASS | yes | "No new boundary: the 404 body is the service's own response to its own caller." |
| R7 | PASS | yes | "Other areas N/A: operations, because nothing new is run, deployed or watched." |
| R7a | PASS | yes | "They are handled as literal text that keeps the body valid JSON (REQ-02)." |
| R7b | PASS | yes | "**Privacy:** no data flow beyond the request." |
| R8 | PASS | yes | "Platform engineer (mandate-sandbox-svc), prd-gate" (ASM-01, kill assumption with evidence none, confirmed at the prd gate) |
| R9 | PASS | yes | "\| OPQ-02 \| On what date is the sandbox walk-through, the success window? \| PM \| no \| release \|" (both OPQs carry owner, blocking, required-by and default; the zero-tester guess-point is now PDC-06) |
| R10 | PASS | yes | "changes by one declared line: once its routes are built, an unknown route on them returns this 404 body" |
| R11 | PASS | yes | "names the HTTP method and the path the caller sent" (REQ-01 observable result) |
| R12 | PASS | yes | "Method or path with JSON or markup characters" (REQ-02 negative path, not in the brief) |
| R13 | PASS | no | "Engineering (tech-lead) → mandate-sandbox-svc"; the service is in the catalogue |
| R14 | PASS | yes | "1. A tester calls a mistyped or old route." (JRN-01, defined) |
| R15 | PASS | yes | "on two counts, each from the 404 alone" (counted action is the tester's naming and call; threshold, window and destination set) |

#### Pass 2 — consistency

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "names the HTTP method and the path the caller sent, in the same JSON response" |
| V2 | PASS | none | "is not touched. It stands." (non-goals, INIT-MANDATE-001). INIT-MANDATE-001 has no 404 or unknown-route text, so nothing is contradicted. INIT-MANDATE-009 has no unknown-route line; its "Adjacent lines: none" is the claim PDC-05 declares amended. Observation for the PM, not a candidate defect: INIT-MANDATE-009 says "`docs/prd/` holds no live PRD", which is stale. |
| V3 | FAIL | should-fix | "Status and body are exactly as they are today" (REQ-03); nfr Reliability says "as it does today". The referent is today's body in `intent` and `rollback`, so it is not undefined, but the wording should point at it. Write-prd fixes it; it does not change what is built. |
| V4 | PASS | none | "its routes, once built, return this 404 body" (summary) agrees with non-goals and manifest `adjacent`. |
| V5 | FAIL | should-fix | "the brief says \"often\"" (why-now) cites a source outside the repo. The decisions Source column also cites "readiness" and "outline" papers by name and bare Q-ids. Provenance only: no user-visible rule depends on it. Write-prd fixes it. |
| V6 | N/A | none | absent: no rival in the PRD (red-team skip, Q5 answered B) |

#### Pass 3 — manifest honesty

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | Item by item in the manifest: `adjacent` INIT-MANDATE-009 `amended` matches PDC-05 ("No line of its PRD is reversed or edited"); `untrusted_input` matches REQ-02 and nfr Security; `negative_paths` categories match REQ-01 (repeat) and REQ-02 (error); `success.counted_by` actor matches the tester's naming and call; `exposures` [] matches "Nothing new is shown to anyone who did not send the request."; `data_flows` [] matches nfr Privacy; ASM-01 and ASM-02 `kills_shape` and `evidence` match their table rows. |

#### Counts

- Material FAILs: 0.
- Critical: 0.
- Should-fix: 2 (V3, V5). Wording only; neither blocks handover.
- Handover: **yes**.

#### Round history

- Round 1: `revise`. Failed: R5, R9, R15, V3, V4, V5, H1 (V4 and H1 critical).
- Round 2: `revise`. Failed: R9 (material: zero-tester case not in the PRD, Q4 unfolded), V3 (should-fix: answer-key condition not stated).
- Round 3: R9 and the answer-key condition now PASS (PDC-06 in success-measure Threshold and manifest `threshold`; answer-key condition in success-measure Counted). Handover yes.

### Comparison

| n | handover | material FAIL | critical | next |
|---|---|---|---|---|
| 1 | yes | 0 | 0 | promote (Q6, option A) |

### Recommendation

Action: `promote`, n = 1.

1. Candidate 1 is handover yes alone: zero material FAILs and zero Critical; `prd_lint` is clean.
2. The red team ran and the Senior Product Manager chose the red-team skip (Q5, B). The rival (response-header shape, `removes_cost` the two new JSON fields) was named, not drafted. PDC-01 had already rejected the header shape.
3. Q1 to Q6 are answered and folded into the PRD (PDC-03, PDC-04, PDC-05, PDC-06; OPQ-02 dated in the release plan), including the zero-tester case that failed R9 in round 2.
4. V3 and V5 are should-fix wording rows. They change no requirement and are for write-prd after promotion.

Conditions the Senior Product Manager attached (Q5 and Q6). They gate later calls, not this readiness verdict:
- Before `prd-pr-action`: the PRD states the two new JSON fields as additive (nfr Migration says "gains two fields"; the word is missing), keeps ASM-02 open with its owner named (Senior Product Manager, release), and passes `check.py write-prd`.
- Before `prd-pr-action`: ASM-01 (an unknown-route 404 changes without changing other statuses or `GET /health`) is confirmed by the Platform engineer on the thread. ASM-01 is still open.
- OPQ-01 (the field names `method` and `path`) is non-blocking; write-prd confirms them.

## red-team

1. **Why:** testers meet unknown routes and get `{"detail": "Not Found"}`. The harm is low and falls on testers, who lose time on typos the 404 does not explain (assumed; intent and why-now).
2. **Simplicity:** the README route list (PDC-01 option C) is cheaper, but it leaves the session and does not say which request failed.
3. **Tradeoff:** every unknown-route 404 changes for every caller, and the body gains two public JSON fields (nfr Migration).
4. **Assumption:** "an echoed method and path lets a tester tell a typo from a missing feature." Evidence: None (ASM-02, assumed).
5. **Failure:** easy to un-build; revert restores `{"detail": "Not Found"}`. It gets harder once a client parses the new fields.
6. **Alternative path (not drafted):** return the method and path in an `X-Unknown-Route` response header and leave the JSON body unchanged. It removes the two new JSON fields. It is the shape PDC-01 already rejected, so the rival re-opens a decided question.

Skipped by the Senior Product Manager (Q5, option B): promote without a rival.

## manifest

```json
{
  "id": "INIT-MANDATE-902",
  "round": 3,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R5", "R9", "R15", "V3", "V4", "V5", "H1"]},
    {"round": 2, "action": "revise", "failed": ["R9", "V3"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-902/1.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-902/questions.md",
    "docs/readiness/INIT-MANDATE-902/report.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {"verdict": "PASS", "material": true, "quote": "**Trigger:** the next sandbox walk-through"},
        "R2": {"verdict": "PASS", "material": true, "quote": "| REQ-01 | CAP-01 |"},
        "R3": {"verdict": "PASS", "material": true, "quote": "names the HTTP method and the path the caller sent, in the same JSON response"},
        "R4": {"verdict": "PASS", "material": true, "quote": "n/a: the body is built from the request already received, with no dependency"},
        "R5": {"verdict": "PASS", "material": true, "quote": "**Walk-through facilitator:** before the session fixes the answer key"},
        "R6": {"verdict": "PASS", "material": true, "quote": "No new boundary: the 404 body is the service's own response to its own caller."},
        "R7": {"verdict": "PASS", "material": true, "quote": "Other areas N/A: operations, because nothing new is run, deployed or watched."},
        "R7a": {"verdict": "PASS", "material": true, "quote": "They are handled as literal text that keeps the body valid JSON (REQ-02)."},
        "R7b": {"verdict": "PASS", "material": true, "quote": "**Privacy:** no data flow beyond the request."},
        "R8": {"verdict": "PASS", "material": true, "quote": "Platform engineer (mandate-sandbox-svc), prd-gate"},
        "R9": {"verdict": "PASS", "material": true, "quote": "| OPQ-02 | On what date is the sandbox walk-through, the success window? | PM | no | release |"},
        "R10": {"verdict": "PASS", "material": true, "quote": "changes by one declared line: once its routes are built, an unknown route on them returns this 404 body"},
        "R11": {"verdict": "PASS", "material": true, "quote": "names the HTTP method and the path the caller sent"},
        "R12": {"verdict": "PASS", "material": true, "quote": "Method or path with JSON or markup characters"},
        "R13": {"verdict": "PASS", "material": false, "quote": "Engineering (tech-lead) → mandate-sandbox-svc"},
        "R14": {"verdict": "PASS", "material": true, "quote": "1. A tester calls a mistyped or old route."},
        "R15": {"verdict": "PASS", "material": true, "quote": "on two counts, each from the 404 alone"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "names the HTTP method and the path the caller sent, in the same JSON response"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "is not touched. It stands."},
        "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "Status and body are exactly as they are today"},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "its routes, once built, return this 404 body"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "the brief says \"often\""},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no rival in the PRD (red-team skip, Q5 answered B)"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "They are handled as literal text that keeps the body valid JSON (REQ-02)."}
      },
      "adjacent_checks": [
        {"prd": "INIT-MANDATE-009", "line": "routes built under INIT-MANDATE-009 (post, list, find by tag) answer an unknown route with this PRD's 404 body; no line of its PRD changes", "declared_effect": "amended", "holds": true, "prose_id": "PDC-05", "quote": "once its routes are built, an unknown route on them returns this 404 body"}
      ],
      "exposure_checks": [],
      "data_checks": [],
      "input_checks": [
        {"input": "HTTP method and request path supplied by the caller", "holds": true, "prose_id": "REQ-02", "quote": "They are handled as literal text that keeps the body valid JSON (REQ-02)."}
      ],
      "pending_decisions": []
    }
  ],
  "red_team": {"verdict": "SKIP", "rival_shape": "method and path in an X-Unknown-Route response header; JSON body unchanged", "same_job": true, "assumption": "an echoed method and path lets a tester tell a typo from a missing feature", "removes_cost": "the two new JSON fields in the 404 body", "red_team_skip": {"q": "Q5", "why": "Senior Product Manager chose B: promote candidate 1 without a red-team rival; PDC-01 already weighed the header shape"}},
  "recommend": {
    "action": "promote",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover yes alone: zero material FAILs and zero Critical; prd_lint clean"},
      {"id": "2", "text": "candidate 1 red team: rival named (X-Unknown-Route header, removes the two new JSON fields) and skipped by the Senior Product Manager (Q5, B)"},
      {"id": "3", "text": "candidate 1 folds Q1 to Q6 (PDC-03, PDC-04, PDC-05, PDC-06): R9 zero-tester case now in success-measure Threshold"},
      {"id": "4", "text": "candidate 1 V3 and V5 are should-fix wording rows; they change no requirement and are for write-prd after promotion"}
    ]
  },
  "promote_decision": {"q": "Q6", "chosen_n": 1, "why": "A — promote candidate 1 to the prd gate as it stands (Senior Product Manager, MAN-429)", "answers": []},
  "red_team_skip": {"q": "Q5", "why": "B — promote candidate 1 without a red-team rival"},
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
