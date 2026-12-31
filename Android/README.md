# Vibe Academy Android

Android host app for the original Vibe Academy learning website.

## Architecture

- Kotlin Android Activity hosts the original website through AndroidX WebViewAssetLoader on a secure local HTTPS origin.
- The source HTML, CSS, and JavaScript are kept together and copied without feature rewrites.
- WebView DOM storage is enabled on a secure local HTTPS origin so localStorage progress and secure-context browser APIs such as clipboard remain available.
- External HTTP(S) links open in the user's browser; local website navigation remains inside the app.

## Build

The project uses the same toolchain baseline as KeepLife:

- JDK 17
- Gradle 8.9
- Android Gradle Plugin 8.7.3
- Kotlin 2.0.21
- compileSdk 35

From this directory, run:

```bash
gradle --no-daemon assembleDebug
gradle --no-daemon assembleRelease
```

The release variant is currently signed with the standard debug signing config for installable preview builds, matching the current KeepLife setup. Configure a private, persistent release keystore before production distribution or Play Store publication.

## Original website

The original `Vibecoding.html` is copied to `app/src/main/assets/index.html`. Keep the root website file as the source of truth and copy it to that asset path whenever the website changes.


## CI trigger
Changes under this Android project are verified by the repository GitHub Actions workflow.

The bundled site is served through AndroidX WebViewAssetLoader on a secure local HTTPS origin.
