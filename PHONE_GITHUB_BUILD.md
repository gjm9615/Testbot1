# Build the APK from an Android phone (GitHub Actions)

You can generate the installable APK using only a phone browser.

## 1) Create a GitHub account (if needed)
- Sign in to GitHub.

## 2) Create a new repository
- Tap **+** → **New repository**
- Name it e.g. `myaipartner-test`
- Set it to **Private** (recommended)
- Create repository

## 3) Upload the project from your phone
- Download the ZIP you got from ChatGPT (this project)
- In GitHub repo page: **Add file → Upload files**
- Upload the **contents** of the unzipped folder
  - Important: you should see `gradlew`, `settings.gradle.kts`, and the `app/` folder at the repo root

Tip: If GitHub won't accept a folder upload in your mobile browser, use the GitHub mobile app or upload the ZIP,
then extract and re-upload contents using a file manager. (Repo root must contain `gradlew` and `app/`.)

## 4) Trigger the build
- Go to **Actions**
- Select **Build Debug APK**
- Tap **Run workflow** (choose branch `main`)

## 5) Download the APK
- Open the workflow run after it finishes
- Scroll to **Artifacts**
- Download `app-debug-apk`
- Inside it is: `app-debug.apk`

## 6) Install on Android
- Open the downloaded APK
- If prompted, allow **Install unknown apps** for your browser/files app
- Install

## Notes
- This test APK runs offline using a built-in mock chat engine (no backend needed).
- Adults-only mode uses a consent gate (“I confirm I’m 18+”), not full verification.
