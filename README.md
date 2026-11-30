# PokéQuiz

Projet de cours (M2) en Kotlin Multiplatform. PokéQuiz est un quiz sur les Pokémon : le joueur doit retrouver le nom d'un Pokémon. Le score dépend de la réponse, de l'utilisation d'un indice et du temps de réponse.

Cibles : Android, iOS et Desktop (JVM).
Package : fr.m2.pokequiz.

## Accessibilité (Android)

Ce dépôt est la version du projet utilisée pour le lab sur l'accessibilité : tester l'application avec Accessibility Scanner et TalkBack, puis corriger les problèmes détectés (partie Android uniquement).

| Livrable | Lien |
| --- | --- |
| Rapport d'accessibilité (problèmes trouvés, corrections, résultats avant/après) | [RAPPORT_ACCESSIBILITE.md](./RAPPORT_ACCESSIBILITE.md) |
| Captures Accessibility Scanner (thèmes clair et sombre) | [captures/](./captures) |

Dépôt d'origine : [PierreEc/KMP_Lab](https://github.com/PierreEc/KMP_Lab)

## Structure du projet

* [/androidApp](./androidApp) contient l'application Android.
* [/desktopApp](./desktopApp) contient l'application Desktop (JVM).
* [/iosApp](./iosApp/iosApp) contient l'application iOS.
* [/shared](./shared/src) contient le code partagé entre les applications :
    - [commonMain](./shared/src/commonMain/kotlin) : code commun à toutes les cibles (domaine du quiz et UI).
    - [commonTest](./shared/src/commonTest/kotlin) : tests communs, exécutés sur chaque cible.
    - [androidMain](./shared/src/androidMain/kotlin), [jvmMain](./shared/src/jvmMain/kotlin) et [iosMain](./shared/src/iosMain/kotlin) : code propre à chaque plateforme (les actual de expect).
* [/captures](./captures) contient les captures d'écran du rapport d'accessibilité.

## Lancer les applications

Utilise les run configurations de l'IDE. Tu peux aussi utiliser ces commandes :

- Android : `./gradlew :androidApp:assembleDebug`
- Desktop : `./gradlew :desktopApp:run`
- iOS : ouvrir le dossier [/iosApp](./iosApp) dans Xcode et lancer depuis Xcode.

## Lancer les tests

- Android : `./gradlew :shared:testAndroidHostTest`
- Desktop : `./gradlew :shared:jvmTest`
- iOS : `./gradlew :shared:iosSimulatorArm64Test`
