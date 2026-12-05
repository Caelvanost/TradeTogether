# AGENTS.md — TradeTogether

Ce fichier est le point d'entrée obligatoire de tout agent ou développeur intervenant sur TradeTogether. Les détails sont externalisés dans docs/.

## Projet

TradeTogether est un plugin SKSE de commerce joueur-à-joueur pour Skyrim Together Reborn. Le transport applicatif passe exclusivement par STR Plugin Messaging API (STRPM). La branche de développement actuelle ajoute le STRPM Inventory Bridge pour transférer les instances d'inventaire sans reconstruire manuellement les ExtraDataList dans TradeTogether.

Consulter en priorité :
- docs/STATUS.md pour l'état réel du travail ;
- docs/HANDOVER.md pour la reprise immédiate ;
- docs/INDEX.md pour la navigation ;
- docs/MEMORY.md pour les connaissances historiques non déductibles du code.

## Règles permanentes

1. Préserver les fonctionnalités existantes et limiter les changements au besoin demandé.
2. Ne jamais réintroduire un transport UDP propre à TradeTogether sans décision explicite documentée.
3. Ne pas réutiliser l'inventaire du proxy STR comme destination de transfert : cette approche a été abandonnée avec STR 1.8.4.
4. Les chaînes visibles par le joueur sont en anglais. La documentation du dépôt est en français, sauf identifiants techniques, code et documents historiques conservés.
5. Pour une instance d'objet ambiguë ou non représentable exactement, échouer explicitement plutôt que dégrader silencieusement les métadonnées.
6. Ne jamais présenter comme validé un scénario qui n'a pas été exécuté.
7. Ne jamais réécrire l'historique Git, ne jamais force-push et ne jamais écraser des modifications locales non examinées.
8. Ne jamais versionner de secrets, jetons, mots de passe, données d'authentification ChatGPT/Codex ou contenus locaux de .codex.
9. Publier les changements sur le dépôt GitHub correspondant, conformément à la consigne permanente du projet.
10. Versionnement : augmenter le dernier nombre pour un correctif ou une fonctionnalité mineure ; augmenter le deuxième nombre pour un changement structurel conséquent.

## Début de session obligatoire

Avant toute modification :
1. Lire AGENTS.md.
2. Lire docs/STATUS.md.
3. Lire docs/HANDOVER.md.
4. Consulter docs/INDEX.md.
5. Lire les sections pertinentes de la documentation.
6. Exécuter localement git status --short --branch.
7. Identifier et préserver les modifications non commitées.
8. Vérifier la branche et le HEAD avec git branch --show-current et git rev-parse HEAD.
9. Examiner docs/DECISIONS.md et docs/KNOWN_ISSUES.md avant de modifier une zone concernée.

L'état Git local ne peut pas être déduit du dépôt distant : il doit être vérifié sur la machine de travail.

## Pendant le développement

- Respecter les décisions déjà validées.
- Préserver les fonctionnalités existantes.
- Éviter les modifications sans rapport avec la demande.
- Documenter les nouvelles décisions importantes.
- Consigner les erreurs significatives et leurs solutions.
- Identifier les risques de régression.
- Mettre à jour la documentation concernée lorsque le comportement évolue.
- Ne pas répéter une approche précédemment rejetée sans justification.
- Toute mutation Skyrim/UI doit respecter le game thread.
- Synchroniser le header STRPM embarqué si l'ABI publique utilisée par TradeTogether change.

## Compilation

Plugin C++ :

~~~powershell
.\build_release.bat
~~~

MCM Papyrus :

~~~bat
set "SKYUI_SOURCE=C:\path\to\SkyUI\scripts\source"
.\build_mcm.bat
~~~

Voir docs/DEVELOPMENT.md et docs/MCM_SETUP.md.

## Validation minimale

Avant publication : chargement SKSE, STRPM/Proxy Resolver, échange objet standard dans les deux sens, or, cadeau unidirectionnel, objet amélioré, objet renommé, double confirmation/annulation, MCM/remapping et Skyrim Souls RE si concerné. Voir docs/TESTING.md.

## Opérations interdites ou nécessitant une justification explicite

- Déplacer ou renommer les sources de src/ ou Source/Scripts/ sans besoin technique.
- Modifier le protocole TTNET sans versionnement et décision documentée.
- Modifier l'ABI vendue de STRPM sans synchroniser les deux dépôts.
- Supprimer UdpTransport.*, InstanceData::Rebuild ou Localization.* uniquement parce qu'ils paraissent hérités.
- Changer le modèle transactionnel de l'Inventory Bridge sans plan de migration.
- Fusionner la branche expérimentale vers main tant que les critères de docs/TESTING.md ne sont pas satisfaits.
- Réécrire l'historique, force-push ou publier des secrets.

## Fin de session obligatoire

Avant de considérer une tâche comme terminée :
1. Vérifier les modifications effectuées.
2. Exécuter les tests pertinents lorsque possible.
3. Mettre à jour docs/STATUS.md.
4. Mettre à jour docs/HANDOVER.md.
5. Mettre à jour docs/MEMORY.md si de nouvelles connaissances durables ont été acquises.
6. Mettre à jour docs/DECISIONS.md si une décision importante a été prise.
7. Mettre à jour docs/KNOWN_ISSUES.md si un problème a été identifié ou résolu.
8. Mettre à jour docs/ROADMAP.md si les priorités évoluent.
9. Mettre à jour les spécifications et la documentation technique concernées.
10. Mettre à jour CHANGELOG.md lorsque pertinent.
11. Fournir un bilan des modifications et des vérifications effectuées.

La mise à jour documentaire fait partie intégrante du développement.
