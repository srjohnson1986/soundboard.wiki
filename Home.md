# Soundboard

A communication board for Android. Tap a tile to play a recorded clip or have
it speak its words aloud; group tiles into pages, keep a home page and a row
of always-there tiles, and type anything else you need said with **Speak...**.
It's built to be sideloaded onto a specific device rather than installed
from the Play Store.

**Download the newest version:**
[soundboard.apk](https://github.com/srjohnson1986/soundboard/releases/latest/download/soundboard.apk)
([all releases](https://github.com/srjohnson1986/soundboard/releases))

## Pages

- **[User Guide](User-Guide)** — how to use the app: tiles and recording,
  speaking, pages and the home page, settings, saving and opening boards,
  and backup.
- **[Architecture](Architecture)** — how the code is put together: layers,
  the data model, persistence, audio, the single write path, and known
  limitations. Read this before making changes.
- **[Releasing](Releasing)** — how a release is cut, signed and published.

The User Guide, Architecture and Releasing pages are copies of
`docs/USER_GUIDE.md`, `docs/ARCHITECTURE.md` and `docs/RELEASING.md` in the
[main repo](https://github.com/srjohnson1986/soundboard), refreshed with
`scripts/sync-wiki.sh` as part of every release. Edit those files, not these
pages — the next sync overwrites any change made here. This Home page is the
only one kept by hand.
