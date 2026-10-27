# Data and Privacy

## Local data

Wish history and app settings are stored on this PC:

- `%LOCALAPPDATA%\GenshinWishTracker\wish_history.json` — saved wishes, last UID, and last sync
  time.
- `%LOCALAPPDATA%\GenshinWishTracker\settings.json` — optional custom game folder.
- `%LOCALAPPDATA%\GenshinWishTracker\WebView2` — embedded browser profile, including its
  sign-in session.

Back up `wish_history.json` if you want to preserve your wish history before removing local app
data. Deleting `%LOCALAPPDATA%\GenshinWishTracker` removes the saved history, settings, and browser
profile.

## Wish link handling

The app reads the game's local web cache to find a wish-history link. It does not interact with
the game process. The link is held in memory during syncing and is not written to wish history,
settings, or logs.

Treat the link as private: anyone who has it may be able to view wish history while it is valid.
Do not paste it into public places.

## Network services

Depending on the features you use, the app contacts HoYoverse for wish history, HoYoLAB for
embedded map and account features, Enka for public showcase data, and GitHub for release checks,
downloads, and updates. The project does not operate an account or telemetry server.

## Safety note

The app reads local files and makes web requests; it does not inject into, hook, or read memory
from the Genshin Impact process. This is a third-party community tool, used at your discretion.
