# Features

## Wish history and pity

Sync available wish history from the game's local web cache. The dashboard shows Character Event
(including the shared Character Event counter), Weapon Event, and Standard pity, along with wish
totals and 4-star and 5-star counts.

The API only exposes a limited recent history window. Sync regularly to keep your local history
up to date. Wish-history links expire, typically after about 24 hours.

## Primogem planner

Estimate the chance of obtaining at least one featured character using primogems, fates, current
pity, and the selected guarantee state. The result is an estimate based on an assumed pity curve,
not a prediction or guarantee of an in-game outcome.

## Public character showcases

Look up a 9-digit UID to load characters visible in that player's public Character Showcase.
Review the displayed combat stats, artifact levels, and artifact Crit Value. This does not reveal
the account's full character inventory. Enka responses are cached according to the service's TTL.

Only look up UIDs you have permission to view; do not enumerate UIDs. See
[Enka.Network API docs](https://github.com/EnkaNetwork/API-docs) for information about that service.

## Resin & Daily

Use an embedded HoYoLAB sign-in to view Original Resin and its recovery estimate, daily
commissions, Realm Currency and its recovery estimate, and expeditions. This feature currently
supports global HoYoLAB Genshin accounts.

## Interactive Map and window

The map tab embeds HoYoLAB's official Interactive Map. The app window can be resized and moved to
another screen; use the pin control to keep it above other windows.