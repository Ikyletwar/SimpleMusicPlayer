# SimpleMusicPlayer

Aplikasi pemutar musik offline untuk Android yang ringan, minimalis, dan tanpa iklan. Dibangun dengan Java murni dan Android SDK.

## Preview

![Preview Aplikasi](assets/preview.png)

## Fitur Utama

- Putar audio lokal dari penyimpanan perangkat
- Background playback melalui Foreground Service
- Kontrol dari layar kunci dan notifikasi kustom (RemoteViews)
- Seek manual (-10s / +10s) dan auto-pause saat panggilan masuk
- Pemilihan lagu via Storage Access Framework (SAF) tanpa izin storage berlebihan
- Dukungan format MP3, WAV, AAC, M4A, dan OGG
- Mode gelap/terang dan UI bergaya fintech premium

## Tech Stack

- Java (Android SDK)
- Gradle + Android Gradle Plugin
- AndroidX AppCompat dan Material Components
- Min SDK 16, Target SDK 26

## Cara Menjalankan

Unduh APK dari halaman Releases, atau build dari source:

```bash
git clone https://github.com/Ikyletwar/SimpleMusicPlayer.git
cd SimpleMusicPlayer
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```
