# Données personnelles (RGPD)

⚠️ **À lire avant tout ticket qui ajoute ou affiche une information sur une personne.**

Relais traite des données de personnes souvent vulnérables (âge, santé implicite via le motif « santé », situation sociale). La règle est simple : **collecter le moins possible, montrer le moins possible, garder le moins longtemps possible.**

## 1. Ce que l'on collecte (et pourquoi)

| Donnée | Pourquoi | Qui la voit |
|---|---|---|
| Prénom, initiale du nom | Identifier la personne au rendez-vous | Coordinatrice, conducteur du trajet |
| Adresse de prise en charge | Venir chercher la personne | Coordinatrice ; conducteur 24 h avant seulement |
| Téléphone (chiffré) | Prévenir en cas d'imprévu | Coordinatrice ; conducteur 24 h avant seulement |
| Motif (catégorie seulement) | Estimer le temps sur place, statistiques | Coordinatrice |
| Besoin d'un véhicule adapté | Proposer le bon conducteur | Coordinatrice, conducteur |

On ne collecte **jamais** : le détail médical du rendez-vous, la date de naissance, le numéro de sécurité sociale.

## 2. Durées de conservation (cible REL-034)

- Demandes et trajets : 24 mois, puis anonymisation (statistiques agrégées conservées).
- Comptes inactifs : suppression après 36 mois, avec prévenance.

## 3. Règles pour les développeurs

- Jamais de vraie donnée personnelle dans le dépôt, les tickets, les captures d'écran ou les logs.
- Tout nouveau champ personnel est ajouté au tableau ci-dessus **avant** d'être codé, et discuté en Discussions.
- Les journaux applicatifs ne contiennent que des identifiants techniques.
