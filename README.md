# Garage OCP Phosboucraa

Application de gestion des missions, véhicules, consommations et interventions
pour le garage OCP Phosboucraa — Projet de stage (DUT CDL — EST Dakhla).

## Stack technique

| Couche | Technologie |
|---|---|
| Back-end | **ASP.NET Core 10.0** (Web API / C#) |
| Base de données | **SQLite** (dev) / **SQL Server** (prod) avec **Entity Framework Core** |
| Authentification | **JWT** (BCrypt pour les mots de passe) |
| Front-end | HTML / CSS / JavaScript vanilla (statique, servi par l'API) |
| Documentation API | **Swagger / OpenAPI** (environnement Development uniquement) |

## Fonctionnalités

- Gestion du parc automobile : fiches véhicule, statuts, kilométrage
- Gestion des missions : création, affectation, suivi des statuts
- Gestion des consommations : carburant, lubrifiants, coûts (coût total calculé)
- Gestion des interventions : entretiens, réparations, échéances, historique
- Gestion des utilisateurs : CRUD, rôles (admin, mecanicien, chauffeur, user), activation
- Authentification JWT avec contrôle d'accès par rôle (logique dans les contrôleurs)
- Demandes de véhicule avec workflow d'approbation / rejet
- Référentiel des villes pour les destinations
- Reporting : KPIs par rôle, coûts par véhicule, consommations mensuelles, missions par statut, interventions par type

## Structure

```text
garage-phosboucraa/
├── backend-aspnet/          ← API ASP.NET Core
│   ├── Controllers/         ← 8 contrôleurs (Auth, Users, Vehicules, Missions,
│   │                           Consommations, Interventions, DemandesVehicule, Reporting)
│   ├── Models/              ← 7 entités (Vehicule, Mission, Consommation,
│   │                           Intervention, DemandeVehicule, User, Ville)
│   ├── Data/                ← GarageDbContext + DbSeeder
│   ├── Properties/          ← launchSettings.json (profil http :5000)
│   ├── Program.cs           ← Point d'entrée
│   ├── appsettings.json     ← Configuration (Jwt, DatabaseProvider)
│   └── garage.db            ← SQLite créé au premier démarrage (non versionné)
├── public/                  ← Front-end statique
│   ├── index.html           ← 8 vues + écran login
│   ├── css/
│   ├── js/                  ← api, app, dashboard, vehicules, missions,
│   │                           consommations, interventions, demandes-vehicule,
│   │                           reporting, users, state, ui
│   └── img/                 ← logo.jpg, background.jpg
├── diagrammes/              ← MCD, MLD, UC (PNG)
├── Documentation_Modelisation_Garage_Phosboucraa*.docx ← Docs de modélisation
├── .gitignore               ← Exclut garage.db, bin/, obj/, *.log
├── LICENSE                  ← Licence MIT
└── README.md
```

## Prérequis

- [.NET SDK 10.0](https://dotnet.microsoft.com/download/dotnet/10.0)
- SQL Server (optionnel, pour la production uniquement)

## Installation et lancement

### 1. Configurer la clé JWT (obligatoire)

La clé de signature des jetons n'est **pas versionnée** (`appsettings.json` contient
`"Key": ""`). Définissez-la localement avec les *user secrets* .NET :

```bash
dotnet user-secrets set "Jwt:Key" "<clé aléatoire d'au moins 32 caractères>" --project ./backend-aspnet
```

Pour générer une clé : `openssl rand -base64 48` ou, sous PowerShell :

```powershell
[Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(48))
```

En production, utilisez plutôt la variable d'environnement `Jwt__Key` (ou un
gestionnaire de secrets) : l'application refuse de démarrer si la clé est absente
ou fait moins de 32 caractères.

### 2. Lancer l'application

```bash
dotnet restore ./backend-aspnet/GarageApi.csproj
dotnet run --project ./backend-aspnet --launch-profile http
```

Le profil `http` (`Properties/launchSettings.json`) démarre en `Development` sur
**http://localhost:5000**.

Accès navigateur : **http://localhost:5000**
Le front-end `public/` est servi directement par l'API (`MapFallbackToFile`).

## API - Swagger

Documentation interactive : **http://localhost:5000/swagger**

> Disponible uniquement en `Development` (`Program.cs` : `UseSwagger` sous
> `IsDevelopment()`). En production, Swagger est désactivé.

### Endpoints

Tous les endpoints sauf `/api/auth/*` exigent un JWT (`[Authorize]`).
Les restrictions fines (admin / mecanicien / chauffeur / user) sont appliquées
dans le code des contrôleurs (`IsAdmin()`, `IsChauffeur()`, `IsUser()`),
sauf `UsersController` qui utilise `[Authorize(Roles = "admin")]` pour
`GET {id}`, `PUT {id}` et `DELETE {id}`.

| Route | Auth | Description |
|---|---|---|
| `POST /api/auth/login` | Non | Connexion, retourne un JWT |
| `POST /api/auth/register` | Non | Inscription |
| `GET /api/users` | JWT | Lister les utilisateurs |
| `GET /api/users/{id}` | JWT, admin | Détail utilisateur |
| `POST /api/users` | JWT, admin | Créer un utilisateur |
| `PUT /api/users/{id}` | JWT, admin | Modifier un utilisateur |
| `DELETE /api/users/{id}` | JWT, admin | Supprimer / désactiver |
| `GET /api/vehicules` | JWT | Lister (filtré à `Disponible` si rôle `user`) |
| `GET /api/vehicules/{id}` | JWT | Détail véhicule |
| `POST /api/vehicules` | JWT, admin | Créer un véhicule |
| `PUT /api/vehicules/{id}` | JWT | Modifier (admin : tous champs) |
| `DELETE /api/vehicules/{id}` | JWT, admin | Supprimer |
| `GET /api/missions` | JWT | Lister (chauffeur : ses missions) |
| `GET /api/missions/{id}` | JWT | Détail mission |
| `POST /api/missions` | JWT, admin | Créer une mission |
| `PUT /api/missions/{id}` | JWT | Modifier (règles par rôle) |
| `DELETE /api/missions/{id}` | JWT, admin | Supprimer |
| `GET /api/consommations` | JWT | Lister les consommations |
| `POST /api/consommations` | JWT | Créer (quantité × coût unitaire = coût total) |
| `PUT /api/consommations/{id}` | JWT | Modifier |
| `DELETE /api/consommations/{id}` | JWT | Supprimer |
| `GET /api/interventions` | JWT | Lister les interventions |
| `GET /api/interventions/echeances/proches` | JWT | Échéances dans les 30 jours |
| `POST /api/interventions` | JWT | Créer une intervention |
| `PUT /api/interventions/{id}` | JWT | Modifier |
| `DELETE /api/interventions/{id}` | JWT | Supprimer |
| `GET /api/demandes-vehicule` | JWT | Lister (user : ses demandes) |
| `POST /api/demandes-vehicule` | JWT | Créer une demande (`En attente`) |
| `PUT /api/demandes-vehicule/{id}` | JWT | Traiter (approuver / refuser, crée une mission) |
| `DELETE /api/demandes-vehicule/{id}` | JWT, admin | Supprimer |
| `GET /api/reporting/kpis` | JWT | Indicateurs adaptés au rôle |
| `GET /api/reporting/couts-par-vehicule` | JWT | Coûts par véhicule |
| `GET /api/reporting/consommation-mensuelle` | JWT | Consommations mensuelles |
| `GET /api/reporting/missions-par-statut` | JWT | Missions par statut |
| `GET /api/reporting/villes-stats` | JWT | Statistiques par destination |
| `GET /api/reporting/interventions-par-type` | JWT | Interventions par type |

## Comptes de démonstration (développement uniquement)

Insérés par `DbSeeder` au premier démarrage **en environnement `Development` uniquement**
(mots de passe hashés BCrypt) :

| Identifiant | Mot de passe | Rôle | Nom complet | Service |
|---|---|---|---|---|
| `admin` | `admin123` | admin | Rachid Ouazzani | Direction |
| `mecanicien` | `meca123` | mecanicien | Mecanicien Atelier | Atelier |
| `chauffeur` | `chauffeur123` | chauffeur | Youssef Bensalem | Transport |
| `user` | `user123` | user | Ahmed El Mansouri | Exploitation |
| `visiteur` | `visiteur123` | — | Ali Benali | Visiteurs |

Jeu de démo : 9 villes, 7 véhicules, 6 missions, 8 consommations,
7 interventions, 5 demandes.

> ⚠️ En production (`ASPNETCORE_ENVIRONMENT` différent de `Development`), ce jeu de
> démonstration **n'est pas inséré**. Pour créer le premier administrateur, définissez la
> variable d'environnement `Seed__AdminPassword` (8 caractères minimum) avant le premier
> démarrage :
>
> ```bash
> Seed__AdminPassword="<mot de passe fort>" dotnet run --project ./backend-aspnet
> ```
>
> Sous PowerShell : `$env:Seed__AdminPassword="<mot de passe fort>"; dotnet run --project ./backend-aspnet`.

## Sécurité

- **Clé JWT** : jamais versionnée ; fournie par `dotnet user-secrets` (`Jwt:Key`) en
  développement ou par la variable d'environnement `Jwt__Key` en production
  (32 caractères minimum).
- **Comptes de démonstration** : créés uniquement en `Development` (voir ci-dessus).
- **Réinitialisation de mot de passe** : pas de réinitialisation en libre-service ; un
  administrateur modifie le mot de passe d'un compte via `PUT /api/users/{id}`
  (champ `password`).
- **Utilisateurs** : `GET /api/users` et toutes les opérations d'administration sont
  réservées au rôle `admin`.
- **CORS** : origines autorisées limitées à `Cors:AllowedOrigins` dans `appsettings.json`
  (`http://localhost:5000` et `http://127.0.0.1:5000` par défaut).

## Base de données

Par défaut, SQLite est utilisé (fichier `backend-aspnet/garage.db` créé
automatiquement via `EnsureCreated()`).
Les données de démonstration sont insérées au premier démarrage (`DbSeeder.Seed`).

Tables : `vehicules`, `missions`, `consommations`, `interventions`,
`demandes_vehicule`, `users`, `villes`.

### Basculer vers SQL Server

Dans `backend-aspnet/appsettings.json` :

```json
{
  "DatabaseProvider": "Sqlite",
  "ConnectionStrings": {
    "Sqlite": "Data Source=garage.db",
    "SqlServer": "Server=localhost;Database=GaragePhosboucraa;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Mettre `"DatabaseProvider": "SqlServer"` pour la production.
La clé exacte est `"DatabaseProvider"` avec la valeur `"Sqlite"` en minuscule
pour le mode dev (cf. `Program.cs`).

## Documentation et diagrammes

- `diagrammes/MCD_Garage_Phosboucraa.png` — Modèle conceptuel
- `diagrammes/MLD_Garage_Phosboucraa.png` — Modèle logique / relationnel
- `diagrammes/UC_Garage_Phosboucraa.png` — Cas d'utilisation
- `Documentation_Modelisation_Garage_Phosboucraa_v4.docx` — Dossier complet
  (dictionnaire de données, UC, captures EC01–EC10 commentées)

## Licence

MIT — voir le fichier [`LICENSE`](LICENSE).
