# Predict with SMV

Un petit projet Python qui montre comment entraîner un classificateur SVM (Support Vector Machine) sur un jeu de données simple, exposer la prédiction via une API FastAPI, et orchestrer un workflow avec Temporal.

## Présentation

Le projet contient :

- `main.py` : API FastAPI qui entraîne un SVM simple en mémoire, expose des points de terminaison de prédiction et de performance, et supporte l’orchestration Temporal.
- `activities.py` : activités Temporal qui appellent l’API FastAPI pour effectuer la prédiction et récupérer les performances.
- `workflow.py` : définition du workflow Temporal qui exécute deux activités (`call_predict` et `call_perf`).
- `worker.py` : worker Temporal qui exécute les workflows et les activités.

## Fonctionnalités

- Entraînement d’un modèle SVM sur un petit ensemble de mots (`robe`, `fourchette`, `assiette`, etc.).
- Encodage one-hot des mots.
- Prédiction des classes `cuisine` ou `vetement`.
- Suivi des métriques `loss`, `accuracy` et `error_rate` pendant l’entraînement.
- Exposition d’une image de performance via un endpoint.
- Orchestration Temporal pour appeler la prédiction puis récupérer la performance.

## Installation

1. Cloner le dépôt ou copier les fichiers dans un dossier local.
2. Créer un environnement virtuel Python :

```bash
python3 -m venv venv
source venv/bin/activate
```

3. Installer les dépendances :

```bash
pip install -r requirements.txt
```

## Exécution

### 1. Démarrer le service FastAPI

```bash
uvicorn main:app --reload
```

Par défaut, l’API sera disponible sur `http://127.0.0.1:8000`.

### 2. Démarrer le worker Temporal

Avant de lancer le worker, assurez-vous d’avoir un serveur Temporal en fonctionnement sur `localhost:7233`.

Puis exécutez :

```bash
python worker.py
```

### 3. Utiliser l’API

#### Prédiction

Envoyer une requête POST à :

- `http://127.0.0.1:8000/predict`

Corps JSON :

```json
{
  "mot": "robe"
}
```

Réponse attendue :

```json
{
  "prediction": "vetement"
}
```

#### Performance numérique

GET `http://127.0.0.1:8000/show_perf_as_number`

Renvoie les métriques d’entraînement : `accuracy`, `error_rate`, `loss`.

#### Performance graphique

GET `http://127.0.0.1:8000/show_perf_as_graph`

Renvoie un fichier PNG généré contenant les courbes de `loss`, `accuracy` et `error`.

#### Orchestration Temporal

POST `http://127.0.0.1:8000/orchestrate`

Corps JSON :

```json
{
  "mot": "tasse"
}
```

Ce endpoint démarre un workflow Temporal qui :

1. appelle `call_predict` pour prédire la catégorie,
2. appelle `call_perf` pour récupérer les métriques.

La réponse contient les deux résultats.

## Structure des fichiers

- `main.py` : entraînement, API, prédiction et visualisation de performance.
- `activities.py` : appels HTTP vers l’API depuis Temporal.
- `workflow.py` : définition du workflow Temporal avec exécution séquentielle des activités.
- `worker.py` : worker Temporal qui enregistre le workflow et les activités.
- `requirements.txt` : dépendances Python.

## Notes importantes

- Le modèle est réentraîné à chaque démarrage de `main.py`.
- Le vocabulaire est fixe et limité aux mots définis dans `main.py`.
- Si un mot inconnu est envoyé, une erreur `KeyError` peut survenir dans l’encodage one-hot.
- Temporal doit être installé et en cours d’exécution séparément si vous utilisez l’orchestration.

## Améliorations possibles

- Ajouter la gestion des mots inconnus ou un vocabulaire dynamique.
- Séparer le pipeline d’entraînement et d’inférence dans des modules distincts.
- Sauvegarder et recharger le modèle plutôt que de le réentraîner à chaque lancement.
- Ajouter des tests automatisés pour l’API et le workflow.

## Dépendances

- `numpy`
- `fastapi`
- `uvicorn`
- `matplotlib`
- `temporalio`
- `requests`

---

Bonne exploration !