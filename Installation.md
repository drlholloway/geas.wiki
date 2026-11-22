# Installation

Download the files from the
[latest release](https://github.com/drlholloway/geas/releases/latest).
After installing, see [Setting up](Setting-Up).

## Android

1. On the phone, download `geas-android-<version>.apk` and open it.
2. Allow installs from your browser when Android asks (once).

Updates install over the top the same way.

## macOS (Apple silicon)

1. Download `geas-macos-<version>.zip` and unzip it.
2. Move **Geas.app** to Applications and open it.
3. The build isn't notarized, so macOS refuses the first time. Open
   **System Settings → Privacy & Security** and click **Open Anyway**.

The GitHub token goes in your login Keychain.

## Linux (x86-64)

You need GTK 3, libsecret and a keyring service (GNOME Keyring or
KWallet), which hold the GitHub token:

```sh
# Debian / Ubuntu
sudo apt install libgtk-3-0 libsecret-1-0 gnome-keyring
# Fedora
sudo dnf install gtk3 libsecret gnome-keyring
```

Then either:

- **AppImage:** `chmod +x Geas-<version>-x86_64.AppImage` and run it. Some
  systems also need `libfuse2`. AppImageUpdate can update it in place.
- **Tarball:** extract `geas-linux-x64-<version>.tar.gz` anywhere and run
  `./geas`.

## The command-line tool

There's a single binary for each platform: `geas-cli-macos-arm64-<version>`
and `geas-cli-linux-x64-<version>`.

```sh
mv geas-cli-macos-arm64-0.5.0 ~/.local/bin/geas   # anywhere on your PATH
chmod +x ~/.local/bin/geas
geas setup
```

On macOS, the first run may be blocked as from an unidentified developer;
run `xattr -d com.apple.quarantine ~/.local/bin/geas` once.

The CLI keeps its token in the macOS Keychain, or on Linux through
`secret-tool` (package `libsecret-tools`). See [Command line](Command-Line).
