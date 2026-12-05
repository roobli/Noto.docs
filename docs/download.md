---
title: Download
description: The newest Noto build for macOS, Windows and Linux.
---

# Download

<DownloadTiles />

This page is rebuilt from GitHub Releases every few hours, so the links above
are always the newest build rather than whatever was current when someone last
edited it.

## Before the first open

Noto is not yet signed with an Apple Developer ID or a Windows code-signing
certificate, so macOS and Windows warn once on a fresh download. Linux
packages are not code-signed and install without that warning. That is
expected: every release so far, 0.1.2 included, ships unsigned on purpose.
The [install guide](./guide/install) has the one step each platform needs.

On macOS, once Noto is in Applications:

```sh
xattr -cr /Applications/Noto.app && open /Applications/Noto.app
```

## What each platform gets

| Platform | Download |
| --- | --- |
| macOS, Apple silicon | a disk image: open it and drag Noto to Applications |
| macOS, Intel | the same, for Intel Macs |
| Windows, x64 | a setup wizard, where you choose the folder Noto goes in |
| Windows, x64, portable | a zip: extract it anywhere and run `Noto.exe` |
| Debian and Ubuntu, x64 | a `.deb` package |
| Fedora and openSUSE, x64 | an `.rpm` package |
| Any Linux, x64 | an AppImage |

Take the disk image for your Mac's chip; Apple menu → About This Mac says
which. Releases up to 0.1.1 came as a zip per Mac and as Squirrel's
`NotoSetup-<version>.exe` on Windows, with no portable zip or AppImage.
An Apple silicon Mac can also run the Intel build, under Rosetta; an Intel Mac
cannot run the Apple silicon one.

## Staying current

Settings → Updates checks GitHub Releases. **Stable**, the default, offers only
full releases; **Testing** includes alphas. Nothing is checked until you ask,
unless you turn checking on launch on. From the first release after 0.0.3, a
found update opens its download on the release page rather than installing
itself. 0.0.3 itself predates that policy: its packaged app can install an
update after you press Download. See
[Install](./guide/install#in-app-updates).
