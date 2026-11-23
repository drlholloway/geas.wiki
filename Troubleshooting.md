# Troubleshooting

## "The token can't see geas-data"

The token wasn't given access to your tasks repo. On GitHub, open
[your fine-grained tokens](https://github.com/settings/personal-access-tokens),
edit the token, and under **Repository access** choose **Only select
repositories** and add the repo. Or make a new token from Geas's setup.

## "The token can read … but not write to it"

Edit the token on GitHub and set **Repository permissions → Contents** to
**Read and write**.

## "GitHub rejected the token" / Sync failed after a year

Tokens last a year at most. Replace it: **Settings → GitHub token →
Replace** in the app, or `geas setup` in the terminal. See
[Setting up](Setting-Up#when-a-token-expires).

## The sidebar says Offline

GitHub couldn't be reached. Keep working: changes are saved on the device
and go out with the next sync. Click **Sync now** once you're back online.

## macOS won't open the app

The build isn't notarized. Open **System Settings → Privacy & Security**
and click **Open Anyway** (once). For the CLI binary, run
`xattr -d com.apple.quarantine /path/to/geas`.

## The Android widget is gray

Android disables an app's widgets after **Force stop** (in the app's
settings) until you open the app again. Open Geas once and the widget comes
back.

## Reminders don't arrive

- Check **Settings → Remind me** is on, on this device; it's set per
  device.
- Check the system lets Geas show notifications, and that Do Not Disturb
  or a Focus isn't hiding them.
- On Android they can be a few minutes late. If they never come, exempt
  Geas from battery optimization in the phone's settings; some makers
  stop background apps.
- On Linux they need systemd and a desktop session you're logged in to;
  otherwise they show only while Geas is open.

See [Reminders](Reminders).

## Linux: the token can't be stored

Geas keeps the token in the Secret Service. Install libsecret and a
keyring and make sure the keyring is unlocked when you log in:

```sh
sudo apt install libsecret-1-0 gnome-keyring    # Debian / Ubuntu
sudo dnf install libsecret gnome-keyring        # Fedora
```

For the CLI, also install `libsecret-tools` (it provides `secret-tool`),
or set `GEAS_TOKEN` in your environment.

## Linux: the AppImage won't start

Install `libfuse2` (Ubuntu 22.04+: `sudo apt install libfuse2`), or use
the tarball build.

## A task file is "skipped"

Its frontmatter doesn't parse, usually after a hand edit (an unquoted
value with a colon, a bad date). The CLI names the file and the problem;
fix it on GitHub or with `geas edit`.

## Two devices disagree

Run **Sync now** (or `geas sync`) on both. If something you changed was
set aside, it's in the [Conflicts view](Sync-and-Conflicts#the-conflicts-view).

## Starting over on a device

**Settings → Disconnect**, then set it up again. The tasks repo isn't
touched.

Still stuck? [Open an issue](https://github.com/drlholloway/geas/issues).
