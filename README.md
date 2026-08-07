# kpi-motoculture
kpi-motoculture

# run project
```bash
su nodeuser
```
backend
```bash
cd backend
node server.js

```
frontend
```bash
npm install
npm run dev
npm run build
```
move file in the folder /dist, to /var/www/html/xxxxxxxx
```bash
dans le dossier : 
cp -r dist/ /home/nodeuser/
su debian
sudo cp -r /home/nodeuser/dist/ /var/www/html/kpi.motoculture.ddvs.fr/
sudo cp -r /var/www/html/kpi.motoculture.ddvs.fr/dist/* /var/www/html/kpi.motoculture.ddvs.fr/


sudo cp -r /var/www/html/kpi.motoculture.ddvs.fr/dist/assets/ /var/www/html/kpi.motoculture.ddvs.fr/
sudo cp -r /var/www/html/kpi.motoculture.ddvs.fr/dist//index.html /var/www/html/kpi.motoculture.ddvs.fr/
sudo cp -r /var/www/html/kpi.motoculture.ddvs.fr/dist/logo192.png /var/www/html/kpi.motoculture.ddvs.fr/
sudo cp -r /var/www/html/kpi.motoculture.ddvs.fr/dist/logo512.png /var/www/html/kpi.motoculture.ddvs.fr/

sudo rm -r /var/www/html/kpi.motoculture.ddvs.fr/dist/
```
create the host nginx
# architecture
```
motoculture/
├── .gitignore
├── README.md
├── docker-compose.yml          (optionnel)
│
├── nginx/
│   └── motoculture.conf
│
├── backend/
│   ├── .env.example
│   ├── package.json
│   ├── server.js
│   ├── models/
│   │   └── database.js
│   ├── middleware/
│   │   └── auth.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── dashboard.js
│   │   ├── factures.js
│   │   ├── produits.js
│   │   └── misc.js             (devis + clients)
│   └── services/
│       └── vosfactures.js
│
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── index.html
    └── src/
        ├── main.js
        ├── App.vue
        ├── router/
        │   └── index.js
        ├── stores/
        │   └── auth.js
        ├── composables/
        │   └── api.js              ← fichier manquant qui bloquait le build
        ├── views/
        │   ├── LoginView.vue
        │   ├── DashboardView.vue
        │   ├── FacturesView.vue
        │   └── PiecesView.vue
        └── components/
            ├── KpiCard.vue
            ├── NavBar.vue
            ├── ChartCA.vue
            └── SyncButton.vue
```

# DDVS Motoculture — Dashboard

Tableau de bord de gestion d'activité pour **DDVS Motoculture**.  
Synchronise les données depuis **VosFactures** dans une base SQLite locale, et expose une API REST consommable par le frontend Vue ou tout programme externe.

---

## Stack technique

| Couche       | Technologie          | Port |
|--------------|----------------------|------|
| Frontend     | Vue 3 + Vite         | 8400 |
| Backend API  | Node.js + Express    | 8402 |
| Base données | SQLite (better-sqlite3) | — |
| Reverse proxy| Nginx                | 8400 |

---

## Installation & démarrage

### 1. Configurer l'environnement

```bash
cd backend
cp .env.example .env
# Éditer .env avec ta clé VosFactures
```

### 2. Lancer avec Docker Compose (recommandé)

```bash
docker-compose up -d
```

### 3. Lancer manuellement

```bash
# Backend
cd backend
npm install
node server.js

# Frontend (dev)
cd frontend
npm install
npm run dev
npm run build

```

---

## Configuration `.env`

```env
VOSFACTURES_DOMAIN=mondomaine       # sous-domaine sans .vosfactures.fr
VOSFACTURES_API_KEY=XXXXXXXXXXXXXXX # Paramètres > Intégrations > API
JWT_SECRET=chaine_aleatoire_longue
ADMIN_PASSWORD=admin123
DB_PATH=/data/motoculture.db
PORT=8402
```

---

### logo dans le site web
convertis l'img en .ico
favicon.io

