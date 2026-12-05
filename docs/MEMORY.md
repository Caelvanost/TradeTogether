# Mémoire persistante du projet

## But et sources

Ce document remplace autant que possible la dépendance à la mémoire de ChatGPT/Codex. Il conserve les connaissances accumulées qui ne sont pas directement déductibles du code actuel.

Sources exploitées lors de la reconstruction du 6 décembre 2026 :
- branche GitHub inventory-bridge-v013 ;
- historique Git et pull requests de Caelvanost/TradeTogether ;
- code, scripts de build, configuration et documentation suivis par Git ;
- historique de développement disponible dans les conversations du projet ;
- résultats de tests P1/P2 fournis par le propriétaire.

Limites : cette session n'a pas accès au disque local Windows du propriétaire ni à une mémoire locale Codex hors dépôt. Les modifications non commitées et un éventuel dossier .codex local ne peuvent pas être audités ici. Aucun dossier .codex n'est suivi dans l'arbre Git audité.

## Contexte

TradeTogether vise un commerce joueur-à-joueur naturel dans Skyrim Together Reborn : cibler l'autre joueur, composer chacun son offre depuis son propre inventaire, valider, confirmer des deux côtés, puis exécuter le transfert.

Le projet a évolué de transports réseau propres au mod vers une dépendance centralisée sur STRPM. L'objectif actuel est que TradeTogether orchestre l'UX et le protocole métier, tandis que STRPM gère la connexion STR, l'identité réseau, la résolution des proxies et le transfert canonique des inventaires.

## Environnement de référence

Derniers tests :
- Skyrim 1.6.1170 ;
- SKSE 2.2.8 ;
- Skyrim Together Reborn 1.8.4 ;
- deux clients P1/P2 ;
- STRPM développé en parallèle sur Caelvanost/STRPluginMessagingAPI, branche inventory-service.

La migration vers Skyrim 1.7.104 a été abandonnée et les deux postes ont été remis en 1.6.1170. Ne pas annoncer 1.7.104 comme runtime validé sans nouvelle campagne de tests.

## Préférences et exigences du propriétaire

- Publier les changements sur le dépôt correspondant.
- Correctif ou ajout mineur : augmenter le dernier nombre ; changement structurel conséquent : augmenter le deuxième.
- Le propriétaire compile localement puis fournit build output et logs P1/P2.
- Les notifications et MessageBox visibles dans le jeu doivent être en anglais.
- La documentation persistante du dépôt est en français.
- Préférer un échec explicite à une perte silencieuse de métadonnées.
- Préserver l'installation 1.6.1170 stable.
- Ne jamais force-push ni réécrire l'historique.
- Ne pas supprimer du code historique/compatibilité sans justification et tests.

## Évolution architecturale

### Anciennes variantes UDP

Les premières versions ont possédé un transport UDP/LAN/host-client. Cette architecture est abandonnée. Depuis la migration STRPM, src/UdpTransport.* n'implémente plus de socket : UdpTransport est un alias de compatibilité vers StrMessagingTransport.

### STRPM et Proxy Resolver

La branche strpm a remplacé le transport propre par STRPM. Le flux v0.10.0 a été validé à deux clients puis fusionné par la PR #2 le 21 août 2026.

Le Proxy Resolver relie un ConnectionID STR au FormID du proxy local. TradeTogether refuse une cible non mappée afin d'éviter les NPC ordinaires.

### Skyrim Souls RE

Une tentative de prompt non modal a été abandonnée. La solution validée est de conserver les MessageBox natives, ne pas forcer leurs flags de pause, et suspendre les raccourcis TradeTogether tant que MessageBoxMenu est ouvert.

### STR 1.8.4 et inventaire des proxies

Avec STR 1.8.4, les mutations d'inventaire vers le proxy local du joueur distant ne se propagent plus de façon assez fiable. La v0.11.1 a abandonné ce modèle : chaque client appliquait son propre débit et sa réception. Ne pas revenir au proxy-inventory transfer sans preuve nouvelle.

