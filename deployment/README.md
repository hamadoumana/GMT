# Déploiement — MagasinTechnique

Ce dossier contient tout ce qu'il faut pour déployer le backend (`Presentation/ASPNET`) avec Docker. La base MySQL est incluse dans le `docker-compose.yml` ; le frontend (en cours de redéveloppement séparément) consomme l'API exposée par ce conteneur — voir [`FRONTEND-API-REFERENCE.md`](../FRONTEND-API-REFERENCE.md) à la racine pour les routes.

## 1. Prérequis

- Docker + Docker Compose (`docker --version`, `docker compose version`)
- Aucun autre prérequis local : le SDK .NET et MySQL tournent dans les conteneurs.

## 2. Configuration

```bash
cd deployment
cp .env.example .env
```

Éditer `.env` et remplacer **toutes** les valeurs `change_me_*`, ainsi que `JWT_KEY` (générer une chaîne aléatoire d'au moins 32 caractères, ex. `openssl rand -base64 32`). Ce fichier n'est jamais commité (`deployment/.env` est dans `.gitignore`).

⚠️ Le `appsettings.json` du dépôt contient des identifiants de démonstration (`admin`/`admin123`) pour un MySQL local (XAMPP). Ils ne sont utilisés qu'en dev local hors Docker — ce `docker-compose.yml` les **écrase** entièrement via des variables d'environnement (`ConnectionStrings__DefaultConnection`, `Jwt__Key`, etc.), donc aucune modification du code n'est nécessaire pour déployer proprement.

## 3. Lancer

```bash
docker compose up --build -d
docker compose logs -f api
```

Au premier démarrage, l'application appelle `EnsureCreated()` : le schéma de base MySQL est créé automatiquement (pas de migration EF Core à lancer à la main). Le service `db` a un healthcheck — `api` attend que MySQL soit prêt avant de démarrer (voir aussi la note ci-dessous sur `EnableRetryOnFailure`).

L'API est alors disponible sur `http://localhost:8080` (port configurable via `API_PORT` dans `.env`). Swagger (si `ASPNETCORE_ENVIRONMENT=Development`) est désactivé par défaut ici puisqu'on force `Production` — repasser en `Development` dans `docker-compose.yml` si vous voulez explorer l'API en Swagger depuis le conteneur.

## 4. Persistance

- `db_data` : données MySQL (volume Docker nommé).
- `api_data` : `wwwroot/app_data` — logs Serilog, images et documents uploadés (`FileImage`/`FileDocument`). À sauvegarder si vous redéployez.

## 5. Arrêter / nettoyer

```bash
docker compose down          # arrête les conteneurs, garde les volumes
docker compose down -v       # arrête et supprime aussi les données (destructif)
```

## 6. CORS et frontend séparé

Le backend a une politique CORS `AllowAnyOrigin/AnyMethod/AnyHeader` (`Presentation/ASPNET/BackEnd/BackEndConfiguration.cs`) — n'importe quel frontend, sur n'importe quel domaine/port, peut appeler l'API sans configuration supplémentaire. **À restreindre à l'origine réelle du frontend avant une mise en production publique** (actuellement ouvert à tous par commodité de dev).

## 7. Robustesse de connexion MySQL

`Infrastructure/DataAccessManager/EFCore/DI.cs` utilise désormais `EnableRetryOnFailure()` sur les trois `DbContext` MySQL — l'application retente automatiquement la connexion en cas d'échec transitoire au démarrage (c'est exactement l'erreur `Unable to connect to any of the specified MySQL hosts` qu'on peut avoir si le conteneur `api` démarre une fraction de seconde avant que MySQL soit prêt à accepter des connexions).

---

## Alternatives à Docker

### IIS sur Windows Server

1. `dotnet publish Presentation/ASPNET/ASPNET.csproj -c Release -o C:\inetpub\magasintechnique`
2. Installer l'[ASP.NET Core Hosting Bundle](https://dotnet.microsoft.com/) sur le serveur.
3. Créer un site IIS pointant vers ce dossier, pool d'applications en "No Managed Code".
4. Configurer `ConnectionStrings:DefaultConnection` en variable d'environnement du pool d'applications (`web.config` généré par le publish, ou `appsettings.Production.json` à côté de l'exécutable) plutôt que de committer les vrais identifiants.
5. Ouvrir le port choisi dans le pare-feu Windows, pointer un reverse proxy / certificat HTTPS devant (IIS lui-même ou un reverse proxy externe).

### Azure App Service

1. `az webapp up` ou pipeline CI/CD publiant le résultat de `dotnet publish`.
2. Provisionner **Azure Database for MySQL** et renseigner `ConnectionStrings__DefaultConnection` dans les *Application Settings* du App Service (jamais dans `appsettings.json`).
3. Définir `WEBSITES_PORT`/`ASPNETCORE_URLS` si nécessaire, `Jwt__Key` et `AspNetIdentity__DefaultAdmin__*` en Application Settings également.
4. Activer HTTPS Only et restreindre CORS à l'origine du frontend déployé (voir point 6 ci-dessus).
