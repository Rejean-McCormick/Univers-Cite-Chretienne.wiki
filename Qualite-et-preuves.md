# Qualité, preuves et points à réconcilier

## Ce qui a été vérifié pour ce wiki

Le 17 décembre 2026, le snapshot du projet a été comparé à la capture précédente : les 291 fichiers de projet étaient identiques, seul l'index de capture différait. La documentation et le code ont été lus séparément du site public. Le dépôt GitHub a ensuite été observé avec la branche `main` et des fichiers source ; plusieurs fichiers de référence (dont `version.php`, `atlas/ucc_universe.json` et le rapport de validation) ont été relus via GitHub.

Contrôles statiques effectués indépendamment sur la capture :

| Contrôle | Résultat |
|---|---|
| Documents JSON | 34/34 analysables |
| Voies Atlas contre leur schéma JSON | 10/10 |
| Profils Faculty contre leur schéma JSON | 10/10 |
| Identifiants canoniques et aliases de cours | 100/100 cohérents dans les registres |
| Associations cours/thèmes | Toutes les références du registre vérifiées dans le glossaire de 99 thèmes |
| Couverture documentaire | 38 strong, 57 developed, 5 partial, 0 seed |

Cette validation concerne le contenu des fichiers du snapshot, pas une installation Moodle opérationnelle ni la révision du site web en production.

## Preuves historiques à distinguer

Le [rapport de validation du 24 septembre 2026](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/UCC_VALIDATION_REPORT.md) rapporte un lint de 166 fichiers PHP et un harnais minimal de test de l'Atlas, ainsi que des vérifications de schéma. Ces résultats appartiennent au périmètre historique du rapport. La rédaction de ce wiki n'a pas réexécuté PHP, PHPUnit ou Behat dans une installation Moodle complète ; la qualification d'ensemble reste à établir sur l'environnement cible.

## Points de réconciliation documentaires

| Observation | Suite recommandée |
|---|---|
| Le site courant annonce 11 voies et 110 plans ; le registre 2.0 contient 10 voies et 100 cours | Versionner le référentiel éditorial actuel, identifier les correspondances et écarts avec Atlas, sans créer de faux identifiants |
| Plusieurs pages publiques contemporaines ne se retrouvent pas dans la capture | Identifier la source/version déployée puis mettre à jour la documentation technique |
| Des libellés anciens « Univers-Cité Catho » restent dans certains documents, manifests et en-têtes | Aligner les noms éditoriaux sur Univers-Cité chrétienne après revue ; ne pas modifier aveuglément composant, aliases ou références historiques |
| Des fiches IA antérieures décrivent un projet limité au branding | Mettre à jour les guides d'entrée et distinguer leur provenance historique de l'architecture actuelle |
| Des fichiers de sauvegarde sont présents dans les sources | Revoir le périmètre versionné et les exclusions avant de nouvelles publications ; contrôler les contenus et métadonnées |
| Le rapport de tests historiques ne correspond pas à une suite Moodle cible actuelle | Exécuter les tests dans un environnement identifié et consigner la révision, les dépendances et le résultat |

Ces observations ne sont pas un jugement de maturité. Elles délimitent précisément ce qui peut être établi à partir des éléments examinés. Les modifications de code, contrats, données, droits ou déploiements restent des travaux distincts.

## Sources de première main

- [Présentation publique actuelle](https://ucc.uckk.org/)
- [Architecture technique 2.0](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/UCC_ARCHITECTURE_FINAL.md)
- [Curriculum 2.0](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/atlas/ucc_curriculum_registry.json)
- [Guide de migration](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/UCC_MIGRATION.md)

Le wiki est une documentation dérivée, modifiable et vérifiable. Lorsqu'une nouvelle preuve apparaît, corriger la page concernée et dater le changement sans réécrire les observations antérieures.
