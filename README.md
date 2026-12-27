# FeliNet AI Launcher v17 — PSG ProMaestro Executive

A local-first Android HOME launcher upgrade based on the v16 editable mobile harness.

## Included in v17
- Executive navy / gold / silver interface with PSG crest.
- Command dashboard with live local totals (sales, tasks and contacts).
- Business Hub: sales ledger and customer/contact register.
- Task and project command queue with due dates, priorities and completion states.
- Lynnie offline assistant for summaries of locally saved workspace data.
- Installed Android app drawer using the existing native bridge.
- JSON backup export and restore for profile, tasks, sales, contacts and chat history.
- Native controls for Android HOME selection and Accessibility settings.

## Important operational notes
- The dashboard reports only data actually entered and saved in this installation.
- Lynnie is a local rule-based assistant in this build; no cloud AI service is connected.
- Weather, WhatsApp notification reading/replies, calendar sync, background automation,
  biometric lock and SQLite backend are not implemented as live services by this web UI.
- Android Accessibility must be enabled explicitly in Android Settings. This app does not
  silently enable system services.
- Local workspace records are stored in WebView localStorage. Export JSON backups regularly.

## Build
Open this project in Android Studio with Android Gradle Plugin/Kotlin support, or build
from a configured Gradle environment:

```bash
gradle assembleDebug
```

Debug APK output:
`app/build/outputs/apk/debug/app-debug.apk`

The debug build retains the `.debug` application ID suffix so it can be installed beside
a release build. The existing package namespace and HOME launcher intent are preserved.
