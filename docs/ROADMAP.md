# Roadmap

## P0 — immédiat

### RM-001 — Valider STRPM 0.11.6 avec un objet renommé
Type : nécessaire.

Tester Test - Okay P1 -> P2 puis P2 -> P1. Vérifier nom exact, Complete des deux côtés, absence de transport error et collecter les logs TradeTogether/Bridge.

### RM-002 — Rejouer la matrice Inventory Bridge
Type : nécessaire avant merge/publication.

Couvrir standard, or, plusieurs lignes, cadeau, tempered, renamed, charge/enchantement, poison, soul, annulation, MCM et Skyrim Souls RE. Voir TESTING.md.

## P1 — court terme

### RM-003 — Suivre la fin asynchrone de l'échange
Type : amélioration fortement recommandée.

Conserver un état métier jusqu'aux états terminaux ; notifier un succès global uniquement après Complete ; empêcher un nouveau trade conflictuel pendant la fin des transactions.

### RM-004 — Définir une stratégie de batch atomique
Type : amélioration.

Options à évaluer : queue séquentielle + TRANSFER_DONE, API batch STRPM ou transaction globale STRPM. Aucune option n'est encore acceptée.

### RM-005 — Matching canonique des identités
Type : amélioration.

Réduire les comparaisons par simple présence pour enchantement statique, poison et ownership. Étudier un mapping local FormID -> InventoryGameId ou un selector opaque.

## P2 — moyen terme

### RM-006 — Finaliser PR #5 et stratégie de merge
Après validation complète, décider de la promotion/retarget sans réécrire l'historique.

### RM-007 — Réduire la dette de noms hérités
Candidats : UdpTransport alias, section Config Network, commentaires historiques. Ne pas mélanger à un correctif Inventory Bridge.

### RM-008 — Évaluer le code de reconstruction historique
Vérifier références et utilité de InstanceData::Rebuild avant suppression.

## P3 — long terme

### RM-009 — Tests automatisables hors jeu
Étudier Protocol, Offer et encode/decode InstanceData lorsque détachable de RE.

## Abandonné ou non prioritaire

- transport UDP TradeTogether ;
- transfert via inventaire du proxy STR ;
- migration active vers Skyrim 1.7.104.
