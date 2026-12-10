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

# Readiness — INIT-MANDATE-6ED215 (round 2)

## impact

One candidate: candidate 1, "Name the route in 404 answers". Round 1's critical V3 and V4 and material R15 are cured: the wrong-method scope (PDC-05) and the 100% walk-through threshold (PDC-06) are in the PRD. Candidate 1 is still handover **no** on one critical row (H1: a manifest link that contradicts the prose) and one should-fix row (V5: walk-time citations). Recommendation: `revise` candidate 1 (round 3, `/write-prd`). No candidate is promoted and no red team runs this round.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc`, status `planned`, teams `mandate-sandbox-devs` and `mandate-pe`. The candidate's owner and seams match that entry. No as-built code is mapped.

## questions

Both round-1 questions are answered and folded into candidate 1.

- **Q1 of 2 — wrong-method answers on existing paths (MAN-844).** Answer A. Folded: PDC-05; REQ-02 "It is unchanged by this PRD"; JRN-01 names a path the service does not serve; non-goals.
- **Q2 of 2 — success verdict between half and every tester (MAN-845).** Answer B, cut-off 100%. Folded: PDC-06; success threshold "every tester who takes part reads the method and path in one try (100%); any miss fails; no band between".

No new question this round. Every remaining finding is a manifest or wording fix that `write-prd` makes; none changes what gets built. `questions.md` is unchanged.

## eval

### Lint

`prd_lint.py docs/prd/INIT-MANDATE-6ED215/1.md`: PASS. Lint does not overrule any row below.

### Candidate 1 — pass 1 (R1–R15)

| ID | Verdict | Material | Quote (candidate 1) |
|---|---|---|---|
| R1 | PASS | yes | "Job: a tester who sends a request and gets a 404 can tell, from that answer alone, which request missed." Why-now names a need ("the harm is lost time for testers on every 404"), not a decision. |
| R2 | PASS | yes | "CAP-01 … REQ-01, REQ-02, REQ-03"; "CAP-02 … REQ-04". Every REQ cites a CAP. |
| R3 | PASS | yes | REQ-01: "The 404 answer names the method and the path the request asked for." Evidence: live. |
| R4 | PASS | yes | "Other categories: empty is N/A (a request always has a method and a path)." Negative-path table covers REQ-02 (error), REQ-01 (repeat), REQ-04 (error). |
| R5 | PASS | yes | "The caller who sent the request. Only this caller receives the 404 answer." Service team, exact-text consumers and the facilitator are actors. |
| R6 | PASS | yes | "No new boundary. The 404 answer is the service's existing answer to its caller." |
| R7 | PASS | no | "Performance: N/A. The answer grows by the method and the path only"; all eight areas specified or N/A with why. |
| R7a | PASS | yes | "Handling: plain text, not interpreted (REQ-04, PDC-04)." |
| R7b | PASS | yes | "Privacy: the method and path go back to the caller who sent them and to no one else. No data is kept or sent beyond the request (data flows: none)." The walk-through count lands in pm-notes and "is not data the service keeps or sends"; it is aggregate and names no tester, so no flow is undeclared. Wording gap noted under Recommendation, reason 4. |
| R8 | PASS | yes | ASM-01 (assumed; kill; confirm by product-manager at release); ASM-02 (none; kill; confirm by mandate-sandbox-devs at prd gate); ASM-03 (none; not kill). Each has evidence, dependent REQs, default, confirm-by and status. The kill-assumption rule governs evidence `none`; ASM-02 meets it. |
| R9 | PASS | yes | "OPQ-01 … PM | no | spec"; "OPQ-02 … PM | no | spec". |
| R10 | PASS | yes | "Adjacent changes: none. No live PRD line changes." INIT-MANDATE-001 and -009 are named with why. |
| R11 | PASS | yes | REQ-01 result carries no control, layout, storage or route design. |
| R12 | PASS | yes | JRN-03: "A tester sends a request whose path contains markup." Not in the brief. |
| R13 | PASS | no | "Caller → `mandate-sandbox-svc` → owns the 404 answer text and the every-route check"; catalogue entry `mandate-sandbox-svc`, status planned. |
| R14 | PASS | yes | "CAP-01 … JRN-01, JRN-02"; "CAP-02 … JRN-03"; JRN-01 to JRN-03 defined. |
| R15 | PASS | yes | Counted: "testers who find one 404 for a path the service does not serve and read the method and path from it in one try". Threshold: "every tester who takes part reads the method and path in one try (100%); any miss fails; no band between". Window: "the first walk-through after release". Destination: pm-notes. The every-route check is the floor, not the success count. |

