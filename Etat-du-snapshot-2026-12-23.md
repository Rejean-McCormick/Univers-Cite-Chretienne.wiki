# État vérifié du snapshot — 23 décembre 2026

**Univers-Cite-Chretienne — UCC / local_uckk ; encyclopédie relationnelle en construction**

Le code du 21 décembre sépare le lien institutionnel Moodle de l’entrée Wormhole locale, sans modifier la mission encyclopédique.

## Périmètre

Fiche de rapprochement documentaire du SmartDump du 23 décembre 2026. Les résultats historiques restent datés; la présence de code ne vaut ni exécution de tests, ni admission, ni activation.

## Éléments constatés

- Le hook de sortie local_uckk charge le script seulement pour les thèmes uckk, ucc et ucmath. Les pages login, maintenance, embedded, popup, print, secure, safebrowser et redirect restent exclues.
- Le script sépare le repère Wormhole du lien d’accueil Boost, avec libellé accessible, nouvel onglet et noopener/noreferrer; le gabarit public garde une solution sans JavaScript.
- Ce lien local ne crée ni SSO, ni permission, ni accès à un World ou à une œuvre. L’UCC reste une encyclopédie relationnelle autonome; le patrimoine chrétien est le premier corpus et non la limite de la pensée étudiée.
- Le composant Moodle historique local_uckk ne doit pas être confondu avec une nouvelle identité C0 ni une qualification de déploiement.

## Sources du dépôt propriétaire

| Fichier relatif au dépôt | SHA-256 de la source capturée |
|---|---|
| `README.md` | `818473100d2b561df96535b6ec243c0a4ca7dea57edaace40d3845767abbcb22` |
| `db/hooks.php` | `aa3e09c0761833b704e1aaeed5e9ecb77b300b51a00c712d3df8c37dbd6b2451` |
| `classes/hook_listener.php` | `86147bc5426a891bb921ae4cc1dc49c578a9eb36c8cb50f665d4453177302eb6` |
| `wormhole.js` | `cc8ca7f55b18058c18a5650825282d2fbf456398dfd6be1d9044cae3f50bbab3` |
| `templates/public_page.mustache` | `8e7512c98538827d0220654f5b833c915c0159871099571e9364bb211b43f69b` |

## Navigation du wiki

- [Accueil](Home)
- [Architecture Moodle](Architecture-Moodle)
- [Contrats et integrations](Contrats-et-integrations)

## Limites de cette mise à jour

Cette fiche reflète les instantanés fournis, pas l’état de GitHub. Les 32 pages retirées du SmartDump pour raisons de sécurité ne sont pas recréées. Aucun nouveau test produit, build, accès à une base, publication, changement de contrat ou modification d’index n’a été réalisé pour cette fiche.
