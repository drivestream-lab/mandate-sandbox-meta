---
skill: run-readiness
lane: pm
---

# INIT-MANDATE-902 — readiness report (round 4)

## impact

- Job: a tester with a valid token who calls a route that does not exist tells, from the 404 alone, which method and path they asked for, so a typo can be told from a missing feature.
- Who is affected: testers in the sandbox walk-through. Other callers with a valid token get the same new body for an unknown route, echoing their own request. Callers without a valid token keep the 401 they get today.
- Decision at stake: which candidate goes to the prd gate. Candidate 2 is handover yes. Candidate 1 is not, because its unauthorized negative path is N/A while REQ-01 covers any caller. The Senior Product Manager chose to promote candidate 2 (Q8, MAN-436), after the scope and authentication decision (Q7, MAN-434) found that ASM-01 was not confirmed on MAN-432.

## grounding

Catalogue seams only. `mandate-sandbox-svc` is listed in `config/service-catalog-drivestream-lab.yaml` (line 16) as a python-backend, status planned, owned by the mandate-sandbox-devs and mandate-pe teams. Not mapped to code.

## questions

Eight questions were asked on this step. All are answered and recorded in `docs/readiness/INIT-MANDATE-902/questions.md`.

- Q1 (MAN-420): C. Count both the naming check and the typo-or-missing-feature call, with the same bands on each. Folded (PDC-03).
- Q2 (MAN-421): A. Accept the change to INIT-MANDATE-009 as a declared adjacent change. Folded (PDC-05).
- Q3 (MAN-422): A. Name the walk-through by its date once scheduled, no minimum number of testers. Folded (PDC-04, OPQ-02).
- Q4 (MAN-425): A. Zero testers who meet a missing route is not yet a success. Folded (PDC-06).
- Q5 (MAN-428): B. Promote candidate 1 without a red-team rival. Round 3, applies to candidate 1.
- Q6 (MAN-429): A. Promote candidate 1 to the prd gate. Round 3. Superseded: candidate 1 is no longer handover yes in round 4 (see eval).
- Q7 (MAN-434): A. Keep the error body. Change only unknown routes, scoped away from the 405 and the known-route 404. Authentication unchanged: a request without a valid token to a missing route still returns 401. Walk-through testers call with a valid token. Folded into candidate 2 (PDC-09). ASM-01 was not confirmed on MAN-432; the Tech Lead read `mandate-sandbox-svc` `develop` and found `AuthMiddleware` answers 401 before routing for any path other than `/health` and `/internal`.
- Q8 (MAN-436): A. Promote candidate 2 (`docs/prd/INIT-MANDATE-902/2.md`) to the prd gate. The Senior Product Manager's answer was confirmed by the person ("go ahead with candidate 2"). Conditions on prd-pr-action are in the recommendation.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-902/1.md`)

Lint: `prd_lint.py` PASS (run this round).

