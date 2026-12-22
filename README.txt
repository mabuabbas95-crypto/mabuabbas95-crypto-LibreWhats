LibreWhats Kanban 2.4  -  Android (Capacitor) + Windows (Tauri) projects
=========================================================================

STATUS: complete source, NOT yet built or run on a real device.
        The web app and the Android background poller were tested in a browser
        against a mock Dropbox (two accounts). See docs/LibreWhats_Kanban_Blueprint_v2.4.txt, section 13.7-13.8.

START HERE (Arabic):  docs/LibreWhats_Native_Apps_Guide_AR.html
Technical blueprint:  docs/LibreWhats_Kanban_Blueprint_v2.4.txt
Daily use (2.3):      docs/LibreWhats_User_Manual_AR.html

Quick version
  1. Upload everything in this folder (including the hidden .github folder) to a PUBLIC GitHub repository.
  2. Actions > "Build Android APK" > Run workflow  ->  download artifact LibreWhats-android-apk (app-debug.apk).
  3. Actions > "Build Windows installer" > Run workflow  ->  download artifact LibreWhats-windows-installer (.exe).
  4. If a build fails, send me the last 40-60 lines of the failed step.

Folders
  web/         the web app (also usable alone as a PWA: index.html, sw.js, manifest.json, icons)
  native/      Android background poller (runner.js), MainActivity.java, fixed debug signing key
  scripts/     build helpers
  src-tauri/   Windows app (Rust / Tauri v2)
  .github/     the two build workflows
