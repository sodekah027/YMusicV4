# iOS build without a Mac

CI can produce it: the `ios` workflow (`.github/workflows/ios.yml`) builds an **unsigned**
`YMusic.app` for **arm64 iPhone/iPad** and uploads it as `ios-unsigned-ipa`.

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
- `IOS_BUNDLE_ID` — bundle id to stamp. Unset: `com.<owner>.ymusic`.

## Run it

1. Branch `ios-unsigned-ci` in this fork, Actions enabled.
2. Actions → **ios** → Run workflow.
3. Each run builds the iOS ffmpeg static lib (~10 min) and both JS bundles, then the app.
4. Download the `ios-unsigned-ipa` artifact, unzip.

## Signing

```
codesign -f -s "$TEAM" --entitlements ent.plist Payload/YMusic.app/Frameworks/*
codesign -f -s "$TEAM" --entitlements ent.plist Payload/YMusic.app
```

`ent.plist` carries `application-identifier`, `keychain-access-groups` and `audio` (background) from
your team; a personal team's 7-day profile also needs `get-task-allow`. Then install with Sideloadly
or `xcrun devicectl device install app --device <UDID>`.

iOS 14–17 with TrollStore needs no signature at all: install the unsigned `.ipa` directly.

## Informational only

A dev build: no sandbox entitlements ship in it, and there is no App Store packaging here.
