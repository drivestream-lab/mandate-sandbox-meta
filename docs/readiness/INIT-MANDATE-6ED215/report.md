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

# Readiness — INIT-MANDATE-6ED215 (round 1)

## impact

One candidate: candidate 1, "Name the route in 404 answers". It is not handover-ready. Two critical FAILs (V3, V4) and one material FAIL (R15) all come from wording the Senior Product Manager has now answered but the PRD does not yet carry. Recommendation: `revise` candidate 1 (`/write-prd` revise, round 2). No candidate is promoted and no red team is run this round.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc`, status `planned`, teams `mandate-sandbox-devs` and `mandate-pe`. The candidate's owner and its error answers match that entry. No as-built code is mapped.

## questions

Both questions are in `questions.md`, with their answers recorded.

- **Q1 of 2 — wrong-method answers on existing paths (MAN-844).** Answer A: only the 404 answer changes; a wrong method on an existing path keeps its current error form. Its consequence: REQ-01 and JRN-01 step 2 must stop promising a 404 for a wrong method.
- **Q2 of 2 — success verdict between half and every tester (MAN-845).** Answer B, cut-off 100%: success is every tester who takes part reading the method and path in one try; any miss is failed; no band between. Its consequence: the "failed if fewer than half do" line in the success measure must be replaced.

Neither question blocks what gets built; both are answered and must be folded in by `revise`.

## eval

### Lint

`prd_lint.py docs/prd/INIT-MANDATE-6ED215/1.md`: PASS. Lint does not overrule any row below.

### Candidate 1 — pass 1 (R1–R15)

| ID | Verdict | Material | Quote (candidate 1) |
|---|---|---|---|
| R1 | PASS | yes | "A tester who sends a request and gets a 404 can tell, from that answer alone, which request missed." Why-now names a need (lost time), not a decision. |
| R2 | PASS | yes | "CAP-01 ... REQ-01, REQ-02, REQ-03"; "CAP-02 ... REQ-04"; every REQ cites a CAP. |
| R3 | PASS | yes | REQ-01: "The 404 answer names the method and the path the request asked for." (condition, result, evidence live) |
| R4 | PASS | yes | "Other categories: empty is N/A ... Waiting is N/A (nothing makes the tester wait)." Negative-path table covers REQ-02, REQ-01, REQ-04. |
| R5 | PASS | yes | "The caller who sent the request. Only this caller receives the 404 answer." Service team, exact-text consumers and the facilitator are actors. |
| R6 | PASS | yes | "No new boundary. The 404 answer is the service's existing answer to its caller." Exact-text consumers are watched through ASM-03. |
| R7 | PASS | no | "Performance: N/A ..."; "Observability: N/A ..."; all eight areas specified or N/A with why. |
| R7a | PASS | yes | "the method and path a caller sends are shown back ... Handling: plain text, not interpreted (REQ-04, PDC-04)." |
| R7b | PASS | yes | "Privacy: the method and path go back to the caller who sent them ... (data flows: none)." |
| R8 | PASS | yes | ASM-02: "none (checkable; nobody has checked ...)", kill, confirm-by mandate-sandbox-devs at prd-gate. ASM-01 is a kill assumption with evidence "assumed", so the rule for evidence "none" does not apply; confirm-by "at release" is noted, not scored. |
| R9 | PASS | yes | "OPQ-01 ... blocking no, required by spec"; "OPQ-02 ... owner PM". |
| R10 | PASS | yes | "Adjacent lines: none changed." INIT-MANDATE-001 and INIT-MANDATE-009 named with why. |
| R11 | PASS | yes | REQ-01: "The 404 answer names the method and the path the request asked for." No route, layout or storage in REQ text. |
| R12 | PASS | yes | JRN-02 (other errors unchanged) and JRN-03 (markup shown as text) are not in the brief. |
| R13 | PASS | no | "owns the 404 answer text ... mandate-sandbox-svc" matches catalogue. |
| R14 | PASS | yes | "JRN-01 ... CAP-01"; "JRN-02 ... CAP-01"; "JRN-03 ... CAP-02"; all defined. |
| R15 | FAIL | yes | "Threshold: every tester who takes part; failed if fewer than half do." A 50–99% result gets no verdict. Answered by MAN-845 (B, cut-off 100%); the PRD text still carries the old line. |

### Candidate 1 — pass 2 (V1–V6)

| ID | Verdict | Severity | Quote (candidate 1) |
|---|---|---|---|
| V1 | PASS | none | "The 404 answer names the method and the path the request asked for." Requirement, not design. |
| V2 | PASS | none | "INIT-MANDATE-009 does not state a 404 answer and no line of it is changed here." Checked against live `docs/prd/INIT-MANDATE-009.md` and `001.md`: neither states a 404 answer. No other in-flight candidate. |
| V3 | FAIL | critical | "A request for a route that does not exist (any method, any path)" (REQ-01). A wrong method on an existing path is inside "any method" but is out of scope (MAN-844, A). A spec writer would have to guess the user-visible answer. |
| V4 | FAIL | critical | JRN-01 step 1 "a method or path the service does not serve" then step 2 "The service answers 404", against REQ-02 "An error answer that is not a 404 ... keeps its current form". The two sections disagree for a wrong method on a served path (MAN-844). |
| V5 | FAIL | should-fix | "outline, 'Which shape answers the 404 job' (Q1)" (decisions PDC-01); "PM is asked again (Q1)" (ASM-02 default); "outline assumed" (non-goals). Cites walk-time papers and bare Q numbers. |
| V6 | N/A | none | absent: no red-team rival in this candidate; red team is not run while the candidate is handover no (skill § Sequence step 6). |

Further should-fix wording (not separately scored; folded into V3 cure): "keeps its current form" (REQ-02), "as today" (JRN-02 step 2; negative paths unavailable and the repeat line) point at today's error answers, which the PRD does not define. Fix: say they are unchanged by this PRD.

### Candidate 1 — pass 3 (H1)

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | Manifest checked item by item: `untrusted_input` (the method and path a caller sends) with REQ-04 and PDC-04 (plain text, not interpreted) holds. `negative_paths` cite REQ-02 (error), REQ-01 (repeat), REQ-04 (markup) and each covers its category. `success.counted_by` actor matches the tester reading in the prose. `assumptions` kill and evidence fields match ASM-01 to ASM-03. `adjacent` and `exposures` are empty and no prose line declares a new exposure. `data_flows` is empty and the prose states none. |

### Counts and handover

- Material FAIL: 1 (R15).
- Critical: 2 (V3, V4).
- Should-fix: 1 (V5), plus the dangling-wording items above.
- Lint: clean.
- **Handover: no.**

### Comparison

One candidate only; no comparison table.

### Recommendation

`revise` on candidate 1 (latest, n=1). Numbered reasons:

1. Candidate 1 is handover no: critical V3 and V4 on REQ-01 and JRN-01 against REQ-02, and material R15 on the success threshold.
2. The answer to Q1 (MAN-844, A) applies to candidate 1 and is not yet in the PRD: REQ-01 and JRN-01 step 2 must be narrowed to a route that does not exist.
3. The answer to Q2 (MAN-845, B, cut-off 100%) applies to candidate 1 and is not yet in the PRD: the "fewer than half" line must be replaced.
4. The should-fix items (V5 walk-time citations, "as today" and "current form") ride along with the same revise.

## red-team

Not run. Candidate 1 is handover no; the skill runs the red team only for a lone handover-yes candidate. It runs on round 2 if the candidate passes.

## manifest

```json
{
  "id": "INIT-MANDATE-6ED215",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-6ED215/1.md",
    "docs/outline/INIT-MANDATE-6ED215.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-6ED215/questions.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "material": true, "quote": "A tester who sends a request and gets a 404 can tell, from that answer alone, which request missed."},
        "R2": {"verdict": "PASS", "material": true, "quote": "CAP-01 maps to REQ-01, REQ-02, REQ-03; CAP-02 maps to REQ-04"},
        "R3": {"verdict": "PASS", "material": true, "quote": "The 404 answer names the method and the path the request asked for."},
        "R4": {"verdict": "PASS", "material": true, "quote": "Other categories: empty is N/A (a request always has a method and a path)."},
        "R5": {"verdict": "PASS", "material": true, "quote": "The caller who sent the request. Only this caller receives the 404 answer."},
        "R6": {"verdict": "PASS", "material": true, "quote": "No new boundary."},
        "R7": {"verdict": "PASS", "material": false, "quote": "Performance: N/A. The answer grows by the method and the path only."},
        "R7a": {"verdict": "PASS", "material": true, "quote": "the method and path a caller sends are shown back in the 404 answer ... Handling: plain text, not interpreted (REQ-04, PDC-04)."},
        "R7b": {"verdict": "PASS", "material": true, "quote": "Privacy: the method and path go back to the caller who sent them ... (data flows: none)."},
        "R8": {"verdict": "PASS", "material": true, "quote": "ASM-02 evidence none, kills_shape true, confirm by mandate-sandbox-devs at prd-gate"},
        "R9": {"verdict": "PASS", "material": true, "quote": "OPQ-01 owner PM, blocking no, required by spec"},
        "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent lines: none changed."},
        "R11": {"verdict": "PASS", "material": true, "quote": "The 404 answer names the method and the path the request asked for."},
        "R12": {"verdict": "PASS", "material": true, "quote": "JRN-03: A tester sends a request whose path contains markup."},
        "R13": {"verdict": "PASS", "material": false, "quote": "owns the 404 answer text and the every-route check (mandate-sandbox-svc, status planned)"},
        "R14": {"verdict": "PASS", "material": true, "quote": "JRN-01 maps to CAP-01; JRN-03 maps to CAP-02"},
        "R15": {"verdict": "FAIL", "material": true, "quote": "Threshold: every tester who takes part; failed if fewer than half do."},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "The 404 answer names the method and the path the request asked for."},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009 does not state a 404 answer and no line of it is changed here."},
        "V3": {"verdict": "FAIL", "severity": "critical", "quote": "A request for a route that does not exist (any method, any path)"},
        "V4": {"verdict": "FAIL", "severity": "critical", "quote": "JRN-01 step 2: The service answers 404 (against REQ-02: An error answer that is not a 404 keeps its current form)"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline, Which shape answers the 404 job (Q1)"},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no red-team rival in this candidate"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "untrusted_input matches REQ-04 and PDC-04: plain text, not interpreted"}
      },
      "adjacent_checks": [],
      "exposure_checks": [],
      "data_checks": [],
      "input_checks": [
        {"input": "the HTTP method and path a caller sends", "holds": true, "prose_id": "REQ-04", "quote": "The 404 answer shows them as plain text; they are not interpreted or run."}
      ],
      "pending_decisions": []
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no: V3 and V4 critical on REQ-01 and JRN-01 against REQ-02, and R15 material on the success threshold"},
      {"id": "2", "text": "the answer to Q1 (MAN-844, A) applies to candidate 1 and is not yet in the PRD: narrow REQ-01 and JRN-01 step 2 to a route that does not exist"},
      {"id": "3", "text": "the answer to Q2 (MAN-845, B, cut-off 100%) applies to candidate 1 and is not yet in the PRD: replace the fewer-than-half line"},
      {"id": "4", "text": "should-fix V5 and dangling as-today and current-form wording fold into the same revise"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
