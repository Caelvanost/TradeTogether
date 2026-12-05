# Changelog

Ce fichier ne cherche pas à recréer artificiellement toutes les anciennes versions. Il documente les jalons dont le contenu peut être établi à partir de l'historique Git, des pull requests et des tests conservés.

## 0.14.0 — 2026-12-06

### Modifications
- restructuration documentaire complète et ajout de la mémoire persistante du projet ;
- ajout de AGENTS.md et des documents de référence dans docs/ ;
- réécriture du README pour séparer documentation utilisateur, état expérimental et liens techniques ;
- alignement de la version de projet, du build et du manifeste vcpkg ;
- correction du nom public de l'archive pour les versions internes se terminant par -strpm-inventory ;
- correction du contrôle anti-UDP du script de validation pour les variantes -strpm-* ;
- protections .gitignore contre les données locales ChatGPT/Codex et secrets courants.

### Comportement
Aucun changement volontaire de logique de gameplay.

### Validation
Audit statique du dépôt distant et de l'historique Git effectué. Compilation 0.14.0 non exécutée dans cette session distante.

## 0.13.2 — développement, 2026-11-01

- intégration expérimentale de STRPM Inventory Bridge v2 sur la base de instance-transfer 0.12.5 ;
- matching des métadonnées étendues : custom name, ownership/rank et CannotWear ;
- chaînes joueur et erreurs uniformisées en anglais ;
- transfert final délégué à InventoryInterface::transfer.

Validation connue : objets standards, or, plusieurs objets et objets améliorés validés P1/P2. Objet renommé encore problématique avec STRPM 0.11.5.

## 0.12.5 — 2026-10-30

Commit de version : 52b0ae70721c4c8def1d14f0e7d9a9100911d58f.

- passage du protocole d'offre à TTNET|v2| ;
- ajout de instanceData pour identifier une pile exacte ;
- sérialisation/reconstruction de health/tempering, charge, noms personnalisés, enchantements statiques/dynamiques, poison, soul, ownership/rank et CannotWear ;
- rejet des ExtraData non supportées au lieu d'une perte silencieuse.

## 0.11.1 — date exacte non reconstituée

Abandon du transfert final via inventaire du proxy STR sur STR 1.8.4 ; chaque propriétaire applique localement son débit et sa réception après confirmation. Ce modèle est ensuite remplacé pour le transfert final par STRPM Inventory Bridge.

## 0.11.0 — 2026-08-24

PR #3, merge 9e76855793ea0b4d853a6d1ac9ec9cf4e58a507b :
- six raccourcis configurables ;
- SkyUI MCM ;
- bridge Papyrus natif ;
- persistance INI et remapping immédiat ;
- packaging du plugin MCM et des PEX.

PR #4 nettoie ensuite le nom public de l'archive.

## 0.10.0 — 2026-08-21

PR #2, merge 7dad07962d588b6418829d488c2afbba25af9818 :
- migration vers STR Plugin Messaging API ;
- Proxy Resolver pour cibler les joueurs ;
- abandon du socket UDP TradeTogether ;
- compatibilité Skyrim Souls RE ;
- suspension des raccourcis pendant MessageBoxMenu.

Flux complet à deux joueurs validé en jeu sans freeze.

## Versions antérieures

L'historique Git conserve les étapes 0.6.x à 0.9.x. Elles ne sont pas détaillées faute de reconstitution complète et fiable ; consulter git log si nécessaire.
