# BOBANGI - Transfert (Flutter, Android)

Transfert de téléphone à téléphone, sans internet (Wi-Fi Direct / Bluetooth via Google Nearby Connections).

## Structure
```
pubspec.yaml
assets/logo.jpg
android_patch/AndroidManifest_permissions.xml
lib/
  main.dart                      démarrage + thème
  theme.dart                     couleurs bleu/orange, mode sombre
  models/transfer_models.dart    FileEntry, TransferRecord
  services/transfer_service.dart cœur : appairage, envoi, réception, progression
  services/permission_service.dart, contacts_service.dart, history_service.dart
  screens/home_screen.dart       ENVOYER / RECEVOIR
  screens/send_select_screen.dart, send_code_screen.dart
  screens/receive_screen.dart
  screens/history_screen.dart, privacy_screen.dart
  widgets/big_button.dart, transfer_view.dart
  utils/format.dart
```

## Lancer le projet
1. Installer Flutter (3.22 ou plus) + Android Studio.
2. `flutter create --org cd.bongelo --project-name bobangi_transfert bobangi_app`
3. Copier dans `bobangi_app/` : le dossier `lib/` , `assets/` et `pubspec.yaml` (remplacer ceux existants).
4. Coller le contenu de `android_patch/AndroidManifest_permissions.xml` dans
   `android/app/src/main/AndroidManifest.xml`, avant `<application>`.
5. Dans `android/app/build.gradle(.kts)` : mettre `minSdk = 26` (ou `minSdkVersion 26`).
6. `flutter pub get`
7. Brancher **2 vrais téléphones Android** (les émulateurs ne gèrent pas Nearby), puis `flutter run` sur chacun.
8. APK à partager : `flutter build apk --release`

## Test
- Téléphone A : ENVOYER → choisir des fichiers → GÉNÉRER LE CODE.
- Téléphone B : RECEVOIR → scanner le QR (ou taper le code).
- A accepte la connexion (même code de vérification des deux côtés) → transfert.
- Activer Bluetooth et Localisation sur les deux téléphones.
- Fichiers reçus : dossier `Android/data/cd.bongelo.bobangi_transfert/files/BOBANGI_Recus`.

## Prochaines étapes
Export des photos/vidéos reçues vers la Galerie (MediaStore), icône d'application, reprise après coupure, traduction lingala.
