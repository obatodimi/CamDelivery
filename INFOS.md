# CamDelivery

Plateforme de gestion des livraisons urbaines par motos (Douala, Cameroun).

Projet tutoré CDWFS — Projets Django (e-commerce et logistique urbaine) — Projet n°1.
Équipe : Groupe XX (à compléter).

> **Données fictives.** Aucun numéro de téléphone, mot de passe ou donnée de client réel n'est utilisé. Les tarifs sont des valeurs de démonstration, sans lien avec des tarifs réels du Cameroun.

---

## 1. Présentation

CamDelivery permet de créer, affecter, suivre et historiser des livraisons effectuées par des livreurs à moto, avec gestion des échecs de livraison.

**Acteurs :** Administrateur, Gestionnaire, Livreur, Client.

**Cycle de vie d'une livraison :**
`créée → affectée → récupérée → en livraison → livrée` ou `échouée` (avec motif : absent, injoignable, adresse introuvable).

**Règles métier principales :**

- une livraison n'a qu'une seule affectation active ;
- seul le livreur affecté peut mettre à jour sa mission ;
- les transitions de statut interdites sont rejetées ;
- chaque changement de statut est historisé ;
- le tarif est toujours calculé côté serveur.

Le détail figure dans le cahier des charges (`docs/`).

## 2. Stack technique

| Couche           | Technologie                                                |
| ---------------- | ---------------------------------------------------------- |
| Front-end        | Vue.js, Vite, Vue Router, Pinia, Axios                     |
| Back-end         | Python, Django, Django REST Framework, django-cors-headers |
| Base de données | MongoDB (local) via `django-mongodb-backend`             |
| Authentification | JWT (SimpleJWT), à venir                                  |
| Tests            | Framework de test de Django / DRF                          |

Vue.js communique avec l'API Django uniquement par HTTP/JSON. Aucun accès direct à la base depuis le navigateur. Node.js sert uniquement à l'outillage du front-end.

## 3. Structure du dépôt

```
groupe-XX-camdelivery/
  backend/     API Django (config/, core/, migrations, tests)
  frontend/    Application Vue.js (package.json)
  docs/        Cahier des charges, diagrammes UML, maquettes, documentation de l'API
  fixtures/    Données de démonstration fictives
  .env.example
  README.md
```

## 4. Prérequis

