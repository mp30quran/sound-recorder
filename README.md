بسم الله الرحمن الرحيم

# Sound Recorder (Android)

Simple recorder with dark mode: record / pause / stop, background recording,
playback, rename, share, save to Music, delete.

## Build in the cloud (private GitHub repo)
1. Upload everything in this folder to a PRIVATE GitHub repository
   (including the hidden .github folder, release.jks and keystore.properties).
2. Every upload/commit triggers "Build signed release APK" in the Actions tab.
3. Download app-release.apk from the run's Artifacts.

## Change the app later
- Edit the files in app/src/main/java/com/example/recorder/ (MainActivity.kt = screen,
  RecorderService.kt = recording, Theme.kt = colors) and commit. A new APK builds automatically.
- Before sharing an update, raise versionCode (+1) and versionName in app/build.gradle.kts,
  otherwise Android won't install it over the old version.
- App name: android:label in app/src/main/AndroidManifest.xml.
- App id: applicationId in app/build.gradle.kts (changing it makes a different app).
- Publish a download page: create a tag starting with v (for example v1.1);
  the APK is attached to a GitHub Release.

## Signing key
release.jks + keystore.properties sign every release. Keep a backup copy.
Updates only install over an older version if signed with the SAME key.
NEVER make this repository public while these two files are in it.
