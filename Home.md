# Soundboard

A communication board for Android and the web, with an iOS version built and waiting
for a contributor (see [iOS](iOS)). Tap a tile to play a recorded clip or have
it speak its words aloud; group tiles into pages, keep a home page and a row
of always-there tiles, and type anything else you need said with **Speak...**.
It's built to be sideloaded onto a specific device rather than installed
from the Play Store.

**Download the newest version:**
[soundboard.apk](https://github.com/srjohnson1986/soundboard/releases/latest/download/soundboard.apk)
([all releases](https://github.com/srjohnson1986/soundboard/releases))

**Or try it in your browser:** [srjohnson1986.github.io/soundboard](https://srjohnson1986.github.io/soundboard/),
the same app built from the same code, with nothing to install.

## Pages

- **[User Guide](User-Guide)** — how to use the app: tiles and recording,
  speaking, pages and the home page, settings, saving and opening boards,
  and backup.
- **[Architecture](Architecture)** — how the code is put together: layers,
  the data model, persistence, audio, the single write path, and known
  limitations. Read this before making changes.
- **[Releasing](Releasing)** — how a release is cut, signed and published.
- **[iOS](iOS)** — where the iOS app stands: built and tested in CI, and waiting on a
  contributor with an Apple Developer membership. How to build, run and ship it.

New to the code, or working with an AI assistant? Start with
[AGENTS.md](https://github.com/srjohnson1986/soundboard/blob/master/AGENTS.md): where code
goes, keeping Android, the web and iOS in step, commands, and pitfalls.

The User Guide, Architecture, Releasing and iOS pages are copies of
`docs/USER_GUIDE.md`, `docs/ARCHITECTURE.md`, `docs/RELEASING.md` and `docs/IOS.md` in the
[main repo](https://github.com/srjohnson1986/soundboard), refreshed with
`scripts/sync-wiki.sh` as part of every release. Edit those files, not these
pages — the next sync overwrites any change made here. This Home page is the
only one kept by hand.
