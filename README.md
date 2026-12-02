# Cerberus BETA

Beta test versions of **Cerberus Password Manager** for Android and Windows. A local-only password manager and secrets vault: no account, no cloud, no ads, no internet permission.

Website: https://petedjenkinsauthor.github.io/cerberus/

## Read this first

This is a **beta test version (1.0)**, not the finished app.

- It can have bugs and **you could lose data**. Do not make it the only place your passwords live.
- **Pro features are shown but locked.** Tapping one explains that you are using a beta and that the full app with Pro is coming to the Google Play Store soon. The beta has no purchase option.
- **Pictures attached to items are never included in backups.** This is by design.
- Cerberus is closed source and has not been independently audited. See the Security page on the website.

## Download

Get the files from the newest entry on the **Releases** page (right-hand side of this repo):

- the zip file containing `Cerberus_BETA_1.0.apk` (unzip it to get the APK)
- `SHA256SUMS.txt`

## Verify before you install

1. Unzip the download, then compute the SHA-256 of the APK inside it (not of the zip).
   - Linux or Termux: `sha256sum Cerberus_BETA_1.0.apk`
   - Windows: `certutil -hashfile Cerberus_BETA_1.0.apk SHA256`
2. It must match the value in `SHA256SUMS.txt` and on the website Downloads page exactly. If it does not, delete the file and do not install it.

SHA-256 of Cerberus_BETA_1.0.apk: `6520a967b6779c9f64d72935277aab4598a3dbc52b7457fa884db2ee97935892  Cerberus_BETA_1.0.apk`

Signing certificate SHA-256: `35:AA:A9:DA:A8:26:19:ED:A7:41:1A:3A:FF:68:85:94:86:7D:20:D4:17:BA:81:F2:3F:DA:71:00:6B:D9:1A:CB`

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

## Windows beta (Beta 1.0)

The Windows app is a separate release on the Releases page: **Cerberus for Windows BETA 1.0**. It is free, sync with the phone included (syncing on the phone needs Pro). Windows 10 or 11, 64-bit.

Files: `Cerberus_BETA_1.0_x64-setup.exe` (installer), `Cerberus_BETA_1.0_x64.msi` (the same app as an MSI), `SHA256SUMS.txt`, and `Cerberus_Windows_Guide_1.0.pdf` (the desktop guide).

```
58cf9f75081811abedfe8f31cb501963723959026ceb37690bac6702b463fc85  Cerberus_BETA_1.0_x64-setup.exe
a1026a80a4728cf6889c61573dc91ff5ea6ea0e61037953f5125968349a9be9a  Cerberus_BETA_1.0_x64.msi
```

1. Check the hash before running it: `certutil -hashfile Cerberus_BETA_1.0_x64-setup.exe SHA256` (PowerShell, in your Downloads folder). It must match exactly.
2. The beta is not code-signed yet, so Windows SmartScreen will warn. Click **More info**, then **Run anyway**, only if the hash matched.
3. Same warnings as the Android beta: it can have bugs and you could lose data, so keep a backup. A PC is less protected than a phone: programs running under your Windows account can read the clipboard and screen, and keyloggers can see what you type. This version makes no network connections.

## Notice

Copyright (c) 2026 ghosted.technologies. All rights reserved. This beta is provided for personal testing only. See [LICENSE](LICENSE).
