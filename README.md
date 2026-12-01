# Genesis

Download: **[latest Genesis for Mac](https://github.com/keerthankdot/genesis-releases/releases/latest)** (the `.dmg` file).

Needs an Apple Silicon Mac (M1 or newer) with macOS 12 or later. You also need an invite: ask an admin to add your Google address in Genesis.

## Install

1. Open the `.dmg` and drag Genesis into Applications. Open Genesis.
2. macOS says it could not verify Genesis. Click **Done** (not Move to Bin).
3. Open **System Settings > Privacy and Security**, scroll down to "Genesis was blocked", click **Open Anyway** and confirm.
4. Sign in with Google. The first time, Genesis downloads its speech model (about 480 MB).

If the `.dmg` itself is blocked, do step 3 for the `.dmg` first, or run this once in Terminal before opening it:

```
xattr -dr com.apple.quarantine ~/Downloads/Genesis-*.dmg
```

Updates install by themselves: Genesis checks for new versions and asks you to restart.

This repository holds release files only.