| Outil                    | Remarque                                                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Python                   | Version compatible avec Django et le connecteur MongoDB (3.12 ou 3.13 recommandé ; vérifier avant d'installer une version très récente) |
| Node.js                  | Version LTS récente, avec npm                                                                                                              |
| MongoDB Community Server | En local, configuré en replica set (voir 5.3)                                                                                              |
| mongosh                  | Pour initialiser et inspecter la base                                                                                                       |
| Git                      | Pour le versionnement                                                                                                                       |

Vérification :

```bash
python --version
node --version
mongod --version
mongosh --version
```

## 5. Installation du back-end

Toutes les commandes se lancent depuis le dossier `backend/`.

### 5.1 Environnement virtuel et dépendances

**Windows (PowerShell ou cmd) :**

```powershell
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
```

**Linux / macOS :**

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
```

Le préfixe `(venv)` doit apparaître dans le terminal. Utiliser `python -m pip` garantit que les paquets sont installés dans le venv actif.

Si `requirements.txt` est à régénérer :

```bash
python -m pip install "django==6.0.*" "django-mongodb-backend==6.0.*" djangorestframework django-cors-headers
python -m pip freeze > requirements.txt
```

La version du connecteur `django-mongodb-backend` doit correspondre à celle de Django (série 6.0 pour Django 6.0).

### 5.2 Variables d'environnement

Les paramètres sensibles ne sont jamais écrits dans Git. Copier `.env.example` vers `.env` (ignoré par Git) et l'adapter si besoin.

Contenu de `.env.example` :

```
# Connexion MongoDB
MONGO_URI=mongodb://127.0.0.1:27017/?directConnection=true
MONGO_DB_NAME=camdelivery
```

`settings.py` lit ces deux variables dans l'environnement et utilise ces mêmes valeurs par défaut en local. Sans fichier `.env`, la configuration locale standard fonctionne donc telle quelle.

### 5.3 MongoDB en local (replica set)

Les transactions (utilisées pour l'affectation d'une livraison) exigent un replica set, même à un seul nœud.

1. Ouvrir `mongod.cfg` (Windows : `C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg`) en administrateur et ajouter :

   ```yaml
   replication:
     replSetName: rs0
   ```
2. Redémarrer le service MongoDB (PowerShell administrateur) :

   ```powershell
   net stop MongoDB
   net start MongoDB
   ```
3. Initialiser le replica set, une seule fois, dans `mongosh` :

   ```js
   rs.initiate()
   ```
4. Vérifier avec `rs.status()` : le nœud doit être `PRIMARY`.

### 5.4 Initialisation de la base

```bash
python manage.py makemigrations admin auth contenttypes
python manage.py migrate
```

- `makemigrations` génère les migrations adaptées à MongoDB (dossier `mongo_migrations/`).
- `migrate` les applique et crée les premières collections.

Vérification dans `mongosh` :

```js
use camdelivery
show collections
```

Création d'un compte administrateur :

```bash
python manage.py createsuperuser
```

Données de démonstration (disponibles à partir du Rendu 2) :

```bash
python manage.py loaddata fixtures/demo.json
```

### 5.5 Lancer l'API

```bash
python manage.py runserver
```

L'API répond sur `http://127.0.0.1:8000/`. Test de santé :

```
GET http://127.0.0.1:8000/api/health/
→ {"status": "ok", "service": "CamDelivery API"}
```

La racine `/` n'a pas de page : elle renvoie une erreur 404, ce qui est normal.

## 6. Installation du front-end

Depuis le dossier `frontend/` :

```bash
npm install
cp .env.example .env      # Windows : copy .env.example .env
npm run dev
```

Contenu de `frontend/.env.example` :

```
VITE_API_URL=http://127.0.0.1:8000/api
```

L'application est servie sur `http://localhost:5173`. La page d'accueil appelle `/api/health/` et affiche l'état de l'API. Cette origine doit figurer dans `CORS_ALLOWED_ORIGINS` du back-end (déjà configuré).

Pour lancer l'ensemble, ouvrir deux terminaux : un pour `python manage.py runserver` (dossier `backend/`), un pour `npm run dev` (dossier `frontend/`).

## 7. API REST

| Méthode | Route                                | Rôle             | Statut     |
| -------- | ------------------------------------ | ----------------- | ---------- |
| GET      | `/api/health/`                     | Public            | Disponible |
| POST     | `/api/auth/login/`                 | Public            | À venir   |
| POST     | `/api/livraisons/`                 | Gestionnaire      | À venir   |
| GET      | `/api/livraisons/`                 | Selon le rôle    | À venir   |
| POST     | `/api/livraisons/{id}/affecter/`   | Gestionnaire      | À venir   |
| PATCH    | `/api/livraisons/{id}/statut/`     | Livreur affecté  | À venir   |
| GET      | `/api/livraisons/{id}/historique/` | Rôles concernés | À venir   |
| GET      | `/api/statistiques/`               | Gestionnaire      | À venir   |

Codes HTTP : 200/201 succès, 400 données invalides, 401 non authentifié, 403 accès interdit, 404 introuvable, 409 conflit métier (déjà affectée, livreur indisponible, transition interdite).

La documentation interactive de l'API (Swagger) et la collection Postman seront ajoutées dans `docs/`.

## 8. Tests

Depuis `backend/` :

```bash
python manage.py test
```

Les tests couvrent les succès, les échecs métier et les permissions : affectation valide, livreur indisponible, double affectation, transition illégale, mission d'un autre livreur, calcul du tarif, historisation, accès client limité.

## 9. Scénario de démonstration

1. Le gestionnaire se connecte et crée une livraison vers Bonamoussadi.
2. Il l'affecte à un livreur disponible.
3. Le livreur se connecte, récupère le colis puis le marque livré.
4. Le client suit les étapes de son colis.
5. Le tableau de bord se met à jour.

Le tout se fait via l'interface, sans intervention directe dans la base.

## 10. Conventions de travail Git

- Une branche par fonctionnalité (`feature/nom-court`), fusionnée par pull request relue par un autre membre.
- Au moins 3 contributions significatives par étudiant et par semaine.
- Messages de commit explicites (`feat:`, `fix:`, `test:`, `docs:`).
- Tags de livraison : `v0.1` (Rendu 1), `v0.2` (Rendu 2), `v1.0` (Rendu 3).
- Ne jamais committer `.env`, `venv/` ni `node_modules/`.

## 11. Dépannage

| Symptôme                                                         | Cause probable                                             | Solution                                                                        |
| ----------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `ModuleNotFoundError: No module named 'django_mongodb_backend'` | Connecteur absent du venv                                  | `python -m pip install "django-mongodb-backend==6.0.*"` avec `(venv)` actif |
| `Application labels aren't unique, duplicates: corsheaders`     | Application déclarée deux fois                           | Garder une seule occurrence dans `INSTALLED_APPS`                             |
| `ImportError: Couldn't import Django`                           | Django absent du venv ou venv non activé                  | Activer le venv, puis `python -m pip install -r requirements.txt`             |
| VS Code ne sélectionne pas l'interpréteur (`ENOENT`)          | Chemin Python introuvable ou faux alias du Microsoft Store | Choisir `backend\venv\Scripts\python.exe` via « Enter interpreter path »    |
| Page 404 sur `http://127.0.0.1:8000/`                           | Aucune route à la racine                                  | Ouvrir `/api/health/`                                                         |
| « API injoignable » dans le front                               | Django arrêté ou CORS                                    | Lancer le back-end et vérifier `CORS_ALLOWED_ORIGINS`                        |

## 12. Équipe

| Membre    | Rôle | Fonctionnalité présentée |
| --------- | ----- | --------------------------- |
| OBATO     |       |                             |
| TCHINDA   |       |                             |
| TIAM      |       |                             |
| YLLANE    |       |                             |
| CHRISTIAN |       |                             |

## 13. Documentation associée

- Cahier des charges : `docs/`
- Diagrammes UML : cas d'utilisation, classes de domaine et de conception, séquences (authentification, création, affectation, statut) dans `docs/`
