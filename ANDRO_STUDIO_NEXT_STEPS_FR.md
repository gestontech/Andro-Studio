# ANDRO STUDIO — préparation du développement

## État de cette version
- Nom affiché de l'application : **Andro Studio** (`core/app/src/main/res/values/strings.xml`).
- Nom du projet Gradle : **Andro Studio** (`settings.gradle.kts`).
- Logo et identifiants techniques d'origine conservés volontairement.
- Base de code AndroidIDE conservée sous licence GPL-3.0.

## Environnement de compilation
Le projet utilise Gradle Wrapper 8.8 et Android Gradle Plugin configuré dans les fichiers de build. Le projet d'origine a été conçu autour de JDK 17 ; utiliser JDK 17 pour éviter les incompatibilités. Le SDK Android doit être installé et configuré (`ANDROID_HOME` ou `local.properties`).

## Compilation de débogage
Depuis la racine du dépôt, dans un terminal disposant de JDK 17 et du SDK Android :

```bash
./gradlew :core:app:assembleDebug
```

L'APK de débogage, si la compilation réussit, sera produit dans :

```text
core/app/build/outputs/apk/debug/
```

Pour vérifier les tâches disponibles :

```bash
./gradlew tasks
```

## Développement prévu
1. Faire une compilation de référence et corriger les erreurs bloquantes.
2. Tester installation, ouverture, création/ouverture de projet, éditeur et terminal sur un appareil Android API 26+.
3. Améliorer l'éditeur par petites modifications vérifiables : ergonomie mobile, onglets, recherche/remplacement, thèmes et raccourcis.
4. Ajouter les fonctions une par une, avec tests et notes de version.

## Important
Cette archive est une préparation du code source, pas un APK. Aucune compilation ni aucun test sur appareil n'est déclaré comme réussi. Les composants et contributions provenant du projet AndroidIDE restent soumis à leurs licences ; respecter la GPL-3.0 et conserver les avis de copyright et le code source correspondant lors de la redistribution.
