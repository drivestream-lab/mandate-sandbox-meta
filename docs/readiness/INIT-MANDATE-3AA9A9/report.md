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

# Readiness — INIT-MANDATE-3AA9A9 (round 1)

Candidates scored: 1. Handover: **no** for candidate 1 (2 material FAILs). Recommendation: **revise** candidate 1 in write-prd. No red team (it runs only on a handover-yes lone candidate). No owner question this round: every finding is a write-prd edit.

## impact

Operators of `mandate-sandbox-svc` cannot tell which build runs. Candidate 1 adds the release tag to the existing health answer. The job, trigger and success measure are stated; the gaps are in negative paths and untrusted input.

## grounding

Catalogue seam only (not as-built): `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml`, status `planned`, teams `mandate-sandbox-devs`, `mandate-pe`.

## questions

None asked this round. `docs/readiness/INIT-MANDATE-3AA9A9/questions.md` holds the log, empty of questions. The outline's Q1 to Q3 were answered by the Senior Product Manager and are folded into candidate 1 (PDC-01 to PDC-03).

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-3AA9A9/1.md`)

`prd_lint.py`: PASS.

**Pass 1 — delivery bar**

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "An operator of the sandbox service tells which build (the release tag the service was built from) is running"; why-now: "If nothing ships, operators keep asking the team which release is live" |
| R2 | PASS | "CAP-01 → REQ-01, REQ-03, REQ-05; CAP-02 → REQ-02, REQ-04" (every REQ cites a CAP) |
| R3 | PASS | REQ-01 "The reply carries one more field whose value is the release tag…", evidence live |
| R4 | **FAIL (material)** | CAP-01 has no prose row for `unauthorized` or `partial`. The negative-paths section covers REQ-05 (error, empty) and REQ-04 / REQ-02 (CAP-02 only). "Other categories" lists unavailable, waiting, repeat, and CAP-02 error/empty, and omits CAP-01 unauthorized and partial. The manifest's N/A for them has no prose behind it. |
| R5 | PASS | "Anyone who can reach the health answer today: sees the version too" (actors) |
| R6 | PASS | "No new boundary — the health answer already exists; one field is added to its reply" |
| R7 | PASS | "Other areas N/A: performance, reliability, observability and migration" (eight areas declared) |
| R7a | **FAIL (material)** | REQ-01 shows the release tag back. The tag is supplied by the build (another system). `untrusted_input: []`, and nfr Security says only "a version label, not a credential" — no handling stated (escape, validate, or reject). |
| R7b | PASS | "Data flows: none beyond the reply to the caller who asked." |
| R8 | PASS | ASM-01 "none (a checkable fact nobody has checked yet)", dependent REQ-01/03/05, default "Kills the shape", confirm-by, status open. Role wording: see Mandate finding below. |
| R9 | PASS | OPQ-01 "PM / no / spec / The field is present and says the version is unknown" |
| R10 | PASS | "It stands: this PRD adds one field to the health check and changes no data" (non-goals) |
| R11 | PASS | REQ-01 to REQ-05 name no route, layout, storage or framework |
| R12 | PASS | JRN-02 "a build that carries no release tag" is absent from the outline |
| R13 | PASS | seams name `mandate-sandbox-svc`, present in the catalogue |
| R14 | PASS | CAP-01 → JRN-01, JRN-02; CAP-02 → JRN-01; both defined |
| R15 | PASS | "operators who need the running version and read it from the health answer on the first try"; window "within one release"; lands in `pm-notes`; no new data flow |

Material FAILs: 2 (R4, R7a). Critical: 0.

**Pass 2 — consistency**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ text states results only |
| V2 | PASS | none | INIT-MANDATE-009 line "stores nothing" stands; INIT-MANDATE-001 covers `fx-web`/`fx-api` only; neither supersedes |
| V3 | PASS | none | vague list scanned, no unexplained hits; REQ-02 "the reply still says only that the service is up, plus the version field" defines the existing reply |
| V4 | PASS | none | "form: compact" agrees with contracts ("No new boundary") and nfr (no store, no new flow) |
| V5 | FAIL | should-fix | intent: "Source: the brief and the outline"; decisions: "outline, 'Which shape does the job?' (Q1)"; challenge: "carried from the outline" (walk-time paper and bare Q1 to Q3). Contracts: "Who else reads the reply is parked (ASM-02)", but ASM-02 asks who can reach the answer. |
| V6 | N/A | none | no rival drafted (red team not run, handover no) |

**Pass 3 — manifest honesty**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | adjacent INIT-MANDATE-009 "stands" (PDC-04); exposure "anyone who can reach" (PDC-02, REQ-04); success counted by actor (PDC-03); ASM-01/02 kill/not-kill match prose; negative_paths CAP-02 match REQ-02/REQ-04 |

**Handover:** NO. Two material FAILs (R4, R7a); V5 should-fix; Mandate finding on confirmers (below).

### Mandate findings (override `readiness-confirmer-is-a-role`)

- ASM-01 and ASM-02 name `confirm_by.who: mandate-sandbox-devs`. That is a team, not a pin role. Fix in write-prd (for example `platform-engineer` or `tech-lead`, whichever the team confirms through). Handover outcome: findings.

### Mandate findings (override `readiness-pending-decisions`)

- None. PDC-01/02/03 (`shape`, `exposure`, `success`, all ask-always) are answered by the owner in the outline (MAN-1160 to MAN-1162) and folded in. PDC-04 is `scope`, which is ask-on-fail and not pending.

### Comparison

One candidate. Not comparable.

## red-team

Not run. The skill runs it only on a lone handover-yes candidate.

## recommendation

Revise candidate 1. Reasons:

1. candidate 1 is handover no: two material FAILs, R4 and R7a.
2. R4: the prose negative paths give no CAP-01 `unauthorized` or `partial` row, so the manifest's N/A for them has no prose behind it.
3. R7a: REQ-01 shows the release tag back, the build supplies it, and `untrusted_input` is empty with no handling stated.
4. Mandate: ASM-01 and ASM-02 name `mandate-sandbox-devs` as confirmer, a team and not a pin role.
5. V5: intent, decisions and challenge cite the outline and bare Q1 to Q3, and contracts parks "who else reads the reply" to ASM-02, which asks who can reach it.
6. candidate 1: every fix is a write-prd edit that needs no owner decision, so no question is asked this round.

## manifest

```json
{
  "id": "INIT-MANDATE-3AA9A9",
  "round": 1,
  "history": [],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-3AA9A9/1.md",
    "docs/outline/INIT-MANDATE-3AA9A9.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/next-step.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "job: \"An operator of the sandbox service tells which build (the release tag the service was built from) is running\""},
        "R2": {"verdict": "PASS", "quote": "CAP-01 → REQ-01, REQ-03, REQ-05; CAP-02 → REQ-02, REQ-04"},
        "R3": {"verdict": "PASS", "quote": "REQ-01: The reply carries one more field whose value is the release tag the service was built from"},
        "R4": {"verdict": "FAIL", "material": true, "quote": "Other categories: unavailable is N/A …; waiting is N/A …; repeat is N/A …; error and empty for CAP-02 are N/A (no CAP-01 unauthorized or partial)"},
        "R5": {"verdict": "PASS", "quote": "Anyone who can reach the health answer today: sees the version too, without having asked for it (PDC-02)"},
        "R6": {"verdict": "PASS", "quote": "No new boundary — the health answer already exists; one field is added to its reply"},
        "R7": {"verdict": "PASS", "material": false, "quote": "Other areas N/A: performance, reliability, observability and migration"},
        "R7a": {"verdict": "FAIL", "material": true, "quote": "REQ-01 shows the release tag the build supplies; untrusted_input is []; nfr Security: \"a version label, not a credential\" (no handling stated)"},
        "R7b": {"verdict": "PASS", "quote": "Data flows: none beyond the reply to the caller who asked."},
        "R8": {"verdict": "PASS", "quote": "ASM-01 | none (a checkable fact nobody has checked yet) | REQ-01, REQ-03, REQ-05 | Kills the shape | mandate-sandbox-devs, prd-gate | open"},
        "R9": {"verdict": "PASS", "quote": "OPQ-01 | PM | no | spec | The field is present and says the version is unknown"},
        "R10": {"verdict": "PASS", "quote": "It stands: this PRD adds one field to the health check and changes no data"},
        "R11": {"verdict": "PASS", "quote": "REQ-01: The reply carries one more field whose value is the release tag the service was built from"},
        "R12": {"verdict": "PASS", "quote": "JRN-02: 1. An operator asks the health answer of a build that carries no release tag."},
        "R13": {"verdict": "PASS", "quote": "Operator → mandate-sandbox-svc health answer (seams); catalogue: mandate-sandbox-svc"},
        "R14": {"verdict": "PASS", "quote": "CAP-01 | … | JRN-01, JRN-02; CAP-02 | … | JRN-01"},
        "R15": {"verdict": "PASS", "quote": "Counted: operators who need the running version and read it from the health answer on the first try; lands in pm-notes"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 … REQ-05 state results only"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009 line \"stores nothing\" stands; INIT-MANDATE-001 covers fx-web/fx-api only"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-02: the reply still says only that the service is up, plus the version field (no vague-list hits)"},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "form: compact — one repo, no new boundary, nothing stored or sent anywhere new"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "intent: \"Source: the brief and the outline\"; decisions: \"outline, 'Which shape does the job?' (Q1)\"; contracts: \"Who else reads the reply is parked (ASM-02)\""},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "no rival drafted: red team not run (handover no)"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "adjacent INIT-MANDATE-009 \"stands\" (PDC-04); exposure \"anyone who can reach\" (PDC-02, REQ-04); success counted by actor (PDC-03)"}
      },
      "adjacent_checks": [
        {"prd": "INIT-MANDATE-009", "line": "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing", "declared_effect": "stands", "holds": true, "prose_id": "PDC-04", "quote": "It stands: this PRD adds one field to the health check and changes no data"}
      ],
      "exposure_checks": [
        {"what": "the release tag the service was built from, shown in the health answer", "holds": true, "prose_id": "PDC-02", "quote": "A anyone who can reach the health answer today"}
      ],
      "data_checks": [],
      "input_checks": [],
      "pending_decisions": []
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover no: two material FAILs, R4 and R7a"},
      {"id": "2", "text": "R4: no CAP-01 unauthorized or partial row in the prose negative paths; the manifest N/A has no prose behind it"},
      {"id": "3", "text": "R7a: REQ-01 shows the build-supplied release tag back; untrusted_input is empty and no handling is stated"},
      {"id": "4", "text": "candidate 1 ASM-01 and ASM-02 name mandate-sandbox-devs as confirmer, a team and not a pin role (readiness-confirmer-is-a-role)"},
      {"id": "5", "text": "V5: intent, decisions and challenge cite the outline and bare Q1 to Q3; contracts parks 'who else reads the reply' to ASM-02, which asks who can reach it"},
      {"id": "6", "text": "candidate 1: every fix is a write-prd edit needing no owner decision, so no question is asked this round"}
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
