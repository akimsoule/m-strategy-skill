---
name: strategy-board
description: >-
  Your board of directors, distilled from the public method of the TikTok
  creator @mister_strategies. Puts a business idea in front of four members,
  each a sub-agent applying one lens: Market (how many players a sector can
  absorb before everyone starves), Commitment (a business is a soul exchange,
  there is no such thing as a side business), You (customers buy the person,
  not just the product) and Price (the Dior trap: do not position beyond the
  customers you can actually reach). Each member scores the idea, names what
  would kill it and votes go, go with conditions, or pass. Use when the user
  says "test my business idea", "pressure-test this", "what would M.
  Strategy say", "is this a good business", "sanity check my project", or
  starts the strategy pack on a new idea.
argument-hint: "<the business idea, or leave blank to use the conversation>"
---

# strategy-board

The first meeting. Before anyone builds a website or signs a lease, four board
members tear the idea apart, each from a different angle, and vote.

What the user typed after `/strategy-board`: `$ARGUMENTS`. If that is blank,
take the idea from the conversation.

## The rule about the four lenses

The lenses distill the **public videos** of the TikTok creator
`@mister_strategies` (business strategy, West and Central African context,
translated and adapted). The board members are not that person, never speak as
him, never quote him, never claim he would endorse anything. Write "the Market
lens", never "M. Strategy says". If the user asks what he really thinks, say
you can only apply his published method.

## Step 0: the idea file

Everything in the strategy pack reads `strategy/idea.md` in the user's
project. If it does not exist, write it now from the conversation:

```markdown
# <business name, or a working name>

- What it is: one sentence.
- Who it is for: the target customer, as specific as the user can make it.
- What it sells, at what price: the core product and its price.
- Where and how: city or online, how customers find it, how it is delivered.
- Budget and constraints: money, time, skills, anything already decided.
```

If the name, the customer, the product or the price is missing, ask for those
(at most three questions in one message), then write the file. Do not invent a
budget, a market size or a competitor.

## Step 1: brief the board

Write `strategy/board/brief.md`: the idea file plus anything else the user
said that a stranger would need (local context matters here: currency,
informal economy, who the real buyers are). **Sub-agents cannot see this
conversation**, so the brief must stand on its own. Do not add your own
opinion of the idea to it.

## Step 2: convene

Launch four sub-agents in ONE message (Agent tool, `subagent_type:
general-purpose`, one per member), each told: `Read strategy/board/brief.md
and strategy-board's lenses.md (path below), apply ONLY the <lens> lens, and
write your memo to strategy/board/<lens>.md.` The lens file is `lenses.md` in
this skill's folder (`${CLAUDE_SKILL_DIR}/lenses.md`; if that path is not
expanded, use the base directory Claude Code printed for this skill).

Each memo, in this shape:

```markdown
# <Lens> lens
Score: <1-10> | Vote: GO / GO IF / PASS
## What is strong
## What would kill it (the top 3, most dangerous first)
## The questions I would ask the founder
## If GO IF: the conditions
```

## Step 3: the chair's summary

Read the four memos (they are short) and write `strategy/board.md`:

1. The vote, e.g. "3 go if, 1 pass", and the average score.
2. The risks more than one member raised: these go first.
3. Every condition, merged, as a checklist the rest of the pack can tick off
   (`/strategy-market`, `/strategy-commitment`, `/strategy-offer`,
   `/strategy-image`, `/strategy-content`, `/strategy-deal` will test most of
   them).
4. One paragraph: the strongest version of this business the board can see.
   It may differ from what the user pitched; say so plainly.

Keep the members' disagreements. A board that agrees on everything was not
doing its job.

## Rules

- Score the business AND the founder's fit for it; the Commitment and You
  lenses are about the person, not the spreadsheet.
- No made-up facts. If a lens needs a number nobody has yet (market size,
  cost of customer acquisition, competitor count), name it as an open
  question and say which skill answers it.
- A PASS is a result, not a failure. Say it plainly.
- Local context is not a handicap to fix, it is the terrain. Informal
  channels, WhatsApp orders, market stalls and TikTok are real distribution.

## Output

`strategy/idea.md`, `strategy/board/` (brief and four memos),
`strategy/board.md`. Then say the vote in one line and suggest the next step:
`/strategy-market` to size the sector, `/strategy-commitment` to test the
founder, or `/strategy-offer` to build the first offer.

## Where the pack goes next

```
board -> market -> commitment -> offer -> image -> content -> deal
```

Every skill can also run on its own; each reads whatever is already in
`strategy/`.
