---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.6
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# Readiness report — INIT-MANDATE-006

## impact

Candidate 1 (`docs/prd/INIT-MANDATE-006/1.md`) is the only candidate. It adds a name search to the `/items` service of `mandate-sandbox-svc`, so a sandbox user can find an item without scrolling the whole list. It is **handover no**: four material FAILs and three Critical findings. Each finding traces to one of the answered readiness questions (Q1–Q3) that the candidate does not yet fold in, or to a wording fix. No candidate can be promoted or red-teamed until the revise lands.

## grounding

Catalogue seams only (`config/service-catalog-drivestream-lab.yaml`). `mandate-sandbox-svc` is listed as `status: planned`; Q1 answered that `/items` is live today, so the catalogue line is treated as stale (OQ-01). No as-built code was mapped.

## questions

| Q | Title | Answer | Blocks | Folded into candidate 1? |
|---|---|---|---|---|
| Q1 | Is /items live today? | A — live today; the PRD adds only the name search | yes | No: REQ-04 must name the live list's behaviour (see V3) |
| Q2 | Who reads the count, and where is it recorded? | A — counts stay in the running process; the operator reads them; no pm-notes | yes | No: pm-notes still in success-measure, seams and data flow (see V4, R7b, H1) |
| Q3 | What counts as the user finding the item? | B — a find is the user confirming on the search response that the match is the item wanted | yes | No: success counted thing is still the product's output (see R15, H1) |

All three blocking questions have answers, so the open-question gate is clear. No new question is raised this round: the remaining FAILs are folds of Q1–Q3 or wording fixes, and none needs a new decision of an `ask: always` kind (`shape`, `exposure`, `data-flow`, `adjacent-change`, `success`, `promote`, `red-team-skip`). Every decision in the candidate cites an answered outline question.

## eval

Candidate 1 is scored blind. `prd_lint.py` passes on it, so the lint adds no finding.

### R1–R15 and R7a, R7b

| ID | Material | Verdict | Quote |
|---|---|---|---|
| R1 | yes | PASS | "No trigger is given in the brief and no date is set. If nothing ships, sandbox users keep scrolling the whole list." |
| R2 | yes | PASS | "REQ-01 \| CAP-01"; "REQ-04 \| CAP-02" |
| R3 | yes | PASS | "The response contains only items whose name contains the search text, ignoring letter case; no other item appears" (REQ-01, evidence unit) |
| R4 | yes | PASS | "CAP-01 \| waiting \| n/a: the search answers in one call and has no waiting state" |
| R5 | yes | FAIL | OQ-02: "The operator reads the counts from the running process." The actors list has no operator: "Sandbox user: searches by name and reads the matches." |
| R6 | yes | FAIL | CTR-01 consumer: "a sandbox user calling /items". A person is named as the consumer, not a service or external system. |
| R7 | yes | PASS | "Performance: n/a: the brief sets no latency or volume target, and the list is held in memory." All eight areas present. |
| R7a | yes | PASS | "The search text is untrusted input. It is matched and never rendered, stored or echoed (D-07)." |
| R7b | yes | FAIL | "The reading is recorded in pm-notes." (success-measure); who_can_see: "nobody through the API; read only from the running process (OQ-02)". The flow to a person is not declared. |
| R8 | yes | PASS | "A-02 \| assumed \| At least 50% of name searches return a match. \| … \| PM, at release". The rule binds only evidence `none`. |
| R9 | yes | PASS | "OQ-01 \| PM \| no \| spec \| Treat /items as the existing in-memory service" |
| R10 | yes | PASS | "Adjacent surface: none touched … no live line is affected." |
| R11 | yes | PASS | REQ-01 text names no control, layout, storage, route or framework. |
| R12 | yes | PASS | "Other callers of /items: can run the same search … named here so the PRD covers them." |
| R13 | no | PASS | "Sandbox user → mandate-sandbox-svc (/items) → name search and in-process counts." |
| R14 | yes | PASS | "CAP-01 \| Find an item by name on /items \| J-01" |
| R15 | yes | FAIL | "Counted: name searches by sandbox users that return at least one matching item, out of all name searches." The counted thing is the product's output, not an action of the actor. Destination `lands_in: "pm-notes"` disagrees with data flow `to: "server-store"`. |

Material FAILs: R5, R6, R7b, R15 (4).

