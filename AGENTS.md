# Agent instructions

## Releasing

Every merge to `main` releases a new patch version (`.github/workflows/release.yml`). After the release, run `cd backend && uv run python scripts/copy_plugin_guide.py <version>` in `trustmindcom/trustmind` and ship the result. It sets `LATEST_PLUGIN_VERSION` and copies `skills/evident` into the guide the Evident server gives Claude apps without the plugin; do not edit either by hand. Until it ships, the server does not tell people on the previous version to update, and serves the previous guide.

A merge that should not release (such as a change to this file) needs `[skip ci]` in the merge commit message.
