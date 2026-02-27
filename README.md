# MyAI Partner (Test) — Android APK Project (Consent-gated)

This project is a **test Android app** that provides:
- Onboarding wizard to create a romantic partner persona (emotional + physical descriptors)
- Chat UI with mode switching via **codeword** and exit via **safeword**
- Consent gate via **self-attestation** ("I confirm I'm 18+") — **no identity verification**
- Local "memory" that can be sent to backend (or used by mock)
- Daily check-in notifications (WorkManager)
- Text-to-speech (TTS) for assistant replies
- Relationship XP + Level progression

## How to build an APK
1. Open the folder in **Android Studio**.
2. Let Gradle sync.
3. Build a debug APK:
   - `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
4. Install on a device:
   - Use Android Studio Run, or install the generated APK from:
     `app/build/outputs/apk/debug/app-debug.apk`

## Backend (optional)
This app runs without a backend using a built-in mock generator (safe, non-graphic).
To use a backend:
- Set `BACKEND_BASE_URL` in `app/build.gradle.kts`
  Example for Android emulator + local server:
  `buildConfigField("String", "BACKEND_BASE_URL", "\"http://10.0.2.2:3000\"")`

Then implement `POST /chat` returning:
`{ "reply": "text", "memoryUpdates": ["optional strings"] }`

## Safety note
The mock reply (and the included gating logic) avoids graphic explicit content. If you later connect to an LLM,
you should enforce your own policy and moderation on the server.
