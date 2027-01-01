# Add the 관악산맨발공원 관악산공원입구 trail

## Context

Today's hike (2027-01-01, 11:05–17:16 KST) was exported from Ramblr as
`ohhara_11535501.gpx`, trip 11535501. Its track name is
`관악산 관악산맨발공원 관악산맨발공원주변샛길탐방 돌산 돌산주변샛길탐방 관악산공원입구`:
from 관악산맨발공원, exploring the side paths around it, up 돌산 and its side
paths, then down to 관악산공원입구.

- 3,000 track points, ~8.0 km, ~843 m of raw ascent, elevation 77–258 m
- Bounds: lat 37.4598–37.4684, lon 126.9417–126.9480

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 6 h 11 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every seven or eight seconds is still plenty for the map, the stats and the 3D
playback, so the file is taken as it is. The longest gaps (15.9, 3.3, 2.5, 2.5
and 2.4 minutes) are rests where the position moves less than 4 m, and no step
is longer than 14 m or faster than ~3.7 m/s, so there is no noisy GPS stretch to
drop. The raw ascent includes the repeated ups and downs of the side-path
exploring and the usual barometric jitter; the app's own stats smooth it.

The recorded elevation is unsettled at the very start: the first four points
read 124–134 m, then it drops to ~101 m within 8 seconds. The position there is
fine, so it only puts a small bump at the left end of the elevation profile, and
the export is kept unedited.

It carries two `<wpt>` stamps (서울둘레길2.0_12코스 관악산공원입구스탬프 and
삼성산 돌산 국기봉_관악구), as 48 of the existing files carry stamps. The track
passes within 8 m of the first and ~32 m from the second. The app reads only the
track, so the stamps are kept as exported and ignored.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11535501.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 81 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the end.** It starts at 관악산맨발공원
   and ends ~130 m away at 관악산공원입구, so the title is "관악산맨발공원
   관악산공원입구". Yesterday's trail (`ohhara_11531442.gpx`) joins the same two
   places the other way round, as "관악산공원입구 관악산맨발공원"; the order
   keeps the two apart.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   관악산맨발공원 관악산공원입구 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11535501.gpx` | New, 3,019 lines, 309 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11535501.gpx | 3019 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11535501.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11535501.gpx` → 3000.
3. 82 trails: `ls data/gpx/*.gpx | wc -l` → 82.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 8.0 km and 6 h 11 min.
   - Selecting it and pressing `C` zooms to 관악산맨발공원 and its side paths,
     돌산 and its side paths, then 관악산공원입구, with OSM and OpenTopoMap
     tiles drawn under the whole track.
   - Where it overlaps the other 돌산, 관악산공원입구 and 관악산맨발공원 trails,
     all stay selectable and distinguishable by colour.
   - Its elevation profile runs ~77–258 m with `ohhara_11535501.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
