# Questions — INIT-MANDATE-891BD6

## Q1 of 2 — Untagged build in the health answer

- question: What does the health answer show in the tag field when a running build has no release tag?
- scenario: The candidate's negative path for the health-answer capability (CAP-01, "Show the running release tag in the health answer") says every running build carries a release tag. That rests on the assumption ASM-01 (the running service knows its own release tag at run time), which says only that the service knows its tag. It does not say every build carries one. A build made without a tag (for example a local or untagged build) is still a running build, and the spec would have to guess what the operator sees.
- example: A build made without a release tag shows the tag field with the value "untagged"; every other field of the health answer is unchanged. An operator who reads "untagged" knows the build is not tagged.
- recommendation: A — The operator can see that the build has no tag, and the answer's shape does not change. B hides the fact the job needs, and C changes the health result of a service that runs.
- options:
  - A: The tag field is present and shows an explicit "untagged" value. Pros: The operator can see the build has no tag; the answer keeps its shape. Cons: The wording of the marker is one more thing to settle.
  - B: The tag field is left out for an untagged build. Pros: No new value to define. Cons: The answer looks like today's answer, so an operator cannot tell the build is untagged.
  - C: The health answer reports the service as not healthy for an untagged build. Pros: An untagged build cannot pass as normal. Cons: A working service reads as failed, which the job does not ask for.
- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — The tag field is present and shows an explicit "untagged" value; every other field of the health answer is unchanged.
- round: 1
- applies-to: 1
- changes_prd: false

## Q2 of 2 — What count makes success and kill checkable?

- question: What count makes success and kill checkable?
- scenario: The candidate's success measure is "in every environment the service deploys to". The product decision PDC-03 (answered A in the outline: the brief's wording, no number) makes that a per-environment check, which requirement REQ-03 already states, not a count of operators reading the tag. The kill is "operators still ask which build runs after that release", with no count, so one ask and many asks both read as "still asking". The readiness bar needs a counted action of the actor and a threshold for both.
- example: Success: each operator in the walk-through reads the running release tag from the health answer on the first try, without help. Kill: any operator still asks which build runs after the release. The facilitator counts both in the walk-through notes.
- recommendation: B — It counts the operator's own action, sets the kill a threshold, and invents no number. A is better only if you have a real figure.
- options:
  - A: You supply a count and window for success and for kill (N of the operators who ask read the tag on the first try within one release; kill at M asks after it). Pros: A true operator outcome with a number. Cons: The number is not in the brief, so you must supply it.
  - B: Count the walk-through: each operator in the walk-through reads the tag on the first try without help (success); any operator still asking which build runs after the release (kill). Pros: A count of people, with no invented figure. Cons: A small panel; "every" and "any" rest on a few people.
  - C: Keep the brief's wording: the per-environment check (REQ-03) is the success test; kill as the brief says. Pros: Matches the answer already given; no invented figure. Cons: Success is an acceptance check, not an outcome measure; the readiness bar keeps failing it.
- raiser: product-manager
- blocks: true
- kind: success
- answer: B, sharpened — Success: each operator in the walk-through reads the running release tag from the health answer on the first try, without help, in each environment the service deploys to. Kill: any operator in the walk-through still asks which build runs after that release. Record: the facilitator writes counts only into pm-notes, with no operator names.
- round: 1
- applies-to: 1
- changes_prd: false
