# PebbleVault for desktop

**PebbleVault** is a quiet place to keep what you find on the web and in your head: links, notes and documents, saved
as *pebbles* and organized in your own collections. Every link gets an offline copy of the page, so you can read it
later even without a connection, highlight it and find it again in seconds.

It is private by design: the developer collects no data and runs no server. Your library lives on your computer, and
if you want it on more devices it syncs through the hidden app folder of **your own Google Drive**, optionally with
end-to-end encryption that only you can unlock. No ads, no account, no subscription, free.

This repository hosts the desktop installers. Download them from **[Releases](../../releases/latest)**.

## What it does

- **Save** links, notes and documents as pebbles, in nested collections with their own icon and color, with tags and
  favorites.
- **Read later, even offline:** each saved page gets an offline copy and a clean, distraction-free reading mode.
- **Highlight** in four colors and add notes to highlights, in reading mode and in documents.
- **Find anything:** full-text search inside notes, documents and saved pages, with filters by type, tag, website and
  date, and smart collections that save a search.
- **Reminders** on any pebble, as system notifications.
- **Sync** between your computers (and the Android app) through your own Google Drive, with optional end-to-end
  encryption and 24 recovery words.
- **Import** browser bookmarks, Raindrop, Pocket and PebbleVault backups; **export** to JSON, HTML or Markdown.
- Light and dark theme; English, Italian, German, French and Spanish.

## Which file do I need?

| Your computer | File | Notes |
|---|---|---|
| Windows 10 or 11 (64-bit) | `PebbleVault-<version>.msi` | Microsoft Store version coming soon |
| Mac with Apple Silicon (M1 or later), macOS 13 Ventura or later | `PebbleVault-<version>.dmg` | or Homebrew, see below |

Intel Macs and Linux are not supported yet.

## Install on Windows

1. Download `PebbleVault-<version>.msi` from the [latest release](../../releases/latest).
2. Open it. PebbleVault installs for your user only: no administrator rights are needed.
3. The installer is not code-signed, so Windows SmartScreen may show *"Windows protected your PC"*. Click
   **More info** → **Run anyway**.
4. Start PebbleVault from the Start menu.

PebbleVault shows web pages with Microsoft Edge WebView2, which is part of Windows 11 and of up-to-date Windows 10. If
offline copies don't open, install the *WebView2 Runtime* from Microsoft.

## Install on macOS

### With the disk image

1. Download `PebbleVault-<version>.dmg` from the [latest release](../../releases/latest) and open it.
2. Drag **PebbleVault** onto **Applications**.
3. Open PebbleVault from Applications. The app is not signed with an Apple Developer ID, so the first time macOS
   blocks it. Open **System Settings** → **Privacy & Security**, scroll down and click **Open Anyway** next to
   PebbleVault, then confirm.

### With Homebrew

```bash
brew tap maned3v/tap
brew trust maned3v/tap
brew install --cask pebblevault
```

Recent Homebrew versions load casks from other taps only after `brew trust`. The first start needs **Open Anyway**
as above.

## First start

1. PebbleVault opens with an empty library in the dark theme (Settings → Theme to change it).
2. Add a pebble with the **+** button: paste a link, write a note or create a document.
3. To sync with your other devices, open **Settings** → **Sync** → **Connect Google Drive**. Your browser opens the
   Google sign-in; allow access to *PebbleVault's own app folder* on your Drive (it can't see your other files), then
   go back to the app.
4. If your vault is already encrypted on another device, enter its passphrase (or your 24 recovery words). To turn
   encryption on, use **Settings** → **Encryption** and keep the recovery words somewhere safe.

When you close the window PebbleVault keeps running (Windows: in the notification area; macOS: in the Dock) so sync
and reminders go on. Quit it from the notification-area menu on Windows, or with ⌘Q on macOS.

## Update

- **Windows:** download the new `.msi` and open it: it replaces the old version and keeps your data.
- **macOS (disk image):** quit PebbleVault, then drag the new version onto Applications and replace the old one. macOS
  may ask once for your login password, to let the new version read its Keychain items: choose *Always Allow*.
- **Homebrew:** `brew upgrade --cask pebblevault`.

## Where your data is

| | Library, offline copies, logs | Drive sign-in and encryption key |
|---|---|---|
| Windows | `%LOCALAPPDATA%\PebbleVault\UserData` | sealed with Windows DPAPI for your user |
| macOS | `~/Library/Application Support/PebbleVault` | your login Keychain |

## Uninstall

- **Windows:** Settings → Apps → PebbleVault → Uninstall. Your library stays in `%LOCALAPPDATA%\PebbleVault\UserData`:
  delete that folder too to remove it.
- **macOS:** drag PebbleVault from Applications to the Trash (or `brew uninstall --cask pebblevault`). To remove your
  library too, delete `~/Library/Application Support/PebbleVault` (Homebrew: `brew uninstall --zap --cask pebblevault`).

Data synced to Google Drive stays in PebbleVault's hidden app folder on your Drive. To delete it, open Google Drive on
the web → Settings → **Manage apps** → PebbleVault → **Options** → **Delete hidden app data**.

## Verify a download

Each release has a `SHA256SUMS.txt`. Compare it with:

```bash
shasum -a 256 PebbleVault-1.0.0.dmg
```

```powershell
Get-FileHash PebbleVault-1.0.0.msi -Algorithm SHA256
```

## Privacy

Privacy & terms: https://www.manedev.com/app/pebble/privacy/

## Feedback

Found a problem or have an idea? Open an [issue](../../issues) in this repository.

PebbleVault is free and provided as is, without warranties. Keep your recovery words safe: without them and your
passphrase, an encrypted vault can't be recovered.
