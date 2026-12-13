# AGENTS.md

This repository is the public release feed for the AI Panel Studio desktop app.
It holds no source code.

- Releases are created by CI in the Studio source repository (`desktop.yml`): a `v*` tag runs
  `php artisan native:build --publish`, which uploads the installers and the update metadata
  (`latest.yml`, `latest-mac.yml`, blockmaps) to a GitHub release here.
- The installed app reads those metadata files to auto-update, so do not rename, edit or delete
  release assets by hand. To withdraw a bad build, publish a newer version instead.
- CI writes here with the `RELEASES_TOKEN` secret of the source repository (a fine-grained token
  with Contents read/write on this repository only). Rotate it before it expires.
- Keep this repository public and keep source code out of it.