### Exactitude des instances

La v0.12.5, branche instance-transfer, a introduit TTNET|v2| et instanceData. InstanceData::Snapshot encode health/tempering, charge, customName, ownership/rank, CannotWear, enchantements, poison/count et soul level. Worn, hotkey et unique ID sont des métadonnées locales et ne sont pas copiées.

### Inventory Bridge

inventory-bridge-v013 est basée sur instance-transfer v0.12.5, commit 52b0ae70721c4c8def1d14f0e7d9a9100911d58f.

TradeTogether conserve InstanceData comme empreinte locale mais ne reconstruit plus l'objet reçu : AutoTransfer prend un snapshot canonique STRPM, associe l'empreinte à un InventoryItem puis appelle InventoryInterface::transfer. STRPM centralise la traduction GameId/load order et PREPARE/READY/COMMIT/APPLIED.

## Tests et enseignements récents

### Objets standards et or
Les logs du 1er novembre 2026 montrent des échanges standards réussis, avec or et plusieurs objets.

### Objets améliorés
Un premier échec provenait d'une vérification trop immédiate après RemoveItem côté STRPM. Skyrim pouvait ne pas refléter une mutation ExtraData-backed au même tick. La vérification a été différée au tick suivant ; les tests suivants ont validé les objets améliorés.

### Objets renommés
Historique :
1. bridge initial sans customName : TradeTogether rejetait ces objets ;
2. Inventory Interface v2 ajoute customName, ownership/rank et CannotWear ;
3. matching corrigé pour customNameLength ;
4. avec STRPM 0.11.5, Test - Okay est transféré mais perd sa majuscule initiale et le sender termine par transport error après Committing ; receiver reste à ApplyingRemote ;
5. STRPM 0.11.6 sérialise le nom rendu via ExtraDataList::GetDisplayName(object), tronqué à customNameLength. Ce correctif n'avait pas encore été retesté au moment de cette restructuration.

Ne pas considérer le problème comme résolu avant Complete des deux côtés et conservation exacte de la casse.

## Pièges techniques

- getLocalInventory touche Skyrim et doit être appelé sur le game thread.
- transfer est asynchrone ; TradeTogether réinitialise actuellement la session après démarrage, avant Complete.
- Un échange multi-lignes n'est pas une transaction globale atomique.
- Le matching des enchantements statiques, poisons et ownership n'utilise pas encore toujours une identité canonique exacte.
- UdpTransport est un nom historique trompeur mais volontairement conservé.
- InstanceData::Rebuild reste présent mais n'est plus le chemin de transfert 0.13+.
- Le header STRPM est vendored et doit rester compatible avec le runtime.

## Branches importantes

- main : baseline v0.11.0, HEAD 17199e4d82e2889919e6d9555e14c2144fd343f8 au moment de l'audit ;
- instance-transfer : v0.12.5, HEAD 52b0ae70721c4c8def1d14f0e7d9a9100911d58f ;
- inventory-bridge-v013 : branche de développement active ;
- mcm-keybindings, strpm, archive-name-cleanup : branches historiques fusionnées ;
- direct-inventory, fix-str184-local-transfer, udp : travaux historiques/expérimentaux.

Une ancienne branche inventory-bridge créée depuis une baseline trop ancienne ne doit pas servir de référence.

## Pull requests utiles

- PR #2 : STRPM v0.10.0, fusionnée ;
- PR #3 : MCM/keybindings v0.11.0, fusionnée ;
- PR #4 : nom public d'archive, fusionnée ;
- PR #5 : Inventory Bridge, draft, inventory-bridge-v013 vers instance-transfer.

## Informations indisponibles

- état non commité du poste local ;
- mémoire locale Codex non présente dans les sources accessibles ;
- résultat de test postérieur au dernier échange documenté ;
- garantie de compatibilité avec de futures versions STR/STRPM.

Compléter les inconnues par un test ou une source vérifiable, jamais par supposition.
