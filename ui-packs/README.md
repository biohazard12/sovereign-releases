# Sovereign Community UI Gallery

This folder documents Sovereign's in-app Community Gallery
(Settings -> Customize Your Own UI -> Community Gallery, and
Settings -> Wallpaper Gallery). The live catalog is served by the
Sovereign Worker; the app fetches it fresh every time a gallery opens.
`packs.json` here is the seed catalog the gallery launched with.

A pack is data only: colors, corner radius, and two layout switches.
There is no code in a pack and a pack cannot hurt a phone.
Wallpapers are plain images (JPEG/PNG/WebP, 6 MB max).

## Get your pack or wallpaper listed

1. In Sovereign, turn on **Community Sharing**.
2. Packs: open your pack under Community Packs and tap **Share**.
   Wallpapers: Settings -> Wallpaper Gallery -> **Share My Wallpaper**.
3. Shares land in a review queue first. Every share is checked by the
   maintainer before it lists: packs must parse as valid packs,
   wallpapers must be ordinary images, and names/authors must be clean.
   Nothing lists on trust. (You can also open a pull request here -
   approved entries get published to the live gallery.)

## Revoking your pack

Changed your mind? Ask in the Discord or open a PR removing your pack
from `packs.json`. Revoking stops new downloads right away. Anyone who
already got your pack keeps wearing it until they switch to something
else - a pack is saved on their phone, and we don't reach into anyone's
phone to take a theme back.

## packs.json format

`{ "packs": [ <pack>, ... ] }` where each pack is:

```json
{
  "name": "Ocean Depths",
  "author": "Anon",
  "background": "#06222B",
  "card": "#0D3542",
  "accent": "#2DD4BF",
  "secondary": "#FFB454",
  "text": "#EAFBF7",
  "muted": "#7FB3AC",
  "radius": 24,
  "navPill": true,
  "serif": false
}
```
