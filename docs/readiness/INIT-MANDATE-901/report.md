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

# Readiness — INIT-MANDATE-901 (round 1)

## impact

One candidate, `docs/prd/INIT-MANDATE-901/1.md`: an on-call engineer confirms which build of `mandate-sandbox-svc` is running, in one read-only request without host access. Round 1 asked two questions, both answered: Q1 (a refused reply counts as a failed deploy, answer A) and Q2 (the `pm-notes` success note holds build name, version, commit, deploy date and a yes or no, visible to the Product Manager only, deleted when the 30-day window closes; answer A). Neither answer is yet folded into the candidate, so the candidate is not ready to promote.

## grounding

Catalogue seams only. `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` (status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`). Nothing as-built is mapped.

## questions

| Q | Topic | Blocks | Answer | Recorded |
|---|---|---|---|---|
| Q1 | Does a refused reply for a missing commit or version count as a failed deploy? | true | A: a refused reply naming a missing commit or version counts as a failed deploy under PDC-03; REQ-02 and PDC-05 stay as written. Answered on MAN-379. | `questions.md` (Q1) |
| Q2 | What does the per-deploy success note in `pm-notes` hold, who sees it, how long is it kept? | false | A: build name, version, commit, deploy date and a yes or no; visible to the Product Manager only; deleted when the 30-day window closes; no engineer's name. Answered on MAN-380. | `questions.md` (Q2) |

No new question is raised this round. Both answers change the candidate's text, which is `revise` work for `/write-prd`.

## eval

### Candidate 1 — `docs/prd/INIT-MANDATE-901/1.md`

`prd_lint.py`: PASS (no findings). Scored blind, each row with id and quote.

#### R rows (delivery bar)

| Row | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | job: "Confirm, in one request and without host access, which build of `mandate-sandbox-svc` is running."; why-now: "If nothing ships, the harm is low and falls on on-call engineers, who keep logging into the host" |
| R2 | yes | PASS | CAP-01 → REQ-01, REQ-02, REQ-03; CAP-02 → REQ-04, REQ-05; every REQ row cites a CAP |
| R3 | yes | PASS | REQ-01: "One reply gives the service name, version and git commit of that build" (evidence `live`) |
| R4 | yes | PASS | negative-paths: "REQ-02 \| error (CAP-01): a value is missing \| Refuse, name the missing value"; waiting and unavailable N/A with why |
| R5 | yes | FAIL | `## actors` lists the on-call engineer, anyone who can reach the service, and the build team. The Product Manager, who keeps and sees the `pm-notes` note (success-measure: "lands_in": "pm-notes"; nfr Data flow: "The success count is kept by hand (pm-notes)"), is not listed |
| R6 | yes | PASS | contracts: "No new boundary. One repo (`mandate-sandbox-svc`), no new external service" |
| R7 | yes | PASS | all eight nfr areas specified or N/A with why (manifest `nfr.areas`); the Privacy text is contradicted under V4 |
| R7a | yes | PASS | nfr Untrusted input: "none. The reply reads no request input (the route takes none)" |
| R7b | yes | FAIL | nfr Data flow: "none beyond the reply itself. The success count is kept by hand (pm-notes)."; manifest `"data_flows": []`. The `pm-notes` note's contents, visibility, retention and basis are not declared |
| R8 | yes | PASS | ASM-01 kill-shaped, evidence "none", confirm by "`mandate-sandbox-devs`, at the prd gate" |
| R9 | yes | FAIL | `## open-questions`: "None that would make the spec guess a user-visible outcome." The `pm-notes` contents and retention (Q2) and the PDC-03 / REQ-02 contradiction (Q1) are guess points that are not listed as OPQ-* |
| R10 | yes | PASS | non-goals: "INIT-MANDATE-009 shares the service. Its line 'no sign-in beyond what exists' stands" |
| R11 | yes | FAIL | REQ-04: "A caller asks for `GET /health`" names a route in the REQ text |
| R12 | yes | PASS | actor "Anyone who can reach `mandate-sandbox-svc` (not in the brief)" |
| R13 | no | PASS | `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml` |
| R14 | yes | PASS | CAP-01 → JRN-01 and CAP-02 → JRN-02; both `JRN-*` defined |
| R15 | yes | PASS | counted: "each deploy's confirmation, made by the on-call engineer in one request without host access"; window "the first 30 days after release" |

#### V rows (adjacent, consistency)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | should-fix | FAIL | REQ-04 names the route `GET /health` (see R11) |
| V2 | critical | PASS | adjacent INIT-MANDATE-009 line "no sign-in beyond what exists" stands; INIT-MANDATE-009 keeps its own no-sign-in line and this candidate adds no sign-in. No live PRD line is reversed. No in-flight `supersedes` |
| V3 | should-fix | FAIL | REQ-04 "as before this work"; REQ-05 negative path "No sign-in added; the same callers as today"; CAP-01 and CAP-02 unavailable "as today". The referent is the access rule in PDC-02 and the current reply in intent, neither named at these cells. (The "some values set, some missing" partial cell is bounded by its required behaviour and is not a hit.) |
| V4 | critical | FAIL | PDC-03: "answers with an empty commit or version" vs REQ-02: "It shows no empty value." Under REQ-02 the kill line can never fire. Also nfr Privacy "stored nowhere (REQ-03)" and success-measure "No new data flow in the service" vs the `pm-notes` note that holds build commit and version (Q2 answer A) |
| V5 | should-fix | FAIL | decisions "Source" column cites "outline, … (Q1)", "(Q2)", "(Q3)", "(Q4)", and the challenge table cites "asked (Q1)" to "asked (Q4)". Outline and bare Q-number citations are not allowed |
| V6 | should-fix | N/A | no red-team rival in the candidate |

#### H1 (manifest honesty)

| Row | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | FAIL | PDC-04 "counted by hand, in a note per deploy (pm-notes)" vs manifest `"data_flows": []`. Manifest `"exposures"` lists only the reply's name, version and commit, not the `pm-notes` reader (Product Manager, per Q2 answer A; success-measure "lands_in": "pm-notes"). Other items hold: adjacent INIT-MANDATE-009 line (REQ-05), PDC-02 exposure, ASM-01 `kills_shape` and `evidence` (ASM-01), `counted_by` actor (success-measure). |

#### Counts

- Material FAILs: 4 (R5, R7b, R9, R11).
- Critical: 2 (V4, H1).
- Should-fix: 3 (V1, V3, V5).
- Lint: clean.
- **Handover: no** (material FAILs and Critical present).

#### Comparison

One candidate only; no comparison.

### Recommendation

`revise` of candidate 1 (latest n=1).

1. Candidate 1 is handover **no**: four material FAILs (R5, R7b, R9, R11) and two Critical (V4, H1).
2. Q1 (answer A, MAN-379) and Q2 (answer A, MAN-380) are recorded in `questions.md` but are not yet in candidate 1; no PRD decision cites them, so `/write-prd` revise must fold them in.
3. V4: PDC-03 says a deploy fails on an empty answer that REQ-02 forbids, so the kill line cannot fire as written; Q1 A restates it as a refused reply.
4. H1: manifest `data_flows` is empty and `exposures` omit the Product Manager reader of `pm-notes`, though Q2 A makes `pm-notes` a data flow visible to the Product Manager only.

## red-team

Not run: the candidate is handover **no**. The red team runs only for a lone handover-yes candidate.

## manifest

```json
{
  "id": "INIT-MANDATE-901", "round": 1, "history": [], "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-901/1.md",
    "docs/readiness/INIT-MANDATE-901/questions.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1":  {"verdict": "PASS", "material": true, "quote": "job: \"Confirm, in one request and without host access, which build of `mandate-sandbox-svc` is running.\""},
      "R2":  {"verdict": "PASS", "material": true, "quote": "| REQ-02 | CAP-01 |"},
      "R3":  {"verdict": "PASS", "material": true, "quote": "One reply gives the service name, version and git commit of that build"},
      "R4":  {"verdict": "PASS", "material": true, "quote": "| REQ-02 | error (CAP-01): a value is missing | Refuse, name the missing value, show no empty field |"},
      "R5":  {"verdict": "FAIL", "material": true, "quote": "## actors omits the Product Manager; success-measure \"lands_in\": \"pm-notes\""},
      "R6":  {"verdict": "PASS", "material": true, "quote": "No new boundary. One repo (`mandate-sandbox-svc`), no new external service"},
      "R7":  {"verdict": "PASS", "material": true, "quote": "\"nfr\": {\"areas\": {\"security\": \"specified\", \"reliability\": \"specified\", \"performance\": \"n/a\", \"observability\": \"n/a\", \"privacy\": \"specified\", \"migration\": \"specified\", \"rollback\": \"specified\", \"operations\": \"specified\"}}"},
      "R7a": {"verdict": "PASS", "material": true, "quote": "Untrusted input: none. The reply reads no request input (the route takes none)"},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "Data flow: none beyond the reply itself. The success count is kept by hand (pm-notes).  \"data_flows\": []"},
      "R8":  {"verdict": "PASS", "material": true, "quote": "ASM-01 | ... | none | ... | `mandate-sandbox-devs`, at the prd gate | open"},
      "R9":  {"verdict": "FAIL", "material": true, "quote": "None that would make the spec guess a user-visible outcome."},
      "R10": {"verdict": "PASS", "material": true, "quote": "INIT-MANDATE-009 shares the service. Its line \"no sign-in beyond what exists\" stands"},
      "R11": {"verdict": "FAIL", "material": true, "quote": "| REQ-04 | CAP-02 | A caller asks for `GET /health` |"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Anyone who can reach `mandate-sandbox-svc` (not in the brief)"},
      "R13": {"verdict": "PASS", "material": false, "quote": "mandate-sandbox-svc: status planned (config/service-catalog-drivestream-lab.yaml)"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| CAP-01 | Confirm the running build's name, version and commit in one request | JRN-01 |"},
      "R15": {"verdict": "PASS", "material": true, "quote": "Counted: each deploy's confirmation, made by the on-call engineer in one request without host access."},
      "V1":  {"verdict": "FAIL", "severity": "should-fix", "quote": "| REQ-04 | CAP-02 | A caller asks for `GET /health` |"},
      "V2":  {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009 line \"no sign-in beyond what exists\" stands (REQ-05)"},
      "V3":  {"verdict": "FAIL", "severity": "should-fix", "quote": "REQ-04 \"as before this work\"; REQ-05 negative path \"the same callers as today\""},
      "V4":  {"verdict": "FAIL", "severity": "critical", "quote": "PDC-03 \"answers with an empty commit or version\" vs REQ-02 \"It shows no empty value.\"; nfr Privacy \"stored nowhere (REQ-03)\" vs pm-notes note holding commit and version"},
      "V5":  {"verdict": "FAIL", "severity": "should-fix", "quote": "decisions Source \"outline, ... (Q1)\"; challenge \"asked (Q1)\""},
      "V6":  {"verdict": "N/A", "severity": "none", "quote": "no red-team rival in the candidate"},
      "H1":  {"verdict": "FAIL", "severity": "critical", "quote": "PDC-04 \"counted by hand, in a note per deploy (pm-notes)\" vs manifest \"data_flows\": []; manifest \"exposures\" omits the Product Manager reader of pm-notes"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "no sign-in beyond what exists", "declared_effect": "stands", "holds": true, "prose_id": "REQ-05", "quote": "The caller reaches the reply with no sign-in and no new access rule (PDC-02)"}
    ],
    "exposure_checks": [
      {"what": "service name, version and git commit of the running build", "holds": true, "prose_id": "PDC-02", "quote": "A anyone who can reach the service"}
    ],
    "data_checks": [],
    "input_checks": [],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: material FAILs R5, R7b, R9, R11 and Critical V4, H1"},
    {"id": "2", "text": "Q1 (answer A, MAN-379) and Q2 (answer A, MAN-380) are recorded in questions.md and not yet in candidate 1"},
    {"id": "3", "text": "V4: PDC-03 requires an empty answer that REQ-02 forbids, so the kill line cannot fire; Q1 A restates it as a refusal"},
    {"id": "4", "text": "H1: data_flows is empty and exposures omit the Product Manager reader of pm-notes that Q2 A makes visible"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
