# Soundboard

A configurable grid of tiles. Tap a tile to play its sound, or to add one if
it's empty. Tap the pencil to rename it, replace its sound, adjust its volume
or colour, or clear it. Long-press and drag a tile to reorder the grid. No
runtime permissions required.

## Pages

- **[User Guide](User-Guide)** — how to use the app: tiles, editing,
  resizing, drag-to-reorder, backup/restore.
- **[Architecture](Architecture)** — how the code is put together: layers,
  the data model, persistence, audio playback, the single write path, and
  known limitations. Read this before making changes.

These pages mirror `docs/USER_GUIDE.md` and `docs/ARCHITECTURE.md` in the
[main repo](https://github.com/srjohnson1986/soundboard) and are kept in
sync with them — if the two ever disagree, the in-repo copies are the
source of truth (they land in the same commit as the code change).
