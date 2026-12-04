# Agent guide (drivestream-lab meta)

PM workspace for **drivestream-lab** (`mandate-sandbox-meta`).

<!-- launchpad:harness-start -->
## Harness (managed by launchpad — do not edit)

Installed under **`.harness/skills/<skill>/`** (hub) mirrored to **`.agents/skills/`** and **`.claude/skills/`**:

- Prayog PM bundle @ **v3.0.0-rc.6**: `/write-outline`, `/write-prd`, `/run-readiness`, `/triage-item`, `/sign-gate`, `/check-stale`, `/eval-skill`, `/review-learnings`, `/sync-tickets`, `/commit-workspace`, `/open-draft-pr`
- Walk: `/write-outline` → `/write-prd` → `/run-readiness` (PM, in a fresh chat; it asks the promote question) → `/write-prd` promote → `/sign-gate`. `/ground-prd` is on the service repo.
- Daily kinds: `/triage-item` then the kind graph (spike does not merge)

Pin record: [`.harness-pin.yaml`](.harness-pin.yaml) (`profile: meta-pm`).
Human walk: `prayog-skills/docs/guide.md`.

Re-sync after clone: `launchpad apply-harness --meta --apply`

### Delivery bootstrap

- Contract: **sdd-delivery/v3**
- Workflow: `prayog-skills/workflow.yaml`
- Pin record: `.harness-pin.yaml`
- Skill hub: `.harness/skills/`

When asked “what next?”, read the pinned workflow and the current PR. Do not
mutate git or GitHub unless the user authorizes it.

PM content skills only change the local workspace. Branch / commit / PR /
issue / merge happen via `/commit-workspace`, `/open-draft-pr` (ready PR), `/sync-tickets`.
PRD leaves `develop` at **initiative closure**. Last `/sign-gate` on a touched
repo drops walk-time papers. There is no `/purge`.
<!-- launchpad:harness-end -->

## Repository truth

- PRDs: `docs/prd/`
- Readiness reports: `docs/readiness/`
- Service ownership: `config/service-catalog*.yaml`
- Programme/harness configuration: `config/`

Product decisions must be committed into PRD artifacts. Engineering decisions
are routed to engineering. Check existing branches and PRs before proposing a
new initiative PR.
