---
name: strategy-offer
description: >-
  Your offer designer. Turns a product or service into an offer that is easy to
  accept and profitable: the recurring pain, a counted bundle, an honest
  reference price, a subscription or prepaid pack, then the margin and the
  break-even. Use when the user says "what price should I charge", "how should
  I package this", "design my offer", "make a subscription", "bundle my
  products", "why won't anyone buy my thing", "am I making money at this
  price", or wants the board's Price lens turned into a concrete offer.
argument-hint: "<the product or service to package>"
---

# strategy-offer

The board says whether to launch; this skill builds what you launch with. An
offer must be easy for the customer to accept AND leave money for the seller.

What the user typed after `/strategy-offer`: `$ARGUMENTS`. If blank, read
`strategy/idea.md`, then `strategy/board.md` and `strategy/market.md` if they
exist. Answer in the user's language.

## The method

### 1. Name the recurring pain, not the product

A laundry customer does not buy washed clothes, they buy back their Sundays.
Find what the product removes (time, effort, worry) or brings (looks, access)
and make that the headline. If the user can only describe the product, ask what
the customer gets out of it.

### 2. Work out the cost of one unit

Before any price. Add up materials, labor (including the founder's time),
packaging, delivery, mobile money fees, commissions and losses. An unknown cost
is asked for or estimated with the user, never silently.

### 3. Bundle into a counted pack

A service sold by the piece gets negotiated forever. A pack with a fixed total
is understood at a glance, makes volume predictable and ends the haggling over
each item.

An invented example, to replace with real numbers:

| | By the piece | Pack of 20 |
| --- | --- | --- |
| Customer price | 500 | 8,000 (400 each) |
| Cost to the seller | 250 | 5,000 |
| Left for the seller | 250 | 3,000 (150 each) |

The customer saves 2,000 and the seller still makes 3,000 per pack. At 4,000 a
pack, the seller would lose 1,000 on every sale: the more they sold, the more
they would lose.

### 4. Add a subscription if the need comes back

Weekly laundry, monthly delivery, daily commute: offer a subscription or a
prepaid pack. Set a clear cap and say **before the purchase** whether unused
items are lost or carried over. Work out the margin assuming the customer uses
everything: a subscription that only pays when customers forget it is fragile.

Two extras that cost little once grouped: pickup and delivery on a fixed day
for a small supplement, and a related service handled by a partner.

### 5. Show an honest reference price

Show the by-the-piece price really charged, then the pack price. The saving must
be real. Never inflate the reference price or invent a promotion: in a
neighborhood or a WhatsApp group, word gets around.

### 6. Check the margin and the break-even

```
margin per pack     = pack price - pack cost
packs to break even = monthly fixed costs / margin per pack (rounded up)
```

With 60,000 in fixed costs and a margin of 3,000, that is 20 packs a month. Run
the numbers in code if a tool allows it, otherwise lay them out line by line.
Then check:

- Is the margin positive? If not, the offer does not ship.
- Is that number of sales realistic (`strategy/market.md`) and doable in the
  hours available (`strategy/commitment.md`)?
- What happens to the margin if costs rise 20%?

### 7. Check the customer can pay

The price must fit what the customer already spends on this need. If the
affordable price is below cost, do not sell at a loss: shrink the pack, cut the
cost, change customer, or drop it. Say so plainly.

## Output

Write `strategy/offer.md`:

```markdown
# The offer: <name>
## The recurring pain (one sentence, in the customer's words)
## The pack (counted unit, total price, reference price)
## The mechanic (one-time / subscription / prepaid; cap and carry-over)
## The numbers (cost, margin, fixed costs, break-even, assumptions)
## Who it is for, precisely
## The first 30 days: how the first customers get in
## What would make this offer fail
```

For the first 30 days, prefer a **limited pre-sale**: announce a date, take for
example 10 orders reserved in advance, deliver, then move to 20 and add a day.
You produce what is already sold. When the product allows it, let the first
customers compose it: the choices they repeat become the range.

Then give the offer in one paragraph the user could say out loud, with the
margin and the break-even on a separate line.

## Rules

- One offer, in at most three sizes (small, medium, large), each with its own
  positive margin.
- A price has two limits: the cost below, the customer's wallet above.
- With no known cost, the offer stays a **draft** and the document says so.
- A deliberate loss (a sample, a first purchase) has a budget and an end date.
- For a service or a digital product, time spent is a cost.
