# FeliNet AI Launcher v18 — ProMaestro Executive OS

A native Android HOME launcher with an offline-first executive workspace.

## What's new in v18
- Refreshed executive UI: deep navy, gold and platinum visual system with responsive mobile layouts.
- Executive dashboard with live local summaries for tasks, recorded sales and installed apps.
- Native Android app drawer with search and app launching through the existing Kotlin bridge.
- Business sales ledger with SZL (E) formatting and CSV export.
- Task manager with priority, due date, completion and deletion.
- Lynnie command-pad interface and locally saved executive notes.
- Android HOME and Accessibility settings shortcuts.
- JSON workspace backup and local data reset.
- Local persistence using WebView localStorage.

## Important capability notes
- Lynnie is a local interface in this build. No AI provider, API endpoint or credentials are configured, so it does not make live AI calls.
- The automation screen exposes Android settings entry points. It does not claim to run background automation rules.
- Sales, tasks and notes are stored on this device in WebView localStorage. Clearing app data or uninstalling can erase them. Export a backup periodically.
- The ledger is a simple record-keeping tool, not a tax, accounting or payment-processing system.
- The app drawer relies on Android package visibility and the existing `QUERY_ALL_PACKAGES` permission. Distribution through Google Play may require policy review.

## Build a debug APK
Requirements: Android Studio or Gradle with Android SDK installed, JDK 17, and Android SDK platform 34.

From this directory:
```bash
gradle assembleDebug
```
APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## Install and set as launcher
1. Build and install the debug APK.
2. Open FeliNet ProMaestro OS.
3. Choose **Set default launcher** on the Home page.
4. Select FeliNet when Android asks for a Home app.
5. Enable Accessibility only if you later add and need accessibility-based workflows.

## Project structure
- `app/src/main/java/.../MainActivity.kt` — native WebView host and Android bridge.
- `app/src/main/java/.../FeliNetAccessibilityBridge.kt` — accessibility service shell.
- `app/src/main/assets/web/index.html` — executive workspace UI and local functionality.
