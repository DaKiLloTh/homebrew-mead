# homebrew-mead

Homebrew tap for [mead](https://github.com/DaKiLloTh/mead), a native Homebrew GUI for macOS. See [getmead.app](https://getmead.app).

## Install

```sh
brew tap DaKiLloTh/mead
brew install --cask mead
```

## Requirements

macOS 13 (Ventura) or newer, on Apple Silicon (arm64) or Intel (amd64), with
[Homebrew](https://brew.sh) installed.

## About the build

mead's releases are ad-hoc signed and not notarized (no paid Apple Developer
ID). This cask's `postflight` block removes the Gatekeeper quarantine flag
automatically on install, so `brew install --cask mead` works without the
manual `xattr -dr com.apple.quarantine` step that a direct DMG/zip download
from [the main repo's releases](https://github.com/DaKiLloTh/mead/releases)
would otherwise need.

## Update

mead tells you when a newer version exists but never replaces itself:

```sh
brew upgrade --cask mead
```

## Uninstall

```sh
brew uninstall --cask mead
```

Add `--zap` to also remove mead's data in `~/Library/Application Support/mead`
and its saved window state. Turn off the menu bar item in mead's Settings
first, because its login item (`~/Library/LaunchAgents/app.mead.login.plist`)
stays otherwise.
