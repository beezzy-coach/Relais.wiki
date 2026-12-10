# Backlog Relais

Chaque User Story correspond à une **issue GitHub** suivie sur le kanban du projet. Le niveau est donné par la pastille : 🟢 débutant · 🟡 intermédiaire · 🔴 avancé. Une story qui dépend d'une autre reste dans la colonne **Backlog** du kanban tant que la première n'est pas terminée.

> Ajoutez ici toute nouvelle story (même format), puis créez l'issue correspondante.

## 🟢 Débutant

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| REL-001 | Créer une page 404 personnalisée | frontend | — |
| REL-003 | Coordination : filtres par statut et par jour | frontend | — |
| REL-007 | Rendre l'interface responsive | ux/ui, frontend | — |
| REL-009 | Ne pas proposer un conducteur déjà occupé | backend | REL-004 |
| REL-010 | Véhicules adaptés (fauteuil roulant) | backend, frontend | — |
| REL-011 | Fiche bénévole : disponibilités et trajets du mois | frontend, backend | — |
| REL-013 | Tests de l'API demandes | tests & qualité, backend | — |
| REL-020 | Calculer le remboursement kilométrique | backend | — |
| REL-022 | Clôturer un trajet effectué | backend, frontend | REL-019 |
| REL-035 | Audit d'accessibilité RGAA | ux/ui, tests & qualité | — |
| REL-036 | Maquettes graphiques | ux/ui, analyse fonctionnelle | — |
| REL-042 | Calendrier des disponibilités du bénévole | frontend, ux/ui | REL-031 |
| REL-043 | Rappel la veille du trajet | backend | REL-018 |
| REL-045 | Glossaire et cahier des charges : relecture | documentation, analyse fonctionnelle | — |
| REL-046 | Animer le kanban et la définition de « terminé » | gestion de projet | — |
| REL-049 | Afficher les distances et horaires à la française | frontend | — |

## 🟡 Intermédiaire

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| REL-002 | Formulaire de demande en étapes, très simple | frontend, ux/ui | — |
| REL-004 | Proposer un trajet à un conducteur | backend, frontend | — |
| REL-005 | Disponibilité sur toute la durée de l'accompagnement | backend, data | — |
| REL-006 | Classer les conducteurs selon le détour | backend, data | — |
| REL-008 | Répartir équitablement les trajets entre bénévoles | backend, data | REL-004 |
| REL-012 | Géocoder les adresses avec l'API Adresse (BAN) | api & intégration, backend, géomatique | — |
| REL-015 | Afficher d'abord les options en transport en commun | frontend, ux/ui | REL-014 |
| REL-017 | Carte du trajet | frontend, géomatique | — |
| REL-018 | Prévenir le conducteur et le passager | backend, api & intégration | REL-004 |
| REL-019 | Réponse du conducteur : accepter ou refuser | backend, frontend | REL-018 |
| REL-021 | Relevé mensuel des frais des bénévoles | backend, frontend, data | REL-020 |
| REL-023 | Trajets récurrents | backend, frontend | REL-004 |
| REL-026 | Demande par téléphone : saisie par la coordinatrice | frontend, ux/ui | REL-030 |
| REL-028 | Intégration continue GitHub Actions | devops, tests & qualité | — |
| REL-029 | Tests de bout en bout Playwright | tests & qualité, frontend | REL-028 |
| REL-030 | API — Comptes et rôles (bcrypt + JWT) | backend, cybersécurité | — |
| REL-031 | Frontend — Connexion et espaces par rôle | frontend, cybersécurité | REL-030 |
| REL-032 | Espace conducteur : mes trajets | frontend | REL-031 |
| REL-033 | Espace passager : mes demandes | frontend | REL-031 |
| REL-034 | RGPD : registre, durées de conservation, droits | cybersécurité, analyse fonctionnelle, documentation | REL-030 |
| REL-038 | Statistiques d'impact pour les financeurs | data, frontend | REL-022 |
| REL-040 | Images Docker de production | devops, cloud | REL-028 |
| REL-041 | Durcir la sécurité | cybersécurité, devops | REL-030 |
| REL-044 | Types TypeScript générés depuis l'OpenAPI | frontend, devops | REL-028 |
| REL-047 | Annulations et absences : gestion des imprévus | backend, frontend | REL-019 |
| REL-048 | Évaluation du trajet | frontend, backend | REL-022 |
| REL-050 | Import des bénévoles depuis un tableur | backend, data | REL-030 |

