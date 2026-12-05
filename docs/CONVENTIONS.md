# Conventions de développement

## Langue

- Code, identifiants, logs et interface joueur : anglais.
- Documentation durable : français.
- API et messages de protocole restent dans leur forme technique originale.

## C++

Le code existant utilise C++23, namespace TradeTogether, PascalCase pour classes/fonctions publiques, paramètres préfixés a_, membres privés préfixés _, std::optional pour l'absence, STL/RAII et spdlog.

Respecter le style du fichier modifié ; ne pas reformater globalement.

## Organisation

src/ pour C++, Source/Scripts/ pour Papyrus, package/Data/ pour distribution, tools/ pour build, docs/ pour connaissance durable. Ne pas déplacer les sources sans bénéfice technique explicite.

## Erreurs et logs

- Valider les interfaces SKSE/STRPM.
- Erreurs joueur courtes et en anglais.
- spdlog debug/trace pour détail, info pour transitions normales, warning pour récupérable, error pour échec, critical pour chargement impossible.
- Pour les objets : fail closed.

## Threading

Callbacks STRPM : copie minimale. Dispatcher : parsing/transport. SKSE task/game thread : UI et état Skyrim. Callbacks Inventory Bridge : considérer multi-thread ; marshaliser toute mutation gameplay.

## Protocoles

Ne pas modifier TTNET|v2| implicitement. Toute rupture nécessite version de protocole et ADR. Préserver Reliable + Ordered et les limites de taille.

## UI

Ne pas casser Skyrim Souls RE ; ne pas déclencher une hotkey derrière MessageBoxMenu ; conserver le MCM simple et sans MCM Helper sauf décision contraire.

## Versionnement

Règle propriétaire :
- bugfix ou feature mineure : +1 dernier nombre ;
- changement structurel conséquent : +1 deuxième nombre, dernier remis à 0.

Aligner CMakeLists.txt, src/main.cpp, build_release.bat, make_vortex_archive.bat, scripts de packaging, vcpkg.json et documentation.

## Git

- pas de force-push ;
- pas de réécriture de branches partagées ;
- git status avant action ;
- préserver les modifications locales ;
- commits ciblés ;
- publier les changements sur le repo correspondant ;
- ne pas promouvoir une branche expérimentale avant tests.

## Documentation

À chaque changement, maintenir STATUS et HANDOVER ; compléter MEMORY pour une connaissance durable, DECISIONS pour un choix structurant, KNOWN_ISSUES pour un bug/résolution, ROADMAP pour les priorités et CHANGELOG pour les versions significatives.
