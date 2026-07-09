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
move file in teh folder /dist, to /var/www/html/xxxxxxxx
create the host nginx
```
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