## 🔴 Avancé

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| REL-014 | Charger les horaires de transport en commun (GTFS) | data, api & intégration, géomatique | REL-012 |
| REL-016 | Calcul d'itinéraires routiers (OSRM) | géomatique, devops, backend | — |
| REL-024 | Regrouper plusieurs passagers dans un même trajet | data, backend | REL-016 |
| REL-025 | Optimiser les tournées de la journée | data, architecture | REL-024 |
| REL-027 | Serveur vocal et SMS pour les personnes non connectées | api & intégration, backend | REL-018 |
| REL-037 | Application mobile conducteur (PWA) | mobile, frontend | REL-032 |
| REL-039 | Plusieurs territoires et associations | backend, base de données, architecture | REL-030 |

## Détail des stories

### 🟢 REL-001 — Créer une page 404 personnalisée

**Niveau :** 🟢 débutant

**User Story**
> En tant que **visiteur**, je veux voir une page claire quand je me trompe d'URL, afin de retrouver mon chemin.

**Critères d'acceptation**
- [ ] Une URL inexistante affiche « Mauvaise route ! 🚗 Cette page n'existe pas. »
- [ ] Boutons vers « Demander un trajet » et l'accueil ; lisible à 360 px.

**Fichiers concernés :** `frontend/src/app/pages/not-found-page.component.ts` (à créer), `frontend/src/app/app.routes.ts`
**💡 Indices :** route `path: "**"` du routeur Angular.


### 🟡 REL-002 — Formulaire de demande en étapes, très simple

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **personne âgée peu à l'aise avec le numérique**, je veux demander un trajet sans me perdre, afin de ne pas dépendre de mes proches pour le faire.

**Critères d'acceptation**
- [ ] Une question par écran (motif, destination, date, retour, précisions), bouton « Retour » à chaque étape.
- [ ] Texte 18 px minimum, gros boutons (44 px), contraste AA.
- [ ] Récapitulatif lisible avant l'envoi.
- [ ] Testé avec 2 personnes de plus de 70 ans (retours notés dans le wiki).

**Fichiers concernés :** `frontend/src/app/pages/request-page.component.ts`


### 🟢 REL-003 — Coordination : filtres par statut et par jour

**Niveau :** 🟢 débutant

**User Story**
> En tant que **coordinatrice**, je veux filtrer les demandes à organiser, afin de traiter en priorité celles de demain.

**Critères d'acceptation**
- [ ] Onglets « À organiser / Confirmées / Toutes » et sélecteur de jour.
- [ ] Compteur de demandes à organiser dans le titre.

**Fichiers concernés :** `frontend/src/app/pages/coordination-page.component.ts`
**💡 Indices :** l'API accepte déjà `?status=pending`.


### 🟡 REL-004 — Proposer un trajet à un conducteur

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **coordinatrice**, je veux affecter un conducteur à une demande en un clic, afin d'organiser les trajets rapidement.

**Critères d'acceptation**
- [ ] `POST /api/requests/{id}/assign?driver_id=` passe la demande en « assigned » ; `409` si elle n'est pas « pending ».
- [ ] Bouton « Proposer » à côté de chaque conducteur ; la liste se met à jour.
- [ ] Tests API (succès, 404, 409).

**Fichiers concernés :** `backend/src/main/java/fr/relais/web/TripRequestController.java`, `frontend/src/app/pages/coordination-page.component.ts`


### 🟡 REL-005 — Disponibilité sur toute la durée de l'accompagnement

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **conducteur bénévole**, je veux qu'on ne me propose que des trajets compatibles avec mes horaires, afin de ne pas devoir refuser.

