question: Does a refused sign leave the pull request as it was?
scenario: the check fails after the holder signed
example: the label and the Approve are taken back and the pull request stays ready
recommendation: A, because a ready pull request is what the contract opens
options:
  - id: A
    text: leave it ready
    pros: one state to reason about
    cons: a later sign must check again
  - id: B
    text: convert it back to draft
    pros: it looks unfinished
    cons: the contract opens ready pull requests and refuses a draft
raiser: product-manager
blocks: true
answer: "A, with other words"
round: 1
