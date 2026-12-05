# Questions — INIT-MANDATE-008

## Q1 of 3 — Can the same name be added twice?

- question: When a tester adds an item whose name already exists, what happens?
- scenario: A tester repeats an add request, or two testers add "Blue mug". D-05 allows it, but its only reason is the brief's silence; what the tester sees in the list and in search changes with the answer.
- example: A tester adds 'Blue mug' twice. The service keeps two separate items with different ids; the list and a search for 'mug' show both, oldest first.
- recommendation: A — smallest behaviour, adds no rule beyond the brief, keeps retries harmless; B needs case and space rules for little gain in a sandbox; C hides data.
- options:
  - A: Allow duplicates, each its own item with its own id. Pros: repeated requests never fail; no new rule. Cons: list and search can show identical rows, told apart only by id and time.
  - B: Refuse a second item with the same name, with a message naming the name field. Pros: unique names, unambiguous search. Cons: a rule the brief did not ask for; retried adds fail; case and space rules needed.
  - C: Merge into the existing item. Pros: no duplicate rows. Cons: silently hides the second add; description handling unclear.
- raiser: product-manager
- blocks: true
- answer: A — Allow duplicates, each its own item with its own id.
- round: 1
- applies-to: 1

## Q2 of 3 — What does a search with blank text return?

- question: When a tester searches with blank text (nothing or only spaces), what is returned?
- scenario: A tester submits a search with no text. D-06 returns every item, but the brief only says "no match returns an empty list", so the blank case was a guess made for the PM.
- example: A tester searches with only spaces. The service returns all items, oldest first, exactly as the list does.
- recommendation: A — it follows from "name contains the text" and needs no extra error rule; B adds a refusal; C looks like no match when no text was sent.
- options:
  - A: Return every item, oldest first, same as the list. Pros: one predictable answer; no new rule. Cons: search and list overlap.
  - B: Refuse with a message that the search text is blank. Pros: catches a forgotten text; realistic error case. Cons: adds an error rule the brief did not ask for.
  - C: Return an empty list. Pros: no error path. Cons: looks like no match when no text was sent.
- raiser: product-manager
- blocks: false
- answer: A — Return every item, oldest first, same as the list.
- round: 1
- applies-to: 1
