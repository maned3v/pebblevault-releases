# PebbleVault desktop

Downloads of **PebbleVault** for Windows and macOS. PebbleVault keeps links, notes and documents as "pebbles" in your
own collections, with an offline copy of every saved page, highlights, reminders and full-text search. It syncs
through the hidden app folder of **your own Google Drive**, with optional end-to-end encryption. The developer collects
no data and runs no server; no ads, no account, no subscription.

This repository only hosts the installers: see **[Releases](../../releases)**. Each release lists the SHA-256 of
its files in `SHA256SUMS.txt`.

## Windows 10/11 (x64)

- **Microsoft Store** (recommended, updates automatically): coming soon.
- **Installer:** download `PebbleVault-<version>.msi` from the latest release and open it. It installs for the current
  user, no administrator rights needed. The installer is not code-signed, so Windows SmartScreen may say "Windows
  protected your PC": choose *More info* → *Run anyway*.
- Your data stays in `%LOCALAPPDATA%\PebbleVault\UserData`. The app needs the Microsoft Edge WebView2 runtime,
  already part of Windows 11.

## macOS (Apple Silicon)

- **Homebrew:** coming soon.
- **Disk image:** download `PebbleVault-<version>.dmg`, open it and drag PebbleVault to *Applications*.
- The app is not signed with an Apple Developer ID. The first time, macOS blocks it: open *System Settings* →
  *Privacy & Security* and click *Open Anyway* next to PebbleVault.
- Your data stays in `~/Library/Application Support/PebbleVault`; the Drive sign-in and the encryption key are kept
  in your login Keychain. After an update macOS may ask for your login password once, to let the new version read them.

## Privacy

Privacy & terms: https://www.manedev.com/app/pebble/privacy/

PebbleVault is free and provided as is. Keep your recovery words safe: without them and your passphrase, an encrypted
vault can't be recovered.
