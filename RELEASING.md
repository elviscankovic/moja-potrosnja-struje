# Objavljivanje novog APK izdanja

GitHub Actions workflow automatski izrađuje, potpisuje i prilaže APK kada se na grani `main` promijeni datoteka `.github/release-version` (ili ručno putem **Actions → Android release**).

U postavkama GitHub repozitorija potrebno je jednom dodati ove tajne:

- `ANDROID_KEYSTORE_BASE64` — Base64 sadržaj datoteke `moja-potrosnja-struje-release.jks`
- `ANDROID_KEYSTORE_PASSWORD` — sadržaj datoteke `key-password.txt`
- `ANDROID_KEY_ALIAS` — `moja-potrosnja`

Za novo izdanje uskladi `.github/release-version`, `package.json`, `package-lock.json` i Android `versionName`, povećaj `versionCode` te provjeri da je Actions izradio javni APK. Zadrži naziv `Moja_potrosnja_struje-vX.Y.Z.apk` i isti potpis kako bi postojeća aplikacija mogla ponuditi nadogradnju.

Novi tarifni paket za 1.1.3 i novije je `web/tariffs-v3.json`; u njemu zadrži sva povijesna razdoblja praga. Datoteka `web/tariffs.json` ostaje za starije verzije koje ne razumiju više razdoblja.

Privatni ključ ne smije se dodati u repozitorij. Svaka nova verzija mora imati veći `versionCode` u `android/app/build.gradle` i novi `versionName`.
