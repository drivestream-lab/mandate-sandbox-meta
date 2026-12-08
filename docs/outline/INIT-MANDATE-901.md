---
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.7
profile: mandate
kind: initiative
repo: drivestream-lab/mandate-sandbox-meta
role: product-manager
lane: pm
model: claude-haiku-5-5
---

# INIT-MANDATE-901 — Build identity endpoint for mandate-sandbox-svc

## problem

On-call platform engineers cannot confirm which build of `mandate-sandbox-svc` is running without logging into the host. The service exposes only `GET /health`, which returns `ok` (brief, "What exists today").

## users

- Platform engineer on call: checks which build is running after a deploy.
- Anyone who can reach `mandate-sandbox-svc`: can read the same values (exposure, Q2).

## actors

- Platform engineer on call: confirms the running build.
- Anyone who can reach `mandate-sandbox-svc` (not in the brief): reads the same values, because the endpoint sits behind today's access (Q2, answer A).
- The team that builds `mandate-sandbox-svc` (not in the brief): sets the commit and version at build time. A missing value fails the endpoint (Q3, and the parked fact in § manifest).

## outcome

After release, an on-call engineer gets the service name, version and git commit of the running build in one request, with no host access, no change to authentication and no new storage.

## job

Confirm, in one request and without host access, which build of `mandate-sandbox-svc` is running.

Shapes considered (Q1, answer A):

- A read-only endpoint on the service returns the name, version and commit (chosen). Only the running service can say which build it runs.
- Add the same fields to the existing `GET /health` response. Not chosen: it changes a response callers may depend on, and mixes "is it alive" with "which build".
- Deploy record: on-call reads the commit the pipeline recorded for each deploy. Not chosen: it shows what was deployed, not what is running.

## out-of-scope

Metrics, dashboards and uptime history (brief, "Out of scope").

## non-goals

- Read-only: the endpoint changes nothing in the service (brief, "Limits").
- No change to authentication. Access stays as it is today (brief, "Limits"; Q2).
- No new storage. The values come from build metadata baked in at build time (brief, "Limits").
- `GET /health` is unchanged (Q1, answer A).

## why-now

No trigger: the brief names no date or event that forces this now. Harm if nothing ships is low, and falls on on-call engineers, who keep logging into the host to confirm a build.

## success-measure

- Actor: platform engineer on call.
- Counted: each deploy in its first 30 days, confirmed by the on-call engineer in one request without host access (Q4, answer A).
- Threshold: every deploy in the window (Q4, answer A).
- Window: the first 30 days after release (Q4, answer A).
- Where the count lands: counted by hand, in a note per deploy. No new data flow in the service (Q4, answer A).

## kill-assumption

Fails if any deploy in its first 30 days answers with an empty commit or version (Q3, answer A).

Evidence status of the brief's main claim: assumed. Nobody has checked that the build can carry its commit and version at build time (brief, "Limits"). That is a checkable fact, so its owner, the team that builds `mandate-sandbox-svc` (mandate-sandbox-devs), confirms it before the PRD gate. If it is false, the shape falls back to the deploy record (C in Q1), and the PM is asked again before the PRD.

## adjacent

- `docs/prd/INIT-MANDATE-009.md`, constraints: "no sign-in beyond what exists". Effect: stands. INIT-MANDATE-901 adds no sign-in and no storage. Both features sit on `mandate-sandbox-svc`; route naming is left to the spec.
- `docs/prd/INIT-MANDATE-001.md` touches `fx-web` and `fx-api`, not `mandate-sandbox-svc`. No line touched.

## challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 Job, not solution | settled | One job, stated without the brief's word "endpoint"; shapes in § job |
| C2 Why now | settled | No trigger in the brief; harm low, to on-call engineers (§ why-now) |
| C3 Solution vs job fork | asked (Q1) | Three shapes; the PM chose A, the read-only endpoint |
| C4 Actors can act | asked (Q2) | Anyone who can reach the service reads the values; the PM chose A (accept) |
| C5 Non-goals and adjacent PRDs | settled | Only INIT-MANDATE-009 shares the service; its line "no sign-in beyond what exists" stands |
| C6 Kill assumption | asked (Q3) | Failed if any deploy in 30 days answers empty; the PM chose A; the build fact is parked to the PRD gate |
| C7 Success measurable | asked (Q4) | Every deploy in 30 days, one request, counted by hand; the PM chose A |

## questions

### Q1 — Which shape does the job? (checks: C3)

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Read-only endpoint on `mandate-sandbox-svc` returns name, version and commit | Answers from the running service; `GET /health` unchanged; matches the brief | One more route; route and shape left to the spec |
| B | Add name, version and commit to `GET /health` | No new route | Changes a response callers may depend on (not checked); mixes liveness with build identity |
| C | No build: on-call reads the commit the deploy pipeline recorded | Nothing to build | Shows what was deployed, not what runs; needs pipeline access; recording not checked |

