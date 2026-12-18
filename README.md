# Lucien Verbes

A French verb conjugation lookup and active-recall practice app, built as a lightweight Android WebView app and static web app.

## Current first release

- Search 50+ frequent French verbs, including core irregular verbs and regular verb models.
- Conjugation tables for présent, imparfait, futur simple, conditionnel présent and subjonctif présent.
- Participes passés / présents for the included verbs and regular models.
- Multiple-choice active-recall practice with score and streak.
- Responsive blue frosted-glass UI with a draggable bottom navigation selector.
- Offline-first local HTML asset; no account or server required.

## Important scope note

French has tens of thousands of verbs and many spelling, stem-change, auxiliary and pronominal exceptions. This first release includes common verbs plus productive regular models; it should not be described as an exhaustive authoritative conjugation database. More verbs, compound tenses, imperative, passé simple, pronominal forms and validated exceptions are planned for subsequent releases.

## Run on the web

Open `index.html` in a modern browser.

## Build Android APK

GitHub Actions builds a debug APK on every push to `main`.

1. Open the **Actions** tab.
2. Select **Build Lucien Verbes APK**.
3. Open the latest successful run.
4. Download the `Lucien-Verbes-APK` artifact and extract `app-debug.apk`.

## Project structure

- `index.html` — app UI, conjugation engine and practice mode.
- `app/` — Android WebView wrapper.
- `.github/workflows/build-android.yml` — APK build workflow.

## Learning note

The app is a study aid. For high-stakes language exams or unusual literary forms, verify rare conjugations with a trusted French dictionary or conjugation reference.
