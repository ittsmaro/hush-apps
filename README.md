# hush-apps

Release builds of Android apps patched with Hush patches (HushTelegram and friends), built for Ammar.
Each app gets its own release here; the APK is the release asset.

This repo is also the rebuild-from-scratch reference: [SETTINGS.md](SETTINGS.md) holds the full build
settings, and [fonts/](fonts/) holds the font files that go into the APKs. Everything needed to reproduce a
build is here, except the credentials and the signing key, which stay private.

| App | Package | Version | ABI | Released |
|---|---|---|---|---|
| Telegram (telegram.org build) | org.telegram.messenger.web | 13.4.6 (74219) | arm64-v8a | 2026-12-24 |

## Install notes

- **Uninstall the old build of the same package first.** These are signed with a different key, so
  installing over an existing install of the same package fails with "App not installed".
  Uninstalling wipes local data: secret chats are gone, cloud chats come back after signing in again.
- Android 9 or newer.
- arm64-v8a only unless the release says otherwise.
- Allow "install unknown apps" for whichever app opens the APK.

## About the patches

The patches remove ads and trackers and add privacy options. They do not unlock paid Premium.

## Rebuilding

- Build settings: [SETTINGS.md](SETTINGS.md)
- Fonts that go into the APKs, and the paths they replace: [fonts/](fonts/)
- Signing key: not published. Builds are signed with the same key every time so a new APK installs over the
  previous one. Its public certificate fingerprint is in SETTINGS.md.
- Telegram API credentials: not published. They live in the owner's Instinct vault and are injected at patch
  time, never shipped as a file.
