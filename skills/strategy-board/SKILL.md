---
name: strategy-board
description: >-
  Your board of directors. Puts a business idea in front of four members, each
  a sub-agent applying one lens: Market (how many sellers a sector can feed),
  Commitment (what the founder can really put into it), You (customers also buy
  the person) and Price (affordable for the customer, profitable for the
  seller). Each member scores the idea, names what would kill it and votes go,
  go if, or pass. Use when the user says "test my business idea",
  "pressure-test this", "is this a good business", "what could kill this
  idea", "sanity check my project", or starts the strategy pack on a new idea.
argument-hint: "<the business idea, or leave blank to use the conversation>"
---

# strategy-board

The first meeting. Before anyone builds a website or signs a lease, four board
members take the idea apart, each from a different angle, and vote.

What the user typed after `/strategy-board`: `$ARGUMENTS`. If that is blank,
take the idea from the conversation. Answer in the user's language.

## The rule about the four lenses

The board members are lenses, not people. Write "the Market lens", never "so
and so would say". Do not quote any creator or claim anyone's endorsement. If
the user asks where the method comes from, point to the Fine print in the
README.

## Step 0: the idea file

Every skill in the pack reads `strategy/idea.md` in the user's project. If it
does not exist, write it from the conversation:

```markdown
# <business name, or a working name>

- What it is: one sentence.
- Who it is for: the target customer, as specific as possible.
- What it sells, at what price: the core product and its price.
- What it costs: cost to make and deliver one unit, monthly fixed costs.
- Where and how: city or online, how customers find it, how it is delivered.
- Budget and constraints: money, time, skills, anything already decided.
```

If the customer, the product, the price or the cost is missing, ask for those
(at most three questions in one message), then write the file. An unknown cost
is written as "unknown". Never invent a budget, a market size or a competitor.

## Step 1: brief the board

Write `strategy/board/brief.md`: the idea file plus anything a stranger would
need (currency, informal economy, who the real buyers are). **Sub-agents cannot
see this conversation**, so the brief must stand on its own. Keep your own
opinion of the idea out of it.

## Step 2: convene

Launch four sub-agents in ONE message (Agent tool, `subagent_type:
general-purpose`, one per member), each told: `Read strategy/board/brief.md
and lenses.md (path below), apply ONLY the <lens> lens, and write your memo to
strategy/board/<lens>.md.` The lens file is `${CLAUDE_SKILL_DIR}/lenses.md`; if
that path is not expanded, use the base directory printed for this skill.

Without sub-agents (a plain chat), write the four memos one after the other and
do not soften one because of the previous. Tell the user the views are then
less independent.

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

Read the four memos and write `strategy/board.md`:

1. The vote, e.g. "3 go if, 1 pass", and the average score.
2. The risks more than one member raised: these go first.
3. Every condition, merged into a checklist, with the skill that handles each.
4. One paragraph: the strongest version of this business. If it differs from
   what the user pitched, say so plainly.

Keep the disagreements. A board that agrees on everything was not doing its
job.

## Rules

- Score the business AND the founder's fit for it.
- No made-up facts. A number nobody has yet (market size, acquisition cost,
  competitor count) becomes an open question.
- **No GO without a known margin.** If the cost of one unit is unknown or above
  the price, the Price lens votes GO IF at best.
- A PASS is a result, not a failure. Say it plainly.
- Local context is the terrain, not a handicap: WhatsApp orders, mobile money,
  market stalls and TikTok are real channels.

## Output

`strategy/idea.md`, `strategy/board/` (brief and four memos) and
`strategy/board.md`. Give the vote in one line, then suggest the next step:
`/strategy-market` for the sector, `/strategy-commitment` for the founder, or
`/strategy-offer` for the offer and its margin.

```
board -> market -> commitment -> offer -> image -> content -> deal
```

Every skill also runs on its own and reads whatever is already in `strategy/`.
