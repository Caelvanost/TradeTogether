# TradeTogether 0.14.0-strpm-inventory

TradeTogether est un plugin SKSE permettant à deux joueurs de Skyrim Together Reborn d'échanger des objets et de l'or à travers une interface d'offre, de validation et de double confirmation.

La branche de développement actuelle utilise exclusivement STR Plugin Messaging API (STRPM) pour la messagerie et le Proxy Resolver, puis le STRPM Inventory Bridge v2 pour le transfert canonique des instances d'inventaire.

> État : développement expérimental. Les objets standards et améliorés ont été validés en jeu sur deux clients. Le dernier problème actif concerne le transfert d'un objet renommé : avec STRPM 0.11.5, l'objet était transféré mais perdait la majuscule initiale et le transfert se terminait par un transport error. STRPM 0.11.6 contient un correctif candidat qui n'était pas encore revalidé au moment de la restructuration. Voir docs/STATUS.md et docs/KNOWN_ISSUES.md.

## Fonctionnalités

- demande de commerce ciblant uniquement un proxy joueur STR connecté ;
- Accept / Decline, composition des offres, Ready / Modify et confirmation finale des deux joueurs ;
- échange d'objets, d'or, échange mixte et cadeau unidirectionnel ;
- protocole d'offre TTNET|v2| avec description exacte de l'instance sélectionnée ;
- transfert final par STRPM Inventory Bridge ;
- support des métadonnées prévues par le bridge : tempering/health, charge, enchantement, poison, âme, nom personnalisé, ownership/rank et CannotWear ;
- rejet des objets de quête et des instances ambiguës/non représentables exactement ;
- six raccourcis configurables ;
- SkyUI MCM facultatif pour le remapping ;
- compatibilité historique validée avec Skyrim Souls RE et MessageBoxMenu non pausé ;
- interface visible par le joueur en anglais.

## Environnement de référence

Derniers tests documentés :
- Skyrim SE 1.6.1170 ;
- SKSE 2.2.8 ;
- Skyrim Together Reborn 1.8.4 ;
- STRPM 0.11.6, branche inventory-service, pour le prochain test ;
- CommonLibSSE-NG 3.5.2 observé lors du build du 1er novembre 2026 ;
- Visual Studio 2026 / MSVC 14.51 observé.

SkyUI est requis pour le MCM, pas pour la logique C++ principale. Les autres runtimes ne doivent pas être annoncés comme validés sans test explicite.

## Installation

Chaque joueur doit disposer de la même version de TradeTogether et d'une version compatible de STRPM.

Package attendu :

~~~text
Data/
├── SKSE/Plugins/TradeTogether.dll
├── SKSE/Plugins/TradeTogether.ini
├── Scripts/TradeTogetherMCM.pex
├── Scripts/TradeTogetherNative.pex
└── TradeTogetherMCM.esp
~~~

TradeTogether n'ouvre aucun socket UDP propre et ne demande aucun port spécifique à ouvrir.

## Utilisation

1. Connecter les deux joueurs au même serveur Skyrim Together Reborn.
2. Viser le personnage de l'autre joueur.
3. Appuyer sur Trade / Validate, par défaut T.
4. L'autre joueur accepte ou refuse.
5. Les deux joueurs composent leur offre dans leur inventaire.
6. Ajouter ou retirer les objets avec les touches configurées.
7. Ajouter ou retirer l'or ; Shift multiplie le pas par 10 et Ctrl par 100.
8. Valider l'offre.
9. Les deux joueurs passent Ready puis Confirm.
10. STRPM exécute les transferts.

États attendus :

~~~text
Prepared -> RemovingLocal -> Committing -> ApplyingRemote -> Complete
~~~

Failed ou RolledBack sont des états terminaux d'erreur.

## Configuration

Fichier : Data\SKSE\Plugins\TradeTogether.ini

~~~ini
[Controls]
TradeKey=20
AddItemKey=210
RemoveItemKey=211
GoldAddKey=78
GoldRemoveKey=74
CancelKey=15
~~~

~~~text
Trade / Validate     T
Add selected item    Insert
Remove selected item Delete
Add gold             Numpad +
Remove gold          Numpad -
Cancel trade         Tab
~~~

Le MCM permet de modifier les six touches à chaud. Le fallback Win32 Numpad +/- reste utilisé uniquement pour les valeurs numpad par défaut.

Voir docs/MCM_SETUP.md.

## Compilation

Prérequis : CMake 3.24+, Visual Studio/MSVC, vcpkg et CommonLibSSE-NG.

~~~powershell
.\build_release.bat
~~~

Le script synchronise la baseline vcpkg, configure CMake, compile en Release, copie la DLL, vérifie son marqueur de version puis crée l'archive.

Archive attendue :

~~~text
dist/TradeTogether-0.14.0.zip
~~~

MCM :

~~~bat
set "SKYUI_SOURCE=C:\path\to\SkyUI\scripts\source"
.\build_mcm.bat
~~~

## Architecture résumée

~~~mermaid
flowchart LR
    Input[Input / MCM] --> Trade[Trade state machine]
    Trade --> Offer[TTNET v2 offer protocol]
    Offer --> Transport[StrMessagingTransport]
    Transport --> STRPM[STR Plugin Messaging API]
    STRPM --> Peer[Remote TradeTogether]
    Trade --> Auto[AutoTransfer]
    Auto --> Snapshot[STRPM inventory snapshot]
    Snapshot --> Match[InstanceData exact matching]
    Match --> Bridge[STRPM Inventory Bridge]
    Bridge --> RemoteInventory[Remote owner inventory]
~~~

Voir docs/ARCHITECTURE.md.

## Journalisation

TradeTogether :
Documents\My Games\Skyrim Special Edition\SKSE\TradeTogether.log

Inventory Bridge :
Data\SKSE\Plugins\STRPluginMessagingBridge.log

Lors d'un bug, distinguer la validation d'offre, le démarrage de transfer et l'application distante à partir des états journalisés.

## Documentation

- docs/INDEX.md : navigation ;
- docs/STATUS.md : état actuel ;
- docs/HANDOVER.md : reprise immédiate ;
- docs/MEMORY.md : mémoire persistante ;
- docs/ARCHITECTURE.md : architecture ;
- docs/DECISIONS.md : décisions ;
- docs/ROADMAP.md : feuille de route ;
- docs/KNOWN_ISSUES.md : problèmes connus ;
- docs/REQUIREMENTS.md : exigences ;
- docs/CONVENTIONS.md : conventions ;
- docs/DEVELOPMENT.md : environnement et procédures ;
- docs/TESTING.md : stratégie et matrice de tests ;
- CHANGELOG.md : historique fiable reconstitué.

Pour toute intervention automatisée, commencer par AGENTS.md.
