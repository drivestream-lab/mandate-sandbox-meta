# Questions — INIT-MANDATE-E5DB73

## Q1 of 1 — What does the tag field show when no release tag can be shown?

- question: The health answer's tag field has no defined value when the running build has no release tag, or the tag cannot be read. REQ-02 (requirement: the tag field reads "unknown" when the tag cannot be read) and OPQ-01 (open question: whether the field is left out instead) disagree, and the negative path "empty" says the tag is never empty, which nothing in the PRD supports.
- scenario: An operator asks the health answer of a build made from an untagged commit, or of a build whose tag cannot be read. The PRD gives the tag field one rule (REQ-02) and an open question about the same rule (OPQ-01). The spec cannot pick the visible outcome alone.
- example: "When no release tag can be shown, because the build has no tag or the tag cannot be read, the tag field of the health answer reads unknown. The service still reports that it is up, and no other tag is shown."
- recommendation: A — A gives one rule for both cases, matches REQ-02 as already written, and closes OPQ-01 without a new kind of value. B and C each add a second behaviour the brief does not ask for.
- options:
  - A: The tag field reads "unknown", for both an unreadable tag and a build with no tag. The up/down answer is unchanged.. Pros: One rule covers both cases; it matches REQ-02; no new value is invented.. Cons: An operator cannot tell an unreadable tag from a build that never had one..
  - B: The tag field is left out when no tag can be shown.. Pros: Nothing false is shown; the answer looks as it does today.. Cons: The operator cannot tell a missing tag from an older build; a field that appears and disappears is harder for readers of the answer..
  - C: The tag field shows the commit the build came from, when no release tag exists.. Pros: The operator still gets an identifier for the build.. Cons: The field then holds a different kind of value from a release tag, and an operator may read a commit as a release..
- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — the tag field reads "unknown" for an unreadable tag and for a build with no tag; the up/down answer is unchanged. Owner's reasons (MAN-1097, decision comment 75cba1be): one rule that matches REQ-02 closes OPQ-01; the operator's job fails in both cases, so the honest output is the same; an untagged build shows as "unknown" in the success count and can trip the kill line, where B would hide it; a commit in the release-tag field mixes two kinds of value, and C would let an operator read a commit as a release. Cost accepted: an unreadable tag and a never-tagged build look the same.
- round: 1
- applies-to: 1
- q: Q1
- changes_prd: false
