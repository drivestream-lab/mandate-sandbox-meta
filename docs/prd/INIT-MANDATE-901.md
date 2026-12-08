---
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# INIT-MANDATE-901 — Confirm the running build of mandate-sandbox-svc

## summary

- Job: an on-call platform engineer confirms, in one request and without host access, which build of `mandate-sandbox-svc` is running.
- Shape: a read-only reply on the service that gives its name, version and git commit (PDC-01). A missing commit or version is a refused reply that names the missing value, never a blank field (PDC-05).
- Who can read it: anyone who can reach the service today, as the brief's access rule has it (PDC-02). No sign-in is added.
- Failed: any deploy in its first 30 days whose reply is a refusal naming a missing commit or version (PDC-03, PDC-06). Success: every deploy in that window confirmed by the on-call engineer in one request without host access (PDC-04).
- Data kept: a per-deploy note in `pm-notes` holds the build name, version, commit, deploy date and a yes or no, is visible to the Product Manager only, is deleted when the window closes, and holds no engineer's name (PDC-07, PDC-08). The service stores nothing.
- Adjacent changes: none. INIT-MANDATE-009's line "no sign-in beyond what exists" stands. `supersedes`: none.
- Red-team verdict RIVAL (round 3): a shape that records each confirmation in the team's deploy record was drafted, not promoted, and its test dropped at the loop cap (PDC-09, PDC-10). The `pm-notes` note is accepted untested (ASM-03).
- Accepted risk (PDC-10): the Source column of PDC-01, PDC-03 and PDC-06 cites the outline and readiness papers; nothing built changes, and the decision trail is less traceable.
- Open assumptions: ASM-01, that the build can carry its commit and version (kill assumption, confirmed by `mandate-sandbox-devs` at the prd gate); ASM-02, that on-call engineers can reach the service without host access (confirmed by the PM at release); ASM-03, that a deploy record could replace the `pm-notes` note (confirmed by the PM at spike).

## intent

Today `mandate-sandbox-svc` exposes only `GET /health`, which returns `ok`, so an on-call engineer who needs the running build logs into the host. After this work the engineer gets the service name, version and git commit of the running build in one request, with no host access.

## job

Confirm, in one request and without host access, which build of `mandate-sandbox-svc` is running.

Shapes considered (PDC-01):

- A read-only reply on the service gives the name, version and commit (chosen). Only the running service can say which build it runs.
- Add the same fields to `GET /health`. Not chosen: it changes a response callers may depend on and mixes "is it alive" with "which build".
- Deploy record: on-call reads the commit the pipeline recorded. Not chosen: it shows what was deployed, not what is running.

## why-now

No trigger: the brief names no date or event that forces this now. If nothing ships, the harm is low and falls on on-call engineers, who keep logging into the host to confirm a build.

## success-measure

- Actor: the platform engineer on call.
- Counted: each deploy's confirmation, made by the on-call engineer in one request without host access.
- Threshold: every deploy in the window. Failed if any deploy in the window gets a refused reply naming a missing commit or version (PDC-03, restated by PDC-06).
- Window: the first 30 days after release.
- Where the count lands: counted by hand, in a note per deploy in `pm-notes`, as the nfr data flow and PDC-07 set out. The service keeps no count.

## actors

- Platform engineer on call: asks the service which build is running and reads the reply.
- Anyone who can reach `mandate-sandbox-svc` (not in the brief): can read the same reply, because the endpoint sits behind today's access (PDC-02).
- Product Manager (not in the brief): keeps the per-deploy note in `pm-notes` and is its only reader (PDC-07).
- The team that builds `mandate-sandbox-svc` (`mandate-sandbox-devs`, not in the brief): sets the commit and version at build time (ASM-01).

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | Confirm the running build's name, version and commit in one request | JRN-01 |
| CAP-02 | Keep the existing health check and access unchanged | JRN-02 |

## requirements

| ID | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | A caller asks which build is running, and the running build carries its name, version and commit | One reply gives the service name, version and git commit of that build | live |
| REQ-02 | CAP-01 | A caller asks, and the running build carries no commit or no version | The reply is a refusal that names which value is missing. It shows no empty value. | unit |
| REQ-03 | CAP-01 | A caller asks more than once | Each reply is the same. The request changes nothing in the service and leaves nothing behind. | unit |
| REQ-04 | CAP-02 | A caller asks the existing health check | The reply is `ok`, the same reply the health check gives today | unit |
| REQ-05 | CAP-02 | A caller who can reach the service today asks for the build | The caller reaches the reply with no sign-in and no new access rule (PDC-02) | inspection |

