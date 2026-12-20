# Add the 인헌아파트 서울대기숙사 trail

## Context

Today's hike (2026-12-20, 11:16–17:00 KST) was exported from Ramblr as
`ohhara_11496318.gpx`, trip 11496318. Its track name is
`관악산 인헌아파트 인헌아파트주변샛길탐방 하마바위능선주변샛길탐방 마당바위능선주변샛길탐방 승천거북바위능선 서울대기숙사`:
from 인헌아파트, exploring the side paths around 인헌아파트, then around
하마바위능선 and 마당바위능선, and down 승천거북바위능선 to 서울대기숙사.

- 3,000 track points, ~7.3 km, ~980 m of raw ascent, elevation 97–393 m
- Bounds: lat 37.4554–37.4682, lon 126.9567–126.9661

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 5 h 44 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every seven seconds or so is still plenty for the map, the stats and the 3D
playback, so the file is taken as it is. The longest gaps (6.6, 6.5, 3.3, 2.0
and 2.0 minutes) are rests where the position moves less than 5 m, and no step
is longer than 8.4 m or faster than ~4.7 m/s, so there is no noisy GPS stretch
to drop. The raw ascent includes the repeated ups and downs of the side-path
exploring and the usual barometric jitter; the app's own stats smooth it.

Unlike 45 of the existing files, it carries no `<wpt>` stamp; the app reads
only the track either way.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11496318.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 76 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the end.** It is not a loop: it
   starts at 인헌아파트 and ends ~900 m away at 서울대기숙사, so the title is
   "인헌아파트 서울대기숙사". 인헌아파트 is the start of two other trails
   (`ohhara_11451823.gpx`, `ohhara_11473099.gpx`); 서울대기숙사 is the end of
   `ohhara_10822458.gpx` and the start of `ohhara_10824543.gpx`. No other trail
   joins the two.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   인헌아파트 서울대기숙사 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11496318.gpx` | New, 3,017 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11496318.gpx | 3017 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11496318.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11496318.gpx` → 3000.
3. 77 trails: `ls data/gpx/*.gpx | wc -l` → 77.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 7.3 km and 5 h 44 min.
   - Selecting it and pressing `C` zooms to the side paths between 인헌아파트,
     하마바위능선 and 마당바위능선, then 승천거북바위능선 down to
     서울대기숙사, with OSM and OpenTopoMap tiles drawn under the whole track.
   - Where it overlaps the other 인헌아파트, 하마바위능선, 마당바위능선 and
     승천거북바위능선 trails, all stay selectable and distinguishable by colour.
   - Its elevation profile runs ~97–393 m with `ohhara_11496318.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
