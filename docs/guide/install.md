# Install and first open

The newest build is on the [Download](../download) page, and every build is on
the [releases page](https://github.com/roobli/Noto/releases). The current
release is **0.1.1**, published on 19 November 2026; the first outside alpha was
0.0.3, on 17 October. Alphas continue between releases and are labelled.

0.1.1 ships unsigned on purpose, as every release before it did: on macOS it is ad-hoc signed and not
notarized, and on Windows the installer is not code-signed. Until Noto is
signed with an Apple Developer ID and notarized (and an equivalent Windows
certificate), macOS and Windows warn once the first time you open a download;
Linux packages are not code-signed and need no such warning. That is expected.
Follow the steps below so the first launch is smooth.

## macOS

1. Download `Noto-<version>-macos-arm64.dmg` for Apple silicon, or
   `Noto-<version>-macos-x64.dmg` for an Intel Mac.
2. Open it. A window shows Noto beside your Applications folder; drag Noto
   onto Applications, then eject the disk image.
3. **First open.** Double-click Noto in Applications once. macOS says it
   cannot check Noto for malicious software; click **Done**. Then open
   **System Settings → Privacy & Security**, scroll down to **Security**, and
   click **Open Anyway** next to the message about Noto. It is there for about
   an hour after you tried to open the app. Confirm in the dialog that follows
   and enter your login password. From then on Noto opens with a double-click.

   Or in Terminal:

   ```sh
   xattr -cr /Applications/Noto.app && open /Applications/Noto.app
   ```

   On macOS 14 Sonoma and older you can also Right-click (or Control-click)
   Noto, choose **Open**, then confirm **Open**. From macOS 15 Sequoia on
   that shortcut is gone; use **Open Anyway** or the Terminal line.

Noto appears under **Open With** for Markdown files in Finder without taking
them from the app you already open them with.

Releases up to 0.1.1 came as `Noto-<version>-macos-arm64.zip` and
`-x64.zip`; unzip one and move `Noto.app` to Applications. Later releases
carry the zips too, for the in-app updater.

### What the dialogs mean

| Dialog | What to do |
| --- | --- |
| **"Noto" Not Opened** / **Apple could not verify "Noto" is free of malware** / **unidentified developer** | Try to open Noto once, then **System Settings → Privacy & Security → Open Anyway** and enter your login password. Or run the `xattr` line above. On macOS 14 and older, Right-click → **Open** also works. After that, double-click works. |
| **"Noto" is damaged and can't be opened** | Download the disk image again from the current release (avoid an old cached copy). Then run `xattr -cr /Applications/Noto.app` and open it again. |

True notarization (no Gatekeeper prompt) needs an Apple Developer identity on
the release machine. Until then, the warning on first open is normal.

## Windows

**Installer.** Download `Noto-<version>-windows-x64-setup.exe` and run it. If
SmartScreen says **Windows protected your PC**, click **More info**, then
**Run anyway**. The wizard follows the usual steps, in the language Windows
shows its own dialogs in:

1. **Welcome**, then the **license** (Noto is AGPL-3.0); click **I Agree**.
2. **Only for me** (no administrator needed) or **Anyone who uses this
   computer** (asks for administrator rights).
3. **Destination folder.** The default is `%LOCALAPPDATA%\Programs\Noto` for
   you alone or `C:\Program Files\Noto` for everyone. **Browse…** to put it
   anywhere else, another drive included; picking `D:\Apps` installs into
   `D:\Apps\Noto`.
4. **Install**, then **Finish**, with **Run Noto** ticked.

Noto lands in the Start menu and on the desktop, can be removed from
**Settings → Apps**, and is offered under **Open with** for Markdown files
without changing which app a double-click uses. A later version installed
over it keeps the folder you chose; removing Noto leaves your settings in
`%APPDATA%\Noto`. If 0.1.1 or earlier is installed, the wizard removes that
copy and keeps your settings.

**Portable.** Download `Noto-<version>-windows-x64-portable.zip`, extract it
anywhere, a USB drive included, and run `Noto.exe`. The `data` folder beside
it holds this copy's settings, history and plugins, so the whole folder can
move to another computer. Delete `data` to have it use `%APPDATA%\Noto` like
the installed app.

Releases up to 0.1.1 came as `NotoSetup-<version>.exe`, which installs
without asking anything into `%LOCALAPPDATA%\Noto`.

## Linux

- **Debian / Ubuntu:** `sudo apt install ./noto_<version>_amd64.deb`
- **Fedora / openSUSE:** `sudo rpm -i noto-<version>-1.x86_64.rpm`
- **Any distribution:** `Noto-<version>-linux-x86_64.AppImage`; make it
  executable (`chmod +x`) and run it. It needs FUSE, which most desktops
  have; without it, run it with `--appimage-extract-and-run`.

The deb and rpm put Noto in the application menu and declare it for Markdown,
so it is offered under Open With. A default you chose yourself stays; on a
desktop where nothing was chosen, Linux may pick Noto, and
`xdg-mime default <app>.desktop text/markdown` sets it back. No code signing
is required on typical Linux desktops for these packages.

## In-app updates

Packaged builds can check GitHub Releases from **Settings → Updates**:

- **Stable** (default): formal releases only
- **Testing**: includes prerelease alphas

Check-on-launch is off by default. Until builds are signed, Noto does not
install an update itself on any platform: a found update opens its download on
the release page, and you install it as above. That holds from the first
release after 0.0.3
([roobli/Noto#329](https://github.com/roobli/Noto/pull/329)), which also hides
the setting to download automatically. An unsigned app replacing itself
silently is exactly what the system's first-open warnings exist to stop.

## After install

See [Using Noto](./using) for the day-to-day shortcuts and the vault rail.
