# ApnaCare for Android (Kotlin + Jetpack Compose)

Large-print, voice-first elder-care app built for older adults with minimal tech familiarity.

## What's Included
- **Persistent red SOS bar** on every screen: one tap starts a cancellable countdown (5 / 10 / 20 s), then alerts **family + hospital together** with a GPS Maps link and emergency health card details.
- **Big front-page Voice Command button (`TAP TO SPEAK`)**: right on the Home screen so seniors don't have to hunt through menus. Speak slowly in **English / हिन्दी / मराठी**:
  - Instant **offline** routing for SOS, `I AM OKAY`, Call Family, Call Hospital / 108, Nearby Hospitals, Medicines list, Time/Date, and setting daily reminders by voice.
  - **Gemini AI voice answers** for general questions, daily tasks, and problems — read aloud automatically via slightly slower, clear Text-to-Speech, with big **Repeat** and **Stop** buttons.
- **I AM OKAY** button to reassure all family contacts in one tap.
- **Daily Reminders**: exact alarms with Done / Snooze 10 min notification actions that survive phone reboot.
- **Health Tab**: daily medicine checklist + emergency health card (included automatically in SOS messages).
- **Family & Settings Tab**: emergency contacts, language switch, SOS countdown duration, voice test, and optional secure AI Proxy URL.

## Two Build Flavors
| Flavor | SOS behaviour | Best for |
|---|---|---|
| `play` | Opens the Messages app with all contacts + text pre-filled; user presses Send. No `SEND_SMS` permission. | Google Play (policy-safe) |
| `direct` | Sends SMS automatically to everyone (requests `SEND_SMS`). | Direct APK sharing |

## Quick Start
1. Open this folder (`ApnaCare`) in **Android Studio**. Let Gradle sync.
   - If prompted for the Gradle wrapper, run `gradle wrapper --gradle-version 8.11.1` once or use Android Studio's Gradle sync.
2. In `local.properties` (gitignored, never commit it):
   - For **local testing**: keep `GEMINI_API_KEY=...` set.
   - For **public release**: remove `GEMINI_API_KEY` and set `GEMINI_PROXY_URL=https://...` using `proxy/cloudflare-worker.js` so nobody can extract your key from the APK.
3. Choose Build Variant `playDebug` or `directDebug` and press **Run** on a phone or emulator.

Full public launch instructions: **`docs/PUBLISHING_GUIDE.md`**.




Copyright

1) Anshul Adamane
2) Rehan Ali Saiyyad
3) Dhanya Meshram
4) Bhagayshri Satpute
5) Ayushi Raghuwanishi
