# Architecture technique — Relais

## 1. Vue d'ensemble

```
┌──────────────┐   HTTP/JSON   ┌─────────────┐   SQL   ┌────────────────────┐
│   Angular    │ ◀───────────▶ │ Spring Boot │ ──────▶ │ PostgreSQL+PostGIS │
│    :4200     │               │    :8000    │         └────────────────────┘
└──────────────┘               └──────┬──────┘
                                      │ (à venir)
                   ┌─────────────────┼──────────────────┐
                   ▼                 ▼                  ▼
             API Adresse (BAN)   OSRM (itinéraires)   GTFS (horaires)
```

## 2. Modèle de données

| Table | Colonnes principales |
|---|---|
| `people` | id, first_name, last_initial, role (passenger / driver / coordinator), village, lat, lon, max_pickup_km |
| `trip_requests` | id, passenger_id, driver_id, purpose, pickup_*, dest_*, depart_at, needs_return, wheelchair, notes, status, created_at |
| `availabilities` | id, driver_id, weekday, start_hour, end_hour |

Statuts d'une demande : `pending` → `assigned` → `confirmed` → `done` (ou `cancelled`).

Le schéma est créé et modifié uniquement par les migrations **Flyway** (`backend/src/main/resources/db/migration`, `V1__init.sql`, puis `V2__...`). Hibernate vérifie au démarrage que les entités correspondent au schéma (`ddl-auto: validate`).

## 3. Arborescence

```
backend/src/main/java/fr/relais/
  config/      paramètres (RelaisProperties), CORS
  domain/      entités JPA (Person, TripRequest, Availability), énumérations, villages de démo
  repository/  accès à la base (Spring Data JPA)
  service/     Geo (distances), Matching (classement), Transit (transports en commun) — sans Spring ni base
  security/    utilisateur courant
  web/         contrôleurs REST (demandes et candidats, conducteurs, santé), objets d'échange (Dtos)
  demo/        données de démo injectées au démarrage
backend/src/main/resources/
  application.yml, db/migration/ (Flyway)
backend/src/test/java/fr/relais/   tests JUnit
frontend/src/app/
  pages/       Accueil, Demander un trajet, Coordination, Conducteurs
  components/  en-tête, bandeau « données factices »
  core/        api.service.ts (appels HTTP + repli), models.ts, labels.ts, mock-data.ts
frontend/src/environments/   adresse de l'API, mode démo (GitHub Pages)
```

## 4. API REST

| Méthode | Route | Description |
|---|---|---|
| GET | `/health` | État de l'API et de la base |
| GET | `/docs` | Documentation interactive (Swagger UI) ; description OpenAPI sur `/openapi.json` |
| GET | `/api/requests?status=pending` | Demandes (coordination) |
| POST | `/api/requests` | Nouvelle demande |
| GET | `/api/requests/{id}/candidates` | Conducteurs proposés |
| POST | `/api/requests/{id}/assign?driver_id=` | Affectation (REL-004) |
| GET | `/api/drivers` | Conducteurs |

## 5. Stratégie de tests

- **Tests unitaires JUnit** des règles métier dans `backend/src/test/java/fr/relais/service/` (distances, disponibilités, classement) : ils tournent sans base de données.
- **Tests des contrôleurs** dans `backend/src/test/java/fr/relais/web/` (Mockito pour remplacer la base, ou `@WebMvcTest`).
- Un test lié à un ticket non fait est marqué `@Disabled("REL-0XX : à implémenter")`.
- Les champs JSON de l'API sont en snake_case (`passenger_id`, `depart_at`…), comme dans les types du frontend.
- Jamais de vraie donnée personnelle dans les tests ou les captures d'écran.
