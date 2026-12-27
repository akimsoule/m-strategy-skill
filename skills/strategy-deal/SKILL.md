---
name: strategy-deal
description: >-
  Your deal architect. Finds an established player (bank, mobile money
  operator, distributor, employer, school, public program) whose billing,
  credit, distribution or credibility can carry the product, and designs a
  pilot where all three parties win. Use when the user says "how do I finance
  my customers", "partner with a big company", "get my product distributed",
  "let customers pay in installments", "creative deal structure", or has a
  product that needs infrastructure they cannot build.
argument-hint: "<the product or service that needs a partner>"
---

# strategy-deal

Instead of fighting established players, plug into what they already own. The
model case: solar panels for homes, financed by a bank and repaid in small
amounts through the electricity bill. The home gets equipped with little
upfront, the bank uses an existing payment channel, and the utility keeps its
customers. It is a pattern to think with, not an existing agreement.

What the user typed after `/strategy-deal`: `$ARGUMENTS`. If blank, read
`strategy/idea.md`, and `strategy/offer.md` if it exists. Answer in the user's
language.

## The method

### 1. Name what is missing

Billing, credit, collection, distribution, trust, licensing, logistics. Be
specific: "distribution" is vague, "reaching 10,000 homes a month" is not.

### 2. Find who already owns it

For each need: who has it, and what do they want? The deal exists where the
product solves the partner's problem while the partner solves the user's.
Leads: banks and microfinance, mobile money operators, savings groups and
cooperatives, wholesalers and large shops, employers, schools, city councils,
NGOs, religious communities, complementary entrepreneurs.

### 3. Design the three-way win

For each possible partner:

- **What they bring**: billing, credit, shelf space, credibility.
- **What they gain**: a problem solved, revenue, less risk.
- **What can go wrong for them**: defaults, reputation, workload, and how the
  deal absorbs it (small pilot, capped exposure).
- **What the customer risks**: total cost, what happens if they pay late, how
  they can leave.

Look for the equivalent of "the bill": a flow that already collects money
regularly (airtime top-up, salary, membership dues, school fees).

### 4. Check the user still wins

Redo the margin from `/strategy-offer` with the partner's commission, the
payment delay and defaults. A partner who pays after 60 days can drain a small
business's cash even if every sale is profitable.

### 5. Start with a pilot

One neighborhood, one batch of customers, one payment cycle. Match the
installment to what the customer already pays, so it does not feel like an
extra cost. Define the success metric before approaching anyone.

## Output

Write `strategy/deal.md`:

```markdown
# Deal map: <product>
## What is missing
## Possible partners (3 to 5: what they have, what they want)
## The best structure (three winners)
## The numbers for the user (margin, payment delay, defaults)
## The pilot: size, duration, success metric
## The ask: the sentence to say to the partner
## What would kill this deal
```

## Rules

- If one party loses, the deal will not last.
- Do not ask for "a partnership": propose a pilot and its metric.
- Do not use cutting off water, power or wages as leverage against late payers.
  Plan for deferral, equipment return or a guarantee.
- Credit, insurance and collecting money are often regulated: have a
  professional check the local rules and the contract **before** taking money
  from the first pilot customer.
- Never claim a partner is interested without checking.
- If no partner fits, say so and explain why.
