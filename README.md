# Ayah Journal

One ayah a day, a prompt to sit with, and space to reflect: in the app or in your own notebook.

- **Web app:** `www/index.html` is the whole app (one file, no build step).
- **Android:** every push to `main` builds an APK with GitHub Actions and attaches it to a new release under **Releases**.

## How the ayahs are chosen

50 short readings (69 ayahs), picked by hand: short, standing alone, uplifting, not a ruling, and personal enough to answer from your own life today. Each weekday has a theme (Sat mercy, Sun patience, Mon gratitude, Tue trust, Wed wonder, Thu character, Fri du'a). Within a theme the ayahs are shuffled and shown one per week, with no repeats until the set has been seen.

Arabic: Uthmani (Hafs). English: Sahih International, as on quran.com. Text was retrieved from quran.com data through quran.ai.

## Install on Android

1. Open the latest release and download `AyahJournal.apk` on your phone.
2. Open the file. If asked, allow your browser or Files app to "install unknown apps".
3. Reflections are saved on the phone.

## Build locally

```bash
npm install
npx cap add android
npm run android:assets
npx cap sync android
cd android && ./gradlew assembleDebug
```

Needs Node 22, Java 21 and the Android SDK.
