# VelaBuild

Mi Band 9/10 AIOT quick-app packager and signer for Android, built to compile directly in **AIDE** — no Gradle, no Android Studio, no laptop/PC required.

Made by **u/Renderfox_Android**.
Here is the download link:
https://drive.google.com/file/d/1bTKU-8WFyo074RmYol5ymVKsfxhWsuz2/view?usp=drivesdk

---

## What's new vs. the previous build

The earlier version (Mi Band App Builder) would sometimes appear to freeze at
`Signing (6 files) with AOSP debug testkey...` with no error and no further
output. The whole build process used to buffer all of its log output and only
show it once the entire build finished — so if anything went wrong (or even
just ran slowly) partway through, the screen showed nothing new at all.

VelaBuild fixes this at the architecture level:

- **Every step now logs immediately** as it happens (per zip entry digested,
  each phase of signing, each file written) instead of being buffered until
  the end. If something is ever slow again, you'll see exactly which line
  it's stuck on instead of silence.
- The build's `catch` block now catches `Throwable`, not just `Exception`,
  so even an `Error` (e.g. an out-of-memory condition) gets reported to the
  log instead of dying silently on a background thread.
- A 20-second watchdog posts a friendly "still working" note if a build is
  taking unusually long, so it's never ambiguous whether the app is frozen
  or just busy.

If a build ever does stall again, screenshot the log — now that every step
reports live, the last line on screen will tell us exactly where to look.

## Features

- **Build tab** — app name, package, version, a permission checklist
  (Router/Prompt/Storage/Vibrator on by default, matching the AIOT runtime
  conventions), and a custom icon picker (falls back to an auto-generated
  icon if you don't pick one).
- **Pages tab** — add/remove as many pages as you want. Each becomes
  `pages/<name>/index.js`. Leave a page's editor blank and a small working
  starter (title + tappable button) is generated for you.
- **Settings tab**
  - Light / Dark / System theme.
  - **Sign package** toggle (on by default). When on, VelaBuild signs with
    the bundled AOSP debug testkey using a from-scratch JAR v1 / PKCS#7
    implementation (no external crypto libraries). When off, it writes an
    `_unsigned.rpk` with a `META-INF/build.txt`, same as manually packaging
    and signing later.
  - **Export location** — defaults to the app's own folder (zero setup,
    always works). Tap "Choose Folder" to pick any folder via the system
    picker, including your real Downloads folder.
  - **Extra assets** — bundle additional files into `common/` alongside the
    icon.
  - **MT Manager** — shows whether MT Manager is installed. If you drop an
    `mt_manager.apk` into `assets/` before compiling, a one-tap install
    button appears when it isn't installed. After a build, an
    **"Open last build in MT Manager"** button on the Build tab locates the
    file in MT Manager (handy for manually re-signing or double-checking a
    build) — this only works for builds saved to the default app folder,
    since MT Manager's locate intent needs a real filesystem path, not a
    custom-folder document reference.

## Bundling MT Manager (optional)

VelaBuild does **not** require MT Manager — its own signer is the default
and primary path. If you'd like the install/locate convenience buttons to
work, just drop your `mt_manager.apk` at:

```
assets/mt_manager.apk
```

before compiling in AIDE. If it's not there, the Settings card simply shows
"Not installed" with no install button, and everything else works exactly
the same.

## Importing into AIDE

1. Unzip this project somewhere on your phone.
2. Open AIDE → **Open Project** → point it at the unzipped folder (the one
   containing `AndroidManifest.xml`).
3. AIDE should recognize it as a classic (non-Gradle) Android project.
4. Build & Run.

No external libraries are required — everything (DER/ASN.1 encoding,
PKCS#7 signing, zip packaging, the custom file-sharing provider for MT
Manager) is hand-written against the plain Android SDK, so there's nothing
to resolve over the network and nothing that depends on AndroidX/Jetpack or
the old support library.

## Project layout

```
AndroidManifest.xml
project.properties
assets/
  keys/testkey.pk8, testkey_x509.pem   (standard public AOSP debug testkey)
  mt_manager.apk                        (optional — add this yourself)
res/
  layout/   activity_main.xml, tab_build.xml, tab_pages.xml, tab_settings.xml
  values/   attrs.xml, themes.xml, styles2.xml
  drawable/ shape_*.xml, bg_button.xml
  mipmap-*/ ic_launcher.png
src/com/renderfox/velabuild/
  MainActivity.java       UI, tabs, pickers, build pipeline, MT Manager glue
  RpkBuilder.java          manifest/app.js/page generation, packaging
  JarSigner.java           META-INF/MANIFEST.MF + .SF + .RSA generation
  Pkcs7Signer.java         hand-rolled PKCS#7 SignedData (DER)
  DerWriter.java           minimal ASN.1 DER encoder
  Base64Util.java          base64 helper
  IconGenerator.java       fallback auto-generated app icon
  PageSpec.java            page data holder
  AppSettings.java         SharedPreferences wrapper (theme/sign/export folder)
  BuildListener.java       live progress callback interface
  SimpleFileProvider.java  dependency-free content provider for sharing
                           cached files (e.g. the bundled MT Manager APK)
                           with other apps
```

## Notes

- The bundled testkey is the standard public AOSP/Android debug key
  (`androiddebugkey`, password `android`) — the same one every Android
  Studio project signs debug builds with. It's not a secret.
- Everything was validated logic-for-logic against a Python reference
  implementation (manifest JSON shape, JAR manifest line-wrapping, PKCS#7
  structure verified with `openssl smime -verify`) before being hand-ported
  to Java, since this sandbox has no Android SDK to compile against
  directly. AIDE is the first real compiler pass — if anything doesn't
  build, the live per-step logging should make it much faster to pin down than before.