### V1–V6

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| V1 | none | PASS | REQ-01: "The response contains only items whose name contains the search text" (requirement, not design). |
| V2 | none | PASS | "Adjacent changes: none. No live PRD exists and no other PRD line is touched." |
| V3 | critical | FAIL | REQ-04: "The full list is returned, as before this change"; CTR-01: "the matching items in the list's item shape". The referent (today's list behaviour) is not defined in this PRD or in any named PRD, and the spec would have to guess the item shape and order. Q1 already requires this to be named. |
| V4 | critical | FAIL | success-measure: "The reading is recorded in pm-notes." against data flow: "nobody through the API; read only from the running process (OQ-02)" and seams: "Product manager → this PRD → the recorded count reading (pm-notes)." |
| V5 | should-fix | FAIL | success-measure: "The window is shortened as the outline's condition requires"; D-08: "Q2 chose counting from the service's own search and match counts". Cites the outline and a bare Q{n} in prose. |
| V6 | none | N/A | absent: no red-team rival is named in this candidate. |

Critical: V3, V4 (2 here, plus H1 below).

### H1 (manifest honesty)

| ID | Severity | Verdict | Quote |
|---|---|---|---|
| H1 | critical | FAIL | `data_flows` entry (to `server-store`) does not hold against D-08: the success-measure prose says "The reading is recorded in pm-notes." `success.counted_by: "actor"` does not hold against D-02: "Counted: name searches by sandbox users that return at least one matching item" (the product's output). |

`input_checks` hold: `untrusted_input` is consistent with D-07. `adjacent` and `exposures` are empty.

### Other findings (not counted)

- D-05 (match rule, `write-prd`, medium) says "raised by testing exact against contains with sandbox users". No such testing exists in the brief, outline or readiness record. The evidence claim is unsupported and should be removed or replaced by the true basis.

### Counts and handover

- Material FAILs: 4 (R5, R6, R7b, R15).
- Critical: 3 (V3, V4, H1).
- Lint: clean (`prd_lint.py` PASS).
- **Handover: no.**

### Comparison

One candidate: not applicable.

### Recommendation

`revise` — `/write-prd` revise of candidate 1 (n=1). Numbered reasons:

1. candidate 1 is handover no: material FAILs R5, R6, R7b, R15 and critical V3, V4, H1.
2. Q1 (REQ-04 must name the live list's behaviour; V3) is answered but not folded into candidate 1.
3. Q2 (operator as reader and actor; drop pm-notes; V4, R5, R7b, H1) is answered but not folded into candidate 1.
4. Q3 (a find is a yes on a search that returned a match; R15, H1, A-02 and D-02/D-03 restated on the confirm rate) is answered but not folded into candidate 1.
5. No blocking question is open for candidate 1, so the next PM turn is `/write-prd` revise, not `answer-questions`.
6. Red team does not apply to candidate 1 (n=1): it runs only for a lone handover-yes candidate, and candidate 1 is handover no.

## manifest

```json
{
  "id": "INIT-MANDATE-006",
  "round": 1,
  "read": [
    "docs/prd/INIT-MANDATE-006/1.md",
    "docs/readiness/INIT-MANDATE-006/questions.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "No trigger is given in the brief and no date is set. If nothing ships, sandbox users keep scrolling the whole list."},
      "R2": {"verdict": "PASS", "material": true, "quote": "REQ-01 | CAP-01"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The response contains only items whose name contains the search text, ignoring letter case; no other item appears"},
      "R4": {"verdict": "PASS", "material": true, "quote": "CAP-01 | waiting | n/a: the search answers in one call and has no waiting state"},
      "R5": {"verdict": "FAIL", "material": true, "quote": "The operator reads the counts from the running process. Sandbox user: searches by name and reads the matches."},
      "R6": {"verdict": "FAIL", "material": true, "quote": "a sandbox user calling /items"},
      "R7": {"verdict": "PASS", "material": true, "quote": "Performance: n/a: the brief sets no latency or volume target, and the list is held in memory."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "The search text is untrusted input. It is matched and never rendered, stored or echoed (D-07)."},
      "R7b": {"verdict": "FAIL", "material": true, "quote": "The reading is recorded in pm-notes."},
      "R8": {"verdict": "PASS", "material": true, "quote": "A-02 | assumed | At least 50% of name searches return a match."},
      "R9": {"verdict": "PASS", "material": true, "quote": "OQ-01 | PM | no | spec | Treat /items as the existing in-memory service"},
      "R10": {"verdict": "PASS", "material": true, "quote": "Adjacent surface: none touched. The catalogue lists mandate-sandbox-svc as planned (OQ-01); no live line is affected."},
      "R11": {"verdict": "PASS", "material": true, "quote": "The response contains only items whose name contains the search text, ignoring letter case; no other item appears"},
      "R12": {"verdict": "PASS", "material": true, "quote": "Other callers of /items: can run the same search, but they already see the same items in the list"},
      "R13": {"verdict": "PASS", "material": false, "quote": "Sandbox user → mandate-sandbox-svc (/items) → name search and in-process counts."},
      "R14": {"verdict": "PASS", "material": true, "quote": "CAP-01 | Find an item by name on /items | J-01"},
      "R15": {"verdict": "FAIL", "material": true, "quote": "Counted: name searches by sandbox users that return at least one matching item, out of all name searches."},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "The response contains only items whose name contains the search text, ignoring letter case; no other item appears"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent changes: none. No live PRD exists and no other PRD line is touched."},
      "V3": {"verdict": "FAIL", "severity": "critical", "quote": "The full list is returned, as before this change"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "The reading is recorded in pm-notes."},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "The window is shortened as the outline's condition requires"},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no red-team rival is named in this candidate"},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "D-08 data flow to server-store vs success-measure: \"The reading is recorded in pm-notes.\""}
    },
    "adjacent_checks": [],
    "exposure_checks": [],
    "data_checks": [
      {"data": "aggregate name-search counts (searches; searches with at least one match); no user identity", "to": "server-store", "holds": false, "prose_id": "D-08", "quote": "The reading is recorded in pm-notes."}
    ],
    "input_checks": [
      {"input": "name text the caller supplies to the search", "holds": true, "prose_id": "D-07", "quote": "The search text is untrusted input: it is matched only, never rendered, stored or echoed"}
    ],
    "pending_decisions": []}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 is handover no: material FAILs R5, R6, R7b, R15 and critical V3, V4, H1"},
    {"id": "2", "text": "candidate 1 does not fold Q1: REQ-04 must name the live list's behaviour (V3)"},
    {"id": "3", "text": "candidate 1 does not fold Q2: operator as reader and actor, pm-notes dropped (V4, R5, R7b, H1)"},
    {"id": "4", "text": "candidate 1 does not fold Q3: a find is a yes on a search that returned a match (R15, H1)"},
    {"id": "5", "text": "no blocking question is open for candidate 1, so the next PM turn is /write-prd revise"},
    {"id": "6", "text": "red team does not apply to candidate 1 (n=1): candidate 1 is handover no"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
