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

# Readiness — INIT-MANDATE-3AA9A9 (round 2)

Candidates scored: 1. Handover: **yes** for candidate 1 (zero material FAILs, zero Critical, `prd_lint` PASS; one should-fix, V5). Red team: run, and the Senior Product Manager skipped the rival (Q1, MAN-1167). Recommendation: **promote** candidate 1.

## impact

Operators of `mandate-sandbox-svc` cannot tell which build runs. Candidate 1 adds the release tag, the build the service was built from, to the existing health answer. Round 1 found two material FAILs (R4 negative paths, R7a untrusted input) and a should-fix V5. Round 2 finds both material FAILs fixed in the candidate, the Mandate confirmer finding fixed (ASM-01 and ASM-02 now name `tech-lead`), and V5 still open.

## grounding

Catalogue seam only (not as-built): `mandate-sandbox-svc` is in `config/service-catalog-drivestream-lab.yaml`, status `planned`, stack `python-backend`.

## questions

- **Q1 of 1 — Draft the rival, or promote without one?** Asked to the Senior Product Manager (kind `promote`, MAN-1167). Answer: **B — promote candidate 1 without a rival and record the red-team skip.** Reason given: the brief fixes the running version as one field in the health answer, which the rival drops, so it cannot meet the success measure. Full body and answer in `questions.md`.
- Round 1 asked no questions. The outline's Q1 to Q3 (answered by the Senior Product Manager, MAN-1160 to MAN-1162) are folded into candidate 1: PDC-01 (a field in the health answer), PDC-02 (anyone who can reach the health answer), PDC-03 (the brief's own success words, kill on any repeat question). Checked against the outline in `docs/outline/INIT-MANDATE-3AA9A9.md`.
- PM note on MAN-1167, for the prd gate and not a readiness finding: ASM-01 and ASM-02 stay open for `tech-lead` at the prd gate.

## eval

### Candidate 1 (`docs/prd/INIT-MANDATE-3AA9A9/1.md`)

`prd_lint.py`: PASS.

**Pass 1 — delivery bar**

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "An operator of the sandbox service tells which build (the release tag the service was built from) is running, on the first try, in every environment."; why-now: "Trigger: the verify walk 128adb20 found that operators cannot tell which build runs (brief MAN-1157)" |
| R2 | PASS | "CAP-01 → REQ-01, REQ-03, REQ-05; CAP-02 → REQ-02, REQ-04" (every REQ row cites a CAP) |
| R3 | PASS | REQ-01 "An operator asks the health answer while the service is up \| The reply carries one more field whose value is the release tag the service was built from \| live" |
| R4 | PASS | negative-paths table, "REQ-05 \| error (CAP-01): no tag in the build \| The reply is still returned; the version field says unknown"; "unauthorized for CAP-01 is N/A (no sign-in exists or is added; who can see the field is REQ-04); partial for CAP-01 is N/A (the reply is returned whole or not at all)" |
| R5 | PASS | actors: "Anyone who can reach the health answer today: sees the version too, without having asked for it (PDC-02)"; "Service team (`mandate-sandbox-devs`): its build supplies the release tag" |
| R6 | PASS | contracts: "No new boundary — the health answer already exists; one field is added to its reply, and its route and the rest of its meaning are unchanged." |
| R7 | PASS | nfr: "Other areas N/A: performance, reliability, observability and migration" (all eight areas declared; security, privacy, rollback, operations specified) |
| R7a | PASS | nfr Security: "The tag comes from the build, another system, so the reply shows it as plain text, never as markup (PDC-05)"; untrusted_input "handling: escaped" |
| R7b | PASS | nfr Privacy: "Data flows: none beyond the reply to the caller who asked." |
| R8 | PASS | ASM-01 "The build carries its release tag into the running service." \| evidence "none" \| kill \| "tech-lead, prd-gate" \| open; ASM-02, ASM-03 declared with confirmers that are pin roles |
| R9 | PASS | OPQ-01 "What does the health answer show when the build carries no release tag…" \| PM \| no \| spec; default stated in REQ-05 |
| R10 | PASS | non-goals: "It stands: this PRD adds one field to the health check and changes no data." |
| R11 | PASS | REQ-01 to REQ-05 name no route, layout, storage or framework |
| R12 | PASS | JRN-02 "1. An operator asks the health answer of a build that carries no release tag." |
| R13 | PASS | seams: "Operator → `mandate-sandbox-svc` health answer"; catalogue `mandate-sandbox-svc` (stack `python-backend`) |
| R14 | PASS | CAP-01 → JRN-01, JRN-02; CAP-02 → JRN-01; JRN-01 and JRN-02 defined |
| R15 | PASS | success-measure: "Counted: operators who need the running version and read it from the health answer on the first try, in every environment"; window "within one release"; lands in `pm-notes` |

