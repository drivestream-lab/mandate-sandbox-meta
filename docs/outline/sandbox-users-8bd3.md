---
stamp:
  contract-version: 3
  skill: write-outline
  skill-version: 3.0.0-rc.1
  profile: mandate
  kind: initiative
  repo: mandate-sandbox-meta
  role: product-manager
  model: claude-haiku-5-5
---

# Outline: sandbox-users-8bd3 — Find an item by name

Source of record: the brief (work item 55294a5d-0ffc-4476-8ea8-92a5ad133496, Paperclip MAN-51). The item branch `lane/sandbox-users-8bd3` of `mandate-sandbox-meta` was not checked out in this workspace, so the brief is the only source used.

## Problem (job)

- Who is hurt: sandbox users who read items through the `/items` API.
- Job today: list items, then pick the one they need. Listing works. Finding one specific item does not: the user must scroll the whole list. (Brief.)

## Users (actors)

- Sandbox users, who call `/items` to read items. (Brief.)
- Not stated: whether these users are people or automated API clients. Both are assumed to have the same need. See Q1.

## Outcome

- A sandbox user who knows an item's name can get that item from `/items` without listing and scrolling the whole collection.
- Observable change: `/items` accepts a name search and returns the matching items. (Brief.)

## Non-goals (out-of-scope)

- No new storage. The change stays inside the existing in-memory `/items` service. (Brief.)
- No search by any field other than name. The brief asks for name only. (Brief; decision D3.)
- No change to what the existing list call returns. (Assumption A1; the brief is silent. Confidence medium.)
- No pagination, ranking, or fuzzy matching. The brief does not ask for them, so they are excluded until a person adds them. (Decision D4.)
- No change to who may call `/items`. (Assumption A2; the brief is silent. Confidence medium.)

## Success measure

Checks someone can run against the sandbox data:

1. Full-name lookup: for every known item name in the sandbox data, a name search for that full name returns that item. Target 100% of names tested (decision D5; proposed, not from the brief).
2. Partial-name lookup: a name search for a distinctive part of an item's name (case-insensitive) returns that item (decision D2).
3. No regression: for the same data, the existing list call returns the same items as before the change.

Business targets are not in the brief. Examples would be time to find an item or adoption by sandbox users. See Q2.

## Decisions

Each decision gives the reason, the source, and a confidence level. Low confidence means a person should confirm it.

- **D1. Enforcement profile is `mandate`.**
  - Reason: the request gives no profile, and the outline is the same artifact under either profile. The item branch is in `mandate-sandbox-meta`.
  - Source: issue MAN-51 (item branch line).
  - Confidence: medium.
- **D2. Name matching is case-insensitive substring.**
  - Reason: the job is to find an item the user half-remembers. Exact-only matching would fail that case. This is a product choice, not a technical one.
  - Source: brief ("find by name"); outline judgement.
  - Confidence: medium. Ask a person (Q3).
- **D3. Search covers name only.**
  - Reason: the brief names name only.
  - Source: brief.
  - Confidence: high.
- **D4. Pagination, ranking, and fuzzy matching are excluded.**
  - Reason: not requested. Excluding them keeps the outline to what the brief asks for.
  - Source: brief (absence); outline judgement.
  - Confidence: medium.
- **D5. Full-name lookup target is 100%.**
  - Reason: no business data was given. 100% is the strictest testable target and is easy to revise.
  - Source: outline judgement; no business data in brief.
  - Confidence: low. Ask a person (Q2).
- **D6. Kind is `initiative`.**
  - Reason: skill default; the brief describes one bounded change.
  - Source: skill stamp rule.
  - Confidence: medium.
- **D7. Stamp model is `claude-haiku-5-5`.**
  - Reason: the model that ran this skill, as the skill requires.
  - Source: run record.
  - Confidence: high.

## Assumptions

- A1. The existing list call keeps its current behaviour. (Confidence medium.)
- A2. Who may call `/items` does not change. (Confidence medium.)

## Open questions

- **Q1.** Are sandbox users people, automated API clients, or both? The answer matters only if the two groups need different things. Ask a person.
- **Q2.** What business measure should show this worked: time to find an item, adoption, or both? Ask a person.
- **Q3.** Should name matching be exact or substring, case-insensitive (D2)? Ask a person.
- **Q4.** What should a name search with no matches return: an empty list or a not-found response? The outline assumes an empty list. Ask a person.

## Consistency check

- The brief contains no contradictions. "Keep it to the existing in-memory `/items` service" is treated as a constraint, not a conflict.
- Required sections present: problem, users, outcome, out-of-scope, success-measure; golden job, actors, non-goals (each shown alongside its #50 alias).
