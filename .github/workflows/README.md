# Blackjack Dealer Simulator (Android APK Ready)

A standalone, dealer-only Blackjack simulator designed around real-world casino card rules (1 to 8 decks, cut card penetration, H17/S17 rules, hole-card flipping, and live dealer outcome odds).

## Automatic APK Build via GitHub Actions
1. Create a new repository on GitHub and upload all files from this ZIP archive (including the hidden `.github/workflows/build-apk.yml` folder).
2. Open the **Actions** tab in your GitHub repository.
3. Click **Build Android APK** and select **Run workflow** (or push any commit to `main`).
4. Once the build finishes (~2–3 minutes), download **Blackjack-Dealer-Debug-APK** from the **Artifacts** section at the bottom of the workflow run.

## Local Build Instructions
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
The compiled `.apk` will be created at `android/app/build/outputs/apk/debug/app-debug.apk`.
