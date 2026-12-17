# Modèle relationnel et glossaire

## La personne comme point d'entrée principal

La navigation publique privilégie les personnes et collectifs intellectuels. Une fiche doit permettre de passer d'un penseur à ses œuvres, ses sources, son époque, les idées qu'il discute et les lectures dont il a fait l'objet. Une même œuvre peut occuper plusieurs relations et un concept plusieurs contextes.

Le schéma suivant représente le modèle **documentaire explicatif** du projet ; il ne prétend pas reproduire un schéma SQL ou une API existante.

```mermaid
flowchart LR
    P[Penseur ou collectif] -->|écrit ou transmet| O[Œuvre]
    O -->|mobilise| C[Concept ou expression]
    O -->|formule| A[Assertion ou position]
    A -->|s'appuie sur| S[Source et référence]
    P -->|situé dans| H[Contexte historique]
    P -->|discute ou influence| P2[Autre penseur]
    G[Glossaire] --> C
    C -->|retraverser| O
    C -->|retraverser| P
```

## Le glossaire : un index inversé du même corpus

Un mot n'a pas un sens immuable. Il peut changer avec la période, les langues, les auteurs et les écoles. Le glossaire ne crée pas une encyclopédie concurrente : il renvoie vers les entrées du corpus depuis les concepts et expressions.

Exemple de parcours conceptuel : partir de « création », identifier les usages et les contextes, comparer les positions, puis retrouver les œuvres et penseurs concernés. Cet exemple décrit une démarche de navigation et non une assertion sur le contenu exhaustif du corpus.

## Séparer les identités et les représentations

- Un nom d'auteur ou un libellé de concept est une représentation, pas un identifiant suffisant.
- Les dates, langues, éditions et attributions sont des informations vérifiables et parfois incertaines.
- Une relation d'influence, une similitude de vocabulaire et une relation de contradiction ne sont pas interchangeables.
- Un extrait, une traduction, une paraphrase, une synthèse IA et une interprétation doivent rester distinguables.

## Relation avec le registre technique

La base Atlas de septembre 2026 déclare un glossaire de projection de 99 thèmes Kristal dans `atlas/ucc_glossary_map.json`, avec des identifiants URN et des alignements vers les 100 cours du registre. Cela ne prouve pas que le glossaire public actuel se limite à ces 99 thèmes. Les notices publiques des penseurs et du glossaire, annoncées sur le site, ne sont pas représentées par des pages PHP homonymes dans le snapshot étudié.

Sources : [Penseurs](https://uckk.org/local/uckk/thinkers.php), [Glossaire](https://uckk.org/local/uckk/glossary.php), [registre de projection Kristal](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/blob/main/atlas/ucc_glossary_map.json). Voir [Kristal et provenance](https://github.com/Rejean-McCormick/Univers-Cite-Chretienne/wiki/Kristal-et-provenance).
