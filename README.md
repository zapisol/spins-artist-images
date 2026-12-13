# Spins artist photos

Artist photos for the Spins music player, shown in Top artists on its stats page.
Each is `<Artist>.avif`, square, at most 1536 × 1536 px. `index.json` lists them with a short hash of
each photo and the commit they are in; the app reads it and fetches the photos through jsDelivr.

Added with `scripts/save-artist-image.mjs` in the Spins project (zapisol/spins), which uploads here by itself.