**Critères d'acceptation**
- [ ] La durée estimée (aller + temps sur place + retour) doit tenir dans le créneau du conducteur.
- [ ] Temps sur place par motif dans le Cahier des charges (ex. santé : 1 h 30).
- [ ] Tests JUnit mis à jour (`MatchingTest`).

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Matching.java`
**💡 Indices :** vitesse moyenne en zone rurale : constante nommée (ex. 50 km/h).


### 🟡 REL-006 — Classer les conducteurs selon le détour

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **coordinatrice**, je veux que les conducteurs proposés soient ceux pour qui le trajet est le plus court, afin de limiter les kilomètres.

**Critères d'acceptation**
- [ ] Détour = domicile → prise en charge → destination → domicile.
- [ ] Le score intègre le détour ; raisons affichées (« détour de 12 km »).
- [ ] Tests : un conducteur sur le chemin passe devant un conducteur plus proche mais à l'opposé.

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Matching.java`, `backend/src/test/java/fr/relais/service/MatchingTest.java`


### 🟢 REL-007 — Rendre l'interface responsive

**Niveau :** 🟢 débutant

**User Story**
> En tant que **conducteur sur téléphone**, je veux utiliser Relais sur mon téléphone, afin de consulter mes trajets n'importe où.

**Critères d'acceptation**
- [ ] Menu burger sous 640 px ; la vue coordination passe en une colonne sous 800 px.
- [ ] Aucun défilement horizontal à 360 px.

**Fichiers concernés :** `frontend/src/app/components/header.component.ts`, `frontend/src/styles.css`


### 🟡 REL-008 — Répartir équitablement les trajets entre bénévoles

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-004

**User Story**
> En tant que **conducteur bénévole**, je veux ne pas être sollicité plus que les autres, afin de rester bénévole longtemps.

**Critères d'acceptation**
- [ ] Le score favorise les bénévoles ayant fait moins de trajets ce mois-ci (pondération documentée).
- [ ] Plafond mensuel par bénévole (paramètre) : au-delà, il n'est plus proposé.

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Matching.java`


### 🟢 REL-009 — Ne pas proposer un conducteur déjà occupé

**Niveau :** 🟢 débutant · **Dépend de :** REL-004

**User Story**
> En tant que **coordinatrice**, je veux ne voir que des conducteurs libres, afin d'éviter les doubles réservations.

**Critères d'acceptation**
- [ ] Un conducteur déjà affecté ou confirmé sur un trajet qui chevauche le créneau est exclu.
- [ ] Test API dédié.

**Fichiers concernés :** `backend/src/main/java/fr/relais/web/TripRequestController.java`


### 🟢 REL-010 — Véhicules adaptés (fauteuil roulant)

**Niveau :** 🟢 débutant

**User Story**
> En tant que **personne en fauteuil roulant**, je veux qu'on m'envoie un véhicule adapté, afin de pouvoir voyager en sécurité.

**Critères d'acceptation**
- [ ] Champ `adaptedVehicle` sur les conducteurs (+ migration Flyway) ; seuls ceux-là sont proposés si la demande l'exige.
- [ ] Case « Je me déplace en fauteuil roulant » dans le formulaire.

**Fichiers concernés :** `backend/src/main/java/fr/relais/domain/Person.java`, `backend/src/main/java/fr/relais/web/TripRequestController.java`, `frontend/src/app/pages/request-page.component.ts`


### 🟢 REL-011 — Fiche bénévole : disponibilités et trajets du mois

**Niveau :** 🟢 débutant

**User Story**
> En tant que **coordinatrice**, je veux voir les disponibilités et l'activité de chaque bénévole, afin d'animer l'équipe.

**Critères d'acceptation**
- [ ] `GET /api/drivers` renvoie les créneaux et le nombre de trajets du mois.
- [ ] Grille hebdomadaire lisible dans la page Conducteurs.

**Fichiers concernés :** `backend/src/main/java/fr/relais/web/DriverController.java`, `frontend/src/app/pages/drivers-page.component.ts`


### 🟡 REL-012 — Géocoder les adresses avec l'API Adresse (BAN)

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **passager**, je veux saisir mon adresse réelle, afin d'être pris en charge devant chez moi.

**Critères d'acceptation**
- [ ] Avec `USE_MOCK_GEOCODING=false`, les adresses sont géocodées via `api-adresse.data.gouv.fr`.
- [ ] Autocomplétion d'adresse dans le formulaire ; score de confiance minimal.
- [ ] Tests avec réponses enregistrées.

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Geocoding.java` (à créer), `frontend/`


