# HushTelegram build settings

Everything needed to rebuild these APKs from scratch on any machine. Agreed with Ammar on 2026-12-24.
No credentials live in this repo: they are in the owner's Instinct vault as
**"Telegram API (my.telegram.org)"** and are injected at patch time (see *Patches*).

## Target

- Package `org.telegram.messenger.web` - the **telegram.org** build. Never the Play build
  (`org.telegram.messenger`), never `org.telegram.plus`.
- Always the **latest official stable** version. Verify from a live source before building:
  - authoritative: `https://telegram.org/dl/android/apk` - download it and read the manifest
  - cross-checks: `https://t.me/s/TAndroidAPK` and APKMirror (`apkmirror.com/uploads/?appcategory=telegram`)
- Read `package`, `versionName`, `versionCode` out of the APK. A binary-XML reader is enough; the last
  build used a 60-line Python parser for `AndroidManifest.xml`.

## Toolchain

- Java 21 (Temurin JRE is enough): the Morphe Desktop CLI requires 21+.
- Morphe Desktop CLI: `morphe-desktop-<ver>-all.jar` from `MorpheApp/morphe-desktop` releases.
- HushTelegram patch bundle: `patches-<ver>.mpp` from
  `https://api.github.com/repos/SysAdminDoc/HushTelegram/releases/latest`, verified against the release's
  `SHA256SUMS.txt`.
- Android build-tools (aapt, aapt2, apksigner, zipalign, dexdump): `build-tools_r36_linux.zip` from
  `https://dl.google.com/android/repository/`.

## Patches

- Apply **all patches the bundle enables by default**.
- Enable **Use registered Telegram API credentials** (off by default in the bundle) and pass
  `-O apiId=… -O apiHash=…`. The values come from the owner's Instinct vault item
  **"Telegram API (my.telegram.org)"** (api_id in the username field, api_hash in the password field).
  They are compiled in at patch time the same way Telegram's own credentials are, so the owner never types
  them again. Never write them to a file that ships, never print them, and never commit them.
- Leave off only the patches the bundle itself disables by default. At HushTelegram v0.0.29 those are:
  Use registered Maps API key, HushTelegram icon and name, Black and white launch logo.

## Fonts

Replace these 8 files under `assets/fonts/` with the owner's copies, byte-identical (backed up in `fonts/`):

```
mw_bold.ttf  num.otf  rcondensedbold.ttf  rextrabold.ttf
ritalic.ttf  rmedium.ttf  rmediumitalic.ttf  rmono.ttf
```

These 4 stay stock and must not be touched:

```
gram.ttf  mw_bolditalic.ttf  rmono_var.ttf  currency_symbols.txt
```

Telegram has no `res/font` entries; `assets/fonts/` is the whole font surface.

## Shrink

- Keep `lib/arm64-v8a` only. Drop `lib/x86`, `lib/x86_64`, `lib/armeabi-v7a`.
- Recompress every entry at deflate level 9; `zipalign -p -f 4`.
- Keep `resources.arsc` stored and 4-byte aligned; keep `assets/emoji.pack` stored.
- Remove nothing the app actually uses: no feature or asset stripping, no locale pruning, no dex or ELF
  surgery. Dropping META-INF signature files is fine because v1 signing is off.

## Signing

- Keystore `keystore/hush-telegram.jks`, alias `morphe`, RSA 2048, SHA384withRSA, valid to 2056-12-16.
  The keystore and its passwords are **not** in this repo; they stay on the build machine.
- Certificate identity (public, safe to publish):

  ```
  SHA-256  DB:7C:FD:63:55:FF:56:C4:D8:35:83:23:C4:E1:43:8A:E6:B5:1F:3E:6E:FD:9B:4E:A4:15:A8:07:D4:0F:CC
  SHA-1    99:C2:12:7B:8B:5D:AE:24:9E:07:1B:F3:98:7A:D7:AF:60:EE:3E:1E
  MD5      24:0B:35:7F:93:DC:FF:EA:D5:F2:2E:46:C3:D6:35:E2
  ```

- **The same key must be used for every build**: it is what lets a new APK install over the build the owner
  already runs. A different key means uninstall first, which wipes local data.
- Sign with APK Signature Scheme **v2 + v3**, v1 off (`--v1-signing-enabled false`). minSdk of the patched
  build is 28, so v1 buys nothing and costs about 0.6 MB.

## Verification before publishing

All of these must pass:

1. `apksigner verify --print-certs -v` - verifies, v2 and v3 present, certificate matches the fingerprint above.
2. `unzip -t` - no zip errors.
3. `zipalign -c -p 4` - aligned.
4. `aapt dump badging` - package `org.telegram.messenger.web`, expected versionCode, `sdkVersion 28`,
   `native-code: 'arm64-v8a'` only.
5. Every `classes*.dex` - magic `dex\n035`, Adler-32 checksum and SHA-1 signature valid; `dexdump -f` opens each.
6. `resources.arsc` and `AndroidManifest.xml` byte-identical to the patched (pre-shrink) APK.
7. Entry diff against the patched APK: only the ABI libs dropped, only the 8 fonts changed.
8. The 8 fonts in the APK hash-identical to the files in `fonts/`.

## Publish

- Public repo `ittsmaro/hush-apps`.
- Release tag `telegram-<versionName>-web`, title `Telegram <versionName> (telegram.org build) - HushTelegram`,
  one APK asset named `HushTelegram-<versionName>-web-<versionCode>-arm64.apk`.
- Release body: version and versionCode, telegram.org build, patches applied and which are off, fonts and ABI
  notes, size, sha256, install notes (uninstall the old same-package build first because the signing key
  differs, Android 9+, arm64 only), and the API_ID_PUBLISHED_FLOOD note with the api-credentials patch as the fix.
- Add a row to the README table: app, package, version, ABI, released date.

## Approval

The owner approves every new build before it is made, and every release before it is published.
Watching upstream for new Telegram versions is allowed; building is not, until he says so.
