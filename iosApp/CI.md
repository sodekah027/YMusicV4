# iOS build without a Mac

CI can produce it: the `ios simulator app` job in `.github/workflows/release.yml` builds an
**unsigned** `YMusic.app` for **arm64 iPhone/iPad** and uploads it as `ios-unsigned-ipa`.

It is not `.ipa`-installable until signed. Sign it on a Mac with Xcode by hand (the upstream
[`README.md`](README.md) has the steps), or in CI with a certificate (needs your signing material).

## Why simulator, not device

The whole build runs on `macos-15` (Apple silicon, Xcode 26). Compose Multiplatform 1.11.1 links
`ui-uikit` against `UIViewLayoutRegion` (an iOS 26 class), so the link needs the iOS 26 SDK
(Xcode 26) — and a device build additionally needs a Developer certificate. The simulator path is
the same code and needs neither a certificate nor a device entitlement.

The app and its natives target `iosArm64`; Xcode compiles for the arm64 simulator, so the app runs on
an iPhone through a simulator shim only after signing. It cannot run on an Intel Mac's simulator
(there is no `iosX64`).

## Repository variables (optional)

- `IOS_XCODE` — Xcode.app path to `xcode-select` to (e.g. `/Applications/Xcode_26.4.app`). Unset:
  the runner's own.
- `IOS_ALLOW_UNDEFINED` — `true` links the Compose framework with `-undefined dynamic_lookup`. For an
  SDK without `UIViewLayoutRegion`; a missing symbol then crashes at launch instead of failing the build.
- `IOS_BUNDLE_ID` — bundle id to stamp. Unset: `com.<owner>.YMusic`.

## Run it on your own repo

1. Fork of this repo, Actions enabled.
2. Each run downloads `ffmpeg-build` and builds its iOS static libav (~10 min), then builds the app.
3. Download the `ios-unsigned-ipa` artifact, unzip.

## Informational only

It is a dev build: no sandbox entitlements, no `Entitlements.plist`. Signing adds them.
