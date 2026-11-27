# Savoir Réagir

**Protéger · Examiner · Agir**

Application de premiers secours **100 % hors ligne**, en français. Elle regroupe les bons gestes à adopter selon la blessure ou la situation, avec des illustrations pas à pas, y compris pour les blessures en manifestation.

> ⚠️ **Avertissement** : cette application est une aide-mémoire. Elle ne remplace ni une formation aux premiers secours (PSC1, SST…), ni l'avis d'un médecin, ni les services d'urgence. En cas de doute ou de danger vital, appelez le **15** (SAMU), le **18** (pompiers) ou le **112**.

## Fonctionnalités

- **Fiches par situation** : arrêt cardiaque, inconscient (PLS), étouffement, hémorragie et garrot, plaies, brûlures, électrisation, malaises, AVC, convulsions, allergies, asthme, noyade, intoxication au CO, piqûres, etc.
- **Manifestations** : gaz lacrymogènes, impacts de projectiles, mouvements de foule, blessures à l'œil, gestion de la panique, kit de secours.
- **Incendie** : réagir à un début d'incendie, utiliser un extincteur, vêtements en flammes.
- **Alerte et protection des populations** : signal national d'alerte, consignes de mise à l'abri, FR-Alert.
- **66 illustrations** pas à pas, avec un texte explicatif pour chaque geste (appui sur un visuel pour l'agrandir).
- **Pictogrammes et leur signification** : équipements incendie, étiquetage des produits chimiques (SGH/CLP) et lecture d'une étiquette, interdiction, obligation (EPI), avertissement de danger, secours et évacuation.
- **Boutons d'appel direct** vers le 15, le 18 et le 112.
- **Recherche** dans toutes les fiches.
- **Aucune permission, aucun compte, aucune connexion** : tout fonctionne sans réseau.

## Structure du dépôt

```
SavoirReagir/
├── app/                      Projet Android (WebView)
│   └── src/main/assets/
│       └── index.html        Application complète (HTML/CSS/JS en un seul fichier)
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── LICENSE
└── README.md
```

L'application est une page web autonome (`index.html`, images incluses) affichée dans une `WebView` Android. Le fichier peut aussi s'ouvrir directement dans un navigateur.

## Compiler l'application Android

Prérequis : [Android Studio](https://developer.android.com/studio) (version récente) avec le SDK Android 34.

1. Ouvrir Android Studio, puis **File ▸ Open** et choisir ce dossier.
2. Laisser Gradle synchroniser le projet.
3. Tester : **Run ▸ Run 'app'** (émulateur ou téléphone en mode développeur).
4. Générer l'APK : **Build ▸ Build Bundle(s) / APK(s) ▸ Build APK(s)**.
   L'APK se trouve ensuite dans `app/build/outputs/apk/`.
5. Pour une publication : **Build ▸ Generate Signed Bundle / APK**.

Paramètres : `applicationId` `fr.savoirreagir`, `minSdk` 26 (Android 8.0), `targetSdk` 34.

## Utiliser la version web

Ouvrir `app/src/main/assets/index.html` dans un navigateur. Aucun serveur n'est nécessaire.

## Personnaliser

Tout le contenu est dans `index.html` :

- les fiches et leurs étapes dans la liste `T` ;
- les catégories dans `CATS` ;
- les illustrations (images encodées en base64) dans l'objet `PHOTO`, associées aux fiches par `PICS` ;
- les pictogrammes et leurs significations dans `PICT`.

## Sources et exactitude

Les gestes suivent les recommandations françaises usuelles de premiers secours (formation PSC1, recommandations de la sécurité civile) et les consignes officielles pour le signal d'alerte. Les contenus médicaux évoluent : vérifiez-les auprès d'une formation à jour avant toute diffusion publique.

## Licence

Code publié sous licence **MIT** (voir [LICENSE](LICENSE)).

Les illustrations ont été générées par IA : vérifiez leurs conditions d'usage avant une publication commerciale.
