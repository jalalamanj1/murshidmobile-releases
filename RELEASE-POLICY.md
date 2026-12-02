# Murshid mobile release policy

Every published phone update must be a **forced update**:

1. Upload the new APK to this repository.
2. Update `latest.json` with the new `version`, `versionCode`, `apkUrl`, `size`, `sha256`, and notes.
3. Set **`"mandatory": true`** — never `false`.
4. Older installed versions must show the non-dismissible update screen and cannot continue using the app until they install the latest APK.

This ensures only the current version is supported. Do not publish a release with `mandatory: false`.
