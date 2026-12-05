# Stratégie de test

TradeTogether est un plugin d'intégration Skyrim/STR ; la validation principale est manuelle sur deux clients. Aucun framework de tests unitaires automatisés n'a été trouvé dans le dépôt audité.

Ne jamais écrire PASS sans exécution réelle.

## Build

C++ : .\build_release.bat
MCM : définir SKYUI_SOURCE puis .\build_mcm.bat.

Attendu : DLL fraîche, vérification de marqueur OK, archive créée ; pour le MCM, deux PEX fraîchement générés.

## Smoke startup

Sur les deux clients : pas d'erreur SKSE, bon marqueur, bridge Papyrus, controls loaded, STRPM transport started, backend STRBridge actif, dispatcher démarré, network=ready et mapping proxy distant.

## Matrice

| ID | Scénario | État connu |
|---|---|---|
| T-01 | P1 demande à P2 | PASS historique |
| T-02 | Decline | PASS historique |
| T-03 | NPC ciblé | architecture correcte, à rejouer |
| T-04 | objet standard P1->P2 | PASS 2026-11-01 |
| T-05 | objet standard P2->P1 | PASS 2026-11-01 |
| T-06 | or | PASS 2026-11-01 |
| T-07 | plusieurs lignes | PASS nominal 2026-11-01 |
| T-08 | cadeau unidirectionnel | PASS historique |
| T-09 | tempered/improved | PASS après fix STRPM |
| T-10 | renamed | FAIL 0.11.5 ; 0.11.6 à tester |
| T-11 | static enchant + charge | à revalider |
| T-12 | dynamic/player enchant | à revalider |
| T-13 | poison/count | à revalider |
| T-14 | soul gem | à revalider |
| T-15 | ownership/rank | à revalider |
| T-16 | CannotWear | à revalider |
| T-17 | quest item rejeté | à rejouer |
| T-18 | modifier après Ready | PASS historique, à rejouer |
| T-19 | Cancel | PASS historique |
| T-20 | request timeout | à rejouer |
| T-21 | session timeout | à rejouer |
| T-22 | MCM remap | PASS historique |
| T-23 | Reset MCM | PASS historique |
| T-24 | Numpad +/- | PASS historique |
| T-25 | Skyrim Souls RE unpaused | PASS v0.10.0 |
| T-26 | save/load ou new game | à rejouer |
| T-27 | reconnect | à rejouer |
| T-28 | Failed terminal | observé sur renamed |

## Scénario P0 : renamed 0.11.6

1. Renommer une Iron Sword en Test - Okay.
2. Vérifier le nom exact source.
3. P1 -> P2.
4. Ajouter uniquement cette instance.
5. Ready et Confirm des deux côtés.
6. Sender : Prepared -> RemovingLocal -> Committing -> Complete.
7. Receiver : ApplyingRemote -> Complete.
8. Inventaire receveur : Test - Okay, casse identique.
9. Aucun transport error.
10. Refaire P2 -> P1.
11. Conserver les quatre logs TradeTogether/Bridge.

Critère PASS : toutes les conditions.

## Non-régression Inventory Bridge

Toujours rejouer T-04, T-06, T-07, T-09 et T-10 après un changement du bridge.

## Avant merge/publication

Build propre, P0 fermé, scénarios essentiels passés, aucun crash/duplication/perte, aucun Failed inattendu, package complet et docs à jour.

## Restructuration 0.14.0

Aucun build ni test Skyrim n'a été exécuté depuis cet environnement distant. Le bump 0.14.0 et les scripts doivent être compilés localement avant de considérer cette version build-validée.
