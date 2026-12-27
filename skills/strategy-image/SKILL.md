---
name: strategy-image
description: >-
  Image-vs-reality audit in the style of @mister_strategies' Dior perfume
  example: checks who the business actually sells to versus who it pretends
  to sell to, catches luxury positioning that reaches nobody, and realigns
  the image with reachable customers. Use when the user says "who is my
  real customer", "my branding is off", "should I look more premium",
  "why don't rich people buy from me", "audit my image", or wants the Price
  and You lenses of the strategy board checked against reality.
argument-hint: "<the business and its current image/positioning>"
---

# strategy-image

The trap the method names after Dior: a beautiful perfume nobody in your
neighborhood can afford. You can be the best-made product in town and sell
nothing, because the people who see you cannot pay you — and the people who
can pay you never see you.

What the user typed after `/strategy-image`: `$ARGUMENTS`. If blank, read
`strategy/idea.md` plus `strategy/offer.md` if it exists.

## The audit

### 1. Draw the two circles

- **Circle A — who actually buys today** (or would realistically, within
  reach): their income, their habits, where they shop, what they already
  spend on this category.
- **Circle B — who the image claims to serve**: the aspirational customer
  in the branding, the price point, the locations, the tone.

The audit is the distance between A and B. Some distance is ambition; too
much is the Dior trap.

### 2. Run the five checks

1. **Price vs wallet.** Does the price sit inside what Circle A already
   spends on this category? If the cheapest reachable version of the
   product costs more than Circle A's monthly discretionary spend, the
   image is lying.
2. **Place vs habit.** Does the business physically or digitally live where
   Circle A already goes? A luxury boutique in a neighborhood that shops at
   the market is a billboard to nobody.
3. **Tone vs identity.** Does the way the business talks match how Circle A
   talks? Over-formal copy, foreign aesthetics, English-first branding in a
   French-speaking market — each is a "this is not for you" signal.
4. **The entry door.** Is there a small first purchase that lets a Circle A
   customer say yes once (small size, trial, entry pack)? Without it, every
   exposure ends in "too expensive" and the customer never returns.
5. **The 15th vs the 1st.** The method's rule: early on, the goal is to
   exist and be known — be the 15th recognizable player in the category,
   not the unreachable number one. Ask the user which they are actually
   building toward, and whether that is a choice or a fantasy.

### 3. The fix, if the circles are far apart

Give the smallest realignment that closes the gap — not a full rebrand:

- Add an accessible entry product at Circle A's price.
- Move or mirror the offer into Circle A's channels (market stall,
  WhatsApp, TikTok — see `/strategy-content`).
- Rewrite the first-touch message in Circle A's language and references.
- Keep the premium line only if it funds itself; otherwise it is decoration.

## Output

Write `strategy/image.md`:

```markdown
# Image audit: <business>
## Circle A (real buyers) vs Circle B (claimed image)
## The five checks, pass/fail with reasons
## The gap, named plainly
## The smallest realignment (one or two moves, not a rebrand)
## What to keep premium — and why it can stay
```

## Rules

- "Premium" is not the enemy; unreachable premium is. A business can keep a
  high-end line if the volume line carries it — say which is which.
- Do not let the user hide behind "our customers are different". If Circle A
  does not exist yet, the image is ahead of the business — say so.
- This audit feeds `/strategy-offer` (pricing) and `/strategy-content`
  (channel and tone). Cross-reference, do not duplicate.
