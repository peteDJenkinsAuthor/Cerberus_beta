# Cerberus BETA

Beta test version of **Cerberus Password Manager** for Android. A local-only password manager and secrets vault: no account, no cloud, no ads, no internet permission.

Website: https://petedjenkinsauthor.github.io/cerberus/

## Read this first

This is a **beta test version (1.0)**, not the finished app.

- It can have bugs and **you could lose data**. Do not make it the only place your passwords live.
- **Pro features are shown but locked.** Tapping one explains that you are using a beta and that the full app with Pro is coming to the Google Play Store soon. The beta has no purchase option.
- **Pictures attached to items are never included in backups.** This is by design.
- Cerberus is closed source and has not been independently audited. See the Security page on the website.

## Download

Get the files from the newest entry on the **Releases** page (right-hand side of this repo):

- `Cerberus_BETA_1.0.apk`
- `SHA256SUMS.txt`

## Verify before you install

1. Compute the SHA-256 of the APK you downloaded.
   - Linux or Termux: `sha256sum Cerberus_BETA_1.0.apk`
   - Windows: `certutil -hashfile Cerberus_BETA_1.0.apk SHA256`
2. It must match the value in `SHA256SUMS.txt` and on the website Downloads page exactly. If it does not, delete the file and do not install it.

SHA-256 of Cerberus_BETA_1.0.apk: `PASTE HASH HERE`

Signing certificate SHA-256: `PASTE FINGERPRINT HERE`

## Install

1. Open the APK on your phone.
2. Allow installs from your browser or file manager when Android asks, then turn that permission off again afterwards.
3. If Play Protect warns about an app it has not seen before, that is expected for a file outside the Play Store. Continue only if the hash matched.
4. Open the app, read the beta notice, and set up your master password, recovery phrase and recovery image. Use the Test button for the recovery image.

Requires Android 8.0 or newer.

The beta installs as **Cerberus BETA** (package `com.cerberus.app.beta`). It keeps its own vault and does not touch any other build of Cerberus on the same phone.

## Updating and removing

Updates are new releases on the Releases page. Check the hash of each one before installing. Uninstalling deletes the vault on that phone, so make an encrypted backup first.

## Feedback

Bugs and reports: ghosted.technologies@proton.me. Please include the version number (Settings, About) and what you did.

## Notice

Copyright (c) 2026 ghosted.technologies. All rights reserved. This beta is provided for personal testing only. See [LICENSE](LICENSE).
