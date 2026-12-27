---
name: strategy-market
description: >-
  Sector-capacity analysis in the style of @mister_strategies' "plan
  anti-déficit": estimates how many sellers a market can absorb before
  everyone starves, spots saturation, finds succession and buyout openings,
  and maps adjacent sectors where demand exceeds supply. Use when the user
  says "is this market saturated", "how many competitors can this handle",
  "should I enter this sector", "find a gap in my market", "market size for
  my business", or wants the Market lens of the strategy board answered in
  depth.
argument-hint: "<the sector or business idea to analyze>"
---

# strategy-market

The board's Market lens, taken alone and taken seriously. The question is
never "how big is the market" — it is "how many sellers can this market feed
before they start eating each other".

What the user typed after `/strategy-market`: `$ARGUMENTS`. If blank, read
`strategy/idea.md` (create it first via `/strategy-board` Step 0 if missing).

## The method

### 1. Count the sellers, not the customers

Estimate the number of actual sellers in the sector where the user operates:
market stalls, WhatsApp sellers, TikTok shops, formal shops, informal
producers. Rough is fine — an order of magnitude beats a fantasy TAM.

Then estimate the customer base that actually buys in this sector (not the
population — the buyers). The ratio sellers/buyers tells you the pressure:

- Far fewer sellers than buyers can feed: room to enter, possibly a gap.
- Roughly matched: healthy; entry possible with differentiation.
- More sellers than buyers can feed: dilution. Everyone's margins are already
  shrinking; a new entrant makes it worse for themselves AND the incumbents.

### 2. Find the magic number

Reason about the sector's carrying capacity: how many sellers before prices
collapse or volumes per seller fall below survival? Use observed prices,
foot traffic, sell-through speed. There is no formula — argue it from what
the user can see, and say what you assumed.

### 3. Look for the three openings

The method's favorite moves, in order of safety:

1. **Succession.** An incumbent wants out — retiring, tired, broke, moving.
   Buying their customer base, their spot, their supplier relationships
   skips years of trust building. Ask the user: who in this sector looks
   ready to sell?
2. **Absorption.** A new entrant brings something genuinely new (a product
   nobody sells, a service nobody offers). They get a window — months, maybe
   a year or two — before they become part of the dilution problem. The
   window closes; move fast or don't bother.
3. **Adjacency.** The sector next door has too few players while yours has
   too many. The arbitrage is moving people and skills, not cloning a
   saturated business. (The canonical example from the method: too few
   farmers, too many bankers — move the young toward the empty field.)

### 4. Check the trend, not the snapshot

Is the sector growing (new customers appearing faster than sellers) or
stagnant? Growth creates room even in crowded sectors. A shrinking sector
with many sellers is the worst combination — say so plainly.

## Output

Write `strategy/market.md`:

```markdown
# Market read: <sector>
## Sellers vs buyers (your estimate, with assumptions)
## The magic number (and why)
## Verdict: room / crowded / saturated
## The openings: succession / absorption / adjacency — with names if the user knows them
## What would change this read
## Open questions for /strategy-board or the user
```

## Rules

- Every number is an estimate — label it as such and show the reasoning. A
  wrong number with visible logic beats a precise fantasy.
- "The market is huge" is not an answer. "There are ~40 sellers for ~2,000
  weekly buyers at this price point" is.
- If the user operates where formal data does not exist (informal markets,
  WhatsApp commerce), counting by hand is the method — do it with the user,
  ask them what they see.
- End with a clear verdict. "It depends" without criteria is not a verdict.