## journeys

| ID | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. A deploy of `mandate-sandbox-svc` finishes. 2. The on-call engineer asks the service which build is running. 3. The engineer reads the name, version and commit and compares them with the expected build, without host access. | CAP-01 |
| JRN-02 | 1. A caller asks the existing health check. 2. The caller gets `ok`, as today. | CAP-02 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-02 | error (CAP-01): a value is missing | Refuse, name the missing value, show no empty field | A blank commit or version hides the gap the endpoint exists to show (PDC-05) |
| REQ-02 | empty (CAP-01): no commit or version set | Same refusal | The on-call engineer must not read an empty answer as a confirmed build |
| REQ-02 | partial (CAP-01): some values set, some missing | Refuse as a whole, as in REQ-02 | A half-filled reply would look like a confirmed build |
| REQ-03 | repeat (CAP-01) | The same reply each time, nothing kept | A repeat check must not change the service |
| REQ-04 | repeat (CAP-02) | `ok` each time | The existing health check keeps its answer |
| REQ-05 | unauthorized (CAP-02) | No sign-in added; the callers are those who can reach the service today (PDC-02) | The brief rules out an access change |

Other categories: unavailable is N/A for CAP-01 (when the service is down, no route answers, as the existing health check does) and for CAP-02 (a down service answers nothing, as the existing health check does); unauthorized is N/A for CAP-01 (no sign-in exists; access stays as PDC-02 sets it); waiting is N/A for both (each reply is immediate); error, empty and partial are N/A for CAP-02 (the health check takes no input and replies with one word).

## contracts

No new boundary. One repo (`mandate-sandbox-svc`), no new external service, and no second repo reads or writes the reply. The reply is the service's own read-only surface; its route and field names belong to the spec, as they do for INIT-MANDATE-009.

## nfr

- Security: the reply exposes the name, version and commit to anyone who can reach the service (PDC-02). No sign-in is added, and the values are not personal (REQ-05).
- Reliability: the reply reads values fixed at build time and keeps no state (REQ-03). A missing value is a refusal, not a blank (REQ-02).
- Performance: N/A. The reply reads values fixed at build time; the brief sets no speed target.
- Observability: N/A. The reply adds no log line and no metric; the brief rules out metrics.
- Privacy: the name, version and commit are not personal data. The service stores none of them (REQ-03). The per-deploy note in `pm-notes` holds them for the 30-day window, with no engineer's name (Data flow, PDC-07).
- Migration / compatibility: specified. The existing health check is unchanged (REQ-04); nothing existing changes except the new reply.
- Rollback: specified. Removing the reply leaves no data in the service, because nothing is stored there (REQ-03). Notes in `pm-notes` are deleted when the window closes (PDC-07).
- Operations: specified. The build must set the commit and version (ASM-01); a build that does not is refused (REQ-02).
- Untrusted input: none. The reply reads no request input, and the values come from the team's own build, not from a user (ASM-01).
- Data flow: one flow beyond the reply itself. Per deploy, a note in `pm-notes` holds the build name, version, commit, deploy date and a yes or no. The Product Manager is its only reader. It is deleted when the 30-day window closes. It holds no engineer's name, so its basis is not personal data (PDC-07).

## constraints

- Read-only: the reply changes nothing in the service.
- No new storage in the service: the values come from build metadata set at build time.
- No change to authentication. Access stays as it is today.
- The existing health check is unchanged (REQ-04).

## non-goals

- Metrics, dashboards and uptime history.
- A sign-in or per-caller access on the reply (REQ-05, PDC-02).
- Any change to the existing health check (REQ-04).
- Any change to the build to store values anywhere new.
- Adjacent lines: INIT-MANDATE-009 shares the service. Its line "no sign-in beyond what exists" stands: this PRD adds no sign-in and no storage in the service (the per-deploy note sits in `pm-notes`, PDC-07). Route naming is left to the spec for both features. INIT-MANDATE-001 touches `fx-web` and `fx-api`, not this service; no line of it is touched.