Recommendation: A. Only the running service can say which build it runs, and A needs no new storage or authentication change.

**Answer (Senior Product Manager, MAN-373):** "A. Only the running service can report the build it runs, and a new read-only endpoint answers that without changing `GET /health` or the authentication the brief rules out."

### Q2 — Who may see the build's name, version and commit? (checks: C4)

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Anyone who can reach `mandate-sandbox-svc` reads the name, version and commit | Matches the brief; no authentication change | Every reader, not only on-call, sees the build and its commit |
| B | Name and version to anyone who can reach the service; commit left out | Smaller disclosure | Drops the commit the success measure needs |
| C | Restrict the endpoint to on-call engineers | Nothing shown beyond on-call | Needs an authentication change the brief rules out |

Recommendation: A. C needs a limit lifted first, and B drops the commit the job needs.

**Answer (Senior Product Manager, MAN-374):** "A. The brief rules out an auth change, so C is out; B drops the commit the success example needs; and `mandate-sandbox-svc` is a public repo (governance) with no stored data, so the version and commit reveal nothing the public repo doesn't already show."

The "public repo" reason is the PM's statement. This outline does not verify it against the service catalogue.

### Q3 — What counts as failed after release? (checks: C6)

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Failed if any deploy in its first 30 days answers with an empty commit or version | Strict; a build gap shows at the first deploy that hits it | One bad build fails the endpoint |
| B | Failed if two or more such deploys in 30 days | Tolerates one glitch | A broken build can pass one deploy unnoticed |
| C | No runtime threshold; the build fact is checked before the PRD gate | No runtime count | No signal after release if a later build stops carrying the values |

Recommendation: A. The commit and version are the whole job, so one deploy is enough to show the gap.

**Answer (Senior Product Manager, MAN-375):** "A. An empty commit or version is the failure the endpoint exists to prevent, and one deploy is enough to show it; B would let a broken build pass a deploy unnoticed, and C leaves nothing counted after release."

### Q4 — What counts as success, and where is the count kept? (checks: C7)

| | Choice | Pros | Cons |
|---|---|---|---|
| A | Every deploy in the first 30 days is confirmed by the on-call engineer in one request, without host access; counted by hand in a note per deploy | Matches the brief's success line exactly; one deploy that needs host access shows | One such deploy fails the measure |
| B | At least 80% of deploys in 30 days confirmed the same way; counted by hand | Tolerates one slip | Hides the deploy that needed host access |
| C | The PM's own threshold and window | Fits the team | Needs the PM's number |

Recommendation: A. The brief's success line is one request, without host access, every time a build is checked.

**Answer (Senior Product Manager, MAN-376):** "A. Success is every deploy in its first 30 days confirmed by the on-call engineer in one request without host access, counted by hand in a note per deploy. The brief's success line is exactly that, and B's 80% threshold would accept deploys that still need host access."

## manifest

