# Light the Way Games Downloads

Public download hosting for verified Light the Way Games player packages.

This repository holds release notes and checksums only. Game source, Unity assets, credentials, and signing keys stay in private repositories.

## Current Against the Darkness packages

| Edition | Version | File | Bytes | SHA-256 |
| --- | --- | --- | --- | --- |
| Android ARM64 APK | 0.1.3 | `AgainstTheDarkness-0.1.3-android-arm64.apk` | 966349535 | `fe1f80eb8a13f8393d767ee5b4c2e9da2cc02c812b1eb0e032c6c59a4a420da2` |
| Windows x64 ZIP | 0.1.3 | `AgainstTheDarkness-0.1.3-windows-x64.zip` | 1014929832 | `495f6cc3a2ebe22ca06f67e432c307453f688520352e9e5f89a6277239fb5ba8` |

Download the files from the matching [GitHub Release](https://github.com/atw4rn182-rgb/LightTheWayGames-Downloads/releases). Compare the downloaded SHA-256 with the table above before installing.

## Release procedure

1. Build and verify the player packages in the private game repository.
2. Record the exact byte count and SHA-256 of each file.
3. Create a new GitHub Release in this repository. Use a tag such as `against-the-darkness-v0.1.3`. Do not overwrite a published release asset.
4. Upload the verified packages as release assets. Do not commit the binaries, source, or keys to git.
5. Download each public asset without signing in. Confirm the byte count and SHA-256 match the private release record.
6. Point the game website download buttons at the verified release asset URLs.
7. Keep earlier releases available for rollback unless a package must be withdrawn.

GitHub Releases is the approved free host. Do not enable Git LFS or paid file hosting for these packages.
