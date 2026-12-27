---
name: strategy-market
description: >-
  Your market analyst. Estimates how many sellers a sector can feed before
  margins collapse, says whether it is saturated, and finds the openings: a
  business to take over, something genuinely new, or a less crowded sector next
  door. Use when the user says "is this market saturated", "there are too many
  competitors", "should I enter this sector", "how many competitors can this
  handle", "find a gap in my market", or wants the board's Market lens answered
  in depth.
argument-hint: "<the sector or business idea to analyze>"
---

# strategy-market

The board's Market lens, in depth. The question is not "how big is the market"
but "how many sellers can this market feed".

What the user typed after `/strategy-market`: `$ARGUMENTS`. If blank, read
`strategy/idea.md` (if missing, create it with Step 0 of `/strategy-board`).
Answer in the user's language.

## The method

### 1. Count the sellers, then the buyers

Estimate the real sellers where the user operates: stalls, WhatsApp sellers,
TikTok accounts, shops, informal producers. An order of magnitude is enough.
Then estimate the people who actually buy in this sector, not the population.

- Few sellers for many buyers: there is room. Also check why nobody took it.
- Balanced: entry is possible with a real difference.
- Too many sellers: margins are already falling, one more makes it worse.

### 2. Estimate the magic number

How many sellers before each one sells too little to live on?

```
sales per seller = the sector's purchases per month / number of sellers
```

Compare the result with the sales needed to cover fixed costs (see
`/strategy-offer`). State every assumption.

### 3. Look for the three openings

1. **Takeover.** A seller wants out: retiring, tired, moving. Taking over their
   customers, spot and suppliers saves years. First check their books, their
   debts and why they are leaving.
2. **Something new.** A product or service nobody offers opens a window, which
   closes when others copy it. Set a date in advance: if it has not caught on
   by then, stop.
3. **The sector next door.** It is short of sellers while yours overflows.
   Moving your skills there often beats cloning a saturated business.

### 4. Check the trend

Are customers arriving faster than sellers? Growth makes room even in a crowded
sector. A shrinking sector with many sellers is the worst combination.

## Output

Write `strategy/market.md`:

```markdown
# Market read: <sector>
## Sellers and buyers (estimates and assumptions)
## The magic number (and why)
## Verdict: room / crowded / saturated
## The openings: takeover / something new / next door
## What would change this read
## Open questions
```

## Rules

- Every number is an estimate: say so and show the reasoning.
- "The market is huge" is not an answer. "About 40 sellers for 2,000 weekly
  buyers at this price" is.
- With no official data, count by hand with the user: ask what they see, or
  send them to count for a day.
- End with a clear verdict. "It depends" without criteria is not one.
