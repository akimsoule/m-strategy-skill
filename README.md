# The M. Strategy skill

Seven Claude skills that test a business before you launch it, built for West
and Central African markets: WhatsApp orders, mobile money, market stalls,
TikTok. Free, MIT, no signup, no API key, nothing to connect.

`skills/strategy-board` `skills/strategy-market` `skills/strategy-commitment`
`skills/strategy-offer` `skills/strategy-image` `skills/strategy-content`
`skills/strategy-deal`

The skills are written in English and answer in your language.

## Install

Paste this repo link into Claude and say `install skill`:

```
https://github.com/akimsoule/m-strategy-skill

install skill
```

Or as a plugin, in Claude Code:

```
/plugin marketplace add akimsoule/m-strategy-skill
/plugin install m-strategy-skill@m-strategy-skill
```

Installed as a plugin, the commands show up as
`/m-strategy-skill:strategy-board` and so on. For plain `/strategy-board`, copy
the folders:

```bash
git clone https://github.com/akimsoule/m-strategy-skill.git
mkdir -p ~/.claude/skills
cp -r m-strategy-skill/skills/strategy-* ~/.claude/skills/
```

For one project only, copy them into its `.claude/skills/`. Without Claude Code,
paste a `SKILL.md` at the top of a chat (for the board, paste `lenses.md` too).
You lose the sub-agents, but the method works.

## The seven

| command | job | what it does |
| --- | --- | --- |
| `/strategy-board` | Board of Directors | Four lenses (Market, Commitment, You, Price), each a sub-agent, score the idea, name what would kill it and vote. |
| `/strategy-market` | Market Analyst | Counts sellers and buyers, estimates the saturation point, finds the openings. |
| `/strategy-commitment` | Founder Check | Time, experience, savings, dependents, motivation; picks a realistic pace. |
| `/strategy-offer` | Offer Designer | The pack, the price, the subscription, then the margin and the break-even. |
| `/strategy-image` | Image Auditor | Compares real buyers with the claimed image and proposes the smallest fix. |
| `/strategy-content` | Content Strategist | A 30-day plan for TikTok and social media, through to the sale. |
| `/strategy-deal` | Deal Architect | Finds an established partner and designs a pilot with three winners. |

## How to use it

```
board -> market -> commitment -> offer -> image -> content -> deal
```

Start with `/strategy-board` on a new idea. It writes `strategy/idea.md` in your
project; each later skill reads what the others wrote there. Any of them also
runs on its own.

[tests/prompts.md](tests/prompts.md) has example prompts with the expected
result.

## Fine print

**This is not the creator.** Part of the ideas is inspired by the public videos
of the TikTok creator `@mister_strategies`, reworded and adapted. He is not
involved in this project, has not endorsed it and is not responsible for it.
Other ideas are additions. [SOURCES.md](SOURCES.md) links each idea to its video
and flags the additions, including where this pack departs from the source.

**The numbers are only as good as the inputs.** Estimates are labeled as
estimates. Nothing replaces a few sales to real customers.

**Not financial, legal or tax advice.** Check costs, contracts and local rules
with a professional.

## Credit

The format of the pack (a board of lenses, skills that share a folder, this
README) is adapted from
[founder-skill](https://github.com/Jakeschincariol/founder-skill) by Jake
Schincariol, MIT.

## License

MIT, see [LICENSE](LICENSE).
