# Bazaar Victory Tracker

A free fan-made tracker for The Bazaar, live on GitHub Pages at
https://ziek933.github.io/bazaar-victory-tracker/.

**This repo is public.** Everything in it, notes and commit messages included,
can be read by anyone.

## How it's built

- One page, `index.html`, with its styles and code inside. No build step, no
  server, no accounts.
- `bazaar-images/` holds the hero and item pictures. The page needs it next to it.
- Victories are kept in the visitor's browser (`localStorage`), with export and
  import for backups.
- GitHub Pages serves `main`, so a push is a release.

## Rules

- Ask the owner before every push.
- Nothing private in the files or commit messages.
- Never break saved victories: old saved data and old backups must still load.
- Keep it working offline, opened straight from the folder.
- The code is MIT licensed. The game art isn't ours and isn't covered by it;
  keep the credits in `README.md`.
- Write every `if` as a full block, no one-line `if` statements.
- `STATUS.md` says where things stand, `LOG.md` is the history.
