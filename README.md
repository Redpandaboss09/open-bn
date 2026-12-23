# Music Channel: add album artwork and wraparound Collection navigation

Place a square `cover.png` beside the tracks in an existing album directory. I tested 256 × 256 RGB PNGs. The Music Channel uses the album path already stored in the database, so this requires no database migration or installer changes.

## What changes

- Collection shows the cover for each album and falls back to the stock icon when artwork is unavailable.
- Moving past either end wraps to the opposite end in one animated step. The navigation change is isolated in commit 5453be9.
- The player keeps long titles and credits at their normal width and adds an ellipsis. The cover rises to leave room for the timer during playback.
- The feathered shade follows the top of the cover. Starting or stopping playback no longer darkens the track grid or controls.
- Options aligns the text with the cover and hides the shade. Track Information uses the same artwork in the existing thumbnail slot.

## Screenshots

### Collection

![Collection displaying Afrodisíaco as the first of six albums](psbbn_music.png)

### Track selected

![Cosa Nuestra with long artist credits and the timer hidden](psbbn_music_2.png)

### Playing

![The cover moves up to clear the timer while the track grid remains bright](psbbn_music_3.png)

## Testing

I tested the final build in a modified PCSX2 environment with six albums and 95 tracks. Five albums had covers. I deliberately left *Contra la Corriente* without artwork and confirmed the stock Album icon appeared in Collection.

I checked wrapping in both directions, long credits, Options, track Information, and starting, stopping and restarting playback on the same screen. All six scripts compiled with Small 2.1.0. Separate host-side checks covered path limits, simulated decoder failures and navigation boundaries.

I haven't tested on a physical PS2. Feedback on memory use with larger collections, corrupt PNGs, CDs, Favorites and portable devices would be helpful. The branch includes a manual checklist in `docs/music-covers.md` and contains no emulator changes.
