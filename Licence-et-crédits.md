## Licence

Piéride est publié sous licence **GPL-3.0**. Le texte complet est dans le fichier `LICENSE` du dépôt.

Tu peux utiliser, étudier, modifier et redistribuer Piéride. Toute version redistribuée doit rester sous GPL-3.0 et donner accès à son code source.

## Papillon

Piéride s'inspire de [Papillon](https://github.com/PapillonApp/Papillon), avec l'accord de son équipe. Papillon est également sous GPL-3.0. Piéride n'a aucun lien officiel avec l'équipe Papillon.

Certains modèles et types viennent de Papillon, adaptés à Piéride : `SchoolServicePlugin`, `Capabilities`, les modèles communs. Chaque fichier concerné indique son origine dans un commentaire en tête. Toute reprise de code de Papillon doit être signalée de la même manière.

## Icônes

Les icônes de l'interface viennent de [Papicons](https://github.com/PapillonApp/Papicons), la bibliothèque d'icônes de l'équipe Papillon.

## Bibliothèques principales

- **Tauri 2** : l'application de bureau et sa WebView.
- **React** et **React Router** : l'interface et le routage.
- **Zustand** : les stores.
- **i18next** : les traductions.
- **Drizzle** et **SQLite** : la base locale.
- **pawnote** (`@blockshub/pawnote-lts`) : la communication avec PRONOTE.

Les licences de toutes les dépendances sont listées dans `package.json` (JavaScript) et `src-tauri/Cargo.toml` (Rust).

## Remerciements

À l'équipe de Papillon, qui a donné son accord pour que Piéride s'en inspire et prenne vie.