# Architecture technique

## Vue d'ensemble

TradeTogether sépare quatre responsabilités : interaction joueur et état de session, protocole d'offre, transport STRPM/résolution des joueurs, et transfert canonique d'inventaire par STRPM Inventory Bridge.

~~~mermaid
flowchart TD
    SKSE[SKSE DataLoaded] --> Input[InputEventSink]
    SKSE --> MCM[MCMBridge / Papyrus]
    SKSE --> Trade[Trade state machine]
    Input --> Trade
    MCM --> Config[Config / TradeTogether.ini]
    Config --> Input
    Trade --> Offer[Offer + Protocol TTNET v2]
    Offer --> Transport[StrMessagingTransport]
    Transport --> STRPM[STR Plugin Messaging API]
    STRPM --> Remote[Remote TradeTogether]
    Trade --> Auto[AutoTransfer]
    Auto --> Fingerprint[InstanceData Snapshot]
    Auto --> Inventory[STRPM InventoryInterface]
    Inventory --> Bridge[STRPM Inventory Bridge]
    Bridge --> RemoteInv[Remote owner inventory]
~~~

## Organisation du code

- src/ : plugin C++ SKSE.
- Source/Scripts/ : sources Papyrus du MCM.
- package/Data/ : staging de distribution.
- tools/ : scripts de build et packaging.
- docs/ : documentation durable.
- CMakeLists.txt : build C++.
- vcpkg.json : dépendance CommonLibSSE-NG.

## Cycle de vie

src/main.cpp :
- SKSEPluginLoad initialise SKSE et spdlog ;
- enregistre MCMBridge::Register ;
- enregistre OnSKSEMessage ;
- à kDataLoaded, enregistre InputEventSink et appelle Trade::Initialize ;
- à kPreLoadGame et kNewGame, appelle Trade::Reset.

Trade::Shutdown existe et arrête le transport, mais son invocation explicite n'est pas visible dans main.cpp audité : vérifier avant toute modification du lifecycle.

## État de commerce

src/Trade.cpp contient PendingTrade, TradeSession et TradeState.

~~~mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Pending: REQUEST envoyé
    Pending --> Idle: Decline / timeout
    Pending --> Editing: RESPONSE accepted
    Idle --> Editing: REQUEST reçu + Accept
    Editing --> Reviewing: Trade/Validate
    Reviewing --> Editing: Modify
    Reviewing --> Ready: Ready
    Ready --> Editing: offre modifiée
    Ready --> FinalConfirm: les deux Ready
    FinalConfirm --> Editing: Modify
    FinalConfirm --> TransferStart: les deux Confirm
    TransferStart --> [*]: session locale réinitialisée
~~~

TransferStart ne signifie pas que tous les transferts asynchrones sont Complete.

## Protocole d'offre

Canal STRPM : tradetogether.offer.v1.
Préfixe : TTNET|v2|.

Types gérés dans Trade::HandleNetworkPacket :
- REQUEST ;
- RESPONSE avec accepted=0/1 ;
- STATE avec seq, ready, gold, items ;
- CONFIRM avec mine/theirs ;
- CANCEL.

Protocol::HexEncode/HexDecode protège les champs ; Protocol::EqualsInsensitive compare les noms joueur sans casse.

## Offre et instanceData

src/Offer.* et src/InstanceData.*.

OfferLine contient FormID local, nom visible, quantité, disponible et instanceData.

Snapshot conserve health, charge, customName, ownership/rank, CannotWear, enchantement, effets dynamiques, poison/count et soulLevel.

InstanceData::Rebuild appartient au modèle v0.12.5. Le chemin AutoTransfer actuel utilise Snapshot comme empreinte de sélection et délègue la création distante à STRPM.

## Transport STRPM

src/StrMessagingTransport.* :
- charge Interface, DiagnosticsInterface et ProxyResolverInterface ;
- enregistre tradetogether.offer.v1 ;
- maintient ConnectionID local et mappings proxy ;
- envoie en Reliable + Ordered ;
- copie les messages entrants dans une queue bornée.

Un std::jthread DispatchLoop traite la queue hors callback. Trade::Initialize marshalise ensuite HandleNetworkPacket vers SKSE::GetTaskInterface, afin que le gameplay et l'inventaire soient traités sur le game thread.

src/UdpTransport.h n'est qu'un alias vers StrMessagingTransport ; src/UdpTransport.cpp est volontairement vide.

## Résolution des joueurs

StrMessagingTransport maintient les mappings FormID proxy -> ConnectionID et nom -> ConnectionID. ResolveConnectionIDForPlayerName consulte le cache puis les Actor proxies, compare les noms sans casse et refuse une cible non mappée.

## Transfert final

src/AutoTransfer.cpp.

ValidateLocalOffer :
1. charge InventoryInterface ;
2. prend un snapshot two-call getLocalInventory ;
3. décode chaque instanceData ;
4. associe la pile à un InventoryItem canonique ;
5. réserve les quantités ;
6. prépare aussi l'or 0000000F.

MatchesPortableEntry compare flags interdits, health, charge, soul, poison/count, enchant charge, removeOnUnequip, effets dynamiques, customName, ownership/rank et CannotWear.

Limite : certaines identités canoniques ne sont pas comparées exactement, notamment enchantement statique, poison et owner. Si plusieurs candidats correspondent, le transfert est refusé comme ambigu.

ExecuteLocalExchange résout le ConnectionID et appelle InventoryInterface::transfer pour chaque ligne. Les callbacks journalisent Prepared, RemovingLocal, Committing, ApplyingRemote, Complete, Failed et RolledBack.

La transaction PREPARE/READY/COMMIT/APPLIED est implémentée dans STRPM, pas dans TradeTogether.

## Entrées et MCM

src/Input.cpp charge les scan codes atomiquement, utilise ButtonEvent pour les touches normales, conserve GetAsyncKeyState pour Numpad + / - par défaut et suspend toutes les actions si MessageBoxMenu est ouvert.

src/MCMBridge.cpp et Source/Scripts exposent GetKey, GetDefaultKey, SetKey et ResetKeys.

## Configuration et persistance

TradeTogether.ini contient Network, Trade et Controls. Le nom Network est historique ; il n'implique pas un socket UDP dans la branche actuelle.

TradeTogether ne possède pas de base de données : configuration persistée dans l'INI, état de commerce et mappings en mémoire.

## Dépendances

SKSE, CommonLibSSE-NG, STR Plugin Messaging API, STRPluginMessagingBridge.dll pour InventoryInterface, Skyrim Together Reborn et SkyUI pour le MCM.

Le header STRPM public est embarqué dans src/STRPluginMessagingAPI/STRPluginMessagingAPI.h.

## Points d'extension

- suivi de fin asynchrone dans TradeSession ;
- batch/transaction globale ;
- matching canonique plus précis ;
- nettoyage futur des noms hérités UdpTransport/Network après non-régression.
