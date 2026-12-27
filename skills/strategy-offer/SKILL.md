---
name: strategy-offer
description: >-
  Transforme un produit ou un service en offre facile à accepter et rentable :
  problème récurrent, lot compté, prix de référence honnête, abonnement ou
  carnet prépayé, puis calcul de la marge et du seuil de rentabilité. À
  utiliser quand l'utilisateur dit « quel prix je dois mettre », « comment
  présenter mon offre », « crée un abonnement », « fais-moi un pack »,
  « pourquoi personne n'achète », « est-ce que je gagne de l'argent à ce
  prix », « design my offer », ou veut transformer l'angle Prix du conseil en
  offre concrète.
argument-hint: "<le produit ou le service à présenter>"
---

# strategy-offer

Le conseil dit s'il faut lancer ; ce skill construit ce qu'on lance. Une offre
doit être facile à accepter pour le client ET laisser de l'argent au vendeur.

Ce que l'utilisateur a écrit après `/strategy-offer` : `$ARGUMENTS`. Si c'est
vide, lire `strategy/idea.md`, puis `strategy/board.md` et `strategy/market.md`
s'ils existent. Répondre dans la langue de l'utilisateur.

## La méthode

### 1. Nommer le problème récurrent, pas le produit

Le client d'un pressing n'achète pas des vêtements lavés, il récupère ses
dimanches. Trouver ce que le produit enlève (temps, effort, inquiétude) ou
apporte (allure, accès) et en faire le titre de l'offre. Si l'utilisateur ne
décrit que le produit, demander ce que le client y gagne.

### 2. Calculer le coût d'une unité

Avant tout prix. Additionner matière, main-d'œuvre (y compris le temps du
fondateur), emballage, livraison, frais de mobile money, commissions et
pertes. Un coût inconnu se demande ou s'estime avec l'utilisateur, jamais en
silence.

### 3. Regrouper en un lot compté

Un service vendu à la pièce se négocie sans fin. Un lot au total fixe se
comprend d'un coup, rend le volume prévisible et évite de renégocier chaque
pièce.

Exemple inventé, à remplacer par les vrais chiffres :

| | À la pièce | Lot de 20 |
|---|---|---|
| Prix client | 500 | 8 000 (400 la pièce) |
| Coût pour le vendeur | 250 | 5 000 |
| Reste au vendeur | 250 | 3 000 (150 la pièce) |

Le client économise 2 000 et le vendeur gagne encore 3 000 par lot. À 4 000 le
lot, il perdrait 1 000 à chaque vente : plus il vendrait, plus il perdrait.

### 4. Ajouter un abonnement si le besoin revient

Lavage hebdomadaire, livraison mensuelle, trajet quotidien : proposer un
abonnement ou un carnet prépayé. Fixer un plafond clair et dire **avant
l'achat** si le reste est perdu ou reporté. Calculer la marge en supposant que
le client utilise tout : un abonnement rentable seulement si les clients
l'oublient est fragile.

Deux ajouts qui coûtent peu quand ils sont groupés : la collecte et la
livraison à jour fixe contre un petit supplément, et un service voisin confié à
un partenaire.

### 5. Montrer un prix de référence honnête

Afficher le prix à la pièce réellement pratiqué, puis celui du lot. L'économie
affichée doit être vraie. Ne jamais gonfler le prix de référence ni inventer
une promotion : dans un quartier ou un groupe WhatsApp, cela se sait vite.

### 6. Vérifier la marge et le seuil de rentabilité

```
marge par lot        = prix du lot - coût du lot
lots pour l'équilibre = charges fixes du mois / marge par lot (arrondi au-dessus)
```

Avec 60 000 de charges fixes et 3 000 de marge, il faut 20 lots par mois.
Faire le calcul avec du code si un outil le permet, sinon le poser ligne par
ligne. Puis vérifier :

- La marge est-elle positive ? Sinon, l'offre ne sort pas.
- Ce nombre de ventes est-il réaliste (voir `strategy/market.md`) et faisable
  dans les heures disponibles (voir `strategy/commitment.md`) ?
- Que devient la marge si les coûts montent de 20 % ?

### 7. Vérifier que le client peut payer

Le prix doit rentrer dans ce que le client dépense déjà pour ce besoin. Si le
prix abordable est sous le coût, ne pas vendre à perte : réduire le lot,
baisser le coût, changer de client, ou renoncer. Le dire clairement.

## Résultat

Écrire `strategy/offer.md` :

```markdown
# L'offre : <nom>
## Le problème récurrent (une phrase, dans les mots du client)
## Le lot (unité comptée, prix total, prix de référence)
## La formule (achat unique / abonnement / carnet ; plafond et report)
## Les chiffres (coût, marge, charges fixes, seuil de rentabilité, hypothèses)
## Pour qui, précisément
## Les 30 premiers jours : comment arrivent les premiers clients
## Ce qui ferait échouer cette offre
```

Pour les 30 premiers jours, préférer la **prévente limitée** : annoncer une
date, prendre par exemple 10 commandes réservées d'avance, livrer, puis passer
à 20 et ajouter un jour. On produit ce qui est déjà vendu. Quand le produit
s'y prête, laisser les premiers clients le composer : leurs choix répétés
deviennent la gamme.

Donner ensuite l'offre en un paragraphe que l'utilisateur peut dire à voix
haute, avec la marge et le seuil de rentabilité en une ligne à part.

## Règles

- Une seule offre, déclinée en trois tailles au plus (petite, moyenne,
  grande). Chaque taille a sa propre marge positive.
- Un prix a deux bornes : le coût en bas, le portefeuille du client en haut.
- Sans coût connu, l'offre reste un **brouillon** et le document le dit.
- Une vente à perte volontaire (échantillon, premier achat) a un budget et une
  date de fin.
- Pour un service ou un produit numérique, le temps passé est un coût.
