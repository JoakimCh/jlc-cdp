# Preservation and release preparation

Verify session cleanup, command timeouts, disconnect handling and stream backpressure. Compare local jlc-cdp.js against GitHub before modifying the implementation.

This branch is a preparation checkpoint, not a release. The existing default branch is unchanged. Dropbox remains the original source archive; full local parity and runtime validation are not yet established. Preserve existing licensing and avoid private data, credentials and third-party assets.

## Workshop validation

The archived CDP module, package metadata, README and MIT license match the preparation branch byte for byte. The module passes Node.js 24 syntax checking. Browser integration remains open. The available Chromium launcher has no browser binary, so session creation, shutdown, and UI-target cleanup still need a live browser run.