### 🟢 REL-013 — Tests de l'API demandes

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux que la création et la liste des demandes soient testées, afin de ne pas casser le cœur du service.

**Critères d'acceptation**
- [ ] Création valide (201), passager inconnu (422), date passée (422), liste filtrée par statut.

**Fichiers concernés :** `backend/src/test/java/fr/relais/web/TripRequestControllerTest.java` (à créer)


### 🔴 REL-014 — Charger les horaires de transport en commun (GTFS)

**Niveau :** 🔴 avancé · **Dépend de :** REL-012

**User Story**
> En tant que **coordinatrice**, je veux savoir si un bus permet le trajet, afin de réserver les bénévoles aux trajets sans alternative.

**Critères d'acceptation**
- [ ] Import d'un GTFS régional (stops, trips, stop_times, calendar) depuis transport.data.gouv.fr.
- [ ] `Transit.transitOptions` renvoie les trajets directs avec arrêts à moins de 800 m.
- [ ] Tests sur un mini-GTFS de test versionné.

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Transit.java`, `backend/src/main/java/fr/relais/service/GtfsImport.java` (à créer)
**💡 Indices :** `Transit.parseGtfsTime` gère déjà les heures après minuit.


### 🟡 REL-015 — Afficher d'abord les options en transport en commun

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-014

**User Story**
> En tant que **coordinatrice**, je veux voir les bus possibles avant les bénévoles, afin d'appliquer la règle « transports d'abord ».

**Critères d'acceptation**
- [ ] Encart « En transport en commun » avec ligne, horaires et marche à pied.
- [ ] Bouton « Proposer le bus au passager ».

**Fichiers concernés :** `frontend/src/app/pages/coordination-page.component.ts`


### 🔴 REL-016 — Calcul d'itinéraires routiers (OSRM)

**Niveau :** 🔴 avancé

**User Story**
> En tant que **coordinatrice**, je veux des distances et durées réelles, afin d'estimer correctement les trajets et les remboursements.

**Critères d'acceptation**
- [ ] Service OSRM dans docker-compose avec l'extrait OpenStreetMap de la région.
- [ ] `Geo.roadKm` remplacé par un appel OSRM (repli sur l'estimation si indisponible).
- [ ] Procédure de mise à jour des données dans le wiki.

**Fichiers concernés :** `docker-compose.yml`, `backend/src/main/java/fr/relais/service/Geo.java`
**💡 Indices :** extraits régionaux sur download.geofabrik.de.


### 🟡 REL-017 — Carte du trajet

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **conducteur bénévole**, je veux voir le trajet sur une carte, afin de préparer ma tournée.

**Critères d'acceptation**
- [ ] Carte Leaflet (tuiles OSM, attribution) avec domicile, prise en charge et destination.
- [ ] Tracé de l'itinéraire si OSRM est disponible.

**Fichiers concernés :** `frontend/src/app/components/trip-map.component.ts` (à créer)
**💡 Indices :** bibliothèque `leaflet`, encapsulée dans un composant Angular.


### 🟡 REL-018 — Prévenir le conducteur et le passager

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-004

**User Story**
> En tant que **conducteur bénévole**, je veux recevoir la proposition de trajet par e-mail ou SMS, afin de répondre rapidement.

**Critères d'acceptation**
- [ ] E-mail au conducteur avec liens « J'accepte / Je ne peux pas » (jeton à usage unique).
- [ ] Confirmation envoyée au passager quand le conducteur accepte.
- [ ] Service SMTP de développement (Mailpit) ; SMS derrière une interface.

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Notifications.java` (à créer)


### 🟡 REL-019 — Réponse du conducteur : accepter ou refuser

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-018

**User Story**
> En tant que **conducteur bénévole**, je veux accepter ou refuser un trajet proposé, afin que la coordinatrice sache où en est la demande.

