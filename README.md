# Coursify — Plateforme de gestion de cours en ligne

Coursify est une plateforme web de gestion de cours en ligne destinée aux établissements d'enseignement supérieur. Elle permet aux enseignants de publier leurs supports de cours aux formats Jupyter Notebook (.ipynb) et Markdown (.md), et aux étudiants d'y accéder avec un rendu HTML optimisé.

## Liens

- **Frontend** : https://github.com/donagoliag/coursify-frontend
- **Backend** : https://github.com/donagoliag/coursify-backend
- **Application** : https://coursify.vercel.app 
- **API** : https://coursify-backend.railway.app 

## Stack technique

| Couche | Technologies |
|--------|-------------|
| Frontend | React 18, Vite, Tailwind CSS, Axios |
| Backend | Python 3.11, FastAPI, SQLAlchemy |
| Base de données | SQLite (dev), PostgreSQL (prod) |
| Auth | JWT, bcrypt |
| Conversion | nbconvert, markdown |
| Déploiement | Vercel (frontend), Railway (backend) |

## Fonctionnalités principales

- Authentification sécurisée JWT avec refresh token
- Trois rôles : Administrateur, Enseignant, Étudiant
- Éditeur Markdown avec prévisualisation temps réel
- Éditeur Notebook Jupyter avec cellules code et markdown
- Upload de fichiers .ipynb et .md
- Rendu HTML optimisé des notebooks et Markdown
- Export PDF des cours
- Recherche et filtrage des cours
- Tableau de bord par rôle

## Lancement rapide

### Backend

```bash
git clone https://github.com/donagoliag/coursify-backend.git
cd coursify-backend
python -m venv venv
venv\Scripts\Activate.ps1        # Windows
source venv/bin/activate          # Linux/Mac
pip install -r requirements.txt
cp .env.example .env              # Configurer les variables
uvicorn app.main:app --reload --port 8001
```

API disponible sur : http://127.0.0.1:8001
Documentation Swagger : http://127.0.0.1:8001/docs

### Frontend

```bash
git clone https://github.com/donagoliag/coursify-frontend.git
cd coursify-frontend
npm install
cp .env.example .env              # Configurer VITE_API_URL
npm run dev
```

Application disponible sur : http://localhost:5173

## Compte admin par défaut

```
Email    : admin@coursify.bj
Password : Admin2026
```

## Structure du projet

```
coursify/
├── coursify-backend/           # API FastAPI
│   ├── app/
│   │   ├── main.py             # Point d'entrée
│   │   ├── database.py         # Configuration base de données
│   │   ├── models/             # Modèles SQLAlchemy
│   │   │   ├── user.py
│   │   │   └── course.py
│   │   ├── schemas/            # Schémas Pydantic
│   │   │   ├── user.py
│   │   │   └── course.py
│   │   ├── routers/            # Endpoints API
│   │   │   ├── auth.py
│   │   │   ├── users.py
│   │   │   └── courses.py
│   │   ├── services/           # Logique métier
│   │   │   ├── auth.py
│   │   │   └── course.py
│   │   └── core/               # Config, sécurité, JWT
│   │       ├── config.py
│   │       ├── security.py
│   │       └── deps.py
│   ├── uploads/                # Fichiers uploadés
│   ├── .env.example
│   ├── requirements.txt
│   └── railway.json
│
└── coursify-frontend/          # Application React
    └── src/
        ├── components/
        │   ├── common/         # ProtectedRoute
        │   ├── editors/        # MarkdownEditor, NotebookEditor
        │   └── layout/         # Navbar, Sidebar, Layouts
        ├── context/            # AuthContext
        ├── pages/
        │   ├── auth/           # Login, ForgotPassword
        │   ├── public/         # Home, Catalogue, CoursePage
        │   ├── teacher/        # Dashboard, CreateCourse, EditCourse
        │   │   └── steps/      # 5 étapes onboarding
        │   ├── student/        # Dashboard, Profil, Cours
        │   └── admin/          # Dashboard, Users, Courses
        ├── services/           # api.js (Axios)
        ├── utils/              # exportPdf.js
        └── .env.example

```

## Endpoints API principaux

| Méthode | Endpoint | Auth | Description |
|---------|----------|------|-------------|
| POST | /api/auth/login | Non | Connexion |
| GET | /api/auth/me | Oui | Profil connecté |
| GET | /api/courses/ | Non | Liste cours publics |
| GET | /api/courses/popular | Non | Cours populaires |
| POST | /api/courses/ | Enseignant | Créer un cours |
| GET | /api/courses/{slug} | Non | Détail cours |
| PUT | /api/courses/{id}/full | Enseignant | Modifier cours |
| DELETE | /api/courses/{id} | Enseignant | Supprimer cours |
| POST | /api/courses/{id}/duplicate | Enseignant | Dupliquer cours |
| GET | /api/users/ | Admin | Liste utilisateurs |
| POST | /api/users/ | Admin | Créer utilisateur |
| GET | /api/users/stats | Admin | Statistiques globales |

## Auteurs

**Priscille Dona AGOLI-AGBO** 
**Climaque SAGBO** 
**Farid SAIDOU** 
**Merveille Jephte LIGAN** 
**Conceptia BELLO** 