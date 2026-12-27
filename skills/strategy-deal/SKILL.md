---
name: strategy-deal
description: >-
  Trouve un acteur installé (banque, opérateur mobile money, distributeur,
  employeur, école, programme public) dont la facturation, le crédit, la
  distribution ou la crédibilité peut porter le produit, et conçoit un pilote
  où les trois parties gagnent. À utiliser quand l'utilisateur dit « comment
  financer mes clients », « m'associer avec une grande entreprise », « faire
  distribuer mon produit », « paiement en plusieurs fois », « partner with a
  big company », ou a un produit qui demande une infrastructure qu'il ne peut
  pas construire.
argument-hint: "<le produit qui a besoin d'un partenaire>"
---

# strategy-deal

Au lieu d'affronter les acteurs installés, se brancher sur ce qu'ils possèdent
déjà. L'exemple type : des panneaux solaires pour les foyers, financés par une
banque et remboursés par petites sommes sur la facture d'électricité. Le foyer
s'équipe avec peu d'avance, la banque passe par un circuit de paiement
existant, et la compagnie garde ses clients. C'est un schéma pour réfléchir,
pas un accord existant.

Ce que l'utilisateur a écrit après `/strategy-deal` : `$ARGUMENTS`. Si c'est
vide, lire `strategy/idea.md` et `strategy/offer.md` s'il existe. Répondre dans
la langue de l'utilisateur.

## La méthode

### 1. Nommer ce qui manque

Facturation, crédit, recouvrement, distribution, confiance, licence,
logistique. Être précis : « la distribution » est vague, « atteindre 10 000
foyers par mois » ne l'est pas.

### 2. Trouver qui le possède déjà

Pour chaque besoin : qui l'a, et que cherche-t-il ? L'accord existe là où le
produit résout le problème du partenaire pendant que le partenaire résout
celui de l'utilisateur. Pistes : banques et microfinance, opérateurs mobile
money, tontines et coopératives, grossistes et grandes boutiques, employeurs,
écoles, mairies, ONG, communautés religieuses, entrepreneurs complémentaires.

### 3. Concevoir l'accord à trois gagnants

Pour chaque partenaire possible :

- **Ce qu'il apporte** : facturation, crédit, rayon, crédibilité.
- **Ce qu'il gagne** : un problème réglé, un revenu, un risque réduit.
- **Ce qui peut mal tourner pour lui** : impayés, réputation, charge de
  travail, et comment l'accord l'absorbe (pilote réduit, exposition plafonnée).
- **Ce que risque le client** : coût total, conséquences d'un retard, sortie
  possible.

Chercher l'équivalent de « la facture » : un flux qui encaisse déjà
régulièrement (recharge, salaire, cotisation, frais de scolarité).

### 4. Vérifier que l'utilisateur y gagne

Refaire la marge de `/strategy-offer` avec la commission du partenaire, le
délai de paiement et les impayés. Un partenaire qui paie à 60 jours peut vider
la trésorerie d'une petite entreprise même si chaque vente est rentable.

### 5. Commencer par un pilote

Un quartier, un lot de clients, un cycle de paiement. Aligner la mensualité sur
ce que le client paie déjà, pour qu'il ne sente pas de charge en plus. Définir le critère de
réussite avant d'approcher qui que ce soit.

## Résultat

Écrire `strategy/deal.md` :

```markdown
# Carte des accords : <produit>
## Ce qui manque
## Partenaires possibles (3 à 5 : ce qu'ils ont, ce qu'ils cherchent)
## Le meilleur montage (trois gagnants)
## Les chiffres pour l'utilisateur (marge, délai de paiement, impayés)
## Le pilote : taille, durée, critère de réussite
## La demande : la phrase à dire au partenaire
## Ce qui tuerait cet accord
```

## Règles

- Si une partie perd, l'accord ne durera pas.
- Ne pas demander « un partenariat » : proposer un pilote et son critère.
- Ne pas faire d'une coupure d'eau, d'électricité ou de salaire le moyen de
  pression en cas d'impayé. Prévoir report, reprise du matériel ou garantie.
- Crédit, assurance et collecte d'argent sont souvent réglementés : faire
  vérifier les règles locales et le contrat par un professionnel **avant**
  d'encaisser le premier client du pilote.
- Ne jamais affirmer qu'un partenaire est intéressé sans l'avoir vérifié.
- Si aucun partenaire ne convient, le dire et expliquer pourquoi.