**Critères d'acceptation**
- [ ] Accepter → « confirmed » ; refuser → retour à « pending » avec le motif.
- [ ] Page de réponse accessible depuis le lien de l'e-mail.

**Fichiers concernés :** `backend/src/main/java/fr/relais/web/TripRequestController.java`, `frontend/`


### 🟢 REL-020 — Calculer le remboursement kilométrique

**Niveau :** 🟢 débutant

**User Story**
> En tant que **trésorier de l'association**, je veux connaître le montant dû à chaque bénévole, afin de rembourser ses frais.

**Critères d'acceptation**
- [ ] `Matching.mileageRefund` implémentée (arrondi au centime, plafond mensuel paramétrable), tests JUnit.
- [ ] Le test `mileageRefundRoundsToCent` n'a plus d'annotation `@Disabled` et passe.

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Matching.java`, `backend/src/test/java/fr/relais/service/MatchingTest.java`


### 🟡 REL-021 — Relevé mensuel des frais des bénévoles

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-020

**User Story**
> En tant que **trésorier de l'association**, je veux un relevé mensuel par bénévole, afin de préparer les remboursements et l'attestation de dons.

**Critères d'acceptation**
- [ ] Page `/frais?mois=2026-12` : kilomètres et montant par bénévole.
- [ ] Export CSV et PDF.

**Fichiers concernés :** `backend/src/main/java/fr/relais/web/ExpenseController.java` (à créer), `frontend/`


### 🟢 REL-022 — Clôturer un trajet effectué

**Niveau :** 🟢 débutant · **Dépend de :** REL-019

**User Story**
> En tant que **conducteur bénévole**, je veux indiquer qu'un trajet a eu lieu et les kilomètres parcourus, afin d'être remboursé.

**Critères d'acceptation**
- [ ] Bouton « Trajet effectué » (km pré-remplis, modifiables) → statut « done ».
- [ ] Impossible avant l'heure de départ.

**Fichiers concernés :** `backend/src/main/java/fr/relais/web/TripRequestController.java`, `frontend/`


### 🟡 REL-023 — Trajets récurrents

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-004

**User Story**
> En tant que **personne sous dialyse**, je veux programmer un trajet chaque mardi et jeudi, afin de ne pas refaire la demande à chaque fois.

**Critères d'acceptation**
- [ ] Règle de récurrence (jours, date de fin) ; les demandes sont générées 14 jours à l'avance.
- [ ] Modification ou annulation d'une occurrence sans toucher aux autres.

**Fichiers concernés :** `backend/src/main/java/fr/relais/domain/`, migration Flyway, `backend/src/main/java/fr/relais/web/`


### 🔴 REL-024 — Regrouper plusieurs passagers dans un même trajet

**Niveau :** 🔴 avancé · **Dépend de :** REL-016

**User Story**
> En tant que **coordinatrice**, je veux proposer un trajet partagé quand deux personnes vont au même endroit, afin d'économiser des kilomètres.

**Critères d'acceptation**
- [ ] Détection des demandes compatibles (même destination, horaires proches, détour < 20 %).
- [ ] Suggestion « Regrouper » avec gain en km ; tests sur des cas construits.

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Pooling.java` (à créer)
**💡 Indices :** commencez par une recherche gloutonne, documentez ses limites.


### 🔴 REL-025 — Optimiser les tournées de la journée

**Niveau :** 🔴 avancé · **Dépend de :** REL-024

**User Story**
> En tant que **coordinatrice**, je veux une proposition d'organisation de toute la journée, afin de couvrir un maximum de demandes avec les bénévoles disponibles.

