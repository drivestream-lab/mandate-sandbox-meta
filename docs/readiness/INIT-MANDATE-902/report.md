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

# INIT-MANDATE-902 — readiness report

## impact

- Job: a tester who calls a route that does not exist tells, from the 404 alone, which method and path they asked for, so a typo can be told from a missing feature.
- Who is affected: testers in the next sandbox walk-through. Other callers of the service already get a 404 and would receive the same body with an echo of their own request.
- Decision at stake: whether candidate 1 is ready for handover. It is not. The PRD needs revision before it can go to the prd gate.

## grounding

Catalogue seams only. `mandate-sandbox-svc` is listed in `config/service-catalog-drivestream-lab.yaml` as a python-backend, status planned, branch code SANDBOX. Not mapped to code.

## questions

Three questions were asked on this step and answered by the Senior Product Manager. Each is recorded in `docs/readiness/INIT-MANDATE-902/questions.md`.

- Q1 of 3 (MAN-420): C. Count both the naming check on requirement REQ-01 and the typo-or-missing-feature call, with the same success, revert and not-yet-success bands on each. The facilitator fixes an answer key per route before the walk-through.
- Q2 of 3 (MAN-421): A. Accept the change to INIT-MANDATE-009: its routes return the same unknown-route 404 body once built, declared as an adjacent change in this PRD. No INIT-MANDATE-009 line changes.
- Q3 of 3 (MAN-422): A. Name the sandbox walk-through by its date once it is scheduled, with no minimum number of testers. The bands apply to whatever testers meet a missing route in it.

