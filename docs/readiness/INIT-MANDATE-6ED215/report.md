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

# Readiness — INIT-MANDATE-6ED215 (round 3)

## impact

One candidate: candidate 1, "Name the route in 404 answers". Round 2's critical H1 (a manifest link that contradicted the prose) is cured: the `replaced_by` link is gone and every manifest item agrees with the prose. Candidate 1 is **handover yes**: lint clean, zero material FAILs, zero Critical. One should-fix remains (V5: the decisions table still cites the outline as the source of PDC-01 to PDC-03); it does not block handover. The PM skipped the red team (Q3, MAN-850, option B). Recommendation: `promote` candidate 1.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`): `mandate-sandbox-svc`, status `planned`, teams `mandate-sandbox-devs` and `mandate-pe`. The candidate's owner and seams match that entry. No as-built code is mapped.

## questions

Three questions, all answered and logged in `questions.md`:

- **Q1 of 3 — wrong-method answers on existing paths (MAN-844).** Answer A. Folded into PDC-05, REQ-02, JRN-01 and non-goals.
- **Q2 of 3 — success verdict between half and every tester (MAN-845).** Answer B, cut-off 100%. Folded into PDC-06 and the success threshold.
- **Q3 of 3 — draft a rival, or promote without one (MAN-850).** Answer B: promote candidate 1 without a rival; the red team is recorded as SKIP. The PM's reasons: the header rival sits outside the brief's error-text-only limit (MAN-836); it is predicted to fail PDC-06 on its own stated weakness; ASM-03 is handled by a check at spec, not by a different shape; rollback is cheap and PDC-03 kills on one tester report. Conditions: mandate-sandbox-devs confirm no script or client matches the exact 404 text before release (any match returns to the PM); ASM-02 stays a prd-gate check.

## eval

### Lint

`prd_lint.py docs/prd/INIT-MANDATE-6ED215/1.md`: PASS. Lint does not overrule any row below.

### Candidate 1 — pass 1 (R1–R15)

| ID | Verdict | Material | Quote (candidate 1) |
|---|---|---|---|
| R1 | PASS | yes | "Job: a tester who sends a request and gets a 404 can tell, from that answer alone, which request missed." Why-now names a need ("the harm is lost time for testers on every 404"), not a decision. |
| R2 | PASS | yes | "CAP-01 … REQ-01, REQ-02, REQ-03"; "CAP-02 … REQ-04". Every REQ cites a CAP. |
| R3 | PASS | yes | REQ-01: "The 404 answer names the method and the path the request asked for." Evidence: live. |
| R4 | PASS | yes | Negative-path table covers REQ-02 (error), REQ-01 (repeat), REQ-04 (error); "empty is N/A (a request always has a method and a path)". |
| R5 | PASS | yes | "Only this caller receives the 404 answer." Service team, exact-text consumers and the facilitator are actors. |
| R6 | PASS | yes | "No new boundary. The 404 answer is the service's existing answer to its caller." |
| R7 | PASS | no | "Performance: N/A. The answer grows by the method and the path only"; all eight areas specified or N/A with why. |
| R7a | PASS | yes | "Handling: plain text, not interpreted (REQ-04, PDC-04)." |
| R7b | PASS | yes | "Privacy: … No data is kept or sent beyond the request (data flows: none); the walk-through count is a note, not data the service keeps or sends." |
| R8 | PASS | yes | ASM-01 (assumed, kill, product-manager at release); ASM-02 (none, kill, mandate-sandbox-devs at prd-gate); ASM-03 (none, not kill, devs at spec). Each has evidence, dependent REQs, default, confirm-by, status. |
| R9 | PASS | yes | "OPQ-01 … PM | no | spec"; "OPQ-02 … PM | no | spec". |
| R10 | PASS | yes | "Adjacent changes: none. No live PRD line changes." INIT-MANDATE-001 and -009 are named with why. |
| R11 | PASS | yes | REQ-01 result carries no control, layout, storage or route design. |
| R12 | PASS | yes | JRN-03: "A tester sends a request whose path contains markup." Not in the brief. |
| R13 | PASS | no | "Caller → `mandate-sandbox-svc` → owns the 404 answer text and the every-route check"; catalogue entry `mandate-sandbox-svc`, status planned. |
| R14 | PASS | yes | "CAP-01 … JRN-01, JRN-02"; "CAP-02 … JRN-03"; JRN-01 to JRN-03 defined. |
| R15 | PASS | yes | Counted: "testers who find one 404 … and read the method and path from it in one try". Threshold: "every tester who takes part reads the method and path in one try (100%); any miss fails; no band between". Window: the first walk-through after release. Destination: pm-notes. The every-route check is the floor, not the success count. |

