# Troubleshooting

## Installer cannot find a release

Check that the computer is online and that the GitHub repository has a published release with
`GenshinWishTracker.exe` and `GenshinWishTracker.exe.sha256`.

## Cache folder not found

Use the folder button in the app to choose the Genshin Impact Game folder. It should contain
`GenshinImpact_Data` or `YuanShen_Data`.

## No wish URL found

Open **Wish > History** in Genshin Impact, wait for it to load, and try syncing again. The game
needs to write the wish-history link to its local web cache.

## Wish link expired

Wish links typically expire after about 24 hours. Reopen Wish > History in-game and sync again.

## Sync is slow or an API error appears

Check your internet connection and try later. HoYoverse may rate-limit requests; the app backs off
and retries some requests.

## Build showcase is empty

Make sure the Character Showcase is populated and visible to other players. The app only receives
characters included in the public showcase.

## Resin, sign-in, or map does not load

Check your internet connection and the WebView2 Runtime. HoYoLAB may require you to sign in again;
this integration currently supports global HoYoLAB Genshin accounts.

## App update fails

Try again later and check that the GitHub Release includes the executable and its matching
SHA-256 checksum. The updater refuses to install an unverified download.

## Wish counts differ from in-game

The wish-history API exposes only a limited recent history window. The app can retain wishes it
has already saved locally, but it cannot fetch history that was never synced before it expired
from the API.
