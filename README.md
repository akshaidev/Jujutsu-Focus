# Jujutsu Focus

A minimal, gamified focus timer inspired by *Jujutsu Kaisen*. Earn **Cursed Energy (CE)** by focusing, spend it on leisure, and stay out of debt.

## Features

- **Focus & Leisure Timer**: Start a **Focus** session (`+1.0 CE/min`) or **Leisure** session (`-1.0 CE/min`). Active sessions continue tracking elapsed time even when the app is backgrounded or closed.
- **Debt System**: Dropping below `0 CE` slows your focus earning rate (`0.5 CE/min` at `-5 CE` or lower, `0.25 CE/min` at `-10 CE` or lower).
- **Safe Break**: While out of debt (and not in a Binding Vow), focusing earns Safe Break time (`1s` per `5s` of focus, up to `60 min/day`, resetting at midnight). Leisure uses Safe Break before spending CE, with an audio warning before it runs out.
- **Streaks & RCT**: End consecutive days with a higher CE balance than the previous day to build a streak. Active streaks earn **Negative CE (NCE)** (`0.5/min` while focusing) and grant **1 RCT Credit** every 3 days. Spend an RCT credit while in debt to purify debt using your NCE.
- **Binding Vow**: Once per day while in debt, sign a 24-hour vow for a `+0.5 CE/min` boost and grace time (`0.2s` per focus second) that shields leisure. Reach `0 CE` within 24 hours to clear the vow with a bonus—or fail and take increased debt plus a 6-hour vow cooldown.
- **Daily Sleep Log**: Log your sleep once a day on launch for bonus CE (`+10 CE` for 1–5h, `+20 CE` for 6–8h, `+15 CE` for 9+h).
- **In-App Guide & History**: Access the *Tome of Cursed Focus* guide and your activity log from the dashboard. Uses server-time sync to prevent device clock tampering.

## Install on Your Phone

### Option 1: Expo Go (Quickest)

No native build required. Make sure your phone and computer are on the same Wi-Fi network.

1. Install **Expo Go** on [iOS](https://apps.apple.com/app/expo-go/id982107779) or [Android](https://play.google.com/store/apps/details?id=host.exp.exponent).
2. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/akshaidev/Jujutsu-Focus.git
   cd Jujutsu-Focus
   npm install
   ```
3. Start the dev server:
   ```bash
   npx expo start
   ```
4. Scan the QR code with your **iPhone Camera** or the **Expo Go** app on Android.

### Option 2: Standalone App (EAS Build)

Build an installable app using Expo Application Services (`eas-cli`):

- **Android (APK):**
  ```bash
  npx eas-cli build -p android --profile preview
  ```
  Open the build link on your phone to download and install the APK.

- **iOS:**
  ```bash
  npx eas-cli build -p ios --profile preview
  ```
  *(Requires an Apple Developer account for device installation.)*

> If you have Android Studio or Xcode set up locally, you can also run `npm run android` or `npm run ios`.

## How to Use

1. **Log Sleep** when prompted on launch to start the day with bonus CE (or dismiss it).
2. Tap **Focus** when studying or working to earn CE and build Safe Break time.
3. Tap **Leisure** when taking a break—Safe Break time is consumed first before any CE is spent.
4. Tap **Stop** when your session ends. Use the **Guide** and **History** buttons on the dashboard to review mechanics or past sessions.

## License

[Apache License 2.0](LICENSE.txt)
