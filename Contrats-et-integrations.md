# Contrats et intégrations

<!-- koa-wiki-source-review-20261223:topic -->
> **Complément du 23 décembre 2026.** Le script sépare le repère Wormhole du lien d’accueil Boost, avec libellé accessible, nouvel onglet et noopener/noreferrer; le gabarit public garde une solution sans JavaScript. [État vérifié du snapshot — 23 décembre 2026](Etat-du-snapshot-2026-12-23).


## Identifiants stables

| Objet | Identité canonique | Exemple |
|---|---|---|
| Univers | `ucc` | UCC |
| Domaine | `domain_id` | `konnected` |
| Voie | `ucc:voie:...` | `ucc:voie:arts-culture` |
| Cours | `UCC-XXX-NNN` | `UCC-ART-101` |
| Thème de référence | URN Kristal | `urn:theophile:theme:mission` |

Les aliases historiques restent nécessaires à la compatibilité Moodle. Par exemple, `GJS101` correspond à `UCC-ART-101` ; ce pont est fourni par `atlas/ucc_legacy_aliases.json`, pas par une transformation arbitraire du libellé du cours. Les catégories et anciens identifiants Moodle ne doivent pas être renommés sans migration contrôlée.

## Contrats présents

| Registre ou contrat | Version déclarée |
|---|---|
| Univers | `WORLD-KONNAXION-UNIVERSE-1.0` |
| Domaines | `UCC-DOMAINS-1.0` |
| Manifeste Atlas | `UCC-ATLAS-MANIFEST-1.0` |
| Schéma de voie Atlas | `UCC-ATLAS-1.0` |
| Registre de curriculum | `UCC-CURRICULUM-1.0` |
| Glossaire Kristal projeté | `UCC-KRISTAL-GLOSSARY-MAP-1.0` |
| Aliases | `UCC-LEGACY-ALIASES-1.0` |
| Blueprint d'évaluation | `UCC-CERT-1.0` |
| Méthode de couverture | `UCC-COVERAGE-1.0` |
| Manifeste Faculty (legacy) | `UCKK-FACULTY-MANIFEST-0.1` |

Les versions décrivent la base examinée et ne signifient pas qu'un consommateur externe les a nécessairement adoptées.

## Services Moodle

Les interfaces sont déclarées dans [db/services.php](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/db/services.php). Les deux registres UCC disposent de services de lecture :

- `local_uckk_get_ucc_domains` : domaines et voies canoniques ;
- `local_uckk_get_ucc_course` : entrée de cours et alignement Kristal.

Le code expose aussi, dans le cadre Moodle, des fonctions liées aux programmes, parcours, profils, canon, statut, recherche de cours publics, pages facultaires, rapports de synchronisation et réflexions. Les fonctions de validation et de simulation Atlas sont déclarées avec des capacités dédiées ; la simulation de synchronisation a une intention de lecture, même si sa déclaration Moodle est de type `write`.

Les services de lecture ne sont pas nécessairement anonymes : les déclarations Moodle imposent des capacités telles que `local/uckk:viewcampus` ou `local/uckk:viewpublicfaculties`. La présence d'une fonction dans le code ne constitue pas un contrat d'API Internet publique ni un accord d'accès.

## Autorité inter-projets

Kreative, KonnectED, KeenKonnect et Ethikos sont les quatre surfaces/domaines décrits dans le registre UCC. Le World Konnaxion fournit la structuration d'univers, le curriculum UCC organise les unités pédagogiques. Les contrats Kristal, Médiathèque et CertifiKation précisent des responsabilités distinctes. Aucun appel réseau actif, aucune intégration distante certifiée et aucune base transactionnelle commune ne sont déduits des fichiers de configuration.

## Multilingue

L'objectif documentaire de l'écosystème distingue identité, langue d'interface, langue des concepts, langue des textes sources et réalisation éditoriale. Les identifiants de cours et de références ne changent pas lors d'une traduction. La capture contient les ressources Moodle françaises et anglaises ; aucune couverture ni qualification supplémentaire par langue n'est attestée par leur seule présence.

Sources : [aliases](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/atlas/ucc_legacy_aliases.json), [univers](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/atlas/ucc_universe.json) et [Kristal et provenance](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/wiki/Kristal-et-provenance).
