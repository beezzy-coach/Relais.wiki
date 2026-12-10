# Maquettes (wireframes) — Relais

Maquettes texte de départ. Les maquettes graphiques sont à réaliser par l'équipe (ticket REL-036) et à ajouter ici.

## 1. Demander un trajet — `/demande` (cible REL-002 : une question par écran)

```
┌────────────────────────────────────────────┐
│ Étape 2 sur 5                              │
│                                            │
│   Où devez-vous aller ?                    │
│   ┌──────────────────────────────────┐     │
│   │ Centre hospitalier de Guéret   ▼ │     │
│   └──────────────────────────────────┘     │
│                                            │
│   [ ◀ Retour ]            [ Continuer ▶ ]  │
└────────────────────────────────────────────┘
```

## 2. Coordination — `/coordination`

```
┌─────────────────────────────────────────────┬───────────────────────────┐
│ Départ   | Passager      | Trajet  | Statut  │ Conducteurs proposés      │
│ mar. 9h  | Odette M.     | Felletin→Guéret   │ 🚌 Bus ligne 3, 8h12 (REL-015)
│          | 🩺 Santé      |         | À organ.│ Martine B. (Guéret) à 12 km [Proposer]
│ mar. 11h | Marcel N. 🛒  | ...     | ...     │ Jacques A. (Ahun) à 21 km   [Proposer]
└─────────────────────────────────────────────┴───────────────────────────┘
```

## 3. Conducteurs — `/conducteurs`

Tableau : bénévole, village, rayon, disponibilités de la semaine (REL-011), trajets du mois.

## 4. Espace conducteur — `/mes-trajets` (REL-032)

Trajets à venir (adresse visible 24 h avant), bouton « Trajet effectué » (REL-022).

## 5. Page 404 (REL-001)

« Mauvaise route ! 🚗 » + boutons « Demander un trajet » et « Accueil ».
