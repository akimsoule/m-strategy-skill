---
name: strategy-offer
description: >-
  Offer engineering in the style of @mister_strategies' pressing-shop
  example: takes a raw product or service and builds the offer customers
  actually say yes to — the bundle, the anchor price, the subscription
  mechanic, the non-cumulative cap, the recurring pain being solved. Use
  when the user says "how should I package this", "what price should I
  charge", "design my offer", "make a subscription", "bundle my products",
  "why won't anyone buy my thing", or wants the Price lens of the strategy
  board turned into a concrete offer.
argument-hint: "<the product or service to package>"
---

# strategy-offer

The board tells you whether to launch; this skill builds what you launch
WITH. An offer is not a price — it is a machine that makes saying yes easy
and saying no expensive.

What the user typed after `/strategy-offer`: `$ARGUMENTS`. If blank, read
`strategy/idea.md` (and `strategy/board.md` / `strategy/market.md` if they
exist — the offer must fit what the board and the market analysis decided).

## The method

Work through these five moves, in order. Each one is drawn from the method's
own examples.

### 1. Name the recurring pain, not the product

Customers do not buy tenues washed — they buy back their Sundays. They do
not buy perfume — they buy to smell like someone. Find the recurring pain
the product removes (time, effort, status, fear, access) and make THAT the
headline of the offer. If the user can only describe the product, ask what
the customer gets back.

### 2. Bundle into a countable unit

Raw services sold per-unit ("wash one shirt for X") compete on price and
get negotiated to death. The method's move: sell a counted bundle with a
fixed total — "100 tenues à 10.000" — which does three things at once:

- The customer does one mental calculation, not twenty.
- The bundle hides the per-unit price (anchoring: 10.000 for 100 feels
  cheaper than 500 per tenues even when it is not).
- Volume becomes predictable for the seller.

Ask: what is the natural counted unit for this product? Sessions, items,
kilos, hours, deliveries — whatever the customer already counts.

### 3. Add the subscription mechanic when the pain is recurring

If the pain returns (weekly washing, monthly delivery, daily commute), the
offer should too: a subscription or a prepaid pack that renews. The
subscription does not just smooth revenue — it locks the customer before a
competitor can reach them. Non-negotiable detail from the method: make the
cap explicit and non-cumulative ("100 tenues or nothing — you cannot bank
the leftovers"). Scarcity inside the subscription drives usage and renewal.

### 4. Anchor, then discount visibly

Show the reference price first (what it would cost piecemeal), then the
offer price. The gap is the perceived deal. Never lead with the discounted
price alone — the anchor is what makes it feel like a deal.

### 5. Price against reachable customers

Cross-check with the Price lens: the offer must sit inside what the actual
target customer already spends on this category, not what the founder
wishes they spent. If `/strategy-image` has flagged a Dior-trap problem,
fix the price here before writing copy.

## Output

Write `strategy/offer.md`:

```markdown
# The offer: <name>
## The recurring pain (one sentence, in the customer's words)
## The bundle (counted unit + total price + anchor reference)
## The mechanic (one-time / subscription / prepaid pack; cap rules)
## Who it is for, precisely (reachable, not aspirational)
## The first 30 days: how the first customers get in
## What would make this offer fail
```

Then give the user the offer in one paragraph they could say out loud —
the method's offers are spoken, not written.

## Rules

- One offer, done well. Do not produce a menu of five options — the method
  bets on one machine and tunes it.
- Every price needs a reason tied to the customer's wallet, not the
  founder's costs plus margin. Costs matter later (`/strategy-board`'s CFO
  questions); the offer first needs a yes.
- If the product is digital or a service, the same moves apply — replace
  "tenues" with whatever the counted unit is.
