# Spins artist photos

Artist photos for the Spins music player, shown in Top artists on its stats page.
Each is `<id>.avif` (an id of 8 letters and digits), square, at most 1536 × 1536 px. `index.json` lists them:
for each id the artist's names (the first as in the tags, then other spellings), a short hash of the photo,
and the commit the photos are in. The app reads it, finds an artist's photo by any of its names (case, accents,
"&"/"and" and punctuation don't matter) and fetches the photos through jsDelivr.

Added with `scripts/save-artist-image.mjs` in the Spins project (zapisol/spins), which uploads here by itself.
