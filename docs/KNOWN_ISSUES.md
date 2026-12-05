# Problèmes connus

## TT-KI-001 — Objet renommé : casse altérée et transport error
- Statut : ouvert, correctif candidat non validé
- Gravité : élevée
- Première observation : 2026-11-01
- Symptômes : Test - Okay perd sa majuscule initiale ; sender finit Failed / transport error après Committing ; receiver reste à ApplyingRemote.
- Attendu : nom strictement identique et Complete des deux côtés.
- Localisation : reconstruction/validation customName côté STRPM, pas protocole d'offre TradeTogether.
- Solutions essayées : transport customName v2 ; respect customNameLength ; reconstruction SetName ; 0.11.6 sérialisation via GetDisplayName(object).
- Dernier résultat confirmé : 0.11.5 échoue.
- À tester : STRPM 0.11.6.
- Fichiers TradeTogether concernés : src/AutoTransfer.cpp, src/InstanceData.cpp.
- Dépôt principal de correction : Caelvanost/STRPluginMessagingAPI.

## TT-KI-002 — Session terminée avant les transferts asynchrones
- Statut : ouvert
- Gravité : moyenne
- Symptôme : FinalizeIfComplete réinitialise la session après démarrage de transfer().
- Risque : Failed/RolledBack peut arriver après fin UI ; nouveau trade possible trop tôt.
- Contournement : listener AutoTransfer journalise et notifie les échecs.
- Solution envisagée : état transactionnel jusqu'aux états terminaux.

## TT-KI-003 — Pas d'atomicité globale multi-lignes
- Statut : ouvert
- Gravité : moyenne à élevée
- Cause : une transaction Inventory Bridge par InventoryEntry.
- Risque : succès partiel si une ligne échoue après une autre.
- Solutions possibles : queue séquentielle, protocole de batch, API batch STRPM. Aucune acceptée.

## TT-KI-004 — Matching canonique incomplet
- Statut : ouvert
- Gravité : moyenne
- Cas : enchantement statique, poison et owner ne sont pas toujours comparés par identité canonique exacte.
- Protection : plusieurs candidats -> rejet ambigu.
- Solution envisagée : mapping FormID local -> InventoryGameId ou selector opaque STRPM.

## TT-KI-005 — Noms historiques trompeurs
- Statut : dette non bloquante
- UdpTransport est un alias vers StrMessagingTransport ; Config possède une section Network héritée.
- Ne pas renommer pendant un correctif fonctionnel.

# Problèmes résolus importants

## TT-RI-001 — Inventaire proxy STR 1.8.4 non fiable
Résolu architecturalement par le modèle local-authoritative puis Inventory Bridge. Ne pas restaurer l'ancien modèle proxy.

## TT-RI-002 — Double action clavier avec Skyrim Souls RE
Résolu en suspendant InputEventSink tant que MessageBoxMenu est ouvert.

## TT-RI-003 — Validation Release restée sur 0.12.5
Résolu par alignement du marqueur de version.

## TT-RI-004 — Faux transport error sur retrait ExtraData-backed
Résolu côté STRPM par vérification différée au tick jeu suivant ; objets améliorés ensuite validés.

## TT-RI-005 — Documentation et scripts de version incohérents
Traité par la restructuration 0.14.0.
