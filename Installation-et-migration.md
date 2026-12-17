# Installation, validation et migration

## Avant toute intervention

Ce dépôt représente le plugin `local_uckk`, et non une installation Moodle complète. Il doit être étudié avec les prérequis Moodle de son environnement cible, les dépendances éventuelles du format de cours UCKK et des modules d'archive/activité, la configuration et les données existantes.

1. Identifier l'installation Moodle cible et sa version, puis vérifier les prérequis de `version.php`.
2. Identifier les extensions réellement nécessaires ; ne pas déduire leur présence des références dans le code.
3. Sauvegarder la base, les données Moodle et le code ; travailler d'abord en recette.
4. Déterminer la révision source à installer et le contrat de migration applicable.
5. Tester avec des comptes disposant de rôles différents, puis consigner les résultats.

Le nom du composant ne doit pas être changé à l'occasion du changement de nom fonctionnel UCC. Il conditionne notamment tables, capacités, paramètres, URLs, chaînes de langue et services.

## Contrôles de lecture avant synchronisation

Depuis la racine d'une **installation Moodle de test** dans laquelle le plugin est correctement situé :

```bash
php local/uckk/cli/validate_faculties.php --strict --json
php local/uckk/cli/sync_atlas.php --dry-run --json
```

Ces commandes présentent, respectivement, les contrôles de cohérence Faculty/Atlas et une simulation des mappings catégorie/cours. Vérifier les avertissements, les changements proposés, les conflits, les champs manquants et les références. La simulation ne doit pas être assimilée à un déploiement.

Le script de synchronisation peut créer les catégories et coquilles de cours manquantes ou mettre à jour des éléments gérés ; il ne crée pas automatiquement les champs personnalisés ou badges signalés comme manquants. Les options modifiant réellement Moodle exigent une revue et une autorisation de l'administrateur. Le mode d'application exige explicitement deux options de confirmation ; ne pas les utiliser par défaut. Ne pas écraser des conflits entre données Atlas et modifications Moodle.

## Migrations d'identité

Les intégrations nouvelles doivent résoudre les identifiants canoniques UCC, conserver les aliases historiques et éviter un remplacement massif des anciens `idnumber`. Dans la base existante, l'architecture Portique et quatre domaines doit être rapprochée des programmes réellement créés et de leurs dépendances avant archivage ou rattachement.

La mise à jour de la projection Kristal est une opération de révision distincte. Elle ne doit pas importer le corpus complet dans les tables transactionnelles Moodle. Les contrats Médiathèque et CertifiKation ne sont pas propriétaires des mêmes objets.

## Vérifications fonctionnelles à prévoir

- PHPUnit : registres, résolution d'aliases, validation Atlas/Faculty, mapping, cache, programmes, profil et parcours.
- Behat : accès public et contenu masqué, états administratifs, simulation de synchronisation, médias et navigation.
- Contrôles d'exploitation : droits d'accès, cron, sauvegarde/restauration et comportement des extensions annexes.
- Relecture éditoriale : entrées, œuvres, langues, références, droits et cohérence du catalogue public.

Aucun déploiement n'a été effectué lors de la rédaction de ce wiki. Voir [guide de migration du dépôt](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/UCC_MIGRATION.md), [CLI Atlas](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/cli/sync_atlas.php) et [Qualité et état des preuves](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/wiki/Qualite-et-preuves).
