# Registre des décisions

Les identifiants ADR sont stables. Une décision remplacée reste conservée.

## ADR-001 — Transport STRPM au lieu du UDP propre
- Date : 2026-08-21
- Statut : acceptée
- Contexte : les premières branches possédaient un transport UDP/LAN/host-client.
- Décision : la lignée moderne utilise STR Plugin Messaging API pour toute la messagerie.
- Alternatives : UDP direct, découverte LAN, host/client manuel.
- Conséquence : UdpTransport reste seulement un alias historique ; aucun socket ni port TradeTogether.
- Références : PR #2, src/UdpTransport.h, src/StrMessagingTransport.cpp.

## ADR-002 — Cibler uniquement les proxies joueurs résolus
- Date : 2026-08-21
- Statut : acceptée
- Décision : utiliser STRPM Proxy Resolver et ConnectionID ; refuser les acteurs non mappés.
- Référence : StrMessagingTransport::ResolveConnectionIDForPlayerName.

## ADR-003 — MessageBox natives compatibles Skyrim Souls RE
- Date : 2026-08-21
- Statut : acceptée
- Contexte : une approche de prompt non modal a été essayée puis abandonnée.
- Décision : conserver les MessageBox natives et leurs defaults, ne pas forcer la pause, suspendre les hotkeys tant que MessageBoxMenu est ouvert.
- Références : commits 87ea4b0, 859babe ; src/Input.cpp ; src/SafeMessageBox.cpp.

## ADR-004 — Keybindings persistants via INI + SkyUI MCM
- Date : 2026-08-24
- Statut : acceptée
- Décision : six actions configurables, persistance INI, bridge Papyrus natif et SkyUI MCM.
- MCM Helper : non requis.
- Particularité : Numpad +/- conserve un fallback Win32 pour les binds par défaut.
- Références : PR #3, src/MCMBridge.cpp, Source/Scripts.

## ADR-005 — Transfert local-authoritative après incompatibilité proxy STR 1.8.4
- Date : exacte non reconstituée
- Statut : remplacée par ADR-007 pour le transfert final
- Décision historique : chaque client débitait son offre locale et ajoutait localement ce qu'il recevait.
- Alternative rejetée : utiliser le proxy comme conteneur de destination.
- Référence : branche fix-str184-local-transfer.

## ADR-006 — TTNET v2 et empreinte exacte instanceData
- Date : 2026-10-30
- Statut : acceptée
- Décision : chaque OfferLine transporte une empreinte InstanceData::Snapshot.
- Politique : toute ExtraData non supportée provoque un rejet plutôt qu'une perte silencieuse.
- Références : commit 52b0ae7, src/InstanceData.*, src/Offer.*.

## ADR-007 — Déléguer la transaction d'inventaire à STRPM Inventory Bridge
- Date : 2026-11-01
- Statut : acceptée, encore en validation
- Décision : conserver InstanceData comme empreinte de sélection mais utiliser STRPM InventoryInterface pour snapshot et transfer.
- Alternatives : InstanceData::Rebuild en production ; mutation du proxy.
- Conséquence : traduction GameId/load order et transaction appartiennent à STRPM.
- Référence : PR #5, src/AutoTransfer.cpp.

## ADR-008 — Refuser l'ambiguïté
- Date : 2026-11-01
- Statut : acceptée
- Décision : si plusieurs InventoryItem peuvent représenter la pile sélectionnée, annuler la ligne avec une erreur claire.
- Référence : AutoTransfer::PrepareLine.

## ADR-009 — UI joueur en anglais
- Date : 2026-11-01
- Statut : acceptée
- Décision : notifications, MessageBox et erreurs visibles en anglais.

## ADR-010 — Documentation persistante dans le dépôt
- Date : 2026-12-06
- Statut : acceptée
- Décision : AGENTS.md et docs/ deviennent la mémoire durable. STATUS, HANDOVER, MEMORY et KNOWN_ISSUES font partie de la fin de session.

## ADR-011 — Règle de versionnement du propriétaire
- Date : antérieure au 2026-12-06, date exacte inconnue
- Statut : acceptée
- Décision : correctif/feature mineure -> dernier nombre ; changement structurel conséquent -> deuxième nombre.
- Conséquence : restructuration documentaire 0.13.2 -> 0.14.0.
