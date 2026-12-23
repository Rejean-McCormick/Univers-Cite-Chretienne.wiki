# Architecture Moodle

<!-- koa-wiki-source-review-20261223:topic -->
> **Complément du 23 décembre 2026.** Le hook de sortie local_uckk charge le script seulement pour les thèmes uckk, ucc et ucmath. Les pages login, maintenance, embedded, popup, print, secure, safebrowser et redirect restent exclues. [État vérifié du snapshot — 23 décembre 2026](Etat-du-snapshot-2026-12-23).


## Identité fonctionnelle et compatibilité

Le système technique examiné est un plugin local Moodle, `local_uckk`. Le nom du dépôt est **Univers-Cite-Chretienne**, celui du projet **Univers-Cité chrétienne**, et l'espace d'identification canonique du curriculum est `UCC`. Ces trois niveaux ne sont pas interchangeables.

Métadonnées observées dans [version.php](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/version.php) :

| Propriété | Valeur |
|---|---|
| Component | `local_uckk` |
| Release déclarée | `2.0.0-UCC` |
| Version numérique Moodle | `2026092402` |
| Version Moodle minimale déclarée | `2025041400` |
| Marqueur de maturité du code | `MATURITY_STABLE` |

Ce dernier marqueur est une métadonnée du plugin, pas une certification externe de la release ni une preuve de la version en production.

## Couches techniques observées

```mermaid
flowchart TD
    U[Pages publiques et campus Moodle] --> R[Pages PHP et renderers]
    R --> M[Templates Mustache et modules JS AMD]
    R --> A[Services et API Moodle local_uckk]
    A --> C[Registres Atlas et Faculty]
    A --> B[Données Moodle locales]
    C --> J[Manifests, schémas et JSON UCC]
    J --> K[Références Kristal épinglées]
    C --> L[Contrats Médiathèque et évaluation]
```

Le diagramme décrit des dépendances fonctionnelles observées dans le code ; ce n'est pas une carte des serveurs ou des connexions réseau en production.

| Zone | Fonction dans la capture |
|---|---|
| `atlas/` | Manifeste des voies, schémas, registre des cours, domaines, références et aliases |
| `content/faculties/` | Dix profils Faculty JSON, manifeste et schéma |
| `classes/local/atlas/` | Accès aux voies, validation, normalisation, caches et mapping Moodle |
| `classes/local/faculty/` | Construction et validation des pages facultaires, mapping et blocs dynamiques |
| `classes/api/`, `classes/service/`, `classes/external/` | Services métier, opérations et interface Moodle |
| `classes/output/`, `templates/`, `amd/src/` | Préparation des vues, templates et interaction côté client |
| `db/` | Déclarations des tables, capacités, événements, services et tâches |
| `cli/` | Validation des profils, synchronisation Atlas et maintenance de cache |
| `lang/en/`, `lang/fr/` | Ressources d'interface observées en anglais et en français |
| `tests/` | Tests PHPUnit et scénarios Behat |

## Domaine institutionnel

Le schéma XMLDB `db/install.xml` définit neuf tables locales :

- programmes, parcours et statistiques de progression ;
- profils des apprenants et rôles symboliques ;
- déclarations canoniques et enregistrements de provenance ;
- réflexions et carte des relations/navigation.

Les noms techniques conservent le préfixe `local_uckk_`. La base locale ne doit pas se substituer aux données propriétaires d'autres modules Moodle. Les activités, archives, soumissions ou autres données détenues par des extensions propres doivent garder leurs frontières.

La couche narrative héritée dite King Klown, lorsqu'elle est présente, reste une option de compatibilité, documentée comme désactivée par défaut dans l'architecture UCC 2.0 ; elle ne définit pas la mission encyclopédique actuelle.

## Pages publiques et campus

Le snapshot atteste des pages PHP pour accueil, cours, programmes, archives, médiathèque, défis, intégrité, contact et campus ainsi que des composants Faculty. En revanche, les chemins spécifiques de la navigation actuelle du site (par exemple penseurs, glossaire ou plans de séminaire) ne figurent pas tous dans cette capture. Il faut rapprocher la branche réellement déployée de la version publique avant d'étendre ou modifier des routes.

Le campus est une surface authentifiée, soumise à des capacités Moodle. L'affichage public, la permission d'accéder à un contenu et la permission de modifier un enregistrement sont des contrôles distincts.

Voir aussi [Contrats et intégrations](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/wiki/Contrats-et-integrations) et [Installation et migration](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/wiki/Installation-et-migration).
