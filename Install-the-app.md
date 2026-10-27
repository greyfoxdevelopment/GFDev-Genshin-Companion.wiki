# Installation

## Requirements

- Windows 10 or 11, 64-bit.
- Internet access while installing and downloading updates.
- Microsoft Edge WebView2 Runtime for the Interactive Map and embedded HoYoLAB sign-in. It is
  already installed on most Windows PCs.

The installer is self-contained and does not require the .NET runtime.

## Install

1. Open the [latest GitHub Release](https://github.com/greyfoxdevelopment/GenshinWishTracker/releases/latest).
2. Download `GenshinWishTrackerSetup.exe`.
3. Run the installer.
4. Read and accept the included MIT License.
5. Choose an install folder and whether to create a desktop shortcut.
6. Select **Install**. The installer downloads the latest app and verifies its SHA-256 checksum.

The installer needs a connection to GitHub and a release containing both `GenshinWishTracker.exe`
and `GenshinWishTracker.exe.sha256`. It reports an error rather than installing an unverified file.

## Update

The app checks GitHub for a newer release at startup and asks before installing it. Accept the
prompt to download, verify, and apply the update. Your local wish history and settings are kept.

If an update fails, check your internet connection and try again later. A release without the app
executable and matching checksum cannot be installed.

## Uninstall

Delete the installed app folder and, if created, the desktop shortcut. Your local data is stored
separately at `%LOCALAPPDATA%\GenshinWishTracker`; remove that folder only if you also want to
delete saved wish history, settings, and the embedded browser profile.