```bash
# met les img dans l'environnement frontend
cp ton-logo.ico frontend/public/favicon.ico
cp ton-logo-192.png frontend/public/logo192.png
cp ton-logo-512.png frontend/public/logo512.png

cp logo-192.png frontend/src/assets/logo.png
nano index.html
<head>
  <link rel="icon" type="image/x-icon" href="/favicon.ico">

nano frontend/src/views/LoginView.vue
  <img src="@/assets/logo.png" alt="DDVS Motoculture" class="login-logo-img" />
.login-logo-img {
  width: 80px;
  height: 80px;
  object-fit: contain;
}
nano frontend/src/components/layout/AppLayout.vue
  <img src="@/assets/logo.png" alt="DDVS" class="sidebar-logo-img" />



```
rebuild l'app
envoyer le dist/ dans le /var/www/html/xxxx

# api
## Authentification

Toutes les routes `/api/*` (sauf `/api/auth/login` et `/api/health`) sont **protégées par JWT**.

### Obtenir un token

```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "votre_mot_de_passe"
}
```

**Réponse :**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "username": "admin",
  "expiresIn": 86400
}
```

### Utiliser le token

Ajouter le header suivant à toutes les requêtes :

```http
Authorization: Bearer <token>
```

Le token expire après **24h**.

---

## Référence API

### Santé

#### `GET /api/health`
Vérifie que le serveur tourne. Pas d'authentification requise.

```json
{
  "status": "ok",
  "version": "1.0.0",
  "db": {
    "inv": 142,
    "prod": 87,
    "cli": 34
  }
}
```

---

### Authentification

#### `POST /api/auth/login`
Connexion et obtention du token JWT.

**Body :**
```json
{ "username": "admin", "password": "xxx" }
```

**Réponse 200 :**
```json
{ "token": "...", "username": "admin", "expiresIn": 86400 }
```

**Réponse 401 :**
```json
{ "error": "Mot de passe incorrect" }
```

---

#### `POST /api/auth/verify`
Vérifie la validité d'un token. Envoyer le token en header `Authorization`.

**Réponse :**
```json
{ "valid": true, "user": { "username": "admin", "role": "admin" } }
```

---

### Dashboard / KPIs

#### `GET /api/dashboard/kpis`
Retourne tous les indicateurs clés pour une période donnée.

**Paramètres query :**

| Paramètre | Valeurs possibles              | Défaut |
|-----------|-------------------------------|--------|
| `period`  | `all`, `7d`, `30d`, `year`    | `all`  |

**Réponse :**
```json
{
  "period": "year",
  "dateRange": { "from": "2025-01-01", "to": "2025-12-31" },
  "ca": {
    "ht": 12540.00,
    "ttc": 15048.00,
    "tva_collectee": 2508.00
  },
  "coutPieces": 3200.00,
  "resultatNet": 6623.20,
  "fiscalite": {
    "revenuImposable": 6270.00,
    "cotisationsSociales": 2721.18,
    "ir": 689.70,
    "cfe": 250,
    "total": 3660.88
  },
  "tvaDecaisser": 2508.00,
  "nbFactures": 47,
  "impayes": {
    "nb": 3,
    "montant": 840.00
  },
  "devis": {
    "nb": 12,
    "montant": 4200.00
  },
  "repartitionServices": {
    "piece": { "net": 3200.00, "gross": 3840.00 },
    "main_oeuvre_motoculture": { "net": 7800.00, "gross": 9360.00 },
    "main_oeuvre_voiture": { "net": 900.00, "gross": 1080.00 },
    "main_oeuvre_nettoyage": { "net": 640.00, "gross": 768.00 }
  }
}
```

---

#### `GET /api/dashboard/chart`
Données pour le graphique CA, groupées par période.

**Paramètres query :**

| Paramètre | Valeurs possibles           | Défaut  |
|-----------|-----------------------------|---------|
| `period`  | `all`, `7d`, `30d`, `year`  | `year`  |
| `groupBy` | `day`, `week`, `month`      | `month` |

**Réponse :**
```json
{
  "period": "year",
  "groupBy": "month",
  "data": [
    { "period": "2025-01", "ca_ht": 1200.00, "ca_ttc": 1440.00, "nb_factures": 5 },
    { "period": "2025-02", "ca_ht": 980.00,  "ca_ttc": 1176.00, "nb_factures": 4 }
  ]
}
```

---

#### `GET /api/dashboard/top-clients`
Classement des meilleurs clients par CA.

**Paramètres query :**

| Paramètre | Défaut |
|-----------|--------|
| `period`  | `all`  |
| `limit`   | `10`   |

**Réponse :**
```json
[
  { "client_name": "Dupont Jean", "nb_factures": 8, "ca_ht": 2400.00, "ca_ttc": 2880.00 },
  { "client_name": "Martin SARL", "nb_factures": 5, "ca_ht": 1800.00, "ca_ttc": 2160.00 }
]
```

---

### Factures

#### `GET /api/invoices`
Liste paginée des factures/devis.

**Paramètres query :**

| Paramètre  | Valeurs possibles                              | Défaut |
|------------|-----------------------------------------------|--------|
| `page`     | entier                                        | `1`    |
| `limit`    | entier                                        | `20`   |
| `type`     | `vat`, `estimate`, `receipt`, `proforma`      | `vat`  |
| `status`   | `issued`, `sent`, `paid`, `partial`, `rejected` | —    |
| `search`   | texte (N° ou nom client)                      | —      |
| `dateFrom` | `YYYY-MM-DD`                                  | —      |
| `dateTo`   | `YYYY-MM-DD`                                  | —      |

**Réponse :**
```json
{
  "data": [
    {
      "id": 1,
      "vosfactures_id": 12345,
      "number": "FV/2025/001",
      "type": "vat",
      "status": "paid",
      "client_name": "Dupont Jean",
      "issue_date": "2025-03-15",
      "payment_to": "2025-04-15",
      "price_net": 250.00,
      "price_gross": 300.00,
      "tax_total": 50.00,
      "price_paid": 300.00,
      "currency": "EUR"
    }
  ],
  "total": 142,
  "page": 1,
  "limit": 20,
  "pages": 8
}
```

---

#### `GET /api/invoices/:id`
Détail d'une facture avec ses lignes.

**Réponse :**
```json
{
  "id": 1,
  "number": "FV/2025/001",
  "status": "paid",
  "client_name": "Dupont Jean",
  "price_net": 250.00,
  "price_gross": 300.00,
  "items": [
    {
      "name": "Lame de tondeuse",
      "category": "piece",
      "quantity": 2,
      "unit": "pcs",
      "price_net": 45.00,
      "price_buy": 22.00,
      "tax_rate": 20,
      "total_net": 90.00,
      "total_gross": 108.00
    },
    {
      "name": "Main d'oeuvre motoculture",
      "category": "main_oeuvre_motoculture",
      "quantity": 1,
      "unit": "h",
      "price_net": 160.00,
      "price_buy": 0,
      "tax_rate": 20,
      "total_net": 160.00,
      "total_gross": 192.00
    }
  ]
}
```

---

### Produits / Catalogue

#### `GET /api/products`
Liste paginée des produits et pièces.

**Paramètres query :**

| Paramètre  | Valeurs possibles                                                                 | Défaut |
|------------|----------------------------------------------------------------------------------|--------|
| `page`     | entier                                                                            | `1`    |
| `limit`    | entier                                                                            | `20`   |
| `category` | `piece`, `main_oeuvre_motoculture`, `main_oeuvre_voiture`, `main_oeuvre_nettoyage` | —    |
| `search`   | texte                                                                             | —      |

**Réponse :**
```json
{
  "data": [
    {
      "id": 1,
      "name": "Lame de tondeuse 46cm",
      "code": "LAME-46",
      "category": "piece",
      "price_net": 45.00,
      "price_gross": 54.00,
      "price_buy": 22.00,
      "tax_rate": 20,
      "stock_quantity": 5,
      "unit": "pcs",
      "image_url": null
    }
  ],
  "total": 87,
  "page": 1,
  "limit": 20,
  "pages": 5
}
```

---

#### `GET /api/products/stats`
Statistiques par catégorie de produit.

**Réponse :**
```json
[
  {
    "category": "piece",
    "nb": 62,
    "avg_price": 38.50,
    "avg_buy": 18.20,
    "stock_value": 1140.00
  },
  {
    "category": "main_oeuvre_motoculture",
    "nb": 3,
    "avg_price": 55.00,
    "avg_buy": 0,
    "stock_value": 0
  }
]
```

---

#### `GET /api/products/:id`
Détail d'un produit avec son historique de ventes récentes.

**Réponse :**
```json
{
  "id": 1,
  "name": "Lame de tondeuse 46cm",
  "price_net": 45.00,
  "price_buy": 22.00,
  "stock_quantity": 5,
  "recentSales": [
    { "issue_date": "2025-03-15", "number": "FV/2025/001", "quantity": 2, "total_net": 90.00 }
  ]
}
```

---

#### `PATCH /api/products/:id`
Met à jour le prix d'achat, la catégorie ou l'image d'un produit localement.

**Body (tous les champs sont optionnels) :**
```json
{
  "price_buy": 25.00,
  "category": "piece",
  "image_url": "https://exemple.com/image.jpg"
}
```

**Réponse :** le produit mis à jour.

---

### Clients

#### `GET /api/clients`
Liste paginée des clients.

**Paramètres query :** `page`, `limit`, `search`

**Réponse :**
```json
{
  "data": [
    {
      "id": 1,
      "name": "Dupont Jean",
      "email": "jean@exemple.fr",
      "phone": "0601020304",
      "city": "Challans",
      "nb_factures": 8,
      "ca_ht": 2400.00
    }
  ],
  "total": 34,
  "page": 1,
  "pages": 2
}
```

---

#### `GET /api/clients/:id`
Détail d'un client avec ses 20 dernières factures.

---

### Synchronisation

#### `GET /api/sync/status`
État de la dernière synchronisation avec VosFactures.

**Réponse :**
```json
{
  "inProgress": false,
  "lastSync": "2025-06-10T22:00:03.000Z",
  "lastSyncDate": "2025-06-10",
  "totalInvoices": 142
}
```

---

#### `POST /api/sync/today`
Déclenche manuellement la synchronisation des factures **du jour**.

**Réponse :**
```json
{ "success": true, "message": "Factures du 2025-06-10 synchronisées" }
```

---

#### `POST /api/sync/full`
Déclenche une synchronisation complète (clients + produits + toutes factures).  
La réponse est immédiate, la sync tourne en arrière-plan.

**Réponse :**
```json
{ "message": "Synchronisation complète démarrée en arrière-plan" }
```

---

## Exemple d'utilisation externe (Python)

```python
import requests

