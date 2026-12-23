# hush-apps

Release builds of Android apps patched with Hush patches (HushTelegram and friends), built for Ammar.
Each app gets its own release here; the APK is the release asset.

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
