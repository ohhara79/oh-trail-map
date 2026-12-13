# Add the 인헌아파트 군인아파트 trail

## Context

Today's hike (2026-12-13, 11:22–16:52 KST) was exported from Ramblr as
`ohhara_11473099.gpx`, trip 11473099. Its track name is
`관악산 인헌아파트 인헌아파트주변샛길탐방 낙성대능선주변샛길탐방 하마바위능선주변샛길탐방 군인아파트`:
from 인헌아파트, exploring the side paths around 인헌아파트, then around
낙성대능선 and 하마바위능선, and out at 군인아파트.

- 3,000 track points, ~6.9 km, ~970 m of raw ascent, elevation 80–275 m
- Bounds: lat 37.4613–37.4686, lon 126.9607–126.9690

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At exactly 5 h 30 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every seven seconds or so is still plenty for the map, the stats and the 3D
playback, so the file is taken as it is. The longest gaps (4.4, 3.1, 2.6, 2.4
and 2.1 minutes) are rests where the position moves less than 5 m. The only
step faster than ~4.6 m/s is the very first one (7.9 m in one second, while the
GPS fix settles at the start), which is too small to show on the map, so there
is no noisy stretch to drop. The raw ascent is high for a low hike because the
side-path exploring goes up and down the same slopes many times, plus the usual
barometric jitter; the app's own stats smooth it.

Unlike 44 of the existing files, it carries no `<wpt>` stamp; the app reads
only the track either way.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11473099.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 74 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the end.** It is not a loop: it
   starts at 인헌아파트 and ends ~620 m away at 군인아파트, so the title is
   "인헌아파트 군인아파트". 인헌아파트 is the start of one other trail
   (`ohhara_11451823.gpx`); 군인아파트 is the start of two
   (`ohhara_11045822.gpx`, `ohhara_11053229.gpx`).
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   인헌아파트 군인아파트 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11473099.gpx` | New, 3,017 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11473099.gpx | 3017 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11473099.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11473099.gpx` → 3000.
3. 75 trails: `ls data/gpx/*.gpx | wc -l` → 75.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 6.9 km and 5 h 30 min.
   - Selecting it and pressing `C` zooms to the side paths between 인헌아파트,
     낙성대능선, 하마바위능선 and 군인아파트, with OSM and OpenTopoMap tiles
     drawn under the whole track.
   - Where it overlaps the other 인헌아파트, 낙성대 and 군인아파트 trails, all
     stay selectable and distinguishable by colour.
   - Its elevation profile runs ~80–275 m with `ohhara_11473099.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