```json
{
  "id": "INIT-MANDATE-901",
  "status": "complete",
  "read": [
    "brief",
    "docs/prd/INIT-MANDATE-001.md",
    "docs/prd/INIT-MANDATE-009.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {"name": "confirm-running-build", "actor": "platform engineer on call"}
  ],
  "shapes": [
    {"name": "read-only-endpoint", "jobs": ["confirm-running-build"], "verdict": "chosen", "q": "Q1"},
    {"name": "extend-health", "jobs": ["confirm-running-build"], "verdict": "not-chosen"},
    {"name": "deploy-record", "jobs": ["confirm-running-build"], "verdict": "not-chosen"}
  ],
  "adjacent": [
    {"prd": "INIT-MANDATE-009", "line": "no sign-in beyond what exists", "effect": "stands"}
  ],
  "exposures": [
    {"what": "service name, version and git commit of the running build", "who": "anyone who can reach mandate-sandbox-svc, not only on-call engineers", "q": "Q2"}
  ],
  "data_flows": [],
  "thresholds": [
    {"for": "kill", "value": "any deploy in its first 30 days answers with an empty commit or version", "q": "Q3"},
    {"for": "success", "value": "every deploy in the first 30 days confirmed in one request without host access; counted by hand in a note per deploy", "q": "Q4"}
  ],
  "parked": [
    {"check": "C6", "fact": "the build of mandate-sandbox-svc can carry its git commit and version at build time (the brief assumes it; nobody has checked)", "who": "mandate-sandbox-devs (team that builds mandate-sandbox-svc)", "by": "prd gate", "if_no": "the endpoint cannot report a commit; the PM is asked again whether to take the deploy-record shape or stop"}
  ],
  "challenge": {
    "C1": {"verdict": "settled"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q1"},
    "C4": {"verdict": "asked", "q": "Q2"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q3"},
    "C7": {"verdict": "asked", "q": "Q4"}
  },
  "questions": [
    {"id": "Q1", "checks": ["C3"], "question": "Which shape does the job?",
     "scenario": "After a deploy, an on-call engineer needs to know whether the running service is the expected build; only the running service or a deploy record can answer.",
     "options": [
       {"id": "A", "text": "Read-only endpoint on mandate-sandbox-svc returns name, version and commit", "pros": "answers from the running service; GET /health unchanged; matches the brief", "cons": "one more route; route and shape left to the spec"},
       {"id": "B", "text": "Add name, version and commit to GET /health", "pros": "no new route", "cons": "changes a response callers may depend on (not checked); mixes liveness with build identity"},
       {"id": "C", "text": "No build: on-call reads the commit the deploy pipeline recorded", "pros": "nothing to build", "cons": "shows what was deployed, not what runs; needs pipeline access; recording not checked"}
     ],
     "recommendation": "A — only the running service can say which build it runs; A needs no new storage or authentication change",
     "answer": "A — \"Only the running service can report the build it runs, and a new read-only endpoint answers that without changing GET /health or the authentication the brief rules out.\" (Senior Product Manager, MAN-373)"},
    {"id": "Q2", "checks": ["C4"], "question": "Who may see the build's name, version and commit?",
     "scenario": "The endpoint sits behind today's access, which has no sign-in; anyone who can reach the service could read the values, not only on-call engineers.",
     "options": [
       {"id": "A", "text": "Anyone who can reach mandate-sandbox-svc reads the name, version and commit", "pros": "matches the brief; no authentication change", "cons": "every reader, not only on-call, sees the build and its commit"},
       {"id": "B", "text": "Name and version to anyone who can reach the service; commit left out", "pros": "smaller disclosure", "cons": "drops the commit the success measure needs"},
       {"id": "C", "text": "Restrict the endpoint to on-call engineers", "pros": "nothing shown beyond on-call", "cons": "needs an authentication change the brief rules out"}
     ],
     "recommendation": "A — C needs a limit lifted first and B drops the commit the job needs",
     "answer": "A — \"The brief rules out an auth change, so C is out; B drops the commit the success example needs; and mandate-sandbox-svc is a public repo (governance) with no stored data, so the version and commit reveal nothing the public repo doesn't already show.\" (Senior Product Manager, MAN-374). The public-repo reason is the PM's statement and is not verified here."},
    {"id": "Q3", "checks": ["C6"], "question": "What counts as failed after release?",
     "scenario": "After release, a deploy whose endpoint answers with an empty commit or version gives on-call no answer; the kill threshold sets how many such deploys fail the endpoint.",
     "options": [
       {"id": "A", "text": "Failed if any deploy in its first 30 days answers with an empty commit or version", "pros": "strict; a build gap shows at the first deploy that hits it", "cons": "one bad build fails the endpoint"},
       {"id": "B", "text": "Failed if two or more such deploys in 30 days", "pros": "tolerates one glitch", "cons": "a broken build can pass one deploy unnoticed"},
       {"id": "C", "text": "No runtime threshold; the build fact is checked before the PRD gate", "pros": "no runtime count", "cons": "no signal after release if a later build stops carrying the values"}
     ],
     "recommendation": "A — the commit and version are the whole job, so one deploy is enough to show the gap",
     "answer": "A — \"An empty commit or version is the failure the endpoint exists to prevent, and one deploy is enough to show it; B would let a broken build pass a deploy unnoticed, and C leaves nothing counted after release.\" (Senior Product Manager, MAN-375)"},
    {"id": "Q4", "checks": ["C7"], "question": "What counts as success, and where is the count kept?",
     "scenario": "The brief's success is an on-call engineer confirming the running build in one request without host access; the count has to be kept by hand, since the brief rules out metrics and new storage.",
     "options": [
       {"id": "A", "text": "Every deploy in the first 30 days is confirmed by the on-call engineer in one request, without host access; counted by hand in a note per deploy", "pros": "matches the brief's success line exactly; one deploy that needs host access shows", "cons": "one such deploy fails the measure"},
       {"id": "B", "text": "At least 80% of deploys in 30 days confirmed the same way; counted by hand", "pros": "tolerates one slip", "cons": "hides the deploy that needed host access"},
       {"id": "C", "text": "The PM's own threshold and window", "pros": "fits the team", "cons": "needs the PM's number"}
     ],
     "recommendation": "A — the brief's success line is one request, without host access, every time a build is checked",
     "answer": "A — \"Success is every deploy in its first 30 days confirmed by the on-call engineer in one request without host access, counted by hand in a note per deploy. The brief's success line is exactly that, and B's 80% threshold would accept deploys that still need host access.\" (Senior Product Manager, MAN-376)"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