Material FAILs: 0. Critical: 0.

**Pass 2 — consistency**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-01 to REQ-05 result cells state results only |
| V2 | PASS | none | INIT-MANDATE-009 line "stores nothing" (its intent) stands; INIT-MANDATE-009 has no non-goal or constraint on the health answer; INIT-MANDATE-001 concerns `fx-web` and `fx-api` only; `supersedes: none` |
| V3 | PASS | none | vague-list scan: "as it is" (CAP-02) refers to the health answer as defined in intent; "Same as above" (REQ-05 negative path) refers to the row above; no unexplained hits |
| V4 | PASS | none | "form: compact — one repo, no new boundary, nothing stored or sent anywhere new" agrees with contracts ("No new boundary") and nfr (rollback "Nothing is stored") |
| V5 | FAIL | should-fix | decisions PDC-01 "outline, \"Which shape does the job?\" (Q1)"; job "Chosen (PDC-01, outline Q1)"; manifest `outline_questions` and bare Q1 to Q3 in `decisions[].q`. Round 1 flagged the same citations in decisions; the intent, contracts and challenge rows were fixed, the decisions and job rows were not |
| V6 | N/A | none | no rival drafted: red team skipped by the Senior Product Manager (Q1) |

**Pass 3 — manifest honesty**

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | adjacent `INIT-MANDATE-009` "stands" (PDC-04, non-goals); exposure "anyone who can reach the health answer today" (PDC-02, REQ-04); `success.counted_by: actor` (operators read it, PDC-03); `assumptions[].kills_shape` ASM-01 true matches "The shape is dropped"; `negative_paths` match REQ-02, REQ-04, REQ-05 rows; `nfr.areas` match the prose |

**Handover:** YES. Zero material FAILs, zero Critical, clean lint. V5 is a should-fix for write-prd.

### Comparison

One candidate. Not comparable.

## red-team

Run on the lone handover-yes candidate, then skipped by the Senior Product Manager (Q1, MAN-1167: "promote candidate 1 without a rival"). The rival is named here and is not drafted.

1. **Why.** If this job did not exist, operators keep asking the team which release is live. Observed: the verify walk 128adb20 found operators cannot tell which build runs (brief MAN-1157). The harm of inaction is stated low and falls on operators only.
2. **Simplicity.** The no-build option: the team answers when asked, or the release tag is posted in the release channel. Insufficient: it leaves the problem standing and fails the success measure ("every such operator reads it on the first try", PDC-03).
3. **Tradeoff.** Costs of candidate 1: (a) the tag is visible to anyone who can reach the health answer (PDC-02, REQ-04); (b) every caller's reply changes shape by one field (REQ-02); (c) the build must carry its tag into the running service (ASM-01, shape-killing).
4. **Assumption.** `Assumption: the build carries its release tag into the running service (ASM-01). Evidence: None.` (`tech-lead` confirms at the prd gate.)
5. **Failure.** Easy to un-build: remove the field; nothing is stored, so nothing is left behind (nfr Rollback).
6. **Alternative path (named, not drafted).** The release tag is written to each environment's deploy record, which the team already keeps; the health answer gets no new field. Same job: an operator learns the build per environment from one place. Removes: the exposure to anyone who can reach the health answer (PDC-02), and the reply change (REQ-02); it also takes away the ASM-01 dependency, because the deploy pipeline holds the tag. Tradeoff it carries: a deploy record shows what was deployed rather than what runs, and it adds a second place to look, which costs the first try (the reason PDC-01 rejected a separate endpoint).

