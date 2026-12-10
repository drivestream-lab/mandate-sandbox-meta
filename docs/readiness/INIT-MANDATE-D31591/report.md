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

# Readiness — INIT-MANDATE-D31591 (round 2)

## impact

Operators of `mandate-sandbox-svc` ask the team which build is running, because the health answer shows only that the service is up. Candidate 1 adds the release tag to the health answer for every caller. The harm if nothing ships falls on operators, and it is low (`docs/prd/INIT-MANDATE-D31591/1.md`, `why-now`).

## grounding

Catalogue seams only. `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` with status `planned`, owned by `mandate-sandbox-devs` and `mandate-pe`. Candidate 1 maps both CAPs to that service. Not as-built; no code was mapped.

## questions

Log: `docs/readiness/INIT-MANDATE-D31591/questions.md`. All three questions are answered and recorded.

| Q | Title | Checks | Answer |
|---|---|---|---|
| Q1 of 3 | What the tag field shows when no tag is known | R3 | **A**: the tag field is present and reads "unknown"; never a guessed or earlier tag (round 1, MAN-991). Folded into REQ-02 as PDC-04 |
| Q2 of 3 | What threshold counts as success for operators reading the version? | R15 | **A**, with rider: at least 9 in 10 counted reads succeed on the first try in each environment, with at least 10 counted reads per environment (round 1, MAN-992). Folded into success-measure as PDC-05 |
| Q3 of 3 | Draft the rival, or promote without one? | red team | **B**: promote candidate 1 without a rival; red team recorded as SKIP. Condition: before the prd gate, PDC-02 and the nfr Security line name the fingerprint cost and record it as accepted (Senior Product Manager, MAN-996) |

