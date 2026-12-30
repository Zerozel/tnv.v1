# PWA and Capacitor Android

**Read when:** packaging for install or Play Store. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## PWA and Android
<sub>Source: student-accommodation-platform-v1-architecture.md, lines 205–302</sub>

### 5. Progressive Web App

The website should be installable without requiring a Play Store download.

Implement:

- Web app manifest.
- Application icons in required sizes.
- Service worker.
- HTTPS.
- Installable application metadata.
- Responsive layouts.
- Appropriate offline fallback screens.

The PWA should allow users to install the platform from supported browsers.

Offline functionality should initially be limited to safe features such as the application shell and previously loaded public information. Do not cache private tenancy documents, payment information or sensitive student records indiscriminately.

### 6. Capacitor Android application

Use Capacitor to package the same React frontend into an Android application.

This provides access to native Android functionality without rebuilding the entire product in Kotlin.

#### Required packages

```bash
npm install @capacitor/core
npm install @capacitor/android
npm install @capacitor/app
npm install @capacitor/browser
npm install @capacitor/network
npm install @capacitor/status-bar
npm install @capacitor/splash-screen

npm install -D @capacitor/cli
```

#### Initialisation

```bash
npx cap init
```

Configure the application name and a permanent package identifier, for example:

`com.yourorganisation.accommodation`

Use the actual organisation and product identity before publishing. The package identifier should not be casually changed after release.

#### Add Android

```bash
npx cap add android
```

#### Build and synchronise

```bash
npm run build
npx cap sync android
npx cap open android
```

The build output from Vite is copied into the native Android project.

Use Android Studio to:

- Configure application icons.
- Configure the splash screen.
- Test on physical devices.
- Configure app permissions.
- Configure signing.
- Generate the Android App Bundle (AAB).
- Prepare the Play Store release.

Official implementation guidance: Capacitor installation and Capacitor Android documentation.

#### Google Play Store requirements

Before publication, prepare:

- Google Play developer account.
- Android App Bundle.
- Application signing.
- Privacy policy.
- App description and screenshots.
- Data safety declaration.
- Appropriate permissions.
- Target Android API level required at submission time.
- Testing and release review.

Google Play's target API requirements change over time, so check the current policy before every major release (see: Google Play target API policy).

> **Important product recommendation:** Do not publish an Android application that is merely a thin website wrapper with no useful mobile experience. The app should provide a coherent mobile interface, proper navigation, reliable payment handoff, notifications where justified and useful native behaviour.

---
