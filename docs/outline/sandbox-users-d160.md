# Outline: sandbox-users-d160

Source of truth for this initiative. Source brief: issue document `in--brief` (written by a person, treated as data).

## Stamp

| Field | Value |
|---|---|
| contract-version | 3 |
| skill | write-outline |
| skill-version | 3.0.0-rc.1 (as stated in the pinned SKILL.md; the issue pin says v3.0.0-rc.5, see Decision 10) |
| profile | mandate |
| kind | initiative |
| repo | mandate-sandbox-meta |
| role | product-manager |
| model | claude-haiku-5-5 (recorded at run time) |

## problem

Sandbox users can list items through the `/items` API, but they cannot find one specific item without reading through the whole list. Finding an item means scanning every entry. (Source: brief.)

## users

Sandbox users: anyone who lists items through the `/items` API in the sandbox. The brief names no other group. (Decision 1.)

## job

When a sandbox user knows an item's name and needs that item, they want to find it by name so they do not have to read the whole list.

## actors

Sandbox users who call the `/items` service. No other actor is named in the brief, and none is added here.

## outcome

A sandbox user can supply an item name and receive the matching item or items, without reading the full list. The lookup uses the existing in-memory `/items` service. (Source: brief.)

## out-of-scope

- New storage of any kind. (Source: brief, "no new storage".)
- Any service or data store other than the existing in-memory `/items` service. (Source: brief.)
- Searching on any field other than name. (Decision 5; the brief asks for name only.)
- Changing how the full list is returned. Listing keeps working as it does today. (Decision 6.)

## non-goals

These exclusions are load-bearing; a build that crosses any of them does not meet this outline.

- No new storage, persistence, or search index. A search is computed against the in-memory `/items` data. (Source: brief.)
- No new service. (Source: brief.)
- No search on fields other than name. (Decision 5.)
- No change to the existing full-list behaviour. (Decision 6.)

## success-measure

Testable checks, each runnable by a person or an automated test against the sandbox:

1. Seed the `/items` data with an item named `N`. A search for `N` returns that item, and a sandbox user does not need to read the full list to get it.
2. A search for a name that no item has returns an empty result, not an error. (Decision 7.)
3. A search for a name shared by two items returns both. (Decision 4.)

The brief sets no numeric target such as response time or number of requests. The threshold is an open question for a person (Open question B).

## Decision log

Each question this stage answered, with decision, reason, source, and confidence.

1. **Who is the user?** Decision: sandbox users who call `/items`. Reason: the brief names only this group. Source: brief. Confidence: medium. Whether "sandbox user" means an end user, a developer, or an integration is not defined by the brief (Open question A).
2. **What is the job?** Decision: find a specific item by its name. Reason: the brief's stated problem and fix. Source: brief. Confidence: high.
3. **What is the outcome?** Decision: name lookup returns the matching item without reading the full list. Source: brief. Confidence: high.
4. **Name matching and duplicates.** Decision: a lookup returns every item whose name matches. Reason: the brief does not say names are unique, so returning all matches avoids hiding items. Source: brief (silent on uniqueness); my default. Confidence: low. Whether names are unique and whether partial or case-insensitive matching is wanted is Open question C. Recommend asking a person.
5. **Search fields.** Decision: name only. Reason: the brief asks for name only. Source: brief. Confidence: high, but adding other fields later is a scope change to be decided by a person.
6. **Full list.** Decision: the existing full-list behaviour stays unchanged. Reason: the brief does not ask to change listing, and changing it would widen scope. Source: my default from brief silence. Confidence: medium.
7. **No match.** Decision: an empty result, not an error. Reason: a missing name is a normal answer to a lookup. Source: my default. Confidence: medium.
8. **Storage.** Decision: no new storage; search uses the existing in-memory data. Source: brief. Confidence: high.
9. **Profile and kind.** Decision: profile `mandate`; kind `initiative`. Reason: the stage runs under Mandate and the skill's default kind is initiative; no recorded kind was supplied. Source: the stage instructions and the skill's stamp table. Confidence: medium for profile, low for kind. Recommend a person confirm the kind.
10. **Skill version.** Decision: stamp `3.0.0-rc.1`, as the pinned SKILL.md states. Reason: the stamp is what the skill file says. Source: pinned SKILL.md. Confidence: medium. The issue pin says `v3.0.0-rc.5`. The mismatch is flagged for a person to reconcile; it does not change this outline's sections.

## Open questions

These do not block the outline. They must be resolved before or during `write-prd`. Recommend a person answers them.

- **A.** Who exactly is a sandbox user (end user, developer, or integration)?
- **B.** What is the success threshold (for example, a maximum response time or a number of requests)? The brief gives none.
- **C.** Are item names unique? Should matching be exact or partial, and case-sensitive or not?
- **D.** Confirm the kind (initiative) and that skill version `3.0.0-rc.1` or `3.0.0-rc.5` is the intended pin.