PDC-04 and PDC-05 are folded into candidate 1 (REQ-02, JRN-02, negative-paths, success-measure, `open-questions: none`). Q3 is not yet folded: its condition is a `write-prd` fix on candidate 1 before the prd gate.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-D31591/1.md`

Lint (`prd_lint.py`): PASS, no findings.

**Pass 1 — delivery bar**

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "The trigger is verification walk 115bc3c4, which found that the health answer does not show the running build." |
| R2 | PASS | yes | "REQ-04 \| CAP-02 \| Any caller reaches the health answer, with no sign-in" |
| R3 | PASS | yes | REQ-02: "The tag field is present and reads `unknown`; it never carries a guessed or earlier tag (PDC-04)", evidence `unit`. No open question left in the observable result |
| R4 | PASS | yes | "Waiting: N/A, the answer is read in one step." Error, empty, unavailable, repeat, unauthorized and partial are each covered by REQ-02, REQ-03 or N/A with why |
| R5 | PASS | yes | "**Every other caller of the health answer**: uptime probes, monitors and anyone who can reach the service." |
| R6 | PASS | yes | "No new boundary. The field is one addition to the service's own health answer, with no new provider, consumer or repository." |
| R7 | PASS | yes* | "Migration / compatibility: N/A. Nothing is stored, and no route or existing field changes." All eight areas are specified or N/A with why |
| R7a | PASS | yes | "it is returned as plain data, never as markup (PDC-02)" |
| R7b | PASS | yes | "The tag holds no user data (PDC-02). No data flow beyond the answer is decided here; `data_flows` is empty." |
| R8 | PASS | yes | ASM-01 "assumed (nobody has observed it; only the release window can test it)"; ASM-02 "none", confirm-by "Platform engineer, prd gate" (a kill assumption with evidence `none`, confirmed at the gate) |
| R9 | PASS | yes | "Open questions: none. The tag field's value when no tag is known is set by PDC-04 (REQ-02)." |
| R10 | PASS | yes | "A new endpoint or a separate version route. Not chosen (PDC-01)." |
| R11 | PASS | yes | "The answer carries the release tag the service was built from, next to the status that says the service is up" |
| R12 | PASS | yes | JRN-02: "A caller asks the health answer in an environment where no tag is known." (not in the brief) |
| R13 | PASS | no | "Operator → `mandate-sandbox-svc` → owns the health answer and what it shows." Catalogue entry `mandate-sandbox-svc` present, status `planned` |
| R14 | PASS | yes | "CAP-01 \| Show the running release tag in the health answer \| JRN-01, JRN-02"; both JRNs defined |
| R15 | PASS | yes | success-measure: "Counted: operators who read the running version from the health answer on the first try"; "Threshold: at least 9 in 10 counted operator reads succeed on the first try in each environment (PDC-05)"; "Window: one release"; "Where the count lands: `pm-notes`" |

**Pass 2 — consistency**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "The answer carries the release tag the service was built from" (REQ-01 states a result, not a design) |
| V2 | PASS | none | "Adjacent lines: none." `docs/prd/INIT-MANDATE-009.md` describes the existing health check and declares "Adjacent changes: none"; `docs/prd/INIT-MANDATE-001.md` has an adjacent line on an unrelated history line |
| V3 | PASS | none | Scanned REQ, negative-path, nfr and success-measure cells. No unexplained vague word. "callers reach the answer as today" (CAP-02 error) points at the current answer, whose status-only shape is defined in this candidate |
| V4 | PASS | none | "Where the count lands: `pm-notes`, counted by the walk facilitator" agrees with `data_flows` empty and with nfr Privacy; ASM-03 is the only open source and nfr Observability says so |
| V5 | FAIL | should-fix | Decisions table "Source" cells: PDC-01 to PDC-03 cite "outline stage", PDC-04 and PDC-05 cite "readiness stage"; manifest `decisions[].q` and `outline_questions` use bare "Q1"–"Q3" |
| V6 | N/A | none | absent: no rival is named in the candidate; red team SKIP (Q3) |
| H1 | PASS | none | `exposures[0].who` "every caller of the health answer, including callers without a sign-in" agrees with PDC-02 "Every caller"; `untrusted_input` "escaped" agrees with nfr Security "plain data, never as markup"; `success.counted_by` "actor" agrees with "Actor: an operator"; `assumptions` kill and evidence fields agree with the table; `negative_paths` cite REQ-02, REQ-03 and N/A reasons that agree with the prose |

**Counts:** material FAILs = 0. Critical = 0. Should-fix = 1 (V5). Lint clean.

**Handover: yes.** Zero material FAILs, zero Critical, lint clean. V5 is a should-fix and does not change handover.

**Proposed fix (V5, for write-prd):** in the decisions table, replace each "outline stage" or "readiness stage" source with the MAN issue that carried the answer (MAN-986, MAN-987, MAN-988, MAN-991, MAN-992), and in the manifest replace bare Q-numbers with the decision ids; drop `outline_questions`.

**Proposed fix (Q3 condition, for write-prd):** add the fingerprint cost to PDC-02 and to nfr Security: an unauthenticated caller learns the exact release tag and can match it to a known-faulty build. Record it as accepted, with the reason the owner gave on MAN-996.

### Comparison

Only one candidate exists, so there is no comparison table.

## red-team

Skipped by the Senior Product Manager (Q3, MAN-996, answer B). The team had named one rival for the question: the tag appears only for callers on the operator network, and every other caller gets the answer as today. The owner declined to draft it: it re-tests a shape already rejected in outline Q2 option C, the operator network is not defined in any document on the desk, and the change is one field with rollback by removal. The owner's condition is recorded above under the Q3 fix.

## recommendation

Promote candidate 1 (`n=1`), with the Q3 condition and V5 fixed in the same write-prd pass before the prd gate.

1. Candidate 1 is handover yes: zero material FAILs, zero Critical, lint clean (R/V/H rows above).
2. The round-1 material fails are fixed: R3 by PDC-04 in REQ-02, R15 by PDC-05 in success-measure, both answered and folded in.
3. The owner skipped the red team (Q3, MAN-996, answer B), so the facts become `promote`.
4. The owner's condition is a write-prd fix: PDC-02 and nfr Security name the fingerprint cost and record it as accepted before the prd gate.
5. V5 is a should-fix on candidate 1: the decisions table and manifest cite outline and readiness stages and bare Q-numbers. Fix it in the same pass.

## manifest

```json
{
  "id": "INIT-MANDATE-D31591",
  "round": 2,
  "history": [
    {"round": 1, "recommend": "revise", "n": 1, "outcome": "findings", "reasons": ["R3 material FAIL", "R15 material FAIL", "V5 should-fix"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-D31591/1.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/readiness/INIT-MANDATE-D31591/report.md",
    "docs/readiness/INIT-MANDATE-D31591/questions.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "yes", "rows": {
      "R1": {"verdict": "PASS", "quote": "The trigger is verification walk 115bc3c4, which found that the health answer does not show the running build."},
      "R2": {"verdict": "PASS", "quote": "REQ-04 | CAP-02 | Any caller reaches the health answer, with no sign-in"},
      "R3": {"verdict": "PASS", "quote": "The tag field is present and reads `unknown`; it never carries a guessed or earlier tag (PDC-04)"},
      "R4": {"verdict": "PASS", "quote": "Waiting: N/A, the answer is read in one step."},
      "R5": {"verdict": "PASS", "quote": "Every other caller of the health answer: uptime probes, monitors and anyone who can reach the service."},
      "R6": {"verdict": "PASS", "quote": "No new boundary. The field is one addition to the service's own health answer, with no new provider, consumer or repository."},
      "R7": {"verdict": "PASS", "material": false, "quote": "Migration / compatibility: N/A. Nothing is stored, and no route or existing field changes."},
      "R7a": {"verdict": "PASS", "quote": "it is returned as plain data, never as markup (PDC-02)"},
      "R7b": {"verdict": "PASS", "quote": "The tag holds no user data (PDC-02). No data flow beyond the answer is decided here; data_flows is empty."},
      "R8": {"verdict": "PASS", "quote": "assumed (nobody has observed it; only the release window can test it)"},
      "R9": {"verdict": "PASS", "quote": "Open questions: none. The tag field's value when no tag is known is set by PDC-04 (REQ-02)."},
      "R10": {"verdict": "PASS", "quote": "A new endpoint or a separate version route. Not chosen (PDC-01)."},
      "R11": {"verdict": "PASS", "quote": "The answer carries the release tag the service was built from, next to the status that says the service is up"},
      "R12": {"verdict": "PASS", "quote": "A caller asks the health answer in an environment where no tag is known."},
      "R13": {"verdict": "PASS", "material": false, "quote": "Operator → mandate-sandbox-svc → owns the health answer and what it shows."},
      "R14": {"verdict": "PASS", "quote": "CAP-01 | Show the running release tag in the health answer | JRN-01, JRN-02"},
      "R15": {"verdict": "PASS", "quote": "Threshold: at least 9 in 10 counted operator reads succeed on the first try in each environment (PDC-05)"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The answer carries the release tag the service was built from"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent lines: none."},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "The same tag comes back on every ask until the running service is replaced by a new build"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "Where the count lands: pm-notes, counted by the walk facilitator"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "outline stage, \"Which shape shows the running version\""},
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
  "red_team": {"verdict": "SKIP"},
  "recommend": {"action": "promote", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover yes: zero material FAILs, zero Critical, lint clean"},
    {"id": "2", "text": "R3 fixed by PDC-04 in REQ-02 and R15 fixed by PDC-05 in success-measure, both answered and folded in"},
    {"id": "3", "text": "owner skipped the red team for candidate 1 (Q3, MAN-996, answer B), so the facts become promote"},
    {"id": "4", "text": "owner condition: PDC-02 and nfr Security name the fingerprint cost and record it as accepted before the prd gate (write-prd)"},
    {"id": "5", "text": "V5 should-fix on candidate 1: decisions and manifest cite outline and readiness stages and bare Q-numbers; fix in the same write-prd pass"}
  ]},
  "promote_decision": {"q": "Q3", "chosen_n": 1, "why": "Promote candidate 1 without a rival. The rival re-tests a trade already ruled out in outline Q2 option C; the operator network is undefined in any document; the exposure is one field, cheap to undo. Condition: PDC-02 and nfr Security name the fingerprint cost and record it as accepted before the prd gate.", "answers": []},
  "red_team_skip": {"q": "Q3", "why": "Owner answer B on MAN-996: promote without a rival; the rival re-tests a shape already rejected and the operator network is undefined."},
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
