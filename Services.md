Un **service** est une source de données scolaires ou de cantine. Un compte peut en lier plusieurs.

## Où en est chaque service

| Service      | Type       | Connexion                                  | Statut dans Piéride                                         |
| ------------ | ---------- | ------------------------------------------ | ----------------------------------------------------------- |
| **PRONOTE**  | École      | ville ou adresse, puis ENT ou identifiants | **Disponible** (connexion à valider sur les trois systèmes) |
| ÉcoleDirecte | École      | identifiants et question de sécurité       | Prévu                                                       |
| Skolengo     | École      | ENT                                        | Prévu                                                       |
| APPSCHO      | Université | instance, puis identifiants ou ENT         | Prévu                                                       |
| ESUP Multi   | Université | identifiants                               | Prévu                                                       |
| iCal         | Calendrier | adresse d'un fichier `.ics`                | Prévu                                                       |
| TurboSelf    | Cantine    | identifiants et hôte                       | Prévu                                                       |
| ARD          | Cantine    | établissement et identifiants              | Prévu                                                       |
| Izly         | Cantine    | téléphone ou e-mail et code, puis SMS      | Prévu                                                       |
| Alise        | Cantine    | site et identifiants                       | Prévu                                                       |

Au premier lancement, ÉcoleDirecte, Skolengo et les universités apparaissent, marqués « Bientôt ». Les autres services prévus n'apparaissent pas encore.

## Ce que fournit un service

Un service déclare des **capacités** (capabilities). Chaque capacité active un module :

| Capacité     | Ce qu'elle apporte                         | Module                                        |
| ------------ | ------------------------------------------ | --------------------------------------------- |
| `TIMETABLE`  | emploi du temps                            | Cours                                         |
| `HOMEWORK`   | devoirs, et leur état fait ou non          | Tâches                                        |
| `GRADES`     | périodes, notes, moyennes                  | Notes                                         |
| `NEWS`       | actualités                                 | Actualités                                    |
| `ATTENDANCE` | absences et retards                        | Assiduité                                     |
| `CANTEEN_*`  | solde, historique, réservations de cantine | pas encore affichés (voir [Modules](https://github.com/PierideApp/Pieride/wiki/Modules)) |

Un service ne fournit que ce qu'il sait faire. Piéride n'affiche pas encore les données de cantine, même quand un service les fournit.

## Un compte, plusieurs services

Un compte peut combiner des services : par exemple PRONOTE pour les cours et TurboSelf pour la cantine. Les modules du compte sont l'union de ce que fournissent ses services.

## Les données fictives

En développement seulement, **Paramètres > Piéride > Développeur > Attacher et remplir** ajoute un service fictif, sans réseau ni trousseau. Il n'existe pas dans l'app publiée.