# Belajar Vibecoding — Vibe Academy

Website pembelajaran Vibe Coding dan aplikasi Android pendamping.

## Android

Project Kotlin berada di folder [Android](Android/). Aplikasi menggunakan WebView lokal untuk menjalankan website asli yang dibundel sebagai asset. File sumber website tetap berada di `Vibecoding.html`.

### Build lokal

Memerlukan JDK 17, Gradle 8.9, dan Android SDK 35.

```bash
cd Android
gradle --no-daemon assembleDebug
```

### CI/CD

GitHub Actions menjalankan build release APK ketika ada perubahan pada `Android/**` di branch `main`, dan pada pull request yang mengubah folder tersebut. Build sukses pada push ke `main` otomatis membuat GitHub Release terbaru dengan nama `Vibe Academy 1.0.<run-number>` dan melampirkan APK `VibeAcademy-1.0.<run-number>.apk`.

Pull request dan workflow manual mengunggah APK sebagai workflow artifact, tanpa membuat release.

## Feature parity

Konten website asli disalin tanpa modifikasi ke `Android/app/src/main/assets/index.html`. Audit fitur dan batas verifikasi tercatat di [ANDROID_AUDIT.md](ANDROID_AUDIT.md).

Jika `Vibecoding.html` berubah, salin versi terbarunya ke asset Android agar website dan aplikasi tetap sinkron.