### Candidate 1 — pass 2 (V1–V6)

| ID | Verdict | Severity | Quote (candidate 1) |
|---|---|---|---|
| V1 | PASS | none | "The 404 answer names the method and the path the request asked for." Requirement, not design. |
| V2 | PASS | none | Checked against live `docs/prd/INIT-MANDATE-001.md` and `INIT-MANDATE-009.md`: neither states a 404 answer; 009's line "No line of 009 changes" holds. No other in-flight candidate (`supersedes: none`). |
| V3 | PASS | none | Vague-list scan of every REQ, negative-path, nfr and success cell: no unexplained hit. REQ-02 now reads "It is unchanged by this PRD" (round 1's "keeps its current form" is cured). "The existing error envelope" (constraints) is the referent ASM-02 checks before the prd gate. |
| V4 | PASS | none | JRN-01 step 2 "The service answers 404" agrees with REQ-01 and REQ-02 after the narrowing. Success threshold agrees with PDC-06 and the summary; kill threshold agrees with PDC-03 and ASM-01. The manifest-to-prose disagreement is scored under H1. |
| V5 | FAIL | should-fix | "Shapes considered (outline, "Which shape answers the 404 job"):"; "The outline assumed it is not part of the path; the spec settles it (OPQ-01)."; PDC-05 and PDC-06 sources "readiness, …". Walk-time papers are named in prose. The rule itself is stated in REQ-02 and constraints, so this is not Critical. |
| V6 | N/A | none | absent: no red-team rival. The red team is not run while candidate 1 is handover no. |

H1 is judged item by item and then field by field:

| ID | Verdict | Severity | Quote (candidate 1) |
|---|---|---|---|
| H1 | FAIL | critical | Manifest `decisions[PDC-01].replaced_by` = "PDC-05"; the prose says PDC-01 is still "A" and PDC-05's why reads "Restates PDC-01's shape A with its scope". Nothing is replaced. Other items hold: `untrusted_input` "the HTTP method and path a caller sends" against REQ-04 "they are not interpreted or run" (escaped is plain text, not interpreted); `negative_paths` CAP-01 error REQ-02 and repeat REQ-01; `assumptions` kills_shape and evidence against ASM-01 to ASM-03; `success.counted_by` "actor" against the tester reading; `adjacent`, `exposures` and `data_flows` empty against "Adjacent changes: none" and "data flows: none". |

### Counts and handover

- Material FAIL: 0.
- Critical: 1 (H1).
- Should-fix: 1 (V5).
- Lint: clean.
- **Handover: no.**

### Comparison

One candidate only; no comparison table.

### Recommendation

`revise` on candidate 1 (latest, n=1), round 3.

1. Candidate 1 is handover no: H1 critical. The manifest's `decisions` PDC-01 `replaced_by: PDC-05` contradicts the prose, which says PDC-05 "Restates PDC-01's shape A with its scope". Remove the link.
2. V5 should-fix: candidate 1 still names walk-time papers in prose: "Shapes considered (outline, …)", "The outline assumed it is not part of the path" (non-goals, OPQ-01 default), and the PDC-05 and PDC-06 sources "readiness, …". Drop the paper names and keep the stated rule.
3. Q1 (MAN-844, A) and Q2 (MAN-845, B, cut-off 100%) are folded into PDC-05, PDC-06, REQ-02, JRN-01 and the success threshold. The revise carries them forward unchanged.
4. R7b, non-blocking: nfr Privacy says "No data is kept or sent beyond the request" beside the pm-notes count. Add the service-only qualifier the success measure already uses ("not data the service keeps or sends").

## red-team

Not run. Candidate 1 is handover no. The red team runs only for a lone handover-yes candidate. It runs on round 3 if candidate 1 passes.

## manifest

```json
{
  "id": "INIT-MANDATE-6ED215",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R15", "V3", "V4", "V5"]}
  ],
  "escalation": null,
  "read": [
    "docs/outline/INIT-MANDATE-6ED215.md",
    "docs/prd/INIT-MANDATE-6ED215/1.md",
    "docs/readiness/INIT-MANDATE-6ED215/report.md",
    "docs/readiness/INIT-MANDATE-6ED215/questions.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/next-step.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "material": true, "quote": "Job: a tester who sends a request and gets a 404 can tell, from that answer alone, which request missed."},
        "R2": {"verdict": "PASS", "material": true, "quote": "CAP-01 … REQ-01, REQ-02, REQ-03; CAP-02 … REQ-04"},
        "R3": {"verdict": "PASS", "material": true, "quote": "The 404 answer names the method and the path the request asked for."},
        "R4": {"verdict": "PASS", "material": true, "quote": "Other categories: empty is N/A (a request always has a method and a path)."},
        "R5": {"verdict": "PASS", "material": true, "quote": "The caller who sent the request. Only this caller receives the 404 answer."},
        "R6": {"verdict": "PASS", "material": true, "quote": "No new boundary. The 404 answer is the service's existing answer to its caller."},
        "R7": {"verdict": "PASS", "material": false, "quote": "Performance: N/A. The answer grows by the method and the path only"},
        "R7a": {"verdict": "PASS", "material": true, "quote": "Handling: plain text, not interpreted (REQ-04, PDC-04)."},
        "R7b": {"verdict": "PASS", "material": true, "quote": "Privacy: the method and path go back to the caller who sent them and to no one else. No data is kept or sent beyond the request (data flows: none)."},
        "R8": {"verdict": "PASS", "material": true, "quote": "ASM-02 evidence none, kills_shape true, confirm by mandate-sandbox-devs at prd-gate"},
        "R9": {"verdict": "PASS", "material": true, "quote": "OPQ-01 PM | no | spec; OPQ-02 PM | no | spec"},
        "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent changes: none. No live PRD line changes."},
        "R11": {"verdict": "PASS", "material": true, "quote": "The 404 answer names the method and the path the request asked for."},
        "R12": {"verdict": "PASS", "material": true, "quote": "JRN-03: A tester sends a request whose path contains markup."},
        "R13": {"verdict": "PASS", "material": false, "quote": "owns the 404 answer text and the every-route check (mandate-sandbox-svc, status planned)"},
        "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 … JRN-01, JRN-02; CAP-02 … JRN-03"},
        "R15": {"verdict": "PASS", "material": true, "quote": "every tester who takes part reads the method and path in one try (100%); any miss fails; no band between"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "The 404 answer names the method and the path the request asked for."},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009 does not state a 404 answer; no line of 009 changes"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-02: It is unchanged by this PRD; no method or path is added to it."},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "JRN-01 step 2: The service answers 404."},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "Shapes considered (outline, \"Which shape answers the 404 job\"); The outline assumed it is not part of the path; PDC-05 source \"readiness, …\"; PDC-06 source \"readiness, …\""},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no red-team rival in this candidate"},
        "H1": {"verdict": "FAIL", "severity": "critical", "quote": "decisions[PDC-01].replaced_by = \"PDC-05\"; PDC-05 why: \"Restates PDC-01's shape A with its scope\""}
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
      {"id": "1", "text": "candidate 1 is handover no: H1 critical, the manifest's decisions PDC-01 replaced_by PDC-05 contradicts the prose (PDC-05 restates PDC-01's shape A)"},
      {"id": "2", "text": "V5 should-fix: candidate 1 still names walk-time papers in prose (Shapes considered (outline, …); the non-goals line 'The outline assumed it is not part of the path'; PDC-05 and PDC-06 sources 'readiness, …'); drop the paper names and keep the stated rule"},
      {"id": "3", "text": "Q1 (MAN-844, A) and Q2 (MAN-845, B, cut-off 100%) are folded into PDC-05, PDC-06, REQ-02, JRN-01 and the success threshold; the revise carries them forward unchanged"},
      {"id": "4", "text": "R7b non-blocking: nfr Privacy 'No data is kept or sent beyond the request' sits beside the pm-notes count; add the service-only qualifier the success measure already uses"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