## assumptions

| ID | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | The build of `mandate-sandbox-svc` can carry its git commit and version at build time (the kill assumption; nobody has checked it). | none (a checkable fact; the build team checks it) | REQ-01, REQ-02 | The reply cannot report a commit. The PM is asked again whether to take the deploy-record shape (PDC-01, option C) or stop. Kill-shaped. | `mandate-sandbox-devs`, at the prd gate | open |
| ASM-02 | On-call engineers can reach `mandate-sandbox-svc` from where they confirm a deploy, so the one-request check needs no host access (the brief's success line depends on it). | assumed (nobody has observed it; only a deploy can show it) | REQ-01, REQ-05 | The success measure fails at the first deploy that needs host access (PDC-04). Not shape-killing. | PM, at release | open |
| ASM-03 | The team's deploy record can hold a per-deploy yes or no, so the `pm-notes` note (PDC-07) is not needed. This is the red-team's assumption for the rival shape; its test was dropped at the loop cap (PDC-10). | none (a checkable fact nobody checked) | none (PDC-07 rests on it untested) | The `pm-notes` note stands as chosen in PDC-07. Not shape-killing. | PM, at spike | open |

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Which shape does the job | A read-only reply on the service; B add to `GET /health`; C deploy record | A | Only the running service can say which build it runs; A needs no new storage and no sign-in change; B changes a response callers may depend on | outline, "Which shape does the job?" |
| PDC-02 | Who may see the name, version and commit | A anyone who can reach the service; B name and version only; C on-call only | A | The brief rules out an authentication change, so C is out; B drops the commit the success measure needs | outline, "Who may see the build's name, version and commit?" |
| PDC-03 | What counts as failed after release (kill) | A any deploy in its first 30 days gets a refused reply naming a missing commit or version; B two or more such deploys; C no runtime threshold | A | A missing commit or version is the failure the endpoint exists to prevent; the refusal is how it shows (PDC-06); one deploy shows the gap; C leaves nothing counted after release | outline, "What counts as failed after release?"; restated by readiness, see PDC-06 |
| PDC-04 | What counts as success | A every deploy in 30 days confirmed by the on-call engineer in one request without host access, counted by hand; B at least 80% of deploys; C the PM's own number | A | The brief's success line is exactly that; B would accept deploys that still need host access | outline, "What counts as success, and where is the count kept?" |
| PDC-05 | What the reply shows when a value is missing | A refuse and name the missing value; B show a blank field | A | A blank hides the gap PDC-03 counts; a missing value becomes a refusal that names it | write-prd (follows PDC-03; no new owner choice) |
| PDC-06 | Whether a refused reply counts as a failed deploy | A a refused reply naming a missing commit or version counts as failed under PDC-03; B a blank field counts as failed; C a refused reply is not counted | A | The refusal is the observable form of the gap PDC-03 counts; under PDC-05 an empty answer never happens, so the kill line could not fire without A | readiness, "When a build has no commit or version, does a refused reply count as a failed deploy?" |
| PDC-07 | What the per-deploy note in `pm-notes` holds, who sees it, and how long it is kept | A build name, version, commit, deploy date and a yes or no; the Product Manager only; deleted when the 30-day window closes; B the same plus the confirming engineer's name, kept for the life of the initiative; C no per-deploy note, one total at the end | A | Keeps only what the success count reads, for only as long as the window runs; a name would make the basis personal and keep it longer than the measure needs | readiness, "What does the per-deploy success note in pm-notes hold, who sees it, and how long is it kept?" |
| PDC-08 | Who can see the per-deploy note in `pm-notes` | A the Product Manager only; B the Product Manager and the on-call team; C no per-deploy note | A | Only the success count reads the note, and only the Product Manager keeps it; the on-call team has no need to read a note that holds no name | readiness, "What does the per-deploy success note in pm-notes hold, who sees it, and how long is it kept?" |
| PDC-09 | Whether to draft a rival shape before promote | A draft a rival: a deploy-record shape, no `pm-notes` note, the PM counts from the record; B promote without one; C strip the outline citations, then promote | A | Red-team verdict RIVAL (round 3): the `pm-notes` note is one more data flow and PM-only exposure, and the rival was the only check on whether it is needed. The Senior PM's condition (MAN-385): the rival must show its record is no wider than the Product Manager only. The rival was drafted and not promoted; its test is dropped at PDC-10 | readiness, "Draft the rival, or promote without one?" (kind red-team-skip) |
| PDC-10 | What happens at the PRD loop cap (round 5) | A accept: promote the chosen shape now, V5 recorded as an accepted risk; B extend once; C reshape the outline, round count restarts; D stop and split the item | A | Senior PM (MAN-393): the chosen shape is handover yes; the rival's blocking fact (ASM-03, the deploy-record owner and read restriction) is a domain fact no revise round or outline reshape can supply. Accepted risk: V5 (should-fix), the Source column cites the outline and readiness papers; no effect on what is built. The rival test is dropped and the `pm-notes` note is accepted untested (ASM-03) | readiness, "Escalate INIT-MANDATE-901 at the PRD loop cap (round 5)" (kind prd-escalation) |
| PDC-11 | Which candidate is promoted to the PRD gate | A candidate 1, the read-only reply with the `pm-notes` note; B the rival shape | A | Readiness recommended promote of candidate 1, handover yes; the PM chose it (PDC-10) | promote, the PM's named candidate 1 |

Challenge:

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job, stated without the brief's word "endpoint"; shapes in § job |
| C2 Why now | settled | No trigger in the brief; harm is low and falls on on-call engineers (§ why-now) |
| C3 Solution vs job fork | asked | Three shapes; PDC-01 chose A |
| C4 Actors can act | asked | Anyone who can reach the service reads the values; PDC-02 chose A |
| C5 Non-goals and adjacent PRDs | settled | Only INIT-MANDATE-009 shares the service; its line stands (§ non-goals) |
| C6 Kill assumption | asked | Failed if any deploy in 30 days gets a refused reply naming a missing value (PDC-03, restated by PDC-06); the build fact is ASM-01, confirmed at the prd gate |
| C7 Success measurable | asked | Every deploy in 30 days, one request, counted by hand (PDC-04); where the note sits is PDC-07 |

## seams

| Actor | Repo | What they own |
|---|---|---|
| Team that builds `mandate-sandbox-svc` (`mandate-sandbox-devs`) | `drivestream-lab/mandate-sandbox-svc` | Sets the commit and version at build time (ASM-01) |
| Service team | `drivestream-lab/mandate-sandbox-svc` | Builds the reply and the refusal; the spec names its route and fields |
| Platform engineer on call | none | Asks the reply and confirms the running build |
| Product Manager | `pm-notes` | Keeps the per-deploy note and reads it (PDC-07) |

## open-questions

None that would make the spec guess a user-visible outcome. The route and field names belong to the spec, as for INIT-MANDATE-009. ASM-01 is the open fact that decides the shape; it is not a question for the PM.

## manifest

```json
{
  "id": "INIT-MANDATE-901", "candidate": null, "supersedes": null,
  "read": [
    "prayog-skills/skills/write-prd/SKILL.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/delivery-contract.yaml",
    "docs/outline/INIT-MANDATE-901.md",
    "docs/prd/INIT-MANDATE-901/1.md",
    "docs/readiness/INIT-MANDATE-901/questions.md",
    "docs/readiness/INIT-MANDATE-901/report.md",
    "docs/prd/INIT-MANDATE-009.md"
  ],
  "outline_questions": ["Q1", "Q2", "Q3", "Q4"],
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["JRN-01"]},
      {"id": "CAP-02", "journeys": ["JRN-02"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["JRN-01"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "unit", "journeys": ["JRN-01"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "unit", "journeys": ["JRN-01"]},
      {"id": "REQ-04", "cap": "CAP-02", "evidence": "unit", "journeys": ["JRN-02"]},
      {"id": "REQ-05", "cap": "CAP-02", "evidence": "inspection", "journeys": ["JRN-02"]}
    ],
    "journeys": ["JRN-01", "JRN-02"],
    "contracts": [],
    "open_questions": []
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-02",
      "empty": "REQ-02",
      "unavailable": "n/a: when the service is down no route answers, as the existing health check does",
      "waiting": "n/a: the reply is immediate, with no waiting state",
      "repeat": "REQ-03",
      "unauthorized": "n/a: no sign-in exists; access stays as PDC-02 sets it",
      "partial": "REQ-02"
    },
    "CAP-02": {
      "error": "n/a: the health check takes no input",
      "empty": "n/a: the health check always replies ok",
      "unavailable": "n/a: a down service answers nothing, as the existing health check does",
      "waiting": "n/a: the health check replies at once",
      "repeat": "REQ-04",
      "unauthorized": "REQ-05",
      "partial": "n/a: the health check replies with one word"
    }
  },
  "success": {"counted_by": "actor", "counted": "deploys confirmed by the on-call engineer in one request without host access", "threshold": "every deploy in the window", "window": "first 30 days after release", "lands_in": "pm-notes"},
  "data_flows": [
    {"data": "build name, version, commit, deploy date and a yes or no, one note per deploy", "from": "platform engineer on call", "to": "server-store", "who_can_see": "Product Manager only", "retention": "deleted when the 30-day window closes", "basis": "not-personal", "decision": "PDC-07"}
  ],
  "untrusted_input": [],
  "nfr": {"areas": {"security": "specified", "reliability": "specified", "performance": "n/a", "observability": "n/a", "privacy": "specified", "migration": "specified", "rollback": "specified", "operations": "specified"}},
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "no sign-in beyond what exists", "effect": "stands"}
  ],
  "exposures": [
    {"what": "service name, version and git commit of the running build", "who": "anyone who can reach mandate-sandbox-svc, not only on-call engineers", "decision": "PDC-02"},
    {"what": "build name, version, commit, deploy date and a yes or no, per deploy, in the pm-notes note", "who": "Product Manager only", "decision": "PDC-08"}
  ],
  "assumptions": [
    {"id": "ASM-01", "evidence": "none", "kills_shape": true, "dependent_reqs": ["REQ-01", "REQ-02"],
     "confirm_by": {"who": "mandate-sandbox-devs", "stage": "prd-gate"}, "status": "open"},
    {"id": "ASM-02", "evidence": "assumed", "kills_shape": false, "dependent_reqs": ["REQ-01", "REQ-05"],
     "confirm_by": {"who": "PM", "stage": "release"}, "status": "open"},
    {"id": "ASM-03", "evidence": "none", "kills_shape": false, "dependent_reqs": [],
     "confirm_by": {"who": "PM", "stage": "spike"}, "status": "open"}
  ],
  "decisions": [
    {"id": "PDC-01", "kind": "shape", "source_stage": "outline", "q": "Q1"},
    {"id": "PDC-02", "kind": "exposure", "source_stage": "outline", "q": "Q2"},
    {"id": "PDC-03", "kind": "success", "source_stage": "outline", "q": "Q3"},
    {"id": "PDC-04", "kind": "success", "source_stage": "outline", "q": "Q4"},
    {"id": "PDC-05", "kind": "user-visible", "source_stage": "write-prd"},
    {"id": "PDC-06", "kind": "success", "source_stage": "readiness", "q": "Q1"},
    {"id": "PDC-07", "kind": "data-flow", "source_stage": "readiness", "q": "Q2"},
    {"id": "PDC-08", "kind": "exposure", "source_stage": "readiness", "q": "Q2"},
    {"id": "PDC-09", "kind": "red-team-skip", "source_stage": "readiness", "q": "Q3"},
    {"id": "PDC-10", "kind": "prd-escalation", "source_stage": "readiness", "q": "Q7"},
    {"id": "PDC-11", "kind": "promote", "source_stage": "promote"}
  ],
  "challenge": {"C1": "settled", "C2": "settled", "C3": "asked", "C4": "asked",
                "C5": "settled", "C6": "asked", "C7": "asked"},
  "promote": {"q": "Q7", "chosen_n": 1, "readiness_recommended": 1,
              "why": "Answer: A. Accept candidate 1 and promote it to the PRD gate, with V5 recorded as an accepted risk. The rival's blocking fact (ASM-03) is a domain fact no revise round or outline reshape can supply.",
              "answers": []},
  "handoff": {"stage": "write-prd", "outcome": "promoted", "next": "prd-pr-action",
              "forge": {"title": "prd: INIT-MANDATE-901", "body-from": "docs/prd/INIT-MANDATE-901.md",
                        "includable": ["docs/prd/INIT-MANDATE-901.md", "docs/readiness/INIT-MANDATE-901/report.md", "docs/readiness/INIT-MANDATE-901/questions.md"]}}
}
```