Verdict: **RIVAL, skipped by the Senior Product Manager** (Q1, B). The rival is recorded so the prd gate sees the exposure and the ASM-01 dependency were weighed against it.

## recommendation

Promote candidate 1. Reasons:

1. candidate 1 is handover yes: R1 to R15, V1 to V4, H1 all PASS; zero material FAILs; zero Critical; `prd_lint` PASS.
2. R4 is fixed: CAP-01 `unauthorized` and `partial` now carry prose reasons in the negative-paths section.
3. R7a is fixed: nfr Security and `untrusted_input` state the handling of the build-supplied tag (plain text, escaped).
4. Candidate 1: the Senior Product Manager skipped the red team (Q1, B): `red_team_skip` cites Q1, and on skip the facts become promote.
5. Only one candidate, so `chosen_n` is 1 and `recommend.n` is 1; no `answers` are needed.
6. V5 is should-fix for write-prd: decisions PDC-01 to PDC-03 still cite the outline and bare Q1 to Q3. It does not block promote under the handover rule.

## manifest

```json
{
  "id": "INIT-MANDATE-3AA9A9",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "failed": ["R4", "R7a", "V5"], "choice": null}
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-MANDATE-3AA9A9/1.md",
    "docs/outline/INIT-MANDATE-3AA9A9.md",
    "docs/prd/INIT-MANDATE-009.md",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/readiness/INIT-MANDATE-3AA9A9/report.md",
    "docs/readiness/INIT-MANDATE-3AA9A9/questions.md",
    "config/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "job: \"An operator of the sandbox service tells which build (the release tag the service was built from) is running, on the first try, in every environment.\""},
        "R2": {"verdict": "PASS", "quote": "CAP-01 → REQ-01, REQ-03, REQ-05; CAP-02 → REQ-02, REQ-04"},
        "R3": {"verdict": "PASS", "quote": "REQ-01: The reply carries one more field whose value is the release tag the service was built from (evidence live)"},
        "R4": {"verdict": "PASS", "quote": "unauthorized for CAP-01 is N/A (no sign-in exists or is added; who can see the field is REQ-04); partial for CAP-01 is N/A (the reply is returned whole or not at all)"},
        "R5": {"verdict": "PASS", "quote": "Anyone who can reach the health answer today: sees the version too, without having asked for it (PDC-02)"},
        "R6": {"verdict": "PASS", "quote": "No new boundary — the health answer already exists; one field is added to its reply"},
        "R7": {"verdict": "PASS", "quote": "Other areas N/A: performance, reliability, observability and migration"},
        "R7a": {"verdict": "PASS", "quote": "The tag comes from the build, another system, so the reply shows it as plain text, never as markup (PDC-05)"},
        "R7b": {"verdict": "PASS", "quote": "Data flows: none beyond the reply to the caller who asked."},
        "R8": {"verdict": "PASS", "quote": "ASM-01 | The build carries its release tag into the running service. | none | REQ-01, REQ-03, REQ-05 | tech-lead, prd-gate | open"},
        "R9": {"verdict": "PASS", "quote": "OPQ-01 | … | PM | no | spec | The field is present and says the version is unknown"},
        "R10": {"verdict": "PASS", "quote": "It stands: this PRD adds one field to the health check and changes no data"},
        "R11": {"verdict": "PASS", "quote": "REQ-01: The reply carries one more field whose value is the release tag the service was built from"},
        "R12": {"verdict": "PASS", "quote": "JRN-02: 1. An operator asks the health answer of a build that carries no release tag."},
        "R13": {"verdict": "PASS", "quote": "seams: Operator → mandate-sandbox-svc health answer; catalogue: mandate-sandbox-svc"},
        "R14": {"verdict": "PASS", "quote": "CAP-01 | … | JRN-01, JRN-02; CAP-02 | … | JRN-01"},
        "R15": {"verdict": "PASS", "quote": "Counted: operators who need the running version and read it from the health answer on the first try, in every environment; lands in pm-notes"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 to REQ-05 result cells state results only"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "INIT-MANDATE-009 intent line \"stores nothing\" stands; INIT-MANDATE-001 concerns fx-web and fx-api only"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "CAP-02: Keep the health answer otherwise as it is (referent defined in intent); REQ-05: Same as above (row above)"},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "form: compact — one repo, no new boundary, nothing stored or sent anywhere new"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "decisions PDC-01: outline, \"Which shape does the job?\" (Q1); job: Chosen (PDC-01, outline Q1); manifest outline_questions"},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "no rival drafted: red team skipped by the Senior Product Manager (Q1)"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "adjacent INIT-MANDATE-009 \"stands\" (PDC-04); exposure \"anyone who can reach the health answer today\" (PDC-02); success counted_by actor (PDC-03); ASM-01 kills_shape matches \"The shape is dropped\""}
      },
      "adjacent_checks": [
        {"prd": "INIT-MANDATE-009", "line": "Today `mandate-sandbox-svc` has a health check and an empty internal router and stores nothing", "declared_effect": "stands", "holds": true, "prose_id": "PDC-04", "quote": "A data change (brief); the adjacent line stands: this PRD adds one field and changes no data"}
      ],
      "exposure_checks": [
        {"what": "the release tag the service was built from, shown in the health answer", "holds": true, "prose_id": "PDC-02", "quote": "Exposure: anyone who can reach the health answer today sees the tag (PDC-02)."}
      ],
      "data_checks": [],
      "input_checks": [
        {"input": "the release tag the build carries", "holds": true, "prose_id": "PDC-05", "quote": "the reply shows it as plain text, never as markup (PDC-05)"}
      ],
      "pending_decisions": []
    }
  ],
  "red_team": {
    "verdict": "SKIP",
    "rival_shape": "The release tag is written to each environment's deploy record; the health answer gets no new field.",
    "same_job": true,
    "assumption": "Assumption: the build carries its release tag into the running service (ASM-01). Evidence: None.",
    "removes_cost": "the exposure to anyone who can reach the health answer (PDC-02) and the reply change (REQ-02)"
  },
  "recommend": {
    "action": "promote",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover yes: R1 to R15, V1 to V4 and H1 all PASS; zero material FAILs; zero Critical; prd_lint PASS"},
      {"id": "2", "text": "R4 fixed: CAP-01 unauthorized and partial have prose reasons in the negative-paths section"},
      {"id": "3", "text": "R7a fixed: nfr Security and untrusted_input state the handling of the build-supplied tag"},
      {"id": "4", "text": "candidate 1: the Senior Product Manager skipped the red team (Q1, B); on skip the facts become promote"},
      {"id": "5", "text": "candidate 1 is the only candidate, so chosen_n = recommend.n = 1"},
      {"id": "6", "text": "V5 should-fix for write-prd: decisions PDC-01 to PDC-03 still cite the outline and bare Q1 to Q3"}
    ]
  },
  "promote_decision": {
    "q": "Q1",
    "chosen_n": 1,
    "why": "The brief fixes the running version as one field in the health answer, which the rival drops, so it cannot meet the success measure (MAN-1167, Senior Product Manager).",
    "answers": []
  },
  "red_team_skip": {
    "q": "Q1",
    "why": "The Senior Product Manager chose B: promote candidate 1 without a rival (MAN-1167)."
  },
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
