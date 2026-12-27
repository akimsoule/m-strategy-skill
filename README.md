# m-strategy-skill

Sept skills Claude gratuits, en français, pour tester un business avant de le
lancer. Ils sont pensés pour les commerçants et entrepreneurs d'Afrique de
l'Ouest et centrale : vente sur WhatsApp, mobile money, marchés, TikTok.

Licence MIT, sans inscription ni clé d'API.

## Installation

Dans Claude Code, comme plugin :

```
/plugin marketplace add akimsoule/m-strategy-skill
/plugin install m-strategy-skill@m-strategy-skill
```

Les commandes s'appellent alors `/m-strategy-skill:strategy-board`, etc. Pour
avoir `/strategy-board` tout court, copier les dossiers :

```bash
git clone https://github.com/akimsoule/m-strategy-skill.git
mkdir -p ~/.claude/skills
cp -r m-strategy-skill/skills/strategy-* ~/.claude/skills/
```

Sans Claude Code : coller le contenu d'un `SKILL.md` au début d'une
conversation. La méthode marche, sans les sous-agents. Pour `strategy-board`,
coller aussi `lenses.md`.

## Les sept skills

| Commande | Rôle | Ce qu'il fait |
|---|---|---|
| `/strategy-board` | Conseil | Quatre angles (Marché, Engagement, Vous, Prix) notent l'idée, nomment ce qui la tuerait et votent. |
| `/strategy-market` | Marché | Compte vendeurs et acheteurs, estime le seuil de saturation, cherche les ouvertures. |
| `/strategy-commitment` | Fondateur | Temps, épargne, personnes à charge, motivation ; choisit un rythme réaliste. |
| `/strategy-offer` | Offre | Lot, prix, abonnement, puis marge et seuil de rentabilité. |
| `/strategy-image` | Image | Compare les vrais acheteurs à l'image visée, propose le plus petit ajustement. |
| `/strategy-content` | Contenu | Plan de 30 jours pour TikTok et les réseaux, jusqu'à l'achat. |
| `/strategy-deal` | Accords | Trouve un partenaire installé et conçoit un pilote à trois gagnants. |

```
board -> market -> commitment -> offer -> image -> content -> deal
```

Commencer par `/strategy-board` pour une nouvelle idée. Chaque skill lit ce qui
existe déjà dans `strategy/` et marche aussi seul.

## Limites

Ces skills aident à réfléchir. Les chiffres valent ce que valent les
estimations de départ, et rien ne remplace quelques ventes à de vrais clients.
Ils ne remplacent pas non plus un comptable, un juriste ou un conseiller
financier.

## Attribution

Une partie des idées s'inspire des vidéos publiques du créateur TikTok
`@mister_strategies`, reformulées et adaptées. D'autres sont des ajouts,
notamment le calcul de la marge et la prise en compte de l'épargne.
[SOURCES.md](SOURCES.md) relie chaque idée à sa vidéo et signale les ajouts,
y compris là où le pack s'écarte de la source.

Ce projet est indépendant : le créateur n'y participe pas, ne l'a pas approuvé
et n'est pas responsable de son contenu.

## Licence

MIT, voir [LICENSE](LICENSE).
