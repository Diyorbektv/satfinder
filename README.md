# 📡 Антенна Устаси PRO

**DiyorbekTV** — Android WebView асосидаги офлайн спутник антенна созлаш ёрдамчиси.

## Имкониятлар
- Яйпан учун бошланғич координаталар: 40.376° N, 70.815° E; GPS орқали жорий координатани олиш.
- Компас, +4.5° йўналиш тузатиши, овозли йўл-йўриқ ва вибрация (қурилма/браузер қўлласа).
- Камера превьюси, қуёш азимути ва офсет элевация ҳисоблагичи.
- Спутник/транспондер рўйхати ва офлайн орбита схемаси.
- Мультифид, LNB skew, тўсиқ баландлиги ва кабель йўқотиш ҳисоблагичлари.
- Мижозлар архиви localStorage'да сақланади ва тизимнинг Share ойнаси орқали улашилади.
- Интернетда GitHub'дан JSON янгиланишини текширади; хато бўлса аввалги база сақланади.

## Репозиторий тузилиши
```text
.
├── .github/workflows/build.yml
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/uz/diyorbektv/antennaustasipro/MainActivity.java
│       └── assets/{index.html,data.json,version.json}
├── index.html
├── data.json
├── version.json
├── build.gradle
├── settings.gradle
└── README.md
```

## GitHub орқали APK йиғиш
1. Ушбу файлларни `Diyorbektv/satfinder` репозиториясининг `main` тармоғига жойланг.
2. `Actions` бўлимида **Build Antenna Ustasi PRO APK** workflow'ни очинг.
3. `Run workflow` ни босинг. APK Actions artifact'ида пайдо бўлади; workflow release ҳам яратади.
4. APK номи: `Antenna_Ustasi_PRO.apk`.

## Эски `satfinder_keystore.jks` калитини сақлаш
- Агар `satfinder_keystore.jks` репозиторийнинг root қисмида мавжуд бўлса, workflow ундан фойдаланишга ҳаракат қилади.
- Яхшироқ усул: JKS файлини репозиторийга очиқ қўймасдан, Base64 қийматини `KEYSTORE_BASE64` GitHub Actions Secret'ига сақлаш.
- Қуйидаги Actions Secrets'ни ҳам қўшинг: `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
- Калит/пароллар бўлмаса, workflow APK йиғади, аммо у **имзоланмаган** бўлади. Имзоланмаган APK мавжуд илованинг янгиланиши сифатида ўрнатилмаслиги мумкин.
- Эски APK билан бир хил signing key ишлатиш шарт; янги калит эски иловани устидан янгилай олмайди.

## Android камера ва GPS
- `MainActivity.java` Android 6+ runtime рухсатларини сўрайди.
- WebView камера сўрови `onPermissionRequest()` орқали CAMERA рухсати берилгандагина қабул қилинади.
- Геолокация сўрови `onGeolocationPermissionsShowPrompt()` орқали Android location рухсатлари билан боғланган.
- `WebViewAssetLoader` локал контентни `https://appassets.androidplatform.net/` origin'ида очади; бу камера API учун file:// дан ишончлироқ.
- Қурилмада сенсор/камера бўлмаса, тегишли функция ишламаслиги мумкин; қолган қисмлар ишлашда давом этади.

## Офлайн ва онлайн харита
- Асосий HTML, JSON ва радар APK ичида. Офлайнда улар ишлайди.
- OSM харитаси интернетсиз кафолатланмайди; бу версия ташқи OSM харитасини алоҳида браузерда очади, offline tile cache ёки лицензияланган харита пакетини киритмайди.
- Автоматик JSON синхронлаш GitHub raw URL'ларига HTTPS сўров қилади. Android INTERNET рухсати мавжуд бўлса ҳам, илова интернетни талаб қилмайди.

## Частота маълумотлари ҳақида муҳим
`data.json` даги частоталарнинг бир қисми эски APK'дан кўчирилган, 55°E ва 68.5°E қийматлари эса фойдаланувчи берган. Улар ҳозирги эфирда ишлаши мустақил равишда тасдиқланмаган. Ҳар бир транспондерда `verification` майдони бор. Реал созлашдан олдин янгиланган, ишончли частота манбаси билан текширинг. Dish size ва rain fade қийматлари фақат дастлабки тахминий тавсия; жойнинг beam coverage/EIRP'ига боғлиқ.

BISS калитлари қасддан тарқатилмайди. Фақат ўзингизга тегишли ёки фойдаланишга рухсат берилган маълумотларни киритинг.

## Маҳаллий синов
Android Studio / Gradle 8.9+, JDK 17 ва Android SDK 35 талаб қилинади:
```bash
gradle assembleRelease
```
Натижа: `app/build/outputs/apk/release/app-release.apk`.
