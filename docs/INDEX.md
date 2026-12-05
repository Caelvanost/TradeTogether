# Index de la documentation

La documentation est organisée pour qu'un nouvel agent puisse reprendre le projet sans historique de conversation.

| Fichier | Rôle | À consulter quand |
|---|---|---|
| [AGENTS.md](../AGENTS.md) | Règles opérationnelles obligatoires | Au début de chaque session |
| [README.md](../README.md) | Présentation, installation, utilisation, build | Pour comprendre ou utiliser le mod |
| [STATUS.md](STATUS.md) | État exact, branche, tests, blocages | Immédiatement après AGENTS.md |
| [HANDOVER.md](HANDOVER.md) | Passation compacte sans mémoire préalable | Nouvelle machine ou nouvel agent |
| [MEMORY.md](MEMORY.md) | Connaissances historiques et implicites | Quand le code seul n'explique pas un choix |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Architecture, flux, structures, threading | Avant une modification technique |
| [DECISIONS.md](DECISIONS.md) | Décisions et alternatives rejetées | Avant de remettre en cause l'architecture |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Comportement attendu et critères | Pour savoir ce que le logiciel doit faire |
| [ROADMAP.md](ROADMAP.md) | Priorités et travaux futurs | Pour choisir la prochaine tâche |
| [KNOWN_ISSUES.md](KNOWN_ISSUES.md) | Bugs actifs et résolus utiles | Diagnostic et planification |
| [CONVENTIONS.md](CONVENTIONS.md) | Style, Git, versioning, logs, UI | Avant de coder ou committer |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Environnement et procédures | Nouvelle machine |
| [TESTING.md](TESTING.md) | Matrice et résultats connus | Avant/après un changement |
| [MCM_SETUP.md](MCM_SETUP.md) | Guide historique du MCM SkyUI | Rebuild du MCM |
| [CHANGELOG.md](../CHANGELOG.md) | Jalons de versions fiables | Comprendre l'évolution |

## Source de vérité

- Le code source décrit le comportement actuellement implémenté.
- REQUIREMENTS.md décrit le comportement attendu.
- STATUS.md décrit ce qui est effectivement opérationnel ou non.
- MEMORY.md conserve les connaissances non évidentes dans le code.
- En cas de divergence, ne pas choisir silencieusement : enregistrer la contradiction dans STATUS.md ou KNOWN_ISSUES.md.

Éviter la duplication : placer le détail dans le document spécialisé et utiliser des liens relatifs.
