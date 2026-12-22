# Application mobile PRELIA (iPhone et Android)

L'application mobile est construite avec Capacitor à partir du site (dossier parent).
Elle charge chaque jour les taux, l'équipe et les actualités depuis
`https://simoesmicael.github.io/prelia-simulateurs/`, et utilise la copie embarquée hors connexion.

- Identifiant de l'application : `eu.prelia.simulateurs`
- Nom affiché : PRELIA
- Version : 1.0 (build 1)

## Ce qu'il faut sur le Mac

1. **Xcode** (gratuit, App Store du Mac).
2. **Node.js** version LTS : https://nodejs.org
3. Pour Android : **Android Studio** : https://developer.android.com/studio

## Mettre à jour l'application après une modification du site

```bash
cd mobile
npm install
npm run sync
```

## iPhone : envoyer sur l'App Store

```bash
cd mobile
npm run ios
```

Xcode s'ouvre. Dans **App > Signing & Capabilities**, choisissez l'équipe (Team) du compte développeur,
puis **Product > Archive**, et **Distribute App > App Store Connect**.

## Android : envoyer sur le Play Store

```bash
cd mobile
npm run android
```

Android Studio s'ouvre. **Build > Generate Signed App Bundle or APK > Android App Bundle**,
créez la clé de signature (gardez-la précieusement, elle sert à chaque mise à jour),
puis envoyez le fichier `.aab` dans la Play Console.

## Icônes et écran d'ouverture

Les images sources sont dans `mobile/assets/`. Pour les régénérer : `npm run assets`.