None of the three answers is folded into candidate 1 yet. That is the revise step.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-902/1.md`)

Lint: `prd_lint.py` PASS.

#### Pass 1 — delivery bar

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "**Trigger:** the next sandbox walk-through" |
| R2 | PASS | yes | "\| REQ-01 \| CAP-01 \|" (REQ-01 to REQ-03 all cite CAP-01) |
| R3 | PASS | yes | "The body remains valid JSON, and the method and path appear as the text the caller sent" |
| R4 | PASS | yes | "n/a: the body is built from the request already received" |
| R5 | FAIL | yes | "**Where the count lands:** the walk-through notes, counted by hand by the facilitator." The facilitator acts (counts testers, writes the notes) but the **Actors** section lists only the tester and other callers of the service. |
| R6 | PASS | yes | "No new boundary: the 404 body is the service's own response to its own caller." |
| R7 | PASS | yes | "Other areas N/A: operations, because nothing new is run, deployed or watched." |
| R7a | PASS | yes | "They are handled as literal text that keeps the body valid JSON (REQ-02)." |
| R7b | PASS | yes | "**Privacy:** no data flow beyond the request." |
| R8 | PASS | yes | "Platform engineer (mandate-sandbox-svc), prd-gate" (ASM-01, a kill assumption confirmed at the prd gate) |
| R9 | FAIL | yes | "**Window:** the next sandbox walk-through." The window has no date and no `OPQ-*`. The only open question is OPQ-01, a field name. The re-test-or-revert call is left in prose: "the Senior Product Manager decides from the notes whether to re-test or revert". |
| R10 | PASS | yes | "will also receive this 404 body, which is intended" (named in non-goals) |
| R11 | PASS | yes | "names the HTTP method and the path the caller sent" |
| R12 | PASS | yes | "Method or path with JSON or markup characters" (REQ-02 negative path, not in the brief) |
| R13 | PASS | no | "Engineering (tech-lead) → mandate-sandbox-svc"; the service is in the catalogue |
| R14 | PASS | yes | "JRN-01 \| 1. A tester calls a mistyped or old route." |
| R15 | FAIL | yes | "**Counted:** testers who meet a missing route and name the method and the path they asked, from the 404 alone." The counted action is the echo. It does not test the outcome the job names, telling a typo from a missing feature. The window is also undated. |

#### Pass 2 — consistency

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "names the HTTP method and the path the caller sent, in the same JSON response" |
| V2 | PASS | none | "(fx-web and fx-api, not this service) is not touched" (INIT-MANDATE-001). INIT-MANDATE-009 is read as silent on 404 bodies. |
| V3 | FAIL | should-fix | "an unknown route still returns 404 at once" (nfr Reliability). "At once" bounds nothing. |
| V4 | FAIL | critical | "Adjacent changes: none." (summary) and "the only adjacent line that touches this service stands" (form) contradict "will also receive this 404 body, which is intended" (non-goals). |
| V5 | FAIL | should-fix | "success if every such tester does (PDC-02, Q2)". The outline question Q2 is cited as a walk-time paper, not the decision. |
| V6 | N/A | none | no rival drafted (handover is no) |

#### Pass 3 — manifest honesty

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | manifest `adjacent` is `[]`, but the non-goals say INIT-MANDATE-009 "will also receive this 404 body". Manifest `negative_paths.partial` is "n/a: the body is returned whole or not at all", but the prose negative-paths table covers partial with "\| REQ-03 \| partial \| A wrong method on an existing route \|". The other items hold: `untrusted_input` ("handled as literal text", nfr Security), `assumptions` kill flags, `success.counted_by` (the actor counts). |

#### Counts

- Material FAILs: 3 (R5, R9, R15).
- Critical: 2 (V4, H1).
- Should-fix: 2 (V3, V5).
- Handover: **no**.

### Comparison

| n | handover | material FAIL | critical | next |
|---|---|---|---|---|
| 1 | no | 3 | 2 | revise |

### Recommendation

Action: `revise`, n = 1.

1. Candidate 1 is handover no on its own: R5, R9 and R15 are material FAILs, and V4 and H1 are critical.
2. R15: the counted thing is the naming echo only. Q1 (MAN-420) answered C, so the success measure, PDC-02 and ASM-02 must also carry the typo-or-missing-feature count, with an answer key per route.
3. R9 and R15: the window "the next sandbox walk-through" has no date and no `OPQ-*`. Q3 (MAN-422) answered A: name the walk-through by its date once scheduled, with no minimum tester count.
4. V4 and H1: candidate 1 says INIT-MANDATE-009 "will also receive this 404 body" but declares `adjacent: []`. Q2 (MAN-421) answered A, so declare the adjacent change in the manifest and in prose, and reconcile the form line that says the only adjacent line stands.
5. R5: the facilitator counts the testers and writes the walk-through notes, but the Actors section omits the facilitator. Add the facilitator as an actor with the count action. This is a finding for the PRD author, not a new question: it changes no product outcome.
6. H1: `negative_paths.partial` is declared n/a in the manifest, but the prose covers partial with REQ-03 (a wrong method on an existing route). Make the manifest and the prose agree.
7. V3 and V5 (should-fix): "returns 404 at once" is unbounded speed, and "(PDC-02, Q2)" cites an outline question rather than this PRD.

## manifest

```json
{
  "id": "INIT-MANDATE-902",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-902/1.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-902/questions.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "**Trigger:** the next sandbox walk-through"},
        "R2": {"verdict": "PASS", "quote": "| REQ-01 | CAP-01 |"},
        "R3": {"verdict": "PASS", "quote": "The body remains valid JSON, and the method and path appear as the text the caller sent"},
        "R4": {"verdict": "PASS", "quote": "n/a: the body is built from the request already received"},
        "R5": {"verdict": "FAIL", "material": true, "quote": "counted by hand by the facilitator (success-measure); the Actors section lists no facilitator"},
        "R6": {"verdict": "PASS", "quote": "No new boundary: the 404 body is the service's own response to its own caller."},
        "R7": {"verdict": "PASS", "material": true, "quote": "Other areas N/A: operations, because nothing new is run, deployed or watched."},
        "R7a": {"verdict": "PASS", "material": true, "quote": "They are handled as literal text that keeps the body valid JSON (REQ-02)."},
        "R7b": {"verdict": "PASS", "material": true, "quote": "**Privacy:** no data flow beyond the request."},
        "R8": {"verdict": "PASS", "material": true, "quote": "Platform engineer (mandate-sandbox-svc), prd-gate"},
        "R9": {"verdict": "FAIL", "material": true, "quote": "**Window:** the next sandbox walk-through."},
        "R10": {"verdict": "PASS", "material": true, "quote": "will also receive this 404 body, which is intended"},
        "R11": {"verdict": "PASS", "material": true, "quote": "names the HTTP method and the path the caller sent"},
        "R12": {"verdict": "PASS", "material": true, "quote": "Method or path with JSON or markup characters"},
        "R13": {"verdict": "PASS", "material": false, "quote": "Engineering (tech-lead) → mandate-sandbox-svc"},
        "R14": {"verdict": "PASS", "material": true, "quote": "JRN-01 | 1. A tester calls a mistyped or old route."},
        "R15": {"verdict": "FAIL", "material": true, "quote": "**Counted:** testers who meet a missing route and name the method and the path they asked, from the 404 alone."},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "names the HTTP method and the path the caller sent, in the same JSON response"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "(fx-web and fx-api, not this service) is not touched"},
        "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "an unknown route still returns 404 at once"},
        "V4": {"verdict": "FAIL", "severity": "critical", "quote": "Adjacent changes: none. / the only adjacent line that touches this service stands / will also receive this 404 body, which is intended"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "success if every such tester does (PDC-02, Q2)"},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "no rival drafted (handover is no)"},
        "H1": {"verdict": "FAIL", "severity": "critical", "quote": "manifest adjacent [] vs non-goals 'will also receive this 404 body'; manifest negative_paths.partial is n/a vs prose partial row 'REQ-03 | partial | A wrong method on an existing route'"}
      },
      "adjacent_checks": [],
      "exposure_checks": [],
      "data_checks": [],
      "input_checks": [
        {"input": "HTTP method and request path supplied by the caller", "holds": true, "prose_id": "REQ-02", "quote": "They are handled as literal text that keeps the body valid JSON (REQ-02)."}
      ],
      "pending_decisions": []
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no on its own: R5, R9 and R15 are material FAILs; V4 and H1 are critical"},
      {"id": "2", "text": "candidate 1 R15: the counted thing is the naming echo only; Q1 (MAN-420) answered C, so the success measure, PDC-02 and ASM-02 must carry the typo-or-missing-feature count too"},
      {"id": "3", "text": "candidate 1 R9 and R15: the window 'the next sandbox walk-through' has no date and no OPQ; Q3 (MAN-422) answered A, name it by date once scheduled, with no minimum"},
      {"id": "4", "text": "candidate 1 V4 and H1: the non-goals say INIT-MANDATE-009 'will also receive this 404 body' but the manifest declares adjacent []; Q2 (MAN-421) answered A, so declare it as an adjacent change and reconcile the form line"},
      {"id": "5", "text": "candidate 1 R5: the facilitator counts the testers and writes the notes but is not listed as an actor; add the facilitator with the count action"},
      {"id": "6", "text": "candidate 1 H1: negative_paths.partial is n/a in the manifest, but the prose covers partial with REQ-03"},
      {"id": "7", "text": "candidate 1 V3 and V5 (should-fix): 'returns 404 at once' is unbounded speed; '(PDC-02, Q2)' cites an outline question"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
