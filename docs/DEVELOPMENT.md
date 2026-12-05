# Guide de développement

## Plateforme de référence

Windows, Skyrim 1.6.1170, SKSE 2.2.8, STR 1.8.4. Environnement observé : Visual Studio 2026, MSVC 14.51, CMake et vcpkg.

## Clonage et branche

~~~powershell
git clone https://github.com/Caelvanost/TradeTogether.git
cd TradeTogether
git fetch --all --prune
git switch inventory-bridge-v013
git status --short --branch
~~~

Suivre AGENTS.md avant toute modification.

## Dépendances C++

vcpkg.json déclare commonlibsse-ng et une builtin-baseline ; vcpkg-configuration.json ajoute le registre colorglass.

Build observé le 1er novembre 2026 : commonlibsse-ng 3.5.2, fmt 12.2.0, spdlog 1.17.0, rapidcsv 8.99 et xbyak 7.28.

## STRPM

Repo compagnon : https://github.com/Caelvanost/STRPluginMessagingAPI
Branche : inventory-service.
Version candidate actuelle : 0.11.6.

Le header public est copié dans src/STRPluginMessagingAPI/STRPluginMessagingAPI.h.

Si l'ABI change : mettre à jour STRPM, synchroniser le header, incrémenter TradeTogether, compiler les deux, installer la même combinaison P1/P2 et rejouer les tests.

## Build C++

~~~powershell
.\build_release.bat
~~~

Le script synchronise la baseline vcpkg, configure CMake, compile Release proprement, copie la DLL, vérifie le marqueur puis crée l'archive.

Build manuel :

~~~powershell
cmake -S . -B out/build-release -A x64 -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT\scripts\buildsystems\vcpkg.cmake"
cmake --build out/build-release --config Release --target TradeTogether --clean-first
~~~

## MCM

Prérequis : Papyrus Compiler, flags TESV, sources vanilla et SKI_ConfigBase.psc.

~~~bat
set "SKYRIM_SE_ROOT=C:\path\to\Skyrim Special Edition"
set "SKYUI_SOURCE=C:\path\to\SkyUI\scripts\source"
build_mcm.bat
~~~

Voir MCM_SETUP.md.

## Déploiement et logs

Installer la même build TradeTogether et STRPM sur P1/P2. Lancer via SKSE, connecter les joueurs puis lire :

TradeTogether :
Documents\My Games\Skyrim Special Edition\SKSE\TradeTogether.log

Inventory Bridge :
Data\SKSE\Plugins\STRPluginMessagingBridge.log

Ordre de diagnostic :
1. startup version/ready ;
2. proxy mapping ;
3. REQUEST/RESPONSE/STATE/CONFIRM ;
4. AutoTransfer start ;
5. phases Inventory Bridge ;
6. bridge log du côté où la progression s'arrête.

Pas de Prepared : validation/matching TradeTogether. RemovingLocal échoue : source bridge. Sender Committing + receiver ApplyingRemote sans Complete : reconstruction/vérification receveur.

## Packaging

Archive publique attendue : dist/TradeTogether-<version>.zip. La version interne peut contenir -strpm-inventory ; le packageur doit retirer ce suffixe pour le nom public.

## Sécurité

Ne jamais committer .codex/, .chatgpt/, .env, tokens, credentials ou logs sensibles. .gitignore est un filet de sécurité, pas un substitut à la revue du diff.
