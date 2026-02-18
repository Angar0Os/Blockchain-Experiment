# Blockchain Python

Une implémentation simple d'une blockchain avec une API REST en Flask.

---

## Prérequis

- **Python 3.14+** — [Télécharger ici](https://www.python.org/downloads/)  
  Assure-toi que Python est bien ajouté au PATH lors de l'installation.

---

## Démarrage

Double-clique sur `start.bat` ou lance-le depuis un terminal :

```bash
start.bat
```

## Endpoints disponibles

| Méthode | Route | Description |
|--------|-------|-------------|
| `GET` | `/chain` | Retourne la blockchain complète |
| `GET` | `/mine` | Mine un nouveau bloc |
| `POST` | `/transactions/new` | Crée une nouvelle transaction |
| `POST` | `/nodes/register` | Enregistre des nœuds voisins |
| `GET` | `/nodes/resolve` | Résout les conflits (consensus) |


---

## Dépendances

- [Flask](https://flask.palletsprojects.com/) — Serveur web
- [Requests](https://docs.python-requests.org/) — Appels HTTP entre nœuds
