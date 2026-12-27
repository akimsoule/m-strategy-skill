# The M. Strategy skill

Seven free Claude skills that test a business before you launch it — a method
distilled from the public videos of the TikTok creator **@mister_strategies**
(business strategy, West and Central African context).

`skills/strategy-board` `skills/strategy-market` `skills/strategy-commitment` `skills/strategy-offer` `skills/strategy-image` `skills/strategy-content` `skills/strategy-deal`

One of them is your board of directors: four members, each applying one lens
from the method — how many sellers a market can feed, whether a business is a
soul exchange, why the product is you, and the Dior trap of pricing beyond
your customers' reach. The others go deeper on each lens, plus offer design,
image audits, a content playbook and deal innovation.

Free, MIT, no signup, no API key, nothing to connect.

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

Claude Code namespaces plugin skills, so installed as a plugin they show up
as `/m-strategy-skill:strategy-board` and so on. Copy the folders instead if
you want plain `/strategy-board`:

```bash
git clone https://github.com/akimsoule/m-strategy-skill.git
cp -r m-strategy-skill/skills/strategy-* ~/.claude/skills/
```

Project-local instead of global: copy the same folders into your repo's
`.claude/skills/`. No Claude Code at all? Paste any single `SKILL.md` at the
top of a chat and it runs as a mode. You lose the sub-agents, but the method
works.

## The seven

| command | job | what it does |
|---|---|---|
| `/strategy-board` | Board of Directors | Four members — Market, Commitment, You, Price — each a sub-agent applying one lens of the method, score the idea, name what would kill it and vote go, go if, or pass. |
| `/strategy-market` | Market Analyst | Counts sellers vs buyers, estimates the sector's carrying capacity ("the magic number"), and finds the three openings: succession, absorption, adjacency. |
| `/strategy-commitment` | Founder Check | Interviews the founder on all-in vs side business, passion vs money, and prices the real exchange — verdict: ready, ready with conditions, or not ready. |
| `/strategy-offer` | Offer Designer | Builds the offer customers say yes to: the recurring pain, the counted bundle, the anchor price, the subscription mechanic. |
| `/strategy-image` | Image Auditor | Draws the circle of real buyers vs the claimed image, runs five checks, catches the Dior trap, and proposes the smallest realignment. |
| `/strategy-content` | Content Strategist | The TikTok/social playbook: platform-as-machine, account named after the product, hook in the first second, entertain first sell inside, humor as distribution. |
| `/strategy-deal` | Deal Architect | Finds incumbents whose billing, enforcement, distribution or legitimacy can carry the product, and designs the three-way-win pilot. |

## How they fit together

```
board -> market -> commitment -> offer -> image -> content -> deal
```

Start with `/strategy-board` on a new idea: it writes `strategy/idea.md`,
convenes the four lenses and produces `strategy/board.md` with a vote and a
checklist. Every later skill reads whatever is already in `strategy/` — they
can also run standalone.

## Attribution

These skills distill the **public method** of the TikTok creator
`@mister_strategies` — his recurring arguments about market capacity,
commitment, personal branding, pricing, content and deal-making, gathered
from his public videos and adapted into reusable workflows.

They are not him, they do not speak for him, and they do not claim his
endorsement. Apply the method, not the man.

## License

MIT — see [LICENSE](LICENSE).
