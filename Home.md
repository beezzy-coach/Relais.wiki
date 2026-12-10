# 🚗 Relais

> Un **service de covoiturage solidaire** pour les zones rurales : Relais met en relation les personnes sans véhicule (personnes âgées, demandeurs d'emploi, jeunes) et des conducteurs bénévoles de leur territoire, pour les trajets essentiels — rendez-vous médical, courses, entretien d'embauche. Les transports en commun sont toujours proposés d'abord.

**Relais est un projet open source** développé ticket après ticket, avec une revue de code systématique.

Le squelette fonctionne déjà de bout en bout (base → API → mise en relation → interface). Les fonctionnalités manquantes sont marquées dans le code par :

```python
# TODO: À implémenter par le développeur (REL-0XX)
```

… et chaque `REL-0XX` correspond à une User Story détaillée dans le [Backlog](Backlog) et à une **issue GitHub** suivie sur le **kanban du projet**.

> 💡 **Tout est fictif au départ.** Le seed crée 7 villages de la Creuse, une coordinatrice, 6 conducteurs bénévoles, 8 passagers et 12 demandes de trajet. Les tickets « géomatique » branchent ensuite le géocodage (Base adresse nationale), les itinéraires (OSRM) et les horaires de transport (GTFS).

---

## 🧱 Stack

| Couche | Techno |
|---|---|
| Frontend | React 18, TypeScript, Vite, React Router |
| Backend | Python 3.12, FastAPI, Pydantic v2 |
| Base de données | PostgreSQL 16 + PostGIS, SQLAlchemy 2, Alembic |
| Tests | pytest (+ doctests), TestClient FastAPI |
| Infra locale | Docker Compose |
| Données ouvertes (à venir) | [API Adresse](https://adresse.data.gouv.fr/), [transport.data.gouv.fr](https://transport.data.gouv.fr/) (GTFS), [OpenStreetMap](https://www.openstreetmap.org/) / OSRM |

## 🚀 Démarrage rapide

**Prérequis :** [Docker Desktop](https://www.docker.com/products/docker-desktop/) et Git. C'est tout.

```bash
git clone https://github.com/beezzy-coach/Relais.git
cd Relais
cp .env.example .env
docker compose up --build
```

Puis ouvrir :

| Service | URL |
|---|---|
| 🖥️ Application | http://localhost:5173 |
| 📘 API — doc interactive (Swagger) | http://localhost:8000/docs |
| 🔌 API — santé | http://localhost:8000/health |
| 🚗 API — demandes | http://localhost:8000/api/requests |
| 🗄️ Adminer (UI SQL) | http://localhost:8080 — système *PostgreSQL*, serveur `db`, utilisateur/mot de passe/base `relais` |

Au démarrage, le backend applique les migrations et injecte les **données de démo** : *Claire*, coordinatrice de l'association, ses bénévoles et les demandes des prochains jours.

### Sans Docker (optionnel)

```bash
# Terminal 1 — base de données seule
docker compose up db

# Terminal 2 — API
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements-dev.txt
alembic upgrade head && python -m app.seed
uvicorn app.main:app --reload

# Terminal 3 — frontend
cd frontend
npm install
npm run dev
```

> 💡 Si l'API n'est pas joignable, le frontend affiche des **données factices** (avec un bandeau d'avertissement) : vous pouvez travailler sur l'UI seule.

### Commandes utiles

```bash
cd backend && pytest                    # tests (dont les doctests de app/services)
cd backend && ruff check . && mypy app  # lint + typage
cd backend && alembic revision --autogenerate -m "..."   # nouvelle migration
cd frontend && npm run build            # build de production du front
docker compose down -v                  # tout arrêter ET effacer la base
```

## ✅ Ce qui est déjà fait / 🚧 ce qui reste à faire

| Fonctionnalité | État |
|---|---|
| Docker Compose (PostgreSQL + PostGIS, API, front, Adminer) | ✅ |
| Modèles `Person`, `TripRequest`, `Availability` + migration + seed fictif | ✅ |
| Distances (haversine, estimation routière), disponibilités, classement des conducteurs | ✅ (à affiner : REL-005, REL-006, REL-008) |
| `GET/POST /api/requests`, `GET /api/requests/{id}/candidates`, `GET /api/drivers` | ✅ |
| Pages Accueil, Demander un trajet, Coordination, Conducteurs | ✅ (partielles) |
| Affectation, réponse du conducteur, notifications | 🚧 REL-004, REL-018, REL-019 |
| Géocodage, itinéraires, transports en commun | 🚧 REL-012, REL-014 à REL-017 |
| Frais kilométriques et relevés | 🚧 REL-020 à REL-022 |
| Comptes, rôles et RGPD | 🚧 REL-030 à REL-034 |
| Trajets partagés, optimisation des tournées | 🚧 REL-024, REL-025 |
| CI GitHub Actions, tests de bout en bout | 🚧 REL-028, REL-029 |

## 💬 Communication

L'équipe échange dans **[Discussions](https://github.com/beezzy-coach/Relais/discussions)** (annonces, questions techniques, entraide, idées, points hebdo, sondages). Commencez par le message de bienvenue épinglé et présentez-vous ! Les règles d'usage sont dans [Contribuer](Contribuer).

## 🤝 Contribuer

Lisez [Contribuer](Contribuer), choisissez un ticket 🟢 dans la colonne **À faire** du kanban et lancez-vous !

## 📄 Licence

MIT.
