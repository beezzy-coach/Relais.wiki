# Cahier des charges fonctionnel — Relais

## 1. Contexte

En zone rurale, ne pas avoir de voiture, c'est souvent renoncer : à un rendez-vous chez le spécialiste, à un entretien d'embauche, aux courses. Les transports en commun sont rares et le transport à la demande mal connu. Partout, des associations organisent des trajets avec des conducteurs bénévoles, mais souvent avec un cahier, un tableur et beaucoup d'appels.

Relais outille ces associations : recueil des demandes, recherche d'un transport en commun, proposition des bénévoles les mieux placés, suivi et remboursement des frais.

### Objectifs

- Recueillir une demande en moins de 3 minutes, en ligne ou par téléphone.
- Proposer d'abord les transports en commun, puis les bénévoles les mieux placés.
- Répartir équitablement les trajets entre bénévoles.
- Protéger les données de personnes souvent fragiles.

## 2. Personas

| Persona | Besoin principal |
|---|---|
| **Odette, 82 ans, sans voiture** | Aller à ses rendez-vous médicaux sans dépendre de ses enfants |
| **Kevin, 22 ans, demandeur d'emploi** | Se rendre à un entretien ou une formation |
| **Jacques, retraité, conducteur bénévole** | Rendre service sans être débordé |
| **Claire, coordinatrice de l'association** | Organiser les trajets de la semaine rapidement |
| **La communauté de communes** | Mesurer l'impact du service qu'elle finance |

## 3. Périmètre

### Inclus dans le MVP

- Demande de trajet (en ligne et saisie par la coordinatrice).
- Proposition des conducteurs disponibles et proches ; affectation ; réponse du conducteur.
- Remboursement des frais kilométriques.

### Hors MVP (évolutions)

- Transports en commun (GTFS), itinéraires réels (OSRM), trajets partagés, optimisation des tournées.
- Trajets récurrents, SMS et serveur vocal, application mobile, multi-territoires.

## 4. Règles métier

| Règle | Description |
|---|---|
| **R-01** | **Minimisation des données** : prénom et initiale du nom ; adresse exacte et téléphone visibles par le conducteur seulement 24 h avant le trajet. |
| **R-02** | Un conducteur n'est proposé que s'il est disponible sur tout l'accompagnement et si la prise en charge est dans son rayon. |
| **R-03** | Les candidats sont classés par score : détour minimal, puis équité entre bénévoles. |
| **R-04** | **Les transports en commun d'abord** : si un trajet direct existe à moins de 800 m de marche, il est proposé avant un bénévole. |
| **R-05** | Frais remboursés aux bénévoles : kilomètres × barème (`MILEAGE_RATE`, 0,35 €/km par défaut), arrondi au centime, plafond mensuel. |
| **R-06** | Une demande peut être annulée par le passager jusqu'à 2 h avant le départ. |

## 5. Exigences non fonctionnelles

- Accessible (RGAA), utilisable par des personnes âgées : gros caractères, une question par écran.
- Conforme au RGPD : registre de traitement, durées de conservation, droits des personnes (voir la page « Données personnelles »).
- Fonctionne sur un petit serveur associatif ; aucune donnée vendue ni partagée.

## 6. Glossaire

| Terme | Définition |
|---|---|
| **Transport solidaire** | Trajets assurés par des bénévoles pour des personnes sans solution de mobilité. |
| **TAD** | Transport à la demande : service public sur réservation, souvent en zone rurale. |
| **GTFS** | Format ouvert des horaires de transport en commun. |
| **Géocodage** | Transformation d'une adresse en coordonnées (latitude, longitude). |
| **Détour** | Kilomètres ajoutés au trajet habituel du conducteur pour accompagner la personne. |
| **Indemnités kilométriques** | Remboursement des frais de véhicule au kilomètre. |
