# Agent instructions

## Releasing

Every merge to `main` releases a new patch version (`.github/workflows/release.yml`). After the release, bump `LATEST_PLUGIN_VERSION` in `trustmindcom/trustmind`, file `backend/packages/trustmind-shared/src/trustmind_shared/models/onboarding.py`, to the new version. Until it is bumped, the Evident server does not tell people on the previous version to update.

A merge that should not release (such as a change to this file) needs `[skip ci]` in the merge commit message.
