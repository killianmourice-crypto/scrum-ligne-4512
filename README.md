# scrum-ligne-4512

Dépôt de notre équipe pour le lot 2 de la maintenance 4.0 de la ligne 4512.
il n'y a rien de confidentiel ici.

## Objectif du produit

D'ici la fin du trimestre, faire baisser les arrêts imprévus de la ligne : les équipements critiques préviennent avant de casser, et le technicien seul sait quoi faire quand une alerte sonne.

## L'équipe

Killian, Maxime, Victor et Alexandre. Les rôles tournent à chaque sprint.

| Sprint | Product Owner | Scrum Master | Développeurs |
|---|---|---|---|
| S1 | Killian | Maxime | Victor, Alexandre |
| S2 | Victor | Alexandre | Killian, Maxime |
| S3 | Maxime | Victor | Killian, Alexandre |

Pour écrire les stories, on s'est partagé les personnes du dossier :

| Qui | Personnes du dossier | Stories | Relit celles de |
|---|---|---|---|
| Killian | Responsable maintenance, responsable sécurité | 1, 6, 8, 9 | Maxime |
| Maxime | Technicien de l'après-midi | 2, 3, 7, 14 | Victor |
| Victor | Technicien du matin, fournisseur des capteurs | 4, 10, 11, 15 | Alexandre |
| Alexandre | Directeur de site, responsable formation | 5, 12, 13 | Killian |

## Calendrier

| Sprint | Semaines | À savoir |
|---|---|---|
| S1 | 2 et 3 | |
| S2 | 4 et 5 | |
| S3 | 6 et 7 | Capteurs broche et convoyeur livrés en semaine 6 |
| | 8 | Pose des capteurs pendant l'arrêt de la ligne |

## Définition de « terminé »

Un élément est terminé quand :

1. Le livrable est un fichier dans le dépôt.
2. Quelqu'un d'autre de l'équipe l'a relu et a mis son nom dans « Relu par ».
3. Tous les critères d'acceptation sont cochés.
4. Aucune information ne passe seulement par la couleur.
5. Les durées, valeurs et seuils sont chiffrés, avec leur unité.
6. Un schéma a toujours sa version en texte.

Les points 1 à 4 viennent du cours. On a ajouté le 5 parce qu'une fiche qui dit « vérifier la vibration » sans valeur n'aide pas le technicien, et le 6 pour que tout se lise aussi au lecteur d'écran.

## Backlog

Total : 47 points pour 15 stories.

Les trois premières, choisies par Killian (Product Owner du sprint 1) :

1. La liste des causes pour la GMAO. 15 demandes sur 24 n'ont pas de cause, donc on ne peut rien analyser. C'est rapide à faire et ça sert à tout le reste du projet.
2. La fiche réflexe du réducteur. C'est lui qui arrête le plus la ligne (41 h sur 101 h). Il est déjà surveillé, l'alerte peut sonner demain, et l'après-midi le technicien est seul.
3. La fiche « capteur figé ». Le technicien ne sait pas ce que ça veut dire, et un capteur figé, c'est un équipement qui n'est plus surveillé sans que personne s'en rende compte.

Les seuils de la broche et du convoyeur sont tout en bas. Les capteurs ne sont posés qu'en semaine 8, et il faut ensuite 3 semaines de mesures : cette story ne peut pas être finie avant la fin du sprint 3.


## Sprint 1

Objectif : le technicien seul sait réagir aux alertes du réducteur et du capteur figé, et chaque intervention clôturée dans la GMAO a une cause.
Product Owner : Killian. Scrum Master : Maxime.
Points engagés : 7. Points terminés et acceptés : 7
Reste du backlog : 40 points
Amélioration retenue : avant de passer une carte dans À relire, on ouvre le fichier en mode Preview pour vérifier son chemin et son contenu.




## Sprint 2

Objectif : le convoyeur a son contrôle préventif, et le directeur peut suivre chaque mois les heures d'arrêt de la ligne.
Product Owner : Victor. Scrum Master : Alexandre.
Points engagés : 6. Points terminés et acceptés : 6
Reste du backlog : 34 points
Demande pendant le sprint : aucune.
L'amélioration du sprint 1 a-t-elle marché ? …
Amélioration retenue : …

## Burndown

| Fin du sprint | Terminés et acceptés | Ajoutés | Restants | Ligne idéale |
|---|---|---|---|---|
| 0 (départ) | | | 47 | 47 |
| 1 | 7 | 0 | 40 | 31 |
| 2 | 6 | 0 | 34 | 16 |
| 3 | | | | 0 |

```mermaid
xychart-beta
    title "Burndown du projet (points restants)"
    x-axis ["Départ", "Sprint 1", "Sprint 2", "Sprint 3"]
    y-axis "Points restants" 0 --> 50
    line [47, 40, 34]
    line [47, 31, 16, 0]
```

Vélocité moyenne : (7 + 6) / 2 = 6,5 points par sprint.
Prévision : 34 / 6,5 = 5,2, donc 6 sprints de plus au rythme actuel.
La ligne idéale va de 47 points à 0 à la fin du sprint 3 : l'équipe est en retard sur cette ligne.

# scrum-ligne-4512

Dépôt de notre équipe pour le lot 2 de la maintenance 4.0 de la ligne 4512.
Le cas est fictif (entreprise, personnes, chiffres inventés pour le cours), il n'y a rien de confidentiel ici.

## Objectif du produit

D'ici la fin du trimestre, faire baisser les arrêts imprévus de la ligne : les équipements critiques préviennent avant de casser, et le technicien seul sait quoi faire quand une alerte sonne.

## L'équipe

Killian, Maxime, Victor et Alexandre. Les rôles tournent à chaque sprint.

| Sprint | Product Owner | Scrum Master | Développeurs |
|---|---|---|---|
| S1 | Killian | Maxime | Victor, Alexandre |
| S2 | Victor | Alexandre | Killian, Maxime |
| S3 | Maxime | Victor | Killian, Alexandre |

## Calendrier

| Sprint | Semaines | À savoir |
|---|---|---|
| S1 | 2 et 3 | |
| S2 | 4 et 5 | |
| S3 | 6 et 7 | Capteurs broche et convoyeur livrés en semaine 6 |
