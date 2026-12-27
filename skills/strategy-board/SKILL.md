---
name: strategy-board
description: >-
  Conseil d'administration pour tester une idée de business avant de la
  lancer. Quatre membres l'examinent, chacun avec un seul angle : Marché
  (combien de vendeurs le secteur peut nourrir), Engagement (ce que le
  fondateur peut vraiment y mettre), Vous (les clients achètent aussi la
  personne) et Prix (abordable pour le client, rentable pour le vendeur).
  Chacun note l'idée, nomme ce qui la tuerait et vote : go, go si, ou non.
  À utiliser quand l'utilisateur dit « teste mon idée de business », « est-ce
  que c'est un bon business », « challenge mon projet », « qu'est-ce qui peut
  faire échouer mon idée », « pressure-test this idea », ou démarre le pack
  strategy sur une nouvelle idée.
argument-hint: "<l'idée de business, ou vide pour reprendre la conversation>"
---

# strategy-board

La première réunion. Avant de créer un site ou de signer un bail, quatre
membres du conseil attaquent l'idée, chacun sous un angle différent, et votent.

Ce que l'utilisateur a écrit après `/strategy-board` : `$ARGUMENTS`. Si c'est
vide, reprendre l'idée de la conversation. Répondre dans la langue de
l'utilisateur.

## La règle des quatre angles

Les membres du conseil sont des angles d'analyse, pas des personnes. Écrire
« l'angle Marché », jamais « untel dirait que ». Ne citer aucun créateur et ne
lui prêter aucun avis. Si l'utilisateur demande d'où vient la méthode,
renvoyer à la section Attribution du README.

## Étape 0 : la fiche de l'idée

Tous les skills du pack lisent `strategy/idea.md` dans le projet de
l'utilisateur. S'il n'existe pas, l'écrire à partir de la conversation :

```markdown
# <nom du business, ou nom provisoire>

- Ce que c'est : une phrase.
- Pour qui : le client visé, aussi précis que possible.
- Ce qui est vendu, à quel prix : le produit principal et son prix.
- Ce que ça coûte : coût pour produire et livrer une unité, charges du mois.
- Où et comment : ville ou en ligne, comment le client arrive, la livraison.
- Budget et contraintes : argent, temps, compétences, décisions déjà prises.
```

S'il manque le client, le produit, le prix ou le coût, les demander (trois
questions au plus, en un seul message), puis écrire la fiche. Un coût inconnu
se note « inconnu ». Ne jamais inventer un budget, une taille de marché ou un
concurrent.

## Étape 1 : le dossier

Écrire `strategy/board/brief.md` : la fiche, plus tout ce qu'un inconnu devrait
savoir (monnaie, économie informelle, qui achète vraiment). **Les sous-agents
ne voient pas la conversation** : le dossier doit se suffire à lui-même. N'y
mettre aucun avis personnel sur l'idée.

## Étape 2 : la réunion

Lancer quatre sous-agents en UN seul message (outil Agent, `subagent_type:
general-purpose`, un par membre), chacun avec cette consigne : `Lis
strategy/board/brief.md et le fichier lenses.md (chemin ci-dessous), applique
UNIQUEMENT l'angle <angle>, et écris ton mémo dans strategy/board/<angle>.md.`
Le fichier est `${CLAUDE_SKILL_DIR}/lenses.md` ; si ce chemin n'est pas
remplacé, utiliser le dossier de base affiché pour ce skill.

Sans sous-agents (simple conversation), rédiger les quatre mémos l'un après
l'autre, sans adoucir un mémo à cause du précédent. Le dire à l'utilisateur :
les avis sont alors moins indépendants.

Chaque mémo suit cette forme :

```markdown
# Angle <angle>
Note : <1-10> | Vote : GO / GO SI / NON
## Ce qui est solide
## Ce qui tuerait l'idée (3 points, le plus dangereux d'abord)
## Les questions que je poserais au fondateur
## Si GO SI : les conditions
```

## Étape 3 : la synthèse

Lire les quatre mémos et écrire `strategy/board.md` :

1. Le vote (par exemple « 3 go si, 1 non ») et la note moyenne.
2. Les risques soulevés par plusieurs membres, en premier.
3. Toutes les conditions, fusionnées en liste à cocher, avec le skill qui
   traite chacune.
4. Un paragraphe : la version la plus forte de ce business. Si elle diffère de
   l'idée présentée, le dire clairement.

Garder les désaccords : un conseil toujours unanime n'a pas fait son travail.

## Règles

- Noter le business ET l'adéquation avec le fondateur.
- Aucun fait inventé. Un chiffre que personne n'a (taille du marché, coût
  d'acquisition, nombre de concurrents) devient une question ouverte.
- **Pas de GO sans marge connue.** Si le coût d'une unité est inconnu ou
  dépasse le prix, le vote de l'angle Prix est au mieux GO SI.
- Un NON est un résultat, pas un échec. Le dire simplement.
- Le contexte local est le terrain, pas un handicap : commandes WhatsApp,
  mobile money, étals de marché et TikTok sont de vrais canaux.

## Résultat

`strategy/idea.md`, `strategy/board/` (dossier et quatre mémos) et
`strategy/board.md`. Donner le vote en une ligne, puis proposer la suite :
`/strategy-market` pour le secteur, `/strategy-commitment` pour le fondateur
ou `/strategy-offer` pour l'offre et la marge.

```
board -> market -> commitment -> offer -> image -> content -> deal
```

Chaque skill marche aussi seul et lit ce qui existe déjà dans `strategy/`.
