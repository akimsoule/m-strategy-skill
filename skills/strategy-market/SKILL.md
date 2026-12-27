---
name: strategy-market
description: >-
  Analyse la capacité d'un secteur : combien de vendeurs il peut nourrir avant
  que les marges ne s'effondrent, s'il est saturé, et où sont les ouvertures
  (reprise d'un commerce, vraie nouveauté, secteur voisin moins encombré). À
  utiliser quand l'utilisateur dit « est-ce que ce marché est saturé », « il y
  a trop de concurrents », « est-ce que je peux me lancer dans ce secteur »,
  « trouve un créneau », « is this market saturated », ou veut approfondir
  l'angle Marché du conseil.
argument-hint: "<le secteur ou l'idée à analyser>"
---

# strategy-market

L'angle Marché du conseil, approfondi. La question n'est pas « quelle est la
taille du marché », mais « combien de vendeurs ce marché peut-il nourrir ».

Ce que l'utilisateur a écrit après `/strategy-market` : `$ARGUMENTS`. Si c'est
vide, lire `strategy/idea.md` (sinon le créer avec l'étape 0 de
`/strategy-board`). Répondre dans la langue de l'utilisateur.

## La méthode

### 1. Compter les vendeurs, puis les acheteurs

Estimer les vendeurs réels là où l'utilisateur opère : étals, vendeurs
WhatsApp, comptes TikTok, boutiques, producteurs informels. Un ordre de
grandeur suffit. Estimer ensuite les personnes qui achètent vraiment dans ce
secteur, pas la population.

- Peu de vendeurs pour beaucoup d'acheteurs : il y a de la place. Vérifier
  aussi pourquoi personne ne l'a prise.
- Équilibre : entrée possible avec une vraie différence.
- Trop de vendeurs : les marges baissent déjà, un de plus aggrave la situation.

### 2. Estimer le seuil

Combien de vendeurs avant que chacun vende trop peu pour vivre ?

```
ventes par vendeur = achats du secteur par mois / nombre de vendeurs
```

Comparer ce résultat au nombre de ventes nécessaires pour couvrir les charges
(voir `/strategy-offer`). Indiquer chaque hypothèse.

### 3. Chercher les trois ouvertures

1. **La reprise.** Un commerçant veut arrêter : retraite, fatigue,
   déménagement. Reprendre sa clientèle, son emplacement et ses fournisseurs
   fait gagner des années. Vérifier avant ses comptes, ses dettes et la raison
   du départ.
2. **La nouveauté.** Un produit ou service que personne ne propose ouvre une
   fenêtre, qui se referme quand les autres copient. Fixer d'avance une date :
   si ça ne prend pas d'ici là, arrêter.
3. **Le secteur voisin.** Il manque de vendeurs alors que le vôtre déborde.
   Y déplacer ses compétences vaut souvent mieux que cloner un business saturé.

### 4. Regarder la tendance

Les clients arrivent-ils plus vite que les vendeurs ? La croissance crée de la
place même dans un secteur encombré. Un secteur qui rétrécit avec beaucoup de
vendeurs est la pire combinaison.

## Résultat

Écrire `strategy/market.md` :

```markdown
# Lecture du marché : <secteur>
## Vendeurs et acheteurs (estimations et hypothèses)
## Le seuil (et pourquoi)
## Verdict : de la place / encombré / saturé
## Les ouvertures : reprise / nouveauté / secteur voisin
## Ce qui changerait cette lecture
## Questions ouvertes
```

## Règles

- Chaque chiffre est une estimation : le dire et montrer le raisonnement.
- « Le marché est énorme » n'est pas une réponse. « Environ 40 vendeurs pour
  2 000 acheteurs par semaine à ce prix » en est une.
- Sans données officielles, compter à la main avec l'utilisateur : lui
  demander ce qu'il voit, ou l'envoyer compter pendant une journée.
- Finir par un verdict net. « Ça dépend » sans critères n'en est pas un.
