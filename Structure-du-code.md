Un seul dépôt : le TypeScript dans `src/`, le Rust dans `src-tauri/`.

```
.github/                CI, modèles d'issues et de PR, release
docs/                   architecture (excalidraw), modules
src/                    interface et cœur métier (TypeScript)
  app/                  fenêtre, barre latérale, routeur, premier lancement, Paramètres
  modules/              une page de la barre latérale = un module (registry.ts)
  components/           kit d'interface (design system)
  hooks/                hooks de données (lisent SQLite) et d'interface
  services/             AccountManager, plugins de services, modèles communs
  database/             schéma Drizzle, migrations, client
  stores/               Zustand : réglages, comptes, synchronisation
  lib/                  réseau, trousseau, journal, plateforme, mises en forme
  locales/              traductions (fr.json, en.json)
  styles/               thème SCSS et variables
src-tauri/              Rust : fenêtre, commandes, permissions, icônes
```

Chaque dossier de `src/` contient un `README.md` qui décrit son rôle. Lis-le avant d'y toucher.

## Où trouver quoi

| Je veux…                             | Regarde                                                                               |
| ------------------------------------ | ------------------------------------------------------------------------------------- |
| Ajouter une page                     | `src/modules/` et `src/modules/registry.ts`                                           |
| Ajouter un service                   | `src/services/`                                                                       |
| Changer une donnée stockée           | `src/database/schema.ts`                                                              |
| Ajouter un bouton, un menu, un champ | `src/components/` (le kit existe peut-être déjà)                                      |
| Ajouter une commande Rust            | `src-tauri/src/` et `src-tauri/capabilities/`                                         |
| Ajouter un texte                     | `src/locales/fr.json` et `en.json` ([Conventions et qualité](https://github.com/PierideApp/Pieride/wiki/Conventions-et-qualit%C3%A9))                       |
| Changer le thème                     | `src/styles/theme.scss`                                                               |
| Lire le journal de l'app             | `src/lib/log.ts`                                                                      |
| Voir les données fictives            | `src/services/mock/` (développement seulement)                                        |
| Comprendre le schéma global          | `docs/architecture.excalidraw`                                                        |

## Les fichiers repères

- `src/services/account-manager.ts` : le routage des données, la synchronisation, le repli.
- `src/services/shared/plugin.ts` : `SchoolServicePlugin`, `SERVICE_CAPABILITIES`, `SERVICE_NAMES`, `SERVICE_GROUPS`.
- `src/services/shared/models.ts` : les modèles communs.
- `src/modules/registry.ts` : la liste des modules, et `visibleModules`.
- `src/app/layout/Layout.tsx` : la barre latérale, les routes et la synchronisation automatique.
- `src/app/settings/Settings.tsx` : les catégories des Paramètres.
- `src/database/migrate.ts` : l'application des migrations au démarrage.
- `src-tauri/src/main.rs` : la liste des commandes (`generate_handler!`).
- `src-tauri/tauri.conf.json` : la fenêtre, la CSP, l'identifiant de l'app.