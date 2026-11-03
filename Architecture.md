Piéride est une application **Tauri 2** : l'interface est une page React dans une WebView, et le Rust ne sert qu'à ce que la WebView ne sait pas faire.

Le schéma complet est dans `docs/architecture.excalidraw`, à ouvrir sur [excalidraw.com](https://excalidraw.com). Le fichier est très lourd : pour y retrouver un texte, cherche-le avec `grep`, ne le lis pas en entier.

## Les couches

```
Interface (React, dans la WebView)
  modules  →  hooks de données  →  ┐
  stores (Zustand), design system, i18n

Cœur métier (TypeScript)
  AccountManager  →  plugins de services  →  couche réseau  →  serveurs
        │                    (mappers → modèles communs)
        └── base locale SQLite (lecture, repli hors ligne)

Tauri (Rust)
  fenêtre ENT · trousseau · plugin http · commandes db_* (SQLite) · icône · notifications

Système
  trousseau · centre de notifications · dossier de données
```

### Interface

- Un **module** est une page de la barre latérale ([Modules](https://github.com/PierideApp/Pieride/wiki/Modules)).
- Les **hooks de données** lisent la base locale avec `useQuery`. Ils ne parlent jamais à un service.
- Les **stores** Zustand gardent les réglages (enregistrés dans le stockage de la WebView), le fond d'écran, le compte affiché et l'état de synchronisation. Aucun secret n'y entre.
- Le **kit de composants** (`src/components`) ne lit aucune donnée scolaire.

### Coeur métier

- L'**AccountManager** (`src/services/account-manager.ts`) est le **point d'entrée unique** des données. Il choisit le service qui fournit une capacité, appelle le plugin, enregistre le résultat dans la base, et se replie sur le cache si le service échoue.
- Chaque **service** est un plugin (`SchoolServicePlugin`) qui déclare ses capacités. Ses mappers transforment les réponses du service en **modèles communs** (`src/services/shared/models.ts`).
- Les **erreurs** des services sont typées (`AuthenticationError`, `ServiceUnavailable`, `UnsupportedService`, `SecurityChallenge`). Elles remontent à l'AccountManager, qui décide du repli.

### Tauri

Le Rust fait seulement :

- le **réseau sans CORS** : les requêtes passent par `tauri-plugin-http`, car une WebView applique le CORS et les serveurs scolaires refuseraient les requêtes ;
- le **trousseau** du système ;
- la **fenêtre de connexion ENT**, séparée et sans accès aux commandes ;
- la **base SQLite** : les commandes `db_*` exécutent le SQL reçu sur `pieride.db` ;
- l'**icône** de la barre des tâches, la notification et le lancement au démarrage.

## Les règles

1. **Une donnée scolaire passe toujours par l'AccountManager.** Un écran ne parle jamais à un service.
2. **Écran → hook de données → AccountManager.** Le hook lit la base ; l'AccountManager la remplit.
3. **Un nouveau service = un dossier** dans `src/services/` qui implémente `SchoolServicePlugin` et déclare ses capacités (voir [Ajouter un service](https://github.com/PierideApp/Pieride/wiki/Ajouter-un-service)).
4. **Un nouveau module = un dossier** dans `src/modules/` et une ligne dans `registry.ts` (voir [Ajouter un module](https://github.com/PierideApp/Pieride/wiki/Ajouter-un-module)).
5. **Toute modification du schéma = une migration.** Voir [Base de données](https://github.com/PierideApp/Pieride/wiki/Base-de-donn%C3%A9es).
6. **Rust seulement si la WebView ne sait pas faire.**
7. **Secrets** : identifiants et jetons dans le trousseau, jamais dans la base, un store ou un journal.

## Un flux de synchronisation

```
Déclencheur (ouverture, 30 min, Ctrl + R)
  → AccountManager.refresh(capacité)
  → plugin du service → couche réseau → serveur du service
  → mappers → modèles communs
  → SQLite (enregistrement)
  → hooks rechargés (reload du sujet modifié)
```

Si le service ne répond pas, ou si l'app est hors ligne, l'AccountManager saute le réseau et les écrans lisent SQLite directement.

Les délais sont des constantes dans `account-manager.ts` : `SYNC_INTERVAL` (30 minutes) et `MANUAL_SYNC_INTERVAL` (5 minutes). La liste `SYNCED` indique les capacités qui ont déjà leurs tables.

## Réseau

- Les bibliothèques qui acceptent un **fetcher** (pawnote, blocksrd, ezly, esup-multi) en reçoivent un qui passe par `tauri-plugin-http`.
- Les autres appellent `fetch()` : `globalThis.fetch` est remplacé par celui du plugin au démarrage, avant tout import.
- Seul le **HTTPS** passe. Les domaines sont une **liste fermée** dans `src-tauri/capabilities/` : chaque service déclare les siens. L'adresse propre à un compte (instance PRONOTE, URL iCal) passe par la commande `allow_instance`.

## Données

Le schéma (`src/database/schema.ts`) contient les tables des comptes et services, de la synchronisation, des données scolaires et des moyennes. Chaque table de données porte `service_id` avec une clé étrangère en cascade : retirer un service ou un compte supprime ses données. Le détail est dans [Base de données](https://github.com/PierideApp/Pieride/wiki/Base-de-donn%C3%A9es).