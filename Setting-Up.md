# Setting up

Geas needs three things, and the first run of the app (or `geas setup` in
a terminal) walks you through them.

<img src="images/setup.png" alt="The setup screen: device name, the data repo with a Create it on GitHub button, and the token step" width="560">

## 1. This device

A name for the device, like `mac` or `phone`. It appears in sync commit
messages (`sync(mac): 2 updated`) and in the token's name on GitHub. The
hostname is filled in for you.

## 2. Your tasks repo

Your tasks live in a **private** GitHub repository, `geas-data` unless you
pick another name. Geas creates nothing on GitHub by itself; instead:

- **App:** fill in your GitHub account name, then click **Create it on
  GitHub**. GitHub's new-repository form opens filled in (name, Private,
  description); click **Create repository**.
- **CLI:** if the [GitHub CLI](https://cli.github.com) (`gh`) is installed
  and logged in, `geas setup` checks whether the repo exists and offers to
  create it. Without `gh`, it opens the same filled-in form.

If you already have the repo (on your second device, say), skip this.

## 3. A token for this device

Each device gets its own **fine-grained personal access token** that can
reach only your tasks repo. GitHub has no way for an app to create one, so
Geas opens GitHub's token form with almost everything filled in:

- a name like `Geas mac 2026-11-09`
- a description
- your account as the owner
- a one-year expiry (the longest GitHub allows)
- the one permission Geas needs: **Contents: Read and write**

Two things are left for you, because GitHub can't pre-select them:

1. Under **Repository access**, choose **Only select repositories** and
   pick your tasks repo.
2. Click **Generate token** and copy it.

Paste it into Geas and click **Connect** (in the CLI, paste at the prompt;
it isn't shown as you type). Geas checks the token against the repo before
saving it, and tells you how to fix it if it:

- can't see the repo (pick the repo under Repository access),
- can only read (set Contents to Read and write), or
- was rejected (copy it again, or make a new one).

A classic token (starting `ghp_`) works but gets a warning: it can reach
every repo you can.

The token is stored in the Keychain on macOS, the Android Keystore on
Android, and the Secret Service (GNOME Keyring, KWallet) on Linux. It never
goes into the tasks repo.

Then Geas writes a small `geas.yaml` into the repo if it's empty, and syncs.

## More devices

Repeat setup on each device with the same repo. Each gets its own token,
so you can revoke one without touching the others.

## When a token expires

Two weeks before a token expires, Geas warns you: at the foot of the
app's sidebar, and on every CLI command. To replace it:

<img src="images/token-warning.png" alt="The sidebar foot warning that the token expires in 9 days, with a Replace link" width="640">


- **App:** Settings → GitHub token → **Replace**. Only the token step runs.
- **CLI:** run `geas setup` again; it offers to keep a working token or
  make a new one.

<img src="images/settings.png" alt="Settings: data repo, this device, last sync, the GitHub token with Replace, and Disconnect" width="640">

Then delete the old token at
[github.com/settings/personal-access-tokens](https://github.com/settings/personal-access-tokens).

## Disconnecting

**Settings → Disconnect** syncs one last time, forgets the token and goes
back to setup. Your tasks stay in the repo.
