# Italian localization for Lumae (iOS first, same strings cover Android)

**371 Italian strings**, ready to integrate. This folder lives in the public
website/releases repo because the app source is not public — please copy it
into the app project (or move it to a translation platform, see below).

## What's inside

| File | Use |
| --- | --- |
| `it/Localizable.xcstrings` | Xcode string catalog (`it` + `en`), for the native iOS shell: InfoPlist permission strings, widgets, CarPlay, notifications (`ios-native` section) |
| `it/Localizable.strings` | Classic `.strings` fallback, same content |
| `it/it.json` / `it/en.json` | Nested by section (`home.the_pulse`, …) for a JS i18n library — most of the UI is React Native, so this is the main integration path |
| `it/catalog.csv` | Source of truth: `key,en,it,context,section,source`. Every row says where the English came from (app bundle, guide, screenshots) |
| `it/COVERAGE.md` | String count per section (generated) |
| `tools/build.mjs` | Regenerates the files above; validates duplicate keys and `%`-placeholders |

## Why it looks like this (evidence)

The Android build (v1.1.0.52, SHA-256 verified against the release) is an
**Expo / React Native** app: UI copy lives in `index.android.bundle`, updates
arrive via Expo Updates (`libexpo-updates`). iOS shares that JS, so one
translation covers both platforms. The English inventory here was extracted
from that bundle, the in-repo guide (`docs/guide/`) and the design-harness
screenshots — no app source was available to work from.

## How to integrate

1. **JS UI (most strings):** add an i18n lookup (e.g. `react-i18next` +
   `expo-localization`, honoring the system language) and replace hardcoded
   English with `t('home.the_pulse')` etc. Drop in `en.json`/`it.json`
   unchanged. String interpolation in the catalog uses `%`-style placeholders
   as in the current copy; pluralized strings (track/album counts) will want
   i18next plural suffixes (`_one`, `_other`) — Italian needs them.
2. **Native iOS shell:** add `Localizable.xcstrings` to the Xcode project,
   add **Italian** under Project → Info → Localizations, and put the
   `ios-native` permission strings into `InfoPlist.strings`
   (`NSLocalNetworkUsageDescription`, `NSMicrophoneUsageDescription`, …).
3. **App Store Connect:** add the Italian (Italy) localization for the
   listing and screenshots (maintainer-only, can't be done from here).
4. **Reconcile with the real source strings:** a handful of long-copy rows are
   marked `bundle-fragment (reconstructed, verify against iOS source)` in
   `catalog.csv` — the bundle concatenates its string table, so those few
   sentences were reassembled from fragments. Delete keys the app doesn't
   use, add the ones not yet covered, and re-run
   `node localization/ios/tools/build.mjs --check`.

Regenerate after any edit: `node localization/ios/tools/build.mjs`
(plain Node, no dependencies).

## Glossary decisions

- **Brand feature names stay in English** (that's how they read in the
  current UI): The Pulse, Quick Vibe, Instant Play, Mood Compass, DNA Vibe,
  Palette Builder, Sonic Fingerprint, Vibe Alchemy, Sonic Bridge,
  Memory Lane, Rabbit Hole, Album Shelf, SmoothFade, Undertone, Vibe tab.
  Easy to change centrally if you'd rather translate them too.
- **Generic UI terms follow Apple's Italian conventions:** Settings →
  Impostazioni, Search → Cerca, Library → Libreria, Discover → Scopri,
  Download → Scarica, Play → Riproduci. "Playlist" and "Offline" are
  loanwords in Italian UI.
- Proper nouns untouched: Navidrome, Jellyfin, AudioMuse-AI, Lumae Analysis,
  Last.fm, Koito, CarPlay, AirPlay.

## Suggested follow-up

If more translations are planned, a hosted platform (Weblate/Crowdin) fed from
`en.json` + `catalog.csv` contexts would keep this maintainable — happy to
migrate this pack there, or keep PRs coming to this folder. A native Italian
review pass is welcome; the translations are by a native speaker but not yet
reviewed against the app on a device.

---

### Riassunto in italiano

Pacchetto di traduzione italiana (371 stringhe) per l'app Lumae, pensato per
iPhone (l'app è Expo/React Native: le stesse stringhe valgono per Android).
Il sorgente dell'app non è pubblico, quindi il pacchetto sta qui e va copiato
nel progetto dell'app: `Localizable.xcstrings` per le parti native iOS
(widget, CarPlay, permessi), `it.json` per l'interfaccia. Nomi delle funzioni
(The Pulse, Mood Compass…) lasciati in inglese perché sono nomi propri del
prodotto; tutto il resto è tradotto. Per rigenerare i file:
`node localization/ios/tools/build.mjs`.
