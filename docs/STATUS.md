# État actuel

Mise à jour : 2026-12-06.

## Version et branche

- Version de travail après restructuration : 0.14.0-strpm-inventory.
- Branche : inventory-bridge-v013.
- Base : instance-transfer 0.12.5, commit 52b0ae70721c4c8def1d14f0e7d9a9100911d58f.
- main audité : 17199e4d82e2889919e6d9555e14c2144fd343f8, v0.11.0.
- PR active : #5, draft, inventory-bridge-v013 -> instance-transfer.
- HEAD distant avant restructuration : 469642265f825254d0f2077172577bb8bd6c4a18.

L'état du working tree local du propriétaire n'est pas visible via GitHub. Toujours exécuter git status localement.

## Environnement de référence

- Skyrim 1.6.1170 ;
- SKSE 2.2.8 ;
- Skyrim Together Reborn 1.8.4 ;
- prochain test avec STRPM 0.11.6 inventory-service ;
- CommonLibSSE-NG 3.5.2 observé lors du build du 1er novembre 2026 ;
- Visual Studio 2026 / MSVC 14.51 observé.

## Fonctionnalités opérationnelles confirmées

- chargement plugin et bridge Papyrus ;
- transport STRPM et Proxy Resolver ;
- ciblage joueur connecté ;
- demande Accept/Decline ;
- composition et double confirmation ;
- objet standard ;
- or ;
- plusieurs objets ;
- cadeau unidirectionnel ;
- MCM/keybindings ;
- compatibilité historique Skyrim Souls RE ;
- objets améliorés/tempered après corrections STRPM.

## Implémenté mais à vérifier : objets renommés

Avec STRPM 0.11.5 :
- Test - Okay est accepté et retiré du sender ;
- l'objet apparaît chez le receiver ;
- la majuscule initiale est perdue ;
- receiver : ApplyingRemote sans Complete ;
- sender : Committing puis Failed / transport error.

STRPM 0.11.6 a reçu un correctif candidat utilisant ExtraDataList::GetDisplayName(object), mais aucun résultat P1/P2 post-0.11.6 n'est disponible ici.

Statut : bloquant pour merge.

## Dette technique

- TradeSession réinitialisée dès le démarrage des transferts, pas à Complete.
- Pas d'atomicité globale multi-lignes.
- Matching canonique incomplet pour certaines identités statiques/poison/owner.
- UdpTransport et Network sont des noms historiques.
- InstanceData::Rebuild est conservé alors que le chemin principal ne l'utilise plus.
- Localization.* doit être vérifié avant toute suppression.
- Header STRPM vendored susceptible de dériver si l'ABI change.

## Tests connus

Exécutés : build C++ 0.13.1 compilé ; 0.13.2 exécuté P1/P2 ; standard/or/multi-item réussis ; tempered réussi ; renamed 0.11.5 échec partiel.

Non exécutés dans cette restructuration : build/runtime 0.14.0, renamed 0.11.6, matrice complète de métadonnées avec la combinaison actuelle.

## Contradictions identifiées

- README demandait STRPM 0.11.4 alors que le travail avait avancé à 0.11.6.
- vcpkg.json portait encore version-string 0.5.0.
- make_vortex_archive.ps1 ne nettoyait que le suffixe final -strpm.
- verify_release_dll.ps1 ne faisait le contrôle anti-UDP que si la version finissait exactement par -strpm.
- README mélangeait des statuts 0.12.5, 0.13.0 et 0.13.2.

Ces incohérences sont traitées dans la restructuration 0.14.0.

## Prochaine action

Compiler/installer STRPM 0.11.6 sur P1/P2, compiler TradeTogether 0.14.0, puis tester Test - Okay dans les deux sens. Collecter TradeTogether.log et STRPluginMessagingBridge.log des deux clients.
