# Modern Combat 3: Fallen Nation 1.1.7g — VPS / private-server redirect APK + OBB

Download the APK and OBB cache from the
[v1.1.7g-vps release](../../releases/tag/v1.1.7g-vps).

Unofficial build of **Modern Combat 3: Fallen Nation 1.1.7g** whose dead
Gameloft Live (GLive) endpoints are redirected to a private server
(`http://45.32.23.19:20000`) so multiplayer / account services can work if
that server implements the MC3 GLive backend.

## Release assets

- `ModernCombat3-v1.1.7g-vps.apk` — patched APK
  - 20,012,717 bytes — SHA-256 `cc69dbbbf53c009726cee90139a352c13716bb9b4b26c26a8fa2fff40bff70d1`
- `ModernCombat3-v1.1.7g-vps.apk.sha256`
- `Modern-Combat-3-Fallen-Nation-v1-1-6b-cache.zip` — OBB cache
  - 833,473,207 bytes — SHA-256 `a26a0f9ca68b43a393f26487f01df9726c807e34b6e9837990bfe10d7f5b10d5`
  - contains `com.gameloft.android.ANMP.GloftM3HM/main.1120...obb` and `patch.11428...obb`
- `Modern-Combat-3-Fallen-Nation-v1-1-6b-cache.zip.sha256`
- `ANALYSIS.md` — full engineering record

## APK profile

- Package `com.gameloft.android.ANMP.GloftM3HM`, versionName 1.1.7g (versionCode 11730)
- minSdk 7, targetSdk 26, ABIs armeabi + armeabi-v7a + x86 (32-bit only)
- Source: archive.org item `modern-combat-3-fallen-nation-v-1-1-6b-cache`
  (pdalife mirror build: debug-signed, `PmsHookApplication` signature hook)
- OBB cache source: mobdisc/pdalife link, fetched from its archive.org mirror
  (identical file, SHA-1 `df5f67d15ae06e92b043be1b74605c81b2a03d42`)

## What is patched

Only four APK entries differ from the source; everything else is copied
byte-for-byte in original order/compression, `META-INF/*` is replaced by a
fresh v1/v2/v3 debug signature (cert SHA-256
`1e08a903aef9c3a721510b64ec764d01d3d094eb954161b62544ea8f187b5953`).

- `lib/{armeabi,armeabi-v7a,x86}/libModernCombat3.so` — in-place (same size,
  NUL-padded) string rewrites:
  - `http://gllive.gameloft.com/ope/ServerConfig.php` →
    `http://45.32.23.19:20000/ope/ServerConfig.php` (GLive master config entry)
  - `vgold.gameloft.com:20000` → `45.32.23.19:20000`
  - `vbeta.gameloft.com:20000` → `45.32.23.19:20000` (2 occurrences)
- `classes.dex` — rebuilt from smali:
  - 173 `const-string` URL rewrites in 19 files to `http://45.32.23.19:20000`:
    - `http://livewebapp.gameloft.com/glive/...` (166)
    - `https://livewebapp.gameloft.com/glive/...` (6, scheme becomes `http`)
    - `http://vgold.gameloft.com:20000` (1, `config_Android.cs`)
  - Android 13+ crash fix in `cc.binmt.signature.PmsHookApplication.invoke`:
    the pdalife signature hook cast the `getPackageInfo` flags arg to `Integer`,
    but API 33 passes `long` (`Long`) → `ClassCastException: Long cannot be
    cast to Integer` at launch. Fixed by casting to `Number` and calling
    `Number.intValue()` (handles Integer and Long).

Not touched (store/ads/CDN): `201205igp.gameloft.com`, `iap.gameloft.com`,
`dl.gameloft.com`, `secure.gameloft.com`, `wapshop.gameloft.com`,
`www.gameloft.com`, `AndroidManifest.xml`, resources, other native libs.

## Server-side requirement

The APK alone cannot create multiplayer. The server at `45.32.23.19` must be
reachable from the phone and serve at least:

- `http://45.32.23.19:20000/ope/ServerConfig.php` (its returned domains/URLs
  must point clients to `45.32.23.19`, including matchmaking on port `20001`)
- GLive account/service and `/glive/...` endpoints on `http://45.32.23.19:20000`
- MC3-compatible GLive multiplayer protocol on the matchmaking port

## Install

1. Uninstall any existing `com.gameloft.android.ANMP.GloftM3HM` (signature differs).
2. Extract the OBB cache zip and copy its `com.gameloft.android.ANMP.GloftM3HM`
   folder to the phone:
   ```bash
   unzip -q Modern-Combat-3-Fallen-Nation-v1-1-6b-cache.zip -d /tmp/mc3obb
   adb push /tmp/mc3obb/com.gameloft.android.ANMP.GloftM3HM /sdcard/Android/obb/
   ```
   (final paths: `/sdcard/Android/obb/com.gameloft.android.ANMP.GloftM3HM/main.1120...obb`
   and `.../patch.11428...obb`)
3. Install `ModernCombat3-v1.1.7g-vps.apk`:
   ```bash
   adb install ModernCombat3-v1.1.7g-vps.apk
   ```
4. Launch, open Multiplayer, log in with the account created against your VPS.

The APK is 32-bit only; 64-bit-only phones without 32-bit ABI support cannot run it.

## Verification status

- Source/OBB SHA-256 asserted by the build script; `unzip -t` clean on source
  APK, OBB cache, and release APK.
- `apkdiff.py` vs source: 4 changed entries (classes.dex + 3 libs), 145
  identical, compression methods preserved; only META-INF signature differs.
- `AndroidManifest.xml` byte-identical to source.
- Re-decoded release dex vs source: 20 smali files (173 URL const-strings +
  the 2-line hook cast fix), zero other differences; no leftover
  `gllive/vgold/vbeta/livewebapp.gameloft.com` in dex/libs.
- `uber-apk-signer -a ... -y`: zipalign verified, signature verified [v1, v2, v3].
- **Not verified:** on-device install/launch/gameplay, actual login or
  multiplayer session; the VPS timed out from the build host.

Modern Combat 3: Fallen Nation © 2012 Gameloft. Unofficial preservation build only.
