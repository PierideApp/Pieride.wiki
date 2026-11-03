Chaque page de la barre latérale est un **module**. Un module s'affiche si trois conditions sont réunies :

1. **L'équipe l'a activé.** Un module est `stable`, `beta` ou `off`. Un module `off` n'apparaît pas.
2. **Un service du compte sait le fournir.** Par exemple, Notes demande les notes, que PRONOTE sait donner.
3. **Tu ne l'as pas masqué.** Dans **Paramètres > Barre latérale**, pour chaque compte. L'Accueil ne se masque pas : c'est la page d'ouverture.

## Les modules

| Module         | Ce que tu y trouves                                                                              | Il faut un service qui fournit      | Statut                   |
| -------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------- | ------------------------ |
| **Accueil**    | Le tableau de bord, en widgets que tu peux déplacer et redimensionner                            | rien : toujours là                  | disponible               |
| **Cours**      | L'emploi du temps par semaine ou par jour, le détail d'un cours et son cahier de textes          | un emploi du temps ou un calendrier | disponible               |
| **Tâches**     | Les devoirs à rendre, en liste ou en tableau de la semaine ; tu coches ce qui est fait           | les devoirs                         | disponible               |
| **Notes**      | Les notes par période, les moyennes par matière et la moyenne générale quand le service la donne | les notes                           | disponible               |
| **Actualités** | Les actualités de l'établissement, lues ou non lues                                              | les actualités                      | disponible               |
| **Assiduité**  | Les absences et les retards, filtrables par période                                              | l'assiduité                         | disponible               |

Le détail des services qui fournissent chaque module est dans [Services](https://github.com/PierideApp/Pieride/wiki/Services).

### Ce qui n'est pas un module

La **cantine** n'a pas de page à elle. Quand un service de cantine est lié, elle apparaîtra dans la pause de midi de Cours et sur l'Accueil, avec la même règle : seulement si un service du compte la fournit. Ce n'est pas encore le cas (voir [Feuille de route]()).

## Exemples

| Compte                    | Services liés | Barre latérale                                       |
| ------------------------- | ------------- | ---------------------------------------------------- |
| Une lycéenne avec PRONOTE | PRONOTE       | Accueil, Cours, Tâches, Notes, Actualités, Assiduité |
| Compte hors ligne         | aucun         | Accueil, Cours (événements créés à la main)          |

## Réordonner et masquer

Dans **Paramètres > Barre latérale**, pour le compte affiché :

- tu **réordonnes** les modules. Un module reste dans son groupe : les modules principaux restent avec les principaux, ceux de la vie scolaire avec la vie scolaire ;
- tu **masques** un module. Il disparaît de la barre latérale et de la navigation. Si tu masques la page que tu regardes, Piéride affiche « Page introuvable » : reviens à l'Accueil.

Les raccourcis `Ctrl/⌘ + 1` à `9` suivent cet ordre. Voir [Raccourcis clavier](https://github.com/PierideApp/Pieride/wiki/Raccourcis-clavier).

## Pastilles

Certains modules affichent une **pastille** avec un nombre : par exemple, le nombre de devoirs à faire pour Tâches. Tu peux les couper dans les Paramètres.

## Modules en bêta

Un module `beta` s'affiche avec une pastille « Bêta ».