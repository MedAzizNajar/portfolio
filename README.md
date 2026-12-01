# Portfolio personnel — Mohamed Aziz NAJAR

## Présentation

Portfolio personnel Full-Stack réalisé dans le cadre
du module Web Frontend + Backend (DWF024).

Formation : M2 Manager en ingénierie informatique.

Ce portfolio présente mon profil, mon parcours académique,
mes expériences professionnelles, mes compétences
techniques et mes projets informatiques.

## Liens du projet

- Portfolio en ligne :
  https://portfolio-aziz-indol.vercel.app

- Backend API REST :
  https://portfolio-api-aziz.vercel.app

- Dépôt GitHub :
  https://github.com/MedAzizNajar/portfolio

## Technologies utilisées

### Frontend

- React.js
- Vite
- React Router
- JavaScript
- HTML5
- CSS3

### Backend

- Node.js
- Express.js
- API REST
- Fichiers JSON
- CORS

### Outils et déploiement

- Visual Studio Code
- Git et GitHub
- REST Client
- Vercel

## Fonctionnalités

- Présentation du profil personnel.
- Présentation des expériences professionnelles.
- Présentation des formations.
- Affichage des compétences techniques.
- Affichage des projets.
- Filtrage des projets par catégorie.
- Consultation des détails de chaque projet.
- Téléchargement du CV au format PDF.
- Navigation avec React Router.
- Gestion du chargement et des erreurs.
- Page 404 personnalisée.
- Interface responsive.

## Architecture du projet

```text
portfolio/
├── backend/
│   ├── data/
│   │   ├── profil.json
│   │   ├── projets.json
│   │   ├── competences.json
│   │   └── parcours.json
│   ├── lib/
│   │   └── donnees.js
│   ├── routes/
│   │   └── contenu.js
│   ├── server.js
│   ├── tests.http
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   └── CV.pdf
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── api.js
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── vite.config.js
│   ├── vercel.json
│   └── package.json
│
└── README.md
```

## Routes de l'API REST

| Méthode | Route | Description |
|---------|-------|-------------|
| GET | / | Vérification du serveur |
| GET | /api/profil | Informations du profil |
| GET | /api/projets | Liste des projets |
| GET | /api/projets/:slug | Détails d'un projet |
| GET | /api/competences | Liste des compétences |
| GET | /api/parcours | Parcours professionnel et académique |

## Installation et lancement en local

Cloner le dépôt :

```bash
git clone https://github.com/MedAzizNajar/portfolio.git
cd portfolio
```

### Lancer le backend

```bash
cd backend
npm install
npm run dev
```

Adresse : http://localhost:3000

### Lancer le frontend

Dans un deuxième terminal, depuis la racine du projet :

```bash
cd frontend
npm install
npm run dev
```

Adresse : http://localhost:5173

## Stockage des données

Les données sont stockées dans des fichiers JSON
et récupérées par le frontend à travers une API REST.

Aucune base de données externe n'est nécessaire.

## Déploiement

Le projet est déployé sur Vercel avec deux applications
distinctes issues du même dépôt GitHub :

- Frontend : React et Vite.
- Backend : Node.js et Express.

Le frontend communique avec le backend grâce
à la variable d'environnement VITE_API_URL.

## Auteur

Mohamed Aziz NAJAR

M2 Manager en ingénierie informatique

Année universitaire 2026-2027

GitHub : https://github.com/MedAzizNajar