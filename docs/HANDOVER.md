# Passation — reprise immédiate

Mise à jour : 2026-12-06.

## En une minute

TradeTogether est développé sur inventory-bridge-v013, dérivée de instance-transfer 0.12.5. La branche remplace le transfert manuel des ExtraData par STRPM Inventory Bridge.

Version après restructuration : 0.14.0-strpm-inventory.
Environnement : Skyrim 1.6.1170, SKSE 2.2.8, STR 1.8.4.

Le problème prioritaire est customName. Avec STRPM 0.11.5, Test - Okay est transféré mais perd sa majuscule initiale et finit par transport error. STRPM 0.11.6 contient un correctif candidat fondé sur ExtraDataList::GetDisplayName(object), non encore testé P1/P2 dans les informations disponibles.

## À lire ensuite

1. STATUS.md
2. KNOWN_ISSUES.md, TT-KI-001
3. ARCHITECTURE.md, transfert final
4. MEMORY.md, Inventory Bridge et objets renommés
5. TESTING.md, scénario P0
6. DECISIONS.md, ADR-006 à ADR-008

## Branches

- main : v0.11.0, HEAD audité 17199e4...
- instance-transfer : v0.12.5, HEAD 52b0ae7...
- inventory-bridge-v013 : travail actuel, PR #5 draft vers instance-transfer.

Ne pas repartir d'une ancienne branche inventory-bridge créée depuis main.

## Architecture courte

Trade.cpp gère UX/révisions. StrMessagingTransport transporte TTNET|v2| par STRPM. InstanceData décrit la pile choisie. AutoTransfer associe cette empreinte au snapshot STRPM puis appelle InventoryInterface::transfer. STRPM réalise la transaction et la reconstruction distante.

TradeTogether ne doit pas recommencer à reconstruire les ExtraData reçues dans le chemin principal.

## Prochaine action

STRPluginMessagingAPI :
1. checkout inventory-service ;
2. vérifier 0.11.6 ;
3. compiler le FOMOD ;
4. installer la même 0.11.6 sur P1/P2.

TradeTogether :
1. git switch inventory-bridge-v013 ;
2. git pull ;
3. git status --short --branch ;
4. compiler .\build_release.bat ;
5. installer la même 0.14.0 sur P1/P2.

Tester Test - Okay dans les deux sens et collecter P1/P2 TradeTogether.log et STRPluginMessagingBridge.log.

## Si renamed persiste

Localiser l'étape :
- pas de Prepared : matching TradeTogether ;
- RemovingLocal échoue : source bridge ;
- sender Committing + receiver ApplyingRemote sans Complete : reconstruction/vérification receiver.

Comparer customName sur wire, nom appliqué, nom relu après ajout, customNameLength et GetDisplayName(object). Ne pas relâcher EntriesEquivalentIgnoringCount pour masquer la divergence.

## État Git local

Inconnu depuis cette session distante. GitHub ne permet pas de savoir si C:\Users\chaos\Documents\Mods\TradeTogether contient des modifications non commitées. Vérifier avant toute opération.

## Fin de prochaine session

Mettre à jour STATUS, HANDOVER, KNOWN_ISSUES et MEMORY avec le résultat 0.11.6, même en cas d'échec.