#### Pass 1 — delivery bar

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "**Trigger:** the next sandbox walk-through, where testers meet unknown routes" |
| R2 | PASS | yes | "\| REQ-01 \| CAP-01 \|" (REQ-01 to REQ-03 all cite CAP-01) |
| R3 | PASS | yes | "names the HTTP method and the path the caller sent, in the same JSON response" (REQ-01, live) |
| R4 | FAIL | yes | Unauthorized row: "\| — \| unauthorized \| Caller not signed in \| n/a: authentication is not touched (out of scope) \|". REQ-01 says "A caller sends a request to a route the service does not have, with any method and any path", so the N/A contradicts the scope of the CAP. The spec writer would have to guess whether an unauthenticated caller gets the 404 or a refusal. Material FAIL. |
| R5 | PASS | yes | "Every other caller of the service (developers, other testers): already receives a 404 for an unknown route" |
| R6 | PASS | yes | "No new boundary: the 404 body is the service's own response to its own caller." |
| R7 | PASS | yes | "Other areas N/A: operations, because nothing new is run, deployed or watched." |
| R7a | PASS | yes | "They are handled as literal text that keeps the body valid JSON (REQ-02)." |
| R7b | PASS | yes | "**Privacy:** no data flow beyond the request." |
| R8 | PASS | yes | "\| ASM-01 \| … \| none (a checkable fact nobody has checked) \| … \| Platform engineer (mandate-sandbox-svc), prd-gate \| open \|" (kill assumption, evidence none, confirmed at the prd gate) |
| R9 | PASS | yes | "\| OPQ-02 \| On what date is the sandbox walk-through, the success window? \| PM \| no \| release \|" (OPQ-01 for the field names, owner, non-blocking, default) |
| R10 | PASS | yes | "changes by one declared line: once its routes are built, an unknown route on them returns this 404 body" |
| R11 | PASS | yes | "names the HTTP method and the path the caller sent" (REQ-01 observable result) |
| R12 | PASS | yes | "Method or path with JSON or markup characters" (REQ-02 negative path, not in the brief) |
| R13 | PASS | no | "Engineering (tech-lead) → mandate-sandbox-svc"; the service is in the catalogue (line 16) |
| R14 | PASS | yes | "\| JRN-01 \| 1. A tester calls a mistyped or old route." (defined) |
| R15 | PASS | yes | "on two counts, each from the 404 alone" (counted action is the tester's naming and call; threshold, window and destination set) |

#### Pass 2 — consistency

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "names the HTTP method and the path the caller sent, in the same JSON response" |
| V2 | PASS | none | "`INIT-MANDATE-001` … is not touched. It stands." INIT-MANDATE-009 is declared amended by one line (PDC-05). Observation for the 009 owner, not a candidate defect: 009 says "Unauthorized is N/A (no sign-in exists)" and "no sign-in beyond what exists", which conflicts with the service's existing token check found on MAN-432. |
| V3 | FAIL | should-fix | "Status and body are exactly as they are today" (REQ-03); nfr Reliability: "as it does today". The referent is today's behaviour on the service, not defined here. Write-prd fixes the wording; it does not change what is built. |
| V4 | PASS | none | "Nothing else changes: other error statuses, `GET /health`, successful responses" (summary) agrees with constraints and non-goals. |
| V5 | FAIL | should-fix | "the brief says \"often\"" (why-now) cites a source outside the repo. The decisions Source column cites the "readiness" and "outline" papers by name and bare Q-ids ("Q1" to "Q6"). The manifest read list cites both papers. Provenance only: no user-visible rule depends on it. Write-prd fixes it. |
| V6 | N/A | none | absent: no rival in the PRD (red-team skip, Q5 answered B) |

#### Pass 3 — manifest honesty

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | Item by item: `adjacent` INIT-MANDATE-009 `amended` matches PDC-05 ("No line of INIT-MANDATE-009 changes"); `exposures` [] matches "Nothing new is shown to anyone who did not send the request."; `data_flows` [] matches nfr Privacy; `untrusted_input` matches REQ-02 and nfr Security; `negative_paths.unauthorized` "n/a: authentication not touched" matches its own prose row (the scope problem is scored under R4); `success.counted_by` actor matches the tester's naming and call; ASM-01 and ASM-02 `kills_shape` and `evidence` match their table rows. |

#### Counts

- Material FAILs: 1 (R4).
- Critical: 0.
- Should-fix: 2 (V3, V5).
- Handover: **no**.

### Candidate 2 (`docs/prd/INIT-MANDATE-902/2.md`)

Lint: `prd_lint.py` PASS (run this round).

#### Pass 1 — delivery bar

| ID | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | "**Trigger:** the next sandbox walk-through, where testers meet unknown routes." |
| R2 | PASS | yes | "\| REQ-01 \| CAP-01 \|", "\| REQ-04 \| CAP-01 \|" (all four REQs cite CAP-01) |
| R3 | PASS | yes | "The 404 response body names the HTTP method and the path the caller sent, as the fields `method` and `path`" (REQ-01, live); REQ-03 "Status and body are exactly as the service returns them before this change" (live). |
| R4 | PASS | yes | "\| REQ-04 \| unauthorized \| A request without a valid token to a route the service does not have, on a path that requires a token \| The 401 the service returns today, unchanged \|"; repeat REQ-01; error REQ-02; empty, unavailable, waiting, partial N/A with reason ("n/a: the response is returned in the same request; there is no waiting state"). |
| R5 | PASS | yes | "**A caller without a valid token:** gets the 401 it gets today on any path that requires a token." Tester, facilitator and every other caller with a valid token are listed in actors. |
| R6 | PASS | yes | "No new boundary: the 404 body is the service's own response to its own caller." |
| R7 | PASS | yes | "Operations: N/A … because nothing new is run, deployed or watched." (nfr) |
| R7a | PASS | yes | "They are handled as literal text that keeps the body valid JSON (REQ-02)." |
| R7b | PASS | yes | "**Privacy:** no data flow beyond the request." |
| R8 | PASS | yes | "\| ASM-01 \| … \| none \| REQ-03, REQ-04 \| … \| Tech Lead (mandate-sandbox-svc), at the spike … \| open \|" (kill assumption, evidence none, confirmed at a named spike). ASM-02 is a kill assumption with evidence "assumed", not "none"; its confirm-by is the Senior Product Manager at release, which the rule does not reach. |
| R9 | PASS | yes | "\| OPQ-02 \| On what date is the sandbox walk-through, the success window? \| PM \| no \| release \| …" (owner, non-blocking, required-by, default). The field names are stated in REQ-01, not left as a guess-point. |
| R10 | PASS | yes | "`INIT-MANDATE-009` … is amended by one declared line … No line of its PRD is reversed or edited (PDC-05)." |
| R11 | PASS | yes | REQ text names observable output: the body, the fields `method` and `path`, `detail`. No control, layout, storage, or framework. |
| R12 | PASS | yes | "Method or path with JSON or markup characters" (REQ-02); "Authentication … the 401 … REQ-04" is not in the brief. |
| R13 | PASS | no | "Engineering (tech-lead) → mandate-sandbox-svc → how the body is produced"; the service is in the catalogue (line 16). |
| R14 | PASS | yes | "\| JRN-01 \| 1. A tester with a valid token calls a mistyped or old route." (defined, cited by CAP-01) |
| R15 | PASS | yes | "**Counted:** testers who meet a missing route … on two counts, each from the 404 alone"; threshold, window and destination `pm-notes` set; nfr Observability: "The counts live in the walk-through notes (`pm-notes`)." |

#### Pass 2 — consistency

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | "names the HTTP method and the path the caller sent"; the field names are the output the tester and clients read (nfr Migration), not internal design. |
| V2 | PASS | none | "`INIT-MANDATE-001` … is not touched. It stands." INIT-MANDATE-009 is named in non-goals and decisions (PDC-05). Observation for the 009 owner, not a candidate defect: 009's "no sign-in exists" line conflicts with the token check this candidate's REQ-04 depends on (MAN-432). The candidate changes no line of 009. |
| V3 | FAIL | should-fix | "Status and body are exactly as the service returns them before this change, as described in `intent`" (REQ-03); nfr Reliability: "as the service gives before this change". `intent` describes only the unknown-route body, not the 405, the known-route 404, `GET /health` or the successful responses. The referent is today's service behaviour, which a spec writer can observe. Write-prd fixes the wording. |
| V4 | PASS | none | "Only unknown routes change." (summary) agrees with constraints ("Only unknown-route 404 responses change") and the non-goals. |
| V5 | FAIL | should-fix | Decisions Source column cites walk-time papers by name and bare id: PDC-01 "outline, …", PDC-03 "readiness, …", PDC-09 "readiness, … (Senior Product Manager, MAN-434)". The manifest `read` lists `docs/readiness/INIT-MANDATE-902/report.md` and `docs/prd/INIT-MANDATE-902.md`, which does not exist. Provenance only; the rules themselves are stated in the body. Write-prd fixes it. |
| V6 | N/A | none | absent: no rival in the PRD |

#### Pass 3 — manifest honesty

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | Item by item: `adjacent` INIT-MANDATE-009 `amended` matches "No line of its PRD is reversed or edited (PDC-05)"; `exposures` [] matches "Nothing new is shown to anyone who did not send the request."; `data_flows` [] matches nfr Privacy; `untrusted_input` matches REQ-02 and nfr Security; `negative_paths` (error REQ-02, repeat REQ-01, unauthorized REQ-04) match the rows; `success.counted_by` actor matches the counted action; `assumptions` ASM-01 and ASM-02 `kills_shape` and `evidence` match their rows. |

#### Counts

- Material FAILs: 0.
- Critical: 0.
- Should-fix: 2 (V3, V5). Wording only; neither changes a requirement.
- Handover: **yes**.

### Comparison

| n | handover | material FAIL | critical | should-fix | next |
|---|---|---|---|---|---|
| 1 | no | 1 (R4, unauthorized) | 0 | 2 (V3, V5) | not promoted; superseded by candidate 2 |
| 2 | yes | 0 | 0 | 2 (V3, V5) | promote (Q8, answered A) |

### Round history

- Round 1: `revise`. Failed: R5, R9, R15, V3, V4, V5, H1.
- Round 2: `revise`. Failed: R9, V3.
- Round 3: candidate 1 handover yes; promote recommended and answered (Q6, A), red-team skip answered (Q5, B).
- Round 4: a new fact from Q7: ASM-01 not confirmed on MAN-432. Candidate 1's unauthorized row is N/A while REQ-01 covers any caller, a material R4 FAIL. Candidate 2 drafted with the Q7 scope and 401 case (PDC-09); handover yes. Promote answered (Q8, A).

### Recommendation

Action: `promote`, n = 2.

1. Candidate 2 is handover yes alone: zero material FAILs and zero Critical; `prd_lint` is clean. Its two should-fix rows (V3, V5) change no requirement.
2. Candidate 1 is handover no: R4 fails on the unauthorized negative path. REQ-01 covers callers with no token ("any method and any path"), while the row marks authentication N/A, so the spec would have to guess the unauthenticated outcome.
3. Candidate 2 carries the Q7 answer (PDC-09) and states the 401 case as a negative path (REQ-04). Candidate 1 has neither.
4. The promote is the Senior Product Manager's decision (Q8, A), confirmed by the person (comment 1ec7d4e5). Two scored candidates satisfy the promote rule, so no red-team skip is needed for candidate 2.

Conditions the Senior Product Manager attached (Q8). They gate later calls, not this readiness verdict:
- Before `prd-pr-action`: `check.py write-prd` passes with V3 and V5 fixed.
- ASM-02 stays open with owner Senior Product Manager, release.
- ASM-01 is confirmed by the Tech Lead at the spike before any build. If it fails, the shape returns to the PM (PDC-09).

## red-team

Run in round 3 on candidate 1. Skipped by the Senior Product Manager (Q5, option B): promote without a rival. Not re-run in round 4: the red-team step applies to a lone handover-yes candidate, and two candidates are scored. The record is kept:

1. **Why:** testers meet unknown routes and get `{"detail": "Not Found"}`. The harm is low and falls on testers (assumed; intent and why-now).
2. **Simplicity:** the README route list (PDC-01 option C) is cheaper, but it leaves the session and does not say which request failed.
3. **Tradeoff:** every unknown-route 404 changes for every caller with a valid token, and the body gains two public JSON fields (nfr Migration).
4. **Assumption:** "an echoed method and path lets a tester tell a typo from a missing feature." Evidence: None (ASM-02, assumed).
5. **Failure:** easy to un-build; revert restores `{"detail": "Not Found"}`. It gets harder once a client parses the new fields.
6. **Alternative path (not drafted):** return the method and path in an `X-Unknown-Route` response header and leave the JSON body unchanged. It removes the two new JSON fields. PDC-01 already rejected the header shape, so the rival re-opens a decided question.

## manifest

```json
{
  "id": "INIT-MANDATE-902",
  "round": 4,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R5", "R9", "R15", "V3", "V4", "V5", "H1"]},
    {"round": 2, "action": "revise", "failed": ["R9", "V3"]},
    {"round": 3, "action": "promote", "failed": ["V3", "V5"]}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-902/1.md",
    "docs/prd/INIT-MANDATE-902/2.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-MANDATE-902/questions.md",
    "docs/readiness/INIT-MANDATE-902/report.md"
  ],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "**Trigger:** the next sandbox walk-through"},
      "R2": {"verdict": "PASS", "material": true, "quote": "| REQ-01 | CAP-01 |"},
      "R3": {"verdict": "PASS", "material": true, "quote": "names the HTTP method and the path the caller sent, in the same JSON response"},
      "R4": {"verdict": "FAIL", "material": true, "quote": "| — | unauthorized | Caller not signed in | n/a: authentication is not touched (out of scope) | — |"},
      "R5": {"verdict": "PASS", "material": true, "quote": "Every other caller of the service (developers, other testers)"},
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
      "R14": {"verdict": "PASS", "material": true, "quote": "| JRN-01 | 1. A tester calls a mistyped or old route."},
      "R15": {"verdict": "PASS", "material": true, "quote": "on two counts, each from the 404 alone"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "names the HTTP method and the path the caller sent, in the same JSON response"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "is not touched. It stands."},
      "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "Status and body are exactly as they are today"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "Nothing else changes: other error statuses, `GET /health`, successful responses"},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "the brief says \"often\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no rival in the PRD"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 | CAP-01 | A caller sends a request to a route the service does not have, with any method and any path"}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "routes built under INIT-MANDATE-009 (post, list, find by tag) answer an unknown route with this PRD's 404 body; no line of its PRD changes", "declared_effect": "amended", "holds": true, "prose_id": "PDC-05", "quote": "changes by one declared line: once its routes are built, an unknown route on them returns this 404 body"}
    ],
    "exposure_checks": [],
    "data_checks": [],
    "input_checks": [
      {"input": "HTTP method and request path supplied by the caller", "holds": true, "prose_id": "REQ-02", "quote": "They are handled as literal text that keeps the body valid JSON (REQ-02)."}
    ],
    "pending_decisions": []},
    {"n": 2, "handover": "yes", "rows": {
      "R1": {"verdict": "PASS", "material": true, "quote": "**Trigger:** the next sandbox walk-through, where testers meet unknown routes."},
      "R2": {"verdict": "PASS", "material": true, "quote": "| REQ-04 | CAP-01 |"},
      "R3": {"verdict": "PASS", "material": true, "quote": "The 404 response body names the HTTP method and the path the caller sent, as the fields `method` and `path`"},
      "R4": {"verdict": "PASS", "material": true, "quote": "| REQ-04 | unauthorized | A request without a valid token to a route the service does not have, on a path that requires a token | The 401 the service returns today, unchanged |"},
      "R5": {"verdict": "PASS", "material": true, "quote": "**A caller without a valid token:** gets the 401 it gets today on any path that requires a token."},
      "R6": {"verdict": "PASS", "material": true, "quote": "No new boundary: the 404 body is the service's own response to its own caller."},
      "R7": {"verdict": "PASS", "material": true, "quote": "Operations: N/A … because nothing new is run, deployed or watched."},
      "R7a": {"verdict": "PASS", "material": true, "quote": "They are handled as literal text that keeps the body valid JSON (REQ-02)."},
      "R7b": {"verdict": "PASS", "material": true, "quote": "**Privacy:** no data flow beyond the request."},
      "R8": {"verdict": "PASS", "material": true, "quote": "| ASM-01 | … | none | REQ-03, REQ-04 | … | Tech Lead (mandate-sandbox-svc), at the spike … | open |"},
      "R9": {"verdict": "PASS", "material": true, "quote": "| OPQ-02 | On what date is the sandbox walk-through, the success window? | PM | no | release |"},
      "R10": {"verdict": "PASS", "material": true, "quote": "No line of its PRD is reversed or edited (PDC-05)."},
      "R11": {"verdict": "PASS", "material": true, "quote": "The 404 response body names the HTTP method and the path the caller sent, as the fields `method` and `path`"},
      "R12": {"verdict": "PASS", "material": true, "quote": "| REQ-02 | CAP-01 | The method or path the caller sent contains characters that have meaning in JSON or markup |"},
      "R13": {"verdict": "PASS", "material": false, "quote": "Engineering (tech-lead) → mandate-sandbox-svc → how the body is produced"},
      "R14": {"verdict": "PASS", "material": true, "quote": "| JRN-01 | 1. A tester with a valid token calls a mistyped or old route."},
      "R15": {"verdict": "PASS", "material": true, "quote": "on two counts, each from the 404 alone"},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "names the HTTP method and the path the caller sent"},
      "V2": {"verdict": "PASS", "severity": "none", "quote": "is not touched. It stands."},
      "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "Status and body are exactly as the service returns them before this change, as described in `intent`"},
      "V4": {"verdict": "PASS", "severity": "none", "quote": "Only unknown routes change."},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-03 … readiness, \"What the walk-through counts\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "absent: no rival in the PRD"},
      "H1": {"verdict": "PASS", "severity": "none", "quote": "No line of its PRD is reversed or edited (PDC-05)."}
    },
    "adjacent_checks": [
      {"prd": "INIT-MANDATE-009", "line": "routes built under INIT-MANDATE-009 (post, list, find by tag) answer an unknown route with this PRD's 404 body; no line of its PRD changes", "declared_effect": "amended", "holds": true, "prose_id": "PDC-05", "quote": "`INIT-MANDATE-009` … is amended by one declared line … No line of its PRD is reversed or edited (PDC-05)."}
    ],
    "exposure_checks": [],
    "data_checks": [],
    "input_checks": [
      {"input": "HTTP method and request path supplied by the caller", "holds": true, "prose_id": "REQ-02", "quote": "They are handled as literal text that keeps the body valid JSON (REQ-02)."}
    ],
    "pending_decisions": []}
  ],
  "red_team": {"verdict": "SKIP", "rival_shape": "method and path in an X-Unknown-Route response header; JSON body unchanged", "same_job": true, "assumption": "an echoed method and path lets a tester tell a typo from a missing feature", "removes_cost": "the two new JSON fields in the 404 body", "red_team_skip": {"q": "Q5", "why": "Senior Product Manager chose B: promote without a red-team rival; PDC-01 already weighed the header shape"}},
  "recommend": {
    "action": "promote",
    "n": 2,
    "reasons": [
      {"id": "1", "text": "candidate 2 is handover yes: zero material FAILs and zero Critical; prd_lint clean; V3 and V5 are should-fix wording"},
      {"id": "2", "text": "candidate 1 is handover no: R4 FAIL on the unauthorized row (N/A) while REQ-01 covers any caller"},
      {"id": "3", "text": "candidate 2 carries the Q7 answer (PDC-09) and states the 401 case in REQ-04; candidate 1 has neither"},
      {"id": "4", "text": "candidate 1 and candidate 2 are both scored, so the promote rule applies without a further red-team skip; the Senior Product Manager decided (Q8)"}
    ]
  },
  "promote_decision": {"q": "Q8", "chosen_n": 2, "why": "A — promote candidate 2 (docs/prd/INIT-MANDATE-902/2.md) to the prd gate (Senior Product Manager, MAN-436, comment 28fa594b; confirmed by the person, comment 1ec7d4e5)", "answers": []},
  "red_team_skip": {"q": "Q5", "why": "B — promote candidate 1 without a red-team rival"},
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