### Candidate 1 — pass 2 (V1–V6)

| ID | Verdict | Severity | Quote (candidate 1) |
|---|---|---|---|
| V1 | PASS | none | "The 404 answer names the method and the path the request asked for." Requirement, not design. |
| V2 | PASS | none | Checked against live `docs/prd/INIT-MANDATE-001.md` and `INIT-MANDATE-009.md`: neither states a 404 answer; "No line of 009 changes" holds. No other in-flight candidate (`supersedes: none`). |
| V3 | PASS | none | Vague-list scan of every REQ, negative-path, nfr and success cell: no unexplained hit. REQ-02: "It is unchanged by this PRD". |
| V4 | PASS | none | JRN-01 step 2: "The service answers 404", agreeing with REQ-01 and REQ-02. Success threshold agrees with PDC-06 and the summary; kill threshold agrees with PDC-03 and ASM-01. |
| V5 | FAIL | should-fix | Decisions table, source column: PDC-01 "outline, \"Which shape answers the 404 job\""; PDC-02 "outline, \"How the success measure is counted\""; PDC-03 "outline, \"The kill threshold for lost time on 404s\"". The outline is a walk-time paper (`docs/outline/`). Round 2's cited prose ("Shapes considered (outline, …)", non-goals "The outline assumed…", PDC-05 and PDC-06 "readiness, …") is cured. Not Critical: the rule each row carries is stated in the prose. Drop the outline citation from the three source cells, keeping the decision's question text. |
| V6 | N/A | none | absent: red team skipped by the PM (Q3); no rival named. |

### Candidate 1 — pass 3 (H1)

| ID | Verdict | Severity | Quote (candidate 1) |
|---|---|---|---|
| H1 | PASS | none | Manifest `decisions` has no `replaced_by`; PDC-05 why: "Restates PDC-01's shape A with its scope". Item by item, each agrees with prose: `untrusted_input` "the HTTP method and path a caller sends" against REQ-04 "shown as plain text; not interpreted or run"; `adjacent`, `exposures`, `data_flows` empty against "Adjacent changes: none" and "data flows: none"; `success.counted_by` "actor" against the tester's reading (R15); `assumptions` kills_shape and evidence against ASM-01 to ASM-03; `negative_paths` REQ-02 (error) and REQ-01 (repeat) against the prose table; `nfr` areas against the nfr section. |

### Counts and handover

- Material FAIL: 0.
- Critical: 0.
- Should-fix: 1 (V5).
- Lint: clean.
- **Handover: yes.**

### Comparison

One candidate only; no comparison table.

### Recommendation

`promote` candidate 1 (n=1).

1. Candidate 1 is handover yes: lint PASS, every R row PASS, V1–V4 PASS, H1 PASS, zero Critical. Round 2's H1 critical is cured.
2. The PM skipped the red team (Q3, MAN-850, option B). The rival (a header-based 404 with the body unchanged) is recorded as the named alternative, not drafted: the PM reads it as outside the brief and predicted to fail PDC-06.
3. The PM's promote conditions travel with the candidate: mandate-sandbox-devs confirm no exact-text 404 match before release (ASM-03, at spec); ASM-02 stays a prd-gate check.
4. V5 (should-fix, PDC-01 to PDC-03 source cells cite the outline) does not block handover. Write-prd drops the outline citation when it folds the promote.

## red-team

Skipped by the PM. Q3 (MAN-850) answered B: promote without a rival; `red_team_skip` cites Q3. The skipped rival was named in Q3 for the record: the method and path in a response header with the body unchanged. It removes ASM-03 (exact-text consumers) and REQ-04 (body escaping) and may fail PDC-06 (walk-through verdict).

