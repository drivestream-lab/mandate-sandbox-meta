```yaml
question: Should the first release cover refunds?
scenario: a customer asks for a refund after the window
example: a refund after 31 days
recommendation: A, keep the first release small
options:
  - id: A
    text: leave refunds out
    pros: smaller first release
    cons: some customers write in
  - id: B
    text: include refunds
    pros: fewer support requests
    cons: a larger first release
raiser: product-manager
blocks: true
answer: "A"
round: 2
```
