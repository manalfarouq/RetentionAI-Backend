# RetentionAI : backend

API pour les ressources humaines : elle estime le risque de départ d'un salarié et, si ce risque est élevé, propose trois actions de rétention rédigées par Gemini.

Interface associée : [frontend React](https://github.com/manalfarouq/RetentionAI-frontend).

## Vue d'ensemble

```mermaid
flowchart LR
  U[Interface RH] -->|profil et jeton| A[API FastAPI]
  A --> M[Régression logistique]
  A -->|risque élevé| G[Gemini 2.5 Flash]
  A --> D[(PostgreSQL)]
```

## Résultats

Le modèle est entraîné sur un jeu public de 1 470 salariés, dont 237 départs (16 %). Mesures sur 294 salariés de test, dans [ml_service.ipynb](app/services/ml_service.ipynb) :

| Mesure | Régression logistique (retenue) | Random Forest |
|---|---|---|
| Rappel | **0,723** | 0,574 |
| AUC, validation croisée | **0,798** | 0,774 |
| AUC, test | 0,788 | **0,802** |
| F1 | 0,466 | **0,486** |
| Exactitude | 0,735 | **0,806** |

La régression logistique est retenue parce qu'elle manque moins de départs. Son exactitude est inférieure à celle d'un modèle qui répondrait toujours « reste » (84 %) : elle accepte des fausses alertes pour repérer plus de départs.

## Démarrage

Il faut Docker et une clé [Gemini](https://aistudio.google.com/apikey). Le fichier Compose démarre aussi l'interface : les deux dépôts doivent être côte à côte.

```bash
git clone https://github.com/manalfarouq/RetentionAI-frontend.git
git clone https://github.com/manalfarouq/RetentionAI-Backend.git
cd RetentionAI-Backend
cp .env.example .env        # renseigner les valeurs « change_me »
docker compose up -d --build
```

L'API répond sur `http://localhost:8001/docs`. Pour l'API seule : `docker compose up -d --build db backend`.

## API

| Route | Rôle | Jeton |
|---|---|---|
| `POST /signup`, `POST /login` | compte et jeton JWT | aucun |
| `POST /predict` | probabilité de départ, et plan si le risque est élevé | paramètre `token` |
| `POST /generate-retention-plan` | trois actions, à partir de 50 % de risque | en-tête `token` |
| `GET /GetAllEmployees` | profils et dernière prédiction | paramètre `token` |

Les 20 variables attendues par `/predict` sont décrites dans [PredictRequest_schema.py](app/schemas/PredictRequest_schema.py).

## Tests

Un test (`pytest`) vérifie le format du plan de rétention avec une réponse simulée.

## Limites

- Un score de départ peut reproduire des biais (âge, situation familiale). Il doit ouvrir une discussion, jamais décider seul.
- Le jeton passe dans l'adresse pour deux routes et peut donc apparaître dans les journaux ; un en-tête serait préférable.
- `/GetAllEmployees` renvoie les profils de tous les comptes.
- Le modèle a été enregistré avec scikit-learn 1.3.2 : les versions récentes le chargent avec un avertissement.
