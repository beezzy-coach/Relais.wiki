# Architecture technique — Relais

## 1. Vue d'ensemble

```
┌──────────────┐   HTTP/JSON   ┌────────────┐   SQL   ┌────────────────────┐
│ React (Vite) │ ◀───────────▶ │  FastAPI   │ ──────▶ │ PostgreSQL+PostGIS │
│   :5173      │               │   :8000    │         └────────────────────┘
└──────────────┘               └─────┬──────┘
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

## 3. Arborescence

```
backend/app/
  core/        config, base de données, utilisateur courant
  routers/     requests (demandes, candidats), drivers, health
  services/    geo.py (distances), matching.py (classement), transit.py (transports en commun)
  places.py    villages de démo
  seed.py      données de démo
frontend/src/
  pages/       Accueil, Demander un trajet, Coordination, Conducteurs
  lib/         http.ts, api.ts, labels.ts, mockData.ts
```

## 4. API REST

| Méthode | Route | Description |
|---|---|---|
| GET | `/health` | État de l'API et de la base |
| GET | `/api/requests?status=pending` | Demandes (coordination) |
| POST | `/api/requests` | Nouvelle demande |
| GET | `/api/requests/{id}/candidates` | Conducteurs proposés |
| POST | `/api/requests/{id}/assign?driver_id=` | Affectation (REL-004) |
| GET | `/api/drivers` | Conducteurs |

## 5. Stratégie de tests

- **Doctests** dans `app/services/` (distances, disponibilités, classement) ; **tests d'API** dans `backend/tests/`.
- Un test lié à un ticket non fait est marqué `@pytest.mark.skip(reason="REL-0XX")`.
- Jamais de vraie donnée personnelle dans les tests ou les captures d'écran.
