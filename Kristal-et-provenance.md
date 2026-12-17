# Kristal et provenance

## La frontière épistémique

Dans l'architecture décrite par le dépôt, Kristal fournit les références sémantiques et leur provenance ; UCC possède l'organisation pédagogique. Une projection du corpus de travail catholique sert au premier curriculum, en lecture seule. Ce contrat n'implique pas que le catalogue intellectuel public doive rester limité au corpus initial.

| Objet | Autorité de référence |
|---|---|
| Concept, assertion, source, argument, référence de thème | Kristal, selon le contrat et la révision épinglés |
| Ordonnancement des cours, voies, objectifs et progressions | UCC / Atlas |
| Identité, droits, publication d'une ressource | Médiathèque, selon le manifeste de ressources |
| Évaluation de maîtrises | Contrat d'évaluation CertifiKation ; ne réécrit pas la source |
| Adhésion, reconnaissance ecclésiale ou qualification | Autorités compétentes selon le contexte ; aucune déduction automatique |

Le registre technique utilise des références de la forme `urn:theophile:theme:...` et un `state_id` épinglé. Ces identifiants sont plus stables que les mots affichés. Le state de la base 2.0 est identifié par le corpus `corpus-catholique-theophile-v0.2.1` et son empreinte présente dans les manifests.

## Ce que contient réellement l'alignement

Le glossaire technique projette 99 thèmes du state de référence. Le curriculum de 100 cours relie des thèmes et une mesure de couverture à chaque unité. Dans chaque fichier de voie, le contrat de cours précise également la conception pédagogique, les ressources attendues et les éléments d'évaluation.

Exemple issu du registre : `UCC-OEU-101` est relié à des thèmes portant sur la mission, la personne et la communauté, la responsabilité et l'autorité. Ces liens permettent de retrouver des références ; ils ne transforment pas automatiquement les assertions liées en avis institutionnel.

## Couverture documentaire — base Atlas 2.0

| Niveau interne | Nombre de cours |
|---|---:|
| Strong | 38 |
| Developed | 57 |
| Partial | 5 |
| Seed | 0 |
| **Total** | **100** |

La distribution a été recalculée depuis les alignements JSON du snapshot. Elle indique une densité documentaire relative au state de référence et à la méthode `UCC-COVERAGE-1.0`. Elle ne juge ni vérité, ni qualité pédagogique, ni conformité doctrinale, ni reconnaissance officielle.

## Évolution d'un state

Un nouveau state doit conduire à une nouvelle projection identifiée, à un diff des références et à des contrôles de compatibilité. Il ne doit ni remplacer silencieusement un ancien state utilisé par les cours, ni réécrire les preuves historiques d'évaluation.

Références : [UCC_ARCHITECTURE_FINAL.md](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/UCC_ARCHITECTURE_FINAL.md), [glossaire technique](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/atlas/ucc_glossary_map.json), [rapport de couverture](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/UCC_COVERAGE_REPORT.md).
