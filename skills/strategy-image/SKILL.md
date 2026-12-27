---
name: strategy-image
description: >-
  Compare les clients qui achètent vraiment à ceux que l'image du business
  prétend servir, repère un positionnement trop luxueux pour les clients à
  portée et propose le plus petit ajustement utile. À utiliser quand
  l'utilisateur dit « qui est mon vrai client », « mon image ne colle pas »,
  « est-ce que je dois faire plus premium », « pourquoi les gens aisés
  n'achètent pas chez moi », « audit my image », ou veut confronter les angles
  Prix et Vous du conseil à la réalité.
argument-hint: "<le business et son image actuelle>"
---

# strategy-image

Le piège du luxe hors de portée : un produit de grande qualité, donc cher, que
personne autour de vous ne peut acheter. Ceux qui vous voient ne peuvent pas payer, et ceux qui
peuvent payer ne vous voient pas.

Ce que l'utilisateur a écrit après `/strategy-image` : `$ARGUMENTS`. Si c'est
vide, lire `strategy/idea.md` et `strategy/offer.md` s'il existe. Répondre dans
la langue de l'utilisateur.

## L'audit

### 1. Tracer les deux cercles

- **Cercle A, les vrais acheteurs** (actuels ou à portée) : revenus,
  habitudes, lieux d'achat, dépenses actuelles pour ce besoin.
- **Cercle B, les clients que l'image vise** : ceux que suggèrent le visuel,
  le prix, le lieu et le ton.

L'audit mesure la distance entre A et B. Un peu, c'est de l'ambition ; trop,
c'est le piège.

### 2. Les cinq vérifications

1. **Prix et portefeuille.** Le prix rentre-t-il dans ce que le cercle A
   dépense déjà ?
2. **Lieu et habitudes.** Le business est-il là où le cercle A va déjà, en
   ville comme en ligne ?
3. **Ton et identité.** Parle-t-il comme ses clients ? Un ton trop formel ou
   une marque en anglais sur un marché francophone peut dire « pas pour vous ».
4. **La porte d'entrée.** Existe-t-il un petit premier achat (petit format,
   essai) ?
5. **Être connu avant d'être premier.** Au début, mieux vaut être le quinzième
   vendeur que l'on connaît que le premier que personne ne peut acheter.

### 3. L'ajustement

Proposer le plus petit changement utile, pas une refonte :

- Ajouter un produit d'entrée au prix du cercle A, **après avoir vérifié sa
  marge** avec `/strategy-offer`.
- Amener l'offre dans les canaux du cercle A : marché, WhatsApp, TikTok.
- Réécrire le premier message avec ses mots et ses références.
- Garder la gamme premium si elle se finance elle-même.

Si le fondateur a déjà accès au cercle B (carnet d'adresses, lieux fréquentés),
l'autre solution est d'assumer le haut de gamme et de s'adresser à lui seul.
Présenter les deux. Et si des années d'essais n'ont presque rien vendu, poser
la question d'un autre produit.

## Résultat

Écrire `strategy/image.md` :

```markdown
# Audit d'image : <business>
## Cercle A (vrais acheteurs) et cercle B (image visée)
## Les cinq vérifications, avec les raisons
## L'écart, nommé clairement
## Le plus petit ajustement (un ou deux gestes)
## Ce qui reste premium, et pourquoi
```

## Règles

- Le premium n'est pas l'ennemi ; le premium hors de portée, si.
- « Nos clients sont différents » se prouve par des ventes.
- Dire ce qui vient de l'utilisateur et ce qui est supposé.
- Prix et marge relèvent de `/strategy-offer`, canal et ton de
  `/strategy-content` : y renvoyer sans répéter.
