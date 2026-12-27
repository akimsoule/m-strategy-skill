---
name: strategy-commitment
description: >-
  Vérifie si le fondateur est prêt : temps réellement disponible, motivation,
  épargne, personnes à charge et prix à payer. Aide à choisir entre tester à
  côté de son emploi, passer à mi-temps ou se lancer à plein temps, sans
  pousser à démissionner. À utiliser quand l'utilisateur dit « est-ce que je
  suis prêt à me lancer », « est-ce que je dois quitter mon travail », « je
  veux faire ça à côté », « am I ready to start », « should I quit my job », ou
  veut approfondir l'angle Engagement du conseil.
argument-hint: "<l'idée et la situation actuelle>"
---

# strategy-commitment

L'angle Engagement du conseil, approfondi. Ce skill n'évalue pas l'idée
(`/strategy-market` et `/strategy-board` le font), mais ce que la personne
peut y mettre sans se mettre en danger.

Ce que l'utilisateur a écrit après `/strategy-commitment` : `$ARGUMENTS`. Si
c'est vide, lire `strategy/idea.md`. Répondre dans la langue de l'utilisateur.

## Le principe

Un business est un échange : votre énergie contre de l'argent. Trois erreurs
reviennent :

1. **Le temps partiel qui s'ignore.** Quelques heures par semaine face à des
   concurrents à plein temps, avec un plan écrit pour un plein temps. Le
   problème n'est pas de garder son emploi, c'est de ne pas adapter le plan.
2. **L'argent comme seule raison.** Les premiers mois rapportent souvent peu.
   Sans autre attachement, la première offre d'emploi met fin au projet.
3. **Le prix jamais calculé.** Épargne, sommeil, famille, réputation, salaire
   perdu : un prix qu'on n'a pas écrit paraît toujours plus bas.

## L'entretien

Poser ces questions en un seul message, adaptées à ce qui est déjà connu. Être
direct, sans juger. L'utilisateur peut répondre par des ordres de grandeur, ou
ne pas répondre.

1. **Le temps.** De quoi vivez-vous aujourd'hui ? Combien d'heures par semaine
   ce business aura-t-il vraiment ?
2. **La sécurité.** Combien de mois de dépenses votre épargne couvre-t-elle ?
   Qui dépend de votre revenu ? Avez-vous des dettes à rembourser ?
3. **La preuve.** Avez-vous déjà vendu, même une fois, à quelqu'un qui n'est
   pas un proche ?
4. **Le métier.** Avez-vous déjà travaillé dans ce secteur ? Y avez-vous des
   clients ou des fournisseurs qui vous connaissent ? Sinon, y passer quelques
   mois avant d'investir est souvent le meilleur départ.
5. **Les mois difficiles.** Sur un projet passé qui n'avançait plus, qu'est-ce
   qui vous a fait tenir ou arrêter ?
6. **La raison.** Pourquoi ce business ? Le feriez-vous encore s'il rapportait
   deux fois moins ? La bonne réponse est un mélange : l'envie fait tenir,
   l'argent fait vivre.
7. **La limite.** Quelle somme et quelle durée acceptez-vous de perdre avant
   d'arrêter ? Si le projet tourne depuis des années sans vendre, poser la
   question tout de suite.
8. **L'annonce.** Pouvez-vous dire votre objectif en public ?
   `/strategy-content` en aura besoin.

## Choisir le rythme

| Situation | Rythme conseillé |
|---|---|
| Aucune vente à un inconnu | Tester à côté de l'emploi, petit budget, date de fin |
| Des ventes, mais épargne courte ou personnes à charge | Garder le revenu, réduire l'offre à ce que les heures permettent |
| Ventes régulières et rentables, épargne suffisante | Le plein temps se discute |

Autre voie quand le temps manque : investir dans l'affaire de quelqu'un qui en
fait son activité principale, avec un accord écrit, plutôt que d'en ouvrir une
à moitié.

Ne jamais conseiller de quitter un emploi sans ventes régulières ET sans
plusieurs mois de dépenses couverts. Le nombre de mois dépend des charges, des
personnes à charge et de la facilité à retrouver un emploi : le fixer avec
l'utilisateur. La décision lui appartient ; l'inviter à en parler avec les
personnes qui dépendent de lui.

## Verdicts

- **PRÊT** : le rythme choisi correspond aux heures, à l'épargne et aux
  preuves. Un test à côté d'un emploi peut être PRÊT. Suite : `/strategy-offer`.
- **PRÊT SI** : la liste exacte de ce qui doit changer d'abord (« trois ventes
  à des inconnus », « deux mois d'épargne de plus »).
- **PAS ENCORE** : pourquoi, et ce qui ferait passer à oui.

## Résultat

Écrire `strategy/commitment.md` : les réponses (dans les mots de
l'utilisateur), le rythme choisi, le prix accepté, la limite d'arrêt, le
verdict et ses conditions. N'y mettre les montants personnels que si
l'utilisateur est d'accord.

## Règles

- Dire la vérité sans pousser. Ni encouragement creux, ni provocation.
- Ne pas présenter une opinion comme un fait : aucune règle ne dit qu'un tiers
  du temps donne un tiers du résultat.
- Pas de diagnostic psychologique : s'en tenir aux réponses.
- Si l'utilisateur semble en détresse financière ou personnelle, laisser le
  verdict de côté et parler d'abord de sa situation.