## manifest

```json
{
  "id": "INIT-MANDATE-6ED215",
  "round": 3,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R15", "V3", "V4", "V5"]},
    {"round": 2, "action": "revise", "failed": ["V5", "H1"]}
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
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/ids.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {"verdict": "PASS", "material": true, "quote": "Job: a tester who sends a request and gets a 404 can tell, from that answer alone, which request missed."},
        "R2": {"verdict": "PASS", "material": true, "quote": "CAP-01 … REQ-01, REQ-02, REQ-03; CAP-02 … REQ-04"},
        "R3": {"verdict": "PASS", "material": true, "quote": "The 404 answer names the method and the path the request asked for."},
        "R4": {"verdict": "PASS", "material": true, "quote": "empty is N/A (a request always has a method and a path)"},
        "R5": {"verdict": "PASS", "material": true, "quote": "Only this caller receives the 404 answer."},
        "R6": {"verdict": "PASS", "material": true, "quote": "No new boundary. The 404 answer is the service's existing answer to its caller."},
        "R7": {"verdict": "PASS", "material": false, "quote": "Performance: N/A. The answer grows by the method and the path only"},
        "R7a": {"verdict": "PASS", "material": true, "quote": "Handling: plain text, not interpreted (REQ-04, PDC-04)."},
        "R7b": {"verdict": "PASS", "material": true, "quote": "No data is kept or sent beyond the request (data flows: none)."},
        "R8": {"verdict": "PASS", "material": true, "quote": "ASM-02 evidence none, kills_shape true, confirm by mandate-sandbox-devs at prd-gate"},
        "R9": {"verdict": "PASS", "material": true, "quote": "OPQ-01 PM | no | spec; OPQ-02 PM | no | spec"},
        "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent changes: none. No live PRD line changes."},
        "R11": {"verdict": "PASS", "material": true, "quote": "The 404 answer names the method and the path the request asked for."},
        "R12": {"verdict": "PASS", "material": true, "quote": "JRN-03: A tester sends a request whose path contains markup."},
        "R13": {"verdict": "PASS", "material": false, "quote": "owns the 404 answer text and the every-route check (mandate-sandbox-svc, status planned)"},
        "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 … JRN-01, JRN-02; CAP-02 … JRN-03"},
        "R15": {"verdict": "PASS", "material": true, "quote": "every tester who takes part reads the method and path in one try (100%); any miss fails; no band between"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "The 404 answer names the method and the path the request asked for."},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "No line of 009 changes, and 009 states no 404 answer."},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "It is unchanged by this PRD."},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "The service answers 404."},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-01 source: outline, \"Which shape answers the 404 job\"; PDC-02 and PDC-03 sources cite the outline"},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: red team skipped by the PM (Q3)"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "PDC-05: Restates PDC-01's shape A with its scope; manifest decisions carry no replaced_by"}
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
  "red_team": {"verdict": "SKIP"},
  "red_team_skip": {"q": "Q3", "why": "Owner chose B: promote candidate 1 without a rival. The rival is outside the brief's error-text-only limit and predicted to miss PDC-06; ASM-03 is handled by a devs check at spec; rollback is cheap and PDC-03 kills on one tester report."},
  "recommend": {
    "action": "promote",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover yes: lint PASS, every R row PASS, V1-V4 PASS, H1 PASS, zero Critical"},
      {"id": "2", "text": "the PM skipped the red team (Q3, MAN-850, option B); the header rival is named, not drafted, because it is outside the brief and predicted to fail PDC-06"},
      {"id": "3", "text": "the PM's promote conditions travel with the candidate: devs confirm no exact-text 404 match before release (ASM-03, at spec); ASM-02 stays a prd-gate check"},
      {"id": "4", "text": "V5 should-fix (PDC-01 to PDC-03 source cells cite the outline) does not block handover; write-prd drops the outline citation when it folds the promote"}
    ]
  },
  "promote_decision": {"q": "Q3", "chosen_n": 1, "why": "B: promote candidate 1 without a rival; red team recorded as SKIP. The PM's reasons are in MAN-850 decision comment d79a3387 and logged in questions.md.", "answers": []},
  "escalation": null,
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
