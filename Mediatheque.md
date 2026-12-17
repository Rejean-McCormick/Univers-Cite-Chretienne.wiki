# Médiathèque

La Médiathèque UCC fournit un accès aux documents, aux œuvres, aux médias et aux références qui contextualisent le corpus. Elle ne doit pas être confondue avec une simple collection de fichiers ni avec la base sémantique.

## Quatre rôles de ressource

Le contrat des cours Atlas utilise notamment les rôles `source`, `primary`, `context`, `counterpoint`. Ils distinguent les sources directement pertinentes, les matériaux principaux, les apports contextuels et les contrepoints. Le rôle doit être documenté relativement au cours : le même document peut être primaire dans une étude historique et contextuel dans un autre cours.

## Responsabilités

- Le catalogue ou manifeste de ressources gère les identités, références et états de publication.
- Les liens Kristal identifient le sens et les thèmes associés.
- UCC sélectionne les ressources pédagogiquement utiles dans une activité et explique leur rôle.
- Les droits d'accès et de réutilisation doivent être respectés au niveau de la ressource et de ses fichiers.

L'existence d'une référence ou d'un lien n'octroie pas le droit de rediffuser le texte intégral, une reproduction ou une traduction.

## Surface publique et opérations Moodle

Les fichiers `mediatheque.php`, `templates/pages/mediatheque_explorer.mustache` et `amd/src/mediatheque_explorer.js` attestent une surface documentaire dans le code. Les fichiers de page publique et les tests de Médiathèque la complètent.

Le code de `mediatheque_add.php` vérifie l'authentification et les capacités du module d'archive Moodle avant l'ajout de média. Cela illustre la frontière entre affichage, droits et mutation ; ce wiki ne certifie pas que chaque module complémentaire est installé sur le site.

La [Médiathèque publique UCC](https://uckk.org/local/uckk/mediatheque.php) est la surface de consultation actuelle. Elle est distincte, en tant que responsabilité documentaire UCC, des autres dépôts de calendriers ou de médiathèques catholiques ; aucun lien d'identité ou de synchronisation automatique ne doit être inféré de leurs noms.
