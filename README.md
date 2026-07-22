# Recoly — release downloads

Public host for the Recoly macOS builds. Only the signed, notarized `.dmg`
files live here; the app's source is elsewhere.

Downloads are served through **https://recoly.app/download**, which picks the
right build for your Mac. The assets attached to each release here are what it
hands you — published in this repo so they come off GitHub's CDN rather than a
single server.

| Build | For |
|---|---|
| `Recoly-<version>-arm64.dmg` | Apple Silicon (M1 and later) |
| `Recoly-<version>.dmg` | Intel |

Every build is signed with a Developer ID and notarized by Apple, so it opens
without a Gatekeeper warning. Each release lists the SHA-256 of both files.
