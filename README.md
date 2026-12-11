# Musicarl — Android music player project

Musicarl is a native Android starter app for local music playback.

## Included in this first build
- Reads the device's local music library (Android media permission required).
- Plays local audio using Android's media playback service.
- Publishes media controls and track title/artist to the Android notification and lock screen.
- Supports previous/next/play actions from the app UI and lock-screen media session.
- Lets you edit title, artist and album fields through Android's MediaStore when Android grants write access.
- Lets you choose a replacement cover image and remembers it inside Musicarl for its now-playing display.
- Uses Android's normal Bluetooth audio routing, so paired earbuds/headphones can play the music.
- Dark visual theme.

## Important limitations in this prototype
- This is the initial native project, not a finished Samsung Music replacement.
- Cover art selected here is an app-level artwork override; it is not yet embedded into the MP3/FLAC file's ID3/Vorbis metadata. Therefore other apps may not see that replacement artwork when the file is shared.
- Android may require a system confirmation or may reject edits to files Musicarl does not own. The app reports when a metadata edit is blocked.
- A full graphic 5/10-band EQ is not implemented in this first build. It needs device/audio-effect testing and a later UI pass.
- Oraimo SpaceBuds N OTW-626N use standard Android Bluetooth audio routing. Battery telemetry, touch remapping, ANC/transparency switching and proprietary Oraimo Sound controls are not exposed by this app; those depend on Oraimo's firmware/protocol.
- Playlist management, search, queue editing, gapless playback, lyrics and true embedded cover-art writing are not yet implemented.

## Build an APK
This environment did not have the Android SDK or Gradle installed, so an APK could not be compiled or tested here. To build:
1. Install Android Studio (current stable) on a computer.
2. Open this `Musicarl` folder as an existing project.
3. Let Android Studio install the Android Gradle Plugin and Android SDK platform 35 if prompted.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be created under `app/build/outputs/apk/debug/app-debug.apk`.

For a phone install, transfer that APK to the Android device, open it, and allow installation from that source when Android asks. For public distribution, create a signed release build in Android Studio.

Package name: `com.musicarl.player`  
Minimum Android: 8.0 (API 26)  
Target Android: 15 (API 35)