**Critères d'acceptation**
- [ ] Modèle d'optimisation (OR-Tools ou heuristique) : affectation et ordre des prises en charge.
- [ ] Comparaison avec l'affectation manuelle sur les données de démo ; méthode dans le wiki.

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Optimizer.java` (à créer)


### 🟡 REL-026 — Demande par téléphone : saisie par la coordinatrice

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-030

**User Story**
> En tant que **coordinatrice**, je veux saisir une demande au téléphone pour une personne sans internet, afin que personne ne soit exclu.

**Critères d'acceptation**
- [ ] Formulaire de saisie rapide avec recherche du passager (ou création).
- [ ] Fiche passager : besoins particuliers, contact d'un proche.

**Fichiers concernés :** `frontend/src/app/pages/phone-request-page.component.ts` (à créer)


### 🔴 REL-027 — Serveur vocal et SMS pour les personnes non connectées

**Niveau :** 🔴 avancé · **Dépend de :** REL-018

**User Story**
> En tant que **personne sans smartphone**, je veux confirmer mon trajet par SMS ou par un appel automatique, afin d'être prévenu sans internet.

**Critères d'acceptation**
- [ ] Interface d'envoi SMS / appel vocal abstraite ; implémentation de test qui écrit dans les logs.
- [ ] Rappel la veille du trajet ; réponse « 1 = je confirme, 2 = j'annule ».

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Notifications.java`
**💡 Indices :** choisissez le fournisseur en Discussions (coût, RGPD).


### 🟡 REL-028 — Intégration continue GitHub Actions

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **équipe**, je veux que chaque PR soit vérifiée automatiquement, afin de ne jamais casser `main`.

**Critères d'acceptation**
- [ ] `mvn verify` (PostGIS en service) et `npm run lint && npm run build` sur chaque PR ; badge dans le README.

**Fichiers concernés :** `.github/workflows/ci.yml` (à créer)


### 🟡 REL-029 — Tests de bout en bout Playwright

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-028

**User Story**
> En tant que **équipe**, je veux que les parcours « demander un trajet » et « organiser un trajet » soient testés, afin d'éviter les régressions.

**Critères d'acceptation**
- [ ] Deux scénarios exécutés en mode démo dans la CI.

**Fichiers concernés :** `frontend/e2e/` (à créer)


### 🟡 REL-030 — API — Comptes et rôles (bcrypt + JWT)

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **coordinatrice**, je veux que chacun n'accède qu'à ce qui le concerne, afin de protéger les données des personnes accompagnées.

**Critères d'acceptation**
- [ ] Connexion, rôles passager / conducteur / coordinatrice ; contrôle des rôles avec Spring Security (ex. `@PreAuthorize`).
- [ ] Un passager ne voit que ses demandes, un conducteur que ses trajets (tests 403).
- [ ] Téléphone stocké chiffré.

**Fichiers concernés :** `backend/src/main/java/fr/relais/web/AuthController.java` (à créer), `backend/src/main/java/fr/relais/security/CurrentUser.java`, `backend/src/main/java/fr/relais/domain/Person.java`


### 🟡 REL-031 — Frontend — Connexion et espaces par rôle

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-030

**User Story**
> En tant que **utilisateur**, je veux arriver sur l'écran qui me concerne après connexion, afin d'aller à l'essentiel.

**Critères d'acceptation**
- [ ] Page `/connexion` ; redirection selon le rôle ; header `Authorization` ajouté par un intercepteur HTTP Angular.
- [ ] Menu adapté au rôle.

**Fichiers concernés :** `frontend/src/app/pages/login-page.component.ts` (à créer), `frontend/src/app/core/api.service.ts`


### 🟡 REL-032 — Espace conducteur : mes trajets

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-031

**User Story**
> En tant que **conducteur bénévole**, je veux voir mes trajets à venir et passés, afin de m'organiser.

**Critères d'acceptation**
- [ ] Liste des trajets à venir (adresse, heure, contact du passager visible 24 h avant seulement).
- [ ] Historique et kilomètres du mois.

**Fichiers concernés :** `frontend/src/app/pages/my-trips-page.component.ts` (à créer)


### 🟡 REL-033 — Espace passager : mes demandes

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-031

**User Story**
> En tant que **passager**, je veux suivre mes demandes et annuler si besoin, afin de prévenir à temps.

**Critères d'acceptation**
- [ ] Liste avec statut en clair ; annulation jusqu'à 2 h avant le départ (motif facultatif).

**Fichiers concernés :** `frontend/src/app/pages/my-requests-page.component.ts` (à créer)


### 🟡 REL-034 — RGPD : registre, durées de conservation, droits

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-030

**User Story**
> En tant que **personne accompagnée**, je veux savoir ce que l'on garde sur moi et pouvoir le faire supprimer, afin de garder la maîtrise de mes données.