BASE = "http://localhost:8402/api"

# 1. Login
token = requests.post(f"{BASE}/auth/login", json={
    "username": "admin",
    "password": "admin123"
}).json()["token"]

headers = {"Authorization": f"Bearer {token}"}

# 2. KPIs de l'année
kpis = requests.get(f"{BASE}/dashboard/kpis", params={"period": "year"}, headers=headers).json()
print(f"CA HT : {kpis['ca']['ht']} €")
print(f"Résultat net : {kpis['resultatNet']} €")

# 3. Factures impayées
factures = requests.get(f"{BASE}/invoices", params={
    "type": "vat", "status": "issued", "limit": 50
}, headers=headers).json()
print(f"{factures['total']} factures impayées")
```

---

## Exemple d'utilisation externe (n8n / curl)

```bash
# Login
TOKEN=$(curl -s -X POST http://localhost:8402/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}' | jq -r .token)

# KPIs 30 derniers jours
curl -s http://localhost:8402/api/dashboard/kpis?period=30d \
  -H "Authorization: Bearer $TOKEN" | jq .
```

---

## Synchronisation automatique

La sync automatique est configurée via **cron** dans `server.js` :

- **Au démarrage** : sync complète si c'est la première fois
- **Tous les jours à 22h** (Europe/Paris) : sync des factures du jour

Pour forcer une sync complète manuellement :
```bash
curl -X POST http://localhost:8402/api/sync/full \
  -H "Authorization: Bearer $TOKEN"
```

---

## Catégories de produits/services

| Valeur                       | Description              |
|------------------------------|--------------------------|
| `piece`                      | Pièce détachée           |
| `main_oeuvre_motoculture`    | Main d'œuvre motoculture |
| `main_oeuvre_voiture`        | Main d'œuvre voiture     |
| `main_oeuvre_nettoyage`      | Main d'œuvre nettoyage   |

La catégorie est détectée automatiquement depuis le nom du produit VosFactures, et peut être corrigée manuellement via `PATCH /api/products/:id`.

---

## Statuts de factures

| Valeur     | Description       |
|------------|-------------------|
| `issued`   | Émise             |
| `sent`     | Envoyée           |
| `paid`     | Payée             |
| `partial`  | Partiellement payée |
| `rejected` | Rejetée           |
| `void`     | Annulée           |
