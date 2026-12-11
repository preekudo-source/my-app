# KUPABEATS — Android media player starter

Native Android project using Kotlin, Jetpack Compose and AndroidX Media3.

## Included in this source starter
- MP3/audio and MP4/video library discovery via Android MediaStore
- Local playback with ExoPlayer
- Direct HTTP/HTTPS media URL playback (for public, compatible media streams)
- Dark/light theme switch
- Basic device equalizer integration
- Beat Studio navigation screen with system audio-file picker and four stem mixer controls (vocals, drums/beats, bass, other instruments)
- Playback speed selection (0.5x to 2x)
- Sleep timer (15 to 90 minutes, with cancellation)
- Offline/online separation mode selection UI

## Feature roadmap from the requested checklist
The following features are specified but need further implementation/integration before they can be advertised as working:
- Synchronized lyrics and karaoke
- Music visualizer / spectrum
- Subtitle track selection and subtitle file loading
- Playback speed controls
- Android picture-in-picture video mode
- Sleep timer
- Crossfade and gapless queue playback
- Persistent smart playlists and favorites
- Foreground playback service, notification and lock-screen media controls
- Audio folder browsing
- Bluetooth/headset media controls
- Album artwork retrieval/cache
- Chromecast / Cast integration
- Android Auto / browsable MediaLibraryService integration
- Full AI stem separation and WAV/MP3 stem export

See `AI_STEM_ENGINE.md` for the offline model and online backend contract. AI model weights and a hosted backend are not included. The Beat Studio controls are UI only until those engines are connected.

## Build
1. Install Android Studio and Android SDK API 35.
2. Open this folder in Android Studio.
3. Let Gradle sync dependencies.
4. Connect an Android device with USB debugging enabled or start an emulator.
5. Run the `app` configuration.

This is source code, not a signed APK. It has not been compiled or device-tested in this environment. For a public release, also complete permission/privacy review, accessibility testing, foreground-service/media-session integration, error handling, and Play policy checks.


## Build an APK using an Android phone (GitHub Actions)

This project includes `.github/workflows/build.yml` for a cloud build.

1. In Chrome, open https://github.com/ and create/sign in to your account.
2. Create a repository named `KUPABEATS`. Public is simplest; private also works if GitHub Actions is enabled.
3. Extract this ZIP with your phone's Files app or an archive app.
4. Upload the contents of the `KUPABEATS` folder to the repository root, including `.github/workflows/build.yml`. If the upload screen hides `.github`, create that folder and workflow file using GitHub's web editor.
5. Commit the files to the `main` branch. The build should start automatically.
6. Open the repository's **Actions** tab and select the newest **Build KUPABEATS APK** run.
7. When it succeeds, download the `KUPABEATS-debug-APK` artifact and extract it. The APK is `app-debug.apk`.
8. Tap the APK in Files to install. If Android prompts you, allow the Files app (or the browser used to download it) to install unknown apps.

If a build fails, open the failed Actions run, expand the failed step, and share the error log.

This workflow creates a debug APK for testing, not a Play Store release. The project is still an early starter: several requested player features and the actual AI stem-separation engine are not implemented yet. A successful build does not mean those features are complete or device-tested.
