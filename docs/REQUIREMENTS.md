# Exigences

Les exigences décrivent le comportement attendu. Consulter STATUS.md pour savoir ce qui est réellement validé.

## Fonctionnel

- TT-F-001 : lancer une demande uniquement vers un joueur connecté résolu par Proxy Resolver ; refuser un NPC normal.
- TT-F-002 : le receveur peut Accept ou Decline avant création de la session.
- TT-F-003 : chaque joueur compose sa propre offre ; objets seuls, or seul, mixte et cadeau unidirectionnel sont permis.
- TT-F-004 : aucun transfert avant Ready puis Confirm des deux joueurs sur les mêmes révisions ; toute modification invalide les confirmations.
- TT-F-005 : une instance altérée conserve les métadonnées supportées : tempering/health, charge, enchantement, max charge, removeOnUnequip, poison/count, soul, custom name, ownership/rank, CannotWear. Une ambiguïté doit être rejetée.
- TT-F-006 : quest items et formes non portables doivent être refusés ; worn/worn-left restent soumis aux restrictions du bridge.
- TT-F-007 : l'or utilise FormID 0000000F et l'offre ne dépasse pas le disponible.
- TT-F-008 : six actions remappables et persistées : Trade, AddItem, RemoveItem, GoldAdd, GoldRemove, Cancel.
- TT-F-009 : toutes les chaînes visibles au joueur sont en anglais.
- TT-F-010 : expiration des demandes/sessions et reset sur nouveau jeu/préchargement.

## Réseau et architecture

- TT-T-001 : branche moderne STRPM uniquement ; aucun socket UDP TradeTogether.
- TT-T-002 : messages Reliable + Ordered.
- TT-T-003 : callback STRPM limité à la copie ; parsing/gameplay différé.
- TT-T-004 : opérations inventaire Skyrim, notamment getLocalInventory, sur game thread.
- TT-T-005 : transfert final via STRPM InventoryInterface dans la lignée 0.13+.
- TT-T-006 : runtime de référence Skyrim 1.6.1170 + SKSE 2.2.8 + STR 1.8.4 ; autres combinaisons non validées sans test.
- TT-T-007 : respecter kMaxPayloadBytes, limite 24 lignes et bornes d'Offer.cpp.

## UI

- TT-U-001 : ne pas forcer la pause de MessageBoxMenu ; suspendre les hotkeys pendant son ouverture.
- TT-U-002 : MCM sans dépendance MCM Helper ; SkyUI pour l'interface.
- TT-U-003 : Numpad +/- par défaut restent utilisables via fallback Win32.

## Qualité

- TT-Q-001 : fail closed ; aucune perte silencieuse de métadonnées.
- TT-Q-002 : logs suffisants pour distinguer offre, début transfer, RemovingLocal, Committing, ApplyingRemote et états terminaux.
- TT-Q-003 : documentation mise à jour selon AGENTS.md.
- TT-Q-004 : aucun secret ou fichier d'authentification versionné.

## Critères d'acceptation d'une release Inventory Bridge

Build propre, chargement P1/P2, matrice TESTING.md passée, aucun P0 ouvert, documentation de passation mise à jour et archive vérifiée.