**Critères d'acceptation**
- [ ] Page wiki « Données personnelles » complétée : finalités, base légale, durées.
- [ ] Purge automatique des demandes de plus de 24 mois ; export et suppression des données d'une personne.

**Fichiers concernés :** wiki, `backend/src/main/java/fr/relais/web/`


### 🟢 REL-035 — Audit d'accessibilité RGAA

**Niveau :** 🟢 débutant

**User Story**
> En tant que **personne malvoyante**, je veux demander un trajet avec un lecteur d'écran, afin d'être autonome.

**Critères d'acceptation**
- [ ] Audit des écrans « Demander un trajet » et « Accueil » ; corrections bloquantes faites ; résultats dans le wiki.

**Fichiers concernés :** `frontend/src/`


### 🟢 REL-036 — Maquettes graphiques

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux des maquettes pensées pour des publics peu à l'aise avec le numérique, afin de guider le développement.

**Critères d'acceptation**
- [ ] Entretiens ou personas documentés ; maquettes (Figma ou Penpot) des parcours passager et coordinatrice.
- [ ] Présentées en Discussions pour retours.

**Fichiers concernés :** wiki, page Maquettes


### 🔴 REL-037 — Application mobile conducteur (PWA)

**Niveau :** 🔴 avancé · **Dépend de :** REL-032

**User Story**
> En tant que **conducteur bénévole**, je veux installer Relais sur mon téléphone et être notifié, afin de répondre vite aux demandes.

**Critères d'acceptation**
- [ ] Manifeste, service worker, trajets du jour hors ligne ; notifications Web Push.

**Fichiers concernés :** `frontend/`


### 🟡 REL-038 — Statistiques d'impact pour les financeurs

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-022

**User Story**
> En tant que **présidente de l'association**, je veux des chiffres d'impact, afin de rendre compte aux collectivités qui nous financent.

**Critères d'acceptation**
- [ ] Trajets réalisés par motif et par commune, kilomètres, personnes accompagnées, part de trajets en transport en commun.
- [ ] Données agrégées uniquement (aucune personne identifiable) ; export PDF.

**Fichiers concernés :** `backend/src/main/java/fr/relais/web/StatsController.java` (à créer), `frontend/`


### 🔴 REL-039 — Plusieurs territoires et associations

**Niveau :** 🔴 avancé · **Dépend de :** REL-030

**User Story**
> En tant que **fédération d'associations**, je veux accueillir plusieurs associations sur la même instance, afin de mutualiser l'outil.

**Critères d'acceptation**
- [ ] Entité `Territoire` ; isolation stricte des données entre territoires (tests).
- [ ] Paramètres par territoire (barème, plafonds).

**Fichiers concernés :** `backend/src/main/java/fr/relais/domain/`, migrations Flyway


### 🟡 REL-040 — Images Docker de production

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-028

**User Story**
> En tant que **administrateur**, je veux déployer Relais pour une association, afin de l'utiliser pour de vrai.

**Critères d'acceptation**
- [ ] Dockerfiles multi-étapes, `docker-compose.prod.yml`, images publiées sur GitHub Container Registry à chaque tag.

**Fichiers concernés :** `backend/Dockerfile`, `frontend/Dockerfile`, `.github/workflows/`


### 🟡 REL-041 — Durcir la sécurité

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-030

**User Story**
> En tant que **administrateur**, je veux que les données sensibles soient protégées, afin de respecter la confiance des personnes accompagnées.

**Critères d'acceptation**
- [ ] Limitation de débit sur la connexion, en-têtes de sécurité, CORS strict, analyse des dépendances (OWASP Dependency-Check pour Maven, `npm audit`) en CI.
- [ ] Journal d'accès aux fiches passagers.

**Fichiers concernés :** `backend/src/main/java/fr/relais/config/`, `.github/`


### 🟢 REL-042 — Calendrier des disponibilités du bénévole

**Niveau :** 🟢 débutant · **Dépend de :** REL-031

**User Story**
> En tant que **conducteur bénévole**, je veux déclarer mes disponibilités et mes absences (vacances), afin de ne pas être sollicité quand je ne peux pas.

