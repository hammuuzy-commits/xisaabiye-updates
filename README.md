# Xisaabiye updates

This repository only holds released versions of the Xisaabiye Android app.
The app checks the latest release here and offers it as an in-app update.

Each release has two files:

- `Xisaabiye.apk`: the app itself.
- `app.json`: version number, version name, release notes, and the SHA-256 of the APK (app `so.xisaabiye.app`, from 1.9).
- `version.json`: kept frozen at 1.8 for the old internal name `com.spendwise.app`, so that version never tries to update into the new one.

Before installing, the app checks that the APK matches that SHA-256 and that it is signed with the same key as the installed app. The source code is not kept here.