**Critères d'acceptation**
- [ ] Grille hebdomadaire cliquable ; périodes d'absence ; `PUT /api/drivers/me/availability`.

**Fichiers concernés :** `frontend/`, `backend/src/main/java/fr/relais/web/DriverController.java`


### 🟢 REL-043 — Rappel la veille du trajet

**Niveau :** 🟢 débutant · **Dépend de :** REL-018

**User Story**
> En tant que **passager**, je veux recevoir un rappel la veille, afin de ne pas oublier mon rendez-vous.

**Critères d'acceptation**
- [ ] Tâche planifiée à 18 h : rappel aux passagers et conducteurs des trajets du lendemain.

**Fichiers concernés :** `backend/src/main/java/fr/relais/service/Reminders.java` (à créer, tâche `@Scheduled`)


### 🟡 REL-044 — Types TypeScript générés depuis l'OpenAPI

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-028

**User Story**
> En tant que **développeur**, je veux que les types du front suivent l'API automatiquement, afin d'éviter les décalages.

**Critères d'acceptation**
- [ ] Script `npm run gen:api` (openapi-typescript, à partir de `/openapi.json` exposé par springdoc) ; vérification en CI.

**Fichiers concernés :** `frontend/package.json`, `frontend/src/app/core/models.ts`


### 🟢 REL-045 — Glossaire et cahier des charges : relecture

**Niveau :** 🟢 débutant

**User Story**
> En tant que **nouvel arrivant**, je veux comprendre le fonctionnement d'un service de transport solidaire, afin de prendre des tickets métier.

**Critères d'acceptation**
- [ ] Glossaire d'au moins 15 termes (TAD, GTFS, indemnités kilométriques…) ; chaque règle a un exemple.

**Fichiers concernés :** wiki, page Cahier des charges


### 🟢 REL-046 — Animer le kanban et la définition de « terminé »

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux des règles de fonctionnement claires, afin de travailler ensemble sans friction.

**Critères d'acceptation**
- [ ] Définitions de « prêt » et « terminé » dans le wiki ; revue du backlog ; premier point hebdo dans Discussions.

**Fichiers concernés :** wiki, kanban


### 🟡 REL-047 — Annulations et absences : gestion des imprévus

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-019

**User Story**
> En tant que **coordinatrice**, je veux être alertée quand un conducteur se désiste, afin de trouver un remplaçant à temps.

**Critères d'acceptation**
- [ ] Désistement d'un conducteur → demande remise « pending » et marquée urgente si départ < 24 h.
- [ ] Bandeau « Urgences » en haut de la coordination.

**Fichiers concernés :** `backend/`, `frontend/`


### 🟡 REL-048 — Évaluation du trajet

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-022

**User Story**
> En tant que **passager**, je veux dire si le trajet s'est bien passé, afin d'aider l'association à améliorer le service.

**Critères d'acceptation**
- [ ] Questionnaire en 2 questions après le trajet ; résultats agrégés pour la coordinatrice (pas de notation publique des bénévoles).

**Fichiers concernés :** `frontend/`, `backend/`


### 🟢 REL-049 — Afficher les distances et horaires à la française

**Niveau :** 🟢 débutant

**User Story**
> En tant que **utilisateur**, je veux lire « mar. 15 déc. à 9 h 30 » et « 12,5 km », afin de comprendre sans effort.

**Critères d'acceptation**
- [ ] Fonctions de formatage centralisées (`Intl`) et testées ; utilisées partout.

**Fichiers concernés :** `frontend/src/app/core/format.ts` (à créer)


### 🟡 REL-050 — Import des bénévoles depuis un tableur

**Niveau :** 🟡 intermédiaire · **Dépend de :** REL-030

**User Story**
> En tant que **coordinatrice**, je veux importer la liste des bénévoles depuis notre fichier Excel, afin de démarrer sans tout ressaisir.

**Critères d'acceptation**
- [ ] Import CSV/XLSX avec aperçu, détection des doublons et rapport d'erreurs ligne par ligne.

**Fichiers concernés :** `backend/src/main/java/fr/relais/web/ImportController.java` (à créer)

